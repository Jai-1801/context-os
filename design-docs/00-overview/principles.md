# Principles

## Purpose
The six non-negotiable design principles that govern every technical and UX decision in ContextOS. When a decision is unclear, these principles break the tie.

---

## The Six Principles

### 1. Never Block the Agent
Every error path defaults to **allow / continue**. If the policy engine crashes, the agent proceeds. If the database is down, the agent proceeds. If a rule evaluation times out, the agent proceeds.

The only intentional block is an **explicit policy deny**. Everything else is allow.

> This is the most important single principle in ContextOS. Violating it turns ContextOS from a governance layer into a failure mode.

---

### 2. Respond First, Record Second
Hook responses are returned to the agent **before** any database write. Writes happen asynchronously via a queue. The agent never waits for persistence.

DB writes are never in the critical path of a hook response.

---

### 3. Make Every Write Idempotent
Retries, crashes, and replays must produce identical state. Every record carries a deterministic idempotency key. Re-sending the same payload is always safe.

This enables at-least-once delivery + idempotency keys = exactly-once records.

---

### 4. Type Safety from Schema to Wire
Drizzle schema → Drizzle types. Zod schemas → TypeScript types. No manually maintained interfaces. No `any`.

The schema is the canonical source of truth. If it's not in the schema, it doesn't exist.

---

### 5. Mode Is a Storage Adapter, Not a Code Fork
Solo and team modes share **all service logic**. The only difference is the storage adapter returned by `createDb()`. `if (mode === 'solo')` never appears in business code.

Adding team mode is a config change, not a rewrite.

---

### 6. Normalize at the Boundary, Not at the Core
Each agent (Claude Code, Windsurf) has its own hook payload shape. These are translated to the internal `HookEvent` type exactly once, at ingress. Everything downstream is agent-agnostic.

Adding a new agent requires: one new adapter function + one new shell script. Zero changes to business logic.

---

## Hierarchy

When principles conflict, earlier ones win:

1. Never block the agent
2. Respond first, record second
3. Make every write idempotent
4. Type safety from schema to wire
5. Mode is a storage adapter
6. Normalize at the boundary

---

## Do / Don't

**Do**
- Reference these principles explicitly in code review when a pattern deviates from them.
- Write the principle number in PR comments: "This violates P1 — any error path must default to allow."

**Don't**
- Add a new principle without removing or merging an existing one. Six is already a lot to hold.
- Treat these as aspirational. They are hard constraints.
