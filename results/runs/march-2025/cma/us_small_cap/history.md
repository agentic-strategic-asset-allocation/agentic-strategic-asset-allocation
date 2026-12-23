# US Small Cap (IWM) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 6.6% | 21.4% | 0.17 | -11.0% | -11.0% | 0% |
| 3y | 36 | 3.2% | 23.3% | 0.07 | -19.0% | -11.0% | 0% |
| 5y | 60 | 9.4% | 24.4% | 0.38 | -27.0% | -11.0% | 0% |
| 10y | 120 | 7.2% | 20.7% | 0.35 | -32.3% | -11.0% | 0% |
| since_1990 | 422 | 9.2% | 19.6% | 0.41 | -52.5% | -11.0% | 30% |
| full | 542 | 7.0% | 21.2% | 0.24 | -63.3% | -11.0% | 45% |

## Return history sources

- `french:6_Portfolios_2x3[mean(SMALL LoBM, ME1 BM2, SMALL HiBM)]` (academic_index): 1980-01-31 to 1980-01-31, 1 months
- `NAESX` (index_fund): 1980-02-29 to 2000-05-31, 244 months
- `IWM` (etf): 2000-06-30 to 2025-02-28, 297 months

Recent ETF daily volatility: 3-month 18.9%, 1-year 20.4%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
