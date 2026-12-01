# Superstore Sales Dashboard (Power BI)

An interactive Power BI dashboard analysing **10,194 orders (2023–2026)** from the Kaggle Superstore dataset to find what drives sales and profit, and where the business is losing money.

![Dashboard](dashboard.png)

## Business Questions
1. How are sales and profit trending year over year?
2. Which product categories and sub-categories make or lose money?
3. Which regions, states and customer segments perform best?
4. How do discounts affect profitability?

## Tools Used
- **Power BI Desktop**: Power Query, DAX, data visualization
- **Excel / CSV**: source data

## Data Cleaning (Power Query)
- Standardized **mixed date formats** (`01-03-2023` and `01/13/2023`) into a single date type. ~6,000 rows were failing to parse because of locale differences.
- Restored **leading zeros in 449 US postal codes** (e.g. `2151` → `02151`) and stored postal codes as text.
- Assigned correct data types to all 22 columns (dates, decimals, whole numbers, text).
- Added a calculated **Ship Days** column (Ship Date − Order Date).
- Verified: 0 missing values, 0 duplicate rows, 0 errors.

## DAX Measures
```DAX
Total Sales      = SUM(Superstore[Sales])
Total Profit     = SUM(Superstore[Profit])
Profit Margin %  = DIVIDE([Total Profit], [Total Sales])
Total Orders     = DISTINCTCOUNT(Superstore[Order ID])
Total Customers  = DISTINCTCOUNT(Superstore[Customer ID])
Avg Ship Days    = AVERAGE(Superstore[Ship Days])
```

## Dashboard Features
- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders, Total Customers
- Sales & Profit trend by year
- Profit by Sub-Category (sorted to highlight loss-makers)
- Sales by Segment (donut)
- Sales & Profit by Region
- Sales by State (map)
- Interactive slicers: Order Date, Region, Category, Segment

## Key Insights
| Metric | Value |
|---|---|
| Total Sales | $2.33M |
| Total Profit | $292.3K |
| Profit Margin | 12.6% |
| Orders / Customers | 5,111 / 804 |

1. **Sales grew 51%** from $494K (2023) to $746K (2026), and profit nearly doubled from $51.7K to $95.9K.
2. **Technology is the most profitable category ($147K)**; Copiers is the top sub-category ($56K).
3. **Furniture brings in $755K in sales but earns only a 2.6% margin.** **Tables (–$17.8K)** and **Bookcases (–$3.6K)** lose money.
4. **West is the strongest region ($111K profit); Central is the weakest ($40K).**
5. **Discounts above 20% destroy profit.** Orders discounted 20–50% lost ~$59K, and those above 50% lost ~$77K.
6. **Texas, Ohio and Pennsylvania** are the most loss-making states.

## Recommendations
- **Cap discounts at 20%**, especially on Furniture.
- **Review pricing and costs for Tables and Bookcases**, or bundle them with profitable items.
- **Investigate Central region and Texas/Ohio/Pennsylvania** for discounting and shipping cost issues.
- **Invest more in Technology** (Copiers, Phones, Accessories), the highest-profit products.

## Files
| File | Description |
|---|---|
| `Superstore_Dashboard.pbix` | Power BI report |
| `superstore_clean.csv` | Cleaned dataset |
| `dashboard.png` | Dashboard screenshot |

## Author
**Vishaka Nale**, MCA Student | Aspiring Data Analyst
[GitHub](https://github.com/ishanale26-ctrl)
