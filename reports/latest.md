# Latest DriftWatch Report

**Experiment date:** 2026-12-04

## Drift scenario

- Drift strength: `0.215`
- Scale factor: `1.022`
- Noise ratio: `0.051`
- Mask ratio: `0.013`
- Affected features: mean texture, compactness error, worst texture, worst area, worst concavity, worst concave points

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9790 | 0.9975 | 0.9665 | 0.9642 | 0.0937 | 0.0277 |
| 2 | `hist_gradient_boosting` | 0.9669 | 0.9918 | 0.9524 | 0.9439 | 0.1369 | 0.0430 |
| 3 | `random_forest` | 0.9667 | 0.9908 | 0.9524 | 0.9439 | 0.1404 | 0.0407 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| worst concavity | 0.2565 |
| texture error | 0.1969 |
| compactness error | 0.1713 |
| worst area | 0.1687 |
| worst concave points | 0.1614 |
| fractal dimension error | 0.1212 |
| mean concave points | 0.1057 |
| worst smoothness | 0.1014 |

**Mean PSI:** `0.0881`  
**Max PSI:** `0.2565`

_Generated automatically by the DriftWatch daily observatory pipeline._
