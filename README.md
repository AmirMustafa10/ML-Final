# ML-Final

Educations

# Telco Customer Churn – Data Cleaning & Preprocessing

## Project Overview

This repository contains the cleaned and preprocessed Telco Customer Churn dataset, prepared for further Machine Learning development.

The main goal of this stage was to clean the raw dataset, perform the necessary preprocessing steps, and prepare separate datasets for two machine learning tasks:

- **Classification:** Predicting whether a customer will churn.
- **Regression:** Predicting the customer's Total Charges.

The processed datasets are saved as CSV files so that the next team member can easily load and use them without repeating the preprocessing steps.

## Dataset Preparation

The dataset was cleaned and prepared before being split into training and testing sets.

The preprocessing stage includes:

- Data cleaning and handling missing values.
- Feature preparation and transformation.
- Preparing numerical and categorical features.
- Separating features (X) from target variables (y).
- Splitting the data into training and testing sets.

## Dataset Structure

The processed datasets are organized into two separate directories:

```text
├── telco_classification_ready/
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── telco_regression_ready/
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
```

### 1. Classification Dataset

**Objective:** Predict customer churn.

| File        | Description             |
| ----------- | ----------------------- |
| X_train.csv | Training features       |
| X_test.csv  | Testing features        |
| y_train.csv | Training target (Churn) |
| y_test.csv  | Testing target (Churn)  |

The target variable `Churn` is binary encoded:

- `1`: Customer will churn.
- `0`: Customer will not churn.

### 2. Regression Dataset

**Objective:** Predict customer Total Charges.

| File        | Description                    |
| ----------- | ------------------------------ |
| X_train.csv | Training features              |
| X_test.csv  | Testing features               |
| y_train.csv | Training target (TotalCharges) |
| y_test.csv  | Testing target (TotalCharges)  |

## How to Load the Processed Data

You can directly load the prepared datasets using Pandas.

### Requirements

```bash
pip install pandas
```

### Classification

```python
import pandas as pd

# Load preprocessed Classification features and targets
X_train_clf = pd.read_csv("telco_classification_ready/X_train.csv")
X_test_clf  = pd.read_csv("telco_classification_ready/X_test.csv")
y_train_clf = pd.read_csv("telco_classification_ready/y_train.csv").squeeze()
y_test_clf  = pd.read_csv("telco_classification_ready/y_test.csv").squeeze()

# Verify shapes, missing values, and class balance
print("=== Classification Variables Loaded ===")
print(f"X_train_clf: {X_train_clf.shape} | y_train_clf: {y_train_clf.shape}")
print(f"X_test_clf:  {X_test_clf.shape}  | y_test_clf:  {y_test_clf.shape}")
print(f"Missing values: {X_train_clf.isnull().sum().sum() + X_test_clf.isnull().sum().sum()}")
```

### Regression

```python
# Load preprocessed Regression features and targets
X_train_reg = pd.read_csv("telco_regression_ready/X_train.csv")
X_test_reg  = pd.read_csv("telco_regression_ready/X_test.csv")
y_train_reg = pd.read_csv("telco_regression_ready/y_train.csv").squeeze()
y_test_reg  = pd.read_csv("telco_regression_ready/y_test.csv").squeeze()

# Verify shapes, missing values, and target summary
print("=== Regression Variables Loaded ===")
print(f"X_train_reg: {X_train_reg.shape} | y_train_reg: {y_train_reg.shape}")
print(f"X_test_reg:  {X_test_reg.shape}  | y_test_reg:  {y_test_reg.shape}")
print(f"Missing values: {X_train_reg.isnull().sum().sum() + X_test_reg.isnull().sum().sum()}")
```

## Next Steps

The prepared datasets are ready for the next stage of the project.

Suggested next steps:

1. Perform Exploratory Data Analysis (EDA) on the prepared features.
2. Train and evaluate Classification models for customer churn prediction.
3. Train and evaluate Regression models for Total Charges prediction.
4. Compare different algorithms and optimize model performance.

## Notes

- All datasets are stored in CSV format.
- Features and targets are saved separately.
- Training and testing sets are already prepared.
- The preprocessing stage does not need to be repeated when using these prepared files.

---

**Status:** Data Cleaning & Preprocessing Completed.

**Next Stage:** Machine Learning Model Development & Evaluation.
Educations
