# Scenarios

Exhibit 3 step 8: "Scenario analysis (bull/bear from method range)". The bounds are the
extreme available candidates, the base is the judge's estimate. The spread is the
methodological disagreement the judge resolved, not a stress test.

| Asset | Bear | Base | Bull | Spread | Bear method | Bull method | Candidates |
|---|---:|---:|---:|---:|---|---|---:|
| us_large_cap | 4.45% | 7.53% | 12.60% | 8.15pp | `inverse_gordon` | `historical_erp` | 7 |
| us_growth | 6.06% | 8.00% | 13.45% | 7.39pp | `implied_erp_cape` | `historical_erp` | 6 |
| reits | 6.20% | 9.06% | 12.55% | 6.35pp | `implied_erp_cape` | `historical_erp` | 6 |
| usd_em_debt | 5.77% | 6.73% | 10.78% | 5.01pp | `yield_building_block` | `historical_erp` | 5 |
| gold | 5.31% | 6.05% | 10.32% | 5.01pp | `bl_equilibrium` | `regime_adjusted` | 4 |
| us_small_cap | 8.04% | 9.69% | 12.26% | 4.22pp | `inverse_gordon` | `historical_erp` | 5 |
| us_value | 8.24% | 9.91% | 11.89% | 3.65pp | `bl_equilibrium` | `historical_erp` | 6 |
| long_treasuries | 4.35% | 5.36% | 7.73% | 3.38pp | `bl_equilibrium` | `historical_erp` | 5 |
| hy_corporates | 5.34% | 5.60% | 8.11% | 2.77pp | `yield_building_block` | `historical_erp` | 5 |
| intermediate_treasuries | 4.21% | 4.36% | 6.87% | 2.66pp | `survey_consensus` | `historical_erp` | 6 |
| emerging_markets | 9.01% | 9.75% | 11.43% | 2.42pp | `regime_adjusted` | `implied_erp_cape` | 6 |
| intl_developed | 7.08% | 8.13% | 9.45% | 2.37pp | `regime_adjusted` | `implied_erp_cape` | 6 |
| intl_sovereigns | 3.36% | 3.88% | 5.68% | 2.32pp | `yield_building_block` | `historical_erp` | 5 |
| commodities | 5.70% | 6.14% | 7.82% | 2.12pp | `historical_erp` | `regime_adjusted` | 4 |
| ig_corporates | 5.19% | 5.39% | 7.16% | 1.97pp | `bl_equilibrium` | `historical_erp` | 5 |
| intl_corporates | 4.84% | 5.01% | 6.37% | 1.53pp | `yield_building_block` | `historical_erp` | 5 |
| short_treasuries | 3.96% | 4.00% | 5.14% | 1.18pp | `yield_building_block` | `historical_erp` | 5 |
| cash | 3.17% | 3.79% | 4.20% | 1.03pp | `survey_consensus` | `bl_equilibrium` | 6 |

Widest: **us_large_cap** at 8.15pp. Narrowest: **cash** at 1.03pp. A point estimate carries very different weight across that difference.
