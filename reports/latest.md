# Latest DriftWatch Report

**Experiment date:** 2026-12-29

## Drift scenario

- Drift strength: `0.376`
- Scale factor: `1.038`
- Noise ratio: `0.070`
- Mask ratio: `0.018`
- Affected features: mean perimeter, mean area, mean concavity, radius error, texture error, area error, worst texture

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9794 | 0.9991 | 0.9662 | 0.9673 | 0.1187 | 0.0360 |
| 2 | `hist_gradient_boosting` | 0.9732 | 0.9924 | 0.9623 | 0.9532 | 0.1032 | 0.0309 |
| 3 | `random_forest` | 0.9675 | 0.9924 | 0.9524 | 0.9439 | 0.1402 | 0.0399 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concavity | 1.5400 |
| area error | 0.9771 |
| texture error | 0.3445 |
| radius error | 0.3138 |
| mean area | 0.3104 |
| worst concavity | 0.1643 |
| mean perimeter | 0.1621 |
| perimeter error | 0.1454 |

**Mean PSI:** `0.1909`  
**Max PSI:** `1.5400`

_Generated automatically by the DriftWatch daily observatory pipeline._
