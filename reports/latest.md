# Latest DriftWatch Report

**Experiment date:** 2026-12-09

## Drift scenario

- Drift strength: `0.225`
- Scale factor: `0.978`
- Noise ratio: `0.052`
- Mask ratio: `0.013`
- Affected features: mean perimeter, mean symmetry, mean fractal dimension, concavity error, worst perimeter, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9874 | 0.9980 | 0.9811 | 0.9782 | 0.0678 | 0.0176 |
| 2 | `hist_gradient_boosting` | 0.9747 | 0.9934 | 0.9677 | 0.9516 | 0.1069 | 0.0331 |
| 3 | `random_forest` | 0.9693 | 0.9926 | 0.9581 | 0.9422 | 0.1273 | 0.0361 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| worst symmetry | 0.1804 |
| worst concavity | 0.1776 |
| texture error | 0.1373 |
| mean texture | 0.1328 |
| mean concavity | 0.1312 |
| mean perimeter | 0.1267 |
| fractal dimension error | 0.1233 |
| worst perimeter | 0.1217 |

**Mean PSI:** `0.0860`  
**Max PSI:** `0.1804`

_Generated automatically by the DriftWatch daily observatory pipeline._
