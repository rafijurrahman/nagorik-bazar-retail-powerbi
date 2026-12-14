<p align="left">
  <img src="assets/logo.png" alt="Nagorik Bazar logo (fictional brand)" width="220" />
</p>

# Nagorik Bazar Retail Sales Performance (Sample Data Project)

## Business Problem

Nagorik Bazar sells fashion, electronics, footwear, home goods, and accessories across 12 stores in Bangladesh: four in Dhaka, two in Chattogram, and one each in Khulna, Sylhet, Rajshahi, Barishal, Cumilla, and Narayanganj. Between January 2024 and December 2025, the chain recorded 50,052 transaction lines worth ৳185.2M in revenue.

Raw POS exports left management guessing on four operational fronts:

* Order counts mismatched actual customer bills. Counting rows in `fact_sales.csv` reports 50,052 orders. That overcounts reality because one shopper buying two items on the same receipt generates two `sale_id` rows. Management needed true basket volume and genuine average order value.
* Holiday growth hid margin leakage. Revenue climbs fast ahead of Eid, yet storewide discounts expand across every shelf during those weeks. Branch heads could not tell whether peak months generated healthy profit or simply traded margin for foot traffic.
* Counter volume masked where high-ticket money settled. Cash and mobile wallets dominate line-item counts at checkout. Management lacked a revenue-weighted breakdown showing how cards carry expensive electronics baskets.
* Member signups overstated active loyalty. The CRM table holds 8,000 customer registrations, yet raw counts never showed how many registered shoppers returned to buy again.

I built a 4-page Power BI Desktop report on top of a star-schema model (`fact_sales`, `dim_product`, `dim_store`, `dim_customer`, and a DAX `dim_date` calendar) to answer these questions directly from the ledger.

---

## Key Analytical Findings

### 1. Order grain correction and overall scale
Combining `customer_id`, `date`, and `store_id` into a composite `basket_key` collapses 50,052 SKU lines into 49,809 distinct orders across 74,562 units sold. Net revenue reached ৳185,214,098, generating ৳69,979,138 in gross profit (37.8% gross margin) and a true average order value of ৳3,718. Year-over-year revenue grew +20.6%, moving from ৳83,977,886 in 2024 to ৳101,236,212 in 2025.

### 2. Two Eid cycles, an August dip, and discount erosion
Demand swung sharply across the 24-month timeline. Monthly sales dropped to ৳4.69M in February 2024, jumped to ৳9.37M in March 2024 ahead of Eid al-Fitr, then slid back to ৳4.70M during the August 2024 slowdown. Peaks climbed higher in 2025: March 2025 hit ৳10.82M (the highest month on record), May reached ৳10.02M, and December closed at ৳10.22M.

Discounts tell the second half of that curve. Markdowns average 4.1% during regular weeks and rise to 8.7% across Eid sale windows. Stores gain heavy volume in March and May, yet gross margin softens whenever blanket discounts cover shelves that sell at full price. Across the week, Bangladesh's Friday–Saturday weekend accounts for ৳65.1M (35.1% of revenue) against ৳120.1M from Sunday through Thursday.

### 3. Cash dominates checkouts, cards capture electronics tickets
Look at raw transaction rows and Cash leads at 42.8%, ahead of bKash (28.3%), Card (17.0%), and Nagad (11.9%). Weigh those same checkouts by net revenue and the ranking shifts sharply:
* Cash: 36.1% of revenue (৳67M)
* Card: 28.7% of revenue (৳53M)
* bKash: 25.3% of revenue (৳47M)
* Nagad: 9.9% of revenue (৳18M)

Cards move up eleven percentage points because shoppers pay cash or bKash for daily apparel and pull out bank cards for ৳54,999 Smart TVs. One electronics checkout moves revenue as much as thirty small clothing baskets.

### 4. Ten SKUs carry half of sales (plus two cashier entry errors)
Out of 300 active SKUs, the top 10 products bring in 50.1% of total revenue. Men's Silk-Blend Panjabi (Olive, S) leads the company at ৳24.6M, followed by Smart TV 55 inch Pro S20 (৳20.6M) and Cotton Bedsheet Set (Burgundy, ৳18.2M). Revenue drops steeply right after third place, falling to ৳7.1M for #4 (Men's Denim Jeans, White, XXL).

Auditing `fact_sales[unit_price]` against `dim_product[list_price]` surfaced 25 legitimate bulk orders (up to 37 units per line) alongside two POS entry errors where a cashier typed an extra zero:
* `sale_id` 15905 (2 Oct 2024): Wall Clock (Ash Grey, list price ৳1,499) billed at ৳14,990.
* `sale_id` 25701 (25 Feb 2025): Men's Denim Jeans (White, XXL, list price ৳1,499) billed at ৳14,990 before a 15% discount (৳12,741.50).

Together those two typos total ৳27,731.50 on a ৳185.2M ledger (0.015% of revenue). I kept them inside `fact_sales` so the audit view documents real POS entry behavior.

### 5. Dhanmondi leads branch revenue while store margins hold steady
Dhaka's four branches generate ৳94M combined, led by Nagorik Bazar Dhanmondi Flagship at ৳26,837,423 (7,078 orders, 37.5% margin, +27.1% YoY). Uttara sits second at ৳20,542,413 (+14.8% YoY), and Chattogram GEC leads outside Dhaka at ৳19,254,242 (+17.0% YoY). Even the smallest store, Barishal Sadar Road (৳9,984,673, +24.7% YoY), runs at 37.8% margin. Across all 12 branches, gross margin holds within a tight band between 37.2% and 38.6%.

