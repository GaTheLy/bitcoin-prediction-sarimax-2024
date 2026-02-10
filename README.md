# 🪙 Bitcoin Price Prediction using SARIMAX

## 📖 Project Overview

This project focuses on forecasting the price of **Bitcoin (BTC)** using time-series analysis techniques, specifically the **SARIMAX (Seasonal AutoRegressive Integrated Moving Average with eXogenous regressors)** model.

By analyzing historical Bitcoin market data spanning from **2012 to 2024**, this project aims to identify long-term trends, seasonal patterns, and volatility clusters to predict future price movements. The analysis culminates in a forecast suggesting a potential **Bull Market in late 2024**.

---

## 📊 Dataset

The project utilizes the **Bitcoin Historical Data** dataset sourced from Kaggle.

* **Source:** [Bitcoin Historical Data (Kaggle)](https://www.kaggle.com/mczielinski/bitcoin-historical-data)
* **Data Retrieval:** The dataset is automatically downloaded and managed using the `kagglehub` library.
* **Features:**
* `Timestamp`: Unix timestamp of the trade.
* `Open`: Opening price of the time window.
* `High`: Highest price during the time window.
* `Low`: Lowest price during the time window.
* `Close`: Closing price of the time window.
* `Volume`: Amount of BTC transacted.



---

## 🛠️ Technologies & Libraries

The following Python libraries are used for data processing, visualization, and modeling:

* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Statistical Modeling:** `statsmodels` (SARIMAX), `scipy`
* **Data Acquisition:** `kagglehub`
* **Utilities:** `itertools`, `datetime`

---

## ⚙️ Methodology & Pipeline

### 1. Data Ingestion & Cleaning

The raw CSV data is loaded and inspected for missing values. Unix timestamps are converted into standard datetime objects to facilitate time-series analysis.

* **Index Alignment:** The `Timestamp` column is set as the dataframe index.
* **Resampling:** To handle the high-frequency minute-level data, the dataset is resampled into various timeframes to analyze trends at different granularities:
* Daily (`D`)
* Monthly (`ME`)
* Quarterly (`QE-DEC`)
* Yearly (`YE-DEC`)



### 2. Exploratory Data Analysis (EDA)

Comprehensive visualization is performed to understand the market structure:

* **Trend Analysis:** Plotting Closing prices over Daily, Monthly, and Yearly intervals to visualize the long-term bullish trend and market cycles from 2012 to 2024.
* **Seasonality:** Investigating recurring patterns in price movements.

### 3. Statistical Modeling (SARIMAX)

The core of the prediction engine relies on the **SARIMAX** model.

* **Stationarity Checks:** The Dickey-Fuller test is likely applied to check for stationarity, necessitating differencing () if the data is non-stationary.
* **Parameter Tuning:** Selection of optimal  parameters to minimize AIC/BIC.
* **Forecasting:** Generating future price points based on the fitted model.

---

## 📈 Key Findings & Conclusion

Based on the historical data analysis and the SARIMAX model projections, the project draws the following conclusions regarding the market outlook:

### 🚀 **2024 Bull Market Prediction**

The model predicts a **strong Bull Market** occurring towards the **end of 2024**. This upward trend is expected to be followed by a period of consolidation at higher price levels.

### ⚠️ **Risk Factors**

While the model suggests positive momentum, several external factors must be considered:

1. **Model Limitations:** SARIMAX assumes historical patterns will repeat and cannot account for "Black Swan" events (e.g., sudden regulatory changes, global economic crises, or major technological shifts).
2. **Market Volatility:** The cryptocurrency market is inherently volatile; prices can deviate drastically from statistical forecasts in short timeframes.
3. **Stationarity Assumptions:** The assumption that past statistical properties (mean, variance) remain constant may not always hold true in a rapidly evolving crypto market.

---

## 💻 Installation & Usage

### Prerequisites

Ensure you have Python installed. It is recommended to use a virtual environment.

```bash
# Clone the repository
git clone https://github.com/your-username/bitcoin-sarimax-prediction.git

# Navigate to the directory
cd bitcoin-sarimax-prediction

```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels kagglehub

```

### Running the Analysis

1. Open the Jupyter Notebook:
```bash
jupyter notebook "Bitcoint_Price Prediction_SARIMAX.ipynb"

```


2. Run all cells to download the dataset via `kagglehub` and execute the training pipeline.

---

## ⚠️ Disclaimer

*This project is for educational and research purposes only. It does not constitute financial investment advice. Cryptocurrency markets are highly risky, and you should conduct your own due diligence before making any investment decisions.*
