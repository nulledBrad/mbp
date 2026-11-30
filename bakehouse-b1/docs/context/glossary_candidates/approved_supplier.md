---
term: Approved Supplier
synonyms: [approved vendor]
domain: bakehouse_sales
subdomain: unassigned
related_terms: [Unknown Supplier]
sources: [/Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md]
---

## Definition

A supplier whose approved flag is 'Y'.

## Business context

Used by the supply chain analyst to see which suppliers serve which franchises. Franchises whose supplier is not in the supplier table are reported as "Unknown supplier", and their sales are kept.

## Data usage

`sales_suppliers.approved = 'Y'`; join `sales_franchises.supplierID = sales_suppliers.supplierID` as a LEFT JOIN.
