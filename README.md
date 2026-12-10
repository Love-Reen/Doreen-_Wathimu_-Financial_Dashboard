# Financial Insights Dashboard (Excel)

An Excel workbook that takes 700 raw sales records for six products sold in five countries (September 2013 – December 2014). It cleans them, summarises them with pivot tables and presents them on a one-page dashboard covering sales, profit and margin by segment, country, product and month.

**Skills shown:** data cleaning in Excel · pivot tables and pivot charts · dashboard design · margin analysis

![Sales and margin by segment](images/segment_sales_and_margin.png)

## Key findings

| Metric | Value |
|---|---|
| Net sales | $118.7M |
| Profit | $16.9M (14.2% margin) |
| Units sold | 1.13M |
| 2014 share of sales | 78% ($92.3M, against $26.4M in 2013) |

- **Government** is the largest segment, with $52.5M in sales and $11.4M in profit (21.7% margin).
- **Enterprise is loss-making.** It has $19.6M in sales but **−$0.6M profit (−3.1%)**, so it needs a pricing or cost review.
- **Small Business** sells heavily ($42.4M) on a thin 9.8% margin. **Channel Partners** is small but very profitable (72%).
- **Discounts erode margin.** Margin falls from 21.6% with no discount to 17.9% (low), 14.4% (medium) and **9.1% (high)**.
- **Countries are evenly matched** ($20.9M–$25.0M each). The USA has the lowest margin (12.0%), and Germany and France the highest (15.6%).
- **Paseo** is the best seller: 30% of units and $4.8M profit.
- **October and December** are the most profitable months.

## Workbook structure

| Sheet | Contents |
|---|---|
| **DashBoard** | One-page visual summary (pivot charts) |
| **Data** | Raw records as received, including blanks and inconsistent casing |
| **Cleaned_data** | Cleaned copy used by every pivot |
| **Sales by Segment**, **Profit Margin by Segment** | Segment sales, profit and margin |
| **Sales by Country** | Sales per country |
| **Units Sold by Product** | Units per product |
| **Profit by Month**, **Sales by Year** | Time view |

### Columns
`Segment`, `Country`, `Product`, `Discount Band`, `Units Sold`, `Manufacturing Price`, `Sale Price`, `Gross Sales`, `Discounts`, `Sales` (= gross sales − discounts), `COGS`, `Profit` (= sales − COGS), `Date`, `Month Number`, `Month Name` and `Year`.

## Data cleaning

The raw sheet had missing values in 13 columns, including segment, country, product, sale price, gross sales and year, as well as inconsistent casing (`small business` vs `Small Business`). The cleaned sheet has no missing values in any column. Missing sale prices were imputed, and empty rows were removed.

**Known remaining issues:** 3 rows still read `small business` in lower case, so that label appears in two pivots. 36 rows have fractional units sold (for example `339,779.5` for Paseo), left by imputation. 3 rows have gross sales ≠ units × price. The pivot ranges also include an empty `(blank)` row.

## How to use

Open `Doreen_Wathimu_Financial_Dashboard.xlsx` in Excel and start on the **DashBoard** sheet. Refresh the pivots with **Data → Refresh All** after any change to `Cleaned_data`.

## Author

**Doreen Wathimu Gitari**, Data Analyst · [GitHub](https://github.com/Love-Reen)
