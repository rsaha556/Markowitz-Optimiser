# Markowitz-Optimiser
Monte Carlo simulation to find optimal portfolio weights using Modern-Portfolio-Theory

## What this project does
Monte Carlo simulation of 10,000 randomly weighted portfolios across 
5 US equities (AAPL, MSFT, GOOGL, TSLA, JPM) to identify the Efficient 
Frontier (Optimal risk-return combinations) using Modern Portfolio Theory. Uses live data 
from Yahoo Finance with the actual 13-week US Treasury Bill rate (^IRX) 
as the daily risk-free rate.

## Key findings
- Best Sharpe Ratio: 1.12
- Best Annualised Return: 41.10%%
- Best Annualised Volatility: 34.38%
- Optimal weights:
  - Apple: 12.12%%
  - Microsoft: 40.23%%
  - Google: 14.29%%
  - Tesla: 1.14%%
  - JPMorgan: 32.22%
  [Tesla received minimal allocation due to its high volatility relative to return over the 2020-2025 period]

## Methodology
- 10,000 Monte Carlo simulated portfolios with random weight vectors.
- Returns calculated as arithmetic percentage changes. *A more precise implementation would use log returns to account for volatility drag in compounded growth.*
- Risk-free rate from ^IRX converted to daily:(1+r)^(1/252)-1.
- Date alignment applied between equity and treasury market calendars.
- Sharpe Ratio = mean(excess returns) / std(portfolio returns).
- Metrics annualised using √252 convention.


## Libraries
yfinance, pandas, numpy, matplotlib

## How to run
Open in Google Colab or Jupyter Notebook:
pip install yfinance pandas numpy matplotlib

## How to run
Open in Google Colab or Jupyter Notebook:
pip install yfinance pandas numpy matplotlib
