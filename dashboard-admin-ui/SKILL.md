---
name: dashboard-admin-ui
description: Use when designing or building dashboards, admin panels, internal tools, CRM or inventory systems, analytics screens, client portals, or any data-heavy app UI. Covers dashboard type selection, layout patterns, app shell, data tables, KPI cards, CRUD forms, light/dark rules, mobile dashboards, and measurable usability rules.
---

# Dashboard and Admin UI

Build dashboards people open dozens of times a day. Speed and clarity beat first-impression polish.

## 1. Decide the dashboard family first

| Family | Job | Rules |
|---|---|---|
| Operational (admin panel, ops console) | Act on records, resolve exceptions | Dense, current data, actions one click away, judged on time-to-first-action |
| Analytical (reports, BI) | Read trends, decide | Every number has a baseline (vs last period, target, segment). A bare figure is decoration |
| Embedded / client-facing | Customer sees it inside a product | Fewer metrics, plain labels, state the conclusion, interpret rather than display |

Never borrow across families blindly: an analytics wall handed to a customer is noise; a restrained client view forces admins into extra clicks.

Start from the user's questions and decisions, not from a list of metrics. Write: "The user opens this to find out ___ and then does ___." Design that screen first.

## 2. Pick the layout pattern

1. **Classic sidebar**: default for CRUD-heavy tools and deep navigation. Left nav (collapsible groups), top bar (search, notifications, user), content in sections.
2. **Minimal top-nav / command palette**: few top-level sections, keyboard users, maximum work surface.
3. **Table-first**: records and transactions. Table is the main surface, charts are summaries above it.
4. **Dense grid**: monitoring walls. Each panel = title, value, trend. Avoid for business reporting.
5. **Dark-first workstation**: all-day screens (trading, ops, dev). Dark changes elevation, chart palettes, contrast math.

Default for agency client systems: classic sidebar + table-first pages.

## 3. App shell spec

- Sidebar: logo, grouped nav with icons, active state, collapse to icon rail, mobile drawer. Max 5 to 7 top-level items visible; group the rest.
- Top bar: breadcrumbs, global search (Cmd/Ctrl+K command palette), notifications, quick-create button, user menu with role.
- Page header: title, one-line description, primary action on the right, optional tabs.
- Content max width for reading pages; full width for tables.
- Persistent: toasts, confirm dialogs, loading bar on route change.

## 4. Design principles

- **One verdict per screen.** The most important number or status gets the top-left slot and largest type.
- **Hierarchy from type and space, not boxes.** If you need a border, add spacing first.
- **Color is a signal channel.** Reserve for state (success, warning, danger). Brand color in chrome, not data.
- **Tabular numerals.** `font-variant-numeric: tabular-nums`, fixed decimal precision, right-aligned numbers, units lighter than values.
- **Progressive disclosure.** Summary first, detail on demand (drawer, expandable row, drill-down).
- **Design empty, loading, error states.** New accounts see zeros first; make them onboarding surfaces with a next action.
- **Density is a user setting.** Provide comfortable/compact toggle for tables.

## 5. Measurable rules (all must pass)

- Contrast: 4.5:1 body text, 3:1 large text, UI components, chart elements. Same in dark mode.
- Never meaning by hue alone: pair status color with icon, arrow, or label.
- Cap top-level nav and above-the-fold KPI tiles at about 5 to 7.
- Scan patterns: F-pattern for tables and records (key labels top-left), Z-pattern for light summaries.
- Five-second test: the primary status is readable in about five seconds.
- Touch/click targets at least 44x44px; destructive actions get distance and confirmation.
- Full keyboard support: visible focus, logical tab order, arrow-key table navigation, Esc closes overlays.

## 6. KPI card anatomy

`label` (small, muted) / `value` (large, tabular) / `delta vs previous period` with arrow and color plus sign / optional sparkline / optional "view details" link.
Limit to 4 to 6 per row group. Every KPI has a comparison. Skeleton while loading, "No data yet" with action when empty.

## 7. Data table spec (build these in)

- Sticky header, sticky first column on wide tables, horizontal scroll inside container.
- Server-side pagination, sort, search, filters for anything over a few hundred rows.
- Filter chips with active state and "Clear all". Saved views where useful.
- Column visibility toggle, density toggle, resizable only if needed.
- Row selection with bulk action bar (delete, export, change status).
- Row actions menu (view, edit, duplicate, delete). Click row opens detail drawer.
- Status as colored chip with icon/label. Right-aligned numeric columns. Truncate with tooltip.
- Export CSV of current filters.
- States: skeleton rows, empty (with action), error (with retry), no-results (with clear filters).

## 8. Forms and CRUD patterns

- Create/edit in a **drawer** for short forms, **page** for long or multi-step, **modal** only for confirmations and tiny forms.
- Labels always visible, inline validation, specific error messages, required marker, helper text.
- Unsaved-changes guard on navigation. Disable submit while saving, show progress.
- Optimistic UI where safe. Destructive actions: confirm dialog naming the item, or action with Undo toast.
- Sensible defaults, autofocus first field, Enter submits, remember last filters.

## 9. Light and dark

- Session length decides default: all-day tools dark, occasional business admins light. Support `prefers-color-scheme` plus manual toggle.
- Light: off-white page background, pure white for content cards, shadows for elevation, slightly desaturated status colors.
- Dark: lighter surface = closer elevation, redesign chart palette, re-check contrast. Never just invert.
- Test both modes with a 40-row table, not a marketing screenshot.

## 10. Mobile dashboards

- Bottom nav or drawer, KPI cards stack, tables become card lists with key fields, filters in bottom sheet, sticky primary action.
- Charts simplified: fewer series, larger touch targets for tooltips.
- Keep tap targets 44px+. Avoid hover-only features.

## 11. Role-based views

Design per role (owner, manager, staff, customer). Show only relevant nav items and data. See `auth-rbac-security` for enforcement; hiding UI is never security.

## 12. Recommended stack

React + TypeScript, Tailwind, shadcn/ui or Radix, TanStack Table + TanStack Query, React Hook Form + Zod, Recharts (see `data-visualization`), Lucide icons, date-fns. Tokens from `design-system-tokens`.

## 13. Common mistakes to avoid

Twelve equal widgets; chart junk (3D, gauges, gradient fills); brand color in data; borders on everything; no empty/loading/error states; proportional figures that jitter; one fixed density; dark mode as an inverted skin; screens specified without the question they answer.

## 14. Delivery checklist

- [ ] Dashboard family and primary question stated
- [ ] One verdict per screen identified
- [ ] Shell, table, form, and KPI specs implemented with all states
- [ ] Contrast, keyboard, focus, 44px targets verified
- [ ] Mobile layout designed, not just shrunk
- [ ] Realistic seed data (Naira/Cedi, local names, plausible volumes) shown, no lorem ipsum
- [ ] Role-based nav and data scoping in place
