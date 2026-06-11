# Unsupervised Learning Strategy Returns

This project implements an unsupervised learning-based trading strategy using a combination of technical indicators, risk factor analysis, and clustering techniques to optimize a stock portfolio.

## Project Summary

The strategy follows a systematic workflow to identify and exploit market patterns using unsupervised learning:

1.  **Data Acquisition:** Downloads historical S&P 500 stock data and technical indicators using the `yfinance` and `pandas_ta` libraries.
2.  **Feature Engineering:** 
    *   Calculates technical indicators: Relative Strength Index (RSI), Bollinger Bands, Average True Range (ATR), and Moving Average Convergence Divergence (MACD).
    *   Computes the Garman-Klass Volatility and rolling dollar volume to measure liquidity.
3.  **Liquidity Filtering:** Selects the top 150 most liquid stocks based on a 5-year rolling average of their dollar volume to ensure tradability.
4.  **Risk Factor Analysis:** Integrates Fama-French 5-factor data (Market, Size, Value, Profitability, and Investment) and calculates rolling factor betas for each stock using `RollingOLS`.
5.  **Clustering stocks:** Employs K-Means clustering to group stocks monthly based on their technical indicators and factor exposures. This helps in identifying stocks with similar behavioral and risk characteristics.
6.  **Portfolio Selection & Optimization:**
    *   Selects a target cluster (e.g., Cluster 3) identified as having high return potential.
    *   Performs monthly portfolio rebalancing using `pyPortfolioOpt` to maximize the Sharpe ratio, ensuring optimal weight allocation among the selected stocks.
7.  **Performance Comparison:** Evaluates the strategy's effectiveness by comparing its cumulative returns against the S&P 500 (SPY) benchmark.

## Technologies Used
*   **Languages:** Python
*   **Libraries:** `pandas`, `numpy`, `yfinance`, `pandas_ta`, `scikit-learn`, `statsmodels`, `PyPortfolioOpt`, `matplotlib`.
