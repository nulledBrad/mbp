---
term: Active Customers
synonyms: [buying customers, customers who bought]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Revenue]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

The number of distinct customers with at least one transaction in the period.

## Business context

Customers are reported in aggregate only; individual customers and their contact details are never listed.

## Data usage

`COUNT(DISTINCT customerID)` over `sales_transactions` in the filtered period.
