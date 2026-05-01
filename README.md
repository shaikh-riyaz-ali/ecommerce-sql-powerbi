<img width="1127" height="642" alt="dashboard_page1" src="https://github.com/user-attachments/assets/cf7ec324-66b8-4cf7-9ae7-e17b89eb541c" /># 📊 E-Commerce Sales Analysis (SQL + Power BI)

## 🔹 Project Overview

This project analyzes an e-commerce dataset to uncover insights into **sales performance, profitability, customer behavior, and regional trends** using SQL Server and Power BI.

The goal is to demonstrate:

* Data modeling (star schema)
* SQL-based data transformation & analysis
* Interactive dashboard development

---

## 🛠️ Tools & Technologies

* 🗄️ SQL Server
* 📊 Power BI Desktop
* 📁 CSV Dataset (Superstore)

---

## 📂 Dataset

* Source: Superstore Sales Dataset
* Link: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

Dataset includes:

* Orders, Customers, Products
* Sales, Profit, Discount, Quantity
* Region, Category, Segment

---

## 🧱 Data Model (3-Table Star Schema)

```
customers (dimension)
   └── customer_id (PK)

products (dimension)
   └── product_id (PK)

orders (fact)
   ├── row_id (PK)
   ├── customer_id (FK)
   └── product_id (FK)
```

---

## 🔄 Project Workflow

```
CSV File
   ↓
SQL Server (Staging Table)
   ↓
Data Cleaning & Transformation
   ↓
3-Table Data Model (Star Schema)
   ↓
SQL Analysis Queries
   ↓
Power BI Dashboard
```

---

## 📊 Key Features

### ✅ SQL

* Created relational database with primary & foreign keys
* Data cleaning using:

  * NULL handling
  * ROW_NUMBER() for deduplication
  * Data standardization
* Wrote 10 business queries using JOINs

### ✅ Power BI

* Built interactive 3-page dashboard
* Implemented DAX measures:

  * Revenue, Profit, Orders
  * Profit Margin %, Loss Rate
  * MoM & YoY Growth
  * Customer Lifetime Value

---

## 📈 Dashboard Pages

### 🟦 1. Executive Summary

* KPI Cards: Revenue, Orders, Profit, Margin
* Monthly Revenue Trend
* Revenue by Category
* Slicers: Year, Region

---

### 🟩 2. Product Analysis

* Top 10 Products by Revenue
* Category Distribution
* Sales vs Profit (Scatter)
* Slicers: Category, Sub-category

---

### 🟨 3. Customer & Regional Analysis

* Revenue by State (Map)
* Segment vs Region
* Monthly Loss Rate Trend
* Slicers: Segment, Region

---

## 📌 Key Business Insights

1. Top 10 products contribute ~40% of total revenue, indicating strong revenue concentration.
2. Several high-sales products generate low or negative profit, highlighting pricing inefficiencies.
3. Regional analysis shows profit imbalance, with certain regions outperforming others.
4. Corporate segment customers have higher average order value, making them high-value targets.
5. Customers inactive for 180+ days were identified as churn risks, enabling retention strategies.

---

## 📁 Project Structure

```
ecommerce-sql-powerbi/
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_staging_import.sql
│   ├── 03_data_cleaning.sql
│   └── 04_analysis_queries.sql
│
├── powerbi/
│   └── ecommerce_dashboard.pbix
│
├── screenshots/
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   └── dashboard_page3.png
│
└── README.md
```

---

## ⚙️ How to Run Locally

### Step 1: SQL Setup

1. Download dataset from Kaggle
2. Import CSV into SQL Server (staging table)
3. Run SQL scripts in order:

   * Create tables
   * Data cleaning
   * Insert into final tables

### Step 2: Power BI

1. Open Power BI Desktop
2. Connect to SQL Server database
3. Load:

   * customers
   * products
   * orders
4. Create relationships
5. Load `.pbix` file (or rebuild visuals)

---

## 📷 Dashboard Preview

<img width="1127" height="642" alt="dashboard_page1" src="https://github.com/user-attachments/assets/6ae3dc56-35fb-40cd-9439-f7d16bb70b25" />
<img width="1116" height="635" alt="dashboard_page2" src="https://github.com/user-attachments/assets/966daa7b-0e35-4b48-ba8f-c01aae1199f3" />
<img width="1114" height="618" alt="dashboard_page3" src="https://github.com/user-attachments/assets/26d18c81-a27d-48aa-a776-75554313e244" />





---

## 💡 Learnings

* Built a complete end-to-end data analysis pipeline
* Applied SQL for real-world data cleaning & transformation
* Designed interactive dashboards for business insights

---

## 🚀 Author

Shaikh riyaz ali
Aspiring Data Analyst
