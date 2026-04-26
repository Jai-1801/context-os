# Service Map

## Purpose
A visual and structured map of every service, its responsibilities, ports, dependencies, and communication patterns.

---

## Services at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│  DEVELOPER MACHINE                                              │
│                                                                 │
│  ┌────────────────┐    stdio     ┌─────────────────────────┐   │
│  │   Claude Code  │─────────────►│   MCP Server (:3100)    │   │
│  └────────────────┘              │   TypeScript / Express  │   │
│                                  │                         │   │
│  ┌────────────────┐    HTTP      │   Reads: Feature Packs  │   │
│  │   Windsurf     │─────────────►│   Reads: Context Packs  │   │
│  └────────────────┘              └────────────┬────────────┘   │
│                                               │                 │
│  ┌────────────────┐    HTTP      ┌────────────▼────────────┐   │
│  │   Claude Code  │─────────────►│  Hooks Bridge (:3101)   │   │
│  │   Windsurf     │─────────────►│  TypeScript / Hono      │   │
│  └────────────────┘              │                         │   │
│                                  │  Policy eval → allow/deny│  │
│                                  │  Enqueue events (async)  │  │
│                                  └────────────┬────────────┘   │
│                                               │                 │
│  ┌──────────────────────────────────────────┐│                 │
│  │  SQLite WAL (~/.contextos/data.db)        ││                 │
│  │  + sqlite-vec (embeddings)                ││                 │
│  │  + pending_jobs (worker queue)            ◄┘                 │
│  └──────────────────────────────────────────┘                  │
│                        ▲                                        │
│  ┌─────────────────────┴──────────────────────────────────┐    │
│  │  Web App (:3000)    Semantic Diff (:3201)   NL Assembly │    │
│  │  Next.js 15         FastAPI / Python        (:3200)     │    │
│  │  SSE for live runs  AST diff analysis       Embeddings  │    │
│  └────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                     (team mode only)
                    REST batch sync / 30s
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  CLOUD (Railway / Fly.io)                                       │
│                                                                 │
│  Web App (cloud)    BullMQ Workers    Upstash Redis             │
│  Supabase Postgres (HA)                                         │
│  Clerk JWT auth                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Service Details

### MCP Server (`:3100`)

**Language:** TypeScript  
**Framework:** Express + MCP SDK  
**Transport:** stdio (Claude Code) + Streamable HTTP (Windsurf, VS Code Copilot)

**Responsibilities:**
- Serve feature packs to agents via `get_feature_pack` MCP tool
- Serve context pack search via `search_context_packs` MCP tool
- Expose project metadata and architectural context

**Data access:** SQLite (solo) / Postgres (cloud) — read only  
**No writes** — the MCP server is the read path (CQRS read side)

**Key constraint:** stdio transport must never emit non-JSON-RPC bytes on stdout. Any stray output corrupts the stream and breaks Claude Code.

---

### Hooks Bridge (`:3101`)

**Language:** TypeScript  
**Framework:** Hono

**Responsibilities:**
- Receive hook events from Claude Code (HTTP POST) and Windsurf (shell adapter → HTTP)
- Normalize all payloads to `HookEvent` (one adapter function per agent)
- Evaluate policy rules and return allow/deny before any DB write
- Enqueue PostToolUse events for async processing
- Manage session lifecycle (SessionStart → run record, SessionEnd → pack assembly job)

**Data access:** SQLite (solo) — reads policy rules, writes run events via queue  
**Critical path:** PreToolUse response must complete p95 < 50ms (solo), p95 < 150ms (cloud)

**Endpoints:**
```
POST /v1/hooks/session-start
POST /v1/hooks/pre-tool-use
POST /v1/hooks/post-tool-use
POST /v1/hooks/session-end
POST /v1/hooks/windsurf       ← Windsurf normalized ingress
GET  /v1/health
```

---

### Web App (`:3000`)

