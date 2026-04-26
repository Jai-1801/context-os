# System Architecture

## Purpose
The canonical architecture reference for ContextOS v2. Every service, data store, transport, and key design decision is documented here. This is the single source of truth for engineering alignment.

For the complete, unabridged architecture specification, see the source document: `system-architecture-source.md`.

---

## Two-Mode Design

ContextOS runs in two modes from the same codebase. Mode is a storage adapter configuration — not a code fork.

### Solo Mode (default)
Everything runs locally on the developer's machine. Zero external dependencies. Services bind to `127.0.0.1` only.

```
Claude Code ──stdio──► MCP Server (:3100)
Windsurf    ──HTTP──► MCP Server (:3100)
Agent hooks ──HTTP──► Hooks Bridge (:3101)
Browser     ──HTTP──► Web App (:3000)
Web App     ──HTTP──► Semantic Diff (:3201)
Web App     ──HTTP──► NL Assembly (:3200)

All services → SQLite WAL (~/.contextos/data.db)
             + sqlite-vec (cosine KNN)
             + in-process SQLite worker queue
```

### Team Mode (opt-in)
Same local services. The Sync Daemon runs as a background process, pushing unsynced records to cloud Postgres via REST batch every 30 seconds.

```
Local services → same local SQLite (unchanged)
Sync Daemon → POST /api/sync → Cloud Postgres (Supabase)
Cloud API / Workers → Postgres directly
Cloud queue: BullMQ + Upstash Redis
Auth: Clerk JWT
```

---

## Service Inventory

| Service | Solo | Team | Lang | Framework | Port |
|---|---|---|---|---|---|
| MCP Server | stdio + HTTP | HTTP :3100 | TypeScript | Express + MCP SDK | 3100 |
| Hooks Bridge | local | local | TypeScript | Hono | 3101 |
| Web App | local | cloud | TypeScript | Next.js 15 | 3000 |
| Semantic Diff | local :3201 | local (optional) | Python | FastAPI | 3201 |
| NL Assembly | local :3200 | local (optional) | Python | FastAPI | 3200 |
| Sync Daemon | absent | background process | TypeScript | Node.js | — |
| Workers | in-process (SQLite) | BullMQ (Redis) | TypeScript | BullMQ | — |

---

## Storage Adapter Pattern

The most important architectural decision: business logic never knows which storage backend is active.

```typescript
interface StorageAdapter {
  db(): Db;        // Drizzle instance: better-sqlite3 | postgres-js
  queue(): IQueue; // SQLiteQueue | BullMQQueue
  cache(): ICache; // InProcessCache | RedisCache
}
```

`createStorageAdapter()` reads `CONTEXTOS_MODE` and returns the correct implementation. Services receive this via dependency injection. There is no `if (mode === 'solo')` in business code.

---

## Core Data Flow

```
1. Agent fires hook → POST /v1/hooks/pre-tool-use (Hooks Bridge)
2. Bridge normalizes payload → HookEvent
3. Policy engine checks rules (Redis cache → DB → in-memory eval)
4. Bridge responds allow/deny → agent proceeds or stops
5. Bridge enqueues PostToolUse event (SQLite queue / BullMQ)
6. Worker drains queue → persists run_event to DB
7. SessionEnd fires → triggers context pack assembly job

Context pack assembly (async, queued):
  Tier 1: load run_events → INSERT context_pack
  Tier 2: POST :3201/analyze → add AST diff
  Tier 3: POST :3200/enrich → add LLM summary + embedding
  Result: context pack is always saved, regardless of tier failures
```

---

## Normalized HookEvent

All agent payloads are normalized to this type at ingress. Everything downstream is agent-agnostic.

```typescript
interface HookEvent {
  agentType: 'claude_code' | 'windsurf' | 'unknown';
  eventPhase: 'pre' | 'post' | 'session_start' | 'session_end';
  sessionId: string;
  turnId?: string;
  toolName: string;    // Write | Edit | Bash | Read | MCP:github | etc.
  filePath?: string;
  toolInput: unknown;
  cwd?: string;
  projectSlug?: string;
}
```

---

## Data at Rest

### Solo: SQLite WAL
- File: `~/.contextos/data.db`
- WAL mode: concurrent reads + single writer, no contention
- Vector search: `sqlite-vec` virtual table, brute-force cosine KNN (correct for <100K vectors)
- Worker queue: `pending_jobs` table, 500ms poll interval

### Team Cloud: Postgres + pgvector
- Supabase-managed Postgres, HA
- HNSW index on `summary_embedding` for semantic search
- Connection via `postgres-js` with `prepare: false` (Supavisor compatibility)
- Upstash Redis for BullMQ queues and caches

---

## Key Design Principles (Summary)

1. **Never block the agent** — every error path returns allow/continue
2. **Respond first, record second** — DB writes are never in the PreToolUse critical path
3. **Idempotent writes** — deterministic idempotency keys on every record
4. **Type safety from schema to wire** — Drizzle + Zod, no manual interfaces
5. **Mode = storage adapter, not code fork** — no `if (mode)` in business logic
6. **Normalize at the boundary** — one adapter per agent, everything downstream is agent-agnostic

---

## CAP Theorem Per Service

| Path | Consistency model | Rationale |
|---|---|---|
| PreToolUse (policy eval) | AP | Agent blocking is the worst failure mode. Stale rules (60s) are acceptable. |
| PostToolUse (event recording) | Eventual consistency | Return response before write. Queue delivers. |
| Feature pack retrieval (MCP) | AP, cache-first | Read-only. Stale packs (5min) acceptable. |
| Context pack search | AP, high latency OK | Advisory. Failures return empty, not errors. |
| Cloud sync | Eventual consistency | Local SQLite is source of truth. Cloud receives eventually. |

---

## SLOs (Team Cloud Mode)

The only SLO that materially affects users: **`POST /hooks/pre-tool-use` p95 < 150ms, error rate < 1%.**

All other endpoints affect UX, not agent blocking. Cloud availability target: 99.5%.

---

## For Full Detail

Refer to the source architecture document for complete coverage of:
- All PRAGMA settings and SQL schemas (§4)
- Full CORS configuration (§11)
- Complete caching strategy (§12)
- Full Graphify integration flow (§17)
- Full LLM enrichment strategy (§18)
- Complete auth implementation (§19)
- CI/CD pipeline (§20)
- Open decisions (§21)