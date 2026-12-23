# CMA — emerging_markets

**Expected return:** 9.75% (3y, nominal, arithmetic)  
**Volatility:** 22.30%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 25%, historical_erp 20%, implied_erp_cape 10%, inverse_gordon 15%, regime_adjusted 30%  
**Candidate range:** 9.01% to 11.43% (tight); -0.29pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 10.72 | 0.50 | risk_free_pct +4.20, excess_return_pct +6.52, months +422.00 | +6.52% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 9.01 | 0.40 | risk_free_pct +4.20, regime_excess_return_pct +4.31, unconditional_excess_return_pct +5.72, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +4.31% a year (all months +5.72%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 9.14 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +4.94, market_weight_pct +1.29, risk_aversion +2.50 | Equilibrium excess return +4.94% at a 1.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 9.83 | 0.29 | dividend_yield_pct +2.94, net_buyback_yield_pct +0.00, real_growth_pct +2.10, inflation_pct +2.30, valuation_change_pct +0.00, variance_addback_pct +2.49 | 2.94% dividends +0.00% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 2.49% variance add-back (dividends from WRDS 2025-02; no buyback data; no long valuation history, drift 0). |
| `implied_erp_cape` | 11.43 | 0.35 | earnings_yield_pct +6.64, inflation_pct +2.30, variance_addback_pct +2.49 | 6.64% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 2.49% variance add-back. |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | – | – | – | unavailable: not applicable to equity |
| `auto_blend` | 10.04 | 0.40 | weight:historical_erp +0.26, weight:regime_adjusted +0.21, weight:bl_equilibrium +0.21, weight:inverse_gordon +0.15, weight:implied_erp_cape +0.18 | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%. |

## Judgment

**Regime logic.** Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). Exhibit 4 says late-cycle should tilt toward regime-adjusted and valuation methods, so regime_adjusted gets the largest weight (0.30). Its forward-looking construction matters here: across 111 past late-cycle months, EM excess returns over the following three years averaged 4.31%, against 5.72% unconditionally. That fits EM's profile of Rates (-), Inflation (-) and Dollar (--). Late-cycle tightening and sticky inflation tend to keep the dollar firm and global liquidity tight, which squeezes local funding and multiples together. Because the regime call is weak and recession probability is only 20-35%, I do not go all the way to the 9.01% floor. Black-Litterman (0.25) provides a second anchor that is independent of the regime and also sits near the low end. This is unhedged equity, so I import no carry or local-rate reasoning from usd_em_debt.

**Valuation context.** EM is the cheapest equity class in the universe, and Exhibit 4 would normally tilt toward valuation methods on that basis. Key consideration 4 argues against reading the cheapness as mispricing. Much of the discount compensates for governance, state ownership, capital controls and China policy risk, and that discount has persisted for years. The paper's judge accordingly marked EM down only about -0.2%. I have no argument for why the discount should close within 3 years, so the valuation-heavy implied_erp_cape (11.43%) gets only 0.10, for three reasons. First, it uses a one-year aggregate WRDS earnings yield rather than a true CAPE, so it is exposed to the semiconductor earnings cycle in Taiwan and Korea at a cyclical point. Second, the aggregate weights China A-shares at full market cap, unlike MSCI EM. Third, it assumes earnings convert fully to shareholder returns, which dilution in EM has historically prevented. inverse_gordon (9.83%) gets a modest 0.15. It uses dividends only with net buybacks set to zero, so it ignores dilution; it applies US SPF growth; and it carries no valuation-reversion term. Its confidence is low, but it is a cash-flow cross-check.

**Signal alignment.** Signals are close to neutral, with a composite of +0.05. Two technical readings are mildly positive: mean reversion (+0.33) after a poor 36-month run of -0.15% a year, and relative momentum (+0.33). The macro alignments are all near zero, and regime_fit is -0.10, consistent with late-cycle underperformance. Trend is slightly negative (-0.07). Nothing in the signals argues for leaning to the top of the range, so the estimate stays modestly below the auto-blend. The positive technical readings and the 1-year recovery (+10.6%) are reasons not to cut to the regime-adjusted floor. The dollar and global liquidity are the dominant short-run drivers, and the signal set does not score them directly. That is a source of uncertainty in both directions.

**Rationale.** Final estimate: 9.75% (custom blend, within the 9.01-11.43 range). Dispersion is tight at 2.42pp, so the choice turns mainly on tilting within a narrow band. The result sits about 0.3pp below the confidence-weighted auto-blend of 10.04%, consistent with the paper's small markdown for EM.

Why the tilt is downward:
- The late-cycle regime favours regime_adjusted and BL, both near 9.0-9.1%.
- historical_erp (10.72%, weight 0.20) is backward-looking and leans on the 2000s EM boom. Realised returns over the last 10 years were only 2.84% a year, so I under-weight it relative to its confidence.
- implied_erp_cape is cut to 0.10 because the cheapness reflects persistent governance, state-ownership and capital-controls discounts that I do not expect to close in 3 years. Its earnings input is also cyclical and China-A-share-weighted.

Risk context:
- At 22.3% volatility, the highest in the universe, the estimate implies a Sharpe of about 0.25 over the 4.20% T-bill. That is in line with EM's long-run realised Sharpe of about 0.30, so it is not presented as an attractive risk-adjusted bet.
- Risk-based construction methods will size EM small regardless.
- The position is essentially China policy plus the semiconductor cycle, with the dollar as the swing factor.

Confidence is medium. The tight dispersion supports the level, but the regime call is low-confidence and the valuation inputs are proxies. The governing IPS is ratified.
