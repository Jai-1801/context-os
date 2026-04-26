# ContextOS — Design Documentation

Comprehensive design system documentation for **ContextOS**, a precision tooling platform for agent governance.

## Structure

```
design-docs/
├── 00-overview/        → Vision, principles, system summary
├── 01-product/         → Problem statement, target users, feature map, use cases
├── 02-ux/              → UX principles, navigation, layout, dashboard structure
├── 03-ui-system/       → Design tokens, theming
├── 04-architecture/    → System architecture, service map, mode behaviour, integrations
├── 05-flows/           → Hooks flow, context pack flow, session flow
├── 06-components/      → Buttons, cards, tables, sidebar
├── 07-data/            → Data models (if needed)
├── 08-prototype-design/→ Prototype artifacts
├── 09-brand/           → Brand guide (HTML + Markdown)
└── 10-dev-handoff/     → Developer handoff specs
```

## Brand Guide

Open `design-docs/09-brand/brand.html` in a browser for the interactive brand guide — a living design token catalog showcasing the complete color palette, typography system, component library, architecture diagram, and engineering principles.

## Design System Highlights

| Token | Value |
|---|---|
| **Primary Accent** | `#1C69D4` |
| **Display Font** | Inter — weight 300, uppercase |
| **Border Radius** | `0px` — always |
| **Base Unit** | `8px` |

### Typography

- **Display** — Inter Light (300), uppercase, tight line-height
- **Navigation** — Inter Black (900), uppercase, extreme weight contrast
- **Body** — Inter Regular (400), 16px
- **Monospace** — JetBrains Mono, 13px

### Color Palette

- **White** `#FFFFFF` — primary surface (light mode default)
- **Near Black** `#262626` — primary text
- **Precision Blue** `#1C69D4` — interactive accent only
- **Meta Gray** `#757575` — secondary text

### Principles

1. Zero border-radius — angular geometry, no exceptions
2. Blue accent for interactive elements only — never decorative
3. Weight extremes (300, 400, 700, 900) — no middle weights
4. Tight line-heights (1.15–1.30) throughout
5. Dark hero + white content — showroom lighting rhythm
