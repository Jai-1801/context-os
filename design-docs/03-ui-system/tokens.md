# Design Tokens

## Purpose
The canonical source of truth for all design values: colors, typography, spacing, radius, shadow. Every UI decision maps to a token from this file. No hardcoded hex values in component code.

---

## Color Palette

### Brand

| Token | Value | Use |
|---|---|---|
| `--color-brand` | `#1C69D4` | Primary accent (precision blue) |
| `--color-brand-hover` | `#0653B6` | Brand on hover / focus |
| `--color-brand-subtle` | `#EBF2FC` | Brand tinted background (light mode only) |
| `--color-brand-muted` | `rgba(28,105,212,0.12)` | Active sidebar item background |

### Background

| Token | Value (dark) | Value (light) | Use |
|---|---|---|---|
| `--color-bg-base` | `#0A0A0F` | `#FFFFFF` | App base background |
| `--color-bg-surface` | `#111118` | `#F4F4F8` | Cards, panels, sidebar |
| `--color-bg-elevated` | `#1A1A24` | `#EBEBF0` | Modals, dropdowns, tooltips |
| `--color-bg-overlay` | `#22222E` | `#E0E0E8` | Hover states |

### Text

| Token | Value (dark) | Value (light) | Use |
|---|---|---|---|
| `--color-text-primary` | `#F0F0F5` | `#262626` | Primary content |
| `--color-text-secondary` | `#9898B0` | `#757575` | Labels, subtitles, muted content |
| `--color-text-tertiary` | `#5C5C78` | `#BBBBBB` | Placeholders, section headers |
| `--color-text-inverted` | `#FFFFFF` | `#FFFFFF` | Text on colored backgrounds |
| `--color-text-code` | `#A8EDBA` | `#1A6634` | Monospace content (paths, IDs) |

### Border

| Token | Value (dark) | Value (light) | Use |
|---|---|---|---|
| `--color-border-subtle` | `rgba(255,255,255,0.06)` | `rgba(0,0,0,0.06)` | Row separators, card borders |
| `--color-border-default` | `rgba(255,255,255,0.12)` | `rgba(0,0,0,0.12)` | Input borders, dividers |
| `--color-border-strong` | `rgba(255,255,255,0.24)` | `rgba(0,0,0,0.24)` | Focus rings (before brand takes over) |

### Status

| Token | Value | Use |
|---|---|---|
| `--color-status-success` | `#22C55E` | Assembled, allowed, active |
| `--color-status-warning` | `#F59E0B` | Partial, degraded, draft |
| `--color-status-error` | `#EF4444` | Failed, denied, stale |
| `--color-status-info` | `#1C69D4` | PreToolUse phase, informational |
| `--color-status-neutral` | `#6B7280` | No pack, inactive, PostToolUse |

### Risk Level (Context Packs)

| Token | Value | Use |
|---|---|---|
| `--color-risk-low` | `#22C55E` | Low risk enrichment |
| `--color-risk-medium` | `#F59E0B` | Medium risk enrichment |
| `--color-risk-high` | `#EF4444` | High risk enrichment |

---

## Typography

### Font Families

| Token | Value | Use |
|---|---|---|
| `--font-display` | `'Barlow Condensed', 'Arial Narrow', sans-serif` | Display headings, hero text — uppercase, compressed authority |
| `--font-sans` | `'DM Sans', 'Helvetica Neue', Helvetica, sans-serif` | All body UI text |
| `--font-mono` | `'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace` | File paths, IDs, event names, code |

### Type Scale

| Token | Size | Weight | Line Height | Transform | Use |
|---|---|---|---|---|---|
| `--text-display` | 60px | 300 | 1.20 | uppercase | Hero headlines — compressed, whispered authority |
| `--text-section` | 32px | 400 | 1.25 | uppercase | Section titles |
| `--text-lg` | 20px | 600 | 1.30 | — | Page titles, panel headings |
| `--text-md` | 16px | 700 | 1.20 | — | Card titles, nav emphasis, CTAs |
| `--text-base` | 16px | 400 | 1.15 | — | Body text, row content |
| `--text-sm` | 13px | 400 | 1.50 | — | Secondary content, metadata |
| `--text-xs` | 11px | 500 | 1.40 | uppercase | Section group labels, badges |
| `--text-mono-sm` | 12px | 400 | 1.50 | — | Inline monospace (file paths in rows) |
| `--text-mono-base` | 13px | 400 | 1.60 | — | Event log monospace |

**Typographic principle:** Display headings use weight 300 for monumental restraint. Navigation and CTAs use weight 700–900 for stark authority. The extreme weight contrast (300 vs 700/900) is the signature typographic tension. Line heights are tight throughout (1.15–1.30) — nothing breathes unnecessarily.

---

## Spacing

All spacing is a multiple of 8px (base unit).

| Token | Value | Use |
|---|---|---|
| `--space-1` | 4px | Icon + label gap |
| `--space-2` | 8px | Compact padding (badges, chips) |
| `--space-3` | 12px | Element gap (list items) |
| `--space-4` | 16px | Row padding, card padding |
| `--space-6` | 24px | Section gap |
| `--space-8` | 32px | Page section separation |
| `--space-12` | 48px | Page horizontal padding |
| `--space-16` | 64px | Tall vertical separation |

---

## Border Radius

**Design principle: Angular geometry is non-negotiable.** This system communicates precision and industrial confidence through sharp corners. Soft rounding dilutes the identity.

| Token | Value | Use |
|---|---|---|
| `--radius-none` | 0px | Default for all structural elements — buttons, cards, inputs, modals |
| `--radius-sm` | 2px | Micro-elements only (status dots if pill shape is undesired) |
| `--radius-full` | 9999px | Status indicator dots only — never used on rectangular containers |

---

## Shadow

Depth is achieved primarily through dark/light section contrast and photography — not shadows. Shadows are used sparingly.

| Token | Value | Use |
|---|---|---|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.4)` | Subtle card lift (dark mode) |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,0.5)` | Panel/dropdown elevation |
| `--shadow-lg` | `0 8px 32px rgba(0,0,0,0.6)` | Modal elevation |
| `--shadow-brand` | `0 0 0 2px rgba(28,105,212,0.4)` | Focus ring on interactive elements |

---

## Component-Level Token Mappings

| Component | Background | Border | Text | Radius |
|---|---|---|---|---|
| Sidebar | `--color-bg-surface` | `--color-border-subtle` (right) | `--color-text-secondary` | — |
| Sidebar active item | `--color-brand-muted` | `--color-brand` (left, 2px) | `--color-text-primary` | — |
| Row | transparent | `--color-border-subtle` (bottom) | `--color-text-primary` | — |
| Row hover | `--color-bg-overlay` | — | `--color-text-primary` | — |
| Badge (allow) | transparent | `--color-status-success` | `--color-status-success` | `--radius-none` |
| Badge (deny) | transparent | `--color-status-error` | `--color-status-error` | `--radius-none` |
| Input | `--color-bg-elevated` | `--color-border-default` | `--color-text-primary` | `--radius-none` |
| Input focus | `--color-bg-elevated` | `--color-brand` | `--color-text-primary` | `--radius-none` |
| Button primary | `--color-brand` | — | `--color-text-inverted` | `--radius-none` |
| Button ghost | transparent | `--color-border-default` | `--color-text-primary` | `--radius-none` |
| Code / monospace | `--color-bg-elevated` | — | `--color-text-code` | `--radius-none` |