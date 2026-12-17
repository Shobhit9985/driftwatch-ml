# Latest DriftWatch Report

**Experiment date:** 2026-12-17

## Drift scenario

- Drift strength: `0.406`
- Scale factor: `0.959`
- Noise ratio: `0.074`
- Mask ratio: `0.019`
- Affected features: mean concavity, texture error, perimeter error, smoothness error, compactness error, symmetry error, worst compactness

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9851 | 0.9985 | 0.9763 | 0.9735 | 0.0735 | 0.0195 |
| 2 | `random_forest` | 0.9707 | 0.9911 | 0.9630 | 0.9469 | 0.1435 | 0.0406 |
| 3 | `hist_gradient_boosting` | 0.9677 | 0.9905 | 0.9585 | 0.9391 | 0.1249 | 0.0384 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| perimeter error | 0.3222 |
| symmetry error | 0.2786 |
| mean concavity | 0.2478 |
| compactness error | 0.2257 |
| texture error | 0.1745 |
| worst compactness | 0.1508 |
| fractal dimension error | 0.1461 |
| smoothness error | 0.1312 |

**Mean PSI:** `0.1056`  
**Max PSI:** `0.3222`

_Generated automatically by the DriftWatch daily observatory pipeline._
