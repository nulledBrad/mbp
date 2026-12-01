# Session 17 (wave 13): Tuning Iteration 6 (conditional) and Tuning Summary

Date: 2026-12-01. Mode: edit, with allow_execute and allow_deploy. Status: **fail**, because the asymptote was not reached and there is no owner acceptance. All tuning work in scope is done. Build run 452109773130648. Continuation 0.

## What was done

* Setup:
  * I could not load the session runner skill by its UC id, so I followed the workspace fallback SKILL.md.
  * I loaded the ontology-tuning skill from the SDK checkout. That copy has the ladder and asymptote rules; the user-skill copy is an older version with a 2-iteration limit.
  * I read the manifest (wave 13, session 17), plan 12, PROJECT_MEMORY.md, sdk_config.json, the session 16 summary, iterations/05.md and tuning_plan_06.md.
  * Branch check (read-only): on `genie-build-bakehouse-b1`. I ran no Git write commands.
* Asymptote check at the start: not reached (5 plans; last deltas [+2.19, -1.46] pp; holdout gap 5.41 pp). So I applied plan 06.
* Plan 06 action 1 (step 1): extended the `Has Known Supplier` comment in mv_bakehouse_sales_transactions.yml.
  * Before the edit I ran the suggested `MEASURE(Revenue) FILTER (WHERE ...)` pattern read-only. It returned 0.4955, the expected value.
  * `mv_yaml validate`: 5 files, 0 errors. `build_manifest` equals manifest.json (5 entries).
  * ontology-metric-views: `bundle validate --strict` and `bundle deploy --target dev` both OK.
  * register_metric_views run 948445673642281: SUCCESS, 00:38:48Z to 00:41:34Z. `DESCRIBE` shows the new comment on the registered view.
* Plan 06 action 2 (revert of step 9): removed the 0-1 fraction text instruction from the agent file.
  * Render `--check`: 5 identifiers resolve.
  * ontology-genie-agents: `bundle validate --strict` OK.
  * The first deploy reported 0 changed, and the space `update_time` was still 22:05Z. Cause: `resources/genie_agents.yml` deploys `../.rendered/`, and I had rendered to /tmp. After rendering into `ontology-genie-agents/.rendered/` (gitignored), the redeploy showed `Updated genie_spaces.bakehouse_sales_agent`. Space `update_time` 2026-12-01T00:42:52Z; the instruction is gone.
* Eval run 01f1ed2039161a29b308c6fa296a487f: started 00:43:27Z, DONE after about 34 minutes, 174/174 results.
  * **Tuning 87.6% (120/137, -1.46 pp). Holdout 86.5% (32/37, unchanged).**
  * Fixed: x-025, x-033. Regressed: a-039, b-s06, x-007, x-022.
* Outputs:
  * Appended `iteration_06` to accuracy_history.json (7 entries).
  * Wrote iterations/06.md with `write_iteration_md`, then added movement, holdout, stop rule, defects and method.
  * Marked both plan 06 actions applied, each with its outcome.
  * Wrote tuning_summary.md. No tuning_plan_07.md (N = 6).
* Asymptote after: `reached: false, exhausted: true` (6 plans; last deltas [-1.46, -1.46] pp; holdout gap 5.41 pp).

## Problems and decisions

* The revert did what the skill rule asks, but holdout did not recover. Three of the four regressions (x-022, a-039, b-s06) visibly multiply a 0-1 share by 100 again. The x-007 SQL I read was cut off before its select list, so its cause is inferred, not confirmed.
* The revert is kept for this run, because the skill's overfitting rule required it. It is now the owner's call; see the next fix in tuning_summary.md (ladder step 4, `format`).
* `.rendered/` is outside owned_paths. It is the gitignored deploy copy that the agents bundle README and plan 12 say to render before deploying, so I wrote it as part of the approved deploy step. It is listed under assumptions.

## Checks

| check | result | detail |
|---|---|---|
| mv_yaml validate | pass | 5 files, 0 errors, 0 warnings |
| manifest.build_manifest equals manifest.json | pass | 5 entries |
| bundle validate --strict ontology-metric-views (dev) | pass | |
| bundle validate --strict ontology-genie-agents (dev) | pass | |
| register_metric_views after YAML change | pass | run 948445673642281 SUCCESS, started after the edit |
| geniespace render --check | pass | target schema and 5 identifiers resolve |
| iteration_06 | pass | eval 01f1ed2039161a29b308c6fa296a487f started 00:43:27Z (after the build run started); plan 06 applied; history entry and iterations/06.md written |
| asymptote | fail | reached=false, exhausted=true after 6 plans; docs/tuning/owner_acceptance.md does not exist |
| tuning_summary | pass | curve for both splits, changes by ladder step, remaining failures with category and exhausted steps |
| mv_first | pass | The only agent instruction added during tuning (plan 03 a7) has the x-022 exhaustion record in tuning_plan_03.md. This iteration only removed it. No example SQL was added |

## Requests

* owner: decide whether to append iterations or commit docs/tuning/owner_acceptance.md (date, the asymptote output above, why).

## Files

* ontology-metric-views/metric_views/bakehouse_sales/mv_bakehouse_sales_transactions.yml (edited)
* ontology-genie-agents/agents/bakehouse_sales_agent.geniespace.json (edited)
* docs/tuning/accuracy_history.json, docs/tuning/tuning_plan_06.md (edited); docs/tuning/iterations/06.md, docs/tuning/tuning_summary.md (new)
* ontology-genie-agents/.rendered/bakehouse_sales_agent.geniespace.json (regenerated, gitignored)

Assets: metric view genie_sdk_bakehouse.dev_bradley_williamson_ontology_bakehouse_b1.mv_bakehouse_sales_transactions re-registered; Genie space 01f1ece984451c3a9de65f9444e9338c updated.
