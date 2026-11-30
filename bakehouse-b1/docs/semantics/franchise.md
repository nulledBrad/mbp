---
term: Franchise
synonyms: [franchise location, outlet, store, franchisee, shop]
domain: bakehouse_sales
subdomain: franchise_network
related_terms: [Royalty, Same-Store Sales, Supplier, Revenue]
sources:
  - https://en.wikipedia.org/wiki/Franchising
---

## Definition
Franchising is a business practice in which a franchisor licenses its business model, know-how and brand to a franchisee, which pays fees and follows a franchise agreement ([Franchising](https://en.wikipedia.org/wiki/Franchising)). Here a franchise is one licensed outlet.

## Business context
Franchising lets the franchisor grow with less capital and liability than corporate-owned outlets ([Franchising](https://en.wikipedia.org/wiki/Franchising)). Outlet comparisons drive network decisions.

## Data usage
`samples.bakehouse.sales_franchises` keyed by `franchiseID`, joined to `sales_transactions.franchiseID` and `media_customer_reviews.franchiseID`. Dimensions: `name`, `city`, `district`, `country`, `size`. "Franchise" in questions means the franchise `name`.
