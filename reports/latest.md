# Latest DriftWatch Report

**Experiment date:** 2026-12-28

## Drift scenario

- Drift strength: `0.434`
- Scale factor: `0.957`
- Noise ratio: `0.077`
- Mask ratio: `0.020`
- Affected features: mean area, mean compactness, mean concave points, mean symmetry, smoothness error, worst concavity, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9867 | 0.9978 | 0.9813 | 0.9750 | 0.0698 | 0.0184 |
| 2 | `hist_gradient_boosting` | 0.9761 | 0.9920 | 0.9727 | 0.9531 | 0.1203 | 0.0317 |
| 3 | `random_forest` | 0.9706 | 0.9915 | 0.9633 | 0.9438 | 0.1367 | 0.0379 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concave points | 0.2697 |
| worst concavity | 0.2638 |
| worst fractal dimension | 0.2387 |
| mean area | 0.2259 |
| texture error | 0.1935 |
| mean compactness | 0.1708 |
| smoothness error | 0.1572 |
| perimeter error | 0.1537 |

**Mean PSI:** `0.1025`  
**Max PSI:** `0.2697`

_Generated automatically by the DriftWatch daily observatory pipeline._
