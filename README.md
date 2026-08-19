# Customer-Churn-Probability
Customer Churn Prediction is a machine learning project that predicts whether a customer is likely to cancel their subscription. The project includes data preprocessing, EDA, feature encoding, model training, evaluation, and churn probability prediction using classification algorithms.
Project Overview

Customer Churn Prediction is a machine learning classification project that predicts whether a customer is likely to cancel their subscription.

The project uses customer demographics, services, contract details, payment methods, and billing information to identify customers who are at risk of leaving.

Target variable:

Yes → Customer churned
No → Customer did not churn
🎯 Business Problem

Customer churn can significantly affect the revenue of subscription-based businesses. Identifying customers who are likely to leave allows companies to take preventive actions such as personalized offers, improved customer support, and retention campaigns.

The goal of this project is to build a machine learning model that can:

Predict customer churn.
Identify high-risk customers.
Calculate churn probability.
Understand factors associated with customer churn.
Support customer retention strategies.
📊 Dataset

The dataset contains customer information related to demographics, services, contracts, payments, and billing.

Features
Feature	Description
customerID	Unique customer identifier
gender	Customer gender
SeniorCitizen	Whether the customer is a senior citizen
Partner	Whether the customer has a partner
Dependents	Whether the customer has dependents
tenure	Number of months the customer has stayed
PhoneService	Whether phone service is subscribed
MultipleLines	Multiple phone lines status
InternetService	Type of internet service
OnlineSecurity	Online security subscription
OnlineBackup	Online backup subscription
DeviceProtection	Device protection subscription
TechSupport	Technical support subscription
StreamingTV	Streaming TV subscription
StreamingMovies	Streaming movies subscription
Contract	Contract type
PaperlessBilling	Paperless billing status
PaymentMethod	Payment method
MonthlyCharges	Monthly customer charges
TotalCharges	Total customer charges
Churn	Whether the customer churned
🔧 Data Preprocessing

The following preprocessing steps were performed:

Removed customerID because it is only an identifier.
Converted TotalCharges from object/string to numerical format.
Handled missing values in TotalCharges.
Converted the target variable:
No → 0
Yes → 1
Separated numerical and categorical features.
Applied StandardScaler to numerical features.
Applied OneHotEncoder to categorical features.
Split the dataset into training and testing sets.
🔍 Exploratory Data Analysis

EDA was performed to understand the relationship between customer characteristics and churn.

The analysis includes:

Churn distribution
Churn vs Contract
Churn vs Tenure
Churn vs Monthly Charges
Churn vs Internet Service
Churn vs Tech Support
Churn vs Payment Method
Correlation analysis of numerical features
🤖 Machine Learning Models

The project uses classification algorithms to predict customer churn.

Logistic Regression

Used as a baseline model because it is simple, interpretable, and well suited for binary classification.

Random Forest

Used to capture nonlinear relationships between customer characteristics and churn.

Additional models can be added in future versions.

📈 Model Evaluation

The models are evaluated using:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix
ROC-AUC
Why Recall Matters

For churn prediction, identifying customers who are actually going to churn is important.

A False Negative means:

The customer actually churns, but the model predicts that they will stay.

Therefore, recall for the churn class is an important metric when evaluating the model.

🎯 Churn Probability

Instead of only predicting:

Churn / No Churn

the model can also estimate the probability of churn.

Example:

Prediction: Churn
Churn Probability: 78.42%

Customers with a high churn probability can be prioritized for retention campaigns.

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
Google Colab
