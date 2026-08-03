# d3-lwc-soql v1.0.0 GraphQL Strip + Suffix Sweep Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make d3-lwc-soql genuinely the pure SOQL/Apex line: strip the hybrid GraphQL path from all charts, restore d3GanttChart's Apex/SOQL path (David-confirmed: restore from history), rename every chart to its `*Soql` suffixed identity (spec Amendment 2026-08-02), tear down graphql infrastructure, ship this line's showcase pages to AGENT, build the Playwright gate, and release v1.0.0.

**Architecture:** Recipe-driven wave sweep mirroring the proven v3 machinery: a strip+rename recipe hardened on a pilot (bar), four mechanical waves over 38 standard charts, the gantt special case, shared teardown, showcase + live gate. Inventory ground truth (2026-08-02): 39 of 40 charts share one hybrid pattern; `d3GanttChart` is GraphQL-only (no Apex path — legacy v2.0.0 deleted it); shared modules and Apex are already graphql-clean. Org model per the spec amendment: both lines coexist on AGENT under suffixed names; all org work is additive (no detach dances). Spec: `docs/superpowers/specs/2026-08-02-repo-split-soql-graphql-design.md` (§2 + Amendment).

**Tech Stack:** LWC/jest (sfdx-lwc-jest, jsdom), Salesforce CLI (`sf`) against AGENT, @playwright/test, git/gh.

## Global Constraints

- **Public repo.** No org credentials, org URLs, frontdoor URLs, or real record data in any committed file or screenshot; Playwright auth state git-ignored; baselines show only `[D3DEMO]` synthetic data.
- NEVER `--no-verify`; hooks must pass. Conventional commits, imperative mood. One commit per chart in wave tasks.
- **This line OWNS and deploys** the shared modules (`d3Lib`, `dataService`, `themeService`, `chartUtils` — UNsuffixed), the Apex classes (`D3ChartController` etc.), and the `d3` static resource. It never deploys the legacy `d3_lwc*` flexipages.
- Suffix naming: folder/class `d3XxxSoql`, tag `c-d3-xxx-soql`, `masterLabel` gains ` (SOQL)`. Rename-completeness gate per chart: `grep -rn "<oldName>" force-app/main/default/lwc/<newName>/ | grep -v "<newName>"` → zero (and same for old kebab tag vs new).
- Reverse-hygiene gate per chart: `grep -rniE 'graphql|fetchmode|gqlquery|gqlvariables' force-app/main/default/lwc/<newName>/` → ZERO hits.
- Strip = removal, never behavioral change: each chart's remaining unit/integration/e2e tests pass with only mechanical rename edits (imports, tags, name strings). A test needing a BEHAVIORAL edit to pass is a finding to report, not silently fix. The §4.3 render-hardening backport is v1.1.0, a separate plan.
- Shared modules and Apex are verified graphql-clean — DO NOT touch them.
- `jest.config.js`'s `"^lightning/graphql$"` mapper line and `__mocks__/lightning/graphql.js` (+ `graphqlStub` self-test) stay until Task 9 teardown — per-chart `.graphql.test.js` files need them mid-sweep.
- **Node 20 for every `sf` command** (`export PATH="/opt/homebrew/opt/node@20/bin:$PATH"`). Full jest suite runs whole; iterate per bundle with a path arg.
- Plan-prescribed expected values are HYPOTHESES; verify at RED time; fix tests, report evidence.

---

### Task 1: Write the strip+suffix recipe

**Files:**

- Create: `docs/strip-recipe.md`

**Interfaces:** Single source of procedure for Tasks 2–7. Wave implementers follow it verbatim and NEVER edit it — gaps go in reports; the orchestrator folds them in between waves.

- [ ] **Step 1: Create `docs/strip-recipe.md` with exactly this content**, then commit `docs: graphql strip + soql-suffix recipe for the v1.0.0 sweep`:

