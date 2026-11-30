# Cross-view benchmark notes (session 10c, wave 6)

Date checked: 2026-11-30. File: `docs/tuning/benchmark/cross_view.yml` (52 questions, ids `x-001` to `x-052`).

## Method

* Every question needs two or more metric views. Expected SQL computes each view's measures in its own `MEASURE()` subquery, grouped by a dimension both views share (Franchise ID / Name / City / Country / Size, Supplier Name / Ingredient / Continent / Approved, Customer Country / Continent / City / Gender), then joins the results. Views are never joined at row level, so no fan-out.
* Joins on `Supplier Name` (x-012, x-013, x-014, x-045, x-050) rely on supplier names being unique: checked read-only, 27 supplier IDs and 27 distinct names in `mv_bakehouse_sales_suppliers`.
* Committed SQL uses `${target_catalog}.${target_schema}`; the tokens were rendered from `docs/registration/resolved_target.json` (the dev target) only to run the statements. No workspace identifiers are in the YAML (checked).
* Wording avoids the agent's sample questions. Agent instructions were not read.
* Statements ran read-only on the build warehouse via the Statement Execution API. The states below come from re-running the SQL parsed from the committed file.

## Statement states

| id | state | statement_id |
|---|---|---|
| x-001 | SUCCEEDED | 01f1ecec-6369-18f5-9986-08f113bfdfbe |
| x-002 | SUCCEEDED | 01f1ecec-6464-14df-bc04-3fd8acf5da5e |
| x-003 | SUCCEEDED | 01f1ecec-64e1-17db-aa15-bc88d216d6c6 |
| x-004 | SUCCEEDED | 01f1ecec-6560-12a9-b0bf-d2ab92e20c8a |
| x-005 | SUCCEEDED | 01f1ecec-65dc-1e5b-888c-9d54fdde6194 |
| x-006 | SUCCEEDED | 01f1ecec-6690-199d-8344-b62f4e81d9a9 |
| x-007 | SUCCEEDED | 01f1ecec-674d-1dcd-b910-6c6de1bba10f |
| x-008 | SUCCEEDED | 01f1ecec-67c2-1a17-9095-1e965531cc7c |
| x-009 | SUCCEEDED | 01f1ecec-6833-1613-87c6-6af0a552d7d8 |
| x-010 | SUCCEEDED | 01f1ecec-68a5-17ab-b1ab-2b587a8f704e |
| x-011 | SUCCEEDED | 01f1ecec-6922-1332-98a7-44ec73693593 |
| x-012 | SUCCEEDED | 01f1ecec-69e3-17b0-b94e-8416e47e51f5 |
| x-013 | SUCCEEDED | 01f1ecec-6a9c-15f1-ab62-3ed8d7e23868 |
| x-014 | SUCCEEDED | 01f1ecec-6b4f-175f-90a0-927f49d4199e |
| x-015 | SUCCEEDED | 01f1ecec-6c09-1851-922d-7cab2146ad29 |
| x-016 | SUCCEEDED | 01f1ecec-6c79-1332-9dc4-c4053146a620 |
| x-017 | SUCCEEDED | 01f1ecec-6cea-194b-af38-3cc776345316 |
| x-018 | SUCCEEDED | 01f1ecec-6d60-1b0e-9e33-76d1bbaf795e |
| x-019 | SUCCEEDED | 01f1ecec-6dcc-15f5-b23f-a2b3543c1819 |
| x-020 | SUCCEEDED | 01f1ecec-6e2e-19c4-b600-fc5391cdfd7e |
| x-021 | SUCCEEDED | 01f1ecec-6ea7-16e3-aaf6-22ef36e6dcaa |
| x-022 | SUCCEEDED | 01f1ecec-6f65-1e5c-a134-f0c2bba0d9d5 |
| x-023 | SUCCEEDED | 01f1ecec-6fca-1ffc-8633-847f24f88b96 |
| x-024 | SUCCEEDED | 01f1ecec-7043-1cd6-a973-aa8a0aceab9c |
| x-025 | SUCCEEDED | 01f1ecec-70c8-1a13-8003-8d127a9bb58a |
| x-026 | SUCCEEDED | 01f1ecec-7133-1705-83b7-8c380bb7b5b5 |
| x-027 | SUCCEEDED | 01f1ecec-71a5-150d-908b-19f178762f84 |
| x-028 | SUCCEEDED | 01f1ecec-7221-1be3-b57e-d84d4a7ce906 |
| x-029 | SUCCEEDED | 01f1ecec-728d-1c49-ac4f-454869a3e1d3 |
| x-030 | SUCCEEDED | 01f1ecec-72f3-1405-8ef8-cca66d7ae312 |
| x-031 | SUCCEEDED | 01f1ecec-7364-19e5-8318-502a4b763f9e |
| x-032 | SUCCEEDED | 01f1ecec-7415-1768-8667-6c0f6c1cf53d |
| x-033 | SUCCEEDED | 01f1ecec-7484-1a57-ab3a-34c6ba6a742c |
| x-034 | SUCCEEDED | 01f1ecec-74ff-179c-a886-1d87a07f3f3b |
| x-035 | SUCCEEDED | 01f1ecec-756a-1b0c-a06d-19e5d8768b34 |
| x-036 | SUCCEEDED | 01f1ecec-7637-1859-ba36-d1ff5456bcc9 |
| x-037 | SUCCEEDED | 01f1ecec-76fb-103e-aa5f-9305300179f2 |
| x-038 | SUCCEEDED | 01f1ecec-776d-16f1-bc4a-0838236bd6b1 |
| x-039 | SUCCEEDED | 01f1ecec-77e0-179e-a0cb-1953ddb2afc8 |
| x-040 | SUCCEEDED | 01f1ecec-7852-1f5f-9f4d-450b4a653ece |
| x-041 | SUCCEEDED | 01f1ecec-78c7-128f-b8e0-3ee3c588e993 |
| x-042 | SUCCEEDED | 01f1ecec-7934-1387-a057-93293c5d3ab0 |
| x-043 | SUCCEEDED | 01f1ecec-79a1-15b1-95cc-406c91319ed0 |
| x-044 | SUCCEEDED | 01f1ecec-7a1b-19f1-a4fb-bdcb89d1098f |
| x-045 | SUCCEEDED | 01f1ecec-7a91-166e-9e77-de30852c2ec4 |
| x-046 | SUCCEEDED | 01f1ecec-7b5e-1b7c-944a-df2784fd4bd7 |
| x-047 | SUCCEEDED | 01f1ecec-7bbc-1b7b-8791-10c48d90cfeb |
| x-048 | SUCCEEDED | 01f1ecec-7c35-1c06-b4b1-fa33b6750210 |
| x-049 | SUCCEEDED | 01f1ecec-7ca6-19d3-9acb-53d9148428d9 |
| x-050 | SUCCEEDED | 01f1ecec-7d1b-1595-96e1-81b8b24f50e3 |
| x-051 | SUCCEEDED | 01f1ecec-7d84-17b4-8997-6de022f735da |
| x-052 | SUCCEEDED | 01f1ecec-7e77-1653-b9ad-afea1de36cd5 |

## Coverage on this file alone (`benchmark.coverage`, SDK 0.1.2)

* Questions: 52; cross-view (two or more `view:` tags): 52 (100%).
* Types: breakdown 2, cross_view 27, edge 2, filter 6, ratio 7, synonym 3, time 5.
* Per view: customer_reviews 19, customers 8, franchises 24, suppliers 10, transactions 46.
* Every measure of every view is tagged at least once in this file, and so is every dimension.
* Problems reported (expected for one file; the wave gate checks the combined set): 52 < 100 questions; customers 8 < 12; suppliers 10 < 12; type `simple` not used. 10a / 10b single-view questions are expected to close these gaps.
* Cross-view share headroom: with these 52 questions, the combined set stays at 25% or more as long as 10a + 10b together write at most 156 questions.
