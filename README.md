📊 Retail Sales & Customer Loyalty – Excel KPI Dashboard

   
An interactive Retail Sales & Customer Loyalty KPI Dashboard developed in Microsoft Excel to analyze store-wise sales performance, profit margins, seasonal trends, and customer loyalty tier behavior across 9,994 retail POS transactions ($2.30M total revenue).

📑 Table of Contents

• Project Overview

• Dashboard Preview

• Project Objectives

• Dataset &amp; Documentation

• Feature Engineering &amp; Excel Formulas

• Dashboard Components

• Tools and Technologies

• Repository Structure

• Key Insights &amp; Learnings

• Author

🚀 Project Overview

Retail and supermarket operations rely on understanding repeat customer behavior, category profitability, and regional store performance. The objective of this project is to model retail POS data into a structured loyalty analytics engine that helps stakeholders evaluate:
• Overall revenue, net profit, average order value (AOV), and net profit margin.
• Revenue concentration across customer loyalty tiers (Gold, Silver, Blue, and One-Time Shopper).
• Regional sales vs. profit performance and margin leakage.
• Monthly sales seasonality (2014–2017) and product category contributions.

📸 Dashboard Preview


Executive Loyalty & Store KPI Dashboard
![Retail Loyalty Dashboard Preview](assets/dashboard_preview.png)


Provides a single-page executive overview with top-line KPI cards, regional sales/profit comparisons, loyalty tier revenue breakdown, monthly sales trends, category performance, and interactive multi-chart Slicers.

🎯 Project Objectives

• Segment shoppers into actionable Loyalty Tiers based on order frequency and cumulative spend.
• Track core retail KPIs dynamically using spreadsheet formulas and PivotTables.
• Identify high-performing regions, high-margin categories, and seasonal demand peaks.
• Build an interactive, user-friendly report with synchronized Slicers for instant drill-down analysis.

📂 Dataset & Documentation

• Raw Dataset (data/): Sample Superstore Retail POS Dataset (9,994 rows across 4 years).
• Documentation (documentation/): Detailed methodology notes covering Data Cleaning &amp; Preparation and KPI &amp; Loyalty Metric Definitions.
• Executive Presentation (presentation/): Full 10-slide project walkthrough in Retail_Loyalty_Presentation.pdf.

🧮 Feature Engineering & Excel Formulas

Calculated columns were engineered on the Raw_POS_Data sheet to model customer loyalty behavior before building PivotTables:
• Profit Margin (%): =Profit / Sales
• Customer Order Frequency (Customer_Orders): =COUNTIFS($F$2:$F$9995, F2)
• Customer Lifetime Spend (Customer_Total_Spend): =SUMIFS($R$2:$R$9995, $F$2:$F$9995, F2)
• Loyalty Tier Classification (Loyalty_Tier): =IF(W2=1, "One-Time Shopper", IF(X2&gt;=3000, "Gold Loyalty", IF(X2&gt;=1000, "Silver Loyalty", "Blue Loyalty")))

📊 Dashboard Components

• Top KPI Cards: Dynamic formula-driven summary cards tracking Total Revenue ($2,297,200.86), Total Profit ($286,397.02), Average Order Value ($229.86), and Profit Margin (12%).
• Sales & Profit by Region (Clustered Column Chart): Compares regional revenue against net profit to highlight margin gaps.
• Revenue Share by Loyalty Tier (Doughnut Chart): Visualizes revenue contribution across Gold Loyalty, Silver Loyalty, Blue Loyalty, and One-Time Shopper cohorts.
• Monthly Sales Trend (Line Chart): Tracks multi-year monthly revenue trajectories (Year_Month) to pinpoint seasonal Q4 surges.
• Sales by Product Category (Horizontal Bar Chart): Ranks department revenue across Technology, Furniture, and Office Supplies.
• Interactive Slicers: Synchronized filters for Region, Loyalty_Tier, and Category connected across all four PivotTables via Report Connections.

🛠 Tools and Technologies

• Microsoft Excel / Excel for the Web – Data modeling, formula engineering, PivotTables, Slicers, and dashboard design.
• Python (Pandas) – Initial dataset encoding cleanup (Windows-1252 to .xlsx).
• Gamma – Executive presentation deck design.
• Kaggle – Retail POS dataset source.

## 📁 Repository Structure
```text
Retail-Loyalty-KPI-Dashboard-Excel/
│
├── assets/
│   └── dashboard_preview.png
│
├── dashboard/
│   └── Retail_Loyalty_KPI-Dashboard.xlsx
│
├── data/
│   └── Sample - Superstore.csv
│
├── documentation/
│   ├── Data_Cleaning.md
│   └── KPI_Definitions.md
│
├── presentation/
│   └── Retail_Loyalty_Presentation.pdf
│
├── LICENSE
└── README.md

```


💡 Key Insights & Learnings

• VIP Revenue Concentration: Gold Loyalty customers (lifetime spend ≥ $3,000) generate 66.1% of total revenue, demonstrating the critical value of retention programs for top-tier shoppers.

• Regional Margin Optimization: While West leads total revenue and profit, Central exhibits the lowest profit margin (~7.9%), highlighting opportunities for promotional and discount review.

• Seasonal Demand Peaks: Sales consistently peak during Q4 (September–December) each year, providing clear timing for targeted bonus-point campaigns.

👨‍💻 Author

Muhammed Fayis K
M.Sc. Statistics | Data Analyst | CRM & Retail Analytics Enthusiast

• GitHub: github.com/muhd-fayis

• LinkedIn:  linkedin.com/in/muhammed-fayisk
