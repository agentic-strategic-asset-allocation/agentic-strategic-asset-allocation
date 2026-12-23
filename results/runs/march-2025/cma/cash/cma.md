# CMA — cash

**Expected return:** 3.79% (3y, nominal, arithmetic)  
**Volatility:** 0.63%  
**Confidence:** medium_high  
**Selection:** custom_blend — survey_consensus 40%, yield_building_block 60%  
**Candidate range:** 3.17% to 4.20% (tight); -0.16pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 4.10 | 0.30 | risk_free_pct +4.20, excess_return_pct -0.10, months +422.00 | -0.10% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.12 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct -0.08, unconditional_excess_return_pct -0.09, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.08% a year (all months -0.09%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.20 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +0.00, market_weight_pct +3.02, risk_aversion +2.50 | Equilibrium excess return +0.00% at a 3.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to cash |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to cash |
| `survey_consensus` | 3.17 | 0.50 | survey_pct +3.17, variance_addback_pct +0.00 | SPF median BILL10 3.17% a year over 10 years + 0.00% variance add-back. |
| `yield_building_block` | 4.20 | 0.80 | yield_pct +4.20, credit_loss_pct -0.00, variance_addback_pct +0.00 | 4.20% starting yield - 0.00% expected credit loss + 0.00% variance add-back (mean of DTB3). |
| `auto_blend` | 3.95 | 0.53 | weight:historical_erp +0.13, weight:regime_adjusted +0.11, weight:bl_equilibrium +0.18, weight:survey_consensus +0.22, weight:yield_building_block +0.36 | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## Judgment

**Regime logic.** The regime is late-cycle with stagflationary risk, held at low confidence (0.35), with a recession probability of 20-35%. For cash the regime matters only through the policy path. The monetary_policy score of -0.21 and flat growth point to a Fed more likely to cut than to hike over 36 months. Sticky core inflation limits how fast it can cut, and the recession tail pushes the other way, toward faster cuts. Exhibit 4's tilt toward regime-adjusted methods does not transfer to cash. The regime_adjusted candidate is just today's 4.20% T-bill plus a -0.08% excess over itself: it carries no regime-conditional view of where the bill rate goes. The regime's information enters this estimate as an expected decline in the overnight rate, not through that method.

**Valuation context.** Cash has no valuation to stretch or compress. Its lens is the policy path (DTB3, DGS1MO, DFF). Today's 4.20% bill yield sits high against its own post-2008 history (yield_level +0.59). Key consideration 2 is the binding instruction here: a 3-year CMA must average the expected overnight-rate path, not quote the spot bill yield. The spot yield is the right figure for year one and an upper anchor for years two and three if easing proceeds. The SPF BILL10 of 3.17% is a 10-year average that embeds a lower long-run neutral rate. That is too low as a pure 3-year figure, but it is a fresh (Q1 2025) external read of where bills settle. The tight 1.03pp spread is a horizon mismatch between a spot yield and a decade average, not a data problem. A 60/40 blend gives 3.79%, close to the roughly 3.9% 3-year Treasury yield less a small term premium, so it is consistent with a market-implied average bill path of about 3.8%.

**Signal alignment.** The composite of +0.41 is driven by trend (+0.68), momentum (+0.75), regime_fit (+0.49) and yield_level (+0.59). For cash these describe the trailing accrual at a high bill rate, not a forecast that rates stay there. Bill returns have little momentum that is independent of the policy rate. Mean_reversion (-0.78) is the more relevant technical signal here: a 36-month run of elevated bill returns is what a cutting cycle erodes. The macro alignments are small and positive, with monetary_policy_alignment at +0.15. That signal comes from cash's strong positive link to tighter policy combined with a mildly easing score, which reads as a modest headwind to future bill yields rather than support for them. On balance the signals confirm that 2025 accrues near 4.2% but do not argue against a declining path. I therefore hedge below the spot yield rather than accept the positive composite at face value.

**Rationale.** The final CMA is 3.79%: 60% yield_building_block (4.20%) and 40% survey_consensus (3.17%). It represents the expected average T-bill rate over three years, with no risk premium, per key consideration 2.

Three candidates get zero weight: historical_erp, regime_adjusted and bl_equilibrium. Each is the 4.20% T-bill plus an excess return over itself that is essentially zero. Weighting them would merely re-count the spot yield. That redundancy is why the auto-blend (3.95%) leans too heavily on today's rate.

The spot yield anchors year one. The survey pulls the average toward a lower settled rate, which is consistent with a modest cutting cycle under a late-cycle, easing-tilted macro view. The result sits near the market-implied 3-year average.

Key consideration 1 makes this the most consequential CMA in the universe. Under decision 38 it is the Sharpe-ratio risk-free rate for all 18 assets, so it must be a horizon-consistent policy path. Quoting 4.20% would understate every risky asset's excess return over three years. The blend also avoids taking a recession-sized cut as the base case.

Considerations 3-5 do not change the number but bear on how it is used:
- Cash's roughly 0.63% volatility is the universe floor. Variance-minimising PC methods will gravitate to it absent IPS floors, and that is a construction issue, not a CMA issue.
- At about 3.8% nominal against CPI near 3%, cash fails the CPI + 3% objective by construction.
- Its role is liquidity and optionality, not return.

The governing IPS (config/ips.yaml) is ratified. Confidence is medium-high: the asset is near-mechanical, but the path's slope depends on a low-confidence regime call with a meaningful recession tail. The bull/bear range runs from about 4.2% (no cuts) to the low-3s (recessionary easing).