```markdown
# Per-Chart Strip + Suffix Recipe (v1.0.0 sweep)

Removes the hybrid GraphQL path from one chart and renames it to its `*Soql`
identity, leaving the Apex/SOQL + recordCollection behavior byte-for-byte intact.
Hardened on d3BarChart. 39 of 40 charts share one pattern; d3GanttChart is NOT
covered (plan Task 7).

## 0. Preconditions

- `npx jest force-app/main/default/lwc/<chart>` green.
- Standard-pattern check: `@api fetchMode` present, `from "c/graphqlService"`
  import present, `__tests__/<chart>.graphql.test.js` present. Any absent →
  STOP and report a deviation.

## 1. Delete the graphql test tier

- `git rm force-app/main/default/lwc/<chart>/__tests__/<chart>.graphql.test.js`
- Bundle suite still green (proves no other tier depends on the graphql path).

## 2. Strip the component .js

1. Remove the `import { ... } from "c/graphqlService";` line.
2. Remove the `@wire(graphql, ...)` handler and its `lightning/graphql` imports.
3. Remove the `gqlQuery`/`gqlVariables` getters and graphql-only helpers.
4. Remove `@api fetchMode` and every read: the auto/apex/graphql dispatch
   collapses to the unconditional Apex/SOQL path (exactly the code that runs
   today when `fetchMode === "apex"`). Do not restructure that path.

## 3. Strip the .js-meta.xml

Remove the `<property name="fetchMode" .../>` entry everywhere it appears.

## 4. Rename to the \*Soql identity (chart shown: d3BarChart → d3BarChartSoql)

    cd force-app/main/default/lwc
    git mv d3BarChart d3BarChartSoql
    cd d3BarChartSoql
    for f in d3BarChart.js d3BarChart.html d3BarChart.js-meta.xml; do git mv "$f" "${f/d3BarChart/d3BarChartSoql}"; done
    cd __tests__
    for f in d3BarChart.*; do git mv "$f" "${f/d3BarChart/d3BarChartSoql}"; done

Then edit: class `D3BarChart` → `D3BarChartSoql` (+ self-referential
name strings/ABOUTME); `<masterLabel>` gains ` (SOQL)`; tests: `c/d3BarChart` →
`c/d3BarChartSoql`, `createElement("c-d3-bar-chart"...)` → `c-d3-bar-chart-soql`,
chart-naming describe/it strings updated. Shared-module imports (`c/dataService`
etc.) are NOT renamed — they stay canonical.

## 5. Gates (all recorded in your report)

- `grep -rniE 'graphql|fetchmode|gqlquery|gqlvariables' force-app/main/default/lwc/<newName>/` → 0.
- `grep -rn "<oldName>" force-app/main/default/lwc/<newName>/ | grep -v "<newName>"` → 0 (and old kebab tag likewise).
- `npx jest force-app/main/default/lwc/<newName>` green; `npx jest --silent` green.
- `git status --short` shows only this bundle's renames/edits + the deleted test.

## 6. Commit

One commit per chart:
`refactor(<oldName>): strip GraphQL path and rename to <newName>`
```

### Task 2: Pilot — d3BarChart → d3BarChartSoql

- [ ] **Step 1:** Execute the recipe on d3BarChart exactly as written.
- [ ] **Step 2:** Report recipe fidelity: every ambiguous/wrong/incomplete recipe step with suggested wording (do NOT edit the recipe yourself).
- [ ] **Step 3:** Commit per recipe §6.

### Task 3: Wave A (10 charts)

d3AreaChart, d3BandChart, d3BoxPlot, d3BubbleChart, d3BulletChart, d3CalendarHeatmap, d3ChordDiagram, d3Choropleth, d3DifferenceChart, d3DivergingBarChart — each → `*Soql`.

- [ ] **Step 1:** Recipe end-to-end per chart, in order (gates + one commit each).
- [ ] **Step 2:** Report per-chart gate outputs; STOP on structural deviation.

### Task 4: Wave B (10 charts)

d3DonutChart, d3DotPlot, d3ForceGraph, d3FunnelChart, d3Gauge, d3Heatmap, d3Histogram, d3HorizontalBarChart, d3IconArray, d3LineChart.

- [ ] Steps as Task 3.

### Task 5: Wave C (10 charts)

d3LollipopChart, d3NormalizedBar, d3PieChart, d3ProgressBar, d3RadarChart, d3Sankey, d3ScatterPlot, d3SlopeChart, d3SortedBarChart, d3SparklineGrid.

- [ ] Steps as Task 3.

### Task 6: Wave D (8 charts)

d3StackedBarChart, d3StackedHorizontalBar, d3StepChart, d3SunburstChart, d3Treemap, d3VariableColorLine, d3WaffleChart, d3WaterfallChart.

