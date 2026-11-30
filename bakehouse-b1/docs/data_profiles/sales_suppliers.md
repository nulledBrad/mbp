# Profile: samples.bakehouse.sales_suppliers

* Rows: 27 | Size: 4565 bytes | Files: 1 | Figures: exact
* Grain: one row per ingredient supplier | Primary key: supplierID (verified by pattern C: 0 duplicate groups) | Role: dimension
* Update cadence: static sample data, rebuilt with `CREATE OR REPLACE TABLE AS SELECT` (last write 2026-09-14; DESCRIBE HISTORY).
* No clustering, partitions or UC constraints. No column comments.

## Columns
| column | type | null_rate | distinct | uniqueness_ratio | role (key, fk, measure, dimension, date, text) | comment |
|---|---|---|---|---|---|---|
| supplierID | bigint | 0.0 | 27 | 1.000 | key | |
| name | string | 0.0 | 27 | 1.000 | dimension (supplier name) | |
| ingredient | string | 0.0 | 27 | 1.000 | dimension | one ingredient per supplier |
| continent | string | 0.0 | 6 | 0.222 | dimension | |
| city | string | 0.0 | 27 | 1.000 | dimension | |
| district | string | 0.0 | 27 | 1.000 | attribute | |
| size | string | 0.0 | 5 | 0.185 | dimension (ordinal) | |
| longitude | double | 0.0 | 27 | 1.000 | attribute (geo) | |
| latitude | double | 0.0 | 27 | 1.000 | attribute (geo) | |
| approved | string | 0.0 | 1 | 0.037 | dimension (flag) | |

## Value distributions
* continent (all 6): Asia 11 (40.74%), Europe 5 (18.52%), South America 4 (14.81%), Africa 3 (11.11%), North America 3 (11.11%), Central America 1 (3.7%).
* size (all 5): M 7, S 7, XL 5, L 5, XXL 3.
* approved: `Y` on all 27 rows.
* ingredient: 27 distinct values, one per supplier (e.g. ginger, oats, almonds, cacao).
* supplierID range 4000000-4000026.

## Keys and joins
| column | references | orphan_rate | verified_cardinality |
|---|---|---|---|
| supplierID | referenced by sales_franchises.supplierID | 0.4375 from the franchise side; 0 unused supplier keys (all 27 suppliers serve a franchise) | one_to_one (franchises -> suppliers, max 1 row per key on both sides) |

## Lineage
No upstream tables. Downstream: transaction and franchise network metric views from an earlier ontology build in the target catalog (system.access.table_lineage, 90 days).

## Usage
queries_30d: 3, users_30d: 1 (system.query.history). Join column: supplierID.

## Data quality flags
* approved is constant `Y`: an "approved suppliers" filter returns every supplier on this data.
* Not reachable for 21 of 48 franchises (supplierID gap 4000027-4000047 on the franchise side).

## Materialization signals
none (small dimension). Supplier attribution of sales is a 3-table join (transactions -> franchises -> suppliers): multi_join.
