# CMA — commodities

**Expected return:** 6.14% (3y, nominal, arithmetic)  
**Volatility:** 18.97%  
**Confidence:** low  
**Selection:** custom_blend — bl_equilibrium 35%, historical_erp 50%, regime_adjusted 15%  
**Candidate range:** 5.70% to 7.82% (tight); -0.32pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 5.70 | 0.50 | risk_free_pct +4.20, excess_return_pct +1.50, months +422.00 | +1.50% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 7.82 | 0.40 | risk_free_pct +4.20, regime_excess_return_pct +3.77, unconditional_excess_return_pct +3.33, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +3.77% a year (all months +3.33%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 6.06 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +1.86, market_weight_pct +0.11, risk_aversion +2.50 | Equilibrium excess return +1.86% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to real_assets |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to real_assets |
| `survey_consensus` | – | – | – | unavailable: not applicable to real_assets |
| `yield_building_block` | – | – | – | unavailable: not applicable to real_assets |
| `auto_blend` | 6.46 | 0.44 | weight:historical_erp +0.38, weight:regime_adjusted +0.31, weight:bl_equilibrium +0.31 | Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%. |

## Judgment

**Regime logic.** Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). For commodities that label matters more than for most assets. They carry the strongest inflation exposure in the universe, and an inflation upturn is when the hedging case pays off. That is why regime_adjusted (7.82%) sits at the top of the range. Its +3.77% forward excess return rests on 111 late-cycle months whose following three years include the 2005-08 commodity supercycle and the 2021-22 inflation spike. These are a few clustered, energy-driven episodes, not a stable conditional premium, and credibility shrinkage only partly corrects for that. The regime call itself is low-confidence, and three years is short for a stagflation thesis to show up in an oil-dominated index. So I give regime_adjusted a small weight (15%), well below its 31% in the auto-blend. This keeps some tilt toward the inflation-hedge scenario without letting a lightly supported regime label set the number.

**Valuation context.** Commodities have no yield and no earnings, so no valuation anchor exists. inverse_gordon, implied_erp_cape, survey_consensus and yield_building_block are correctly unavailable, and I add no valuation adjustment of my own. Total return is spot plus roll plus collateral, and the roll has dominated over long stretches. That is why I anchor on historical_erp. Its +1.50% excess return is measured from the fund/index return history, so it already embeds roll drag and the optimum-yield contract selection. It is not built from spot oil or copper appreciation, which would overstate the return by several points a year. Most of the 5.70% is today's 4.20% T-bill collateral yield, the most reliable component. The realised since-1990 total return of 2.41% is low mainly because collateral rates averaged well below 4.2%. The excess return, not the total, is what carries forward. I have no curve-shape, inventory or marginal-cost data in the inputs to argue that roll yield will be better or worse than its long-run average, so I make no adjustment for it.

**Signal alignment.** The composite signal is +0.04, essentially neutral, and no signal is strong enough to move the estimate. Mean reversion (+0.13) reflects a weak 3-year run (0.82% a year), which modestly favours recovery. Relative momentum (-0.11) offsets it, as commodities trail the other asset classes. The macro alignments are all within ±0.05. Inflation alignment is small because the stage-1 inflation score is negative (-0.23) even though the narrative flags rising expectations. That mismatch is another reason not to lean hard on the stagflation case. Regime fit (+0.11) agrees in direction with regime_adjusted, which supports a modest tilt above the historical figure but not a move to the top of the range. No fund-flow or positioning view is available, and I claim none.

**Rationale.** Commodities are a hedging position, not a return engine. The estimate should therefore stay near a Sharpe ratio consistent with the long history: about 0.09 ex ante, against since-1990 realised figures of 0.08 and 0.02 over the full history. The three available candidates span a tight 2.12pp. I weight historical_erp at 50%: it is the only candidate built directly on this asset's roll-inclusive return history over 422 months. Black-Litterman gets 35%. It lands close by at 6.06%, but at a 0.1% market weight its premium comes almost entirely from covariance with the equity-heavy portfolio, so it is a cross-check rather than independent information. regime_adjusted gets 15%, reduced from the auto-blend's 31% because of the low-confidence regime call and the episodic, energy-driven late-cycle sample. The result is 6.14%, about 1.9pp over the 4.20% T-bill at 18.97% volatility, an implied Sharpe of about 0.10. That is slightly below the 6.46% auto-blend and well inside [5.70, 7.82]. Confidence stays low: without a cash-flow anchor the remaining methods are weak, the index is largely an oil position, and roll yield, the decisive component, cannot be forecast from the data available. The governing IPS is ratified.
