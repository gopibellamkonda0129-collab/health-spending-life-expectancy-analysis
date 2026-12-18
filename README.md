# Health Spending & Life Expectancy Analysis

Panel-data analysis of health spending and socioeconomic factors associated with life expectancy (WHO 2000-2015).

## Problem
Examine how health spending and socioeconomic indicators relate to life expectancy across countries (2000-2015).

## Approach
Cleaned WHO life-expectancy panel data, performed EDA (trends/correlations/income-group patterns), and compared baseline/Linear/Ridge/Random Forest regressors for life-expectancy prediction.

## Results (from executed run)
| Model | MAE | RMSE | R2 |
| --- | --- | --- | --- |
| Random Forest | 1.0349 | 1.6620 | 0.9681 |
| Ridge Regression | 2.9054 | 3.9284 | 0.8216 |
| Linear Regression | 4.2850 | 6.0831 | 0.5722 |
| Baseline (mean) | 7.6767 | 9.3082 | -0.0017 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/life_expectancy_analysis.ipynb` — source notebook
  - `notebooks/life_expectancy_analysis.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute life_expectancy_analysis.ipynb --output life_expectancy_analysis.executed.ipynb
```

## Data
WHO/Kaggle Life Expectancy dataset (`archive (12)/Life Expectancy Data.csv`, 2,938 rows, 193 countries, 2000-2015). Source noted in portfolio docs.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
