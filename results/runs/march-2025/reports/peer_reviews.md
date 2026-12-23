# Peer Reviews

As of 2025-03-31. 30 reviews, seed **461512445** (14 intra-category, 16 inter-category).

| reviewed | reviews | mean score | reviewers (score) | technical errors |
|---|---|---|---|---|
| adversarial_diversifier | 2 | 0.32 | cvar_minimization (0.35, intra), tail_risk_parity (0.30, intra) | 0 |
| black_litterman | 2 | 0.53 | max_sharpe (0.55, intra), adversarial_diversifier (0.50, inter) | 1 |
| cvar_minimization | 2 | 0.57 | adversarial_diversifier (0.60, intra), equal_weight (0.55, inter) | 1 |
| equal_weight | 2 | 0.54 | volatility_targeting (0.55, intra), maximum_diversification (0.52, inter) | 0 |
| hierarchical_risk_parity | 2 | 0.59 | maximum_diversification (0.60, intra), black_litterman (0.58, inter) | 0 |
| inverse_variance | 2 | 0.56 | equal_weight (0.62, intra), pc_researcher (0.50, inter) | 0 |
| inverse_volatility | 2 | 0.57 | market_cap_weight (0.60, intra), max_sharpe (0.55, inter) | 4 |
| market_cap_weight | 2 | 0.43 | inverse_volatility (0.45, intra), tail_risk_parity (0.40, inter) | 3 |
| max_sharpe | 2 | 0.57 | resampled_efficient_frontier (0.60, intra), cvar_minimization (0.55, inter) | 0 |
| maximum_diversification | 2 | 0.55 | hierarchical_risk_parity (0.58, intra), risk_parity (0.52, intra) | 1 |
| pc_researcher | 2 | 0.36 | market_cap_weight (0.38, inter), inverse_volatility (0.35, inter) | 3 |
| resampled_efficient_frontier | 2 | 0.56 | black_litterman (0.56, intra), inverse_variance (0.55, inter) | 0 |
| risk_parity | 2 | 0.61 | resampled_efficient_frontier (0.60, inter), volatility_targeting (0.62, inter) | 1 |
| tail_risk_parity | 2 | 0.60 | pc_researcher (0.60, inter), hierarchical_risk_parity (0.60, inter) | 2 |
| volatility_targeting | 2 | 0.43 | inverse_variance (0.40, intra), risk_parity (0.45, inter) | 3 |

## Substitutions

- **pc_researcher**: pc_researcher has no other member in this run, so the intra-category review is substituted with a second inter-category review
