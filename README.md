# Subscription-based-Customer-Churn-Prediction

## Project Overview
Customer churn occurs when users discontinue a subscription service. For subscription-based businesses, churn directly impacts revenue, growth, and profitability. This project leverages machine learning techniques to predict customer churn and help organizations identify at-risk customers early, enabling proactive retention strategies.

---

## Problem Statement
Subscription-based businesses often face revenue loss due to customer churn. The objective of this project is to build a predictive analytics solution that identifies customers who are likely to cancel their subscriptions, allowing businesses to take preventive actions and improve customer retention.

---

## Dataset
**Source:** Coursera Data Science Challenge Dataset

**Kaggle Link:**  
https://www.kaggle.com/datasets/safrin03/predictive-analytics-for-customer-churn

The dataset contains customer subscription information, engagement metrics, account details, and churn status.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- LightGBM
- Power BI
- Streamlit
- Pickle

---

## Exploratory Data Analysis (EDA)

### Key Findings
- Approximately **18%** of customers churned.
- The dataset was initially imbalanced.
- Higher monthly charges were associated with increased churn.
- Customers with shorter account age showed higher churn rates.
- Lower viewing duration and lower engagement increased churn risk.
- Frequent support tickets were strongly associated with churn.

---

## Features Used
- Account Age
- Monthly Charges
- Total Charges
- Viewing Hours per Week
- Average Viewing Duration
- Downloads per Month
- User Rating
- Support Tickets per Month
- Subscription Type
- Device Type
- Payment Method
- Favorite Genre

---

## Correlation Insights

### Positive Correlation with Churn
- Monthly Charges: 0.10
- Support Tickets per Month: 0.08

### Negative Correlation with Churn
- Account Age: -0.20
- Average Viewing Duration: -0.15
- Viewing Hours per Week: -0.13

### Highly Correlated Features
- Account Age & Total Charges: 0.82
- Monthly Charges & Total Charges: 0.50

---

## Machine Learning Models Evaluated
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. LightGBM
5. CatBoost

### Best Performing Model
**CatBoost Classifier**

**Accuracy:** 82.78%

CatBoost was selected as the final model due to its superior performance on the churn prediction task.

---

## Model Insights

### Factors Reducing Churn Risk
- Longer account age
- Higher viewing hours per week
- Longer viewing duration
- Lower subscription cost

### Factors Increasing Churn Risk
- Higher monthly charges
- Frequent support tickets
- Low engagement levels
- New customer accounts

---

## Power BI Dashboard
The project includes an interactive Power BI dashboard featuring:

- Customer churn analysis
- Subscription plan insights
- Customer distribution by payment method
- Genre preference vs retention analysis
- Device usage trends
- Business performance metrics

---

## Web Application
A Streamlit-based web application was developed to:

- Accept customer input data
- Predict churn probability
- Display churn/non-churn outcomes
- Support business decision-making in real time

---

## Validation
- Data was split into training and testing datasets.
- Multiple algorithms were evaluated.
- CatBoost achieved the highest predictive performance.
- Predictions were tested using unseen sample customer records.

---

## Project Outcome
The project successfully developed a machine learning-based churn prediction system that helps subscription businesses proactively identify customers likely to churn and implement effective retention strategies.


