# Latest DriftWatch Report

**Experiment date:** 2026-11-29

## Drift scenario

- Drift strength: `0.424`
- Scale factor: `1.042`
- Noise ratio: `0.076`
- Mask ratio: `0.020`
- Affected features: mean texture, mean symmetry, perimeter error, area error, fractal dimension error, worst perimeter, worst concavity

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9793 | 0.9984 | 0.9665 | 0.9642 | 0.0963 | 0.0285 |
| 2 | `hist_gradient_boosting` | 0.9724 | 0.9915 | 0.9623 | 0.9532 | 0.1229 | 0.0352 |
| 3 | `random_forest` | 0.9665 | 0.9901 | 0.9519 | 0.9470 | 0.1581 | 0.0449 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 2.7354 |
| fractal dimension error | 1.8203 |
| worst concavity | 1.3485 |
| perimeter error | 0.4517 |
| mean symmetry | 0.2359 |
| worst perimeter | 0.2314 |
| mean texture | 0.1734 |
| mean concavity | 0.1654 |

**Mean PSI:** `0.2983`  
**Max PSI:** `2.7354`

_Generated automatically by the DriftWatch daily observatory pipeline._
