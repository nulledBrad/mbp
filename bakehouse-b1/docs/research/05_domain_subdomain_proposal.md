# 05 Domain / Subdomain Proposal — bakehouse_sales

## Proposed domain
* Name: bakehouse_sales
* Description: Retail sales of bakery products through franchised outlets, with the customers, franchises, ingredient suppliers and customer reviews behind them.

## Subdomains
| subdomain | description | source tables | candidate metric views | glossary terms |
|---|---|---|---|---|
| sales | POS transactions, products, payments and the customers who buy | samples.bakehouse.sales_transactions, samples.bakehouse.sales_customers | mv_bakehouse_sales_transactions, mv_bakehouse_sales_customers | point_of_sale_transaction, revenue, average_transaction_value, units_sold, average_unit_price, bakery_product, payment_method, customer, customer_retention, churn_rate, customer_lifetime_value |
| franchise_network | Franchise outlets and the ingredient suppliers that serve them | samples.bakehouse.sales_franchises, samples.bakehouse.sales_suppliers | mv_bakehouse_franchise_performance, mv_bakehouse_suppliers | franchise, royalty, same_store_sales, supplier, approved_supplier |
| customer_feedback | Customer reviews of franchise outlets | samples.bakehouse.media_customer_reviews | mv_bakehouse_customer_reviews | customer_review, review_sentiment |

## Rationale
* The split follows the three business processes in the research: selling at the point of sale ([01](01_domain_overview.md); [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale)), running the franchise and supply network ([Franchising](https://en.wikipedia.org/wiki/Franchising), [Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation)), and listening to customers ([Customer review](https://en.wikipedia.org/wiki/Customer_review), [Voice of the customer](https://en.wikipedia.org/wiki/Voice_of_the_customer)).
* Suppliers are grouped with franchises because each franchise row carries a `supplierID` (from table metadata), so supplier analysis is reached through the franchise.
* Candidate metric view names are proposals; session 05 decides the final set per business process and grain.
* About 5 metric views in total, far below `max_metric_views_per_agent` (30), so one Genie Agent covers the domain (project decision 1). No subdomain is close to the limit.

## Alternatives considered
* **One subdomain for everything.** Simpler, but UC Pages and glossary terms lose the grouping by business process.
* **Separate supply subdomain.** Rejected for now: one table with 27 rows (from the inputs report) and no fact table of its own; it can be split later if purchasing data arrives.

## Owner decisions needed
* [ ] Create the domain and subdomains in UC (opt-in)
* [ ] Confirm suppliers belong under `franchise_network`

## Sources
1. [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale) — Wikipedia
2. [Franchising](https://en.wikipedia.org/wiki/Franchising) — Wikipedia
3. [Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation) — Wikipedia
4. [Customer review](https://en.wikipedia.org/wiki/Customer_review) — Wikipedia
5. [Voice of the customer](https://en.wikipedia.org/wiki/Voice_of_the_customer) — Wikipedia
