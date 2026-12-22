# CMA — intl_corporates

**Expected return:** 5.46% (3y, nominal, arithmetic)  
**Volatility:** 9.16%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 25%, regime_adjusted 25%, yield_building_block 50%  
**Candidate range:** 4.69% to 6.34% (tight); -0.20pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 6.34 | 0.30 | risk_free_pct +4.28, excess_return_pct +2.06, months +443.00 | +2.06% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 4.69 | 0.25 | risk_free_pct +4.28, regime_excess_return_pct +0.04, unconditional_excess_return_pct +1.36, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +0.04% a year (all months +1.36%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.68 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct +1.40, market_weight_pct +0.02, risk_aversion +2.50 | Equilibrium excess return +1.40% at a 0.0% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.73 | 0.48 | yield_pct +4.38, credit_loss_pct -0.10, variance_addback_pct +0.42, spread_pct +1.03 | 4.38% starting yield + 1.03% spread - 0.10% expected credit loss + 0.42% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 5.66 | 0.38 | weight:historical_erp +0.21, weight:regime_adjusted +0.17, weight:bl_equilibrium +0.28, weight:yield_building_block +0.34 | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## Judgment

**Regime logic.** Stage 1 calls the regime borderline late-cycle at low confidence (0.32). The rule-based prior is still expansion, growth is flat, inflation is sticky and real policy is restrictive. For an unhedged, mostly euro-denominated corporate index, late-cycle means two things. First, credit spreads have limited room to tighten from here. Second, the return is hostage to the dollar, which usually firms when US policy is restrictive relative to its peers. Exhibit 4 says to tilt toward regime-adjusted methods in late-cycle, so I give regime_adjusted a full quarter of the weight. That is despite its being conditioned on 'expansion' months: its forward-looking +0.04% excess return after such months is a sober check on how little this index has earned over cash when conditions look like today's. Its credibility weight (0.72) is reasonable, but the regime label itself is uncertain, so I do not weight it above the yield anchor. A 20-35% recession probability argues against leaning on the long-run historical premium.

**Valuation context.** Valuation is the strongest argument for this asset: both the starting-yield and spread signals sit well above their histories (+0.54, +0.67). The yield_building_block candidate (5.73%) is the right anchor at a 3-year horizon near duration, but I shade below it for four specific reasons. (1) The yield is a simple mean of German and UK 10-year yields, yet the index is mostly EUR-denominated. Equal-weighting the higher gilt yield overstates the carry of a Bund-dominated book. (2) The 1.03% spread is the US IG OAS (BAMLC0A0CM) used as a proxy, because no non-US series has the history. European IG spreads usually trade tighter than US IG, and European credit cycles are correlated with but not identical to US ones, so the proxy likely flatters the spread. (3) The 0.10% credit-loss deduction is applied once to that proxy spread and I do not subtract it again. (4) The figure is a local-currency yield on an unhedged USD holding. The currency leg, which is this asset's largest risk, is not forecast by any candidate; under covered/uncovered parity the low-yield euro leg contributes no systematic carry either way. historical_erp (6.34%) gets zero weight. It reflects 1990-2026, a secular decline in European yields plus dollar episodes that will not repeat mechanically, and its 0.30 confidence already concedes this.

**Signal alignment.** The signals split cleanly by category. The valuation signals are bullish (wide spread and high starting yield relative to history). The technicals are uniformly bearish: trend -0.45, relative momentum -0.33, momentum -0.27. The 1-year return is -4.1%, consistent with a firm dollar and rising European yields. Macro alignment is essentially neutral. The composite is only +0.13. I read the valuation signal as supporting the yield anchor and the technicals as a reason to hedge it rather than ride it: the dollar trend that has hurt PICB is the factor no candidate models. The blend therefore sits below both the yield and equilibrium candidates, but well above the regime-adjusted floor, rather than at the top of the range.

**Rationale.** Under the ratified IPS, I set the final CMA for International Corporates at 5.46%, a custom blend: 50% yield_building_block (5.73%), 25% bl_equilibrium (5.68%), 25% regime_adjusted (4.69%), and 0% historical_erp. The candidates span 1.65pp, so dispersion is tight and the choice is about shading, not picking a story.

The yield builder is the strongest fixed-income candidate at this horizon, so it gets half the weight. I trim it, via the regime-adjusted weight, for three proxy problems: the UK yield is over-weighted in a mostly-euro index, the US IG spread stands in for European credit, and the yield is in local currency on an unhedged holding.

Black-Litterman (5.68%) supplies an independent equilibrium check that agrees with the yield anchor. Its near-zero ETF market weight reflects that this is the thinnest, least-liquid index in the fixed-income sleeve.

On the key considerations:
- Currency dominates and credit comes second. Neither is forecast beyond the carry implicit in the yield, so the 9.16% volatility is mostly dollar risk.
- This is largely a euro position with European corporate credit attached, not a diversified global credit exposure.
- Its marginal value over holding intl_sovereigns (the currency leg) and ig_corporates (the credit leg) separately is small. At 5.46% the estimate is not meant to make it clearly preferable to both. It adds roughly a European credit spread on top of the sovereign currency exposure, and nothing structurally new.

Confidence is medium: the range is tight and yield-anchored, but the inputs are proxies and the dominant risk is unforecast FX.
