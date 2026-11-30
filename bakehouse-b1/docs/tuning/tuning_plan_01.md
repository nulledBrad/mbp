# Tuning Plan 01 — bakehouse_sales_agent

Written by: iteration 0 (baseline, 2026-11-30), from the tuning-split failures in iterations/00_baseline.md (eval run 01f1ecee8623177f8c4080d6cd1eabf7).
Applied by: iteration 1 (session 12, 2026-11-30): **applied**. Re-evaluated in eval run 01f1ecf6403f168e972f2e4b7cb6c91f: tuning 85.4% (117/137, +5.8 pp), holdout 83.8% (31/37, unchanged). See iterations/01.md.
Rule: MV-first (ladder steps 1-8 before 9-10). Holdout: numbers only (no holdout question was opened or triaged).

Baseline: tuning 79.6% (109/137), holdout 83.8% (31/37). 28 tuning-split failures, each classified once below. Categories are inferred by comparing the generated SQL with the expected SQL; the eval run grades with Genie's assessment, and no result rows came back, so value-level checks were not possible.

## Actions by metric view

### All views with 0-1 share measures (mv_bakehouse_sales_franchises, mv_bakehouse_sales_suppliers, mv_bakehouse_sales_transactions, mv_bakehouse_sales_customer_reviews, mv_bakehouse_sales_customers)

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 1 | a-039, b-f07, b-s06, b-s13, x-006, x-007, x-015, x-022, x-033, x-041, x-048 | Unit / format | 1 comment | The agent multiplies shares by 100 (`100 * MEASURE(...)`, `try_divide(100 * ...)`). `format: percentage` is already set on Supplier Coverage Rate and Approved Supplier Share, so step 4 is used up. Add to each ratio measure comment and to each view comment: "Shares are 0-1 fractions; the percentage format only changes the display. Never multiply by 100." | shares returned as 0-1 fractions | applied | 4/11 fixed (b-f07, b-s13, x-041, x-048); still 100x: a-039, b-s06, x-006, x-007, x-015, x-022, x-033 (agent recomputes the ratio from counts instead of using the share measure) |

### mv_bakehouse_sales_customers

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 2 | a-025 | Missing measure | 6 new measure | Add `Male Customers` / `Female Customers` (Customer Count FILTER on Customer Gender) and `Male Customer Share` / `Female Customer Share` (0-1). The agent filtered to male rows before a window share, which always returns 100%. | gender share comes from one measure | applied | a-025 fixed; measures return 149 + 151 = 300, shares 0.497 / 0.503 |
| 3 | a-030 | Filter / edge | 1 comment | Customer Country comment: "A country not in this list has 0 customers: answer with a query that returns 0, not a text refusal." (Canada has 0 customers in the source; the agent answered in text only.) | SQL returning 0 | applied | a-030 fixed (Canada query returns 0) |

### mv_bakehouse_sales_franchises

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 4 | a-052 | Ambiguity | 1 comment | Franchise Size comment: "For a group of sizes (for example XL and XXL), return one combined value unless a breakdown is asked for." | single combined rate | applied | a-052 fixed |
| 5 | x-010 | Filter / edge | 5 expression | Supplier Continent (franchises view) is NULL for the 21 franchises with an unknown supplier, and the agent drops NULLs. Label it 'Unknown supplier' (as Supplier Name already is) with COALESCE. | unknown-supplier franchises kept | applied (comment only) | expression was already COALESCE(..., 'Unknown supplier') in the YAML, so step 5 had nothing to change; added a keep-Unknown comment instead. x-010 still failing (supplier count NULL instead of 0 for the Unknown supplier group) |
| 6 | x-050 | Ambiguity | 1 comment | Approved Supplier Count comment (suppliers view): "Report next to Supplier Count; do not also filter Supplier Approved." Franchise Count comment: "franchises served by suppliers counts every franchise of the supplier group." | all suppliers counted | applied | x-050 still failing (agent omits the Supplier Count column; expectation adds it, see benchmark defects in plan 02) |

### mv_bakehouse_sales_transactions

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|
| 7 | x-024, x-040 | Ambiguity | 1 comment | Revenue per Franchise divides by franchises with sales in the slice. Comment: "For revenue per franchise across the whole network (all 48 franchises), divide Revenue by Franchise Count from the franchises view." Step 6 (separate measure) next if still failing. | network-level denominator used | applied | x-024 fixed; x-040 still failing (agent still uses Revenue per Franchise) |
| 8 | x-028 | Missing measure | 6 new dimension | Add `Has Known Supplier` to the transactions view (same definition as the franchises view), so revenue can be split by it without a cross-view join or a Supplier Name label. | boolean split matches | applied | x-028 fixed; x-047 regressed (agent now answers from the transactions view and drops Franchise ID); net 0, kept with a fix in plan 02 |
| 9 | x-036 | Synonym gap | 2 synonyms | "what did they sell" read as a product breakdown. Revenue already has synonym `sales`; add "what they sold", "amount sold" to Revenue and make the comment say it is the default answer for "how much did X sell". | one Revenue figure | applied | x-036 fixed |
| 10 | x-027 | Ambiguity | 1 comment | Payment Method comment: "'Revenue split by payment method' for a set of franchises means one row per payment method across the set." | aggregated split | applied | x-027 fixed |

### Glossary / UC Pages

| # | Question ids | Category | Ladder step | Change | Expected effect | Status | Outcome |
|---|---|---|---|---|---|---|---|

None planned in iteration 1.

### Agent (steps 9-10, exhaustion record required)

| # | Question ids | Category | Ladder step | Change | Exhaustion record | Status | Outcome |
|---|---|---|---|---|---|---|---|

None. No failure has an exhaustion record yet.

## Exhaustion records

```json
[]
```

## Reverts carried from the previous iteration

| Action | Why reverted | Questions it regressed |
|---|---|---|

None (baseline).

## Benchmark defects (for the owner, not tuned)

Ladder step: none. The benchmark is frozen after the baseline, so these are not edited.

| Question id | Problem with the expectation |
|---|---|
| a-036 | The question asks for female and male counts per continent, ranked. The agent's pivoted answer (one row per continent) is valid; the expected long format and continent order do not follow from the wording. |
| a-040 | Expected SQL adds Franchises With Known Supplier and Franchise Count columns that were not asked for; the agent returned the rate per country. |
| a-048 | Expected SQL adds a Franchise Count column; the question asks only for IDs and names. |
| b-s04 | Expected SQL returns Supplier Size Rank as an extra column; the agent orders by it and returns size and count. |
| x-012 | "small, medium, large and bigger" invites grouping XL and XXL as "bigger" (the agent did); the expected SQL returns all five sizes. |
| x-039 | The generated SQL looks equivalent to the expected SQL (same top-3 rule and noon split; labels differ only in case). Grading needs owner review. |
| x-042 | The agent relabelled Y/N as Approved / Not approved; the expectation is the raw Y/N values. |
