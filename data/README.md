# Dataset Documentation

## Dataset Overview

The historical YES BANK stock-price dataset was provided as part of the college project.

The dataset was used to analyse historical stock-price movements and develop machine-learning models to predict the next month's closing price.

## Original Dataset Columns

| Column | Description |
|---|---|
| Date | Monthly stock observation date |
| Open | Opening stock price |
| High | Highest stock price during the month |
| Low | Lowest stock price during the month |
| Close | Closing stock price |

## Data Frequency

Monthly historical stock-price observations.

## Feature Engineering

The following additional features were generated:

- Year
- Close_lag1
- Close_lag2
- Close_lag3
- Month_Sin
- Month_Cos

## Target Variable

`Next_Month_Close` – the closing stock price of the following chronological month.

## Data Usage

The dataset was used for:

- Data cleaning and data wrangling
- Exploratory Data Analysis
- Statistical hypothesis testing
- Feature engineering and preprocessing
- Machine-learning model training and evaluation

## Data Availability

The original college-provided dataset is not included in this public repository because permission for redistribution has not been confirmed.
