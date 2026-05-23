# LightGBM vs XGBoost - Titanic Survival Prediction

This repository contains a comparative machine learning project focused on evaluating the performance of LightGBM and XGBoost algorithms using the Titanic dataset. The project includes exploratory data analysis (EDA), preprocessing, model building, hyperparameter tuning, cross-validation, and comparative performance analysis.

## File Included
- `lgbm_vs_xgb.ipynb` – Complete comparative analysis implemented in Jupyter Notebook

---

# Project Objective

The main objective of this project is to compare the predictive performance of:
- LightGBM
- XGBoost

for the Titanic survival prediction problem using machine learning techniques.

---

# Dataset Overview

The Titanic dataset contains passenger information such as:
- Age
- Gender
- Ticket class
- Fare
- Family details
- Survival status

The target variable:
- **Survived**
  - 0 = Did Not Survive
  - 1 = Survived

---

# Tasks Performed

## 1. Exploratory Data Analysis (EDA)

Performed detailed analysis to understand dataset structure and feature behavior.

### Analysis Included
- Dataset loading using Pandas
- Missing value analysis
- Data type inspection
- Statistical summaries
- Duplicate value checking

---

# 2. Data Visualization

Created visualizations to analyze feature distributions and relationships.

## Visualizations Used
- Histograms
- Box plots
- Scatter plots
- Bar plots
- Correlation heatmaps

## Objectives
- Understand data distributions
- Detect outliers
- Analyze relationships between features and survival
- Explore class imbalance

---

# 3. Data Preprocessing

Prepared the dataset for machine learning model training.

## Steps Performed
- Missing value imputation
- Categorical variable encoding
  - One-Hot Encoding
  - Label Encoding
- Feature transformation
- Additional preprocessing where necessary

---

# 4. Model Building

Built predictive models using:
- LightGBM
- XGBoost

## Workflow
- Split dataset into training and testing sets
- Trained models on training data
- Generated predictions on testing data

---

# 5. Model Evaluation

Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

# 6. Cross-Validation & Hyperparameter Tuning

Applied optimization techniques to improve model performance.

## Techniques Used
- Cross-validation
- Grid Search / Hyperparameter tuning

### Parameters Tuned
- Learning rate
- Number of estimators
- Maximum depth
- Subsample ratios

---

# 7. Comparative Analysis

Compared LightGBM and XGBoost models based on:
- Prediction accuracy
- Training efficiency
- Precision and recall
- Generalization capability

## Analysis Included
- Strengths and weaknesses of each algorithm
- Visualization of performance metrics
- Practical implications in real-world predictive tasks

---

# Technologies & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- XGBoost
- Jupyter Notebook

---

# Machine Learning Concepts Covered
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Encoding
- Gradient Boosting
- LightGBM
- XGBoost
- Hyperparameter Tuning
- Cross-Validation
- Classification Metrics

---

# Learning Outcomes
This project helped develop understanding of:
- Gradient boosting algorithms
- Advanced classification models
- Model optimization techniques
- Comparative machine learning analysis
- Feature preprocessing and encoding
- Real-world predictive modeling

---

# Conclusion
The project demonstrates how LightGBM and XGBoost can be effectively used for classification problems and highlights their differences in performance, efficiency, and predictive capability.

---

# Future Scope
- Ensemble stacking methods
- Automated hyperparameter optimization
- Deployment using Streamlit or Flask
- Advanced feature engineering
- Real-time prediction systems

---

# Author
Sahithi