- [ ] Steps as Task 3.

### Task 7: d3GanttChart — restore the Apex/SOQL path, then suffix

**Chosen route (David-confirmed 2026-08-02): restore from history.** `legacy/v1.1.0` holds the last gantt with the full Apex/SOQL path (`soqlQuery` @api + `D3ChartController.executeQuery`); legacy v2.0.0's B-replace deleted it.

- [ ] **Step 1: Extract + catalog the delta**

```bash
cd ~/code/d3-lwc-soql
git show 'legacy/v1.1.0^{commit}':force-app/main/default/lwc/d3GanttChart/d3GanttChart.js > /tmp/gantt-v1.js
diff /tmp/gantt-v1.js force-app/main/default/lwc/d3GanttChart/d3GanttChart.js
```

Classify each hunk: (a) graphql plumbing → drop, (b) rendering/UX improvement independent of data path → keep, (c) shared → no-op.

- [ ] **Step 2:** `git checkout 'legacy/v1.1.0^{commit}' -- force-app/main/default/lwc/d3GanttChart` (restores the v1 bundle, tests included).
- [ ] **Step 3:** Re-apply the kept (b)-class improvements by hand, smallest-first, bundle suite after each.
- [ ] **Step 4:** Apply recipe §4 (rename → `d3GanttChartSoql`) and §5 gates (graphql greps expected zero on the v1 bundle — report if not; full suite green; status shows only this bundle).
- [ ] **Step 5:** Commit `refactor(d3GanttChart): restore Apex/SOQL path from legacy v1.1.0 and rename to d3GanttChartSoql`, with the delta catalog in the body.

### Task 8: Repo-wide reverse-hygiene gate

- [ ] **Step 1:** `grep -rniE 'graphql|fetchmode|gqlquery' force-app/ | grep -v graphqlService` → ZERO (graphqlService itself dies next task). Every hit routes back through the recipe.
- [ ] **Step 2:** Old-name sweep: `for n in $(git log --diff-filter=D --name-only --pretty=format: -- 'force-app/main/default/lwc/*' | true); do :; done` is noise — instead assert no unsuffixed chart dirs remain: `ls force-app/main/default/lwc/` shows exactly the 40 `*Soql` bundles + the 4 shared modules + `graphqlService`.
- [ ] **Step 3:** `npx jest --silent` green; record final counts (fork baseline 133/3,384; expect lower after 39 graphql-tier deletions — report exact).

### Task 9: Shared graphql infrastructure teardown + legacy metadata retirement

**Files:**

- Delete: `force-app/main/default/lwc/graphqlService/`, `__mocks__/lightning/graphql.js`, the `graphqlStub` self-test, `force-app/main/default/flexipages/d3_graphql_test.flexipage-meta.xml`, the four legacy `d3_lwc*.flexipage-meta.xml` files (they reference pre-rename component names that no longer exist in this repo; org copies persist until the joint legacy cleanup), plus any CustomTab metadata referencing a deleted page (check `force-app/main/default/tabs/`)
- Modify: `jest.config.js` (remove the `"^lightning/graphql$"` mapper line)

- [ ] **Step 1:** `git rm` the files; edit jest.config.js.
- [ ] **Step 2:** Final gate, no exclusions: `grep -rniE 'graphql|fetchmode|gqlquery' force-app/ __mocks__/ jest.config.js scripts/` → ZERO.
- [ ] **Step 3:** `npx jest --silent` green (a failure here = a chart still touches the wire — a Task 8 escape; fix via recipe).
- [ ] **Step 4:** Commit `refactor: remove graphql infrastructure and legacy showcase metadata — strip complete`.

### Task 10: SOQL showcase pages + AGENT deploy

**Files:**

- Create: `force-app/main/default/flexipages/d3_soql_showcase_1.flexipage-meta.xml` … `d3_soql_showcase_4.flexipage-meta.xml` (10 charts each), matching `force-app/main/default/tabs/d3_soql_showcase_N.tab-meta.xml` (4 tabs)

