# Customer Churn Prediction

## Project Overview

This project develops a machine learning model to predict customer churn using the IBM Telco Customer Churn dataset.

Customer churn occurs when a customer stops using a company's services. The objective is to identify customers who are likely to leave so that businesses can improve customer retention.

This is a binary classification problem:

- 0: Customer stays
- 1: Customer churns

## Dataset

**Source:** IBM Telco Customer Churn Dataset

- Total records: 7,043
- Records after cleaning: 7,032
- Original columns: 21
- Columns after removing customerID: 20
- Target variable: Churn

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Churn Distribution Analysis
5. Contract Type Analysis
6. Customer Tenure Analysis
7. Monthly Charges Analysis
8. Feature Encoding
9. Train-Test Split
10. Logistic Regression
11. Random Forest Classification
12. Model Evaluation and Comparison
13. Model Saving and Testing

## Exploratory Data Analysis

### Customer Churn Distribution

| Churn Status | Customers | Percentage |
| ------------ | --------: | ---------: |
| Stayed       |     5,163 |     73.42% |
| Churned      |     1,869 |     26.58% |

### Churn by Contract Type

| Contract Type  | Churn Rate |
| -------------- | ---------: |
| Month-to-month |     42.71% |
| One year       |     11.28% |
| Two year       |      2.85% |

Customers with month-to-month contracts showed a substantially higher churn rate.

### Other Findings

- Customers with shorter tenure were more likely to churn.
- Customers who churned generally had higher monthly charges.
- The target variable showed class imbalance.

## Data Preprocessing

- Removed duplicate records.
- Converted TotalCharges to numeric format.
- Removed 11 records with missing TotalCharges.
- Removed customerID because it is an identifier.
- Applied One-Hot Encoding to categorical features.
- Converted Churn into binary values.
- Split the data into training and testing sets using stratification.

### Dataset Split

| Dataset  | Records |
| -------- | ------: |
| Training |   5,625 |
| Testing  |   1,407 |

## Machine Learning Models

Two classification algorithms were implemented:

### 1. Logistic Regression

- Used StandardScaler for feature scaling.
- Applied class_weight="balanced".
- Trained using 5,625 records.

### 2. Random Forest

- Used 200 decision trees.
- Applied class_weight="balanced".
- Trained using the original encoded features.

## Model Evaluation

### Performance Comparison

| Metric    | Logistic Regression | Random Forest |
| --------- | ------------------: | ------------: |
| Accuracy  |              72.64% |        76.83% |
| Precision |              49.09% |        55.45% |
| Recall    |              79.68% |        65.24% |
| F1-Score  |              60.75% |        59.95% |
| ROC-AUC   |              0.8350 |        0.8209 |

### Selected Model: Logistic Regression

Logistic Regression was selected as the primary model because it achieved higher churn recall and a slightly higher churn F1-score.

Its recall of approximately 79.68% means it identified nearly 80% of customers who actually churned in the test dataset.

Random Forest achieved higher accuracy and precision, making it a useful alternative when reducing false churn alerts is more important.

## Saved Model Artifacts

The following files were saved using Joblib:

- `logistic_regression_model.pkl`
- `scaler.pkl`
- `feature_columns.pkl`

The saved model was successfully reloaded and tested.

## Conclusion

This project demonstrates how machine learning can help businesses identify customers who are likely to leave their services.

Logistic Regression and Random Forest were implemented and evaluated. Logistic Regression was selected because of its stronger ability to identify customers who churned.

The project provided practical experience in data preprocessing, exploratory data analysis, classification algorithms, model evaluation, and model persistence.
