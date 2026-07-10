# AirGuard AQI Project

AirGuard is a Streamlit-based air quality intelligence project for Indian cities. It combines historical AQI data, feature engineering, and trained machine learning models to forecast AQI, classify air quality, and show simple trend-based insights.

## Project Overview

This repository contains:

- raw and processed AQI datasets
- trained regression and classification model files
- notebook-based data preparation and model training work
- a Streamlit app for forecasting and visualizing AQI
- helper code for inference and category mapping

The app lets a user:

- choose a city and a date
- see the predicted AQI value
- see the air quality category for that AQI
- view a 7-day forecast
- view a 30-day historical trend
- compare the most polluted cities by average AQI

## Models We Used

The notebooks in this project show that I tried multiple models before settling on the forecasting setup used in the app.

### Regression Models

- `LinearRegression` as a simple baseline model.
- `RandomForestRegressor` for a stronger nonlinear regression approach.
- `GradientBoostingRegressor` for comparison with boosting-based learning.

### Forecasting Model Used In The App

The current Streamlit app uses the saved time-series regression model in `models/aqi_regressionTimeSeries_model.pkl`. That model works with the engineered time features and lag-based inputs created for the newer dataset.

### Classification Work

The project also includes AQI classification work, stored in `models/aqi_classification_model.pkl`, for predicting AQI categories from the prepared data.

## Data History

The project was built in two stages:

1. First, I used the earlier AQI dataset that covers 2015 to 2020.
2. After that, I moved to the newer dataset in `zNewProject`, which extends the timeline into the most recent years and is used for the current app workflow.

### Earlier Dataset: 2015 to 2020

The older dataset was richer in pollutant measurements and had direct values for multiple air-quality components. Its columns included:

- `PM2.5`
- `PM10`
- `NO`
- `NO2`
- `NOx`
- `NH3`
- `CO`
- `SO2`
- `O3`
- `Benzene`
- `Toluene`
- `Xylene`

It also included AQI and AQI bucket information, which made it suitable for exploratory analysis, direct regression experiments, and AQI classification work using the pollutant values as features.

### New Dataset: zNewProject

The newer dataset is more compact and does not provide the same complete pollutant readings for every row. Instead, it focuses on fields such as city, state, date, monitoring stations, AQI value, and the prominent pollutant label.

Because the newer data does not consistently include all pollutant measurements like `NO2`, `PM2.5`, and the other raw pollutant columns, we changed the modeling approach to a time-series style workflow.

For the current app and model, we used:

- `area` and `state` encoding
- dominant pollutant extraction from `prominent_pollutants`
- `number_of_monitoring_stations`
- calendar features such as year, month, day, and day of week
- lag features such as `aqi_lag1`
- rolling averages such as `aqi_3day_avg` and `aqi_7day_avg`

This gave the model enough historical context to forecast AQI even when the full pollutant vector was not available in the newer dataset.

In the current project folder, the main data files are:

- `data/raw/aqi_data.csv` for the raw source data
- `data/processed/cleaned_data.csv` for the cleaned dataset used by the app
- `data/processed/final_feature_data.csv` for the engineered feature set

## Repository Structure

```text
zNewProject/
	README.md
	requirements.txt
	app/
		Streamlit_App.py
		predict.py
		utils.py
	data/
		raw/
			aqi_data.csv
		processed/
			cleaned_data.csv
			final_feature_data.csv
	models/
		aqi_regression_model.pkl
		aqi_regressionTimeSeries_model.pkl
		aqi_classification_model.pkl
		area_encoder.pkl
		state_encoder.pkl
		pollutant_encoder.pkl
	notebooks/
		01_Data_Preprocessing.ipynb
		02_Exploratory_Data_Analysis.ipynb
		03_Feature_Engineering.ipynb
		04_AQI_Regression_Model.ipynb
		04.5_RegressionModel.ipynb
		05_AQI_Classification_Model.ipynb
		06_Model_Evaluation.ipynb
```

## Main App Files

- `app/Streamlit_App.py` loads the cleaned dataset, builds the UI, and shows the forecast and charts.
- `app/predict.py` loads the saved model and encoders, then returns AQI predictions and AQI category labels.
- `app/utils.py` is a helper module for model-related utilities.

## Models

The `models` folder includes the saved artifacts used by the app:

- `aqi_regressionTimeSeries_model.pkl` for the current forecasting workflow
- `aqi_regression_model.pkl` for regression experiments
- `aqi_classification_model.pkl` for AQI class prediction work
- `area_encoder.pkl`, `state_encoder.pkl`, and `pollutant_encoder.pkl` for categorical encoding

## Data Columns

The raw AQI file includes fields such as:

- `date`
- `state`
- `area`
- `number_of_monitoring_stations`
- `prominent_pollutants`
- `aqi_value`
- `air_quality_status`
- `unit`
- `note`

## How The App Works

1. The app reads `data/processed/cleaned_data.csv`.
2. The user selects a city and date in the Streamlit interface.
3. `predict.py` uses the stored model and encoders to forecast AQI.
4. If the selected date is already present in the historical data, the app returns that AQI value directly.
5. If the date is in the future, the app rolls forward using lag values and moving averages to generate a forecast.
6. The app converts the AQI value into a category such as Good, Satisfactory, Moderate, Poor, Very Poor, or Severe.
7. The app also builds a short future forecast, a recent historical trend, and a city ranking table.

## Setup And Run

### 1. Open the project folder

```powershell
Set-Location "c:\Users\suraj\OneDrive\Documents\AQI_project\zNewProject"
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once first:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 4. Install dependencies

```powershell
pip install -r requirements.txt
```

### 5. Run the Streamlit app

The app uses relative paths, so run it from the `app` folder.

```powershell
Set-Location app
streamlit run Streamlit_App.py
```

### 6. Run the prediction script optionally

```powershell
Set-Location app
python predict.py
```

### 7. Stop the app

Press `Ctrl + C` in the terminal, then deactivate the environment:

```powershell
deactivate
```

## Notes

- The Streamlit app expects the saved model files to remain in `models/`.
- The app reads the cleaned dataset from `data/processed/cleaned_data.csv`.
- If you move the app folder, update the relative paths in `Streamlit_App.py` and `predict.py`.

## Suggested Next Steps

- Re-run the preprocessing notebooks if you add more AQI records.
- Retrain the model after updating the raw data.
- Keep the saved model files in sync with the processed dataset version used by the app.
