# Loan Eligibility Prediction

## Problem Statement

Dream Housing Finance company wants to automate the loan eligibility process based on customer details provided in an online application form. The goal is to predict whether a loan should be approved or not.

## Objective

Build a machine learning model to predict loan eligibility using applicant information such as income, loan amount, credit history, education, marital status, and property area.

## Dataset

The dataset contains:

- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area
- Loan_Status

`Loan_Status` is the target variable.

## Approach

The project follows these steps:

1. Data loading
2. Exploratory Data Analysis
3. Missing value handling
4. Feature engineering
5. Log transformation
6. Categorical encoding
7. Model training
8. Model evaluation
9. Final submission file generation

## Feature Engineering

New features created:

- `Total_Income` = ApplicantIncome + CoapplicantIncome
- `LoanIncomeRatio` = LoanAmount / Total_Income
- `EMI` = LoanAmount / Loan_Amount_Term
- `Balance_Income` = Total_Income - EMI

These features help capture repayment capacity and loan burden.

## Model Improvement

Initial model accuracy was around **78%**.

After applying:

- Feature engineering
- Log transformation on skewed numerical columns
- Better preprocessing
- Decision Tree model tuning

The validation accuracy improved to around **83%**.

## Models Used

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Best Model

Decision Tree gave the best validation accuracy of approximately **83%**.

## Evaluation Metric

The evaluation metric used is:

- Accuracy

## Final Output

The final submission file is saved as:

```text
outputs/submission.csv
