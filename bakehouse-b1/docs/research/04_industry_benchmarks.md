# 04 Industry Benchmarks — bakehouse_sales

## Summary
Two searches aimed at benchmark values (bakery and café average check, units per transaction) returned no relevant source. The only published value found is the typical franchise royalty range of 5-10% of turnover ([Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee)). All other benchmarks are `not found`; no value is invented. Because the data is a sample dataset, benchmarks are context only and should not be used as targets in metric views.

## Findings

### Benchmark table
| kpi | value_or_range | tier | as_of | source |
|---|---|---|---|---|
| Franchise royalty rate | 5-10% of turnover | typical | not stated | [Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee) |
| Average transaction value (bakery / café) | not found | — | — | — |
| Units per transaction | not found | — | — | — |
| Same-store sales growth | not found | — | — | [Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales) defines the metric only |
| Customer retention / churn rate (bakery) | not found | — | — | [Churn rate](https://en.wikipedia.org/wiki/Churn_rate) defines the metric only |
| Net promoter score (bakery) | not found | — | — | [Net promoter score](https://en.wikipedia.org/wiki/Net_promoter_score) defines the metric only |
| Payment method mix | not found | — | — | — |

### Method caveats
* Same-store sales results depend on the calculation method; in 2013 the Institute of Chartered Accountants in England and Wales cautioned against the measure as "unreliable" because calculations may change from year to year ([Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales)). Any comparison should fix the method.
* Royalties may be a percentage of gross or net revenue or a fixed price per unit ([Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment)), so royalty benchmarks are only comparable when the base is the same.

## Relevance to the source tables
| Finding | Table / column | How it is used (measure, dimension, filter, page) |
|---|---|---|
| Royalty range 5-10% | `sales_transactions.totalPrice` by `franchiseID` | optional parameter for an estimated-royalty measure; page context |
| Same-store method caveat | `sales_transactions.dateTime`, `franchiseID` | document the comparison rule in the measure comment |

## Open questions
* Owner: provide internal targets (for example AOV or sales per franchise) if benchmark comparison is wanted.

## Sources
1. [Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee) — Wikipedia
2. [Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment) — Wikipedia
3. [Same-store sales](https://en.wikipedia.org/wiki/Same-store_sales) — Wikipedia
4. [Churn rate](https://en.wikipedia.org/wiki/Churn_rate) — Wikipedia
5. [Net promoter score](https://en.wikipedia.org/wiki/Net_promoter_score) — Wikipedia
