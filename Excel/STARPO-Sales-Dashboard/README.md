# STARPO Executive Sales & Profitability Dashboard

An Excel dashboard showing where a European outdoor-gear brand generates its revenue and gross profit across countries, sales channels, regions, and months.

> **Note:** STARPO is a fictional brand and this is practice data. I built the dashboard layout by following Satish Dhawale's YouTube tutorial ([Watch Video](https://youtu.be/9ZQGrKK_PTI?si=fq15mr5GVs4qgdx4)), then verified all formulas independently and wrote up my own analysis.

![STARPO Sales Dashboard](Dashboard_image.png)

## Business Questions

A sales head needs one view that quickly answers:
- How much total revenue and gross profit did we generate, and at what gross margin?
- Which countries, channels, and regions bring in the most sales?
- Which months peak and which ones slow down?

## Dataset

- **2,707 orders** from `01-Jan-2026` to `31-Dec-2026`
- **4 regions**, **16 countries**, **4 sales channels**
- **5 product categories:** Camping, Cycling, Fitness, Hiking, Travel

| Column | Meaning |
|---|---|
| `ID`, `Order Date` | Order identifier and date |
| `Region`, `Country` | Geographic market |
| `Sales Channel` | Online Store, Corporate, Retail Partners, Marketplace |
| `Customer Type` | New, Returning, Business |
| `Product Category`, `Product` | Category and item sold |
| `Units Sold`, `Unit Price`, `Discount %`, `Unit Cost` | Order-level inputs |
| `Revenue` | `Units Sold * Unit Price * (1 - Discount %)` |
| `COGS` | `Units Sold * Unit Cost` |
| `Gross Profit` | `Revenue - COGS` |
| `GP Margin %` | `Gross Profit / Revenue` |
| `Year2`, `Quarter2`, `MonthNo`, `Month2` | Helper columns added for slicer filtering |

## Tools Used

Excel (PivotTables, PivotCharts, Slicers, Map Chart, and formulas including `YEAR`, `MONTH`, `ROUNDUP`, `TEXT`, `IFERROR`)

## Data Cleaning & Preparation

- Spot-checked `Revenue`, `COGS`, and `Gross Profit` formulas against raw inputs; all calculations matched.
- Confirmed there were no missing values or duplicate rows in the sheet.
- Added date helper columns (`Year2`, `Quarter2`, `MonthNo`, `Month2`) so PivotTables and slicers could filter cleanly by time period.

## Dashboard Build

1. Built 10 PivotTables to power each KPI card and visual.
2. Connected `Product Category` and `Quarter` slicers across all PivotTables.
3. Arranged 6 KPI cards alongside a monthly trend line chart, bar chart, pie chart, donut chart, and Europe map visual.

## Key Insights

- **Headline numbers:** Total revenue is **$645,223**, gross profit is **$296,384**, and overall gross margin is **45.9%** (average order value around **$238** across 2,707 orders).
- **Top markets:** The **UK ($74K)** and **Germany ($70K)** lead sales. Together, the top 5 countries account for roughly **46%** of total revenue.
- **Leading channel:** **Online Store** brings in **$260K (~40%)**, followed by **Corporate** at **$180K**.
- **Regional split:** Western Europe ($198K) and Central Europe ($191K) perform closely, while Southern Europe trails at $125K.
- **Seasonality:** Sales peaked in **June ($70K)** with a second surge in **November ($66K)**, while **February ($36K)** was the slowest month.

## Recommendations

- Plan inventory and ad spend ahead of the **June** and **November** demand spikes.
- Investigate promotional or bundling ideas to boost slow **February** sales.

## Limitations & Next Steps

- Because this is synthetic tutorial data, the insights are for analytical practice rather than live business decisions.
- `Customer Type` overlaps heavily with the `Corporate` channel, so I excluded it from channel comparisons.
- I also rebuilt this dataset in [Power BI](../../PowerBI/Executive%20Sales%20Dashboard%20%28Power%20BI%29) to explore DAX-based margin and discount analysis further.

## Project Files

- [STARPO_Sales_Dashboard.xlsx](./STARPO_Sales_Dashboard.xlsx)
- [Dashboard_image.png](./Dashboard_image.png)

---

**Pushp Raj** | BBA (Marketing), Amity University Patna | [pushprajput223@gmail.com](mailto:pushprajput223@gmail.com) | Back to [Excel Projects](../README.md)
**Pushp Raj** | BBA (Marketing), Amity University Patna | [pushprajput223@gmail.com](mailto:pushprajput223@gmail.com) | [LinkedIn](https://www.linkedin.com/in/pushpraj0) | Back to [Excel Projects](../README.md)
