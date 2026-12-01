# NFL-Fantasy-ML
Machine learning analysis of NFL fantasy football projections and performance.

This project investigates whether historical NFL player statistics and machine learning can improve upon ESPN's weekly fantasy football projections and identify players who are likely to underperform, meet, or overperform their projected fantasy points.

Developed as a final project for CS 3654: Data-Centric Computing at Virginia Tech.


## Project Progress

### 1. Project Setup
- Created a GitHub repository with separate directories for raw data, processed data, notebooks, source code, and results.
- Set up a Python virtual environment and installed libraries for data analysis, visualization, and machine learning.
- Created a `data-analysis` branch for data exploration and preprocessing.

### 2. Initial Dataset Collection
- Collected 2019 ESPN fantasy football projections containing 2,577 player-week observations.
  - Includes player names, weeks, projected points, actual points, roster positions, and injury statuses.
- Downloaded 2019 weekly NFL player statistics from nflverse.
  - Includes passing, rushing, receiving, and fantasy scoring statistics.

### 3. ESPN Data Exploration and Cleaning
- Inspected dataset structure, column types, missing values, player counts, and duplicate observations.
- Removed unnecessary columns and 154 observations missing actual fantasy points.
  - Resulted in 2,423 cleaned observations.
- Created an `Error` column to measure actual performance relative to ESPN projections.
  - `Error = Actual - Proj`
- Analyzed prediction errors using descriptive statistics and visualizations.
  - Calculated ESPN baseline MAE (5.47) and RMSE (7.44).

### 4. Historical NFL Data Exploration
- Inspected historical player statistics, positions, weeks, and scoring formats.
- Filtered historical data to 2019 regular-season weeks 1–16 and relevant offensive positions.
- Checked for duplicate player-week records and resolved a duplicate player-name issue.

### 5. Dataset Matching and Validation
- Standardized player names across ESPN and nflverse datasets.
  - Corrected differences involving suffixes, abbreviations, and alternate names.
- Merged datasets using player name and week.
  - Successfully matched 2,154 of 2,423 observations (88.9%).
- Investigated unmatched observations and confirmed they had zero actual ESPN fantasy points.
- Compared ESPN scoring with nflverse fantasy scoring.
  - Confirmed ESPN primarily uses PPR scoring.
  - Retained ESPN actual points as the prediction target.

### 6. Historical Feature Engineering
- Created 15 historical features using only games played before each observation's week to prevent data leakage.
- Generated historical fantasy performance features:
  - `previous_game_ppr`: Fantasy points from the player's most recent recorded game.
  - `avg_ppr_last_3`: Average fantasy points from the previous three recorded games.
  - `std_ppr_last_3`: Standard deviation of fantasy points across those games.
  - `games_last_3`: Number of previous games available for calculating rolling statistics.
- Calculated rolling averages for nine passing, rushing, and receiving statistics.
- Added features representing the player's position and weeks since their most recent recorded game.
- Generated historical features for 2,226 of 2,423 observations (91.9%).
- Preserved observations without historical statistics for preprocessing.
- Validated feature calculations and checked for potential data leakage.
- Saved the feature-engineered dataset to `data/processed/2019_features.csv`.

### 7. Machine Learning Preparation
- Selected 16 predictive features, including the original ESPN projection and 15 engineered features.
- Defined the regression target as the difference between actual and projected fantasy points.
- Split the dataset chronologically to simulate predicting future player performance:
  - Training: Weeks 1–12 (1,779 observations).
  - Testing: Weeks 13–16 (644 observations).
- Handled missing numerical values using median imputation.
- Standardized numerical features and one-hot encoded player positions.
- Fitted preprocessing transformations exclusively on training data to prevent data leakage.
- Established three performance categories:
  - Underperform: More than 3 points below projection.
  - Meet: Within 3 points of projection.
  - Overperform: More than 3 points above projection.

### 8. Machine Learning Implementation
- Implemented three regression models:
  - Linear Regression
  - Random Forest Regression
  - Gradient Boosting Regression
- Trained each model to predict the difference between actual fantasy points and ESPN projections.
- Generated adjusted fantasy point predictions by adding predicted errors to the original ESPN projections.
- Converted predicted errors into performance classifications.
- Compared all models against the original ESPN projections using the same held-out testing dataset.

### 9. Experimental Results

#### Regression Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| ESPN Baseline | 5.5523 | 7.3413 | 0.3572 |
| Linear Regression | 5.6261 | 7.4037 | 0.3462 |
| Random Forest | 5.6980 | 7.5053 | 0.3282 |
| Gradient Boosting | 5.7181 | 7.4827 | 0.3322 |

#### Classification Performance

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---:|---:|---:|---:|
| ESPN Baseline | 0.3509 | 0.1170 | 0.3333 | 0.1732 |
| Linear Regression | 0.3494 | 0.2833 | 0.3318 | 0.1752 |
| Random Forest | 0.3587 | 0.3471 | 0.3404 | 0.2033 |
| Gradient Boosting | 0.3571 | 0.4123 | 0.3391 | 0.1983 |

### 10. Results Analysis
- ESPN's original projections achieved the best overall regression performance on the testing dataset.
- Linear Regression achieved the best regression performance among the implemented machine learning models.
- Random Forest achieved the highest classification accuracy and macro F1 score.
- All three machine learning models struggled to identify players who significantly underperformed or overperformed their projections.
- Feature importance analysis identified ESPN projections, recent performance variability, and previous-game fantasy points as the three most important features in both tree-based models.
- Position-specific analysis identified small improvements for certain models and player positions.
- Training and testing comparisons showed evidence of overfitting in Random Forest and Gradient Boosting.
- Exported seven CSV files and seven visualizations to the `results/` directory.

### 11. Limitations
- The dataset contains only one NFL season, limiting training data and generalizability.
- Historical statistics are unavailable for some observations, particularly during the beginning of the season.
- The models do not incorporate opponent strength, weather, injury history, or other game-specific factors.
- Extensive hyperparameter optimization was not performed.
- The three-point classification threshold is a project-defined assumption.
- Classification improvements were small and were not tested for statistical significance.
- Predictions should not be interpreted as guaranteed outcomes or relied upon for financial or gambling decisions.

### 12. Future Work
- Expand the dataset to include multiple NFL seasons.
- Incorporate opponent statistics, defensive matchups, injury information, and additional contextual features.
- Evaluate models designed specifically for classification.
- Perform chronological cross-validation and hyperparameter optimization.
- Investigate alternative performance classification thresholds.
- Evaluate model generalizability using entirely separate NFL seasons.

## Data Sources
- Fantasy Football Data Pros — 2019 ESPN fantasy football projections.
- nflverse — 2019 weekly NFL player statistics.

## Team Members

- Landon Shepherd
- Zachias Noble
