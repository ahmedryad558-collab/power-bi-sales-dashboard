# Power BI Sales & Profit Dashboard

A multi-page interactive Power BI dashboard built end to end on a retail sales dataset (2011-2014, $2.3M+ in sales). The goal was to answer three questions a manager actually asks: where does the money come from, what is profitable, and where is it losing money.

![Overview page](1-overview.jpg)

## Headline numbers

| KPI | Value |
|---|---|
| Total sales | 2.30M |
| Total cost | 2M |
| Total profit | 286.47K |
| Profit margin | 12.47% |
| Sales growth 2013-2014 | 46.95% |
| Total orders | 9,996 |
| Total quantity | 38K |

## Pages

**Overview** - the KPI cards above, sales by year, growth and profit margin gauges, orders by year, and a product performance table.

**Sales vs Cost by Product** - sales and cost by year and quarter, by category, by sub-category and by product, so cost-heavy lines stand out.

**Sales by Location** - sales and quantity mapped across US states and cities, with top and bottom performers for both.

**Profit by Product** - profit by year, category, sub-category and segment, plus the top and bottom 20 products by profit.

**Profit by Locations** - profit by state and city, including the bottom 10 states and cities.

**Insights** and **Executive Summary** - the summary pages that close the report.

![Sales vs cost by product](2-sales-vs-cost-by-product.jpg)
![Profit by locations](3-profit-by-locations.jpg)
![Profit by product](4-profit-by-product.jpg)

## What I did

- Prepared the sales data and built the model behind the report.
- Wrote the DAX measures for the KPIs: total sales, total cost, total profit, profit margin and year-over-year sales growth.
- Designed the report pages and the slicers for year, quarter, region, state, city, category and sub-category, so the same report answers questions at several levels.
- Wrote the insight and executive summary pages.

## Tools

Power BI Desktop (data model, DAX, Power Query) and Excel.

## About the data

The dataset is a public retail sales sample (2011-2014). It is not company data, and no real customer or business records are used here.

---

Ahmed Ryad - [LinkedIn](https://www.linkedin.com/in/ahmed-ryad-b2786b317/) - Cairo, Egypt
