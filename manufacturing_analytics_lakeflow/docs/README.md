# Manufacturing Production & Quality Analytics: Medallion Architecture with Lakeflow SDP

An end-to-end manufacturing data engineering pipeline on **Databricks**, built with **PySpark**, **Delta Lake**, and **Lakeflow Spark Declarative Pipelines** using the **Medallion Architecture** (Bronze → Silver → Gold), orchestrated by **Databricks Workflows** and reported via **Databricks AI/BI Dashboard**.

<img width="1226" height="817" alt="image" src="https://github.com/user-attachments/assets/6961df74-1612-47fd-b67c-3b30c8abfdd7" />


## Table of Contents
- [Business Problem](#business-problem)
- [Architecture](#architecture)
- [Pipeline Lineage](#pipeline-lineage)
- [Tech Stack](#tech-stack)
- [Data Source](#data-source)
- [Repository Structure](#repository-structure)
- [Layer Details](#layer-details)
- [Data Quality Rules](#data-quality-rules)
- [Reconciliation](#reconciliation)
- [How to Run](#how-to-run)
- [Key Learnings](#key-learnings)

## Business Problem
A manufacturing company operates multiple factories and production lines, collecting machine, production, quality, and downtime data in four separate CSV files. Manual spreadsheet cleanup makes reporting slow and unreliable due to missing identifiers, duplicate records, inconsistent naming, invalid quantities, invalid timestamps, and impossible quality metrics.

**Goal:** build a repeatable Medallion pipeline that preserves raw data in Bronze, cleans/validates in Silver with explicit valid and rejected records, and publishes four trusted Gold tables for production, machine performance, quality, and downtime analysis.

## Architecture

| Layer | Purpose | Key actions |
|-------|---------|-------------|
| Bronze | Preserve source data | 4 Auto Loader streaming tables, raw strings, add `ingestion_timestamp` & `source_file_name` |
| Silver | Clean & validate | Trim, title/upper case, cast types, duplicate keys, split VALID vs REJECTED |
| Gold | Business analytics | Daily production, machine performance, quality analysis, downtime analysis |

## Pipeline Lineage

<img width="812" height="557" alt="image" src="https://github.com/user-attachments/assets/3cc58cb3-9db0-47d1-9858-ca23ecd698c1" />


Pipeline: **`Manufacturing_Analytics_ETL_SDP`**

- **4 Bronze tables** → **4 Silver validated staging tables** → **8 Silver valid/rejected tables** → **4 Gold tables**

## Tech Stack
- Databricks
- Lakeflow Spark Declarative Pipelines (PySpark)
- Unity Catalog Volumes & Delta Lake
- Auto Loader (`cloudFiles`)
- Databricks Workflows
- Databricks AI/BI Dashboard

## Data Source
- **Landing path:** `/Volumes/manufacturing/manufacturing_schema/landing/`
- **4 CSV files:** `machines.csv`, `production.csv`, `quality_inspections.csv`, `machine_downtime.csv`

## Repository Structure
```text
manufacturing_analytics_lakeflow/
├── README.md
├── ETL_Pipeline/
│   ├── Manufacturing_Bronze_layer/
│   │   └── bronze_manufacturing.py
│   ├── Manufacturing_Silver_layer/
│   │   └── silver_manufacturing.py
│   └── Manufacturing_Gold_Layer/
│       ├── gold_daily_production.py
│       ├── gold_machine_performance.py
│       ├── gold_quality_analysis.py
│       └── gold_downtime_analysis.py
├── Images/
│   ├── architecture.png
│   └── pipeline_lineage.png
├── data/
│   ├── machines.csv
│   ├── production.csv
│   ├── quality_inspections.csv
│   └── machine_downtime.csv
└── docs/
    ├── Manufacturing_Data_SQL_Catalog.md
    └── data_quality_rules.md
```

## Layer Details

### Bronze
- Auto Loader reads all 4 CSVs with `pathGlobFilter`.
- `inferColumnTypes = false` keeps raw values as strings.
- Adds `ingestion_timestamp` and `source_file_name`.

### Silver
- Shared validated staging table per source (`silver_*_validated`) with `record_status` and `validation_reason`.
- Valid records → `silver_*`
- Rejected records → `silver_*_rejected` (keeps reason, adds `rejected_timestamp`)
- **Reconciliation rule:** Bronze records = Valid records + Rejected records.

### Gold
- `gold_daily_production`: production output by day
- `gold_machine_performance`: output vs ideal % by machine
- `gold_quality_analysis`: defect rate % and quality metrics
- `gold_downtime_analysis`: downtime totals and reasons

## Data Quality Rules
See [data_quality_rules](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/manufacturing_analytics_lakeflow/docs/data_quality_rules.md) for full validation rules per source.

## Reconciliation
| Check | Result |
|-------|--------|
| Bronze = Valid + Rejected (Machines) | `TODO` |
| Bronze = Valid + Rejected (Production) | `TODO` |
| Bronze = Valid + Rejected (Quality) | `TODO` |
| Bronze = Valid + Rejected (Downtime) | `TODO` |

## How to Run
1. Ensure catalog/schemas/volume exist: `manufacturing`, `manufacturing_schema`, `default`, `landing`.
2. Upload the 4 CSV files to `/Volumes/manufacturing/manufacturing_schema/landing/`.
3. Open pipeline **`Manufacturing_Analytics_ETL_SDP`** in Databricks.
4. Click **Run pipeline**.
5. Schedule with **Databricks Workflows** and refresh the **AI/BI Dashboard**.

## Documentation
- [Manufacturing_Data_SQL_Catalog](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/manufacturing_analytics_lakeflow/docs/Manufacturing_Data_SQL_Catalog.md)
- [data_quality_rules](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/manufacturing_analytics_lakeflow/docs/data_quality_rules.md)

## Key Learnings
- Auto Loader with `pathGlobFilter` to ingest multiple CSV types from one landing volume
- Validated staging pattern (valid vs rejected) without duplicating logic
- Reconciliation across layers: Bronze = Valid + Rejected
- End-to-end delivery with Lakeflow SDP, Databricks Workflows, and AI/BI Dashboard
