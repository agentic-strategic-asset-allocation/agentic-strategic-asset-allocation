# CMA — ig_corporates

**Expected return:** 5.39% (3y, nominal, arithmetic)  
**Volatility:** 7.23%  
**Confidence:** medium_high  
**Selection:** custom_blend — bl_equilibrium 10%, regime_adjusted 10%, yield_building_block 80%  
**Candidate range:** 5.19% to 7.16% (tight); -0.34pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 7.16 | 0.30 | risk_free_pct +4.20, excess_return_pct +2.96, months +422.00 | +2.96% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.22 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct +1.55, unconditional_excess_return_pct +2.88, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.55% a year (all months +2.88%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.19 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +0.99, market_weight_pct +2.41, risk_aversion +2.50 | Equilibrium excess return +0.99% at a 2.4% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.31 | 0.80 | yield_pct +5.15, credit_loss_pct -0.10, variance_addback_pct +0.26 | 5.15% starting yield - 0.10% expected credit loss + 0.26% variance add-back (mean of BAMLC0A0CMEY). |
| `auto_blend` | 5.73 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** The late-cycle label carries low confidence (0.35), with stagflationary risk: flat growth, sticky core inflation (-0.23) and rising short-horizon inflation expectations. For an eight-year-duration IG index that mix cuts both ways. Sticky inflation keeps the Treasury leg from rallying and argues against a large rates gain. A 20-35% recession probability means spreads could widen from tight levels, while Treasury yields would likely fall and partly offset that. Late-cycle logic tilts toward valuation and regime methods. For a bond, the valuation method is the starting yield, so yield_building_block carries the weight. The regime_adjusted candidate (6.22%) gets only a small 10% weight. The forward late-cycle excess return it uses (+1.55%) is below the unconditional premium, which is directionally right. But it is lifted back toward 2.88% by credibility shrinkage, and its history comes from 1990-2021, a period of secular yield decline, so its level overstates what today's regime implies. Because regime confidence is low, I do not shade below the yield anchor on a recession call.

**Valuation context.** Decomposing the 5.15% starting yield: roughly 4.2-4.3% is the Treasury leg at the index's ~8-year duration point, and roughly 0.9pp is the IG spread (BAMLC0A0CM near 90-95bp). That spread sits in the tight end of its post-1990 range. My view is mainly about the Treasury leg. All-in yields are high against the post-2008 decade, which is why the BAA yield_level signal is positive (+0.24). The spread leg is the weak part. Per consideration 4, tight spreads cap upside and leave downside intact. Per consideration 3, today's index is about half BBB, so the historical-average spread and the historical_erp candidate's +2.96% excess return were earned on a higher-quality index during a 35-year fall in yields. They overstate the forward return. I therefore give historical_erp (7.16%) zero weight rather than let its 0.30 confidence pull the blend up. The 0.10% expected credit loss in yield_building_block is the only loss deduction applied. Per consideration 2, IG losses are small, and the spread is mainly illiquidity and mark-to-market compensation, so I subtract no further loss.

**Signal alignment.** The composite is only +0.07, essentially neutral, and it does not justify moving away from the yield anchor in either direction. The positive mean-reversion signal (+0.48) reflects the deeply negative 3- and 5-year returns after the 2022 rate shock. That is already captured in today's higher starting yield, so counting it again would double the same information. Relative momentum (-0.44) and regime_fit (-0.13) lean bearish and match the tight-spread, late-cycle caution. The macro alignments are near zero. Mixed technicals offset each other, which supports a small premium over BL equilibrium (5.19%) but nothing near the historical figure.

**Rationale.** For an IG bond index with duration near eight years and a 3-year horizon, the starting yield is the strongest single predictor. yield_building_block (5.31%: 5.15% yield - 0.10% credit loss + 0.26% variance add-back) therefore carries 80% of the weight. The remainder is split evenly. bl_equilibrium (5.19%) supplies a cross-asset equilibrium check and reflects that IG's equity correlation (0.58 with US large cap, higher in stress, consideration 5) earns it a modest CAPM premium. regime_adjusted (6.22%) admits a small allowance for the yield-and-carry upside if a slowdown pulls Treasury yields down. historical_erp gets zero weight: its excess return was earned on a higher-quality index during a secular bond bull market and flatters today's BBB-heavy index. The result is 5.39%, inside the [5.19, 7.16] range and slightly above the yield anchor. It is below the 5.73% auto-blend, which over-weights the backward-looking candidates. Expected volatility is 7.23%. The estimate is essentially a Treasury-leg carry view plus about 0.8pp of net spread, with spread risk skewed to the downside. The governing IPS (config/ips.yaml) is ratified.
