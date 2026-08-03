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
    for f in d3BarChart.js d3BarChart.html d3BarChart.css d3BarChart.js-meta.xml; do [ -f "$f" ] && git mv "$f" "${f/d3BarChart/d3BarChartSoql}"; done
    cd __tests__
    for f in d3BarChart.*; do git mv "$f" "${f/d3BarChart/d3BarChartSoql}"; done

Then edit: class `D3BarChart` → `D3BarChartSoql` (+ self-referential
name strings/ABOUTME); `<masterLabel>` gains ` (SOQL)`; tests: `c/d3BarChart` →
`c/d3BarChartSoql`, `createElement("c-d3-bar-chart"...)` → `c-d3-bar-chart-soql`,
chart-naming describe/it strings updated. Shared-module imports (`c/dataService`
etc.) are NOT renamed — they stay canonical. Bundle-local self-referential strings (console.error prefixes, ABOUTME lines) carry the old name — update them or the completeness grep never zeroes.

**Staging-sanity step (MANDATORY before §6 — pilot finding #2).** `git mv` on a
file that carries unstaged §2/§3 edits stages the OLD committed blob at the new
path while the working tree holds your edit — `git status` shows it only as a
second-column `M` on the `RM` line, easy to miss. After ALL §4 renames and edits:
run `git add -A` from the repo root, then confirm `git diff` (unstaged) is EMPTY
before committing. A non-empty unstaged diff here means staged content is stale.

Note: the `${f/old/new}` bash replace is plain substring substitution, not
word-anchored — safe for these per-bundle loops because you `cd` into the one
bundle first; never run it from a broader directory.

## 5. Gates (all recorded in your report)

- `grep -rniE 'graphql|fetchmode|gqlquery|gqlvariables' force-app/main/default/lwc/<newName>/` → 0.
- `grep -rhn "<oldName>" force-app/main/default/lwc/<newName>/ | grep -v "<newName>"` → 0 (and old kebab tag likewise). The `-h` flag is load-bearing (Wave-C finding): without it every output line carries the file PATH, which contains `<newName>`, so the `grep -v` filter silently deletes true positives and the gate false-passes.
- `npx jest force-app/main/default/lwc/<newName>` green; `npx jest --silent` green.
- `git status --short` shows only this bundle's renames/edits + the deleted test.

## 6. Commit

One commit per chart:
`refactor(<oldName>): strip GraphQL path and rename to <newName>`
