# International Sovereign Bonds — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 3.88%** over 3 years, nominal, against expected volatility of 8.48%. Judge confidence **low**, selection by **custom blend** (`yield_building_block` 60%, `regime_adjusted` 25%, `bl_equilibrium` 15%). The 5 available candidates span 3.36%–5.68% (2.32pp), described as **tight** dispersion.

## 2. The asset class

**International Sovereign Bonds** (fixed income), tracked by `BWX` against Bloomberg Global Treasury ex-US Capped.

- **Macro sensitivity:** Growth (-), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** local long yields (German, Japanese, UK, French, Canadian)
- **Return history from** 1986-10-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The stage-1 regime is late-cycle with stagflationary risk, at low confidence (0.35) and a 20-35% recession probability. Exhibit 4's late-cycle rule tilts toward valuation and regime-adjusted methods. For a sovereign bond the valuation method is the starting yield, so yield_building_block anchors the estimate. regime_adjusted takes the secondary weight. Its forward-looking late-cycle premium was negative (-0.20%/yr over the following 3 years), and it is shrunk toward the unconditional premium at credibility 0.65. That is the regime method doing its job: in past late-cycle episodes this unhedged basket lagged T-bills, largely because the dollar tends to firm when the US is late-cycle and the Fed is tight. Two things cap its weight at 0.25. First, regime confidence is low. Second, its 4.20% T-bill base is a US cash rate, while this asset earns foreign carry; that is not a premium the holder collects.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -0.43% | 9.50% | -0.51 | -0.63 | -7.9% | -4.8% | 67% |
| 3y (36m) | -5.78% | 12.66% | -0.74 | -0.92 | -22.9% | -7.0% | 50% |
| 5y (60m) | -4.30% | 10.63% | -0.60 | -0.75 | -32.2% | -7.0% | 48% |
| 10y (120m) | -1.19% | 8.88% | -0.30 | -0.38 | -32.2% | -7.0% | 53% |
| since_1990 (422m) | 3.86% | 8.63% | 0.17 | 0.25 | -32.2% | -7.0% | 58% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_corporates | +0.88 | cash | +0.06 |
| ig_corporates | +0.84 | commodities | +0.11 |
| usd_em_debt | +0.77 | us_small_cap | +0.37 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +2.4836 | +0.250 | IRLTLT01DEM156N: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The primary lens is local long yields: Bund, JGB, Gilt, OAT and Canada. These average 3.00% in local terms. That is well above the zero/negative-yield decade, so the yield_level signal is mildly positive (+0.25 on the Bund against its own history). It is still about 120bp below the US T-bill, so the structural carry gap remains. Key consideration 1 says this is a currency position wearing a bond label. My explicit dollar assumption is no forecast: a random walk in the trade-weighted dollar against EUR, JPY, GBP and CAD over the 3 years. Under that assumption the USD return of the unhedged holding is approximately the local yield plus the variance add-back, which is exactly yield_building_block's 3.36%. I do not assume uncovered interest parity delivers a 1pp+ annual dollar depreciation to close the carry gap. The evidence for UIP over 3 years is weak, and assuming it would amount to a currency view I cannot source. Consideration 4: all evidence here is for the unhedged index (BWX). The 8.48% volatility is mostly FX, not duration. Hedged-index returns and volatility were not mixed in.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0142 | -0.166 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0079 | -0.145 | price against its 10-month moving average |
| mean_reversion | -0.1548 | +0.618 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0142 | -0.778 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is +0.01, effectively neutral, and the components conflict. Mean reversion (+0.62) reflects the -5.8% annualised 3-year loss and the 32% drawdown since 2020-21. That loss was driven by global yield repricing plus a strong dollar, and the yield repricing is the same thing that lifted the starting yield; the yield_building_block already captures it. Relative momentum (-0.78), trend (-0.15) and 12-1 momentum (-0.17) are negative. Together with regime_fit (-0.13), they argue against reaching up toward the historical or equilibrium figures. Macro alignment signals are near zero because the measured sensitivities to the dimension scores are small. Net, the signals neither confirm nor reject the yield anchor. They support keeping the estimate in the lower half of the 3.36-5.68 range rather than at the auto-blend's 4.54.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0016 | -0.132 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0575 | +0.000 | correlation with the growth score (-0.06) times its level today (-0.00) |
| inflation_alignment | +0.2034 | -0.046 | correlation with the inflation score (+0.20) times its level today (-0.23) |
| monetary_policy_alignment | -0.0182 | +0.004 | correlation with the monetary_policy score (-0.02) times its level today (-0.21) |
| financial_conditions_alignment | +0.1040 | +0.016 | correlation with the financial_conditions score (+0.10) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (8.48%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 5.68% | 0.30 | — | +1.48% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.29% | 0.25 | 25% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.20% a year (all months +0.63%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.26% | 0.40 | 15% | Equilibrium excess return +1.06% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 3.36% | 0.48 | 60% | 3.00% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 4.54% | 0.38 | — | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 60%, `regime_adjusted` 25%, `bl_equilibrium` 15%. Final estimate 3.88%, inside the hard [3.36, 5.68] range Exhibit 4 requires.

> Final estimate: 3.88%, a custom blend of 60% yield_building_block, 25% regime_adjusted and 15% bl_equilibrium.

Zero weight on historical_erp. Per key consideration 2, its +1.48% excess over T-bills was earned across 1990-2025. That period included a secular collapse in European and Japanese yields to zero and below, and that duration windfall cannot repeat from a 3% starting yield. The method's confidence is already low (0.30), and the 10-year realised return of -1.19%/yr confirms the long average is stale.

I cut bl_equilibrium from 28% in the auto-blend to 15%. It rests on a 0.1% ETF market weight, which is a thin proxy for the size of the ex-US sovereign market. Its CAPM premium is added to a US T-bill this asset does not earn.

yield_building_block carries 60%, the shared guidance's strongest candidate for bonds at a horizon near duration. I do not take it alone because the asset is unhedged and the local yield says nothing about the dollar. The small weights on the regime and equilibrium methods hedge the possibility that the dollar weakens from elevated levels.

The result sits below the 4.20% T-bill. The implied ex-ante Sharpe is about -0.04, slightly below the ~0.05 flagged in consideration 3, so this remains the weakest risk-adjusted profile in the universe. Portfolio construction should hold it, if at all, for its dollar-diversification role rather than its return.

Consideration 5: its currency leg overlaps intl_corporates, so the two together diversify less than two line items suggest.

Confidence is low because FX supplies most of the variance and no candidate forecasts it.

The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.36% | the most pessimistic available candidate is `yield_building_block` at 3.36%, -0.52pp against the judged estimate. 3.00% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding). |
| **base** | 3.88% | The judge's estimate, 3.88%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 5.68% | the most optimistic available candidate is `historical_erp` at 5.68%, +1.80pp against the judged estimate. +1.48% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **This is a currency position wearing a bond label.** Unhedged and USD-denominated, with low local-bond volatility, so exchange rates supply most of the variance. Judging it as a duration asset will produce the wrong answer; say explicitly what you assume the dollar does.
2. **The carry starting point is structurally lower than the US.** Japan and much of Europe spent a decade at or below zero yields, so the long history of this index was earned in conditions that cannot repeat from here. A historical-average method is badly placed on this asset.
3. **The weakest risk-adjusted profile in the universe.** On our inputs it has the lowest ex-ante Sharpe of all eighteen (about 0.05): low yield, meaningful currency volatility. Say so rather than let the number pass unremarked.
4. **Hedged versus unhedged is the biggest definitional choice on this asset,** and we hold the unhedged version. A hedged index would have a quite different return and far lower volatility; do not mix evidence from the two.
5. **It overlaps `intl_corporates` on the currency leg,** so holding both adds less diversification than two line items suggest.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `RPIBX` (active_fund): 1986-10-31 to 2007-10-31, 253 months
- `BWX` (etf): 2007-11-30 to 2025-02-28, 208 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
