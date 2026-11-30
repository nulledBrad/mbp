# Session 06 (wave 3): Metric View Registration & Smoke Tests

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass.

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` at 8683cfc (read-only Repos API GET; no Git commands run).
* Checked prerequisites without reading their contents: `ontology-metric-views/.databricks/bundle/dev/variable-overrides.json` exists; the SDK wheel 0.1.2 exists in the SDK `sdk_wheels` volume under `releases/0.1.2/`.
* From `ontology-metric-views/`: `bundle validate --strict --target dev` (Validation OK), then `bundle deploy --target dev` (created the ontology schema, its grants and the `register_metric_views` job; 3 created, 0 changed, 0 deleted).
* `bundle run register_metric_views --target dev`: run 64769800286092 of job 427450824448694, TERMINATED SUCCESS (17:44:02-17:46:48 UTC, after the build run started at 16:58:49 UTC).
* Wrote `docs/registration/registration_results.md` and `docs/registration/resolved_target.json` (from `bundle summary --target dev`).

## Results

* `generate_manifest`: 5 views, 0 warnings. `register_each_mv`: 5/5 iterations SUCCESS, all `registered`. `smoke_test`: 5/5 passed. `cardinality_test`: 3 joined views checked, no inflation.
* All 5 views appear as `METRIC_VIEW` in the dev target schema's `information_schema.tables` (independent of the job output). The `mv_bakehouse_sales_transactions` materialization block registered without error and created 2 backing materialized views.
* SDK: the job environment installs the 0.1.2 wheel; no vendored copy exists in the bundle.

## Decisions

* `resolved_target.json` was written from the `bundle summary --target dev` JSON (same fields as `targets resolve`: catalog, schema, warehouse_id, source, resolved_at) instead of running `python -m genie_ontology_modeled_knowledge_sdk.targets resolve`, because that command shells out to the CLI, which this session reaches through the CLI tool only. Values cross-checked: the schema exists with that catalog/name, and the warehouse id resolves (Serverless Starter Warehouse).
* The authorization names the bundle `ontology-metric-views` (the bundle root folder); its `bundle.name` is `bakehouse-b1-ontology-metric-views`. Same bundle; only the `dev` target was deployed.

## Checks

* bundle validate --strict --target dev: pass.
* bundle deploy --target dev: pass.
* register_metric_views run SUCCESS after build start: pass.
* Every manifest entry registered, smoke_test and cardinality_test SUCCESS: pass.
* Installed wheel 0.1.2 imported (not vendored): pass (job environment + no vendored folder).
* resolved_target.json parses and matches UC: pass.

## Files and assets

* Files: `docs/registration/registration_results.md`, `docs/registration/resolved_target.json`.
* Assets: schema `genie_sdk_bakehouse.dev_bradley_williamson_ontology_bakehouse_b1` (+ grants), job 427450824448694, 5 metric views in that schema (+ 2 backing materialized views).

## Notes for later sessions

* 08/09: render agents with `--params docs/registration/resolved_target.json`.

## Requests

None.
