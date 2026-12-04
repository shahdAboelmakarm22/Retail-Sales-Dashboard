# Retail Sales Performance Dashboard (Excel)

An interactive Excel dashboard analysing **9,994 US retail order lines** (5,009 orders, 2015-2018) from the Sample Superstore dataset.

**Tools:** Microsoft Excel · Pivot Tables · Slicers · SUMIFS · COUNTIF · INDEX/MATCH · IFERROR · Excel Tables · Charts

![Dashboard](dashboard_screenshot.png)

## What's in the workbook
| Sheet | Purpose |
|---|---|
| Dashboard | 6 KPI cards, 5 charts and key insights |
| Analysis | Summary tables by year, region, category, segment, sub-category, discount band and month (all live formulas) |
| Pivot | PivotTable with slicers for Year, Segment and Category |
| Order_Lookup | Type an Order ID and INDEX/MATCH returns its details and totals |
| Clean_Data | Cleaned data as an Excel Table, plus helper columns |
| Raw_Data | The file exactly as downloaded (10,800 rows) |
| Notes | Data source and cleaning steps |

## Data cleaning
- Removed **806 stray rows** that came from other sheets merged into the CSV.
- Converted text dates to real Excel dates.
- Filled **11 missing postal codes** (all Burlington, Vermont → 05401).
- Checked for duplicates (none) and added helper columns: Order Year, Order Month, Ship Days, Profit Margin, Discount Band.

## Key insights
- **$2.30M in sales and $286K in profit (12.5% margin).**
- **Discounts drive losses:** lines discounted over 20% lost about **$135K** combined; undiscounted lines earned a **29.5%** margin.
- **Furniture** sells $742K but earns only a **2.5%** margin; **Tables (-$17.7K)** and **Bookcases (-$3.5K)** lose money.
- **Technology** has the best margin (17.4%), and the **West** leads regions in sales and margin (14.9%); **Central** is weakest (7.9%).
- Sales grew **29% in 2017** and **20% in 2018**; September, November and December bring about **43%** of yearly sales.

**Recommendation:** cap discounts at 20%, review Furniture pricing (especially Tables), and plan stock and staffing for Q4.

## Data source
Sample Superstore dataset: github.com/leonism/sample-superstore
