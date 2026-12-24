# Latest DriftWatch Report

**Experiment date:** 2026-12-24

## Drift scenario

- Drift strength: `0.437`
- Scale factor: `0.956`
- Noise ratio: `0.077`
- Mask ratio: `0.020`
- Affected features: mean concave points, mean symmetry, concave points error, fractal dimension error, worst texture, worst perimeter, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9879 | 0.9966 | 0.9862 | 0.9766 | 0.0724 | 0.0189 |
| 2 | `random_forest` | 0.9712 | 0.9936 | 0.9633 | 0.9438 | 0.1399 | 0.0396 |
| 3 | `hist_gradient_boosting` | 0.9711 | 0.9923 | 0.9636 | 0.9406 | 0.1140 | 0.0304 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| fractal dimension error | 0.3559 |
| mean concave points | 0.3264 |
| worst texture | 0.2553 |
| worst fractal dimension | 0.2260 |
| worst perimeter | 0.1899 |
| texture error | 0.1864 |
| worst concave points | 0.1417 |
| worst symmetry | 0.1342 |

**Mean PSI:** `0.1149`  
**Max PSI:** `0.3559`

_Generated automatically by the DriftWatch daily observatory pipeline._
