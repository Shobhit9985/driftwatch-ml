# Latest DriftWatch Report

**Experiment date:** 2026-12-13

## Drift scenario

- Drift strength: `0.379`
- Scale factor: `1.038`
- Noise ratio: `0.070`
- Mask ratio: `0.018`
- Affected features: texture error, smoothness error, compactness error, worst texture, worst area, worst compactness, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9789 | 0.9969 | 0.9665 | 0.9642 | 0.0898 | 0.0264 |
| 2 | `random_forest` | 0.9680 | 0.9940 | 0.9524 | 0.9439 | 0.1463 | 0.0408 |
| 3 | `hist_gradient_boosting` | 0.9662 | 0.9898 | 0.9528 | 0.9407 | 0.1216 | 0.0372 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| worst area | 0.5038 |
| compactness error | 0.4034 |
| worst compactness | 0.2927 |
| texture error | 0.2804 |
| worst fractal dimension | 0.2719 |
| smoothness error | 0.2704 |
| mean concave points | 0.1277 |
| worst concave points | 0.1208 |

**Mean PSI:** `0.1309`  
**Max PSI:** `0.5038`

_Generated automatically by the DriftWatch daily observatory pipeline._
