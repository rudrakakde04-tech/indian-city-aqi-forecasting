# Indian City Air Quality & Seasonal Trends Forecasting

An end-to-end exploratory data analysis (EDA) and machine learning forecasting project examining daily Air Quality Index (AQI) patterns across Indian cities and predicting next-day AQI without time-series data leakage.

## Problem Statement
Air pollution across Indian cities fluctuates sharply by geography and season. This project investigates:
1. How AQI and key pollutants (`PM2.5`, `PM10`) vary across major Indian cities and meteorological seasons (`Winter`, `Summer`, `Monsoon`, `Post-Monsoon`).
2. Whether lag-based regression models (`Ridge` and `Random Forest`) outperform a persistence baseline (`tomorrow's AQI = today's AQI`) when evaluated on a strict chronological split.

## Dataset
- **Source:** [Air Quality Data in India (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) (`city_day.csv`), compiled from India's Central Pollution Control Board (CPCB).
- **Scope:** Daily pollutant readings (`PM2.5`, `PM10`, `NO`, `NO2`, `NOx`, `NH3`, `CO`, `SO2`, `O3`, `Benzene`, `Toluene`, `Xylene`) and `AQI` across 26 Indian cities.
- **Data Cleaning:** Parsed `Date` timestamps, sorted chronologically by city, filtered out rows missing target `AQI` values, and imputed missing lag features strictly inside the training pipeline.

## Methodology
1. **Seasonal Feature Mapping:** Grouped calendar months into Indian meteorological seasons:
   - **Winter:** December–February
   - **Summer:** March–May
   - **Monsoon:** June–September
   - **Post-Monsoon:** October–November
2. **Leak-Free Time-Series Features:** Created past-only features per city using `.shift(1)`:
   - `AQI_lag1`, `AQI_lag7`, `AQI_roll7` (7-day rolling mean)
   - `PM25_lag1`, `PM10_lag1`
   - Calendar indicators (`Month`, `DayOfWeek`, `Season`, `City`)
3. **Chronological Train/Test Split:** Trained on historical dates before `2019-07-01` and evaluated on unseen future dates from `2019-07-01` onward.
4. **Benchmarking:** Compared **Ridge Regression** and **Random Forest Regressor** against a **Persistence Baseline** using **MAE**, **RMSE**, and **R²**.

## Model Results (Test Set)

| Model | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: |
| Persistence Baseline (`AQI_lag1`) | [e.g., 21.45] | [e.g., 35.12] | [e.g., 0.8420] |
| Ridge Regression | [Your MAE] | [Your RMSE] | [Your R²] |
| Random Forest Regressor | [Your MAE] | [Your RMSE] | [Your R²] |

## Key Findings
- **Seasonal Cycle:** AQI drops noticeably during the **Monsoon** season due to rainfall washout and rises sharply during **Post-Monsoon** and **Winter**, particularly in northern cities such as Delhi.
- **Top Predictive Features:** Previous-day AQI (`AQI_lag1`), 7-day rolling AQI (`AQI_roll7`), and lagged particulate matter (`PM25_lag1`, `PM10_lag1`) carry the strongest predictive weight.
- **Baseline Comparison:** [Briefly note how your Ridge/Random Forest MAE and RMSE compared against the Persistence Baseline.]

## Limitations & Future Improvements
- **Sensor Gaps:** Several cities have incomplete multi-year coverage or missing pollutant columns on specific dates.
- **External Weather Drivers:** Incorporating meteorological variables (wind speed, temperature, humidity, rainfall) would help capture sudden inversion or dispersion events that lag features alone miss.

## Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Environment:** Google Colab

## How to Run
1. Clone this repository or download the `.ipynb` notebook.
2. Download `city_day.csv` from Kaggle and place it in your working directory (or mount Google Drive in Colab).
3. Open the notebook in **Google Colab** or **VS Code** and run all cells from top to bottom.
