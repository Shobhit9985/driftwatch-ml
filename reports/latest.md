# Latest DriftWatch Report

**Experiment date:** 2026-12-06

## Drift scenario

- Drift strength: `0.271`
- Scale factor: `0.973`
- Noise ratio: `0.058`
- Mask ratio: `0.014`
- Affected features: mean area, mean fractal dimension, area error, concave points error, symmetry error, worst perimeter

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9922 | 0.9981 | 0.9907 | 0.9875 | 0.0662 | 0.0170 |
| 2 | `hist_gradient_boosting` | 0.9766 | 0.9934 | 0.9727 | 0.9531 | 0.1169 | 0.0326 |
| 3 | `random_forest` | 0.9633 | 0.9921 | 0.9493 | 0.9266 | 0.1288 | 0.0371 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 0.4305 |
| fractal dimension error | 0.1790 |
| symmetry error | 0.1696 |
| texture error | 0.1628 |
| worst perimeter | 0.1575 |
| worst concavity | 0.1229 |
| mean area | 0.1214 |
| worst concave points | 0.1195 |

**Mean PSI:** `0.1035`  
**Max PSI:** `0.4305`

_Generated automatically by the DriftWatch daily observatory pipeline._
