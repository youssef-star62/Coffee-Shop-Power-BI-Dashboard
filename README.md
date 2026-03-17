# ☕ Coffee Shop Loyalty Analytics Dashboard
> A full end-to-end Power BI dashboard analyzing a 30-day coffee shop loyalty program — 17K customers and 306K events.

---

## 📊 Dashboard Pages

### 1. Overview Analysis
![Overview](screenshots/Overview.png)

### 2. Offer Performance
![Offer Performance](screenshots/Offer_Performance.png)

### 3. Customer Segmentation
![Customer Segmentation](screenshots/Customer_Segmentation.png)

### 4. Time Analysis
![Time Analysis](screenshots/Time_Analysis.png)

---

## 🔍 Key Insights

| Insight | Finding |
|---|---|
| Best offer type | Discount has highest completion rate **(58.64%)** |
| Gender response | Female customers respond **13% better** to offers than males |
| Top revenue segment | **60+ age group** generates the most revenue ($0.75M) |
| Income surprise | **Mid-income ($50K–$80K)** outspends high-income customers |
| Peak week | **Week 4** is the highest revenue week ($0.49M) |
| Customer growth | Acquisition peaked in **2017** with 5.6K new members |
| Offer behavior | Offers sent in **weekly batches** — view rates spike within 24hrs |

---

## ⚠️ Data Challenges & Solutions

| Challenge | Solution |
|---|---|
| `value` column stored two different data types (offer_id & amount mixed in one column) | Parsed both formats separately in Power Query using `Text.BetweenDelimiters` |
| `offer completed` used `offer_id` (underscore) while other events used `offer id` (space) | Detected both formats in Power Query and handled each case separately |
| Completion rate wouldn't filter by offer type | Set cross-filter direction to **Both** in the data model |
| `became_member_on` stored as a number (e.g. 20170212) not a date | Converted using Power Query `#date()` function |
| Calculated columns kept failing as measures | Learned the difference between **row context** (columns) and **filter context** (measures) |
| Age 118 appearing as valid age | Identified as placeholder for missing values and filtered out |

---

## 🛠️ Tools & Technologies

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft&logoColor=white)

- **Power BI** — Dashboard design & data visualization
- **DAX** — Measures: completion rate, segmentation, time intelligence
- **Power Query (M)** — Data cleaning, transformation & ETL
- **Data Modeling** — Relationships, calculated columns, star schema

---

## 📁 Dataset

| Table | Rows | Description |
|---|---|---|
| customers | 17,000 | Demographics: gender, age, income, join date |
| events | 306,534 | Transactions, offer received/viewed/completed |
| offers | 10 | Offer specs: BOGO, discount, informational |

**Source:** Starbucks-style loyalty program simulation dataset

---

## 📄 Full Report

📥 [Download PDF Report](Coffee_Shop_Dashboard.pdf)

---

## 👤 Author

**Youssef Sherif Salah Eldin** — Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youssef-sherif-/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/youssef-star62)
[![Portfolio](https://img.shields.io/badge/Portfolio-FDF6EC?style=for-the-badge&logo=google-chrome&logoColor=black)](https://youssef-star62.github.io/Updated-Portfolio/)

---

*⭐ If you found this useful, please give it a star!*
