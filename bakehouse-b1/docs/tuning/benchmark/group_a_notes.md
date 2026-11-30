# Benchmark group A notes (session 10a, wave 6)

Date checked: 2026-11-30. Build run 452109773130648.

## Views in group A

Group A is the first half of `ontology-metric-views/metric_views/manifest.json` by name. The manifest lists 5 views, so this session rounded up and took the first 3:

* `mv_bakehouse_sales_customer_reviews` (a-001 to a-018)
* `mv_bakehouse_sales_customers` (a-019 to a-036)
* `mv_bakehouse_sales_franchises` (a-037 to a-054)

Assumption: group B (session 10b) covers `mv_bakehouse_sales_suppliers` and `mv_bakehouse_sales_transactions`. If 10b also covers `mv_bakehouse_sales_franchises`, the overlap does no harm. Rounding down could have left a view with no coverage.

## Method

* There are 54 single-view questions, 18 per view. Each has `expected_sql` written as tokenized `MEASURE()` over one metric view, plus `type:`, `view:`, `measure:` and `dimension:` tags.
* The questions use different wording from the agent's 10 `sample_questions`.
* The tokens were rendered to the dev target from `docs/registration/resolved_target.json`. Each statement ran read-only through the Statement Execution API on the dev warehouse from `sdk_config.json`. The statements were loaded back from the committed file with `benchmark.load_questions` and run from that file.
* Cross-check against the source tables in `samples.bakehouse`, done separately from the metric views. All six values match the expected_sql results:
  * 204 reviews
  * 81 Japan reviews
  * 300 customers
  * 149 male customers
  * 48 franchises
  * 27 franchises with a known supplier
* `expect:zero` marks 5 questions whose correct answer is 0 (a-013, a-014, a-030, a-031, a-051). Several franchises are tied at 6 reviews each, so a-010 ranks every outlet instead of asking for a top N.

## Statement results

54 of 54 statements reached SUCCEEDED.

