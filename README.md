Project Overview

This project focuses on predicting driver attrition for Ola using machine learning techniques. Driver retention is a critical challenge in the ride-hailing industry, as high churn rates increase recruitment costs, disrupt operations, and negatively impact service quality. The objective of this project is to identify drivers who are likely to leave the platform, enabling proactive retention strategies and reducing replacement costs.

The dataset contains monthly records of drivers during 2019–2020 and includes demographic information, tenure details, compensation history, performance metrics, and employment status. Using these features, the project develops a classification model to predict whether a driver will continue working with Ola or leave the company.

Key Objectives
Analyze factors influencing driver attrition.
Perform exploratory data analysis (EDA) to uncover trends and patterns.
Engineer meaningful features from demographic, tenure, and performance data.
Address class imbalance using resampling techniques.
Train and evaluate multiple machine learning classification models.
Identify the most important drivers of employee attrition.
Generate actionable business recommendations to improve driver retention.
Dataset Features

The model leverages multiple categories of information:

Demographics: City, age, gender, and education level.
Employment Details: Joining date, tenure, designation, and promotion history.
Performance Metrics: Quarterly ratings, monthly business value generated, and grade changes.
Compensation Data: Income and salary growth patterns.
Target Variable: Whether the driver left the company during the observation period.
Methodology
Data Cleaning and Preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering
Handling Class Imbalance using SMOTE
Model Development using classification algorithms such as Random Forest and Gradient Boosting
Hyperparameter Tuning with GridSearchCV
Model Evaluation using Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix
Feature Importance Analysis for business insights
Business Impact

The solution helps Ola identify drivers at risk of leaving before attrition occurs. By understanding the factors contributing to churn, the company can design targeted retention programs, optimize incentives, improve driver engagement, and significantly reduce recruitment and onboarding costs. The insights generated from the model can support data-driven workforce planning and enhance overall operational efficiency.

Technologies Used
Python
Pandas
NumPy
Matplotlib & Seaborn
Scikit-learn
Imbalanced-learn (SMOTE)
Random Forest Classifier
GridSearchCV
Jupyter Notebook

This project demonstrates the application of machine learning, predictive analytics, feature engineering, and model optimization techniques to solve a real-world business problem in the mobility and transportation industry.
