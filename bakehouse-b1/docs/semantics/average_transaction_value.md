---
term: Average Transaction Value
synonyms: [average order value, AOV, average ticket, average basket value]
domain: bakehouse_sales
subdomain: sales
related_terms: [Revenue, Point of Sale Transaction, Units Sold]
sources:
  - https://en.wikipedia.org/wiki/Revenue
  - https://en.wikipedia.org/wiki/Point_of_sale
  - https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/
---

## Definition
Revenue divided by the number of point of sale transactions. This formula is derived from the definitions of [revenue](https://en.wikipedia.org/wiki/Revenue) and the [point of sale](https://en.wikipedia.org/wiki/Point_of_sale) transaction; no published formula was found. The AOV synonym is used for this data in [Create the Bakehouse Sales Assistant](https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/).

## Business context
Shows how much customers spend per visit; used to compare franchises and to judge upselling and pricing.

## Data usage
`SUM(totalPrice) / COUNT(DISTINCT transactionID)` over `samples.bakehouse.sales_transactions`.