| id | state | statement_id |
|---|---|---|
| a-001 | SUCCEEDED | 01f1eceb-ff7d-172b-98ff-41f2840fcae6 |
| a-002 | SUCCEEDED | 01f1eceb-ffe6-1106-910e-dd95d0bb35b3 |
| a-003 | SUCCEEDED | 01f1ecec-0051-1281-a3e1-6f94a6646828 |
| a-004 | SUCCEEDED | 01f1ecec-00ae-1682-88f3-fb9fb944a437 |
| a-005 | SUCCEEDED | 01f1ecec-0119-1292-9d4d-a023c7a2c05e |
| a-006 | SUCCEEDED | 01f1ecec-017c-13c2-82e8-45eae5dccbbf |
| a-007 | SUCCEEDED | 01f1ecec-01d9-19b8-bc9c-5552a43cd743 |
| a-008 | SUCCEEDED | 01f1ecec-023c-11fd-92c7-4f3f207839e5 |
| a-009 | SUCCEEDED | 01f1ecec-0293-1f35-b11a-708560212c00 |
| a-010 | SUCCEEDED | 01f1ecec-02ed-1cfd-84a2-5e4539f2d8d3 |
| a-011 | SUCCEEDED | 01f1ecec-0345-1ada-94b9-6ba53921c718 |
| a-012 | SUCCEEDED | 01f1ecec-039b-18ce-b9cc-b6712dbd70a2 |
| a-013 | SUCCEEDED | 01f1ecec-03f9-13c9-a725-e4c0e749c8bc |
| a-014 | SUCCEEDED | 01f1ecec-046d-16e4-9a68-0fa86ec316e0 |
| a-015 | SUCCEEDED | 01f1ecec-04c4-1f0a-bde1-002186e1646b |
| a-016 | SUCCEEDED | 01f1ecec-051f-1945-8320-3ad76168a108 |
| a-017 | SUCCEEDED | 01f1ecec-057d-1588-a900-cfcece45bfd1 |
| a-018 | SUCCEEDED | 01f1ecec-05e5-1ee1-afb9-9149977cf80e |
| a-019 | SUCCEEDED | 01f1ecec-063c-1c76-a6f7-20d8d09f4df3 |
| a-020 | SUCCEEDED | 01f1ecec-068b-1d14-b92c-ccc4d5600ef3 |
| a-021 | SUCCEEDED | 01f1ecec-06d9-132c-a92d-c7d0209bfba5 |
| a-022 | SUCCEEDED | 01f1ecec-072b-1484-a90f-69c7ff3809e7 |
| a-023 | SUCCEEDED | 01f1ecec-078a-13a6-8598-f4e5d02b7d24 |
| a-024 | SUCCEEDED | 01f1ecec-07d8-182a-bf6b-0be4b0a03e70 |
| a-025 | SUCCEEDED | 01f1ecec-0827-11c5-9246-704984238b43 |
| a-026 | SUCCEEDED | 01f1ecec-0877-18a0-b24f-dfdf757741c0 |
| a-027 | SUCCEEDED | 01f1ecec-08e0-1e24-823d-406c3f9a57c6 |
| a-028 | SUCCEEDED | 01f1ecec-092e-10ca-800b-54049a46401b |
| a-029 | SUCCEEDED | 01f1ecec-0982-1088-b030-b7e6a3b8c980 |
| a-030 | SUCCEEDED | 01f1ecec-09dc-1800-8d57-1f304408ea81 |
| a-031 | SUCCEEDED | 01f1ecec-0a2f-19e7-bbd1-01f3b7605223 |
| a-032 | SUCCEEDED | 01f1ecec-0a81-167a-96a7-5fb89d9d74a9 |
| a-033 | SUCCEEDED | 01f1ecec-0acb-1003-8271-d023ce25a057 |
| a-034 | SUCCEEDED | 01f1ecec-0b20-112b-a6b9-21dad28e712b |
| a-035 | SUCCEEDED | 01f1ecec-0b6f-15b9-85a9-09374e2c5e78 |
| a-036 | SUCCEEDED | 01f1ecec-0bbf-1bea-b6f2-0580b2a3782b |
| a-037 | SUCCEEDED | 01f1ecec-0c0f-13b1-a66a-ac677266dec5 |
| a-038 | SUCCEEDED | 01f1ecec-0c65-1cc5-9c26-b69c1ac261e0 |
| a-039 | SUCCEEDED | 01f1ecec-0cb3-137a-b81e-8e14101d7762 |
| a-040 | SUCCEEDED | 01f1ecec-0d0d-1006-b9e7-fb676bf18cca |
| a-041 | SUCCEEDED | 01f1ecec-0d67-1583-a56c-dbb9ed2234fe |
| a-042 | SUCCEEDED | 01f1ecec-0dc0-13c1-9106-7a48c122702f |
| a-043 | SUCCEEDED | 01f1ecec-0e29-11d7-a726-ac9c861913f4 |
| a-044 | SUCCEEDED | 01f1ecec-0e7e-198c-b900-bc69cf8f3034 |
| a-045 | SUCCEEDED | 01f1ecec-0edd-1a0e-a66d-542745426c3f |
| a-046 | SUCCEEDED | 01f1ecec-0f39-117a-a1df-36896fd9f17e |
| a-047 | SUCCEEDED | 01f1ecec-0f8c-120a-8127-8d6f311bb51c |
| a-048 | SUCCEEDED | 01f1ecec-0fea-1113-9c41-72af7137e40a |
| a-049 | SUCCEEDED | 01f1ecec-1042-1f47-86e8-a4b25f007665 |
| a-050 | SUCCEEDED | 01f1ecec-1099-171d-942c-e19cc7541cf0 |
| a-051 | SUCCEEDED | 01f1ecec-10ed-192d-99fe-4683ca786815 |
| a-052 | SUCCEEDED | 01f1ecec-1153-1ba6-9d80-b5b6fd8af075 |
| a-053 | SUCCEEDED | 01f1ecec-11bd-1618-9819-74db8be7311e |
| a-054 | SUCCEEDED | 01f1ecec-1217-15d3-9b1e-0057cfc4d603 |

## Coverage (benchmark.coverage on this file only, SDK 0.1.2)

This run covered only the 3 group A view YAML files.

* Questions per view: customer_reviews 18, customers 18, franchises 18. Each view meets the minimum of 12.
* Measures: every group A measure is tagged at least once.
  * Review Count 14, Reviewed Franchises 4, Reviews per Franchise 3
  * Customer Count 18
  * Franchise Count 15, Franchises With Known Supplier 3, Supplier Coverage Rate 3
* Dimensions: all 21 group A dimensions are tagged at least once (minimum 1).
* Type mix: breakdown 13, filter 10, synonym 9, edge 8, ratio 7, simple 5, time 2. Group A has no `cross_view` questions because session 10c writes those.
* The run reported three problems. All three are set-level checks that the wave gate applies to the combined files:
  * 54 questions, below the minimum of 100 for the whole set
  * cross-view share 0%
  * `cross_view` type not used

## Note for 10b / 10c and the gate

The gate needs a cross-view share of at least 25%. Group A has 54 single-view questions. Session 10c must write about one third as many cross-view questions as there are single-view questions in groups A and B combined. For example, 54 + 54 single-view questions need at least 36 cross-view questions.
