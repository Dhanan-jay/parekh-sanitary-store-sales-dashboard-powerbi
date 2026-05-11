# 🛁 Parekh Sanitary Store Sales Dashboard – Power BI

Interactive sales dashboard built for a sanitaryware retail business to analyze sales performance, profitability, customer contribution, and branch-level insights using Power BI and DAX.

---

# 📌 Table of Contents

- Overview
- Business Problem
- Dataset
- Tools & Technologies
- Key KPIs
- Business Questions
- Dashboard Features
- DAX Measures Used
- Project Structure
- Dashboard Insights
- How to Use
- Final Outcome
- Author

---

# 📖 Overview

This project focuses on building an interactive business dashboard for a sanitaryware retail store using Power BI. The dashboard helps track sales, profit, inventory, customer behavior, and branch performance for better business decision-making.

The project was designed with a real-world MIS (Management Information System) reporting approach.

---

# 💼 Business Problem

Retail businesses generate large amounts of transaction data daily. Without proper reporting systems, it becomes difficult to:

- Track overall sales and profitability
- Monitor branch performance
- Identify top-performing brands and categories
- Analyze customer contribution
- Detect inventory risks
- Make data-driven business decisions

This dashboard solves these problems through interactive visual analytics.

---

# 📂 Dataset

The dataset contains retail transaction data including:

- Date
- Branch
- Transaction Type
- Category
- Brand
- Product Name
- Units Sold
- Sales Value
- Cost Value
- Inventory On Hand
- Reorder Level
- Supplier
- Customer Type
- Payment Mode
- Invoice Number

---

# 🛠️ Tools & Technologies

- Power BI
- Power Query
- DAX
- Excel
- Data Modeling
- Interactive Visualizations

---

# 📊 Key KPIs

- Total Sales
- Total Cost
- Gross Profit
- Profit Margin %
- Total Units Sold
- Low Stock Products
- Average Transaction Value

---

# ❓ Business Questions

- Which brands generate highest revenue?
- Which categories contribute most sales?
- Which branch performs better?
- Which customer type contributes most sales?
- How sales changed over time?
- Which products require reorder?
- What is the monthly sales trend?
- Which branch has higher inventory risk?

---

# 📈 Dashboard Features

- Interactive slicers
- Dynamic KPI cards
- Sales trend analysis
- Brand-wise revenue comparison
- Category contribution analysis
- Customer type distribution
- Branch performance tracking
- Responsive filtering across visuals

---

# 🧠 DAX Measures Used

```DAX
Total Sales =
CALCULATE(
    SUM(raw_data[Sales_Value]),
    raw_data[Transaction_Type] = "Sale"
)
```

```DAX
Total Cost =
CALCULATE(
    SUM(raw_data[Cost_Value]),
    raw_data[Transaction_Type] = "Sale"
)
```

```DAX
Gross Profit =
[Total Sales] - [Total Cost]
```

```DAX
Profit Margin % =
DIVIDE([Gross Profit], [Total Sales], 0)
```

---

# 📁 Project Structure

```text
parekh-sanitary-store-sales-dashboard-powerbi/
│
├── README.md
├── parekh_sales_dashboard.pbix
│
├── raw_sales_data.xlsx
│
├── dashboard_preview.png
```

---

# 🔍 Dashboard Insights

- Pachpedi Naka branch generated higher revenue than MG Road
- Toilets category contributed highest sales
- Retail customers contributed major sales share
- Sales performance fluctuated across months


---

# 🚀 How to Use

1. Clone the repository

```bash
git clone https://github.com/Dhanan-jay/parekh-sanitary-store-sales-dashboard-powerbi.git
```

2. Open the `.pbix` file in Power BI Desktop

3. Refresh the dataset if needed

4. Use slicers to interact with the dashboard

---

# ✅ Final Outcome

This project demonstrates:

- Business-oriented dashboard development
- KPI and MIS reporting skills
- DAX calculation logic
- Interactive dashboard design
- Retail sales analysis using Power BI

---

# 👨‍💻 Author

## Dhananjay Thakur

- email: thakurdhananjay196@gmail.com
- LinkedIn: https://www.linkedin.com/in/dhananjay-thakur-290204376
- Aspiring Data Analyst / BI Analyst
- Skilled in Excel, Power BI, DAX, and Dashboard Development