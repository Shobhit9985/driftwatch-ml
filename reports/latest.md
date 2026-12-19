# Latest DriftWatch Report

**Experiment date:** 2026-12-19

## Drift scenario

- Drift strength: `0.494`
- Scale factor: `0.951`
- Noise ratio: `0.084`
- Mask ratio: `0.022`
- Affected features: mean perimeter, mean smoothness, mean concave points, mean fractal dimension, radius error, concavity error, concave points error

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9891 | 0.9988 | 0.9862 | 0.9766 | 0.0614 | 0.0161 |
| 2 | `hist_gradient_boosting` | 0.9754 | 0.9945 | 0.9677 | 0.9516 | 0.0979 | 0.0304 |
| 3 | `random_forest` | 0.9694 | 0.9927 | 0.9581 | 0.9422 | 0.1308 | 0.0360 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| radius error | 0.3941 |
| mean concave points | 0.3829 |
| concavity error | 0.3779 |
| mean fractal dimension | 0.2296 |
| mean perimeter | 0.1787 |
| worst concavity | 0.1639 |
| texture error | 0.1382 |
| fractal dimension error | 0.1342 |

**Mean PSI:** `0.1170`  
**Max PSI:** `0.3941`

_Generated automatically by the DriftWatch daily observatory pipeline._
