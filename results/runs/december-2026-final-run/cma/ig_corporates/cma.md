# CMA — ig_corporates

**Expected return:** 5.98% (3y, nominal, arithmetic)  
**Volatility:** 7.13%  
**Confidence:** medium_high  
**Selection:** custom_blend — bl_equilibrium 10%, yield_building_block 90%  
**Candidate range:** 5.25% to 7.00% (tight); -0.18pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 7.00 | 0.30 | risk_free_pct +4.28, excess_return_pct +2.72, months +443.00 | +2.72% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 6.90 | 0.25 | risk_free_pct +4.28, regime_excess_return_pct +2.58, unconditional_excess_return_pct +2.73, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.58% a year (all months +2.73%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.25 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct +0.97, market_weight_pct +2.10, risk_aversion +2.50 | Equilibrium excess return +0.97% at a 2.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 6.06 | 0.80 | yield_pct +5.91, credit_loss_pct -0.10, variance_addback_pct +0.25 | 5.91% starting yield - 0.10% expected credit loss + 0.25% variance add-back (mean of BAMLC0A0CMEY). |
| `auto_blend` | 6.16 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** Stage 1 calls the regime borderline late-cycle at low confidence (0.32): sticky inflation, restrictive real policy, flat growth and a 20-35% recession probability. The return comes through two legs. The Treasury leg, at roughly eight years of duration, gains if restrictive policy eases into a slowdown. The spread leg loses if late-cycle stress widens spreads and accelerates downgrades. Over three years these partly offset, so the regime does not justify a big move away from the starting yield. It does argue for a small haircut for downgrade and mark-to-market risk that a 0.10% loss assumption leaves out. Regime_adjusted (6.90%) is conditioned on past 'expansion' months, a label the macro agent explicitly doubts. It was also earned during the 1990-2026 secular fall in yields. I give it zero weight.

**Valuation context.** Both valuation signals are positive. The BAMLC0A0CM spread scores +0.67, wide against its own history, and the BAA yield level scores +0.48, high against history. A 5.91% starting yield against a 4.28% T-bill means most of the yield is the Treasury leg, with a credit kicker on top. My view is mainly about the Treasury leg: the yield locked in now is the dominant predictor of return over a horizon near duration. Spread mean reversion makes the starting point favourable rather than capped (key consideration 4). Even so, I do not add a spread-tightening gain on top of the yield, for two reasons. The index's BBB share is now about half (key consideration 3), so 'wide against history' partly reflects lower quality rather than cheapness. And a late-cycle backdrop makes further widening as plausible as compression. Expected credit loss is small for IG (key consideration 2) and is netted only once, inside the building block.

**Signal alignment.** The signal composite is mildly positive (+0.10) but split. Valuation is clearly bullish (spread +0.67, yield +0.48), while the technicals are bearish: 12-1 momentum -0.44, relative momentum -0.56 and trend -0.34. These reflect a -2.6% trailing year as yields rose. The macro alignment signals are close to zero. Over a 3-year horizon I let valuation dominate, which confirms the yield-based anchor rather than the higher historical figures. The weak momentum and late-cycle risk are hedged with a modest tilt toward the lower bl_equilibrium figure rather than ignored. No flow or positioning view is claimed, since none can be sourced.

**Rationale.** Dispersion is tight (5.25-7.00%), and yield_building_block (6.06%, confidence 0.80) is structurally the right anchor for an eight-year-duration bond over a 3-year horizon. I weight it 90%. The other 10% goes to bl_equilibrium (5.25%) as a deliberate small haircut. It covers downgrade migration in a BBB-heavy index, possible late-cycle spread widening, and the mark-to-market risk at a horizon shorter than duration. I am aware that BL is a CAPM/ETF-weight construct and do not lean on it beyond this hedge. historical_erp (7.00%) and regime_adjusted (6.90%) get zero weight. Both were earned over a secular decline in yields, on a higher-quality index (key consideration 3), and regime_adjusted is conditioned on an expansion label the macro view disputes. The auto-blend (6.16%) gives those two 31% combined, which overstates the forward return. Result: 0.9 x 6.06 + 0.1 x 5.25 = 5.98%, within range, about 1.7pp over T-bills, against 7.13% volatility. Portfolio construction should note key consideration 5: with a 0.58 correlation to US large cap that rises in stress, this is not a Treasury substitute for equity hedging. Governing IPS (config/ips.yaml) is ratified.
