# 📊 E-Commerce Orders — Data Analytics Project

> **Week 1 Task | DecodeLabs Internship**  
> A full end-to-end data analytics pipeline built on a real e-commerce orders dataset.

---

## 🗂️ About This Project

This was my first week task at DecodeLabs. I was given an e-commerce orders dataset and had to work through a complete data analytics pipeline from scratch — no template, just the data and a goal.

The dataset contains **1,200 orders** and **14 features** covering customer purchases made between January 2023 and June 2025 across 7 product categories.

---

## ✅ Tasks Completed

| # | Task | Description |
|---|------|-------------|
| 1 | Data Collection & Understanding | Loaded the dataset, explored structure, identified data types and missing values |
| 2 | Data Cleaning & Preprocessing | Handled missing values, removed duplicates, validated all columns |
| 3 | Exploratory Data Analysis (EDA) | Analysed sales trends, product performance, payment methods, and referral sources |
| 4 | Data Visualisation | Built 6 charts using Matplotlib and Seaborn |
| 5 | Predictive Modelling | Trained a Linear Regression model to predict customer total spend |

---

## 📁 Dataset Overview

- **Rows:** 1,200 orders  
- **Columns:** 14 features  
- **Period:** January 2023 – June 2025  
- **File:** `Dataset_for_Data_Analytics.xlsx`

### Columns

| Column | Type | Description |
|--------|------|-------------|
| OrderID | Text | Unique order identifier |
| Date | Datetime | Date the order was placed |
| CustomerID | Text | Unique customer identifier |
| Product | Text | Product category purchased |
| Quantity | Integer | Number of units ordered |
| UnitPrice | Float | Price per item |
| ShippingAddress | Text | Customer delivery address |
| PaymentMethod | Text | Payment method used |
| OrderStatus | Text | Current order status |
| TrackingNumber | Text | Shipping tracking reference |
| ItemsInCart | Integer | Total items in cart at checkout |
| CouponCode | Text | Discount coupon applied (if any) |
| ReferralSource | Text | Marketing channel that referred the customer |
| TotalPrice | Float | Final amount paid |

---

## 🔍 Key Findings

- 📦 **Printer** was the most ordered product (181 orders)
- 💰 Average order value was **$1,053.97** with a max of **$3,456.40**
- 📣 **Instagram** was the top revenue-generating referral source
- ⚠️ **41.4%** of all orders were either Cancelled or Returned — a major business concern
- 💳 All 5 payment methods were used almost equally (19–22% each)
- 🎟️ The only missing data was in `CouponCode` — 309 rows (26%), which is expected

---

## 🤖 Predictive Model Results

Built a **Linear Regression** model to predict `TotalPrice` from `Quantity`, `UnitPrice`, and `ItemsInCart`.

| Metric | Result |
|--------|--------|
| R² Score | **0.89** (89% accuracy) |
| Mean Absolute Error | **$211.53** |
| Sample Prediction | **$755.22** for Qty=3, Price=$250, Cart=5 |

The model achieved **89% accuracy** using just 3 input features.

---

## 🛠️ Tools & Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_absolute_error, r2_score
```

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, and analysis |
| Matplotlib | Data visualisation |
| Seaborn | Enhanced chart styling |
| Scikit-learn | Machine learning model |
| Google Colab | Development environment |

---

## 📊 Visualisations Built

1. **Number of Orders per Product** — Bar Chart
2. **Total Revenue per Product** — Horizontal Bar Chart
3. **Payment Method Distribution** — Pie Chart
4. **Order Status Breakdown** — Bar Chart
5. **Monthly Sales Trend** — Line Chart
6. **Revenue by Referral Source** — Bar Chart

---

## 🚀 How to Run

1. Clone this repository
```bash
git clone https://github.com/yourusername/ecommerce-data-analytics.git
```

2. Open `analysis.ipynb` in Google Colab or Jupyter Notebook

3. Upload `Dataset_for_Data_Analytics.xlsx` to your Colab session

4. Run all cells from top to bottom

---

## 💡 What I Learned

- How to profile and understand a real dataset quickly using Pandas
- The importance of checking data types before doing any analysis
- That Python is case-sensitive and one wrong letter (`K` vs `k`) can break everything
- How to run cells in the correct order in Colab — Python forgets what was defined if you skip steps
- That an R² score of 0.89 is genuinely strong for a first model
- How to interpret model results and turn numbers into real business insights

---

## 👤 Author

**DanAlex**  
Data Analytics Intern @ DecodeLabs  
[LinkedIn](https://linkedin.com/in/yourprofile) | [GitHub](https://github.com/yourusername)

---

*Week 1 of my internship at DecodeLabs. More projects coming weekly.*
