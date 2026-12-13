# 随便探索 / Explorations

Eight early projects in quantitative finance, market data, and simulation. Each folder contains the original project scripts and any accompanying files carried over from its source repository.

| Project | What it explores |
| --- | --- |
| [Industry Rotation](industry-rotation/) | Studies industry returns under different market states using industry centrality and relative price-to-book signals. Includes the course report, data, and results in the project archive. |
| [Fundamental Stock Selection](fundamental-stock-selection/) | Screens equities using fundamental indicators and experiments with Markowitz and Black–Litterman portfolio weights. |
| [Market Data and MySQL](market-data-mysql/) | Retrieves market data with AkShare, stores it in MySQL, and explores backtesting with Backtrader. |
| [SQL Executor](sql-executor/) | Contains a Python utility for managing MySQL tables and transferring pandas DataFrames. |
| [CAPM](capm/) | Uses equity prices and risk-free rates to estimate beta and alpha. |
| [Stock Market Simulation](stock-market-simulation/) | Simulates market prices under different trading rules and compares the resulting paths. |
| [Small-Cap Three-Factor Strategy](small-cap-three-factor/) | Implements signal and return calculations for an equity strategy focused on small-cap stocks. |
| [Risk Metrics](risk-metrics/) | Calculates downside deviation and value at risk from historical market data. |

## Running the scripts

These scripts were written as standalone experiments. Review the paths and data sources in the script before running it. CAPM reads `ALPHA_VANTAGE_API_KEY` and `FRED_API_KEY` from the environment. The MySQL ingestion script reads `MYSQL_PASSWORD`. The industry portfolio optimizer uses Gurobi.
