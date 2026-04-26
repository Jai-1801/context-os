# Theming

## Purpose
Defines the dark/light mode strategy, theme switching behavior, and the CSS variable architecture that makes theming work.

---

## Principles
- Dark mode is the primary design surface. Light mode is a supported alternative.
- Theme switching must not cause layout shift or flash on page load.
- All color decisions use CSS custom properties — no color literals in component code.
- Sharp corners everywhere. Zero border-radius on structural elements. Angular geometry communicates precision.

---

## Primary Theme: Dark

ContextOS is designed dark-first. The visual language is:

- Deep near-black backgrounds (`#0A0A0F` base)
- Slightly elevated surface containers (`#111118`)
- Crisp white-to-muted text contrast
- Precision blue accent on a dark field — high contrast, deliberate, never decorative
- Monospace text in green-tinted code color for paths and IDs
- Zero border-radius on all structural elements — rectangular, geometric, industrial

This aesthetic communicates: **precision, focus, professional tooling**. It mirrors the developer's terminal environment rather than fighting it. Every line is compressed; nothing breathes without purpose.

---

## Light Mode

Light mode is a full, supported alternative. It uses the same token names — only the values differ.

Light mode design language:
- White and off-white surfaces (`#FFFFFF`, `#F4F4F8`)
- Dark text on light field (`#262626` primary)
- Same precision-blue accent (identical hex — passes WCAG AA on both dark and light surfaces)
- Same angular geometry — zero radius, sharp corners maintained across both themes
- Same spacing, typography, and component shapes

Light mode is not a stripped-back version. All features are equally accessible in both modes. The core identity (sharpness, precision, weight contrast in typography) does not change between themes.

---

## CSS Variable Architecture

All colors are defined as CSS custom properties on `:root` (dark default) with a `[data-theme="light"]` override:

```css
/* Default: dark */
:root {
  --color-bg-base:       #0A0A0F;
  --color-bg-surface:    #111118;
  --color-bg-elevated:   #1A1A24;
  --color-bg-overlay:    #22222E;

  --color-text-primary:  #F0F0F5;
  --color-text-secondary:#9898B0;
  --color-text-tertiary: #5C5C78;
  --color-text-inverted: #FFFFFF;
  --color-text-code:     #A8EDBA;

  --color-brand:         #1C69D4;
  --color-brand-hover:   #0653B6;

  --color-border-subtle: rgba(255,255,255,0.06);
  --color-border-default:rgba(255,255,255,0.12);
  --color-border-strong: rgba(255,255,255,0.24);
  /* ... all tokens */
}

/* Light mode override */
[data-theme="light"] {
  --color-bg-base:       #FFFFFF;
  --color-bg-surface:    #F4F4F8;
  --color-bg-elevated:   #EBEBF0;
  --color-bg-overlay:    #E0E0E8;

  --color-text-primary:  #262626;
  --color-text-secondary:#757575;
  --color-text-tertiary: #BBBBBB;
  --color-text-inverted: #FFFFFF;
  --color-text-code:     #1A6634;

  --color-brand:         #1C69D4;  /* same — passes WCAG AA on both surfaces */
  --color-brand-hover:   #0653B6;

  --color-border-subtle: rgba(0,0,0,0.06);
  --color-border-default:rgba(0,0,0,0.12);
  --color-border-strong: rgba(0,0,0,0.24);
  /* ... all tokens */
}
```

Setting `data-theme` on `<html>` cascades to all descendants automatically.

---

## Theme Persistence

1. On first visit: system preference is detected via `prefers-color-scheme` media query.
2. User can override via Settings > Appearance.
3. Preference stored in `localStorage` under key `contextos:theme`.
4. On subsequent visits: theme applied before paint (inline script in `<head>`) to prevent flash.

```html
<!-- In <head>, before any stylesheets -->
<script>
  const t = localStorage.getItem('contextos:theme');
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  document.documentElement.dataset.theme = t || (prefersDark ? 'dark' : 'light');
</script>
```

---

## Theme Toggle

Located in Settings > Appearance. Options:
- **System** (default) — follows `prefers-color-scheme`
- **Dark**
- **Light**

No toggle in the sidebar or header — theme switching is a rare action, not a frequent one. The interface does not draw attention to this control.

---

## Typography Across Themes

Typography does not change between themes — only color values change. The typographic identity is constant:

- Display headings: `Barlow Condensed` weight 300, uppercase, tight line-height (1.20)
- Navigation/CTA: `DM Sans` weight 700–900
- Body: `DM Sans` weight 400, line-height 1.15
- Monospace: `JetBrains Mono`

The extreme weight contrast (300 display vs 700/900 nav/CTA) is intentional and identical in both themes.

---

## Syntax Highlighting (Event Log, Diff Views)

The event log and AST diff views display code snippets. Syntax highlighting uses:

- **Dark mode:** VS Code "One Dark Pro" token colors
- **Light mode:** VS Code "One Light" token colors

Shiki or Highlight.js is used for rendering. The same token classification maps to different CSS values per theme.

---

## Status Colors: Accessible in Both Themes

All status colors (`--color-status-success`, `--color-status-warning`, `--color-status-error`, `--color-status-info`) are tested for WCAG AA contrast (4.5:1) against both `--color-bg-surface` dark and light values before being finalized.

Never use status colors as the sole differentiator — always pair with text label or icon.

---

## Do / Don't

**Do**
- Always reference CSS custom property tokens in component styles. Never hardcode `#1C69D4`.
- Apply the inline theme script before stylesheets to prevent flash.
- Test all new screens in both themes before shipping.
- Maintain zero border-radius on all structural elements in both themes.
- Use weight extremes: 300 (display), 400 (body), 700 (buttons/CTA), 900 (nav emphasis).

**Don't**
- Use `dark:` variant classes for semantic color — route through CSS variables instead.
- Use opacity to synthesize light-mode variants of dark-mode colors — use explicit light token values.
- Change the theme in response to user interaction other than the Settings toggle.
- Round corners — sharp geometry is a core identity trait, not a stylistic preference.
- Use the precision-blue accent for backgrounds or large surfaces — accent only, never decorative.
- Use intermediate font weights (500–600) — the system uses the extremes: 300, 400, 700, 900.