# Covariance as of 2025-03-31

Chosen estimator: **exponential**, 381 months (1993-06-30 to 2025-02-28).

| Estimator | Months | Avg correlation | Condition number | Positive definite |
|---|---|---|---|---|
| sample | 381 | 0.33 | 10,181 | yes |
| ledoit_wolf | 381 | 0.33 | 8,014 | yes |
| exponential | 381 | 0.44 | 11,551 | yes |
| recent_volatility | 381 | 0.33 | 25,947 | yes |
| regime_conditional | 146 | 0.41 | 6,282 | yes |
| regime_blend | 362 | 0.35 | 9,973 | yes |

## Annualised volatility by estimator (%)

| Asset | sample | ledoit_wolf | exponential | recent_volatility | regime_conditional | regime_blend |
|---|---|---|---|---|---|---|
| us_large_cap | 14.9 | 14.9 | 15.3 | 12.1 | 14.1 | 18.1 |
| us_small_cap | 19.7 | 19.6 | 21.0 | 22.4 | 19.3 | 23.4 |
| us_value | 15.0 | 15.0 | 15.8 | 14.8 | 14.0 | 18.2 |
| us_growth | 16.9 | 16.9 | 17.3 | 14.3 | 16.7 | 20.9 |
| intl_developed | 16.2 | 16.2 | 16.1 | 13.3 | 14.9 | 19.3 |
| emerging_markets | 22.3 | 22.3 | 18.6 | 12.2 | 19.6 | 25.4 |
| short_treasuries | 1.7 | 1.7 | 1.7 | 1.9 | 1.9 | 1.9 |
| intermediate_treasuries | 6.5 | 6.5 | 7.0 | 7.9 | 6.9 | 7.2 |
| long_treasuries | 12.6 | 12.5 | 14.4 | 15.9 | 13.4 | 14.1 |
| ig_corporates | 7.2 | 7.2 | 8.7 | 9.2 | 7.7 | 9.2 |
| hy_corporates | 8.6 | 8.6 | 8.5 | 5.5 | 7.1 | 12.3 |
| intl_sovereigns | 8.5 | 8.5 | 9.3 | 10.2 | 9.2 | 9.5 |
| intl_corporates | 9.2 | 9.2 | 10.5 | 9.5 | 10.0 | 10.4 |
| usd_em_debt | 14.3 | 14.3 | 11.1 | 8.4 | 10.8 | 16.0 |
| reits | 19.3 | 19.3 | 19.8 | 18.8 | 16.5 | 25.6 |
| gold | 17.5 | 17.5 | 15.1 | 12.4 | 15.3 | 17.5 |
| commodities | 19.0 | 19.0 | 17.1 | 8.9 | 18.1 | 21.9 |
| cash | 0.6 | 0.6 | 0.6 | 0.3 | 0.7 | 0.6 |

Ledoit-Wolf shrinks correlations toward their average while keeping each asset's own variance; exponential weighting reacts faster to a change in volatility regime; regime-conditional pools only the months the macro agent labelled with the current regime. See `src/saa/skills/covariance/SKILL.md`.

## Out-of-sample record (decision 63)

Fitted at each year-end on data to that date only. *Realised / forecast* is the median ratio for the IPS benchmark's volatility over the next 12 months (1.0 is unbiased; below 1 the estimator forecast too much risk). *Error* is the mean |log(realised / forecast)| over the benchmark and equal weight. *Corr error* is the mean absolute error of every off-diagonal correlation over the next 36 months, and *stock-bond* the same for the US large cap / intermediate Treasuries pair alone. *Worst pair* is the pair that came out hardest to forecast most often, with its mean error in those years.

| Estimator | Years | Realised / forecast | Error | Corr error | Stock-bond | Worst pair |
|---|---|---|---|---|---|---|
| ledoit_wolf | 25 | 0.85 | 0.373 | 0.22 | 0.35 | long_treasuries / reits (0.64) |
| exponential | 25 | 0.86 | 0.373 | 0.20 | 0.29 | long_treasuries / intl_corporates (0.74) |
| regime_conditional | 21 | 0.90 | 0.363 | 0.24 | 0.39 | short_treasuries / commodities (0.75) |
| recent_volatility | 25 | 0.84 | 0.340 | 0.22 | 0.35 | long_treasuries / reits (0.64) |
| regime_blend | 25 | 0.88 | 0.349 | 0.24 | 0.39 | short_treasuries / commodities (0.70) |

## Choice

**exponential**. The out-of-sample record only weakly separates the estimators on volatility: errors are 0.373 for Ledoit-Wolf and exponential, 0.363 for regime_conditional, 0.349 for regime_blend and 0.340 for recent_volatility. That spread is a few hundredths, so volatility accuracy does not pick a winner. Correlations are where the record does discriminate. Exponential has the lowest matrix-wide corr error (0.20 vs 0.22 for Ledoit-Wolf and recent_volatility, 0.24 for the regime-based estimators) and the lowest stock-bond error (0.29 vs 0.35, and 0.39 for the regime-based estimators). The current evidence also points to a correlation shift. Exponential and regime_conditional show stock-bond correlation of +0.15 and +0.16, while Ledoit-Wolf shows -0.05. Average correlation is 0.44 against 0.33. That is the case the guidance reserves for exponential. The regime call has confidence of only 0.35, which argues against conditioning on the label, so regime_conditional is out. regime_conditional also has the weakest correlation record, and the regime blend inherits it. recent_volatility keeps long-run correlations, would leave the stock-bond sign wrong, and has the worst condition number (25,947) and a risk parity vol of 6.74%. That low figure reflects a calm recent stretch in assets like commodities (8.9% vol vs 19.0%), not a forecast I trust. Exponential's risk parity vol is 8.86% and its benchmark vol 10.37%. That is above the 8% floor and higher than Ledoit-Wolf's 7.62%, so it pushes the risk-based portfolios somewhat toward bonds and makes the floor easier to reach. I did not choose it for that reason. Every estimator forecast too much risk on average (realised/forecast 0.84-0.90), and exponential's 0.86 is in line with the others. Its cost is more estimation noise and a higher condition number (11,551), which is acceptable. The governing IPS is ratified.

*What would change it:* Ledoit-Wolf would become the better choice if the stock-bond correlation reverted toward the long-run -0.05 and the exponential and Ledoit-Wolf matrices converged, or if exponential's correlation advantage (0.20 vs 0.22) vanished in later year-ends. Regime_conditional or regime_blend would be preferred if the macro agent's confidence in late_cycle rose well above 0.35 and their correlation errors (0.24) improved to match or beat exponential's. Recent_volatility would be preferred if volatility-forecast error became the dominant concern and its matrix-conditioning problem (condition number near 26,000) were resolved. A sharp stress event that raised the recession probability would strengthen the case for regime_blend.
