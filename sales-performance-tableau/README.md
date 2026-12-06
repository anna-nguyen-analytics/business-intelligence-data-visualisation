# Superstore Sales Performance Dashboard

An interactive Tableau dashboard designed to monitor retail sales performance, evaluate profitability, and identify product and regional trends through business data visualisation.

## Project Overview

This project analyses retail transaction data to help business stakeholders understand sales performance across products, customer segments, and geographic regions.

The dashboard provides an overview of key performance indicators, compares product sub-category performance, and tracks weekly trends. Users can explore performance across different years and business dimensions through interactive filters.

## Business Questions

- How do sales, profit, and quantity sold change over time?
- Which product sub-categories contribute the most to sales and profit?
- How does performance vary across geographic regions?
- Which product categories and sub-categories need closer attention?
- How does current-year performance compare with the previous year?

## Data Overview

The analysis integrates four datasets:

| Dataset | Key Attributes |
|---|---|
| Orders | Order ID, Order Date, Ship Date, Ship Mode, Sales, Quantity, Discount, and Profit |
| Customers | Customer ID and Customer Name |
| Products | Product ID, Category, Sub-Category, and Product Name |
| Location | Postal Code, City, State, Region, and Country |

The Orders dataset contains **9,994 transaction-level records**, representing **5,009 unique orders** and **793 unique customers**.

The transaction data covers 2020–2023 and includes three product categories, 17 sub-categories, and four geographic regions.

## Analytical Framework

### 1. Sales Performance Monitoring

Tracking three core performance indicators:

- **Total Sales:** Overall revenue generated
- **Total Profits:** Profit generated from sales
- **Total Quantity:** Total units sold

### 2. Product Sub-category Analysis

Comparing product sub-categories to identify differences in sales and profitability.

This analysis supports the identification of strong-performing products and areas requiring further investigation.

### 3. Weekly Sales Trends

Monitoring weekly sales performance to identify changes and patterns over time.

The dashboard also supports year-based analysis to compare current-year performance with the previous year.

### 4. Geographic Performance Analysis

Allowing users to explore sales performance across:

- Region
- State
- City

## Tableau Dashboard Features

The interactive dashboard includes:

- Three KPI views for Sales, Profits, and Quantity
- Product Sub-category Comparison
- Weekly Performance Trends
- Year Selection Parameter
- Category and Sub-category Filters
- Region, State, and City Filters
- Dynamic KPI calculations for performance comparison

The default year selection in the workbook is 2023.

## Technical Skills Demonstrated

- Tableau Desktop
- Data Integration across Multiple CSV Tables
- Data Modelling
- Calculated Fields
- Parameter Development
- KPI Development
- Time-series Analysis
- Product Performance Analysis
- Geographic Analysis
- Interactive Dashboard Design
- Business Data Visualisation

## Tools

**Tableau Desktop:** Data Visualisation, Calculated Fields, Parameters, Interactive Filters, and Dashboard Development.

## Project Documentation

- [Tableau Sales Performance Dashboard](./sales-performance-dashboard.twbx)

*This project is a portfolio demonstration using a retail transaction dataset. Findings are based on the available data and should be interpreted within its scope and limitations.*
