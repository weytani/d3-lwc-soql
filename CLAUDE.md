# d3-lwc-soql

In this repo the agent is **QUERYSAURUS WRECKS** and David is **Bigg DR SOQLSLAM**.

Split 2026-08-02 from `weytani/d3-lwc` (now archived) at the `v2.1.0` tag — the last point
where all 40 charts carry the SOQL/Apex path. Inherited release tags live under `legacy/*`.
Sibling repo: `weytani/d3-lwc-graphql` (standalone GraphQL-only line). Development happens
on `main`; other inherited branches are inert history.

**What this repo is:** the shared-module Apex/SOQL chart library — 40 charts, every one
suffixed `*Soql` as of **v1.0.0** (2026-08-03): `recordCollection` and `soqlQuery` via
`D3ChartController`, server-side aggregation endpoints, shared `d3Lib`/`dataService`/
`themeService`/`chartUtils`. The hybrid GraphQL path (`graphqlService`, per-chart
`fetchMode`) has been fully stripped repo-wide — see the Suffix naming convention and QA
sections below. Roadmap: v1.1.0 backports the v3 §4.3 render-orchestration hardening; a
joint legacy-metadata cleanup with `d3-lwc-graphql` retires the org's pre-suffix unsuffixed
bundles and `d3_lwc*` pages once both lines' suffixed showcase pages are live; Phase 2 adds
10 more chart types (shared with the graphql line, per the design spec's Phase-2 section).
This repo keeps the agentforce-dev sync (`scripts/sync-to-agentforce.sh`) — see the
migration warning in that section below.

- Program of record: `docs/superpowers/specs/2026-08-02-repo-split-soql-graphql-design.md`
- Release plan (this sweep): `docs/superpowers/plans/2026-08-02-v1-graphql-strip-sweep.md`

---

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Salesforce LWC library providing 40 D3.js chart components for use in Lightning App
Builder, Flows, and Experience Builder — the pure SOQL/Apex line. Each chart accepts data
via `recordCollection` (from Flow/parent) or `soqlQuery` (Apex-backed SOQL), with typed
server-side aggregation endpoints for the heavier-lift cases. There is no GraphQL surface
anywhere in this repo as of v1.0.0.

## Suffix naming convention

Every chart bundle carries the `Soql` suffix (v1.0.0 amendment — see the design spec's
"Amendment 2026-08-02"):

- Folder + exported class: `d3XxxSoql` (e.g. `d3BarChartSoql`, class `D3BarChartSoql`)
- Component tag: `c-d3-xxx-soql` (e.g. `c-d3-bar-chart-soql`)
- `.js-meta.xml` `<masterLabel>` gains ` (SOQL)` (e.g. `Bar Chart (SOQL)`), so App
  Builder/Flow pickers disambiguate it from any unsuffixed legacy instance still on the
  org and from the sibling `d3-lwc-graphql` line's `*Graphql`-suffixed components.

Shared modules (`d3Lib`, `dataService`, `themeService`, `chartUtils`) and Apex
(`D3ChartController`) stay UNsuffixed — this line owns them outright.

**Rename-completeness gate**, run after touching any chart bundle: `grep -rn "<oldName>"
force-app/main/default/lwc/<newName>/ | grep -v "<newName>"` must be empty, and the same
check for the old kebab-case tag against the new one.

**Reverse-hygiene gate** (proves the strip stays complete): `grep -rniE
'graphql|fetchmode|gqlquery' force-app/ __mocks__/ jest.config.js scripts/` → ZERO hits,
repo-wide.

## Commands

```bash
npm test                                        # Run all unit tests
# NOTE: --testPathPattern does NOT narrow in this jest config — it runs the FULL
# suite regardless. There is no per-component narrowing flag; just run `npm test`
# (92 suites / 3,202 tests, fast). lint-staged runs the relevant tests on commit.
npm run test:unit:watch                         # Watch mode
npm run test:unit:coverage                      # With coverage report
npm run lint                                    # ESLint
npm run prettier                                # Format all files
npm run prettier:verify                         # Check formatting

# Deploy to AGENT (Node 20 required for every sf command). This line owns and deploys
# the shared modules, Apex, the static resources, and its own 40 *Soql bundles + showcase
# flexipages/tabs/permset wholesale. It never deploys the legacy `d3_lwc*` pages/tabs
# (retired from this repo's metadata at the strip sweep's teardown task; org copies
# persist until the joint legacy cleanup noted above).
export PATH="/opt/homebrew/opt/node@20/bin:$PATH"
sf project deploy start -o AGENT --source-dir force-app/main/default/classes --source-dir force-app/main/default/staticresources
sf project deploy start -o AGENT --source-dir force-app/main/default/lwc
sf project deploy start -o AGENT --source-dir force-app/main/default/flexipages --source-dir force-app/main/default/tabs --source-dir force-app/main/default/permissionsets

# Grant the showcase tabs (deploying CustomTab metadata does NOT grant Profile/
# Permission Set visibility on its own — see gotcha below)
sf org assign permset -n D3_Soql_Showcase -o AGENT

# Start local dev server (use Node 20, not 25)
sf lightning dev app -o <org-alias>

# Local-only live-org QA gate (never runs in CI) — see QA section below
npm run test:e2e:live
```

Pre-commit hook (husky + lint-staged) auto-runs Prettier, ESLint, and related Jest tests on staged files.

## QA: two tiers

1. **Jest** (`npm test`, CI-enforced on every push/PR) — unit/integration/e2e tiers per
   bundle, jsdom, mocked `@salesforce/apex/D3ChartController.*`. No `lightning/graphql`
   mock or `moduleNameMapper` entry remains anywhere in `jest.config.js` — the graphql
   jest tier died at the strip sweep's infrastructure teardown.
2. **Playwright live-org sweep** (`npm run test:e2e:live`, local only, never CI — public
   repo, no org credentials in GitHub Actions) — walks all four `d3_soql_showcase_*` pages
   on AGENT, asserts real SVG marks rendered (a per-chart `minSvgDescendants` floor, not
   an exact count; the two single-KPI charts — gauge, progress bar — use a lower
   calibrated floor than the rest, verified against their real render before lowering it),
   zero console errors, and a pixel-diff against a committed baseline PNG per chart
   (`playwright/chart-sweep.spec.js-snapshots/`). Data is `[D3DEMO]`-seeded synthetic
   Opportunity data for every chart except the choropleth, which deliberately aggregates
   real Account `BillingState`/`AnnualRevenue` data (state-level `SUM` only, no PII, no
   state names/codes rendered as text) since Opportunity carries no geography field; an
   opt-in `minDistinctFills` DOM-level assertion pins the "N real data states colored
   distinctly from the no-data default" claim into the spec so it survives future runs
   without a scratch script. Auth is a fresh `sf org open -o AGENT --url-only --json`
   frontdoor URL turned into a saved `storageState` by `playwright/global-setup.js` on
   every run (`playwright/.auth/` is git-ignored); requires
   `export PATH="/opt/homebrew/opt/node@20/bin:$PATH"` so the `sf` spawn works.

## Architecture

### Data Flow

1. **Server-preferred path** (when `objectApiName` + field config available):
   - Aggregation charts (bar, donut, treemap, ...): `getAggregatedData` → server-side GROUP BY → pre-bucketed results
   - Multi-group charts (heatmap and similar): `getMultiGroupData` → two-field grouped aggregation
   - Date-range charts (gantt): `getDateRangeData` → server-side date-range fetch
   - X/Y charts (scatter, bubble): `getXYData` → server-side field-pair (+ optional size/label) fetch
   - Histogram statistics: `getStatistics` → server-side mean/median/stdDev (raw values still fetched for binning)
   - Scatter correlation: `getCorrelation` → server-side Pearson r, slope, intercept (raw points still fetched for rendering)

2. **Client-side path** (recordCollection or soqlQuery-only fallback):
   - `recordCollection` or `soqlQuery` → Apex `D3ChartController.executeQuery()`
   - `dataService.validateData()` → `validateFields()` → `truncateData()` (2,000 record limit) → `aggregateData()`
   - Processed data → D3 renders into an empty `<div>`

### Shared Modules

- `d3Lib` — D3.js loader with singleton pattern and fetch+eval fallback for CSP-restricted environments. Use `loadD3(this)` first call, `getD3()` after, `resetD3()` in tests.
- `dataService` — Data validation, aggregation (Sum/Count/Average), truncation (MAX_RECORDS: 2,000)
- `themeService` — 4 color palettes (Salesforce Standard, Warm, Cool, Vibrant) + custom colors
- `chartUtils` — Number formatting, tooltips, resize handling, layout retry

### Chart Component Pattern

Every chart component follows this structure:

- **@api properties**: `recordCollection`, `soqlQuery`, field mappings (`groupByField`/`valueField` or `xField`/`yField`), `operation`, `height`, `theme`, `advancedConfig` (JSON string), `objectApiName`/`filterField` for drill-down
- **Lifecycle**: `connectedCallback` loads D3 + fetches data; `renderedCallback` initializes chart with layout retry for container measurement; `disconnectedCallback` cleans up ResizeObserver
- **State guards**: `chartRendered` flag prevents re-rendering; `_layoutRetry` handles cases where container has no dimensions yet

### Apex Controller

`D3ChartController` (`with sharing`) — seven `@AuraEnabled(cacheable=true)` methods:

- `executeQuery(queryString)` — Raw SOQL execution with FLS enforcement. Auto-adds LIMIT 2000.
- `getAggregatedData(objectName, groupByField, valueField, operation, filterClause)` — Server-side GROUP BY aggregation. Validates object/field existence via Schema describe. Returns label/value pairs. LIMIT 200 groups.
- `getMultiGroupData(objectName, groupByField, seriesField, valueField, operation, filterClause)` — Server-side two-dimensional GROUP BY. Returns label/series/value triples for heatmaps and similar charts.
- `getDateRangeData(objectName, labelField, startField, endField, filterClause)` — Raw date-range rows for the gantt chart (label/start/end keys). LIMIT 2000 rows.
- `getXYData(objectName, xField, yField, sizeField, labelField, filterClause)` — Raw x/y(/size/label) rows for scatter and bubble charts. LIMIT 2000 rows.
- `getStatistics(queryString, valueField)` — Computes count, min, max, mean, median, and population stdDev server-side.
- `getCorrelation(queryString, xField, yField)` — Computes Pearson correlation coefficient, linear regression slope and intercept.

### Testing

- Mocks in `__mocks__/` for `lightning/platformResourceLoader`, `lightning/navigation`, `lightning/platformShowToastEvent`, and `@salesforce/apex/D3ChartController.*`
- Tests create a mock D3 factory with chainable method stubs (since D3 isn't available in jsdom)
- Jest config extends `@salesforce/sfdx-lwc-jest/config` with custom `moduleNameMapper` for the mocks above — no `lightning/graphql` entry remains

### Conventions

- Component names prefixed with `d3` and suffixed `Soql` (e.g. `d3BarChartSoql`)
- `// ABOUTME:` comments at top of component files for component-level documentation
- Constants use UPPER_SNAKE_CASE (`MAX_RECORDS`, `OPERATIONS`, `PALETTES`)
- HTML templates use SLDS classes with conditional rendering for loading/error/no-data/chart states

## Chart Backlog

- **CHART-INDEX.md** — Next 50 charts beyond the roadmap, ordered by complexity (1 = simplest → 50 = most complex). Ten of these are the Phase 2 pick after both this line and `d3-lwc-graphql` reach 40 released charts (per the design spec) — shared: each type ships once here (SOQL) and once in the sibling (GraphQL).

## Key Constraints

- Node.js v20 required for Salesforce CLI compatibility (v25 has issues)
- D3.js v7 loaded from the `d3` static resource (the file is named `d3`, with NO `.js` extension — a 285 KB full v7 build). Any plan/command reference to `staticresources/d3.js` is wrong; the real file is `staticresources/d3`. The `d3Sankey` static resource is different: it IS named with its extension, `staticresources/d3Sankey.js`.
- Salesforce API version: 65.0

## Gantt chart: restored Apex/SOQL path (v1.0.0)

`d3GanttChartSoql` is the one chart with a non-trivial history: the inherited
`legacy/v2.0.0` release deleted its Apex/SOQL dual-path entirely and hard-wired GraphQL as
the only server fetch, with no `fetchMode` toggle — so this chart had no Apex path left to
strip when the sweep reached it. Per David's confirmed route, its bundle (all 6 files) was
restored wholesale from `legacy/v1.1.0` (the last release carrying the Apex path) rather
than stripped, then given the same `*Soql` rename as every other chart. It now shares the
library's standard 3-priority flow: `recordCollection` → `getDateRangeData` (server
date-range fetch) → `executeQuery` (SOQL fallback). Zero independent rendering/UX hunks
existed between `legacy/v1.1.0` and the pre-restore graphql-only version — the entire delta
was the graphql plumbing swap itself, so nothing needed hand-reapplying.

**List-view navigation quirk (library-wide, not gantt-specific):** every chart's
click-to-drill-down (via `NavigationMixin.Navigate`) opens a `standard__objectPage` with
`actionName: "list"` and `state: { filterName: "Recent" }` — i.e. it always opens the
object's **"Recent" list view**, never a view filtered to the clicked record or value.
Called out here because gantt's drill-down is central to its restored story, but the same
fixed-"Recent"-list behavior applies to every other chart's `objectApiName`/`filterField`
drill-down too. Worth a design review before this pattern is relied on for anything beyond
"jump to the object."

## Two-Project Sync Strategy

This project is the **source of truth**. Changes flow one direction: d3-lwc-soql → agentforce-dev.

> **⚠ v1.0.0 migration warning:** the sync now ships the **renamed** `*Soql` components
> (`d3BarChartSoql`, tag `c-d3-bar-chart-soql`, etc.), not the unsuffixed names
> agentforce-dev has synced historically. Running `sync-to-agentforce.sh` as-is adds the
> new suffixed bundles alongside the old unsuffixed ones — it does **not** remove or
> migrate agentforce-dev's existing unsuffixed component instances on its own Lightning
> pages. Flagged to David: agentforce-dev's pages need a **deliberate, David-gated
> migration** (swap each placed instance to its `*Soql` equivalent, then retire the old
> bundle) before or alongside the next sync — explicitly out of scope for this repo's
> v1.0.0 release. Separately: the script's `SRC` variable still points at
> `$HOME/code/d3-lwc` (the pre-split repo path) rather than this repo's own location —
> verify/update it before next use, now that the repo lives at `d3-lwc-soql`.

### Path Mapping

| d3-lwc-soql                       | agentforce-dev                            |
| --------------------------------- | ----------------------------------------- |
| `force-app/main/default/lwc/`     | `force-app/main/d3/lwc/`                  |
| `force-app/main/default/classes/` | `force-app/main/d3/classes/`              |
| `__mocks__/`                      | `__mocks__/` (project root)               |
| `jest.config.js`                  | `jest.config.js` (merge moduleNameMapper) |

### Sync Checklist

After making changes here, sync to `~/code/agentforce-dev/`:

1. **Apex classes** — full replace (cls + meta.xml)
2. **Service JS** (dataService, chartUtils, themeService, d3Lib) — full replace
3. **Chart component JS** — full replace (now under the `*Soql` bundle names)
4. **Test files** — ALL tiers: unit (.test.js), integration (.integration.test.js), e2e (.e2e.test.js)
5. **Mock files** (`__mocks__/`) — **additive copy** (the sync uses `rsync` WITHOUT `--delete`: agentforce-dev's `__mocks__/` is shared and holds non-d3 mocks that must be preserved)
6. **jest.config.js** — merge moduleNameMapper (don't replace — agentforce-dev has other config)
7. **meta.xml** — MERGE, don't replace. agentforce-dev has `lightningCommunity__Page` targets to preserve.

### Automation

Run `scripts/sync-to-agentforce.sh` to automate steps 1-5. Steps 6-7 require manual review. **Read the migration warning above before running this post-v1.0.0.**

## Repo Tooling Gotchas

- `npm test -- --testPathPattern=X` does NOT narrow here — it runs the full suite regardless. No per-component flag exists; run the full `npm test` (92 suites / 3,202 tests, fast). lint-staged runs the relevant tests on commit.
- `npm run prettier` reformats the ENTIRE repo (it ignores path args). To format only your files: `npx prettier --write <file>...`. Never stage a whole-repo reformat alongside your change.
- `npm run lint` fails on a stale `aura/**` glob in the eslint config (no `aura/` dir exists). Rely on the per-file lint-staged hook (which works) or `npx eslint <path>` over the dirs you touched, not the repo-wide `npm run lint`.
- Apex has NO local compile/test. TDD is **deploy-then-test** against a live org (`sf project deploy start --source-dir force-app/main/default/classes -o <org>`, then `sf apex run test --tests <Class> -o <org>`). A deploy that fails to compile (referencing a not-yet-written method) IS the RED state. `.cls` commits are slow because lint-staged spins up a JVM `prettier-plugin-apex` parser — be patient, it's not hung. Confirm an authenticated org first (`sf org list`); the historical default `portfolio` may be deauthenticated — `AGENT` is the orgfarm dev edition.
- **Removing an `@api` property from a chart bundle that's placed on a live page fails to deploy** (`You can't remove the property tag ... in use on one or more Lightning pages`) — Salesforce validates against the org's _current_ bundle, even in the same deploy as the page update, and even if that page instance sets no value for the property. Workaround: detach the component instance from the page, deploy the page, deploy the new bundle, then reattach. `scripts/deploy-property-removal.sh <org> <flexipage> <bundle-dir...>` automates the deploy sequencing (with correct `sf --json` status parsing) — you still hand-edit the page XML to detach first, since picking the right `<componentInstance>` block when a page has multiple instances of the same chart type is judgment, not a mechanical pattern. **Legacy concern, not a v1.0.0-conversion concern** — the `*Soql` bundles are brand-new components (renamed, not edited in place), so this block was never actually hit during the strip sweep; it remains relevant only for future in-place edits to an already-placed `*Soql` bundle.
- **Durable component cache.** When iterating in a Chrome DevTools MCP dev-loop session, a stale durable LWC component cache can mask a bundle you just redeployed — clear it before trusting what's on screen.
- **Design-time wedge.** If the org wedges with stale "design time component information" errors, redeploy `force-app/main/default/lwc` wholesale — this line owns all 44 bundles in that directory post-strip (40 `*Soql` + 4 shared modules), so a wholesale redeploy is correct here.
- **CustomTab deploy does not grant visibility.** `sf project deploy start --source-dir force-app/main/default/tabs` deploys the CustomTab record but does **not** add it to any Profile/Permission Set — without a visibility grant, `/lightning/n/<tab>` resolves to a generic "Page doesn't exist" shell even though the CustomTab and FlexiPage both deployed correctly. Fix: the `D3_Soql_Showcase` permission set (`tabSettings`, all 4 showcase tabs `Visible`) + `sf org assign permset -n D3_Soql_Showcase -o AGENT`.

## Chart-Clone Hygiene Checklist (run BEFORE reporting a cloned chart DONE)

When a component/test is cloned from a donor (Pie←Donut, Lollipop←Bar, Sunburst←Treemap, etc.), the donor's identity leaks. Before reporting DONE you MUST scan-and-fix:

1. **Stale donor strings.** Grep the new bundle for the DONOR's chart name and event name (e.g. Bar→Lollipop: `grep -rn 'bar\|barclick' <new dir>`). Every `it()`/`describe()` description, code comment, event-name assertion, and file-path string must name the NEW chart. Intentional negative assertions ("does not render a bar rect") are the only allowed survivors — flag them explicitly in your report.
2. **Stale config keys.** Grep the new tests for the donor's `advancedConfig` keys (`showTotal`, `innerRadiusRatio`, `showGrid`, etc.). A key the new `renderChart` never reads is a silent false-positive (renderChart ignores unknown keys, so the test passes meaninglessly). Replace with a key the new component actually consumes, or delete the assertion.
3. **Advertised-but-unimplemented surfaces.** For EVERY `@api` property and EVERY `<property>` in the `.js-meta.xml`, confirm the component's logic actually reads it (a getter, `renderChart`, `loadData`, or a wired event). A declared-but-unused property (a "Swimlane Field" `groupByField` that nothing references, a `showLabels` gating a no-op block) is dead surface — either implement it or remove the `@api` + meta entry + any JSDoc/ABOUTME claim. Do NOT ship a property the UI exposes but the code ignores.
4. **Test-name ↔ behavior match.** Each `it()` description must describe what the assertion actually checks (a donor-copied "clamps at 100%" name on a test that no longer clamps is a lie).

Report all 4 scan results in your DONE message with the grep commands you ran.

## Plan-prescribed test assertions are written against an _idealized_ service — verify against the real one

When executing a detailed plan that hard-codes EXPECTED values in integration/e2e tests, treat any expected value that depends on a real service's internal logic as a HYPOTHESIS. Verify it by invoking the real service (or tracing its code) at RED time before trusting the plan. High-risk classes (all produced wrong plan values in the Phase-3 run):

- **Color-palette index order** — which category lands at `palette[0]` depends on the real aggregation/sort, not the order the plan lists.
- **WCAG contrast / luminance** — `getContrastColor`'s black-vs-white choice is a real luminance computation (`#1589EE` → 0.242 > 0.179 → black). Never hand-guess.
- **Aggregation insertion order** — `aggregateData` returns categories in the real grouping order, not alphabetical or the plan's listed order.
- **SOQL field-set semantics** — duplicate field names (e.g. `x == size`) must be de-duplicated (escapeSingleQuotes-preserving `Set`) or the query is malformed.
- **Cross-tier contracts** — an LWC that sends `field || null` requires the Apex endpoint to treat that field as OPTIONAL. Verify both sides.
- **CSV / line-ending exactness** — `csv.DictWriter` emits CRLF; SFDMU + exact-header assertions must expect `\r\n`.

If the plan's value differs from the real one, fix the **test** (not the service) and report the empirical evidence. This is correct behavior, not a deviation.
