# Portfolio Construction Proposals

As of 2025-03-31, regime **late_cycle**

| agent | category | return % | vol % | Sharpe | eff. N | TE % | IPS |
|---|---|---|---|---|---|---|---|
| equal_weight | heuristic | 6.58 | 9.30 | 0.30 | 18.0 | 3.63 | pass |
| inverse_volatility | heuristic | 6.39 | 9.36 | 0.28 | 15.1 | 3.93 | pass |
| inverse_variance | heuristic | 5.89 | 8.45 | 0.25 | 12.7 | 4.67 | pass |
| market_cap_weight | heuristic | 7.36 | 12.59 | 0.28 | 7.0 | 3.05 | FAIL |
| volatility_targeting | heuristic | 6.74 | 9.85 | 0.30 | 17.0 | 3.60 | pass |
| max_sharpe | return_optimized | 7.06 | 8.00 | 0.41 | 3.5 | 4.31 | pass |
| black_litterman | return_optimized | 6.39 | 8.00 | 0.33 | 4.8 | 3.23 | pass |
| resampled_efficient_frontier | return_optimized | 6.56 | 8.00 | 0.35 | 13.0 | 4.43 | pass |
| risk_parity | risk_structured | 6.27 | 8.86 | 0.28 | 14.7 | 4.45 | pass |
| hierarchical_risk_parity | risk_structured | 5.70 | 7.86 | 0.24 | 11.8 | 5.58 | FAIL |
| maximum_diversification | risk_structured | 6.22 | 9.02 | 0.27 | 4.1 | 7.42 | FAIL |
| cvar_minimization | non_traditional | 5.82 | 8.00 | 0.25 | 3.8 | 3.71 | pass |
| tail_risk_parity | non_traditional | 6.16 | 8.90 | 0.27 | 14.4 | 4.34 | pass |
| pc_researcher | pc_researcher | 4.84 | 5.70 | 0.18 | 2.3 | 7.76 | FAIL |
| adversarial_diversifier | non_traditional | 9.74 | 19.39 | 0.31 | 1.8 | 12.00 | FAIL |

## Weights

| asset | equal_weight | inverse_volatility | inverse_variance | market_cap_weight | volatility_targeting | max_sharpe | black_litterman | resampled_efficient_frontier | risk_parity | hierarchical_risk_parity | maximum_diversification | cvar_minimization | tail_risk_parity | pc_researcher | adversarial_diversifier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| us_large_cap | 5.6% | 5.2% | 3.8% | 49.7% | 5.9% | 0.0% | 26.5% | 0.0% | 4.4% | 2.6% | 0.0% | 28.0% | 4.4% | 0.0% | 0.0% |
| us_small_cap | 5.6% | 3.8% | 2.0% | 5.3% | 5.9% | 0.0% | 3.8% | 5.1% | 3.6% | 1.5% | 10.5% | 0.0% | 3.5% | 0.0% | 75.1% |
| us_value | 5.6% | 5.0% | 3.6% | 4.9% | 5.9% | 41.8% | 10.3% | 11.5% | 4.4% | 2.6% | 0.0% | 0.0% | 4.3% | 0.0% | 24.9% |
| us_growth | 5.6% | 4.6% | 3.0% | 8.1% | 5.9% | 0.0% | 0.0% | 4.8% | 4.2% | 2.0% | 3.0% | 11.4% | 4.1% | 0.0% | 0.0% |
| intl_developed | 5.6% | 4.9% | 3.4% | 4.5% | 5.9% | 0.0% | 0.0% | 2.6% | 4.0% | 2.6% | 0.0% | 0.0% | 4.0% | 0.0% | 0.0% |
| emerging_markets | 5.6% | 4.3% | 2.6% | 1.3% | 5.9% | 6.0% | 6.8% | 6.4% | 3.8% | 2.0% | 0.0% | 0.0% | 3.1% | 0.0% | 0.0% |
| short_treasuries | 5.6% | 0.0% | 0.0% | 1.8% | 5.9% | 38.8% | 43.8% | 10.5% | 0.0% | 0.0% | 0.0% | 5.0% | 0.0% | 0.0% | 0.0% |
| intermediate_treasuries | 5.6% | 11.3% | 18.1% | 2.6% | 5.9% | 0.0% | 0.0% | 4.1% | 14.7% | 24.6% | 1.7% | 45.3% | 14.3% | 67.9% | 0.0% |
| long_treasuries | 5.6% | 5.5% | 4.3% | 4.2% | 5.9% | 4.4% | 2.2% | 11.2% | 7.7% | 5.9% | 39.2% | 0.0% | 7.7% | 0.0% | 0.0% |
| ig_corporates | 5.6% | 9.1% | 11.8% | 2.4% | 5.9% | 0.0% | 0.0% | 1.0% | 7.5% | 9.2% | 0.0% | 0.0% | 10.6% | 0.0% | 0.0% |
| hy_corporates | 5.6% | 9.3% | 12.3% | 1.2% | 5.9% | 0.0% | 0.0% | 2.8% | 7.7% | 10.0% | 0.0% | 0.0% | 8.2% | 17.5% | 0.0% |
| intl_sovereigns | 5.6% | 8.5% | 10.4% | 0.1% | 5.9% | 0.0% | 0.0% | 0.0% | 7.1% | 8.1% | 0.0% | 0.0% | 8.9% | 0.0% | 0.0% |
| intl_corporates | 5.6% | 7.6% | 8.2% | 0.0% | 5.9% | 0.0% | 0.0% | 0.3% | 5.9% | 7.3% | 0.0% | 0.0% | 7.8% | 0.0% | 0.0% |
| usd_em_debt | 5.6% | 7.1% | 7.2% | 1.2% | 5.9% | 0.0% | 0.0% | 3.7% | 5.7% | 5.9% | 0.0% | 0.0% | 4.9% | 0.0% | 0.0% |
| reits | 5.6% | 4.0% | 2.3% | 2.8% | 5.9% | 0.0% | 2.5% | 5.3% | 3.5% | 2.1% | 0.0% | 0.0% | 3.6% | 0.0% | 0.0% |
| gold | 5.6% | 5.2% | 3.9% | 6.6% | 5.9% | 9.0% | 4.0% | 8.1% | 7.8% | 7.7% | 14.3% | 10.4% | 5.9% | 0.0% | 0.0% |
| commodities | 5.6% | 4.6% | 3.1% | 0.1% | 5.9% | 0.0% | 0.0% | 8.5% | 8.0% | 6.0% | 31.3% | 0.0% | 4.7% | 14.6% | 0.0% |
| cash | 5.6% | 0.0% | 0.0% | 3.0% | 0.0% | 0.0% | 0.0% | 14.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |
