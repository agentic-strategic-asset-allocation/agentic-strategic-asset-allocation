# CMA — short_treasuries

**Expected return:** 4.00% (3y, nominal, arithmetic)  
**Volatility:** 1.71%  
**Confidence:** medium_high  
**Selection:** custom_blend — bl_equilibrium 15%, yield_building_block 85%  
**Candidate range:** 3.96% to 5.14% (tight); -0.35pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 5.14 | 0.30 | risk_free_pct +4.20, excess_return_pct +0.94, months +422.00 | +0.94% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.86 | 0.25 | risk_free_pct +4.20, regime_excess_return_pct +0.60, unconditional_excess_return_pct +0.77, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.60% a year (all months +0.77%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.20 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct -0.00, market_weight_pct +1.82, risk_aversion +2.50 | Equilibrium excess return -0.00% at a 1.8% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | – | – | – | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | – | – | – | unavailable: not applicable to fixed_income |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 3.96 | 0.80 | yield_pct +3.95, credit_loss_pct -0.00, variance_addback_pct +0.01 | 3.95% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3). |
| `auto_blend` | 4.35 | 0.54 | weight:historical_erp +0.17, weight:regime_adjusted +0.14, weight:bl_equilibrium +0.23, weight:yield_building_block +0.46 | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## Judgment

**Regime logic.** The late-cycle call is low-confidence (0.35) with stagflationary risk and a 20-35% recession probability. For a 1-3 year Treasury sleeve the regime matters through the path of short rates, not through a premium. The 1-3 year yield (3.95%) sits below the 4.20% T-bill, so the market already prices some easing over the horizon. Key consideration 5 applies: if the Fed cuts, coupons and maturities reinvest at lower rates. The ~1.9-year duration recovers part of that as price gain early on, but over three years the starting yield, not today's bill rate, is the better anchor. The regime_adjusted candidate (4.86%) adds a +0.60% late-cycle excess return to today's T-bill. That excess was earned in past late-cycle windows when short yields were falling from higher levels and the curve was not inverted against bills. I give it no weight rather than letting a low-confidence regime label lift a carry-driven estimate.

**Valuation context.** The valuation lens is the yield level: the mean of DGS1/DGS2/DGS3 is 3.95%, and the yield_level signal (+0.53) says this is high against the asset's own history. That supports a solid nominal carry, but carry is close to the whole return (consideration 1), so the estimate should sit near 3.95%, not above it. Roll-down (consideration 4) adds roughly nothing today. With 1-3 year yields at or below the 3-month bill, the front of the curve is flat to inverted, so the roll is not positive and I add nothing for it. historical_erp (5.14%) is structurally inflated for this purpose. Its +0.94% excess return comes from 1990-2026, a secular fall in yields that repeatedly handed short bonds price gains. It also stacks that excess on a 4.20% bill that exceeds today's 1-3 year yield. I give it zero weight. bl_equilibrium (4.20%) is a CAPM equilibrium with a ~0% premium, equal to the current bill. It is a reasonable cross-check on the upper side, so it gets a small weight.

**Signal alignment.** The composite is mildly positive (+0.28), driven by yield_level (+0.53), momentum (+0.53) and trend (+0.52). These reflect the recent 5.15% one-year return as yields came off their highs, plus an attractive starting yield. The macro alignment signals are all near zero, consistent with an asset whose return is mostly mechanical carry. Relative momentum (-0.33) and mean reversion (-0.12) lean slightly negative. Positive momentum for a short bond mostly records rate declines that have already happened. It does not justify projecting further price gains on top of carry, so I treat the signals as confirming the carry-based anchor rather than as grounds to move toward the historical or regime candidates.

**Rationale.** I chose a custom blend of yield_building_block (85%) and bl_equilibrium (15%), giving 4.00%, inside the [3.96, 5.14] range. For a fixed-income asset at a horizon close to its duration, the starting yield is the strongest single predictor. It also carries the highest stated confidence (0.80), and dispersion is tight (1.18pp). I depart from it only slightly toward the 4.20% equilibrium, to allow for modest price gains if the priced easing arrives early in the horizon. I exclude historical_erp and regime_adjusted. Both add back-tested excess returns earned during a secular decline in yields, on top of a T-bill that currently exceeds the 1-3 year yield. That would overstate carry, which is the actual return here. The auto-blend (4.35%) gives those two methods 31% weight by their own confidence, which is why I override it.

Sharpe flag for downstream PC agents (consideration 2): on the auto-blend inputs this sleeve shows the highest ex-ante Sharpe in the universe (~0.52), because a small premium is divided by 1.71% volatility. At 4.00%, the premium over today's 4.20% bill is slightly negative. Against a lower expected cash path it is small and positive. Either way the ratio is very sensitive to the risk-free assumption, and return-optimised methods should not be allowed to crowd into this sleeve on that basis.

The asset is also a near-substitute for cash (consideration 3). Large combined weights in short_treasuries and cash amount to one position with reinvestment risk, not diversification. Confidence is medium_high: carry makes this one of the most reliable CMAs in the universe, but the inverted front end and the uncertain easing path leave real reinvestment uncertainty. The governing IPS (config/ips.yaml) is ratified.
