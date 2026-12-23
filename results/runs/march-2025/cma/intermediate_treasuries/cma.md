# CMA — intermediate_treasuries

**Expected return:** 4.36% (3y, nominal, arithmetic)  
**Volatility:** 6.52%  
**Confidence:** medium_high  
**Selection:** custom_blend — bl_equilibrium 10%, survey_consensus 15%, yield_building_block 75%  
**Candidate range:** 4.21% to 6.87% (tight); -0.50pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 6.87 | 0.30 | risk_free_pct +4.20, excess_return_pct +2.67, months +422.00 | +2.67% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.08 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct +1.48, unconditional_excess_return_pct +2.62, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.48% a year (all months +2.62%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.29 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +0.09, market_weight_pct +2.62, risk_aversion +2.50 | Equilibrium excess return +0.09% at a 2.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | 4.21 | 0.50 | survey_pct +4.00, variance_addback_pct +0.21 | SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back. |
| `yield_building_block` | 4.40 | 0.80 | yield_pct +4.19, credit_loss_pct -0.00, variance_addback_pct +0.21 | 4.19% starting yield - 0.00% expected credit loss + 0.21% variance add-back (mean of DGS7, DGS10). |
| `auto_blend` | 4.86 | 0.53 | weight:historical_erp +0.13, weight:regime_adjusted +0.11, weight:bl_equilibrium +0.18, weight:survey_consensus +0.22, weight:yield_building_block +0.36 | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## Judgment

**Regime logic.** The stage-1 regime is late-cycle with stagflationary risk, at low confidence (0.35). For a 7-10 year Treasury that cuts both ways. A 20-35% recession probability argues for falling yields and price gains on roughly 7.5 years of duration. Sticky core inflation and rising short-horizon inflation expectations argue for the 2022-style case, where yields rise and the equity hedge fails. With the regime call this uncertain and the two tails roughly offsetting, I do not tilt away from the starting yield. The regime_adjusted candidate (6.08%) gets no weight. Its late-cycle sample (111 months) comes almost entirely from the 1990-2020 secular decline in yields, so its conditional premium reflects that falling-yield era rather than today's state. The regime_fit signal (-0.13) agrees that late-cycle months have historically been below average for this asset.

**Valuation context.** The starting yield, the mean of DGS7 and DGS10 at 4.19%, is the dominant predictor over a 3-year horizon close to this asset's duration (Key consideration 1). The yield_level signal (+0.54) puts that yield in the upper part of its post-1990 history, so valuation is reasonable rather than stretched. The curve is essentially flat to the 4.20% T-bill, which means there is little roll-down or term premium to add on top of carry. The SPF BOND10 consensus of 4.00% plus the variance add-back (4.21%) independently corroborates a figure near the yield. Black-Litterman's 4.29% is consistent with a near-zero CAPM equilibrium premium for a duration asset that has hedged the equity-heavy market. The historical_erp candidate (6.87%, a 2.67pp excess return) and the 5.27% since-1990 trailing return both come from a sample that started with 8% yields and ended near zero. They embed capital gains that cannot repeat from a 4.2% start, so both are excluded.

**Signal alignment.** The composite signal is mildly positive (+0.18). That is driven by valuation (yield_level +0.54) and by mean reversion (+0.61) after a -2.5% three-year return and a 23% drawdown. Momentum is flat (-0.07), relative momentum is weak (-0.56) and the macro alignment signals are near zero. The positive valuation and reversion signals support anchoring on the yield rather than below it. They are not strong or broad enough to justify leaning toward the higher, backward-looking candidates. I treat the signals as confirming the yield anchor, not as a reason to add return.

**Rationale.** Selection: a custom blend of yield_building_block (75%), survey_consensus (15%) and bl_equilibrium (10%), giving 4.36%. This is below the 4.86% auto-blend and close to the 4.40% yield building block.

Why I depart from the auto-blend: it gives 24% combined weight to historical_erp and regime_adjusted. Both lean on a 1990-2025 sample that was one long fall in yields (Key consideration 2's CRO caveat). Over a horizon near duration, their premia overstate what a 4.19% starting yield can deliver. I set both to zero. The three retained candidates are forward-looking and cluster within 4.21-4.40%, which keeps the estimate close to the starting yield, as Key consideration 1 requires.

Risk notes:
- **Path sensitivity:** with a duration near 7.5 years, a 100bp move in yields is worth roughly ±7% of price (Key consideration 4), so the point estimate is uncertain around a well-anchored centre.
- **Inflation asymmetry:** inflation is the asymmetric downside (Key consideration 5). The 6.52% covariance volatility should be read as a floor in an inflationary state, not a central estimate.
- **Benchmark weight:** this sleeve is 30% of the IPS benchmark (Key consideration 3). An optimistic, history-driven CMA here would distort tracking error for every candidate portfolio, which is another reason to stay at the yield.

The governing IPS is ratified.
