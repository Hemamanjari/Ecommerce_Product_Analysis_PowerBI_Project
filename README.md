                              Ecommerce Product Analysis (Power BI)
This project provides an end-to-end Power BI dashboard analysing ecommerce performance.
It combines transactions, customers, products, stores, returns, and calendar data into an interactive report to uncover sales trends, customer behavior, and product insights.

Purpose
      •	Deliver a unified view of ecommerce performance.
      •	Track key KPIs such as sales, revenue, profit, customer growth, and returns.
      •	Identify top-performing products, customers, and regions.
      •	Support business decision-making with actionable insights.

Data Understanding
    Datasets Used
          1.	Transactions (1997, 1998) → Sales transactions with product, customer, store, and quantity info.
          2.	Customers → Demographics (income, gender, marital status, education, card type, etc.).
          3.	Products → Product details (brand, SKU, retail price, cost, recyclable/low fat flag).
          4.	Stores → Store attributes (location, size, type, open/remodel dates).
          5.	Regions → Sales regions/districts.
          6.	Returns → Returned products by store, product, and date.
          7.	Calendar → Date dimension for time-based analysis.
Data Model
        •	Transactions fact table links to:
o	Products (via product_id)
o	Customers (via customer_id)
o	Stores → Regions (via store_id and region_id)
o	Calendar (via transaction_date)
•	Returns links back to Products and Stores for return rate analysis.

Measures & KPIs
  The Power BI model calculates:
            •	Total Sales (Revenue) = Quantity × Product Retail Price
            •	Total Cost = Quantity × Product Cost
            •	Total Profit = Revenue – Cost
            •	Profit Margin % = (Profit ÷ Revenue)
            •	Total Orders = count of transactions
            •	Quantity Sold = sum of units sold
            •	Customer Count = distinct customers
            •	Average Order Value (AOV) = Revenue ÷ Orders
            •	Return Rate = (Returned Quantity ÷ Quantity Sold)
            •	Category / Brand Contribution % = share of sales by category or brand
            •	Customer Segmentation Metrics: repeat vs. new, income-based breakdowns

Dashboards & Insights
    🔹 1. Exec Dashboard
            •	Purpose: Overview of KPIs
            •	Insights: Revenue growth, profit margins, sales trends
        Action: Track business health, monitor top regions/products
    🔹 2. Map Dashboard
            •	Purpose: Geographic sales distribution
            •	Insights: Strong vs. weak sales regions
        Action: Invest in underperforming regions; strengthen supply in high-demand areas
    🔹 3. Product Details
            •	Purpose: Product-level profitability & sales
            •	Insights: Top sellers, underperforming SKUs, margin drivers
        Action: Promote high-margin products, discontinue weak performers
    🔹 4. Customer Details
            • 	Purpose: Customer segmentation & behavior
            •	Insights: Repeat vs. new customers, income/education-based patterns
          Action: Launch loyalty programs, tailor promotions by demographics

Recommendations
      •	Expand in High-Performing Regions: Scale marketing and logistics in revenue hotspots.
      •	Optimize Product Portfolio: Focus on high-margin categories; reduce low-profit SKUs.
      •	Boost Customer Retention: Personalized offers for repeat buyers; re-engagement campaigns for lapsed customers.
      •	Monitor Returns: Identify patterns in returned items to improve quality and reduce loss.
