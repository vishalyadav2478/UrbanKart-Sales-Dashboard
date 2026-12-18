# UrbanKart Sales Dashboard | Power BI

An interactive Power BI dashboard built on two years of sales data (Jan 2024 to Dec 2025) of **UrbanKart**, an Indian online retailer. UrbanKart sells Electronics, Home Decor, Kitchen, Personal Care and Fitness products through its Website, Mobile App, Amazon and Flipkart. The dashboard finds why profit is not growing as fast as revenue and turns the data into three clear recommendations.

**Tools used:** Power BI Desktop, Power Query (M), DAX, Excel

## Business Problems

1. Revenue is growing, but profit is not growing at the same pace.
2. Monthly sales targets are being missed.
3. Some popular products sell a lot but earn very little profit.
4. Marketplaces (Amazon, Flipkart) need heavy discounts, which hurts margin.
5. Returns are high and the reasons are not tracked clearly.
6. Delivery is slow in some regions.

## About the Data

The data comes as one Excel workbook (also available as CSV files) with 6 tables. Both formats contain identical data.

| Table | Rows | Columns |
|---|---|---|
| Sales | 15,882 | Order ID, Order Date, Delivery Date, Customer ID, Product ID, Sales Channel, Payment Mode, Quantity, Unit Price, Discount |
| Customers | 2,500 | Customer ID, Customer Name, Gender, Age, City, State, Region, Signup Date |
| Products | 41 | Product ID, Product Name, Category, Sub-Category, Unit Price, Cost Price |
| Returns | 1,555 | Return ID, Order ID, Product ID, Return Date, Return Reason |
| Targets | 24 | Month, Sales Target |
| Date | 731 | Date, Year, Quarter, Month No, Month, Day Name |

**Quick facts:**
- Sales is the main table: one row per order line, covering 9,500 unique orders.
- Order period: January 2024 to December 2025.
- 5 product categories with 15 sub-categories (41 products).
- 4 sales channels: Website, Mobile App, Amazon, Flipkart.
- 4 payment modes: UPI, Card, Cash on Delivery, Net Banking.
- Customers aged 18 to 59, across 4 regions (North, South, East, West), 16 states and 20 cities.
- Returns has 5 return reasons: Defective, Changed mind, Damaged, Not as described, Late delivery.
- Targets holds one monthly sales target for each of the 24 months.
- Delivery time in the data ranges from 1 to 9 days.

## Data Cleaning (Power Query)

| Table | Problem | Fix |
|---|---|---|
| Sales | 28 duplicate rows | Removed duplicates (15,882 to 15,854 rows) |
| Sales | Payment Mode had 16 different spellings | Trimmed, cleaned and standardised to 4 values |
| Sales | No delivery information | Added Delivery Days and Delivery Speed (On time = up to 4 days, Late = 5 days or more) |
| Sales | Returns stored separately | Merged Returns into Sales (Order ID + Product ID) and added an Is Returned (Yes/No) column |
| Customers | City in mixed case with extra spaces | Trimmed and capitalised each word |
| Customers | 60 blank Gender values | Replaced with "Not specified" |
| Customers | No age bands | Added Age Group (18-24, 25-34, 35-44, 45+) |
| Products | 2 Kitchen products with blank Cost Price | Filled using the average Kitchen cost-to-price ratio (about 0.5612) |
| Returns | Return Date stored as text (dd-mm-yyyy) | Converted to Date using the English (India) locale |
| Date, Targets, Customers | Date columns loaded as whole numbers | Changed to Date type |

## Data Model

A star schema with Sales as the fact table, connected to Date, Customers, Products and Targets. All relationships are one-to-many with single-direction filtering. Returns is merged into Sales, so it is not loaded as a separate table.

- Date to Sales (Order Date)
- Date to Targets (Month)
- Customers to Sales (Customer ID)
- Products to Sales (Product ID)

## DAX Measures

All measures are stored in one table called Measures.

- **Total Revenue:** quantity x unit price x (1 - discount), summed
- **Total Cost, Total Profit, Profit Margin %**
- **Total Orders, Active Customers, Average Order Value**
- **Average Discount %, Average Delivery Days**
- **Return Rate %, Late Delivery %**
- **Revenue LY, YoY Growth %** (same period last year)
- **Sales Target, Target Achievement %**

## Dashboard Pages

The report has 6 pages with a common header and a page navigator.

1. **Overview:** 10 KPI cards, Year slicer, monthly Revenue vs Target chart and the biggest target misses.
2. **Products:** revenue, profit and margin by category and sub-category, and the Top 10 products.
3. **Regions:** revenue, average delivery days and late deliveries by region and state.
4. **Channels:** revenue, discount and margin by sales channel and category.
5. **Returns:** return rate by category, payment mode and delivery speed, plus return reasons.
6. **Insights:** revenue vs profit growth and three recommendations.

**Interactive features:** synced slicers, drill-down, Top N filters, cross-filtering and conditional formatting.

## Key Insights

- Total revenue is about Rs. 2.0 crore, with a profit margin of about 30%. There were 9,500 orders from 1,819 active customers, and the average order value is Rs. 2,100.69.
- Revenue grew 25.5% in 2025, but profit grew only about 18%. Margin fell from 31.0% to 29.1%.
- Only 9 of 24 months met the sales target. 2025 reached 95.0% of its target.
- Electronics earns Rs. 43.7L in revenue but only a 6.4% margin. Power Bank 10000mAh (1.5%) and Smart Watch (9.6%) are top sellers with very low margin.
- Flipkart gives the highest discount (21.4%) and earns the lowest margin (25.2%). Website gives 11.5% discount and earns 33.4%.
- East is the slowest region at 4.9 days, and about 65.6% of East orders are late.
- The return rate is 9.8%. Late deliveries are returned 13.7% of the time vs 9.0% for on-time orders. Cash on Delivery returns are 14.3%.

## Recommendations

1. **Fix Electronics margin:** revisit pricing and supplier cost, and cap discounts.
2. **Control marketplace discounts:** cap Flipkart and Amazon discounts, and promote the Website and Mobile App.
3. **Fix East delivery and COD returns:** improve courier coverage in the East and offer incentives for prepaid payment.


- ## Dashboard Screenshots

### 1. Overview
<img src="Overview.png" alt="Overview page" width="900">

### 2. Products
<img src="Products.png" alt="Products page" width="900">

### 3. Regions
<img src="Regions.png" alt="Regions page" width="900">

### 4. Channels
<img src="Channels.png" alt="Channels page" width="900">

### 5. Returns
<img src="Returns.png" alt="Returns page" width="900">

### 6. Insights
<img src="Insights.png" alt="Insights page" width="900">
