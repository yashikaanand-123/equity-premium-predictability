# Equity Premium Predictability

Out-of-sample evaluation of classic stock return predictors using OLS and regularized regressions (Ridge, Lasso, Elastic Net).

## What I Built
- Data pipeline for Welch–Goyal monthly predictors (1926–2024)
- 14 single-predictor OLS regressions with in-sample and expanding-window out-of-sample evaluation
- Multivariate OLS, RidgeCV, LassoCV, and ElasticNetCV models
- Performance metrics: OOS R² and annualized certainty-equivalent return (ΔCEV)

## Key Findings
- Valuation ratios (b/m, d/y, d/p, e/p) show the highest in-sample R² but fail out-of-sample
- Multivariate OLS severely overfits (OOS R² ≈ –0.12)
- Regularization improves forecasts; Lasso and Elastic Net deliver the best (but still weak) OOS performance
- Overall predictability remains economically limited, consistent with Welch & Goyal (2008)

## Technologies Used
- Python, pandas, NumPy
- statsmodels (OLS)
- scikit-learn (RidgeCV, LassoCV, ElasticNetCV, TimeSeriesSplit)
- Jupyter Notebook

## Skills Demonstrated
- Time-series predictive regression & expanding-window evaluation
- Regularized machine learning for finance
- Out-of-sample performance measurement (R² and economic utility)
- Clean data engineering and reproducible research workflow
