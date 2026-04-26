# UX Principles

## Purpose
Defines the governing rules for how ContextOS feels to use. These principles are consulted whenever a layout, interaction, or information architecture decision is unclear.

---

## Principles

### 1. The Developer Should Rarely Need the UI
Most of ContextOS works silently: hooks are intercepted, events are recorded, context packs are assembled — all without the developer opening a browser. The UI is for **review, configuration, and insight**, not for daily operational use.

A developer who uses ContextOS heavily and opens the web app once a week is using it correctly.

> Design implication: Don't design for frequent daily use. Design for high-value, occasional visits.

---

### 2. The Tech Lead Is the Primary UI User
The web dashboard is primarily the tech lead's tool: authoring feature packs, writing policies, reviewing audit logs, exploring the codebase graph. Design decisions should optimize for this persona's workflows.

Developers use the dashboard when reviewing past sessions or searching context packs. They're guests in the tech lead's space.

> Design implication: Lead with governance and configuration surfaces. Make review and search fast.

---

### 3. Progressive Disclosure
The most common actions are immediately visible. Advanced configuration is accessible but not front-and-center. A developer browsing their runs does not need to see Jira webhook configuration.

Every screen has a clear primary action. Secondary and tertiary actions are discoverable but not competing for attention.

> Design implication: Use panels, drawers, and modals to reveal complexity on demand.

---

### 4. Data Density Without Clutter
ContextOS surfaces a lot of structured data: events, timestamps, file paths, policy decisions, diff stats. The UI should be able to display this without feeling like a data dump.

Draw from Linear's approach: tight typography, monospace for code and paths, subtle color coding for status, no decorative elements.

> Design implication: Use monospace for all file paths, event names, and IDs. Color signals status, never decoration.

---

### 5. Status Is Always Visible
A developer should always be able to tell: Is ContextOS running? Is the agent session active? Did the last context pack assemble successfully? Did a policy rule fire?

System state should be surfaced at the appropriate level — not buried in logs.

> Design implication: Status indicators live in the sidebar, not behind a settings page.

---

### 6. Errors Are Informative, Not Alarming
When something fails (a pack assembly fails at Tier 3, a job lands in the dead-letter queue, a policy rule is misconfigured), the UI tells the user what happened and what to do next. No red banners that say "Error."

The system is designed to degrade gracefully. The UI should reflect that — not panic when Tier 3 enrichment is unavailable.

> Design implication: Write error copy in plain language. Include the next action in the message.

---

## Do / Don't

**Do**
- Design with real data. Empty states are a product edge case, not a primary design state.
- Test interactions with keyboard navigation — many ContextOS users are keyboard-first developers.

**Don't**
- Add empty illustrations, mascots, or "onboarding gamification" to a tool this technical.
- Use tooltips as a substitute for clear labeling.
- Add confirmation dialogs for reversible actions (policy activation is not irreversible — drafts exist).