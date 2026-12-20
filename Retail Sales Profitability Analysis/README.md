# Retail Sales & Profitability Analysis

An end-to-end analysis of 4 years of sales data from a US retail store (2014-2017).
The project finds which products, regions, discounts and customers make money or lose money, and gives clear business actions.

**Tools:** Python (Pandas, Matplotlib, Jupyter) · Power BI (DAX) · Excel

![Profit margin by discount level](images/05_discount_vs_margin.png)

---

## Business problem

The store sold **$2.30 million** in four years but kept only **12.5%** as profit. Almost 1 in 5 order lines (18.7%) lost money.
Management wants to know:

1. Are sales and profit growing, and is there a seasonal pattern?
2. Which regions, states, products and customers make or lose money?
3. Do discounts hurt profit, and at what level?
4. What should the business change?

## Dataset

| Item | Detail |
|---|---|
| Source | [Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final), file `Sample - Superstore.csv` |
| Size | 9,994 rows and 21 columns |
| Period | 3 January 2014 to 30 December 2017 |
| One row | One product inside one customer order (an "order line") |
| Main columns | Order date, ship mode, customer, segment, region, state, category, sub-category, product, sales, quantity, discount, profit |

## Data cleaning

| Step | Result |
|---|---|
| Read the file with Latin-1 encoding | The file has special characters that UTF-8 cannot read |
| Changed Order Date and Ship Date from text to dates | Dates can now be grouped by year, month and quarter |
| Added the missing leading zero to postal codes | 449 codes fixed (for example, 5401 became 05401) |
| Removed exact duplicate rows | 1 row removed (same order, product, quantity and price twice) |
| Checked missing values, zero sales, and ship dates before order dates | None found |
| Dropped the Country column | Every row is "United States" |
| Added new columns | Order Year, Month, Quarter, Year-Month, Shipping Days, Profit Margin, Discount Band, Is Loss |

Final clean data: **9,993 rows and 29 columns.**

---

## Questions and answers

All answers come from the Python code in [`notebooks/retail_analysis.ipynb`](notebooks/retail_analysis.ipynb).

### 1. What are the main KPIs?

| KPI | Value |
|---|---|
| Total sales | $2,296,919 |
| Total profit | $286,409 |
| Profit margin | 12.5% |
| Orders | 5,009 |
| Customers | 793 |
| Average order value | $458.56 |
| Order lines that lost money | 18.7% |

### 2. How did sales and profit change from 2014 to 2017?

Sales grew **51.5%** and profit grew **88.6%**. Sales dipped 2.8% in 2015, then grew in 2016 and 2017.

![Sales and profit by year](images/01_yearly_sales_profit.png)

### 3. Which months sell the most?

September, November and December are the best months. **Q4 (October to December) brings 38.2% of yearly sales.** February is the weakest month. The highest month was November 2017 ($118.4K).

![Monthly sales trend](images/02_monthly_sales_trend.png)

### 4. Which regions and states make the most and least profit?

West makes the most profit ($108.4K, 14.9% margin). **Central has the lowest margin (7.9%)** and the highest average discount (24%).
10 states lose money. Texas loses the most ($25.7K). The 10 loss-making states give an average discount of 32%. The other states give an average of 2%.

![Profit by region and state](images/03_region_state_profit.png)

### 5. Which categories and sub-categories lose money?

All 3 categories make a profit, but **Furniture has a margin of only 2.5%**. Three sub-categories lose money: **Tables (-$17.7K)**, Bookcases (-$3.5K) and Supplies (-$1.2K).

![Profit by sub-category](images/04_subcategory_profit.png)

### 6. What are the top 10 loss-making products?

301 of 1,850 products (16%) lose money in total. The biggest loss is the Cubify CubeX 3D Printer Double Head Print (-$8.9K). The top 10 loss-making products lose $29.5K together, and their average discount is 38%.

### 7. How does discount affect profit?

| Discount | Profit margin |
|---|---|
| 0% | 29.5% |
| 1-10% | 16.6% |
| 11-20% | 11.6% |
| 21-30% | -10.1% |
| 31-50% | -24.8% |
| 51-80% | -119.2% |

- **Every order line that lost money had a discount.** No order line with 0% discount lost money.
- Order lines with a discount above 20% lose **$135.4K** in total.
- The correlation between discount and profit margin is **-0.86**. This means that when the discount goes up, the profit margin goes down very consistently.
- **What-if:** if the 1,392 order lines with more than 20% discount had only broken even, total profit would be **$421.8K instead of $286.4K** (a margin of 18.4% instead of 12.5%).

### 8. Who are the top customers?

Sean Miller is the top customer by sales ($25.0K), but **he loses money for the store** (-$1.98K) because of heavy discounts. Tamara Chand is the top customer by profit ($9.0K). Only 6 customers are in both the top 10 by sales and the top 10 by profit.

### 9. Which customer segment gives the best margin?

| Segment | Share of sales | Profit margin |
|---|---|---|
| Home Office | 18.7% | 14.0% |
| Corporate | 30.7% | 13.0% |
| Consumer | 50.6% | 11.5% |

Consumer brings half of all sales but has the lowest margin.

### 10. What % of customers bring in 80% of sales?

**396 of 793 customers (49.9%)** bring in 80% of sales. The top 20% of customers bring in 48.1% of sales. So the store does not depend on a small group of customers.

![Customer Pareto chart](images/06_customer_pareto.png)

### 11. Which ship mode is used most?

Standard Class is used for 59.8% of orders and ships in 5.0 days on average. First Class ships in 2.2 days. The average across all orders is 4.0 days (order date to ship date).

![Shipping days by ship mode](images/07_shipping_days.png)

---

## Recommendations

1. **Cap discounts at 20%.** Above 20%, order lines lose money at every level. Discounts above 20% should need manager approval.
2. **Review Tables and Bookcases.** Raise prices, reduce discounts, or remove the products that lose money every time they sell.
3. **Fix pricing in Texas, Ohio, Pennsylvania and Illinois.** These states give average discounts of about 32% to 39% and lose the most money.
4. **Plan stock and marketing for September to December.** These months bring the most sales.
5. **Track profit per customer, not only sales.** The biggest customer by sales loses money for the store.

---

## Power BI dashboard

The dashboard has 3 pages: Overview, Products & Discounts, and Customers & Shipping.

![Dashboard page 1](images/dashboard_page1_overview.png)
![Dashboard page 2](images/dashboard_page2_products.png)
![Dashboard page 3](images/dashboard_page3_customers.png)

## Excel summary

[`Excel Summary/kpi_summary.xlsx`](Excel%20Summary/kpi_summary.xlsx) has a KPI sheet and 6 summary sheets (year, region, sub-category, discount, segment, ship mode). Every summary number is a live `SUMIFS` or `COUNTIFS` formula that reads the Data sheet.

---

## Skills shown

Data cleaning · Exploratory data analysis · KPI design · Time-series and seasonal analysis · Pareto analysis · Discount and profitability analysis · Data visualisation · DAX · Excel formulas · Business recommendations

## Author

**Balkaranjeet Kaur** · [LinkedIn](https://www.linkedin.com/in/balkaranjeet-kaur)
