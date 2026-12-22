# International Sovereign Bonds — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 4.35%** over 3 years, nominal, against expected volatility of 8.44%. Judge confidence **low**, selection by **custom blend** (`yield_building_block` 65%, `regime_adjusted` 25%, `bl_equilibrium` 10%). The 5 available candidates span 3.80%–5.55% (1.76pp), described as **tight** dispersion.

## 2. The asset class

**International Sovereign Bonds** (fixed income), tracked by `BWX` against Bloomberg Global Treasury ex-US Capped.

- **Macro sensitivity:** Growth (-), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** local long yields (German, Japanese, UK, French, Canadian)
- **Return history from** 1986-10-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32). The rule-based prior is still expansion, which is the label regime_adjusted conditions on. Late-cycle logic favours valuation and regime-adjusted methods. For a sovereign bond the valuation method is the starting yield, so yield_building_block anchors the estimate. regime_adjusted (3.80%) records that, in the three years after past expansion months, this unhedged index earned about -0.84% a year over T-bills. That fits how the asset behaves: in expansions the dollar tends to hold up against low-yielding currencies (JPY, EUR), and the currency leg dominates. Its credibility weight is 0.72 on 155 months, so it gets a meaningful 25%. If the late-cycle call firms into a slowdown with Fed easing, a softer dollar would help this asset. That is upside risk rather than the base case, because the macro agent's monetary_policy score (-0.32) points to restrictive US real policy that keeps the dollar supported.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -4.08% | 6.62% | -1.16 | -1.21 | -6.7% | -4.5% | 58% |
| 3y (36m) | 0.55% | 8.67% | -0.39 | -0.51 | -7.9% | -4.8% | 58% |
| 5y (60m) | -3.98% | 10.86% | -0.68 | -0.85 | -25.9% | -7.0% | 50% |
| 10y (120m) | -0.72% | 8.71% | -0.32 | -0.42 | -32.2% | -7.0% | 54% |
| since_1990 (443m) | 3.71% | 8.58% | 0.15 | 0.22 | -32.2% | -7.0% | 58% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_corporates | +0.92 | commodities | +0.02 |
| ig_corporates | +0.81 | cash | +0.07 |
| usd_em_debt | +0.75 | us_small_cap | +0.43 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +3.4159 | +0.541 | IRLTLT01DEM156N: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The yield lens shows local long yields well above their decade-long history: the yield_level signal is +0.54. The era of zero and negative Bund and JGB yields is over, which is the main reason to lean on the starting yield. The 4.06% is a simple mean of the DE, JP, UK, FR and CA 10-year yields. That overweights the UK and underweights Japan relative to the capped index, so the index-weighted yield is probably lower. This makes the yield candidate, if anything, generous. The 0.36pp variance add-back is mechanical. My dollar assumption is that the dollar is flat against the basket over the three years: a random walk, with no uncovered-interest-parity drift and no mean-reversion call. On that assumption the USD return is roughly the local yield. A 10% dollar move in either direction over the horizon would swamp the carry, adding or removing about 3pp a year. All evidence here is unhedged. I have not borrowed hedged-index return or volatility figures, which would understate the 8.44% volatility and misstate the return.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0281 | -0.254 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0228 | -0.316 | price against its 10-month moving average |
| mean_reversion | +0.0273 | +0.058 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0281 | -0.667 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is close to neutral (+0.09), but that hides a split. Valuation is positive: yields are high versus their own history. The technicals are uniformly negative: momentum -0.25, trend -0.32, relative momentum -0.67 (near the bottom of the 18). The 1y (-4.1%) and 5y (-4.0%) returns show a currency drag that has not reversed. The macro alignment signals are essentially zero, consistent with this being a currency position rather than a duration play. The negative technicals argue against moving above the yield anchor and toward the historical or BL figures. I hedge by giving regime_adjusted 25% weight rather than following the historical method upward. No flow or positioning data is available (decision 26), so none is claimed.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0006 | -0.053 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0813 | -0.006 | correlation with the growth score (-0.08) times its level today (+0.07) |
| inflation_alignment | +0.2315 | -0.040 | correlation with the inflation score (+0.23) times its level today (-0.17) |
| monetary_policy_alignment | +0.0087 | -0.003 | correlation with the monetary_policy score (+0.01) times its level today (-0.32) |
| financial_conditions_alignment | +0.1465 | -0.003 | correlation with the financial_conditions score (+0.15) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (8.44%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 5.55% | 0.30 | — | +1.27% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 3.80% | 0.25 | 25% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged -0.84% a year (all months +0.44%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.34% | 0.40 | 10% | Equilibrium excess return +1.06% at a 0.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.41% | 0.48 | 65% | 4.06% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 4.80% | 0.38 | — | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 65%, `regime_adjusted` 25%, `bl_equilibrium` 10%. Final estimate 4.35%, inside the hard [3.80, 5.55] range Exhibit 4 requires.

> Final 4.35% = 0.65 x yield_building_block 4.41 + 0.25 x regime_adjusted 3.80 + 0.10 x bl_equilibrium 5.34, inside the [3.80, 5.55] range. IPS status: ratified.

- historical_erp (5.55%) gets zero weight, per Key Consideration 2. Its +1.27% excess was earned over a sample in which yields fell secularly from high levels to zero or below. Those conditions cannot repeat, and adding a 4.28% US T-bill to that premium double-counts carry the asset does not earn.
- bl_equilibrium is cut to 10%. It is a CAPM premium on a 0.08% ETF-AUM weight, layered on a US T-bill rather than the asset's own foreign yields.
- yield_building_block carries the estimate. It is the strongest candidate at a horizon near duration, and since the asset is unhedged I read it under a flat-dollar assumption (Key Consideration 1).
- regime_adjusted pulls the estimate down to reflect the persistent dollar-strength drag and the generous simple-mean yield.

Risk-adjusted profile (Key Consideration 3): at 4.35% against a 4.28% T-bill and 8.44% volatility, the implied Sharpe is about 0.01. That is the weakest in the universe, essentially no premium for the risk, and the number should pass to portfolio construction flagged as such. Most of that volatility is currency.

Overlap (Key Consideration 5): the currency leg overlaps intl_corporates, so the two together diversify less than two line items imply.

Confidence is low. The methods are tightly clustered, but the dominant risk, the dollar path, is not forecast by any candidate.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.80% | the most pessimistic available candidate is `regime_adjusted` at 3.80%, -0.55pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged -0.84% a year (all months +0.44%); credibility weight 0.72, plus 4.28% T-bill. |
| **base** | 4.35% | The judge's estimate, 4.35%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 5.55% | the most optimistic available candidate is `historical_erp` at 5.55%, +1.20pp against the judged estimate. +1.27% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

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
- `BWX` (etf): 2007-11-30 to 2026-11-30, 229 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
