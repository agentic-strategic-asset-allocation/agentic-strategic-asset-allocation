# CMA validation as of 2025-03-31

Overall: **WARN**. Estimates checked: judged CMAs. Ranges: `config/cma_validation.yaml`.

| asset | estimate % | source | vol % | candidate range | status | warnings |
|---|---|---|---|---|---|---|
| us_large_cap | 7.53 | judge | 14.9 | 4.4-12.6 | pass | - |
| us_small_cap | 9.69 | judge | 19.6 | 8.0-12.3 | pass | - |
| us_value | 9.91 | judge | 15.0 | 8.2-11.9 | pass | - |
| us_growth | 8.00 | judge | 16.9 | 6.1-13.5 | pass | - |
| intl_developed | 8.13 | judge | 16.2 | 7.1-9.4 | pass | - |
| emerging_markets | 9.75 | judge | 22.3 | 9.0-11.4 | pass | - |
| short_treasuries | 4.00 | judge | 1.7 | 4.0-5.1 | WARN | implied Sharpe: -0.12 at 1.7% volatility, T-bill 4.20% |
| intermediate_treasuries | 4.36 | judge | 6.5 | 4.2-6.9 | pass | - |
| long_treasuries | 5.36 | judge | 12.5 | 4.4-7.7 | pass | - |
| ig_corporates | 5.39 | judge | 7.2 | 5.2-7.2 | pass | - |
| hy_corporates | 5.60 | judge | 8.6 | 5.3-8.1 | pass | - |
| intl_sovereigns | 3.88 | judge | 8.5 | 3.4-5.7 | pass | - |
| intl_corporates | 5.01 | judge | 9.2 | 4.8-6.4 | pass | - |
| usd_em_debt | 6.73 | judge | 14.3 | 5.8-10.8 | pass | - |
| reits | 9.06 | judge | 19.2 | 6.2-12.6 | pass | - |
| gold | 6.05 | judge | 17.5 | 5.3-10.3 | pass | - |
| commodities | 6.14 | judge | 19.0 | 5.7-7.8 | pass | - |
| cash | 3.79 | judge | 0.6 | 3.2-4.2 | pass | - |

## Cross-section

- **return rises with risk** (pass): rank correlation 0.85 across 18 assets (minimum 0.3)
- **risky assets beat cash** (pass): every risky asset is above cash

## Every check

- **us_large_cap**: plausible range pass (7.53% vs [2, 15] for equity); implied Sharpe pass (0.22 at 14.9% volatility, T-bill 4.20%); paper Exhibit 8 pass (+0.73pp from the paper's judge value 6.8% (March 2026))
- **us_small_cap**: plausible range pass (9.69% vs [2, 15] for equity); implied Sharpe pass (0.28 at 19.6% volatility, T-bill 4.20%); paper Exhibit 8 pass (+1.49pp from the paper's judge value 8.2% (March 2026))
- **us_value**: plausible range pass (9.91% vs [2, 15] for equity); implied Sharpe pass (0.38 at 15.0% volatility, T-bill 4.20%); paper Exhibit 8 pass (+2.41pp from the paper's judge value 7.5% (March 2026))
- **us_growth**: plausible range pass (8.00% vs [2, 15] for equity); implied Sharpe pass (0.23 at 16.9% volatility, T-bill 4.20%); paper Exhibit 8 pass (+1.80pp from the paper's judge value 6.2% (March 2026))
- **intl_developed**: plausible range pass (8.13% vs [2, 15] for equity); implied Sharpe pass (0.24 at 16.2% volatility, T-bill 4.20%); paper Exhibit 8 pass (+1.43pp from the paper's judge value 6.7% (March 2026))
- **emerging_markets**: plausible range pass (9.75% vs [2, 15] for equity); implied Sharpe pass (0.25 at 22.3% volatility, T-bill 4.20%); paper Exhibit 8 pass (+1.55pp from the paper's judge value 8.2% (March 2026))
- **short_treasuries**: plausible range pass (4.00% vs [0, 12] for fixed_income); yield anchor pass (+0.04pp from the yield building block (3.96%)); implied Sharpe WARN (-0.12 at 1.7% volatility, T-bill 4.20%)
- **intermediate_treasuries**: plausible range pass (4.36% vs [0, 12] for fixed_income); yield anchor pass (-0.04pp from the yield building block (4.40%)); implied Sharpe pass (0.02 at 6.5% volatility, T-bill 4.20%)
- **long_treasuries**: plausible range pass (5.36% vs [0, 12] for fixed_income); yield anchor pass (-0.07pp from the yield building block (5.43%)); implied Sharpe pass (0.09 at 12.5% volatility, T-bill 4.20%)
- **ig_corporates**: plausible range pass (5.39% vs [0, 12] for fixed_income); yield anchor pass (+0.08pp from the yield building block (5.31%)); implied Sharpe pass (0.16 at 7.2% volatility, T-bill 4.20%)
- **hy_corporates**: plausible range pass (5.60% vs [0, 12] for fixed_income); yield anchor pass (+0.26pp from the yield building block (5.34%)); implied Sharpe pass (0.16 at 8.6% volatility, T-bill 4.20%)
- **intl_sovereigns**: plausible range pass (3.88% vs [0, 12] for fixed_income); yield anchor pass (+0.52pp from the yield building block (3.36%)); implied Sharpe pass (-0.04 at 8.5% volatility, T-bill 4.20%)
- **intl_corporates**: plausible range pass (5.01% vs [0, 12] for fixed_income); yield anchor pass (+0.17pp from the yield building block (4.84%)); implied Sharpe pass (0.09 at 9.2% volatility, T-bill 4.20%)
- **usd_em_debt**: plausible range pass (6.73% vs [0, 12] for fixed_income); yield anchor pass (+0.96pp from the yield building block (5.77%)); implied Sharpe pass (0.18 at 14.3% volatility, T-bill 4.20%)
- **reits**: plausible range pass (9.06% vs [0, 15] for real_assets); implied Sharpe pass (0.25 at 19.2% volatility, T-bill 4.20%); paper Exhibit 8 pass (+0.76pp from the paper's judge value 8.3% (March 2026))
- **gold**: plausible range pass (6.05% vs [0, 15] for real_assets); implied Sharpe pass (0.11 at 17.5% volatility, T-bill 4.20%)
- **commodities**: plausible range pass (6.14% vs [0, 15] for real_assets); implied Sharpe pass (0.10 at 19.0% volatility, T-bill 4.20%)
- **cash**: plausible range pass (3.79% vs [0, 8] for cash); yield anchor pass (-0.41pp from the yield building block (4.20%))
