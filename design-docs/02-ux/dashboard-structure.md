# Layout System

## Purpose
Defines the spatial structure of ContextOS pages: the panel system, layout zones, and rules for how content fills the screen.

---

## Principles
- The layout is a tool, not a design statement. It creates predictability, not visual interest.
- Panels open over existing content — they don't push it aside.
- Every screen has a clear main content zone. Nothing competes with it.

---

## Base Layout

All authenticated pages follow this structure:

```
┌────────────────────────────────────────────────────────┐
│  [Sidebar 240px]  │  [Main Content — flex 1]           │
│                   │                                     │
│  Always visible   │  Page-specific content              │
│  Never scrolls    │  Has its own scroll context         │
│                   │                                     │
└────────────────────────────────────────────────────────┘
```

The sidebar is fixed width (240px) and does not scroll with page content.

The main content area fills the remaining width. It has its own vertical scroll. Header stays pinned at the top of the main area.

---

## Page Header

Every main content page has a header zone at the top:

```
┌──────────────────────────────────────────────────────┐
│  [Page title]                    [Primary action btn] │
│  [Subtitle / count / status]                         │
├──────────────────────────────────────────────────────┤
│  [Filter bar / search if applicable]                 │
└──────────────────────────────────────────────────────┘
```

- Title: 20px, semibold
- Subtitle: 13px, muted — used for record counts ("48 runs") or mode status ("Solo mode")
- Primary action: always top-right (e.g., "New Feature Pack", "Run Analysis")

---

## Content Zones

### List View (Runs, Context Packs, Feature Packs, Policies)

```
Header
───────────────────────────────────
[Filter / sort bar]
───────────────────────────────────
[Row]
[Row]
[Row]
...
```

Rows are full-width. No card grid layout — ContextOS content is list-shaped, not grid-shaped. Clicking a row navigates to the detail route.

---

### Detail View (Run, Context Pack, Feature Pack)

```
Header (title + breadcrumb)
─────────────────────────────────────────────────────────
│  Left panel (main content, ~65%)  │  Right panel (35%) │
│                                   │                    │
│  Primary data: event log,         │  Metadata, stats,  │
│  content, diff view               │  related records   │
│                                   │                    │
─────────────────────────────────────────────────────────
```

Right panel is used for metadata, not decoration. If there's nothing useful to show there, collapse it — don't fill it with empty space.

---

### Graph View

Full-bleed. No sidebar panel. The vis-network graph occupies the entire main content zone.

```
Header (title + controls)
─────────────────────────────────
[Graph canvas — full height]
```

Graph controls (zoom, filter by community, toggle god nodes) float as a small control panel over the bottom-left of the canvas.

---

### Settings View

Two-column form layout:

```
[Section label]     [Form fields — right side]
[Section label]     [Form fields — right side]
```

Section labels are sticky on the left. Form fields scroll on the right. This is standard settings page pattern (similar to GitHub settings, Linear settings).

---

## Panels and Drawers

Used for:
- System health status (opened from sidebar status indicator)
- Dead-letter job detail (team mode)
- Pack inheritance preview
- Jira webhook configuration

**Rules:**
- Panels slide in from the right at 420px width.
- They overlay content — they do not push the layout.
- Closing a panel returns focus to the element that opened it.
- Panels never nest. Only one panel open at a time.

---

## Responsive Behavior

ContextOS is a desktop-first developer tool. Mobile layout is not a design priority.

Minimum supported width: 1024px.

Below 1024px: the app renders with a "best effort" layout — the sidebar may collapse and some multi-column layouts may stack. No breakpoint-specific designs are produced for sub-1024px.

---

## Spacing Scale

All spacing uses multiples of 4px:

| Token | Value | Use |
|---|---|---|
| `spacing-1` | 4px | Inline gaps (icon + label) |
| `spacing-2` | 8px | Compact row padding |
| `spacing-3` | 12px | Default element gap |
| `spacing-4` | 16px | Section padding, card padding |
| `spacing-6` | 24px | Between content sections |
| `spacing-8` | 32px | Page-level section separation |
| `spacing-12` | 48px | Top-level page padding |

---

## Do / Don't

**Do**
- Use the two-panel detail layout consistently across Runs, Context Packs, and Feature Packs.
- Keep the graph view full-bleed — it needs every pixel.

**Don't**
- Add card grids for list data. Tables/rows are correct for structured data.
- Open modals for navigable content. Give it a URL.
- Use variable sidebar widths. 240px is the standard.