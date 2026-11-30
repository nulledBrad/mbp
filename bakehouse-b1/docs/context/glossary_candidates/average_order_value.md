---
term: Average Order Value
synonyms: [AOV, average transaction value, average basket]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Revenue]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

Revenue divided by the number of distinct transactions.

## Business context

Shows how much a typical transaction is worth; used to compare franchises and periods.

## Data usage

`SUM(totalPrice) / COUNT(DISTINCT transactionID)` over `sales_transactions`.
