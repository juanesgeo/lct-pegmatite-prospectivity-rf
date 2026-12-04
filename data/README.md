# Input data

The input data are not stored in this repository (≈ 50 MB of rasters and vector files). Place them here with this structure:

```
data/
├── AOI.gpkg                      study area (EPSG:4269)
├── Etiquetas_LCT/Etiquetas_LCT.shp   44 LCT occurrences (positives), EPSG:26918
├── Afloramientos.gpkg            SIGÉOM outcrops, layers Compilation_outcrop and Geofiche_outcrop
└── Variables_150m/               19 predictor GeoTIFFs, 150 m, EPSG:26918, NoData = -99999
```

All sources are public: SIGÉOM (MRNF Québec, https://sigeom.mines.gouv.qc.ca) and USGS (doi:10.5066/P970GDD5). `notebooks/01_build_predictor_layers.ipynb` shows how the predictor layers were derived. The data package is available from the author on request.
