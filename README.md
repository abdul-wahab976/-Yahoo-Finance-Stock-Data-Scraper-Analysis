# 📈 Yahoo Finance API – Multi-Stock Data Scraper & Analysis

---

## 📖 Introduction
This project is a **Python-based stock market data pipeline** that leverages the [`yfinance`](https://pypi.org/project/yfinance/) API to **scrape**, **clean**, **analyze**, and **visualize** financial market data for multiple stocks.  

With just a few lines of configuration, the script fetches the **latest historical price data**, processes it, generates **descriptive statistics**, highlights **price extremes**, and plots **closing price trends** for quick visual comparison.

The workflow is **fully automated**, **reproducible**, and can be adapted for any set of publicly traded companies.

---

## 🎯 Project Purpose
The goal is to provide an **end-to-end example** of:
1. Fetching stock data programmatically through an API.
2. Cleaning and preparing the dataset for analysis.
3. Performing basic **Exploratory Data Analysis (EDA)**.
4. Extracting **key insights** (e.g., highest & lowest closing prices).
5. Creating **professional visualizations**.

---

## 🛠 Script Workflow & Behaviours
| **Step** | **Behaviour** | **Details** |
|----------|--------------|-------------|
| **1. Data Fetch** | API scraping | Uses `yfinance.download()` to retrieve **1 month** of daily OHLC data for multiple tickers. |
| **2. Data Cleaning** | Flatten columns | Converts Yahoo Finance's multi-level column structure into flat, descriptive column names. |
| **3. Missing Value Handling** | Forward-fill method | Replaces missing data points with the last available value to maintain continuous price series. |
| **4. Data Overview** | Summary statistics | Uses `.describe()` to compute count, mean, min, max, std, and quartiles for all numeric columns. |
| **5. Insights Generation** | Price extremes | Iterates through tickers to find the highest and lowest closing prices in the selected period. |
| **6. Visualization** | Line chart of closing prices | Plots each stock’s daily closing price on a shared timeline with labels, legend, and grid. |

---

## 📜 Default Stocks Scraped
```python
symbols = ["AAPL", "MSFT", "GOOG"]  # Apple, Microsoft, Google
