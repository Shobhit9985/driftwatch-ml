# Latest DriftWatch Report

**Experiment date:** 2026-12-27

## Drift scenario

- Drift strength: `0.454`
- Scale factor: `0.955`
- Noise ratio: `0.079`
- Mask ratio: `0.021`
- Affected features: mean perimeter, radius error, texture error, smoothness error, symmetry error, worst radius, worst perimeter

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9886 | 0.9981 | 0.9862 | 0.9766 | 0.0655 | 0.0176 |
| 2 | `hist_gradient_boosting` | 0.9720 | 0.9956 | 0.9636 | 0.9406 | 0.1083 | 0.0348 |
| 3 | `random_forest` | 0.9714 | 0.9959 | 0.9640 | 0.9375 | 0.1371 | 0.0369 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| radius error | 0.4117 |
| symmetry error | 0.3396 |
| worst radius | 0.2909 |
| worst perimeter | 0.2746 |
| texture error | 0.2344 |
| smoothness error | 0.1875 |
| mean perimeter | 0.1691 |
| worst concave points | 0.1293 |

**Mean PSI:** `0.1187`  
**Max PSI:** `0.4117`

_Generated automatically by the DriftWatch daily observatory pipeline._
