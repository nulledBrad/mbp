# Session 05 (wave 2): Metric View YAML Synthesis

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass.

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` (read-only Repos API GET; no Git commands run).
* Loaded the `ontology-mv-synthesis` skill (user skills copy; the Unity Catalog skill id was not resolvable from `readSkillFile`) plus the platform `metric-views` skill (joins-correctness, materialization, level-of-detail, semantic-metadata).
* Read inputs: `sdk_config.json`, `docs/research/02` and `05`, glossary terms in `docs/semantics/`, `docs/context/bakehouse_business_requirements_md_context.md`, all 5 table profiles and `data_model_summary.md`, and the wave 1 session summaries.
* Installed the SDK wheel 0.1.2 from the SDK `sdk_wheels` volume in a serverless session and used `mv_yaml` / `manifest` from it.
* Wrote 5 metric view YAML files and `manifest.json`. Read-only SQL only; nothing registered.

## Metric views (domain `bakehouse_sales`)

| View | Subdomain | Grain (source) | Joins (verified) | Materialization |
|---|---|---|---|---|
| `mv_bakehouse_sales_transactions` | sales | one row per transaction (`sales_transactions`) | customers (m:1, orphan 0.0), franchises (m:1, orphan 0.0) -> nested suppliers (1:1 on matched keys, orphan 0.4375, LEFT) | yes: 3 joins incl. nested + headline revenue KPIs |
| `mv_bakehouse_sales_customers` | sales | one row per customer (`sales_customers`) | none | no |
| `mv_bakehouse_sales_franchises` | franchise_network | one row per franchise (`sales_franchises`) | suppliers (1:1 on matched keys, orphan 0.4375, LEFT) | no |
| `mv_bakehouse_sales_suppliers` | franchise_network | one row per supplier (`sales_suppliers`) | none | no |
| `mv_bakehouse_sales_customer_reviews` | customer_feedback | one row per review (`media_customer_reviews`) | franchises (m:1, orphan 0.0) | no |

File names follow `mv_<domain>_<process>` with domain `bakehouse_sales` (the research proposal's `mv_bakehouse_*` names were proposals).

## KPI -> metric view mapping

| KPI (research / context) | Metric view | Measure |
|---|---|---|
| Revenue / total sales | transactions | `Revenue` = SUM(totalPrice) |
| Units sold | transactions | `Units Sold` |
| Transaction count | transactions | `Transaction Count` = COUNT(DISTINCT transactionID) |
| Average order value (AOV) | transactions | `Average Order Value` |
| Average unit price (weighted) | transactions | `Average Unit Price` = Revenue / Units Sold |
| Units per transaction | transactions | `Units per Transaction` |
| Active / unique customers (bought something) | transactions | `Active Customers` |
| Revenue (sales) per franchise | transactions | `Revenue per Franchise`, `Franchises With Sales`; per-franchise sales = `Revenue` by `Franchise ID` / `Franchise Name` |
| Product revenue share | transactions | not a measure: `Revenue` by `Product` divided by total `Revenue` (see Decisions) |
| Payment method mix % | transactions | not a measure: `Transaction Count` by `Payment Method` (see Decisions) |
| Customer base by geography | customers | `Customer Count` |
| Franchise count by size / country | franchises | `Franchise Count`; supplier coverage `Franchises With Known Supplier`, `Supplier Coverage Rate` |
| Approved supplier share % | suppliers | `Supplier Count`, `Approved Supplier Count`, `Approved Supplier Share` |
| Review count | customer_reviews | `Review Count`, `Reviewed Franchises`, `Reviews per Franchise` |
| Same-store sales growth, customer retention, churn | not modelled | data covers 17 days in one month; no prior period or outlet open date |
| Estimated royalty, customer lifetime value, CSAT, NPS, review sentiment | not modelled | no royalty rate, cost, rating or survey data; sentiment is out of scope per requirements |

## Decisions

* Business rules applied: Revenue = SUM(totalPrice), never recomputed; weighted average unit price; franchise geography for "sales in <place>", customer geography only for "customers from <place>" (named `Franchise *` vs `Customer *`); supplier joins are LEFT with `COALESCE(..., 'Unknown supplier')`; `Franchise Size Rank` / `Supplier Size Rank` sort keys (S < M < L < XL < XXL); `Payment Method` uses `INITCAP` (Amex, Mastercard, Visa); weeks via `DATE_TRUNC('WEEK')` (Monday start); exact country values listed in comments (`US` for franchises, `USA` for customers).
* Privacy: `cardNumber`, customer names, email, phone, address, postal code and review text are not exposed. Customer `state` left out (inconsistent format per the EDA flag). No `customerID` dimension (aggregate customers, never list individuals).
* Product revenue share and payment mix % were not added as measures. They need a window (`range: all`) measure; its behaviour with composition and materialization could not be verified without DDL in this read-only session. Genie can compute them from `Revenue` / `Transaction Count` grouped by product / payment method. Tuning sessions (12-17) may add them if the benchmark shows a need.
* No currency `format` on Revenue: the data and requirements do not state a currency.
* Materialization: only the transactions view meets a skill threshold (3 joins including nested; headline KPIs). The EDA notes it is not needed for performance (3333 rows); the block follows the skill rule. Two `aggregated` entries with categorical dimensions only (`Transaction Week`, `Product`, `Payment Method`, `Franchise Country`, `Franchise Size`; `Supplier Name`, `Supplier Ingredient`, `Franchise Country`), `measures: "*"`, `refresh_policy: auto`, `cluster_by: {auto: true}`, schedule every 6 hours. No `parameters:` block anywhere.
* `# verified:` comments sit directly above each join (MV005 does not see them when another comment line sits between the comment and the join).

