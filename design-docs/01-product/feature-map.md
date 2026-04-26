# Feature Map

## Purpose
A structured breakdown of every ContextOS feature, organized by domain, with status and persona ownership.

---

## Domain 1: Hook Interception

The core layer. Receives agent events and responds in real time.

| Feature | Description | Status | Persona |
|---|---|---|---|
| Claude Code hook adapter | Normalizes Claude Code PreToolUse/PostToolUse/SessionStart/SessionEnd payloads | v2 | System |
| Windsurf Cascade hook adapter | Shell-script adapter normalizes 12 Windsurf events to HookEvent | v2 | System |
| HookEvent normalization | Unified internal type: agentType, eventPhase, sessionId, toolName, filePath | v2 | System |
| PreToolUse evaluation | Policy check + allow/deny response before agent executes | v2 | Tech Lead |
| PostToolUse recording | Async event queue write after agent executes | v2 | System |
| Session start/end tracking | Session lifecycle management, run record creation | v2 | System |
| Fail-open guarantee | Every error path returns allow | v2 | System |

---

## Domain 2: Policy Engine

Defines and enforces what agents can and can't do.

| Feature | Description | Status | Persona |
|---|---|---|---|
| Policy rule authoring | Tech lead creates glob-based rules: file patterns, tool types, conditions | v2 | Tech Lead |
| Rule priority ordering | Rules evaluated in priority order; first match wins | v2 | Tech Lead |
| Policy decision logging | Immutable audit record for every allow/deny evaluation | v2 | Tech Lead |
| Cache-first evaluation | Rules cached in Redis/memory; DB only on cache miss | v2 | System |
| Fail-open on cache miss | If cache + DB both fail, default allow | v2 | System |

---

## Domain 3: Feature Packs

Structured architectural context delivered to agents via MCP.

| Feature | Description | Status | Persona |
|---|---|---|---|
| Feature pack creation | Tech lead authors named, versioned context bundles | v2 | Tech Lead |
| Pack inheritance | Root → leaf scalar override + array concatenation with cycle detection | v2 | Tech Lead |
| MCP `get_feature_pack` | Agent reads pack at session start via MCP tool call | v2 | Developer |
| MCP `search_context_packs` | Agent searches past sessions by natural language query | v2 | Developer |
| Pack activation / draft state | Packs are drafts until explicitly activated by tech lead | v2 | Tech Lead |
| Pack versioning | Version increments on content change; old versions retained | v2 | Tech Lead |

---

## Domain 4: Context Pack Assembly

Converts a completed session into a searchable, structured memory record.

| Feature | Description | Status | Persona |
|---|---|---|---|
| Tier 1 assembly | Load run events → build basic content → save context pack | v2 | System |
| Tier 2 (Semantic Diff) | AST-level diff via tree-sitter: API surface changes, new modules, test changes | v2 | System |
| Tier 3 (LLM enrichment) | Ollama/Claude/Gemini summary: narrative, breaking changes, key decisions, risk level | v2 | System |
| Three-tier degradation | Tier 3 failure → Tier 2 data survives. Tier 2 failure → Tier 1 survives. Always saved. | v2 | System |
| Semantic embedding | all-MiniLM-L6-v2 (384-dim) embedded at pack save; stored in sqlite-vec or pgvector | v2 | System |
| Context pack search | KNN semantic search over pack embeddings via NL query | v2 | Developer |

---

## Domain 5: Graphify Integration

Auto-generates architectural knowledge from static codebase analysis.

| Feature | Description | Status | Persona |
|---|---|---|---|
| CLI: `contextos graphify analyze` | Invokes Graphify CLI, uploads graph, shows god nodes + community summary | v2 | Tech Lead |
| Graph storage (`/api/graphify/analyze`) | Stores dependency graph, detects god nodes (top-20 by degree) | v2 | System |
| Feature pack draft generation (`/api/graphify/import`) | Creates one draft feature pack per detected Graphify community | v2 | Tech Lead |
| Knowledge graph edges | Links feature packs → source files via `knowledge_edges` table | v2 | System |
| Graphify graph visualization | Interactive vis-network graph at `/dashboard/[project]/graph` | v2 | Tech Lead |
| Pack update on re-import | Community hash diff: skip unchanged, update changed, mark stale removed | v2 | System |

---

## Domain 6: Knowledge Graph

Polymorphic graph of relationships between system entities.

| Feature | Description | Status | Persona |
|---|---|---|---|
| `knowledge_edges` table | (sourceType, sourceId) → (targetType, targetId) with edgeType | v2 | System |
| File ↔ Pack edges | "which packs touch this file?" via knowledge_edges JOIN | v2 | Tech Lead |
| Graph visualization | Interactive node graph in web dashboard | v2 | Tech Lead |

---

## Domain 7: GitHub Governance

Integrates with repository structure for team-level controls.

| Feature | Description | Status | Persona |
|---|---|---|---|
| GitHub App Auth | OAuth 2.0 3LO; access token stored per org | v2 | Tech Lead |
| CODEOWNERS parsing | Reads CODEOWNERS file, maps file paths to owning teams | v2 | Tech Lead |
| Branch Protection Rulesets | Read and display active branch protection rules per repo | v2 | Tech Lead |
| Repository graph index | Index of repo files → owners for policy enrichment | v2 | System |
| Jira integration | OAuth 2.0, REST API v3, ADF format, webhook HMAC verification | v2 | Tech Lead |

---

## Domain 8: Web Dashboard

The UI surface for humans (not agents).

| Feature | Description | Status | Persona |
|---|---|---|---|
| Runs view | Timeline of agent sessions with event counts and status | v2 | Both |
| Run detail view | Full tool-use event trace with live SSE streaming | v2 | Developer |
| Context packs view | List + search of all assembled context packs | v2 | Both |
| Feature packs view | Manage, author, and activate feature packs | v2 | Tech Lead |
| Graph view | Interactive dependency graph (Graphify output) | v2 | Tech Lead |
| Policy view | Create, edit, and review policy rules + decision log | v2 | Tech Lead |
| Dead-letter queue panel | View failed jobs (team mode) | v2 | Tech Lead |

---

## Domain 9: Infrastructure

| Feature | Description | Status |
|---|---|---|
| Solo mode: SQLite WAL | Single-file DB at `~/.contextos/data.db`; WAL for concurrent R/W | v2 |
| Team mode: Postgres + pgvector | Supabase-managed, Drizzle ORM, Supavisor connection pooling | v2 |
| In-process worker queue (solo) | SQLite-backed job queue; 500ms poll interval | v2 |
| BullMQ + Upstash Redis (team) | Cloud queue; same processor functions as solo | v2 |
| Sync Daemon | Pushes `synced_at IS NULL` records to cloud every 30s with exponential backoff | v2 |
| Clerk JWT auth (team) | Three-mode middleware: bypass / local secret / full JWT | v2 |
| Turborepo monorepo | Shared packages: `@contextos/shared`, `@contextos/db` | v2 |
| Biome linting | Lint + format across all packages | v2 |
| Graphify CLI integration | External subprocess orchestration | v2 |