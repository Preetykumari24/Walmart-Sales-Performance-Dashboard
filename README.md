# Walmart Sales Performance & Customer Insights Dashboard

## 📊 Project Overview
This Power BI project provides an Executive Summary and deep-dive Product/Customer insights for Walmart's sales data. It empowers decision-makers to track operational KPIs, analyze year-over-year (YoY) growth trends, and understand performance across different customer demographics.

## 🔑 Key Features & Insights
- Dynamic KPI Tracking:*Real-time visibility into Total Revenue, Total Transactions, Total Profit, and Profit Margin.
- Advanced Time Intelligence (YoY Analysis): Custom DAX measures tracking Current Year vs. Last Year (LY) with status indicators (▲/▼).
- Demographic Breakdown: Customer segmentation analysis by Age Groups (`Youth (<25)`, `Young Adult`, etc.) and Gender.
- Conditional Formatting: UI enhancement using custom background colors based on variance margins.

## 🛠️ Tech Stack & DAX Concepts Used
- Tool: Power BI Desktop
- Data Modeling: Star Schema (Fact and Dimension tables with an active Calendar table link)
- **DAX Functions Used:** `SWITCH(TRUE())`, `CALCULATE()`, `DATEADD()`, `DIVIDE()`, `COALESCE()`, `VAR/RETURN`.

## 📷 Dashboard Preview
### 1. Executive Summary
![Executive Summary](Images/Screenshot_Page1.png)

### 2. Product & Customer Insights
![Product Insights](Images/Screenshot_Page2.png)

## 🚀 How to Run the Project
1. Download the `.pbix` file from this repository.
2. Open it using **Power BI Desktop**.
3. Explore using the interactive slicers on the left panel (Time Period, Region, Segment).
