# Latest DriftWatch Report

**Experiment date:** 2026-11-28

## Drift scenario

- Drift strength: `0.415`
- Scale factor: `1.041`
- Noise ratio: `0.075`
- Mask ratio: `0.020`
- Affected features: radius error, texture error, smoothness error, fractal dimension error, worst radius, worst smoothness, worst concave points

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9729 | 0.9968 | 0.9565 | 0.9548 | 0.1194 | 0.0378 |
| 2 | `hist_gradient_boosting` | 0.9705 | 0.9930 | 0.9569 | 0.9517 | 0.1408 | 0.0408 |
| 3 | `random_forest` | 0.9647 | 0.9915 | 0.9469 | 0.9423 | 0.1543 | 0.0440 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| fractal dimension error | 1.7782 |
| smoothness error | 0.3696 |
| texture error | 0.3214 |
| radius error | 0.3112 |
| worst radius | 0.2398 |
| worst concave points | 0.2272 |
| worst concavity | 0.1572 |
| worst smoothness | 0.1418 |

**Mean PSI:** `0.1716`  
**Max PSI:** `1.7782`

_Generated automatically by the DriftWatch daily observatory pipeline._
