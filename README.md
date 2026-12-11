# NFL-Fantasy-ML

## Project Overview

This project investigates whether historical NFL player statistics and machine learning can improve upon ESPN's weekly fantasy football projections and identify players who are likely to underperform, meet, or overperform their projected fantasy points.

Developed as a final project for CS 3654: Data-Centric Computing at Virginia Tech.

## Methodology

The project combines 2019 ESPN fantasy football projections with historical NFL player statistics from nflverse. After data cleaning, the dataset contains 2,423 player-week observations.

Historical predictive features are generated using only information from previous games to prevent data leakage. Three machine learning models are implemented:

- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

The models predict the difference between actual and projected fantasy points. Predicted differences are used to adjust ESPN projections and classify player performances.

The dataset is split chronologically:

- Training: Weeks 1–12
- Testing: Weeks 13–16

Model performance is evaluated against ESPN's original projections using regression and classification metrics.

## Project Structure

```text
NFL-Fantasy-ML/
├── data/
│   ├── raw/
│   │   ├── 2019projections.csv
│   │   └── player_stats_2019.csv
│   └── processed/
│       ├── 2019projections_clean.csv
│       └── 2019_features.csv
├── notebooks/
│   ├── data_exploration.ipynb
│   ├── historical_stats.ipynb
│   └── model_training.ipynb
├── results/
├── requirements.txt
└── README.md
```

- `data/`: Original and processed datasets.
- `notebooks/`: Data processing, feature engineering, model training, and evaluation.
- `results/`: Experimental results and visualizations.
- `requirements.txt`: Required Python dependencies.

## Installation
This project was developed using Python 3.14.7.
Git and Python are required to reproduce the results.
### 1. Clone the Repository

```bash
git clone https://github.com/lshepherd24/NFL-Fantasy-ML.git
cd NFL-Fantasy-ML
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch JupyterLab

```bash
python -m jupyterlab
```

## Running the Code

Both original datasets are included in the repository. No additional dataset downloads are required.

Open the notebooks in the `notebooks/` directory and run them in the following order:

1. `data_exploration.ipynb`
   - Explores and cleans the ESPN projection dataset.
   - Generates `data/processed/2019projections_clean.csv`.

2. `historical_stats.ipynb`
   - Processes historical NFL statistics and generates predictive features.
   - Generates `data/processed/2019_features.csv`.

3. `model_training.ipynb`
   - Preprocesses the data, trains the models, and evaluates their performance.
   - Generates experimental results and visualizations in `results/`.

For each notebook, select the Python kernel associated with the virtual environment and select **Restart Kernel and Run All Cells** before proceeding to the next notebook.

The notebooks must be executed in the specified order because each stage depends on the output of the previous stage.

Package versions are specified in `requirements.txt`, and both Random Forest and Gradient Boosting use a fixed random seed of 42 to support reproducibility.

## Results

| Model | MAE | RMSE | R² | Macro F1 |
|---|---:|---:|---:|---:|
| ESPN Baseline | 5.5523 | 7.3413 | 0.3572 | 0.1732 |
| Linear Regression | 5.6261 | 7.4037 | 0.3462 | 0.1752 |
| Random Forest | 5.6980 | 7.5053 | 0.3282 | 0.2033 |
| Gradient Boosting | 5.7181 | 7.4827 | 0.3322 | 0.1983 |

None of the implemented machine learning models improved overall numerical prediction accuracy compared to ESPN. However, Random Forest demonstrated a small improvement in performance classification.

Additional experimental results and visualizations are available in the `results/` directory.

## Data Sources

- [Fantasy Football Data Pros](https://www.fantasyfootballdatapros.com/csv_files) — 2019 ESPN fantasy football projections.
- [nflverse](https://github.com/nflverse/nflverse-data/releases/tag/player_stats) — 2019 weekly NFL player statistics.

## Team Members

- Landon Shepherd
- Zachias Noble