# 📊 Microsoft Stock Market Performance Dashboard (2010–2026)

## 📌 Project Overview
This project analyzes **Microsoft stock market data from 2010 to 2026** to understand price trends, trading activity, volatility, and return distribution.

Using **Python for data analysis** and **Power BI for visualization**, raw stock data was transformed into an **interactive financial dashboard** that provides insights into stock performance.

The dashboard allows users to explore stock trends, trading patterns, and volatility across different time periods.

---

## 🎯 Objectives

The main objectives of this project are:

- Analyze long-term **stock price trends**
- Identify **market volatility patterns**
- Understand **trading volume behavior**
- Examine **daily return distribution**
- Build an **interactive dashboard** for financial analysis

---

## 🛠 Tools & Technologies

### Programming & Data Analysis
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Visualization
- Power BI

### Dataset Source
- Kaggle

---

## 📂 Dataset Description

The dataset contains **daily Microsoft stock trading data**.

| Column | Description |
|------|-------------|
| Date | Trading date |
| Open | Opening price |
| High | Highest price during the day |
| Low | Lowest price during the day |
| Close | Closing price |
| Volume | Number of shares traded |

Total records analyzed: **4044 trading days**

---

## ⚙ Data Processing

Data preparation and feature engineering were performed in **Python**.

Key steps included:

- Converting date fields to **datetime format**
- Sorting records chronologically
- Checking for missing values
- Creating analytical features for deeper insights

### Feature Engineering

- Daily Return %
- 20-Day Moving Average
- 50-Day Moving Average
- Market Volatility
- Year / Quarter / Month features
- Market Direction (Positive vs Negative days)

---

## 📊 Dashboard Features

The Power BI dashboard includes the following analytical components.

### 📈 Key Performance Indicators (KPIs)

- Latest Stock Price
- Highest Price
- Average Closing Price
- Lowest Price

---

### 📉 Stock Price Trend

Shows long-term price movement of Microsoft stock from **2010–2026**.

**Insight:**  
Microsoft stock demonstrates strong growth over the analyzed time period.

---

### 📊 Moving Average Analysis

Displays **20-day and 50-day moving averages** to identify market trends and potential trend reversals.

---

![Stock Performance Overview](Stock_Performance_Overview.png)

### 📊 Trading Volume by Year

Analyzes yearly trading activity to understand how trading volume changes over time.

---

### 📅 Monthly Average Price

Highlights seasonal patterns in stock prices across different months.

---

![Trading Activity](Trading_Activity.png)

### 📊 Return Distribution

Histogram showing distribution of **daily stock returns**.

**Observation:**  
Most daily returns fall between **-1% and +1%**, indicating relatively stable daily price movements.

---

### 📉 Volatility Trend

Shows periods of **high and low market volatility** using rolling standard deviation.

---

### 🔵 Positive vs Negative Trading Days

Breakdown of trading days based on **price increase vs price decrease**.

**Observation:**  
Positive trading days slightly outnumber negative days.

---

### 🔎 Volume vs Price Relationship

Scatter plot illustrating the relationship between **trading volume and stock price**.

---

## 🎛 Interactive Filters

Users can dynamically explore the dashboard using slicers:

- Year
- Quarter
- Month Name

These filters allow detailed analysis of specific time periods.

---

![Risk Voltality Analysis](Risk_Volatility_Analysis.png)

## 📊 Key Insights

Some important findings from the analysis include:

- Microsoft stock demonstrates **strong long-term growth**
- Majority of daily returns remain **within ±1%**
- **High volatility periods** coincide with major market movements
- Trading volume spikes often occur during **significant price changes**

---
