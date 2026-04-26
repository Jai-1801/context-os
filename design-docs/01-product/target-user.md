# Target Users

## Purpose
Defines exactly who uses ContextOS, what they care about, and what success looks like for each persona.

---

## Design Target: 1–10 Developers

ContextOS is designed for small, high-output engineering teams. Not for enterprises with dedicated DevOps. Not for solo hobbyist developers. The sweet spot is a team of 2–8 engineers who are already using AI coding agents daily and feeling the pain of context loss and lack of governance.

The architecture is explicitly sized for this: single-region deploys, no CDN, SQLite as the default store, no on-call rotation assumed.

---

## Persona 1: The Developer (Primary)

**Who they are:** An individual contributor using Claude Code or Windsurf as their primary coding workflow. They run agent sessions for hours at a time.

**What they want:**
- Their agent to know relevant context before they type a word
- Not to be interrupted by governance rules they didn't write
- A clear view of what the agent did in the last session
- Semantic search across past sessions: "find the session where I refactored the token middleware"

**What they do in ContextOS:**
- Their agent automatically reads feature packs via MCP (they don't directly interact with this)
- They view the run dashboard to see recent sessions and tool-use events
- They search context packs when picking up a task that was started in a previous session
- In solo mode, they may never open the web app at all — ContextOS just runs

**Success for them:** Zero friction. ContextOS helps the agent and stays out of the way.

---

## Persona 2: The Tech Lead (Secondary)

**Who they are:** The architect or senior developer responsible for the codebase's structure, boundaries, and patterns. Often the person who says "we don't touch the payments module without a review."

**What they want:**
- To encode their architectural decisions in a format agents actually consume
- To enforce boundaries without relying on code review to catch violations
- A clear picture of what every developer's agent has done this week
- To be able to generate a structural understanding of the codebase quickly

**What they do in ContextOS:**
- Creates and maintains feature packs (architectural context for each module)
- Writes and activates policy rules (what agents can and can't do in which file paths)
- Runs Graphify analysis to auto-generate feature pack drafts from the codebase graph
- Reviews the policy decision log and audit trail
- Manages GitHub governance rules (CODEOWNERS, branch protection)

**Success for them:** Architectural decisions are machine-readable and enforced. Not just documented.

---

## Persona 3: The Onboarding Developer (Edge Case, High Value)

**Who they are:** A developer in their first week on a new codebase, using an AI agent to explore and contribute.

**What they want:**
- To understand the codebase structure quickly
- For their agent to not accidentally break things they don't know about
- Context from previous sessions they weren't part of

**What they get from ContextOS:**
- Feature packs give the agent an architectural map of the codebase before any file is touched
- Policy rules prevent the agent from making changes in sensitive modules they shouldn't touch yet
- Context pack search lets them see what work has been done in relevant areas

**Success for them:** Their agent is useful on day one instead of day ten.

---

## Non-Users

These are users ContextOS is **not** designed for:

- **Enterprise security teams** — ContextOS is governance, not SIEM. It doesn't replace audit logging infrastructure.
- **Product managers** — There's no analytics, usage charts, or team performance metrics.
- **Developers not using AI coding agents** — ContextOS has no value without Claude Code or Windsurf.
- **Open-source contributors managing 50+ contributors** — The sync conflict strategy assumes a small team with a single writer for governance documents.

---

## Do / Don't

**Do**
- Design every UI screen by asking: "Is this for the developer, the tech lead, or both?"
- Keep solo mode invisible to the developer persona. If they have to configure it, it's too complex.

**Don't**
- Build features for the enterprise security persona. That's scope creep.
- Assume all users are tech leads. Most daily usage is the developer persona who just wants their agent to work better.