# Vote tally

15 ballots. Regime **late_cycle**: vote weight 0.50, metric weight 0.50. Composite rescaled 1.000 (top) to 0.000 (bottom), as Exhibit 9.

| rank | agent | family | vote points | metric | composite | shortlist |
|---|---|---|---|---|---|---|
| 1 | resampled_efficient_frontier | return_optimized | 64 | 0.724 | 1.000 | yes |
| 2 | risk_parity | risk_structured | 60 | 0.647 | 0.906 | yes |
| 3 | cvar_minimization | non_traditional | 38 | 0.689 | 0.739 | yes |
| 4 | tail_risk_parity | non_traditional | 40 | 0.602 | 0.692 | yes |
| 5 | inverse_variance | heuristic | 16 | 0.595 | 0.469 | yes |
| 6 | inverse_volatility | heuristic | 5 | 0.660 | 0.420 |  |
| 7 | equal_weight | heuristic | 0 | 0.682 | 0.391 |  |
| 8 | black_litterman | return_optimized | 0 | 0.676 | 0.387 |  |
| 9 | volatility_targeting | heuristic | 0 | 0.658 | 0.373 |  |
| 10 | max_sharpe | return_optimized | 0 | 0.639 | 0.358 |  |
| 11 | market_cap_weight | heuristic | -2 | 0.636 | 0.338 |  |
| 12 | hierarchical_risk_parity | risk_structured | 2 | 0.545 | 0.305 |  |
| 13 | maximum_diversification | risk_structured | 0 | 0.434 | 0.203 |  |
| 14 | pc_researcher | pc_researcher | -8 | 0.265 | 0.003 |  |
| 15 | adversarial_diversifier | non_traditional | -20 | 0.404 | 0.000 |  |

Shortlist (4 of 4 families): resampled_efficient_frontier, risk_parity, cvar_minimization, tail_risk_parity, inverse_variance.

## Dissent

- **adversarial_diversifier** was bottom-flagged on 10 of 15 ballots.
