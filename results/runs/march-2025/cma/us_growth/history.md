# US Growth (IWF) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 19.8% | 12.7% | 1.11 | -4.2% | -3.6% | 0% |
| 3y | 36 | 14.6% | 19.8% | 0.58 | -23.9% | -3.6% | 0% |
| 5y | 60 | 19.5% | 20.5% | 0.85 | -30.7% | -3.6% | 0% |
| 10y | 120 | 15.8% | 17.1% | 0.84 | -30.7% | -3.6% | 0% |
| since_1990 | 422 | 11.0% | 16.8% | 0.55 | -61.9% | -3.6% | 30% |
| full | 542 | 12.1% | 17.2% | 0.52 | -61.9% | -3.6% | 45% |

## Return history sources

- `french:6_Portfolios_2x3[BIG LoBM]` (academic_index): 1980-01-31 to 1992-10-31, 154 months
- `VIGRX` (index_fund): 1992-11-30 to 2000-05-31, 91 months
- `IWF` (etf): 2000-06-30 to 2025-02-28, 297 months

Recent ETF daily volatility: 3-month 22.9%, 1-year 19.4%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
