# NFL-Fantasy-ML
Machine learning analysis of NFL fantasy football projections and performance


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
- Created predictive features using only games played before each observation's week to prevent data leakage.
  - `previous_game_ppr`: Fantasy points from the player's most recent recorded game.
  - `avg_ppr_last_3`: Average fantasy points from the previous three recorded games.
  - `std_ppr_last_3`: Standard deviation of fantasy points across those games, measuring consistency.
  - `games_last_3`: Number of previous games available for calculating rolling statistics.
- Preserved observations without historical statistics for later handling during preprocessing.
- Generated historical features for 2,226 of 2,423 observations (91.9%).
- Saved the feature-engineered dataset to `data/processed/2019_features.csv`.

### 7. Version Control
- Saved exploration and feature engineering work in Jupyter notebooks.
- Committed and pushed the initial feature-engineered dataset and historical analysis notebook to the `data-analysis` branch.

### Next Steps
- Complete feature engineering using historical passing, rushing, and receiving statistics.
- Prepare model-ready data and handle missing feature values.
- Define prediction targets and split data chronologically into training and testing sets.
- Train and evaluate initial machine learning models.
- Compare model performance against ESPN's original projections.