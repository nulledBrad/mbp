# Session 02 (wave 1): Domain Research & Glossary — 2026-11-30

## Result
Pass. Research docs 01-05 and 18 glossary term files written for `bakehouse_sales`; `parse_glossary` parses all 18.

## What was done
* Loaded the `ontology-domain-research` skill (user skill copy; same name as the SDK skill).
* Read column metadata of the 5 source tables from `samples.information_schema.columns` (metadata only, no data scans).
* Web research: no dedicated web search tool was available in this session, so searches ran against the public Wikipedia search API from serverless Python. **10 searches used** (budget 10; stop rule 1). Cited facts come only from page extracts fetched in this session. Two Databricks documentation pages (from docSearch) are also cited.
* Two searches for benchmark values found nothing relevant; `04` records `not found` for every benchmark except the 5-10% franchise royalty range.

## Files
* `docs/research/01_domain_overview.md`, `02_kpi_definitions.md`, `03_regulatory_context.md`, `04_industry_benchmarks.md`, `05_domain_subdomain_proposal.md`
* `docs/semantics/`: point_of_sale_transaction, revenue, average_transaction_value, units_sold, average_unit_price, bakery_product, payment_method, customer, customer_retention, churn_rate, customer_lifetime_value (subdomain `sales`); franchise, royalty, same_store_sales, supplier, approved_supplier (`franchise_network`); customer_review, review_sentiment (`customer_feedback`).

## Decisions
* Subdomains: `sales` (sales_transactions, sales_customers), `franchise_network` (sales_franchises, sales_suppliers), `customer_feedback` (media_customer_reviews). About 5 candidate metric views, so one agent.
* KPI formulas with no published source are marked **derived** (AOV, units per transaction, payment mix, retention ratio, approved supplier share, sentiment share, estimated royalty).
* `03`: `cardNumber` (PCI DSS) and customer contact columns (personal data) should stay out of metric views and agents.

## Conflicts noted
* File names: plan 02 lists `01_terminology.md` and `04_benchmarks.md`; the skill output contract (and the manifest gate, which names only `05_domain_subdomain_proposal.md`) leaves the skill names. Used the skill names `01_domain_overview.md` and `04_industry_benchmarks.md`.

## Checks
* `parse_glossary('docs/semantics')` (SDK 0.1.2 wheel): 18 of 18 files parsed; every `related_terms` entry names an existing term; domain and subdomain valid.
* Research docs 01-05: each has `## Sources` with https links (17, 17, 7, 5, 5); `02` has a `formula` column; `04` uses `not found`.
* `05` assigns each of the 5 source tables to exactly one subdomain.
* All 28 cited URLs returned HTTP 200.
* No workspace-specific identifiers (catalog, user, host, warehouse id) in any research or semantics file.

## Requests for later sessions
* Session 05: confirm the derived KPI formulas against the EDA profiles (session 04) and the supplemental requirements (session 03); exclude `cardNumber` and customer contact columns.
