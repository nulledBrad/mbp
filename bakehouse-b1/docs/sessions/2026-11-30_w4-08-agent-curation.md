# Session 08 (wave 4): Genie Agent Curation

Date: 2026-11-30. Mode: edit + allow_execute. Status: pass.

## What was done

* Confirmed the Git folder is on `genie-build-bakehouse-b1` (read-only Repos API GET; no Git commands run).
* Loaded the `ontology-agent-curation` skill (user skills copy; the Unity Catalog skill id was not resolvable from `readSkillFile`, same as sessions 05/06).
* Installed the SDK wheel 0.1.2 from the SDK `sdk_wheels` volume in a serverless session and used `geniespace` from it.
* Read inputs: `sdk_config.json` (`max_metric_views_per_agent` 30), `manifest.json` (5 views), `docs/registration/registration_results.md` (5/5 registered), `docs/research/05_domain_subdomain_proposal.md`, `docs/context/bakehouse_business_requirements_md_context.md`, `docs/data_profiles/data_model_summary.md`, the 5 metric view YAMLs (dimension and measure names), the agents bundle README.

## Agent plan

`plan_agents(mvs, max_per_agent=30)` -> one agent, `bakehouse_sales_agent` (domain `bakehouse_sales`, no subdomain split, no related agents), with all 5 registered views: `mv_bakehouse_sales_customer_reviews`, `mv_bakehouse_sales_customers`, `mv_bakehouse_sales_franchises`, `mv_bakehouse_sales_suppliers`, `mv_bakehouse_sales_transactions`. 5 <= 30, so one agent (project decision 1).

## Agent content

* Sample questions (10), from the requirements / research KPIs: total revenue; revenue by product; AOV by payment method; top 5 franchises by revenue; weekly revenue trend; product revenue share; customers by continent; franchises by size; approved supplier share; reviews by franchise country.
* Text instructions (2), only rules no metric view encodes:
  * Default period: no period given -> use all data and state the date range (requirements Business rules; not expressible as a view filter).
  * Refuse unavailable data (costs, margins, staffing, inventory, ratings, sentiment, forecasts) instead of estimating (requirements Privacy and exclusions / Out of scope).
  * Not added: franchise vs customer geography, weighted unit price, supplier LEFT join, size order, payment capitalisation, privacy columns. These are already encoded in the metric view names, comments, measures and exposed columns.
* Example SQL (2, multi-step only, `MEASURE()` syntax): top 5 franchises by revenue (ranking, grouped by `Franchise ID` because names are not unique), product revenue share (window over aggregated revenue; session 05 left this as a non-measure KPI).
* Join specs: none. Each view already carries the joined dimensions it needs (for example transactions has franchise, supplier and customer dimensions), and joining aggregated metric views at different grains would risk fan-out. The verified relationships in `data_model_summary.md` are table-level joins already inside the views.
* Tables carry each view's YAML `comment` as description. `warehouse_id` not written into the file (the bundle resource sets it).

## Files

* Created `ontology-genie-agents/agents/bakehouse_sales_agent.geniespace.json` (tokenized `${target_catalog}.${target_schema}.<view>`). The workspace file editor cannot create `.geniespace.json` files ("Requested node type [UNKNOWN] is not supported", as the README warns), so it was written with the workspace import API (`format: RAW`) from `geniespace.space_to_json` output; read back byte-identical.
* Edited `ontology-genie-agents/resources/genie_agents.yml`: replaced the template placeholder `ontology_agent` with `bakehouse_sales_agent` (title "Bakehouse Sales Agent", `file_path: ../.rendered/bakehouse_sales_agent.geniespace.json`, same warehouse, parent path and permissions variables).
* Created `docs/domain_manifest.yml` with the content `write_domain_manifest(plans, ...)` produced (rendered to a scratch path, then copied; contents compared equal). **Proposal only**: domain `bakehouse_sales` with subdomains customer_feedback, franchise_network, sales, all pointing at `bakehouse_sales_agent`. Creating UC domains/subdomains is opt-in for the owner.
* The render step wrote `ontology-genie-agents/.rendered/bakehouse_sales_agent.geniespace.json` (gitignored, needed by validate; not committed).
* `agents/.gitkeep` left in place (no deletions).

## Checks

* `validate_space`: no errors (in memory and on the file read back).
* No literal catalog, schema or warehouse id in the agent file (scripted scan against `resolved_target.json` values).
* `geniespace render agents .rendered --params ../docs/registration/resolved_target.json --check`: exit 0, "target schema and 5 identifiers resolve"; no `${` left in the rendered file. The CLI subprocess could not authenticate on serverless (`default auth: runtime ... parent_header`), so `geniespace.main([...], ws=WorkspaceClient())` was called in-process with the same arguments.
* Both example SQLs, rendered with the dev target, ran successfully against the registered views (read-only).
* `databricks bundle validate --strict --target dev` on `ontology-genie-agents`: Validation OK.

## Notes for later sessions

* 09 (deployment): render with `--params docs/registration/resolved_target.json` before validate/deploy; resource key `bakehouse_sales_agent`.
* 12+ (tuning): add instructions only after metric view fixes are exhausted.

## Requests

None.
