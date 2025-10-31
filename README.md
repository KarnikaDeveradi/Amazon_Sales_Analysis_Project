# 📊 Amazon Sales Analysis Project — Python & Power BI

## 🧠 Project Overview
This project provides an end-to-end analysis of Amazon sales data using both **Python (Pandas, Matplotlib)** and **Power BI**.  
The goal is to understand sales trends, product performance, fulfillment efficiency, and customer behavior — enabling data-driven decision-making for e-commerce growth.

The project demonstrates both **data analysis** (in Python) and **interactive visualization** (in Power BI), showing how technical insights can evolve into business intelligence dashboards.

---

## 🧰 Tools & Technologies Used
| Tool | Purpose |
|------|----------|
| **Python (Pandas, Matplotlib, Seaborn)** | Data cleaning, wrangling, and EDA |
| **Power BI** | Interactive dashboard creation and storytelling |
| **Microsoft Excel / CSV** | Source data file |
| **GitHub** | Version control and portfolio documentation |

---

## 🗂️ Dataset Information
**File Name:** `Amazon Sale Report.csv`  
**Rows:** 128,976  
**Columns:** 21  
**Duration:** March 2022 – June 2022  

Key columns include:
- `Order ID`, `Date`, `Status`, `Fulfilment`, `Category`, `Size`,  
  `Courier Status`, `Qty`, `Amount`, `Ship City`, `Ship State`, `B2B`, `Fulfilled By`.

---

## 🧹 Data Cleaning & Preprocessing

### In Python:
- Removed rows where `qty <= 0` to eliminate cancelled or invalid orders.  
- Cleaned column names (lowercase, replaced spaces with underscores).  
- Converted `date` into proper `datetime` format.  
- Filtered data to include only *valid transactions* (e.g., “Shipped – Delivered to Buyer”).  
- Created new columns for `year` and `month`.  

### In Power BI:
- Imported the cleaned dataset used in Python.  
- Ensured numeric data types for `amount` and `qty`.  
- Applied the same filters:
  - `qty > 0`
  - `status = "Shipped – Delivered to Buyer"`
- **Removed rows with missing order dates** to maintain temporal consistency in time-series visuals.  
  These represented incomplete or untracked orders and were excluded intentionally.

---

## ⚖️ Data Consistency Validation

| Platform | Dataset Scope | Total Sales (₹) | Notes |
|-----------|----------------|------------------|-------|
| **Python** | Includes rows with null `date` | ₹18,642,383 | Used for raw analytical validation |
| **Power BI** | Excludes null `date` for clean trend visuals | ₹18,4xx,xxx | Minor variance due to null date removal |

> Rows with missing `date` values were excluded in Power BI to maintain consistent time-series reporting.  
> This intentional removal caused a slight difference in total sales between the two analyses.

✅ Both versions are methodologically consistent and business-ready.

---

## 📈 Python Analysis Highlights

| Metric | Value / Insight |
|---------|----------------|
| **Total Delivered Orders** | 26,521 |
| **Total Sales (Revenue)** | ₹18,642,383 |
| **Total Quantity Sold** | 28,872 |
| **Average Order Value (AOV)** | ₹702.93 |
| **Top Category** | T-shirts, followed by Shirts |
| **Top State by Sales** | Maharashtra |
| **Most Popular Sizes** | M, L, and XL |
| **Fulfillment Type** | 100% via Merchant |
| **Delivery Success Rate** | 26.01% |
| **Return Rate** | 1.9% |

### Key Python Visuals:
- Monthly Sales Trend  
- Category-wise Revenue  
- Size-wise Sales  
- Fulfilment Performance  
- State-wise Sales Distribution  
- Order Status Distribution  

---

## 💡 Power BI Dashboard Highlights

The Power BI dashboard provides an **interactive view** of the same dataset.  
It includes KPIs, charts, and slicers for user-driven insights.

### Key Visuals:
1. **KPI Cards** – Total Sales, Orders, and AOV  
2. **Monthly Sales Trend (Line Chart)** – Revenue over time  
3. **Top 10 Categories by Sales (Bar Chart)**  
4. **Size-wise Sales (Column Chart)**  
5. **Order Status Distribution (Donut Chart)**  
6. **Top 5 States by Sales (Pie Chart)**  
7. **Courier & Fulfillment Performance (Bar Chart)**  

### Slicers Used:
- **Month** – Filter by sales period  
- **Category** – Filter by product type  
- **State** – Filter by region  

Each slicer dynamically updates all visuals to allow deep exploration of data.

---

## 📊 Insights & Observations

- **T-shirts and Shirts** drive the highest revenue, accounting for nearly 70% of total sales.  
- **Medium and Large** sizes are the most purchased, showing standard consumer preferences.  
- **Maharashtra** and **Karnataka** are the strongest sales regions.  
- **Merchant Fulfilment** handles 100% of delivered orders.  
- Seasonal trend: sales peaked in April 2022.  
- Return and pending rates remain low, indicating strong customer satisfaction.

---

## 📁 Project Structure

📦 Amazon_Sales_Analysis
- 📄 Amazon_Sale_Report.csv
- 📄 Cleaned_Amazon_Sale_Report.csv
- 📓 Amazon_Sales_Analysis.ipynb ← Python notebook (EDA)
- 📊 Amazon_Sales_Dashboard.pbix ← Power BI dashboard
- 📘 README.md ← Project documentation
- 📁 visuals/ ← Exported charts
  ---
 
---

## 🚀 How to Run the Project

### 🐍 Python Version:
1. Open `Amazon_Sales_Analysis.ipynb` in Jupyter Notebook or VS Code.  
2. Install dependencies:  
   ```bash
   pip install pandas matplotlib seaborn
3. Run each cell sequentially to replicate analysis and visuals.

🖥️ Power BI Version:

Open Amazon_Sales_Dashboard.pbix in Power BI Desktop.

Click Refresh to load data from Amazon_Sale_Report.csv.

Interact with slicers and visuals for insights. 

🧩 Skills Demonstrated

Data Cleaning & Preprocessing

Exploratory Data Analysis (EDA)

Data Validation & Quality Checks

DAX Measure Creation

Power BI Dashboard Design

Business Intelligence Storytelling

Stakeholder-Focused Insights

🏁 Conclusion

This project demonstrates a complete data analytics workflow — from raw data cleaning in Python to polished visualization in Power BI.
It reflects real-world problem-solving, attention to data integrity, and business-oriented analysis for e-commerce insights.

🎯 “Turning data into decisions through clean analysis and clear visualization.”

---

<img width="1257" height="710" alt="Snapshot_Amazon_Sales_Dashboard" src="https://github.com/user-attachments/assets/0c68d640-805c-4fe5-897e-698320c6b565" />

