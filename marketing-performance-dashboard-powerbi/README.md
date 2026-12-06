# Marketing Campaign Performance Analysis

A Power BI marketing analytics project evaluating advertising channel effectiveness, conversion funnel performance, and audience contribution to support data-driven marketing budget optimisation.

## Project Overview

A data science training company runs digital advertising campaigns across Google Ads, Facebook Ads, and LinkedIn.

This project evaluates campaign performance to identify the most effective advertising channels, understand conversion drop-offs, assess audience value, and develop recommendations for improving marketing ROI.

**Key Business Objective:**

How can marketing performance be improved through better channel allocation, audience targeting, and conversion optimisation?

## Business Questions

- Which advertising channel generates the highest revenue and ROAS?
- Where do potential customers drop off in the marketing funnel?
- Is the current marketing budget allocated effectively?
- Which audience segments contribute the highest revenue?
- What optimisation strategies can improve campaign performance?

## Data Overview

The analysis uses three interconnected datasets:

| Dataset | Key Attributes |
|---|---|
| Campaign | Reach, Frequency, Clicks, Leads, Products, Cost, Revenue, Campaign Goal, and Duration |
| Channel | Advertising Channel, Monthly Budget, and Month |
| Audience | Age Group, Gender, Location, Device Type, and Interest |

The campaign dataset contains 2,000 campaign records, supported by channel budget information and audience attributes.

## Marketing Performance Analysis

### 1. Overall Campaign Performance

Evaluating key marketing KPIs:

- Total Revenue
- Total Marketing Cost
- Return on Ad Spend (ROAS)
- Total Leads
- Total Products Sold

### 2. Marketing Funnel Analysis

Examining the conversion journey:

**Reach → Click → Lead → Product**

Key metrics include:

- Click-through Rate (CTR)
- Lead Conversion Rate
- Purchase Conversion Rate
- Funnel drop-off analysis

### 3. Channel Performance Analysis

Comparing Google Ads, Facebook Ads, and LinkedIn across:

- Revenue Contribution
- ROAS
- Cost per Acquisition (CPA)
- Lead and Product Volume
- Marketing Budget Allocation

### 4. Audience Performance Analysis

Evaluating revenue contribution across customer characteristics:

- Age Group
- Gender
- Geographic Location
- Device Type
- Customer Interests

## Key Findings

### Overall Performance

- Total revenue reached **319.70M**, against a total marketing cost of **120.00M**.
- Overall ROAS was approximately **2.66x** (revenue divided by campaign cost).
- Campaigns generated 442K leads and approximately 155K products sold.

### Channel Effectiveness

- **Google Ads** generated the highest revenue (approximately 110M) and ROAS (2.68).
- **Facebook Ads** generated the highest product volume (approximately 54K) and the lowest CPA (approximately 746).
- **LinkedIn Ads** recorded the lowest revenue (approximately 103M) and highest CPA (approximately 797).

### Conversion Funnel

- Overall CTR was approximately 9%.
- Lead conversion rate was approximately 41%.
- Purchase conversion rate was approximately 35%.
- The largest drop-off occurred between Reach and Click, highlighting an opportunity to improve advertising engagement.

### Audience Insights

Revenue contribution was highest among:

- Customers aged **45–54** (approximately 140M).
- **Female** audiences (approximately 162.23M).
- **Tablet** users (approximately 146M).
- Customers in **Hanoi** (approximately 148M).
- Customers interested in **Fitness** (approximately 126.58M).

### Campaign Trends

- Revenue peaked in May at approximately 32.5M.
- Revenue reached its lowest point in September at approximately 21.0M.
- Sales-oriented campaigns contributed the largest share of revenue, approximately 108.82M.

## Strategic Recommendations

1. **Optimise Marketing Budget:** Review LinkedIn investment and consider reallocating 15–20% towards Google Ads and Facebook Ads based on their respective revenue and acquisition performance.
2. **Improve Ad Creative Performance:** Address the Reach-to-Click drop-off through creative testing, stronger messaging, and clearer calls to action.
3. **Prepare for Seasonal Changes:** Introduce promotional and retention campaigns ahead of periods associated with weaker revenue performance.
4. **Prioritise High-Value Audiences:** Focus targeting strategies on revenue-contributing audience groups, particularly customers aged 45–54, female audiences, and customers in Hanoi.

## Power BI Dashboard

The report is organised into four analytical pages:

| Dashboard Page | Analytical Focus |
|---|---|
| Executive Overview | Overall marketing KPIs and revenue performance |
| Marketing Funnel | Reach, Click, Lead, and Product conversion analysis |
| Channel Performance | Channel comparison, ROAS, CPA, and budget allocation |
| Audience Analysis | Revenue contribution by demographic and audience characteristics |

## Technical Skills Demonstrated

- Microsoft Power BI
- Marketing Performance Analysis
- Digital Advertising Analytics
- Marketing KPI Measurement
- ROAS and CPA Analysis
- Conversion Funnel Analysis
- Audience Segmentation
- Budget Optimisation
- Data Visualisation
- Insight Generation and Strategic Recommendations

## Tools

**Microsoft Power BI:** Data Analysis, KPI Reporting, Interactive Dashboards, and Data Visualisation.

## Project Documentation

- [Power BI Dashboard](./marketing-campaign-performance.pbix)
- [Dataset & Data Dictionary](./marketing-campaign-dataset.xlsx)
- [Marketing Campaign Performance Report](./marketing-campaign-performance-analysis.pdf)

*This project is a portfolio case study based on a supplied marketing campaign dataset. Findings describe the observed data and should be interpreted within the dataset's scope and limitations. Budget reallocation recommendations are analytical proposals rather than experimentally validated outcomes.*
