# Profile: samples.bakehouse.media_customer_reviews

* Rows: 204 | Size: 26724 bytes | Files: 1 | Figures: exact
* Grain: one row per customer review | Primary key: new_id (verified by pattern C: 0 duplicate groups; (franchiseID, review_date) is also unique) | Role: fact (event, text)
* Update cadence: static sample data, rebuilt with `CREATE OR REPLACE TABLE AS SELECT` (last write 2026-09-14; DESCRIBE HISTORY). Review dates 2024-05-20 to 2024-05-31.
* No clustering, partitions or UC constraints. No column comments.

## Columns
| column | type | null_rate | distinct | uniqueness_ratio | role (key, fk, measure, dimension, date, text) | comment |
|---|---|---|---|---|---|---|
| review | string | 0.0 | 192 | 0.941 | text (free text, sensitive) | no values reported |
| franchiseID | bigint | 0.0 | 48 | 0.235 | fk -> sales_franchises.franchiseID | |
| review_date | timestamp | 0.0 | 6 | 0.029 | date | batch load timestamps |
| new_id | int | 0.0 | 204 | 1.000 | key | |

## Value distributions
* review_date (all 6 values): three batches of 48 rows (2024-05-20 17:17, 2024-05-20 17:24, 2024-05-31 15:13) and three of 20 rows (2024-05-31 15:23, 18:42, 18:45).
* new_id: 1-204. franchiseID: 3000000-3000047, max 6 reviews per franchise.
* 192 distinct review texts for 204 rows (some duplicate text).

## Keys and joins
| column | references | orphan_rate | verified_cardinality |
|---|---|---|---|
| franchiseID | samples.bakehouse.sales_franchises.franchiseID | 0.0 | many_to_one (max 6 reviews per franchise) |

## Lineage
No upstream tables. Downstream: a customer reviews metric view from an earlier ontology build in the target catalog (system.access.table_lineage, 90 days).

## Usage
queries_30d: 3, users_30d: 1 (system.query.history). Join column: franchiseID.

## Data quality flags
* No rating or sentiment column: only review counts are measurable (sentiment is out of scope per requirements).
* review_date holds 6 load-batch timestamps, not real per-review times: time trends of reviews are not meaningful; review dates do not overlap transaction dates (2024-05-01..17).
* No customerID: reviews cannot be linked to customers or transactions, only to franchises.

## Materialization signals
fan_out: joining reviews and transactions through franchise (both many_to_one into franchises) multiplies rows; compute review counts and sales in separate views or pre-aggregate per franchise.
