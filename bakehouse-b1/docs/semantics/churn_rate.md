---
term: Churn Rate
synonyms: [attrition rate, customer turnover, customer defection]
domain: bakehouse_sales
subdomain: sales
related_terms: [Customer Retention, Customer, Customer Lifetime Value]
sources:
  - https://en.wikipedia.org/wiki/Churn_rate
---

## Definition
The proportion of customers who leave a defined group during a specified period ([Churn rate](https://en.wikipedia.org/wiki/Churn_rate)).

## Business context
The complement of retention; it is a key input to customer lifetime value modelling ([Churn rate](https://en.wikipedia.org/wiki/Churn_rate)). Bakery customers have no contract, so "leaving" must be defined as no purchase in a period.

## Data usage
Derived: customers active in period N with no transaction in period N+1, divided by customers active in period N (`customerID`, `dateTime` in `samples.bakehouse.sales_transactions`).
