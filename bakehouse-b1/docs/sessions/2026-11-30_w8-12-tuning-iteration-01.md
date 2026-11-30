# Session 12 (wave 8): Tuning Iteration 1 (MV-first)

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648, continuation 0 (no earlier status file or summary).

## What was done

* Loaded the session runner skill from the workspace fallback path (the UC skill id was not loadable). Read the manifest (wave 8, session 12), PROJECT_MEMORY.md, sdk_config.json, plan 12, tuning_plan_01.md and the session 11 summary. Read-only git check: Git folder on `genie-build-bakehouse-b1`. No Git commands that change state were run.
* Skill: ontology-tuning from the SDK checkout (`genie-ontology-modeled-knowledge-sdk/skills/ontology-tuning/SKILL.md` + references/templates.md). SDK wheel 0.1.2 installed in a serverless session.
* Applied all 10 actions of tuning_plan_01.md to the metric view YAML (ladder steps 1, 2, 5/1, 6). Action 5 needed no expression change: Supplier Continent in the franchises view was already `COALESCE(..., 'Unknown supplier')`, so a step-1 comment was added instead (the plan's premise was stale). `mv_yaml validate` = 5 files, 0 errors, 0 warnings; `manifest.build_manifest` output equals the committed manifest.json (unchanged).
* `bundle validate --strict` + `bundle deploy --target dev` of ontology-metric-views (authorization 2; source-linked, 3 resources unchanged). `register_metric_views` job 427450824448694 run 1074662623432128 (authorization 3): SUCCESS, all 4 tasks (generate_manifest, register_each_mv, smoke_test, cardinality_test). Spot queries: Male 149 + Female 151 = Customer Count 300; Revenue by Has Known Supplier 32,934 + 33,537 = 66,471; Customer Count for Canada = 0.
* No agent change, so ontology-genie-agents was not redeployed (`bundle validate --strict` OK). No UC Pages changes.
* Re-evaluation: `benchmark.run_eval` on space 01f1ece984451c3a9de65f9444e9338c, eval run 01f1ecf6403f168e972f2e4b7cb6c91f, started 2026-11-30T19:43:00Z (after the build start). `score`: **tuning 85.4% (117/137, +5.8 pp)**, **holdout 83.8% (31/37, unchanged)**. Per-id splits equal docs/tuning/splits.json. Fixed 12, regressed 4 (a-013, b-t34, x-025, x-047), still failing 16.
* Appended `iteration_01` to accuracy_history.json; wrote iterations/01.md (write_iteration_md + breakdown, movement, defects, method); marked tuning_plan_01.md applied with an outcome for every action; wrote tuning_plan_02.md from fresh triage of all 20 tuning failures (8 actions: synonyms on the two share measures, zero-row comments, display_name for Revenue per Franchise, Franchise ID comment for x-047, a glossary term for cross-view shares; no agent actions; partial exhaustion records; 3 new benchmark defect candidates b-t34, x-025, x-050).
* `benchmark.asymptote`: not reached (1 plan applied, needs 3), holdout gap 0.0 pp.

## Decisions

* Iteration 1 action 8 (Has Known Supplier on transactions) fixed x-028 and regressed x-047 (net 0). Kept with a step-1 fix in plan 02; revert decision in iteration 3. All 48 franchises have sales, so the x-047 miss is output shape, not missing rows.
* Regressions a-013, b-t34, x-025 touch no field changed in this iteration (inference: answer variance or grading).
* Files written from the scratch session with Python for the generated docs (as in session 11); YAML edits with the workspace file editor.

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors |
| bundle validate --strict (ontology-metric-views, dev) | pass | |
| bundle deploy (ontology-metric-views, dev) | pass | 0 changed (source-linked) |
| register_metric_views run after YAML change | pass | run 1074662623432128 SUCCESS |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| iteration_01 | pass | eval 01f1ecf6403f168e972f2e4b7cb6c91f started 2026-11-30T19:43:00Z; plan 01 marked applied, 10/10 outcomes; iterations/01.md and history entry written |
| next_plan | pass | tuning_plan_02.md covers 20/20 tuning failures, no holdout ids |
| mv_first | pass | no agent instruction or example SQL changed (git status: no change under ontology-genie-agents) |

## For session 13 (iteration 2)

Apply tuning_plan_02.md. Pages: sdk_config.json has no pages_domain_id, so action 8 writes the glossary file only.

## Files

* ontology-metric-views/metric_views/bakehouse_sales/*.yml (5 edited)
* docs/tuning/tuning_plan_01.md, docs/tuning/accuracy_history.json (edited); docs/tuning/iterations/01.md, docs/tuning/tuning_plan_02.md (new)

No requests.
