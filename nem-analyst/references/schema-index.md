# Schema Index

Use this file to decide which YAML to open before writing SQL. Do not load every schema file by default.

## Query Discovery

1. Identify the business question.
2. Open the matching YAML file below.
3. Write the first query from the bundled YAML schema.
4. Use `DESCRIBE TABLE` only if the query errors, the object is live-only, or the YAML does not cover it.
5. Query the fully qualified table in `external_data.nemweb`.

If the YAML and live table differ after error-driven inspection:
- Trust live Databricks for table existence, column names, and types.
- Trust YAML for business meaning, comments, and `display_name`.

## Core Files

- `knowledge/dispatch_price.yaml`
  Use for regional energy and FCAS prices, RRP/ROP/APC flags, and price status.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_price`

- `knowledge/dispatch_load.yaml`
  Use for unit dispatch targets, FCAS enablement, availability, semidispatch state, and storage-related unit fields.
  Expected live table: `external_data.nemweb.silver_next_day_dispatch_dispatch_unit_solution`

- `knowledge/dispatch_regionsum.yaml`
  Use for regional demand, cleared generation, and region-level dispatch summaries.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_regionsum`

- `knowledge/dispatch_constraint.yaml`
  Use for constraint equations, RHS, marginal values, and violation metrics.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_constraint`

- `knowledge/dispatch_case_solution.yaml`
  Use for dispatch-run level solution metadata and system-wide violation signals.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_case_solution`

- `knowledge/dispatch_interconnection.yaml`
  Use for interconnector flow and loss solution detail.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_interconnection`

- `knowledge/dispatch_interconnectores.yaml`
  Use for interconnector residual or result details that accompany interconnection analysis.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_interconnectorres`

- `knowledge/dispatch_local_price.yaml`
  Use for local price components and localised price outcomes.
  Expected live table: `external_data.nemweb.silver_dispatchis_reports_dispatch_local_price`

- `knowledge/dispatch_offer_trk.yaml`
  Use for dispatch offer tracking and rebid-related analysis.
  Expected live table: `external_data.nemweb.silver_next_day_dispatch_dispatch_offertrk`

- `knowledge/daily_marginal_loss_factor.yaml`
  Use for marginal loss factor history.
  Expected live table: `external_data.nemweb.silver_marginal_loss_factors_daily_mlf`

- `knowledge/nem_registration_exemption_list.yaml`
  Use for participant registration exemptions and related lookup questions.
  Expected live table: `external_data.nemweb.silver_nem_registration_exemption_list`

## Live-Only Tables Worth Checking

These were visible in Databricks but not described in the original GPT knowledge bundle:

- `external_data.nemweb.silver_openelectricity_units`
  Likely useful for `GENERATOR_FUEL_TYPE` or other unit metadata joins.

- `external_data.nemweb.silver_openelectricity_facilities`
  Likely useful for facility-level metadata and technology grouping.

- `_free` variants of several silver tables
  Use when the task is specifically about free-tier/public access or last-7-day limits.
