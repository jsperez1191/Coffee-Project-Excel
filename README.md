# ☕ Coffee Sales Analysis

An Excel-based analysis of a coffee retailer's sales data, exploring revenue trends across products, geography, and customers using PivotTables, PivotCharts, and a summary dashboard.

## Overview

This project analyzes **1,000 orders** placed between **January 2019 and August 2022**, covering customers in the United States, Ireland, and the United Kingdom. The goal is to understand which products, roast types, and regions drive revenue, and to surface those insights in a single at-a-glance dashboard.

## Dataset

The workbook contains three raw data tables plus supporting pivot/summary sheets:

| Sheet | Rows | Description |
|---|---|---|
| `orders` | 1,000 | Order-level transactions — date, customer, product, quantity, unit price, sales, coffee type, roast, size, loyalty status |
| `customers` | 1,000 | Customer contact and location details, including loyalty card status |
| `products` | 48 | Product catalog — coffee type, roast, size, unit price, price per 100g, profit |

**Product dimensions:**
- Coffee types: Arabica, Excelsa, Liberica, Robusta
- Roast types: Light, Medium, Dark
- Sizes: 0.2 kg, 0.5 kg, 1 kg, 2.5 kg

## Dashboard

The `Dashboard` sheet combines three pivot-driven visuals into one view:

- **Sales by month & coffee type** (line/bar combo) — from the `TotalSales` pivot
- **Sales by country** (bar chart) — from the `CountryBarChart` pivot
- **Top 5 customers by sales** (bar chart) — from the `Top5Customers` pivot

![Coffee sales dashboard showing sales by month and coffee type, sales by country, and top 5 customers](assets/dashboard.png)

## Key Insights

- **Total sales: $45,134.25** across the full 2019–2022 period
- **The U.S. dominates revenue** at $35,639 (79%), vs. $6,697 for Ireland and $2,799 for the U.K.
- **Excelsa is the top-selling coffee type** ($12,306), narrowly ahead of Liberica ($12,054) and Arabica ($11,768); Robusta trails at $9,005
- **Light roast outsells the others** ($17,354), ahead of Medium ($14,600) and Dark ($13,179)
- **Loyalty card holders are a minority of revenue** — non-members account for $24,216 vs. $20,918 from loyalty members, suggesting loyalty enrollment isn't yet capturing the majority of sales

## Tools Used

- **Microsoft Excel** — PivotTables, PivotCharts, and dashboard layout

## Repository Structure

```
Coffee_Project.xlsx
├── Dashboard          # Combined summary view
├── TotalSales          # Pivot: sales by month × coffee type
├── CountryBarChart      # Pivot: sales by country
├── Top5Customers       # Pivot: top 5 customers by sales
├── orders             # Raw order-level data (1,000 rows)
├── customers           # Raw customer data (1,000 rows)
└── products            # Product catalog (48 rows)
```

## How to Use

1. Download `Coffee_Project.xlsx`
2. Open in Excel (or a compatible spreadsheet app)
3. View the `Dashboard` sheet for the summary visuals, or explore the underlying pivot tables and raw data on the other sheets
4. If you modify the raw `orders` data, right-click any pivot table and select **Refresh** to update the charts

## Possible Next Steps

- Break out sales trends by roast type over time, not just coffee type
- Segment loyalty vs. non-loyalty customers by average order value
- Add year-over-year growth calculations to the dashboard
