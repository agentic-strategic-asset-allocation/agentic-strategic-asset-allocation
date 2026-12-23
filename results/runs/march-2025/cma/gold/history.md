# Gold (GLD) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 39.1% | 11.8% | 2.47 | -4.5% | 0.0% | 0% |
| 3y | 36 | 13.9% | 13.5% | 0.73 | -15.9% | 0.0% | 0% |
| 5y | 60 | 12.2% | 14.5% | 0.69 | -18.1% | 0.0% | 0% |
| 10y | 120 | 8.5% | 13.9% | 0.53 | -18.1% | 0.0% | 0% |
| since_1990 | 422 | 5.3% | 17.7% | 0.23 | -43.6% | 0.0% | 42% |
| full | 542 | 4.0% | 20.4% | 0.09 | -60.8% | 0.0% | 55% |

## Return history sources

- `worldbank:Gold` (monthly_average_price): 1980-01-31 to 1986-04-30, 76 months
- `crsp:CEF(69251)` (bullion_fund): 1986-05-31 to 2000-08-31, 172 months
- `GC=F` (futures): 2000-09-30 to 2004-11-30, 51 months
- `GLD` (etf): 2004-12-31 to 2025-02-28, 243 months

Recent ETF daily volatility: 3-month 12.9%, 1-year 15.5%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
