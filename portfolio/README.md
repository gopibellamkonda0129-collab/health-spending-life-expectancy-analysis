# Health Spending and Life Expectancy Analysis

## Overview
Exploratory and predictive analysis of WHO life expectancy panel data (2000-2015) examining associations between health spending/socioeconomic indicators and life expectancy.

## Research question
How are health spending and socioeconomic/health indicators associated with life expectancy across countries, and can they predict life expectancy?

## Dataset
- `Life Expectancy Data.csv` (2,938 rows, 22 columns; 193 countries, 2000-2015). Local copy used during execution; raw data not committed to GitHub.
- Target: `Life expectancy`
- Source noted: Kaggle/WHO Life Expectancy dataset

## Method
- Cleaning: stripped column names, dropped missing target rows, median imputation for predictors
- EDA: distributions, GDP/expenditure vs life expectancy, status comparison, correlations
- Models: mean baseline, Linear Regression, Ridge, Random Forest
- Metrics: MAE, RMSE, R²

## Results (executed run)
| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 1.035 | 1.662 | 0.9681 |
| Ridge Regression | 2.905 | 3.928 | 0.8216 |
| Linear Regression | 4.285 | 6.083 | 0.5722 |
| Baseline (mean) | 7.677 | 9.308 | -0.0017 |

*Source: `portfolio/reports/model_metrics.csv`.*

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute life_expectancy_analysis.ipynb --output life_expectancy_analysis.executed.ipynb
```

## Limitations
- Observational cross-country panel; associations are not causal.
- Missing data imputed with median (simple).
- Ecological/country-level data; no country fixed effects.

## Authorship / attribution
- Original proposal/report materials were present locally; portfolio code/documentation was prepared by Gopi Bellamkonda.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
