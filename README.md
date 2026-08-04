# Bank 360 — Credit Risk, Churn & Fraud Intelligence Platform

An end-to-end data analytics project simulating a real-world banking analytics function: predicting loan defaults, identifying customers at risk of churn, and detecting fraudulent transactions — built on 200,000+ loan records, 10,000 customer profiles, and 284,000+ card transactions.

**Stack:** Python (scikit-learn, pandas) · PostgreSQL · Power BI · SQL

---

## Business Problem

Banks lose revenue through three channels this project addresses:
1. **Credit risk** — loans that default
2. **Customer churn** — customers who close their accounts
3. **Fraud** — unauthorized transactions

This project builds a predictive and analytical pipeline to quantify and visualize risk across all three.

---

## Architecture

```
Raw CSVs (Kaggle) → Python (cleaning + ML models) → PostgreSQL (analytical database)
                                                            ↓
                                                    SQL analysis queries
                                                            ↓
                                                    Power BI dashboard (4 pages)
```

---

## Datasets

| Dataset | Rows | Source |
|---|---|---|
| Bank customer churn | 10,000 | [Kaggle](https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers) |
| Credit card fraud | 284,807 | [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |
| German credit risk | 1,000 | [Kaggle](https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk) |
| Lending Club loans | 200,000 (sampled) | [Kaggle](https://www.kaggle.com/datasets/adarshsng/lending-club-loan-data-csv) |

---

## Machine Learning Models

Three Random Forest classifiers (class-balanced) were trained to predict risk:

| Model | Accuracy | Recall | Business Use |
|---|---|---|---|
| Churn prediction | 85% | 61% | Flag at-risk customers for retention outreach |
| Fraud detection | 99.9% | 73% | Real-time transaction risk scoring |
| Credit default (German) | 72% | 60% | Loan approval risk screening |

---

## Key Findings

- **Risk-based pricing validated:** Default rate rises from 5.16% (Grade A) to 50.39% (Grade G), with interest rates scaling accordingly (6.85% → 27.49%) — confirming the lending model prices risk correctly.
- **Highest churn segment identified:** Germany, ages 45–59, shows a 66% churn rate — more than 3x the overall average — a clear target for retention campaigns.
- **Fraud has a time signature:** Fraud rate peaks at 2 AM (1.71%), roughly 10x the daily average — actionable for real-time monitoring thresholds.

---

## Dashboard

4-page interactive Power BI report:

1. **Executive Summary** — portfolio-wide KPIs across all three risk domains
2. **Credit Risk Deep Dive** — default rate and pricing analysis by grade, term, and purpose
3. **Customer Churn** — churn drivers by geography, age, and account activity
4. **Fraud Monitoring** — transaction-level fraud patterns by time and amount

Screenshots: see `/screenshots`. Full `.pbix` file: see `/dashboard`.

---

## SQL Analysis

Five analytical queries (`/sql/analysis_queries.sql`) covering:
- Churn rate by geography and age cohort
- Fraud pattern detection by hour of day
- Default rate by loan grade
- CTE-based risk segmentation by grade and term
- Window function ranking of high-value churned customers

---

## Repository Structure

```
bank360-analytics/
├── README.md
├── notebooks/          → Python ML models (churn, fraud, credit risk)
├── sql/                → SQL analysis queries
├── dashboard/           → Power BI (.pbix) file
├── screenshots/         → Dashboard page exports
└── business_recommendations.md
```

---

## How to Reproduce

1. Download datasets from the Kaggle links above into `raw_data/`
2. Run notebooks in `notebooks/` to clean data and train models
3. Load cleaned data into PostgreSQL (connection setup in notebook)
4. Run queries in `sql/analysis_queries.sql` for validation
5. Open `dashboard/BANK_360.pbix` in Power BI Desktop, connect to your local PostgreSQL instance

---
https://drive.google.com/file/d/18R0tcgV85i3oBNzsDC28YfU_okRPg27E/view?usp=sharing

## Author

Built as a portfolio project demonstrating end-to-end data analyst skills: data cleaning, predictive modeling, database design, SQL analysis, and business intelligence dashboarding.
