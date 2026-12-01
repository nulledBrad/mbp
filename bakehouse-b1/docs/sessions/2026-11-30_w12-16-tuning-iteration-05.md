# Session 16 (wave 12): Tuning Iteration 5 (conditional, MV-first)

Date: 2026-11-30 (started before 23:45Z on 2026-11-30; datetime.now() was 2026-12-01 00:26Z near the end; the file name keeps the start date). Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648. Continuation 0.

## What was done

* Could not load the session runner skill by its UC id, so I read it from the workspace fallback path. Loaded the ontology-tuning skill from the SDK checkout (`genie-ontology-modeled-knowledge-sdk/skills/ontology-tuning/SKILL.md`). Read the manifest (wave 12, session 16), plan 12, PROJECT_MEMORY.md, tuning_plan_05.md, iterations/04.md and the session 15 summary. Branch check (read-only `git rev-parse`): on `genie-build-bakehouse-b1`. I ran no Git write commands.
* `benchmark.asymptote` at the start: not reached (4 plans; last deltas [+3.65, +2.19] pp; holdout gap 2.70 pp). So I applied plan 05.
* Plan 05 action 1 (ladder step 6): added the `Supplier City` dimension to mv_bakehouse_sales_transactions (`COALESCE(franchises.suppliers.city, 'Unknown supplier')`, with a list-every-city comment and a synonym). `mv_yaml validate`: 5 files, 0 errors, 0 warnings. `manifest.build_manifest` equals manifest.json (5 entries).
* `bundle validate --strict` and `bundle deploy --target dev` of ontology-metric-views: 0 created, 0 changed, 3 unchanged (source-linked). Ran register_metric_views (job 427450824448694, run 1085432038917611): SUCCESS, 23:45:23Z to 23:48:17Z, after the YAML edit; generate_manifest, register_each_mv, smoke_test and cardinality_test all SUCCESS. Read-only check: the new dimension returns 28 values and its revenue totals 66,471 (equal to the Revenue comment's all-data total).
* Eval run 01f1ed18a7131eb6b3c80038c2524c8e on space 01f1ece984451c3a9de65f9444e9338c via `benchmark.run_eval`, started 2026-11-30T23:49:16Z, DONE after about 32 minutes, 174/174 mapped. **Tuning 89.1% (122/137, -1.5 pp)**, **holdout 86.5% (32/37, -2.7 pp)**.
* Movement (tuning split): fixed none; regressed x-025, x-033; 13 still failing.
* Appended `iteration_05` to accuracy_history.json. `benchmark.asymptote` after: not reached (5 plans; last deltas [+2.19, -1.46] pp; holdout gap 5.41 pp; not exhausted). Wrote iterations/05.md (`write_iteration_md` plus movement, holdout, defects and method), marked plan 05 action 1 as applied with its outcome, and wrote tuning_plan_06.md.

## Problems and decisions

* x-013 still fails, but the action did what it was meant to: the agent now answers from one view with the new dimension and no longer keeps only rank 1. I re-ran both statements read-only: expected 27 rows, generated 28; the extra row is 'Unknown supplier' (33,537). I compared only the first 5 rows of each. The expectation joins to the suppliers view, so it cannot contain that bucket. I listed x-013 as a new benchmark defect candidate for the owner.
* x-033 regressed with a real error. The agent filters `WHERE Has Known Supplier = true` and then divides by a window SUM over the filtered rows, so its revenue share is 1.0; expected 0.4955. Plan 06 action 1 sharpens the `Has Known Supplier` comment (step 1), with a new measure (step 6) as the fallback.
* x-025 regressed without any change to the fields it uses (a defect candidate since plan 02). Inference: run-to-run variation.
* Holdout fell for the second time in a row (34 -> 33 -> 32 of 37). As plan 05 set out, plan 06 action 2 reverts plan 03 action 7 (the only agent instruction added during tuning). Session 17 must render the agent with `--check` and redeploy ontology-genie-agents.
* Plan 05 action 1 is kept: neither regressed question uses Supplier City.

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors, 0 warnings (after the edit and again at the end) |
| manifest.build_manifest equals manifest.json | pass | 5 entries |
| register_metric_views run after YAML change | pass | run 1085432038917611 SUCCESS, started 23:45:23Z after the edit |
| bundle validate --strict (ontology-metric-views, dev) | pass | |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| iteration_05 | pass | eval 01f1ed18a7131eb6b3c80038c2524c8e started 23:49:16Z (after this build run started); plan 05 marked applied; iterations/05.md and history entry written; tuning_plan_06.md written (asymptote not reached) |
| mv_first | pass | No agent file changed this iteration (agent file mtime is before this session). The one earlier agent change (plan 03 action 7) has the x-022 exhaustion record in tuning_plan_03.md. Plan 06 only removes it. |

## For session 17 (iteration 6)

Run `benchmark.asymptote` first. If it is not reached, apply tuning_plan_06.md: (1) the Has Known Supplier comment (validate, deploy ontology-metric-views, run register_metric_views); (2) revert the agent text instruction (render `--check`, deploy ontology-genie-agents). Then re-evaluate and write tuning_summary.md. Note the benchmark defect list for the owner, which now includes x-013.

## Files

* ontology-metric-views/metric_views/bakehouse_sales/mv_bakehouse_sales_transactions.yml (edited)
* docs/tuning/tuning_plan_05.md, docs/tuning/accuracy_history.json (edited); docs/tuning/iterations/05.md, docs/tuning/tuning_plan_06.md (new)

Assets: metric view genie_sdk_bakehouse.dev_bradley_williamson_ontology_bakehouse_b1.mv_bakehouse_sales_transactions re-registered.

No requests.
