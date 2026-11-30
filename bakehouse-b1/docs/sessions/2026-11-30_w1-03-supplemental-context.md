# Session 03 (wave 1): Supplemental Context Extraction

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass.

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` (read-only Repos API check; no Git commands run).
* Loaded the `ontology-context-extraction` skill from the owner's skills folder (same skill as the copy published to the SDK schema named in `sdk_config.json` `skills`).
* Listed `/Volumes/genie_sdk_bakehouse/inputs/requirements/` (read-only): 1 file, `bakehouse_business_requirements.md` (3955 bytes). No `dashboard_inputs` configured.
* Read the file as text and extracted business rules (14), KPI formulas (9), join criteria (4), filters (6), hierarchies (4), the owner's Q1-Q10 expected answers and open questions.
* `docs/research/05_domain_subdomain_proposal.md` did not exist when this session ran, so every finding is tagged `subdomain: unassigned`.
* `docs/semantics/` was empty, so no candidate term was skipped as a duplicate.

## Files written

* `docs/context/00_source_inventory.md` (Status: 1 files found, 1 processed)
* `docs/context/bakehouse_business_requirements_md_context.md`
* `docs/context/glossary_candidates/`: `revenue.md`, `average_order_value.md`, `average_unit_price.md`, `active_customers.md`, `revenue_per_franchise.md`, `product_revenue_share.md`, `approved_supplier.md`, `franchise_size.md`

No Unity Catalog objects or volume files were created, changed or deleted.

## Decisions

* Source locations cite the section heading of the source file; the full `/Volumes/...` path is given once at the top of the context doc (one source file).
* Added a "Reference questions" section (Q1-Q10 with expected answers) beyond the skill template, for benchmark authoring (sessions 10a-10c) and tuning. They are recorded as claims to verify.
* Units sold, Transactions and Review count are kept as KPIs in the context doc but not as glossary candidates (self-explanatory); 8 candidates written.
* Product revenue share SQL sketch is marked `needs review` (filter-context semantics).

## Notes for later sessions

* 04 (deep EDA): verify the four stated joins (implied many-to-one) and the orphan `supplierID` rule; confirm column names for payment method, product and franchise size; check review coverage across 48 franchises.
* 05 (MV synthesis): use franchise geography by default, customer geography only for "customers from"; LEFT JOIN suppliers with "Unknown supplier"; weighted average unit price; size ordering S<M<L<XL<XXL; exact-match country values; exclude restricted PII columns.
* 07 (UC Pages): `approved_supplier.md` lists related term "Unknown Supplier", which has no term file; merge or drop it.

## Checks

* `00_source_inventory.md` exists with a `## Status:` line: pass
* Every processed inventory row has its context doc: pass
* Context doc has all five tables plus open questions: pass
* `pages.parse_glossary('docs/context/glossary_candidates')` (SDK source in the Git folder): pass, 8 terms, each with sources and a definition
* Nothing written to `docs/semantics/` or to the volume: pass

## Requests

None.
