# YES BANK Stock Price Prediction Using Machine Learning

## Project Overview

This project focuses on analysing historical YES BANK stock-price data and developing machine-learning models to predict the next month's closing stock price.

The project demonstrates an end-to-end data science workflow, including data preprocessing, exploratory data analysis, statistical hypothesis testing, feature engineering, machine-learning model development, hyperparameter optimization, model explainability, and prediction on new data.

## Problem Statement

To analyse historical YES BANK stock-price patterns and develop a regression model capable of predicting the next month's closing price using historical Open, High, Low, and Close (OHLC) data and engineered features.

## Project Objectives

- Analyse historical YES BANK stock-price movements.
- Identify trends, distributions and relationships through EDA.
- Perform statistical hypothesis testing.
- Generate meaningful features from historical stock-price data.
- Develop and compare multiple regression models.
- Optimize model hyperparameters using chronological cross-validation.
- Identify important prediction features using model explainability.
- Save and reuse the selected trained model for new predictions.

## Dataset Information

The original historical stock-price dataset was provided as part of the college project.

**Original columns:**
- Date
- Open
- High
- Low
- Close

**Target variable:** Next_Month_Close

The original dataset is retained separately and is not included in this public repository because redistribution permission has not been confirmed.

## Feature Engineering

Additional features were generated from the original OHLC dataset:

| Feature | Description |
|---|---|
| Year | Year extracted from Date |
| Close_lag1 | Previous month's closing price |
| Close_lag2 | Closing price two months earlier |
| Close_lag3 | Closing price three months earlier |
| Month_Sin | Cyclical representation of month |
| Month_Cos | Cyclical representation of month |

The target variable was created using the next chronological month's closing price.

## Project Workflow

1. Data Cleaning and Data Wrangling
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Hypothesis Testing
5. Feature Engineering
6. Data Preprocessing and Feature Selection
7. Data Scaling
8. Chronological Train-Test Splitting
9. Machine-Learning Model Implementation
10. Cross-Validation and Hyperparameter Tuning
11. Model Evaluation and Comparison
12. Feature Importance and Model Explainability
13. Model Saving and Prediction on New Data

## Machine-Learning Models

Three regression algorithms were implemented:

1. Linear Regression
2. Random Forest Regressor
3. Support Vector Regression (SVR)

GridSearchCV and five-fold TimeSeriesSplit were used for hyperparameter optimization and chronological validation.

## Model Performance Comparison

The following are the previously reported testing results. They should be verified against the final corrected dataset and identical testing observations before being treated as final results.

| Evaluation Metric | Linear Regression | Random Forest | Tuned SVR |
|---|---:|---:|---:|
| MAE | 27.9176 | 35.0725 | 66.3310 |
| MSE | 1645.7800 | 2164.7902 | 5530.6962 |
| RMSE | 40.5682 | 46.5273 | 74.3687 |
| R² Score | 0.8998 | 0.8682 | 0.6632 |

## Final Model Selection

Linear Regression was selected as the best-performing model based on the reported evaluation results. It achieved the lowest MAE, MSE and RMSE and the highest R² Score among the three evaluated models.

## Model Explainability

Permutation Feature Importance was used to understand the contribution of individual input features to the model's predictive performance.

The analysis highlighted historical closing prices and opening prices as important features.

## Model Saving and Prediction

The selected Linear Regression Pipeline, including StandardScaler, was saved using Joblib.

A separate prediction notebook demonstrates:
- Loading the saved model.
- Uploading new monthly OHLC data.
- Automatically generating engineered features.
- Predicting the next month's closing price.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Git and GitHub

## Repository Structure

- `notebooks/` – Model training and new-data prediction notebooks.
- `models/` – Saved machine-learning model.
- `data/` – Dataset documentation.
- `reports/` – Model comparison and project visualizations.

## Limitations

- The original training dataset ends in November 2020.
- The model learns from historical stock-price patterns and cannot capture every market or economic factor.
- Predictions on newer observations require additional out-of-time validation.
- A successful prediction does not guarantee accurate future stock prices.

## Project Outcome

This project demonstrates an end-to-end application of data science and machine learning for historical stock-price analysis and forecasting, including model development, evaluation, explainability, and reuse of a saved prediction model.
