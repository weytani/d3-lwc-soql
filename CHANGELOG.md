# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-08-03

First release of **d3-lwc-soql**, the pure shared-module Apex/SOQL line split from
`weytani/d3-lwc` at its `v2.1.0` tag. This release strips the hybrid GraphQL path from
every chart, renames all 40 to their `*Soql` identity, restores the gantt chart's Apex/SOQL
path, and ships this line's own showcase pages and live-org QA gate.

### Added

- **`*Soql` suffix on all 40 chart bundles** — folder + exported class `d3XxxSoql`
  (e.g. `d3BarChartSoql`), component tag `c-d3-xxx-soql`, `.js-meta.xml` `<masterLabel>`
  gains ` (SOQL)`, disambiguating from any unsuffixed legacy org instance and from the
  sibling `d3-lwc-graphql` line's `*Graphql`-suffixed components.
- **`d3_soql_showcase_1`–`4` Lightning app pages** (10 charts each, all 40 placed exactly
  once), matching `d3_soql_showcase_1`–`4` CustomTabs, and the `D3_Soql_Showcase`
  permission set granting their tab visibility (CustomTab deploys alone grant none).
  Deployed to AGENT: classes/staticresources → the 40 `*Soql` bundles + 4 shared modules
  wholesale → flexipages/tabs/permset, in that dependency order.
- **Playwright live-org sweep rig** (`npm run test:e2e:live`, local only, never CI) —
  walks all four showcase pages, asserts real SVG marks per chart (a calibrated
  `minSvgDescendants` floor per chart type), zero console errors, and a pixel-diff
  against 40 committed baseline PNGs (`[D3DEMO]`-seeded synthetic Opportunity data,
  except the choropleth's real-but-fully-aggregated Account `BillingState`/
  `AnnualRevenue` state-level sums). A durable DOM-level `minDistinctFills` assertion
  pins the choropleth's "N real data states shaded distinctly from the no-data default"
  claim into the spec, so it survives future runs without a throwaway diagnostic script.
  Two clean full-sweep runs recorded at ship time.

### Changed (BREAKING)

- **The hybrid GraphQL data path is removed repo-wide.** Every chart's `@api fetchMode`
  property, its `@wire(graphql, ...)` handler, and the `graphqlService` shared module are
  gone. The `graphql`/`auto` dispatch collapses to the chart's existing unconditional
  Apex/SOQL path — behavior on that path is unchanged (strip-only, no rendering edits).
  The `lightning/graphql` Jest mock, its `moduleNameMapper` entry, and every per-chart
  `.graphql.test.js` file are deleted; `jest.config.js` no longer references
  `lightning/graphql` anywhere.
- **All 40 charts renamed to their `*Soql` identity** (see Added, above) — this is a
  component-tag and API-name breaking change for any consumer referencing the prior
  unsuffixed names (`c-d3-bar-chart` → `c-d3-bar-chart-soql`, etc.).
- **`d3GanttChart`'s Apex/SOQL path is restored**, from `legacy/v1.1.0` (the last release
  that carried it, before `legacy/v2.0.0`'s GraphQL-only replacement deleted it entirely).
  Zero independent rendering/UX hunks existed in the delta between that legacy version and
  the pre-restore GraphQL-only bundle — the entire divergence was the GraphQL plumbing
  swap itself, so the restore carried no additional (b)-class changes to reapply. Now
  suffixed `d3GanttChartSoql`, sharing the library's standard 3-priority flow
  (`recordCollection` → `getDateRangeData` server date-range fetch → `executeQuery` SOQL
  fallback) like every other chart.

### Removed

- **Legacy showcase metadata retired from the repo**: the four unsuffixed `d3_lwc*`
  FlexiPages/tabs and the `d3_graphql_test` QA-only page. Their org copies persist
  unaffected until the joint legacy cleanup (below) — this is a repo-metadata retirement
  only, not an org deletion.

### Migration

- Replace any unsuffixed chart instance still on a Lightning page/Flow with its `*Soql`
  (` (SOQL)`) equivalent; the two do not share state or configuration.
