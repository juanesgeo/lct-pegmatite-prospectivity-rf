# Modelo de prospectividad para pegmatitas LCT – Abitibi central (Québec)

Archivos para reproducir el **mapa de prospectividad** de pegmatitas LCT (Li–Cs–Ta) del trabajo de grado. Se usa un modelo Random Forest con **negativos mixtos en afloramientos** y validación espacial por bloques.

Autor: Juan Esteban Pérez Cardozo · 2026

## Contenido

```
Entrega_Modelo_RF_LCT/
├── README.md
├── requirements.txt
├── Modelo_RF_LCT_mixto_afloramientos.ipynb   ← cuaderno principal (de las variables al mapa)
├── datos/
│   ├── AOI.gpkg                    área de estudio (EPSG:4269)
│   ├── Etiquetas_LCT/              44 ocurrencias LCT (positivos), EPSG:26918
│   ├── Afloramientos.gpkg          afloramientos SIGÉOM (capas Compilation_outcrop y Geofiche_outcrop), solo los campos usados
│   └── Variables_150m/             19 variables predictoras, GeoTIFF de 150 m, EPSG:26918, NoData = −99999
├── preparacion/
│   └── Procesamiento_capas_derivadas.ipynb    referencia: cómo se construyeron las variables a partir de SIGÉOM y el USGS
└── resultados/                     se llena al ejecutar el cuaderno
```

## Cómo ejecutarlo

1. Instala las dependencias: `pip install -r requirements.txt`.
2. Abre `Modelo_RF_LCT_mixto_afloramientos.ipynb` **desde esta carpeta**. Las rutas son relativas; también puedes definir la variable de entorno `LCT_ENTREGA` con la ruta de la carpeta.
3. Ejecuta todas las celdas en orden. Tarda unos 10 minutos (50 modelos de validación y 10 finales).

## Método

| Paso | Detalle |
|---|---|
| Celda | 150 m (2 × 2 celdas de 75 m, alineadas con la magnetometría SIGÉOM) |
| Positivos | 44 ocurrencias LCT de SIGÉOM. Las ocurrencias a < 100 m entre sí se unieron en una sola etiqueta |
| Negativos | 10 conjuntos de 44 celdas con **afloramientos visitados** sin pegmatita/aplita (`I1G`) ni minerales indicadores LCT (SO, LP, HK, PT, AY, PU, TN, CT, NB, BL). En cada conjunto, 22 negativos están a 2–15 km de las etiquetas y 22 a > 15 km |
| Modelo | `RandomForestClassifier(n_estimators=500, max_features="sqrt")` |
| Validación | Bloques espaciales de 10 km, `StratifiedGroupKFold` con 5 particiones, para cada uno de los 10 conjuntos |
| Métricas | AUC; tasa de predicción (% de etiquetas de prueba en el x % más favorable del AOI y del entorno del distrito); importancia por permutación |
| Mapa | Promedio de 10 modelos finales; incertidumbre = desviación estándar |

### Variables predictoras (19)

| Componente | Variables |
|---|---|
| Fuente y fertilidad | `DIST_PERAL` (distancia a intrusiones peraluminosas), `VAL_KRB_LOG10`, `VAL_NBTA_LOG10` (K/Rb y Nb/Ta del granitoide más cercano), `DIST_GRANITOIDES` |
| Evolución magmática y contraste | `VAL_LI_LOG10`, `VAL_CS_LOG10`, `VAL_RB_LOG10`, `VAL_TA_LOG10`, `VAL_Y_LOG10`, `VAL_LA_LOG10` (roca más cercana, sin pegmatitas), `DIST_GEOQ` |
| Emplazamiento | `DIST_FALLAS`, `DIST_CIZALLAS`, `Mag_TMI`, `Mag_1DV_SIGEOM`, `Grav_Bouguer` |
| Roca hospedante | `DIST_FELSIC`, `DIST_METASED`, `DIST_MAF_UM` |

Unidades: distancias en m; geoquímica en log10 (ppm o cociente); magnetometría en nT y nT/m; gravimetría en mGal.

## Resultados que genera (`resultados/`)

| Archivo | Contenido |
|---|---|
| `Mapa_prospectividad_RF_mixto_afloramientos.tif` | Favorabilidad de 0 a 1 (promedio de 10 modelos) |
| `Mapa_incertidumbre_RF_mixto_afloramientos.tif` | Desviación estándar entre los 10 modelos |
| `Mapa_percentil_area_RF_mixto_afloramientos.tif` | Percentil de área de la favorabilidad (≥ 95 = 5 % más favorable), para clasificar zonas |
| `tabla_entrenamiento.csv` | Positivos y negativos de los 10 conjuntos, con sus 19 variables |
| `metricas_cv.csv`, `tasa_prediccion.csv`, `importancia_permutacion.csv` | Resultados por partición |
| `resumen_tasa_prediccion.csv`, `resumen_importancia.csv` | Resúmenes |

**Resultados de referencia**, obtenidos con estos mismos datos y parámetros:

| Métrica | Valor |
|---|---|
| AUC (validación espacial) | 0.991 ± 0.023 |
| Etiquetas de prueba en el 10 % más favorable del AOI | 99.5 % |
| Etiquetas de prueba en el 10 % más favorable del entorno del distrito (≤ 15 km) | 72 % (rango entre conjuntos: 68–77 %) |
| Variables más importantes | `DIST_PERAL`, `VAL_CS_LOG10`, `DIST_CIZALLAS` |

## Limitaciones

- **Concentración de las etiquetas:** las 44 están en un solo distrito (Lacorne – La Motte – Preissac). Las zonas favorables fuera de él son **blancos por extrapolación**, no predicciones validadas.
- **La favorabilidad es un puntaje relativo** (el modelo se entrena con proporción 1:1), no una probabilidad de depósito.
- **Sesgo de los afloramientos:** se concentran donde hay roca expuesta y acceso.
- **Escalas de los datos de origen:** la geoquímica y la gravimetría tienen resolución real de kilómetros. Las variables geoquímicas se construyeron por vecino más próximo, por eso tienen forma de polígonos de Thiessen.

## Fuentes de datos

- **SIGÉOM** (Ministère des Ressources naturelles et des Forêts, Québec): geología, fallas, ocurrencias metálicas y no metálicas, litogeoquímica, afloramientos (*Compilation* y *Géofiche*) y magnetometría. Versiones 2026-04-16, 2026-05-08 y 2026-09-19.
- **USGS:** anomalía de Bouguer, McCafferty et al. (2023), doi:10.5066/P970GDD5.
