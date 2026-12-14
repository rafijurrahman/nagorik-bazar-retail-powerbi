<p align="left">
  <img src="assets/logo.png" alt="Nagorik Bazar logo (fictional brand)" width="220" />
</p>

# Nagorik Bazar Retail Sales Dashboard (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. Nagorik Bazar is a fictional Bangladeshi retail chain created for portfolio demonstration. No real company, store, or customer data is used.

## Business Context

Retail operations teams need a single view to track revenue growth, seasonal Eid spikes, store profitability, product margins, and repeat customer behavior. Spreadsheets break down once transaction volume passes tens of thousands of rows across multiple branches and payment channels.

This Power BI report models two full years of retail sales (January 2024 to December 2025, BDT) across 12 fictional Nagorik Bazar stores in Bangladesh.

## Headline Numbers (2024–2025)

| Metric | Value | Notes |
|---|---|---|
| Total Revenue | ৳185M | Across 50K orders and 75K units sold |
| Gross Profit & Margin | ৳70M (37.8%) | Calculated across 300 products |
| Year-over-Year Growth | +20.6% | ৳84.0M (2024) to ৳101.2M (2025) |
| Active Customers | 6,578 | ৳3,718 average order value (AOV) |
| Returning Customer Revenue | ৳160M | Compared to ৳25M from new customers |
| Payment Mix | Cash 36.1%, Card 28.7%, bKash 25.3%, Nagad 9.9% | Mobile wallets account for 35.2% of revenue |

## Data Model & Power BI Engineering

* **Star Schema:** Built a central `fact_sales` table (50,052 rows) connected via single-direction many-to-one relationships to `dim_product` (300 SKUs), `dim_store` (12 branches), `dim_customer` (8,000 customers), and a DAX `dim_date` calendar table.
* **DAX Measures:** Authored measures for Total Revenue, Gross Profit, Gross Margin %, YoY Revenue Growth %, Top 10 Products Share %, Weekend (Fri–Sat) vs Weekday Revenue, and New vs Returning Customer Revenue.
* **Custom Brand Theme:** Applied `assets/nagorik-bazar-powerbi-theme.json` (deep green `#0B5D3B`, amber `#F2A900`, teal `#15917B`, cream `#F7F3E8`) so charts and tables stay visually consistent across all four pages.

## Key Findings

1. **Eid Seasonality Drives Sharp Peaks:** Monthly revenue spikes clearly during Eid shopping windows in 2024 and 2025, while non-peak months hold steady between ৳5M and ৳8M.
2. **Pareto Product Concentration:** The top 10 products out of 300 SKUs generate 50.1% of total revenue. Leading items include Men's Silk-Blend Panjabi (৳24.6M), Smart TV 55 inch Pro S20 (৳20.6M), and Cotton Bedsheet Set (৳18.2M).
3. **Dhaka Leads Store Volume:** Dhanmondi Flagship ranks #1 at ৳26,837,423 (37.5% margin, +27.1% YoY), followed by Uttara at ৳20,542,413 and Chattogram GEC at ৳19,254,242.
4. **Repeat Buyers Anchor Revenue:** Returning customers contribute ৳160M of the ৳185M total, with the 25–34 age group forming the largest spending segment.

## Report Pages

### 1. Executive Overview
Tracks headline KPIs, monthly revenue trends, category mix, payment method share, Friday–Saturday weekend vs weekday revenue, and 2024 vs 2025 performance.

![Executive Overview](screenshots/01-executive-overview.png)

### 2. Product Analysis
Breaks down the top 10 products by revenue, category and subcategory treemap share, average discount (5.9%), and a gross margin % vs revenue scatter plot across subcategories.

![Product Analysis](screenshots/02-product-analysis.png)

### 3. Store and Region
Compares regional and city revenue alongside a 12-store ranking table showing orders, revenue, gross profit, margin %, and YoY growth.

![Store and Region](screenshots/03-store-and-region.png)

### 4. Customer Insights
Segments revenue by age group and gender, customer city distribution, and lists the top 10 buyers by lifetime revenue.

![Customer Insights](screenshots/04-customer-insights.png)

## How to Open & Explore

1. Download `pbix/NagorikBazarRetail.pbix` and open it in **Power BI Desktop**.
2. To inspect the raw tables or reload data, use the CSV files inside `dataset/`.
3. For a quick static read without Power BI Desktop, open `pdf/NagorikBazarRetail.pdf`.

## Repository Structure

```text
nagorik-bazar-retail-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # fact_sales.csv, dim_product.csv, dim_store.csv, dim_customer.csv
├── pbix/            # NagorikBazarRetail.pbix
├── pdf/             # NagorikBazarRetail.pdf (4-page export)
├── screenshots/     # Power BI Desktop window captures (4 pages)
└── README.md
```
