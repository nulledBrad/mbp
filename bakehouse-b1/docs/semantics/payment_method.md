---
term: Payment Method
synonyms: [tender type, payment type, method of payment]
domain: bakehouse_sales
subdomain: sales
related_terms: [Point of Sale Transaction]
sources:
  - https://en.wikipedia.org/wiki/Payment
  - https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard
---

## Definition
The way a customer tenders value for a purchase, for example cash, cheque, mobile payment or bank transfer ([Payment](https://en.wikipedia.org/wiki/Payment)).

## Business context
Payment mix informs checkout operations and card processing. Card numbers are cardholder data governed by PCI DSS ([Payment Card Industry Data Security Standard](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard)).

## Data usage
`samples.bakehouse.sales_transactions.paymentMethod` as a dimension; mix % = transactions per method / all transactions. Never expose `cardNumber`.
