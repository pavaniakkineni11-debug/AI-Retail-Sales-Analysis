# AI-Assisted Retail Sales Analysis and Interactive Dashboard

## Project Overview
This project focuses on analysing retail sales data using Microsoft Power BI and AI-assisted data analytics techniques. It provides an interactive dashboard to understand business performance across products, categories, regions and time periods.

## Project Objective
To clean, transform, analyse and visualise retail sales data and generate meaningful business insights to support data-driven decision-making.

## Tools and Technologies
- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)
- ChatGPT (AI Assistance)

## Dataset Description
The project uses two datasets:

**1. Sales Dataset**
- Order ID
- Order Date
- Product ID
- Quantity
- Unit Price
- Sales Amount
- Profit
- Region

**2. Products Dataset**
- Product ID
- Product Name
- Product Category

## Data Cleaning and Transformation
- Handled missing values.
- Removed duplicate records where appropriate.
- Corrected data types.
- Transformed data using Power Query.

## Data Modelling
Created a relationship between Sales and Products tables using Product ID.

## DAX Measures

```dax
Total Sales = SUM(Sales[Sales Amount])

Total Quantity = SUM(Sales[Quantity])

Total Profit = SUM(Sales[Profit])

Total Orders = DISTINCTCOUNT(Sales[Order ID])
```

## Dashboard Features
- Total Sales KPI
- Total Profit KPI
- Total Quantity KPI
- Total Orders KPI
- Category-wise Sales Bar Chart
- Monthly Sales Trend Line Chart
- Region-wise Sales Donut Chart
- Region Slicer
- Product Category Slicer

## AI-Assisted Analytics
ChatGPT was used to:
- Generate analytical questions.
- Assist with DAX calculations.
- Suggest appropriate visualisations.
- Help interpret business insights.

## Project Files
- PowerBI: Completed Power BI report.
- Dataset: Sales and Products datasets.
- Documentation: Project report and AI prompts.
- Screenshots: Dashboard screenshots.

## Conclusion
This project demonstrates how Power BI and AI assistance can be used to analyse retail sales data, identify business trends and support informed business decisions.


## Project Type
Individual Project – AI-Assisted Data Analytics with Power BI
