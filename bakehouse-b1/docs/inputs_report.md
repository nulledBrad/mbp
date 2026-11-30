# Inputs Report — bakehouse-b1 (bakehouse_sales)

Produced by build session 01 (wave 0) with the installed SDK `genie_ontology_modeled_knowledge_sdk` 0.1.2 (`config.load_config`, `validate_config`, `expand_tables`, `check_access`). Read-only on Unity Catalog.

## Config

| Field | Value |
|---|---|
| `target_catalog` | `genie_sdk_bakehouse` |
| `target_schema` | `ontology_bakehouse_b1` |
| `domain_name` | `bakehouse_sales` |
| `domain_context` | Bakehouse franchise sales: customers buy bakery products at franchise locations supplied by ingredient suppliers, and leave reviews. |
| `source_tables` | 5 tables (listed below) |
| `source_catalogs` / `source_schemas` | none |
| `source_catalog_for_reads` | not set |
| `supplemental_volume_dirs` | `/Volumes/genie_sdk_bakehouse/inputs/requirements/` |
| `dashboard_inputs` | none |
| `warehouse_id` | set (value in `sdk_config.json`) |
| `max_metric_views_per_agent` | 30 |
| `sdk_distribution` | `wheel` |
| `skills` | catalog `genie_sdk_bakehouse`, schema `dev_bradley_williamson_ontology_sdk` |
| `pages_domain_id` | not set (the UC Pages session in wave 4 runs the dry run only) |

`validate_config`: 0 errors. `python -m genie_ontology_modeled_knowledge_sdk.config sdk_config.json`: exit 0.

## Source tables

Expanded by `expand_tables` (5 tables). Column counts from Unity Catalog metadata; row counts from a read-only `COUNT(*)` to confirm the data is readable.

* `samples.bakehouse.media_customer_reviews` — 4 columns, 204 rows
* `samples.bakehouse.sales_customers` — 12 columns, 300 rows
* `samples.bakehouse.sales_franchises` — 10 columns, 48 rows
* `samples.bakehouse.sales_suppliers` — 10 columns, 27 rows
* `samples.bakehouse.sales_transactions` — 10 columns, 3333 rows

## Supplemental inputs

* `/Volumes/genie_sdk_bakehouse/inputs/requirements/` — listable; 1 file: `bakehouse_business_requirements.md`
* Dashboard inputs: none configured.
* Target catalog `genie_sdk_bakehouse`: exists and is accessible.

## Access problems

none

## Date

2026-11-30
