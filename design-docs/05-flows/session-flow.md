# Session Flow

## Purpose
Documents the complete lifecycle of an agent session in ContextOS — from the moment an agent starts to the assembled context pack at the end.

---

## Phases

```
SessionStart → [tool calls] → SessionEnd → Context Pack Assembly
```

---

## Phase 1: SessionStart

**Trigger:** Agent fires `SessionStart` hook (Claude Code fires HTTP POST; Windsurf fires pre_user_prompt mapped to session_start).

**Hooks Bridge handler:**
```
1. Parse payload → normalize to HookEvent (agentType, sessionId, cwd, projectSlug)
2. Resolve projectSlug from cwd (check .contextos.json in cwd or parent dirs)
3. INSERT run record:
   - id: uuid
   - projectId: resolved project ID
   - sessionId: from payload
   - agentType: 'claude_code' | 'windsurf'
   - status: 'active'
   - startedAt: now()
4. Write sessionId → runId mapping to cache (Redis TTL 24h / in-process TTL 24h)
5. Return 200 OK (no decision needed for session start)
```

**If DB insert fails:** Return 200 anyway. Fail-open. Session may not be tracked, but agent proceeds.

---

## Phase 2: PreToolUse (repeated, per tool call)

**Trigger:** Agent is about to execute a tool (Write, Edit, Bash, Read, MCP:*, etc.)

**Critical path — must complete p95 < 50ms (solo), p95 < 150ms (cloud)**

```
1. Parse payload → HookEvent
2. Look up runId from cache (sessionId → runId)
   - Cache miss: DB lookup. Still miss: create orphan run. Proceed.
3. Load policy rules for project:
   - Redis cache hit: use cached rules (TTL 60s)
   - Cache miss: SELECT from policy_rules WHERE projectId = ? ORDER BY priority
   - DB failure: default allow (fail-open)
4. Evaluate rules (in-memory, sequential, first match wins):
   - Check file path glob against rule pattern
   - Check tool name filter
   - Check any additional conditions (e.g., has context pack tag X)
5. If rule matches and effect = 'deny':
   - INSERT policy_decision (async, queued) — NOT in critical path
   - Return deny response immediately
6. If allow (no matching deny rule, or rule effect = 'allow'):
   - Enqueue PostToolUse event recording job (async)
   - Return allow response immediately
```

**Response time breakdown (cloud):**
- Parse + normalize: ~0.5ms
- Cache lookup (Redis): ~3ms
- In-memory glob eval: ~0.1ms
- Total: well under 150ms p95

---

## Phase 3: PostToolUse (repeated, per tool call)

**Trigger:** Agent has executed a tool. ContextOS receives the result.

**Not blocking.** Response returned before any writes.

```
1. Parse payload → HookEvent
2. Return 200 OK immediately
3. Enqueue 'record-run-event' job:
   - sessionId, runId, toolName, filePath, phase='post', toolOutput, timestamp
4. Worker processes job (async, 500ms delay max in solo):
   - INSERT run_event (idempotency key: {sessionId}-{toolUseId}-post)
   - On conflict (retry): no-op (idempotent)
```

---

## Phase 4: SessionEnd

**Trigger:** Agent session completes (Claude Code fires SessionEnd; Windsurf fires post_cascade_response which acts as a session boundary proxy).

```
1. Parse payload → HookEvent
2. UPDATE run: status = 'completed', endedAt = now()
3. Return 200 OK
4. Enqueue 'assemble-context-pack' job
```

**Note:** Windsurf's `post_cascade_response` fires after each Cascade response (not just at IDE close). Decision: treat each `post_cascade_response` as a session segment end. This is an open design decision — see `system-architecture.md §21`.

---

## Phase 5: Context Pack Assembly (async, after SessionEnd)

**This runs in a worker, not on the hook critical path.**

### Tier 1 (always runs):
```
1. Load all run_events for this runId
2. Build content:
   - files touched (deduplicated)
   - tool-use summary (counts by tool type)
   - timeline of events
3. INSERT context_pack:
   - runId, projectId, orgId
   - content: { filesTouched, toolUseSummary, timeline }
   - enrichmentStatus: 'tier1'
   - assembledAt: now()
```

### Tier 2 (if Semantic Diff reachable):
```
4. For each file with pre+post events: collect before/after content
5. POST http://localhost:3201/analyze with diffs
6. Receive: { apiChanges, newModules, removedExports, testChanges }
7. UPDATE context_pack: merge Tier 2 data, enrichmentStatus = 'tier2'
```

### Tier 3 (if LLM available):
```
8. POST http://localhost:3200/enrich with pack content
9. Provider selection: Anthropic → Gemini → Ollama → skip
10. Receive structured output: { summary, breakingChanges, keyDecisions, riskLevel }
11. UPDATE context_pack: merge Tier 3 data, enrichmentStatus = 'tier3'
12. Generate embedding: all-MiniLM-L6-v2 (384-dim) on summary + key decisions text
13. INSERT into pack_embeddings (sqlite-vec) / UPDATE context_packs.summary_embedding (pgvector)
```

**Tier failure rule:** Each tier failure is caught independently. If Tier 3 fails, the Tier 2 data is preserved. If Tier 2 fails, Tier 1 data is preserved. The context pack is always saved.

---

## Error Paths

| Error | Behavior |
|---|---|
| DB down at SessionStart | Return 200, session not tracked, agent proceeds |
| Cache miss at PreToolUse | DB lookup, still miss → create orphan run, allow |
| DB down at policy eval | Default allow (fail-open) |
| Policy eval timeout | Default allow (fail-open) |
| Pack assembly Tier 2 fails | Save Tier 1 pack, log failure, no retry needed |
| Pack assembly Tier 3 fails | Save Tier 2 pack, log failure, enrichment_status = 'tier2' |
| Worker queue full | Drop oldest (if solo). BullMQ handles backpressure (team) |

---

## Do / Don't

**Do**
- Always return the hook response before touching the database.
- Log the tier reached on every context pack assembly (for debugging and observability).

**Don't**
- Put Tier 2 or Tier 3 assembly on the PreToolUse critical path. These are always async.
- Fail the session if context pack assembly fails. The run is still valid without a pack.