# CMA — long_treasuries

**Expected return:** 5.36% (3y, nominal, arithmetic)  
**Volatility:** 12.55%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 15%, regime_adjusted 10%, yield_building_block 75%  
**Candidate range:** 4.35% to 7.73% (moderate); -0.36pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 7.73 | 0.30 | risk_free_pct +4.20, excess_return_pct +3.53, months +422.00 | +3.53% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.39 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct +1.33, unconditional_excess_return_pct +3.79, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.33% a year (all months +3.79%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.35 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +0.15, market_weight_pct +4.17, risk_aversion +2.50 | Equilibrium excess return +0.15% at a 4.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.43 | 0.80 | yield_pct +4.64, credit_loss_pct -0.00, variance_addback_pct +0.79 | 4.64% starting yield - 0.00% expected credit loss + 0.79% variance add-back (mean of DGS20, DGS30). |
| `auto_blend` | 5.72 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** The late-cycle call has low confidence (0.35) and a stagflationary tilt. That is a two-sided risk for the longest nominal duration in the universe, about 16-17 years. A deflationary growth shock (recession probability 20-35%) would produce large convex gains. Sticky core inflation and rising short-horizon inflation expectations would produce the largest losses in the universe, where 100bp is worth roughly 16% of price. Exhibit 4 tilts late-cycle judgments toward regime-adjusted and valuation methods, so regime_adjusted keeps a small weight. Its 6.39% is pulled up toward the unconditional premium by a 0.65 credibility weight, while the late-cycle forward excess itself was only +1.33%. Because the regime confidence is low and the regime_fit signal is negative (-0.16), I do not lean on it beyond 10%.

**Valuation context.** For a bond the valuation lens is the starting yield. The DGS20/DGS30 average of 4.64% sits high relative to the post-2008 history (yield_level signal +0.54), so the asset is cheap on its own terms. My term-premium assumption is modest and positive. The long yield is about 44bp above the 4.20% T-bill on a compound basis, and BL's equilibrium excess of +0.15% marks the near-zero floor. That small spread is what separates this sleeve from intermediate Treasuries; I do not assume a restoration of the historical ~3.5pp excess. The historical_erp figure of 7.73% is excluded. Its 1990-2025 sample is a secular fall in yields from about 8% to about 4%, and those repeated capital gains cannot recur from today's starting point. It is a headline that overstates the forward return, so it gets zero weight rather than its 17% blend share. There is no credit loss for Treasuries, so nothing is netted twice.

**Signal alignment.** The signals are mixed and net mildly positive (+0.12). Valuation (yield_level +0.54) and mean reversion (+0.75, after a roughly 37% three-year drawdown) support a return at or above the starting yield. Momentum (-0.25) and relative momentum (-0.89, among the weakest of the 18) argue against tilting higher. The macro alignment signals are essentially zero, consistent with TLT's unstable relation to the regime dimensions. Net, the signals confirm anchoring on the yield. They do not justify moving toward the historical or regime figures, and I hedge only slightly above the pure yield candidate. No flow or positioning view is claimed, since none can be sourced.

**Rationale.** Under the ratified IPS, I set 5.36% for Long-Term Treasuries, built around the yield building block at 75%. Its starting yield of 4.64% plus a 0.79pp variance add-back gives the arithmetic 5.43%, and the starting yield is the strongest single predictor of bond return.

The 3-year horizon is short against a duration near 17 years. Realised return will therefore be dominated by the yield path, and the uncertainty around this point is wide. Convexity gives an asymmetric upside in a deflationary shock, which the 12.55% covariance volatility does not capture.

The other weights:
- **BL equilibrium (15%):** reflects the near-zero term premium of recent years and the hedge value of duration in a CAPM portfolio.
- **Regime-adjusted (10%):** admits some late-cycle forward evidence.
- **Historical ERP (0%):** excluded as structurally biased by the 1990-2021 bond bull market.

The result sits slightly below the 5.72% auto-blend and within the [4.35, 7.73] range. The asset's drawdown exceeded 45% in 2020-2023, so it is not a low-risk defensive holding. Portfolios that hold it remain subject to the IPS -25% drawdown limit.
