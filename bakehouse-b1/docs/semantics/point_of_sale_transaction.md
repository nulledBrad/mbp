---
term: Point of Sale Transaction
synonyms: [transaction, sale, POS transaction, order, purchase]
domain: bakehouse_sales
subdomain: sales
related_terms: [Revenue, Average Transaction Value, Payment Method, Customer]
sources:
  - https://en.wikipedia.org/wiki/Point_of_sale
---

## Definition
The point of sale (POS) is the time and place at which a retail transaction is completed: the merchant calculates the amount owed, the customer pays, and a receipt may be issued ([Point of sale](https://en.wikipedia.org/wiki/Point_of_sale)).

## Business context
The transaction is the basic unit of sales reporting. Counts of transactions drive traffic analysis and are the denominator of average transaction value.

## Data usage
One row of `samples.bakehouse.sales_transactions`, identified by `transactionID`, timed by `dateTime`. Transaction count = `COUNT(DISTINCT transactionID)`.
