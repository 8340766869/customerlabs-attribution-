# Real-time Attribution — Candidate Assessment

**Goal:** compute First-Click and Last-Click attribution from GA4 sample using BigQuery + dbt and a streaming demo + dashboard.

## Repo contents
- dbt/ (dbt project files under `dbt_project/`)
- stream_demo.py — streaming insert script
- app.py — Streamlit dashboard
- architecture.md — one-page architecture
- worklog.md — timeline / authenticity log
- sketches/ — two small sketches (add photo files)
- README.md (this file)

## Quick setup
1. Create GCP project and enable BigQuery.
2. Create dataset `ga4_demo` (or change names).
3. (Optional) Copy GA sample data:
   ```sql
   CREATE OR REPLACE TABLE `YOUR_PROJECT_ID.ga4_demo.stg_ga_sessions` AS
   SELECT * FROM `bigquery-public-data.google_analytics_sample.ga_sessions_20170801`;
