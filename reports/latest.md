# Latest DriftWatch Report

**Experiment date:** 2026-12-25

## Drift scenario

- Drift strength: `0.427`
- Scale factor: `0.957`
- Noise ratio: `0.076`
- Mask ratio: `0.020`
- Affected features: mean radius, mean area, mean compactness, radius error, area error, symmetry error, worst concave points

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9914 | 0.9977 | 0.9907 | 0.9844 | 0.0668 | 0.0176 |
| 2 | `hist_gradient_boosting` | 0.9733 | 0.9936 | 0.9683 | 0.9453 | 0.1321 | 0.0366 |
| 3 | `random_forest` | 0.9714 | 0.9933 | 0.9633 | 0.9438 | 0.1301 | 0.0362 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 0.7326 |
| radius error | 0.3424 |
| worst concave points | 0.3046 |
| mean area | 0.2699 |
| symmetry error | 0.2694 |
| texture error | 0.2140 |
| mean radius | 0.1999 |
| mean compactness | 0.1851 |

**Mean PSI:** `0.1401`  
**Max PSI:** `0.7326`

_Generated automatically by the DriftWatch daily observatory pipeline._
