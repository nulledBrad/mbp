---
term: Product Revenue Share
synonyms: [product share, share of revenue, product mix share]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Revenue]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

A product's revenue divided by total revenue in the same filter context.

## Business context

Used by franchise operations managers to read product mix.

## Data usage

Product `SUM(totalPrice)` divided by total `SUM(totalPrice)` with the same non-product filters (needs review in metric view synthesis).
