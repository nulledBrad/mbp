# Session 14 (wave 10): Tuning Iteration 3 (MV-first)

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648. Two passes: continuation 0 (applied the plan, deployed, started eval B) and continuation 1 (scored eval B, wrote the docs, validated).

## What was done

* Loaded the session runner skill from the workspace fallback path (the UC skill id could not be loaded). Read the manifest (wave 10, session 14), plan 12, tuning_plan_03.md, iterations/02.md, the session 13 summary and the ontology-tuning skill (SDK checkout). Read-only branch check: Git folder on `genie-build-bakehouse-b1`. No Git write commands were run.
* Continuation 0: applied plan 03 actions 1-6 (two `display_name` '(0-1 fraction)' changes, one breakdown comment, three reworded zero-row comments) in the franchises, customers, customer_reviews and suppliers YAML. Deployed ontology-metric-views (dev) and ran register_metric_views job 427450824448694, run 562736748691716: SUCCESS, started 2026-11-30T21:24:44Z, after the last YAML edit (21:23:50Z). Intermediate eval 01f1ed04f3f9108db260c7a03ba0ac4e (21:28:15Z): tuning 119/137 (86.9%), holdout 32/37 (86.5%). x-022 still failed, so action 7 applied: one agent text instruction ("A share or percentage computed in a query is returned as a 0-1 fraction; never multiply it by 100."). Rendered and deployed ontology-genie-agents (dev); Genie space 01f1ece984451c3a9de65f9444e9338c updated 22:05:25Z. Started eval B.
* Continuation 1: eval B 01f1ed0a34e41e6aa220da54481e7fca (created 22:05:51Z, after the agent deploy) was still RUNNING; polled it to DONE instead of starting a new run. Read its results with the same mapping `run_eval` uses: 174/174 mapped. **Tuning 88.3% (121/137, +3.6 pp)**, **holdout 91.9% (34/37, +0.0 pp)**. Fixed 8 (a-030, a-039, b-f11, b-s06, x-015, x-022, x-033, x-048), regressed 3 (a-025, b-f06, x-013), still failing 13.
* Appended `iteration_03` to accuracy_history.json; wrote iterations/03.md (write_iteration_md + breakdown, movement, intermediate eval, defects, method); marked all 7 actions in tuning_plan_03.md applied with outcomes; wrote tuning_plan_04.md from triage of all 16 tuning failures (no holdout ids).
* `benchmark.asymptote`: not reached (3 plans applied; last deltas [-0.73, +3.65] pp; holdout gap 0.0 pp). So iteration 4 (session 15) is needed.

## Problems and decisions

* Eval B was already running from continuation 0, so continuation 1 reused it rather than starting a second evaluation.
* a-025 regressed: its expected SQL is `100.0 * male / total` (0-100), while the agent now returns a 0-1 share. Reported as a new benchmark defect candidate. Action 7 is kept (net gain positive, holdout did not fall). Inference: which action caused it is not verified, because the intermediate run's per-question results were not kept.
* x-006 no longer has the x100 problem; it now fails on columns (defect candidate).
* Plan 04 tries step 1 comments for ordering by Size Rank (b-f06, b-s04) and listing all supplier cities (x-013). No agent change is planned.

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors, 0 warnings |
| manifest.build_manifest equals manifest.json | pass | 5 entries |
| register_metric_views run after YAML change | pass | run 562736748691716 SUCCESS, 21:24:44Z > 21:23:50Z |
| bundle validate --strict (ontology-metric-views, dev) | pass | |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| iteration_03 | pass | eval 01f1ed0a34e41e6aa220da54481e7fca created 2026-11-30T22:05:51Z; plan 03 marked applied, 7/7 outcomes; iterations/03.md and history entry written |
| next_plan | pass | asymptote not reached; tuning_plan_04.md covers 16/16 tuning failures, no holdout ids |
| mv_first | pass | agent diff = one added instruction, word for word plan 03 action 7, with the complete x-022 exhaustion record in tuning_plan_03.md |

## For session 15 (iteration 4)

Run `benchmark.asymptote` first. If not reached, apply tuning_plan_04.md (YAML comments only: validate, deploy ontology-metric-views, run register_metric_views). Keep per-question results of any intermediate eval so regressions can be attributed.

## Files

* ontology-metric-views/metric_views/bakehouse_sales/mv_bakehouse_sales_{franchises,customers,customer_reviews,suppliers}.yml (edited)
* ontology-genie-agents/agents/bakehouse_sales_agent.geniespace.json (edited)
* docs/tuning/tuning_plan_03.md, docs/tuning/accuracy_history.json (edited); docs/tuning/iterations/03.md, docs/tuning/tuning_plan_04.md (new)

No requests.
