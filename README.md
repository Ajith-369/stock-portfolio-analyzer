# Stock Portfolio Analyzer

## Overview
A Python-based portfolio analysis tool that analyzes 10 stocks over a 2-year period (2024-2026) using real market data from Yahoo Finance API.

## Stocks Analyzed
NVDA, AMD, MSTR, GS, MSFT, COST, EBAY, PYPL, F, LMT

## Features
- Daily and cumulative returns calculation
- Annualised volatility measurement
- Sharpe Ratio analysis (risk-adjusted returns)
- Correlation matrix and heatmap visualization

## Key Findings
- NVDA had the best risk-adjusted return (Sharpe: 1.49)
- MSTR had highest raw return (83%) but poor Sharpe Ratio due to extreme volatility (94%)
- LMT showed negative correlation with tech stocks, providing genuine diversification
- PYPL was the only stock with negative Sharpe Ratio

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, yfinance

## How to Run
1. Install dependencies: `pip install pandas yfinance matplotlib seaborn numpy`
2. Open `Stock_Portfolio_Analyzer.ipynb` in Google Colab or Jupyter
3. Run all cells
