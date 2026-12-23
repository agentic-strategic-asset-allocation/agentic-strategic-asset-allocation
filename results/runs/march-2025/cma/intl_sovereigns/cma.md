# CMA — intl_sovereigns

**Expected return:** 3.88% (3y, nominal, arithmetic)  
**Volatility:** 8.48%  
**Confidence:** low  
**Selection:** custom_blend — bl_equilibrium 15%, regime_adjusted 25%, yield_building_block 60%  
**Candidate range:** 3.36% to 5.68% (tight); -0.66pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 5.68 | 0.30 | risk_free_pct +4.20, excess_return_pct +1.48, months +422.00 | +1.48% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.29 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct -0.20, unconditional_excess_return_pct +0.63, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.20% a year (all months +0.63%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.26 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +1.06, market_weight_pct +0.08, risk_aversion +2.50 | Equilibrium excess return +1.06% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 3.36 | 0.48 | yield_pct +3.00, credit_loss_pct -0.00, variance_addback_pct +0.36 | 3.00% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 4.54 | 0.38 | weight:historical_erp +0.21, weight:regime_adjusted +0.17, weight:bl_equilibrium +0.28, weight:yield_building_block +0.34 | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## Judgment

**Regime logic.** The stage-1 regime is late-cycle with stagflationary risk, at low confidence (0.35) and a 20-35% recession probability. Exhibit 4's late-cycle rule tilts toward valuation and regime-adjusted methods. For a sovereign bond the valuation method is the starting yield, so yield_building_block anchors the estimate. regime_adjusted takes the secondary weight. Its forward-looking late-cycle premium was negative (-0.20%/yr over the following 3 years), and it is shrunk toward the unconditional premium at credibility 0.65. That is the regime method doing its job: in past late-cycle episodes this unhedged basket lagged T-bills, largely because the dollar tends to firm when the US is late-cycle and the Fed is tight. Two things cap its weight at 0.25. First, regime confidence is low. Second, its 4.20% T-bill base is a US cash rate, while this asset earns foreign carry; that is not a premium the holder collects.

**Valuation context.** The primary lens is local long yields: Bund, JGB, Gilt, OAT and Canada. These average 3.00% in local terms. That is well above the zero/negative-yield decade, so the yield_level signal is mildly positive (+0.25 on the Bund against its own history). It is still about 120bp below the US T-bill, so the structural carry gap remains. Key consideration 1 says this is a currency position wearing a bond label. My explicit dollar assumption is no forecast: a random walk in the trade-weighted dollar against EUR, JPY, GBP and CAD over the 3 years. Under that assumption the USD return of the unhedged holding is approximately the local yield plus the variance add-back, which is exactly yield_building_block's 3.36%. I do not assume uncovered interest parity delivers a 1pp+ annual dollar depreciation to close the carry gap. The evidence for UIP over 3 years is weak, and assuming it would amount to a currency view I cannot source. Consideration 4: all evidence here is for the unhedged index (BWX). The 8.48% volatility is mostly FX, not duration. Hedged-index returns and volatility were not mixed in.

**Signal alignment.** The composite signal is +0.01, effectively neutral, and the components conflict. Mean reversion (+0.62) reflects the -5.8% annualised 3-year loss and the 32% drawdown since 2020-21. That loss was driven by global yield repricing plus a strong dollar, and the yield repricing is the same thing that lifted the starting yield; the yield_building_block already captures it. Relative momentum (-0.78), trend (-0.15) and 12-1 momentum (-0.17) are negative. Together with regime_fit (-0.13), they argue against reaching up toward the historical or equilibrium figures. Macro alignment signals are near zero because the measured sensitivities to the dimension scores are small. Net, the signals neither confirm nor reject the yield anchor. They support keeping the estimate in the lower half of the 3.36-5.68 range rather than at the auto-blend's 4.54.

**Rationale.** Final estimate: 3.88%, a custom blend of 60% yield_building_block, 25% regime_adjusted and 15% bl_equilibrium.

Zero weight on historical_erp. Per key consideration 2, its +1.48% excess over T-bills was earned across 1990-2025. That period included a secular collapse in European and Japanese yields to zero and below, and that duration windfall cannot repeat from a 3% starting yield. The method's confidence is already low (0.30), and the 10-year realised return of -1.19%/yr confirms the long average is stale.

I cut bl_equilibrium from 28% in the auto-blend to 15%. It rests on a 0.1% ETF market weight, which is a thin proxy for the size of the ex-US sovereign market. Its CAPM premium is added to a US T-bill this asset does not earn.

yield_building_block carries 60%, the shared guidance's strongest candidate for bonds at a horizon near duration. I do not take it alone because the asset is unhedged and the local yield says nothing about the dollar. The small weights on the regime and equilibrium methods hedge the possibility that the dollar weakens from elevated levels.

The result sits below the 4.20% T-bill. The implied ex-ante Sharpe is about -0.04, slightly below the ~0.05 flagged in consideration 3, so this remains the weakest risk-adjusted profile in the universe. Portfolio construction should hold it, if at all, for its dollar-diversification role rather than its return.

Consideration 5: its currency leg overlaps intl_corporates, so the two together diversify less than two line items suggest.

Confidence is low because FX supplies most of the variance and no candidate forecasts it.

The governing IPS (config/ips.yaml) is ratified.
