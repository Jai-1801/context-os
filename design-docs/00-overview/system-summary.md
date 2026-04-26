# System Summary

## Purpose
A single-page orientation map for ContextOS. Read this first. Everything else in the design-docs folder expands on one section of this page.

---

## The 30-Second Explanation

ContextOS runs alongside AI coding agents on a developer's machine. Every time an agent reads a file, writes code, or runs a command, ContextOS sees it first. It checks the action against team-defined governance rules, records the event, and assembles the session into a structured context pack when the session ends.

Context packs are searchable, versioned session memories. The next agent session can retrieve relevant packs and start with architectural context already loaded.

---

## Two Modes

| | Solo Mode | Team Mode |
|---|---|---|
| **Where it runs** | Fully local | Local services + cloud |
| **Database** | SQLite WAL (`~/.contextos/data.db`) | SQLite locally + Postgres in cloud |
| **Queue** | In-process SQLite worker | BullMQ + Upstash Redis |
| **Auth** | None | Clerk JWT |
| **Vector search** | sqlite-vec (KNN) | pgvector (HNSW) |
| **Sync** | — | REST batch every 30s |
| **Setup** | `pnpm build && contextos start` | `contextos team login` |

Same codebase. Same service logic. Different storage adapter.

---

## Services

| Service | What it does | Port |
|---|---|---|
| MCP Server | Reads feature packs for agents (stdio + HTTP) | 3100 |
| Hooks Bridge | Receives and evaluates hook events from agents | 3101 |
| Web App | Dashboard for runs, context packs, graph, policies | 3000 |
| Semantic Diff | AST-level diff analysis (Python / FastAPI) | 3201 |
| NL Assembly | Natural language context pack assembly (Python / FastAPI) | 3200 |
| Sync Daemon | Pushes local SQLite records to cloud Postgres | — |

---

## Core Data Flow

```
Agent runs a tool
  → Hooks Bridge receives PreToolUse
  → Check policy rules (cache → DB)
  → Return allow/deny to agent immediately
  → Enqueue event (async)
  → Worker persists event to SQLite/Postgres

Session ends
  → Hooks Bridge receives SessionEnd
  → Trigger context pack assembly job
  → Tier 1: Load all run events → build content
  → Tier 2: Semantic Diff analyzes AST changes
  → Tier 3: LLM enriches with summary + risk
  → Context pack stored, embedded, searchable
```

---

## Key Concepts

**Feature Packs** — Named, versioned bundles of architectural context that agents read at session start. Created manually by tech leads or auto-generated from Graphify codebase analysis.

**Context Packs** — Immutable records of a completed agent session. Contains tool-use events, AST diffs, LLM summary, and semantic embedding.

**Policy Rules** — Team-defined governance constraints. Evaluated at PreToolUse. Can block or allow agent actions based on file patterns, tool types, or custom logic.

**Hooks Bridge** — The ingress point for all agent hook events. Normalizes Claude Code and Windsurf payloads to a unified `HookEvent` type.

**Graphify** — External CLI (not built by ContextOS) that analyzes a codebase and outputs a dependency graph. ContextOS imports this graph to auto-generate feature pack drafts.

---

## What ContextOS Owns vs. Consumes

**ContextOS owns:**
- Hook event normalization and policy evaluation
- Context pack assembly and semantic search
- Feature pack management and inheritance
- The knowledge graph (files ↔ packs ↔ decisions)
- The web dashboard

**ContextOS consumes:**
- Claude Code hooks API (agent, external)
- Windsurf Cascade hooks (agent, external)
- Graphify CLI output (static analysis, external)
- Ollama / Claude / Gemini for LLM enrichment (optional, external)
- Clerk for auth in team mode (external)

---

## Where to Go Next

| Topic | File |
|---|---|
| Why this product exists | `01-product/problem-statement.md` |
| UX structure and navigation | `02-ux/navigation.md` |
| UI colors, tokens, typography | `03-ui-system/tokens.md` |
| Full architecture detail | `04-architecture/system-architecture.md` |
| Data flows end-to-end | `05-flows/` |
| Component specs | `06-components/` |
| API and dev handoff | `10-dev-handoff/api-mapping.md` |

