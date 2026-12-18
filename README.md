# Health Spending and Life Expectancy Analysis

**Gopi Bellamkonda** · Academic data science portfolio project

Panel-data analysis of health spending and socioeconomic indicators associated with life expectancy across countries.

## Overview

This project cleans WHO life-expectancy panel data from 2000-2015, explores trends and correlations by income group, and compares baseline and regression models for life-expectancy prediction.

## Approach

- Cleaned and joined the panel data and performed trend/correlation EDA.
- Compared mean, Linear Regression, Ridge Regression, and Random Forest regressors.
- Reported MAE, RMSE, and R² with diagnostic figures.

## Key results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Random Forest | 1.0349 | 1.6620 | 0.9681 |
| Ridge Regression | 2.9054 | 3.9284 | 0.8216 |
| Linear Regression | 4.2850 | 6.0831 | 0.5722 |
| Baseline (mean) | 7.6767 | 9.3082 | -0.0017 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute life_expectancy_analysis.ipynb --output life_expectancy_analysis.executed.ipynb
```

## Data

WHO/Kaggle Life Expectancy dataset. The raw CSV is retained locally and is not present in the current committed tree.

## Notes

The analysis is observational and should not be read as causal evidence. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
