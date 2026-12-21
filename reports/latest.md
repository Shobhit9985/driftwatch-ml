# Latest DriftWatch Report

**Experiment date:** 2026-12-21

## Drift scenario

- Drift strength: `0.559`
- Scale factor: `1.056`
- Noise ratio: `0.092`
- Mask ratio: `0.025`
- Affected features: mean radius, mean concave points, area error, concavity error, fractal dimension error, worst radius, worst compactness, worst concave points

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9651 | 0.9977 | 0.9412 | 0.9408 | 0.1396 | 0.0451 |
| 2 | `random_forest` | 0.9550 | 0.9890 | 0.9314 | 0.9283 | 0.1948 | 0.0569 |
| 3 | `hist_gradient_boosting` | 0.9534 | 0.9871 | 0.9307 | 0.9314 | 0.2605 | 0.0691 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 3.2524 |
| fractal dimension error | 2.7664 |
| concavity error | 1.7924 |
| mean concave points | 1.6554 |
| worst compactness | 1.3842 |
| worst radius | 0.3818 |
| mean radius | 0.3239 |
| worst concave points | 0.3135 |

**Mean PSI:** `0.4604`  
**Max PSI:** `3.2524`

_Generated automatically by the DriftWatch daily observatory pipeline._
