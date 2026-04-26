# Context Pack Flow

## Purpose
Documents the complete flow from session end to an assembled, embedded, searchable context pack — including all three enrichment tiers.

---

## Overview

```
SessionEnd event
  → 'assemble-context-pack' job enqueued
    → Tier 1: load events → save pack skeleton
      → Tier 2: Semantic Diff → add AST diff data
        → Tier 3: LLM enrichment → add summary + embedding
```

Each tier is independent. A failure in any tier does not abort the tiers below it.

---

## Trigger

When `SessionEnd` is received by the Hooks Bridge:

```typescript
await queue.add('assemble-context-pack', {
  runId,
  sessionId,
  projectId,
  orgId,
});
```

---

## Tier 1: Core Assembly (Always Runs)

**Worker: `assemble-context-pack.ts`**

```
1. Load all run_events for this runId:
   SELECT * FROM run_events WHERE run_id = ? ORDER BY created_at ASC

2. Derive basic content:
   - filesTouched: unique file paths from all post_tool_use events
   - toolUseSummary: { Write: N, Edit: N, Bash: N, Read: N, ... }
   - policyDecisions: count of allow/deny decisions
   - sessionDuration: endedAt - startedAt (from run record)
   - agentType: from run record

3. INSERT context_pack:
   {
     id: uuid,
     runId,
     projectId,
     orgId,
     enrichmentStatus: 'tier1',
     content: {
       filesTouched,
       toolUseSummary,
       policyDecisions,
       sessionDuration,
       agentType,
     },
     assembledAt: now(),
   }

4. Enqueue 'enrich-context-pack' for Tier 2
```

If Tier 1 INSERT fails: retry with backoff. After 3 failures: log, mark run `pack_status = 'failed'`. This is the only failure that prevents a pack from existing.

---

## Tier 2: Semantic Diff (If Reachable)

**Worker: `enrich-context-pack.ts` — Tier 2 section**

```
1. For each file in filesTouched:
   - Find the earliest and latest version of file content in run_events
   - POST http://localhost:3201/analyze:
     {
       filePath: "src/auth.ts",
       before: "...",
       after: "..."
     }

2. Semantic Diff service (tree-sitter):
   - Parse AST of before and after versions
   - Detect: added exports, removed exports, changed function signatures
   - Detect: new modules imported, new test files added
   - Return: { apiChanges, newModules, removedExports, testChanges }

3. Aggregate results across all files

4. UPDATE context_pack:
   {
     enrichmentStatus: 'tier2',
     content: {
       ...tier1Content,
       semanticDiff: {
         apiChanges: [...],
         newModules: [...],
         removedExports: [...],
         testChanges: [...],
       }
     }
   }

5. Enqueue Tier 3
```

If Semantic Diff is unreachable (connection refused, timeout): catch error, log, skip to Tier 3 (which will enrich only Tier 1 content). `enrichmentStatus` remains `'tier1'` if Tier 2 fails.

---

## Tier 3: LLM Enrichment (If LLM Available)

**Worker: `enrich-context-pack.ts` — Tier 3 section**

**Provider selection:**
```
ANTHROPIC_API_KEY set → claude-3-5-haiku-20241022
GEMINI_API_KEY set    → gemini-1.5-flash
Ollama at :11434      → llama3.1:8b
None available        → skip (enrichment_status stays at tier1 or tier2)
```

```
1. Build enrichment prompt from pack content:
   - File list, tool-use summary, semantic diff (if Tier 2 succeeded)
   - Truncate diff content to 4,000 tokens to stay within context window

2. Call LLM with structured output schema:
   {
     "summary": string,
     "breaking_changes": string[],
     "key_decisions": string[],
     "risk_level": "low" | "medium" | "high"
   }

3. UPDATE context_pack:
   {
     enrichmentStatus: 'tier3',
     summary: result.summary,
     breakingChanges: result.breaking_changes,
     keyDecisions: result.key_decisions,
     riskLevel: result.risk_level,
   }

4. Generate embedding:
   - Concatenate: summary + key_decisions.join('. ')
   - Embed with all-MiniLM-L6-v2 (384-dim)
   - Solo: INSERT INTO pack_embeddings (sqlite-vec virtual table)
   - Team: UPDATE context_packs SET summary_embedding = ? (pgvector)

5. Mark pack complete: enrichmentStatus = 'tier3'
```

If LLM call fails: catch error, log, `enrichmentStatus` stays at previous tier. Pack is still valid and searchable (without embedding, pack is excluded from semantic search but still appears in date-ordered list).

---

## Search Path (After Assembly)

Once a context pack has an embedding:

```
User queries: "JWT refresh token session"
  → POST http://localhost:3200/embed { text: "JWT refresh token session" }
  → Returns: float32[384] query vector

  → Solo: SELECT pack_id, distance FROM pack_embeddings
           WHERE embedding MATCH ? AND k = 10
  → Team: SELECT id, summary FROM context_packs
           ORDER BY summary_embedding <=> $1
           LIMIT 10

  → Return ranked packs to web app
  → Web app renders list sorted by similarity
```

---

## Pack States

| State | `enrichmentStatus` | Embedding | Searchable |
|---|---|---|---|
| Assembly in progress | null | No | No |
| Tier 1 complete | `'tier1'` | No | Date sort only |
| Tier 2 complete | `'tier2'` | No | Date sort only |
| Tier 3 complete | `'tier3'` | Yes | Semantic search |
| Assembly failed | null, `pack_status = 'failed'` | No | No |
| Enrichment skipped | `'skipped'` | No | Date sort only |

---

## Do / Don't

**Do**
- Always complete Tier 1 before enqueueing Tier 2. Tiers run sequentially, not in parallel.
- Cap the diff content passed to the LLM at 4,000 tokens. Full file contents break context windows.

**Don't**
- Delete or overwrite Tier 1/2 data when Tier 3 fails. Each tier appends to the previous data.
- Treat `enrichment_status = 'skipped'` as an error. It is a valid, graceful degraded state.
- Block the session end response while waiting for any tier to complete. All tiers run async.