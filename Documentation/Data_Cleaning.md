Data Cleaning & Preparation


1. Encoding Standardization (Python)

The raw Kaggle Sample - Superstore.csv dataset was encoded in Windows-1252. Python (pandas) was used to standardize character encoding and convert the file into a structured .xlsx workbook (Raw_POS_Data sheet, 9,994 rows × 21 columns).

2. Date Normalization (Year_Month)

To enable clean multi-year monthly trend analysis (2014–2017), a standardized Year_Month column (YYYY-MM) was engineered from Order Date.

3. Feature Engineering (Calculated Columns)

Four analytical columns were added to Table1 on Raw_POS_Data:
• Margin_%: =Profit / Sales — Transaction-level profit margin.
• Customer_Orders: =COUNTIFS($F$2:$F$9995, F2) — Total repeat order frequency per Customer ID.
• Customer_Total_Spend: =SUMIFS($R$2:$R$9995, $F$2:$F$9995, F2) — Cumulative lifetime spend per shopper.
• Loyalty_Tier: Nested IF segmentation categorizing shoppers into Gold Loyalty (≥ $3,000), Silver Loyalty ($1,000–$2,999), Blue Loyalty (< $1,000 with repeat orders), and One-Time Shopper (1 order).