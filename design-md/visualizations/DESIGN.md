---
version: alpha
name: 3BL-visualizations
description: "Charts for 3BL Focus-style dashboards. Dark panels on near-black backgrounds, primary series #3687FF, then sage, peach and mist comparison series, an 8-slot categorical set for more categories, thin gridlines. Matches 3bl.com dashboard mockups. Uses Gin neutrals when embedded in the client portal."

colors:
  stage: "#0B0F16"
  panel: "#182334"
  panel-elevated: "#1E2531"
  grid: "rgba(255,255,255,0.08)"
  axis: "#9DAABD"
  label: "#F1F1F0"
  label-muted: "#9DAABD"
  series-1: "#3687FF"
  series-2: "#22A593"
  series-3: "#D07759"
  series-4: "#379FC7"
  series-positive: "#AAFBAB"
  series-warning: "#d8b234"
  series-danger: "#cc3d3d"
  cat-1: "#3987E5"
  cat-2: "#199E70"
  cat-3: "#C98500"
  cat-4: "#008300"
  cat-5: "#9085E9"
  cat-6: "#E66767"
  cat-7: "#D55181"
  cat-8: "#D95926"
  tooltip-bg: "#222330"
  tooltip-text: "#FFFFFF"
  light-stage: "#edeff5"
  light-panel: "#FFFFFF"
  light-axis: "#545560"
  light-grid: "rgba(34,35,48,0.08)"
  light-series-positive: "#57A55A"
  light-series-warning: "#B49000"
  light-cat-1: "#2A78D6"
  light-cat-2: "#08A974"
  light-cat-3: "#C88805"
  light-cat-4: "#018101"
  light-cat-5: "#4A3AA7"
  light-cat-6: "#CF3538"
  light-cat-7: "#DE729B"
  light-cat-8: "#D15015"

typography:
  chart-title:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 600
  chart-label:
    fontFamily: IBM Plex Sans
    fontSize: 12px
    fontWeight: 400
  chart-metric:
    fontFamily: IBM Plex Sans
    fontSize: 28px
    fontWeight: 300
  chart-meta:
    fontFamily: IBM Plex Sans
    fontSize: 11px
    fontWeight: 500
    letterSpacing: 0.04em
    textTransform: uppercase

rounded:
  panel: 12px
  tooltip: 8px
---

# Design system: Visualizations

> From 3bl.com Focus dashboard mockups, Brand Guidelines accents, and Gin embed rules.
> Inherits: [`../common/DESIGN.md`](../common/DESIGN.md). Related: [`../client-portal/DESIGN.md`](../client-portal/DESIGN.md).

## 1. Visual theme and atmosphere

Dark panels, one blue series as the main series, muted supporting series, hairline grids. KPI numbers use IBM Plex Sans 300. Meta labels are small uppercase. In the Gin portal, switch to light embed tokens and keep the same series palette.

## 2. Color palette and roles

**Dark dashboard (marketing / Focus)**
| Role | Hex |
|------|-----|
| Stage | `#0B0F16` |
| Panel | `#182334` |
| Series primary | `#3687FF` |
| Series 2 / 3 / 4 (sage / peach / mist) | `#22A593` / `#D07759` / `#379FC7` |
| Positive | `#AAFBAB` |
| Axis / muted | `#9DAABD` |
| Labels | `#F1F1F0` |

**Light embed (Gin portal)**
| Role | Hex |
|------|-----|
| Stage | `#edeff5` |
| Panel | `#FFFFFF` |
| Axis | `#545560` |
| Series | same four series |
| Positive / warning | `#57A55A` / `#B49000` (the dark-panel steps fall below 3:1 on white) |

Use series 1 to 4 in that order, never reordered: the order keeps neighbors apart for colour-blind readers, and each step reads at 3:1 or better on light and dark panels. In scatter, bubble and small multiples, where any two series can sit side by side, use series 1 to 3 only (mist and sage are too close there).

**Categorical set (more than four categories, and the Moments calendar)**

For charts with more than four categories, use `cat-1` to `cat-8` in slot order, never cycled. Past eight, group into Other or facet. Light values go on light panels, dark values on dark panels.

| Slot | Hue | Light | Dark |
|------|-----|-------|------|
| 1 | blue | `#2A78D6` | `#3987E5` |
| 2 | aqua | `#08A974` | `#199E70` |
| 3 | yellow | `#C88805` | `#C98500` |
| 4 | green | `#018101` | `#008300` |
| 5 | violet | `#4A3AA7` | `#9085E9` |
| 6 | red | `#CF3538` | `#E66767` |
| 7 | magenta | `#DE729B` | `#D55181` |
| 8 | orange | `#D15015` | `#D95926` |

Light steps are all 3:1 or better on white and pass colour-blind and normal-vision separation for adjacent slots. Dark-mode slots 6 and 7 (red, magenta) are too close to tell apart reliably, so label those series directly. Do not default to rainbow palettes: use the four brand series up to four categories.

## 3. Typography rules

IBM Plex Sans only inside charts, even when Gin uses Inter for the shell. KPI: weight 300, about 28px or larger. Axis: 11 to 12px. Titles: 14px / 600. No serif inside chart plots.

## 4. Component stylings

- Panel card: 12px radius, dark fill, no heavy border, or 1px `rgba(255,255,255,0.06)`.
- Line charts: 2px strokes. Area fill at about 15% opacity of the series color.
- Bar charts: top radius about 2 to 4px. Primary blue bars. No 3D.
- Donut / gauge: thick muted track, value arc `#3687FF`, center metric at light weight.
- Radar: thin strokes, low fill, one highlighted series.
- Tooltip: `#222330` background, white text, 8px radius, no large shadow.
- Legend: horizontal, 12px labels, 8px swatches. Label series directly when there are 3 or fewer.

## 5. Layout principles

One chart answers one question. KPI plus sparkline pairs work in horizontal rails. Panel padding at least 16px. Align baselines across sibling cards. In the portal, constrain chart height and use responsive width, not fixed px.

## 6. Depth and elevation

Charts are flat. Panel elevation uses Gin L1 in the portal. Marketing mockups separate panel from stage by color only.

## 7. Do's and don'ts

**Do**
- Lead with `#3687FF` as the main series.
- Use sage, peach and mist (series 2 to 4) for comparison series, in that order.
- Switch to `cat-1` to `cat-8` past four categories.
- Label series directly when legends would clutter.

**Don't**
- Neon glow lines, gradient bars, or 3D pie charts.
- Mix in reds or purples outside the categorical set unless the value is a status color.
- Put IBM Plex Serif on axis ticks.

## 8. Responsive behavior

Stack multi-card rails vertically. Hide secondary legends first. Keep the KPI. Tooltips work on tap. Point hit areas at least 24px.

## 9. Agent prompt guide

- "Dark Focus dashboard card: panel `#182334` on `#0B0F16`, series `#3687FF`, axis `#9DAABD`, Plex Sans metrics."
- "Portal embed: white panel on Gin `#edeff5`, same series blues."
- "KPI large light weight. Meta uppercase 11px."
- "Up to 4 series: blue, sage, peach, mist in that order. More categories: cat-1 to cat-8 in slot order."
