# Scrap, Rework and COPQ: Audit and Improvement Proposal

**Document status:** v0.1 proposal, 2026-11-15, **awaiting approval**. This audit changes nothing in the report.
**Scope:** the report page *Scrap and Rework Analysis* (your brief calls it "Scrap Mirror Analysis"). Model: `Centralised-KPI-Report-System.SemanticModel`, DEV data.
**Data notice:** Danube Automotive Components is fictional. All data is synthetic (doc 04), and all targets are illustrative (D24). Every figure below is a portfolio demonstration, not a company result.

Figures in this document come from DAX queries against the DEV model, run on 2026-11-15. They cover all 24 months (Nov 2024 – Oct 2026) with no filters:

| Figure | Value |
|---|---|
| Scrap cost | € 1,709,494 |
| Rework cost | € 676,986 |
| Scrap + rework cost ("COPQ €") | € 2,386,479 |
| Production volume (qty started) | 3,470,664 units |
| Units scrapped | 24,133 |
| Units reworked | 59,936 |
| Units reworked OK | 53,937 (90.0 %) |
| Rework cost that is imputed (no source cost) | € 9,704 (1.4 % of rework cost) |
| Scrap + rework cost booked to defect "Unknown" / "Not applicable" | € 11,196 (0.5 %) |
| Months above the plant scrap-cost target (€ 75k) | 9 of 24 |
| Months above the plant rework-cost target (€ 30k) | 9 of 24 |

---

## 1. Audit of the current page

| Element | What it does today | Assessment |
|---|---|---|
| Slicers: Year, Line, Vehicle program, Defect category | Dropdown, multi-select | **Fixed 2026-11-15:** blank, "Unknown" and "Not applicable" are hidden, and "Select all" is shown (see §10). Year still lists 2027, which has no data. |
| Card "Scrap cost" | `SUM(Scrap[Scrap Cost])` | Correct. No target and no comparison period. |
| Card "Rework cost" | `SUM(Rework[Rework Cost])` | Correct. No target and no comparison period. |
| Card "COPQ" | Scrap cost + rework cost | **Label overstates the scope.** It is internal failure cost only (see R1). |
| Card "Rework cost imputed" | Rework cost where `Cost Source = "Imputed"` | **A data-quality indicator, not a performance KPI.** On a management page it reads as a cost category. |
| Card "Rework success" | Units reworked OK / units reworked | Correct definition. Its 90 % target exists in the model but is not shown. |
| Scrap and rework cost per month | Clustered columns | Correct. Scrap (€ 1.7M) dwarfs rework, so the rework bars are hard to read. No target line. |
| Scrap and rework rate per month | Line chart, rate = qty / production volume | Correct denominator. No target lines (1.5 % and 2.0 % exist). |
| "Cost of poor quality by defect type (Pareto)" | Bar chart sorted by cost | **Not a Pareto chart:** there is no cumulative-% line and no 80 % marker. It also shows "Unknown" (€ 11k) as a defect type. |
| Cost of poor quality by part | Bar chart sorted by cost | Correct. Same "COPQ" naming issue. |

## 2. Existing strengths

- **One governed definition per KPI.** Scrap rate, rework rate and COPQ % in DAX equal the SQL views (reconciliation, doc 06).
- **Clean star schema.** Scrap and Rework are separate facts at the same grain (date, shift, line, part, defect type) with shared dimensions. Slicing by line, program and defect is therefore consistent across both.
- **Rates use the correct denominator:** units started (`Production[Qty Started]`), not units inspected.
- **Targets already exist** for scrap cost, rework cost, scrap rate, rework rate, rework success and COPQ %. Each has an amber limit and a direction (`KPI Targets`).
- **Data quality is visible.** Imputed rework cost and unclassified defects are counted, not silently dropped.
- **The page answers question 1 well** ("how much are we losing?") and partly answers question 4 ("which defects and parts?").

## 3. Missing analytical capabilities

Against the five management questions:

