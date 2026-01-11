# End-to-End Customer Churn Prediction & Business Insights

## Project Overview
Customer churn directly impacts revenue, making early identification of at-risk customers critical for effective retention strategies.  
This project builds an **end-to-end machine learning pipeline** to predict customer churn and extract **actionable, business-driven insights** using the Telco Customer Churn dataset.

The analysis emphasizes **decision-oriented evaluation**, prioritizing recall to minimize missed churners rather than focusing solely on accuracy.

---

## Business Problem
**Can we predict which customers are likely to churn and identify the key drivers so the business can intervene before revenue is lost?**

A customer is considered churned if they cancel their service. The target variable `Churn Value` indicates whether a customer left the company.

---

## Dataset
- Source: Telco Customer Churn dataset
- Rows: 7,043 customers
- Features include customer tenure, contract type, service usage, billing information, and payment methods.

---

## Project Workflow

### 1. Data Cleaning
- Converted monetary fields to numeric values and handled missing data using tenure-based imputation logic.
- Removed identifiers, geographic fields, and post-outcome variables to prevent **target leakage**.
- Assessed churn class imbalance to inform evaluation strategy.

### 2. Exploratory Data Analysis (EDA)
Key insights discovered:
- Churn is concentrated among **early-tenure customers**.
- **Month-to-month contracts** exhibit significantly higher churn rates.
- Higher **monthly charges** are associated with increased churn risk.
- Customers using **electronic check payments** churn more frequently.
- Certain service types (e.g., fiber optic) show elevated churn risk.

### 3. Feature Engineering
Engineered features to strengthen churn signals:
- Tenure buckets to capture early churn behavior
- High monthly charge indicator
- Long-term contract flag
- Auto-pay indicator
- Service engagement count
- Encoded categorical variables for modeling

### 4. Modeling
Trained and compared two classification models:
- **Logistic Regression** (interpretable baseline)
- **Random Forest** (non-linear model with improved recall)

### 5. Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- Confusion matrices

**Recall was prioritized** to minimize false negatives, ensuring churn-prone customers are not overlooked.

### 6. Model Selection & Interpretation
- Random Forest achieved superior recall and was selected as the final model.
- Feature importance analysis showed that **tenure, contract type, pricing, and service engagement** are the strongest drivers of churn.

---

## Business Recommendations
Based on the analysis:
- Target **early-tenure customers** with onboarding and engagement campaigns.
- Incentivize **long-term contracts** to reduce churn risk.
- Offer pricing adjustments or bundles for **high-cost customers**.
- Encourage **auto-pay adoption** to reduce payment friction.

---

## Tools & Technologies
- Python
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn

---

## Key Takeaway
This project demonstrates how data cleaning, exploratory analysis, feature engineering, and machine learning can be combined to support **practical, business-oriented decision making**, not just predictive performance.