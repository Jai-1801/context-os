# Problem Statement

## Purpose
Defines the exact problems ContextOS solves, grounded in how AI coding agents actually behave today. This is the "why" behind every product decision.

---

## The Core Problem: Agents Are Amnesiac

AI coding agents are powerful but stateless. Every session starts from zero. The agent doesn't know:

- What architectural decisions were made last sprint
- Which files are owned by which team or domain
- Why the current abstraction exists the way it does
- What the agent did in the last session — or what broke
- Which actions the team has explicitly said not to take

This isn't a model limitation. It's a context delivery problem. The information exists — in PRs, in Notion, in Slack threads, in people's heads — but there's no structured path from that information to the agent at the moment it matters.

---

## The Secondary Problem: No Governance Layer

Enterprise teams have compliance, audit, and access control requirements. Current AI coding agents have no native answer for:

- **Auditability**: What did the agent do in this session? What files did it write?
- **Policy enforcement**: Can we prevent the agent from touching `src/payments/` without a policy check?
- **Access boundaries**: Can we scope what context different developers' agents receive?
- **Drift detection**: Is the agent following architectural patterns or subtly breaking them?

Teams either live with no controls, or they build ad-hoc scripts. Neither is sustainable.

---

## The Third Problem: Codebase Understanding Takes Too Long

A developer joins a new project. Their agent has no idea how the codebase is structured. There's no machine-readable map of:

- Which modules exist and what they own
- Which symbols are architectural hubs (high-dependency "god nodes")
- Which files belong to which logical domain
- How features relate to each other

Onboarding currently means spending days reading code before an agent can be trusted to work in a new area.

---

## How ContextOS Solves Each Problem

### Problem 1: Agent Amnesia → Feature Packs + Context Packs

**Feature packs** are named, versioned bundles of architectural context. A tech lead writes a feature pack for the auth module: what it does, which files it owns, what patterns it follows, what rules apply. The agent reads this pack at session start via MCP and begins with understanding.

**Context packs** are structured records of past agent sessions. They include tool-use traces, AST-level diffs, LLM summaries, and semantic embeddings. The agent can retrieve the three most relevant past sessions and start a new session with institutional memory.

### Problem 2: No Governance → Hooks + Policy Engine

ContextOS intercepts every agent hook event (PreToolUse, PostToolUse, SessionStart, SessionEnd). Policy rules are evaluated at PreToolUse. If a rule fires — for example, "deny any write to `src/billing/` without a matching context pack" — the agent is blocked before the action executes.

All policy decisions are logged as immutable records, creating a full audit trail.

### Problem 3: Codebase Opacity → Graphify Integration

ContextOS integrates with Graphify, a static analysis CLI that parses a codebase and outputs a dependency graph with community detection. ContextOS imports this graph and auto-generates feature pack drafts — one per detected community (logical module). Tech leads review and activate the drafts. Agents can then understand the codebase structure before touching any file.

---

## Do / Don't

**Do**
- Frame problems in terms of what agents cannot do today without ContextOS.
- Be specific. "Context loss" is vague. "The agent doesn't know the auth system uses a three-layer middleware pattern because no one told it" is specific.

**Don't**
- Overstate the automation. Graphify packs require tech lead review before activation.
- Present ContextOS as a security product. It is a governance and memory layer.