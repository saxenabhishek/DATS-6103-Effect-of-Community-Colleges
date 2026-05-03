# Effect of Community Colleges on Educational Attainment

Final project for DATS 6103 — Introduction to Data Mining.

Extends Rouse (1995) using modern causal inference methods to estimate whether starting at a 2-year community college causally reduces total years of education completed.

## Research Question

Does starting at a two-year community college causally reduce total years of education completed by 1986, compared to starting at a four-year college, among U.S. high school seniors from the class of 1980?

## Dataset

High School and Beyond (HS&B) survey 4,437 students, class of 1980. Outcome measured 6 years after high school.

## Methods

| Method | Estimate | 95% CI |
|---|---|---|
| Raw Comparison | −1.383 | — |
| OLS (baseline) | −1.031 | [−1.127, −0.935] |
| Propensity Score Matching | −0.995 | — |
| Inverse Probability Weighting | −1.077 | [−1.174, −0.980] |
| DoubleML ★ | −1.017 | [−1.115, −0.919] |

All methods converge on approximately **1 year reduction** in educational attainment. Evidence favors diversion over democratization.

## Dependencies

```
pandas, numpy, scipy, matplotlib, seaborn
scikit-learn, statsmodels, doubleml
```

## Author

Abhishek Kumar Saxena — George Washington University