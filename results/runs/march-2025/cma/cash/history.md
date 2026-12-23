# Cash (BIL) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 5.0% | 0.1% | 0.41 | 0.0% | 0.0% | 0% |
| 3y | 36 | 4.1% | 0.5% | -1.31 | -0.0% | 0.0% | 0% |
| 5y | 60 | 2.4% | 0.7% | -1.26 | -0.2% | 0.0% | 0% |
| 10y | 120 | 1.7% | 0.6% | -1.57 | -0.2% | 0.0% | 0% |
| since_1990 | 422 | 2.6% | 0.7% | -0.75 | -0.4% | 0.0% | 50% |
| full | 542 | 4.0% | 1.0% | -0.75 | -0.4% | 0.0% | 61% |

## Return history sources

- `crsp:mcti[t30ret]` (index): 1980-01-31 to 2007-05-31, 329 months
- `BIL` (etf): 2007-06-30 to 2025-02-28, 213 months

Recent ETF daily volatility: 3-month 0.2%, 1-year 0.2%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
