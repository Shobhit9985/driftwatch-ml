# Latest DriftWatch Report

**Experiment date:** 2026-12-05

## Drift scenario

- Drift strength: `0.240`
- Scale factor: `1.024`
- Noise ratio: `0.054`
- Mask ratio: `0.013`
- Affected features: radius error, perimeter error, area error, smoothness error, concavity error, concave points error

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9821 | 0.9984 | 0.9714 | 0.9688 | 0.0857 | 0.0244 |
| 2 | `hist_gradient_boosting` | 0.9755 | 0.9939 | 0.9674 | 0.9547 | 0.1107 | 0.0323 |
| 3 | `random_forest` | 0.9667 | 0.9923 | 0.9533 | 0.9376 | 0.1266 | 0.0369 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 1.3809 |
| concavity error | 0.2990 |
| texture error | 0.2507 |
| concave points error | 0.2175 |
| mean texture | 0.1681 |
| radius error | 0.1449 |
| mean concavity | 0.1434 |
| perimeter error | 0.1396 |

**Mean PSI:** `0.1458`  
**Max PSI:** `1.3809`

_Generated automatically by the DriftWatch daily observatory pipeline._
