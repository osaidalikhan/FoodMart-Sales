# Retail Dashboard: FoodMart Sales (Power BI)

## Objective
Power BI dashboard designed to provide comprehensive overview of of revenue, profitability, customers, and
regional performance, with drill-down from country to region to city
and a month-over-month performance summary.

## Dataset
FoodMart retail sales data (1998): stores across USA, Mexico, and Canada.
Tables: Sales, Customers, Stores, Products, Date

## Tools
Power BI Desktop, Power Query, DAX, Data Modeling (Star Schema)

## Dashboard Pages
1. **Executive Overview**: KPI sidebar, revenue vs profit trend, revenue
   composition (Country → Region), regional profitability matrix,
   top markets, monthly executive summary
2. **Transaction Performance**: Filters: Region search, Store Name, Year

## Key Insights
- Total revenue of $1.2M with a 59.7% gross margin ($715.7K gross profit)
- The USA drives 51% of revenue, Mexico 40%, Canada 9%
- The North West region alone contributes $441.8K, about 37% of total revenue
- Central West contributes only $4.9K, so it's worth reviewing whether the store is underperforming
- The top 6 cities generate about 34% of revenue, led by Hidalgo ($110.8K)
- December sales of $120.2K were up 5.6% on November, with profit up 5.6%
- Average order value is about $31.7 (1.2M / 37.9K orders)

## DAX Measures
```DAX
Total Sales = SUM(Sales[Revenue])
Gross Profit = SUM(Sales[Revenue]) - SUM(Sales[Cost])
Gross Margin % = DIVIDE([Gross Profit], [Total Sales])
Total Customers = DISTINCTCOUNT(Sales[CustomerID])
Revenue per Customer = DIVIDE([Total Sales], [Total Customers])
```

## Data Preparation
Organize raw sales data for analysis and dashboard development using Power Query steps which includes joins, type fixes and date table.


## Recommendations
- Review the Central West store(s): very low revenue compared with other regions
- Replicate what works in top cities (Hidalgo, Merida) in similar markets
- Plan inventory and promotions for the Nov-Dec peak
