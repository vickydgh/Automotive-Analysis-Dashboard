# 🚗 Car Features, Pricing & Market Trends Analytics (Power BI)

An end-to-end **Power BI project** analyzing car features, pricing, and market demand.  
Includes **data cleaning, modeling, custom DAX measures, interactive dashboards, and KPI-driven insights**.  

---

## 📌 Project Overview

This project explores the relationship between **car features, pricing, and popularity** using real-world automobile data.  
It is divided into **six phases**:  
1. Data Exploration & Profiling  
2. Data Cleaning & Normalization  
3. Data Modeling (Star Schema)  
4. Feature Engineering & DAX Measures  
5. Dashboard Design (3 Interactive Pages)  
6. Documentation & Final Insights  

---

## 🛠️ Key Features

- **Data Cleaning** → Imputation, Outlier Capping, Normalization, One-Hot Encoding.  
- **Data Modeling** → Fact & Dimension tables in a Star Schema.  
- **Custom DAX Measures** → Profit Margin Score, Feature Popularity Index, Price Elasticity, Rolling Metrics.  
- **KPIs & Insights** → Total/Avg MSRP, Max Horsepower, Popularity Index, Elasticity trends.  
- **Interactive Dashboards** → Slicers for Fuel Types & Market Categories.  

---

## 📊 Dashboard Pages

### 🔹 Page 1 – Product Feature Demand  
- KPI Cards (MSRP, Popularity, Horsepower, etc.)  
- Top 10 Car Makes by Popularity (Bar Chart)  
- Feature Distribution (Donut Charts)  
- Popularity Trends (Line Chart)  

![Page 1 Dashboard](Images/1.png)

---

### 🔹 Page 2 – Pricing & Profit Analysis  
- KPI Cards (Avg MSRP, Max MSRP, Profit Margin, Price Elasticity)  
- Histogram: Price Bands vs Popularity  
- Line Chart: Profit Margin vs Price Bands  
- Scatter Plot: Popularity vs MSRP (Elasticity)  

![Page 2 Dashboard](Images/2.png)

---

### 🔹 Page 3 – Market Trend Patterns  
- KPI Cards (Avg Popularity, Avg MSRP, Avg Profit Margin)  
- Scatter Plot: Popularity vs MSRP by Market Category  
- Trend Line: Popularity Over Time  

![Page 3 Dashboard](Images/3.png)

---

## 🗂️ Data Model (Star Schema)

Fact table: `Car_Data`  
Dimensions: `Dim_FuelType`, `Dim_Transmission`, `Dim_DrivenWheels`, `Dim_VehicleSize`, `Dim_VehicleStyle`, `Dim_Year`, `Car_Category`.  

![Star Schema](Images/4.png)

---

## 📈 Tools & Technologies

- **Power BI Desktop** (Data Cleaning, Modeling, Visualization)  
- **DAX** (Custom Measures & KPIs)  
- **Power Query Editor** (ETL & Data Transformation)  

---

## 🚀 How to Use

1. Clone the repo.  
2. Open `.pbix` file in **Power BI Desktop**.  
3. Explore interactive dashboards with slicers.  
4. Check `Documentation.pdf`  for detailed documentation.  

---

## 📌 Author

👤 **Vicky**  
📧 deenavignesh840@gmail.com 

---

✨ If you like this project, don’t forget to ⭐ the repo!
