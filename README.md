# Nagorik Bazar Retail Sales Dashboard (Sample Data Project)

**Note:** This is a **Sample Data Project**. Nagorik Bazar is a fictional Bangladeshi retail chain created for portfolio demonstration. No real client or company data is used.

## Overview

This Power BI report tracks two years of retail sales (January 2024 to December 2025) across 12 fictional Nagorik Bazar stores in Bangladesh. The goal was to build a star-schema model in Power BI Desktop that lets managers review overall revenue, Eid shopping spikes, store profitability, product margins, and repeat customer behavior in one place.

## Key Metrics (From Sample Dataset)

* **Total Revenue:** ৳185M (50K orders, 75K units sold)
* **Gross Margin:** 37.8% (৳70M gross profit)
* **Year-over-Year Growth:** +20.6%
* **Active Customers:** 6,578 (৳3,718 AOV)
* **Channel & Payment Split:** Cash (36.1%), Card (28.7%), bKash (25.3%), Nagad (9.9%)

## What Was Built

* **Star Schema Data Model:** Joined `fact_sales` (50,052 rows) to `dim_product` (300 products), `dim_store` (12 stores), `dim_customer` (8,000 customers), and a DAX `dim_date` calendar table using single-direction relationships.
* **DAX Measures:** Built core KPIs for total revenue, gross profit, margin %, YoY revenue growth, weekend (Fri-Sat) vs weekday split, and new vs returning customer revenue.
* **4-Page Report:**
  1. `Executive Overview`: Headline KPIs, monthly revenue trend with Eid peaks, category split, payment methods, and yearly comparison.
  2. `Product Analysis`: Top 10 revenue products, category/subcategory treemap, and gross margin vs revenue scatter plot.
  3. `Store and Region`: Regional breakdown and a 12-store profitability ranking table with YoY growth.
  4. `Customer Insights`: Age group and gender breakdown, customer city revenue, and top 10 buyers.

## Dashboard Screenshots

### 1. Executive Overview
![Executive Overview](screenshots/01-executive-overview.png)

### 2. Product Analysis
![Product Analysis](screenshots/02-product-analysis.png)

### 3. Store and Region
![Store and Region](screenshots/03-store-and-region.png)

### 4. Customer Insights
![Customer Insights](screenshots/04-customer-insights.png)

## Repository Contents

* `pbix/NagorikBazarRetail.pbix`: Full Power BI Desktop file
* `pdf/NagorikBazarRetail.pdf`: Exported 4-page PDF report
* `screenshots/`: Power BI Desktop window captures for all 4 pages
* `dataset/`: Source CSV tables (`fact_sales.csv`, `dim_product.csv`, `dim_store.csv`, `dim_customer.csv`)