## Checks

* `python -m genie_ontology_modeled_knowledge_sdk.mv_yaml validate metric_views` (wheel 0.1.2, from the bundle root): exit 0, `5 file(s) checked: 0 error(s), 0 warning(s)`. The first run had 2 MV005 warnings (comment placement), fixed.
* `manifest.build_manifest` + `manifest.write_manifest`: 5 entries sorted by name, subdomains from the `# subdomain:` comments; `validate_manifest_json` on the written file: no problems; it lists every `*.yml` under `metric_views/`.
* No literal catalog, schema, user, warehouse id or `$$` in any YAML; every `source:` uses `${source_catalog}.${source_schema}.` (scripted scan).
* `mv_yaml.render_ddl` with dev parameters leaves no `${`. `EXPLAIN` of the rendered DDL was tried but is not evidence: the target dev schema does not exist yet (created in wave 3), and with an existing schema a negative control with a typo column also passed, so EXPLAIN does not check the YAML body.
* Expression check instead: for each view, ran read-only SQL equivalent to the YAML (same joins as LEFT joins, every dimension expr, every non-composed measure expr; composed `MEASURE()` references checked against measure names). All resolved. Totals match the requirements' expected answers: Revenue 66,471 (Q1), 3,333 transactions (Q2), 22,157 units (Q5), 300 active customers (Q9), franchise sizes S 10 / M 10 / L 9 / XL 10 / XXL 9 (Q7), 204 reviews over 48 franchises (Q10), payment methods Mastercard 1,144 / Amex 1,106 / Visa 1,083 (Q6). The transactions join returns 3,333 rows (no fan-out).
* `databricks bundle validate --strict --target dev` on `ontology-metric-views`: Validation OK.

## Files

* Created: `ontology-metric-views/metric_views/bakehouse_sales/{mv_bakehouse_sales_transactions,mv_bakehouse_sales_customers,mv_bakehouse_sales_franchises,mv_bakehouse_sales_suppliers,mv_bakehouse_sales_customer_reviews}.yml`, `ontology-metric-views/metric_views/manifest.json` (written by `manifest.write_manifest`).
* No Unity Catalog objects created or changed.

## Notes for later sessions

* 06 (registration): materialization on `mv_bakehouse_sales_transactions` creates backing materialized views at registration; if registration fails on the materialization block, that block is the first suspect (requests to session 12+ to remove it, since the data is tiny).
* 08 (curation): 5 views, 3 subdomains, one agent (below `max_metric_views_per_agent` 30).
* 10 (benchmarks): `Franchise Country` uses `US`, `Customer Country` uses `USA`; rank franchises by `Franchise ID` (names not unique).

## Requests

None.
