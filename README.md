# Customer Savings – Modelling & Ethics

This repository contains an end-to-end exploration and modelling exercise to predict **annual net savings** for bank customers, using demographic, income and spending features.

The work is implemented in a single Jupyter notebook:

> `notebooks/EDA+training.ipynb`

---

## TL;DR

- Baseline **OLS regression** explains roughly **a quarter of the variance** in annual savings, with an MAE of about **£5,600**.
- A **two-stage approach** works better than a single regression:
  1. **Stage 1**: **Classify** whether a customer is a saver (`is_saver` = annual savings > 0).  
  2. **Stage 2**: For savers only, **predict the savings amount** with a regression model.
- **Interpretability:** OLS shows that **age, credit score, and savings balance** are consistently strong drivers of savings.
- **Ethical red flags:** features such as **gender, ethnicity, geo_region**, and **gambling_spend** raise fairness concerns.
- Removing ethically questionable features had **minimal impact on accuracy**, which supports dropping them in a responsible deployment.
- The biggest improvement opportunity is **Stage-1 classification** (zero vs positive savers).
- **XGBoost** with regularisation performs best on positive savers in this notebook, but needs careful tuning and ethical feature selection before any production use.

![XGB model result ](images/final-result.png)
---

## Project Goal

Predict customer **annual net savings** (`annual_net_savings_lbg`) using a combination of:

- Demographics (e.g. age, gender, ethnicity_group, geo_region)
- Income and spending (salary, other income, childcare, housing, etc.)
- Savings behaviour (savings balances, observed surplus)

The focus is not only on predictive accuracy but also on:

- **Interpretability** (so stakeholders can understand drivers)
- **Fairness and ethics** (avoiding discriminatory or problematic features)

---


## Data

The notebook loads an Excel file:

- **Path (recommended):** `data/savings_customers_data_v1 8.xlsx`

Main variables:

- **Target**
  - `annual_net_savings_lbg` – annual net savings (continuous)
- **Numeric features** (example set)
  - `age`
  - `credit_score`
  - `gambling_spend`
  - `net_salary`
  - `other_income`
  - `observed_income`
  - `housing_spend`
  - `childcare_spend`
  - `observed_surplus`
  - `savings_bal_lbg`
- **Categorical features**
  - `gender`
  - `ethnicity_group`
  - `geo_region`

The notebook also creates a derived binary flag:

- `is_saver` – 1 if `annual_net_savings_lbg > 0`, else 0  
  Used for Stage-1 classification.

> **Note:** The dataset is assumed to be anonymised and synthetic or appropriately governed. If used with real customer data, ensure you comply with all relevant data protection and governance policies.

---

## Modelling Approach

The notebook walks through the following steps:

### 1. Data loading and cleaning
- Read Excel file into a Pandas dataframe.
- Basic cleaning:
  - Remove or impute missing values where appropriate.
  - Check numerical vs categorical columns.
  - Remove multicollinear derived features where relevant (e.g. `observed_income`, `observed_surplus`).

### 2. Exploratory Data Analysis (EDA)
- Summary statistics and distributions.
- Outlier checks (e.g. IQR rule).
- Pairplots for key numeric features grouped by categorical variables.
- Visual inspections of:
  - Income vs savings.
  - Savings balances and extreme values (e.g. > £2m).
  - Demographic skews (e.g. dominant ethnic groups).

### 3. Baseline modelling (OLS Regression)
- Use `statsmodels` OLS to build an interpretable regression with:
  - Numeric and encoded categorical features.
- Inspect:
  - Coefficients and signs.
  - Statistical significance.
  - Multicollinearity via VIF.
- Evaluate model performance with:
  - R²
  - RMSE / MAE
  - Residual diagnostics.

### 4. Two-Step Modelling

**Stage 1 – Classification (`is_saver`)**

- Create label: `is_saver = (annual_net_savings_lbg > 0)`.
- Split into train/test sets.
- Train a simple classifier (e.g. logistic regression or similar from scikit-learn).
- Evaluate with:
  - Accuracy
  - Precision, Recall, F1
  - Confusion matrix

**Stage 2 – Regression (positive savers only)**

- Filter to rows where `is_saver == 1`.
- Train OLS / regression model to predict `annual_net_savings_lbg`.
- Evaluate on positive savers with:
  - R²
  - RMSE / MAE
  - Residual analysis

The notebook compares this **two-stage pipeline** against a single regression on all customers.

### 5. XGBoost on Positive Savers

- Use `XGBRegressor` from `xgboost` on the subset `is_saver == 1`.
- Include regularisation parameters to reduce overfitting.
- Compare performance to OLS on positive savers.
- Discuss trade-offs:
  - Better predictive performance.
  - Reduced interpretability.
  - Need for careful feature auditing.

---

## Ethical Considerations

The notebook explicitly flags the following features as **ethically sensitive**:

- `gender`
- `ethnicity_group`
- `geo_region`
- `gambling_spend`

These may act as **proxies for inequality** or lead to discriminatory outcomes if used in decisioning.

The analysis explores:

- Training models **with and without** these features.
- Observing that **removing them barely changes performance**, which is strong evidence that they can and should be dropped for responsible use.

**Recommendation:**

- In any production-grade model:
  - **Exclude** ethically questionable features by default.
  - Conduct fairness analysis (e.g. performance by subgroup).
  - Align with organisational ethics, regulation, and legal guidance.

---

## Repository Structure

Recommended layout:

```text
bank-savings-forecasting/
├─ README.md                  # This file
├─ requirements.txt           # Python dependencies
├─ .gitignore                 # Ignore data, cache, and notebook noise
├─ notebooks/
│  └─ EDA+training.ipynb
└─ data/
   └─ savings_customers_data_v1 8.xlsx
   └─ data_dictionary_v1_8.xlsx