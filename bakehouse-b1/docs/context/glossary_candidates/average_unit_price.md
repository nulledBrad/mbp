---
term: Average Unit Price
synonyms: [weighted average price, average price per unit]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Revenue]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

Revenue divided by units sold: a weighted average, not the plain average of unit price.

## Business context

Used for product mix and pricing comparisons across franchises.

## Data usage

`SUM(totalPrice) / SUM(quantity)` over `sales_transactions`; never `AVG(unitPrice)`.
