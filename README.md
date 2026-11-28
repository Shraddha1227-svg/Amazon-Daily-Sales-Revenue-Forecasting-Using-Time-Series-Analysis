# Amazon-Daily-Sales-Revenue-Forecasting-Using-Time-Series-Analysis
This project analyzes Amazon sales data and forecasts daily revenue using Time Series Analysis. It includes data preprocessing, EDA, stationarity testing (ADF), time series decomposition, and ARIMA modeling. Forecast performance is evaluated using MAE, RMSE, and MAPE to generate insights for sales planning and business decision-making.

# THEORETICAL BACKGROUND

## 1. Introduction to Time Series Analysis

Time Series Analysis is a statistical technique used to analyse data collected over a period of time. It helps identify patterns, trends, seasonal variations and random fluctuations in historical data.

In this project, Time Series Analysis is used to study Amazon's daily sales revenue from January 2022 to December 2023 and forecast future revenue.

## 2. Components of Time Series

A time series consists of four main components:

- Trend: Represents the long-term upward or downward movement in data.
- **Seasonality:** Refers to repeating patterns occurring at regular intervals.
- **Cyclical Variation:** Represents long-term fluctuations associated with business or economic cycles.
- **Irregular Variation:** Represents random and unexpected changes in the data.

## 3. Time Series Decomposition

Time Series Decomposition is a statistical method used to separate a time series into its components: trend, seasonal and residual variations.

The additive decomposition model is:

Y(t) = T(t) + S(t) + R(t)

Where:
- Y(t) = Observed value
- T(t) = Trend component
- S(t) = Seasonal component
- R(t) = Residual component

In this project, decomposition is used to understand the trend, seasonal behaviour and random fluctuations in daily revenue.

## 4. Stationarity

A time series is stationary when its statistical properties, such as mean, variance and autocovariance, remain constant over time.

Stationarity is important for ARIMA modelling.

### Augmented Dickey-Fuller (ADF) Test

The ADF test is used to check whether a time series is stationary.

**Hypotheses:**

- H0: The time series is non-stationary and contains a unit root.
- H1: The time series is stationary.

**Decision Rule:**

- If p-value < 0.05, reject H0.
- If p-value > 0.05, do not reject H0.

In this project, the ADF test produced a statistic of -28.6521 and a p-value of 0.0000. Therefore, the null hypothesis was rejected, indicating that the daily revenue series is stationary according to the ADF test.

## 5. Autocorrelation Function (ACF)

The Autocorrelation Function measures the correlation between a time series and its previous observations at different time lags.

It helps identify the Moving Average (MA) order in an ARIMA model.

## 6. Partial Autocorrelation Function (PACF)

The Partial Autocorrelation Function measures the direct correlation between the current observation and its lagged values after removing the effects of intermediate lags.

It helps identify the Autoregressive (AR) order in an ARIMA model.

**Difference between ACF and PACF:**

- ACF measures total correlation, including indirect effects.
- PACF measures direct correlation after removing intermediate lag effects.
- ACF helps identify the MA order.
- PACF helps identify the AR order.

## 7. ARIMA Model

ARIMA stands for Autoregressive Integrated Moving Average.

It is a statistical forecasting model used to analyse and predict future values based on past observations and past forecasting errors.

ARIMA is represented as:

ARIMA(p, d, q)

Where:

- p = Order of Autoregressive component.
- d = Degree of differencing.
- q = Order of Moving Average component.

**Components of ARIMA:**

1. Autoregressive (AR): The current value depends on previous observations.
2. Integrated (I): Differencing is used to make a non-stationary series stationary.
3. Moving Average (MA): The current value depends on previous forecasting errors.

### ARIMA Model Used in This Project

The selected model is ARIMA(0,0,1).

- p = 0: No autoregressive term.
- d = 0: No differencing required.
- q = 1: One moving average term.

This model was selected after comparing different ARIMA specifications using AIC and BIC.

## 8. SARIMA Model

SARIMA stands for Seasonal Autoregressive Integrated Moving Average.

It is an extension of ARIMA that considers seasonal patterns in time series data.

It is represented as:

SARIMA(p,d,q)(P,D,Q)s

Where:

