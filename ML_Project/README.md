# Weather Forecasting (Delhi, 1960–2025)

This project implements a **weather forecasting pipeline** for **New Delhi, India**, using historical climate data from **1960 to 2025**.  
You will be able to preprocess the dataset, analyze long-term weather patterns, train forecasting models, and make predictions on unseen future dates.

---

### Note
We recommend using [Google Colab](https://colab.research.google.com/) or Jupyter Notebook for running the notebook in this project.

---

## Dataset
The dataset used in this project is:

- **File**: `local_weather.csv`  
- **Duration**: 1960–2025  
- **Records**: 14,528 daily entries  
- **Columns**:  
  - `DATE` → Daily date  
  - `PRCP` → Precipitation (mm)  
  - `TAVG` → Average daily temperature (°C)  
  - `TMAX` → Maximum daily temperature (°C)  
  - `TMIN` → Minimum daily temperature (°C)  

---

## Preprocessing
Steps performed before training:
- Load the dataset  
- Convert `DATE` column into `DatetimeIndex`  
- Handle missing values using **forward fill** and **backward fill**  
- Rename columns (`Precip, AvgTemp, MaxTemp, MinTemp`)  
- Prepare cleaned dataset for analysis and forecasting  

Notebook: `weather_forcast_delhi.ipynb`

---

## Model and Training
- Load the preprocessed dataset  
- Explore temperature and rainfall trends (1960–2025)  
- Train forecasting models for:
  - Average temperature  
  - Maximum and minimum temperatures  
  - Rainfall predictions  
- Evaluate model performance  
- Save trained model for future use  

---

## Prediction
- Load the trained forecasting model  
- Predict unseen future dates (temperature & precipitation)  
- Visualize forecast results with time-series plots  

---

## Helpers
The notebook also includes helper functions for:
- Checking and filling missing values  
- Resampling data (monthly / yearly)  
- Creating moving averages for trend detection  
- Seasonal visualization  

---

## Usage Order
1. Preprocess dataset → clean and prepare data  
2. Explore dataset → analyze long-term weather patterns  
3. Train forecasting model → learn trends  
4. Save trained model → `.pkl` or similar format  
5. Predict unseen data → visualize results  

---


## Future Improvements
- Implement advanced models (ARIMA, Prophet, LSTMs)  
- Add more climate features (humidity, wind speed, pressure)  
- Build a web dashboard for live visualization  

---

## Acknowledgements
- Dataset: **Local weather data (New Delhi Palam, India)**  
- Forecasting inspired by time-series ML and statistical modeling  

---

***If you need any help regarding the project, please contact me.***  
Maintainer: **Jatin Choudhary**  