# Article Review Predictor

## Problem
Predict which help-center articles need review (outdated or unhelpful).

## Data
400 articles (synthetic data) with word count, views, time on page,
helpfulness %, and days since last update.

## Approach
1. Cleaned data: removed 10 duplicates, filled missing values with the median.
2. EDA: statistics, correlations and charts.
3. Model: Random Forest, 80/20 train-test split.

## Results
- Accuracy: 96% (baseline of always guessing "no review": about 67%)
- Most important features: helpful_pct and last_updated_days

## How to run
pip install -r requirements.txt
Open articles.ipynb and run all cells.