- p = Non-seasonal AR order.
- d = Non-seasonal differencing order.
- q = Non-seasonal MA order.
- P = Seasonal AR order.
- D = Seasonal differencing order.
- Q = Seasonal MA order.
- s = Seasonal period.

For daily data with weekly seasonality, s = 7.

SARIMA is useful when the data contains repeating seasonal patterns.

## 9. Training and Testing Data

Training and testing are important steps in developing a forecasting model.

- Training data is used to fit the forecasting model.
- Testing data is used to evaluate the model on unseen observations.

In this project, the dataset was divided chronologically:

- Training observations: 640
- Testing observations: 90
- Total observations: 730

A chronological split maintains the original order of time series observations.

## 10. Baseline Forecasting Model

A baseline model provides a simple reference for evaluating the performance of advanced forecasting models.

The Naive Forecasting Method assumes that the next observation will be equal to the last observed value.

Formula:

Y_hat(t+1) = Y(t)

It is used to compare the performance of the ARIMA model with a simple forecasting approach.

## 11. Model Selection Using AIC and BIC

AIC and BIC are statistical criteria used to compare different forecasting models.

**Akaike Information Criterion (AIC):**

AIC evaluates model fit while penalising unnecessary model complexity.

AIC = -2 ln(L) + 2k

**Bayesian Information Criterion (BIC):**

BIC also evaluates model fit and penalises model complexity.

BIC = -2 ln(L) + k ln(n)

Where:
- L = Maximum likelihood.
- k = Number of estimated parameters.
- n = Number of observations.

Lower AIC and BIC values generally indicate a better model among competing models fitted to the same dataset.

In this project, ARIMA(0,0,1) achieved the lowest AIC of 13135.98 and BIC of 13149.36 among the tested ARIMA models.

## 12. Residual Diagnostics

Residuals are the differences between actual and predicted values.

Residual = Actual Value - Predicted Value

Residual analysis helps determine whether the fitted model adequately captures the time-dependent structure of the data.

Important diagnostic tests include:

**Ljung-Box Test:** Checks whether significant autocorrelation remains in the residuals.

**Jarque-Bera Test:** Checks whether residuals follow a normal distribution.

**Heteroskedasticity Test:** Checks whether residual variance changes over time.

## 13. Forecasting Performance Evaluation

Forecasting accuracy is measured by comparing actual values with predicted values.

Three evaluation metrics are used in this project.

**A. Mean Absolute Error (MAE)**

MAE measures the average absolute difference between actual and predicted values.

MAE = (1/n) * Sum |Y(t) - Y_hat(t)|

**B. Root Mean Squared Error (RMSE)**

RMSE measures the square root of the average squared forecasting errors.

RMSE = sqrt[(1/n) * Sum (Y(t) - Y_hat(t))^2]

**C. Mean Absolute Percentage Error (MAPE)**

MAPE measures the average absolute percentage error.

MAPE = (100/n) * Sum |(Y(t) - Y_hat(t))/Y(t)|

Lower values of MAE, RMSE and MAPE indicate better forecasting accuracy.

## 14. Future Revenue Forecasting

Forecasting is the process of predicting future values using historical observations and statistical models.

In this project, the selected ARIMA(0,0,1) model is fitted to the complete dataset of 730 daily observations to forecast revenue for the next 30 days.

The forecast helps understand expected revenue levels and supports business planning.

## 15. Business Applications

The results of this project can support e-commerce businesses in the following ways:

- Sales Planning: Estimate future revenue and plan sales targets.
- Inventory Management: Support decisions about stock requirements.
- Business Decision-Making: Understand historical revenue patterns.
- Performance Monitoring: Identify high and low revenue periods.
- Resource Allocation: Plan resources according to expected sales.

## 16. Limitations and Future Scope

**Limitations:**

- The dataset covers only two years of sales information.
- Daily revenue shows fluctuations.
- The selected ARIMA model produces nearly constant forecasts and does not fully capture seasonal variations.
- External factors such as promotions, festivals and market conditions are not included.

**Future Scope:**

- Apply SARIMA to capture seasonal patterns.
- Include external variables such as discounts and promotions.
- Explore advanced forecasting techniques.
- Use a larger dataset covering more years.
- Improve forecasting accuracy through model comparison.
