# Long-Term Treasuries (TLT) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 2.2% | 14.1% | -0.12 | -9.7% | -4.1% | 0% |
| 3y | 36 | -9.9% | 17.4% | -0.76 | -37.4% | -27.0% | 0% |
| 5y | 60 | -7.5% | 15.3% | -0.60 | -47.6% | -38.9% | 0% |
| 10y | 120 | -0.8% | 13.7% | -0.13 | -47.6% | -38.9% | 0% |
| since_1990 | 422 | 5.6% | 12.2% | 0.29 | -47.6% | -38.9% | 36% |
| full | 542 | 7.1% | 12.7% | 0.29 | -47.6% | -38.9% | 50% |

## Return history sources

- `crsp:mcti[b20ret/b30ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `TLT` (etf): 2002-08-31 to 2025-02-28, 271 months

Recent ETF daily volatility: 3-month 12.6%, 1-year 13.9%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
