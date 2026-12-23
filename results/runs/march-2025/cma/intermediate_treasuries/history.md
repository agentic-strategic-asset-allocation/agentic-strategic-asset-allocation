# Intermediate Treasuries (IEF) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 4.9% | 7.5% | 0.03 | -4.6% | -1.3% | 0% |
| 3y | 36 | -2.5% | 9.2% | -0.70 | -16.9% | -7.4% | 0% |
| 5y | 60 | -2.0% | 7.7% | -0.56 | -23.2% | -14.3% | 0% |
| 10y | 120 | 0.8% | 6.6% | -0.12 | -23.2% | -14.3% | 0% |
| since_1990 | 422 | 5.3% | 6.5% | 0.42 | -23.2% | -14.3% | 36% |
| full | 542 | 6.8% | 7.4% | 0.38 | -23.2% | -14.3% | 50% |

## Return history sources

- `crsp:mcti[b7ret/b10ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `IEF` (etf): 2002-08-31 to 2025-02-28, 271 months

Recent ETF daily volatility: 3-month 6.2%, 1-year 6.5%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
