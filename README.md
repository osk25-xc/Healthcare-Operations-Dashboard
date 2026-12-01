# Healthcare Operations and Patient Flow Analysis

## Project overview
This Power BI project analyzes healthcare operations and patient flow analysis using a documented synthetic practice dataset. It is designed to demonstrate data preparation, data modelling, DAX measures, business-focused visuals, and insight communication.

> **Data note:** The included CSV contains generated synthetic practice records for portfolio demonstration. It is not real company, customer, patient, banking, or operational data. Do not present its results as actual business performance.

## Repository structure
- `Dataset/healthcare_operations_dataset.csv` — source data for Power BI
- `PowerBI/` — save the completed Power BI Desktop report here as `Healthcare-Operations-Dashboard.pbix`
- `README.md` — project documentation and build guide

## Dataset
- 48 monthly records covering January 2023 to December 2026
- One row per monthly reporting period (with the relevant business dimensions)
- CSV format; import using **Home → Get data → Text/CSV** in Power BI Desktop
- Date column should be set to the Date data type; numeric fields should be set to whole number or decimal as appropriate

## Suggested report pages and visuals
Patient visits and admissions trend; department patient volume bars; bed occupancy gauge/KPI; visit type donut; average waiting-time by department.

## Suggested DAX measures
```DAX
Total Patients = SUM(Healthcare[Patients])
Admissions = SUM(Healthcare[Admissions])
Avg Wait = AVERAGE(Healthcare[Avg_Wait_Min])
Bed Occupancy = AVERAGE(Healthcare[Bed_Occupancy_Pct])
```

Replace table names in the measures with the name assigned during import. Create a proper Date table and relate it to the dataset Date column before building time-intelligence measures.

## Build the Power BI report
1. Open Power BI Desktop and import the CSV from `Dataset/`.
2. Set correct data types and check for blanks, duplicates, and invalid values.
3. Create a Date table and establish the relationship to the dataset.
4. Add the suggested measures and build the report pages using the chart plan above.
5. Apply an industry-appropriate theme and add slicers for Date and relevant business dimensions.
6. Validate totals against the source CSV.
7. Save the report as `PowerBI/Healthcare-Operations-Dashboard.pbix` and upload it to this repository.

## Tools
Power BI Desktop · Power Query · DAX · CSV

## Portfolio note
This repository currently provides the dataset and implementation guide. The `.pbix` report is **not included yet** until it has been created and saved from Power BI Desktop.