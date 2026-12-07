
# Supply Chain Delay Analysis | Power BI

## Project Overview

Shipping delays can affect customer satisfaction, operational efficiency, and overall supply chain performance. However, identifying the scale of the problem is not enough. Businesses need to understand when delays occur, which shipping methods are most affected, and whether certain regions or product categories show recurring patterns.

This project analyzes shipment performance using Power BI to identify delay patterns, explore factors associated with late deliveries, and translate the findings into actionable business recommendations.

The analysis focuses on order-level shipment performance, with particular attention to shipping modes, time trends, geographical patterns, and product categories.

## Business Objectives

The main objectives of this project are to:

- Evaluate overall shipment performance using key performance indicators.
- Identify monthly and yearly patterns in shipment delays.
- Compare delay rates across different shipping modes.
- Investigate geographical variations in delayed shipments.
- Identify product categories with higher delay rates.
- Develop data-driven recommendations to support operational improvements.

## Dataset

**Source:** DataCo Smart Supply Chain Dataset  
**Source platform:** Kaggle  
**Dataset:** DataCo Smart Supply Chain for Big Data Analysis

The dataset contains supply chain and order-related information, including:

- Order and shipping dates
- Order status and delivery status
- Shipping mode
- Scheduled and actual shipping duration
- Late delivery risk indicator
- Market and order region
- Product category

### Analysis Scope

The dataset covers the period from 2015 to 2018.

The main analysis focuses on **2015–2017** because 2018 contains only two months of data and does not provide a complete year for reliable year-over-year comparisons.

The analysis uses the **order level** as its unit of analysis rather than individual order-item records.

## Tools & Technologies

- **Power BI Desktop:** Data modeling, visualization, and dashboard development.
- **Power Query:** Data preparation and transformation.
- **DAX:** KPI calculations and analytical measures.

## Data Preparation

The dataset was prepared in Power Query before building the analytical model.

Key preparation activities included:

- Reviewing data quality and checking for missing or blank values.
- Removing duplicate records.
- Removing irrelevant columns, including Product Description and Order Zipcode.
- Converting order and shipping date fields to appropriate date/time data types.
- Reviewing the structure and consistency of relevant fields.

## Methodology

The analysis was conducted through the following stages:

1. **Shipment Performance Assessment:** Calculated key indicators to establish an overview of delivery performance.
2. **Temporal Analysis:** Examined monthly and yearly delay patterns to identify recurring trends.
3. **Shipping Mode Analysis:** Compared delay rates, delayed shipment counts, and shipping duration across shipping methods.
4. **Geographical Analysis:** Investigated delay patterns across markets and order regions.
5. **Product Analysis:** Examined product categories to identify categories with relatively higher delay rates.
6. **Business Interpretation:** Translated analytical findings into operational recommendations.

### Key Measures

The following DAX measures were developed:

- **Total Orders:** Distinct count of Order IDs, excluding canceled shipments.
- **Delayed Shipments:** Distinct count of non-canceled orders identified as delayed using the Late_delivery_risk indicator.
- **Delay Rate:** Delayed shipments divided by total non-canceled orders.
- **Average Delay Days:** Average difference between actual and scheduled shipping duration for delayed records.

## Key Findings

### 1. Overall Shipment Performance

The overall delay rate across markets was relatively close, ranging approximately from **56.55% to 57.68%**.

This suggests that the delay issue was not limited to one market and required further investigation at more detailed operational levels.

### 2. Temporal Patterns

The monthly and yearly analysis revealed recurring variations in delay rates.

June showed noticeable increases in delay rates across multiple years, highlighting the importance of monitoring shipment performance over time rather than relying only on annual averages.

### 3. Shipping Mode Analysis

Shipping mode was an important dimension in understanding delivery delays.

- First Class recorded a **100% delay rate throughout 2015–2017**, across all order regions.
- Standard Class recorded the lowest delay rate among the shipping modes analyzed.
- The relationship between scheduled shipping duration and delay rate was not uniform across all shipping modes.

The First Class finding suggests a broad operational issue rather than a problem isolated to a specific geographical region.

### 4. Standard Class: Regional and Product Insights

A deeper analysis of Standard Class highlighted two areas requiring attention.

**Regional Patterns**

Western Europe and Central America contributed the largest counts of delayed Standard Class shipments.

**Product Category Patterns**

The five product categories with the highest Standard Class delay rates were:

| Product Category | Delay Rate |
|---|---:|
| Lacrosse | 46.11% |
| Golf Bag | 42.86% |
| Strength Training | 42.86% |
| Tennis | 42.78% |
| Music | 42.68% |

These findings help distinguish between regions contributing the highest number of delayed shipments and product categories experiencing relatively higher delay rates.

## Business Recommendations

Based on the findings, the following recommendations are proposed:

- **Review First Class Operations:** Investigate scheduling assumptions, capacity planning, and operational processes associated with First Class shipments.
- **Investigate Regional Bottlenecks:** Prioritize further investigation of Western Europe and Central America due to their high contribution to delayed Standard Class shipment counts.
- **Monitor Product Categories:** Review fulfillment and handling processes for the five product categories with the highest Standard Class delay rates.
- **Track Seasonal Patterns:** Monitor months with recurring increases in delay rates and assess whether operational planning needs adjustment.
- **Strengthen Performance Monitoring:** Establish regular monitoring of delay rate, delayed shipment volume, and average delay days by shipping mode and region.

## Dashboard Structure

The Power BI dashboard is organized into three analytical pages:

1. **Shipment Performance Overview:** Provides a high-level view of shipment performance and delay trends.
2. **Shipping Mode Analysis:** Examines delivery performance across shipping methods.
3. **Geographical & Product Analysis:** Explores regional and product-category patterns associated with delays.

## Limitations

- The analysis is based on historical dataset records and may not represent current supply chain conditions.
- The 2018 data covers only two months and is excluded from the main year-over-year analysis.
- The analysis identifies patterns and associations; it does not establish that a specific factor directly caused shipment delays.
- The dataset does not provide all operational details needed to explain the underlying reasons for delays.
- The findings should be interpreted within the scope and definitions of the available dataset.

## Project Outcome

This project demonstrates how raw supply chain data can be transformed into structured analysis, interactive Power BI dashboards, and business-oriented recommendations.

It highlights the importance of moving beyond overall performance metrics to investigate operational patterns across time, shipping methods, regions, and product categories.

---

**Tools:** Power BI | Power Query | DAX

**Project Type:** Exploratory Data Analysis | Business Intelligence | Supply Chain Analytics
