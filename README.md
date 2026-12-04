# LCT pegmatite prospectivity with Random Forest — central Abitibi, Québec

Machine-learning mineral prospectivity model for **lithium–cesium–tantalum (LCT) pegmatites** in central Abitibi, Québec. It uses a Random Forest trained on 44 known LCT occurrences, with **negatives taken from real geologist-visited outcrops** and **spatial block cross-validation**.

Undergraduate thesis (GIS) · Juan Esteban Pérez Cardozo · 2026

![Prospectivity map](figures/prospectivity_map.png)

## Key results

| Metric | Value |
|---|---|
| AUC, spatial block CV (10 km blocks, 50 rounds) | **0.993 ± 0.013** |
| Held-out occurrences in the top 10 % of the study area | **100 %** (5 %: 98 %) |
| Held-out occurrences in the top 10 % of the district surroundings (≤ 15 km) | **72 %** (range 66–75 % across negative sets) |
| Most important predictors | Distance to peraluminous intrusions, distance to shear zones, Cs in rock |

<p float="left">
  <img src="figures/prediction_rate.png" width="49%">
  <img src="figures/permutation_importance.png" width="49%">
</p>

The "district surroundings" test is the hard one: it only compares cells within 15 km of the known occurrences, so the model cannot score well just by separating the district from the rest of the region.

## Approach

**Mineral-system predictors.** 19 layers on a 150 m grid (NAD83 / UTM 18N), grouped by the process they stand for:

| Process | Layers |
|---|---|
| Source and fertility | Distance to peraluminous intrusions, K/Rb and Nb/Ta of granitoids, distance to granitoid samples |
| Magmatic evolution | Li, Cs, Rb, Ta, Y, La in rock (log10), distance to rock samples |
| Emplacement | Distance to faults and to shear zones, total magnetic field, magnetic first vertical derivative, Bouguer gravity |
| Host rock | Distance to felsic intrusions, metasedimentary units and mafic–ultramafic units |

Mapped pegmatites and pegmatite samples are **kept out of every predictor**, so the model cannot just "find" pegmatites that are already on the map.

**Labels.** 44 LCT occurrences from SIGÉOM (records less than 100 m apart merged into one label).

**Negatives.** Not random cells. The region has thousands of outcrops described by geologists, so negatives are outcrops with no pegmatite/aplite and no LCT indicator minerals, more than 2 km from any label. Ten sets of 44 negatives (1:1): half at 2–15 km from a label (district contrast) and half beyond 15 km (regional contrast).

**Model and validation.** `RandomForestClassifier(n_estimators=500, max_features="sqrt")`. Spatial cross-validation with 10 km blocks (`StratifiedGroupKFold`, 5 folds × 10 negative sets), so a held-out occurrence never has a neighbour in training. Metrics: AUC, prediction-rate curves and permutation importance. The final map is the mean of 10 models; their standard deviation is the uncertainty map.

## Repository layout

```
├── notebooks/
│   ├── 01_build_predictor_layers.ipynb   how the 19 layers were built from SIGÉOM and USGS data (reference)
│   └── 02_random_forest_model.ipynb      labels, negatives, spatial CV, importance and final map
├── results/        CV metrics, prediction rate, permutation importance and training table (CSV)
├── figures/        figures shown in this README
├── data/           input data go here (not versioned, see data/README.md)
├── docs/README_es.md   original Spanish documentation
└── requirements.txt
```

## How to run

1. `pip install -r requirements.txt` (tested with Python 3.10).
2. Put the input data in `data/` as described in [data/README.md](data/README.md).
3. Open `notebooks/02_random_forest_model.ipynb` and run all cells (about 10–15 min on a laptop). Outputs are written to `results/`.

## Limitations

- All 44 labels are in one district (Lacorne – La Motte – Preissac), so favourable areas far from it are extrapolations, not validated predictions.
- Favourability is a relative score (1:1 training), not a deposit probability.
- Outcrop negatives are biased toward exposed and accessible ground.
- Geochemistry and gravity have a real resolution of kilometres. In this version geochemical layers take the value of the nearest sample.

## Data sources

- **SIGÉOM**, Ministère des Ressources naturelles et des Forêts du Québec: geology, faults, metallic and non-metallic occurrences, rock geochemistry, outcrops (Compilation and Géofiche), magnetics.
- **USGS**: Bouguer gravity anomaly, McCafferty et al. (2023), doi:10.5066/P970GDD5.

## Author

Juan Esteban Pérez Cardozo — Geologist & GIS specialist · [juangeospatial.com](https://juangeospatial.com)
