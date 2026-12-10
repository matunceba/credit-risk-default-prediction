# Credit Risk and Default Prediction

## Project Overview

This project develops an end-to-end machine learning workflow to analyse credit-card default risk using historical customer data from the UCI Machine Learning Repository.

The objective is to investigate customer repayment behaviour, engineer predictive features, develop classification models and evaluate their ability to identify customers who may default on their credit-card payments.

The project demonstrates practical applications of Python, statistical analysis, data preprocessing, machine learning and model evaluation in a credit-risk context.

## Business Problem

Credit default presents financial institutions with potential credit losses and portfolio risk.

This project explores how historical repayment behaviour, credit utilisation-related information, billing patterns and payment activity can be used to identify patterns associated with future default.

The modelling task is a binary classification problem:

- **0:** No default next month.
- **1:** Default next month.

## Dataset

**Source:** UCI Machine Learning Repository

**Dataset:** Default of Credit Card Clients

**Dataset ID:** 350

**Original observations:** 30,000

**Original variables:** 23 predictors and 1 target variable.

**Target:** Default payment next month.

The dataset contains historical Taiwanese credit-card customer information covering April to September 2005.

**Citation:**

Yeh, I. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H.

## Project Structure

```text
credit-risk-default-prediction/
│
├── notebooks/
│   ├── 01_Data_Understanding_Credit_Risk.ipynb
│   ├── 02_Exploratory_Data_Analysis_Credit_Risk.ipynb
│   ├── 03_Feature_Engineering_and_Preprocessing.ipynb
│   ├── 04_Credit_Default_Model_Development.ipynb
│   └── 05_Model_Evaluation_and_Risk_Segmentation.ipynb
│
├── data/
├── models/
├── reports/
└── README.md
```

## Methodology

### 1. Data Understanding
- Dataset loading and structural inspection.
- Target distribution analysis.
- Missing-value and duplicate assessment.
- Investigation of undocumented categorical codes.
- Data-quality assessment.

### 2. Exploratory Data Analysis
- Demographic and financial variable analysis.
- Repayment behaviour investigation.
- Billing and payment pattern analysis.
- Correlation and categorical association analysis.
- Outlier and distribution analysis.

### 3. Feature Engineering and Preprocessing
- Creation of 15 additional predictive features.
- Preservation of original variables and observations.
- Group-aware, stratified training, validation and test partitioning.
- One-hot encoding of categorical variables.
- Robust scaling of numerical variables.
- Prevention of preprocessing leakage.

### 4. Model Development
The following classification approaches were investigated:

- Logistic Regression.
- Decision Tree.
- Random Forest.
- Gradient Boosting.
- Majority-class baseline.

Class-weighted alternatives were also evaluated to investigate the impact of class imbalance.

### 5. Model Evaluation and Risk Segmentation
- Validation-based model comparison.
- Classification threshold analysis.
- Probability calibration assessment.
- Independent test-set evaluation.
- Confusion matrix analysis.
- Risk segmentation using predicted probabilities.
- Generalisation assessment.

## Final Model Results

The Gradient Boosting classifier achieved the following results on the independent test dataset, using a classification threshold of 0.30:

| Metric | Test Result |
|---|---:|
| Accuracy | 79.50% |
| Precision | 54.36% |
| Recall | 55.42% |
| F1-score | 54.88% |
| ROC-AUC | 0.7820 |
| Average Precision | 0.5696 |
| Specificity | 86.49% |
| Balanced Accuracy | 70.95% |

The model correctly identified 624 of the 1,126 actual defaults in the test dataset.

The threshold was selected using validation-set analysis rather than the independent test data.

## Risk Segmentation

The test-set predictions were grouped into four exploratory risk categories:

| Risk Category | Customers | Observed Default Rate |
|---|---:|---:|
| Low | 1,346 | 6.76% |
| Moderate | 2,511 | 16.37% |
| Elevated | 566 | 38.16% |
| High | 582 | 70.10% |

The observed default rate increased consistently across the four categories, demonstrating the model's ability to differentiate between customer groups with different levels of estimated default risk.

## Technology Stack

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statistical analysis
- Machine learning
- Git and GitHub

## Key Skills Demonstrated

- Data cleaning and quality assessment.
- Exploratory data analysis.
- Statistical reasoning.
- Feature engineering.
- Data preprocessing.
- Classification modelling.
- Handling class imbalance.
- Model validation and evaluation.
- Probability calibration.
- Risk segmentation.
- Data leakage prevention.
- Technical documentation.

## Limitations and Responsible Use

This dataset represents historical Taiwanese credit-card customers from 2005. It does not represent contemporary South African borrowers or current lending conditions.

The risk categories are exploratory analytical groupings and are not validated lending policy thresholds.

The model has not undergone the external, regulatory, fairness or economic validation required for production lending decisions. Its predictions should not be used as the sole basis for credit approval, rejection or other consequential decisions.

## Author

**Nceba Matu**

BSc Mathematical Sciences  
Major: Mathematics and Mathematical Statistics (Financial Orientation)

GitHub: [@matunceba](https://github.com/matunceba)         
