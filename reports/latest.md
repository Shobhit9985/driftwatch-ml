# Latest DriftWatch Report

**Experiment date:** 2026-12-08

## Drift scenario

- Drift strength: `0.257`
- Scale factor: `0.974`
- Noise ratio: `0.056`
- Mask ratio: `0.014`
- Affected features: mean area, mean smoothness, mean concave points, worst smoothness, worst compactness, worst fractal dimension

## Model ranking

| Rank | Model | Robustness | ROC-AUC | F1 | Balanced Acc. | Log Loss | Brier |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `logistic_regression` | 0.9922 | 0.9980 | 0.9907 | 0.9875 | 0.0669 | 0.0172 |
| 2 | `hist_gradient_boosting` | 0.9796 | 0.9930 | 0.9772 | 0.9609 | 0.1131 | 0.0291 |
| 3 | `random_forest` | 0.9612 | 0.9921 | 0.9439 | 0.9251 | 0.1326 | 0.0382 |

## Highest feature drift (PSI)

| Feature | PSI |
|---|---:|
| mean concave points | 0.2382 |
| mean texture | 0.1767 |
| texture error | 0.1373 |
| fractal dimension error | 0.1302 |
| concavity error | 0.1272 |
| mean concavity | 0.1263 |
| perimeter error | 0.1233 |
| worst concavity | 0.1220 |

**Mean PSI:** `0.0935`  
**Max PSI:** `0.2382`

_Generated automatically by the DriftWatch daily observatory pipeline._
