---
term: Average Unit Price
synonyms: [average price per unit, average selling price, unit price, ASP]
domain: bakehouse_sales
subdomain: sales
related_terms: [Units Sold, Revenue, Bakery Product]
sources:
  - https://en.wikipedia.org/wiki/Unit_price
---

## Definition
A product's average price is its total sales revenue divided by the total units sold ([Unit price](https://en.wikipedia.org/wiki/Unit_price)).

## Business context
Tracks realised pricing by product and outlet; a weighted average, so it differs from a plain average of listed prices when quantities vary.

## Data usage
`SUM(totalPrice) / SUM(quantity)` over `samples.bakehouse.sales_transactions`; the per-row list price is `unitPrice`.
