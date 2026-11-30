# 01 Domain Overview — bakehouse_sales

## Summary
The `bakehouse_sales` domain covers retail sales of bakery products through a franchise network. A [bakery](https://en.wikipedia.org/wiki/Bakery) (also called a bakehouse) produces and sells flour-based baked goods. The business sells through franchised outlets under the [franchising](https://en.wikipedia.org/wiki/Franchising) model, records each sale as a [point of sale](https://en.wikipedia.org/wiki/Point_of_sale) transaction, sources ingredients from [suppliers](https://en.wikipedia.org/wiki/Vendor), and collects [customer reviews](https://en.wikipedia.org/wiki/Customer_review). The source tables are a sample dataset in the Databricks `samples` catalog ([Sample datasets](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets/)); a Databricks Genie tutorial uses the same bakehouse sales data ([Create the Bakehouse Sales Assistant](https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/)).

## Findings

### Core entities
* **Bakery / bakehouse.** "An establishment that produces and sells flour-based baked goods made in an oven such as bread, cookies, cakes, doughnuts, pizzas, bagels, pastries, and pies"; some retail bakeries are also cafés ([Bakery](https://en.wikipedia.org/wiki/Bakery)).
* **Retail.** "The sale of goods and services to consumers, in contrast to wholesaling"; retailers are the final link in the supply chain from producers to consumers ([Retail](https://en.wikipedia.org/wiki/Retail)).
* **Point of sale (POS) transaction.** The time and place at which a retail transaction is completed; the merchant calculates the amount owed, takes payment and may issue a receipt ([Point of sale](https://en.wikipedia.org/wiki/Point_of_sale)).
* **Franchise, franchisor, franchisee.** A company (franchisor) licenses its business model, know-how and brand to another company (franchisee), which pays fees and follows a franchise agreement; it lets the franchisor grow with less capital than corporate-owned outlets ([Franchising](https://en.wikipedia.org/wiki/Franchising)).
* **Franchise fee and royalty.** The franchisee pays a lump sum plus ongoing royalties ([Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee)); royalties are usually a percentage of gross or net revenue or a fixed price per unit sold ([Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment)).
* **Supplier (vendor).** An enterprise that contributes goods or services to a supply chain ([Vendor](https://en.wikipedia.org/wiki/Vendor)). Suppliers are evaluated and approved through supplier evaluation ([Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation)).
* **Payment.** The tender of money or its equivalent in exchange for goods, for example by cash, cheque, mobile payment or bank transfer ([Payment](https://en.wikipedia.org/wiki/Payment)); cards are identified by a payment card number (PAN) ([Payment card number](https://en.wikipedia.org/wiki/Payment_card_number)).
* **Customer review.** "An evaluation of a product or service made by someone who has purchased and used, or had experience with, a product or service" ([Customer review](https://en.wikipedia.org/wiki/Customer_review)). Reviews are a main input to [sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis) and voice of the customer programmes ([Voice of the customer](https://en.wikipedia.org/wiki/Voice_of_the_customer)).

### Stakeholders
* Franchisor management (network growth, royalties, brand) and franchisees (outlet sales) ([Franchising](https://en.wikipedia.org/wiki/Franchising)).
* Procurement (supplier approval and performance) ([Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation)).
* Marketing and customer experience (reviews, satisfaction, retention) ([Customer satisfaction](https://en.wikipedia.org/wiki/Customer_satisfaction), [Customer retention](https://en.wikipedia.org/wiki/Customer_retention)).

### Data model (from table metadata)
The source tables form a star around the sales fact (inference from column names; session 04 verifies the joins):
* Fact: `samples.bakehouse.sales_transactions` (one row per POS transaction: `transactionID`, `customerID`, `franchiseID`, `dateTime`, `product`, `quantity`, `unitPrice`, `totalPrice`, `paymentMethod`, `cardNumber`).
* Dimensions: `samples.bakehouse.sales_customers` (`customerID`, location, `gender`), `samples.bakehouse.sales_franchises` (`franchiseID`, `name`, location, `size`, `supplierID`), `samples.bakehouse.sales_suppliers` (`supplierID`, `name`, `ingredient`, location, `size`, `approved`).
* Feedback: `samples.bakehouse.media_customer_reviews` (`new_id`, `franchiseID`, `review`, `review_date`).

## Relevance to the source tables
| Finding | Table / column | How it is used (measure, dimension, filter, page) |
|---|---|---|
| POS transaction | `sales_transactions.transactionID` | count measure (transactions); fact grain |
| Revenue / sales | `sales_transactions.totalPrice` | sum measure (total sales) |
| Units sold, unit price | `sales_transactions.quantity`, `unitPrice` | sum and average measures |
| Bakery product | `sales_transactions.product` | dimension |
| Payment | `sales_transactions.paymentMethod` | dimension; `cardNumber` is sensitive (see 03) |
| Franchise | `sales_franchises.name`, `city`, `country`, `size` | dimensions; page |
| Supplier, approval | `sales_suppliers.name`, `ingredient`, `approved` | dimensions, filter; page |
| Customer | `sales_customers.customerID`, `city`, `state`, `country`, `continent` | count distinct measure; dimensions |
| Customer review | `media_customer_reviews.review`, `review_date` | review count measure; text for sentiment; page |

## Open questions
* Is `totalPrice` always `quantity * unitPrice`, and in which currency? (session 04 / owner)
* What are the allowed values of `sales_suppliers.approved` and `sales_franchises.size`? (session 04)
* Does each franchise have exactly one supplier (`sales_franchises.supplierID`)? (session 04)

## Sources
1. [Bakery](https://en.wikipedia.org/wiki/Bakery) — Wikipedia
2. [Retail](https://en.wikipedia.org/wiki/Retail) — Wikipedia
3. [Point of sale](https://en.wikipedia.org/wiki/Point_of_sale) — Wikipedia
4. [Franchising](https://en.wikipedia.org/wiki/Franchising) — Wikipedia
5. [Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee) — Wikipedia
6. [Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment) — Wikipedia
7. [Vendor](https://en.wikipedia.org/wiki/Vendor) — Wikipedia
8. [Supplier evaluation](https://en.wikipedia.org/wiki/Supplier_evaluation) — Wikipedia
9. [Payment](https://en.wikipedia.org/wiki/Payment) — Wikipedia
10. [Payment card number](https://en.wikipedia.org/wiki/Payment_card_number) — Wikipedia
11. [Customer review](https://en.wikipedia.org/wiki/Customer_review) — Wikipedia
12. [Sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis) — Wikipedia
13. [Voice of the customer](https://en.wikipedia.org/wiki/Voice_of_the_customer) — Wikipedia
14. [Customer satisfaction](https://en.wikipedia.org/wiki/Customer_satisfaction) — Wikipedia
15. [Customer retention](https://en.wikipedia.org/wiki/Customer_retention) — Wikipedia
16. [Sample datasets](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets/) — Databricks documentation
17. [Create the Bakehouse Sales Assistant](https://learn.microsoft.com/en-us/azure/databricks/getting-started/starter-journey/genie-ontology/genie-agents/) — Databricks documentation