| Question | Gap |
|---|---|
| 1. How much do we lose? | No comparison with the previous period or year, and no cost per produced unit. |
| 2. Are we meeting targets? | **No target, variance or YTD-vs-target is shown anywhere on the page.** |
| 3. Where are the largest losses? | Defect and part are covered. Line and vehicle program exist only as slicers, with no comparison visual. |
| 4. What contributes most? | No real Pareto (cumulative %). No frequency vs. cost view, so high-cost/low-frequency defects can't be spotted. |
| 5. Where to prioritise? | No ranking or prioritisation view, no rework-effectiveness breakdown, no savings scenario, and no drill-through to detail. |

## 4. Recommended additional KPIs

All of these are buildable from existing fields. "Target" means the existing illustrative target.

| KPI | Definition | Formula (DAX idea) | Fields | Interpretation | Limitations |
|---|---|---|---|---|---|
| **Internal failure cost €** | Scrap cost + rework cost | existing `[COPQ €]`, **relabelled** in visuals | Scrap[Scrap Cost], Rework[Rework Cost] | Money lost inside the plant on bad parts | Excludes external failure, appraisal and prevention cost (R1) |
| Scrap cost vs target € | Actual − target, per month | `[Scrap Cost €] - [Scrap Cost € Target]` | + KPI Targets | > 0 = over budget | Target is plant-level and monthly only (R2) |
| Scrap cost variance % | Variance / target | `DIVIDE([variance], [target])` | same | Size of the overrun | Same as above |
| YTD scrap cost vs cumulative target | Sum of actuals YTD vs. monthly target × months elapsed | `TOTALYTD` + target × `COUNTROWS(months with data)` | Calendar | Is the year on budget? | Assumes a flat monthly target; there is no seasonal phasing in the data |
| Same three for rework cost | as above | as above | as above | as above | as above |
| Months on target (scrap / rework cost) | Count of months with actual ≤ target | `COUNTROWS(FILTER(VALUES(Month), …))` | as above | Consistency, not just the average | Plant level only |
| **Scrap cost per produced unit** | Scrap cost / units started | `DIVIDE([Scrap Cost €], [Production Volume])` | Production[Qty Started] | Comparable across lines and programs of different size | Under a Defect category filter, the denominator is still all production (it is a contribution per unit, R5) |
| Rework cost per produced unit | Rework cost / units started | as above | as above | as above | as above |
| Internal failure cost per produced unit | (Scrap + rework) / units started | as above | as above | Today € 0.69 per unit started | as above |
| Rework-to-scrap cost ratio | Rework cost / scrap cost | `DIVIDE` | existing | Today 0.40 | Ratio only, no target |
| **Rework failure rate** | 1 − rework success | `DIVIDE([Reworked] - [Rework OK], [Reworked])` | Rework qty, qty OK | Today 10.0 % of reworked units fail | Cannot say whether failed units were then scrapped (R6) |
| Rework cost per reworked unit | Rework cost / units reworked | `DIVIDE` | existing | Efficiency of rework | — |
| Rework hours per reworked unit | Labour hours / units reworked | `DIVIDE(SUM(Rework[Labour Hours]), …)` | Rework[Labour Hours] | Rework labour effort | Imputed records may carry estimated hours |
| Cost share % / cumulative % | Contribution of a defect, part, line or program to the total | `DIVIDE([COPQ €], CALCULATE([COPQ €], ALLSELECTED(dim)))`, cumulative via `WINDOW`/`RANKX` | existing | Pareto and Top-N | — |
| Defect frequency | Nonconformities and defect units per defect type | existing `[# Nonconformities]`, `[Defect Quantity]` | Nonconformities | Frequency axis of the cost vs. frequency matrix | NC records, not scrap/rework records |
| Previous year / YoY Δ | Same KPI 12 months earlier | existing *Time Comparison* calculation group | Calendar | Trend | Only Nov 2025 – Oct 2026 has a prior year |
| **Hypothetical savings €** (what-if) | Scrap cost × reduction % chosen by the user | what-if parameter × `[Scrap Cost €]` | parameter table | "If we cut X % scrap on the top defect, we save € Y" | **Hypothetical.** It must be labelled "scenario"; it is not a realised saving |

**Not buildable from the current data:** actual (realised) savings, cost of external failures, appraisal or prevention cost, and unit-level repeat rework. See §6.

## 5. Recommended visuals

