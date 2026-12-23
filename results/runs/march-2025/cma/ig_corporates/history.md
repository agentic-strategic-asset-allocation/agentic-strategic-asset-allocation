# Investment-Grade Corporates (LQD) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 6.4% | 7.8% | 0.21 | -4.1% | -1.2% | 0% |
| 3y | 36 | -0.4% | 12.0% | -0.33 | -17.1% | -1.2% | 0% |
| 5y | 60 | -0.4% | 10.7% | -0.22 | -23.3% | -8.5% | 0% |
| 10y | 120 | 2.3% | 8.3% | 0.10 | -23.3% | -8.5% | 0% |
| since_1990 | 422 | 5.5% | 7.0% | 0.42 | -23.3% | -8.5% | 36% |
| full | 542 | 6.7% | 7.5% | 0.37 | -23.3% | -8.5% | 50% |

## Return history sources

- `crsp_fund:ACCBX` (active_fund): 1980-01-31 to 2002-07-31, 271 months
- `LQD` (etf): 2002-08-31 to 2025-02-28, 271 months

Recent ETF daily volatility: 3-month 6.2%, 1-year 6.9%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
