# Session 09 (wave 5): Genie Agent Deployment & Probe

Date: 2026-11-30. Mode: edit + allow_execute + allow_deploy. Status: pass. Build run 452109773130648, continuation 0 (first run).

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` at efe4467 (read-only Repos API GET; no Git commands run).
* Read PROJECT_MEMORY.md, plan 09, session 08 summary, the agents bundle README, `databricks.yml`, `resources/genie_agents.yml` and `docs/registration/resolved_target.json`. No `hi_genie/` folder exists. The owner's `variable-overrides.json` exists; it was not opened, printed or edited.
* Installed the SDK wheel 0.1.2 from the SDK `sdk_wheels` volume in a serverless session.
* Render: `geniespace.main(["render", "agents", ".rendered", "--params", "../docs/registration/resolved_target.json", "--check"], ws=WorkspaceClient())` in-process (same workaround as session 08: the CLI subprocess cannot authenticate on serverless). Exit 0, "target schema and 5 identifiers resolve". The rendered file was byte-identical to the one session 08 left (sha256 unchanged); no `${` tokens.
* `bundle validate --strict --target dev` (ontology-genie-agents): Validation OK.
* `bundle deploy --target dev` (approved, authorization 2): created `genie_spaces.bakehouse_sales_agent` and its permissions.
* `bundle summary`: space id 01f1ece984451c3a9de65f9444e9338c, title "[dev bradley_williamson] Bakehouse Sales Agent", permissions CAN_MANAGE for the deploying user only (dev default).
* Probe: `start_conversation_and_wait` with the first sample question "What is total revenue across all franchises?". COMPLETED with a query attachment; `get_message_attachment_query_result` state SUCCEEDED, result 66471. Independent check: `SUM(totalPrice)` on `samples.bakehouse.sales_transactions` = 66471.
* Wrote `docs/deployment/deployment_results.md`.

## Checks

| Check | Result |
|---|---|
| render --check | pass |
| bundle validate --strict (ontology-genie-agents, dev) | pass |
| bundle deploy (ontology-genie-agents, dev) | pass |
| deployed after build start (18:11:51Z > 16:58:49Z) | pass |
| agent_probe (1/1 SUCCEEDED query attachment) | pass |
| bundle validate --strict (ontology-metric-views, dev; wave validate_bundles) | pass |

## Notes

* The render step rewrites `ontology-genie-agents/.rendered/` (gitignored, outside owned_paths, required by plan task 1). Content unchanged from session 08.
* The space was created new by this deploy (no previous deployment state for this bundle in this workspace).
* For session 10 (benchmark/tuning): space id 01f1ece984451c3a9de65f9444e9338c, resource key `bakehouse_sales_agent`.

## Requests

None.
