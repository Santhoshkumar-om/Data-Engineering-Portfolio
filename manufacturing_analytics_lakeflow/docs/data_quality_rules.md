# Data Quality Rules

## Bronze Layer
- All source columns kept as strings.
- No trimming or fixing applied.
- `ingestion_timestamp` and `source_file_name` added via Auto Loader metadata.

## Silver Layer
- Text fields trimmed; machine/factory/product/category/defect/downtime reasons converted to Title Case; shift_name to UPPERCASE.
- `maintenance_required` converted to Boolean.
- Dates, timestamps, and numeric fields cast to proper types.
- Duplicate business keys counted.
- Each source split into: `silver_*_validated` (staging with status), `silver_*` (VALID only), `silver_*_rejected` (REJECTED with reason + rejected_timestamp).

### Validation Rules
- **Machines:** machine_id, machine_name, factory_id not empty; valid installation_date; ideal_units_per_hour >= 0; unique machine_id.
- **Production:** production_id, machine_id not empty; valid production_date/timestamps; non-negative units/time; production_end > production_start; unique production_id.
- **Quality Inspections:** inspection_id, production_id not empty; valid inspection_date; inspected_units > 0; defective_units <= inspected_units; inspected_units = defective_units + good_units; unique inspection_id.
- **Machine Downtime:** downtime_id, machine_id not empty; valid timestamps; non-negative duration.

## Reconciliation
Bronze records = Valid records + Rejected records