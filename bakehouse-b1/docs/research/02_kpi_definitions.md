# 02 KPI Definitions — bakehouse_sales

## Summary
The KPIs below cover sales volume and value, pricing, franchise performance, customers and reviews. Definitions come from cited sources. Where no source gives a formula, the formula is marked **derived** and is built only from cited component definitions (for example revenue and transaction); session 05 and the owner should confirm those. Profit-based KPIs (margin, customer lifetime value) are listed but cannot be computed: the source tables have no cost columns.

## Findings

### KPI table
| kpi | formula | numerator | denominator | grain | time_period | source | candidate_tables |
|---|---|---|---|---|---|---|---|
| Total sales (revenue) | `SUM(totalPrice)` | sum of sale amounts | — | transaction, rolled up to day / franchise / product | any | [Revenue](https://en.wikipedia.org/wiki/Revenue) | `samples.bakehouse.sales_transactions` |
| Transaction count | `COUNT(DISTINCT transactionID)` | completed POS transactions | — | transaction | any | [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale) | `samples.bakehouse.sales_transactions` |
| Average transaction value (average order value, AOV) | derived: `SUM(totalPrice) / COUNT(DISTINCT transactionID)` | total sales | transactions | franchise, day, product | any | derived from [Revenue](https://en.wikipedia.org/wiki/Revenue) and [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale); the AOV synonym is used in [Create the Bakehouse Sales Assistant](https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/) | `samples.bakehouse.sales_transactions` |
| Units sold | `SUM(quantity)` | units | — | transaction, product | any | [Unit price](https://en.wikipedia.org/wiki/Unit_price) ("total units sold") | `samples.bakehouse.sales_transactions` |
| Average unit price | `SUM(totalPrice) / SUM(quantity)` | total sales revenue | total units sold | product | any | [Unit price](https://en.wikipedia.org/wiki/Unit_price) | `samples.bakehouse.sales_transactions` |
| Units per transaction | derived: `SUM(quantity) / COUNT(DISTINCT transactionID)` | units | transactions | franchise, day | any | derived; no published formula found | `samples.bakehouse.sales_transactions` |
| Sales per franchise | `SUM(totalPrice)` grouped by `franchiseID` | total sales | — | franchise | any | [Franchising](https://en.wikipedia.org/wiki/Franchising), [Revenue](https://en.wikipedia.org/wiki/Revenue) | `sales_transactions`, `sales_franchises` |
| Same-store sales growth % | `(sales of outlets open in both periods, current − prior) / prior × 100` | current-period sales of existing outlets minus prior-period sales | prior-period sales of the same outlets | franchise set | period vs identical prior period, usually prior year | [Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales) | `sales_transactions`, `sales_franchises` |
| Estimated royalty | derived: `SUM(totalPrice) × royalty_rate` | franchise turnover | — | franchise | period | [Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee), [Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment) | `sales_transactions` (rate not in data) |
| Payment method mix % | derived: `COUNT(transactions with method m) / COUNT(transactions) × 100` | transactions paid with method m | all transactions | payment method | any | derived from [Payment](https://en.wikipedia.org/wiki/Payment) | `samples.bakehouse.sales_transactions` |
| Unique customers | `COUNT(DISTINCT customerID)` | customers with a transaction | — | franchise, period | any | derived; see [Customer retention](https://en.wikipedia.org/wiki/Customer_retention) | `sales_transactions`, `sales_customers` |
| Customer retention rate | customers active in period N who are also active in period N+1, divided by customers active in period N | retained customers | starting customers | customer cohort | period over period | [Customer retention](https://en.wikipedia.org/wiki/Customer_retention) (concept); ratio form derived from [Churn rate](https://en.wikipedia.org/wiki/Churn_rate) | `sales_transactions` |
| Churn rate | customers who leave the group during the period / customers at the start | customers lost | starting customers | customer cohort | period | [Churn rate](https://en.wikipedia.org/wiki/Churn_rate) | `sales_transactions` |
| Approved supplier share % | derived: approved suppliers / all suppliers × 100 | suppliers with approval flag set | all suppliers | supplier | snapshot | derived from [Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation) | `samples.bakehouse.sales_suppliers` |
| Review count | `COUNT(new_id)` | reviews | — | franchise, review date | any | [Customer review](https://en.wikipedia.org/wiki/Customer_review) | `samples.bakehouse.media_customer_reviews` |
| Review sentiment share % | derived: reviews classified positive / all classified reviews × 100 | positive reviews | classified reviews | franchise | period | derived from [Sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis) | `media_customer_reviews` (needs a text classification step) |
| Customer satisfaction | share of customers whose reported experience exceeds a satisfaction goal | satisfied customers | all customers rated | franchise | period | [Customer satisfaction](https://en.wikipedia.org/wiki/Customer_satisfaction) | not yet mapped (no rating column) |
| Net promoter score | based on one survey question about likelihood to recommend | — | — | — | — | [Net promoter score](https://en.wikipedia.org/wiki/Net_promoter_score) | not yet mapped (no survey data) |
| Customer lifetime value | predicted net profit from the whole customer relationship | — | — | customer | lifetime | [Customer lifetime value](https://en.wikipedia.org/wiki/Customer_lifetime_value) | not yet mapped (no cost data; a revenue-only proxy is possible) |

### Notes
* Same-store sales excludes new and closed outlets so the comparison is like-for-like, and is expressed as a percentage ([Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales)). It needs an outlet open date or a rule such as "outlet has sales in both periods"; the franchise table has no open date (from table metadata).
* Average price per unit is total sales revenue divided by total units sold ([Unit price](https://en.wikipedia.org/wiki/Unit_price)); this differs from a plain average of `unitPrice` rows when quantities vary.
* Revenue is also called sales or turnover ([Revenue](https://en.wikipedia.org/wiki/Revenue)), so "sales" and "revenue" should be synonyms of the same measure.

## Relevance to the source tables
| Finding | Table / column | How it is used (measure, dimension, filter, page) |
|---|---|---|
| Total sales, AOV, units, average unit price | `sales_transactions.totalPrice`, `quantity`, `transactionID` | measures |
| Time grain | `sales_transactions.dateTime` | time dimension (day, week, month) |
| Same-store sales | `sales_transactions.franchiseID`, `dateTime` | measure with period comparison |
| Payment mix | `sales_transactions.paymentMethod` | dimension and ratio measure |
| Customer KPIs | `sales_transactions.customerID` | count distinct, cohort measures |
| Supplier approval | `sales_suppliers.approved` | filter, ratio measure |
| Review KPIs | `media_customer_reviews.new_id`, `review_date`, `franchiseID` | measures, time dimension |

## Open questions
* Royalty rate per franchise is not in the data; confirm whether to model royalties at all.
* Confirm the same-store sales rule (calendar comparison and what counts as an existing outlet).
* Confirm whether review sentiment should be computed (for example with an AI function) or left out.

## Sources
1. [Revenue](https://en.wikipedia.org/wiki/Revenue) — Wikipedia
2. [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale) — Wikipedia
3. [Unit price](https://en.wikipedia.org/wiki/Unit_price) — Wikipedia
4. [Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales) — Wikipedia
5. [Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee) — Wikipedia
6. [Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment) — Wikipedia
7. [Customer retention](https://en.wikipedia.org/wiki/Customer_retention) — Wikipedia
8. [Churn rate](https://en.wikipedia.org/wiki/Churn_rate) — Wikipedia
9. [Customer lifetime value](https://en.wikipedia.org/wiki/Customer_lifetime_value) — Wikipedia
10. [Customer satisfaction](https://en.wikipedia.org/wiki/Customer_satisfaction) — Wikipedia
11. [Net promoter score](https://en.wikipedia.org/wiki/Net_promoter_score) — Wikipedia
12. [Sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis) — Wikipedia
13. [Customer review](https://en.wikipedia.org/wiki/Customer_review) — Wikipedia
14. [Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation) — Wikipedia
15. [Payment](https://en.wikipedia.org/wiki/Payment) — Wikipedia
16. [Franchising](https://en.wikipedia.org/wiki/Franchising) — Wikipedia
17. [Create the Bakehouse Sales Assistant](https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/) — Databricks documentation
