# Out-of-sample evaluation, as of 2025-03-31

Returns after the as-of date through 2026-11-30, each portfolio held at its weights and rebalanced every 3 months. The CIO chose the `composite_score` ensemble. Percent, annualised; drawdown is the worst peak-to-trough inside the window.

## 12 months

| portfolio | forecast return | return | forecast vol | vol | max DD | Sharpe | real return | IPS vol | IPS DD | IPS return |
|---|---|---|---|---|---|---|---|---|---|---|
| recommendation | 6.39 | 14.07 | 8.66 | 6.08 | -3.4 | 1.56 | 10.44 | NO | yes | yes |
| benchmark | 6.37 | 12.21 | 10.37 | 6.97 | -3.9 | 1.14 | 8.64 | NO | yes | yes |
| equal_weight_18 | 6.58 | 14.30 | 9.30 | 6.21 | -3.5 | 1.57 | 10.66 | NO | yes | yes |
| adversarial_diversifier | 9.74 | 23.14 | 19.39 | 11.50 | -4.9 | 1.54 | 19.22 | yes | yes | yes |
| black_litterman | 6.39 | 12.81 | 8.00 | 6.04 | -3.7 | 1.39 | 9.22 | NO | yes | yes |
| cvar_minimization | 6.02 | 14.03 | 8.22 | 6.55 | -4.1 | 1.46 | 10.40 | NO | yes | yes |
| equal_weight | 6.58 | 14.30 | 9.30 | 6.21 | -3.5 | 1.57 | 10.66 | NO | yes | yes |
| hierarchical_risk_parity | 5.70 | 11.83 | 7.86 | 5.45 | -2.9 | 1.37 | 8.27 | NO | yes | yes |
| inverse_variance | 5.93 | 10.97 | 8.64 | 6.03 | -3.7 | 1.11 | 7.44 | NO | yes | yes |
| inverse_volatility | 6.39 | 13.04 | 9.36 | 6.18 | -3.6 | 1.39 | 9.44 | NO | yes | yes |
| market_cap_weight | 7.36 | 17.66 | 12.59 | 8.89 | -5.2 | 1.45 | 13.92 | yes | yes | yes |
| max_sharpe | 7.06 | 13.80 | 8.00 | 7.00 | -4.2 | 1.33 | 10.18 | NO | yes | yes |
| maximum_diversification | 6.22 | 20.29 | 9.02 | 7.73 | -2.6 | 1.92 | 16.46 | NO | yes | yes |
| pc_researcher | 4.84 | 8.81 | 5.70 | 3.05 | -0.9 | 1.48 | 5.35 | NO | yes | yes |
| resampled_efficient_frontier | 6.56 | 14.89 | 8.25 | 5.96 | -2.8 | 1.71 | 11.24 | NO | yes | yes |
| risk_parity | 6.27 | 14.33 | 8.86 | 5.96 | -3.1 | 1.63 | 10.69 | NO | yes | yes |
| tail_risk_parity | 6.26 | 12.79 | 8.97 | 6.06 | -3.5 | 1.38 | 9.20 | NO | yes | yes |
| volatility_targeting | 6.74 | 14.92 | 9.85 | 6.56 | -3.7 | 1.57 | 11.27 | NO | yes | yes |

## to date (20 of 36 months)

| portfolio | forecast return | return | forecast vol | vol | max DD | Sharpe | real return | IPS vol | IPS DD | IPS return |
|---|---|---|---|---|---|---|---|---|---|---|
| recommendation | 6.39 | 9.77 | 8.66 | 6.75 | -3.8 | 0.86 | 6.28 | NO | yes | yes |
| benchmark | 6.37 | 11.93 | 10.37 | 7.84 | -3.9 | 1.00 | 8.37 | NO | yes | yes |
| equal_weight_18 | 6.58 | 10.09 | 9.30 | 6.92 | -4.0 | 0.88 | 6.59 | NO | yes | yes |
| adversarial_diversifier | 9.74 | 22.24 | 19.39 | 13.30 | -5.1 | 1.30 | 18.36 | NO | yes | yes |
| black_litterman | 6.39 | 11.54 | 8.00 | 6.55 | -3.7 | 1.13 | 7.99 | NO | yes | yes |
| cvar_minimization | 6.02 | 9.34 | 8.22 | 7.17 | -4.4 | 0.76 | 5.87 | NO | yes | yes |
| equal_weight | 6.58 | 10.09 | 9.30 | 6.92 | -4.0 | 0.88 | 6.59 | NO | yes | yes |
| hierarchical_risk_parity | 5.70 | 6.41 | 7.86 | 6.04 | -3.7 | 0.43 | 3.03 | NO | yes | yes |
| inverse_variance | 5.93 | 6.82 | 8.64 | 6.33 | -3.7 | 0.48 | 3.43 | NO | yes | yes |
| inverse_volatility | 6.39 | 8.65 | 9.36 | 6.75 | -3.9 | 0.70 | 5.20 | NO | yes | yes |
| market_cap_weight | 7.36 | 15.21 | 12.59 | 10.04 | -5.2 | 1.09 | 11.55 | yes | yes | yes |
| max_sharpe | 7.06 | 12.61 | 8.00 | 6.78 | -4.2 | 1.23 | 9.03 | NO | yes | yes |
| maximum_diversification | 6.22 | 10.64 | 9.02 | 9.79 | -5.2 | 0.69 | 7.12 | yes | yes | yes |
| pc_researcher | 4.84 | 5.09 | 5.70 | 4.52 | -2.3 | 0.28 | 1.75 | NO | yes | NO |
| resampled_efficient_frontier | 6.56 | 10.55 | 8.25 | 6.64 | -3.7 | 0.98 | 7.04 | NO | yes | yes |
| risk_parity | 6.27 | 8.84 | 8.86 | 6.80 | -4.2 | 0.72 | 5.38 | NO | yes | yes |
| tail_risk_parity | 6.26 | 8.33 | 8.97 | 6.61 | -3.8 | 0.67 | 4.88 | NO | yes | yes |
| volatility_targeting | 6.74 | 10.45 | 9.85 | 7.32 | -4.3 | 0.88 | 6.94 | NO | yes | yes |

