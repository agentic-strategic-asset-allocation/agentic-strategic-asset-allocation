# CMA — hy_corporates

**Expected return:** 6.46% (3y, nominal, arithmetic)  
**Volatility:** 8.42%  
**Confidence:** medium  
**Selection:** custom_blend — bl_equilibrium 15%, regime_adjusted 15%, yield_building_block 70%  
**Candidate range:** 6.03% to 7.98% (tight); -0.23pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 7.98 | 0.30 | risk_free_pct +4.28, excess_return_pct +3.70, months +443.00 | +3.70% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 6.92 | 0.25 | risk_free_pct +4.28, regime_excess_return_pct +2.35, unconditional_excess_return_pct +3.38, regime_months +155.00, credibility_weight +0.72 | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.35% a year (all months +3.38%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 6.03 | 0.40 | risk_free_pct +4.28, implied_excess_return_pct +1.75, market_weight_pct +1.09, risk_aversion +2.50 | Equilibrium excess return +1.75% at a 1.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 6.45 | 0.80 | yield_pct +8.60, credit_loss_pct -2.50, variance_addback_pct +0.35 | 8.60% starting yield - 2.50% expected credit loss + 0.35% variance add-back (mean of BAMLH0A0HYM2EY). |
| `auto_blend` | 6.69 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** Stage 1 calls a borderline late cycle at low confidence (0.32), with a 20-35% recession probability, restrictive real policy and flat rather than falling growth. HY's dominant exposure is the credit cycle (Growth ++), not the Fed, because duration is only 3-4 years. In late cycle the main risk is that realised defaults exceed the 2.5pp loss assumption, so I tilt toward the yield-based anchor and the equilibrium method rather than toward backward-looking averages. The regime_adjusted candidate keeps a 15% weight. It is conditioned on the 'expansion' label, the rule-based prior, and shows a weaker forward excess (+2.35%) than the unconditional figure. That is directionally consistent with late-cycle caution, but the regime classification is uncertain, so I do not lean on it heavily.

**Valuation context.** Valuation is attractive on its own history: yield-level +0.85 and spread +0.84, with an 8.60% yield to worst against a 4.28% T-bill. Key consideration 1 applies directly. The yield is not the return, and yield_building_block already nets a 2.50pp expected credit loss, in line with roughly 4% defaults at 40% recovery. I did not subtract a loss again, because the starting spread is already netted once (no double count). I also did not add back a valuation premium, because the yield level already is the valuation signal. Consideration 2 (callability and left skew) argues against going above the yield-based figure: when spreads tighten, issuers refinance and cap the upside, while widening passes through in full. Wide spreads compensate, but in a late cycle they partly reflect higher prospective defaults.

**Signal alignment.** The +0.29 composite is almost entirely the valuation pair. Technicals point the other way: trend -0.32, 12-1 momentum -0.23, mean reversion -0.12, and a 1-year return of only 0.35%. That pattern is consistent with recent spread widening that has raised the starting yield. The macro alignment signals are near zero. I read this as valuation confirming the yield-based anchor, while the weak technicals and late-cycle backdrop hedge against reaching above it. The 15% BL weight (6.03) supplies that hedge: it prices HY as an equity-like risk asset (0.72 correlation with US large cap, consideration 3), which is how it behaves in a growth shock.

**Rationale.** For a 3-4 year duration bond over a 3-year horizon, yield_building_block is the strongest single candidate. It takes 70% weight, and it is already net of the expected credit loss, so it meets consideration 1. historical_erp (7.98) gets zero weight for three reasons. Its 1990-2026 sample rode a secular fall in yields. The liquid index excludes the weakest issuers, so its history is cleaner than the asset class (consideration 5). And realised returns embed call-truncated upside that a forward view should not extrapolate (consideration 2). BL (15%) adds an equity-beta-consistent equilibrium view. Regime_adjusted (15%) adds the weaker forward excess observed after expansion-labelled months. The blend comes to 0.70×6.45 + 0.15×6.03 + 0.15×6.92 = 6.46%, slightly below the auto-blend's 6.69%. The difference is that I removed the historical method rather than accepting its confidence-weighted share. Dispersion is tight (1.95pp), so the choice is a modest refinement, not a large adjustment. Confidence is medium rather than high because of default risk in a late cycle at low regime confidence, and because the return distribution is left-skewed beyond its 8.42% volatility. The governing IPS (config/ips.yaml) is ratified.
