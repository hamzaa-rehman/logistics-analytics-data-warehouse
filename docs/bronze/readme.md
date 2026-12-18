# Bronze Layer — Logistics Analytics Data Warehouse

## 1. Overview

The Bronze layer is the initial ingestion layer of the Logistics Analytics Data Warehouse. Its primary responsibility is to store raw data from the source CSV files while preserving the original textual values without applying data cleaning, standardization, or business transformations.

It provides a foundation for subsequent processing in the Silver and Gold layers and maintains a raw representation of the source data for traceability, validation, and investigation.

### Project scope

| Metric | Result |
|---|---:|
| Source tables | 14 |
| Total records loaded | 549,706 |
| Total columns | 150 |
| Bronze columns stored as | VARCHAR |
| Loading strategy | Full refresh |

**Source dataset:** Yogape Rodriguez, [Logistics Operations Database](https://www.kaggle.com/datasets/yogape/logistics-operations-database) (Kaggle, 2025).

The 14 source CSV files are stored in [`datasets/logistics_operations_database/`](../../datasets/logistics_operations_database/). The metadata file used to populate `bronze.profiling_config` is [`bronze_profiling_config.csv`](../../datasets/profiling_config/bronze_profiling_config.csv). See the [datasets README](../../datasets/README.md) for the source-file mapping, configuration fields, and import guidance.

## 2. Data Warehouse Architecture

The project follows the Medallion Architecture, separating source ingestion, structural transformation, and business-focused analytical modelling into three layers. The Draw.io source and PNG are retained as a high-level visual reference; the layer documentation and linked Gold and Power BI guides are the source of truth for current implementation status and reporting scope.

![Logistics Analytics Data Warehouse architecture](../diagrams/Architecture_Diagram.png)

[Open the editable Draw.io architecture source](../diagrams/Architecture_Diagram.drawio).

The Gold layer exposes **eight business-focused reporting views**, providing reusable datasets for revenue, delivery, fleet, customer, fuel cost, maintenance, safety, and truck cost-efficiency analysis.

Each layer has a distinct responsibility:

- **Bronze:** Ingests and preserves the source data in its raw VARCHAR representation. It does not apply cleaning, typing, or business rules.
- **Silver:** Converts source values to approved data types, applies targeted trimming and blank-to-NULL handling, implements approved column mappings, and enforces relational integrity while preserving source grain.
- **Gold:** The implemented dimensional layer organizes validated Silver entities into seven dimensions and six fact tables. The full-refresh load procedure and eight Gold reporting views are implemented and validated.
- **BI / Reporting:** The completed Power BI project consumes the Gold reporting layer through a semantic model and a five-page report. Its setup and validation requirements are documented separately in [`power-bi/README.md`](../../power-bi/README.md).

Bronze and Silver have been implemented and validated within their documented scopes. The Gold dimensional model, full-refresh loading procedure, and eight reporting views have also been implemented and validated. The Power BI semantic model and five-page report are now included in the repository. SQL-layer validation and Power BI report validation remain separate gates; see the [Power BI documentation](../../power-bi/README.md) for the report scope and environment-specific refresh requirements.

## 3. Source Data Inventory

The Bronze layer contains 14 source tables.

| Source table | Loaded rows |
|---|---:|
| CUSTOMERS | 200 |
| DRIVERS | 150 |
| TRUCKS | 120 |
| TRAILERS | 180 |
| FACILITIES | 50 |
| ROUTES | 58 |
| LOADS | 85,410 |
| TRIPS | 85,410 |
| FUEL_PURCHASES | 196,442 |
| MAINTENANCE_RECORDS | 2,920 |
| DELIVERY_EVENTS | 170,820 |
| SAFETY_INCIDENTS | 170 |
| DRIVER_MONTHLY_METRICS | 4,464 |
| TRUCK_UTILIZATION_METRICS | 3,312 |
| **Total** | **549,706** |

## 4. Bronze Design Decisions

### 4.1 Raw data preservation

All Bronze columns are defined as VARCHAR to retain ingested source values in textual form and avoid premature data type conversions.

For example:

- A date value such as `unknown` may cause an error if directly converted into a `DATE`.
- An identifier such as `001` may lose its leading zeros if converted into an `INT`.

Appropriate data type conversions and validation are therefore handled in the Silver layer.

### 4.2 No data cleaning or business transformations

The Bronze layer does not intentionally:

- Replace or impute NULL values.
- Remove duplicate records.
- Standardize text values.
- Convert source columns into business-specific data types.
- Apply business rules or calculations.

Its purpose is to retain the raw source representation for downstream processing.

### 4.3 Full refresh loading strategy

The Bronze loading procedure uses a full refresh approach.

For each source file, the corresponding Bronze table is truncated using `TRUNCATE TABLE`, followed by a `BULK INSERT` of the source file's contents.

This prevents records from accumulating across repeated executions and allows each table to be reloaded from the current source file.

## 5. Bronze Loading Process

The Bronze ingestion process consists of the following steps:

1. Create the database and Bronze schema (the DDL script creates the schema if it does not exist).
2. Execute `ddl_bronze.sql` to create the 14 raw tables. **Warning:** this script drops and recreates existing Bronze tables.
3. Make all 14 source CSV files accessible to SQL Server.
4. Execute `load_bronze.sql`. It creates or updates the stored procedure and then automatically executes it using the folder path currently written at the end of the script (`/var/opt/mssql/logistics/`). Before running it, confirm that this path exists and is accessible from SQL Server. If your path differs, update the execution statement in the script.
5. Validate the loaded tables and profile their contents.

The procedure performs a full refresh by truncating and reloading the mapped tables one by one. It does not wrap all 14 table loads in a single transaction. If execution fails partway through, some tables may already have been refreshed while others may remain unchanged or partially loaded.

### Loading procedure

The script `load_bronze.sql` creates or updates the stored procedure `bronze.load_bronze` and then executes it automatically. The execution statement at the end currently uses `/var/opt/mssql/logistics/`. This is the path inside the SQL Server Docker container used when the procedure was originally run. Confirm or edit this path before executing the script.

Example execution:

```sql
USE LogisticsAnalytics;


EXEC bronze.load_bronze
    @DataFolder = N'/var/opt/mssql/logistics/';

```

The directory must be accessible to the SQL Server environment, and the SQL Server service must have the required file-access permissions.

## 6. Bronze Repository Structure

The following tree shows the repository assets used by or documenting the Bronze layer, including its source CSV files, profiling configuration, inventory workbook, SQL scripts, and validation documentation.

```text
Bronze Layer
├── datasets/
│   ├── README.md
│   ├── logistics_operations_database/
│   │   ├── customers.csv
│   │   ├── delivery_events.csv
│   │   ├── driver_monthly_metrics.csv
│   │   ├── drivers.csv
│   │   ├── facilities.csv
│   │   ├── fuel_purchases.csv
│   │   ├── loads.csv
│   │   ├── maintenance_records.csv
│   │   ├── routes.csv
│   │   ├── safety_incidents.csv
│   │   ├── trailers.csv
│   │   ├── trips.csv
│   │   ├── truck_utilization_metrics.csv
│   │   └── trucks.csv
│   └── profiling_config/
│       └── bronze_profiling_config.csv
├── docs/
│   ├── data_inventory/
│   │   └── Logistics_Data_Inventory_Bronze.xlsx
│   └── bronze/
│       ├── readme.md
│       ├── numeric_profiling.md
│       ├── date_datetime_profiling.md
│       ├── category_profiling.md
│       ├── identifier_profiling.md
│       ├── text_profiling.md
│       └── investigations/
│           ├── geographic_consistency_investigation.md
│           ├── detention_minutes_investigation.md
│           ├── on_time_delivery_rate_investigation.md
│           ├── on_time_flag_investigation.md
│           ├── safety_incident_financials_investigation.md
│           └── truck_utilization_maintenance_investigation.md
├── scripts/
│   └── bronze/
│       ├── ddl_bronze.sql
│       ├── load_bronze.sql
│       ├── profile_bronze.sql
│       ├── profiling_config.sql
│       ├── profile_numeric.sql
│       ├── profile_date_datetime.sql
│       ├── profile_category.sql
│       ├── profile_identifier.sql
│       ├── profile_text_columns.sql
│       └── investigations/
│           ├── investigate_detention_minutes.sql
│           ├── investigate_on_time_delivery_rate.sql
│           ├── investigate_on_time_flag.sql
│           ├── investigate_safety_incident_financials.sql
│           ├── investigate_truck_utilization_maintenance.sql
│           ├── investigate_utilization_rate.sql
│           ├── investigate_january_2025_timestamps.sql
│           ├── investigate_geographic_consistency.sql
│           └── investigate_identifier_integrity.sql
└── tests/
    └── validate_bronze.sql
```

| File | Responsibility |
|---|---|
| [`ddl_bronze.sql`](../../scripts/bronze/ddl_bronze.sql) | Creates the Bronze schema and raw tables. |
| [`load_bronze.sql`](../../scripts/bronze/load_bronze.sql) | Defines the stored procedure responsible for loading source CSV files. |
| [`profiling_config.sql`](../../scripts/bronze/profiling_config.sql) | Creates and validates the metadata table that assigns a profiling category to each Bronze column. The 150 configuration rows are imported separately. |
| [`profile_bronze.sql`](../../scripts/bronze/profile_bronze.sql) | Dynamically profiles Bronze columns for NULL, empty-string, and whitespace-only values. |
| [`profile_numeric.sql`](../../scripts/bronze/profile_numeric.sql) | Uses the profiling configuration to dynamically calculate numeric profiling metrics across configured Bronze columns. |
| [`profile_date_datetime.sql`](../../scripts/bronze/profile_date_datetime.sql) | Uses the profiling configuration to dynamically calculate DATE and DATETIME profiling metrics across configured Bronze columns. |
| [`profile_category.sql`](../../scripts/bronze/profile_category.sql) | Uses the profiling configuration to dynamically calculate category counts, frequencies, percentages, case-sensitive distinct counts, and ordinary boundary-space checks. |
| [`profile_identifier.sql`](../../scripts/bronze/profile_identifier.sql) | Uses the profiling configuration to dynamically calculate row, NULL, distinct, and duplicate counts for all configured identifier columns. |
| [`profile_text_columns.sql`](../../scripts/bronze/profile_text_columns.sql) | Uses the profiling configuration to dynamically calculate completeness, distinct-value, and text-length metrics for configured TEXT columns, plus selected descriptive-value frequency distributions. |
| [`investigations/investigate_identifier_integrity.sql`](../../scripts/bronze/investigations/investigate_identifier_integrity.sql) | Contains candidate-key, foreign-key orphan, business-identifier, trailer-number, and composite-key integrity checks. |
| [`investigations/investigate_january_2025_timestamps.sql`](../../scripts/bronze/investigations/investigate_january_2025_timestamps.sql) | Contains the January 2025 delivery-event and fuel-purchase timestamp investigation, including trip timelines and truck/driver association checks. |
| [`investigations/investigate_geographic_consistency.sql`](../../scripts/bronze/investigations/investigate_geographic_consistency.sql) | Contains internal city/state consistency checks and cross-table comparison for fuel purchases and safety incidents. |
| [`investigations/investigate_utilization_rate.sql`](../../scripts/bronze/investigations/investigate_utilization_rate.sql) | Contains the investigation queries used to verify the business meaning of the source `utilization_rate` field. |
| [`investigations/investigate_detention_minutes.sql`](../../scripts/bronze/investigations/investigate_detention_minutes.sql) | Contains the exploratory queries used to examine `detention_minutes` by value, event type, facility, on-time flag, and schedule-deviation band. |
| [`investigations/investigate_on_time_flag.sql`](../../scripts/bronze/investigations/investigate_on_time_flag.sql) | Contains the executed timestamp comparisons, mismatch analysis, boundary inspection, and full-record validation for the source `on_time_flag`. |
| [`investigations/investigate_safety_incident_financials.sql`](../../scripts/bronze/investigations/investigate_safety_incident_financials.sql) | Contains the investigation queries for zero-value patterns, incident categories and flags, positive damage amounts, and the relationship among the three financial fields. |
| [`investigations/investigate_truck_utilization_maintenance.sql`](../../scripts/bronze/investigations/investigate_truck_utilization_maintenance.sql) | Contains the truck-month analysis and reconciliation of maintenance event counts, costs, and downtime against detailed maintenance records. |
| [`investigations/investigate_on_time_delivery_rate.sql`](../../scripts/bronze/investigations/investigate_on_time_delivery_rate.sql) | Contains the driver-level zero-value investigation, monthly event-based rate recalculation, rounding/truncation comparisons, and full-dataset reconciliation. |
| [`numeric_profiling.md`](numeric_profiling.md) | Documents the numeric profiling methodology, results, completed investigations, analytical decisions, and unresolved source-context limitations. |
| [`date_datetime_profiling.md`](date_datetime_profiling.md) | Documents the metadata-driven DATE and DATETIME profiling methodology, all 15 column-level results, January 2025 timestamp investigation findings, Silver-layer recommendations, and limitations. |
| [`category_profiling.md`](category_profiling.md) | Documents the metadata-driven CATEGORY profiling methodology, all 39 column-level distinct counts, selected frequency observations, findings, and limitations. |
| [`identifier_profiling.md`](identifier_profiling.md) | Documents the 36 configured identifier columns, candidate-key results, 18 relationship checks, business-identifier findings, and composite-key assessments. |
| [`text_profiling.md`](text_profiling.md) | Documents the seven configured TEXT columns, completeness and length metrics, selected value frequencies, findings, Silver-layer considerations, and profiling limitations. |
| [`investigations/geographic_consistency_investigation.md`](investigations/geographic_consistency_investigation.md) | Documents within-source city/state consistency checks and comparison of fuel purchases and safety incidents against an internal reference mapping. |
| [`investigations/on_time_flag_investigation.md`](investigations/on_time_flag_investigation.md) | Documents the investigation methodology and the validated ±120-minute tolerance rule for `delivery_events.on_time_flag`. |
| [`investigations/safety_incident_financials_investigation.md`](investigations/safety_incident_financials_investigation.md) | Documents the zero-value patterns, incident-level comparisons, financial-field reconciliation, findings, and limitations for safety incident costs and claims. |
| [`investigations/truck_utilization_maintenance_investigation.md`](investigations/truck_utilization_maintenance_investigation.md) | Documents the zero-value investigation and full truck-month reconciliation of maintenance metrics against detailed maintenance records. |
| [`investigations/on_time_delivery_rate_investigation.md`](investigations/on_time_delivery_rate_investigation.md) | Documents the zero-rate investigation and reconciliation of all 4,464 monthly driver metrics against underlying Delivery events. |
| [`investigations/detention_minutes_investigation.md`](investigations/detention_minutes_investigation.md) | Documents detention distribution, Pickup/Delivery comparisons, schedule-deviation analysis, findings, and the unresolved business definition. |
| [`validate_bronze.sql`](../../tests/validate_bronze.sql) | Checks Bronze table existence, expected row counts, column counts, and data types. |

## 7. Bronze Validation Results

Structural validation and data profiling were performed after ingestion.

### 7.1 Structural validation

| Validation check | Result |
|---|---|
| Expected Bronze tables | 14 |
| Tables found | 14 |
| Total loaded records | 549,706 |
| Total columns | 150 |
| Non-VARCHAR columns | 0 |
| Initial technical validation | 14/14 passed |

The initial validation confirmed that all expected tables existed and met the tested row-count, column-count, and data-type requirements.

CSV column names and their order were also checked against the corresponding Bronze table definitions.

### 7.2 Column-level data profiling

All 150 columns across the 14 Bronze tables were profiled for:

- NULL values.
- Empty strings.
- Whitespace-only values.

**Profiling summary**

| Finding | Count |
|---|---:|
| Total NULL values | 13,060 |
| Columns containing NULLs | 8 |
| Empty strings | 0 |
| Whitespace-only values detected | 0 |

### 7.3 NULL findings

NULL values were identified in the following columns:

| Table | Column | NULL count |
|---|---|---:|
| drivers | termination_date | 124 |
| fuel_purchases | driver_id | 3,988 |
| fuel_purchases | truck_id | 3,880 |
| safety_incidents | driver_id | 1 |
| safety_incidents | truck_id | 1 |
| trips | driver_id | 1,714 |
| trips | trailer_id | 1,680 |
| trips | truck_id | 1,672 |
| **Total** | | **13,060** |

These findings were investigated rather than automatically treated as errors.

NULL values can have different meanings depending on the business context. For example, a missing termination date may be consistent with an active driver, while a missing driver or truck reference requires further investigation.

The Bronze layer preserves these values. Decisions about their treatment belong in the Silver layer.

**Profiling note:** The whitespace check used `LTRIM`, `RTRIM`, and `DATALENGTH` to detect ordinary space-only values. It does not guarantee detection of every possible Unicode whitespace character.

### 7.4 Numeric profiling

A second, metadata-driven profiling process was performed for the 53 columns classified as `NUMERIC` in `bronze.profiling_config`.

The reusable [`profile_numeric.sql`](../../scripts/bronze/profile_numeric.sql) script generates a profiling query for each configured numeric column, combines the queries using `STRING_AGG()` and `UNION ALL`, and executes the consolidated SQL using `sp_executesql`. Numeric conversion is attempted with `TRY_CONVERT(DECIMAL(18,4), ...)`; this is used for profiling and does not modify the original VARCHAR values in Bronze.

**Summary of numeric profiling results**

| Finding | Result |
|---|---:|
| Numeric columns profiled | 53 |
| NULL values across numeric columns | 0 |
| Values not convertible to DECIMAL(18,4) | 0 |
| Columns containing negative values | 1 |
| Negative value occurrences | 50 |
| Columns containing zero values | 9 |
| Total zero occurrences | 59,924 |

The 59,924 figure counts zero occurrences across columns, not distinct records. One record may contain zero values in more than one profiled column.

**Important observations**

- All 53 configured numeric columns were convertible to the selected profiling type, with no NULLs or conversion failures found.
- All 50 longitude values in `facilities.longitude` were negative. Negative longitude can be geographically valid; coordinate consistency still requires investigation.
- `trailers.length_feet` was 53 for all 180 trailers. This constant value requires business-context review.
- Several operational and financial columns contain zero values. These are observations to investigate, not automatic data-quality errors.
- The source `truck_utilization_metrics.utilization_rate` was checked against `trips_completed / calendar days in the month`. The previously completed validation matched all 3,312 records with zero mismatches. The field therefore represents average trips per calendar day, not a utilization percentage.

The full column-level results, methodology, completed investigations, analytical decisions, and source-context limitations are documented in [Numeric Data Profiling](numeric_profiling.md).

The profiling configuration setup is documented in [`profiling_config.sql`](../../scripts/bronze/profiling_config.sql). Its table definition is created by the script; the 150 column-classification rows are imported separately from the project configuration CSV.

### 7.5 Identifier profiling and integrity

The 36 columns classified as `IDENTIFIER` were assessed through candidate-key, foreign-key, business-identifier, and composite-key checks.

| Check | Observed result |
|---|---:|
| Configured identifier columns | 36 |
| Candidate primary identifiers tested | 12 |
| Candidate identifiers with NULLs or duplicates | 0 |
| Unique child-to-parent relationships tested | 18 |
| Orphan references | 0 |
| Business identifiers assessed | 6 |
| Repeated trailer numbers | 4 values, each appearing twice |
| Driver-month duplicate combinations | 0 |
| Truck-month duplicate combinations | 0 |

All 12 candidate identifiers had no NULLs or duplicates in the observed extract. All 18 tested relationships had zero orphan references; some child foreign-key columns contained NULLs, which are reported separately and are not automatically treated as errors.

Four trailer numbers (2791, 6620, 7703, and 9796) each appeared twice across different trailer IDs and VINs. The extract does not establish whether this reflects legitimate reuse or a source issue. Fuel-card numbers also repeat across purchase records and should not be assumed unique.

The reusable identifier profile and targeted integrity checks are documented in [Identifier Profiling](identifier_profiling.md).

### 7.6 TEXT profiling

The seven columns classified as `TEXT` were profiled for row counts, NULLs, empty strings, whitespace-only values, distinct values, and text lengths.

| Check | Result |
|---|---:|
| Configured TEXT columns | 7 |
| Tables represented | 5 |
| Rows profiled across the seven columns | 3,690 |
| NULL values | 0 |
| Empty strings | 0 |
| Whitespace-only values detected | 0 |

Selected frequency distributions were reviewed for facility operating hours, maintenance service descriptions, and safety incident descriptions. These distributions revealed repeatable descriptive patterns but do not establish source-system business rules.

The Bronze layer retains the original text. Potential derived attributes for maintenance classification and incident severity/context are considerations for Silver only, subject to validation.

The methodology, column-level results, frequency observations, and limitations are documented in [TEXT Profiling](text_profiling.md).


## 8. Known Limitations

The current Bronze implementation has the following limitations:

1. **Hardcoded file mapping:** Source files and their corresponding Bronze tables are explicitly defined in the loading procedure. Changes to file names or mappings require manual updates.

2. **Column-order dependency:** `BULK INSERT` loads data by column position rather than matching CSV header names. A change in source column order can result in loading errors or incorrectly mapped values.

3. **Partial loading risk:** The procedure does not use a single transaction across all 14 tables. If execution fails partway through, previously processed tables may already contain refreshed data, while the table being processed may be empty or partially loaded, depending on where the failure occurs. Subsequent tables may remain unchanged.

4. **Full refresh strategy:** Existing table contents are removed before reloading. The process is not an incremental loading implementation.

5. **Source-file dependency:** Missing, inaccessible, or incorrectly formatted CSV files can interrupt the ingestion process.

These limitations should be considered when maintaining or extending the ingestion pipeline.

## 9. Execution Prerequisites

Before running the Bronze ingestion process, ensure that:

- SQL Server is available and the `LogisticsAnalytics` database exists.
- The Bronze schema and all 14 raw tables have been created using [`ddl_bronze.sql`](../../scripts/bronze/ddl_bronze.sql).
- All 14 source CSV files are available from [`datasets/logistics_operations_database/`](../../datasets/logistics_operations_database/) and have been copied to a directory accessible to SQL Server.
- The profiling metadata CSV is available at [`datasets/profiling_config/bronze_profiling_config.csv`](../../datasets/profiling_config/bronze_profiling_config.csv).
- SQL Server can access the source-file directory and has the necessary permissions.
- The loading procedure has been created using [`load_bronze.sql`](../../scripts/bronze/load_bronze.sql).
- The profiling configuration table has been created using [`profiling_config.sql`](../../scripts/bronze/profiling_config.sql), and the 150 column-classification rows have been imported.
- CSV column names and column order match the corresponding Bronze table definitions.

### Recommended execution order

1. Execute [`ddl_bronze.sql`](../../scripts/bronze/ddl_bronze.sql).
2. Execute [`load_bronze.sql`](../../scripts/bronze/load_bronze.sql).
3. Place the CSV files in a SQL Server-accessible directory.
4. Execute `bronze.load_bronze` with the appropriate directory path.
5. Execute [`validate_bronze.sql`](../../tests/validate_bronze.sql).
6. Execute [`profile_bronze.sql`](../../scripts/bronze/profile_bronze.sql) for NULL, empty-string, and whitespace-only profiling.
7. Execute [`profiling_config.sql`](../../scripts/bronze/profiling_config.sql) to create and validate the profiling configuration table, then import the 150 rows from [`bronze_profiling_config.csv`](../../datasets/profiling_config/bronze_profiling_config.csv) if they have not already been imported.
8. Execute [`profile_numeric.sql`](../../scripts/bronze/profile_numeric.sql) for metadata-driven numeric profiling.
9. Execute [`profile_date_datetime.sql`](../../scripts/bronze/profile_date_datetime.sql) for DATE and DATETIME profiling.
10. Execute [`profile_category.sql`](../../scripts/bronze/profile_category.sql) for CATEGORY profiling.
11. Execute [`profile_identifier.sql`](../../scripts/bronze/profile_identifier.sql) for all 36 configured identifier columns.
12. Execute [`profile_text_columns.sql`](../../scripts/bronze/profile_text_columns.sql) for all 7 configured TEXT columns and selected descriptive-value frequencies.
13. Execute [`investigate_identifier_integrity.sql`](../../scripts/bronze/investigations/investigate_identifier_integrity.sql) for candidate keys, FK integrity, business identifiers, and composite keys.
14. Use the relevant scripts under `scripts/bronze/investigations/` to investigate flagged findings.
15. Review and document validation and profiling findings in the corresponding project documentation.

## 10. Downstream Layer Handoff

Bronze ingestion, validation, and profiling provide the raw-data foundation for the downstream warehouse. The Silver layer has been implemented with typed tables, a transactional loading procedure, and structural and relationship validation. The Gold dimensional model, full-refresh loading procedure, and eight reporting views have also been implemented and validated. The Power BI semantic model and five-page report are included in [`power-bi/`](../../power-bi/). Their environment-specific connection and refresh requirements are documented separately; this does not extend the SQL validation evidence recorded for Bronze, Silver, and Gold.

The raw Bronze data remains available as the reference point for downstream transformations and data-quality investigations. See the [Silver layer documentation](../silver/readme.md), [Gold layer validation record](../gold/gold_validation.md), and [Gold Reporting Views documentation](../gold/gold_reporting_views.md) for the current downstream implementation status.
