# Post-Fire Vegetation Recovery in the Rocky Mountains

GPHY 571: Data Science for Climate / Sustainability, Montana State University — final project

How do burn severity, terrain, pre-fire vegetation type, and post-fire climate control vegetation
recovery in the decade after wildfire in Rocky Mountain forests, and do those controls predict
recovery on fires a model has never seen?

The notebook tracks annual Landsat Normalized Burn Ratio (NBR) for MTBS wildfires (1990–2014) across
five EPA Level III ecoregions (Southern, Middle, Canadian, and Northern Rockies; Idaho Batholith), from
3 years before to 11 years after each fire. It then tests drivers of recovery with ridge regression,
random forests, and a recovered-by-year-10 classifier, all evaluated by holding out whole fires.

## Contents

| File | What it is |
| --- | --- |
| `gphy571_postfire_recovery_jw.ipynb` | The full analysis, from fire selection to the CMIP6 projection decision |
| `environment.yml` | Conda environment for running the notebook locally |
| `README.md` | This file |

## Workflow

1. **Fire selection.** MTBS wildfire perimeters (5,000–100,000 acres) are assigned to ecoregions, fires
   with more than 10% reburned within 11 years are dropped, and a seeded random queue per ecoregion
   replaces any fire that fails a screen.
2. **Per-fire processing** (cached on Google Drive, resumable):
   - Landsat Collection 2 Level-2 summer (June 15 – September 15) median composites, cloud/shadow/snow
     masked, from Microsoft Planetary Computer via STAC
   - Severity (dNBR, RdNBR), forest mask, and distance to surviving forest
   - Recovery metrics adjusted with an unburned control ring 500–3,000 m outside the perimeter:
     `pct_pre` (NBR in years 9–11 as a fraction of pre-fire), `rate` (NBR slope, years 2–10),
     years to 80% recovery, and `recovered10`
   - Terrain from the Copernicus 30 m DEM
   - Climate: 1991–2020 normals and post-fire (years 1–3) anomalies from TerraClimate (monthly) and
     gridMET (daily), subset on the Climatology Lab THREDDS servers
   - Stratified sample of up to 1,500 pixels per severity class per fire
3. **Vegetation type** from LANDFIRE Biophysical Settings v1.4.0 (Google Earth Engine).
4. **Models**, all scored with leave-fires-out cross-validation (`GroupKFold`):
   - Nested feature sets: terrain → ecoregion → vegetation → summer moisture → all
   - Ridge regression with its penalty tuned by holding out whole fires (`GroupRidge`), and a
     regularized random forest
   - Per-fire R², bias, and Spearman correlation; permutation importance; partial dependence
   - Class-balanced random forest classifier for recovery by year 10 (Youden threshold)
5. **Sensitivity checks**: recovery threshold (70/80/90%), RdNBR vs. dNBR, and control-ring stability.
6. **Projection decision**: a CMIP6 projection is run only if climate improves held-out predictions.

## Running it

### Google Colab (recommended)

1. Open the notebook in Colab.
2. In section 1, check `OUT_DIR` (the Google Drive folder for all outputs) and set `EE_PROJECT` to a
   Google Cloud project registered for Earth Engine.
3. Run the cells in order. The first run downloads and processes imagery for each fire (roughly
   15–30 minutes per fire); everything is cached on Drive, so later runs and restarts resume quickly.
4. Start with a small `FIRES_PER_ECO` to test, then increase it.

### Locally

```bash
conda env create -f environment.yml
conda activate gphy571-postfire
earthengine authenticate
jupyter lab
```

Then, in the Google Drive cell in section 1, delete the two `drive` lines and set `OUT_DIR` to a local
folder.

## Outputs (written to `OUT_DIR`)

- `fires/<event_id>/` — cached composites, climate subsets, sampled pixels, and trajectories per fire
- `candidate_queue.csv` — ranked candidate fires per ecoregion
- `all_fires_sample.csv`, `all_fires_trajectories.csv` — analysis-ready data
- `all_fires_model_results.csv` — held-out R² and RMSE for every model and feature set
- `sensitivity_*.csv` — threshold, severity, and control-ring checks
- `training_climate_range.csv` — climate range seen in training

## Data sources

- MTBS burned area perimeters — USGS and USDA Forest Service, https://www.mtbs.gov
- EPA Level III ecoregions — https://www.epa.gov/eco-research/level-iii-and-iv-ecoregions-continental-united-states
- Landsat Collection 2 Level-2 and Copernicus DEM GLO-30 — Microsoft Planetary Computer,
  https://planetarycomputer.microsoft.com
- TerraClimate — Abatzoglou et al. (2018), https://www.climatologylab.org/terraclimate.html
- gridMET — Abatzoglou (2013), https://www.climatologylab.org/gridmet.html
- LANDFIRE Biophysical Settings v1.4.0 — https://landfire.gov (Earth Engine `LANDFIRE/Vegetation/BPS/v1_4_0`)

## Known limitations

- NBR measures returning green vegetation, not specifically returning trees.
- LANDFIRE Biophysical Settings maps potential, not actual, pre-fire vegetation.
- Climate data are about 4 km, so climate varies little within a fire; climate effects are tested
  across a limited number of fires.
- Post-fire management (salvage logging, seeding, mulching) is not accounted for.
