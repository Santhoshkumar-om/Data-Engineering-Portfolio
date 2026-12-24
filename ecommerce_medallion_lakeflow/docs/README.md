# Ecommerce Analytics Platform: Medallion Architecture with Lakeflow Spark Declarative Pipelines

An end-to-end e-commerce ETL pipeline on **Databricks**, built with **Lakeflow Spark Declarative Pipelines (Python)** and the **Medallion Architecture** (Bronze → Silver → Gold). It transforms raw e-commerce order data into trusted, business-ready reporting tables with ingestion metadata, cleaned and typed Silver tables, and four Gold business aggregates.

<img width="542" height="618" alt="image" src="https://github.com/user-attachments/assets/5637f654-9764-4ba3-b261-0fe668d3a89e" />


## Table of Contents
- [Business Problem](#business-problem)
- [Architecture](#architecture)
- [Pipeline Lineage](#pipeline-lineage)
- [Tech Stack](#tech-stack)
- [Data Source](#data-source)
- [Repository Structure](#repository-structure)
- [Layer Details](#layer-details)
- [Tables (7)](#tables-7)
- [Data Quality Rules](#data-quality-rules)
- [Reconciliation](#reconciliation)
- [How to Run](#how-to-run)
- [Business Requirements Coverage](#business-requirements-coverage)
- [Key Learnings](#key-learnings)
- [Future Improvements](#future-improvements)

## Business Problem
An e-commerce business receives order data as CSV files in a Unity Catalog Volume. Raw order data needs to be preserved for auditability, then cleaned, deduplicated, typed, and aggregated into trusted Gold tables for delivery, city sales, category sales, and product performance reporting.

**Goal:** build a repeatable, managed Lakeflow pipeline that preserves raw data in Bronze, standardizes and validates orders in Silver, and publishes trusted Gold tables for business analysis.

## Architecture
`/Volumes/ecommerce_sdp/ecommerce_schema/landing` → **Bronze** (raw, traceable) → **Silver** (cleaned & typed) → **Gold** (business aggregates) → Databricks SQL / dashboards / BI tools

| Layer | Purpose | Key actions |
|-------|---------|-------------|
| Bronze | Preserve source data | Read CSV via Auto Loader (`cloudFiles`), keep raw values, add ingestion metadata |
| Silver | Improve trust and consistency | Clean orders, enforce types, deduplicate, validate schema |
| Gold | Serve business questions | Delivered orders, city sales, category sales, product metrics |

## Pipeline Lineage

<img width="1066" height="270" alt="image" src="https://github.com/user-attachments/assets/a9550130-012c-4f11-a31e-097c6fe1eaac" />


| Object | Type | Description |
|--------|------|-------------|
| `bronze_orders_sdp` | Streaming table | Raw e-commerce order data ingested using Auto Loader |
| `silver_orders_cleaned` | Materialized view | Cleaned and deduplicated orders |
| `silver_orders_typed` | Materialized view | Typed and schema-enforced orders |
| `gold_delivered_orders` | Materialized view | Delivered orders summary |
| `gold_city_sales` | Materialized view | Sales aggregated by city |
| `gold_category_sales` | Materialized view | Sales aggregated by category |
| `gold_product` | Materialized view | Product-level sales metrics |

Pipeline: **`Ecommerce_ETL_SDP`** (ETL pipeline type, 7 tables).

## Tech Stack
- Databricks
- Lakeflow Spark Declarative Pipelines (Python / PySpark)
- Unity Catalog (Volumes)
- Delta Lake
- Auto Loader (`cloudFiles`)
- Databricks SQL

## Data Source
- **Source path:** `/Volumes/ecommerce_sdp/ecommerce_schema/landing`
- **Format:** CSV
- **Ingestion:** Streaming via `spark.readStream` with `cloudFiles` (Auto Loader), `header = true`, `inferColumnTypes = false`
- **Metadata columns added in Bronze:** `ingestion_timestamp`, `source_file_name`

## Repository Structure
```text
ecommerce_medallion_lakeflow/
├── README.md
├── ETL_Pipeline/
│   ├── Ecommerce_Bronze_layer/
│   │   └── Ecommerce_Bronze_orders/
│   │       └── bronze_orders_sdp.py
│   ├── Ecommerce_Silver_layer/
│   │   ├── Ecommerce_Silver_orders_cleaned/
│   │   │   └── Silver_orders_cleaned.py
│   │   └── Ecommerce_Silver_orders_typed/
│   │       └── Silver_orders_typed.py
│   └── Ecommerce_Gold_Layer/
│       ├── Ecommerce_Gold_delivered_orders/
│       │   └── gold_delivered_orders.py
│       ├── Ecommerce_Gold_city_sales/
│       │   └── gold_city_sales.py
│       ├── Ecommerce_Gold_category_sales/
│       │   └── gold_category_sales.py
│       └── Ecommerce_Gold_product/
│           └── gold_product.py
├── Images/
│   ├── architecture.png
│   └── pipeline_lineage.png
├── data/
│   └── ecommerce_data.csv
└── docs/
    ├── Ecommerce_Medallion_SQL_Catalog.md
    └── data_quality_rules.md
```

## Layer Details

### Bronze
- Reads CSV from Unity Catalog Volume: `/Volumes/ecommerce_sdp/ecommerce_schema/landing`
- Uses Auto Loader (`cloudFiles`) with schema inference disabled (`inferColumnTypes = false`)
- Keeps source values unchanged
- Adds ingestion metadata: `ingestion_timestamp`, `source_file_name`
- Enforces constraint: `OrderID IS NOT NULL`

### Silver
- `silver_orders_cleaned`: cleaning and deduplication of orders
- `silver_orders_typed`: schema enforcement and type casting

### Gold
- `gold_delivered_orders`: delivered orders summary
- `gold_city_sales`: sales by city
- `gold_category_sales`: sales by category
- `gold_product`: product-level performance metrics

## Tables (7)
| Layer | Table | Source File |
|---|---|---|
| Bronze | `bronze_orders_sdp` | `bronze_orders_sdp.py` |
| Silver | `silver_orders_cleaned` | `Silver_orders_cleaned.py` |
| Silver | `silver_orders_typed` | `Silver_orders_typed.py` |
| Gold | `gold_delivered_orders` | `gold_delivered_orders.py` |
| Gold | `gold_city_sales` | `gold_city_sales.py` |
| Gold | `gold_category_sales` | `gold_category_sales.py` |
| Gold | `gold_product` | `gold_product.py` |

## Data Quality Rules
| Rule | Treatment |
|------|-----------|
| Completeness | `OrderID` must not be null (enforced via Lakeflow expectation) |
| Ingestion metadata | Every Bronze record gets `ingestion_timestamp` and `source_file_name` |
| Schema safety | Raw ingestion with `inferColumnTypes = false` |
| Cleaning | Silver layer cleans and deduplicates records |
| Type validity | Silver typed layer enforces schema and types |
| Auditability | Raw data is always retained in Bronze |

Details: [`docs/data_quality_rules.md`](docs/data_quality_rules.md](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/ecommerce_medallion_lakeflow/docs/data_quality_rules.md))

## Reconciliation
| Check | Result |
|-------|--------|
| Source CSV rows | `TODO` |
| Bronze rows (`bronze_orders_sdp`) | `TODO` |
| Silver cleaned rows | `TODO` |
| Silver typed rows | `TODO` |
| Gold delivered orders count | `TODO` |
| Gold total sales = Silver total sales | `TODO` |

## How to Run
1. Upload the e-commerce CSV to `/Volumes/ecommerce_sdp/ecommerce_schema/landing`.
2. Clone this repository into your Databricks workspace (Repos / Git folder).
3. Open pipeline **`Ecommerce_ETL_SDP`** (or create a new ETL pipeline pointing to the `ETL_Pipeline/` source code).
4. Set the target catalog and schema (e.g. `ecommerce_sdp.default`).
5. Click **Run pipeline**.
6. Query the 4 Gold tables for reporting.

## Business Requirements Coverage
| ID | Requirement | Status |
|----|-------------|--------|
| BR-01 | Delivered orders reporting | `gold_delivered_orders` |
| BR-02 | City sales analysis | `gold_city_sales` |
| BR-03 | Category sales analysis | `gold_category_sales` |
| BR-04 | Product performance | `gold_product` |
| BR-05 | Data-quality enforcement | Bronze `OrderID IS NOT NULL` expectation |
| BR-06 | Traceability of raw data | Bronze `source_file_name`, `ingestion_timestamp` |
| BR-07 | Repeatability | Managed Lakeflow pipeline `Ecommerce_ETL_SDP` |

## Key Learnings
- Auto Loader (`cloudFiles`) for streaming CSV ingestion with metadata tracking
- Preserving raw data in Bronze for traceability
- Separating cleaning and typing into dedicated Silver tables
- Building multiple Gold aggregates from a single Silver source
- Declarative pipelines with Lakeflow expectations and lineage

## Future Improvements
- Add incremental expectations and quarantine tables in Silver
- Add automated data-quality alerts
- Build Databricks SQL dashboards on top of Gold
- Add reconciliation queries for row-count validation between layers

## Documentation
- [Ecommerce_Medallion_SQL_Catalog](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/ecommerce_medallion_lakeflow/docs/Ecommerce_Medallion_SQL_Catalog.md)
- [Data Quality Rules](https://github.com/Santhoshkumar-om/Data-Engineering-Portfolio/blob/main/ecommerce_medallion_lakeflow/docs/data_quality_rules.md)
