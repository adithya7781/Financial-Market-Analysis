# Financial Market Analysis Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python\&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi\&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas\&logoColor=white)
![Finance](https://img.shields.io/badge/Domain-Financial%20Analytics-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> End-to-end financial market analysis project using Python, Pandas, yFinance, and Power BI to analyze stock performance, volatility, returns, and sector-wise trends.

---

## Project Overview

This project analyzes historical stock market data for four NSE-listed companies across different sectors:

* RELIANCE (Energy)
* HDFCBANK (Banking)
* TCS (Information Technology)
* SUNPHARMA (Pharmaceuticals)

The project combines data collection, feature engineering, exploratory analysis, and interactive dashboarding to evaluate stock performance and investment risk.

---

## Repository Structure

```text
Financial-Market-Analysis/
│
├── Financial_Market_Analysis.ipynb
├── financial_market_data.xlsx
├── Financial_Market_Analysis.pbix
├── dashboard_screenshots/
├── README.md
```

---

## Dataset

### Data Source

Historical stock market data was collected using the yFinance API.

### Time Period

2022 – 2024

### Features

| Column         | Description                  |
| -------------- | ---------------------------- |
| Date           | Trading date                 |
| Close          | Closing stock price          |
| Volume         | Trading volume               |
| Ticker         | Stock symbol                 |
| Sector         | Industry sector              |
| Daily_Return   | Daily percentage return      |
| SMA_30         | 30-Day Simple Moving Average |
| SMA_90         | 90-Day Simple Moving Average |
| Volatility_30D | 30-Day rolling volatility    |
| YTD_Return     | Year-to-date return          |

---

## Python Analysis

### Data Collection

* Retrieved historical stock data using yFinance
* Combined multiple stocks into a single analytical dataset
* Exported processed data to Excel for reporting

### Feature Engineering

Calculated:

* Daily Returns
* SMA-30
* SMA-90
* 30-Day Volatility
* YTD Returns

### Exploratory Data Analysis

Performed:

* Stock performance comparison
* Trend analysis
* Trading volume analysis
* Risk-return evaluation
* Sector-wise performance assessment

---

## Power BI Dashboard

### Page 1 – Executive Dashboard

Features:

* Average Daily Return
* Average Volatility
* Best YTD Return
* Total Trading Volume
* Average Closing Price
* Stock and Sector Filters

---

### Page 2 – Trend Analysis & Market Performance

Visualizations:

* Stock Price Performance Trends
* Moving Average Trend Analysis
* Trading Volume Trends
* Stock Performance Summary Table

---

### Page 3 – Risk Analysis & Performance Insights

Visualizations:

* Risk vs Return Scatter Plot
* Stock Volatility Comparison
* YTD Performance Comparison
* Sector-wise Trading Volume Distribution

---

### Page 4 – Key Insights & Recommendations

Highlights:

* Best Performing Stock Analysis
* Risk Assessment Summary
* Sector Performance Insights
* Investment Recommendations
  

---

## Tools & Technologies

| Tool             | Purpose                      |
| ---------------- | ---------------------------- |
| Python           | Data Processing              |
| Pandas           | Data Analysis                |
| yFinance         | Stock Market Data Collection |
| Excel            | Intermediate Data Storage    |
| Power BI         | Dashboard Development        |
| DAX              | Dashboard Calculations       |
| Jupyter Notebook | Analysis Environment         |

---

## Key Insights

* SUNPHARMA delivered the highest overall return during the analysis period.
* RELIANCE exhibited higher volatility compared to other selected stocks.
* HDFCBANK demonstrated stable performance with lower risk.
* TCS showed consistent long-term growth and moderate volatility.
* Sector diversification helped balance portfolio risk and return.

---

## Business Value

This project demonstrates how financial data can be transformed into actionable business insights through:

* Data Collection
* Data Cleaning
* Feature Engineering
* Exploratory Data Analysis
* Business Intelligence Reporting
* Risk and Performance Evaluation

---

## Skills Demonstrated

* Python Programming
* Pandas Data Analysis
* Financial Analytics
* Data Visualization
* Power BI Dashboarding
* DAX Measures
* Business Reporting
* Data Storytelling

---

## Author

**Ketharaju Vishal Adithya**

B.Tech – Data Science
Vignana Bharathi Institute of Technology (VBIT), Hyderabad

GitHub: https://github.com/adithya7781

---

## Disclaimer

This project is intended for educational and portfolio purposes only. Historical performance does not guarantee future investment returns.
