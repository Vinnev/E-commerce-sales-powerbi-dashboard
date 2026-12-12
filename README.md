# E-Commerce Sales Analytics Dashboard (Power BI)

Interactive dashboard analysing 50,000 e-commerce orders from 2022 to 2023.

## Dataset
ecommerce sales data from Kaggle

## What the dashboard shows
- 6 KPI cards: Total Revenue, Total Profit, Total Orders, Avg Order Value, Avg Rating, Units Sold
- Monthly revenue trend (2022 vs 2023)
- Revenue by category, orders by payment method, revenue by region
- Revenue by discount level
- Year and Region slicers

## Key insight
Orders stayed at about 8.3K at every discount level (0% to 30%), but revenue fell about 29%. In this data, deeper discounts did not bring more orders.

## Data note
Revenue is evenly spread across categories and regions, and profit is a flat 5% of revenue in this dataset, so no profit charts were built.

## DAX measures
Total Revenue = SUM(Amazon[total_revenue])
Total Profit = SUM(Amazon[profit])
Total Orders = DISTINCTCOUNT(Amazon[order_id])
Avg Order Value = DIVIDE([Total Revenue],[Total Orders])
Avg Rating = AVERAGE(Amazon[rating])
Units Sold = SUM(Amazon[quantity_sold])

## Date table
Date = CALENDAR(DATE(2022,1,1), DATE(2023,12,31))
Columns: YEAR, Month, Month Num. Marked as the date table and linked to order_date.

## Tools
Power BI Desktop, DAX, PowerPoint (custom background)

## Author
Vineeth
