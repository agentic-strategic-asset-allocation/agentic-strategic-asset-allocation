# CMA — commodities

**Expected return:** 5.81% (3y, nominal, arithmetic)  
**Volatility:** 19.20%  
**Confidence:** low  
**Selection:** custom_blend — bl_equilibrium 30%, historical_erp 35%, regime_adjusted 35%  
**Candidate range:** 4.82% to 6.53% (tight); -0.06pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 6.53 | 0.50 | risk_free_pct +4.28, excess_return_pct +2.25, months +443.00 | +2.25% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 4.82 | 0.40 | risk_free_pct +4.28, regime_excess_return_pct -0.49, unconditional_excess_return_pct +3.21, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged -0.49% a year (all months +3.21%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 6.11 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct +1.83, market_weight_pct +0.10, risk_aversion +2.50 | Equilibrium excess return +1.83% at a 0.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to real_assets |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to real_assets |
| `survey_consensus` | – | – | – | unavailable: not applicable to real_assets |
| `yield_building_block` | – | – | – | unavailable: not applicable to real_assets |
| `auto_blend` | 5.87 | 0.44 | weight:historical_erp +0.38, weight:regime_adjusted +0.31, weight:bl_equilibrium +0.31 | Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%. |

## Judgment

**Regime logic.** Stage 1 calls the regime late-cycle at low confidence (0.32). The rule-based prior is expansion, and the regime_adjusted candidate is conditioned on that expansion label: forward 3-year excess returns of -0.49% after past expansion months, shrunk toward +3.21% at credibility 0.72. Exhibit 4 tilts late-cycle judgments toward regime-adjusted methods. Sticky inflation is the one late-cycle feature that favours this asset, the most inflation-sensitive in the universe. But the stage 1 inflation score is -0.17 and growth is flat, so there is no clear inflationary-boom case to override the regime candidate's caution. A 20-35% recession probability also matters: crude-heavy commodities have drawn down hard in past recessions. Given the low regime confidence, I raised regime_adjusted only modestly above its auto-blend weight (35% vs 31%) rather than leaning on it.

**Valuation context.** Key consideration 5 applies: no yield and no earnings, so there is no valuation anchor. inverse_gordon and implied_erp_cape are correctly unavailable, and I did not try to substitute a cheap/expensive view. The closest substitutes (curve shape, inventories, marginal cost) are not among the computed inputs, so the roll term cannot be forecast directly. On key considerations 1 and 2: historical_erp is built from the spliced fund/index total-return series (spot plus roll plus collateral), not from oil or copper spot appreciation. Its +2.25% excess therefore already nets historical roll drag and is not the spot-proxy overstatement the asset file warns about. It still samples the 2000s supercycle backwardation, a roll environment I would not assume repeats; full-history return (2.70%) is lower than since-1990 (3.19%). That is why historical_erp gets less than its auto-blend weight (35% vs 38%). The collateral leg is the 4.28% T-bill and is common to all three candidates. bl_equilibrium rests on a 0.1% ETF-AUM market weight. Its 1.83% implied premium therefore comes almost entirely from covariance with the equity-heavy ETF market, a CAPM artifact rather than a commodity-specific view, so it keeps a moderate 30% weight.

**Signal alignment.** The composite is +0.25, but it is driven almost entirely by technicals: relative momentum +1.00 (top rank of 18) and 12-1 momentum +0.72 after a 31.65% one-year return. These are offset by mean reversion at -0.37, after an 11.95% annualized 3-year run, and a flat trend (-0.03). The macro alignment signals are all near zero (-0.06 to +0.01), and regime_fit is slightly negative. Momentum at a 3-year horizon is weak evidence; commodity runs driven by energy price spikes have tended to unwind, and the 10y max drawdown is -37.78%. I therefore treat the signals as not confirming an above-blend estimate. The estimate is held near the middle of the range rather than chasing the recent run, and is slightly below the auto-blend as a hedge against reversion.

**Rationale.** Dispersion is tight (1.70pp, 4.82-6.53%), so the choice matters little to the final number; the larger point is that commodities warrant low confidence. All three available candidates are backward-looking or equilibrium-based, and none can see the forward roll yield, which key consideration 1 identifies as decisive. I use a custom blend of 35% historical_erp, 35% regime_adjusted and 30% bl_equilibrium, giving 5.81%. That is marginally below the 5.87% auto-blend, for two reasons: the historical sample includes supercycle backwardation, and the late-cycle reading tilts toward the regime candidate. 5.81% implies about 1.53pp of excess return over the 4.28% T-bill. At 19.2% volatility that is an ex-ante Sharpe near 0.08, consistent with key consideration 3's roughly 0.09 and with commodities having the worst risk-adjusted return in the universe. Per that consideration, the allocation case for this asset is a hedging case: strongest inflation sensitivity, a negative dollar exposure, and a large crude component (key consideration 4). It is not a return case, and downstream optimisers should not read this estimate as a reason to hold it. No candidate was re-derived, and the estimate lies within the enforced range. The governing IPS (config/ips.yaml) is ratified.
