# Latest DriftWatch Report

**Experiment date:** 2026-12-22

## Drift scenario

- Drift strength: `0.530`
- Scale factor: `1.053`
- Noise ratio: `0.089`
- Mask ratio: `0.024`
- Affected features: mean radius, mean texture, mean smoothness, mean concave points, radius error, perimeter error, concavity error, worst smoothness

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9729 | 0.9981 | 0.9565 | 0.9548 | 0.1349 | 0.0428 |
| 2 | `random_forest` | 0.9671 | 0.9920 | 0.9524 | 0.9439 | 0.1469 | 0.0418 |
| 3 | `hist_gradient_boosting` | 0.9664 | 0.9905 | 0.9524 | 0.9439 | 0.1470 | 0.0433 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| concavity error | 1.6616 |
| radius error | 1.4598 |
| mean concave points | 0.7608 |
| perimeter error | 0.5672 |
| mean radius | 0.3224 |
| mean smoothness | 0.2882 |
| mean texture | 0.2866 |
| worst smoothness | 0.2020 |

**Mean PSI:** `0.2433`  
**Max PSI:** `1.6616`

_Generated automatically by the DriftWatch daily observatory pipeline._
