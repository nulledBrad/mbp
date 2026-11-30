# Profile: samples.bakehouse.sales_customers

* Rows: 300 | Size: 20054 bytes | Files: 1 | Figures: exact
* Grain: one row per customer | Primary key: customerID (verified by pattern C: 0 duplicate groups) | Role: dimension
* Update cadence: static sample data, rebuilt with `CREATE OR REPLACE TABLE AS SELECT` (last write 2026-09-14; DESCRIBE HISTORY).
* No clustering, partitions or UC constraints. No column comments.

## Columns
| column | type | null_rate | distinct | uniqueness_ratio | role (key, fk, measure, dimension, date, text) | comment |
|---|---|---|---|---|---|---|
| customerID | bigint | 0.0 | 300 | 1.000 | key | |
| first_name | string | 0.0 | 180 | 0.600 | sensitive (name) | no values reported |
| last_name | string | 0.0 | 216 | 0.720 | sensitive (name) | no values reported |
| email_address | string | 0.0 | 300 | 1.000 | sensitive | no values reported |
| phone_number | string | 0.0 | 300 | 1.000 | sensitive | no values reported |
| address | string | 0.0 | 300 | 1.000 | sensitive | no values reported |
| city | string | 0.0 | 297 | 0.990 | dimension (customer geography) | |
| state | string | 0.0 | 98 | 0.327 | dimension (customer geography) | mixed full names and 2-letter codes |
| country | string | 0.0 | 3 | 0.010 | dimension (customer geography) | |
| continent | string | 0.0 | 3 | 0.010 | dimension (customer geography) | |
| postal_zip_code | bigint | 0.0 | 300 | 1.000 | sensitive (address part) | no values reported |
| gender | string | 0.0 | 2 | 0.007 | dimension | |

## Value distributions
* country (all 3): Australia 108 (36.0%), USA 99 (33.0%), Japan 93 (31.0%).
* continent (all 3): Oceania 108, North America 99, Asia 93 (aligned 1:1 with country).
* gender (all 2): female 151 (50.33%), male 149 (49.67%).
* state: 98 distinct. All 99 USA customers hold a 2-letter code (49 distinct codes); all 201 Australia and Japan customers hold a full US state name (49 distinct; synthetic data). Top value Washington 10 (3.33%).
* customerID range 2000000-2000299.

## Keys and joins
| column | references | orphan_rate | verified_cardinality |
|---|---|---|---|
| customerID | referenced by sales_transactions.customerID | 0.0 (all 300 customers have transactions) | many_to_one (transactions -> customers) |

## Lineage
No upstream tables. Downstream: customer and transaction metric views from an earlier ontology build in the target catalog (system.access.table_lineage, 90 days).

## Usage
queries_30d: 0 matching `bakehouse.sales_customers` in system.query.history (30 days). Reads came through jobs and notebooks seen in lineage.

## Data quality flags
* Customer country uses `USA`; sales_franchises.country uses `US`: do not compare customer and franchise countries by string.
* state format depends on country (codes for USA, full US state names for Australia and Japan), so it is not consistent with country: low-value dimension; do not expose as a reliable geography.
* Five sensitive columns (names, email, phone, address, postal code): exclude from metric view dimensions.

## Materialization signals
none (small dimension).
