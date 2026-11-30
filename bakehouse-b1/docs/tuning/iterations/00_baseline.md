# Tuning iteration 0: baseline

| Metric | Value |
|---|---|
| Eval run | 01f1ecee8623177f8c4080d6cd1eabf7 |
| Started | 2026-11-30T18:47:42Z |
| Tuning accuracy | 79.6% (109/137) |
| Holdout accuracy | 83.8% (31/37) |
| Next plan | docs/tuning/tuning_plan_01.md |
| Asymptote reached | no |
| Stop rule | 0 tuning plan(s) applied; the stop rule needs at least 3 |
| Last deltas (pp) | [] |
| Holdout gap (pp) | 0.0 |

## Changes

_None._

## Tuning failures

Holdout failures are not listed.

| ID | Question | SQL succeeded | Unit mismatch | Needs review | Error |
|---|---|---|---|---|---|
| x-027 | At the 5 most-reviewed franchises, how is revenue split by payment method? | yes | no | no |  |
| x-041 | On each review date, how many reviews were recorded and what share of all franchises did they cover? | yes | no | no |  |
| b-f07 | What share of our franchises have a supplier on file? | yes | no | no |  |
| x-022 | For each supplier continent, what share of total revenue does it account for and how many suppliers are based there? | yes | no | no |  |
| b-s06 | What percentage of suppliers on each continent are approved? | yes | no | no |  |
| b-s13 | What share of XXL suppliers are approved? | yes | no | no |  |
| x-028 | Compare product revenue at franchises with a known supplier against franchises whose supplier is missing from the sup... | yes | no | no |  |
| b-s04 | How many suppliers are in each size class, from smallest to largest? | yes | no | no |  |
| a-039 | What percentage of franchises have a known supplier? | yes | no | no |  |
| a-052 | What is the supplier coverage rate for our XL and XXL franchises? | yes | no | no |  |
| x-048 | What share of all registered customers made a purchase at a franchise in each country? | yes | no | no |  |
| x-039 | How much revenue did the 3 most-reviewed franchises take before noon versus from noon onward? | yes | no | no |  |
| x-024 | What was monthly revenue per franchise across the whole network? | yes | no | no |  |
| x-010 | For each supplier continent, how many suppliers are there and how many franchises do they serve? | yes | no | no |  |
| x-040 | Week by week, what was the revenue per franchise in the network, and how many franchises were selling? | yes | no | no |  |
| x-036 | For XL franchises, how many are there, what did they sell and how many reviews do they have? | yes | no | no |  |
| x-042 | Approved versus not approved: how many suppliers fall in each group and how much revenue did their franchises generate? | yes | no | no |  |
| x-033 | What share of franchises has a known supplier, and what share of revenue comes from those franchises? | yes | no | no |  |
| a-036 | Rank continents by number of customers and show the female and male counts in each. | yes | no | no |  |
| a-025 | What percentage of our customers are male? | yes | no | no |  |
| a-048 | Which franchises are supplied by Cacao Wonders? Give their IDs and names. | yes | no | no |  |
| x-012 | How much revenue came from franchises supplied by small, medium, large and bigger suppliers? | yes | no | no |  |
| a-040 | What is the supplier coverage rate in each country? | yes | no | no |  |
| x-050 | For suppliers by size class, how many suppliers are approved and how many franchises do they serve? | yes | no | no |  |
| x-007 | What share of registered customers in each home country actually made a purchase? | yes | no | no |  |
| x-006 | By franchise country, compare the share of franchises with a known supplier to the revenue those countries generated. | yes | no | no |  |
| x-015 | What share of suppliers is approved, and what share of revenue flows through franchises with an approved supplier? | yes | no | no |  |
| a-030 | How many customers are from Canada? | no | no | no |  |

## Breakdown (tuning split)

| Metric view | n | correct | accuracy | delta |
|---|---|---|---|---|
| mv_bakehouse_sales_customer_reviews | 25 | 21 | 84.0% | — |
| mv_bakehouse_sales_customers | 17 | 12 | 70.6% | — |
| mv_bakehouse_sales_franchises | 52 | 38 | 73.1% | — |
| mv_bakehouse_sales_suppliers | 20 | 11 | 55.0% | — |
| mv_bakehouse_sales_transactions | 70 | 56 | 80.0% | — |

