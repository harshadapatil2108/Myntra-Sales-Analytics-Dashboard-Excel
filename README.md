**🛍️Myntra E-commerce Sales Analytics Dashboard (Excel)**

End-to-End Data Analysis Project: data cleaning, 6 interactive dashboards and business insights on Myntra seller data for January to March 2026.

**📁 Project Structure**

├── Myntra_Sales_Analytics_Dashboard.xlsx   # Cleaned data, PivotTables and dashboards
├── 1_excel-_overview.png ... 7_excel-revenue.png   # Dashboard screenshots
└── README.md

**🎯 Project Overview**

This project analyses 5,250 order lines to answer key business questions:

Orders: How many orders are delivered, cancelled or returned?
Product: Which brands, categories, styles and sizes sell the most?
Delivery: Why are customers returning products?
Settlement: How much payment is settled and how much is pending?
Time: When do customers order the most?
Revenue: How do discounts and returns affect earnings?

🧹 **Part 1: Data Cleaning**

Step	What was done
Orders	Merged order report with order flow data on order_release_id and added derived flags
Order flow	Dropped empty and constant columns
Returns	Checked duplicates, standardised and grouped return reasons
Settlements	Stacked 12 files into one table and resolved 1,386 duplicate records
Non-order settlement	Parsed note type and note date, dropped a constant column

**📊 Part 2: Dashboards**

1. Orders & Fulfilment
KPIs: Total Orders · Delivered · Cancelled · RTO · Returns Monthly orders and sales trend, top 5 states, order status, product categories, top 5 styles.
Orders Dashboard

**2. Product & Brand Performance**

KPIs: Total Brands · Article Types · Styles · Top Brand · Top Article Type Revenue share by brand, delivered orders by article type, size-wise orders, orders by brand.
Product Dashboard

**3. Delivery & Returns**

KPIs: Total Delivered · Delivery Rate · RTO · RTO Rate · Returns Monthly deliveries, orders by courier, delivery status by state, top return reasons.
Delivery Dashboard

**4. Settlement & Payout**
KPIs: Settled Amount · Pending Amount · Settled Orders · Pending Orders · Return Deduction Monthly settlement, settled vs pending, deductions by brand, settlement and pending amount by article type.
Settlement Dashboard

**5. Time Analysis**

KPIs: Total Orders · Revenue · Weekend Orders % · Peak Weekday · Peak Hour Monthly orders and revenue trend, orders by weekday, weekday vs month.
Time Dashboard

**6. Revenue**

KPIs: Gross MRP · Total Discount · Total Revenue · Return Value · Net Revenue Order value vs returns, order value by brand, revenue by article type, top 10 states.
Revenue Dashboard

**💡 Key Business Insights**

✅ 4,510 of 5,250 orders were delivered (86%); 640 were cancelled and 100 were RTO
✅ Returns are a major problem: about 34% of delivered orders were returned
✅ Size/fit is the top return reason (about 62% of customer returns)
✅ Tops make up about 74% of orders
✅ KATLINE brings about 95% of orders
✅ Maharashtra is the top state with 1,179 orders
✅ March was the strongest month, with orders up about 80% from February
✅ Sunday is the busiest day and 10 PM is the peak ordering hour

**📌 Recommendations**
Improve size charts and product fit details to reduce returns
Promote more categories and the second brand to reduce dependency
Plan stock and campaigns around weekends and late evenings
Track pending settlements regularly

**🛠️ Tools Used**
Microsoft Excel · PivotTables · PivotCharts · Slicers · SUMIFS · GETPIVOTDATA

**👩‍💻 Author**
Harshada Vinod Patil Aspiring Data Analyst, Surat
