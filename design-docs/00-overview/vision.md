# Vision

## Purpose
Defines what ContextOS is, why it exists, and the north star it builds toward.

## Principles
- Be precise. No marketing language.
- Every word should help a new developer understand the product's reason for existing.
- If it can't be said plainly, it isn't understood well enough.

---

## What Is ContextOS?

ContextOS is a **local-first developer operating layer** that wraps AI coding agents (Claude Code, Windsurf) and gives engineering teams control over what those agents see, do, and remember.

It intercepts every agent tool call in real time, evaluates it against team-defined policies, records it as a structured audit event, and assembles those events into **context packs** — rich, searchable session records that carry the decisions, diffs, and intent from one coding session into the next.

---

## Why It Exists

AI coding agents have a fundamental memory problem. Each session starts blank. The agent doesn't know:
- What the team decided last week
- Which modules are off-limits
- Why the auth system is shaped the way it is
- What broke in the last refactor

ContextOS solves this by giving agents a **structured memory layer** — not RAG over a pile of markdown files, but typed context packs with semantic search, policy governance, and graph-level architectural awareness.

---

## The North Star

> A developer opens their IDE. Their AI agent already knows the relevant architectural decisions, the file ownership boundaries, the active governance rules for this project, and the last three sessions of context — before writing a single line of code.

This is the state ContextOS is building toward.

---

## What ContextOS Is Not

- **Not a general AI product.** It is infrastructure for developer teams using AI coding agents.
- **Not a SaaS dashboard.** Solo mode runs entirely on the developer's machine with zero external dependencies.
- **Not a conversation interface.** It operates at the hook level — between the agent and the file system.
- **Not a monitoring product.** The audit trail is a side effect of governance, not the primary value.

---

## Do / Don't

**Do**
- Talk about ContextOS in terms of what developers gain: control, memory, governance, continuity.
- Ground every feature in a real problem agents currently cannot solve.

**Don't**
- Use the word "platform" to describe ContextOS.
- Promise real-time collaboration at scale — the design target is 1–10 developers.
- Position it as a replacement for code review or security tooling.
