# NexaMart Retail Sales Performance Analysis

![Excel](https://img.shields.io/badge/Tool-WPS%20Spreadsheet%20%7C%20Excel-green)
![Project](https://img.shields.io/badge/Project-Retail%20Sales%20Analysis-blue)
![Level](https://img.shields.io/badge/Level-Beginner-orange)

## Project Overview

This is my first Excel data analytics portfolio project. I worked on a simulated Nigerian retail business called **NexaMart**, with the objective of analysing its 2025 sales performance and presenting useful business findings through Pivot Tables and an interactive-style dashboard.

The project allowed me to practise spreadsheet data analysis, calculated fields, Pivot Tables, data visualisation and business interpretation.

The dataset contains 240 retail order records covering different products, categories, regions, sales representatives and sales channels.

**Note:** NexaMart is a simulated business, and the dataset was created for educational and portfolio purposes. It does not represent actual company transactions.

## Business Objectives

The objective was to help NexaMart's management understand its sales performance by investigating:

- Monthly sales trends and revenue performance.
- Product and category performance.
- Regional sales contribution.
- Sales representative performance.
- Sales channel performance.

## Tools Used

- WPS Spreadsheets / Excel-compatible spreadsheet tools.
- Pivot Tables.
- Excel formulas and calculated columns.
- Conditional Formatting.
- Charts and data visualisation.
- GETPIVOTDATA for linking dashboard KPIs.

## Dataset Overview

The dataset consists of 240 order records with fields including:

- Order ID and Order Date.
- Product and Product Category.
- Quantity and Unit Price.
- Discount Rate.
- Region and Sales Representative.
- Sales Channel.
- Order Status.

The dataset was intentionally provided without missing values or duplicate order IDs, allowing me to concentrate on validation, calculations and business analysis.

## Data Preparation and Calculations

I inspected the dataset, checked its completeness and uniqueness, and verified the numerical and date fields.

I also worked with calculated columns to derive:

- **Gross Sales:** Quantity × Unit Price.
- **Discount Amount:** Gross Sales × Discount Rate.
- **Net Sales:** Gross Sales − Discount Amount.
- **Order Month:** Used for monthly sales analysis.

For revenue analysis, I used completed orders only.

## Analysis Performed

I created five Pivot Tables to investigate different aspects of the business.

| Analysis | Purpose |
|---|---|
| Monthly Sales Performance | Understand monthly revenue trends. |
| Product Performance | Identify high-revenue products and categories. |
| Regional Performance | Compare revenue across geographical regions and product categories. |
| Sales Representative Performance | Compare total revenue, order volume and revenue per order. |
| Sales Channel Performance | Understand revenue contributions across sales channels. |

## Dashboard

I created a sales performance dashboard containing four KPI cards and five visualisations.

![NexaMart Retail Sales Dashboard](NexaMart_Dashboard.png)

The dashboard includes:

- Total Net Sales.
- Completed Orders.
- Units Sold.
- Average Order Value.
- Monthly Sales Trend.
- Net Sales by Region.
- Net Sales by Product Category.
- Top Five Products by Net Sales.
- Revenue Contribution by Sales Channel.

## Key Findings

The analysis produced the following findings:

| Business Metric | Result |
|---|---:|
| Total Net Sales | ₦35,387,200 |
| Completed Orders | 181 |
| Units Sold | 370 |
| Average Order Value | ₦195,509.39 |
| Highest Sales Month | May 2025 |
| Highest-Revenue Category | Electronics |
| Highest-Revenue Product | Smartphone X |
| Highest-Revenue Region | North West |
| Highest-Revenue Sales Representative | Daniel |
| Highest-Revenue Sales Channel | Website |

Additional observations:

1. May recorded the highest monthly revenue, while December recorded the lowest.
2. Electronics contributed approximately 48.5% of total Net Sales.
3. Smartphone X generated approximately ₦12.72 million in Net Sales.
4. North West narrowly outperformed North Central in total revenue.
5. Website and Mobile App together contributed approximately 65.3% of total Net Sales.

## Business Recommendations

Based on the findings, management could consider:

- Monitoring inventory availability for high-revenue products, particularly Smartphone X.
- Investigating the decline in December sales.
- Reviewing product demand and sales opportunities in weaker-performing regions.
- Investigating returned and cancelled orders across sales channels, particularly the Mobile App.
- Reviewing the company's reliance on Electronics revenue and opportunities to grow other categories.

These recommendations require further investigation before operational decisions are made.

## Skills Demonstrated

Through this project, I practised and developed my understanding of:

- Spreadsheet data validation.
- Calculated columns and Excel formulas.
- Pivot Tables and aggregation.
- Conditional Formatting and heatmaps.
- GETPIVOTDATA.
- KPI cards and dashboard development.
- Data visualisation.
- Business insights and recommendations.

## Project Files

- [Download the Excel Analysis Workbook](NexaMart_Retail_Sales_Analysis.xlsx)
- [View the Dashboard Image](NexaMart_Dashboard.png)

## Learning Reflection

This project represents an important step in my journey towards becoming a data analyst.

As a beginner, I learned how to approach a business problem, work with structured data, calculate business metrics, build Pivot Tables, create a dashboard and communicate findings.

I recognise that there are areas where I can improve, particularly in spreadsheet automation, analytical communication and dashboard design. I intend to build on these skills through more practical projects involving Excel, SQL, Power BI and Python.

**This is the beginning of my data analytics journey, and I look forward to documenting my progress through future projects.**
