# Latest DriftWatch Report

**Experiment date:** 2026-12-07

## Drift scenario

- Drift strength: `0.279`
- Scale factor: `1.028`
- Noise ratio: `0.058`
- Mask ratio: `0.015`
- Affected features: radius error, compactness error, concave points error, fractal dimension error, worst perimeter, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9823 | 0.9985 | 0.9714 | 0.9688 | 0.0815 | 0.0231 |
| 2 | `hist_gradient_boosting` | 0.9819 | 0.9956 | 0.9770 | 0.9641 | 0.0768 | 0.0222 |
| 3 | `random_forest` | 0.9594 | 0.9924 | 0.9384 | 0.9236 | 0.1322 | 0.0383 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| fractal dimension error | 0.6098 |
| compactness error | 0.2462 |
| concave points error | 0.2310 |
| worst concavity | 0.1956 |
| radius error | 0.1744 |
| texture error | 0.1386 |
| mean texture | 0.1244 |
| mean concavity | 0.1024 |

**Mean PSI:** `0.1116`  
**Max PSI:** `0.6098`

_Generated automatically by the DriftWatch daily observatory pipeline._
