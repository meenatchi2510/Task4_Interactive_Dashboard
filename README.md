# Task 4: Dashboard Design – Financial Sales Dashboard

## Objective
Design an interactive dashboard for business stakeholders using Power BI.

## Tools Used
- Power BI Desktop
- Power Query Editor (for data cleaning)

## Dataset
- Financial Sample Dataset (sourced from Kaggle)
- Columns include: Segment, Country, Product, Discount Band, Date, Sales, COGS, Profit, Gross Sales, Units Sold, Discounts

## Steps Performed

### 1. Data Cleaning (Power Query Editor)
- Removed blank/null rows
- Removed duplicate rows
- Fixed inconsistent text casing in Country and Segment columns (e.g., "germany" → "Germany")
- Fixed duplicate category values (e.g., "Midmarkets" → "Midmarket")
- Trimmed extra spaces from text columns
- Converted Date column from whole number to proper Date data type
- Verified numeric columns (Sales, Profit, COGS, Units Sold, Discounts) were set to correct data types

### 2. KPI Cards (Page 1)
- Total Sales
- Total COGS
- Total Units Sold
- Total Profit
- Total Gross Sales
- Total Discounts
- Total Profit Margin % (calculated using a DAX measure)

### 3. DAX Measure Created
```
Total Profit Margin% = DIVIDE(SUM(Data[Profit]), SUM(Data[Sales]), 0)
```

### 4. Visuals (Page 2)
- Line chart showing Sales and Profit trend over time (time-series analysis, by month)
- Bar chart showing Total Sales by Segment
- Slicer to filter data by Segment (interactivity)

### 5. Design
- Consistent formatting applied across all KPI cards (same background, bold text)
- Clean, readable date labels on the time-series chart

## Deliverables
- Power BI Dashboard (.pbix file)
- PPT Summary
- This README.md

## Outcome
Learned how to design an interactive Power BI dashboard covering data cleaning, KPI creation, time-series analysis, and business-relevant visuals that support stakeholder decision-making.
