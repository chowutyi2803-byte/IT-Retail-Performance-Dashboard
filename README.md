# IT Retail Performance Dashboard

## Project Overview

This project analyses the performance of an IT retail business using historical sales, inventory and financial data from 2020–2021. The aim was to understand revenue and profitability, identify seasonal sales patterns, compare store performance, assess product and brand performance, and identify losses from below-cost sales.

An interactive Power BI dashboard was developed with three analytical areas: Business Performance Overview, Store Performance and Product Insights. The dashboard brings key business measures and findings together to support decisions about purchasing, pricing, promotions and store-level performance.

**Operational context:** Following the February 2021 military coup in Myanmar, widespread instability and transportation disruptions severely affected business operations. Eastern initially operated only Eastern-1 with a reduced team to manage orders and deliveries, while Eastern-2 and Eastern-3 were temporarily closed. Eastern-3 reopened after approximately two months as transportation improved, but Eastern-2 remained permanently closed due to weaker sales performance and the need to reduce operating and staffing costs.

## Business Problem

The retail business operates on thin margins. High purchase costs, restocking decisions, customer discounts and pricing choices can quickly reduce profitability.
Management needed a clear, data-driven view of business performance across 2020 and 2021. This was particularly important after the store closures changed the business's operating footprint. The analysis was designed to help management understand the main drivers of revenue and profit, identify areas of sales loss exposure, and make better-informed purchasing, pricing and promotional decisions.

## Business Objectives

- Analyse sales, costs and net profit trends across 2020 and 2021 to assess overall profitability.
- Identify the strongest and weakest months to support purchasing and stock planning.
- Assess how purchase costs, customer discounts, supplier incentives and rebates affect net profit margin.
- Compare revenue and net profit across Eastern-1, Eastern-2 and Eastern-3.
- Examine weekday and weekend sales patterns across stores.
- Identify the product categories, brands and product classes that contribute most to sales and profit.
- Detect products sold below cost and investigate the sources of these losses.
- Provide business insights and recommendations on purchasing, pricing, promotions and store-level performance.

## Dataset

The project uses historical 2020–2021 business data from separate tables covering:

- Sales transactions
- Purchases
- Customer discounts
- Supplier incentives
- Supplier rebates
- Opening stock for 2020

The datasets cover the three retail branches: Eastern-1, Eastern-2 and Eastern-3.

## Tools & Technologies

- **SQL / Databricks SQL:** Data transformation, data modelling, FIFO cost allocation and analytical queries.
- **Excel:** Data cleaning, validation and preparation.
- **Power BI:** Interactive dashboard development and data visualisation.
- **DAX:** Measures and KPI calculations for business performance analysis.

## Data Analysis

The analysis followed these main steps:

1. Translated business requirements into analytical questions and KPIs.
2. Cleaned, transformed and validated multi-branch datasets using SQL and Excel, addressing inconsistent records, missing information and differences in data grain.
3. Implemented a Bronze–Silver–Gold data workflow in Databricks SQL.
4. Designed fact and dimension tables using a star schema, integrating sales, purchases, opening stock, supplier incentives, rebates and customer discounts.
5. Developed a product-level pooled FIFO cost allocation process using opening stock and purchase layers. Inventory costs were assigned to individual sales transactions based on chronological ordering.
6. Integrated calculated unit costs and total costs into the Gold sales fact table to provide a consistent basis for cost of goods sold (COGS) and profitability analysis.
7. Created a brand-level gross profit Pareto analysis query and table.
8. Developed DAX measures and built interactive Power BI reports to analyse business, store and product performance.

## 📈 Dashboard Features

### Business Performance Overview

- Tracks total gross sales, purchase costs, customer discounts, supplier incentives and rebates, net profit, net profit margin and average spend per customer.
- Compares year-over-year sales, profit and inventory cost trends.
- Highlights the highest- and lowest-performing months by gross sales.
- Shows monthly sales discount trends and a monthly profit and loss summary.

### Store Performance

- Compares net sales and net profit across Eastern-1, Eastern-2 and Eastern-3.
- Examines weekday and weekend average daily sales patterns.
- Compares product category demand across stores.

### Product Insights

- Shows the top five laptop brands and phone brands by quantity sold.
- Identifies the leading product classes by gross sales and the lowest-performing product classes by gross sales.
- Uses a brand-level gross profit Pareto analysis to identify the brands contributing most to gross profit.
- Analyses direct below-cost losses by product class and brand for laptops and phones.

## Business Insights

### Overall Business Performance

- Total gross sales reached **$5.44M**, with **$415.33K in net profit** and a **7.73% net profit margin**.
- Despite lower sales in 2021 following the Eastern-2 and Eastern-3 closures, net profit margin improved from **7.29% in 2020 to 8.53% in 2021**.
- Sales were strongest during **November–January**, with January recording **$689.85K** and December **$627.86K**. February–April were weaker, with April the lowest month at **$207.96K**.
- The February–March 2021 sales decline was further affected by store closures.
- Monthly Cost of Goods Sold accounted for **over 90% of gross sales**, putting pressure on profit margins, particularly during slower sales periods. Customer discounts further reduced net revenue and profitability.

