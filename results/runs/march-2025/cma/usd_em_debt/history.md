# USD Emerging Market Debt (EMB) - historical analysis

As of 2025-03-31; monthly returns from 1993-06-30 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 10.1% | 7.1% | 0.71 | -2.9% | 0.0% | 0% |
| 3y | 36 | 2.6% | 12.0% | -0.07 | -17.9% | 0.0% | 0% |
| 5y | 60 | 0.3% | 13.0% | -0.10 | -26.7% | -3.6% | 0% |
| 10y | 120 | 2.8% | 10.1% | 0.14 | -26.7% | -3.6% | 0% |
| since_1990 | 381 | 8.2% | 14.3% | 0.46 | -39.6% | -3.6% | 46% |
| full | 381 | 8.2% | 14.3% | 0.46 | -39.6% | -3.6% | 46% |

## Return history sources

- `FNMIX` (active_fund): 1993-06-30 to 2007-12-31, 175 months
- `EMB` (etf): 2008-01-31 to 2025-02-28, 206 months

Recent ETF daily volatility: 3-month 5.5%, 1-year 6.7%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
