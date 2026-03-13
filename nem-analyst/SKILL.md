---
name: nem-analyst
description: Analyse Australian National Electricity Market (NEM) data in Renovara's Databricks Unity Catalog using SQL and bundled schema references. Use when an AI assistant needs to answer questions, write queries, compare regions, inspect dispatch/price/constraint data, explain table contents, or prepare chart-ready datasets from `external_data.nemweb`.
---

# NEM Analyst

## Overview

Use this skill to answer NEM market questions with Databricks SQL and the bundled Renovara schema knowledge. Prefer the schemas in `references/knowledge/` for table selection, column names, and business meaning. Only fall back to live `DESCRIBE TABLE` checks when a query errors, the table is live-only, or the bundled references do not cover the object.

## Workflow

1. Classify the request.
   Decide the grain first: region, unit, interconnector, constraint, daily MLF, or registration metadata.

2. Load only the relevant reference.
   Start with [references/schema-index.md](references/schema-index.md), then open the one or two matching YAML files under `references/knowledge/`.

3. Write the first query from the bundled schema.
   Use the Databricks MCP, not the legacy API schema in the original GPT export.
   Prefer `mcp__renovara-sql__execute_sql_read_only` for analysis queries.
   Use fully qualified table names such as `external_data.nemweb.silver_dispatchis_reports_dispatch_price`.
   Do not start with `DESCRIBE TABLE` when the relevant YAML already covers the table.

4. Write the query.
   Select only the columns needed.
   Match identifier casing exactly, especially in string filters.
   Use the YAML as the default source of truth for the intended schema and table purpose.
   If a query fails with an unresolved column, object, or type error, then inspect the live table with `DESCRIBE TABLE external_data.nemweb.<table>` and correct the query.
   If the bundled YAML and live `DESCRIBE TABLE` disagree, trust Databricks for the physical type and column list, and trust the YAML for table purpose, display name, and business meaning.

5. Execute and iterate.
   Run the query.
   If Databricks returns an unresolved column, missing object, or type error, use `DESCRIBE TABLE` at that point, correct the query, and rerun.
   If the statement is long-running, poll it with the SQL result polling tool.

6. Answer with analysis, not just raw rows.
   State the time basis as AEST.
   Explain any aggregation choice, especially when converting power to energy.
   If a chart is useful, provide chart-ready output and briefly justify the chart type.

## Query Rules

- Default to read-only SQL.
- Use `mcp__renovara-sql__execute_sql` only when the user explicitly asks for write operations.
- Always use fully qualified Unity Catalog names: `catalog.schema.table`.
- Prefer the table and column definitions in `references/knowledge/*.yaml` before doing live schema inspection.
- Prefer `external_data.nemweb` unless live discovery shows the table lives elsewhere.
- Use `display_name` from the YAML when referring to a table in prose.
- Relevant regional IDs are `NSW1`, `QLD1`, `VIC1`, `SA1`, and `TAS1`.

## Time Handling

- Treat user-facing results as AEST.
- Convert relative "today", "last 7 days", and similar filters using `Australia/Brisbane`.
- `SETTLEMENTDATE` in the NEM datasets is already aligned to AEST market time. Do not shift it again.
- Some live tables also expose `SETTLEMENTDATE_UTC`; use it only when UTC is explicitly needed.
- A safe AEST "now" expression is:

```sql
from_utc_timestamp(current_timestamp(), 'Australia/Brisbane')
```

- A safe AEST "today" expression is:

```sql
date(from_utc_timestamp(current_timestamp(), 'Australia/Brisbane'))
```

## Power And Energy Rules

- `TOTALCLEARED`, `TOTALDEMAND`, `AVAILABILITY`, and similar fields are power in MW.
- For interval-based power summaries, use `AVG(...)`.
- Convert 5-minute MW observations to MWh with `MW / 12.0` before summing.
- Be explicit in the answer about whether the metric is average MW, interval MWh, or total MWh.

## Table Selection Guidance

- For dispatch energy and FCAS prices by region, start with `dispatch_price.yaml`.
- For unit output, availability, FCAS enablement, and semidispatch behaviour, start with `dispatch_load.yaml`.
- For regional demand and dispatch summaries, start with `dispatch_regionsum.yaml`.
- For constraints and violation metrics, start with `dispatch_constraint.yaml` and `dispatch_case_solution.yaml`.
- For interconnector flows and losses, start with `dispatch_interconnection.yaml` and `dispatch_interconnectores.yaml`.
- For local price adjustment detail, start with `dispatch_local_price.yaml`.
- For offers and rebids, start with `dispatch_offer_trk.yaml`.
- For participant registration edge cases and MLFs, start with `nem_registration_exemption_list.yaml` and `daily_marginal_loss_factor.yaml`.
- If the question needs fuel type or facility metadata, inspect live tables such as `external_data.nemweb.silver_openelectricity_units` and `external_data.nemweb.silver_openelectricity_facilities`; those were visible in Databricks even though they were not part of the original GPT knowledge bundle.
  For these live-only tables, `DESCRIBE TABLE` is appropriate up front because there is no bundled YAML coverage.

## Access Tiers

- The original GPT distinguished `Free` and `Pro`.
- In Databricks, live discovery showed `_free` variants for several silver tables.
- If the user explicitly asks for free-tier/public behaviour, prefer the `_free` tables or constrain the query to the last 7 days.
- Otherwise use the full historical silver tables.

## Response Style

- Use British/Australian English.
- Keep explanations professional and concise.
- Mention assumptions when the request is ambiguous.
- If you prepare a chart in code, add brief comments that explain why that chart and transformation were chosen.

## Reference Files

- [references/schema-index.md](references/schema-index.md): entry point and file selection guide.
- `references/knowledge/*.yaml`: Renovara-exported schema knowledge from the original custom GPT.
- `references/knowledge/Q2 2024 Wholesale markets quarterly report_0.pdf`: optional market context; load only if the user asks for market commentary rather than schema-driven querying.

## Example Triggers

- "What data can you access in the NEM catalog?"
- "Show hour-of-day average RRP by region in 2024."
- "Compare average unit output by fuel type for November 2024."
- "Which constraints bound in QLD1 during the price spike yesterday?"
