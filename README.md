# Enterprise Sales Performance Dashboard

## Project Overview

This project is an end-to-end Enterprise Sales Performance Dashboard built using Microsoft Power BI.

The dashboard was designed to analyze sales performance across products, regions, stores, marketing campaigns, and sales channels through interactive dashboards that support both executive reporting and operational analysis.

The project covers the complete Business Intelligence workflow:

**Data Preparation → Data Modeling → DAX Calculations → Visualization → Business Insights**

---

## Dataset

The project uses an enterprise sales dataset containing:

* Sales transactions
* Products
* Product Categories & Subcategories
* Stores
* Geography
* Marketing campaigns
* Promotions
* Sales channels
* Date dimension

---

## Tools & Technologies

* Microsoft Power BI
* Power Query
* DAX
* Data Modeling
* Star / Snowflake Hybrid Schema
* Row-Level Security (RLS)

---

## Data Preparation

### 1. Data Cleaning

Performed in Power Query:

* Cleaned and transformed multiple tables.
* Corrected data types.
* Prepared dimension tables for analysis.
* Created a dedicated Date table for time intelligence calculations.

### 2. Data Modeling

Built a hybrid Star/Snowflake data model with the **Sales** table as the central fact table.

The model includes dimension tables for:

* Product
* Product Category
* Product Subcategory
* Stores
* Geography
* Promotion
* Marketing
* Channel
* Date

One-to-many relationships were established between the fact table and dimension tables, while Product and Geography were further normalized into related dimension tables to improve model organization.

---

## Business Questions

The dashboards were designed to answer business questions such as:

* How are Sales, Profit, Cost, and Orders performing against targets?
* How has business performance changed compared to previous periods?
* Which products, categories, stores, and regions contribute most to sales and profit?
* How much does each country contribute to its continent's total sales?
* Which marketing campaigns generate the highest customer engagement?
* How do sales channels perform over time?

---

## Dashboard Structure

### 1. Executive Overview

Provides a high-level view of business performance.

**KPIs**

* Total Sales
* Total Profit
* Total Cost
* Total Orders
* Total Discount
* Target Achievement
* Year-over-Year Performance

**Visuals**

* KPI Cards
* Monthly Sales Trend
* Sales & Profit by Continent
* Country Contribution Analysis
* Profit Distribution

---

### 2. Sales Dashboard

Focuses on product and sales performance.

**KPIs**

* Sales
* Profit
* Orders
* Achievement %

**Visuals**

* Sales by Product Category
* Sales by Channel
* Monthly Sales Trend
* Product Performance

---

### 3. Marketing Dashboard

Analyzes marketing performance across different time periods.

**Visuals**

* Click Trends
* Dynamic Period Comparison
* Marketing Performance Analysis

---

### 4. Drill-Through Pages

Dedicated pages for detailed analysis of:

* Categories
* Subcategories
* Regions
* Countries

---

## Key Features

* Hybrid Star/Snowflake data model
* 70+ DAX measures
* Time Intelligence calculations
* Dynamic KPI calculations
* Drill-Through pages
* Dynamic Tooltips
* Row-Level Security (RLS)
* Synced slicers across dashboard pages

---

## Business Insights

The dashboards provide an interactive view of sales performance from multiple perspectives, helping users monitor KPIs, compare historical performance, analyze product and regional trends, and evaluate marketing performance.
