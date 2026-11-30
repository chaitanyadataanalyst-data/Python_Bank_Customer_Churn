🏦 Bank Customer Churn Analysis Project
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-Data%20Analysis-orange?logo=numpy)

![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-green?logo=pandas)
---

 📌 Project Overview
This project demonstrates a complete customer churn analysis pipeline using NumPy and Pandas:
- Data Validation
- Customer Churn Analysis
- Geography-wise Churn Analysis
- Age-wise Churn Analysis
- Financial Analysis
- Customer Segmentation
- Business Insights & Recommendations
The dataset represents customer information from a bank and helps identify factors influencing customer churn.
---

📂 Dataset
- **Churn_Modelling.csv** → Customer demographics, geography, age, balance, product usage, activity status and churn information.
### Key Columns
- CustomerId
- Geography
- Age
- Balance
- NumOfProducts
- IsActiveMember
- Exited
---

🧹 Data Validation Highlights
- Checked dataset dimensions (Rows & Columns)
- Reviewed first 5 records
- Validated data types using `.info()`
- Checked missing values
- Checked duplicate records
- Checked duplicate customer IDs
- Verified customer churn records
---

📈 Customer Churn KPIs
- Total Customers Analysed
- Total Churned Customers
- Total Retained Customers
- Overall Churn Rate
- Country-wise Churn Rate
- Active vs Inactive Customer Churn Rate
---

🔎 Geography-wise Churn Analysis
#  Metrics Analysed
- Churned Customers by Country
- Total Customers by Country
- Country-wise Churn Rate
# Key Finding
- Germany has the highest churn rate among all countries.
- France and Spain have significantly lower churn rates.
---

👥 Age-wise Customer Analysis
# Metrics Analysed
- Average Age of Churned Customers
- Average Age of Retained Customers
- Churn Rate by Age Group

# Customer Groups
- Young Customers (Below 30)
- Middle-Aged Customers (30–50)
- Senior Customers (Above 50)

# Key Finding
- Senior customers have the highest churn rate.
- Young customers have the lowest churn rate.
---

💰 Financial Analysis
# Metrics Analysed
- Average Balance of Churned Customers
- Average Balance of Retained Customers
- Total Balance Lost Due to Churn


# Key Finding
- Churned customers hold higher balances than retained customers.
- Customer churn results in significant balance loss for the bank.
---

👨‍💼 Customer Segmentation Insights
# Active vs Inactive Customers
- Churn Rate of Active Customers
- Churn Rate of Inactive Customers

# Key Finding
- Inactive customers are more likely to churn than active customers.
---

🛒 Product Usage Analysis
# Metrics Analysed
- Churn Rate by Number of Products

# Product Groups
- 1 Product
- 2 Products
- 3 Products
- 4 Products

# Key Finding
- Customers with 3 and 4 products show extremely high churn rates.
- Customers using multiple products require immediate attention.
---
🚨 High-Risk Customer Segments
- German Customers
- Senior Customers
- Inactive Customers
- High-Balance Customers
- Customers with 3 Products
- Customers with 4 Products
---

🏆 Business Winners & Risks
- Highest Churn Country → Germany
- Highest Risk Age Group → Senior Customers
- Highest Risk Customer Segment → Inactive Customers
- High-Balance Customers are more likely to churn
- Product usage has a strong impact on churn behaviour
---

🎯 Business Recommendations
1. Focus on Germany
Develop targeted retention campaigns and investigate customer satisfaction issues.
2. Retain Senior Customers
Provide personalized support and banking services tailored to their needs.
3. Protect High-Value Customers
Create loyalty programs and special benefits for customers with high balances.
 4. Increase Customer Engagement
Re-engage inactive customers through offers, communication campaigns and personalized experiences.


5. Review Product Strategy
Investigate the reasons behind the high churn rates among customers using multiple products.
6. Build Predictive Churn Monitoring
Identify high-risk customers early and take action before they leave.
---

🛠️ Tools & Libraries
- Python 3.x
- NumPy
- Pandas
---