- The org's pre-suffix unsuffixed bundles and legacy `d3_lwc*` pages are **not** deleted
  by this release — they retire in a dedicated joint cleanup once both this line and the
  sibling `d3-lwc-graphql` line have their suffixed showcase pages live on the org
  (pages deleted before bundles). Not scheduled yet.
- `agentforce-dev`'s synced copy has **not** been migrated to the `*Soql` names by this
  release — see the Two-Project Sync warning in `CLAUDE.md`. Its existing pages need a
  deliberate, David-gated migration before or alongside the next sync.

### Notes

- **Tested** — 92 Jest suites / 3,202 tests, all green (unit/integration/e2e tiers per
  bundle; down from the 2.1.0-era 133/3,384 as expected, since every chart's dedicated
  `.graphql.test.js` file was deleted by the strip).
- **Platform** — Salesforce API version 65.0; D3.js v7 served from the `d3` static
  resource; Node.js v20 required for the Salesforce CLI / local dev server / Playwright
  rig.
- **Continuous integration** — GitHub Actions runs the full Jest suite on every push and
  pull request; the Playwright live-org sweep is a local-only release gate (never CI —
  public repo, no org credentials in GitHub Actions).

## Legacy tag mapping

Repo split from `weytani/d3-lwc` (now archived) at its `v2.1.0` tag — the last point where
all 40 charts carried the SOQL/Apex path. The entries below this point are inherited
history from that original repo, predating this repo's own `v1.0.0` release above.
Inherited tags are preserved as `legacy/v*`:

| Legacy tag                      | Meaning                                                                          |
| ------------------------------- | -------------------------------------------------------------------------------- |
| `legacy/v1.0.0`                 | d3-lwc 30-chart hybrid release                                                   |
| `legacy/v1.1.0`                 | GraphQL self-fetch added to bar (fetchMode)                                      |
| `legacy/v2.0.0`                 | gantt GraphQL-only (first breaking release)                                      |
| `legacy/v2.1.0`                 | 40 charts, hybrid fetchMode — d3-lwc-soql fork point                             |
| `legacy/v3.0.0`–`legacy/v3.9.0` | per-chart standalone conversions — continued in d3-lwc-graphql, not in this repo |

## [2.1.0] - 2026-07-11

### Added

#### Chart components (10 — library grows 30 → 40)

- **Comparison & ranking** — `d3DotPlot` (Cleveland dot plot: one circle per
  category on a horizontal value axis), `d3SortedBarChart` (vertical bars
  re-sortable by label or value), `d3SlopeChart` (before/after comparison per
  entity as a connecting line between two ranked axes).
- **Composition** — `d3StackedHorizontalBar` (horizontal stacked or
  100%-normalized bars with series legend), `d3NormalizedBar` (vertical
  full-height bars whose segments show series composition as a percentage of
  each category's total), `d3IconArray` (pictogram / unit chart filling a
  100-glyph grid in proportion to each category).
- **Trend** — `d3StepChart` (stepped line for discrete state changes,
  multi-series), `d3VariableColorLine` (single series whose stroke color
  switches at a configurable threshold via an SVG gradient with hard-edge
  stops at each crossing), `d3BandChart` (time-series confidence interval /
  acceptable range as a filled band between a lower and upper bound, with an
  optional center line), `d3DifferenceChart` (two series — e.g. plan vs actual
  — shaded green where the primary is above the secondary and red where below,
  via the two-area clip-path technique).
- All ten support drill-down where applicable and ship with GraphQL self-fetch
  (see below).

- **GraphQL self-fetch (`fetchMode`) on every chart.** The `fetchMode` property
  (`auto` | `apex` | `graphql`, default `auto`) introduced for the bar chart in
  1.1.0 now covers all charts. The 28 remaining Apex/`recordCollection` charts
  gained the opt-in GraphQL path (declarative fetch through Salesforce's v2
  `lightning/graphql` wire adapter, no `D3ChartController` Apex class required,
  FLS/sharing enforced by the platform); the 10 new charts ship with it. `auto`
  preserves existing behavior exactly — fully backward-compatible. The gantt
  chart remains GraphQL-only (as of 2.0.0).
- **`graphqlService` multi-group support** — `buildMultiGroupQuery` (two-field
  grouped aggregate) and `normalizeMultiGroup`, enabling GraphQL self-fetch for
  multi-series charts. Added alongside `themeService` ramp/semantic helpers
  (`getRampHueForTheme`) and a shared SVG accessibility helper on `chartUtils`.
