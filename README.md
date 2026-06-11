# Unsupervised Learning Strategy Returns

This project implements a sophisticated unsupervised learning-based trading strategy. It leverages technical indicators, risk factor analysis, and clustering techniques to autonomously select and optimize a stock portfolio from the S&P 500 universe.

## 1. Approach & Methodology

The core philosophy of this strategy is to identify "regimes" or groups of stocks with similar behavioral and risk characteristics using unsupervised learning, then optimize the allocation within the most promising group.

### A. Feature Engineering & Technical Indicators
The strategy computes a rich set of features to capture different market dimensions:
*   **Garman-Klass Volatility:** Used to estimate price volatility while accounting for high/low/open/close prices, providing a more robust measure than simple daily returns.
*   **RSI (Relative Strength Index):** Captures overbought/oversold conditions.
*   **Bollinger Bands:** Measures price levels relative to volatility.
*   **ATR (Average True Range):** Quantifies market volatility.
*   **MACD (Moving Average Convergence Divergence):** Identifies trend momentum.
*   **Rolling Dollar Volume:** Calculated as a 5-year rolling average to ensure we only trade the top 150 most liquid stocks, minimizing slippage and impact costs.

### B. Risk Factor Analysis (Fama-French)
To account for known risk premiums, the strategy incorporates the **Fama-French 5-Factor Model**. It calculates rolling betas for:
1.  **Market Risk** (Mkt-RF)
2.  **Size** (SMB - Small Minus Big)
3.  **Value** (HML - High Minus Low)
4.  **Profitability** (RMW - Robust Minus Weak)
5.  **Investment** (CMA - Conservative Minus Aggressive)
This ensures that the clustering algorithm "sees" not just price patterns, but also the underlying fundamental risk exposures of each stock.

### C. Monthly Clustering (K-Means)
Every month, the strategy applies **K-Means Clustering** to the 150 most liquid stocks. 
*   **Why?** Stocks move in and out of different "behavioral clusters." By re-clustering monthly, the strategy adapts to changing market regimes.
*   **Cluster Selection:** The strategy identifies a specific cluster (often the one with momentum and volatility characteristics indicative of high returns) to form the candidate pool for the next month's portfolio.

### D. Portfolio Optimization (PyPortfolioOpt)
Within the chosen cluster, the strategy doesn't just equal-weight. It uses the **Efficient Frontier** to:
*   **Maximize the Sharpe Ratio:** Balancing expected returns against the covariance of the stocks.
*   **Weight Constraints:** Ensuring no single stock dominates the portfolio (typically capped at 10%).
*   **Fallback:** If the optimization fails (e.g., due to non-positive definite covariance matrices in highly volatile months), it reverts to an equal-weighted allocation for that period.

## 2. The "Whys" Behind the Strategy

*   **Why Unsupervised Learning?** Traditional supervised models often struggle with the "noise" in financial labels. Clustering allows the data to reveal its own structure, finding hidden similarities between stocks that a human trader or a simple sector-based model might miss.
*   **Why Monthly Rebalancing?** Market conditions are non-stationary. A stock that behaves like a "Growth" stock one quarter might behave like a "Value" stock the next. Monthly re-clustering captures these rotations.
*   **Why Sharpe Optimization?** Diversification is the only "free lunch" in finance. By using `PyPortfolioOpt`, we ensure that the stocks selected by the ML model are combined in a way that minimizes portfolio-wide risk.

## 3. Results & Performance

*   **Backtest Period:** The strategy was backtested using historical data from 2018 through early 2026.
*   **Performance:** The strategy demonstrates a strong ability to track and, in various regimes, compete with the S&P 500 benchmark. 
*   **Visual Analysis:** The project includes cumulative return visualizations comparing the "Strategy Return" against the "SPY Buy & Hold" benchmark. While both showed significant growth (~94% for the strategy vs ~123% for SPY over the full specific backtest window), the strategy showed distinct periods of outperformance and different volatility profiles compared to the broad market index.

## Technologies Used
*   **Data:** `yfinance`, `pandas_ta`
*   **Modeling:** `scikit-learn` (K-Means), `statsmodels` (RollingOLS)
*   **Optimization:** `PyPortfolioOpt`
*   **Analytics:** `pandas`, `numpy`, `matplotlib`
