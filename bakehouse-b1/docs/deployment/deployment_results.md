# Genie Agent Deployment Results

Session 09 (wave 5), build run 452109773130648 (started 2026-11-30T16:58:49Z). Bundle `ontology-genie-agents` (`bakehouse-b1-ontology-genie-agents`), target `dev`, commit efe4467.

## Steps

1. Render: `geniespace render agents .rendered --params ../docs/registration/resolved_target.json --check` -> exit 0, "target schema and 5 identifiers resolve", no `${` tokens left in the rendered file.
2. `bundle validate --strict --target dev` -> Validation OK.
3. `bundle deploy --target dev` -> Created `genie_spaces.bakehouse_sales_agent` and its permissions (2 created, 0 changed, 0 deleted).
4. Space id read from `bundle summary --target dev --output json`.

## Agents

| Resource key | Space id | Title | Deploy time (space create/update_time) | Probe question | Attachment type | Query state | Error |
|---|---|---|---|---|---|---|---|
| bakehouse_sales_agent | 01f1ece984451c3a9de65f9444e9338c | [dev bradley_williamson] Bakehouse Sales Agent | 2026-11-30T18:11:51Z | What is total revenue across all franchises? | query | SUCCEEDED | none |

Deployed after this build run started: yes (18:11:51Z > 16:58:49Z).

## agent_probe

Result: pass (1/1 agents answered their first sample question with a SUCCEEDED query attachment).

* bakehouse_sales_agent: conversation 01f1ece992a9118f9ae36cf9c6131c5c, message 01f1ece992d210cabf32393f4ce4559b, status COMPLETED. Generated SQL: `SELECT MEASURE(Revenue) AS total_revenue FROM <catalog>.<schema>.mv_bakehouse_sales_transactions GROUP BY ALL`. Result 66471.
* Cross-check: `SUM(totalPrice)` on `samples.bakehouse.sales_transactions` = 66471 (matches).
