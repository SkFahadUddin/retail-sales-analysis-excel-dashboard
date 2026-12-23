# Retail Sales Analysis and Interactive Excel Dashboard

An interactive Microsoft Excel project analysing simulated retail sales data from January to June 2026.

## Project Overview

This project focuses on cleaning retail sales data, investigating data-quality issues, analysing sales performance and presenting findings through an interactive Excel dashboard.

## Tools and Techniques

- Microsoft Excel
- XLOOKUP
- SUMIFS, COUNTIF and IFERROR
- GETPIVOTDATA
- PivotTables and PivotCharts
- Interactive Slicers
- Data Cleaning and Validation
- KPI Reporting and Data Visualisation

## Workbook Structure

| Sheet | Purpose |
|---|---|
| Project Overview | Project introduction and workbook guidance |
| Raw Sales | Original sales dataset |
| Clean Sales | Cleaned and standardised sales records |
| Product Master | Product reference information |
| Customer Master | Customer reference information |
| Monthly Analysis | Monthly sales analysis |
| Product Analysis | Product-level sales analysis |
| City-wise Sales Analysis | Sales by city |
| Status Sales | Sales by order status |
| Category Sales | Sales by product category |
| Total Orders | Order count by status |
| Data Quality Summary | Documented data-quality issues |
| DashBoard | Interactive sales dashboard |

## Dashboard Features

- Total Orders and Total Sales KPI cards
- Completed Orders and Completed Sales KPI cards
- Monthly sales trend
- City-wise sales analysis
- Category sales analysis
- Top five products by sales
- Interactive filters for:
  - Payment Method
  - Order Status
  - Sales Channel
  - City

## Key Findings

| Metric | Result |
|---|---:|
| Total Orders | 250 |
| Total Sales | ₹565,995 |
| Completed Orders | 198 |
| Completed Sales | ₹430,476 |
| Top Product | Bluetooth Speaker |
| Top Product Sales | ₹76,965 |
| Top Category | Electronics |
| Category Sales | ₹311,917 |
| Top City | Howrah |
| City Sales | ₹119,698 |
| Best Valid Sales Month | January |
| January Sales | ₹125,750 |

## Data Quality Handling

The dataset contained:
- One duplicate record, removed from the cleaned dataset.
- One missing Customer ID.
- One missing Order Date.
- One invalid Product ID.
- One zero-quantity record.
- One zero-unit-price record.

Unresolved issues were flagged and documented rather than filled with assumed values.

The monthly sales analysis excludes the record with a missing Order Date and the invalid product reference.

## How to Explore

1. Download the Excel workbook.
2. Open it in Microsoft Excel.
3. Navigate to the DashBoard sheet.
4. Use the slicers to filter sales by payment method, order status, sales channel and city.
5. Explore the analysis sheets for supporting details.

## Dataset Disclaimer

This project uses simulated retail sales and reference data. The findings are for demonstration and learning purposes and do not represent actual business performance.

## Project Objective

To demonstrate practical Excel skills in data cleaning, analysis, reporting and interactive dashboard development.