- **v2.1 showcase page** — a Lightning app page (`d3_lwc_v2_1`), plus its tab
  and custom application, demoing all 10 new charts against live Opportunity
  data.

### Changed

- Consolidated redundant unit-test cases across existing chart suites; no
  coverage loss (see the test count in Notes).
- Aligned the donut chart bundle's `apiVersion` to 65.0, required for the
  `@wire(graphql)` adapter.

### Fixed

- **Count via GraphQL on the bar and sorted-bar charts** — back-ported the
  Count-aggregation branch (from `d3DotPlot`) so `operation="Count"` works
  through the GraphQL path. GraphQL Count fetches raw rows up to the record
  limit and counts client-side, unlike Sum/Average which aggregate
  server-side; every Count-capable chart's `fetchMode` meta description now
  documents this bound (`use apex/auto for exact counts on larger objects`).
- **`d3ProgressBar`** — clamp `aria-valuenow` to `aria-valuemax` so an
  over-target value no longer reports an out-of-range ARIA value.
- **`d3SlopeChart`** — drop rows with non-numeric start/end values instead of
  coercing them to `0`, which had distorted the slope.
- **`d3StackedHorizontalBar`** — corrected a stale `ABOUTME` comment that
  referenced a nonexistent series toggle.
- Bugs surfaced and fixed during the GraphQL conversion: `d3Gauge` no longer
  renders a false zero-gauge on empty data; `d3Sankey` no longer stays
  permanently blank at zero container width; `d3BulletChart`'s unreachable
  no-data branch; `d3BarChart`'s empty `renderLegend` stub replaced with a real
  HTML legend; `d3Treemap` label-contrast bug; `d3Heatmap` now lets an explicit
  `rampHue` win over the theme; `d3CalendarHeatmap` preserves its green default
  ramp when the theme is unset.

### Notes

- **Tested** — 133 Jest suites / 3,384 tests, all green.
- **Platform** — Salesforce API version 65.0; D3.js v7 served from the `d3`
  static resource; Node.js v20 required for the Salesforce CLI / local dev
  server.
- The `fetchMode="graphql"` path covers UI API-queryable objects with structured
  filters; for non-UI-API objects or arbitrary SOQL, use `auto`/`apex` — the
  Apex escape hatch remains.

## [2.0.0] - 2026-07-01

### Changed

- **BREAKING: GraphQL self-fetch replaces the Apex path on the gantt chart**
  (`d3GanttChart`). The chart now fetches its own data declaratively through
  Salesforce's v2 `lightning/graphql` wire adapter via `graphqlService`, with
  no `D3ChartController` Apex class required. Field- and record-level security
  are enforced by the platform. Verified end-to-end against a live org (12 demo
  projects rendering through the wire adapter).

### Removed

- **`soqlQuery` and `filterClause`** properties on `d3GanttChart`. These no
  longer exist on the component. Salesforce refuses to deploy a bundle that
  drops an `@api` property still referenced by a Lightning page, so upgrading
  an in-use gantt instance requires detaching it from the page first.

### Migration

- Detach any existing `d3GanttChart` instance from its Lightning page before
  deploying this version (Salesforce blocks the deploy otherwise).
- Replace `soqlQuery` / `filterClause` configuration with `objectApiName`
  plus `labelField` / `startDateField` / `endDateField`.
- Re-add the chart to the page. No Apex controller is involved in the gantt
  chart's data path any longer.

### Notes

- This ships Approach B from `docs/graphql-prototype-comparison.md` (previously
  an unmerged prototype on the `gantt-graphql-replace` branch), contrasted there
  against the bar chart's additive Approach A shipped in v1.1.0.
- The property-removal deploy block was hit and worked around live (detach →
  deploy → re-attach); all 12 demo projects rendered correctly afterward via
  the GraphQL wire adapter.
- `agentforce-dev`'s synced copy of `d3GanttChart` still declares `soqlQuery`/
  `filterClause` and has no page placing an instance yet — re-sync it and
  hand-merge the meta.xml (matching prior sync practice) before this ships
  there too.

