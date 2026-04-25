# 📊 Customer Transaction Analysis Dashboard (Excel Project)

## 📌 Overview

This project focuses on analyzing customer transaction data using Microsoft Excel. The goal is to extract meaningful insights, identify trends, and build an interactive dashboard for better decision-making.

---

## 🎯 Objective

* Analyze customer purchase behavior
* Identify high-value customers
* Track product and regional performance
* Build a clean and interactive dashboard

---

## 📂 Dataset

The dataset contains 200+ records of customer transactions with the following fields:

* Transaction ID
* Date
* Customer ID & Name
* Product Details
* Category
* Quantity & Unit Price
* Payment Method
* Region
* Customer Segment
* Customer Since
* Total Amount

---

## 🛠️ Tools Used

* Microsoft Excel (365 recommended)
* Pivot Tables & Pivot Charts
* Excel Functions (SUMIF, COUNTIF, FILTER, TEXT functions)
* Data Analysis Toolpak

---

## 🔑 Key Features Implemented

### 📅 Date & Time Analysis

* Extracted Year, Month, Week
* Calculated customer duration using `DATEDIF`
* Used `TODAY()` and `EOMONTH()`

---

### 🔍 Data Analysis

* Total Revenue, Orders, and Average Order Value
* Revenue by Category and Region
* Monthly Sales Trends

---

### 👥 High-Value Customers (GroupBy Concept)

* Used `SUMIF` to group transactions by customer
* Identified customers with total spending > ₹2000

---

### 🔎 Compare Two Lists

* Used `FILTER` and `COUNTIF` to:

  * Find matching names
  * Extract unique values

---

### 🔤 Abbreviation Creation

* Generated initials using:

  * `TEXTSPLIT`, `LEFT`, and `TEXTJOIN`

---

### 📊 Dashboard & Visualization

* KPI Cards (Revenue, Orders, Top Customer)
* Pivot Charts:

  * Bar Chart (Product Performance)
  * Pie Chart (Category Share)
  * Line Chart (Sales Trend)
* Slicers & Timeline for interactivity
* Sparklines inside KPI cards

---

### 📈 Advanced Analysis

* What-If Analysis (Goal Seek, Scenario Manager)
* Linear Regression using Data Analysis Toolpak

---

## 📊 Key Insights

* Electronics category generates the highest revenue
* Laptops and smartphones are top-performing products
* North and West regions show strong sales performance
* Premium customers contribute more to total revenue
* Credit Card is the most preferred payment method
* Sales show an increasing trend over time

---

## 🧠 Conclusion

The project demonstrates how Excel can be used as a powerful data analysis and visualization tool. By combining formulas, pivot tables, and dashboards, meaningful insights can be derived to support business decisions.

---

## 📁 File Structure

* **Raw Data** → Original dataset
* **Analysis** → Calculations and formulas
* **Pivot Tables** → Aggregated insights
* **Dashboard** → Final visual report

---

## 🚀 Future Improvements

* Automate data refresh
* Add advanced forecasting
* Integrate with Power BI

---

## 👤 Author

Ahmed

---
