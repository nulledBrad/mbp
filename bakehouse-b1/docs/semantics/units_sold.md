---
term: Units Sold
synonyms: [quantity, quantity sold, volume, items sold]
domain: bakehouse_sales
subdomain: sales
related_terms: [Average Unit Price, Bakery Product, Revenue]
sources:
  - https://en.wikipedia.org/wiki/Unit_price
---

## Definition
The total number of product units sold in a period; it is the denominator of average price per unit ([Unit price](https://en.wikipedia.org/wiki/Unit_price)).

## Business context
Volume view of demand, independent of price; used for product mix and production planning.

## Data usage
`SUM(quantity)` over `samples.bakehouse.sales_transactions`, usually by `product`.
