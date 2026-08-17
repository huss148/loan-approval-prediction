# Loan Approval Prediction

## Project Overview

This project focuses on predicting loan approval decisions using machine learning techniques.

The dataset contains 45,000 loan applications with demographic, financial, credit history, and loan-related features.

The project follows a complete end-to-end machine learning workflow, including:

- Exploratory Data Analysis (EDA)
- Data Quality Assessment
- Statistical Analysis
- Correlation Analysis
- Data Preprocessing
- Model Building and Comparison
- Cross-Validation
- Hyperparameter Tuning
- Final Model Evaluation
- Feature Importance
- Classification Threshold Analysis
- Error Analysis

## Problem Statement

Loan approval is an important decision for financial institutions, as incorrect decisions can lead to financial losses and increased credit risk.

The goal of this project is to build a machine learning classification model that predicts whether a loan application will be approved or rejected based on the applicant's demographic, financial, employment, and credit-related information.

## Dataset

The dataset contains **45,000 loan applications** and **14 features**.

It includes:

- **Numerical features:** `person_age`, `person_income`, `person_emp_exp`, `loan_amnt`, `loan_int_rate`, `loan_percent_income`, `cb_person_cred_hist_length`, and `credit_score`.
- **Categorical features:** `person_gender`, `person_education`, `person_home_ownership`, `loan_intent`, and `previous_loan_defaults_on_file`.
- **Target variable:** `loan_status`, where `0` represents a rejected loan and `1` represents an approved loan.

### Dataset Quality

- Rows: **45,000**
- Features: **14**
- Missing values: **0**
- Duplicate rows: **0**
- Rejected applications: **35,000 (77.78%)**
- Approved applications: **10,000 (22.22%)**

## Methodology

The project follows an end-to-end machine learning workflow:

1. **Data Loading and Initial Exploration**
2. **Data Quality Assessment**
3. **Exploratory Data Analysis (EDA)**
4. **Outlier Analysis**
5. **Correlation and Statistical Analysis**
6. **Data Preprocessing**
   - Numerical feature scaling using `StandardScaler`
   - Categorical feature encoding using `OneHotEncoder`
7. **Train-Test Split**
8. **Model Building and Comparison**
9. **Cross-Validation**
10. **Hyperparameter Tuning**
11. **Final Model Evaluation**
12. **Permutation Feature Importance**
13. **Classification Threshold Analysis**
14. **Error Analysis**

## Models

The following classification models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- HistGradient Boosting
- Tuned HistGradient Boosting

## Model Performance

The models were evaluated using Accuracy, Precision, Recall, F1 Score, and ROC-AUC.

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| **Tuned HistGradient Boosting** | **93.62%** | **90.37%** | **79.80%** | **84.76%** | **97.85%** |
| HistGradient Boosting | 93.32% | 89.36% | 79.40% | 84.09% | 97.83% |
| Random Forest | 92.98% | 89.68% | 77.30% | 83.03% | 97.47% |
| Logistic Regression | 89.93% | 78.88% | 74.70% | 76.73% | 95.62% |
| Decision Tree | 89.99% | 77.38% | 77.65% | 77.51% | 85.58% |

## Hyperparameter Tuning

Hyperparameter tuning was performed using `GridSearchCV` with 5-fold cross-validation to optimize the HistGradientBoosting classifier.

The best configuration achieved a cross-validated ROC-AUC of **0.9774**.

### Best Parameters

- `learning_rate`: 0.07
- `max_iter`: 250
- `max_depth`: 8
- `max_leaf_nodes`: 40
- `min_samples_leaf`: 10
- `l2_regularization`: 1.0

## Final Model Evaluation

The tuned HistGradientBoosting model was evaluated on the unseen test set.

| Metric | Score |
|---|---:|
| **Accuracy** | **93.62%** |
| **Precision** | **90.37%** |
| **Recall** | **79.80%** |
| **F1 Score** | **84.76%** |
| **ROC-AUC** | **97.85%** |

The model achieved strong overall performance, with a ROC-AUC of **0.9785**, indicating excellent ability to distinguish between approved and rejected loan applications.

## Feature Importance

Permutation importance was used to identify which features had the greatest impact on the final model's predictions.

The most influential features were:

1. **Previous loan defaults**
2. **Loan percent income**
3. **Loan interest rate**
4. **Home ownership**
5. **Person income**
6. **Loan intent**
7. **Credit score**

The analysis shows that `previous_loan_defaults_on_file` was by far the most influential feature, highlighting its strong relationship with loan approval decisions.

## Classification Threshold Analysis

The default classification threshold of 0.50 was compared with alternative thresholds to understand the trade-off between Precision and Recall.

The results showed that:

- Lower thresholds increase **Recall**, allowing the model to identify more approved loans.
- Higher thresholds increase **Precision**, reducing the number of incorrectly approved applications.
- At the default threshold of **0.50**, the model achieved the best overall F1 Score among the evaluated thresholds, with a value of **84.76%**.

This analysis demonstrates how the classification threshold can be adjusted depending on the business objective and the relative cost of false positives and false negatives.

## Error Analysis

Error analysis was performed to examine the cases where the final model made incorrect predictions.

Two types of classification errors were investigated:

- **False Positives:** Rejected loans incorrectly predicted as approved.
- **False Negatives:** Approved loans incorrectly predicted as rejected.

This analysis helps identify patterns in the model's mistakes and provides additional insight into cases that may be difficult to classify correctly.

The analysis showed that false positives tended to have relatively higher interest rates, while false negatives included some applicants with strong financial characteristics who were nevertheless predicted as rejected.

## Final Insights and Conclusion

The tuned HistGradientBoosting model achieved strong performance on the unseen test set, with **93.62% accuracy**, **84.76% F1 Score**, and **97.85% ROC-AUC**.

The analysis showed that `previous_loan_defaults_on_file` was the most influential feature, followed by `loan_percent_income`, `loan_int_rate`, `person_home_ownership`, and `person_income`.

The project demonstrates a complete end-to-end machine learning workflow for loan approval prediction, including exploratory data analysis, statistical analysis, preprocessing, model comparison, cross-validation, hyperparameter tuning, feature importance, threshold analysis, and error analysis.

Overall, the final model provides a strong baseline for automated loan approval prediction while highlighting the importance of balancing precision and recall depending on the business objective.