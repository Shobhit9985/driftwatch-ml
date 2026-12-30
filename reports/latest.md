# Latest DriftWatch Report

**Experiment date:** 2026-12-30

## Drift scenario

- Drift strength: `0.303`
- Scale factor: `1.030`
- Noise ratio: `0.061`
- Mask ratio: `0.016`
- Affected features: mean radius, mean concavity, radius error, texture error, perimeter error, fractal dimension error

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9817 | 0.9971 | 0.9714 | 0.9688 | 0.0837 | 0.0232 |
| 2 | `hist_gradient_boosting` | 0.9722 | 0.9930 | 0.9630 | 0.9469 | 0.0985 | 0.0327 |
| 3 | `random_forest` | 0.9554 | 0.9909 | 0.9340 | 0.9157 | 0.1445 | 0.0432 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| fractal dimension error | 1.6351 |
| mean concavity | 0.4789 |
| texture error | 0.2792 |
| perimeter error | 0.1845 |
| radius error | 0.1650 |
| mean radius | 0.1557 |
| worst concave points | 0.1489 |
| mean texture | 0.1321 |

**Mean PSI:** `0.1534`  
**Max PSI:** `1.6351`

_Generated automatically by the DriftWatch daily observatory pipeline._
