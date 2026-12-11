# Latest DriftWatch Report

**Experiment date:** 2026-12-11

## Drift scenario

- Drift strength: `0.246`
- Scale factor: `1.025`
- Noise ratio: `0.055`
- Mask ratio: `0.014`
- Affected features: mean perimeter, smoothness error, concave points error, fractal dimension error, worst smoothness, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9823 | 0.9981 | 0.9714 | 0.9688 | 0.0781 | 0.0217 |
| 2 | `hist_gradient_boosting` | 0.9746 | 0.9930 | 0.9677 | 0.9516 | 0.1137 | 0.0328 |
| 3 | `random_forest` | 0.9648 | 0.9931 | 0.9484 | 0.9329 | 0.1226 | 0.0354 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| fractal dimension error | 0.5206 |
| concave points error | 0.2950 |
| smoothness error | 0.1919 |
| texture error | 0.1735 |
| worst fractal dimension | 0.1662 |
| worst concavity | 0.1426 |
| worst concave points | 0.1195 |
| mean perimeter | 0.1160 |

**Mean PSI:** `0.1048`  
**Max PSI:** `0.5206`

_Generated automatically by the DriftWatch daily observatory pipeline._
