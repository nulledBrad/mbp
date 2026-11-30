# Session 11 (wave 7): Benchmark Baseline & Tuning Plan 01

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648, continuation 0 (first run; no earlier status file or summary for this session).

## What was done

* Loaded the session runner skill from the workspace fallback path. Read the manifest (wave 7, session 11), PROJECT_MEMORY.md, sdk_config.json, plan 11 and the session 09 and 10c summaries. Branch check (read-only Repos API GET): Git folder on `genie-build-bakehouse-b1` at 675ded4. No Git commands run.
* Skill: ontology-tuning from the SDK checkout (`genie-ontology-modeled-knowledge-sdk/skills/ontology-tuning/SKILL.md`, build-1 rules) plus `references/templates.md`. The UC skill id was not loadable here; the ~/.assistant copy has the older text.
* Installed SDK wheel 0.1.2 in a serverless session. Module constants match the skill table (MIN_QUESTIONS 100, HOLDOUT_SHARE 0.2, MIN_FIX_ITERATIONS 3, etc.).
* Task 1: `load_question_set(docs/tuning/benchmark)` = 174 questions; `assign_splits` = 137 tuning / 37 holdout; written to `docs/tuning/splits.json`.
* Task 2: added `to_space_benchmarks(qs)` (all 174 questions, both splits) as the `benchmarks` section of `agents/bakehouse_sales_agent.geniespace.json`; nothing else in the file changed (`space_to_json` of the original equals the original). `validate_space` = no problems; still tokenized (no catalog, schema or warehouse id). Rendered in-process with `geniespace.main(["render", "agents", ".rendered", "--params", "../docs/registration/resolved_target.json", "--check"])`: exit 0, "target schema and 5 identifiers resolve"; rendered file has no `${` tokens and passes `validate_space`.
* Task 3: `bundle validate --strict --target dev` OK; `bundle deploy --target dev` (approved, authorization 2): updated `genie_spaces.bakehouse_sales_agent`, space 01f1ece984451c3a9de65f9444e9338c (unchanged id). GET space: update_time 2026-11-30T18:47:12Z, 174 benchmarks.
* Task 4: `benchmark.run_eval(space, ws, questions=qs)`: eval run 01f1ecee8623177f8c4080d6cd1eabf7, started 2026-11-30T18:47:42Z (after the build start 16:58:49Z), status DONE, 140/174 GOOD, 0 needs review. `score(results, splits)`: overall 80.5%, **tuning 79.6% (109/137)**, **holdout 83.8% (31/37)**. Appended the `baseline` entry (iteration 0) to `docs/tuning/accuracy_history.json` with `append_history`; wrote `docs/tuning/iterations/00_baseline.md` with `write_iteration_md` plus the template breakdown and the quoted scoring definition. `asymptote`: not reached (0 plans applied, needs 3).
* Task 5: wrote `docs/tuning/tuning_plan_01.md`. All 28 tuning-split failures classified once: Unit / format 11 (step 1: the agent multiplies 0-1 shares by 100 even though `format: percentage` is already set), Ambiguity 5 (step 1), Missing measure 2 (step 6), Filter / edge 2 (steps 1 and 5), Synonym gap 1 (step 2), Benchmark defect 7 (no ladder step; reported for the owner). No agent-layer actions. No holdout question text, SQL or failures were opened; a check confirmed no holdout id appears in the plan or the iteration file, and the plan's ids equal the failed tuning ids exactly.

## Decisions and deviations

* Plan task 2 says "tuning-split benchmarks"; the manifest scope says "add the benchmarks" and the SDK skill says load all questions, holdout included, so one eval run scores both splits. Manifest wins: all 174 were loaded. Holdout results were used only as numbers.
* Files were written with the workspace import API (RAW) from the scratch session, because the workspace file editor cannot write `.geniespace.json` files (bundle README) and the generated files are large (agent file 117 KB). The render step writes `.rendered/` (gitignored, outside owned paths, as in sessions 08 and 09).
* Triage categories are inferred from the generated vs expected SQL text: the eval results returned no result rows, so `unit_mismatch` could not fire and values could not be compared.

## Checks

| check | result | detail |
|---|---|---|
| splits assigned | pass | 137 tuning / 37 holdout of 174 |
| validate_space (committed + rendered) | pass | no problems; 174 benchmarks, ids = benchmark_id of every question |
| render --check | pass | exit 0, 5 identifiers resolve |
| bundle validate --strict (ontology-genie-agents, dev) | pass | |
| bundle deploy (ontology-genie-agents, dev) | pass | 1 changed |
| bundle validate --strict (ontology-metric-views, dev) | pass | wave validate_bundles |
| baseline_results | pass | eval run started 18:47:42Z > build start 16:58:49Z; tuning 79.6%, holdout 83.8% |
| tuning_plan_01 | pass | 28/28 failed tuning questions classified, no holdout ids |

## For session 12 (tuning iteration 1)

* Apply tuning_plan_01.md (metric view comments, two new measure groups, Has Known Supplier on transactions, Supplier Continent COALESCE). Then re-register and redeploy, re-evaluate.
* The owner should review the 7 benchmark defects; the benchmark stays frozen.

## Files

* `docs/tuning/splits.json`, `docs/tuning/accuracy_history.json`, `docs/tuning/iterations/00_baseline.md`, `docs/tuning/tuning_plan_01.md` (new)
* `ontology-genie-agents/agents/bakehouse_sales_agent.geniespace.json` (benchmarks added)

Assets: Genie space 01f1ece984451c3a9de65f9444e9338c redeployed with benchmarks; eval run 01f1ecee8623177f8c4080d6cd1eabf7. No requests.
