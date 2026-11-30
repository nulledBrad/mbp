---
term: Customer Lifetime Value
synonyms: [CLV, CLTV, LTV, lifetime value]
domain: bakehouse_sales
subdomain: sales
related_terms: [Customer, Customer Retention, Churn Rate, Revenue]
sources:
  - https://en.wikipedia.org/wiki/Customer_lifetime_value
---

## Definition
An estimate of the net profit a customer contributes over the whole future relationship with a business ([Customer lifetime value](https://en.wikipedia.org/wiki/Customer_lifetime_value)).

## Business context
Guides how much to spend on acquiring and keeping customers.

## Data usage
Not yet mapped: the source tables have no cost data. A revenue-only proxy is `SUM(totalPrice)` per `customerID` in `samples.bakehouse.sales_transactions`; label it as historical customer revenue, not CLV.
