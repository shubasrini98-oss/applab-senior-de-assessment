# AppLab Senior DE Assessment — Shuba Srini

## Overview
Production-grade ETL pipeline that ingests sales + product reference data,
cleans and validates it, enriches it with live currency conversion to USD,
gates on a 5% reject threshold, and loads to a SQL target. Includes high-
and low-level Azure architecture diagrams.

## Tech stack
- PySpark (Databricks) for the ETL
- Azure SQL Database (target schema) — JDBC load
- exchangerate-api.com for live FX rates
- Azure: ADF, ADLS Gen2, Synapse, Power BI, Key Vault, Monitor (architecture)

## How to run
1. Open the `etl_pipeline` notebook in Databricks (serverless).
2. Upload `sales_data.csv` and `product_reference.csv` to the Unity Catalog
   Volume `/Volumes/workspace/default/etl_pipeline/` 
3. Run All. With the provided sample data the job intentionally stops at the
   reject-rate gate - designed behaviour.
   To see a full end-to-end load, set `REJECT_THRESHOLD = 1.0` and Run All again.
4. `sql/target_schema.sql` is the production target schema (CREATE TABLE scripts
   for `dim_product`, `fact_sales_clean`, `rejected_records`, `etl_run_log`).
   Run it in Azure SQL if loading to a live database; the notebook's demo sink
   writes Delta tables so the pipeline runs end-to-end without one.

## Key design decisions & trade-offs
- **Read raw as strings, cast explicitly** — full control over dirty values.
- **Impute vs reject:** missing Discount -> 0 and missing CustomerID -> 'UNKNOWN'
  (recoverable); null/negative/zero amounts, invalid dates, and orphan products
  are rejected to a quarantine table.
- **5% reject gate:** the provided sample contains ~40% invalid rows, so the job
  intentionally fails the gate — demonstrating fail-fast. Set REJECT_THRESHOLD=1.0
  to run a full demo load.
- **Currency API fallback:** cached default rates are used if the API is down,
  so the pipeline degrades gracefully instead of failing.
- **Demo sink:** writes to Delta tables so it runs without a live Azure SQL DB;
  the production JDBC load code is included (commented) with Key Vault secrets.

## Assumptions
- Slash dates are US format (MM/DD/YYYY).
- A valid sale has SaleAmount > 0.
