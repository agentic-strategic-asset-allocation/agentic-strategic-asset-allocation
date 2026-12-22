# CMA validation as of 2026-12-21

Overall: **pass**. Estimates checked: judged CMAs. Ranges: `config/cma_validation.yaml`.

| asset | estimate % | source | vol % | candidate range | status | warnings |
|---|---|---|---|---|---|---|
| us_large_cap | 7.51 | judge | 14.7 | 3.8-13.1 | pass | - |
| us_small_cap | 9.59 | judge | 19.4 | 6.8-12.5 | pass | - |
| us_value | 9.54 | judge | 14.8 | 8.2-12.3 | pass | - |
| us_growth | 8.83 | judge | 16.9 | 8.0-13.9 | pass | - |
| intl_developed | 8.45 | judge | 16.0 | 7.9-9.7 | pass | - |
| emerging_markets | 9.54 | judge | 22.1 | 7.8-27.7 | pass | - |
| short_treasuries | 4.65 | judge | 1.7 | 4.3-5.1 | pass | - |
| intermediate_treasuries | 4.98 | judge | 6.5 | 4.2-6.8 | pass | - |
| long_treasuries | 5.84 | judge | 12.4 | 4.4-8.5 | pass | - |
| ig_corporates | 5.98 | judge | 7.1 | 5.2-7.0 | pass | - |
| hy_corporates | 6.46 | judge | 8.4 | 6.0-8.0 | pass | - |
| intl_sovereigns | 4.35 | judge | 8.4 | 3.8-5.6 | pass | - |
| intl_corporates | 5.46 | judge | 9.2 | 4.7-6.3 | pass | - |
| usd_em_debt | 7.44 | judge | 14.0 | 6.7-10.6 | pass | - |
| reits | 9.30 | judge | 19.0 | 7.7-12.3 | pass | - |
| gold | 5.87 | judge | 17.9 | 5.5-8.7 | pass | - |
| commodities | 5.81 | judge | 19.2 | 4.8-6.5 | pass | - |
| cash | 3.83 | judge | 0.6 | 3.0-4.3 | pass | - |

## Cross-section

- **return rises with risk** (pass): rank correlation 0.74 across 18 assets (minimum 0.3)
- **risky assets beat cash** (pass): every risky asset is above cash

## Every check

- **us_large_cap**: plausible range pass (7.51% vs [2, 15] for equity); implied Sharpe pass (0.22 at 14.7% volatility, T-bill 4.28%); paper Exhibit 8 pass (+0.71pp from the paper's judge value 6.8% (March 2026))
- **us_small_cap**: plausible range pass (9.59% vs [2, 15] for equity); implied Sharpe pass (0.27 at 19.4% volatility, T-bill 4.28%); paper Exhibit 8 pass (+1.39pp from the paper's judge value 8.2% (March 2026))
- **us_value**: plausible range pass (9.54% vs [2, 15] for equity); implied Sharpe pass (0.36 at 14.8% volatility, T-bill 4.28%); paper Exhibit 8 pass (+2.04pp from the paper's judge value 7.5% (March 2026))
- **us_growth**: plausible range pass (8.83% vs [2, 15] for equity); implied Sharpe pass (0.27 at 16.9% volatility, T-bill 4.28%); paper Exhibit 8 pass (+2.63pp from the paper's judge value 6.2% (March 2026))
- **intl_developed**: plausible range pass (8.45% vs [2, 15] for equity); implied Sharpe pass (0.26 at 16.0% volatility, T-bill 4.28%); paper Exhibit 8 pass (+1.75pp from the paper's judge value 6.7% (March 2026))
- **emerging_markets**: plausible range pass (9.54% vs [2, 15] for equity); implied Sharpe pass (0.24 at 22.1% volatility, T-bill 4.28%); paper Exhibit 8 pass (+1.34pp from the paper's judge value 8.2% (March 2026))
- **short_treasuries**: plausible range pass (4.65% vs [0, 12] for fixed_income); yield anchor pass (-0.06pp from the yield building block (4.71%)); implied Sharpe pass (0.22 at 1.7% volatility, T-bill 4.28%)
- **intermediate_treasuries**: plausible range pass (4.98% vs [0, 12] for fixed_income); yield anchor pass (-0.08pp from the yield building block (5.06%)); implied Sharpe pass (0.11 at 6.5% volatility, T-bill 4.28%)
- **long_treasuries**: plausible range pass (5.84% vs [0, 12] for fixed_income); yield anchor pass (-0.25pp from the yield building block (6.09%)); implied Sharpe pass (0.13 at 12.4% volatility, T-bill 4.28%)
- **ig_corporates**: plausible range pass (5.98% vs [0, 12] for fixed_income); yield anchor pass (-0.08pp from the yield building block (6.06%)); implied Sharpe pass (0.24 at 7.1% volatility, T-bill 4.28%)
- **hy_corporates**: plausible range pass (6.46% vs [0, 12] for fixed_income); yield anchor pass (+0.01pp from the yield building block (6.45%)); implied Sharpe pass (0.26 at 8.4% volatility, T-bill 4.28%)
- **intl_sovereigns**: plausible range pass (4.35% vs [0, 12] for fixed_income); yield anchor pass (-0.06pp from the yield building block (4.41%)); implied Sharpe pass (0.01 at 8.4% volatility, T-bill 4.28%)
- **intl_corporates**: plausible range pass (5.46% vs [0, 12] for fixed_income); yield anchor pass (-0.27pp from the yield building block (5.73%)); implied Sharpe pass (0.13 at 9.2% volatility, T-bill 4.28%)
- **usd_em_debt**: plausible range pass (7.44% vs [0, 12] for fixed_income); yield anchor pass (+0.73pp from the yield building block (6.71%)); implied Sharpe pass (0.23 at 14.0% volatility, T-bill 4.28%)
- **reits**: plausible range pass (9.30% vs [0, 15] for real_assets); implied Sharpe pass (0.26 at 19.0% volatility, T-bill 4.28%); paper Exhibit 8 pass (+1.00pp from the paper's judge value 8.3% (March 2026))
- **gold**: plausible range pass (5.87% vs [0, 15] for real_assets); implied Sharpe pass (0.09 at 17.9% volatility, T-bill 4.28%)
- **commodities**: plausible range pass (5.81% vs [0, 15] for real_assets); implied Sharpe pass (0.08 at 19.2% volatility, T-bill 4.28%)
- **cash**: plausible range pass (3.83% vs [0, 8] for cash); yield anchor pass (-0.45pp from the yield building block (4.28%))
