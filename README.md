# Customer Churn Prediction Model

This project predicts customer churn using a synthetic telecom dataset of 10,000 customers. The goal is to identify which customers are likely to leave and understand the factors driving churn.

## Overview

- **Dataset:** 10,000 customers with features such as gender, age, tenure, monthly charges, contract type, payment method, internet service, and total charges. The target variable `Churn` indicates whether the customer left (Yes) or stayed (No).
- **Objective:** Build a logistic regression model to classify customers as likely to churn or not. Analyze feature importance to identify key drivers of churn.
- **Output:** Trained model, feature importance data, charts illustrating churn distribution and top factors, and a summary of results.

## File Structure

- `README.md` – Project overview and instructions
- `data/churn_data.csv` – Synthetic churn dataset
- `data/feature_importance.csv` – Coefficient values for each feature
- `models/churn_model.pkl` – Trained Logistic Regression model (pickle)
- `screenshots/churn_distribution.png` – Bar chart showing churn vs. no churn counts
- `screenshots/feature_importance.png` – Bar chart of top factors influencing churn
- `notebooks/` – Placeholder for notebooks or scripts

## How to Use

1. Install dependencies (if not already installed): `pip install pandas numpy scikit-learn Pillow`
2. Load the data and train the model using the provided script or your own notebook. The script used to create the model and charts performs the following steps:
   - Load `data/churn_data.csv` into a DataFrame.
   - Convert the target column `Churn` to numerical form.
   - One-hot encode categorical variables.
   - Split data into training and test sets.
   - Train a Logistic Regression model.
   - Evaluate accuracy on the test set (around 84%).
   - Save the trained model and feature importance data.
   - Generate two charts saved in `screenshots/`.
3. Review the charts:
   - `churn_distribution.png`: Visualizes how many customers churned vs. stayed.
   - `feature_importance.png`: Shows the top 10 features influencing churn (based on absolute coefficient values).

## Results

- **Model accuracy:** ~84% on the test set.
- **Key insights:**
  - Shorter tenure, high monthly charges, and month-to-month contracts were strong predictors of churn.
  - Internet service type and payment method also influenced churn likelihood.

Use this project as a starting point to experiment with different models (e.g., Random Forest, Gradient Boosting), additional feature engineering, or hyperparameter tuning. The synthetic dataset can be replaced with real customer data for practical applications.
