# Benchmark group B: notes (session 10b)

Date checked: 2026-11-30. File: `docs/tuning/benchmark/group_b.yml` (68 questions, ids `b-`).

## View group B

Second half of `ontology-metric-views/metric_views/manifest.json` by name. The manifest has 5 views; group B is `views[len//2:]` (floor split), so group B has 3 views and group A has 2:

* `mv_bakehouse_sales_franchises` (15 questions)
* `mv_bakehouse_sales_suppliers` (15 questions)
* `mv_bakehouse_sales_transactions` (38 questions)

If session 10a used a ceiling split, it also covers `mv_bakehouse_sales_franchises`. That overlap is harmless for coverage, and it means no view is left out.

## expected_sql runs

Every `expected_sql` was read from the committed file, rendered with the resolved target (`docs/registration/resolved_target.json`) and run read-only through the Statement Execution API on the build warehouse. Result: 68/68 SUCCEEDED.

| id | state |
|---|---|
| b-f01 | SUCCEEDED |
| b-f02 | SUCCEEDED |
| b-f03 | SUCCEEDED |
| b-f04 | SUCCEEDED |
| b-f05 | SUCCEEDED |
| b-f06 | SUCCEEDED |
| b-f07 | SUCCEEDED |
| b-f08 | SUCCEEDED |
| b-f09 | SUCCEEDED |
| b-f10 | SUCCEEDED |
| b-f11 | SUCCEEDED |
| b-f12 | SUCCEEDED |
| b-f13 | SUCCEEDED |
| b-f14 | SUCCEEDED |
| b-f15 | SUCCEEDED |
| b-s01 | SUCCEEDED |
| b-s02 | SUCCEEDED |
| b-s03 | SUCCEEDED |
| b-s04 | SUCCEEDED |
| b-s05 | SUCCEEDED |
| b-s06 | SUCCEEDED |
| b-s07 | SUCCEEDED |
| b-s08 | SUCCEEDED |
| b-s09 | SUCCEEDED |
| b-s10 | SUCCEEDED |
| b-s11 | SUCCEEDED |
| b-s12 | SUCCEEDED |
| b-s13 | SUCCEEDED |
| b-s14 | SUCCEEDED |
| b-s15 | SUCCEEDED |
| b-t01 | SUCCEEDED |
| b-t02 | SUCCEEDED |
| b-t03 | SUCCEEDED |
| b-t04 | SUCCEEDED |
| b-t05 | SUCCEEDED |
| b-t06 | SUCCEEDED |
| b-t07 | SUCCEEDED |
| b-t08 | SUCCEEDED |
| b-t09 | SUCCEEDED |
| b-t10 | SUCCEEDED |
| b-t11 | SUCCEEDED |
| b-t12 | SUCCEEDED |
| b-t13 | SUCCEEDED |
| b-t14 | SUCCEEDED |
| b-t15 | SUCCEEDED |
| b-t16 | SUCCEEDED |
| b-t17 | SUCCEEDED |
| b-t18 | SUCCEEDED |
| b-t19 | SUCCEEDED |
| b-t20 | SUCCEEDED |
| b-t21 | SUCCEEDED |
| b-t22 | SUCCEEDED |
| b-t23 | SUCCEEDED |
| b-t24 | SUCCEEDED |
| b-t25 | SUCCEEDED |
| b-t26 | SUCCEEDED |
| b-t27 | SUCCEEDED |
| b-t28 | SUCCEEDED |
| b-t29 | SUCCEEDED |
| b-t30 | SUCCEEDED |
| b-t31 | SUCCEEDED |
| b-t32 | SUCCEEDED |
| b-t33 | SUCCEEDED |
| b-t34 | SUCCEEDED |
| b-t35 | SUCCEEDED |
| b-t36 | SUCCEEDED |
| b-t37 | SUCCEEDED |
| b-t38 | SUCCEEDED |

Sanity checks on results: revenue by payment method (b-t09) sums to 66,471, and approved-supplier revenue (b-t19, 32,934) plus unknown-supplier revenue (b-t20, 33,537) also equals 66,471. Both match total revenue in the transactions view comment. b-t34 (a date with no data) returns NULL, as intended for an edge case. b-s12 (unapproved suppliers) returns 0.

Tie checks for LIMIT questions: b-t04 (top weekday, Thursday 12,108) and b-t15 (top 3 franchises by transactions: 90, 86, 84) have no ties at the cut-off. A top-5 version was rejected because positions 4 and 5 tie at 83.

## Coverage (own file only)

`benchmark.coverage(load_questions(group_b.yml), <group B view YAML>)` (SDK 0.1.2):

* Questions per view: franchises 15, suppliers 15, transactions 38 (minimum 12 each).
* Every measure and every dimension of the 3 group B views is tagged at least once. The check found zero measures and zero dimensions with no tag.
* Type mix: breakdown 19, filter 13, synonym 11, ratio 8, simple 6, edge 6, time 5.
* Problems reported for this file alone, all expected because they apply to the combined set: 68 questions (need 100); cross-view share 0% (need 25%); type `cross_view` not used. Sessions 10a and 10c cover these, and the wave gate checks the combined set.

## Authoring notes

* Agent `sample_questions` were read to avoid repeating them (no other part of the agent file was read). The wording differs from all 10 sample questions.
* `synonym` questions use metric view synonyms (outlets, vendor, stores, sourcing region, tender type, basket size, unique buyers, turnover, average selling price, average ticket, sales per store) instead of measure names.
* Committed SQL uses only the `${target_catalog}.${target_schema}` tokens. No workspace identifiers are in the file.
