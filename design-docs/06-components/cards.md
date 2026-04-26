# Cards

## Purpose
Defines the card component variants and their usage in ContextOS. Cards are used for summary displays and feature pack editing — not for list rows.

---

## Principles
- Use cards for content that benefits from spatial grouping, not for list data.
- Cards are static containers — they don't respond to hover unless they're clickable.
- Clickable cards navigate to a route — they're not for in-place expansion.

---

## When to Use Cards vs. Rows

**Use rows (table-style list):** Runs view, Context Packs list, Policy rules list, Run events log  
**Use cards:** Feature pack metadata panel, Context pack summary panel, System health panel, Graphify community summary

The distinguishing factor: if the content has labeled fields with structured metadata (name, status, version), it's a card. If it's a repeated data record in a list, it's a row.

---

## Variants

### Default Card

A container with surface background, subtle border, and padding.

```css
.card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-lg);
  padding: var(--space-4);
}
```

Used for: metadata panels, stat summaries, detail page right-column content

---

### Elevated Card

For content that needs more visual prominence (modals, selected state).

```css
.card-elevated {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-4);
}
```

Used for: active/selected state in pack lists, system status drawer

---

### Status Card

A card with a colored left border indicating status.

```css
.card-status {
  border-left: 3px solid [status-color];
}
```

Status colors: success (green), warning (amber), error (red), neutral (grey)

Used for: dead-letter job display, policy violation summary, degraded service status

---

### Feature Pack Card

Used specifically in the feature packs list view. Slightly wider padding, includes a status indicator.

Structure:
```
┌──────────────────────────────────────┐
│  [Status dot]  Pack Name       v2.1  │
│  auth-module                         │
│                                      │
│  Key hubs: authMiddleware, db.ts     │
│  14 files · 68 symbols               │
│                              [Edit]  │
└──────────────────────────────────────┘
```

Fields:
- Status dot (active: green, draft: amber, stale: grey)
- Pack name (text-md, semibold)
- Slug (text-sm, mono, muted)
- Description excerpt (text-sm, 1 line max, truncated)
- Metadata line (file count, symbol count if Graphify-sourced)
- Source badge (Authored / Graphify)
- Version (text-xs, muted, top-right)
- Edit button (icon button, appears on hover)

---

## Card Anatomy

```
[Card header — optional]
  Title (text-md, semibold)
  Subtitle / count (text-sm, muted)

[Card body]
  Main content

[Card footer — optional]
  Action buttons (ghost sm) aligned right
```

Header and footer are optional. Many cards have only a body.

---

## States

| State | Description |
|---|---|
| Default | Static card, no interaction |
| Clickable | Pointer cursor, hover background shift `--color-bg-overlay` |
| Selected | `border-color: --color-brand`, slight background: `--color-brand-muted` |
| Loading | Content replaced by skeleton shimmer |

---

## Skeleton Loading

When card content is loading, replace content with shimmer placeholders:

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-bg-elevated) 25%,
    var(--color-bg-overlay) 50%,
    var(--color-bg-elevated) 75%
  );
  background-size: 400% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}
```

Never show empty cards or "N/A" placeholders while data is loading. Use skeletons.

---

## Do / Don't

**Do**
- Use the status card variant when a card needs to communicate urgency (dead-letter, policy violation).
- Keep card content to 4–6 fields maximum. If there are more, it needs its own detail page.

**Don't**
- Use cards for list data (runs, events, policy decisions) — use rows.
- Make every card clickable. Only make a card clickable if it navigates somewhere. Cards that expand in-place should use a drawer instead.