# Latest DriftWatch Report

**Experiment date:** 2027-01-01

## Drift scenario

- Drift strength: `0.235`
- Scale factor: `0.977`
- Noise ratio: `0.053`
- Mask ratio: `0.013`
- Affected features: mean symmetry, area error, worst texture, worst perimeter, worst compactness, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9947 | 0.9981 | 0.9953 | 0.9922 | 0.0633 | 0.0161 |
| 2 | `hist_gradient_boosting` | 0.9806 | 0.9950 | 0.9772 | 0.9609 | 0.0993 | 0.0276 |
| 3 | `random_forest` | 0.9667 | 0.9933 | 0.9537 | 0.9344 | 0.1244 | 0.0359 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| area error | 0.3387 |
| texture error | 0.1775 |
| worst texture | 0.1655 |
| worst perimeter | 0.1303 |
| fractal dimension error | 0.1261 |
| worst concavity | 0.1169 |
| worst concave points | 0.1142 |
| perimeter error | 0.1114 |

**Mean PSI:** `0.0925`  
**Max PSI:** `0.3387`

_Generated automatically by the DriftWatch daily observatory pipeline._
