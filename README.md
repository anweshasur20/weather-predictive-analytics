# Predictive Analytics Using Historical Data (Excel ETS Forecast)

Forecasting monthly average temperatures (2027) from 36 months of historical weather data (Jan 2024 – Dec 2026) using Microsoft Excel's built-in ETS Forecast Sheet.

## Repository Structure
- `historical_weather_data.csv` — Raw 36-month monthly weather dataset (`Date`, `Avg_Temp_C`, `Humidity_Pct`, `Rainfall_mm`, `Wind_Speed_kmh`)
- `weather_forecasting_model.xlsx` — Workbook containing `Raw_Data` and `Forecast_2027` (forecast table, 95% confidence bounds, statistics, and chart)
- `visuals/` — Screenshots of the forecast chart and raw data overview

## Workflow & Methodology
1. **Data Import & Prep:** Imported the CSV into Excel and renamed the source worksheet to `Raw_Data`.
2. **Forecasting Model:** Used Excel **Data > Forecast Sheet** on `Date` and `Avg_Temp_C` to generate a 12-month forecast through December 2027 with a 95% confidence interval (`Forecast_2027`).
3. **Evaluation:** Reviewed the generated ETS statistics table:
   - **MASE:** `0.37` (below 1.0, outperforming a naive baseline)
   - **SMAPE:** `0.03` (~3% error on monthly temperature)

## Visuals
![Monthly Average Temperature Forecast](visuals/forecast_chart.png)
![Raw Data Overview](visuals/raw_data_overview.png)
