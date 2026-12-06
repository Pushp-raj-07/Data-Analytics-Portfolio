# Executive Sales Dashboard (Power BI)

A one-page Power BI report showing where a European outdoor-gear business earns its revenue and where discounting and product mix reduce gross margin.

![Executive Sales Dashboard](POWER%20BI%20DASHBOARD.png)

---

## Business Problem

**Scenario:** A sales head at a European outdoor-gear company wants a single interactive view to review annual performance without digging through Excel sheets.

I built this dashboard to answer three core questions:
1. Which countries, channels, and product categories drive the most revenue?
2. How does revenue move month by month, and where are the seasonal peaks?
3. Are we keeping healthy gross margins on that revenue, or are discounts and specific products pulling margins down?

## About This Project

I built the base dashboard layout by following a Power BI tutorial by **Satish Dhawale** on YouTube, using the practice dataset from that tutorial.

Beyond the tutorial, I independently:
- Cross-checked every KPI and chart against the raw Excel file using PivotTables and `SUM` formulas.
- Analyzed margin, discount impact, and channel profitability (covered in Key Insights below), which were not part of the video.

## Dataset

| Item | Detail |
|---|---|
| Source | Practice dataset from tutorial |
| File | `Sales_Data.xlsx` (sheet: `Data`) |
| Size | 2,707 rows, 16 columns |
| Period | `1 Jan 2026` to `30 Dec 2026` |
| Coverage | 17 countries, 4 regions, 5 categories, 20 products, 4 sales channels, 3 customer types |

| Column | Meaning |
|---|---|
| `ID` | Order ID (unique per row) |
| `Order Date` | Date of order |
| `Region`, `Country` | Geographic market |
| `Sales Channel` | Online Store, Corporate, Retail Partners, Marketplace |
| `Customer Type` | New, Returning, Business |
| `Product Category`, `Product` | 5 categories, 20 products |
| `Units Sold` | Quantity ordered |
| `Unit Price` | Selling price before discount |
| `Discount %` | 0%, 5%, 10%, 15%, or 20% |
| `Unit Cost` | Cost per unit |
| `Revenue` | `Units * Unit Price * (1 - Discount)` |
| `COGS` | `Units * Unit Cost` |
| `Gross Profit` | `Revenue - COGS` |
| `Gross Margin %` | `Gross Profit / Revenue` |

## Tools & Skills

- **Power BI Desktop:** Star-schema data model, report layout, slicers, Top/Bottom N filters, filled map visual
- **DAX:** Calculated date table, calculated columns, explicit measures (`SUM`, `DISTINCTCOUNT`, `DIVIDE`, `FORMAT`, `MONTH`, `YEAR`, `QUARTER`)
- **Data Modeling:** `Sales_Data[Order Date]` linked to `Date Table[Date]`
- **Excel:** Source data inspection and PivotTable validation

## Data Validation Checks

The dataset had no missing values or duplicates, so I ran reconciliation checks before building visuals:

| Check | Result |
|---|---|
| Missing values | 0 across all 16 columns |
| Duplicate rows | 0 |
| Duplicate order IDs | 0 (2,707 unique IDs) |
| `Revenue = Units * Price * (1 - Discount)` | Matches on every row |
| `COGS = Units * Unit Cost` | Matches on every row |
| `Gross Profit = Revenue - COGS` | Matches on every row |

## How I Built It

**Data Model:** `Sales_Data[Order Date]` connected to `Date Table[Date]`.

**Date Table (DAX):**

```dax
Date Table = CALENDAR(MIN(Sales_Data[Order Date]), MAX(Sales_Data[Order Date]))

Day Name = FORMAT('Date Table'[Date], "DDD")
Month Name = FORMAT('Date Table'[Date], "MMM")
Month Number = MONTH('Date Table'[Date])
Quarter = "Q" & QUARTER('Date Table'[Date])
Year = YEAR('Date Table'[Date])
```

**Measures (stored in a dedicated `All_Measures` table):**

