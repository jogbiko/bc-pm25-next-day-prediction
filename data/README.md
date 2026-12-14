# Data

The data are **not stored in this repository** (4.55 GB of raw CSV, plus generated Parquet files).
Notebook 01 downloads them automatically.

## Source
B.C. Ministry of Environment, *Air quality and climate monitoring: Verified hourly air quality and meteorological data*
(Open Government Licence – British Columbia).

`ftp://ftp.env.gov.bc.ca/pub/outgoing/AIR/AnnualSummary/{2015..2024}/`

Files used (one per parameter per year, 70 files in total):
`PM25.csv`, `TEMP.csv`, `HUMIDITY.csv`, `WSPD.csv`, `WDIR.csv`, `PRECIP.csv`, `PRESSURE.csv`, plus `stations.csv`
(station coordinates). Each file has one row per station-hour and 14 columns
(DATE_PST, DATE, TIME, STATION_NAME, STATION_NAME_FULL, EMS_ID, NAPS_ID, RAW_VALUE, ROUNDED_VALUE, UNIT,
INSTRUMENT, PARAMETER, OWNER, REGION).

## Where the notebooks store data (Google Colab)
`https://drive.google.com/drive/folders/19gr8KnP_pbBp91i3f2_GN1siAnXAT3Zc?usp=sharing`

| Folder | Created by | Contents |
|---|---|---|
| `raw/` | Notebook 01 | downloaded CSV files |
| `parquet/hourly/` | Notebook 01 | all hourly data as Parquet, partitioned by PARAM and YEAR (25.8 M rows) |
| `parquet/hourly_clean/` | Notebook 02 | cleaned hourly data for the 24 stations |
| `parquet/daily/` | Notebook 02 | daily values |
| `parquet/station_day/` | Notebook 02 | modelling table: 87,672 station-days, 24 features + next-day label |
| `models/` | Notebook 03 | saved Spark MLlib pipelines (random forest, logistic regression) |

