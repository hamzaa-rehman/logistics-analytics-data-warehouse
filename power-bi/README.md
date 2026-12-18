# Power BI Report Project

## 1. Overview

The **Logistics Project Dashboard** is the Power BI reporting layer for the SQL Server logistics analytics warehouse. It is maintained as a Power BI Project (PBIP), which stores the report definition and semantic model as version-controlled project files.

The report consumes the curated Gold reporting layer. Its purpose is to make operational activity, delivery service, fleet and cost patterns, safety and maintenance activity, and customer revenue easier to explore.

This is a portfolio project built from the repository's supplied Logistics Operations Database dataset. It is not a live operational dashboard for a named logistics company.

## 2. Project structure

The project entry point and component folders are:

```text
power-bi/
├── Logistics Project Dashboard.pbip
├── Logistics Project Dashboard.Report/
├── Logistics Project Dashboard.SemanticModel/
├── screenshots/
└── README.md
```

- **`Logistics Project Dashboard.pbip`** is the project entry point.
- **`Logistics Project Dashboard.Report/`** contains the five report pages, page metadata, visual definitions, report theme resources, and the report-to-semantic-model reference.
- **`Logistics Project Dashboard.SemanticModel/`** contains the semantic model definition, TMDL table and relationship definitions, and model metadata.
- **`screenshots/`** is reserved for reviewed report captures. Screenshots will be added after the final images are selected.

Keep the PBIP file and both component folders together. Do not rename or move one component independently unless the PBIP references are updated accordingly.

## 3. Report pages

The page names below are taken from the committed report definition.

| Page | Purpose |
|---|---|
| **Executive Overview** | High-level view of key logistics performance indicators and report-wide exploration. |
| **Fleet & Cost** | Analysis of fleet activity, fuel purchasing, and recorded truck-level cost measures. |
| **Safety & Maintenance** | Review of safety incidents, maintenance activity, recorded costs, and downtime. |
| **Delivery Performance** | Analysis of delivery outcomes, on-time performance, and detention. |
| **Customer & Revenue** | Customer activity and reported load-revenue analysis. |

The report uses a 1920 × 1080 page canvas. Page display settings differ by page and are retained in the Power BI report definition.

## 4. Semantic model inputs

The committed semantic model references the following Gold reporting views:

| Gold reporting view | Reporting subject |
|---|---|
| `vw_revenue_performance` | Load revenue and related load-level measures |
| `vw_delivery_performance` | Pickup and delivery event performance |
| `vw_fleet_performance` | Trip activity and fleet performance |
| `vw_customer_performance` | Customer-level activity and reported revenue |
| `vw_fuel_cost_analysis` | Fuel purchase activity and recorded purchase cost |
| `vw_maintenance_performance` | Maintenance activity, recorded cost, and downtime |
| `vw_safety_performance` | Safety incident attributes and measures |
| `vw_truck_cost_efficiency` | Truck-level comparison of independently aggregated trip, fuel-purchase, and maintenance measures |

The model also references these Gold dimensions:

- `dim_customer`
- `dim_date`
- `dim_driver`
- `dim_facility`
- `dim_route`
- `dim_trailer`
- `dim_truck`

The TMDL definitions under `Logistics Project Dashboard.SemanticModel/definition/` are the source of truth for the model's table and relationship configuration. Review those definitions before changing model relationships or assuming a particular filter direction. Power BI-generated local date tables are also present in the project.

## 5. Prerequisites

To open and refresh this project in another environment, you need:

1. A compatible version of **Power BI Desktop** that supports opening PBIP projects.
2. A SQL Server instance with the repository's `DataWarehouse` database built and populated.
3. The eight Gold reporting views and seven Gold dimensions created in that database.
4. Network and database permissions that allow Power BI Desktop to connect to the SQL Server instance.
5. Appropriate credentials and privacy-level settings for the data source.

The PBIP project stores report and semantic-model definitions. It does **not** include a portable copy of the SQL Server database, a shared hosted database, or a guaranteed refreshable data cache.

## 6. Open and configure the project

