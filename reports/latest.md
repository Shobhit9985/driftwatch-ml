# Latest DriftWatch Report

**Experiment date:** 2026-12-15

## Drift scenario

- Drift strength: `0.422`
- Scale factor: `1.042`
- Noise ratio: `0.076`
- Mask ratio: `0.020`
- Affected features: mean smoothness, mean compactness, mean concavity, texture error, concave points error, worst perimeter, worst compactness

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9891 | 0.9971 | 0.9859 | 0.9828 | 0.0775 | 0.0209 |
| 2 | `hist_gradient_boosting` | 0.9753 | 0.9934 | 0.9677 | 0.9516 | 0.0965 | 0.0273 |
| 3 | `random_forest` | 0.9670 | 0.9915 | 0.9524 | 0.9439 | 0.1462 | 0.0414 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concavity | 1.5398 |
| mean compactness | 0.4619 |
| worst compactness | 0.4461 |
| concave points error | 0.3962 |
| texture error | 0.3065 |
| worst perimeter | 0.2006 |
| mean smoothness | 0.1766 |
| fractal dimension error | 0.1542 |

**Mean PSI:** `0.1784`  
**Max PSI:** `1.5398`

_Generated automatically by the DriftWatch daily observatory pipeline._
