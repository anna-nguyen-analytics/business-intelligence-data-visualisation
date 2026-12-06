# iFood Customer Segmentation & Campaign Analytics

A Power BI customer analytics project designed to identify high-potential customers for iFood's food delivery service through demographic profiling, RFM segmentation, purchasing behaviour analysis, and campaign performance evaluation.

## Project Overview

iFood aims to identify which existing customers are most likely to adopt its new delivery service.

Rather than targeting the entire customer database, this project analyses customer demographics, purchasing patterns, and historical campaign responses to identify valuable customer segments and develop data-driven marketing recommendations.

**Key Business Question:**

Who are the most potential customers for iFood's delivery service?

## Data Overview

The analysis integrates three datasets covering **2,202 customers**:

| Dataset | Key Attributes |
|---|---|
| Customer Profile | Age, income, education, marital status, and household composition |
| Customer Behaviour | Purchase recency, spending, purchase frequency, product categories, and sales channels |
| Campaign Acceptance | Customer responses across six marketing campaigns |

Customer records are connected through CustomerID to support integrated customer analysis.

## Analytical Framework

### 1. Customer Demographic Analysis

Developing customer profiles based on:

- Age distribution and income levels
- Education and marital status
- Household composition, including children and teenagers
- Demographic patterns across customer segments

### 2. RFM Customer Segmentation

Applying Recency, Frequency, and Monetary (RFM) analysis to classify customers into three groups:

- **High RFM:** 507 customers (23.0%)
- **Medium RFM:** 754 customers (34.2%)
- **Low RFM:** 941 customers (42.7%)

Pareto analysis is also used to examine the concentration of customer spending and identify the highest-value purchasing groups.

### 3. Customer Purchasing Behaviour

Evaluating purchasing patterns across:

- Product categories and spending contribution
- Store, Web, and Catalog purchasing channels
- Total purchases and average spending per customer
- Spending behaviour across RFM segments

### 4. Marketing Campaign Analysis

Assessing customer responses to six marketing campaigns through:

- Campaign acceptance performance
- Customer profiles of campaign acceptors
- Campaign acceptance across RFM segments
- Comparison of campaign effectiveness

## Key Findings

### Customer Value & Segmentation

- High RFM customers represent only **23% of the customer base** but contribute **48.64% of total spending**.
- Medium RFM customers account for 44.68% of spending, while Low RFM customers contribute only 6.68%.
- The top approximately 14% of highest-purchasing customers generate around 70% of total spending.

### Customer Profile

The typical customer profile is concentrated around:

- Age group: 38–50 years
- Average annual household income: approximately $51,686
- More than 88% hold at least a bachelor's degree
- Nearly 65% are married or living with a partner

These characteristics suggest purchasing power and household needs may create opportunities for a convenient delivery service.

### Purchasing Behaviour

- Wine contributes **54.41%** of total category spending.
- Meat contributes **29.37%**.
- Store purchases account for 46.33%, Web for 32.63%, and Catalog for 21.04%.

Wine and meat represent substantial spending categories and may offer attractive opportunities for delivery-focused promotions.

### Campaign Performance

- 683 customers accepted at least one campaign.
- The overall campaign acceptance rate is approximately 31%.
- Campaign 6 recorded the highest number of acceptances, with 332.
- Campaign 2 recorded the lowest result, with 30 acceptances.
- High RFM customers accounted for 246 campaign acceptors, indicating an opportunity to improve targeting towards high-value customers.

## Marketing Recommendations

Based on the analysis, the following actions are recommended:

1. **Prioritise High RFM Customers:** Target the 507 high-value customers with tailored delivery service offers.
2. **Focus on Frequent Wine & Meat Buyers:** Develop delivery promotions around high-spending product categories.
3. **Optimise Campaign Channels:** Prioritise Store and Web channels based on their contribution to purchase activity.
4. **Learn from Campaign 6:** Investigate and replicate the characteristics of the highest-performing campaign while reviewing the weaknesses of Campaign 2.

## Power BI Dashboard

The report contains four analytical pages:

| Dashboard Page | Analytical Focus |
|---|---|
| Demographic | Customer characteristics and demographic profiling |
| Behavior (1) | RFM segmentation and Pareto analysis |
| Behavior (2) | Product spending, purchasing channels, and customer value |
| Profile by Campaign | Campaign acceptance and customer segmentation |

## Technical Skills Demonstrated

- Microsoft Power BI Desktop
- Data Modelling and Dataset Integration
- Customer Segmentation using RFM Analysis
- Customer Profiling
- Campaign Performance Analysis
- Pareto Analysis
- DAX Measures and KPI Development
- Data Visualisation and Interactive Reporting
- Business Insights and Marketing Recommendations

## Tools

**Microsoft Power BI:** Data Modelling, DAX, Interactive Dashboards, Data Visualisation, and Customer Analytics.

## Project Documentation

- [Power BI Dashboard](./ifood-customer-segmentation-dashboard.pbix)
- [Insights & Recommendations](./insights-and-recommendations.pdf)

*This project is a capstone portfolio case study. Customer segments and marketing opportunities are derived from the available dataset. The identified high-potential customers represent target prospects, not confirmed adopters of the delivery service. Actual adoption should be validated through a pilot campaign.*
