# International Corporates — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.46%** over 3 years, nominal, against expected volatility of 9.16%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 50%, `bl_equilibrium` 25%, `regime_adjusted` 25%). The 5 available candidates span 4.69%–6.34% (1.65pp), described as **tight** dispersion.

## 2. The asset class

**International Corporates** (fixed income), tracked by `PICB` against S&P International Corporate Bond.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** local long yields (German, UK) plus a credit spread proxied from US IG
- **Return history from** 1986-10-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls the regime borderline late-cycle at low confidence (0.32). The rule-based prior is still expansion, growth is flat, inflation is sticky and real policy is restrictive. For an unhedged, mostly euro-denominated corporate index, late-cycle means two things. First, credit spreads have limited room to tighten from here. Second, the return is hostage to the dollar, which usually firms when US policy is restrictive relative to its peers. Exhibit 4 says to tilt toward regime-adjusted methods in late-cycle, so I give regime_adjusted a full quarter of the weight. That is despite its being conditioned on 'expansion' months: its forward-looking +0.04% excess return after such months is a sober check on how little this index has earned over cash when conditions look like today's. Its credibility weight (0.72) is reasonable, but the regime label itself is uncertain, so I do not weight it above the yield anchor. A 20-35% recession probability argues against leaning on the long-run historical premium.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -4.10% | 7.55% | -1.01 | -1.08 | -7.4% | -4.7% | 58% |
| 3y (36m) | 3.28% | 8.36% | -0.09 | -0.12 | -7.4% | -4.7% | 64% |
| 5y (60m) | -1.85% | 11.67% | -0.44 | -0.55 | -30.1% | -8.2% | 57% |
| 10y (120m) | 1.07% | 10.09% | -0.09 | -0.12 | -34.9% | -8.6% | 57% |
| since_1990 (443m) | 4.47% | 9.23% | 0.22 | 0.33 | -34.9% | -8.6% | 58% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_sovereigns | +0.92 | cash | +0.05 |
| usd_em_debt | +0.84 | commodities | +0.19 |
| ig_corporates | +0.83 | long_treasuries | +0.49 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +3.4159 | +0.541 | IRLTLT01DEM156N: starting yield against its own history: the dominant predictor of bond return |
| credit_spread | +1.0300 | +0.672 | BAMLC0A0CM: credit spread against its own history: wide compensates more |

The judge's valuation assessment:

