# Latest DriftWatch Report

**Experiment date:** 2026-12-31

## Drift scenario

- Drift strength: `0.249`
- Scale factor: `1.025`
- Noise ratio: `0.055`
- Mask ratio: `0.014`
- Affected features: mean concavity, mean symmetry, compactness error, concavity error, concave points error, worst area

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9843 | 0.9974 | 0.9763 | 0.9735 | 0.0799 | 0.0221 |
| 2 | `hist_gradient_boosting` | 0.9600 | 0.9899 | 0.9434 | 0.9282 | 0.1431 | 0.0463 |
| 3 | `random_forest` | 0.9586 | 0.9905 | 0.9378 | 0.9267 | 0.1458 | 0.0430 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concavity | 0.4386 |
| concave points error | 0.3109 |
| concavity error | 0.3103 |
| compactness error | 0.2472 |
| worst area | 0.1858 |
| texture error | 0.1827 |
| worst concavity | 0.1698 |
| mean symmetry | 0.1605 |

**Mean PSI:** `0.1219`  
**Max PSI:** `0.4386`

_Generated automatically by the DriftWatch daily observatory pipeline._
