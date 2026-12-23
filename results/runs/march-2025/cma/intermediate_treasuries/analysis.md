# Intermediate Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 4.36%** over 3 years, nominal, against expected volatility of 6.52%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 75%, `survey_consensus` 15%, `bl_equilibrium` 10%). The 6 available candidates span 4.21%–6.87% (2.66pp), described as **tight** dispersion.

## 2. The asset class

**Intermediate Treasuries** (fixed income), tracked by `IEF` against ICE US Treasury 7-10 Year.

- **Macro sensitivity:** Growth (-), Rates (--), Inflation (--), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS7`, `DGS10`); starting yield is the dominant predictor
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The stage-1 regime is late-cycle with stagflationary risk, at low confidence (0.35). For a 7-10 year Treasury that cuts both ways. A 20-35% recession probability argues for falling yields and price gains on roughly 7.5 years of duration. Sticky core inflation and rising short-horizon inflation expectations argue for the 2022-style case, where yields rise and the equity hedge fails. With the regime call this uncertain and the two tails roughly offsetting, I do not tilt away from the starting yield. The regime_adjusted candidate (6.08%) gets no weight. Its late-cycle sample (111 months) comes almost entirely from the 1990-2020 secular decline in yields, so its conditional premium reflects that falling-yield era rather than today's state. The regime_fit signal (-0.13) agrees that late-cycle months have historically been below average for this asset.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 4.89% | 7.45% | 0.03 | 0.03 | -4.6% | -3.4% | 75% |
| 3y (36m) | -2.53% | 9.19% | -0.70 | -0.85 | -16.9% | -4.7% | 50% |
| 5y (60m) | -2.04% | 7.70% | -0.56 | -0.70 | -23.2% | -4.7% | 50% |
| 10y (120m) | 0.81% | 6.61% | -0.12 | -0.17 | -23.2% | -4.7% | 52% |
| since_1990 (422m) | 5.27% | 6.46% | 0.42 | 0.65 | -23.2% | -5.0% | 60% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| long_treasuries | +0.94 | commodities | -0.29 |
| short_treasuries | +0.84 | us_small_cap | +0.03 |
| ig_corporates | +0.76 | us_value | +0.04 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.2700 | +0.545 | DGS10: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The starting yield, the mean of DGS7 and DGS10 at 4.19%, is the dominant predictor over a 3-year horizon close to this asset's duration (Key consideration 1). The yield_level signal (+0.54) puts that yield in the upper part of its post-1990 history, so valuation is reasonable rather than stretched. The curve is essentially flat to the 4.20% T-bill, which means there is little roll-down or term premium to add on top of carry. The SPF BOND10 consensus of 4.00% plus the variance add-back (4.21%) independently corroborates a figure near the yield. Black-Litterman's 4.29% is consistent with a near-zero CAPM equilibrium premium for a duration asset that has hedged the equity-heavy market. The historical_erp candidate (6.87%, a 2.67pp excess return) and the 5.27% since-1990 trailing return both come from a sample that started with 8% yields and ended near zero. They embed capital gains that cannot repeat from a 4.2% start, so both are excluded.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0224 | -0.066 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0201 | +0.114 | price against its 10-month moving average |
| mean_reversion | -0.0644 | +0.610 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0224 | -0.556 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is mildly positive (+0.18). That is driven by valuation (yield_level +0.54) and by mean reversion (+0.61) after a -2.5% three-year return and a 23% drawdown. Momentum is flat (-0.07), relative momentum is weak (-0.56) and the macro alignment signals are near zero. The positive valuation and reversion signals support anchoring on the yield rather than below it. They are not strong or broad enough to justify leaning toward the higher, backward-looking candidates. I treat the signals as confirming the yield anchor, not as a reason to add return.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0012 | -0.126 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0757 | +0.000 | correlation with the growth score (-0.08) times its level today (-0.00) |
| inflation_alignment | +0.1566 | -0.035 | correlation with the inflation score (+0.16) times its level today (-0.23) |
| monetary_policy_alignment | +0.0019 | -0.000 | correlation with the monetary_policy score (+0.00) times its level today (-0.21) |
| financial_conditions_alignment | -0.0704 | -0.011 | correlation with the financial_conditions score (-0.07) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (6.52%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 6.87% | 0.30 | — | +2.67% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.08% | 0.25 | — | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.48% a year (all months +2.62%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.29% | 0.40 | 10% | Equilibrium excess return +0.09% at a 2.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | 4.21% | 0.50 | 15% | SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back. |
| `yield_building_block` | 4.40% | 0.80 | 75% | 4.19% starting yield - 0.00% expected credit loss + 0.21% variance add-back (mean of DGS7, DGS10). |
| `auto_blend` | 4.86% | 0.53 | — | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 75%, `survey_consensus` 15%, `bl_equilibrium` 10%. Final estimate 4.36%, inside the hard [4.21, 6.87] range Exhibit 4 requires.

> Selection: a custom blend of yield_building_block (75%), survey_consensus (15%) and bl_equilibrium (10%), giving 4.36%. This is below the 4.86% auto-blend and close to the 4.40% yield building block.

Why I depart from the auto-blend: it gives 24% combined weight to historical_erp and regime_adjusted. Both lean on a 1990-2025 sample that was one long fall in yields (Key consideration 2's CRO caveat). Over a horizon near duration, their premia overstate what a 4.19% starting yield can deliver. I set both to zero. The three retained candidates are forward-looking and cluster within 4.21-4.40%, which keeps the estimate close to the starting yield, as Key consideration 1 requires.

Risk notes:
- **Path sensitivity:** with a duration near 7.5 years, a 100bp move in yields is worth roughly ±7% of price (Key consideration 4), so the point estimate is uncertain around a well-anchored centre.
- **Inflation asymmetry:** inflation is the asymmetric downside (Key consideration 5). The 6.52% covariance volatility should be read as a floor in an inflationary state, not a central estimate.
- **Benchmark weight:** this sleeve is 30% of the IPS benchmark (Key consideration 3). An optimistic, history-driven CMA here would distort tracking error for every candidate portfolio, which is another reason to stay at the yield.

The governing IPS is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.21% | the most pessimistic available candidate is `survey_consensus` at 4.21%, -0.15pp against the judged estimate. SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back. |
| **base** | 4.36% | The judge's estimate, 4.36%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 6.87% | the most optimistic available candidate is `historical_erp` at 6.87%, +2.51pp against the judged estimate. +2.67% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Starting yield predicts the return.** Over a horizon close to the duration, the entry yield explains most of the realised return. This is the single most defensible building block in the fixed-income sleeve, and a CMA far from the starting yield needs a reason.
2. **The equity hedge is regime-dependent and it has failed.** The negative stock-bond correlation that makes this the classic diversifier held through the 1998-2020 period and broke in 2022, when both legs fell together. Our own CRO flags this: the 1993-onward panel is almost entirely a falling-yield bull market, so backtested drawdown understates a rate-and-inflation shock.
3. **It is 30% of the IPS benchmark.** An error here moves the tracking-error budget for every candidate portfolio, not just this sleeve's own weight.
4. **Duration around seven and a half years.** Enough price sensitivity that a 100bp yield move is worth roughly 7% of price, so the CMA is sensitive to the path assumed for yields and not only to their level.
5. **Inflation is the asymmetric risk.** A nominal bond has no protection against an inflation surprise, and the sample here contains only one real episode of that. Treat the historical volatility as a floor rather than a central estimate for an inflationary state.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp:mcti[b7ret/b10ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `IEF` (etf): 2002-08-31 to 2025-02-28, 271 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
