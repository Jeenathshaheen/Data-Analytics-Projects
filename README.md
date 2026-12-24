# Revenue Data Cleaning (Python)

## Problem

Businesses need reliable revenue forecasts for budgeting and planning. The full brief, on forecasting with time series analysis, is in [Problem_Statement.docx](Problem_Statement.docx).

**This project covers the first stage: cleaning the data.** Forecasting is not included yet.

## Tools

Python, pandas, Jupyter Notebook

## Data

Sample data, used for practice. It has 4,000 rows and 12 columns: date, region, sales channel, product, customer type, units sold, average price, discount rate, revenue, cost, marketing spend and profit.

## Cleaning steps

| Issue | Action |
|---|---|
| Duplicate rows | Removed 33, leaving 3,967 |
| Extra spaces and mixed letter case | Trimmed and standardised text columns |
| Missing region, channel, product or customer type | Filled with `Unknown` |
| Missing units, price, discount or marketing spend | Filled with the median |
| Revenue stored as text | Removed `$` and `,` and converted to numbers |
| Missing revenue, cost or profit | Calculated from the other two |
| Rows missing both cost and profit | Removed 2 |
| Future-dated rows (after 24 December 2026) | Removed 714 |
| Revenue not equal to cost + profit, or extremely high | Removed 10 |
| Other revenue outliers (IQR method) | Kept 13 as possible genuine high sales |

## Result

3,241 clean rows dated January 2018 to December 2026, with no missing values or duplicates.

## Note on the data

Revenue does not equal units sold x price after discount, so these columns should not be used to recalculate revenue.

## Next steps

1. Explore monthly revenue trends and seasonality.
2. Build and compare forecasting models.

## How to run

Open `Revenue_Data_Cleaning.ipynb` in the folder containing the data file, then run all cells. You need `pandas` and `openpyxl`.
