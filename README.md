# Sales Forecasting & Business Intelligence Dashboard (Power BI)

## Project Overview
This project analyzes historical mobile sales data to generate business insights and forecast future sales performance using Power BI. The goal was to design an interactive business intelligence dashboard to support data-driven decision making.

## Tools & Technologies
- Power BI
- DAX (Data Analysis Expressions)
- Data modeling
- Time-series forecasting
- Business intelligence visualization

## Dataset
The dataset contains mobile sales transactions including:

- Transaction ID
- Date
- Product brand and model
- Units sold
- Revenue
- Customer demographics
- Payment methods
- Geographic locations

The dataset covers the first seven months of 2024. :contentReference[oaicite:1]{index=1}

## Data Model
The Power BI model includes:

- **mobile_sales fact table** storing transaction records
- **Calendar dimension table** enabling time-based analysis
- **Measures table** containing DAX calculations for KPIs

This structure supports efficient analysis and forecasting. :contentReference[oaicite:2]{index=2}

## Forecasting Approach
Power BI’s built-in time-series forecasting tool was used to predict sales performance for the next five months with a 95% confidence interval. The model detects seasonal patterns and trends in historical sales data. :contentReference[oaicite:3]{index=3}

## Key Insights

### Sales Trend
Sales revenue peaked in January at approximately $6.26M and declined steadily until July, with forecasts indicating further decline in upcoming months. :contentReference[oaicite:4]{index=4}

### Customer Segmentation
Customers were segmented based on age, gender, and payment behavior. The **46–60 age group generated the highest revenue (34.4%)**, showing strong purchasing power. :contentReference[oaicite:5]{index=5}

### Product & Brand Performance
The best-selling model was **“Fine” with 278 units sold**, and **Johnson LLC generated the highest revenue** among brands. :contentReference[oaicite:6]{index=6}

### Geographic Insights
Lake Amanda generated the highest revenue among all locations, indicating strong regional demand. :contentReference[oaicite:7]{index=7}

## Scenario Simulation
A “What-If” analysis was implemented using Power BI parameters to simulate changes in price and sales volume. For example, a **12% price decrease could reduce revenue by approximately $4.79M**, highlighting revenue sensitivity to pricing decisions. :contentReference[oaicite:8]{index=8}

## Business Recommendations
- Focus marketing efforts on high-value age groups (46–60)
- Promote top-performing product models
- Adjust pricing strategies carefully due to revenue sensitivity
- Implement targeted marketing strategies by location and customer segment

## Project Context
This project was completed as part of a Data Warehousing and Visualization course where I developed the dashboard, built the data model, and interpreted analytical insights.
