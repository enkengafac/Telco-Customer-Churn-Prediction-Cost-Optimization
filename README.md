# Telco Customer Churn Prediction & Cost Optimization

This project implements an end-to-end machine learning solution to predict customer churn using the IBM Telco Churn dataset and optimizes the decision-making process based on business costs.

## 📋 Project Brief & Context
- **Objective**: Identify customers likely to churn and target them with high-impact offers.
- **Cost Assumptions**:
  - Cost of a False Positive ($C_{FP}$): **$50** (wasted offer/incentive given to a non-churner).
  - Cost of a False Negative ($C_{FN}$): **$300** (lost customer we failed to target).

## 📊 Methodology & Key Results

### 1. Model Development
We trained and evaluated multiple pipelines with a locked 20% test set (1,409 customers) and 5-fold Stratified Cross-Validation:
- **Lazy Baseline**: ROC-AUC: 0.50 | Average Precision: 0.265
- **Logistic Regression**: ROC-AUC: 0.846 | Average Precision: 0.661
- **Random Forest (Selected)**: ROC-AUC: 0.848 | Average Precision: 0.652

### 2. Business Cost Optimization
Using standard probability thresholds (0.50) results in sub-optimal targeting. Using a customized probability threshold derived from business cost-minimization yielded significant improvements:
- **Optimal Decision Threshold**: `0.18`
- **Model Recall**: **88%** (identifying 330 of 374 true churners).

### 3. Financial Impact (on Test Set)
- **Cost of Doing Nothing**: $112,200
- **Cost with Standard 0.5 Threshold**: $62,100
- **Cost with Optimized Threshold (0.18)**: **$34,100**
- **Total Business Savings**: **$78,100 (a 70% reduction in loss)**

## 📦 Deliverables Generated
- `call_list.csv`: List of 739 high-priority customers to target this week ranked by churn probability.
- `churn_model.joblib`: The reusable Random Forest pipeline for integration.
