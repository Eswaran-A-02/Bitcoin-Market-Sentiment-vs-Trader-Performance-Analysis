#  Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project analyzes the relationship between **Bitcoin market sentiment (Fear vs Greed)** and **trader performance** using real trading data from Hyperliquid.

The goal is to uncover patterns in trading behavior and generate insights that can improve decision-making and trading strategies.

---

## Objective

* Understand how market sentiment affects trader profitability
* Analyze trading behavior under Fear vs Greed conditions
* Identify hidden patterns in trading activity
* Provide actionable insights for smarter trading

---

## Datasets Used

### 1️:Bitcoin Market Sentiment Dataset

* Date
* Classification (Fear / Greed)

### 2️:Historical Trader Data (Hyperliquid)

* Account
* Coin
* Execution Price
* Size (Tokens & USD)
* Side (Buy/Sell)
* Timestamp
* Closed PnL
* Fee

---

## Methodology

### Data Cleaning

* Removed missing values
* Removed duplicate records
* Standardized column names
* Converted timestamps to datetime format
* Fixed inconsistent formats (day-first issue)
* Removed invalid trade values

---

### Data Integration

* Extracted date from trade timestamps
* Merged datasets using the **Date** column

---

### 📊 Analysis Performed

* Profit analysis (Closed PnL)
* Trade frequency analysis
* Buy vs Sell behavior
* Average trade size
* Win rate calculation

---

## 📈 Visualizations

* Profit distribution by sentiment
* Buy vs Sell comparison
* Daily profit trends
* Win rate comparison

---

## Key Insights

*  Traders perform better during **Greed phases**, generating higher profits
*  Greed also leads to **higher risk and volatility**
*  Fear phases show **lower trading activity and cautious behavior**
*  Larger trades are observed during Greed, indicating higher confidence
*  Traders tend to **buy more during Greed and sell more during Fear**

---

## Conclusion

Market sentiment plays a crucial role in influencing trader behavior and performance.

* **Greed → High profit + High risk**
* **Fear → Low profit + Low risk**

A balanced strategy combining sentiment analysis with risk management can improve trading outcomes.

---

## Recommendations

* Avoid over-leveraging during Greed phases
* Use Fear phases to identify potential entry opportunities
* Combine sentiment signals with technical indicators
* Implement proper risk management strategies

---

##  AI Hallucination Guardrails

* Used only dataset-driven insights
* Avoided assumptions without validation
* Verified results using aggregation methods
* Ensured consistency across analysis steps

---

##  Tools & Technologies

* Python
* Pandas
* Matplotlib
* Seaborn

