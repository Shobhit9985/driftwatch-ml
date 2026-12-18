# Latest DriftWatch Report

**Experiment date:** 2026-12-18

## Drift scenario

- Drift strength: `0.438`
- Scale factor: `0.956`
- Noise ratio: `0.078`
- Mask ratio: `0.020`
- Affected features: perimeter error, compactness error, concavity error, concave points error, worst radius, worst compactness, worst symmetry

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9947 | 0.9982 | 0.9953 | 0.9922 | 0.0649 | 0.0169 |
| 2 | `hist_gradient_boosting` | 0.9749 | 0.9924 | 0.9674 | 0.9547 | 0.1149 | 0.0322 |
| 3 | `random_forest` | 0.9687 | 0.9926 | 0.9585 | 0.9391 | 0.1334 | 0.0368 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| perimeter error | 0.3705 |
| worst symmetry | 0.3298 |
| concavity error | 0.3156 |
| compactness error | 0.2628 |
| worst radius | 0.2539 |
| worst compactness | 0.1964 |
| texture error | 0.1689 |
| worst concavity | 0.1569 |

**Mean PSI:** `0.1253`  
**Max PSI:** `0.3705`

_Generated automatically by the DriftWatch daily observatory pipeline._
