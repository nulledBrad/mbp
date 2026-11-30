# Metric View Registration Results

Session 06, wave 3, build run 452109773130648. Bundle `ontology-metric-views` (name `bakehouse-b1-ontology-metric-views`), target `dev`, deployed from branch `genie-build-bakehouse-b1` at commit 8683cfc.

## register_metric_views run

| Field | Value |
|---|---|
| Job id | 427450824448694 (`[dev bradley_williamson] register_metric_views`) |
| Run id | 64769800286092 |
| Result state | TERMINATED SUCCESS |
| Start time | 2026-11-30 17:44:02 UTC |
| End time | 2026-11-30 17:46:48 UTC |
| Build run start | 2026-11-30 16:58:49 UTC (registration run started after it) |

## Task results

| Task | Result | Output |
|---|---|---|
| `generate_manifest` | SUCCESS | 5 metric views, 0 warnings |
| `register_each_mv` (for_each, 5 iterations) | SUCCESS | 5/5 iterations SUCCESS |
| `smoke_test` | SUCCESS | 5 checked, 5 passed, failed: none |
| `cardinality_test` | SUCCESS | 5 views, 3 joined views checked, failed: none |

## Per-view registration (manifest.json: 5 entries)

| Metric view | Registered | Columns | Smoke | Iteration run |
|---|---|---|---|---|
| `${target_catalog}.${target_schema}.mv_bakehouse_sales_customer_reviews` | yes | 10 | pass | 146576778848161 |
| `${target_catalog}.${target_schema}.mv_bakehouse_sales_customers` | yes | 5 | pass | 36484201987942 |
| `${target_catalog}.${target_schema}.mv_bakehouse_sales_franchises` | yes | 13 | pass | 530022704590361 |
| `${target_catalog}.${target_schema}.mv_bakehouse_sales_suppliers` | yes | 11 | pass | 1113404431027851 |
| `${target_catalog}.${target_schema}.mv_bakehouse_sales_transactions` | yes | 30 | pass | 840930749385293 |

Independent check: `information_schema.tables` of the dev target schema lists all 5 as `METRIC_VIEW`, last altered 2026-11-30 17:45-17:46 UTC (this run). The materialization block on `mv_bakehouse_sales_transactions` created its two backing materialized views (`sales_by_supplier`, `sales_by_week_product_franchise`) during registration.

## SDK imported by the job

Installed wheel `genie_ontology_modeled_knowledge_sdk` 0.1.2, not a vendored copy. Evidence: the deployed job's environment `sdk` (environment_version 2) has the single dependency `<sdk_volume_path>/releases/0.1.2/genie_ontology_modeled_knowledge_sdk-0.1.2-py3-none-any.whl`, used by every task (the for_each inner task included), and the bundle has no `src/genie_ontology_modeled_knowledge_sdk_vendored/` folder, so `load_sdk()` can only import the installed package.

## Resolved target

`docs/registration/resolved_target.json`, from `bundle summary --target dev`.