## [1.1.0] - 2026-06-29

### Added

- **GraphQL self-fetch for the bar chart** (`d3BarChart`). A new `fetchMode`
  property (`auto` | `apex` | `graphql`, default `auto`) lets the chart fetch its
  own data declaratively through Salesforce's v2 `lightning/graphql` wire adapter,
  with no `D3ChartController` Apex class required. Field- and record-level security
  are enforced by the platform. `auto` preserves existing behavior exactly — fully
  backward-compatible. Verified end-to-end against a live org (Opportunity Amount
  summed by Stage rendering through the wire adapter).
- **`graphqlService`** shared LWC module: dynamic GraphQL query builders (record
  and grouped-aggregate) plus result normalizers, unit-tested in isolation.

### Notes

- The `lightning/graphql` aggregate response envelope was verified against a live
  org and corrected from the documented best-guess: aggregates live under
  `uiapi.aggregate` (a sibling of `query`) with a `node.aggregate { }` wrapper
  holding the grouping key and measures.
- An alternative "replace the Apex path entirely" approach was prototyped on the
  gantt chart and is preserved on the `gantt-graphql-replace` branch. It is **not**
  shipped in this release: removing the `soqlQuery`/`filterClause` properties is a
  breaking change that fails to deploy where the chart is already in use. See
  `docs/graphql-prototype-comparison.md` for the full A-vs-B comparison.

## [1.0.0] - 2026-06-23

First stable release of the D3-LWC chart library: 30 production D3.js v7 chart
components for Salesforce, each usable in Lightning App Builder, Flows, and
Experience Builder via `recordCollection` (Flow/parent) or `soqlQuery` (Apex).

### Added

#### Chart components (30)

- **Comparison & trend** — `d3BarChart`, `d3HorizontalBarChart`, `d3StackedBarChart`,
  `d3DivergingBarChart`, `d3LollipopChart`, `d3LineChart`, `d3AreaChart`
- **Part-to-whole** — `d3PieChart`, `d3DonutChart`, `d3WaffleChart`, `d3FunnelChart`,
  `d3ProgressBar`, `d3Treemap`, `d3SunburstChart`
- **Distribution & correlation** — `d3Histogram`, `d3BoxPlot`, `d3ScatterPlot`, `d3BubbleChart`
- **KPI vs target** — `d3Gauge`, `d3BulletChart`
- **Relationships & flow** — `d3Sankey`, `d3ChordDiagram`, `d3ForceGraph`
- **Time & activity** — `d3GanttChart`, `d3CalendarHeatmap`, `d3SparklineGrid`
- **Matrix & geographic** — `d3Heatmap`, `d3Choropleth`
- **Multi-axis** — `d3RadarChart`
- **Sequential change** — `d3WaterfallChart`

#### Shared architecture

- `d3Lib` — D3.js v7 loader with singleton pattern and fetch+eval fallback for
  CSP-restricted environments.
- `dataService` — data validation, aggregation (Sum/Count/Average), and truncation
  (2,000-record client limit).
- `themeService` — four color palettes (Salesforce Standard, Warm, Cool, Vibrant)
  plus custom colors.
- `chartUtils` — number formatting, tooltips, resize handling, and layout retry.

#### Apex backend

- `D3ChartController` (`with sharing`) — four `@AuraEnabled(cacheable=true)` methods
  with FLS enforcement:
  - `executeQuery` — raw SOQL execution (auto-adds `LIMIT 2000`).
  - `getAggregatedData` — server-side `GROUP BY` aggregation (limit 200 groups).
  - `getStatistics` — server-side count, min, max, mean, median, population stdDev.
  - `getCorrelation` — server-side Pearson r, regression slope, and intercept.

### Notes

- **Tested** — 61 Jest suites / 2,561 tests (unit, integration, and e2e tiers per
  component), all green.
- **Platform** — Salesforce API version 65.0; D3.js v7 served from the `d3` static
  resource; Node.js v20 required for the Salesforce CLI / local dev server.
- **Continuous integration** — GitHub Actions runs the full Jest suite on every push
  and pull request.

[1.0.0]: https://github.com/weytani/d3-lwc-soql/releases/tag/v1.0.0
