# Covariance as of 2026-12-21

Chosen estimator: **ledoit_wolf**, 402 months (1993-06-30 to 2026-11-30), shrinkage 0.05.

| Estimator | Months | Avg correlation | Condition number | Positive definite |
|---|---|---|---|---|
| sample | 402 | 0.33 | 9,979 | yes |
| ledoit_wolf | 402 | 0.33 | 7,949 | yes |
| exponential | 402 | 0.42 | 10,948 | yes |
| recent_volatility | 402 | 0.33 | 90,696 | yes |
| regime_conditional | 163 | 0.40 | 6,595 | yes |
| regime_blend | 383 | 0.34 | 10,018 | yes |

## Annualised volatility by estimator (%)

| Asset | sample | ledoit_wolf | exponential | recent_volatility | regime_conditional | regime_blend |
|---|---|---|---|---|---|---|
| us_large_cap | 14.8 | 14.7 | 14.8 | 12.5 | 14.0 | 17.9 |
| us_small_cap | 19.5 | 19.4 | 20.0 | 16.2 | 19.1 | 23.1 |
| us_value | 14.8 | 14.8 | 14.9 | 11.4 | 13.8 | 18.0 |
| us_growth | 17.0 | 16.9 | 17.6 | 18.6 | 16.9 | 20.8 |
| intl_developed | 16.0 | 16.0 | 15.2 | 11.7 | 14.6 | 19.1 |
| emerging_markets | 22.2 | 22.1 | 18.8 | 20.7 | 19.7 | 25.2 |
| short_treasuries | 1.7 | 1.7 | 1.6 | 1.5 | 1.8 | 1.9 |
| intermediate_treasuries | 6.5 | 6.5 | 6.7 | 6.3 | 6.7 | 7.1 |
| long_treasuries | 12.4 | 12.4 | 13.6 | 12.0 | 13.1 | 13.9 |
| ig_corporates | 7.1 | 7.1 | 8.0 | 6.3 | 7.5 | 9.0 |
| hy_corporates | 8.4 | 8.4 | 7.7 | 4.2 | 6.9 | 12.1 |
| intl_sovereigns | 8.4 | 8.4 | 8.9 | 7.1 | 9.0 | 9.4 |
| intl_corporates | 9.2 | 9.2 | 10.0 | 7.6 | 9.8 | 10.3 |
| usd_em_debt | 14.0 | 14.0 | 10.2 | 6.9 | 10.4 | 15.7 |
| reits | 19.0 | 19.0 | 18.4 | 14.6 | 16.2 | 25.2 |
| gold | 17.9 | 17.9 | 17.6 | 25.1 | 16.3 | 18.0 |
| commodities | 19.2 | 19.2 | 18.7 | 26.3 | 17.9 | 22.4 |
| cash | 0.6 | 0.6 | 0.6 | 0.2 | 0.6 | 0.6 |

Ledoit-Wolf shrinks correlations toward their average while keeping each asset's own variance; exponential weighting reacts faster to a change in volatility regime; regime-conditional pools only the months the macro agent labelled with the current regime. See `src/saa/skills/covariance/SKILL.md`.

## Out-of-sample record (decision 63)

Fitted at each year-end on data to that date only. *Realised / forecast* is the median ratio for the IPS benchmark's volatility over the next 12 months (1.0 is unbiased; below 1 the estimator forecast too much risk). *Error* is the mean |log(realised / forecast)| over the benchmark and equal weight. *Corr error* is the mean absolute error of every off-diagonal correlation over the next 36 months, and *stock-bond* the same for the US large cap / intermediate Treasuries pair alone. *Worst pair* is the pair that came out hardest to forecast most often, with its mean error in those years.

| Estimator | Years | Realised / forecast | Error | Corr error | Stock-bond | Worst pair |
|---|---|---|---|---|---|---|
| ledoit_wolf | 26 | 0.83 | 0.380 | 0.22 | 0.36 | long_treasuries / reits (0.64) |
| exponential | 26 | 0.83 | 0.385 | 0.20 | 0.30 | long_treasuries / intl_corporates (0.74) |
| regime_conditional | 22 | 0.90 | 0.365 | 0.24 | 0.39 | short_treasuries / commodities (0.74) |
| recent_volatility | 26 | 0.82 | 0.346 | 0.22 | 0.36 | long_treasuries / reits (0.64) |
| regime_blend | 26 | 0.86 | 0.356 | 0.24 | 0.40 | intl_developed / long_treasuries (0.85) |

## Choice

**ledoit_wolf**. The out-of-sample record does not pick a clear winner, so stability is the tie-breaker. Volatility errors run from 0.346 (recent_volatility) to 0.385 (exponential), with Ledoit-Wolf at 0.380. Every estimator over-forecast benchmark risk, with realised/forecast of 0.82-0.90. Correlation errors are 0.20-0.24, with exponential best at 0.20 against Ledoit-Wolf's 0.22. The gaps are only a few hundredths. Regime-conditional is not supported. The late_cycle call has only 0.32 confidence, the macro note calls it borderline, and the rule-based prior is expansion. Conditioning on that label would treat an uncertain call as certain. Its record is also weaker on correlations (0.24) and stock-bond (0.39), and it rests on 163 months. Regime_blend has a better volatility error (0.356) but is worse on correlations (0.24), has the worst stock-bond error (0.40), and its worst pair is a 0.85 error. It also raises benchmark volatility to 11.33%, mostly by giving 28% weight to recession, which is a lot of stress for a flat-growth backdrop. Recent_volatility has the best volatility error (0.346), but its condition number is 90,696 against 7,949. It also cuts risk-parity volatility to 6.36%, and its gold and commodity volatilities jump to 25-26%, which would make the matrix unstable for optimisers. Exponential has the best correlation record, with stock-bond error of 0.30 against 0.36. It also shows stock-bond correlation of +0.13 against -0.04 for Ledoit-Wolf, which could be a recent shift. But its volatility error is slightly worse, and the evidence of a regime shift is not strong enough to override the tie-breaker. Ledoit-Wolf gives a benchmark volatility of 9.36% and a risk-parity volatility of 7.56%. That is just below the 8% floor, so the risk-based portfolios will lean somewhat less toward bonds than under exponential (8.42%) or blend (9.00%), and the CIO's repair gap is modest. I did not choose this estimator to make the IPS easier to meet. It was chosen for its stability and the lack of a decisive alternative.

*What would change it:* Exponential would become the better choice if the stock-bond correlation stays positive (+0.13 under exponential against -0.04 under Ledoit-Wolf) and its correlation-error edge (0.20 against 0.22) widens in later years. Regime_conditional or regime_blend would be favoured if the macro agent's confidence in late_cycle rose well above 0.32, or if the recession probability moved decisively in either direction, and their records improved on correlation and stock-bond error. Recent_volatility would be favoured if its condition number came down from 90,696 and its volatility-error advantage (0.346 against 0.380) widened, or if a turbulent period made recent volatility the dominant risk. A sharp rise in realised benchmark volatility would also strengthen the case for the more reactive estimators.