### Store Performance

- Eastern-1 led in both net sales and net profit before supplier incentives, recording **$2,868.09K in net sales** and **$197.84K in net profit**. Eastern-3 recorded **$1,755.62K** and **$132.28K**, while Eastern-2 recorded **$752.44K** and **$68.07K**, respectively.
- In 2021, Eastern-1 maintained a similar level of net profit despite lower sales: **$100.41K**, compared with **$97.43K in 2020**.
- Eastern-3 recovered gradually after reopening in April 2021 but remained well below its 2020 performance.
- Eastern-1 had the lowest net profit margin at approximately **6.9%**, compared with **7.5% for Eastern-3** and **9.0% for Eastern-2**.
- Weekend average daily sales were **6.67% higher** than weekday sales overall. However, the difference narrowed from **10.6% in 2020 to 0.8% in 2021**.
- Eastern-1 drove the weekend peak, with Saturday recording its highest average daily sales at approximately **$4.8K**, while Monday was its lowest at approximately **$3.4K**. Eastern-2 and Eastern-3 had more consistent sales throughout the week.
- Laptops represented approximately **59%–65%** of product category demand across all stores. Computer parts were the second-largest category at Eastern-1 (**19.02%**), while phones represented a higher share at Eastern-2 (**19.03%**) and Eastern-3 (**16.04%**).

### Product and Brand Performance

- Asus led laptop sales with **1,977 units**, representing **39% of the 5.06K laptops sold**. Lenovo followed with **908 units** and Dell with **879 units**.
- Asus demand was strongest in higher-end processor models, including Ryzen 5, Ryzen 7 and Core i7. Lenovo, Dell, Acer and HP were stronger in entry- to mid-range models.
- Xiaomi dominated phone sales with **1,968 units**, representing **65% of the 3.05K phones sold**.
- Only **13 of 102 profitable brands** generated **80% of total gross profit**, led by Asus, Lenovo and MSI.
- Core i7 laptops generated the highest gross sales at **$0.89M**, followed by Core i5 laptops at **$0.62M** and phones at **$0.54M**.
- In 2021, graphic cards and external hard disks replaced phones in the top five product classes by gross sales.
- Selling laptops and phones below unit cost resulted in **$13.80K in losses**, equivalent to approximately **3% of total net profit**. These losses increased from **$5.85K in 2020 to $7.95K in 2021**, despite lower sales.
- Phones contributed the largest below-cost losses at approximately **$6K**, followed by Dell and Acer laptops.

## Business Recommendations

- Align purchasing budgets with seasonal demand. Secure sufficient stock ahead of the November–January peak season and reduce over-ordering during the slower February–April period.
- Negotiate better supplier pricing and control customer discounts based on product margins.
- Identify opportunities to increase average customer spend through product bundles and cross-selling, improving revenue while protecting profit margins.
- Align inventory purchasing with each store's product category demand to maintain sufficient stock of high-performing categories.
- Allocate adequate staff during busy periods, particularly on Saturdays at Eastern-1.
- Introduce targeted weekday promotions for alternative product categories to increase daily sales and improve store performance.
- Prioritise inventory and marketing for the top 13 profit-driving brands, which generate 80% of total gross profit.
- Maintain sufficient stock of high-end Asus models and entry- to mid-range Lenovo, Dell, Acer and HP laptops.
- Set minimum selling prices for phones and Core i3/Core i5 laptops to prevent below-cost sales.
- Monitor slow-moving products and trigger timely marketing promotions to clear stock before remaining warranty coverage becomes too limited, reducing the risk of selling products below cost. 

## Skills Demonstrated

- Translating business requirements into analytical questions and KPIs.
- Data cleaning, transformation and validation.
- SQL querying and data integration.
- Databricks Bronze–Silver–Gold data workflow.
- Dimensional modelling and star schema design.
- Product-level pooled FIFO inventory cost allocation.
- COGS and profitability analysis.
- DAX measure development.
- Power BI dashboard design and data visualisation.
- Trend, comparative, product and brand-level Pareto analysis.
- Communicating business insights and actionable recommendations.

## 📷 Dashboard Preview

### Business Performance Overview

![IT Retail Performance Dashboard – Business Performance Overview](assets/overview.png)

### Store Performance

![IT Retail Performance Dashboard – Store Performance](assets/store-performance.png)

### Product Insights

![IT Retail Performance Dashboard – Product Insights](assets/product-insights.png)

## 🎯 Project Outcome

Delivered an interactive Power BI dashboard supported by a structured Databricks SQL data workflow and product-level FIFO cost allocation. The dashboard consolidates business, store and product analysis to help management review performance, understand profitability and below-cost sales exposure, and make more informed decisions about purchasing, pricing, promotions and inventory allocation.
