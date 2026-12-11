# 🛰️ OBSCURA: Multi-Target Atmospheric Pollution Prediction via Sentinel-2 & Physics-Informed ML

[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/misterpeeennys)
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Models](https://img.shields.io/badge/Ensemble-LightGBM%20%7C%20CatBoost%20%7C%20XGBoost-success)
![Private Score](https://img.shields.io/badge/Private%20MCRMSE-0.90958-brightgreen)

**Author:** Andris Klyovs (`bucefall`) --- **Kaggle:** [kaggle.com/misterpeeennys](https://www.kaggle.com/misterpeeennys) --- **Hackathon Rank:** 53 / 88 (`0.90958` Private MCRMSE, `+0.254` shake-up from Public LB)

---

### 🏗️ System & Pipeline Architecture 😈

```mermaid
flowchart LR
    A[🛰️ Sentinel-2 14 Bands<br/>+ ERA5-Land Weather] --> B[(🗄️ ObscuraDB<br/>SQLite WAL + DQ Gates)]
    B --> C[☁️ Cloud Masking<br/>CLDPRB & SCL]
    B --> D[🔥 Spatial SWIR Contrasts<br/>64x64 Core vs Ring]
    B --> E[🧭 Physics Encoding<br/>Wind Vectors u,v + Stagnation]
    C & D & E --> F[🛡️ 7-Fold GroupKFold<br/>Grouped by site_key]
    F --> G[🌲 LightGBM + CatBoost + XGBoost<br/>RMSE & Huber Loss]
    G --> H[⚖️ SciPy SLSQP Blend<br/>Private MCRMSE: 0.90958]
```
---

### 📊 Validation & Feature Importance Diagnostics

![Validation & Model Comparison](images/obscura_graphs_iu.png)

![Feature Importance & Plume Analysis](images/obscura_images_iu.png)

---

### Project Overview & Engineering Architecture
In this research pipeline for the **OBSCURA Hackathon**, we predict five atmospheric enhancement targets (`t_ch4`, `t_no2`, `t_co`, `t_aai`, `t_firms`) over unseen industrial facilities using 14-band Sentinel-2 satellite imagery and ERA5-Land meteorological/terrain features.

### Architecture & Techniques Used in This Work

1. **Production-Grade Data Engineering (`ObscuraDB`):** Built an end-to-end ETL pipeline backed by **SQLite (WAL mode for concurrent multi-process access)** with context-managed transactions, JSON adapters, and automated Data Quality (DQ) gates to store clean feature tables and track cross-validation experiment runs.

2. **Cloud-Masked & Spatial Feature Engineering:** Using the `CLDPRB` cloud probability layer and `SCL` scene classification map, we filter out clouds and shadows and compute **center-vs-background spatial contrasts** (`64x64` facility core vs. surrounding ring) across short-wave infrared channels (`B11`, `B12`) to isolate industrial flares and gas plumes.

3. **Injective Cyclical & Vector Physics Encoding:** To prevent topological discontinuity at $0^\circ / 360^\circ$ and preserve injectivity, wind direction is embedded onto the unit circle $S^1$ via $(\cos\theta, \sin\theta)$ and scaled by wind speed into physical zonal/meridional wind vectors $(u, v)$, alongside an atmospheric stagnation index and `KMeans` terrain regime clustering.

4. **Vectorized Processing & Leak-Free Validation:** All image masking and tabular transformations use vectorized NumPy/Pandas operations. Models are evaluated strictly via **7-Fold `GroupKFold` grouped by `site_key`** (`0.88569` CV MCRMSE) to prevent spatial data leakage.

5. **Multi-Model Ensemble & Dual-Objective Optimization:** Combines diverse GBDT families (**CatBoost + LightGBM + XGBoost**) trained under both **RMSE** and **Huber** loss functions, blended via `SciPy` (`SLSQP`) out-of-fold weight optimization to capture cross-gas physical patterns and suppress extreme emission outliers.

---

### Repository Contents
**!** `obscura_solution.ipynb` — Full reproducible Kaggle research & modeling notebook (Version 8, Private Score `0.90958`).

**!** `OBSCURA_Report_bucefall.pdf` — Rendered technical writeup and validation summary.

### I hope You will be interested and thank You for the feedback. I hope You enjoy! 😈