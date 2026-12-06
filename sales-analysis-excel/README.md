# Interactive Sales Dashboard Using Excel

An interactive sales dashboard built in Microsoft Excel to transform raw order-level data into meaningful business insights. The project uses PivotTables, PivotCharts, slicers, and timelines to monitor sales performance and explore trends across different business dimensions.

## Project Overview

The objective of this project is to help business managers evaluate sales performance through a centralised dashboard, without manually reviewing thousands of transaction records or multiple summary tables.

The dashboard provides an overview of key sales metrics and allows users to explore performance by date, region, sales channel, customer type, and product category.

## Business Questions

This dashboard is designed to answer the following questions:

- What are the total revenue, order volume, and quantity sold?
- How does revenue change over time?
- Which regions contribute the most to total revenue?
- Which product categories and sales channels perform best?
- Which products generate the highest revenue?
- How does sales performance vary across customer types?

## Data Overview

The practice dataset contains **2,000 order-level sales records** covering January to December 2026.

| Data Attribute | Description |
|---|---|
| Order Information | Order ID and date |
| Geographic Dimension | Five sales regions |
| Sales Channels | Online, Retail Store, Marketplace, Corporate Sales |
| Customer Information | New and returning customers |
| Product Information | Six product categories and 28 individual products |
| Sales Metrics | Quantity, unit price, discount, and revenue |

## Dashboard Features

### 1. Key Performance Indicators

The dashboard tracks four key metrics:

- **Total Revenue:** Overall sales revenue
- **Total Orders:** Number of sales transactions
- **Quantity Sold:** Total units sold
- **Average Order Value (AOV):** Average revenue per order

### 2. Sales Performance Analysis

PivotTables and PivotCharts are used to analyse:

- Monthly Revenue Trend
- Revenue by Region
- Revenue by Product Category
- Revenue by Sales Channel
- Top 5 Products by Revenue

### 3. Interactive Dashboard Controls

Interactive filters allow users to explore different sales segments:

- **Slicers:** Region, Sales Channel, Customer Type, and Product Category
- **Timeline:** Date-based filtering with daily, monthly, quarterly, and yearly views

These controls enable users to examine specific segments and compare performance without manually modifying the underlying data.

## Key Results

The initial unfiltered dashboard presents the following sales performance:

| KPI | Result |
|---|---:|
| Total Revenue | 2,452,084.30 |
| Total Orders | 2,000 |
| Quantity Sold | 5,552 |
| Average Order Value | 1,226.04 |

*Figures represent the initial dataset overview and may change when interactive filters are applied.*

## Technical Skills Demonstrated

- Data organisation and preparation in Excel
- PivotTable creation and configuration
- Data aggregation and KPI development
- PivotChart creation and visualisation
- Interactive dashboard development
- Slicer and Timeline configuration
- Sales performance analysis
- Business data visualisation and reporting

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Sales_Data` | Raw order-level sales dataset |
| `Pivot_Tables_and_Charts` | Supporting PivotTables and summary metrics |
| `Sales_Dashboard` | Interactive dashboard and sales visualisations |

## Tools

**Microsoft Excel:** PivotTables, PivotCharts, Slicers, Timelines, and Data Visualisation.

## Learning Reference

This project is a guided portfolio practice exercise based on the tutorial by TWX Margerate:

[Turn Raw Sales Data into an Interactive Excel Dashboard Using PivotTables](https://www.marg-analytics.com/post/excel-dashboard-using-pivottables)

*This project uses a practice dataset for learning and portfolio demonstration purposes. It does not represent actual business sales data.*
