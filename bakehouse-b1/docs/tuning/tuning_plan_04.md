# Tuning Plan 04 — bakehouse_sales_agent

Written by: iteration 3 (session 14, 2026-11-30), from the tuning-split failures in iterations/03.md (eval run 01f1ed0a34e41e6aa220da54481e7fca).
Applied by: iteration 4 (session 15), only if `benchmark.asymptote` is not reached at the start of that session.
Applied: 2026-11-30 by session 15 (asymptote not reached at start: last deltas [-0.73, +3.65] pp). Result: eval 01f1ed11578311889db6cfc6f123323c, tuning 90.5% (124/137, +2.2 pp), holdout 89.2% (33/37, -2.7 pp). See iterations/04.md.
Rule: MV-first (ladder steps 1-8 before 9-10). Holdout: numbers only (no holdout question was opened or triaged).

Iteration 3: tuning 88.3% (121/137, +3.6 pp), holdout 91.9% (34/37, +0.0 pp). Asymptote not reached: last deltas [-0.73, +3.65] pp. 16 tuning-split failures, each classified once below. Categories are inferred by comparing the generated SQL with the expected SQL; the eval returned no result rows.

The 0-1 share pattern from plan 03 is resolved (a-039, b-s06, x-015, x-022, x-048 fixed). The main remaining pattern that tuning can still fix: ordering by size class with a hand-written CASE instead of the Size Rank dimension (b-f06, b-s04). Most other failures are benchmark defect candidates.

## Actions by metric view

### mv_bakehouse_sales_franchises

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | b-f06 | Synonym gap | 1 comment | Franchise Size comment: "To order sizes from smallest to largest (or the reverse), also select Franchise Size Rank and ORDER BY it; do not write a CASE over the size codes." | query selects and orders by Franchise Size Rank | applied | b-f06 fixed (iteration 4) |

### mv_bakehouse_sales_suppliers

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 2 | b-s04, x-050 (side effect only) | Synonym gap | 1 comment | Same comment on Supplier Size, naming Supplier Size Rank. b-s04 was listed as a benchmark defect in plans 01-03 because only the rank column is missing; this tries a step 1 fix anyway, because b-f06 shows the same pattern. | query selects and orders by Supplier Size Rank | applied | b-s04 fixed; x-050 still failing (iteration 4) |
| 3 | x-013 | Ambiguity | 1 comment | Supplier City comment: "For 'which supplier cities ...' questions, list every city ranked by the measure; keep only the top one when the question asks for a single city." Generated SQL keeps only rank = 1; expected SQL lists all cities by revenue. Regressed in iteration 3; no field it uses changed (inference: run-to-run variation). | all cities returned, ordered by revenue | applied | x-013 still failing: generated SQL still keeps `revenue_rank = 1` (iteration 4) |

### mv_bakehouse_sales_customers, mv_bakehouse_sales_customer_reviews, mv_bakehouse_sales_transactions

No action. Their remaining failures are benchmark defect candidates (below).

### Agent (steps 9-10, exhaustion record required)

No action. No remaining failure has a complete exhaustion record.

## Exhaustion records

```json
[{"question_id": "b-f06", "category": "Synonym gap", "tried": []},
 {"question_id": "b-s04", "category": "Synonym gap", "tried": []},
 {"question_id": "x-013", "category": "Ambiguity", "tried": []}]
```

## Reverts carried from the previous iteration

| Action | Why reverted | Questions it regressed |
|---|---|---|

None reverted. Plan 03 action 7 (agent text instruction) may have regressed a-025 (inference; the intermediate run's per-question results were not kept). It is kept because the net gain is positive (x-022 and x-048 fixed, holdout 32/37 to 34/37) and a-025's expectation (0-100 percentage) conflicts with the project's 0-1 share rule; see defects.

## Benchmark defects (for the owner, not tuned)

Ladder step: none. The benchmark is frozen.

| Question id | Problem with the expectation |
|---|---|
| a-036, a-040, a-048, x-012, x-039, x-042 | Carried from plan 01. |
| b-t34, x-025, x-050 | Carried from plan 02. |
| x-024, x-040 | Carried from plan 03: generated SQL uses the expected formula; the expected SQL returns an extra franchise count column. |
| a-025 | New. Expected SQL returns `100.0 * male / total` (a 0-100 percentage); the agent returns `MEASURE(Male Customer Share)`, a 0-1 fraction, which follows the project's share rule. |
| x-006 | New. Generated SQL no longer multiplies by 100; it returns the 0-1 coverage share and revenue per country plus a revenue share, and omits the known-supplier franchise count that the expected SQL also returns. The question does not ask for that count (inference). |
