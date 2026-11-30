# Session 01 (wave 0): Inputs Check & Report

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass.

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` (read-only check; no Git commands run).
* Installed SDK wheel 0.1.2 from the SDK `sdk_wheels` volume into the session (not vendored) and used `genie_ontology_modeled_knowledge_sdk.config`.
* `validate_config(sdk_config.json)`: 0 errors. `python -m genie_ontology_modeled_knowledge_sdk.config sdk_config.json`: exit 0.
* `expand_tables`: 5 tables in `samples.bakehouse` (media_customer_reviews, sales_customers, sales_franchises, sales_suppliers, sales_transactions).
* `check_access`: 0 problems. Cross-check: read-only `COUNT(*)` succeeded on all 5 tables (204, 300, 48, 27, 3333 rows).
* Target catalog `genie_sdk_bakehouse` exists; supplemental dir `/Volumes/genie_sdk_bakehouse/inputs/requirements/` lists 1 file (`bakehouse_business_requirements.md`). No dashboard inputs.
* Wrote `docs/inputs_report.md` with sections Config, Source tables, Supplemental inputs, Access problems (`none`), Date.

## Decisions

* `warehouse_id` is reported as "set" rather than by value, following the project convention of no workspace-specific identifiers in committed files.

## Notes for later sessions

* `pages_domain_id` is not set in `sdk_config.json`, so session 07 (UC Pages, wave 4) will run the dry run only unless the owner sets it.
* `sdk_config.json` `skills` has `catalog` and `schema` only (no per-skill ids); sessions 02-05 should resolve skills from that schema or use the SKILL.md fallback.

## Files and assets

* Created: `docs/inputs_report.md`. No Unity Catalog objects created or changed.

## Checks

* validate_config 0 errors: pass
* report lists every expanded table: pass
* Access problems = none: pass

## Requests

None.
