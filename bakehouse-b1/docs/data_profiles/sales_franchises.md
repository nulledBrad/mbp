# Profile: samples.bakehouse.sales_franchises

* Rows: 48 | Size: 5472 bytes | Files: 1 | Figures: exact
* Grain: one row per franchise location | Primary key: franchiseID (verified by pattern C: 0 duplicate groups) | Role: dimension
* Update cadence: static sample data, rebuilt with `CREATE OR REPLACE TABLE AS SELECT` (last write 2026-09-14; DESCRIBE HISTORY).
* No clustering, partitions or UC constraints. No column comments.

## Columns
| column | type | null_rate | distinct | uniqueness_ratio | role (key, fk, measure, dimension, date, text) | comment |
|---|---|---|---|---|---|---|
| franchiseID | bigint | 0.0 | 48 | 1.000 | key | |
| name | string | 0.0 | 46 | 0.958 | dimension (franchise name) | not unique: use franchiseID for counts |
| city | string | 0.0 | 47 | 0.979 | dimension | |
| district | string | 0.0 | 48 | 1.000 | dimension (low value) | |
| zipcode | string | 0.0 | 48 | 1.000 | attribute | |
| country | string | 0.0 | 9 | 0.188 | dimension | |
| size | string | 0.0 | 5 | 0.104 | dimension (ordinal) | |
| longitude | double | 0.0 | 48 | 1.000 | attribute (geo) | |
| latitude | double | 0.0 | 48 | 1.000 | attribute (geo) | |
| supplierID | bigint | 0.0 | 48 | 1.000 | fk -> sales_suppliers.supplierID | 21 of 48 values have no supplier row |

## Value distributions
* country (all 9): Japan 20 (41.67%), US 16 (33.33%), Australia 6 (12.5%), France 1, Germany 1, Netherlands 1, Italy 1, Canada 1, Sweden 1. `US` here, `USA` in sales_customers.
* size (all 5): S 10, M 10, XL 10, L 9, XXL 9. Ordinal order S < M < L < XL < XXL.
* supplierID range 4000000-4000047 (sales_suppliers only has 4000000-4000026).

## Keys and joins
| column | references | orphan_rate | verified_cardinality |
|---|---|---|---|
| franchiseID | referenced by sales_transactions.franchiseID | 0.0 (all 48 franchises have sales) | many_to_one (transactions -> franchises) |
| franchiseID | referenced by media_customer_reviews.franchiseID | 0.0 (all 48 franchises have reviews) | many_to_one (reviews -> franchises) |
| supplierID | samples.bakehouse.sales_suppliers.supplierID | 0.4375 (21 of 48 franchises) | one_to_one on matched keys (each supplier serves at most 1 franchise) |

## Lineage
No upstream tables. Downstream: transaction, review and franchise network metric views from an earlier ontology build in the target catalog (system.access.table_lineage, 90 days).

## Usage
queries_30d: 6, users_30d: 2 (system.query.history). Statement text was not sampled. Join keys stated in the requirements: franchiseID, supplierID; country and size are the requirement-driven filter columns.

## Data quality flags
* 43.75% of franchises reference a supplierID missing from sales_suppliers. These franchises carry 1480 transactions / revenue 33537 (50.5% of total revenue): supplier joins must be LEFT JOIN with an "Unknown supplier" bucket.
* name is not unique (46 distinct for 48 rows): group by franchiseID (and show name) when ranking franchises.
* size must be sorted by the ordinal order, not alphabetically.

## Materialization signals
* filter_columns: country, size (categorical).
* Small table: no performance materialization needed.
