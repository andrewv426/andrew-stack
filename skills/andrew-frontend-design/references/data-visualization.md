# Data visualization and interactive visuals

Load this file when building charts, comparisons, benchmarks, metrics views, tables, or interactive explainers. Follow Tufte's minimal-ink discipline and newsroom clarity (Economist, FT, NYT Graphics).

## 1. Match the chart type to the analytical question

| Question | Preferred visual | Avoid |
| :--- | :--- | :--- |
| Change over continuous time | Line chart (at most 4 to 5 lines; use small multiples beyond that) | Bars for dense time series; smooth spline curves that invent fake overshoot |
| Ranked comparison across categories | Horizontal bar chart, sorted by value (keeps category labels horizontal and readable) | Pie/donut charts; rotated 45-degree x-axis labels |
| Before vs after across items | Slope chart or dumbbell / connected dot plot | Cluttered side-by-side grouped bars |
| Distribution across observations | Strip/dot plot, beeswarm, histogram, or box + overlaid raw points | Bare bar chart hiding spread and sample size |
| Tradeoff / correlation / Pareto frontier | Scatter plot with direct labels on key points and optional frontier line | Unlabeled point clouds |
| Part-to-whole | 100% stacked horizontal bar or direct percentage table | 6+ slice pie/donut charts |
| Exact multi-attribute lookup | Minimal-ink table with `tabular-nums` | Cramming 8 metrics into radar/spider charts |

## 2. Minimal-ink styling rules

1. **Strip chart junk:**
   - No 3D effects, no drop shadows, no background panel boxes, no heavy outer frame.
   - Use thin horizontal gridlines only (`1px`, `#EAEAEA` light / `#24262A` dark) and a slightly stronger zero baseline (`#B5B5B5` / `#52525B`). Omit vertical gridlines except subtle time-interval guides when needed.
   - Keep bar corners sharp (`0px` to `2px` radius). Large rounded bar tops obscure exact value alignment.
2. **Direct labeling beats legends:**
   - Label line series directly at their right endpoints (adjust vertical spacing if two labels would collide).
   - Put exact values directly at the end of short horizontal bars when precision matters.
   - Fall back to a compact horizontal top legend (under the subtitle, never floating inside the plot) only when direct labels cannot fit cleanly.
3. **Foreground vs context hierarchy:**
   - Draw baseline or comparison series in muted neutral gray (`#B5B5B5` light / `#555961` dark).
   - Draw the single focal series in high-contrast primary ink (`#111111` light / `#F5F5F5` dark in monochrome mode) or one disciplined accent (`#1D4ED8`, `#D9381E`, `#15803D`).
   - Encode categories redundantly (color + solid/dashed stroke, marker shape, or direct label) so every chart remains unambiguous in grayscale and for color-vision deficiency.
4. **Honest scales:**
   - Bar charts and area charts **always** start at zero.
   - Line charts and dot plots may crop the y-axis when tracking narrow meaningful changes, with clear tick marks and an explicit axis unit label.
   - Never use dual y-axes. Split into two aligned stacked panels sharing one x-axis instead.
5. **Title states the takeaway; subtitle states units and scope:**
   - Title: `Median build time fell 42% after remote cache rollout`
   - Subtitle: `Seconds per CI run on main, 30-day rolling median (n = 412 runs)`
   - Source / footnote (muted `11px` to `12px`): `Source: GitHub Actions logs, Oct to Nov 2026.`
6. **Consistent numeric precision:**
   - Format ticks and values cleanly (`1.2k`, `42%`, `0.85s`) with matching decimal places within a series and `font-variant-numeric: tabular-nums`.

## 3. Minimal-ink tables

Tables beat charts whenever the reader needs to compare exact values across multiple columns:

- Left-align text columns; right-align numeric columns (`tabular-nums`).
- Use thin horizontal row dividers (`1px solid var(--border)`), a crisp `1.5px` rule under the header, and **zero vertical borders** (`booktabs` clarity).
- Keep cell padding generous (`10px 14px` web, `7px 12px` dense app) and avoid heavy zebra striping when hairline rules already guide the eye.
- Bold only the best value or summary row when it directly supports the takeaway.

## 4. Dashboard and KPI composition

- **No vanity KPI boxes:** Every headline number needs a clear label, exact unit, and concrete comparison window (`412 ms` / `-18% vs prior 7 days`), not a bare `+12%` green arrow.
- **No decorative sparklines:** Include a sparkline only if it shows a real trend over a labeled timeframe with readable direction and endpoint value.
- **Small multiples over spaghetti:** When comparing 5+ cohorts or models, render a clean grid of small panels sharing identical x and y scales, optionally ghosting the other series in ultra-light gray (`#E5E5E5`) behind each panel's active line.

## 5. Interactive behavior and visual verification

- **Hover tooltips:** Show exact x-coordinate, series name, value, and unit in a crisp flat `1px`-bordered popover that tracks cleanly without covering the hovered point or jumping off-screen.
- **Responsive sizing:** Avoid shrinking SVG text below `11px` on narrow viewports. Reduce tick density (`4` to `5` clean round ticks) and allow clean horizontal scroll or compact stacking on mobile.
- **Visual check:** Always render the chart (`html_preview`, headless browser, or `pdftoppm`/PNG raster) and check via `read_file` for overlapping tick labels, clipped axis titles, legend collisions, misleading truncation, and grayscale legibility.
