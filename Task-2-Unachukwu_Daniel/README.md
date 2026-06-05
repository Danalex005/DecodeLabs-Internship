# 🏢 Company Ratings & Jobs — Data Analytics Project

> **Week 2 Task | DecodeLabs Internship**  
> A full end-to-end data analytics pipeline built on a company ratings dataset from an Indian jobs platform.

---

## 🗂️ About This Project

Week 2 at DecodeLabs and the dataset was a step up. I was handed nearly 10,000 company listings from what looks like an Indian jobs platform — similar to Glassdoor or AmbitionBox — and had to run a complete analytics pipeline on it.

What made this one more interesting than week 1 was the data quality challenges. The `Reviews` and `Salaries` columns stored numbers as text like `72k` and `1.1L` — Python can't do math on those. I had to write custom functions to convert them, and along the way debugged a case-sensitivity bug that broke everything. Real-world messy data, real-world fixes.

The dataset contains **9,978 company listings** across **6 features** covering ratings, industry types, employee reviews, salary data, and city locations.

---

## ✅ Tasks Completed

| # | Task | Description |
|---|------|-------------|
| 1 | Data Collection & Understanding | Loaded the dataset, explored structure, identified data types and missing values |
| 2 | Data Cleaning & Preprocessing | Removed 500 duplicates, fixed text-based numeric columns, handled missing values |
| 3 | Exploratory Data Analysis (EDA) | Analysed company ratings, industry distribution, city breakdown, and review patterns |
| 4 | Data Visualisation | Built 7 charts using Matplotlib and Seaborn |
| 5 | Predictive Modelling | Built Linear Regression and Logistic Regression models to predict company ratings |

---

## 📁 Dataset Overview

- **Rows:** 9,978 company listings (9,478 after removing duplicates)
- **Columns:** 6 original + 2 created during cleaning = 8 total
- **Source:** Indian jobs platform (similar to Glassdoor / AmbitionBox)
- **File:** `company_data_csv.xlsx`

### Columns

| Column | Type | Description |
|--------|------|-------------|
| Name | Text | Name of the company |
| Rating | Float | Company rating out of 5.0 |
| Company_type | Text | Industry or sector the company belongs to |
| Reviews | Text | Number of employee reviews stored as text (e.g. 72k, 1.1L) |
| Salaries | Text | Number of salary entries stored as text (e.g. 9.9L, 6.5L) |
| Cities | Text | City where the company operates |
| Reviews_Count | Integer | Reviews converted to numeric (created in Task 2) |
| Salaries_count | Float | Salaries converted to numeric (created in Task 2) |

---

## 🧹 Data Cleaning Highlights

This dataset had more real-world messiness than week 1 — here's what I dealt with:

- ✅ **500 duplicate rows removed** — dataset went from 9,978 to 9,478 rows
- ✅ **353 missing Cities** — filled with "Unknown" to preserve all records
- ✅ **4 missing Salaries** — filled with "No Data" before conversion
- ✅ **Text-to-number conversion** — wrote custom functions to parse `72k` → `72000` and `1.1L` → `110000`
- ✅ **Column names standardised** — all converted to lowercase to prevent case errors
- ⚠️ **328 rows** had city/location data in the `Company_type` column instead of industry names — flagged as a data quality issue

### The Bug I Hit 🐛

My converter function was checking for uppercase `'K'` but the data used lowercase `'k'`. One wrong letter broke the entire conversion. Fixed it, moved on — but it's a good reminder that real data never cooperates perfectly.

```python
# The fix — always check for lowercase k in real data
def convert_reviews(value):
    if isinstance(value, str):
        value = value.replace(' Reviews', '').strip()
        if 'L' in value:
            return float(value.replace('L', '')) * 100000
        elif 'k' in value:   # lowercase k, not K
            return float(value.replace('k', '')) * 1000
    return float(value)
```

---

## 🔍 Key Findings

