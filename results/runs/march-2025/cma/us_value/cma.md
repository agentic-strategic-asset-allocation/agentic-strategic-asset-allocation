# CMA — us_value

**Expected return:** 9.91% (3y, nominal, arithmetic)  
**Volatility:** 15.01%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 10%, historical_erp 10%, implied_erp_cape 20%, inverse_gordon 35%, regime_adjusted 25%  
**Candidate range:** 8.24% to 11.89% (moderate); -0.12pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 11.89 | 0.50 | risk_free_pct +4.20, excess_return_pct +7.69, months +422.00 | +7.69% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.27 | 0.40 | risk_free_pct +4.20, regime_excess_return_pct +5.41, unconditional_excess_return_pct +7.31, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.41% a year (all months +7.31%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 8.24 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +4.04, market_weight_pct +4.94, risk_aversion +2.50 | Equilibrium excess return +4.04% at a 4.9% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 9.89 | 0.42 | dividend_yield_pct +2.00, net_buyback_yield_pct +2.37, real_growth_pct +2.10, inflation_pct +2.30, valuation_change_pct +0.00, variance_addback_pct +1.13 | 2.00% dividends +2.37% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.13% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | 9.33 | 0.35 | earnings_yield_pct +5.90, inflation_pct +2.30, variance_addback_pct +1.13 | 5.90% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.13% variance add-back. |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | – | – | – | unavailable: not applicable to equity |
| `auto_blend` | 10.03 | 0.42 | weight:historical_erp +0.24, weight:regime_adjusted +0.19, weight:bl_equilibrium +0.19, weight:inverse_gordon +0.20, weight:implied_erp_cape +0.17 | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## Judgment

**Regime logic.** Stage 1 calls late-cycle with stagflationary risk, but at low confidence (0.35) and with a 20-35% recession probability. Exhibit 4 tilts late-cycle judgments toward valuation and regime-adjusted methods. I give the regime-adjusted candidate (10.27%) a quarter of the weight and do not lean on it harder, because the regime call is weak. Its forward-looking construction is sound: it uses excess returns over the three years after past late-cycle months, 5.41% against 7.31% unconditionally, and shrinks that by credibility. Value's sector mix also shapes how this regime plays out. Financials (bank net interest margins), energy (oil) and industrials dominate the index. A late cycle with sticky inflation and no rate cuts is a better backdrop for this short-duration sleeve than for growth, consistent with its positive Rates and Inflation sensitivity. An outright downturn would still hit financials and cyclicals hard. That two-sided risk argues for a central estimate below the long-run historical figure, not one at either extreme.

**Valuation context.** Consideration 4 applies directly. Dividends plus net buybacks (2.00% + 2.37%) make up a larger share of value's expected return than for the other equity sleeves. That makes the inverse-Gordon build, at 9.89% with WRDS net payout as of 2025-02, the most reliable single anchor here, so it carries the largest weight (35%). Its valuation-change term is zero because there is no long valuation history for this sleeve. I accept that rather than imposing a reversion view. The earnings-yield method (9.33%) uses an aggregate WRDS E/P of 5.90%, about a 17x multiple. That is a credible level for value rather than a stretched one, and it corroborates the Gordon figure, so it gets 20%. On consideration 3, I do not treat a wide book-based value-growth spread as a cheapness signal to be harvested. Part of that spread reflects book value's failure to capture intangible capital, which is concentrated in growth names. So I add no value-spread mean-reversion premium on top of the cash-flow methods. Valuations are neither stretched nor clearly cheap in cash-flow terms, so I keep the estimate near the yield-based methods.

**Signal alignment.** The composite signal is mildly positive (+0.18), driven almost entirely by technicals: relative momentum +0.67 (value ranks well against the other 17 assets) and 12-1 momentum +0.22. The macro alignment signals are near zero. Value's measured correlations with the growth, inflation and policy scores are tiny, so today's stagflation-leaning scores say little in either direction. Momentum supports not cutting the estimate below the yield-based anchors. It is a 1-year signal, though, and the 3-year horizon is longer than momentum's usual persistence. I therefore use it as confirmation of a mid-range estimate and do not add an upward tilt toward the 11.89% historical figure. The 3-year realised return of 8.47% also sits below the since-1990 9.65%, a reminder that recent strength is short-lived.

**Rationale.** Final estimate 9.91%, within the moderate 3.65pp candidate range of 8.24% to 11.89%, and close to but slightly below the 10.03% auto-blend. Weights:
- Inverse-Gordon, 35%: favoured per consideration 4, since payout is a large share of value's return.
- Regime-adjusted, 25%: reflects the late-cycle tilt, capped because the regime confidence is low.
- Implied earnings yield, 20%: a valuation cross-check.
- Historical ERP, 10%: cut from the blend's 24%. Its 7.69% excess return comes from a 1990-2025 sample that its own realised history (9.65% total since 1990) undercuts.
- Black-Litterman, 10%: cut to 10%. It rests on a 4.9% ETF-AUM weight, a proxy for value's market size, and it ignores the double-counting of names split across the Russell Value and Growth indices (consideration 5).
The implied excess return of about 5.7% over a 4.20% T-bill, at 15.0% volatility, gives a Sharpe ratio near 0.38. That is plausible for a cyclical equity sleeve. Consideration 1 holds: nothing in the estimate implies value is hurt by higher rates. Consideration 2 is reflected in the regime discussion: the return partly depends on bank margins and oil, not only on a style premium. Governing IPS status: ratified.
