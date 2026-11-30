---
term: Customer Retention
synonyms: [retention rate, repeat customers, customer loyalty]
domain: bakehouse_sales
subdomain: sales
related_terms: [Churn Rate, Customer, Customer Lifetime Value]
sources:
  - https://en.wikipedia.org/wiki/Customer_retention
---

## Definition
The ability of a company to retain its customers over a specified period, so that they return and continue to buy ([Customer retention](https://en.wikipedia.org/wiki/Customer_retention)).

## Business context
Repeat purchase is cheaper than acquisition; retention by franchise shows local loyalty.

## Data usage
Derived: customers with transactions in period N and N+1, divided by customers with transactions in period N, using `customerID` and `dateTime` in `samples.bakehouse.sales_transactions`. Period rule to be confirmed.
