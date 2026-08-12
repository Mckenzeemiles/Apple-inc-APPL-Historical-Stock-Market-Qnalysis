# Apple-inc-APPL-Historical-Stock-Market-Qnalysis
This project analyzes Apple Inc. (AAPL) historical stock market data obtained from Yahoo Finance using Python. The analysis focuses on data cleaning, transformation, time-series analysis, feature engineering, and visualization using Pandas, NumPy, Matplotlib, and yfinance.
Apple Inc. (AAPL) Historical Stock Market Analysis

📊 Project Overview

This project analyzes Apple Inc. (AAPL) historical stock market data obtained from Yahoo Finance using Python. The analysis focuses on data cleaning, transformation, time-series analysis, feature engineering, and visualization using Pandas, NumPy, Matplotlib, and yfinance.

The project was completed as a practical data analytics and time-series analysis task, with the objective of extracting meaningful insights from historical AAPL stock price and trading-volume data.

📁 Dataset

Dataset: Apple Inc. (AAPL) Historical Stock Market Data
Source: Yahoo Finance
Ticker: AAPL

The dataset contains the following variables:

Feature

Description

Date

Trading date

Open

Opening stock price

High

Highest price during the trading session

Low

Lowest price during the trading session

Close

Closing stock price

Adjusted Close

Adjusted closing price

Trading Volume

Number of shares traded

🎯 Project Objectives

The analysis was designed to:

Clean and preprocess historical stock-market data

Apply advanced Pandas data-transformation techniques

Perform time-series analysis

Analyze daily and monthly stock performance

Identify trends using moving averages

Measure price volatility

Engineer meaningful analytical features

Create informative visualizations

Develop actionable analytical insights

🛠️ Technologies and Tools

Python

Pandas

NumPy

Matplotlib

yfinance

Jupyter Notebook

🔄 Data Transformation

The project applied several Pandas techniques, including:

Data Cleaning

Checked for missing values

Handled missing numerical observations

Removed duplicate dates

Sorted observations chronologically

Converted the Date column to a datetime format

Data Restructuring

Created year and month fields

Resampled daily data into monthly observations

Grouped data by year

Calculated aggregated price, volume, return, and volatility measures

Calculated Columns

Several new variables were created to support the analysis:

Daily Price Change

Percentage Price Change

Daily Return

7-Day Moving Average

30-Day Moving Average

20-Day Rolling Volatility

Year

Month

📈 Time-Series Analysis

The project examined AAPL's historical performance using several time-series techniques.

Closing Price Trend

The closing-price series was analyzed to identify long-term price movements, periods of growth, and periods of decline.

Moving Averages

Two moving averages were calculated:

7-Day Moving Average — captures short-term price movement

30-Day Moving Average — provides a smoother medium-term trend

Comparing the moving averages with the actual closing price makes underlying trends easier to identify.

Daily Returns

Daily percentage changes were calculated to measure day-to-day stock performance.

Monthly Returns

Daily data was resampled into monthly observations to calculate monthly returns and evaluate performance over a longer time horizon.

Volatility

A 20-day rolling standard deviation of daily percentage changes was used as a measure of short-term price volatility.

📊 Visualizations

The project includes at least five visualizations:

1. AAPL Closing Price Trend

Shows the historical movement of AAPL's closing price.

2. Trading Volume Trend

Shows changes in the amount of AAPL stock traded over time.

3. Moving Average Analysis

Compares the closing price with the 7-day and 30-day moving averages.

4. Monthly Returns Analysis

Shows monthly percentage returns and highlights periods of positive and negative performance.

5. Rolling Volatility

Shows changes in AAPL's 20-day rolling volatility over time.

🔍 Key Insights

The analysis provides several important observations:

AAPL's long-term price series contains substantial periods of growth alongside periods of significant decline.

Moving averages help reduce daily price noise and provide a clearer view of the underlying trend.

Daily returns demonstrate that long-term growth can occur alongside considerable short-term price fluctuations.

Monthly return analysis highlights the uneven nature of stock-market performance over time.

Rolling volatility identifies periods where AAPL experienced increased short-term price risk.

Trading-volume movements provide additional context for periods of unusually active market participation.

Note: These findings are descriptive and historical. They should not be interpreted as financial advice or a prediction of future stock performance.

📂 Project Structure

AAPL-Historical-Stock-Analysis/
│
├── AAPL_YahooFinance_TimeSeries_Analysis.ipynb
├── AAPL_engineered_dataset.csv
├── AAPL_Insight_Summary.pdf
│
├── visualizations/
│   ├── 01_closing_price_trend.png
│   ├── 02_trading_volume_trend.png
│   ├── 03_moving_average_analysis.png
│   ├── 04_monthly_returns.png
│   └── 05_rolling_volatility.png
│
└── README.md

▶️ How to Run the Project

1. Clone the repository

git clone https://github.com/your-username/AAPL-Historical-Stock-Analysis.git
cd AAPL-Historical-Stock-Analysis

2. Install the required libraries

pip install yfinance pandas numpy matplotlib jupyter

3. Launch Jupyter Notebook

jupyter notebook

Open:

AAPL_YahooFinance_TimeSeries_Analysis.ipynb

4. Run the notebook

Run the cells sequentially to:

Download AAPL historical data

Explore the dataset

Clean and preprocess the data

Engineer analytical features

Perform time-series analysis

Generate visualizations

Review key findings

📌 Reproducibility

The notebook downloads historical AAPL data using yfinance. Because Yahoo Finance data can be updated over time, the exact dataset and resulting statistics may change when the notebook is executed again.

For reproducible analysis, the downloaded/engineered dataset can also be retained in the repository.

🚀 Skills Demonstrated

This project demonstrates practical skills in:

Python for data analysis

Pandas data manipulation

Data cleaning

Missing-value handling

Date and time manipulation

Time-series resampling

Grouping and aggregation

Feature engineering

Moving-average analysis

Return calculations

Volatility analysis

Data visualization

Analytical storytelling

Jupyter Notebook development

📚 Professional Development

This project was completed as part of a practical data analytics learning project and is intended to demonstrate hands-on ability in Python-based data analysis and time-series analytics.

The project can be shared on LinkedIn while tagging AnalystLab Africa.

Suggested LinkedIn Hashtags

#Python #DataAnalysis #TimeSeriesAnalysis #Pandas #DataScience #Analytics #AnalystLabAfrica

👤 Author

Kenneth Tanko

Data & Business Analyst

LinkedIn: linkedin.com/in/kenneth-tanko-2b526013

GitHub: github.com/Mckenzeemiles

⚠️ Disclaimer

This project is for educational and analytical purposes only. Historical stock-market performance does not guarantee future results, and the analysis should not be considered investment or financial advice.
