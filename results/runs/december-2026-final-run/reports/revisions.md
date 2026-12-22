# Revisions of the shortlist

As of 2026-12-21. Shortlist: risk_parity, cvar_minimization, inverse_volatility, black_litterman, tail_risk_parity.

| agent | levers | turnover | vol % before → after | Sharpe before → after | eff. N before → after | IPS after |
|---|---|---|---|---|---|---|
| risk_parity | shrunk 30% of the way toward equal weight | 7.2% | 7.56 → 7.76 | 0.36 → 0.36 | 14.3 → 16.3 | FAIL |
| cvar_minimization | shrunk 25% of the way toward equal weight | 20.8% | 8.00 → 7.96 | 0.31 → 0.33 | 2.7 → 6.4 | FAIL |
| inverse_volatility | no change | 0.0% | 8.02 → 8.02 | 0.36 → 0.36 | 14.8 → 14.8 | pass |
| black_litterman | no change | 0.0% | 8.00 → 8.00 | 0.38 → 0.38 | 5.0 → 5.0 | pass |
| tail_risk_parity | excluded cash, short_treasuries; capped every weight at 12%; shrunk 25% of the way toward equal weight | 5.1% | 7.66 → 8.08 | 0.35 → 0.36 | 14.4 → 15.1 | pass |
