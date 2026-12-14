# Predicting Next-Day Elevated PM2.5 at BC Monitoring Stations

A scalable, Spark-based analysis of 10 years (2015–2024) of British Columbia verified hourly air-quality and weather data.
We predict whether the next day's mean PM2.5 at a monitoring station will be **≥ 25 µg/m³** (B.C.'s 24-hour air quality
objective), and compare Apache Spark with pandas/scikit-learn as data volume grows.

**Course:** Big Data Analytics · **Instructor:** Dr Salma Noor · **Theme:** Air Quality and Pollution
**Team:** Wai Zin Mon, Joy Ogbiko

---

## Research questions
| | Question | Notebook |
|---|---|---|
| **E1 (main)** | Can daily features from hourly weather and recent PM2.5 predict a next-day elevated PM2.5 day better than persistence and climatology? | 03 |
| **E2 (supporting)** | Which variables matter most, and does skill differ between May–Oct (wildfire season) and Nov–Apr? | 03 |
| **E3 (performance)** | How do run time, speed-up and memory of Spark (1 vs 2 cores) compare with pandas/scikit-learn as data grow? | 04 |

## Results at a glance
| | Result |
|---|---|
| **Data** | 70 CSV files, 4.55 GB → 25.8 M hourly rows → 87,672 station-days at 24 stations; 2.4% of days elevated |
| **E1** | Logistic regression ties persistence overall (test F1 0.596 vs 0.590; PR-AUC ≈ 0.6 vs 0.03 chance). On **episode starts** (not elevated today, elevated tomorrow), persistence scores 0 by design while the random forest catches **28%** (F1 0.296) |
| **E2** | Recent PM2.5 dominates (PR-AUC drop ≈ 0.5 when shuffled); each weather group ≤ 0.03. Winter (Nov–Apr) episodes are much harder to predict (F1 ≈ 0.2–0.27 vs ≈ 0.6 in May–Oct) |
| **E3** | All engines scale linearly; pandas is 8–9× faster at 25 M rows; 2 cores give only 1.08–1.20× (the Colab VM has 1 physical core); pandas memory would reach the 13.6 GB RAM at ≈ 64 M rows, while Spark stays within its heap by spilling to disk |

---

## Repository layout
```
notebooks/
  01_data_acquisition_and_inventory.ipynb   download, CSV → Parquet (Spark), quality checks, station inventory
  02_cleaning_and_features.ipynb            station pairing, cleaning, daily values, features + next-day label
  03_models_e1_e2.ipynb                     persistence, climatology, logistic regression, random forest; E1, E2
  04_e3_scaling.ipynb                       E3: Spark 1 core vs 2 cores vs pandas at 25/50/75/100% of data
  05_demo_episode_replay.ipynb              demo: saved models replay a real 2023–2024 episode day by day
  06_live_forecast.ipynb                    optional extension: forecast tomorrow from BC's live (unverified) feed
results/        CSV tables produced by the notebooks
figures/        PNG charts produced by the notebooks
data/           placeholders only — data are downloaded by Notebook 01 (see data/README.md)
requirements.txt
```

## How to run (Google Colab, free CPU tier — no GPU needed)
1. Open each notebook in Colab (**File → Upload notebook**) and run them **in order 01 → 05** with **Runtime → Run all**.
2. Allow Google Drive access when asked. All outputs are written to `MyDrive/bc_pm25_project/`
   (`raw/`, `parquet/`, `results/`, `figures/`, `models/`).
3. The first cell checks PySpark. If it installs PySpark 4.0, click **Runtime → Restart session**, then **Run all** again.

| Notebook | Approx. time | Main outputs |
|---|---|---|
| 01 | ~15 min + download | `parquet/hourly/`, `station_inventory.csv`, `pm25_instrument_overlap.csv`, coverage chart |
| 02 | ~5 min | `final_stations.csv`, `weather_pairs.csv`, `cleaning_log.csv`, `parquet/station_day/` |
| 03 | ~20 min | `e1_metrics_test.csv`, `e1_metrics_onset_days.csv`, `e2_*.csv`, `test_predictions.csv`, saved models |
| 04 | ~90 min (resumable) | `e3_runs.csv`, `e3_scaling_summary.csv`, `e3_scaling.png` |
| 05 | ~2 min | episode replay table, `demo_episode_replay.png` |
| 06 *(optional)* | ~5 min | `live_forecast_<date>.csv` — run late in the evening so today has ≥ 20 hours of data |

- Notebook 04 saves every run immediately; if Colab disconnects, run all cells again and finished runs are skipped.
  Do not re-run its data-preparation cell and benchmark cell unless you want to repeat the 36 timed runs.
- Each notebook ends with a **checkpoint summary** of its key numbers, to confirm a run completed correctly.

### Running locally instead
Requires Python 3.10+ and **Java 17 or newer**.
```bash
pip install -r requirements.txt
jupyter notebook
```
Outside Colab, outputs are written to `./bc_pm25_project/` instead of Google Drive.

---

## Method in brief
- **Stations:** 52 stations had ≥ 75% valid PM2.5 days; 13 also measure weather on site, and 11 more borrow each missing
  weather parameter from the nearest station within 25 km → **24 stations**.
- **Cleaning (Spark):** range checks; one PM2.5 value per station-hour where instruments overlapped
  (T640 > SHARP > BAM > TEOM; 158,162 duplicate rows removed); gaps ≤ 3 h filled; a valid day needs ≥ 18 hours.
- **Features (24):** PM2.5 history (mean, max, 1–3-day lags, 3- and 7-day means, change), temperature, humidity, wind,
  calendar and location — all known by the end of day *d*. **Label:** mean PM2.5 on day *d*+1 ≥ 25 µg/m³.
- **Split by year:** train 2015–2021, validation 2022 (settings and decision cut-offs), test 2023–2024 (used once).
- **Models (Spark MLlib):** random forest and logistic regression with class weighting (41.7×), compared with persistence
  and climatology; 95% bootstrap intervals (1,000 resamples).

## Report figures and where they come from
| Report figure | Produced by |
|---|---|
| Figure 1 — elevated days by year | Notebook 02 (`fig1_elevated_by_year.png`) |
| Figure 2 — F1, all test days vs episode starts | Notebook 03 (`fig2_e1_f1.png`) |
| Figure 3 — permutation importance by season | Notebook 03 (`fig3_e2_importance.png`) |
| Figure 4 — run time and peak memory vs data size | Notebook 04 (`fig4_e3_scaling.png`) |

## Verification
- All three E3 engines produce **identical row counts** at every stage (Notebook 04).
- Notebook 05 reloads the saved models and reproduces **all 16,261 test predictions** of Notebook 03
  (largest difference 1.1 × 10⁻¹⁶, i.e. floating-point rounding).
- Data samples in E3 use a fixed seed, so re-running gives identical station-years and row counts.

## Limitations
Metro Vancouver is not covered (no weather data within 25 km in the BC files); 11 stations use borrowed weather;
80% of elevated test days come from the 2023 wildfire season and winter has only 57 test events; E3 ran on one physical
core, and the pandas memory limit is a straight-line extrapolation.

---

## Data
B.C. Ministry of Environment, *Air quality and climate monitoring: Verified hourly air quality and meteorological data*,
Open Government Licence – British Columbia. Files: `ftp://ftp.env.gov.bc.ca/pub/outgoing/AIR/AnnualSummary/{year}/`.
Raw data (4.55 GB) and Parquet files are **not** stored in this repository; Notebook 01 downloads them.


