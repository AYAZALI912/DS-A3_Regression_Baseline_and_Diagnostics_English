# DS-A3: Regression Baseline and Diagnostics

**Dataset:** UCI Bike Sharing Dataset
**Target:** cnt
**Random seed:** 42

## Objective
Estimate hourly bike rental demand using weather and calendar
features and compare Linear, Ridge, and Lasso Regression.

## Dataset
https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

17,379 observations and 17 original columns.

Excluded predictors: cnt, casual, registered, instant, dteday.

## Data split
| Subset | Samples |
|---|---:|
| Training | 12165 |
| Validation | 2607 |
| Test | 2607 |

The chronological row-based split has calendar-day overlap
at both boundaries: 27 May 2012 and 12 September 2012.

## Selected hyperparameters
- Ridge alpha: 100
- Lasso alpha: 1
- GridSearchCV with TimeSeriesSplit (5 splits)
- Scoring: negative MAE

## Test results
| Model | MAE | RMSE | R2 |
|---|---:|---:|---:|
| Lasso | 136.3143 | 179.9000 | 0.3005 |
| Ridge | 137.4641 | 179.5031 | 0.3036 |
| Linear | 137.5231 | 179.2872 | 0.3053 |
| Naive baseline | 168.8668 | 228.0474 | -0.1240 |

Ridge was retained as the primary model based on validation
performance, not test-set selection.

## Diagnostics
- Breusch-Pagan p-value: 0.01007
- Residual mean: -16.56
- Residual median: -70.36
- Residual skewness: 1.096
- Largest hourly errors occurred around 08:00 and 17:00–18:00.

## Scope
This is same-hour demand estimation, not future-hour forecasting.

## Limitations
- Calendar-day overlap at split boundaries.
- Heteroscedastic residuals.
- Underprediction during commuting peaks.
- Linear feature representation may not capture nonlinear
  or cyclical demand patterns.

## Reproducibility
See requirements.txt and the executable notebook.
