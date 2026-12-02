# Latest DriftWatch Report

**Experiment date:** 2026-12-02

## Drift scenario

- Drift strength: `0.276`
- Scale factor: `1.028`
- Noise ratio: `0.058`
- Mask ratio: `0.015`
- Affected features: mean perimeter, mean concavity, perimeter error, worst area, worst symmetry, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9818 | 0.9982 | 0.9714 | 0.9688 | 0.0915 | 0.0270 |
| 2 | `hist_gradient_boosting` | 0.9688 | 0.9905 | 0.9577 | 0.9454 | 0.1159 | 0.0381 |
| 3 | `random_forest` | 0.9673 | 0.9921 | 0.9524 | 0.9439 | 0.1409 | 0.0405 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concavity | 0.4470 |
| worst area | 0.3577 |
| perimeter error | 0.2231 |
| worst fractal dimension | 0.2057 |
| texture error | 0.1632 |
| fractal dimension error | 0.1628 |
| mean texture | 0.1314 |
| mean perimeter | 0.1310 |

**Mean PSI:** `0.1147`  
**Max PSI:** `0.4470`

_Generated automatically by the DriftWatch daily observatory pipeline._
