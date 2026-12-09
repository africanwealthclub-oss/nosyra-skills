---
name: design-system-tokens
description: Use when starting any non-trivial website or app, building a component library, theming, adding dark mode, or when UI feels inconsistent. Defines token architecture (primitive, semantic, component), CSS variable and Tailwind setup, scales, component API conventions, and a living style guide.
---

# Design System and Tokens

Build the system before the screens. Every visual value comes from a token; no magic numbers in components.

## 1. Three token layers

1. **Primitive**: raw values. `--blue-500: #2563eb`, `--space-4: 1rem`.
2. **Semantic**: meaning. `--bg`, `--surface`, `--fg`, `--muted-fg`, `--border`, `--primary`, `--primary-fg`, `--success`, `--warning`, `--danger`, `--ring`.
3. **Component**: `--button-radius`, `--card-padding`. Only when a component needs its own override.

Components consume semantic tokens only. Dark mode redefines semantic tokens, nothing else.

## 2. Token set (define all)

- **Color**: base, surface, raised surface, text, muted text, border, primary, secondary/accent, semantic states, chart 1 to 6. Each with light and dark values. Check AA contrast pairs.
- **Type**: families (display, text, mono for code only), scale (e.g. 12, 14, 16, 18, 20, 24, 30, 36, 48, 60, 72), weights, line heights, letter spacing. Fluid sizes with `clamp()` for headlines.
- **Spacing**: 4px base: 2, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- **Radius**: scale by hierarchy (sm for inputs, md for cards, lg for containers, full for pills). Not one radius everywhere.
- **Elevation**: 3 levels (resting, raised, overlay). Light mode: shadows. Dark mode: lighter surfaces.
- **Motion**: durations (fast 120ms, base 200ms, slow 400ms), easings (out, in-out), reduced-motion override.
- **Breakpoints**: 360 (base), 640, 768, 1024, 1280, 1536.
- **Z-index**: named layers (nav, drawer, modal, toast, tooltip).

## 3. CSS variables + Tailwind

```css
:root {
  --bg: #f7f6f3; --surface: #ffffff; --fg: #14171f; --muted-fg: #5b6270;
  --border: #e3e1db; --primary: #1d4ed8; --primary-fg: #ffffff;
  --success: #15803d; --warning: #b45309; --danger: #b91c1c; --ring: #1d4ed8;
  --radius-sm: 6px; --radius-md: 10px; --radius-lg: 16px;
}
:root[data-theme='dark'] { /* redefine semantic tokens */ }
@media (prefers-color-scheme: dark) {
  :root:not([data-theme='light']) { /* same dark values */ }
}
```
(Replace the sample values with the client's brand-derived palette; never ship these defaults.)

```ts
// tailwind.config.ts
theme: { extend: { colors: { bg: 'var(--bg)', surface: 'var(--surface)', fg: 'var(--fg)',
  muted: 'var(--muted-fg)', border: 'var(--border)', primary: { DEFAULT: 'var(--primary)', fg: 'var(--primary-fg)' } } } }
```

## 3b. Deriving a brand palette
Start from the client's brand color, generate an 11-step scale (50 to 950), pick primary at 500/600, text neutrals tinted toward the brand hue, and verify every text/background pair for contrast.

## 4. Component conventions

- Build on accessible primitives (Radix / shadcn/ui). Use `class-variance-authority` for variants: `variant` (primary, secondary, ghost, danger), `size` (sm, md, lg), `state`.
- Required components: Button, IconButton, Input, Textarea, Select, Combobox, Checkbox, Radio, Switch, Slider, DatePicker, Tabs, Accordion, Dialog, Drawer, Popover, Tooltip, Toast, Dropdown menu, Badge/Chip, Avatar, Card, Table, Pagination, Breadcrumb, Skeleton, EmptyState, Alert, Stepper, FileUpload.
- Every component: all states (default, hover, focus-visible, active, disabled, loading, error), keyboard support, ARIA, responsive behavior.
- Props are typed, minimal, composable. Prefer composition (`Card.Header`) over giant prop lists. Forward refs and `className`.
- One icon set, one stroke width, sizes 16/20/24.

## 5. Dark mode

Semantic token swap + chart palette redefinition + image/shadow adjustments. Persist the choice, respect system default, avoid flash on load with an inline script setting `data-theme` before paint.

## 6. Living style guide

Create `/design-system` (dev-only route or Storybook) showing: palette with contrast ratios, type scale, spacing, radii, elevation, every component with all states. This doubles as client handoff documentation.

**In Figma, the design system board is separate cards, not one card.** Each category gets its own titled card with breathing room between cards: Colours, Typography, Logo, Buttons, Spacing & Radius, Components. Never one big card holding everything (user rule, 6 Dec 2026).

## 7. Rules

- No hard-coded hex, px, or ms in components.
- Variation between sections comes from composing tokens, not new one-off values.
- Add a token only when used at least twice or semantically distinct.
- Changing the brand = editing tokens only.

## 8. Checklist

- [ ] Primitive, semantic, component layers defined
- [ ] Light and dark values with verified contrast
- [ ] Tailwind/CSS wired to tokens; no stray hex values (grep)
- [ ] Core component set built with all states
- [ ] Style guide page exists
