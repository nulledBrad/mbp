# Session 10b (wave 6): Benchmark Questions, View Group B

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass. Build run 452109773130648, continuation 0 (first run).

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` using a read-only Repos API GET. No Git commands were run.
* Read PROJECT_MEMORY.md, `sdk_config.json`, plan 10, the session 09 summary, the metric view manifest and the 3 group B metric view YAML files. No `hi_genie/` folder exists. Agent file: only `sample_questions` were extracted, to avoid repeating them. Instructions were not read.
* Skill: the UC skill id could not be loaded through the skill tool. I used the SDK checkout `skills/ontology-tuning/SKILL.md` (build-1 version: question tags, splits, coverage) together with the installed SDK 0.1.2 `benchmark` module docstring and code.
* View group B = `views[len//2:]` of the 5-view manifest sorted by name: franchises, suppliers, transactions.
* Wrote `docs/tuning/benchmark/group_b.yml` with 68 single-view questions (`b-f01..15`, `b-s01..15`, `b-t01..38`). All have `expected_sql` with `MEASURE()` over tokenized view names.
* Ran every `expected_sql` read-only on the build warehouse: 68/68 SUCCEEDED, read from the committed file and rendered with `resolved_target.json`.
* Wrote `docs/tuning/benchmark/group_b_notes.md` with the per-id state table, sanity checks and the coverage result.

## Checks

| Check | Result |
|---|---|
| branch is genie-build-bakehouse-b1 | pass |
| benchmark.load_questions(group_b.yml) parses; file equals the generated set | pass (68 questions, no duplicate ids, all prefixed b-) |
| expected_sql read-only runs | pass (68/68 SUCCEEDED) |
| coverage for group B: at least 12 per view, every measure and dimension tagged | pass (15 / 15 / 38; nothing untagged) |
| coverage, whole-set rules on this file alone | expected problems only: total 68 < 100, cross-view 0%, cross_view type unused (covered by 10a and 10c and checked by the gate) |

## Decisions and assumptions

* Split rule: I used a floor split (group A = first 2 views, group B = last 3). If 10a used a ceiling split, franchises is covered twice. That is harmless, and no view is left out.
* No deploys, no writes to UC objects, no edits outside owned paths.

## Requests

None.