### 6. Repeat buyers anchor the business
Out of 8,000 people in `dim_customer`, 1,422 never placed an order. Among the 6,578 active buyers, returning visits bring in ৳160M of revenue against ৳25M from initial purchase dates. Shoppers aged 25–34 form the largest spending cohort, led at the top end by lifetime buyer Shahin Mridha (Cumilla, 46 orders, ৳308,386).

---

## Business Recommendations

1. Move top Pareto SKUs off flat 8.7% Eid markdowns. Nagorik Bazar draws heavy foot traffic before Eid on its own. Keeping Men's Silk-Blend Panjabi, Smart TV 55 inch Pro S20, and Cotton Bedsheet Set on bundle offers preserves profit at Dhanmondi and Uttara while saving deeper discounts for slower stock.
2. Put an automated price-check rule on POS checkouts. Errors like `sale_id` 15905 (৳14,990 billed on a ৳1,499 clock) slip through when unit prices have zero bounds. Triggering a cashier confirmation popup whenever `unit_price` exceeds `list_price` by more than 20% stops 10x billing mistakes at the register.
3. Run an activation campaign for the 1,422 dormant signups. Nearly 18% of registered members have zero purchases, while repeat buyers generate 86.4% of company revenue (৳160M of ৳185M). Sending a first-order bKash cashback voucher within 14 days of registration directly addresses the drop-off before first purchase.
4. Front-load Electronics and Fashion stock ahead of March and May. March 2025 hit ৳10.82M against February's ৳6.09M baseline. Dhanmondi Flagship, Uttara, and Chattogram GEC need higher safety stock six weeks ahead of Eid windows, paired with expanded Friday–Saturday staffing to handle the weekend rush (35.1% of weekly revenue).
5. Pair Card installment offers with high-ticket Electronics. Cards pull in 28.7% of total revenue from only 17.0% of transactions. Zero-interest EMI on TVs over ৳35,000 supports the exact payment channel shoppers already reach for on big purchases.

---

## Data Model & DAX Implementation

I joined `fact_sales` (50,052 rows) to `dim_product` (300 rows), `dim_store` (12 rows), `dim_customer` (8,000 rows), and a DAX `dim_date` table covering 2024–2025 with single-direction many-to-one filters. Theme colors come from `assets/nagorik-bazar-powerbi-theme.json`.

Three DAX choices handle the tricky edge cases:

```dax
Orders = DISTINCTCOUNT ( fact_sales[basket_key] )

Revenue YoY % =
VAR MaxYr = MAX ( dim_date[Year] )
VAR CurRev =
    IF (
        HASONEVALUE ( dim_date[Year] ),
        [Total Revenue],
        CALCULATE ( [Total Revenue], dim_date[Year] = MaxYr )
    )
VAR PrevRev = [Revenue Previous Year]
RETURN
IF ( PrevRev > 0, DIVIDE ( CurRev - PrevRev, PrevRev ), BLANK () )

New Customer Revenue =
SUMX (
    FILTER (
        fact_sales,
        fact_sales[date] = RELATED ( dim_customer[first_purchase_date] )
    ),
    fact_sales[quantity] * fact_sales[unit_price] * ( 1 - fact_sales[discount_pct] / 100 )
)
```

* `Orders` counts `basket_key` (`customer_id | date | store_id`) so multi-item receipts count once.
* `Revenue YoY %` branches on `HASONEVALUE ( dim_date[Year] )` so the headline `+20.6%` KPI card still compares 2025 against 2024 when the Year slicer sits on "All".
* `New Customer Revenue` matches `fact_sales[date]` to `first_purchase_date`, since members often sign up weeks before their first purchase.

---

## Report Pages & Power BI Desktop Captures

### 1. Executive Overview
Tracks headline KPIs, the 24-month Eid and August 2024 trend, category revenue, payment revenue share, Friday–Saturday weekend splits, and 2024 vs 2025 totals.

![Executive Overview](screenshots/01-executive-overview.png)

### 2. Product Analysis
Shows top 10 SKUs by revenue, the 50.1% top-ten concentration metric, category and subcategory treemap share, 5.9% average discount, and gross margin % vs revenue across subcategories.

![Product Analysis](screenshots/02-product-analysis.png)

### 3. Store and Region
Compares regional and city totals against a 12-store table ranking revenue, gross profit, margin %, orders, and YoY growth.

![Store and Region](screenshots/03-store-and-region.png)

### 4. Customer Insights
Breaks down revenue by age group and gender, maps spend by customer city, separates ৳25M new revenue from ৳160M returning revenue, and lists top 10 lifetime buyers.

![Customer Insights](screenshots/04-customer-insights.png)

---

## How to Open & Files Included

1. Download `pbix/NagorikBazarRetail.pbix` and open it in Power BI Desktop.
2. Inspect the source CSVs inside `dataset/` or open `pdf/NagorikBazarRetail.pdf` for a static 4-page export.

```text
nagorik-bazar-retail-powerbi/
├── assets/          # Brand logos (PNG/SVG) and Power BI theme JSON
├── dataset/         # fact_sales.csv, dim_product.csv, dim_store.csv, dim_customer.csv
├── pbix/            # NagorikBazarRetail.pbix
├── pdf/             # NagorikBazarRetail.pdf (4-page export)
├── screenshots/     # Power BI Desktop window captures (4 pages)
└── README.md
```

---

> **Sample Data Notice:** This is a Sample Data Project. Nagorik Bazar is a fictional Bangladeshi retail chain created for portfolio demonstration. Store names, product labels, customer records, and transactions are synthetic sample data. No real business or customer data is used.
