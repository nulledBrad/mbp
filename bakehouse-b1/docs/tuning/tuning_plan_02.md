# Tuning Plan 02 — bakehouse_sales_agent

Written by: iteration 1 (2026-11-30), from the tuning-split failures in iterations/01.md (eval run 01f1ecf6403f168e972f2e4b7cb6c91f).
Applied by: iteration 2 (session 13), 2026-11-30. **Status: applied.** Eval run 01f1ecfd6df4139397424aeb5c0301cc: tuning 84.7% (116/137, -0.7 pp), holdout 91.9% (34/37, +8.1 pp). See iterations/02.md.
Rule: MV-first (ladder steps 1-8 before 9-10). Holdout: numbers only (no holdout question was opened or triaged).

Iteration 1: tuning 85.4% (117/137), holdout 83.8% (31/37). 20 tuning-split failures, each classified once below. Categories are inferred by comparing the generated SQL with the expected SQL; the eval returned no result rows.

## Actions by metric view

### mv_bakehouse_sales_franchises

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | a-039, x-006, x-033 | Unit / format | 2 synonyms | Step 1 (0-1 comment) was tried in iteration 1 and step 4 (`format: percentage`) is already set. The agent rebuilds the ratio as `100 * try_divide(Franchises With Known Supplier, Franchise Count)` instead of using the measure. Add synonyms to Supplier Coverage Rate: "percentage of franchises with a known supplier", "share of franchises with a known supplier", "known supplier share", "supplier coverage". | the measure is used, 0-1 returned | applied | Partial: a-039 and x-006 now use Supplier Coverage Rate but still multiply it by 100; x-033 uses the measure without x100 and now misses only on two extra constant date columns. All 3 still failing |
| 2 | a-013 | Filter / edge | 1 comment | Franchise Country comment: "A country not in this list has 0 franchises: answer with a query that returns 0, not a text refusal." (same wording as the fix that cleared a-030) | SQL returning 0 | applied | a-013 fixed. a-030 (customers, Canada) regressed to a constant `SELECT 0`; inference: the agent read "returns 0" as allowing a constant. Rewording in plan 03 |

### mv_bakehouse_sales_customer_reviews

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 3 | a-013 | Filter / edge | 1 comment | Franchise Country comment: "A country not in this list has 0 reviews: answer with a query that returns 0, not a text refusal." The agent answered "Brazil is not a Franchise Country value ... so the count is 0" in text only. | SQL returning 0 | applied | a-013 fixed (with action 2) |

### mv_bakehouse_sales_suppliers

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 4 | b-s06, x-015 | Unit / format | 2 synonyms | Step 1 tried in iteration 1, step 4 already set. The agent computes `100 * try_divide(Approved Supplier Count, Supplier Count)`. Add synonyms to Approved Supplier Share: "percentage of suppliers approved", "share of suppliers approved", "approval rate", "approved share". | the measure is used, 0-1 returned | applied | Partial: x-015 now uses Approved Supplier Share but multiplies it by 100; b-s06 still computes `100 * try_divide(...)`. Both still failing |
| 5 | x-010 | Filter / edge | 1 comment | Supplier Continent comment: "The franchises view adds an 'Unknown supplier' continent with 0 suppliers; when combining both views report 0, not NULL." (Iteration 1 step 1 was on the franchises view; step 5 does not apply here, because the suppliers table has no unknown rows.) | 0 instead of NULL | applied | x-010 fixed |

