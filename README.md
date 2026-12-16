# Excel Retail Sales Dashboard

An interactive, one-page Excel dashboard for a synthetic retail dataset covering January to December 2025. Revenue and gross profit are shown in Saudi riyals (SAR).

![Excel sales dashboard with product and region slicers, a timeline, and three PivotCharts](Dashboard.png)

## Explore the dashboard

1. Download [Excel-Sales-Dashboard.xlsx](Excel-Sales-Dashboard.xlsx) and open it in desktop Excel.
2. Select a region or product in the slicers, or drag across months on the date timeline. The four KPIs and three PivotCharts update together.
3. Use each filter's clear button to return to the full year.

## What the workbook contains

| Sheet | Contents |
|---|---|
| Dashboard | Revenue, gross profit, gross margin, and order count, plus monthly and categorical charts |
| Pivot analysis | Four PivotTables sharing one cache and a calculated gross profit field |
| Clean sales | The `SalesData` Excel table with 576 unique order records |
| Raw sales | 579 synthetic records, including inconsistent labels, two duplicates, and one missing order ID |

Cleaning standardizes product and region names, drops duplicate order IDs, and excludes the record without an order ID. Revenue equals units × unit price. Cost of goods sold equals units × unit cost. Gross profit is revenue less cost, and gross margin is gross profit divided by revenue. After changing or adding rows in `SalesData`, use **Data → Refresh All**.

## Full-year results

- **800,651 SAR** in revenue and **346,808 SAR** in gross profit across **576 orders**.
- **43.3%** gross margin.
- **Air Fryer** led product revenue, **Central** led regional revenue, and **November** was the highest-revenue month at **99,797 SAR**.
