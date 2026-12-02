# Weather Data Analysis and Prediction

## Project Overview

This project focuses on analyzing historical weather data and developing a machine learning model to predict daily average temperatures.

The project uses historical weather observations from Chennai, India, covering the period from January 2021 to December 2025.

A Random Forest Regressor is used to predict average daily temperature based on previous-day weather conditions and calendar information.

## Objectives

- Analyze historical weather data.
- Perform data cleaning and preprocessing.
- Explore temperature, precipitation and wind patterns.
- Identify monthly temperature variations.
- Apply feature engineering.
- Train a machine learning regression model.
- Evaluate prediction performance.
- Save and reload the trained model.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest Regressor
- Joblib
- Jupyter Notebook

## Dataset

The project uses historical weather data from the Open-Meteo Historical Weather API.

Location: Chennai, India.

Period: January 2021 – December 2025.

Weather variables include:

- Maximum temperature
- Minimum temperature
- Mean temperature
- Daily precipitation
- Maximum wind speed

Dataset source: https://open-meteo.com/

## Project Workflow

### 1. Data Loading

Loaded historical weather observations using Pandas.

### 2. Data Cleaning

- Converted date values into datetime format.
- Removed duplicate records.
- Handled missing values.
- Sorted observations chronologically.

### 3. Exploratory Data Analysis

Visualized:

- Average temperature over time.
- Daily maximum and minimum temperatures.
- Daily precipitation.
- Monthly average temperature patterns.

### 4. Feature Engineering

Created previous-day weather features, including:

- Previous maximum temperature.
- Previous minimum temperature.
- Previous precipitation.
- Previous maximum wind speed.
- Month.
- Day of year.

The target variable was daily average temperature.

### 5. Train-Test Split

Used a chronological split:

- 80% training data.
- 20% testing data.

The data was not shuffled to preserve temporal order.

### 6. Model Training

Trained a Random Forest Regressor with 100 decision trees.

### 7. Model Evaluation

Evaluated model performance using:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R² Score.

### 8. Feature Importance

Analyzed the contribution of each input feature to the model's predictions.

### 9. Model Saving

Saved the trained model and feature names using Joblib and successfully reloaded the model for verification.

## Model Performance

The Random Forest model achieved the following results:

| Metric   | Result |
| -------- | -----: |
| MAE      | 0.6289 |
| RMSE     | 0.8162 |
| R² Score |  0.868 |

The model explains approximately 86.8% of the variation in the test-set average temperatures.

### Sample Prediction

| Actual Temperature | Predicted Temperature |
| -----------------: | --------------------: |
|            25.70°C |               25.87°C |

### Feature Importance

| Feature                      | Importance |
| ---------------------------- | ---------: |
| Previous maximum temperature |   0.788264 |
| Previous minimum temperature |   0.136606 |
| Day of year                  |   0.029135 |
| Previous wind speed          |   0.022820 |
| Previous precipitation       |   0.019658 |
| Month                        |   0.003517 |

Previous-day maximum temperature was the most influential feature.

## Project Structure

```text
09_Weather_Data_Analysis_Prediction/
│
├── weather_data_analysis.ipynb
├── README.md
│
├── data/
│   └── chennai_weather.csv
│
└── models/
    ├── weather_prediction_model.pkl
    └── weather_features.pkl
```

## Limitations

- The project focuses on Chennai weather data only.
- It uses historical observations rather than live weather forecasts.
- The model predicts daily average temperature, not all weather conditions.
- Prediction performance may vary under unusual weather conditions.
- The model uses previous-day weather information and calendar features.

## Future Improvements

- Include more cities and geographical locations.
- Predict rainfall and wind speed.
- Experiment with time-series forecasting models.
- Integrate live weather APIs.
- Develop a weather prediction dashboard using Streamlit.
- Explore LSTM and other deep learning architectures.

## Conclusion

This project demonstrates how historical weather data and machine learning can be used for temperature prediction.

The Random Forest Regressor achieved an R² score of 0.868, with an MAE of 0.6289°C and RMSE of 0.8162°C.

The project provides practical experience in data cleaning, exploratory data analysis, feature engineering, regression modelling, model evaluation and model persistence.
