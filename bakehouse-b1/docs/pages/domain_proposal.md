# Discover Domain Proposal for UC Pages: bakehouse_sales

Session 07, 2026-11-30. This is a proposal only. No domain or subdomain was created, because creating them is opt-in (project decision 2) and this session's prompt does not approve it.

## Proposed structure

This follows [05_domain_subdomain_proposal.md](../research/05_domain_subdomain_proposal.md).

* Domain: `bakehouse_sales`. Retail sales of bakery products through franchised outlets, with the customers, franchises, ingredient suppliers and customer reviews behind them.
* Subdomains and their pages:
  * `sales`: Average Transaction Value, Average Unit Price, Bakery Product, Churn Rate, Customer, Customer Lifetime Value, Customer Retention, Payment Method, Point of Sale Transaction, Revenue, Units Sold.
  * `franchise_network`: Approved Supplier, Franchise, Royalty, Same-Store Sales, Supplier.
  * `customer_feedback`: Customer Review, Review Sentiment.
  * Unassigned terms from supplemental context. Suggested placement (an inference to confirm): Active Customers, Average Order Value and Product Revenue Share under `sales`; Franchise Size and Revenue per Franchise under `franchise_network`.

## Owner decisions needed

* [ ] Enable Knowledge pages for the account. The Pages API currently returns 403 "not enabled".
* [ ] Create the domain, or pick an existing domain, and set `sdk_config.json` `pages_domain_id`.
* [ ] Decide whether Average Order Value and Average Transaction Value are one term.
