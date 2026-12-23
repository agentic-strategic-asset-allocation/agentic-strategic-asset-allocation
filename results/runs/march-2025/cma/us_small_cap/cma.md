# CMA — us_small_cap

**Expected return:** 9.69% (3y, nominal, arithmetic)  
**Volatility:** 19.63%  
**Confidence:** low  
**Selection:** custom_blend — bl_equilibrium 25%, historical_erp 15%, inverse_gordon 30%, regime_adjusted 30%  
**Candidate range:** 8.04% to 12.26% (moderate); -0.40pp vs. the auto-blend  
**Regime:** late_cycle

## Candidates

| method | estimate % | confidence | components | rationale |
|---|---|---|---|---|
| `historical_erp` | 12.26 | 0.50 | risk_free_pct +4.20, excess_return_pct +8.06, months +422.00 | +8.06% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.61 | 0.40 | risk_free_pct +4.20, regime_excess_return_pct +5.58, unconditional_excess_return_pct +7.94, regime_months +111.00, credibility_weight +0.65 | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.58% a year (all months +7.94%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 9.04 | 0.40 | risk_free_pct +4.20, implied_excess_return_pct +4.84, market_weight_pct +5.33, risk_aversion +2.50 | Equilibrium excess return +4.84% at a 5.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 8.04 | 0.42 | dividend_yield_pct +1.46, net_buyback_yield_pct +0.25, real_growth_pct +2.10, inflation_pct +2.30, valuation_change_pct +0.00, variance_addback_pct +1.93 | 1.46% dividends +0.25% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.93% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | – | – | – | unavailable: aggregate earnings are negative (WRDS 2025-02) and there is no fund snapshot |
| `survey_consensus` | – | – | – | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | – | – | – | unavailable: not applicable to equity |
| `auto_blend` | 10.09 | 0.43 | weight:historical_erp +0.29, weight:regime_adjusted +0.23, weight:bl_equilibrium +0.23, weight:inverse_gordon +0.24 | Confidence-weighted average of 4 methods: historical_erp 29%, regime_adjusted 23%, bl_equilibrium 23%, inverse_gordon 24%. |

## Judgment

**Regime logic.** Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35), with 20-35% recession odds. Exhibit 4 says late-cycle should tilt toward the regime-adjusted and valuation methods, so I raised regime_adjusted and inverse_gordon to 30% each, above their auto-blend weights of 23% and 24%. Regime_adjusted is predictive: it uses the three years after past late-cycle months, where the excess return was +5.58% against +7.94% unconditional. Its 111-month sample and 0.65 credibility weight are reasonable. Russell 2000 is the most rate-sensitive equity sleeve because of its floating-rate and short-maturity debt. With monetary policy scored at -0.21 and inflation sticky, short rates are unlikely to fall fast enough to relieve interest coverage. That risk sits on the downside, so I cut historical_erp rather than lean on it. I did not go further toward the Gordon floor because the regime call is low-confidence and growth is scored flat, not negative.

**Valuation context.** The asset file says index-level P/E and CAPE are unreliable here, because roughly 40% of constituents lose money. The pipeline agrees: implied_erp_cape is unavailable because WRDS aggregate earnings are negative, and I did not substitute any P/E-based figure. The primary lens is relative value against large cap on price/book and EV/sales. That discount is widely reported as historically wide, but no metric for it is in this run's inputs, so it enters only qualitatively. It argues against putting the estimate at the Gordon floor. Inverse_gordon (8.04%) is a building block of net payout plus nominal GDP. It has no valuation-drift term, since there is no long anchor outside US large cap, and the low payout reflects small firms retaining cash rather than a rich price. I treat it as a conservative anchor, not as a valuation signal. Against corporate debt, the 9.69% estimate is about 5.5pp over the 4.20% T-bill. That leaves only a modest premium over high-yield starting yields, which were in the high single digits at the as-of date (not in this run's inputs) and come with less than half the volatility. Small caps therefore earn their place mainly on the relative discount to large cap, not on beating credit outright.

**Signal alignment.** The composite is weakly bullish at +0.10, and the macro alignment signals are all near zero. The asset's measured correlations with the dimension scores are small, so the macro picture gives no directional push. The technical signals conflict. Relative momentum (+0.56) and mean reversion (+0.28) are positive, the latter because a 3-year return of 3.2% a year leaves room for catch-up. Trend is negative (-0.24): price is below its 10-month moving average after the Q1 2025 drawdown. Mean reversion modestly supports not sitting at the bottom of the range, and the broken trend argues against the historical figure. Net, the signals neither confirm nor overturn the methods, so I did not move the estimate on them.

**Rationale.** I used a custom blend: 15% historical_erp, 30% regime_adjusted, 25% bl_equilibrium and 30% inverse_gordon, giving 9.69%. That is slightly below the 10.09% auto-blend and inside the range of 8.04-12.26%.

The main departure is cutting historical_erp from 29% to 15%. Its +8.06% excess return comes from a 1990-2025 sample with a secular fall in rates, which flattered the most rate-sensitive equity sleeve. It also overstates the forward small-size premium, which has been weak for a decade (10-year return 7.18% against 9.18% since 1990).

Regime_adjusted and inverse_gordon get the late-cycle tilt. BL_equilibrium is kept at 25% as a cross-check consistent with the covariance matrix. Its 4.84% implied premium at a 5.3% ETF weight is reasonable for an asset with about 20% volatility.

Per the asset file, I excluded the CAPE route and did not proxy it with index P/E. The estimate is set against large cap and credit: it implies a Sharpe ratio of about 0.28, which is defensible only on the wide relative discount to large cap.

It is a mostly domestic asset with a direct short-rate channel, so in a stagflationary late cycle the risks are skewed down. Confidence is low given the 0.35 regime confidence and 19.6% volatility. The governing IPS (config/ips.yaml) is ratified.
