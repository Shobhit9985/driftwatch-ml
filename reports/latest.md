# Latest DriftWatch Report

**Experiment date:** 2026-12-20

## Drift scenario

- Drift strength: `0.544`
- Scale factor: `1.054`
- Noise ratio: `0.090`
- Mask ratio: `0.024`
- Affected features: mean concavity, texture error, perimeter error, area error, concavity error, concave points error, worst radius, worst compactness

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9790 | 0.9985 | 0.9665 | 0.9642 | 0.1056 | 0.0320 |
| 2 | `random_forest` | 0.9564 | 0.9880 | 0.9384 | 0.9236 | 0.1779 | 0.0507 |
| 3 | `hist_gradient_boosting` | 0.9454 | 0.9836 | 0.9238 | 0.9064 | 0.1957 | 0.0649 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 3.0075 |
| concavity error | 2.7094 |
| mean concavity | 1.8208 |
| perimeter error | 1.5131 |
| worst compactness | 0.5549 |
| texture error | 0.5262 |
| concave points error | 0.5152 |
| worst radius | 0.3797 |

**Mean PSI:** `0.4233`  
**Max PSI:** `3.0075`

_Generated automatically by the DriftWatch daily observatory pipeline._
