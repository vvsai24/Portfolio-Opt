# Portfolio-Opt

Quantitative long-portfolio pipeline combining a Fama-French 5-Factor model with a machine-learning stock ranker and an object-oriented BackTrader simulator.

**Pipeline**
1. Fama-French 5-Factor OLS regression (`statsmodels`) per stock → alpha + factor loadings
2. XGBoost + Random Forest ensemble ranker with walk-forward validation on factor loadings, momentum, and volatility features
3. Portfolio construction: top-10 stocks per rebalance, equal-weighted, market-beta capped
4. Monthly-rebalance backtest via a custom `bt.Strategy` subclass in BackTrader with 5 bps commissions

**Backtest results (2022–2023, 40-stock large-cap US universe):**

| Metric | Value |
|---|---|
| Portfolio annualized return | 15.4% |
| S&P 500 annualized return | 10.6% |
| Excess return (annualized) | +4.8% |
| Jensen alpha (annualized) | 8.6% |
| Portfolio beta vs SPY | 0.57 |
| Sharpe ratio | 1.15 |
| Information ratio | 0.31 |
| Max drawdown | −8.7% |

See `Portfolio_Optimization_Full.ipynb`.
