# Tables (List Rows)

## Purpose
Defines the table and list-row component used throughout ContextOS for displaying structured data: runs, events, policies, context packs.

---

## Principles
- Tables are the primary data display component. ContextOS is data-dense and table-shaped.
- Rows are scannable: the most important information is on the left.
- File paths and IDs are always monospace.
- Color signals status — never decoration.
- Sorting and filtering live above the table, not inside it.

---

## Structure

```
┌──────────────────────────────────────────────────────────────┐
│  [Filter bar / search]                    [Sort dropdown]    │
├──────────────────────────────────────────────────────────────┤
│  [Column headers — optional]                                 │
├──────────────────────────────────────────────────────────────┤
│  [Row]                                                       │
│  [Row — hover state]                                         │
│  [Row]                                                       │
│  ...                                                         │
└──────────────────────────────────────────────────────────────┘
```

Column headers are optional. Use them when column meaning isn't obvious from content alone.

---

## Row Anatomy

All rows follow the same spatial logic: status/phase left, primary label, secondary metadata, timestamp right.

**Run row:**
```
[Agent icon 16px]  [Session ID — mono sm]  [Developer]  [Event count]  [Pack badge]  [Timestamp]
```

**Event row (run detail):**
```
[Phase badge]  [Tool name — mono]  [File path — mono, muted]           [Timestamp — mono sm]
```

**Policy rule row:**
```
[Priority #]  [Rule name]  [Pattern — mono]  [Effect badge]  [Last triggered]  [Status dot]
```

**Context pack row:**
```
[Risk badge]  [Summary excerpt (1 line)]  [Tier badge]  [Developer]  [Date — sm]
```

---

## Row States

| State | Visual |
|---|---|
| Default | Transparent background, bottom border: `--color-border-subtle` |
| Hover | Background: `--color-bg-overlay` |
| Selected (if applicable) | Background: `--color-brand-muted`, border-left: 2px `--color-brand` |
| Disabled | 60% opacity, cursor: default |

---

## Badges

Badges are pill-shaped, outlined, used for status/phase/effect.

```css
.badge {
  font-size: var(--text-xs);
  font-weight: 500;
  padding: 2px 8px;
  border-radius: var(--radius-full);
  border: 1px solid currentColor;
}
```

| Badge | Color | Use |
|---|---|---|
| PreToolUse | `--color-status-info` (blue) | Hook phase |
| PostToolUse | `--color-status-neutral` (grey) | Hook phase |
| SessionStart | `--color-status-success` (green) | Hook phase |
| SessionEnd | `--color-status-neutral` (grey) | Hook phase |
| Allow | `--color-status-success` | Policy decision |
| Deny | `--color-status-error` | Policy decision |
| Active | `--color-status-success` | Pack/rule status |
| Draft | `--color-status-warning` | Pack status |
| Stale | `--color-status-neutral` | Pack status |
| Tier 1 | grey | Context pack enrichment |
| Tier 2 | blue | Context pack enrichment |
| Tier 3 | green | Context pack enrichment |
| Low risk | green | LLM risk assessment |
| Medium risk | amber | LLM risk assessment |
| High risk | red | LLM risk assessment |

---

## File Paths

All file paths are displayed in monospace at 12px, with `--color-text-code` color. Long paths are truncated from the left (showing the filename end, not the directory start):

```
...middleware/auth.ts   (not /home/dev/myapp/src/middleware/auth.ts)
```

Hovering over a truncated path shows a tooltip with the full path.

---

## Empty States

When a table has no data:

```
┌──────────────────────────────────────────────┐
│                                              │
│   [Icon — 24px, muted]                       │
│   No runs yet                                │
│   Start an agent session to see runs here.  │
│                                              │
└──────────────────────────────────────────────┘
```

Empty state copy is specific: explain what the user should do to see data, not just "no data found."

---

## Pagination / Loading

ContextOS tables use **virtual scroll or cursor-based pagination** — not numbered pages.

- Load 50 rows initially
- Scroll to bottom → load next 50
- Loading indicator: spinner row at the bottom while fetching

At 1–10 developers, most tables will have < 500 rows. Virtual scroll is rarely needed in practice.

---

## Row Actions

Actions on individual rows appear on hover (right side of row):

```
[Row content]                               [hover] [Edit icon] [Copy icon]
```

For destructive row actions (delete policy rule): clicking opens an inline confirmation strip below the row, not a modal.

---

## Do / Don't

**Do**
- Keep the most important content leftmost in the row.
- Use monospace for anything that looks like code: file paths, IDs, session IDs, tool names.
- Show timestamps consistently: relative time ("3 hours ago") for recent items, absolute date for older items. Threshold: 7 days.

**Don't**
- Add column resizing. Fixed-width columns are fine at 1–10 devs.
- Put action buttons in every row by default — show them only on hover.
- Show more than 2 badge types per row. If a row needs more status signals, reconsider the design.