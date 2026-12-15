# Snack Shop Sales Dashboard 2026 (Power BI)

An interactive Power BI dashboard for a small online snack shop selling on Shopee, TikTok Shop and Lazada. It covers the full workflow: loading raw data, cleaning it in Power Query, building DAX measures and designing a one-page dashboard with filters.

![Dashboard](dashboard.png)

**Tools:** Power BI Desktop (Power Query, DAX)
**Data:** a fictional dataset of 235 orders from January to December 2026, created for practice. It includes common real-world problems on purpose: inconsistent text, a date stored as a number and missing values.

## Business questions

1. How much did the shop sell in 2026, and how much does a typical order spend?
2. Which sales channel and product category bring in the most money?
3. How do sales change through the year?
4. Do customers behave differently on each channel?

## What I did

**1. Data cleaning (Power Query)**

| Problem | Fix |
|---|---|
| OrderDate loaded as a number (e.g. 46055) | Changed data type to Date |
| Inconsistent categories (`snack`, `SAUCE`, `Cookies `) | Trim + Capitalize Each Word |
| 4 orders with no state | Replaced with "Unknown" (still valid sales) |
| 4 orders with no quantity | Removed, as sales cannot be calculated |
| No sales value in the data | Added a calculated column: `Sales = Qty × UnitPrice` |

**2. DAX measures**

```DAX
Total Orders = COUNTROWS(Orders)
Avg Order Value = DIVIDE(SUM(Orders[Sales]), [Total Orders])
```

**3. Dashboard**

- KPI cards: total sales, total orders, average order value
- Line chart: monthly sales trend
- Bar and column charts: sales by channel and by category
- Channel slicer: one click filters the whole page

## Key findings

| KPI | Value |
|---|---|
| Total sales | RM7,224 |
| Total orders | 231 |
| Average order value | RM31.27 |

- **Shopee is the main channel**, with RM3,984 (55% of sales), more than TikTok Shop and Lazada combined.
- **Snacks lead overall** (RM3,299), but **sauces earn a lot from few orders** because each pack costs more.
- **Sales peak in March** (about RM1,100, the Hari Raya season) and rise again in November–December.
- **Channels behave differently** (found with the slicer):
  - On **TikTok Shop**, sauces slightly outsell snacks (RM774 vs RM769), unlike the overall pattern.
  - **Lazada** has the fewest orders (40) but the **highest average order value (RM32.33)**, and sauces are its top category.

## Possible actions

- Prepare extra stock and promotions before Hari Raya and year-end.
- Test sauce-focused content on TikTok Shop, where sauces already perform well.
- Look at why Lazada buyers spend more per order, and whether that can be repeated on Shopee.

## Data quality note

Four orders with missing quantity were excluded, so totals are slightly underestimated. In a real project these records should be completed at the source.

## Files

- `shop_sales_dashboard.pbix`: Power BI file (open with Power BI Desktop, free on Windows)
- `shop_sales_2026.xlsx`: raw data
- `dashboard.png`: screenshot of the dashboard
