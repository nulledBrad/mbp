# Data Model Summary — bakehouse_sales

All figures exact (every table is under 10M rows; largest is 3333 rows). Read-only SQL only. Profiled 2026-11-30 by build session 04.

## Tables
| table | rows | grain | primary_key | role | profile |
|---|---|---|---|---|---|
| samples.bakehouse.sales_transactions | 3333 | one row per sales transaction | transactionID | fact | [sales_transactions](sales_transactions.md) |
| samples.bakehouse.sales_customers | 300 | one row per customer | customerID | dimension | [sales_customers](sales_customers.md) |
| samples.bakehouse.sales_franchises | 48 | one row per franchise location | franchiseID | dimension | [sales_franchises](sales_franchises.md) |
| samples.bakehouse.sales_suppliers | 27 | one row per ingredient supplier | supplierID | dimension | [sales_suppliers](sales_suppliers.md) |
| samples.bakehouse.media_customer_reviews | 204 | one row per customer review | new_id | fact (text events) | [media_customer_reviews](media_customer_reviews.md) |

Star schema: `sales_transactions` is the fact with two many_to_one joins (customers, franchises); `sales_franchises` snowflakes to `sales_suppliers`. `media_customer_reviews` is a second fact that shares only the franchise dimension.

## Entity-relationship diagram
```mermaid
erDiagram
  SALES_CUSTOMERS ||--o{ SALES_TRANSACTIONS : "customerID = customerID"
  SALES_FRANCHISES ||--o{ SALES_TRANSACTIONS : "franchiseID = franchiseID"
  SALES_FRANCHISES ||--o{ MEDIA_CUSTOMER_REVIEWS : "franchiseID = franchiseID"
  SALES_SUPPLIERS |o--o| SALES_FRANCHISES : "supplierID = supplierID (21 of 48 franchises unmatched)"
```

## Joins
| left | right | keys | verified_cardinality | orphan_rate | query_used |
|---|---|---|---|---|---|
| samples.bakehouse.sales_transactions | samples.bakehouse.sales_customers | customerID = customerID | many_to_one | 0.0 | WITH l AS (SELECT customerID AS k, count(*) AS n FROM samples.bakehouse.sales_transactions GROUP BY customerID), r AS (SELECT customerID AS k, count(*) AS n FROM samples.bakehouse.sales_customers GROUP BY customerID) SELECT max(l.n) AS max_left_rows_per_key, max(r.n) AS max_right_rows_per_key, count(*) AS matched_keys FROM l JOIN r ON l.k = r.k -- result 22, 1, 300 |
| samples.bakehouse.sales_transactions | samples.bakehouse.sales_franchises | franchiseID = franchiseID | many_to_one | 0.0 | WITH l AS (SELECT franchiseID AS k, count(*) AS n FROM samples.bakehouse.sales_transactions GROUP BY franchiseID), r AS (SELECT franchiseID AS k, count(*) AS n FROM samples.bakehouse.sales_franchises GROUP BY franchiseID) SELECT max(l.n) AS max_left_rows_per_key, max(r.n) AS max_right_rows_per_key, count(*) AS matched_keys FROM l JOIN r ON l.k = r.k -- result 90, 1, 48 |
| samples.bakehouse.sales_franchises | samples.bakehouse.sales_suppliers | supplierID = supplierID | one_to_one | 0.4375 | WITH l AS (SELECT supplierID AS k, count(*) AS n FROM samples.bakehouse.sales_franchises GROUP BY supplierID), r AS (SELECT supplierID AS k, count(*) AS n FROM samples.bakehouse.sales_suppliers GROUP BY supplierID) SELECT max(l.n) AS max_left_rows_per_key, max(r.n) AS max_right_rows_per_key, count(*) AS matched_keys FROM l JOIN r ON l.k = r.k -- result 1, 1, 27 |
| samples.bakehouse.media_customer_reviews | samples.bakehouse.sales_franchises | franchiseID = franchiseID | many_to_one | 0.0 | WITH l AS (SELECT franchiseID AS k, count(*) AS n FROM samples.bakehouse.media_customer_reviews GROUP BY franchiseID), r AS (SELECT franchiseID AS k, count(*) AS n FROM samples.bakehouse.sales_franchises GROUP BY franchiseID) SELECT max(l.n) AS max_left_rows_per_key, max(r.n) AS max_right_rows_per_key, count(*) AS matched_keys FROM l JOIN r ON l.k = r.k -- result 6, 1, 48 |

Orphan rates are from pattern D (left rows whose key is missing on the right). Keys match the join keys stated in the supplemental requirements (`/Volumes/.../requirements/bakehouse_business_requirements.md`); no UC PK/FK constraints are declared on any table.

Notes for synthesis:
* franchises -> suppliers is one_to_one on matched keys but optional: 21 of 48 franchises (1480 transactions, revenue 33537 of 66471) have no supplier row. Use a LEFT join (metric view joins are LEFT by default) and an "Unknown supplier" label; never inner-join.
* All right-side keys are unique (max_right_rows_per_key = 1), so `rely.at_most_one_match` is safe on all four joins.
* No direct transactions <-> reviews join: both are facts on franchiseID. Joining them multiplies rows (fan-out); keep reviews in their own view.

## Materialization candidates
| table_or_join | signals | suggested dimensions | note |
|---|---|---|---|
| sales_transactions + sales_franchises + sales_suppliers | multi_join, hot_table | franchise country, franchise size, product, paymentMethod, supplier name | Core revenue view; tables are tiny (3333 rows), so materialization is optional, not needed for performance |
| media_customer_reviews x sales_transactions (via franchiseID) | fan_out | franchise country, franchise size | Do not join; pre-aggregate per franchise if a combined view is required |

No `large_table` signals (all tables < 10M rows).

## Data quality flags
| table | column | issue | impact on metric views |
|---|---|---|---|
| sales_franchises | supplierID | 43.75% of franchises (21/48) reference a missing supplier | LEFT join suppliers; "Unknown supplier" bucket; never drop sales |
| sales_transactions | totalPrice | equals quantity x unitPrice on all rows | Revenue = SUM(totalPrice); do not recompute |
| sales_transactions | unitPrice | constant 3 | Average unit price = revenue / units (weighted) |
| sales_transactions | dateTime | last day 2024-05-17 partial (ends 11:48, 106 rows) | Note partial final day in daily trends |
| sales_customers / sales_franchises | country | `USA` (customers) vs `US` (franchises) | Use exact values per table; list values in comments; never ILIKE matching |
| sales_customers | state | 2-letter codes for USA customers, full US state names for Australia/Japan customers | Avoid as a dimension or document as unreliable |
| sales_franchises | name | 46 distinct for 48 franchises | Count / rank by franchiseID, display name |
| sales_franchises / sales_suppliers | size | ordinal S < M < L < XL < XXL | Sort by ordinal order (e.g. a size_rank dimension) |
| sales_suppliers | approved | constant `Y` | Approved-supplier filter is a no-op on this data |
| media_customer_reviews | review_date | 6 batch timestamps; no rating column | Review counts only; no rating or meaningful review trend |
| sales_transactions / sales_customers / media_customer_reviews | cardNumber, names, email, phone, address, postal_zip_code, review | sensitive | Exclude from dimensions |

## Not available
* Lineage (system.access.table_lineage) and usage (system.query.history) both ran. Usage statement text was not sampled, so filter-column hints come from the requirements document.
* KPI definitions in docs/research/02_kpi_definitions.md and docs/context/ were not yet written when this session ran (sessions 02 and 03 run in parallel); KPI and join hints were taken from the supplemental requirements file instead.
