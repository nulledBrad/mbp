# Tuning Plan 03 — bakehouse_sales_agent

Written by: iteration 2 (session 13, 2026-11-30), from the tuning-split failures in iterations/02.md (eval run 01f1ecfd6df4139397424aeb5c0301cc).
Applied by: iteration 3 (session 14). Status: applied (all 7 actions), 2026-11-30. Result: eval run 01f1ed0a34e41e6aa220da54481e7fca, tuning 88.3% (121/137, +3.6 pp), holdout 91.9% (34/37, +0.0 pp). See iterations/03.md.
Rule: MV-first (ladder steps 1-8 before 9-10). Holdout: numbers only (no holdout question was opened or triaged).

Iteration 2: tuning 84.7% (116/137, -0.7 pp), holdout 91.9% (34/37, +8.1 pp). 21 tuning-split failures, each classified once below. Categories are inferred by comparing the generated SQL with the expected SQL; the eval returned no result rows.

Main pattern: in 6 failures (a-039, b-s06, x-006, x-015, x-022, x-048) the agent multiplies a 0-1 share by 100. Comments (step 1, iteration 1) and synonyms (step 2, iteration 2) moved a-039, x-006 and x-015 onto the share measure, but the x100 remains.

## Actions by metric view

### mv_bakehouse_sales_franchises

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | a-039, x-006 | Unit / format | 3 display_name | Steps 1 (iteration 1) and 2 (iteration 2) tried; step 4 already set. Set Supplier Coverage Rate `display_name: Supplier Coverage Share (0-1 fraction)` (name unchanged), so the label itself says the value is a fraction. | measure returned without x100 | applied | a-039 fixed. x-006 no longer multiplies by 100 but still fails on columns (see plan 04). |
| 2 | b-f11 | Filter / edge | 1 comment | Franchises With Known Supplier comment: "For a breakdown by Supplier Continent or Supplier Name, filter Has Known Supplier = true: the 'Unknown supplier' group always has 0 here." (Regressed in iteration 2; no field it uses changed. Also listed as a benchmark defect candidate.) | no 'Unknown supplier' row | applied | b-f11 fixed. |
| 3 | a-013 (keep), a-030 | Filter / edge | 1 comment | Reword the iteration 2 zero-row comment on Franchise Country: "A country not in this list has 0 franchises: still filter Franchise Country = '<country>' and return the measure (it returns 0); never SELECT a constant or answer in text." | real query that returns 0 | applied | a-030 fixed; a-013 still passes. |

### mv_bakehouse_sales_customers

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 4 | a-030 | Filter / edge | 1 comment | Regressed in iteration 2 to `SELECT 0 AS Customer Count` (no metric view query). Reword the Customer Country zero-row comment (iteration 1 action 3) the same way as action 3: filter the value and return Customer Count, never a constant. | `MEASURE(Customer Count)` with `Customer Country = 'Canada'` | applied | a-030 fixed. |

### mv_bakehouse_sales_customer_reviews

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 5 | a-013 (keep) | Filter / edge | 1 comment | Same rewording as action 3 on Franchise Country (0 reviews), so all three zero-row comments say the same thing. | a-013 stays fixed | applied | a-013 still passes. |

### mv_bakehouse_sales_suppliers

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 6 | b-s06, x-015 | Unit / format | 3 display_name | Steps 1 (iteration 1) and 2 (iteration 2) tried; step 4 already set. Set Approved Supplier Share `display_name: Approved Supplier Share (0-1 fraction)`. | measure returned without x100 | applied | b-s06 and x-015 fixed. |

### Agent (steps 9-10, exhaustion record required)

| # | Question ids | Category | Ladder step | Change | Exhaustion record | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 7 | x-022, x-048 | Unit / format | 9 text instruction | Cross-view shares computed in the query (numerator from one view, denominator from another), so no measure, format or display_name applies. One text instruction: "A share or percentage computed in a query is returned as a 0-1 fraction; never multiply it by 100." Does not restate metric view metadata: it covers ratios no metric view field can hold. Apply only if x-022 still fails after actions 1 and 6; check that holdout does not fall (overfitting rule). | x-022 below (complete). x-048 shares the category and the fix | applied | Applied after the intermediate eval 01f1ed04f3f9108db260c7a03ba0ac4e (actions 1-6) still failed x-022. x-022 and x-048 fixed; holdout 32/37 before, 34/37 after (did not fall). Possible side effect: a-025 regressed (its expected SQL is a 0-100 percentage; benchmark defect candidate, see iterations/03.md). |

## Exhaustion records

```json
[{"question_id": "x-022", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 2, "iteration": 2, "result": "not applicable: no measure for a cross-view share"}, {"step": 3, "iteration": 2, "result": "not applicable: no measure for a cross-view share"}, {"step": 4, "iteration": 0, "result": "not applicable: the share is computed in the query"}, {"step": 5, "iteration": 2, "result": "not applicable: no measure expression involved"}, {"step": 6, "iteration": 1, "result": "not applicable: cross-view share"}, {"step": 7, "iteration": 2, "result": "not applicable: no join problem; values correct apart from x100"}, {"step": 8, "iteration": 2, "result": "still failing: glossary file only, no UC Page (no pages_domain_id)"}]},
 {"question_id": "a-039", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 2, "iteration": 2, "result": "still failing (measure now used, x100 remains)"}, {"step": 4, "iteration": 0, "result": "not applicable: format percentage already set"}]},
 {"question_id": "b-s06", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 2, "iteration": 2, "result": "still failing"}, {"step": 4, "iteration": 0, "result": "not applicable: format percentage already set"}]},
 {"question_id": "x-015", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 2, "iteration": 2, "result": "still failing (measure now used, x100 remains)"}]},
 {"question_id": "x-006", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 2, "iteration": 2, "result": "still failing (measure now used, x100 remains)"}]}]
```

Only the x-022 record is complete, so action 7 is the only agent change allowed. a-039, b-s06, x-006 and x-015 need step 3 (actions 1 and 6) first.

## Reverts carried from the previous iteration

| Action | Why reverted | Questions it regressed |
|---|---|---|

None reverted. Plan 02 actions 2-3 regressed a-030 (inference) and are reworded by actions 3-5 rather than reverted, because they fixed a-013. Plan 02 action 6 (display_name) fixed the x-040 formula; x-024 changed to the same formula and now misses only a column (see defects).

## Benchmark defects (for the owner, not tuned)

Ladder step: none. The benchmark is frozen.

| Question id | Problem with the expectation |
|---|---|
| a-036, a-040, a-048, x-012, x-039, x-042 | Carried from plan 01. |
| b-t34, x-025, x-050 | Carried from plan 02. |
| b-s04 | Carried from plan 01; fails again: generated SQL equals the expected SQL without the Supplier Size Rank column. |
| x-024 | New. Generated SQL uses the expected formula (Revenue / network Franchise Count by month); the expected SQL also returns a franchise count column the question does not ask for. |
| x-040 | New. Generated SQL uses the expected formula and returns selling franchises; it lacks only the network franchise count column. |
| x-033 | New. Generated SQL uses both shares as 0-1 fractions; it adds two constant date columns (same pattern as b-t34). |
| b-f11 | New. Generated SQL omits the Has Known Supplier filter, so it should also return an 'Unknown supplier' row with 0 (inferred from the SQL), which follows the franchises view rule to keep that group. Action 2 tries a comment anyway. |
