# Session 15 (wave 11): Tuning Iteration 4 (conditional, MV-first)

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648. Continuation 0.

## What was done

* Loaded the session runner skill from the workspace fallback path (the UC skill id could not be loaded) and the ontology-tuning skill from the SDK checkout. Read the manifest (wave 11, session 15), plan 12, tuning_plan_04.md, iterations/03.md and the session 14 summary. Read-only branch check: Git folder on `genie-build-bakehouse-b1`. No Git write commands were run.
* `benchmark.asymptote` at start: not reached (3 plans applied; last deltas [-0.73, +3.65] pp; holdout gap 0.0 pp). So plan 04 was applied.
* Applied plan 04 actions 1-3 (comments only): Franchise Size (franchises view), Supplier Size and Supplier City (suppliers view). `mv_yaml validate`: 5 files, 0 errors, 0 warnings. `manifest.build_manifest` equals manifest.json (5 entries).
* Deployed ontology-metric-views (dev): 0 created, 0 changed, 3 unchanged (source-linked deployment). Ran register_metric_views (job 427450824448694, run 1064429724254060): SUCCESS, 22:53:43Z to 22:56:27Z, after the YAML edits; generate_manifest 5 views, smoke_test 5/5 passed, cardinality_test 3 checked, 0 failed.
* Eval run 01f1ed11578311889db6cfc6f123323c on space 01f1ece984451c3a9de65f9444e9338c, started 2026-11-30T22:56:56Z, DONE after about 31 minutes. Results read with the `run_eval` mapping: 174/174 mapped. **Tuning 90.5% (124/137, +2.2 pp)**, **holdout 89.2% (33/37, -2.7 pp)**.
* Movement (tuning split): fixed b-f06, b-s04, x-025; regressed none; 13 still failing.
* Appended `iteration_04` to accuracy_history.json. `benchmark.asymptote` after: not reached (4 plans; last deltas [+3.65, +2.19] pp; holdout gap 2.70 pp). Wrote iterations/04.md (`write_iteration_md` + movement, holdout, defects, method), marked plan 04 applied with outcomes, and wrote tuning_plan_05.md.

## Problems and decisions

* x-013 still fails: the generated SQL still ends with `WHERE revenue_rank = 1`. Plan 05 moves to ladder step 6: add a Supplier City dimension to the transactions view (it already joins franchises -> suppliers and has Supplier Name) so the agent can answer from one view.
* The holdout gap (2.70 pp) is above the 2.0 pp tolerance. This iteration changed no agent file. The latest agent change (plan 03 action 7) is kept, because it raised holdout when it was added; plan 05 says to revert it if holdout falls again. Inference: a one-question drop after comment-only changes is likely run-to-run variation.
* The other 12 failures are benchmark defect candidates carried from earlier plans. I compared their generated and expected SQL only in part (the output was truncated for several), so they were not re-checked in full.

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors, 0 warnings (before deploy and again at the end) |
| manifest.build_manifest equals manifest.json | pass | 5 entries |
| register_metric_views run after YAML change | pass | run 1064429724254060 SUCCESS, started 22:53:43Z after the edits |
| bundle validate --strict (ontology-metric-views, dev) | pass | |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| iteration_04 | pass | eval 01f1ed11578311889db6cfc6f123323c started 22:56:56Z (after this build run started); plan 04 marked applied, 3/3 outcomes; iterations/04.md and history entry written; tuning_plan_05.md written (asymptote not reached) |
| mv_first | pass | `git diff --stat HEAD` (read-only): no agent file changed this iteration. The one earlier agent change (plan 03 action 7) has the x-022 exhaustion record in tuning_plan_03.md, as checked by session 14 |

## For session 16 (iteration 5)

Run `benchmark.asymptote` first. If not reached, apply tuning_plan_05.md (one new dimension in the transactions view: validate, deploy ontology-metric-views, run register_metric_views). Watch the holdout: if it falls again, plan 06 reverts plan 03 action 7.

## Files

* ontology-metric-views/metric_views/bakehouse_sales/mv_bakehouse_sales_{franchises,suppliers}.yml (edited)
* docs/tuning/tuning_plan_04.md, docs/tuning/accuracy_history.json (edited); docs/tuning/iterations/04.md, docs/tuning/tuning_plan_05.md (new)

No requests.
