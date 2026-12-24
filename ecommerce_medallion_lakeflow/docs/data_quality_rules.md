# Data Quality Rules

## Bronze Layer
- `OrderID` must not be null (enforced via Lakeflow Expectation).
- Raw CSV ingested with header = true and `inferColumnTypes = false`.
- Metadata columns added: `ingestion_timestamp`, `source_file_name`.

## Silver Layer
- Deduplication on order keys.
- Schema enforcement and type casting.
- Cleaned null/invalid records.

## Gold Layer
- Business-level aggregations validated for completeness.
- Delivered orders, city sales, category sales, and product metrics checked for non-null aggregates.