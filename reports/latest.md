# Latest DriftWatch Report

**Experiment date:** 2026-12-16

## Drift scenario

- Drift strength: `0.407`
- Scale factor: `1.041`
- Noise ratio: `0.074`
- Mask ratio: `0.019`
- Affected features: mean radius, mean smoothness, texture error, area error, worst smoothness, worst concave points, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9764 | 0.9985 | 0.9615 | 0.9595 | 0.1097 | 0.0334 |
| 2 | `random_forest` | 0.9623 | 0.9927 | 0.9423 | 0.9345 | 0.1518 | 0.0437 |
| 3 | `hist_gradient_boosting` | 0.9547 | 0.9899 | 0.9327 | 0.9220 | 0.1806 | 0.0552 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 1.9373 |
| texture error | 0.3715 |
| worst fractal dimension | 0.3209 |
| worst concave points | 0.2375 |
| mean radius | 0.2262 |
| mean smoothness | 0.1872 |
| mean concavity | 0.1640 |
| worst concavity | 0.1570 |

**Mean PSI:** `0.1770`  
**Max PSI:** `1.9373`

_Generated automatically by the DriftWatch daily observatory pipeline._
