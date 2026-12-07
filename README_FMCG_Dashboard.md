# FMCG Analysis Dashboard

## Project Overview
The **FMCG Analysis Dashboard** is a Power BI report designed to explore sales performance, targets, quantity sold, and profitability across products, categories, regions, and time periods.

The dashboard contains a main analysis page and a tooltip page for additional category-level details.

## Dashboard Pages

### 1. DASH BOARD
The main dashboard contains the following visuals:

| Visual | Fields / Measures | Purpose |
|---|---|---|
| KPI Cards | Total Sales, Total Sales Target, Total Qyt, Total Profit, Ach%, Profit% | Quick view of key business performance indicators |
| Area Chart | Order Date (Month), Total Sales | Shows sales movement over months |
| Donut Chart | Order Date (Quarter), Total Sales | Shows the quarterly contribution to sales |
| Bar Chart | Product, Total Sales | Compares sales across products |
| Bar Chart | Category, Total Sales | Compares sales across product categories |
| Column Chart | Region, Total Sales | Compares sales performance by region |
| Year Slicer | Order Date (Year) | Filters the dashboard by year |
| Category Slicer | Category | Filters the dashboard by category |
| Region Slicer | Region | Filters the dashboard by region |
| Quarter Slicer | Order Date (Quarter) | Filters the dashboard by quarter |

### 2. TOOLTIP
The report also includes a tooltip page with:
- A table showing Category, Total Qyt, and Total Profit.
- A Profit% card.

This page is intended to provide additional information when interacting with relevant report visuals.

## Key Measures

The report references these measures from the **FMCG Sales** table:

- **Total Sales** – sales value aggregated for the selected filters.
- **Total Sales Target** – sales target aggregated for the selected filters.
- **Total Qyt** – total quantity sold.
- **Total Profit** – total profit.
- **Ach%** – sales achievement compared with the sales target.
- **Profit%** – profit percentage.

The exact DAX definitions, formatting, currency, and aggregation logic are not documented in the report layout metadata. Refer to the measure definitions in Power BI Desktop to confirm them.

## Interacting with the Dashboard
1. Use the Year, Quarter, Category, and Region slicers to filter the report.
2. Review the KPI cards to understand the selected period's overall performance.
3. Compare monthly sales trends in the area chart.
4. Review the quarterly sales split in the donut chart.
5. Use the product and category bar charts to identify sales contribution.
6. Compare regional sales using the column chart.
7. Hover over supported visuals to view additional tooltip information.

## Tools and Technology
- **Microsoft Power BI Desktop** – report development and data visualization.
- **DAX** – measures used for sales and profitability analysis.
- **Power Query** – commonly used in Power BI for data preparation; the specific transformation steps for this report were not available in the inspected report metadata.

## Data Model and Source Notes
The report layout references a table named **FMCG Sales** and fields including:
- OrderDate
- Product
- Category
- Region
- Total Sales
- Total Sales Target
- Total Qyt
- Total Profit
- Ach%
- Profit%

The PBIX report definition confirms the visual fields and measure names above. It does not expose enough readable information to verify the original source file, row count, date range, currency, refresh schedule, or full data-cleaning process. Add those details after checking the model and Power Query steps in Power BI Desktop.

## Suggested Repository Structure
```text
FMCG-Analysis-Dashboard/
├── README.md
├── FMCG DASHBOARD.pbix
└── images/
    └── dashboard-screenshot.png
```

## How to Open
1. Install or open Microsoft Power BI Desktop.
2. Open `FMCG DASHBOARD.pbix`.
3. Wait for the report and data model to load.
4. Use the slicers to explore the dashboard.

## Disclaimer
This README is based on the visuals, field references, measure names, and page definitions found in the supplied PBIX file. It does not assume data-source details or DAX formulas that could not be verified from the report definition.