- [ ] **Step 1:** Author the four pages modeled structurally on the deleted legacy pages (recover a reference via `git show 'HEAD~1:force-app/main/default/flexipages/d3_lwc_v2_1.flexipage-meta.xml'`), one instance per `*Soql` chart across the four pages (all 40 placed exactly once). Configs: carry each chart's legacy instance config forward (from the legacy pages at `HEAD~1`), dropping any `fetchMode` property; charts with no legacy placement get a minimal working config (`soqlQuery` or `objectApiName`+fields against the `[D3DEMO]`-seeded objects, mirroring a same-family sibling).
- [ ] **Step 2:** Author the four CustomTab XMLs (modeled on a legacy tab file via `git show`).
- [ ] **Step 3:** Deploy, additive, in dependency order:

```bash
export PATH="/opt/homebrew/opt/node@20/bin:$PATH"
sf project deploy start -o AGENT --source-dir force-app/main/default/classes --source-dir force-app/main/default/staticresources
sf project deploy start -o AGENT --source-dir force-app/main/default/lwc
sf project deploy start -o AGENT --source-dir force-app/main/default/flexipages --source-dir force-app/main/default/tabs
```

(`--source-dir` wholesale is CORRECT in this repo post-teardown: lwc/ holds exactly the 40 `*Soql` bundles + 4 canonical shared modules this line owns; flexipages/ holds only the 4 new showcase pages.)

- [ ] **Step 4:** Confirm `[D3DEMO]` data (`sf data query -q "SELECT COUNT() FROM Opportunity WHERE Name LIKE '[D3DEMO]%'" -o AGENT`; seed via `sf apex run -f scripts/apex/load_phase3_demo_data.apex -o AGENT` if zero — script exists at v2.1.0).
- [ ] **Step 5:** Commit `feat(showcase): d3_soql showcase pages + tabs`, push.

### Task 11: Playwright rig + 40-chart sweep gate

- [ ] **Step 1:** Scaffold the rig EXACTLY as d3-lwc-graphql's consolidation plan Task 7 (same `playwright.config.js`, `global-setup.js`, sweep spec, `.gitignore` entries, `test:e2e:live` script — copy the code blocks from `~/code/d3-lwc-graphql/docs/superpowers/plans/2026-08-02-v1-consolidation-gate.md` Task 7 verbatim; they are repo-agnostic). Manifest: the four `d3_soql_showcase_N` pages, 40 entries, `element` values like `c-d3-bar-chart-soql`.
- [ ] **Step 2:** `npx playwright test --update-snapshots`; eyeball every baseline (real marks, no error states, `[D3DEMO]` data only); then `npm run test:e2e:live` green against committed baselines. Failures are findings — fix-loop, never loosen.
- [ ] **Step 3:** Commits: `feat(qa): playwright live-org sweep rig` and `test(qa): 40-chart live sweep baselines (AGENT, D3DEMO synthetic data)`, push.

### Task 12: Docs + CHANGELOG + release v1.0.0

- [ ] **Step 1: Docs sweep** — `grep -rniE 'graphql|fetchmode' README.md CLAUDE.md docs/` → rewrite every hit for the pure SOQL/Apex + `*Soql`-suffix reality. CLAUDE.md: keep identity header + Two-Project Sync section (this repo owns the agentforce-dev sync; ADD a warning that the sync now ships RENAMED components and agentforce-dev's pages need a deliberate migration — flagged to David, out of scope here); document the suffix convention, deploy commands, the never-deploy-legacy-pages rule, and gantt's restored `soqlQuery` (legacy v2.0.0 removal note gets a "restored in v1.0.0" follow-up, not deletion).
- [ ] **Step 2: CHANGELOG v1.0.0** above the legacy mapping: BREAKING — hybrid GraphQL path removed repo-wide; BREAKING — all charts renamed `*Soql` (tags/labels); d3GanttChart Apex/SOQL path restored from legacy v1.1.0; showcase pages + Playwright gate; migration note (replace unsuffixed instances with `(SOQL)` components; legacy org artifacts retired in a later joint cleanup).
- [ ] **Step 3:** Full jest green + latest sweep green (from this tree); `package.json` → `1.0.0`; commit `release: v1.0.0 — pure SOQL/Apex line, strip + suffix complete`; push; `git tag v1.0.0 && git push origin v1.0.0`; `gh release create v1.0.0` with the CHANGELOG section as notes.
- [ ] **Step 4:** Update Auto Memory (soql v1.0.0 state; next = v1.1.0 §4.3 hardening backport plan; agentforce-dev migration flagged; joint legacy cleanup pending). Do not commit memory files.
