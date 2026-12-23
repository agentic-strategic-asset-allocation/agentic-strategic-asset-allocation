# Revisions of the shortlist

As of 2025-03-31. Shortlist: resampled_efficient_frontier, risk_parity, cvar_minimization, tail_risk_parity, inverse_variance.

| agent | levers | turnover | vol % before → after | Sharpe before → after | eff. N before → after | IPS after |
|---|---|---|---|---|---|---|
| resampled_efficient_frontier | shrunk 20% of the way toward equal weight | 6.3% | 8.00 → 8.25 | 0.35 → 0.34 | 13.0 → 14.9 | pass |
| risk_parity | no change | 0.0% | 8.86 → 8.86 | 0.28 → 0.28 | 14.7 → 14.7 | pass |
| cvar_minimization | capped every weight at 35%; shrunk 25% of the way toward equal weight | 18.3% | 8.00 → 8.22 | 0.25 → 0.27 | 3.8 → 8.0 | pass |
| tail_risk_parity | shrunk 25% of the way toward equal weight | 6.1% | 8.90 → 8.97 | 0.27 → 0.28 | 14.4 → 16.1 | pass |
| inverse_variance | excluded hy_corporates | 12.3% | 8.45 → 8.64 | 0.25 → 0.25 | 12.7 → 11.9 | pass |