- **KPI strip with targets.** Reuse the HTML Content tile design from the Executive page (doc 07). Each tile shows actual, target, status pill and a month-on-month arrow, for: internal failure cost €, scrap cost €, rework cost €, scrap rate, rework rate and rework success.
- **Actual vs target per month:** columns for actual and a target line, for scrap cost and rework cost (two small charts, or one with a toggle).
- **YTD actual vs cumulative target:** a line chart with two lines.
- **True Pareto:** bars for cost by defect, a line for cumulative %, and a constant line at 80 %. Toggle by cost or by quantity (field parameter).
- **Frequency vs cost scatter by defect type:** x = defect units, y = internal failure cost, with median quadrant lines. This separates high-cost/low-frequency from high-frequency/low-cost defects.
- **Line × defect category heatmap:** a matrix with cost per produced unit and conditional colour.
- **Vehicle program comparison:** bars of cost per produced unit, with absolute € shown in the tooltip.
- **Rework effectiveness matrix:** by line and by defect category, showing success %, failure %, cost per reworked unit and hours per unit.
- **Top 10 contributors table:** defect × part × line, with cost, share and cumulative %, ranked.
- **What-if panel:** a reduction-% slider and a hypothetical-savings card labelled "Scenario – not realised savings".
- **Drill-through page "Defect detail":** from any defect, part or line to a monthly trend, the lines affected and linked 8Ds (`8D Reports` share Line, Part and Defect Type).
- **Tooltip page:** month detail with scrap and rework qty, cost and target status.

## 6. Additional data fields required

| Feature | Field needed | Where |
|---|---|---|
| Full COPQ (not only internal failure) | Warranty and customer-claim cost; inspection/appraisal cost; prevention cost (training, FMEA hours) | New fact(s) or a monthly cost table by category |
| Line- or program-level cost targets | Target value per line and/or program, with valid-from date | Extend `dw.kpi_target` with `line_key` / `program_code` (or a target allocation rule approved by the business) |
| Seasonal or phased budget | Monthly target per month (not one flat value) | `dw.kpi_target` with monthly valid-from rows |
| Realised savings | Baseline period and agreed savings per improvement action (from 8D or kaizen) | 8D Actions: `expected_saving_eur`, `realised_saving_eur`, `baseline_period` |
| Rework → scrap traceability, repeat rework | Serial or lot number on scrap and rework records, or a `rework_id` on scrap records | Source scrap and rework logs |
| Scrap reason beyond defect type (e.g. setup scrap, material) | `scrap_reason` / root-cause category | Source scrap log |
| Labour rate for rework | Hourly rate per line (today only the cost is given, partly imputed) | Line master data |

## 7. Proposed page architecture

The four pages in your brief work. I recommend this version, which keeps every existing element:

