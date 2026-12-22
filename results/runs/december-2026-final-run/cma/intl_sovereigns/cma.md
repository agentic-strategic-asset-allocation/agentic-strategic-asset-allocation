# CMA — intl_sovereigns

**Expected return:** 4.35% (3y, nominal, arithmetic)  
**Volatility:** 8.44%  
**Confidence:** low  
**Selection:** custom_blend — bl_equilibrium 10%, regime_adjusted 25%, yield_building_block 65%  
**Candidate range:** 3.80% to 5.55% (tight); -0.45pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 5.55 | 0.30 | risk_free_pct +4.28, excess_return_pct +1.27, months +443.00 | +1.27% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 3.80 | 0.25 | risk_free_pct +4.28, regime_excess_return_pct -0.84, unconditional_excess_return_pct +0.44, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged -0.84% a year (all months +0.44%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.34 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct +1.06, market_weight_pct +0.08, risk_aversion +2.50 | Equilibrium excess return +1.06% at a 0.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.41 | 0.48 | yield_pct +4.06, credit_loss_pct -0.00, variance_addback_pct +0.36 | 4.06% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 4.80 | 0.38 | weight:historical_erp +0.21, weight:regime_adjusted +0.17, weight:bl_equilibrium +0.28, weight:yield_building_block +0.34 | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## Judgment

**Regime logic.** Stage 1 calls a borderline late cycle at low confidence (0.32). The rule-based prior is still expansion, which is the label regime_adjusted conditions on. Late-cycle logic favours valuation and regime-adjusted methods. For a sovereign bond the valuation method is the starting yield, so yield_building_block anchors the estimate. regime_adjusted (3.80%) records that, in the three years after past expansion months, this unhedged index earned about -0.84% a year over T-bills. That fits how the asset behaves: in expansions the dollar tends to hold up against low-yielding currencies (JPY, EUR), and the currency leg dominates. Its credibility weight is 0.72 on 155 months, so it gets a meaningful 25%. If the late-cycle call firms into a slowdown with Fed easing, a softer dollar would help this asset. That is upside risk rather than the base case, because the macro agent's monetary_policy score (-0.32) points to restrictive US real policy that keeps the dollar supported.

**Valuation context.** The yield lens shows local long yields well above their decade-long history: the yield_level signal is +0.54. The era of zero and negative Bund and JGB yields is over, which is the main reason to lean on the starting yield. The 4.06% is a simple mean of the DE, JP, UK, FR and CA 10-year yields. That overweights the UK and underweights Japan relative to the capped index, so the index-weighted yield is probably lower. This makes the yield candidate, if anything, generous. The 0.36pp variance add-back is mechanical. My dollar assumption is that the dollar is flat against the basket over the three years: a random walk, with no uncovered-interest-parity drift and no mean-reversion call. On that assumption the USD return is roughly the local yield. A 10% dollar move in either direction over the horizon would swamp the carry, adding or removing about 3pp a year. All evidence here is unhedged. I have not borrowed hedged-index return or volatility figures, which would understate the 8.44% volatility and misstate the return.

**Signal alignment.** The composite is close to neutral (+0.09), but that hides a split. Valuation is positive: yields are high versus their own history. The technicals are uniformly negative: momentum -0.25, trend -0.32, relative momentum -0.67 (near the bottom of the 18). The 1y (-4.1%) and 5y (-4.0%) returns show a currency drag that has not reversed. The macro alignment signals are essentially zero, consistent with this being a currency position rather than a duration play. The negative technicals argue against moving above the yield anchor and toward the historical or BL figures. I hedge by giving regime_adjusted 25% weight rather than following the historical method upward. No flow or positioning data is available (decision 26), so none is claimed.

**Rationale.** Final 4.35% = 0.65 x yield_building_block 4.41 + 0.25 x regime_adjusted 3.80 + 0.10 x bl_equilibrium 5.34, inside the [3.80, 5.55] range. IPS status: ratified.

- historical_erp (5.55%) gets zero weight, per Key Consideration 2. Its +1.27% excess was earned over a sample in which yields fell secularly from high levels to zero or below. Those conditions cannot repeat, and adding a 4.28% US T-bill to that premium double-counts carry the asset does not earn.
- bl_equilibrium is cut to 10%. It is a CAPM premium on a 0.08% ETF-AUM weight, layered on a US T-bill rather than the asset's own foreign yields.
- yield_building_block carries the estimate. It is the strongest candidate at a horizon near duration, and since the asset is unhedged I read it under a flat-dollar assumption (Key Consideration 1).
- regime_adjusted pulls the estimate down to reflect the persistent dollar-strength drag and the generous simple-mean yield.

Risk-adjusted profile (Key Consideration 3): at 4.35% against a 4.28% T-bill and 8.44% volatility, the implied Sharpe is about 0.01. That is the weakest in the universe, essentially no premium for the risk, and the number should pass to portfolio construction flagged as such. Most of that volatility is currency.

Overlap (Key Consideration 5): the currency leg overlaps intl_corporates, so the two together diversify less than two line items imply.

Confidence is low. The methods are tightly clustered, but the dominant risk, the dollar path, is not forecast by any candidate.
