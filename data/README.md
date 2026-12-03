# Data
Raw data is not stored in this repo (4.55 GB).
Notebook 1 downloads it automatically from the BC Ministry of Environment FTP site:
ftp://ftp.env.gov.bc.ca/pub/outgoing/AIR/AnnualSummary/{2015..2024}/
Files: PM25.csv, TEMP.csv, HUMIDITY.csv, WSPD.csv, WDIR.csv, PRECIP.csv, PRESSURE.csv (one per year).
Licence: Open Government Licence – British Columbia.
In Colab the data is stored in Google Drive: MyDrive/bc_pm25_project/raw/

Parquet files are created by the notebooks and are not stored in the repo:
- parquet/hourly/        Notebook 1 (all hourly data, partitioned PARAM=/YEAR=)
- parquet/hourly_clean/  Notebook 2 (cleaned hourly data, 24 stations)
- parquet/daily/         Notebook 2 (daily values)
- parquet/station_day/   Notebook 2 (modelling table: 87,672 station-days, features + label)