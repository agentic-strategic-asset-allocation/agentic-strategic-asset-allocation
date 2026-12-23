# Short-Term Treasuries (SHY) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 5.1% | 1.8% | 0.11 | -0.6% | 0.0% | 0% |
| 3y | 36 | 2.1% | 2.4% | -0.92 | -3.6% | 0.0% | 0% |
| 5y | 60 | 1.2% | 2.0% | -0.72 | -5.4% | 0.0% | 0% |
| 10y | 120 | 1.3% | 1.6% | -0.32 | -5.4% | 0.0% | 0% |
| since_1990 | 422 | 3.7% | 1.8% | 0.58 | -5.4% | 0.0% | 36% |
| full | 542 | 5.3% | 2.9% | 0.45 | -5.4% | 0.0% | 50% |

## Return history sources

- `crsp:mcti[b2ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `SHY` (etf): 2002-08-31 to 2025-02-28, 271 months

Recent ETF daily volatility: 3-month 1.4%, 1-year 1.6%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
