# USD/IDR Exchange Rate Forecasting

*An Academic Machine Learning Project | Data Science – Universitas Negeri Surabaya*

## Overview

This project compares Random Forest and Neural Network models for predicting the Indonesian Rupiah (IDR) exchange rate against the US Dollar (USD) using domestic and global economic indicators.

The study explores historical exchange rate patterns, macroeconomic variables, and time-series features to evaluate model performance across different forecasting horizons.

## Project Objectives

- Analyze historical USD/IDR exchange rate patterns.
- Explore domestic and global economic indicators.
- Develop predictive features using time-series data.
- Compare Random Forest and Neural Network models.
- Evaluate forecasting performance using historical and out-of-sample data.

## Dataset

The project uses economic data from 2020 to 2025, with additional validation in January 2026.

**Target variable:**
- Jakarta Interbank Spot Dollar Rate (JISDOR).

**Examples of economic indicators:**
- BI-7Day Reverse Repo Rate
- Inflation
- Foreign exchange reserves
- Trade balance
- Broad Dollar Index
- VIX (Market Volatility Index)
- Brent crude oil prices
- Federal Funds Rate

**Forecasting horizons:** 5, 10, and 20 trading days.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. **Data Auditing** — Inspecting raw economic datasets.
2. **Data Cleaning & Preprocessing** — Handling missing values and standardizing data.
3. **Dataset Integration** — Constructing a master dataset.
4. **Exploratory Data Analysis (EDA)** — Exploring trends, volatility, and correlations.
5. **Feature Engineering** — Developing historical, momentum, trend, and macroeconomic features.
6. **Target Construction** — Preparing forecasting targets for multiple horizons.
7. **Data Splitting** — Applying chronological train, validation, and test splits with purging gaps.
8. **Model Development** — Implementing Random Forest and Neural Network regressors.
9. **Model Evaluation** — Comparing predictive performance.
10. **Out-of-Sample Validation** — Testing models using January 2026 data.

## Models

- **Random Forest Regressor**
- **Neural Network (MLP Regressor)**
- **Persistence Baseline** — A simple reference model using the latest available exchange rate.

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- Coefficient of Determination (R²)
- Directional Accuracy

## Key Results

The following table summarizes the Mean Absolute Error (MAE) on the 2025 test dataset.

| Forecast Horizon | Random Forest | Neural Network | Baseline |
|---|---:|---:|---:|
| 5 days | 172.32 | 143.84 | 85.30 |
| 10 days | 254.27 | 223.52 | 120.53 |
| 20 days | 404.18 | 202.16 | 157.84 |

*MAE is expressed in IDR. Lower values indicate smaller prediction errors.*

### Key Findings

- Neural Network achieved lower MAE than Random Forest across all three forecasting horizons.
- Both machine learning models produced higher MAE than the persistence baseline.
- The results highlight the challenges of exchange rate forecasting and the importance of benchmark-based evaluation.

## Additional Validation

An additional out-of-sample evaluation was conducted using actual JISDOR data from January 2026 to assess the models on a later period.

## Project Structure

- `KodeKAfix.ipynb` — Main Jupyter Notebook containing data processing, feature engineering, model development, evaluation, and visualization.

## Conclusion

This project provided practical experience in economic data analysis, time-series preprocessing, feature engineering, machine learning, and model evaluation. The findings demonstrate the importance of critically comparing predictive models against simple baselines.

## Academic Context

Developed as part of an Artificial Intelligence course in the Data Science undergraduate program at Universitas Negeri Surabaya (UNESA).

**Author:** Nabila Rava Ailshavana
