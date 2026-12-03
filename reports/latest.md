# Latest DriftWatch Report

**Experiment date:** 2026-12-03

## Drift scenario

- Drift strength: `0.225`
- Scale factor: `0.978`
- Noise ratio: `0.052`
- Mask ratio: `0.013`
- Affected features: mean texture, mean concavity, smoothness error, compactness error, worst texture, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9924 | 0.9982 | 0.9907 | 0.9875 | 0.0639 | 0.0163 |
| 2 | `hist_gradient_boosting` | 0.9780 | 0.9949 | 0.9725 | 0.9563 | 0.0957 | 0.0293 |
| 3 | `random_forest` | 0.9690 | 0.9928 | 0.9585 | 0.9391 | 0.1257 | 0.0353 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| texture error | 0.1978 |
| worst symmetry | 0.1852 |
| mean texture | 0.1568 |
| worst texture | 0.1501 |
| worst concavity | 0.1268 |
| area error | 0.1209 |
| mean concavity | 0.1188 |
| worst fractal dimension | 0.1184 |

**Mean PSI:** `0.0851`  
**Max PSI:** `0.1978`

_Generated automatically by the DriftWatch daily observatory pipeline._
