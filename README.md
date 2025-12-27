# Solar-Energy-Potential: Analysis and Forecasting in Parakou

## 📌 Context & Overview
Energy transition in Benin relies heavily on solar potential. This project evaluates the solar energy production capacity in the municipality of Parakou (2020–2025). It combines statistical exploratory analysis with time-series modeling to predict daily energy yields for a 1 kWp photovoltaic installation.

## 🎯 Objectives
* **Resource Assessment:** Quantify daily and monthly solar production variability.
* **Peak Identification:** Determine the most favorable periods for energy harvesting.
* **Predictive Modeling:** Benchmark statistical models against linear regression for yield forecasting.

## 📊 Data & Feature Engineering
* **Source:** NASA POWER (Daily data).
* **Timeframe:** Jan 2020 – Aug 2025.
* **Key Variables:** Solar Radiation, $T_{min}$, $T_{max}$, Rainfall, Specific Humidity.
* **Calculated Metric:** Daily Energy Production ($P$) for a 1 kWp panel (Assumed efficiency: 20%).
  $$P = \text{Radiation} \times 1 \text{ kWp} \times 0.20$$

## 🛠️ Methodology & Tech Stack
* **Python:** Data preprocessing, feature engineering, and EDA.
* **R:** Advanced time-series modeling using `auto.arima()` and residual diagnostics.

### Workflow:
1. **Time-Series Decomposition:** Identifying trends and seasonal fluctuations.
2. **ARIMA Modeling:** Fitting an optimal stochastic model to daily production.
3. **Statistical Validation:** Conducting the **Ljung-Box test** to ensure residual independence (white noise).
4. **Benchmarking:** Comparing ARIMA against Multivariate Linear Regression (with and without Radiation as a predictor).

## 🚀 Key Results
* **Solar Potential:** Average production of **1144 kWh/year** (approx. 4.25 kWh/day). 
* **Peak Period:** **April** is the sunniest month, while **March** holds the record for cumulative monthly production (772 kWh).
* **Modeling Efficiency:**
    * **ARIMA (1, 0, 2):** Validated with a Ljung-Box p-value of **0.17** (residuals are random). Training MAPE: 13.7%.
    * **Regression Performance:** Models including Solar Radiation as an exogenous variable reached an **$R^2 = 0.99$**.
* **Insight:** While ARIMA captures the mean well, the high volatility of daily solar data suggests the need for exogenous variables (like cloud cover proxies) for high-precision forecasting.



## 🔮 Perspectives for Improvement
* **Advanced Volatility Modeling:** Exploring **Prophet** or **Holt-Winters** to better manage seasonal spikes.
* **Machine Learning:** Implementing **XGBoost** or **Random Forest** with local cloud-cover data.
* **Inter-annual Study:** Expanding the dataset to capture decadal climate cycles.