- ⭐ Only **3.1%** of nearly 10,000 companies achieve an Excellent rating (4.5+)
- 📊 **46.3%** of all companies are rated Average (3.5–3.9) — mediocrity is the norm
- 💻 **IT Services & Consulting** is the single largest industry at 12.9% of all listings
- 🏙️ **Mumbai** (1,509) and **Bengaluru** (1,444) host over 30% of all companies
- 🔎 **TCS** leads with 110,000 employee reviews — far ahead of any other company
- 📉 The biggest companies (TCS, Accenture, Wipro) are rated only **3.3–3.7** — fame does not equal satisfaction
- 🌍 International listings also present: London, New York, Dubai, Singapore

### Rating Distribution

| Category | Range | Count | % |
|----------|-------|-------|---|
| Excellent | 4.5 – 5.0 | 296 | 3.1% |
| Good | 4.0 – 4.4 | 2,688 | 28.4% |
| Average | 3.5 – 3.9 | 4,392 | 46.3% |
| Below Average | 3.0 – 3.4 | 1,725 | 18.2% |
| Poor | Below 3.0 | 377 | 4.0% |

---

## 🤖 Predictive Model Results

Built two models to predict company quality from review and salary data volumes.

### Linear Regression — Predicting Exact Rating

| Metric | Result |
|--------|--------|
| R² Score | Low — review/salary volume weakly predicts ratings |
| Key Insight | Qualitative factors drive ratings, not company size |

### Logistic Regression — Classifying Good vs Not Good

| Metric | Result |
|--------|--------|
| Accuracy | **69.36%** |
| Class 0 Recall (Not Good) | **1.00** — finds all poor companies |
| Class 1 Recall (Good) | **0.00** — struggles to identify good companies |
| Sample Prediction | Rating 4.06 predicted for 50k reviews + 2M salary entries |

### The Real Insight 💡

The model's limited accuracy wasn't a failure — it was a finding. **Review count and salary volume alone cannot predict whether a company is good to work for.** The things that actually matter — culture, management, growth opportunities — don't live in a number column. Sometimes what the model can't predict tells you more than what it can.

---

## 🛠️ Tools & Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_absolute_error, r2_score, accuracy_score, classification_report
```

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, and analysis |
| Matplotlib | Data visualisation |
| Seaborn | Enhanced chart styling |
| Scikit-learn | Machine learning models |
| Google Colab | Development environment |

---

## 📊 Visualisations Built

1. **Top 10 Cities by Number of Companies** — Bar Chart
2. **Distribution of Company Ratings** — Histogram
3. **Rating Categories** — Pie Chart
4. **Top 10 Industries by Average Rating** — Horizontal Bar Chart
5. **Top 10 Most Reviewed Companies** — Bar Chart
6. **Average Rating by City** — Bar Chart
7. **Company Rating vs Number of Reviews** — Scatter Plot ⭐ *(most insightful)*

---

## 🚀 How to Run

1. Clone this repository
```bash
git clone https://github.com/yourusername/company-ratings-analytics.git
```

2. Open `analysis.ipynb` in Google Colab or Jupyter Notebook

3. Upload `company_data_csv.xlsx` to your Colab session

4. Run all cells from top to bottom

---

## 💡 What I Learned

- Real datasets are messier than tutorial datasets — numbers stored as text, columns with the wrong data in them, duplicates everywhere
- Case sensitivity matters in Python — `'K'` and `'k'` are not the same thing and will break your code silently
- Always run Colab cells in order — skipping steps means Python doesn't know what you defined earlier
- A model with 69% accuracy can still be useful — it depends on what you're using it for
- Sometimes the most valuable insight from a model is understanding what it *cannot* predict
- The biggest companies are not always the best companies to work for — the data proved it

---

## 👤 Author

**DanAlex**  
Data Analytics Intern @ DecodeLabs  
[LinkedIn](https://linkedin.com/in/yourprofile) | [GitHub](https://github.com/yourusername)

---

*Week 2 of my internship at DecodeLabs. More projects coming weekly.*
