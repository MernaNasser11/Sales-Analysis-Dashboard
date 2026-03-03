# 📊 Executive & Sales Analytics Dashboard (Power BI)

## 📌 Project Overview
This project delivers a **comprehensive, dynamic Power BI solution** designed to support both **executive (C-Level)** and **operational sales teams**.  
It focuses on **strategic KPI monitoring**, **advanced DAX modeling**, **time intelligence**, and **secure data access using Row-Level Security (RLS)**.

The solution is split into two main dashboards:
- **C-Level Dashboard** – high-level performance tracking
- **Sales Team Dashboard** – detailed operational insights

---

## 🎯 Objectives
- Enable **executive decision-making** through high-level KPIs and trends
- Support **sales teams** with actionable, drillable insights
- Apply **advanced DAX & time intelligence** for accurate performance analysis
- Implement **RLS** to ensure data security by role/channel/store

---

## 🧩 Dashboards Overview

### 🔹 C-Level Dashboard
Designed for top management to monitor overall business performance.

**Key Features:**
- Total Sales, Profit, Orders, Quantity, Returns
- Year-over-Year (YoY) comparisons
- Global sales distribution (Map visual)
- Sales trend by month
- Sales & Profit by:
  - Country
  - Product Category
  - Channel
  - Store

**Purpose:**  
Provide a fast, clear snapshot of business health and strategic performance.

---

### 🔹 Sales Team Dashboard
Focused on operational and tactical sales analysis.

**Key Features:**
- Total Sales & Net Sales
- Profit Margin
- Average Order Value (AOV)
- Average Discount
- Active Stores
- Sales by Promotion
- Sales vs Target by Month
- Returns analysis by channel
- Detailed store-level table

**Purpose:**  
Help sales teams analyze performance, discounts, promotions, and targets.

---

## 🧠 Advanced DAX Modeling

The project includes advanced DAX measures such as:
- Total Sales / Net Sales
- Profit & Profit Margin
- Average Order Value (AOV)
- Average Discount
- YoY Growth
- YTD / LYTD calculations
- Dynamic KPIs with conditional formatting

---

## ⏱️ Time Intelligence
Implemented using a dedicated Date Table:
- Year
- Quarter
- Month
- Month Name
- Date hierarchy

**Time-based Analysis Includes:**
- Year-over-Year (YoY)
- Year-to-Date (YTD)
- Last Year to Date (LYTD)
- Monthly and Quarterly trends

---

## 🔍 Interactivity & UX
- Drill-through pages for deeper analysis
- Tooltips with contextual KPIs
- Dynamic slicers (Year, Channel, Store, Promotion)
- Clean executive-style dark theme UI

---

## 🔐 Row-Level Security (RLS)
RLS is implemented to:
- Restrict data access by **Channel / Store / Role**
- Ensure each user sees only authorized data
- Support secure enterprise-level reporting

---

## 🛠️ Tools & Technologies
- **Power BI Desktop**
- **DAX**
- **Power Query**
- **Data Modeling (Snowflake schema)**
- **Row-Level Security (RLS)**
