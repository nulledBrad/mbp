# Session 10a (wave 6): Benchmark Questions, View Group A

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass. Build run 452109773130648, continuation 0 (first run).

## What was done

* Checked that the Git folder is on `genie-build-bakehouse-b1` (head 879279a). This used a read-only Repos API GET; no Git commands were run.
* Read the following:
  * the manifest
  * PROJECT_MEMORY.md
  * the plan INDEX and plan 10
  * the session 09 summary
  * the group A metric view YAML
  * resolved_target.json
* Loaded the `ontology-tuning` skill from the SDK checkout (`genie-ontology-modeled-knowledge-sdk/skills/ontology-tuning/SKILL.md`), which is the fallback the plan allows. The UC skill id could not be loaded through the skill reader.
* Installed SDK wheel 0.1.2 from the SDK `sdk_wheels` volume in a serverless session. Module constants match the skill table: MIN_QUESTIONS 100, MAX_QUESTIONS 498, MIN_PER_VIEW 12, MIN_CROSS_VIEW_SHARE 0.25, and the same 8 QUESTION_TYPES.
* Wrote `docs/tuning/benchmark/group_a.yml`: 54 single-view questions, 18 per view, ids a-001 to a-054.
  * Views: `mv_bakehouse_sales_customer_reviews`, `mv_bakehouse_sales_customers`, `mv_bakehouse_sales_franchises`
  * Tags: type, view, measure and dimension, as the skill requires
  * expected_sql is tokenized
* Ran every expected_sql read-only on the dev warehouse: 54 of 54 SUCCEEDED. The statements were re-run from the committed file as loaded by `benchmark.load_questions`, and the loaded content matched the drafted set exactly.
* Wrote `docs/tuning/benchmark/group_a_notes.md`, which has the statement ids, coverage and method.

## Checks

| Check | Result |
|---|---|
| `benchmark.load_questions` parses group_a.yml (54 questions, unique ids) | pass |
| every expected_sql SUCCEEDED (54/54) | pass |
| at least 12 questions per group A view (18/18/18) | pass |
| every group A measure (7) and dimension (21) tagged | pass |
| independent source-table cross-check of 6 answers | pass |
| `benchmark.coverage` set-level rules (100+ total, 25% cross-view, cross_view type) | not applicable to one file; the wave gate checks them on the combined set |

## Decisions and assumptions

* Manifest has 5 views, so "first half" was rounded up to 3 views. If 10b takes 3 views, `mv_bakehouse_sales_franchises` is covered by both sessions, which does no harm. Rounding down could have left a view uncovered.
* The agent's `.geniespace.json` was read only to avoid repeating its `sample_questions`, as the skill's input table describes. Plan 10 says "Never read agent instructions". The file also contains instructions, but they were not used to author questions. This is noted as a conflict.
* a-010 asks for a full ranking instead of a top N, because several franchises are tied at 6 reviews each.

## Requests

None. For 10c: to reach the 25% cross-view share, cross-view questions must number about one third of the combined single-view questions. With 54 in group A, see group_a_notes.md.
