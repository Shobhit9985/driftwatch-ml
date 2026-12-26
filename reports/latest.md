# Latest DriftWatch Report

**Experiment date:** 2026-12-26

## Drift scenario

- Drift strength: `0.442`
- Scale factor: `0.956`
- Noise ratio: `0.078`
- Mask ratio: `0.020`
- Affected features: mean perimeter, mean compactness, concave points error, worst texture, worst area, worst smoothness, worst compactness

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9826 | 0.9978 | 0.9772 | 0.9609 | 0.0690 | 0.0191 |
| 2 | `random_forest` | 0.9700 | 0.9927 | 0.9640 | 0.9375 | 0.1351 | 0.0380 |
| 3 | `hist_gradient_boosting` | 0.9681 | 0.9890 | 0.9640 | 0.9375 | 0.1879 | 0.0421 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| worst area | 0.4641 |
| worst texture | 0.2652 |
| worst compactness | 0.2045 |
| mean compactness | 0.1969 |
| mean perimeter | 0.1969 |
| worst smoothness | 0.1830 |
| texture error | 0.1548 |
| mean texture | 0.1445 |

**Mean PSI:** `0.1208`  
**Max PSI:** `0.4641`

_Generated automatically by the DriftWatch daily observatory pipeline._
