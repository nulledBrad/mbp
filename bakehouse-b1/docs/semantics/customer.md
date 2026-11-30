---
term: Customer
synonyms: [consumer, shopper, buyer, guest]
domain: bakehouse_sales
subdomain: sales
related_terms: [Point of Sale Transaction, Customer Retention, Churn Rate, Customer Lifetime Value]
sources:
  - https://en.wikipedia.org/wiki/Retail
  - https://en.wikipedia.org/wiki/Personal_data
---

## Definition
A consumer who buys goods from a retailer; retail is the sale of goods and services to consumers rather than to businesses ([Retail](https://en.wikipedia.org/wiki/Retail)).

## Business context
Customer counts and geography support reach and loyalty analysis. Names and contact details are personal data ([Personal data](https://en.wikipedia.org/wiki/Personal_data)) and should not be dimensions.

## Data usage
`samples.bakehouse.sales_customers` keyed by `customerID`, joined to `sales_transactions.customerID`. Unique customers = `COUNT(DISTINCT customerID)`. Dimensions: `city`, `state`, `country`, `continent`, `gender`.
