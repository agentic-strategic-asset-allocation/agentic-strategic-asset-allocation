# Commodities — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 6.14%** over 3 years, nominal, against expected volatility of 18.97%. Judge confidence **low**, selection by **custom blend** (`historical_erp` 50%, `bl_equilibrium` 35%, `regime_adjusted` 15%). The 4 available candidates span 5.70%–7.82% (2.12pp), described as **tight** dispersion.

## 2. The asset class

**Commodities** (real assets), tracked by `DBC` against DBIQ Optimum Yield Diversified Commodity.

- **Macro sensitivity:** Growth (+), Rates (0), Inflation (++), Dollar (-)
- **Primary valuation lens:** no cash flow: spot prices (`DCOILWTICO`, `DCOILBRENTEU`, `PCOPPUSDM`) plus the collateral rate (`DTB3`)
- **Return history from** 1984-02-29 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). For commodities that label matters more than for most assets. They carry the strongest inflation exposure in the universe, and an inflation upturn is when the hedging case pays off. That is why regime_adjusted (7.82%) sits at the top of the range. Its +3.77% forward excess return rests on 111 late-cycle months whose following three years include the 2005-08 commodity supercycle and the 2021-22 inflation spike. These are a few clustered, energy-driven episodes, not a stable conditional premium, and credibility shrinkage only partly corrects for that. The regime call itself is low-confidence, and three years is short for a stagflation thesis to show up in an oil-dominated index. So I give regime_adjusted a small weight (15%), well below its 31% in the auto-blend. This keeps some tilt toward the inflation-hedge scenario without letting a lightly supported regime label set the number.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 5.39% | 7.34% | 0.09 | 0.14 | -5.3% | -2.8% | 58% |
| 3y (36m) | 0.82% | 13.21% | -0.19 | -0.27 | -23.0% | -7.5% | 47% |
| 5y (60m) | 12.44% | 17.63% | 0.60 | 0.93 | -23.0% | -17.3% | 57% |
| 10y (120m) | 3.31% | 16.62% | 0.17 | 0.24 | -38.7% | -17.3% | 53% |
| since_1990 (422m) | 2.41% | 18.93% | 0.08 | 0.11 | -74.6% | -25.1% | 52% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.49 | long_treasuries | -0.32 |
| intl_developed | +0.46 | intermediate_treasuries | -0.29 |
| emerging_markets | +0.46 | short_treasuries | -0.24 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Commodities have no yield and no earnings, so no valuation anchor exists. inverse_gordon, implied_erp_cape, survey_consensus and yield_building_block are correctly unavailable, and I add no valuation adjustment of my own. Total return is spot plus roll plus collateral, and the roll has dominated over long stretches. That is why I anchor on historical_erp. Its +1.50% excess return is measured from the fund/index return history, so it already embeds roll drag and the optimum-yield contract selection. It is not built from spot oil or copper appreciation, which would overstate the return by several points a year. Most of the 5.70% is today's 4.20% T-bill collateral yield, the most reliable component. The realised since-1990 total return of 2.41% is low mainly because collateral rates averaged well below 4.2%. The excess return, not the total, is what carries forward. I have no curve-shape, inventory or marginal-cost data in the inputs to argue that roll yield will be better or worse than its long-run average, so I make no adjustment for it.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0537 | +0.038 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0215 | +0.036 | price against its 10-month moving average |
| mean_reversion | +0.0495 | +0.133 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0537 | -0.111 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is +0.04, essentially neutral, and no signal is strong enough to move the estimate. Mean reversion (+0.13) reflects a weak 3-year run (0.82% a year), which modestly favours recovery. Relative momentum (-0.11) offsets it, as commodities trail the other asset classes. The macro alignments are all within ±0.05. Inflation alignment is small because the stage-1 inflation score is negative (-0.23) even though the narrative flags rising expectations. That mismatch is another reason not to lean hard on the stagflation case. Regime fit (+0.11) agrees in direction with regime_adjusted, which supports a modest tilt above the historical figure but not a move to the top of the range. No fund-flow or positioning view is available, and I claim none.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0029 | +0.105 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | +0.1961 | -0.000 | correlation with the growth score (+0.20) times its level today (-0.00) |
| inflation_alignment | -0.1207 | +0.027 | correlation with the inflation score (-0.12) times its level today (-0.23) |
| monetary_policy_alignment | +0.1246 | -0.026 | correlation with the monetary_policy score (+0.12) times its level today (-0.21) |
| financial_conditions_alignment | +0.3240 | +0.050 | correlation with the financial_conditions score (+0.32) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (18.97%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 5.70% | 0.50 | 50% | +1.50% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 7.82% | 0.40 | 15% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +3.77% a year (all months +3.33%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 6.06% | 0.40 | 35% | Equilibrium excess return +1.86% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to real_assets |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to real_assets |
| `survey_consensus` | — | — | — | unavailable: not applicable to real_assets |
| `yield_building_block` | — | — | — | unavailable: not applicable to real_assets |
| `auto_blend` | 6.46% | 0.44 | — | Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 50%, `bl_equilibrium` 35%, `regime_adjusted` 15%. Final estimate 6.14%, inside the hard [5.70, 7.82] range Exhibit 4 requires.

> Commodities are a hedging position, not a return engine. The estimate should therefore stay near a Sharpe ratio consistent with the long history: about 0.09 ex ante, against since-1990 realised figures of 0.08 and 0.02 over the full history. The three available candidates span a tight 2.12pp. I weight historical_erp at 50%: it is the only candidate built directly on this asset's roll-inclusive return history over 422 months. Black-Litterman gets 35%. It lands close by at 6.06%, but at a 0.1% market weight its premium comes almost entirely from covariance with the equity-heavy portfolio, so it is a cross-check rather than independent information. regime_adjusted gets 15%, reduced from the auto-blend's 31% because of the low-confidence regime call and the episodic, energy-driven late-cycle sample. The result is 6.14%, about 1.9pp over the 4.20% T-bill at 18.97% volatility, an implied Sharpe of about 0.10. That is slightly below the 6.46% auto-blend and well inside [5.70, 7.82]. Confidence stays low: without a cash-flow anchor the remaining methods are weak, the index is largely an oil position, and roll yield, the decisive component, cannot be forecast from the data available. The governing IPS is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.70% | the most pessimistic available candidate is `historical_erp` at 5.70%, -0.44pp against the judged estimate. +1.50% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| **base** | 6.14% | The judge's estimate, 6.14%, by custom blend across 4 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 7.82% | the most optimistic available candidate is `regime_adjusted` at 7.82%, +1.68pp against the judged estimate. After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +3.77% a year (all months +3.33%); credibility weight 0.65, plus 4.20% T-bill. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Total return is spot plus roll plus collateral, and the roll is what decides it.** A futures-based index earns the T-bill rate on its collateral, the change in spot, and a roll yield that is negative in contango and positive in backwardation. Over long stretches the roll has dominated. DBC's 'optimum yield' rule exists specifically to choose the contract that minimises contango drag.
2. **A spot price history is not this asset's return history.** This is the most important trap on this asset: using oil or copper price appreciation as a proxy for commodity returns ignores the roll and overstates the result, often by several points a year. Our `cma_series` carries spot series for the signal layer; the return history comes from the fund, not from them.
3. **The best inflation hedge here and the worst risk-adjusted return.** Highest Inflation sensitivity in the universe and an ex-ante Sharpe near 0.09 on our inputs. Its case is a hedging case, and it should be argued as one rather than as a return case.
4. **Energy-weighted, so largely an oil position.** The diversified label understates how much of the variance comes from crude. Judge it partly as an oil exposure with industrial metals and agriculture attached.
5. **No yield and no earnings, so no valuation anchor exists.** There is nothing to be cheap or expensive relative to. Inventory levels, the curve shape and marginal production cost are the closest available substitutes for a valuation signal.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `^SPGSCI` (index): 1984-02-29 to 2006-02-28, 265 months
- `DBC` (etf): 2006-03-31 to 2025-02-28, 228 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
