---
name: data-visualization
description: Use when adding charts, graphs, KPIs, reports, or analytics visuals to a website or dashboard. Covers choosing the right chart, color-blind-safe palettes, labeling, number and currency formatting, accessibility, responsive charts, and Recharts implementation patterns.
---

# Data Visualization

Charts exist to answer a question fast. If a single number answers it, show the number, not a chart.

## 1. Choose the chart by question

| Question | Use | Avoid |
|---|---|---|
| Trend over time | Line (area only for single series) | Bars for dense time series |
| Compare categories | Horizontal bar (sorted) | Pie with many slices, 3D |
| Part of whole (2 to 5 parts) | Stacked bar or single donut with labels | Multiple pies |
| Distribution | Histogram, box plot | Averages alone |
| Relationship | Scatter | Dual-axis lines (misleading) |
| Ranking | Sorted horizontal bar | Radar |
| Progress to target | Bar with target marker, bullet chart | Gauge dials |
| Many small trends | Small multiples, sparklines | One chart with 10 lines |

## 2. Rules

1. Title states the takeaway or the metric and period ("Revenue, last 30 days").
2. Y-axis starts at zero for bars. Lines may truncate if clearly labeled.
3. Direct-label series instead of relying on legends when possible.
4. Max 5 series; beyond that, highlight one and mute the rest.
5. Sort categories by value unless order is natural (time, stages).
6. Remove chart junk: heavy gridlines, borders, shadows, gradients, 3D.
7. Always show a comparison: previous period, target, or benchmark.
8. Show units and period. Use consistent precision.
9. Tooltips supplement, never hold the only copy of important data.

## 3. Color

- Categorical palette: max 6 hues, distinguishable for color-vision deficiency. Pair color with shape, pattern, or direct label.
- Sequential for magnitude (one hue, light to dark). Diverging only with a meaningful midpoint.
- Semantic colors (green/red) only for good/bad, and always with icon or sign.
- Chart colors come from design tokens (`--chart-1` to `--chart-6`), with separate light and dark values. Check 3:1 contrast against background.

## 4. Numbers and currency

```ts
export const fmtNGN = (n: number) =>
  new Intl.NumberFormat('en-NG', { style: 'currency', currency: 'NGN', maximumFractionDigits: 0 }).format(n);
export const fmtGHS = (n: number) =>
  new Intl.NumberFormat('en-GH', { style: 'currency', currency: 'GHS' }).format(n);
export const fmtCompact = (n: number) =>
  new Intl.NumberFormat('en', { notation: 'compact', maximumFractionDigits: 1 }).format(n);
export const fmtPct = (n: number) =>
  new Intl.NumberFormat('en', { style: 'percent', maximumFractionDigits: 1 }).format(n);
```

Use compact format on axes (₦1.2M), full format in tooltips and tables. Store money as integer minor units (kobo, pesewas) and convert for display only.

## 5. Recharts pattern

```tsx
<ResponsiveContainer width="100%" height={280}>
  <LineChart data={data} margin={{ top: 8, right: 8, bottom: 0, left: 0 }}>
    <CartesianGrid stroke="var(--border)" vertical={false} />
    <XAxis dataKey="date" tickLine={false} axisLine={false} tick={{ fill: 'var(--muted-fg)', fontSize: 12 }} />
    <YAxis tickFormatter={fmtCompact} tickLine={false} axisLine={false} width={48} />
    <Tooltip content={<ChartTooltip />} />
    <Line type="monotone" dataKey="revenue" stroke="var(--chart-1)" strokeWidth={2} dot={false} activeDot={{ r: 4 }} />
  </LineChart>
</ResponsiveContainer>
```

Wrap every chart in a `ChartCard` component: title, period selector, comparison delta, loading skeleton, empty state, error with retry, "view as table" toggle.

## 6. Accessibility

- `role="img"` with `aria-label` summarizing the insight, plus a visually hidden or toggleable data table.
- Keyboard-reachable tooltips and legend toggles.
- Respect `prefers-reduced-motion`: disable chart entrance animation.
- Do not rely on color alone.

## 7. Responsive and performance

- Fewer ticks on mobile, rotate or abbreviate labels, simplify series.
- Aggregate server-side (day/week/month buckets); never ship 10k raw points to the browser.
- Lazy-load chart components. Memoize data transforms.

## 8. States

Loading skeleton matching chart height; empty ("No sales in this period" + action); error with retry; partial data indicator for incomplete periods (dashed line).

## 9. Checklist

- [ ] Chart answers a stated question; a number would not suffice better
- [ ] Right type from the table; no 3D, no dual axis
- [ ] Baseline or comparison shown; units and period labeled
- [ ] Palette color-blind safe, tokens used, contrast checked in both themes
- [ ] Accessible summary and data-table fallback
- [ ] Loading, empty, error states
