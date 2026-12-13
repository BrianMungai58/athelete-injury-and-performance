#  Collegiate Athlete Injury Analysis

An end-to-end data science project exploring what causes injuries in collegiate athletes, using training load, recovery, fatigue, and performance data.

## About

This project analyzes a dataset of 200 collegiate athletes to understand the relationship between training habits and injury risk. It covers the full data science workflow: cleaning, exploration, feature engineering, statistical testing, and machine learning modeling.

## What's Inside

- Exploratory data analysis of athlete demographics and training patterns
- Statistical tests to find significant differences between injured and non-injured athletes
- Custom feature engineering (training load, recovery balance, fatigue ratios)
- Classification models to predict injury risk
- Feature importance analysis showing what matters most

## Key Findings

- Only about 11% of athletes in the dataset were injured, making this an imbalanced classification problem
- Fatigue score and weekly training hours are the strongest predictors of injury
- Engineered features like fatigue-to-recovery ratio outperform raw inputs
- Random Forest gave the best results with a ROC-AUC of around 0.80
- Athletes training more than 15 hours per week with fewer than 2 recovery days are at notably higher risk

## Tech Stack

Python, pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, imbalanced-learn

## How to Run

Option 1: Open the notebook in Google Colab and run all cells.

Option 2: Run locally.

