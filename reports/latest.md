# Latest DriftWatch Report

**Experiment date:** 2026-12-23

## Drift scenario

- Drift strength: `0.478`
- Scale factor: `1.048`
- Noise ratio: `0.082`
- Mask ratio: `0.022`
- Affected features: mean smoothness, mean symmetry, radius error, symmetry error, worst radius, worst concave points, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9735 | 0.9984 | 0.9565 | 0.9548 | 0.1223 | 0.0378 |
| 2 | `random_forest` | 0.9702 | 0.9926 | 0.9569 | 0.9517 | 0.1513 | 0.0427 |
| 3 | `hist_gradient_boosting` | 0.9678 | 0.9924 | 0.9519 | 0.9470 | 0.1316 | 0.0414 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| symmetry error | 0.5214 |
| radius error | 0.4971 |
| worst radius | 0.3440 |
| mean symmetry | 0.2832 |
| mean smoothness | 0.2627 |
| worst concave points | 0.2467 |
| texture error | 0.1760 |
| worst symmetry | 0.1730 |

**Mean PSI:** `0.1444`  
**Max PSI:** `0.5214`

_Generated automatically by the DriftWatch daily observatory pipeline._
