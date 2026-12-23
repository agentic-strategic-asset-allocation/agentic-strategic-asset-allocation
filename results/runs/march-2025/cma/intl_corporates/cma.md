# CMA — intl_corporates

**Expected return:** 5.01% (3y, nominal, arithmetic)  
**Volatility:** 9.23%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 20%, regime_adjusted 20%, yield_building_block 60%  
**Candidate range:** 4.84% to 6.37% (tight); -0.38pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 6.37 | 0.30 | risk_free_pct +4.20, excess_return_pct +2.17, months +422.00 | +2.17% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.91 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct +0.36, unconditional_excess_return_pct +1.36, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.36% a year (all months +1.36%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.61 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +1.41, market_weight_pct +0.01, risk_aversion +2.50 | Equilibrium excess return +1.41% at a 0.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.84 | 0.48 | yield_pct +3.57, credit_loss_pct -0.10, variance_addback_pct +0.43, spread_pct +0.94 | 3.57% starting yield + 0.94% spread - 0.10% expected credit loss + 0.43% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 5.39 | 0.38 | weight:historical_erp +0.21, weight:regime_adjusted +0.17, weight:bl_equilibrium +0.28, weight:yield_building_block +0.34 | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## Judgment

**Regime logic.** Stage 1 reads late-cycle with stagflationary risk, but only at low confidence (0.35). Late-cycle tilts toward the valuation (yield) and regime-adjusted methods, and both are weighted here. For an unhedged, mostly EUR-denominated corporate index, the regime matters through two channels. First, the dollar: policy uncertainty and sticky US inflation have mixed implications for EUR/USD. Second, European IG spreads, which tend to widen late-cycle. The regime-adjusted candidate's late-cycle excess return (+0.36% versus +1.36% unconditional) agrees, as does the negative regime_fit signal (-0.11), so it gets a 20% weight. Because regime confidence is low, it is not allowed to dominate. Recession probability of 20-35% supports keeping some weight on the equilibrium anchor rather than chasing either tail.

**Valuation context.** The starting yield is the main anchor. The candidate's local yield is 3.57%, the mean of the German and UK 10-year yields, which is well above its post-2010 history (yield_level +0.25). The 0.94% spread is a proxy taken from the US IG OAS (BAMLC0A0CM), because no comparable non-US series has the history. European credit cycles are correlated with US ones but not identical, and the estimate inherits that approximation. The 0.10% expected credit loss is already netted in the candidate, so I do not subtract default risk a second time. A key caveat is that this is a local-currency yield on an unhedged USD holding. The USD return also carries the EUR/GBP versus USD move, which no candidate forecasts. Under uncovered parity, a low-rate euro would appreciate and lift the USD return toward US-rate levels. Empirically the carry premium partly offsets this. I treat the currency leg as roughly zero expected return but large risk, which is why the yield block is the anchor rather than being adjusted upward. historical_erp (6.37%) gets zero weight: it is built on 1990-2025, a secular fall in European yields and largely a period of dollar weakness. Neither condition is repeatable from today's starting point.

**Signal alignment.** The composite signal is essentially neutral (+0.03). Valuation (yield_level +0.25) and mean reversion (+0.52, after a -25% 3-year drawdown) point modestly up. Trend (-0.15), momentum (-0.07) and especially relative momentum (-0.67) point down, and the macro alignment signals are all near zero. That split confirms a mid-to-lower-range estimate. It does not justify moving above the yield anchor on the strength of the rebound signal, nor cutting to the bottom of the range. Fund flows and positioning are not available to this pipeline, so no flow view is claimed.

**Rationale.** I use a custom blend: yield_building_block 60%, bl_equilibrium 20%, regime_adjusted 20%, historical_erp 0%. This gives 5.01%, inside the [4.84, 6.37] range. The starting yield is the strongest single predictor for a bond over a 3-year horizon near its duration, so it carries the most weight. I nudge it up slightly through the CAPM equilibrium (5.61%) and the late-cycle regime estimate (4.91%). The historical method is excluded as backward-looking over a period of falling yields and a weaker dollar. Dispersion is tight at 1.53pp, so the choice moves the number by tenths of a point, not whole points. Currency is the dominant risk, ahead of credit. With 9.23% volatility mostly driven by FX, the estimate is a carry-plus-spread figure with wide outcomes around it, and confidence is medium rather than high. This is the thinnest index in the fixed-income sleeve, and its history is noisy. Its currency leg duplicates intl_sovereigns and its credit leg duplicates ig_corporates. I deliberately keep the estimate at about 5.0%, below where US IG yields sit, so it does not imply this asset is clearly preferable to holding those two separately. Governing IPS status is ratified.
