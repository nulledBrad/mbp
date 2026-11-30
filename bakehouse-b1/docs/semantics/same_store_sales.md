---
term: Same-Store Sales
synonyms: [comparable store sales, comp sales, like-for-like sales, identical store sales]
domain: bakehouse_sales
subdomain: franchise_network
related_terms: [Revenue, Franchise]
sources:
  - https://en.wikipedia.org/wiki/Same-store_sales
---

## Definition
The change in revenue of a chain's existing outlets over a period compared with an identical earlier period, usually the previous year, excluding new and closed outlets; expressed as a percentage ([Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales)).

## Business context
Separates organic growth from growth by opening outlets. Methods vary, so the rule must be fixed and documented ([Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales)).

## Data usage
Derived: for franchises with sales in both periods, `(SUM(totalPrice) current - SUM(totalPrice) prior) / SUM(totalPrice) prior * 100`, using `franchiseID` and `dateTime` in `samples.bakehouse.sales_transactions`. No outlet open date exists.
