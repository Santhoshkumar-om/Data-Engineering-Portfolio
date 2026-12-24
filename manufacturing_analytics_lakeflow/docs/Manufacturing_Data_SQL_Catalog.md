# Manufacturing Analytics SQL Catalog

## Source Path
`/Volumes/manufacturing/manufacturing_schema/landing/`

## Source Files (4)
- `machines.csv`
- `production.csv`
- `quality_inspections.csv`
- `machine_downtime.csv`

## Tables (20)

### Bronze (4)
- `bronze_machines`
- `bronze_production`
- `bronze_quality_inspections`
- `bronze_machine_downtime`

### Silver (12)
Validated staging, valid, and rejected tables for each source:
- `silver_machines_validated`, `silver_machines`, `silver_machines_rejected`
- `silver_production_validated`, `silver_production`, `silver_production_rejected`
- `silver_quality_inspections_validated`, `silver_quality_inspections`, `silver_quality_inspections_rejected`
- `silver_machine_downtime_validated`, `silver_machine_downtime`, `silver_machine_downtime_rejected`

### Gold (4)
- `gold_daily_production`
- `gold_machine_performance`
- `gold_quality_analysis`
- `gold_downtime_analysis`