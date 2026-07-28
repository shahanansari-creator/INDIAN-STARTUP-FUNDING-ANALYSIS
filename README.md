# INDIAN-STARTUP-FUNDING-ANALYSIS

# 🚀 Indian Startup Funding — EDA, BI Dashboard & Predictive Modeling

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-EDA-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit--learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Chart.js](https://img.shields.io/badge/Chart.js-Dashboard-FF6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![License](https://img.shields.io/badge/License-MIT-teal)](#license)

> An end-to-end analytics project on India's startup funding ecosystem — from raw CSV to a polished BI dashboard, a documented ML model, and a full written report.

---

## 📖 Overview

India's startup ecosystem spans FinTech, EdTech, HealthTech, SaaS, AgriTech, and more, with capital flowing across dozens of cities and states. This project explores a structured dataset of **300 Indian startups (FY 2018–2026)** to answer a few practical questions:

- Which industries, states, and cities are attracting the most capital?
- How does funding break down across stages — Seed through Series C?
- Does team size, geography, or industry actually predict how much a startup raises?
- Can all of this be packaged into something a non-technical stakeholder can explore on their own?

The project ships four deliverables that work together, described below.

---

## ✨ Key Findings

| Metric | Value |
|---|---|
| Total funding raised | **$7.42B** |
| Startups analyzed | **300** |
| Average deal size | **$24.7M** |
| Years covered | **2018 – 2026** |
| Top industry by funding | **FinTech** ($1.03B) |
| Top state by funding | **Maharashtra** ($1.07B) |
| Best model R² (Linear Regression) | **0.032** |

> 🔍 **Honest takeaway:** Industry, state, funding stage, year, and employee count show almost no correlation with funding amount in this dataset (all |r| < 0.05). A Random Forest model actually performed *worse* than predicting the average (R² = -0.114). Rather than hide this, the report documents it as a finding in its own right — see [`Indian_Startup_Funding_BI_Report.docx`](#-project-structure) for the full discussion.

---

## 📦 Project Structure

```
├── Indian_Startup_Funding_Dataset.csv       # Source dataset (300 rows, 11 columns)
├── Indian_Startup_Funding_EDA_ML.ipynb      # Google Colab notebook — EDA + ML model
├── Startup_Funding_BI_Dashboard.html        # Standalone interactive BI dashboard
├── Indian_Startup_Funding_BI_Report.docx    # Full written report (12 pages)
└── README.md                                # You are here
```

---

## 🗂️ Dataset

**File:** `Indian_Startup_Funding_Dataset.csv` · 300 rows · 11 columns · no missing values, no duplicates

| Column | Type | Description |
|---|---|---|
| `Startup_ID` | Integer | Unique identifier for each startup |
| `Startup_Name` | Text | Anonymized startup name |
| `Industry` | Category | Sector of operation (10 industries) |
| `City` | Category | Headquarters city |
| `State` | Category | Indian state (9 states) |
| `Funding_Year` | Integer | Year the round closed (2018–2026) |
| `Funding_Stage` | Category | Seed, Pre-Series A, Series A, Series B, Series C |
| `Lead_Investor` | Category | Lead investor for the round |
| `Funding_Amount_USD` | Numeric | Capital raised, in USD |
| `Employees` | Integer | Headcount at time of round (6–500) |
| `Status` | Category | Operating status (all records: `Active`) |

---

## 🔎 1. Exploratory Data Analysis & ML Notebook

**File:** [`Indian_Startup_Funding_EDA_ML.ipynb`](./Indian_Startup_Funding_EDA_ML.ipynb) — built for **Google Colab**

Covers:
- Data quality checks (missing values, duplicates, summary stats)
- Visualizations — industry breakdown, funding stage distribution, top cities, funding trend over time, industry-wise totals, employees vs. funding, top investors, correlation heatmap
- Feature encoding and an 80/20 train/test split
- Two regression models — **Linear Regression** and **Random Forest** — trained to predict `Funding_Amount_USD`
- Model evaluation (MAE, RMSE, R²), feature importance, and a live example prediction

### Run it yourself
1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Upload `Indian_Startup_Funding_Dataset.csv` to the Colab session (📁 icon → upload)
3. `Runtime → Run all`

No setup required — every library used (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`) is preinstalled in Colab.

---

## 📊 2. BI Dashboard — "Startup Pulse"

**File:** [`Startup_Funding_BI_Dashboard.html`](./Startup_Funding_BI_Dashboard.html) — a single self-contained HTML file (data embedded, no server or install needed)

A dark, finance-terminal-styled dashboard built with vanilla JS + [Chart.js](https://www.chartjs.org/), letting anyone filter and explore the data live.

**Features:**
- 📌 KPI strip — Total Funding, Avg. Deal Size, Startups Tracked, Median Team Size (all recalculate on filter)
- 🎛️ Filters — Industry, State, Funding Stage, Funding Year, plus one-click reset
- 📈 Funding trend line, funding-stage donut, industry bar chart, team-size-vs-funding bubble chart, top cities chart
- 🏆 Leaderboards — top-funded states, most active investors
- 📋 Sortable startup directory table (click any column header)
- 📰 Scrolling "Top Deals" ticker

### Run it yourself
Just open `Startup_Funding_BI_Dashboard.html` in any modern browser — double-click the file, no server or dependencies required.

---

## 📄 3. Business Intelligence Report

**File:** [`Indian_Startup_Funding_BI_Report.docx`](./Indian_Startup_Funding_BI_Report.docx) — 12-page Word document

A complete narrative write-up of the project, including:

1. Executive Summary
2. Introduction & Objectives
3. Dataset Overview
4. Methodology & Tools
5. Exploratory Data Analysis & Findings
6. BI Dashboard Overview
7. Machine Learning Model (with honest performance discussion)
8. Key Insights & Recommendations
9. Conclusion

---

## 🤖 Machine Learning Summary

**Goal:** Predict `Funding_Amount_USD` from `Industry`, `State`, `Funding_Stage`, `Funding_Year`, and `Employees`.

| Model | MAE (USD) | RMSE (USD) | R² Score |
|---|---|---|---|
| Linear Regression | $11,914,842 | $14,203,183 | 0.032 |
| Random Forest | $12,897,833 | $15,236,627 | -0.114 |

**Feature importance (Random Forest):** Employees (0.39) > Funding_Year (0.17) ≈ State (0.17) > Industry (0.16) > Funding_Stage (0.11)

**Interpretation:** Neither model explains meaningful variance in funding amount. This suggests funding size in this dataset isn't well predicted by the available startup attributes alone — a real-world model would likely need revenue, growth metrics, founder background, and market size to perform better. See the full report for details.

---

## 🛠️ Tech Stack

| Purpose | Tools |
|---|---|
| Data handling | Pandas, NumPy |
| Visualization (notebook/report) | Matplotlib, Seaborn |
| Visualization (dashboard) | HTML, CSS, JavaScript, Chart.js |
| Machine Learning | Scikit-learn (Linear Regression, Random Forest) |
| Notebook environment | Google Colab |
| Reporting | Word (.docx) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/indian-startup-funding-analysis.git
cd indian-startup-funding-analysis
```

- 📓 **For analysis:** open `Indian_Startup_Funding_EDA_ML.ipynb` in Google Colab
- 📊 **For exploration:** open `Startup_Funding_BI_Dashboard.html` in your browser
- 📄 **For the write-up:** open `Indian_Startup_Funding_BI_Report.docx`

---

## 🔮 Future Improvements

- Add revenue, growth rate, and founder-experience fields to improve predictive power
- Reframe the ML task as classification (predicting funding stage or a funding bracket) instead of exact dollar amounts
- Try gradient boosting (XGBoost/LightGBM) once richer features are available
- Turn the dashboard into a live app (Streamlit/Plotly Dash) with a refreshable data source

---

## 📜 License

This project is intended for educational and portfolio purposes. Feel free to fork, adapt, and build on it.

---

## ⭐ Acknowledgements

Built as an educational data analytics project exploring India's startup funding ecosystem. If you found this useful, consider starring ⭐ the repo!
