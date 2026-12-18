# Power BI — Logistics Project Dashboard

## Overview

This folder contains the Power BI Project (PBIP) source for the Logistics Project Dashboard. The project is stored in source-control-friendly report and semantic-model definition folders rather than as a single binary PBIX file.

Open the project using:

- `Logistics Project Dashboard.pbip`
- `Logistics Project Dashboard.Report/`
- `Logistics Project Dashboard.SemanticModel/`

Keep these three project components together in the same directory. Do not rename or separate the report and semantic-model folders from the PBIP entry-point file.

## Report pages

The report contains five pages, in report navigation order:

| Page | Focus |
|---|---|
| Executive Overview | High-level operational and business performance overview |
| Fleet & Cost | Fleet activity and recorded cost analysis |
| Safety & Maintenance | Safety incidents and maintenance activity |
| Delivery Performance | Delivery-event performance and detention analysis |
| Customer & Revenue | Customer activity and reported revenue analysis |

The report definition is maintained under `Logistics Project Dashboard.Report/definition/`.

## Semantic model

The semantic model uses the Gold reporting layer and Gold dimensions from the SQL Server warehouse.

The project definition includes these eight reporting views:

- `gold.vw_customer_performance`
- `gold.vw_delivery_performance`
- `gold.vw_fleet_performance`
- `gold.vw_fuel_cost_analysis`
- `gold.vw_maintenance_performance`
- `gold.vw_revenue_performance`
- `gold.vw_safety_performance`
- `gold.vw_truck_cost_efficiency`

It also includes the seven Gold dimensions:

- `gold.dim_customer`
- `gold.dim_date`
- `gold.dim_driver`
- `gold.dim_facility`
- `gold.dim_route`
- `gold.dim_trailer`
- `gold.dim_truck`

The model definitions, measures, table metadata, and relationships are stored in `Logistics Project Dashboard.SemanticModel/definition/`.

### Important KPI distinction

The semantic model contains two different on-time measures:

- **On-Time Delivery Rate** uses the additive delivery-only numerator and denominator supplied by the Gold delivery reporting view. This is the approved delivery KPI: on-time Delivery events divided by all Delivery events.
- **On-Time Event Rate** counts rows with `on_time_flag = TRUE()` across all rows in the event-level view, divided by all rows in that view. Because the view grain is one row per event and includes both pickup and delivery events, this is an all-event measure, not the delivery-only KPI.

Do not label or use **On-Time Event Rate** as the On-Time Delivery Rate. Use the delivery-only measure when reporting delivery punctuality. If the all-event measure is not intentionally used in the report, consider removing it from the model after confirming that no visual depends on it.

## Open and refresh the project

1. Use a compatible version of Power BI Desktop on Windows.
2. Clone or download the repository, preserving the complete `power-bi/` directory structure.
3. Open `Logistics Project Dashboard.pbip` in Power BI Desktop.
4. When prompted, configure the SQL Server data source to point to a SQL Server instance that contains this project's `DataWarehouse` database and the required `gold` schema.
5. Confirm that the SQL Server instance is reachable from the machine running Power BI Desktop and that the signed-in database account has permission to read the required Gold tables and views.
6. Refresh the model and resolve any environment-specific connection or credential prompts.
7. Review report totals and filter behaviour after refresh before relying on the displayed results.

The committed semantic-model definitions contain a development-environment SQL Server source reference. That reference is not a portable connection for other users. Configure the data source for your own SQL Server environment rather than expecting the project to connect automatically.

## Validation boundary

The SQL validation evidence for Bronze, Silver, Gold, and the eight Gold reporting views is documented separately in:

- [Gold validation and reconciliation](../docs/gold/gold_validation.md)
- [Gold reporting view specifications](../docs/gold/gold_reporting_views.md)
- [Gold data dictionary](../docs/gold/gold_data_dictionary.md)

Those SQL checks do not, by themselves, validate the Power BI layer. After configuring and refreshing the model, separately verify:

- Semantic-model relationships and filter direction
- DAX measure definitions against the approved KPI rules
- Visual totals against the corresponding Gold reporting views
- Slicer and cross-visual interaction behaviour
- NULL and unassigned-entity treatment
- The handling and labelling of partial January 2025 activity

Do not interpret recorded financial amounts as AED, USD, or another currency. The source dataset does not establish a currency. Likewise, descriptive cost comparisons are not verified profitability measures or confirmed operating cost per mile.

## Dashboard screenshots

The repository includes screenshots of all five report pages. These are static previews of the committed PBIP report; interactive filtering and drill-through require opening the project in Power BI Desktop.

### Executive Overview

![Executive Overview dashboard](Screenshots/Executive%20Overview.png)

### Fleet & Cost

![Fleet and Cost dashboard](Screenshots/Fleet%20%26%20Cost.png)

### Safety & Maintenance

![Safety and Maintenance dashboard](Screenshots/Safety%20%26%20Maintenance.png)

### Delivery Performance

![Delivery Performance dashboard](Screenshots/Delivery%20Performance.png)

### Customer & Revenue

![Customer and Revenue dashboard](Screenshots/Customer%20Revenue.png)

The screenshots are provided for visual review. To interact with the report, open the PBIP project using the instructions above.

## Project files

```text
power-bi/
├── Logistics Project Dashboard.pbip
├── Logistics Project Dashboard.Report/
├── Logistics Project Dashboard.SemanticModel/
└── README.md
```

The `.gitignore` file at the repository root excludes Power BI local settings and cache files, as well as operating-system metadata. Local cache and settings files are not required to version the report and semantic-model definitions.
