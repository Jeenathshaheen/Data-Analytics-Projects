# Product Demand Heatmap (Tableau)

Interactive Tableau dashboard mapping product demand intensity across categories, months, regions, day of week, and customer segments to support inventory positioning, staffing, and promotions.

## Dashboard Preview
<!-- Replace assets/dashboard_overview.png with your Tableau dashboard screenshot -->
![Product Demand Analysis Dashboard](assets/dashboard_overview.png)

## Dataset & Scope
- **Source:** `data/Product_Demand_Heatmap_Dataset.xlsx` (`Product Demand Data` sheet: 10,000 orders, 18 fields, 2024–2026)
- **Totals (Full Dataset):** 77,274 units demanded | $26,206,326.70 revenue | $8,461,901.30 profit
- **Calculated Field:** `Day of Week` via `DATENAME('weekday', [Date])`

## Views Included
- **KPI Cards:** Total Demand, Total Revenue, Total Profit, Number of Records
- **Heatmap - Category Monthly Demand:** `Product Category` × `Month` colored by `SUM(Demand Quantity)`
- **Region - Day-of-Week Heatmap:** `Region` × `Day of Week` colored by `SUM(Demand Quantity)`
- **Demand by Region:** Ranked horizontal demand breakdown (South leads at 25,783 units, followed by Northeast at 19,751, Midwest at 15,885, and West at 15,855)
- **Monthly Demand Trend:** Month-over-month demand line chart

## Key Takeaways & Notes
- Peak demand clusters in **Electronics** (December at 1,517 units, March at 1,464 units), while **Books** shows the lowest monthly volume (April at 310 units).
- **Workbook:** `Product_Demand_Heatmap_Tableau_project.twb` (save/export as a `.twbx` packaged workbook from Tableau Desktop/Public so reviewers can open it without local file-path issues).
- **Tip:** Ensure the `Year` filter is aligned across all sheets (including `Heatmap - Category Monthly Demand`) so KPI cards and charts reflect the same period.
