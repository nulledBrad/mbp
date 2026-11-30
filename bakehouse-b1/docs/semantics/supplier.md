---
term: Supplier
synonyms: [vendor, ingredient supplier, provider]
domain: bakehouse_sales
subdomain: franchise_network
related_terms: [Approved Supplier, Franchise]
sources:
  - https://en.wikipedia.org/wiki/Vendor
---

## Definition
In a supply chain, a supplier (vendor) is an enterprise that contributes goods or services and sells them to the next link in the chain ([Vendor](https://en.wikipedia.org/wiki/Vendor)).

## Business context
Ingredient suppliers serve the franchise outlets; supplier location and size matter for sourcing risk.

## Data usage
`samples.bakehouse.sales_suppliers` keyed by `supplierID`, joined from `sales_franchises.supplierID`. Dimensions: `name`, `ingredient`, `continent`, `city`, `size`, `approved`.
