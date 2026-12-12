# Latest DriftWatch Report

**Experiment date:** 2026-12-12

## Drift scenario

- Drift strength: `0.311`
- Scale factor: `0.969`
- Noise ratio: `0.062`
- Mask ratio: `0.016`
- Affected features: mean texture, mean compactness, area error, worst radius, worst perimeter, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9915 | 0.9977 | 0.9907 | 0.9844 | 0.0647 | 0.0164 |
| 2 | `hist_gradient_boosting` | 0.9743 | 0.9956 | 0.9683 | 0.9453 | 0.1199 | 0.0349 |
| 3 | `random_forest` | 0.9736 | 0.9930 | 0.9680 | 0.9485 | 0.1301 | 0.0368 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 0.5375 |
| worst symmetry | 0.2061 |
| worst radius | 0.1838 |
| texture error | 0.1711 |
| mean concave points | 0.1485 |
| worst perimeter | 0.1478 |
| radius error | 0.1419 |
| worst concave points | 0.1396 |

**Mean PSI:** `0.1118`  
**Max PSI:** `0.5375`

_Generated automatically by the DriftWatch daily observatory pipeline._
