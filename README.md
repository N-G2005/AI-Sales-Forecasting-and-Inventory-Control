# AI-Based Sales Forecasting and Inventory Control

An academic machine-learning and reinforcement-learning project focused on automotive sales analysis, sales forecasting, and inventory-control policy evaluation.

## Project workflow

1. **Data preparation and exploratory analysis** — cleaning, feature engineering, and preparation of the modeling dataset.
2. **Sales forecasting** — regression models, hyperparameter tuning with Optuna, clustering, PCA, DBSCAN, and neural-network experiments.
3. **Inventory control** — demand forecasting signals combined with baseline inventory policies, tabular Q-Learning, and Deep Q-Network (DQN).

## Repository structure

```text
AI-Sales-Forecasting-Inventory-Control/
├── notebooks/
│   ├── 01_Data_Preparation.ipynb
│   ├── 02_Sales_Forecasting.ipynb
│   └── 03_Inventory_Control_RL.ipynb
├── data/
│   ├── raw/
│   │   └── Sales.csv
│   └── processed/
│       └── Sales_prepared.csv
├── results/
│   ├── sales_forecasting/
│   └── inventory_control/
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

This project uses the **SRNI-CAR** dataset.

- **Official dataset source:** https://srni-car.github.io/
- **License:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)
- **Original dataset file:** `data/raw/Sales.csv`
- **Prepared dataset:** `data/processed/Sales_prepared.csv`

The original dataset is redistributed here under the terms stated by its source. The source must be credited, and use and redistribution must remain non-commercial. Please review the [full license deed](https://creativecommons.org/licenses/by-nc/4.0/) before reusing or redistributing the data.

`Sales_prepared.csv` is a processed version generated for this project from the source data. It is not the untouched original dataset. The source attribution and the same non-commercial restriction are retained for this derived dataset.

If you use this dataset, cite and acknowledge the original SRNI-CAR source: https://srni-car.github.io/ . Do not imply that the dataset was created by the authors of this project.

## Getting started

Use Python 3.10 or 3.11 (recommended), then install the dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Run the notebooks in this order:

1. `01_Data_Preparation.ipynb`
2. `02_Sales_Forecasting.ipynb`
3. `03_Inventory_Control_RL.ipynb`

The first notebook reads `data/raw/Sales.csv` and creates `data/processed/Sales_prepared.csv`. The later notebooks read the prepared dataset. Generated tables and figures are saved under the relevant `results/` subfolder.

## Main methods

- Data cleaning, exploratory data analysis, and feature engineering
- Linear Regression, Decision Tree, Random Forest, and HistGradientBoosting
- Optuna-based hyperparameter optimization
- K-Means, DBSCAN, and Principal Component Analysis (PCA)
- Neural-network regression experiments
- Demand forecasting with lag-based features
- Baseline inventory policies, Q-Learning, and Deep Q-Network (DQN)
- Time-aware train/validation/test evaluation and robustness/sensitivity analysis

## Reproducibility notes

- Random seeds are set in the modeling notebooks where applicable.
- The forecasting workflow uses chronological splits to reduce future-information leakage.
- The inventory-control notebook uses a common simulation environment to compare policies.
- Notebook outputs have been cleared in this prepared release. Run the notebooks to regenerate results and figures.

## Notes

This is an academic project. Reported metrics should be interpreted in the context of the data, split strategy, simulation assumptions, and reward/cost definitions documented in the notebooks.

## Authors

- Narges Ghasemzadeh-Banafshevaragh
- Shamim Shahdadi
