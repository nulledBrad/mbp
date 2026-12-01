# Tuning Plan 06 — bakehouse_sales_agent

Written by: iteration 5 (session 16, 2026-11-30), from the tuning-split failures in iterations/05.md (eval run 01f1ed18a7131eb6b3c80038c2524c8e).
Applied by: iteration 6 (session 17), only if `benchmark.asymptote` is not reached at the start of that session.
Rule: MV-first (ladder steps 1-8 before 9-10). Holdout: numbers only (no holdout question was opened or triaged).

Iteration 5: tuning 89.1% (122/137, -1.5 pp), holdout 86.5% (32/37, -2.7 pp). Asymptote not reached: last deltas [+2.19, -1.46] pp; holdout gap 5.41 pp (tolerance 2.0). 15 tuning-split failures: 0 fixed, 2 regressed (x-025, x-033).

## Actions by metric view

### mv_bakehouse_sales_transactions

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | x-033 | Filter / edge | 1 comment | Extend the `Has Known Supplier` comment: "For the share of revenue from franchises with a known supplier, compute MEASURE(Revenue) FILTER (WHERE `Has Known Supplier`) / MEASURE(Revenue) in one query without a WHERE clause; a WHERE on this dimension followed by a window SUM over the filtered rows always gives 1.0." Iteration 5 generated SQL filtered `WHERE Has Known Supplier = true` and divided by `SUM(MEASURE(Revenue)) OVER ()`, giving 1.0 instead of 0.4955. If step 1 fails, step 6 (a `Known Supplier Revenue Share` measure) is next. | revenue share 0.4955 for x-033 | planned | |

Keep plan 05 action 1 (Supplier City dimension): it moved x-013 to a single-view query; no regression traced to it.

### mv_bakehouse_sales_franchises, mv_bakehouse_sales_suppliers, mv_bakehouse_sales_customers, mv_bakehouse_sales_customer_reviews

No action.

### Agent (steps 9-10)

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 2 | holdout watch (x-022, x-048 at risk) | Overfitting rule | revert of step 9 | Revert plan 03 action 7: remove the text instruction "A share or percentage computed in a query is returned as a 0-1 fraction; never multiply it by 100." from `ontology-genie-agents/agents/bakehouse_sales_agent.geniespace.json`. Holdout has now fallen twice in a row (34 -> 33 -> 32 of 37) while the tuning split rose then fell; the skill says to revert the latest agent-layer change first, and plan 05 made this revert conditional on a second fall. Render with `--check`, then `bundle deploy` ontology-genie-agents. Watch x-022 and x-048 (fixed by that instruction) and a-025. | holdout back within 2.0 pp of 91.9%; x-022/x-048 may regress | planned | |

## Exhaustion records

No new agent addition. The revert removes the change backed by the x-022 record in tuning_plan_03.md.

## Reverts carried from the previous iteration

Regressed in iteration 5: x-025, x-033. Neither uses a field plan 05 changed (Supplier City), so plan 05 action 1 is not reverted. Inference: run-to-run variation; x-033 also gets action 1 above because its failure is a real semantic error.

## Benchmark defects (for the owner, not tuned)

Ladder step: none. The benchmark is frozen.

| Question id | Source |
|---|---|
| a-036, a-040, a-048, x-012, x-039, x-042 | plan 01 |
| b-t34, x-025, x-050 | plan 02 |
| x-024, x-040 | plan 03 |
| a-025, x-006 | plan 04 |
| x-013 | plan 06: the expectation joins to the suppliers view, so it drops the 'Unknown supplier' bucket (about half of revenue) that the metric views keep by rule |
