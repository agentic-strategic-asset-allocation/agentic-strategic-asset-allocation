# Investment-Grade Corporates — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.39%** over 3 years, nominal, against expected volatility of 7.23%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 80%, `regime_adjusted` 10%, `bl_equilibrium` 10%). The 5 available candidates span 5.19%–7.16% (1.97pp), described as **tight** dispersion.

## 2. The asset class

**Investment-Grade Corporates** (fixed income), tracked by `LQD` against iBoxx USD Liquid Investment Grade.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (0)
- **Primary valuation lens:** the yield level (`BAA`) and the credit spread (`BAMLC0A0CM`)
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The late-cycle label carries low confidence (0.35), with stagflationary risk: flat growth, sticky core inflation (-0.23) and rising short-horizon inflation expectations. For an eight-year-duration IG index that mix cuts both ways. Sticky inflation keeps the Treasury leg from rallying and argues against a large rates gain. A 20-35% recession probability means spreads could widen from tight levels, while Treasury yields would likely fall and partly offset that. Late-cycle logic tilts toward valuation and regime methods. For a bond, the valuation method is the starting yield, so yield_building_block carries the weight. The regime_adjusted candidate (6.22%) gets only a small 10% weight. The forward late-cycle excess return it uses (+1.55%) is below the unconditional premium, which is directionally right. But it is lifted back toward 2.88% by credibility shrinkage, and its history comes from 1990-2021, a period of secular yield decline, so its level overstates what today's regime implies. Because regime confidence is low, I do not shade below the yield anchor on a recession call.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 6.37% | 7.77% | 0.21 | 0.27 | -4.1% | -3.2% | 75% |
| 3y (36m) | -0.39% | 11.99% | -0.33 | -0.44 | -17.1% | -6.7% | 53% |
| 5y (60m) | -0.39% | 10.67% | -0.22 | -0.31 | -23.3% | -6.7% | 50% |
| 10y (120m) | 2.33% | 8.34% | 0.10 | 0.14 | -23.3% | -6.7% | 57% |
| since_1990 (422m) | 5.54% | 7.00% | 0.42 | 0.65 | -23.3% | -10.7% | 64% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| usd_em_debt | +0.86 | cash | +0.07 |
| intl_sovereigns | +0.84 | commodities | +0.09 |
| intl_corporates | +0.83 | gold | +0.39 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +5.9200 | +0.238 | BAA: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> Decomposing the 5.15% starting yield: roughly 4.2-4.3% is the Treasury leg at the index's ~8-year duration point, and roughly 0.9pp is the IG spread (BAMLC0A0CM near 90-95bp). That spread sits in the tight end of its post-1990 range. My view is mainly about the Treasury leg. All-in yields are high against the post-2008 decade, which is why the BAA yield_level signal is positive (+0.24). The spread leg is the weak part. Per consideration 4, tight spreads cap upside and leave downside intact. Per consideration 3, today's index is about half BBB, so the historical-average spread and the historical_erp candidate's +2.96% excess return were earned on a higher-quality index during a 35-year fall in yields. They overstate the forward return. I therefore give historical_erp (7.16%) zero weight rather than let its 0.30 confidence pull the blend up. The 0.10% expected credit loss in yield_building_block is the only loss deduction applied. Per consideration 2, IG losses are small, and the spread is mainly illiquidity and mark-to-market compensation, so I subtract no further loss.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0409 | +0.015 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0214 | +0.076 | price against its 10-month moving average |
| mean_reversion | +0.0090 | +0.483 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0409 | -0.444 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is only +0.07, essentially neutral, and it does not justify moving away from the yield anchor in either direction. The positive mean-reversion signal (+0.48) reflects the deeply negative 3- and 5-year returns after the 2022 rate shock. That is already captured in today's higher starting yield, so counting it again would double the same information. Relative momentum (-0.44) and regime_fit (-0.13) lean bearish and match the tight-spread, late-cycle caution. The macro alignments are near zero. Mixed technicals offset each other, which supports a small premium over BL equilibrium (5.19%) but nothing near the historical figure.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0013 | -0.125 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0494 | +0.000 | correlation with the growth score (-0.05) times its level today (-0.00) |
| inflation_alignment | +0.1678 | -0.038 | correlation with the inflation score (+0.17) times its level today (-0.23) |
| monetary_policy_alignment | -0.0230 | +0.005 | correlation with the monetary_policy score (-0.02) times its level today (-0.21) |
| financial_conditions_alignment | +0.1479 | +0.023 | correlation with the financial_conditions score (+0.15) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (7.23%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 7.16% | 0.30 | — | +2.96% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.22% | 0.25 | 10% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.55% a year (all months +2.88%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.19% | 0.40 | 10% | Equilibrium excess return +0.99% at a 2.4% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.31% | 0.80 | 80% | 5.15% starting yield - 0.10% expected credit loss + 0.26% variance add-back (mean of BAMLC0A0CMEY). |
| `auto_blend` | 5.73% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 80%, `regime_adjusted` 10%, `bl_equilibrium` 10%. Final estimate 5.39%, inside the hard [5.19, 7.16] range Exhibit 4 requires.

> For an IG bond index with duration near eight years and a 3-year horizon, the starting yield is the strongest single predictor. yield_building_block (5.31%: 5.15% yield - 0.10% credit loss + 0.26% variance add-back) therefore carries 80% of the weight. The remainder is split evenly. bl_equilibrium (5.19%) supplies a cross-asset equilibrium check and reflects that IG's equity correlation (0.58 with US large cap, higher in stress, consideration 5) earns it a modest CAPM premium. regime_adjusted (6.22%) admits a small allowance for the yield-and-carry upside if a slowdown pulls Treasury yields down. historical_erp gets zero weight: its excess return was earned on a higher-quality index during a secular bond bull market and flatters today's BBB-heavy index. The result is 5.39%, inside the [5.19, 7.16] range and slightly above the yield anchor. It is below the 5.73% auto-blend, which over-weights the backward-looking candidates. Expected volatility is 7.23%. The estimate is essentially a Treasury-leg carry view plus about 0.8pp of net spread, with spread risk skewed to the downside. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.19% | the most pessimistic available candidate is `bl_equilibrium` at 5.19%, -0.20pp against the judged estimate. Equilibrium excess return +0.99% at a 2.4% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| **base** | 5.39% | The judge's estimate, 5.39%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 7.16% | the most optimistic available candidate is `historical_erp` at 7.16%, +1.77pp against the judged estimate. +2.96% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Mostly a duration position with a credit kicker.** Duration around eight years, so Treasury yield moves drive more of the return than spread moves do. Decompose the estimate into the Treasury leg and the spread leg, and say which one your view is actually about.
2. **Expected return is the yield minus expected losses, and for IG those losses are small.** Investment-grade default rates are low enough that the spread is mostly compensation for illiquidity and mark-to-market risk rather than for credit loss. That makes the yield a better starting point here than it is for high yield.
3. **The index's credit quality has drifted down.** BBB-rated issuance has grown to roughly half of the investment-grade market, so today's index is lower quality than the one the long history was earned on. A historical-spread average therefore flatters it.
4. **Spreads are mean-reverting, which makes the starting point asymmetric.** Tight spreads cap the upside and leave the downside intact; wide spreads are where the forward return is. The credit-spread signal in `config/signals.yaml` scores wide as bullish for this reason.
5. **The diversification fails when it is needed.** Correlation with equities rises in stress - 0.58 with US large cap on our matrix, and higher in the worst months - so this is not a Treasury substitute for the purpose of hedging an equity drawdown.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp_fund:ACCBX` (active_fund): 1980-01-31 to 2002-07-31, 271 months
- `LQD` (etf): 2002-08-31 to 2025-02-28, 271 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
