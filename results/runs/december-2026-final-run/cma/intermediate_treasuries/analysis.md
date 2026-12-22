# Intermediate Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 4.98%** over 3 years, nominal, against expected volatility of 6.46%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 90%, `survey_consensus` 10%). The 6 available candidates span 4.21%–6.79% (2.58pp), described as **tight** dispersion.

## 2. The asset class

**Intermediate Treasuries** (fixed income), tracked by `IEF` against ICE US Treasury 7-10 Year.

- **Macro sensitivity:** Growth (-), Rates (--), Inflation (--), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS7`, `DGS10`); starting yield is the dominant predictor
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> The stage-1 call is a borderline late cycle at low confidence (0.32), and the rule-based prior is still expansion. That ambiguity is a reason to anchor on the method that does not depend on the regime label. For a 7-10 year Treasury the starting yield sets most of the 3-year return whichever regime prevails. Regime only changes the path of yields. In a slide into recession (20-35% probability), yields fall and price gains add to carry. If sticky inflation and restrictive real policy persist, yields could rise further. With duration near 7.5 years, 100bp is about 7% of price, and over 3 years that would cut roughly 2pp a year. I treat these two paths as broadly offsetting at the centre. The inflation leg is the fatter tail (key consideration 5), which is why I make a small downward tilt rather than an upward one. regime_adjusted (6.79) is conditioned on 'expansion' months that mostly sit inside the 1990-2020 secular fall in yields, so I give it no weight.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -2.24% | 6.15% | -0.94 | -1.16 | -6.7% | -3.4% | 42% |
| 3y (36m) | 3.15% | 6.26% | -0.16 | -0.21 | -6.7% | -3.4% | 64% |
| 5y (60m) | -1.55% | 7.77% | -0.67 | -0.81 | -19.4% | -4.7% | 50% |
| 10y (120m) | 1.00% | 6.54% | -0.19 | -0.26 | -23.2% | -4.7% | 54% |
| since_1990 (443m) | 5.10% | 6.40% | 0.38 | 0.59 | -23.2% | -5.0% | 60% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| long_treasuries | +0.93 | commodities | -0.29 |
| short_treasuries | +0.85 | cash | +0.10 |
| ig_corporates | +0.78 | us_value | +0.13 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.9000 | +0.719 | DGS10: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The yield level is the valuation lens here. DGS7/DGS10 average 4.85%, and the yield_level signal scores +0.72 against the asset's own history, so entry valuation is attractive relative to the post-2008 era. That is exactly what yield_building_block captures: 4.85% yield plus a 0.21pp variance add-back gives 5.06%, with no credit loss on Treasuries. The historical methods (6.72, 6.79) get a 2.3-2.6pp excess return from a sample in which yields fell from about 8% toward zero. That capital gain cannot repeat from a 4.85% start, so they overstate the forward return and I exclude them. bl_equilibrium (4.37) gives a near-zero premium because the CAPM rewards Treasuries' hedge value against an equity-heavy ETF market portfolio. That hedge broke in 2022 (key consideration 2), and the method's premium is an artifact of the ETF weights rather than a view on yields, so I exclude it too. survey_consensus (4.21) is a 10-year SPF bond-return median. Its horizon is longer than ours, but it is an independent check that implicitly embeds some yield normalisation, so it gets a small weight.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0229 | -0.406 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0048 | -0.260 | price against its 10-month moving average |
| mean_reversion | +0.0988 | +0.016 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0229 | -0.444 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The macro alignment signals are all near zero, so they neither confirm nor contradict the carry-based estimate. The technicals are negative: momentum_12_1 -0.41, relative momentum -0.44, trend -0.26. That reflects the -2.24% trailing year as yields rose, but for a bond, recent price weakness is the mechanism that raised the entry yield. Momentum effects are short-lived next to a 3-year carry horizon, so I do not lower the estimate for them beyond the small survey tilt. The +0.72 valuation signal is the one that matters for this horizon, and it supports a return near the starting yield rather than near the lower equilibrium figures. The composite of +0.17 is mildly constructive and consistent with a CMA close to yield.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0001 | -0.012 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0933 | -0.007 | correlation with the growth score (-0.09) times its level today (+0.07) |
| inflation_alignment | +0.1677 | -0.029 | correlation with the inflation score (+0.17) times its level today (-0.17) |
| monetary_policy_alignment | +0.0119 | -0.004 | correlation with the monetary_policy score (+0.01) times its level today (-0.32) |
| financial_conditions_alignment | -0.0370 | +0.001 | correlation with the financial_conditions score (-0.04) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (6.46%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 6.72% | 0.30 | — | +2.44% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 6.79% | 0.25 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.58% a year (all months +2.34%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 4.37% | 0.40 | — | Equilibrium excess return +0.09% at a 2.9% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | 4.21% | 0.50 | 10% | SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back. |
| `yield_building_block` | 5.06% | 0.80 | 90% | 4.85% starting yield - 0.00% expected credit loss + 0.21% variance add-back (mean of DGS7, DGS10). |
| `auto_blend` | 5.16% | 0.53 | — | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 90%, `survey_consensus` 10%. Final estimate 4.98%, inside the hard [4.21, 6.79] range Exhibit 4 requires.

> The final estimate is 4.98%: 90% yield_building_block (5.06%) and 10% survey_consensus (4.21%), inside the [4.21, 6.79] range. The starting yield is the most defensible building block in the fixed-income sleeve at a horizon near duration (key consideration 1), so I keep the estimate within 10bp of it. The small tilt toward the survey has a specific purpose: it hedges the asymmetric inflation and rising-yield risk to a nominal 7.5-year-duration bond (key considerations 4 and 5). Leaving out roll-down on an upward-sloping curve roughly offsets that tilt. I give no weight to historical_erp or regime_adjusted. Both are inflated by the 1990-2020 secular rally, and both CRO flags apply: the panel is a falling-yield bull market and understates a rate-and-inflation shock. I also give no weight to bl_equilibrium, whose near-zero premium rests on a stock-bond hedge that failed in 2022. The confidence-weighted auto-blend (5.16%) is about 18bp higher only because it gives those historical methods about 24% weight. Because this asset is 30% of the IPS benchmark (key consideration 3), I prefer an estimate tied to an observable yield over one inflated by backward-looking methods. That error would carry into tracking error for every candidate portfolio. Covariance-matrix volatility is 6.46%, and I treat it as a floor in an inflationary state. Governing policy is config/ips.yaml, status ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.21% | the most pessimistic available candidate is `survey_consensus` at 4.21%, -0.77pp against the judged estimate. SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back. |
| **base** | 4.98% | The judge's estimate, 4.98%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 6.79% | the most optimistic available candidate is `regime_adjusted` at 6.79%, +1.81pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.58% a year (all months +2.34%); credibility weight 0.72, plus 4.28% T-bill. |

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
- `IEF` (etf): 2002-08-31 to 2026-11-30, 292 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
