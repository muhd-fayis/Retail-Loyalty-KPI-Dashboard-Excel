KPI & Loyalty Metric Definitions


Top-Level Executive KPIs

• Total Revenue ($2,297,200.86): =SUM(Table1[Sales]) — Gross retail sales across all regions and categories.
• Total Profit ($286,397.02): =SUM(Table1[Profit]) — Net operating profit after discounts and product costs.
• Average Order Value ($229.86): =AVERAGE(Table1[Sales]) — Mean transaction line value.
• Overall Profit Margin (12.47%): =SUM(Table1[Profit]) / SUM(Table1[Sales]) — Company-wide profitability ratio.

Loyalty Tier Segmentation Logic


Tier	Eligibility Rule	Revenue Share
Gold Loyalty
	Repeat shopper (Orders &gt; 1) with cumulative spend ≥ $3,000	66.1%
Silver Loyalty
	Repeat shopper (Orders &gt; 1) with cumulative spend $1,000 – $2,999	30.6%
Blue Loyalty
	Repeat shopper (Orders &gt; 1) with cumulative spend < $1,000	3.2%
One-Time Shopper
	Single transaction (Orders = 1)	0.1%