# REITs (VNQ) - historical analysis

As of 2025-03-31; monthly returns from 1986-12-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 14.1% | 17.8% | 0.56 | -8.4% | -3.4% | 0% |
| 3y | 36 | 1.0% | 21.4% | -0.04 | -28.4% | -3.4% | 0% |
| 5y | 60 | 5.4% | 21.6% | 0.23 | -32.8% | -8.9% | 0% |
| 10y | 120 | 5.3% | 18.1% | 0.28 | -32.8% | -8.9% | 0% |
| since_1990 | 422 | 9.6% | 18.8% | 0.44 | -68.3% | -8.9% | 42% |
| full | 459 | 9.2% | 18.3% | 0.41 | -68.3% | -8.9% | 47% |

## Return history sources

- `FRESX` (active_fund): 1986-12-31 to 1996-05-31, 114 months
- `VGSIX` (index_fund): 1996-06-30 to 2004-09-30, 100 months
- `VNQ` (etf): 2004-10-31 to 2025-02-28, 245 months

Recent ETF daily volatility: 3-month 17.1%, 1-year 16.2%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
