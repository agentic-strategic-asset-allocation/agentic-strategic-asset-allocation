# US Large Cap (SPY) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 18.4% | 10.5% | 1.21 | -4.0% | -1.3% | 0% |
| 3y | 36 | 12.5% | 17.0% | 0.54 | -20.2% | -1.3% | 0% |
| 5y | 60 | 16.7% | 17.7% | 0.82 | -23.9% | -1.3% | 0% |
| 10y | 120 | 12.9% | 15.2% | 0.76 | -23.9% | -1.3% | 0% |
| since_1990 | 422 | 10.5% | 14.8% | 0.57 | -50.8% | -1.3% | 9% |
| full | 542 | 11.2% | 15.3% | 0.51 | -50.8% | -1.3% | 29% |

## Return history sources

- `french:F-F_Research_Data_Factors[Mkt-RF + RF]` (academic_index): 1980-01-31 to 1980-01-31, 1 months
- `VFINX` (index_fund): 1980-02-29 to 1993-01-31, 156 months
- `SPY` (etf): 1993-02-28 to 2025-02-28, 385 months

Recent ETF daily volatility: 3-month 16.2%, 1-year 13.9%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
