# Context: bakehouse_business_requirements.md

* Source: /Volumes/genie_sdk_bakehouse/inputs/requirements/bakehouse_business_requirements.md
* Type: md (Version 0.1, 2026-11-27, owner: Bakehouse franchise operations) | Subdomain: unassigned (`docs/research/05_domain_subdomain_proposal.md` not present when this session ran)

All locations below refer to section headings of the source file above.

## Business rules
| rule | source location |
|---|---|
| Revenue is `totalPrice`; it already equals quantity x unitPrice and must never be recomputed | KPI definitions (Revenue notes) |
| Average unit price is weighted (Revenue / Units sold), not `AVG(unitPrice)` | KPI definitions (Average unit price notes) |
| Franchise location (city, country) comes from `sales_franchises`, not the customer address; "sales in Japan" means franchises in Japan | Business rules |
| Customer geography (`sales_customers.city`, `state`, `country`, `continent`) is used only when the question says "customers from" | Business rules |
| Supplier joins are optional: some franchises reference a `supplierID` not in `sales_suppliers`; LEFT JOIN, label as "Unknown supplier", never drop their sales | Business rules |
| Only suppliers with `approved = 'Y'` count as approved suppliers | Business rules |
| Franchise size order is S, M, L, XL, XXL (sort by this order, not alphabetically) | Business rules |
| `dateTime` is the transaction timestamp; default grain is day; weeks start on Monday | Business rules |
| No period given: use all available data and state the date range covered | Business rules |
| Payment method values `amex`, `mastercard`, `visa` are displayed capitalised (Amex, Mastercard, Visa) | Business rules |
| Never expose `cardNumber`, `email_address`, `phone_number`, `address` or full customer names; aggregate customers, do not list individuals | Privacy and exclusions |
| Refuse questions needing data the tables do not hold (costs, margins, staffing, inventory, ratings): say the data is not available | Privacy and exclusions |
| Reviews are text only; no rating column exists | KPI definitions (Review count notes) |
| Out of scope: forecasting, what-if scenarios, sentiment scoring of review text, writing back to any table | Out of scope for this run |

## KPI formulas (candidate measures)
| kpi | original expression | sql sketch | grain | source location |
|---|---|---|---|---|
| Revenue | SUM(sales_transactions.totalPrice) | `SUM(totalPrice)` | transaction | KPI definitions |
| Units sold | SUM(sales_transactions.quantity) | `SUM(quantity)` | transaction | KPI definitions |
| Transactions | COUNT(DISTINCT sales_transactions.transactionID) | `COUNT(DISTINCT transactionID)` | transaction | KPI definitions |
| Average order value (AOV) | Revenue / Transactions | `SUM(totalPrice) / COUNT(DISTINCT transactionID)` | transaction | KPI definitions |
| Average unit price | Revenue / Units sold | `SUM(totalPrice) / SUM(quantity)` | transaction | KPI definitions |
| Active customers | COUNT(DISTINCT customerID) with at least one transaction in the period | `COUNT(DISTINCT customerID)` over `sales_transactions` in the filtered period | transaction | KPI definitions |
| Revenue per franchise | Revenue / COUNT(DISTINCT franchiseID) with sales in the period | `SUM(totalPrice) / COUNT(DISTINCT franchiseID)` over `sales_transactions` | transaction | KPI definitions |
| Product revenue share | Product revenue / total revenue in the same filter context | needs review: product `SUM(totalPrice)` divided by total `SUM(totalPrice)` ignoring the product grouping only (window or metric view total) | transaction, by product | KPI definitions |
| Review count | COUNT(*) of media_customer_reviews per franchise | `COUNT(*)` over `media_customer_reviews` grouped by `franchiseID` | review | KPI definitions |

## Join criteria (candidate joins)
| left | right | keys | stated cardinality | source location |
|---|---|---|---|---|
| sales_transactions | sales_franchises | `sales_transactions.franchiseID = sales_franchises.franchiseID` | not stated (implied many-to-one) | Business rules |
| sales_transactions | sales_customers | `sales_transactions.customerID = sales_customers.customerID` | not stated (implied many-to-one) | Business rules |
| sales_franchises | sales_suppliers | `sales_franchises.supplierID = sales_suppliers.supplierID` (LEFT JOIN; unmatched = "Unknown supplier") | not stated (implied many-to-one, optional) | Business rules |
| media_customer_reviews | sales_franchises | `media_customer_reviews.franchiseID = sales_franchises.franchiseID` | not stated (implied many-to-one) | Business rules |

Stated or implied cardinalities are claims for deep EDA to verify (`verified_cardinality`).

## Filters and parameters (candidate filters)
| name | logic | source location |
|---|---|---|
| Approved supplier | `sales_suppliers.approved = 'Y'` | Business rules |
| Franchise country / city | filter on `sales_franchises.country` / `city` for "sales in <place>" | Business rules |
| Customer geography | filter on `sales_customers.city` / `state` / `country` / `continent` only for "customers from <place>" | Business rules |
| Period | filter on `sales_transactions.dateTime`; default all data with the covered dates stated | Business rules |
| Payment method | `paymentMethod` in (amex, mastercard, visa), shown capitalised | Business rules |
| Franchise size | size in (S, M, L, XL, XXL), ordered by that sequence | Business rules |

## Dimension hierarchies
| hierarchy | levels (top -> bottom) | source location |
|---|---|---|
| Time | day (default) -> week (starts Monday); dateTime timestamp underneath | Business rules |
| Franchise geography | country -> city -> franchise | Business rules |
| Customer geography | continent -> country -> state -> city | Business rules |
| Franchise size (ordinal) | S < M < L < XL < XXL | Business rules |

## Reference questions (expected answers on the sample data)

Owner-supplied expected answers, useful for benchmark authoring and tuning. Claims to verify, not facts.

| # | Question | Expected answer | source location |
|---|---|---|---|
| Q1 | What was total revenue? | 66,471 (all data, 2024-05-01 to 2024-05-17) | Questions the agent must answer |
| Q2 | How many transactions were there? | 3,333 | Questions the agent must answer |
| Q3 | Which product had the highest revenue? | Golden Gate Ginger, 11,595 | Questions the agent must answer |
| Q4 | Revenue by franchise country, top 3 | Japan 21,591; US 20,736; Australia 8,211 | Questions the agent must answer |
| Q5 | How many units were sold? | 22,157 | Questions the agent must answer |
| Q6 | Transactions by payment method | Mastercard 1,144; Amex 1,106; Visa 1,083 | Questions the agent must answer |
| Q7 | How many franchises are there by size? | S 10, M 10, L 9, XL 10, XXL 9 | Questions the agent must answer |
| Q8 | What is the average order value? | about 19.94 (66,471 / 3,333) | Questions the agent must answer |
| Q9 | How many customers bought something? | 300 | Questions the agent must answer |
| Q10 | Which franchises have the most reviews? | ranked list from media_customer_reviews (204 reviews across 48 franchises) | Questions the agent must answer |

Primary users (Purpose / Primary users): franchise operations managers (daily and weekly sales by franchise, product mix), regional leads (country and city comparisons, franchise size comparisons), supply chain analyst (which suppliers serve which franchises).

## Open questions

* Exact column names for payment method (`paymentMethod`), product and franchise size are not given in the file; deep EDA (session 04) should confirm them.
* Product revenue share: confirm whether "same filter context" keeps all non-product filters (assumed yes).
* Q10 says 204 reviews across 48 franchises; deep EDA should check whether every franchise actually has reviews.
* Country value for the US ("US" vs other spellings) should be matched exactly, not by pattern.