1. Clone or download the repository, preserving the folder structure.
2. Open `Logistics Project Dashboard.pbip` in Power BI Desktop.
3. If Power BI prompts for a data-source connection, configure it for the SQL Server instance hosting the project's `DataWarehouse` database.
4. Update server and database values to match the environment where the warehouse was created. Do not assume the original developer's local server name is available on another machine.
5. Sign in or provide database credentials if required.
6. Apply the appropriate privacy-level settings for the data source.
7. Refresh the model and resolve any connection or permission errors before interpreting the visuals.

For the original development environment, the SQL Server connection was configured locally. A local server name such as `localhost\SQLEXPRESS` is environment-specific and must not be treated as a shared endpoint.

## 7. Reporting definitions and analytical safeguards

The report should preserve the approved definitions documented in the Gold reporting layer:

- On-time delivery rate uses Delivery events only; Pickup events are not included in its denominator.
- Trip fuel consumed and fuel purchased are different measures and must not be substituted for one another.
- Recorded fuel and maintenance costs use their source `total_cost` values as defined in the Gold views.
- Source currency is not confirmed. Financial values must not be labelled with AED, USD, or another currency without authoritative evidence.
- The truck cost-efficiency view aggregates trips, fuel purchases, and maintenance independently before combining them at truck grain. Do not replace this with a raw fact-to-fact join.
- Missing truck, driver, or trailer assignments remain unknown or unassigned; they must not be silently treated as zero activity or fabricated assignments.
- January 2025 delivery and fuel activity is partial and must not be compared with complete months or years as if it were a full period.
- A descriptive association is not evidence of causation. Dashboard commentary must not imply that detention causes late deliveries or that observed safety changes have a proven cause.
- The dataset does not support a verified fleet-utilisation percentage, confirmed profitability, or a verified customer-acquisition date.

For the complete view grains, joins, KPI rules, and limitations, see [Gold Reporting Views](../docs/gold/gold_reporting_views.md) and the [Gold KPI Investigations](../docs/gold/gold_kpi_investigations.md).

## 8. Report-level validation checklist

The SQL validation results in the Gold documentation do not automatically validate the Power BI semantic model or report. After connecting and refreshing the project in a target environment, validate the following separately:

- [ ] The report opens without missing-file or unsupported-project errors.
- [ ] The semantic model connects to the intended SQL Server database.
- [ ] All required Gold views and dimensions refresh successfully.
- [ ] Model relationships have the intended cardinality and filter direction.
- [ ] DAX measures match the approved KPI definitions and use the correct fact grain.
- [ ] Key totals reconcile to the corresponding Gold reporting views.
- [ ] Slicers and cross-filter interactions produce expected results.
- [ ] Drillthrough and page navigation work where configured.
- [ ] Unknown and unassigned records are handled consistently.
- [ ] Partial January 2025 activity is clearly qualified.
- [ ] No financial amount is presented with an unverified currency.
- [ ] Screenshots represent the same report version as the committed PBIP project.

Record any unresolved issues before describing the report as validated in a new environment.

## 9. Screenshots

Reviewed screenshots will be stored in this directory and embedded here once the final captures are available.

Suggested capture set:

| Suggested file name | Capture |
|---|---|
| `01-executive-overview.png` | Full Executive Overview page |
| `02-fleet-and-cost.png` | Fleet & Cost page |
| `03-safety-and-maintenance.png` | Safety & Maintenance page |
| `04-delivery-performance.png` | Delivery Performance page |
| `05-customer-and-revenue.png` | Customer & Revenue page |

Use clear, full-page captures with readable labels. Remove any personal information, connection details, credentials, or unrelated desktop content before committing screenshots.

## 10. Related documentation

- [Project overview](../README.md)
- [Gold reporting view definitions and KPI rules](../docs/gold/gold_reporting_views.md)
- [Gold data dictionary](../docs/gold/gold_data_dictionary.md)
- [Gold validation evidence](../docs/gold/gold_validation.md)
- [Gold KPI investigations and limitations](../docs/gold/gold_kpi_investigations.md)
- [Gold SQL view scripts](../scripts/gold/views/)