### mv_bakehouse_sales_transactions

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 6 | x-040 | Ambiguity | 3 display_name | Step 1 (comment) tried in iteration 1; the agent still picks Revenue per Franchise for "revenue per franchise in the network". Set `display_name: Revenue per Selling Franchise` (name unchanged) so it no longer reads as the network-wide figure. Step 6 next if still failing. | network denominator from the franchises view | applied | Semantics fixed: x-040 now divides Revenue by Franchise Count from the franchises view and reports Franchises With Sales; still failing, only the network franchise count column is missing. x-024 regressed the same way (same formula, no franchise count column). Kept; both are benchmark defect candidates in plan 03 |
| 7 | x-047 | Ambiguity | 1 comment | Regressed after iteration 1 action 8 (Has Known Supplier on this view). Franchise Name comment: "When listing franchises, return Franchise ID with the name; for 'the N lowest/highest' order by the measure and LIMIT N." All 48 franchises have sales (Franchises With Sales = 48), so the rows are the same; the miss is the dropped Franchise ID and RANK ties. Revert action 8 in iteration 3 if x-047 still fails and x-028 does not need it. | Franchise ID returned, 10 rows | applied | x-047 fixed. Iteration 1 action 8 is kept (x-028 still passes) |

### Glossary / UC Pages

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 8 | x-007, x-022 | Unit / format | 8 glossary | Cross-view shares (no single measure can compute them: step 6 does not apply). Step 1 tried in iteration 1; step 4 not applicable (the share is computed in the query). Add a glossary term `docs/semantics/share.md` ("Share / percentage: a 0-1 fraction; format as a percentage for display, never multiply by 100") and upsert it as a DRAFT UC Page if `sdk_config.json` has `pages_domain_id` (it does not today, so the file only). | 0-1 shares in cross-view answers | applied | File written (docs/semantics/share.md); no UC Page (no pages_domain_id), so the agent cannot see it. x-007 fixed (inference: answer variance, since the glossary does not reach the agent); x-022 still multiplies by 100 |

### Agent (steps 9-10, exhaustion record required)

| # | Question ids | Category | Ladder step | Change | Exhaustion record | Status | Outcome |
|---|---|---|---|---|---|---|---|

None. No failure has exhausted steps 1-8 yet.

## Exhaustion records

```json
[{"question_id": "a-039", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 4, "iteration": 0, "result": "not applicable: format percentage already set"}]},
 {"question_id": "b-s06", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 4, "iteration": 0, "result": "not applicable: format percentage already set"}]},
 {"question_id": "x-007", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 6, "iteration": 1, "result": "not applicable: cross-view share"}]},
 {"question_id": "x-022", "category": "Unit / format", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 6, "iteration": 1, "result": "not applicable: cross-view share"}]},
 {"question_id": "x-040", "category": "Ambiguity", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}]},
 {"question_id": "x-010", "category": "Filter / edge", "tried": [{"step": 1, "iteration": 1, "result": "still failing"}, {"step": 5, "iteration": 1, "result": "not applicable: expression already COALESCE"}]}]
```

Partial records: none of them is complete, so no agent change is allowed yet.

## Reverts carried from the previous iteration

| Action | Why reverted | Questions it regressed |
|---|---|---|

None. Iteration 1 action 8 regressed x-047 but fixed x-028 (net 0); kept with action 7 above, revert decision in iteration 3. Regressions a-013, b-t34 and x-025 touch no field changed in iteration 1 (inference: answer variance or grading).

## Benchmark defects (for the owner, not tuned)

Ladder step: none. The benchmark is frozen.

| Question id | Problem with the expectation |
|---|---|
| a-036 | Carried from plan 01 (pivoted answer is valid). |
| a-040 | Carried from plan 01 (extra columns not asked for). |
| a-048 | Carried from plan 01 (extra Franchise Count column). |
| x-012 | Carried from plan 01 ("bigger" invites grouping XL and XXL). |
| x-039 | Carried from plan 01 (generated SQL looks equivalent; owner review). |
| x-042 | Carried from plan 01 (Y/N relabelled). |
| b-t34 | New. 2024-06-01 is outside the data (Average Order Value is NULL); generated SQL = expected SQL plus a constant date column. Grading needs owner review. |
| x-025 | New. Generated SQL is equivalent apart from an extra registered_customers column. Grading needs owner review. |
| x-050 | New. Expected SQL adds a Supplier Count column the question does not ask for. |

b-s04 (plan 01 defect) now passes.
