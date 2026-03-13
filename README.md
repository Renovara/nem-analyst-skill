# NEM Analyst Skill

This repository packages the `nem-analyst` skill as a standalone distributable skill repo for AI assistants that need to analyse Australian National Electricity Market data from Databricks.

It is designed for teams that want a reusable market-analysis skill rather than repeatedly rewriting prompts, SQL, schema lookups, and charting instructions for common NEM tasks.

## Why use this repo

This skill helps an AI assistant move from generic SQL generation to domain-aware NEM analysis. It gives the model a structured workflow, bundled schema knowledge, and table-selection guidance so it can answer questions faster and with fewer avoidable mistakes.

Typical use cases include:

- analysing regional price behaviour and volatility
- comparing NEM regions across time
- investigating constraints, interconnector behaviour, and dispatch outcomes
- producing chart-ready datasets for reports and presentations
- answering operational and market-development questions without re-explaining the data model each time

Key features:

- Schema guidance for the main NEM tables under `nemweb`
- clear routing from business question to the right schema reference file
- Databricks SQL workflow guidance, including when to use live schema inspection
- NEM-specific handling for time, region IDs, interval data, and power-versus-energy calculations
- support for both analysis responses and visualisation-oriented outputs

## Requirements

This skill requires access to the Renovara Databricks SQL MCP server to operate as intended.

In particular, the skill expects the host AI platform to expose tools equivalent to:

- `mcp__renovara-sql__execute_sql_read_only`
- `mcp__renovara-sql__execute_sql`
- `mcp__renovara-sql__poll_sql_result`

Without that MCP integration, the skill can still provide table-selection guidance and SQL drafts, but it will not be able to execute queries against the live NEM data catalog.

## Quick Start

1. Copy or install the `nem-analyst/` folder into the skill directory used by your AI platform.
2. Configure access to the Renovara Databricks SQL MCP server so the platform can execute read-only and polling SQL tools.
3. Load the skill and test it with a simple question such as:
   `Show average NSW1 RRP by hour for the last 7 days.`
4. Confirm the assistant can:
   - open `references/schema-index.md`
   - select the relevant YAML schema
   - execute a Databricks SQL query through the MCP server
   - return a chart-ready result

If the MCP server is not available, the skill can still help draft SQL and identify the right tables, but it will not be able to run live analysis queries.

## Layout

- `nem-analyst/`
  The actual skill folder.
- `nem-analyst/SKILL.md`
  Core skill instructions and metadata.
- `nem-analyst/agents/openai.yaml`
  Optional UI metadata for platforms that use it.
- `nem-analyst/references/`
  Bundled reference material used by the skill.

## Purpose

This repo is intended to make the skill easy to:

- sync to GitHub
- package as a zip release
- install or copy into AI skill directories on supported platforms
- share with other users who want a ready-made NEM analysis capability

## Packaging

To create a release zip, package the `nem-analyst/` folder contents as part of the repository release process.
