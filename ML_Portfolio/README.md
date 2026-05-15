# ML Portfolio Optimization & Backtesting

This repository contains the complete workflow for an Intro to AI class project that applies Machine Learning and Modern Portfolio Theory (MPT) to construct, optimize, and evaluate a diversified stock portfolio of major Indian equities.

## Project Overview

The project is structured around four main steps:
1. **Data Collection:** Automatically pulling over 20 years of historical stock data.
2. **Stock Clustering:** Using unsupervised learning (K-Means) to categorize stocks based on their historical risk and return profiles.
3. **Portfolio Optimization:** Simulating thousands of portfolios to map the Efficient Frontier and discover optimal asset allocations.
4. **Backtesting:** Testing the performance of different portfolio strategies out-of-sample.

## Directory Structure

*   `data/`: Stores the raw CSV downloads, processed datasets (returns, clusters, portfolio weights), and output visualization plots (e.g., efficient frontier, elbow method).
*   `notebooks/`: Contains the interactive Jupyter notebooks where all the analysis and modeling happens:
    *   `data_collection.ipynb`
    *   `stock_clustering.ipynb`
    *   `portfolio_optimization.ipynb`
    *   `backtesting.ipynb`

## Key Methodologies

### 1. Data Collection (`data_collection.ipynb`)
We systematically collect data for 15 major Indian stocks (like TCS, INFY, RELIANCE, HDFCBANK) using the `yfinance` API. The period spans from 2005 to 2026. Daily and annualized returns are calculated from the Adjusted Close prices.

### 2. Stock Clustering (`stock_clustering.ipynb`)
To diversify the portfolio intelligently, we group stocks based on their annualized return and volatility. 
*   Features are standardized using `StandardScaler`.
*   **K-Means clustering** is applied. We determine the optimal number of clusters ($k=3$) by analyzing the Inertia (Elbow Method) and Silhouette Scores.
*   The final model categorizes stocks into three distinct risk groups (Low, Medium, and High Risk).

### 3. Portfolio Optimization (`portfolio_optimization.ipynb`)
Based on Markowitz's Modern Portfolio Theory, we generate 10,000 random weight combinations to plot the **Efficient Frontier**. We identify two key portfolios:
*   **Maximum Sharpe Portfolio:** Analyzes the optimal balance of return vs. risk (yielding ~20.59% annually with a Sharpe Ratio of 0.83).
*   **Minimum Risk Portfolio:** Finds the allocation with the lowest possible volatility (yielding ~18.88% annually with 16.92% risk).
*   We also construct custom Conservative, Moderate, and Aggressive portfolios using our previous K-Means clusters.

### 4. Backtesting (`backtesting.ipynb`)
Finally, we backtest the Maximum Sharpe, Minimum Risk, and custom cluster-based portfolios on a test period. By graphing cumulative returns, we compare their long-term growth trajectories and risk tolerance dynamically.

## Quick Start & Dependencies

1. Clone this repository to your local machine.
2. Ensure you have Python 3.8+ installed.
3. Install the required data science packages:
   ```bash
   pip install pandas numpy matplotlib scikit-learn yfinance jupyter
   ```
4. Navigate to the `notebooks` directory and run the Jupyter notebooks in sequence (from data collection up to backtesting).

## Visualizations

The project generates several key insightful visuals in the `data/` folder, including:
*   `cluster_scatter.png`: The visual mapping of stock risk groups.
*   `efficient_frontier.png`: The classic Markowitz portfolio curve highlighting our top strategies.
*   `portfolio_comparison.png` & `backtest_results.png`: Graphs showcasing our strategies' historical performance.