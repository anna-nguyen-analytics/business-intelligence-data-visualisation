# Cookie Wholesale Sales & Fulfilment Dashboard

An Excel business intelligence project focused on consolidating wholesale sales data using Power Query and analysing business performance through PivotTables, PivotCharts, and an interactive dashboard.

## Project Overview

This project explores sales performance and order fulfilment for a wholesale cookie business. Power Query is used to combine and prepare multiple data sources into a consolidated dataset, which is then analysed through Excel PivotTables and visualised in an interactive dashboard.

The dashboard provides an overview of revenue, profitability, order activity, and delivery performance across business customers and reporting periods.

## Business Questions

- How much revenue and profit does the business generate?
- How does revenue and profit change over time?
- Which business customers contribute the most revenue?
- How efficiently are customer orders fulfilled?
- How many orders remain open versus shipped?
- How does fulfilment performance vary across customers?

## Data Overview

The consolidated dataset contains **3,185 order records** covering January 2017 to November 2020.

| Data Attribute | Description |
|---|---|
| Order Information | Order ID, Order Date, and Order Status |
| Customer Information | Customer ID and Customer Name |
| Sales Performance | Revenue, Cost, and Profit |
| Product Information | Cookies Shipped |
| Fulfilment Information | Ship Date and Days to Ship |

The dataset covers five B2B customers.

## Data Preparation – Power Query

Power Query is used to consolidate and prepare the source data through the Combine Files workflow.

Key activities include:

- Importing and combining multiple data files
- Applying consistent transformation steps
- Preparing a consolidated dataset for analysis
- Loading the combined data into Excel for reporting

## Dashboard Features

### 1. Key Performance Indicators

The dashboard monitors five key metrics:

- **Total Profit:** Overall profit generated
- **Total Orders:** Number of recorded orders
- **Average Order Value:** Average revenue per order
- **Average Days to Ship:** Average order fulfilment time
- **Open Orders:** Number of orders that have not yet been shipped

### 2. Sales & Fulfilment Analysis

PivotTables and PivotCharts support the following analyses:

- Monthly Revenue Trend
- Revenue by Customer
- Revenue & Profit by Year
- Average Days to Ship by Customer
- Order Status Analysis

### 3. Interactive Filters

The dashboard includes interactive controls to explore different business segments:

- **Customer Name Slicer:** Filter performance by customer
- **Order Status Slicer:** Compare open and shipped orders
- **Order Date Timeline:** Analyse performance across different time periods

## Key Results

The initial dashboard shows the following performance:

| KPI | Result |
|---|---:|
| Total Revenue | $8,271,485.00 |
| Total Profit | $4,135,742.50 |
| Total Orders | 3,185 |
| Average Order Value | $2,597.01 |
| Average Days to Ship | 3.65 days |
| Open Orders | 13 |

*Figures reflect the initial dataset before applying interactive filters.*

## Technical Skills Demonstrated

- Microsoft Excel
- Power Query – Combine Files and Data Transformation
- Data Consolidation and Preparation
- PivotTables and PivotCharts
- KPI Development
- Interactive Dashboard Design
- Slicers and Timeline
- Sales Performance Analysis
- Order Fulfilment Analysis
- Business Data Visualisation

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Clean & Combined Data` | Consolidated order-level dataset |
| `Pivot Tables` | Supporting summaries and KPI calculations |
| `Pivot Charts` | Supporting sales and fulfilment visualisations |
| `Dashboard` | Interactive sales and fulfilment dashboard |

## Tools

**Microsoft Excel:** Power Query, PivotTables, PivotCharts, Slicers, Timelines, and Data Visualisation.

*This project is presented as a portfolio demonstration using a wholesale cookie sales dataset. Reported figures describe the supplied dataset and should not be interpreted as verified business results.*