| Type | n | correct | accuracy | delta |
|---|---|---|---|---|
| breakdown | 28 | 26 | 92.9% | — |
| cross_view | 22 | 15 | 68.2% | — |
| edge | 11 | 10 | 90.9% | — |
| filter | 20 | 15 | 75.0% | — |
| ratio | 17 | 7 | 41.2% | — |
| simple | 10 | 10 | 100.0% | — |
| synonym | 19 | 19 | 100.0% | — |
| time | 10 | 7 | 70.0% | — |

A cross-view question counts once per view it uses, so view rows overlap.

## Question movement (tuning split)

Baseline: no earlier run to compare with.

## Benchmark defects

Suspected, listed in tuning_plan_01.md for the owner: a-036, a-040, a-048, b-s04, x-012, x-039, x-042. Not edited (the benchmark is frozen after the baseline).

## Evaluation method

eval run 01f1ecee8623177f8c4080d6cd1eabf7 (Genie benchmark evaluation run, all 174 benchmarks, both splits), started 2026-11-30T18:47:42Z on space 01f1ece984451c3a9de65f9444e9338c. Build run started 2026-11-30T16:58:49Z. Grading is Genie's assessment (GOOD = match). unit_mismatch was not detected for any result: the eval results returned no result rows to the SDK.

## Scoring definition (quoted from the benchmark.py docstring)

Scoring definition
------------------

Each fallback question (``run_benchmark``) is asked once, in its own Genie
conversation (``ws.genie.start_conversation_and_wait``), at most
``max_workers`` at a time; HTTP 429 and 5xx responses are retried with
exponential backoff (``_with_backoff``). Per result:

* **sql_generated**: the answer has a query attachment with non-empty SQL.
* **sql_succeeded**: SQL was generated and its query result
  (``ws.genie.get_message_attachment_query_result``) has statement state
  ``SUCCEEDED``.
* **matches_expected**: ``None`` when the question has no expectation, or has
  only ``expected_sql`` and no ``warehouse_id`` was given (not evaluated).
  Otherwise ``False`` unless the SQL succeeded and:

  * ``expected_answer`` is a scalar: some cell of the first result row equals
    it;
  * ``expected_answer`` is a list: the result rows equal the expected rows as a
    multiset (row order ignored; a scalar list item is a one-column row);
  * ``expected_sql`` (evaluated on ``warehouse_id``): the result rows equal the
    expected query's rows as a multiset.

  When both are given, ``expected_answer`` is used. Values are compared after
  normalization: numbers with relative tolerance 1e-4 (absolute 1e-6), other
  values as trimmed, case-insensitive strings, ``NULL`` as ``None``.
* **unit_mismatch**: the result is not a match, but would be if the expected
  ratio were multiplied by 100 or divided by 100 (a 0-1 ratio returned as a
  percentage, or the reverse). Ratio expectations are: a scalar of a
  ``type:ratio`` question or any non-integral scalar; for row expectations, the
  non-integral numeric cells. A unit mismatch still counts as a miss.
* **needs_review** (evaluation runs only): Genie could not grade the answer;
  it counts as not matched and is listed in ``EvalRun.needs_review``.

Summary counts: ``total``, ``sql_generated``, ``sql_succeeded``,
``with_expectations`` (results whose ``matches_expected`` is not ``None``),
``matches_expected``, ``errors``, ``unit_mismatch``, ``needs_review``.

**accuracy** = ``matches_expected / with_expectations`` when
``with_expectations > 0`` (``accuracy_basis = "expected"``), else
``sql_succeeded / total`` (``accuracy_basis = "succeeded"``); 0.0 for an empty
run. The tuning gate is ``accuracy >= 0.70`` (``ACCURACY_GATE``). Per split,
``Summary.tuning`` and ``Summary.holdout`` are ``{n, correct, accuracy}`` over
the results with expectations in that split (``accuracy`` 0.0 when ``n`` is 0).

L200-H also scores *correct interpretation*; that needs a person or a judge,
so ``write_results_md`` leaves an empty ``Interpretation`` column for review.
