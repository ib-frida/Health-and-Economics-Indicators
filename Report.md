# Income, health spending and life expectancy across 167 countries

Prepared by Frida Ibarra for the Monitoring & Evaluation Fundamentals course, University for Peace (UPEACE). Text corrected December 2026.

> **Correction.** The first version gave the correlation between health spending and life expectancy as 0.54. The correct value is 0.21. It also described associations as if they were effects. The analysis itself has not changed.

## Summary

- People live longer in **higher-income countries**: correlation 0.61.
- **Health spending as a share of GDP is only weakly related** to life expectancy: correlation 0.21, and not statistically significant once income and inflation are included (p = 0.102).
- **Higher inflation goes with slightly lower life expectancy**, but the evidence is borderline (p = 0.044).
- These are associations at one point in time. They do not show what would happen if a country changed its income, spending or inflation.

## Correlations with life expectancy

| Variable | Correlation |
|---|---|
| Child mortality | -0.89 |
| Total fertility | -0.76 |
| Income per person | 0.61 |
| GDP per person | 0.60 |
| Inflation | -0.24 |
| Health spending, % of GDP | 0.21 |

Child mortality is part of how life expectancy is calculated, so its strong correlation is expected.

## Regression

Ordinary least squares, 167 countries, life expectancy in years. R² = 0.407.

| Variable | Coefficient | 95% interval | p-value | Reading |
|---|---|---|---|---|
| Income per person | 0.0003 | 0.0002 to 0.0003 | < 0.001 | 10,000 more income goes with about 2.7 more years |
| Health spending, % of GDP | 0.333 | -0.067 to 0.734 | 0.102 | Not significant; the interval includes zero |
| Inflation, % | -0.108 | -0.212 to -0.003 | 0.044 | 10 points more goes with about 1.1 fewer years; borderline |

## Two high-income examples

Among the ten countries with the highest income per person:

- **United States:** highest health spending (17.9% of GDP), life expectancy 78.7 years.
- **Singapore:** highest life expectancy (82.7 years), health spending 3.96% of GDP.

This shows that spending share and life expectancy do not always move together. It does not show why. Health system efficiency is one possible reason, and this analysis did not test it.

## Limits

- **One observation per country.** Changes over time cannot be studied.
- **Missing factors**, such as education, inequality, conflict and disease burden, may explain part of the associations.
- **Income enters in raw units.** The link usually flattens at high incomes, so a log scale would probably fit better.
- **Outliers.** The errors are skewed and one country has a life expectancy of 32.1 years. Standard errors are not robust to this, which matters most for the borderline inflation result.
- **Data from Kaggle.** The year and original sources should be confirmed before the figures are used elsewhere.

## Next step

Use several years per country from the World Bank, log income, country and year fixed effects, and standard errors clustered by country. That would still be observational evidence, but stronger.
