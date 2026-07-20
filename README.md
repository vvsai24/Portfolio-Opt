# Portfolio-Opt

Small quant project. Fama-French 5-factor to explain stock returns, XGBoost + RandomForest to rank stocks, BackTrader to run the backtest.

## Pipeline

1. FF5 OLS regression per stock (statsmodels) → alpha + factor loadings
2. XGBoost + RandomForest ensemble on factor loadings + momentum + vol features (walk-forward CV)
3. Pick top 10 stocks each month, equal weight, beta filter
4. Monthly rebalance in BackTrader with 5 bps commission

## Results (2022-2023, 40 US large caps)

- Portfolio: 15.4% annualized
- S&P 500: 10.6% annualized
- Excess: +4.8%
- Beta: 0.57
- Sharpe: 1.15
- Info ratio: 0.31
- Jensen alpha: 8.6%
- Max drawdown: -8.7%

Open `Portfolio_Optimization_Full.ipynb` in Colab and run all.
