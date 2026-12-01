# Latest DriftWatch Report

**Experiment date:** 2026-11-30

## Drift scenario

- Drift strength: `0.404`
- Scale factor: `1.040`
- Noise ratio: `0.073`
- Mask ratio: `0.019`
- Affected features: mean radius, mean concavity, perimeter error, compactness error, symmetry error, worst smoothness, worst concavity

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9782 | 0.9966 | 0.9668 | 0.9610 | 0.0926 | 0.0271 |
| 2 | `hist_gradient_boosting` | 0.9668 | 0.9874 | 0.9577 | 0.9454 | 0.1581 | 0.0460 |
| 3 | `random_forest` | 0.9638 | 0.9908 | 0.9479 | 0.9360 | 0.1419 | 0.0412 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concavity | 1.5436 |
| worst concavity | 1.3259 |
| perimeter error | 0.4459 |
| compactness error | 0.4348 |
| symmetry error | 0.3762 |
| texture error | 0.1840 |
| mean radius | 0.1839 |
| worst smoothness | 0.1439 |

**Mean PSI:** `0.2096`  
**Max PSI:** `1.5436`

_Generated automatically by the DriftWatch daily observatory pipeline._
