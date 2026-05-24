# Employee Attrition Prediction
### End-to-End Machine Learning Project Using the PACE Framework

---

## Project Overview

Employee attrition is one of the major challenges faced by organizations because it increases recruitment costs, lowers productivity, and affects team performance.

This project develops a complete end-to-end machine learning pipeline to predict whether an employee is likely to leave the organization.

The project follows the **Google Advanced Data Analytics Professional Certificate methodology** using the **PACE Framework** and applies professional data science practices including:

- Business understanding
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Machine learning model comparison
- Model evaluation
- Cross-validation
- Business recommendations

This repository demonstrates a complete real-world machine learning workflow from raw data to final business insights.

---

# Business Problem

Employee turnover creates challenges for organizations including:

- Increased recruitment expenses
- Loss of experienced employees
- Reduced productivity
- Delays in business operations

The objective of this project is to develop a predictive model that identifies employees at risk of leaving.

The generated insights can help HR departments take preventive actions.

---

# Objectives

The main objectives of this project are:

- Analyze employee characteristics
- Understand factors influencing attrition
- Build predictive machine learning models
- Compare multiple algorithms
- Select the best-performing model
- Generate actionable business recommendations

---

# Dataset Information

Dataset:
IBM HR Employee Attrition Dataset

Dataset Size:

Rows: 1470

Columns: 35

Target Variable:

Attrition

Values:

- Yes
- No

Problem Type:

Binary Classification

---

# Dataset Features

Example attributes:

- Age
- Department
- Education
- Job Role
- Monthly Income
- Job Satisfaction
- Overtime
- Years at Company
- Distance From Home
- Work Life Balance

---

# Methodology

This notebook follows the PACE Framework.

---

## P — Plan

Activities:

- Define business objective
- Understand dataset
- Import libraries
- Initial inspection

Outputs:

- Project scope
- Dataset understanding

---

## A — Analyze

Activities:

- Data cleaning
- Missing value analysis
- Duplicate detection
- Exploratory Data Analysis
- Correlation analysis
- Business insight extraction

Visualizations:

- Target distribution
- Monthly income analysis
- Overtime impact
- Correlation heatmap

Outputs:

- Clean dataset
- Initial business insights

---

## C — Construct

Activities:

- Feature preparation
- Data preprocessing
- Encoding
- Scaling
- Train-test split
- Class imbalance handling
- Model training

Models:

- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost
- LightGBM

Imbalance Handling:

SMOTE

Outputs:

- Multiple trained models
- Model comparison

---

## E — Execute

Activities:

- Final evaluation
- Cross-validation
- Model selection
- Business interpretation
- Save trained model

Outputs:

- Final model
- Recommendations

---

# Machine Learning Pipeline

Raw Dataset

↓

Data Cleaning

↓

EDA

↓

Feature Engineering

↓

Preprocessing

↓

SMOTE

↓

Model Training

↓

Evaluation

↓

Cross Validation

↓

Final Model

---

# Evaluation Metrics

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Evaluation was not based only on accuracy.

---

# Technologies Used

Programming:

- Python

---

# Results

Model performance was compared using multiple evaluation metrics.

The final selected model was chosen based on validation performance.

Final insights were generated to support HR decision-making.

---

# Business Recommendations

Recommendations may include:

- Monitor employees with excessive overtime
- Improve work-life balance
- Review employee compensation
- Increase employee engagement
- Build retention strategies

---

# Future Improvements

Possible enhancements:

- SHAP Explainability
- Hyperparameter tuning
- Dashboard creation
- Streamlit deployment
- Automated retraining

---

# Author

Hamza Jawad

Data Analytics | Machine Learning | Python | SQL

---

# License

MIT License