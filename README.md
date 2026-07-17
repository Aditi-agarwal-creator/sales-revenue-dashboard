# Sales & Revenue Analysis Dashboard

An interactive Excel dashboard built to analyze sales and revenue data — created as part of a data visualization and business analytics internship task.

## Overview

This workbook takes raw sales transaction data and turns it into a live, interactive dashboard showing key business metrics (KPIs), trends, and top performers — with dropdown filters that let you slice the data by Region and Category in real time.

## Features

- **Automated KPIs** — Total Revenue, Total Units Sold, Total Orders, and Average Order Value, all calculated with live formulas (not hardcoded numbers)
- **Monthly Revenue Trend** — a line chart showing how revenue moves across FY2025, including seasonal patterns
- **Region & Category Breakdown** — pie and bar charts showing where revenue is coming from
- **Top 5 Products** — a bar chart ranking the best-performing products by revenue
- **Interactive Filters** — dropdown-driven Region and Category selectors that instantly update a filtered KPI panel (built with SUMIFS/COUNTIFS formulas, so it works reliably in any version of Excel)

## File Structure (inside the workbook)

| Sheet | Purpose |
|---|---|
| `Dashboard` | Main visual page — KPI cards, charts, and interactive filters |
| `Data` | Raw sales transaction data (350 records: Date, Region, Category, Product, Salesperson, Units, Unit Price, Revenue) |
| `Summary` | Helper calculation tables that feed the charts (Monthly, Region, Category, Top 5 Products) |
| `Read Me` | Assumptions, data notes, and instructions for extending the dashboard |

## Tools & Techniques Used

- Microsoft Excel (formulas: `SUMIF`, `SUMIFS`, `COUNTIFS`, `TEXT`)
- Data validation (dropdown-based interactive filtering)
- Native Excel charts (Line, Pie, Bar)
- Synthetic but realistic sales dataset with seasonal variation

## How to Use

1. Download `Sales_Revenue_Analysis_Dashboard.xlsx` and open it in Excel
2. View KPIs and charts on the **Dashboard** sheet
3. Use the yellow dropdown cells (Region / Category) to filter the KPI panel interactively
4. To use your own data, replace the rows in the **Data** sheet (keep the same column headers) — all formulas and charts recalculate automatically

## Key Learnings

- Data visualization and KPI design for business dashboards
- Building dynamic, formula-driven reports instead of static summaries
- Designing interactive filtering without relying on native PivotTable Slicers, for maximum compatibility across Excel versions

---
*Built as part of the "Sales & Revenue Analysis Dashboard" internship task.*