| Page | Purpose | Content |
|---|---|---|
| **1 Quality Cost Performance** (evolves today's page) | Q1, Q2 | Target KPI strip; actual vs target per month; YTD vs cumulative target; existing cost and rate trend charts (with target lines added); months on target |
| **2 Scrap & Rework Analysis** | Q3, Q4 | Scrap vs rework qty and rate; line comparison (per unit); vehicle program comparison; line × defect-category heatmap; YoY |
| **3 Cost of Poor Quality** | Q3, Q4 | Internal failure breakdown; true Pareto (cost / quantity toggle); existing cost-by-part chart; cost per unit; what-if savings scenario |
| **4 Improvement Priorities** | Q5 | Top 10 contributors; frequency vs cost scatter; rework effectiveness matrix; target deviations by month; linked open 8Ds |
| Drill-through "Defect detail" (hidden) | Q4, Q5 | Opened from pages 2–4 |
| Tooltip "Month detail" (hidden) | — | Used by monthly charts |

The four existing filters stay on every page. They are synchronised across pages with sync slicers.

## 8. Technical risks and calculation issues

| # | Issue | Severity | Evidence | Proposed fix |
|---|---|---|---|---|
| R1 | "COPQ" covers scrap + rework only | High (credibility) | `COPQ € = [Scrap Cost €] + [Rework Cost €]` | Relabel to "Internal failure cost (scrap + rework)" in visuals. Keep the measure name (other pages use it) and add a description. |
| R2 | Cost targets are plant-level and monthly, but the page lets you filter Line and Program | High | `KPI Targets` has no line or program column and no relationship. A filtered Line still compares against € 75k. | Show cost targets and variance only when no line or program filter is applied (blank otherwise, with a note). Use rate targets (scrap rate, COPQ %), which are size-independent, for line and program comparisons. |
| R3 | Target measures ignore *Valid From* | Medium (latent) | `CALCULATE(MAX('KPI Targets'[Target Value]), KPI Code = …)`. Today there is one version per KPI (18 rows, 18 codes), so the values are correct. A second version would return the maximum, not the version valid in the month. | Pick the latest `Valid From` ≤ the end of the period in context. Change it only with your approval (it is an existing measure). |
| R4 | Cost targets summed over several months | Medium | The monthly target is € 75k; with Year = All a card would compare € 1.7M with € 75k | Target × number of months with data, for multi-month contexts (YTD logic) |
| R5 | Defect category does not filter production volume | Low (by design) | Production has no defect key | Document it: rates by defect category = that category's scrap per produced unit, and they add up to the total rate |
| R6 | Scrap and rework quantities cannot be added as "defective units" | Medium | No link key between Rework and Scrap. A unit that fails rework and is then scrapped is in both. | Never sum the quantities. Costs remain additive, because both costs were actually incurred. |
| R7 | "Unknown" defect type in the Pareto | Low | € 11,196 (0.5 %) | Keep the cost (hiding it would understate the total). Rename it to "Unclassified" in the visual and add a data-quality footnote. |
| R8 | Calendar runs to 2027 | Low | Year slicer shows 2027; months without data are listed | Hide years and months without production in the slicers (visual filter on Production Volume) |
| R9 | No drill-through, tooltip pages or sync slicers yet | Medium (UX) | — | §5 and §7 |
| R10 | Imputed rework cost shown as a headline KPI | Low | Card on the main strip | Move it to a data-quality footnote or tooltip |

**Checked and fine:**
- Rates use units started.
- Rework success uses units reworked as its denominator.
- No duplicate counting from relationships: all facts are single-direction, many-to-one to the dimensions.
- No fact row on an active relationship lacks its dimension row. A DAX check of all facts against Calendar, Line, Part and Defect Type found 0 orphans.
- The "(Blank)" slicer entries came from rows that legitimately have no key, on inactive relationships (e.g. open 8Ds have no closure date).

## 9. Implementation priorities

**Essential (recommended first):**
1. R1 relabel "COPQ" → internal failure cost, plus a measure description.
2. Target KPI strip on page 1: actual, target, status and arrow. Reuses the HTML tile pattern.
3. Actual vs target per month and YTD vs cumulative target, plant level, with the R2 and R4 guards.
4. True Pareto with cumulative % and an 80 % line (cost and quantity).
5. Cost per produced unit by line and by vehicle program.
6. Rework effectiveness by line and defect category (success, failure, cost per unit).
7. Split into the 4-page structure, with synced slicers.

**Optional (advanced):**
8. Frequency vs cost scatter (quadrants).
9. What-if scrap-reduction scenario, clearly labelled hypothetical.
10. Drill-through "Defect detail" and tooltip "Month detail".
11. YoY comparison (one year of overlap only).
12. R3 target versioning fix (needs approval because it changes existing measures).
13. Data extensions from §6 (full COPQ, line targets, realised savings), which need new source data. These are outside the synthetic dataset today.

## 10. Change already made: slicers

You asked for this change directly, so it was made separately from this proposal.

- **All 30 slicers on all pages:**
  - "Unknown", "Not applicable" and "(Blank)" are hidden from the list. This uses a visual-level filter on each slicer, so with nothing selected the totals still include every row.
  - Multi-select slicers show **Select all**.
- **The single-select Month slicer** (Executive page, plus the hidden backup page) cannot show "Select all" in Power BI. It stays single-select, because the KPI tiles compare one month with the previous month.
- **Year:** only the blank is hidden; it has no "Unknown" member.
- **Executive page:**
  - the "Core KPIs on target" card had its value clipped; it now uses the card label instead of a title;
  - the HTML KPI strip is 144 px high instead of 184, which removes the empty band below it; the charts below moved up and got the space.
- Generated by `powerbi/tools/build_report.mjs`; report validation passed (0 errors).
