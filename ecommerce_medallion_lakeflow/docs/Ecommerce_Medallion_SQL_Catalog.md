# Ecommerce Medallion SQL Catalog

## Source
- Volume path: `/Volumes/ecommerce_sdp/ecommerce_schema/landing`

## Tables (7)

| Layer | Table Name | Description |
|---|---|---|
| Bronze | `bronze_orders_sdp` | Raw e-commerce order data ingested using Auto Loader |
| Silver | `silver_orders_cleaned` | Cleaned and deduplicated orders |
| Silver | `silver_orders_typed` | Typed and schema-enforced orders |
| Gold | `gold_delivered_orders` | Delivered orders summary |
| Gold | `gold_city_sales` | Sales aggregated by city |
| Gold | `gold_category_sales` | Sales aggregated by category |
| Gold | `gold_product` | Product-level sales metrics |