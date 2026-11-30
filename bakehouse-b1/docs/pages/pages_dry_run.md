# UC Pages Dry Run: bakehouse_sales

Session 07, wave 4, build run 452109773130648. Date: 2026-11-30. SDK `genie_ontology_modeled_knowledge_sdk` 0.1.2 (wheel), `pages.upsert_pages(terms, RestPagesClient(ws), dry_run=True)`, no `domain_id` (`sdk_config.json` has no `pages_domain_id`). Nothing was written.

## Inputs and merge

* `docs/semantics/` (session 02): 18 terms parsed.
* `docs/context/glossary_candidates/` (session 03): 8 terms parsed.
* Merge rule (plan 07): when both folders define a term (title match, case and underscore insensitive), the `docs/semantics/` version wins and the candidate's new synonyms and sources are appended.
  * Merged: Approved Supplier (+1 source), Average Unit Price (+1 synonym, +1 source), Revenue (+1 synonym, +1 source).
  * Added from context: Active Customers, Average Order Value, Franchise Size, Product Revenue Share, Revenue per Franchise (subdomain `unassigned`).
* Merged total: 23 terms. Every `related_terms` entry of the merged terms names a merged term. The "Unknown Supplier" related term that session 03 flagged in its `approved_supplier.md` candidate is dropped, because the semantics version of Approved Supplier wins.

## Planned actions

All 23 terms: action `skipped`, reason `no_domain_id`, page id none, collisions none reported.

| Term | Subdomain | Planned action | Reason |
|---|---|---|---|
| Active Customers | unassigned | skipped | no_domain_id |
| Approved Supplier | franchise_network | skipped | no_domain_id |
| Average Order Value | unassigned | skipped | no_domain_id |
| Average Transaction Value | sales | skipped | no_domain_id |
| Average Unit Price | sales | skipped | no_domain_id |
| Bakery Product | sales | skipped | no_domain_id |
| Churn Rate | sales | skipped | no_domain_id |
| Customer | sales | skipped | no_domain_id |
| Customer Lifetime Value | sales | skipped | no_domain_id |
| Customer Retention | sales | skipped | no_domain_id |
| Customer Review | customer_feedback | skipped | no_domain_id |
| Franchise | franchise_network | skipped | no_domain_id |
| Franchise Size | unassigned | skipped | no_domain_id |
| Payment Method | sales | skipped | no_domain_id |
| Point of Sale Transaction | sales | skipped | no_domain_id |
| Product Revenue Share | unassigned | skipped | no_domain_id |
| Revenue | sales | skipped | no_domain_id |
| Revenue per Franchise | unassigned | skipped | no_domain_id |
| Review Sentiment | customer_feedback | skipped | no_domain_id |
| Royalty | franchise_network | skipped | no_domain_id |
| Same-Store Sales | franchise_network | skipped | no_domain_id |
| Supplier | franchise_network | skipped | no_domain_id |
| Units Sold | sales | skipped | no_domain_id |

With a `domain_id`, every term would be a create, unless a same-title page already exists in that domain.

## Findings

* **Knowledge pages are not enabled for this account.** A direct read-only `RestPagesClient(ws).list_pages(None)` call (`GET /api/2.0/knowledge/pages`) returned `PermissionDenied: Knowledge pages are not enabled for this account.` So the account-wide collision check could not run, and "no collisions" above is unverified.
* **SDK note missing.** The SDK docstring says a refused account-wide listing in a dry run adds a note to `reason`. In this run, the `skipped` results carried only `no_domain_id`, with no note about the refusal. Inference: the note is not attached on the no-domain path. This is a possible SDK issue.
* **Possible duplicate concept.** Average Order Value (context) and Average Transaction Value (semantics) have different titles, so they were not merged. Review before publishing.
