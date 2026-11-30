---
term: Revenue per Franchise
synonyms: [average franchise revenue, sales per franchise]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Revenue, Franchise Size]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

Revenue divided by the number of distinct franchises with sales in the period.

## Business context

Used by regional leads to compare countries, cities and franchise sizes fairly.

## Data usage

`SUM(totalPrice) / COUNT(DISTINCT franchiseID)` over `sales_transactions`.
