# Income, health spending and life expectancy across 167 countries

I measured how income, health spending and inflation are associated with life expectancy. This was a course exercise for Monitoring & Evaluation Fundamentals, Social Innovation Diploma, University for Peace (UPEACE).

## Main findings

- Higher income goes with longer life expectancy (correlation 0.61).
- Health spending as a share of GDP is only weakly related (correlation 0.21) and not statistically significant in the regression (p = 0.102).
- Higher inflation goes with slightly lower life expectancy, though the evidence is borderline (p = 0.044).

These are associations from one observation per country and do not show causal effects. Details and limits are in [Report.md](Report.md).

**Correction, December 2026:** the first version reported the health spending correlation as 0.54 and used causal wording. The text is corrected; the notebook is unchanged.

## Files

| File | Content |
|---|---|
| `main.ipynb` | Data loading, correlations, OLS regression, charts |
| `Report.md` | Findings and limits |

## Data

[Country data, Kaggle](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data). The notebook downloads it, which needs a Kaggle API key. Columns used: `income` (income per person), `health` (health spending, % of GDP), `inflation` (%), `life_expec` (years), plus `child_mort`, `total_fer`, `gdpp`, `exports` and `imports` in the correlations.

## Run it

```
pip install -r requirements.txt
jupyter notebook main.ipynb
```

## Tools

Python: pandas, statsmodels, seaborn, matplotlib, plotly.

## Licence

Code: MIT, see [LICENSE](LICENSE). It does not cover the Kaggle data.
