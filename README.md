# Home Credit Indonesia — Credit Risk ML

Loan default prediction system to assist the credit team in identifying high-risk applicants.

## Objective
Binary classification model predicting the probability of loan default (TARGET = 1), enabling data-driven loan approval decisions.

## Results
| Model | AUC | Notes |
|---|---|---|
| XGBoost | **0.7805** | ★ Best — deployed model |
| Logistic Regression | 0.7662 | Strong baseline |
| Random Forest | 0.7598 | |
| Decision Tree | 0.7226 | |

**Recommended threshold: 0.40** (minimizes total financial cost at IDR 984.4B)

## Project Structure
```
├── data/
│   ├── raw/          # Original CSVs (not tracked by git)
│   ├── interim/      # Intermediate processed files
│   ├── processed/    # Final outputs (submission files)
│   └── external/     # External reference data
├── notebooks/        # Marimo notebooks (EDA, features, modeling)
├── src/              # Source modules
│   ├── data/         # Data loading scripts
│   ├── features/     # Feature engineering
│   ├── models/       # Train & predict scripts
│   └── visualization/
├── reports/
│   └── figures/      # Saved chart images
├── models/           # Saved model artifacts
└── docs/
```

## Setup
```bash
pip install -r requirements.txt
```

## Usage
1. Place raw CSVs in `data/raw/`
2. Run `notebooks/01_eda.py` for exploratory analysis
3. Run `notebooks/02_feature_engineering.py` to build feature matrix
4. Run `notebooks/03_modeling.py` to train and evaluate models
5. Run `notebooks/04_business_report.py` for business insight charts

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) |
| Notebook | ![Marimo](https://img.shields.io/badge/Marimo-000000?logo=marimo&logoColor=white) |
| ML | ![XGBoost](https://img.shields.io/badge/XGBoost-189B4A?logo=xgboost&logoColor=white) ![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white) |
| Data | ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) |
| Visualization | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=matplotlib&logoColor=white) |
| Document | ![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white) |
| Version Control | ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white) |

## Key Features Engineered
- `EXT_SOURCE_MEAN/MIN/MAX/STD` — composite external credit scores
- `EXT_x_AGE` — credit score × age interaction
- `INST_LATE_RATIO` — installment payment behavior
- `CC_UTILIZATION_RATIO` — credit card usage pattern
- `PREV_APPROVAL_RATIO` — prior application history
- `BURO_DEBT_CREDIT_RATIO` — bureau debt load
