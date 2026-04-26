# Navigation

## Purpose
Defines the navigation structure, routing logic, sidebar hierarchy, and rules for how users move through ContextOS.

---

## Principles
- Navigation reflects the product's primary use cases, not the database schema.
- Every section is reachable in ≤2 clicks from any other section.
- Active state is always clear. The user never wonders "where am I?"
- Keyboard navigation is first-class.

---

## Top-Level Structure

```
/dashboard/[projectSlug]/
  ├── runs/                  → Agent session timeline
  │   └── [runId]/           → Run detail + live event stream
  ├── packs/                 → Context packs (assembled sessions)
  │   └── [packId]/          → Pack detail
  ├── feature-packs/         → Feature pack management
  │   ├── [packSlug]/        → Pack edit / detail
  │   └── new/               → Create new pack
  ├── graph/                 → Graphify dependency graph visualization
  ├── policies/              → Policy rule management
  │   └── [policyId]/        → Rule edit
  └── settings/              → Project settings, integrations
      ├── github/
      └── jira/
```

Top-level project selector lives in the sidebar header. Switching projects changes the `[projectSlug]` prefix — all navigation context resets.

---

## Sidebar Structure

The sidebar is always visible. It is the primary navigation element. It does not collapse to icons-only mode — labels are always visible.

```
[ContextOS logo] [Project selector ▾]

─── Main ──────────────────────────
  ○ Runs
  ○ Context Packs
  ○ Feature Packs
  ○ Graph

─── Governance ────────────────────
  ○ Policies
  ○ GitHub
  ○ Jira

─── System ────────────────────────
  ○ Settings
  ○ Status indicator  [● running]
```

**Rules:**
- Maximum 6 items per section group.
- Section group labels are uppercase, 11px, muted — not clickable.
- Active item: blue left accent bar, slightly elevated background.
- Hover state: subtle background shift, no color change.

---

## Sidebar Status Indicator

The status indicator lives at the bottom of the sidebar. It shows:

- **Running** (green dot): Hooks Bridge is receiving events, local services up
- **Partial** (amber dot): Some services unavailable (e.g., Semantic Diff unreachable)
- **Offline** (red dot): Hooks Bridge not responding
- **Cloud disconnected** (grey dot, team mode): Sync Daemon cannot reach cloud

Clicking the indicator opens a system health drawer showing per-service status.

---

## Command Palette

Accessible via `Cmd+K` (Mac) / `Ctrl+K` (Windows/Linux) from anywhere in the app.

**Supports:**
- Navigation: "Go to runs", "Open graph", "Settings > GitHub"
- Actions: "New feature pack", "Run Graphify analysis"
- Search: "Search context packs: [query]" → runs semantic search inline

Command palette is the fastest path for power users. Navigation via sidebar is for orientation.

---

## Breadcrumbs

Used on detail pages only (not on top-level list views):

```
Runs / session-2026-04-22-14h30 / PreToolUse event #47
```

Breadcrumbs are text links, not full navigation. They allow backtracking without using the browser back button.

---

## Project Selector

Located at the top of the sidebar. Shows the current project name + slug.

Clicking opens a popover with:
- List of all projects the user has access to
- Search field (for users with many projects — rare at 1–10 devs, but possible)
- "New project" action

Switching project navigates to `/dashboard/[newProjectSlug]/runs`.

---

## URL Patterns

| Screen | URL |
|---|---|
| Default redirect | `/dashboard/[firstProject]/runs` |
| Runs list | `/dashboard/[project]/runs` |
| Run detail | `/dashboard/[project]/runs/[runId]` |
| Context packs | `/dashboard/[project]/packs` |
| Context pack detail | `/dashboard/[project]/packs/[packId]` |
| Feature packs | `/dashboard/[project]/feature-packs` |
| Feature pack edit | `/dashboard/[project]/feature-packs/[slug]` |
| Graph | `/dashboard/[project]/graph` |
| Policies | `/dashboard/[project]/policies` |
| GitHub settings | `/dashboard/[project]/settings/github` |
| Jira settings | `/dashboard/[project]/settings/jira` |

---

## Do / Don't

**Do**
- Keep the active route visually distinct (left accent bar + background).
- Make the command palette the first place to look for any action.
- Use URL slugs that are human-readable (`auth-module`, not `cm_7f9dk2`).

**Don't**
- Add modal navigation (navigating inside a modal instead of to a route). Detail pages have their own URLs.
- Show more than 6 items per sidebar section — split into a new section instead.
- Use tabs within tabs. One level of tabs maximum per screen.