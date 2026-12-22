# CMA — short_treasuries

**Expected return:** 4.65% (3y, nominal, arithmetic)  
**Volatility:** 1.69%  
**Confidence:** high  
**Selection:** custom_blend — bl_equilibrium 15%, yield_building_block 85%  
**Candidate range:** 4.28% to 5.13% (tight); -0.08pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 5.13 | 0.30 | risk_free_pct +4.28, excess_return_pct +0.85, months +443.00 | +0.85% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 5.04 | 0.25 | risk_free_pct +4.28, regime_excess_return_pct +0.79, unconditional_excess_return_pct +0.68, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +0.79% a year (all months +0.68%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 4.28 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct -0.00, market_weight_pct +1.70, risk_aversion +2.50 | Equilibrium excess return -0.00% at a 1.7% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.71 | 0.80 | yield_pct +4.70, credit_loss_pct -0.00, variance_addback_pct +0.01 | 4.70% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3). |
| `auto_blend` | 4.73 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** Stage 1 reads late-cycle at low confidence (0.32): policy is restrictive in real terms (monetary_policy -0.32), inflation is sticky, growth is flat, and recession probability is 20-35%. For a roughly 2-year-duration sleeve, the regime matters through the reinvestment path, not the price path (Key consideration 5). Over a 3-year horizon the current 1-3 year yield is effectively locked for about two years. The final year reinvests at whatever the front end offers then. A late-cycle backdrop with restrictive real policy raises the odds that the Fed eases within the horizon, so the reinvestment yield in year three is more likely to sit below today's 4.70% than above it. The price gain from easing arrives early and is roughly offset by lower carry later. This argues for a small haircut to the starting yield, not an add-on. The regime_adjusted candidate keys on 'expansion' labels (the rule-based prior), not the judged late-cycle state. It also inherits the 1990-2026 secular decline in yields, so it is not the right instrument for this regime view, and I give it zero weight.

**Valuation context.** Valuation for this asset is the yield level, and carry is almost the whole return (Key consideration 1). The mean of DGS1/DGS2/DGS3 is 4.70%, high against its own history; the yield_level signal is +0.71. The 1-3 year yield sits about 42bp above the 4.28% T-bill, so the very front of the curve slopes up. Roll-down is therefore modestly positive rather than negative (Key consideration 4). The yield_building_block captures the starting yield but not the roll, so on curve shape alone the estimate could sit a few basis points above 4.71%. Against that, the late-cycle reinvestment risk pulls it down. I treat these as roughly offsetting, with the reinvestment risk slightly larger given 20-35% recession odds. The historical candidates (5.13%, 5.04%) are built on 1990-2026 excess returns earned during a secular fall in yields, which flattered short-duration Treasuries through repeated price gains. Their components show this: excess returns of +0.68% to +0.85% that today's 42bp term spread cannot support without further rate declines. I set both to zero weight. BL equilibrium (4.28%, zero implied premium) is a CAPM artifact of a 1.7% market weight and a hedge-like covariance with the equity-heavy portfolio. It is still a useful lower anchor for a cash substitute, so it gets a small weight.

**Signal alignment.** The composite is +0.22, and it is driven almost entirely by the valuation signal: the yield level at +0.71 is the dominant predictor of bond return. That confirms anchoring on the yield_building_block. The technical signals are weak or mildly negative. Mean_reversion at -0.49 says the 36-month run has been strong, which for a 1-3 year bond mostly reflects yields having been rebuilt from very low levels, not stretched pricing. Momentum (-0.04) and trend (-0.03) are near zero. Regime_fit (-0.22) says this sleeve has historically lagged its average during expansion months, consistent with carry being the only engine when cuts are not arriving. The macro alignment signals are all within ±0.03 and carry no information. The signals point the same way as the yield method, and nothing argues for departing upward from carry. The small negative technical and regime readings are consistent with the slight downward tilt from the BL weight.

**Rationale.** Final estimate 4.65% = 0.85 × yield_building_block (4.71%) + 0.15 × bl_equilibrium (4.28%), within the [4.28, 5.13] range. This is a fixed-income sleeve with duration near two years and a 3-year horizon, so the starting yield is the strongest single predictor (Key consideration 1). I anchor on yield_building_block. It is a Treasury yield with zero credit loss and a negligible variance add-back, so no double-counting arises.

I depart from it only slightly, for a specific reason: reinvestment risk. Policy is restrictive, the regime is late-cycle and recession odds are 20-35%, so the final year of the horizon is more likely to reinvest below 4.70% (Key consideration 5). Positive roll-down from an upward-sloping 1-3 year curve partly offsets this (Key consideration 4). The 15% BL weight expresses the net haircut and keeps the estimate tethered to the T-bill, which this asset closely substitutes for.

I excluded historical_erp and regime_adjusted. Their 0.7-0.85pp excess returns come from a 36-year bull market in bonds that cannot repeat from a 42bp term spread. I also did not accept the auto-blend, because it gives those two methods 31% weight on confidence alone.

Sharpe flag for downstream PC agents (Key consideration 2): the implied excess return over T-bills is about 0.37pp on 1.69% volatility, a Sharpe of about 0.22 on this estimate. Volatility is tiny, so return-optimised methods will tend to crowd into this sleeve; the reference figure of about 0.52 on other inputs was the highest in the universe. The ratio is arithmetically correct but economically a carry trade on a near-cash asset, and position limits should bind rather than the optimiser's preference.

Cash substitution (Key consideration 3): short_treasuries and cash are highly correlated. Large combined weights are effectively one position with little independent diversification value.

Dispersion is tight (0.86pp), consistent with a near-mechanical CMA, so confidence is high.

Governing policy: config/ips.yaml, status ratified.