**Language:** TypeScript  
**Framework:** Next.js 15 (App Router)

**Responsibilities:**
- Dashboard UI: runs, context packs, feature packs, graph, policies
- Server-side API routes (Route Handlers) for DB queries — browser never calls other services directly
- SSE endpoint: `/api/runs/[id]/events` for live run event streaming
- Graphify upload endpoints: `/api/graphify/analyze`, `/api/graphify/import`
- Cloud sync endpoint: `/api/sync` (team mode)

**Data access:** SQLite local (solo) / Postgres (cloud)  
**CORS:** Solo — no CORS needed (browser only calls :3000, never :3101 directly). Cloud — `https://app.contextos.dev` allowed only.

---

### Semantic Diff (`:3201`)

**Language:** Python  
**Framework:** FastAPI

**Responsibilities:**
- Receive two versions of a file (before/after) and return structured diff
- tree-sitter AST parsing: detect new exports, removed exports, changed function signatures
- Classify changes: API surface, module additions, test changes

**Called by:** Hooks Bridge (as part of context pack Tier 2 assembly)  
**Failure mode:** Service unreachable → context pack saved at Tier 1, no AST data

---

### NL Assembly (`:3200`)

**Language:** Python  
**Framework:** FastAPI

**Responsibilities:**
- LLM-powered context pack enrichment (Tier 3)
- Provider selection: Anthropic API > Gemini API > Ollama (local, default)
- Structured output: summary, breaking_changes, key_decisions, risk_level
- Semantic embedding generation (all-MiniLM-L6-v2, 384-dim)

**Called by:** Hooks Bridge (as part of context pack Tier 3 assembly)  
**Failure mode:** LLM unavailable → `enrichment_status = "skipped"`, pack saved at Tier 2

---

### Sync Daemon (team mode only)

**Language:** TypeScript  
**Framework:** Node.js background process

**Responsibilities:**
- Poll local SQLite for `synced_at IS NULL` records every 30s
- POST batches of up to 100 records to cloud `/api/sync`
- Mark records `synced_at = now()` on 200 OK
- Exponential backoff on error: 30s → 60s → 120s (capped)
- Pull feature_packs and policy_rules from cloud every 60s

**Sync scope (local → cloud):** `runs`, `run_events`, `context_packs`, `policy_decisions`  
**Pull scope (cloud → local):** `feature_packs`, `policy_rules` (cloud is single writer for these)

---

### Workers

**Solo:** In-process within Hooks Bridge. SQLite `pending_jobs` table. 500ms poll. 3 retries, exponential backoff.

**Team:** BullMQ + Upstash Redis. Same processor functions. Named dead-letter queues (`${name}-dead`).

**Queues:**
- `record-run-event` — persist run events to DB
- `assemble-context-pack` — trigger pack assembly after SessionEnd
- `embed-context-pack` — generate and store embedding
- `build-pack-graph` — update knowledge_edges after pack update

---

## Communication Rules

- Browser → only talks to Web App (:3000). Never calls :3101 or :3100 directly.
- Web App server-side → talks to SQLite/Postgres, Semantic Diff, NL Assembly.
- MCP Server → reads only. Never writes. Never calls Hooks Bridge.
- Hooks Bridge → writes via queue. Calls Semantic Diff for Tier 2. Calls NL Assembly for Tier 3.
- Sync Daemon → reads local SQLite, writes to cloud API. One-way push + one-way pull.

---

## Do / Don't

**Do**
- Maintain the CQRS boundary: Hooks Bridge is write, MCP Server is read. They share a DB but must not cross-call each other.
- Keep all service-to-service calls on the worker async path — nothing on the hook critical path except policy eval.

**Don't**
- Add synchronous calls from the Hooks Bridge to Semantic Diff or NL Assembly on the PreToolUse path — those calls happen after SessionEnd via the worker queue.
- Let the browser call :3101 (Hooks Bridge) or :3100 (MCP) directly. All browser requests go through :3000.