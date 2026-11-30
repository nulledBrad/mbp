# Profile: samples.bakehouse.sales_transactions

* Rows: 3333 | Size: 68624 bytes | Files: 1 | Figures: exact
* Grain: one row per sales transaction (one product line per transaction) | Primary key: transactionID (verified by pattern C: 0 duplicate groups) | Role: fact
* Update cadence: static sample data, rebuilt by the sample provider with `CREATE OR REPLACE TABLE AS SELECT` + `SET TBLPROPERTIES` (last 20 commits from 2026-08-27 to 2026-09-14, last write 2026-09-14; DESCRIBE HISTORY). Data content covers 2024-05-01 00:03 to 2024-05-17 11:48.
* No clustering or partition columns. No table-level UC constraints. Table comment is the generic Bakehouse sample dataset description; no column comments.

## Columns
| column | type | null_rate | distinct | uniqueness_ratio | role (key, fk, measure, dimension, date, text) | comment |
|---|---|---|---|---|---|---|
| transactionID | bigint | 0.0 | 3333 | 1.000 | key | |
| customerID | bigint | 0.0 | 300 | 0.090 | fk -> sales_customers.customerID | |
| franchiseID | bigint | 0.0 | 48 | 0.014 | fk -> sales_franchises.franchiseID | |
| dateTime | timestamp | 0.0 | 3333 | 1.000 | date | transaction timestamp |
| product | string | 0.0 | 6 | 0.002 | dimension | |
| quantity | bigint | 0.0 | 25 | 0.008 | measure | |
| unitPrice | bigint | 0.0 | 1 | 0.000 | measure (constant) | |
| totalPrice | bigint | 0.0 | 25 | 0.008 | measure | equals quantity x unitPrice on every row |
| paymentMethod | string | 0.0 | 3 | 0.001 | dimension | |
| cardNumber | bigint | 0.0 | 3333 | 1.000 | sensitive (payment card) | never expose; no values reported |

## Value distributions
* product (all 6): Golden Gate Ginger 586 (17.58%), Tokyo Tidbits 583 (17.49%), Outback Oatmeal 561 (16.83%), Pearly Pies 550 (16.5%), Austin Almond Biscotti 530 (15.9%), Orchard Oasis 523 (15.69%).
* paymentMethod (all 3): mastercard 1144 (34.32%), amex 1106 (33.18%), visa 1083 (32.49%). Lowercase in data.
* quantity: min 1, max 60, avg 6.65; 1-10 cover ~91% of rows (1 = 13.38%), long tail up to 60 (top 20 of 25 values inspected).
* unitPrice: constant 3 on all rows.
* totalPrice: min 3, max 180, avg 19.94. SUM(totalPrice) = 66471, SUM(quantity) = 22157.
* dateTime: 2024-05-01 to 2024-05-17; 181-229 rows per day for 2024-05-01..16, 106 on 2024-05-17 (partial day, data ends 11:48).
* customerID range 2000000-2000299; franchiseID range 3000000-3000047.

## Keys and joins
| column | references | orphan_rate | verified_cardinality |
|---|---|---|---|
| customerID | samples.bakehouse.sales_customers.customerID | 0.0 | many_to_one (max 22 transactions per customer) |
| franchiseID | samples.bakehouse.sales_franchises.franchiseID | 0.0 | many_to_one (max 90 transactions per franchise) |

## Lineage
No upstream tables recorded (sample data). Downstream (system.access.table_lineage, last 90 days): metric views from an earlier ontology build in the target catalog (sales transactions and sales customers views), read by jobs, pipelines and notebooks.

## Usage
queries_30d: 6, users_30d: 1 (system.query.history, statement text matching `bakehouse.sales_transactions`). Statement text was not sampled. Join keys stated in the requirements: franchiseID, customerID.

## Data quality flags
* totalPrice = quantity x unitPrice on 100% of rows (0 mismatches): use SUM(totalPrice) for revenue, never recompute.
* unitPrice is constant (3): average unit price must be weighted (revenue / units), not AVG(unitPrice).
* Last day (2024-05-17) is partial: daily trends end with a low value.
* cardNumber is unique per row and sensitive: exclude from dimensions.

## Materialization signals
* multi_join: franchise-country revenue and supplier views need transactions + franchises (+ suppliers).
* hot_table: core fact for all revenue / units / transaction KPIs.
* Not large_table (3333 rows): materialization not needed for performance.
