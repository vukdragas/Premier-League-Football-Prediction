# Premier-League-Football-Prediction

## Objective
Predict whether a match ends in a Home Win, Draw or Away Win.

## Dataset
English Premier League, seasons 2005/06 to 2025/26 (7,980 matches), from [datasets/football-datasets](https://github.com/datasets/football-datasets), originally football-data.co.uk.

## Features
All features use only matches played before the predicted one.
- **Set A (results only):** Elo ratings, league position, points per game, recent and home/away form, head-to-head, rest days.
- **Set B:** set A plus rolling averages of goals, shots, shots on target, corners, fouls and cards, scored and conceded.

## Models and evaluation
Logistic Regression, Random Forest, Gradient Boosting and XGBoost. The split is chronological: 2005/06 builds up team history, 2006/07 to 2021/22 is training, 2022/23 to 2023/24 is validation and 2024/25 to 2025/26 is test. Settings are chosen by log loss.

## Results
- Test accuracy was about 50 to 51%, against 41.7% for always predicting a home win.
- The best model was logistic regression on set A (51.4% accuracy, log loss 1.007).
- Adding performance statistics gave no measurable improvement: all 95% bootstrap intervals for the change in log loss include zero.
- Draws were almost never predicted.

## How to run
Requirements: Python 3, `numpy pandas matplotlib scikit-learn xgboost`.

    pip install numpy pandas matplotlib scikit-learn xgboost jupyter
    jupyter notebook football_prediction.ipynb

Run all cells (an internet connection is needed).

## Limitations
One league, a fixed Elo setup, and no data on injuries, line-ups or transfers.
