# US Value (IWD) - historical analysis

As of 2025-03-31; monthly returns from 1980-01-31 through 2025-02-28.

| Window | Months | Return p.a. | Volatility | Sharpe | Max drawdown | Current DD | Proxy share |
|---|---|---|---|---|---|---|---|
| 1y | 12 | 15.7% | 14.1% | 0.76 | -6.9% | -2.2% | 0% |
| 3y | 36 | 8.5% | 16.9% | 0.32 | -17.2% | -2.2% | 0% |
| 5y | 60 | 12.2% | 18.4% | 0.58 | -17.8% | -2.2% | 0% |
| 10y | 120 | 8.8% | 15.7% | 0.50 | -26.7% | -2.2% | 0% |
| since_1990 | 422 | 9.7% | 14.9% | 0.51 | -55.4% | -2.2% | 30% |
| full | 542 | 11.9% | 14.9% | 0.57 | -55.4% | -2.2% | 45% |

## Return history sources

- `french:6_Portfolios_2x3[BIG HiBM]` (academic_index): 1980-01-31 to 1992-10-31, 154 months
- `VIVAX` (index_fund): 1992-11-30 to 2000-05-31, 91 months
- `IWD` (etf): 2000-06-30 to 2025-02-28, 297 months

Recent ETF daily volatility: 3-month 12.9%, 1-year 11.8%.

Pre-ETF months come from proxies; `docs/asset_data_map.md` reports each proxy's tracking error against the ETF.
