# excel-powerquery-sales-dashboard
Transforming raw AdventureWorks data into actionable insights using Excel, Power Query, and Power Pivot with interactive pivot charts and dashboards.
From Raw Data to Insights
Transforming Numbers into Business Intelligence with Power Query, Power Pivot & Excel
Data does not always speak clearly. The role of a data analyst is to give it a voice and turn raw numbers into meaningful insights that support decision-making.
This repository contains two mini-projects based on AdventureWorks, Microsoft’s public sample database, focused on transforming structured data into pivot charts and interactive visualizations using Excel.
📊 Project 1 – Revenue Analysis by Sales Channel (2017–2021)
Tools: Power Query, Power Pivot, Excel
Objective
Compare monthly revenues from Reseller and Internet sales channels, with the ability to filter results by year and region, to support decisions on channel performance and optimization.
Data Preparation (Power Query)
Data cleaning and normalization
Appending Reseller and Internet sales tables
calendar creation through merge with OrderDate
Use of inner joins and left outer joins
Creation of custom columns
Data type optimization and removal of unnecessary fields
Data Modeling & Analysis (Power Pivot)
One-to-many relationships between:
ProductKey → product-level analysis
OrderDate → time-based analysis
SalesTerritoryKey → geographic analysis
Creation of pivot charts with two trend lines (Reseller vs Internet)
Implementation of filters and timelines for year and region selection
Result
An interactive pivot chart that allows:
Month-by-month comparison of sales channels
Year-over-year and region-based analysis
Clear visualization of channel performance trends
📈 Project 2 – Sales Performance Analysis (2023–2025)
Tools: Excel
Objective
Monitor revenue, number of orders, and quantities sold, comparing year-over-year performance using a previous years parameter.
Key Activities
Data cleaning and preparation
Use of advanced Excel formulas:
SUMIF
COUNTIF
VLOOKUP
XLOOKUP
Creation of charts to highlight trends and year-over-year comparisons
Result
Clear and effective visualizations that:
Show variations across years
Highlight trends in revenue, orders, and quantities
Support quick business insights and reporting
🛠 Skills Demonstrated
Power Query: data cleaning, append, merge, joins, custom columns
Power Pivot: temporal and geographic relationships, filters, timelines, pivot charts
Advanced Excel: formulas and visualizations for fast business analysis
⚠️ Environment Note
This project was developed and tested in a Windows environment. Some interactive Power Query features may not be fully supported in Excel for macOS.
