# Sales Performance Dashboard

An interactive Microsoft Excel dashboard built using the **Sample Superstore** dataset to analyze sales performance, profitability, product performance, customer segments, and regional sales across the United States.

---

## Dashboard Preview

![Dashboard Preview](images/dashboard_preview.png)

---

# Project Overview

This project analyzes retail sales performance using the Sample Superstore dataset. The dashboard provides an overview of key business metrics and enables users to explore sales performance through interactive Pivot Tables, Pivot Charts, and Slicers.

The objective is to identify high-performing products, profitable customer segments, and regional opportunities while uncovering factors affecting profitability.

---

# Objectives

- Analyze overall sales and profit performance.
- Identify the most profitable product categories and sub-categories.
- Compare sales performance across different customer segments.
- Evaluate sales distribution by state.
- Discover product categories with high sales but low profitability.
- Support business decision-making through interactive visualization.

---

# Dataset

**Dataset:** Sample Superstore

### Data includes:

- Ship Mode
- Segment
- City
- State
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit

---

# Data Preparation

The following preprocessing steps were performed before building the dashboard:

- Checked for missing values
- Verified data types
- Removed unnecessary columns
- Created Profit Margin metric
- Built Pivot Tables for data aggregation
- Created Pivot Charts
- Added Slicers for interactive filtering

---

# Dashboard Components

## KPI Summary

The dashboard highlights key business metrics including:

- Total Sales
- Total Profit
- Total Quantity Sold
- Average Discount
- Profit Margin

---

## Sales by State

![Sales by State](images/region_map.png)

Visualizes total sales across U.S. states to identify the strongest regional markets.

---

## Quantity Sold by Sub-Category

![Quantity Sold](images/quantity_subcategory.png)

Displays product demand by showing the total quantity sold for each sub-category.

---

## Sales vs Profit by Sub-Category

![Sales vs Profit](images/sales_vs_profit_subcategory.png)

Compares sales and profit across product sub-categories to identify products with high revenue but low profitability.

---

## Top 10 Sub-Category by Profit

![Top Profit](images/top_profit.png)

Ranks the ten most profitable product sub-categories.

---

## Customer Segment

![Customer Segment](images/customer_segment.png)

Shows the contribution of each customer segment to total sales.

---

# Key Findings

### Executive Summary

- Total Sales reached **$11.31M**
- Total Profit reached **$1.22M**
- Overall Profit Margin is approximately **11%**
- Average Discount is **16%**
- Total Quantity Sold reached **37,820 units**

Although the business generated strong revenue, the relatively modest profit margin suggests opportunities to improve profitability through pricing and discount optimization.

---

## Product Performance

- **Phones** generated the highest profit (**$716K**), making them the most profitable product category.
- **Copiers** achieved high profitability despite relatively low sales volume.
- **Binders** and **Paper** recorded the highest sales volume.
- **Tables** and **Bookcases** generated high sales but resulted in significant losses.

---

## Customer Insights

Consumer customers contributed approximately **53%** of total sales, making them the company's largest customer segment.

Sales Contribution:

- Consumer — 53%
- Corporate — 30%
- Home Office — 17%

---

## Regional Insights

- **California** achieved both the highest sales (**$2.47M**) and highest profit (**$987K**).
- **Texas** generated the second-highest sales but recorded a loss of approximately **$346K**.
- **Washington** demonstrated strong profitability relative to its sales volume.

---

# 💡 Business Recommendations

- Review pricing and discount strategies for Tables and Bookcases to reduce losses.
- Increase marketing efforts for Phones and Copiers, which consistently generate high profits.
- Investigate the causes of negative profitability in Texas despite strong sales.
- Continue strengthening the Consumer segment through loyalty and promotional programs.
- Optimize discount policies to improve overall profit margin.

---

# Tools Used

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- Conditional Formatting
- Data Visualization

---

# Skills Demonstrated

- Data Cleaning
- Data Aggregation
- KPI Reporting
- Dashboard Design
- Business Analysis
- Sales Performance Analysis
- Profitability Analysis
- Data Visualization using Microsoft Excel

---

# Repository Structure

```
superstore-sales-dashboard
│
├── data
│   └── Sample_Superstore.xlsx
│
├── dashboard
│   └── Sales_Performance_Dashboard.xlsx
│
├── images
│   ├── dashboard_preview.png
│   ├── region_map.png
│   ├── quantity_subcategory.png
│   ├── sales_vs_profit_subcategory.png
│   ├── top_profit.png
│   └── customer_segment.png
│
└── README.md
```

---

## Author

**Hanna Zahra Nadia**

Mathematics Undergraduate | Aspiring Data Analyst

Feel free to connect and explore more of my projects!