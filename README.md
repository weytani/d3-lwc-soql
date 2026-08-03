> **Repo split (2026-08-02):** this is **d3-lwc-soql** — the pure shared-module Apex/SOQL
> line of the former `weytani/d3-lwc` (archived). 40 charts, every one suffixed `*Soql`
> (`d3XxxSoql` / `c-d3-xxx-soql` / ` (SOQL)` label as of v1.0.0), `soqlQuery` +
> `recordCollection` data paths, server-side aggregation. For the standalone GraphQL-only
> line, see [`weytani/d3-lwc-graphql`](https://github.com/weytani/d3-lwc-graphql). Inherited
> release tags preserved as `legacy/*`; the hybrid GraphQL path was fully stripped
> repo-wide in v1.0.0 (2026-08-03).

# Salesforce D3.js Chart Component Library

A complete suite of 40 Lightning Web Components (LWC) that wrap D3.js charts for use in Salesforce App Builder, Experience Builder, and Screen Flows. Components are drag-and-drop ready, capable of ingesting raw Salesforce record collections, and intelligently handle aggregation via server-side SOQL GROUP BY (preferred) or client-side JavaScript (fallback).

## 🖼️ Gallery

All charts below are rendered **live in Salesforce** (Lightning App Pages) against demo Opportunity data — not static mockups of the D3 output.

### Phase 3 — radial, ranking & timeline charts

![Phase 3 charts rendered in Salesforce](docs/screenshots/phase3/d3-lwc-phase3-charts.png)

_Pie, Horizontal Bar, Lollipop, Progress Bar, Diverging Bar, Waffle, Sunburst, Bubble, Chord Diagram, and Gantt._

### Phase 2 — distributions, flows & time series

![Phase 2 charts rendered in Salesforce](docs/screenshots/phase2/d3-lwc-phase2-charts.png)

_Funnel, Bullet, Stacked Bar, Area, Waterfall, Heatmap, Box Plot, Radar, Calendar Heatmap, and Sparkline Grid._

### Phase 1 — core analytics charts

![D3 LWC charts in Salesforce](d3-lwc-smoke-test.png)

_Gauge, Bar, Donut, Line, Scatter, Histogram, Treemap, Sankey, Force Graph, and Choropleth._

## ✨ Features

- **40 Chart Types**: Bar, Line, Donut, Gauge, Scatter, Histogram, Treemap, Sankey, Force Graph, Choropleth, Area, Stacked Bar, Funnel, Radar, Heatmap, Box Plot, Waterfall, Bullet, Calendar Heatmap, Sparkline Grid, Pie, Horizontal Bar, Lollipop, Progress Bar, Diverging Bar, Waffle, Sunburst, Bubble, Chord Diagram, Gantt, Dot Plot, Sorted Bar, Step, Slope, Stacked Horizontal Bar, Icon Array, Normalized Bar, Variable-Color Line, Band, Difference
- **Drag-and-Drop Ready**: Fully configurable in Lightning App Builder
- **Server-Side Aggregation**: GROUP BY queries run in Apex, processing 50K+ records and sending pre-bucketed results to the browser
- **Dual Data Path**: Server-preferred when `objectApiName` is configured; client-side fallback for `recordCollection` and `soqlQuery`-only usage
- **Server-Side Analytics**: Statistics (mean, median, stdDev) and correlation (Pearson r, linear regression) computed in Apex
- **Configurable Limits**: Per-chart `recordLimit` property in App Builder — set your own data ceiling or use smart defaults
- **Responsive**: Uses ResizeObserver for adaptive reflow
- **SLDS Styled**: Consistent with Salesforce Lightning Design System
- **Theme Support**: 4 built-in palettes + custom colors via JSON config
- **3,202 Tests**: Comprehensive Jest test coverage across 92 suites

## 📦 Components

### Phase 1

| Component                | Description          | Key Features                                   |
| ------------------------ | -------------------- | ---------------------------------------------- |
| `c-d3-gauge-soql`        | Single KPI gauge     | Zones, thresholds, color coding                |
| `c-d3-bar-chart-soql`    | Aggregated bar chart | Vertical bars, drill-down, grid                |
| `c-d3-donut-chart-soql`  | Part-to-whole        | Animated slices, center total, legend          |
| `c-d3-line-chart-soql`   | Time series          | Multi-series, date parsing, curve types        |
| `c-d3-scatter-plot-soql` | Correlation          | Trend line, Pearson coefficient, point sizing  |
| `c-d3-histogram-soql`    | Distribution         | Auto-binning, normal curve overlay, statistics |
| `c-d3-treemap-soql`      | Hierarchical         | Nested rectangles, zoom/drill, breadcrumbs     |
| `c-d3-sankey-soql`       | Flow/process         | Nodes + links, gradient colors, flow values    |
| `c-d3-force-graph-soql`  | Network graph        | Force simulation, drag, zoom/pan, node sizing  |
| `c-d3-choropleth-soql`   | Geographic map       | US states, world, custom GeoJSON, color scales |

### Phase 2

| Component                     | Description        | Key Features                                          |
| ----------------------------- | ------------------ | ----------------------------------------------------- |
| `c-d3-area-chart-soql`        | Filled time series | Stacked areas, gradients, multi-series                |
| `c-d3-stacked-bar-chart-soql` | Multi-series bars  | Grouped or stacked, series comparison                 |
| `c-d3-funnel-chart-soql`      | Conversion funnel  | Stage progression, drop-off rates                     |
| `c-d3-radar-chart-soql`       | Multi-axis         | Polygon overlay, category comparison                  |
| `c-d3-heatmap-soql`           | 2D categorical     | Color intensity grid, sequential ramps                |
| `c-d3-box-plot-soql`          | Distribution stats | Quartiles, whiskers, outliers                         |
| `c-d3-waterfall-chart-soql`   | Bridge/variance    | Running totals, positive/negative coloring            |
| `c-d3-bullet-chart-soql`      | KPI vs target      | Actual vs target, qualitative ranges                  |
| `c-d3-calendar-heatmap-soql`  | Daily data grid    | Year view, day-level color intensity                  |
| `c-d3-sparkline-grid-soql`    | Small multiples    | Inline mini-charts, entity comparison, monthly rollup |

### Phase 3

| Component                        | Description          | Key Features                                         |
| -------------------------------- | -------------------- | ---------------------------------------------------- |
| `c-d3-pie-chart-soql`            | Part-to-whole        | Full-circle slices, legend, percentage labels        |
| `c-d3-horizontal-bar-chart-soql` | Ranked categories    | Y-axis bands, long-label support, drill-down         |
| `c-d3-lollipop-chart-soql`       | Ranked metrics       | Stem + circle, low ink, leaderboard style            |
| `c-d3-progress-bar-soql`         | Single KPI vs target | Linear gauge, target marker, percentage fill         |
| `c-d3-diverging-bar-chart-soql`  | Positive/negative    | Centered axis, semantic up/down coloring             |
| `c-d3-waffle-chart-soql`         | Percentage grid      | 10×10 cells, contrast-aware labels, goal progress    |
| `c-d3-sunburst-chart-soql`       | Radial hierarchy     | Concentric rings, two-level grouping, part-to-whole  |
| `c-d3-bubble-chart-soql`         | Three-variable       | X/Y position + area-scaled size, category color      |
| `c-d3-chord-diagram-soql`        | Relationship matrix  | Circular arcs, ribbons, bidirectional flow           |
| `c-d3-gantt-chart-soql`          | Project timeline     | Time axis, date-range bars, today marker, drill-down |

### Phase 4

| Component                          | Description             | Key Features                                               |
| ---------------------------------- | ----------------------- | ---------------------------------------------------------- |
| `c-d3-dot-plot-soql`               | Cleveland dot plot      | One dot per category, horizontal value axis, drill-down    |
| `c-d3-sorted-bar-chart-soql`       | Re-sortable bars        | Vertical bars, sort by label or value, drill-down          |
| `c-d3-step-chart-soql`             | Stepped time series     | Discrete state changes, multi-series, drill-down           |
| `c-d3-slope-chart-soql`            | Before/after comparison | Two ranked axes, connecting slope lines, drill-down        |
| `c-d3-stacked-horizontal-bar-soql` | Horizontal stacked bars | Stacked or 100%-normalized, series legend, drill-down      |
| `c-d3-icon-array-soql`             | Pictogram / unit chart  | 100-glyph grid, proportional fill, contrast-aware labels   |
| `c-d3-normalized-bar-soql`         | 100% stacked bars       | Full-height bars, percentage composition, drill-down       |
| `c-d3-variable-color-line-soql`    | Threshold-colored line  | Single series, color switches at threshold, gradient stops |
| `c-d3-band-chart-soql`             | Range / confidence band | Filled lower/upper bound, optional center line, time axis  |
| `c-d3-difference-chart-soql`       | Plan vs actual          | Two series, green/red above-below shading, clip-path fill  |

## 🚀 Quick Start

### Prerequisites

- Salesforce CLI (`sf`)
- Node.js v20+ (v25 has compatibility issues with SF CLI)
- A Salesforce org with "Enable Local Development" turned on

### Installation

```bash
# Clone the repository
git clone https://github.com/weytani/d3-lwc-soql.git
cd d3-lwc-soql

# Install dependencies
npm install

# Deploy to your org
sf project deploy start --source-dir force-app -o <your-org-alias>
```

### Running Tests

```bash
npm test
```

### Local Development (Hot Reload)

```bash
# Use Node 20 for Salesforce CLI compatibility
export PATH="/opt/homebrew/opt/node@20/bin:$PATH"

# Start the Lightning Dev Server
sf lightning dev app -o <your-org-alias>
```

## 📊 Usage

### Common Properties (All Charts)

| Property           | Type     | Description                                                                      |
| ------------------ | -------- | -------------------------------------------------------------------------------- |
| `recordCollection` | Object[] | Data from Flow or parent component                                               |
| `soqlQuery`        | String   | SOQL query (used if recordCollection empty)                                      |
| `objectApiName`    | String   | SObject API name — enables server-side aggregation                               |
| `filterClause`     | String   | Optional WHERE clause for server aggregation                                     |
| `recordLimit`      | Integer  | Max records to process (1–10,000). Leave empty for smart defaults per chart type |
| `height`           | Integer  | Chart height in pixels                                                           |
| `theme`            | String   | Color theme (Salesforce Standard, Warm, Cool, Vibrant)                           |
| `advancedConfig`   | String   | JSON for advanced options                                                        |

`soqlQuery`/`filterClause` are common to every chart, including the gantt chart — its
Apex/SOQL path (dropped by the inherited `legacy/v2.0.0`–`v3.x` GraphQL-only releases)
was restored in this repo's v1.0.0 (see below).

### D3 Bar Chart (Server Aggregation)

```html
<!-- Server-side: aggregates across all matching records via SOQL GROUP BY -->
<c-d3-bar-chart-soql
  object-api-name="Opportunity"
  group-by-field="StageName"
  value-field="Amount"
  operation="Sum"
  filter-clause="IsClosed = false"
  height="300"
>
</c-d3-bar-chart-soql>
```

### D3 Bar Chart (Client-Side Fallback)

```html
<!-- Client-side: uses recordCollection from Flow or parent component -->
<c-d3-bar-chart-soql
  record-collection="{records}"
  group-by-field="StageName"
  value-field="Amount"
  operation="Sum"
  height="300"
>
</c-d3-bar-chart-soql>
```

### D3 Gantt Chart (Apex/SOQL — restored in v1.0.0)

The inherited `legacy/v2.0.0`–`v3.x` releases made the gantt chart GraphQL-only,
dropping its Apex `soqlQuery`/`filterClause` properties entirely. This repo's
v1.0.0 restores the Apex/SOQL path from `legacy/v1.1.0` (the last release that
carried it), so the gantt chart now shares the same 3-priority data flow as
every other chart in this line: `recordCollection` → `D3ChartController.getDateRangeData`
(server-side date-range fetch) → `executeQuery` SOQL fallback.

```html
<!-- Apex/SOQL: server-side date-range fetch via D3ChartController, like every other chart -->
<c-d3-gantt-chart-soql
  object-api-name="Opportunity"
  label-field="Name"
  start-date-field="Project_Start__c"
  end-date-field="Project_End__c"
  height="400"
>
</c-d3-gantt-chart-soql>
```

### D3 Line Chart

```html
<c-d3-line-chart-soql
  soql-query="SELECT CloseDate, Amount FROM Opportunity"
  date-field="CloseDate"
  value-field="Amount"
  curve-type="monotone"
  show-points="true"
>
</c-d3-line-chart-soql>
```

### D3 Scatter Plot

```html
<c-d3-scatter-plot-soql
  record-collection="{records}"
  x-field="AnnualRevenue"
  y-field="NumberOfEmployees"
  show-trend-line="true"
>
</c-d3-scatter-plot-soql>
```

### D3 Choropleth (US States)

```html
<c-d3-choropleth-soql
  record-collection="{records}"
  region-field="BillingState"
  value-field="Amount"
  map-type="us-states"
>
</c-d3-choropleth-soql>
```

![App Builder configuration panel](docs/d3-bar-chart-config.png)

_Every chart is fully configurable in Lightning App Builder — point it at an object, pick fields, and choose a theme without writing code._

## ⚙️ Configuration

### Record Limits

Each chart has a default record limit tuned to its visual capacity. Set `recordLimit` in App Builder to override.

| Chart Type                                                                    | Default Limit | Why                                                                    |
| ----------------------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------- |
| Aggregation charts (Bar, Donut, Treemap, Funnel, Stacked Bar, Heatmap, Radar) | 2,000         | Client-side fallback path; server-side GROUP BY has no practical limit |
| Histogram                                                                     | 10,000        | Raw values needed for binning math                                     |
| Scatter                                                                       | 5,000         | SVG sampling kicks in at 500 points                                    |
| Box Plot                                                                      | 5,000         | Raw values needed for quartile math                                    |
| Sparkline Grid                                                                | 5,000         | Multiple small charts, raw values                                      |
| Calendar Heatmap                                                              | 2,000         | Daily data points (~5.5 years)                                         |
| Line, Area, Sankey                                                            | 1,000         | Visual comprehension ceiling                                           |
| Force Graph                                                                   | 500           | O(n log n) simulation cost                                             |
| Waterfall, Choropleth                                                         | 500           | Sequential/geographic readability                                      |
| Gauge, Bullet                                                                 | 1             | Single value (no `recordLimit` exposed)                                |

### Themes

Four built-in color palettes:

| Theme                   | Colors                                                   |
| ----------------------- | -------------------------------------------------------- |
| **Salesforce Standard** | Brand blue, orange, green, red, purple, pink, cyan, lime |
| **Warm**                | Reds, oranges, yellows                                   |
| **Cool**                | Blues, purples, cyans                                    |
| **Vibrant**             | High-contrast mixed colors                               |

Custom colors via `advancedConfig`:

```json
{
  "customColors": ["#FF5733", "#33FF57", "#3357FF"]
}
```

## 🏗️ Under the Hood

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SALESFORCE ORG                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐    ┌──────────────────────────────────┐  │
│  │  Static Resource │    │         Apex Controller          │  │
│  │   (D3.js v7)     │    │   D3ChartController.cls          │  │
│  └────────┬─────────┘    │   - executeQuery(soql)           │  │
│           │              │   - getAggregatedData(GROUP BY)  │  │
│           │              │   - getStatistics(stats)         │  │
│           │              │   - getCorrelation(Pearson r)    │  │
│           │              │   - with sharing (security)      │  │
│           │              └──────────────┬───────────────────┘  │
│           │                             │                       │
│  ┌────────▼─────────────────────────────▼───────────────────┐  │
│  │                    SHARED LWC MODULES                     │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│  │  │ dataService │  │themeService │  │  chartUtils     │   │  │
│  │  │ -aggregate  │  │ -palettes   │  │  -resize        │   │  │
│  │  │ -validate   │  │ -getColors  │  │  -tooltip       │   │  │
│  │  │ -truncate   │  │             │  │  -formatters    │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│  └──────────────────────────┬───────────────────────────────┘  │
│                             │                                   │
│  ┌──────────────────────────▼───────────────────────────────┐  │
│  │              40 CHART COMPONENTS (Phase 1–4)              │  │
│  │  ┌───────┐ ┌─────┐ ┌───────┐ ┌──────┐ ┌─────────┐        │  │
│  │  │ Gauge │ │ Bar │ │ Donut │ │ Line │ │ Scatter │  ···   │  │
│  │  └───────┘ └─────┘ └───────┘ └──────┘ └─────────┘        │  │
│  │  ┌──────┐ ┌─────────┐ ┌────────┐ ┌────────┐ ┌─────────┐  │  │
│  │  │ Area │ │ Funnel  │ │ Radar  │ │ BoxPlt │ │ Heatmap │  ···
│  │  └──────┘ └─────────┘ └────────┘ └────────┘ └─────────┘  │  │
│  │  ┌─────┐ ┌──────────┐ ┌────────┐ ┌───────┐ ┌───────┐     │  │
│  │  │ Pie │ │ Sunburst │ │ Bubble │ │ Chord │ │ Gantt │  ···│  │
│  │  └─────┘ └──────────┘ └────────┘ └───────┘ └───────┘     │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Data flow:**

1. **Server-preferred path** (when `objectApiName` + field config available) — aggregation, statistics, and correlation are computed in Apex; only pre-bucketed results cross the wire.
2. **Client-side path** (`recordCollection` or `soqlQuery`-only) — raw records flow through `dataService.validateData()` → `truncateData()` → `aggregateData()`, then D3 renders into an empty `<div>`.

### Shared Modules

#### dataService

```javascript
import {
  validateData,
  prepareData,
  aggregateData,
  CHART_LIMITS,
  OPERATIONS
} from "c/dataService";

const { data, valid, error } = prepareData(records, {
  requiredFields: ["Amount"],
  limit: CHART_LIMITS.HISTOGRAM // or pass a custom limit
});
const chartData = aggregateData(records, "StageName", "Amount", OPERATIONS.SUM);
```

#### themeService

```javascript
import { getColors, createColorScale, THEMES } from "c/themeService";

const colors = getColors("Warm", 5);
const colorScale = createColorScale("Salesforce Standard", categories);
```

#### chartUtils

```javascript
import {
  formatNumber,
  formatCurrency,
  formatPercent,
  createTooltip
} from "c/chartUtils";

formatNumber(1500000); // "1.5M"
formatCurrency(50000); // "$50,000"
```

### Project Structure

```
d3-lwc-soql/
├── force-app/main/default/
│   ├── classes/
│   │   ├── D3ChartController.cls
│   │   └── D3ChartControllerTest.cls
│   ├── lwc/
│   │   ├── d3Lib/              # D3.js loader
│   │   ├── dataService/        # Data processing, limits, aggregation
│   │   ├── themeService/       # Color palettes + sequential ramps
│   │   ├── chartUtils/         # Shared utilities (tooltips, resize, formatting)
│   │   ├── d3GaugeSoql/        # Phase 1
│   │   ├── d3BarChartSoql/
│   │   ├── d3DonutChartSoql/
│   │   ├── d3LineChartSoql/
│   │   ├── d3ScatterPlotSoql/
│   │   ├── d3HistogramSoql/
│   │   ├── d3TreemapSoql/
│   │   ├── d3SankeySoql/
│   │   ├── d3ForceGraphSoql/
│   │   ├── d3ChoroplethSoql/
│   │   ├── d3AreaChartSoql/    # Phase 2
│   │   ├── d3StackedBarChartSoql/
│   │   ├── d3FunnelChartSoql/
│   │   ├── d3RadarChartSoql/
│   │   ├── d3HeatmapSoql/
│   │   ├── d3BoxPlotSoql/
│   │   ├── d3WaterfallChartSoql/
│   │   ├── d3BulletChartSoql/
│   │   ├── d3CalendarHeatmapSoql/
│   │   ├── d3SparklineGridSoql/
│   │   ├── d3PieChartSoql/     # Phase 3
│   │   ├── d3HorizontalBarChartSoql/
│   │   ├── d3LollipopChartSoql/
│   │   ├── d3ProgressBarSoql/
│   │   ├── d3DivergingBarChartSoql/
│   │   ├── d3WaffleChartSoql/
│   │   ├── d3SunburstChartSoql/
│   │   ├── d3BubbleChartSoql/
│   │   ├── d3ChordDiagramSoql/
│   │   ├── d3GanttChartSoql/
│   │   ├── d3DotPlotSoql/      # Phase 4
│   │   ├── d3SortedBarChartSoql/
│   │   ├── d3StepChartSoql/
│   │   ├── d3SlopeChartSoql/
│   │   ├── d3StackedHorizontalBarSoql/
│   │   ├── d3IconArraySoql/
│   │   ├── d3NormalizedBarSoql/
│   │   ├── d3VariableColorLineSoql/
│   │   ├── d3BandChartSoql/
│   │   └── d3DifferenceChartSoql/
│   ├── flexipages/              # d3_soql_showcase_1..4 (10 charts each)
│   ├── tabs/                    # d3_soql_showcase_1..4
│   ├── permissionsets/          # D3_Soql_Showcase (tab visibility)
│   └── staticresources/
│       ├── d3                  # D3.js v7 (full build, no file extension)
│       ├── d3Sankey.js         # Sankey layout plugin
│       └── usStates            # US states GeoJSON
├── jest.config.js
├── package.json
└── README.md
```

No `graphqlService` module and no per-chart `fetchMode`/GraphQL surface remain anywhere
in this tree as of v1.0.0 — the hybrid path was stripped repo-wide.

## 🧪 Testing

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage
```

**Test Coverage:** 3,202 tests across 92 suites (unit, integration, and e2e tiers per `*Soql` bundle, covering the Apex/SOQL and server-side aggregation data paths only — no GraphQL tier remains).

> Note: this Jest config runs the full suite — there is no per-component `--testPathPattern` narrowing flag. The pre-commit hook (husky + lint-staged) runs the relevant tests on staged files automatically.

## 📚 References

- [D3.js Documentation](https://d3js.org/)
- [Lightning Web Components Guide](https://developer.salesforce.com/docs/component-library/documentation/en/lwc)
- [SLDS Design Tokens](https://www.lightningdesignsystem.com/design-tokens/)

## 📄 License

MIT

---

_Built with ⚔️ by Excalibur_