```dax
Total Revenue = SUM(Sales_Data[Revenue])
Total Gross Profit = SUM(Sales_Data[Gross Profit])
Total Quantity = SUM(Sales_Data[Units Sold])
Total Order = DISTINCTCOUNT(Sales_Data[ID])
Gross Margin = DIVIDE([Total Gross Profit], [Total Revenue])
```

**Report Layout:**
- 5 KPI cards: Revenue, Gross Profit, Gross Margin, Quantity, Orders
- Monthly Revenue & Gross Profit line chart
- Top 5 and Bottom 5 countries by revenue
- Sales channel pie chart & product category donut chart
- Filled Europe map visual
- 4 interactive slicers: `Country`, `Month`, `Quarter`, `Product Category`

## Key Insights

Calculated directly from the raw dataset:

1. **Headline performance:** Revenue is **$645.2K** and gross profit is **$296.4K** (45.9% gross margin across 2,707 orders; average order value ~$238).
2. **Market concentration:** The UK, Germany, and France contribute **30.9%** of revenue. The top 5 countries bring **46.0%**, while the bottom 5 contribute just **17.8%** (Ireland is lowest at $16.6K, roughly 22% of the UK).
3. **Corporate drives large orders at lower margins:** Corporate generates **27.8%** of revenue from just **263 orders** (avg. order ~$683 vs. $180 to $197 elsewhere), but its margin is **42.1%** compared to **47.4% to 47.5%** in other channels because its average discount is **11.7%** (vs. 4.2% to 4.7%).
4. **Discounts erode margin:** **63.0%** of revenue comes from discounted orders. Gross margin drops from **49.6%** at 0% discount to **38.7%** at 20% discount. Discounts reduced potential list-price value by **$44.7K** (6.5%).
5. **Highest-volume category has the lowest margin:** Camping brings **30.8%** of revenue at a **42.8%** margin, whereas Fitness brings **8.6%** of revenue at the highest margin (**51.2%**). **Alpine Tent 4P** is the #2 product by revenue ($63.7K) yet carries the lowest margin of all 20 products (**37.1%**).
6. **Seasonality:** Q1 is the slowest quarter ($119.4K) and Q2 is the strongest ($182.4K). June peaks at **$69.5K**, February dips to **$35.6K**, and November jumps **33%** over October ($65.5K vs. $49.1K).

## Recommendations

*(Suggestions based on the numbers above; would require real business context before implementation.)*

1. **Cap Corporate discounts:** Orders at 15% or 20% discount make up 322 orders (11.9%) and consistently drop below a 40% margin.
2. **Audit pricing or unit cost for Alpine Tent 4P:** High sales volume makes its 37.1% margin an easy profit lever.
3. **Prepare stock and campaigns for Q2 and November peaks,** while investigating why Q1 demand lags.
4. **Evaluate the bottom 5 countries** to see whether they are naturally small markets or under-marketed.
5. **Protect Online Store performance:** It delivers **40.3%** of revenue with a strong **47.4%** margin.

## Project Structure

```
Executive Sales Dashboard (Power BI)/
├── README.md
├── Executive Sales Dashboard.pbix
├── Sales_Data.xlsx
└── POWER BI DASHBOARD.png
```

## How to Open This Report

1. Download `Executive Sales Dashboard.pbix` and `Sales_Data.xlsx` into the same folder.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted for the source path, go to **Transform data > Data source settings** and point it to your local `Sales_Data.xlsx`.

---

## About Me

**Pushp Raj** | BBA (Marketing), Amity University Patna | Patna, India  
Aspiring Data Analyst working with Excel, SQL, and Power BI.

- **Email:** [pushprajput223@gmail.com](mailto:pushprajput223@gmail.com)
- **GitHub:** [Pushp-raj-07](https://github.com/Pushp-raj-07)
- **LinkedIn:** [Pushp Raj](https://www.linkedin.com/in/pushpraj0)

- **Back to:** [Power BI Projects](../README.md) | [Main Portfolio](../../README.md)
