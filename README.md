<p align="left">
  <img src="assets/logo.png" alt="Nagorik Bazar logo (fictional brand)" width="220" />
</p>

# Nagorik Bazar Retail Sales Performance: Case Study (Sample Data Project)

> **Sample Data Notice:** This is a **Sample Data Project**. Nagorik Bazar is a fictional Bangladeshi retail chain created for portfolio demonstration. Store names, product labels, and transaction records are synthetic sample data. No real business or customer data is used.

## 1. Business Problem

Nagorik Bazar operates 12 retail branches across Bangladesh (4 in Dhaka, 2 in Chattogram, and 1 each in Khulna, Sylhet, Rajshahi, Barishal, Cumilla, and Narayanganj) selling fashion, footwear, electronics, home & living, and accessories.

Management lacked a unified view across stores and product lines. Key questions remained hard to answer quickly from raw transaction exports:
* How much of annual growth comes from Eid shopping peaks vs steady baseline demand?
* Which stores generate strong gross margin vs high discounting?
* Which products and repeat buyers account for the bulk of revenue?
* How do payment preferences (Cash, Card, bKash, Nagad) shift across ticket sizes?

## 2. Dataset & Star Schema

The model covers two full calendar years (January 1, 2024 to December 31, 2025) in BDT across four source CSV tables plus a DAX calendar table:

| Table | Role | Rows | Key Columns |
|---|---|---|---|
| `fact_sales` | Fact table | 50,052 | `sale_id`, `date`, `product_id`, `store_id`, `customer_id`, `quantity`, `unit_price`, `discount_pct`, `payment_method` |
| `dim_product` | Product lookup | 300 | `product_id`, `product_name`, `category`, `subcategory`, `brand`, `cost_price`, `list_price` |
| `dim_store` | Branch lookup | 12 | `store_id`, `store_name`, `city`, `region` |
| `dim_customer` | Buyer lookup | 8,000 | `customer_id`, `customer_name`, `gender`, `age_group`, `city`, `signup_date` |
| `dim_date` | DAX calendar | 731 | `Date`, `Year`, `Month`, `Year-Month`, `Day Type` (Weekday vs Fri–Sat Weekend) |

All dimension tables connect to `fact_sales` on their primary keys with single-direction one-to-many filters.

## 3. Modeling, DAX & Design Decisions

* **Line-Level Revenue & Cost Logic:** Revenue per transaction line is calculated net of discount (`quantity * unit_price * (1 - discount_pct / 100)`), and cost is derived via `dim_product[cost_price]` (`quantity * cost_price`).
* **Time Intelligence & Calendar Logic:** Added a dedicated `dim_date` table to support Year-over-Year (YoY) revenue growth (`+20.6%`) and Bangladesh weekend analysis (Friday–Saturday vs Sunday–Thursday).
* **Outlier & Bulk Order Awareness:** The dataset includes 25 bulk orders (quantities of 10–40) and 2 deliberate unit-price entry outliers on low-cost items, preserved in the model so margin and AOV checks behave like real retail data.
* **Custom Brand Theme:** Imported `assets/nagorik-bazar-powerbi-theme.json` (deep green `#0B5D3B`, dark green `#073B26`, amber `#F2A900`, teal `#15917B`, cream `#F7F3E8`) for consistent visual hierarchy.

## 4. Key Analytical Findings

1. **Strong YoY Growth with Sharp Eid Seasonality:** Total revenue reached **৳185,214,098 (৳185M)** across 50K orders and 75K units sold, growing **+20.6%** from ৳84.0M (2024) to ৳101.2M (2025). Monthly revenue peaks around Eid al-Fitr (March–April 2024, March 2025 at ৳10.82M) and Eid al-Adha (May–June), while dipping in February and August 2024.
2. **Discounting Compresses Margins During Peak Months:** Overall gross margin sits at **37.8%** (৳70M gross profit). Average discounts rise to **8.7%** during Eid and promotional periods vs **4.1%** in normal months, creating a measurable trade-off between volume and margin.
3. **Pareto Product Concentration:** Out of 300 SKUs, the top 10 products alone generate **50.1%** of total revenue, led by *Men's Silk-Blend Panjabi – Olive, S* (৳24.6M), *Smart TV 55 inch Pro S20* (৳20.6M), and *Cotton Bedsheet Set – Burgundy* (৳18.2M).
4. **Store Performance & Regional Split:** Dhaka leads regional revenue (৳94M), with *Nagorik Bazar Dhanmondi Flagship* ranking #1 at ৳26,837,423 (7,078 orders, 37.5% margin, +27.1% YoY), followed by *Uttara* (৳20.54M) and *Chattogram GEC* (৳19.25M).
5. **Returning Customers Anchor Revenue:** Out of 8,000 registered customers, **6,578** placed orders (৳3,718 AOV). Returning buyers contribute **৳160M** compared to **৳25M** from new customers, with the 25–34 age group driving the largest share.
6. **Payment & Weekend Behavior:** Cash (36.1%), Card (28.7%), bKash (25.3%), and Nagad (9.9%) split total revenue, while Friday–Saturday weekends generate ৳65.1M (35.1%) vs ৳120.1M on weekdays.

## 5. Business Recommendations

* **Protect Margin in Eid Windows:** Replace flat storewide discounts during peak Eid weeks with targeted bundle pricing on high-margin Fashion and Home & Living items.
* **Prioritize Inventory for the Top 10–20% SKUs:** Focus stock replenishment at Dhanmondi, Uttara, and Chattogram GEC on the top Pareto SKUs that drive half of total revenue.
* **Expand Retention Loops:** Since returning buyers account for 86.4% of revenue (৳160M of ৳185M), invest in loyalty incentives for second-time buyers in the 25–34 demographic.

## 6. Report Pages & Power BI Desktop Captures

### Page 1: Executive Overview
Headline KPIs, 24-month revenue trend, category breakdown, payment method donut, weekend vs weekday split, and yearly revenue vs gross profit.

![Executive Overview](screenshots/01-executive-overview.png)

### Page 2: Product Analysis
Top 10 products by revenue, category and subcategory treemap, average discount %, and gross margin % vs revenue scatter plot across subcategories.

![Product Analysis](screenshots/02-product-analysis.png)

### Page 3: Store and Region
Revenue by region and store city alongside a 12-store ranking table showing orders, revenue, gross profit, margin %, and YoY growth.

![Store and Region](screenshots/03-store-and-region.png)

### Page 4: Customer Insights
Age group and gender breakdown, customer city spend, new vs returning revenue, and top 10 buyers by lifetime value.

![Customer Insights](screenshots/04-customer-insights.png)

## 7. How to Open & Explore

1. Download `pbix/NagorikBazarRetail.pbix` and open it in **Power BI Desktop**.
2. Inspect the source CSV tables inside `dataset/`.
3. Open `pdf/NagorikBazarRetail.pdf` for a static 4-page export.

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
