## Project Overview
This project builds a small analytics pipeline in DuckDB and analyzes whether NYC air-quality-related 311 complaint counts are associated with daily PM2.5 levels and weather conditions. Three hourly datasets (311 service requests, PM2.5 air quality, and weather) are ingested, cleaned, aggregated to daily level, and integrated into one fact table: `fact_daily_city`. The analysis notebook then explores trends, correlations, day-of-week/seasonality patterns, and lag effects.

## Research Questions
1. Does higher daily PM2.5 correspond to higher daily counts of air-quality-related NYC 311 complaints?
2. Which weather variables (temperature, wind speed, precipitation) are most associated with increases in complaint volume?
3. Are there day-of-week or seasonal patterns in these complaint counts?
4. Do PM2.5 spikes lead complaint spikes with a 1 to 2 day lag?

## Data Sources
- NYC 311 Service Requests (NYC Open Data)  
  Complaint scope filtered to: **Air Quality**, **Odor**, **Smoke**
- Hourly PM2.5 (NYC Department of Health archive; monthly CSVs)
- Hourly Weather (Open-Meteo Archive API) for NYC coordinates

## Repository Structure (key folders)
- `duckdb/`
  - `nyc_project.duckdb` (DuckDB database file created by the ingest notebook)
- `src/phase1_ingest/`
  - `phase1_ingest.ipynb` (ingestion + staging + aggregation pipeline)
- `src/phase2_analysis/`
  - `analysis.ipynb` (EDA + plots + hypothesis tests + research question answers)
- `outputs/`
  - `tables/` (CSV outputs from analysis and QA checks)
  - `figures/` (PNG plots from analysis)
- `docs/`
  - `data_dictionary.md`

## How to Run

### 1) Create environment and install dependencies
```bash
pip install -r requirements.txt
