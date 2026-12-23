# High-Yield Corporates — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.60%** over 3 years, nominal, against expected volatility of 8.61%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 75%, `bl_equilibrium` 15%, `regime_adjusted` 10%). The 5 available candidates span 5.34%–8.11% (2.77pp), described as **tight** dispersion.

## 2. The asset class

**High-Yield Corporates** (fixed income), tracked by `HYG` against iBoxx USD Liquid High Yield.

- **Macro sensitivity:** Growth (++), Rates (-), Inflation (0), Dollar (0)
- **Primary valuation lens:** the yield level (`BAMLH0A0HYM2EY`) and the spread (`BAMLH0A0HYM2`)
- **Return history from** 1980-02-29 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The stage-1 call is late-cycle with stagflationary risk, at low confidence (0.35) and a 20-35% recession probability. For high yield this is the regime where the credit cycle matters most. Key consideration 3 applies: HY behaves like equity in a growth shock, so a late-cycle environment argues for valuation and regime-aware methods over long-run averages. The regime_adjusted candidate gets a small weight (10%). Its forward-looking late_cycle excess return (+2.34% versus +3.38% unconditional) confirms that late-cycle entry points have historically produced below-average HY returns. It is still shrunk toward the unconditional premium, and its confidence (0.25) is low, so it is supporting evidence rather than an anchor. The low regime confidence is also why I keep the full long-run 2.5pp credit-loss haircut in the yield building block rather than trimming it on the assumption of a benign default cycle.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 10.03% | 4.17% | 1.16 | 1.93 | -1.4% | -1.4% | 75% |
| 3y (36m) | 4.37% | 9.41% | 0.06 | 0.08 | -12.2% | -7.0% | 64% |
| 5y (60m) | 3.89% | 9.57% | 0.18 | 0.25 | -15.2% | -10.0% | 60% |
| 10y (120m) | 3.97% | 7.68% | 0.31 | 0.44 | -15.2% | -10.0% | 63% |
| since_1990 (422m) | 6.42% | 8.51% | 0.46 | 0.69 | -30.2% | -11.4% | 70% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| usd_em_debt | +0.83 | cash | +0.05 |
| us_large_cap | +0.82 | long_treasuries | +0.26 |
| us_value | +0.81 | short_treasuries | +0.28 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> The primary lens is the yield level (BAMLH0A0HYM2EY, 7.47%) and the spread. Against a T-bill of about 4.2% and comparable-maturity Treasuries near 4%, the implied spread is roughly 3.5pp, at the tight end of its post-1990 range. The starting yield therefore looks moderate, while the compensation for default risk looks thin. Key consideration 1 is the decisive one: the yield is not the expected return. The yield_building_block candidate already nets out a 2.50% expected credit loss, consistent with roughly 4% defaults and 40% recovery. I do not subtract it again. Key consideration 2 points further down: yield-to-worst does not fully capture call asymmetry, because issuers refinance when spreads are tight and investors keep the downside. Key consideration 5 adds that liquid-index default history flatters the asset class. Both argue against any upward departure from the yield-based figure. With a duration of about 3-4 years against a 3-year horizon (key consideration 4), the starting yield is a strong predictor, and the view is a credit-cycle view, not a Fed view.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0871 | +0.213 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0358 | +0.171 | price against its 10-month moving average |
| mean_reversion | +0.1414 | +0.092 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0871 | +0.222 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is mildly positive (+0.09). It comes almost entirely from the technicals: momentum +0.21, relative momentum +0.22, trend +0.17. These reflect a strong trailing year (10.0% return, 4.2% volatility) driven by spread compression and carry. That compression is exactly why spreads now start tight, so the momentum largely describes valuation already used up rather than future return. The macro alignment signals are near zero, and regime_fit is slightly negative (-0.07), consistent with weaker HY returns in late-cycle months. The signals do not justify moving toward the 8.11% historical figure. They justify only a modest lift above the bare yield-building-block estimate, which the BL and regime weights provide.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0009 | -0.073 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0080 | +0.000 | correlation with the growth score (-0.01) times its level today (-0.00) |
| inflation_alignment | +0.0760 | -0.017 | correlation with the inflation score (+0.08) times its level today (-0.23) |
| monetary_policy_alignment | -0.0535 | +0.011 | correlation with the monetary_policy score (-0.05) times its level today (-0.21) |
| financial_conditions_alignment | +0.3079 | +0.048 | correlation with the financial_conditions score (+0.31) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (8.61%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 8.11% | 0.30 | — | +3.91% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.91% | 0.25 | 10% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +2.34% a year (all months +3.38%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 6.00% | 0.40 | 15% | Equilibrium excess return +1.80% at a 1.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.34% | 0.80 | 75% | 7.47% starting yield - 2.50% expected credit loss + 0.37% variance add-back (mean of BAMLH0A0HYM2EY). |
| `auto_blend` | 6.19% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 75%, `bl_equilibrium` 15%, `regime_adjusted` 10%. Final estimate 5.60%, inside the hard [5.34, 8.11] range Exhibit 4 requires.

> Dispersion is tight (2.77pp), so the choice is about calibration within the range rather than reconciling conflicting views. The weights are 75% yield_building_block, 15% bl_equilibrium and 10% regime_adjusted, which gives 5.60%. The yield building block (5.34%, confidence 0.80) is the strongest single candidate for a short-duration bond at a 3-year horizon, and it correctly subtracts the 2.5pp expected credit loss, which is this asset's most common error (key consideration 1). BL equilibrium (6.00%) adds a modest cross-asset anchor reflecting HY's equity-like covariance (key consideration 3). I give zero weight to historical_erp (8.11%). It reflects a 1990-2025 sample dominated by secularly falling yields and frequently wider starting spreads, so it does not apply when spreads start near historical tights. Its confidence (0.30) already acknowledges this. The auto-blend (6.19%) gives that backward-looking estimate 17% weight on its stated confidence alone, which overstates the forward return in this environment. I stay close to the yield-based estimate because call asymmetry and index survivorship (key considerations 2 and 5) mean even the netted yield may be generous. The resulting 5.60% is about 1.4pp over T-bills at 8.6% volatility, a Sharpe near 0.16. That is low but consistent with tight spreads in a late-cycle regime. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.34% | the most pessimistic available candidate is `yield_building_block` at 5.34%, -0.26pp against the judged estimate. 7.47% starting yield - 2.50% expected credit loss + 0.37% variance add-back (mean of BAMLH0A0HYM2EY). |
| **base** | 5.60% | The judge's estimate, 5.60%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 8.11% | the most optimistic available candidate is `historical_erp` at 8.11%, +2.51pp against the judged estimate. +3.91% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **The yield is not the expected return.** Subtract expected credit losses: the long-run default rate has averaged roughly 4% a year with recoveries near 40%, which is a haircut of around 2.4pp on the headline yield. A CMA that uses yield-to-worst untouched is systematically too high, and this is the single most common error on this asset.
2. **Yield-to-worst already understates the call problem.** High-yield bonds are callable, so issuers refinance when spreads tighten and investors keep the downside. The realised return distribution is left-skewed beyond what volatility shows.
3. **It behaves like equity when it matters.** Correlation of 0.72 with US large cap on our matrix. In a growth shock this sleeve is an equity position with a coupon, which is why the Growth sensitivity is the strongest in the fixed-income group.
4. **Short duration, so spread risk not rate risk.** Duration around three to four years means much less Treasury sensitivity than IG. A view on this asset should be a view on the credit cycle, not on the Fed.
5. **The index excludes the weakest part of the market.** Liquid high-yield indices skip the smallest and least traded issues, so index default experience understates the asset class's and the available history is cleaner than the opportunity set.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `VWEHX` (active_fund): 1980-02-29 to 2007-04-30, 327 months
- `HYG` (etf): 2007-05-31 to 2025-02-28, 214 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
