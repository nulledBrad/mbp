---
term: Revenue
synonyms: [sales, total sales, sales amount]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Average Order Value, Average Unit Price, Revenue per Franchise, Product Revenue Share]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

The sum of transaction total price across sales transactions.

## Business context

The headline sales KPI for franchise operations managers and regional leads. Total price already equals quantity times unit price, so revenue is never recomputed from those columns.

## Data usage

`SUM(totalPrice)` over `sales_transactions`. Franchise geography filters use `sales_franchises`.
