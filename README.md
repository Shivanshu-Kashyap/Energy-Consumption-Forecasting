# Brazil Energy Consumption Forecasting

## Overview
This project analyzes and forecasts energy consumption in Brazil based on historical data from 2004 to 2021. The analysis includes data preprocessing, exploratory data analysis (EDA), and time series forecasting using advanced statistical and deep learning models.

## Project Structure
- **`project.ipynb`**: The main Jupyter Notebook containing the code for data analysis, visualization, and forecasting.
- **`data.csv`**: The dataset used for the analysis, containing monthly energy consumption records by state and consumer type.

## Key Features

### 1. Data Preprocessing & Cleaning
- **Date Handling**: Conversion of year and month into a unified datetime index.
- **Imputation**: Handling missing values using group-based mean imputation strategies.
- **Stationarity Checks**: Application of the Augmented Dickey-Fuller (ADF) test to check for stationarity and application of differencing ($d$) where necessary.

### 2. Exploratory Data Analysis (EDA)
- **Trend Analysis**: Visualization of energy consumption growth over 17+ years.
- **Seasonal Decomposition**: Breaking down the time series into Trend, Seasonality, and Residual components.
- **ACF & PACF**: Autocorrelation and Partial Autocorrelation plots to determine optimal $p, d, q$ parameters for ARIMA.
- **Regional Analysis**: Comparison of energy efficiency and consumption volume across different Brazilian states.

### 3. Forecasting Models
The project implements and compares five distinct modeling approaches:
- **ARIMA**: AutoRegressive Integrated Moving Average for non-seasonal data.
- **SARIMA**: Seasonal ARIMA to capture repeating yearly patterns.
- **Prophet**: Facebook's additive regression model for robust forecasting with seasonality.
- **LSTM (Long Short-Term Memory)**: A Recurrent Neural Network (RNN) optimized for long-range dependencies in time series.
- **GRU (Gated Recurrent Unit)**: A streamlined RNN variant often faster to train than LSTM.

### 4. Performance Evaluation
Models are evaluated using the following metrics:
- **MAE** (Mean Absolute Error)
- **RMSE** (Root Mean Squared Error)
- **R² Score** (Coefficient of Determination)

## Results Summary
The analysis highlights the trade-offs between interpretability and accuracy:
- **Statistical Models (ARIMA/SARIMA)** provided a strong baseline and insight into the seasonal nature of the data.
- **Deep Learning Models (LSTM/GRU)** demonstrated the ability to capture complex non-linear relationships, with specific comparisons of training vs. validation loss used to prevent overfitting.

## Requirements
To run this project, you need the following Python libraries:
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `plotly`
- `pmdarima`
- `prophet`
- `statsmodels`
- `scikit-learn`
- `watermark`
- `pydotplus`
- `tensorflow`


## Usage
1. Ensure you have the required libraries installed.
2. Open `project.ipynb` in Jupyter Notebook or Google Colab.
3. Run the cells sequentially to reproduce the analysis and forecasts.

## Dataset
The dataset includes the following columns:
- `year`, `month`: Time period of the record.
- `uf_acronym`: State abbreviation.
- `type`: Type of consumer (e.g., residential, industrial).
- `number_of_consumers`: Count of consumers.
- `consumption`: Total energy consumption (MWh).