> Valuation is the strongest argument for this asset: both the starting-yield and spread signals sit well above their histories (+0.54, +0.67). The yield_building_block candidate (5.73%) is the right anchor at a 3-year horizon near duration, but I shade below it for four specific reasons. (1) The yield is a simple mean of German and UK 10-year yields, yet the index is mostly EUR-denominated. Equal-weighting the higher gilt yield overstates the carry of a Bund-dominated book. (2) The 1.03% spread is the US IG OAS (BAMLC0A0CM) used as a proxy, because no non-US series has the history. European IG spreads usually trade tighter than US IG, and European credit cycles are correlated with but not identical to US ones, so the proxy likely flatters the spread. (3) The 0.10% credit-loss deduction is applied once to that proxy spread and I do not subtract it again. (4) The figure is a local-currency yield on an unhedged USD holding. The currency leg, which is this asset's largest risk, is not forecast by any candidate; under covered/uncovered parity the low-yield euro leg contributes no systematic carry either way. historical_erp (6.34%) gets zero weight. It reflects 1990-2026, a secular decline in European yields plus dollar episodes that will not repeat mechanically, and its 0.30 confidence already concedes this.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0226 | -0.267 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0354 | -0.450 | price against its 10-month moving average |
| mean_reversion | +0.1072 | -0.093 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0226 | -0.333 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The signals split cleanly by category. The valuation signals are bullish (wide spread and high starting yield relative to history). The technicals are uniformly bearish: trend -0.45, relative momentum -0.33, momentum -0.27. The 1-year return is -4.1%, consistent with a firm dollar and rising European yields. Macro alignment is essentially neutral. The composite is only +0.13. I read the valuation signal as supporting the yield anchor and the technicals as a reason to hedge it rather than ride it: the dollar trend that has hurt PICB is the factor no candidate models. The blend therefore sits below both the yield and equilibrium candidates, but well above the regime-adjusted floor, rather than at the top of the range.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0003 | -0.026 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.1292 | -0.009 | correlation with the growth score (-0.13) times its level today (+0.07) |
| inflation_alignment | +0.2440 | -0.042 | correlation with the inflation score (+0.24) times its level today (-0.17) |
| monetary_policy_alignment | +0.0265 | -0.008 | correlation with the monetary_policy score (+0.03) times its level today (-0.32) |
| financial_conditions_alignment | +0.2231 | -0.005 | correlation with the financial_conditions score (+0.22) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (9.16%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 6.34% | 0.30 | — | +2.06% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 4.69% | 0.25 | 25% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +0.04% a year (all months +1.36%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.68% | 0.40 | 25% | Equilibrium excess return +1.40% at a 0.0% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.73% | 0.48 | 50% | 4.38% starting yield + 1.03% spread - 0.10% expected credit loss + 0.42% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 5.66% | 0.38 | — | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 50%, `bl_equilibrium` 25%, `regime_adjusted` 25%. Final estimate 5.46%, inside the hard [4.69, 6.34] range Exhibit 4 requires.

> Under the ratified IPS, I set the final CMA for International Corporates at 5.46%, a custom blend: 50% yield_building_block (5.73%), 25% bl_equilibrium (5.68%), 25% regime_adjusted (4.69%), and 0% historical_erp. The candidates span 1.65pp, so dispersion is tight and the choice is about shading, not picking a story.

The yield builder is the strongest fixed-income candidate at this horizon, so it gets half the weight. I trim it, via the regime-adjusted weight, for three proxy problems: the UK yield is over-weighted in a mostly-euro index, the US IG spread stands in for European credit, and the yield is in local currency on an unhedged holding.

Black-Litterman (5.68%) supplies an independent equilibrium check that agrees with the yield anchor. Its near-zero ETF market weight reflects that this is the thinnest, least-liquid index in the fixed-income sleeve.

On the key considerations:
- Currency dominates and credit comes second. Neither is forecast beyond the carry implicit in the yield, so the 9.16% volatility is mostly dollar risk.
- This is largely a euro position with European corporate credit attached, not a diversified global credit exposure.
- Its marginal value over holding intl_sovereigns (the currency leg) and ig_corporates (the credit leg) separately is small. At 5.46% the estimate is not meant to make it clearly preferable to both. It adds roughly a European credit spread on top of the sovereign currency exposure, and nothing structurally new.

Confidence is medium: the range is tight and yield-anchored, but the inputs are proxies and the dominant risk is unforecast FX.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.69% | the most pessimistic available candidate is `regime_adjusted` at 4.69%, -0.77pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +0.04% a year (all months +1.36%); credibility weight 0.72, plus 4.28% T-bill. |
| **base** | 5.46% | The judge's estimate, 5.46%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 6.34% | the most optimistic available candidate is `historical_erp` at 6.34%, +0.88pp against the judged estimate. +2.06% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Currency dominates, then credit.** Unhedged like `intl_sovereigns`, so the dollar is the first driver and the credit spread is the second. Two sources of risk, neither of them the one a reader expects from the name.
2. **Our credit input is a proxy and you should say so.** `config/signals.yaml` uses the US IG spread (`BAMLC0A0CM`) for this asset because no comparable non-US series has the history. European credit cycles are correlated with but not identical to US ones, and the estimate inherits that approximation.
3. **Mostly EUR-denominated issuance,** so this is largely a euro position with European corporate credit attached, not a globally diversified one.
4. **The thinnest index in the fixed-income sleeve.** Less liquid and more narrowly held than LQD, which makes the index history noisier and the tracking of any real portfolio looser.
5. **Marginal value over holding `intl_sovereigns` and `ig_corporates` separately is small.** Its currency leg duplicates the first and its credit leg duplicates the second. If your estimate implies it is clearly preferable to both, explain what it adds that they do not.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `RPIBX` (active_fund): 1986-10-31 to 2010-06-30, 285 months
- `PICB` (etf): 2010-07-31 to 2026-11-30, 197 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
