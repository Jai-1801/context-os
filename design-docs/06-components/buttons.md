# Buttons

## Purpose
Defines all button variants, states, sizes, and usage rules for ContextOS.

---

## Principles
- One primary button per screen region. Multiple primary buttons = no primary button.
- Labels are verb phrases: "Activate Pack", "Create Policy", "Run Analysis".
- Destructive actions get the destructive variant — not just a confirm dialog.
- Disabled states should be rare; prefer explaining why an action isn't available inline.

---

## Variants

### Primary
Used for the single most important action on a screen.

```
Background: --color-brand (#2563EB)
Text: --color-text-inverted (#FFFFFF)
Border: none
Hover: --color-brand-hover (#1D4ED8)
```

Example: "Activate Pack", "Create Policy", "New Feature Pack"

---

### Ghost (Secondary)
Used for secondary actions alongside a primary button.

```
Background: transparent
Text: --color-text-primary
Border: 1px solid --color-border-default
Hover: background --color-bg-overlay
```

Example: "Cancel", "View Details", "Export"

---

### Destructive
Used only for irreversible or high-consequence actions.

```
Background: transparent
Text: --color-status-error (#EF4444)
Border: 1px solid --color-status-error
Hover: background rgba(239,68,68,0.08)
```

Example: "Deactivate Pack", "Delete Policy", "Revoke Access"

Note: In ContextOS, most actions are append-only (deactivating is reversible, deleting policy rules is hard). Use destructive variant for genuinely irreversible actions only.

---

### Icon Button
For compact icon-only actions (usually in toolbars or row actions).

```
Background: transparent
Icon: 16px, --color-text-secondary
Border: none
Hover: background --color-bg-overlay, icon color --color-text-primary
Size: 32×32px
```

Always include `aria-label` for accessibility.

---

### Loading State
All button variants support a loading state. The label is replaced by a spinner; the button is disabled.

```
Spinner: 16px, --color-text-inverted (primary) or --color-text-secondary (ghost)
Width: unchanged (prevents layout shift)
```

---

## Sizes

| Size | Height | Padding | Font size | Use |
|---|---|---|---|---|
| `sm` | 28px | 8px 12px | 12px | Row-level actions, inline actions |
| `md` | 34px | 10px 16px | 13px | Default — most buttons |
| `lg` | 40px | 12px 20px | 14px | Page primary actions, empty states |

---

## States

| State | Visual |
|---|---|
| Default | Base variant styling |
| Hover | Background shift (see variants above) |
| Focus | `--shadow-brand` (2px ring, rgba blue) |
| Active (pressed) | Slight scale: `transform: scale(0.97)` |
| Loading | Spinner, disabled |
| Disabled | 40% opacity, cursor: not-allowed |

---

## Usage Rules

```
Page with one primary action:
  [Primary button — top right of header]
  [Ghost button alongside if Cancel needed]

Row actions:
  [Icon button] or [Ghost sm] — in the row itself
  Never primary buttons inside list rows

Destructive confirmation:
  Open a drawer or inline confirmation
  Show [Ghost] "Cancel" + [Destructive] "Delete Policy"
  Do NOT use a confirm() dialog
```

---

## Anatomy

```
[optional leading icon 16px]  [label text]  [optional trailing icon 16px]
```

Left icon: used for actions with recognizable icons (+ for create, ↑ for run)  
Right icon: used for dropdown indicators (▾) or external links (↗)

Never icon on both sides.

---

## Examples

```tsx
// Primary
<Button variant="primary" size="md">Activate Pack</Button>

// Ghost with icon
<Button variant="ghost" size="md" icon={<PlusIcon />}>New Feature Pack</Button>

// Destructive
<Button variant="destructive" size="sm">Deactivate</Button>

// Icon button
<Button variant="icon" aria-label="Copy pack ID"><CopyIcon /></Button>

// Loading
<Button variant="primary" loading>Analyzing...</Button>
```

---

## Do / Don't

**Do**
- Use verb phrases in button labels: "Create Policy", not "Policy Creation".
- Place the primary action top-right in the page header.
- Show a loading state whenever a button triggers an async operation > 300ms.

**Don't**
- Use "Submit" or "OK" as labels — be specific about what will happen.
- Put multiple primary buttons on the same screen section.
- Use disabled state to hide unavailable features — show the button, explain why it's unavailable.