# Paystack Revenue Dashboard | End-to-End Fintech Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

> Transforming raw Paystack transaction data into executive revenue insights for Nigerian businesses.

## 📸 Dashboard Preview

![Paystack Dashboard](paystack-dashboard.png)

## 🎯 Business Problem

Nigerian businesses using Paystack need to track revenue, success rates, and failure reasons. This project automates the full data pipeline to solve that.

## 🔧 Architecture & Workflow

**Paystack API → Python (ETL) → SQLite → Power BI**

1.  **Extract:** Python fetches live data from Paystack API using Requests
2.  **Transform:** Cleaned with Pandas - handled failed transactions, created date dimensions
3.  **Load:** Stored in SQLite for lightweight analytics
4.  **Visualize:** Built interactive Power BI dashboard with DAX measures

## 📊 Key KPIs & Insights

- Total Revenue & Transaction Volume
- Transaction Success vs Failed Rate
- Daily/Monthly Revenue Trend
- Revenue by Payment Channel (Card, Bank, USSD)
- Top Customers & Failure Reasons

## 🛠️ Tech Stack

- **Languages:** Python, DAX, SQL
- **Tools:** Power BI, SQLite, GitHub, Paystack API
- **Libraries:** Pandas, Requests

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Paystack-revenue-dashboard.pbix` | Full interactive Power BI file |
| `paystack-dashboard.png` | Dashboard screenshot |

## 🚀 How to Use

1.  Download the `.pbix` file
2.  Open in Power BI Desktop
3.  Interact with filters and KPIs

## 👤 Author

**Itanyi Samson** - Data Engineer | Data Analyst | Data Security
Focused on building secure end-to-end data pipelines for fintech.

*Open for Data Engineer, Data Analyst, Data Security roles and freelance projects.*
*Available for Remote - Worldwide*

🔗 LinkedIn: https://www.linkedin.com/in/itanyi-samson-322a45201/
📧 Email: itanyisamson@gmail.com
