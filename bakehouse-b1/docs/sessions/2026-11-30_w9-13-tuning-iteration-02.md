# Session 13 (wave 9): Tuning Iteration 2 (MV-first)

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648, continuation 0 (no earlier status file for this run).

## What was done

* Loaded the session runner skill from the workspace fallback path (the UC skill id could not be loaded). Read the manifest (wave 9, session 13), PROJECT_MEMORY.md, sdk_config.json, plan 12, tuning_plan_02.md, iterations/01.md and the session 12 summary. Read-only branch check: Git folder on `genie-build-bakehouse-b1`. No Git commands were run.
* Skill: ontology-tuning from the SDK checkout (`genie-ontology-modeled-knowledge-sdk/skills/ontology-tuning/SKILL.md`). SDK wheel 0.1.2 installed in a serverless session.
* Applied all 8 actions of tuning_plan_02.md: synonyms on Supplier Coverage Rate and Approved Supplier Share (step 2), zero-row comments on Franchise Country in the franchises and customer reviews views (step 1), Supplier Continent 0-not-NULL comment in suppliers (step 1), `display_name: Revenue per Selling Franchise` (step 3), Franchise Name listing comment in transactions (step 1), and glossary file docs/semantics/share.md (step 8; file only, because sdk_config.json has no pages_domain_id, so no UC Page was written).
* `mv_yaml validate`: 5 files, 0 errors, 0 warnings. `manifest.build_manifest` output equals the committed manifest.json (unchanged).
* `bundle validate --strict` + `bundle deploy --target dev` of ontology-metric-views (authorization 2; source-linked, 3 resources unchanged). `register_metric_views` job 427450824448694 run 1022938805382682 (authorization 3), started after the YAML edits: SUCCESS, all 4 tasks. Checked in UC: the registered transactions view has the new display_name and Franchise Name comment, the franchises view has the new synonyms; Supplier Coverage Rate = 0.5625 (27/48), Approved Supplier Share = 1.0.
* No agent change, so ontology-genie-agents was not redeployed (`bundle validate --strict` OK).
* Re-evaluation: `benchmark.run_eval` on space 01f1ece984451c3a9de65f9444e9338c, eval run 01f1ecfd6df4139397424aeb5c0301cc, started 2026-11-30T20:34:23Z (after the build start). **Tuning 84.7% (116/137, -0.7 pp)**, **holdout 91.9% (34/37, +8.1 pp)**. Fixed 4 (a-013, x-007, x-010, x-047), regressed 5 (a-030, b-f11, b-s04, x-024, x-048), still failing 16.
* Appended `iteration_02` to accuracy_history.json; wrote iterations/02.md (write_iteration_md + breakdown, movement, defects, method); marked tuning_plan_02.md applied with an outcome for all 8 actions; wrote tuning_plan_03.md from fresh triage of all 21 tuning failures (no holdout ids).
* `benchmark.asymptote`: not reached (2 plans applied, needs 3), last deltas [+5.84, -0.73] pp, holdout gap 0.0 pp.

## Problems and decisions

* `run_eval` was called without `questions=`, so the results came back keyed by Genie benchmark id and the first score had empty splits. Fixed by mapping the results back with `benchmark.benchmark_id` and question text (the same mapping run_eval uses): 174/174 mapped, then scored. Recorded in iterations/02.md. Next session: pass `questions=` to run_eval.
* The main remaining pattern is x100 on 0-1 shares (a-039, b-s06, x-006, x-015, x-022, x-048). Synonyms moved a-039, x-006 and x-015 onto the share measure, but the x100 remains. Plan 03 tries step 3 (display_name saying "0-1 fraction") and one agent text instruction for cross-view shares (x-022), which has a complete exhaustion record.
* a-030 regressed to a constant `SELECT 0` (inference: the "returns 0" wording). Plan 03 rewords the three zero-row comments instead of reverting them, because they fixed a-013.
* The glossary term has no effect at runtime until `pages_domain_id` is set and the page is published.
* New benchmark defect candidates for the owner: x-024, x-040, x-033, b-f11 (b-s04 fails again).

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors |
| bundle validate --strict (ontology-metric-views, dev) | pass | |
| bundle deploy (ontology-metric-views, dev) | pass | 0 changed (source-linked) |
| register_metric_views run after YAML change | pass | run 1022938805382682 SUCCESS |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| iteration_02 | pass | eval 01f1ecfd6df4139397424aeb5c0301cc started 2026-11-30T20:34:23Z; plan 02 marked applied, 8/8 outcomes; iterations/02.md and history entry written |
| next_plan | pass | tuning_plan_03.md covers 21/21 tuning failures, no holdout ids |
| mv_first | pass | no agent instruction or example SQL changed in this session (ontology-genie-agents/agents not edited); plan 03 action 7 has its exhaustion record written before the change |

## For session 14 (iteration 3)

Apply tuning_plan_03.md. Pass `questions=qs` to `benchmark.run_eval`. Action 7 (agent text instruction) needs a render with `--check` and an ontology-genie-agents deploy.

## Files

* ontology-metric-views/metric_views/bakehouse_sales/mv_bakehouse_sales_{franchises,suppliers,customer_reviews,transactions}.yml (edited)
* docs/semantics/share.md (new)
* docs/tuning/tuning_plan_02.md, docs/tuning/accuracy_history.json (edited); docs/tuning/iterations/02.md, docs/tuning/tuning_plan_03.md (new)

No requests.
