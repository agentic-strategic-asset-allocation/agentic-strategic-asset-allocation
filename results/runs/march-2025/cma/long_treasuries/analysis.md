# Long-Term Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.36%** over 3 years, nominal, against expected volatility of 12.55%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 75%, `bl_equilibrium` 15%, `regime_adjusted` 10%). The 5 available candidates span 4.35%–7.73% (3.38pp), described as **moderate** dispersion.

## 2. The asset class

**Long-Term Treasuries** (fixed income), tracked by `TLT` against ICE US Treasury 20+ Year.

- **Macro sensitivity:** Growth (-), Rates (---), Inflation (---), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS20`, `DGS30`) and the term premium
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The late-cycle call has low confidence (0.35) and a stagflationary tilt. That is a two-sided risk for the longest nominal duration in the universe, about 16-17 years. A deflationary growth shock (recession probability 20-35%) would produce large convex gains. Sticky core inflation and rising short-horizon inflation expectations would produce the largest losses in the universe, where 100bp is worth roughly 16% of price. Exhibit 4 tilts late-cycle judgments toward regime-adjusted and valuation methods, so regime_adjusted keeps a small weight. Its 6.39% is pulled up toward the unconditional premium by a 0.65 credibility weight, while the late-cycle forward excess itself was only +1.33%. Because the regime confidence is low and the regime_fit signal is negative (-0.16), I do not lean on it beyond 10%.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 2.21% | 14.09% | -0.12 | -0.15 | -9.7% | -6.5% | 75% |
| 3y (36m) | -9.95% | 17.41% | -0.76 | -0.95 | -37.4% | -9.4% | 47% |
| 5y (60m) | -7.49% | 15.29% | -0.60 | -0.76 | -47.6% | -9.4% | 48% |
| 10y (120m) | -0.84% | 13.73% | -0.13 | -0.18 | -47.6% | -9.4% | 49% |
| since_1990 (422m) | 5.62% | 12.22% | 0.29 | 0.45 | -47.6% | -13.1% | 57% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intermediate_treasuries | +0.94 | commodities | -0.32 |
| ig_corporates | +0.75 | us_value | +0.05 |
| short_treasuries | +0.70 | us_small_cap | +0.05 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.6400 | +0.538 | DGS30: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> For a bond the valuation lens is the starting yield. The DGS20/DGS30 average of 4.64% sits high relative to the post-2008 history (yield_level signal +0.54), so the asset is cheap on its own terms. My term-premium assumption is modest and positive. The long yield is about 44bp above the 4.20% T-bill on a compound basis, and BL's equilibrium excess of +0.15% marks the near-zero floor. That small spread is what separates this sleeve from intermediate Treasuries; I do not assume a restoration of the historical ~3.5pp excess. The historical_erp figure of 7.73% is excluded. Its 1990-2025 sample is a secular fall in yields from about 8% to about 4%, and those repeated capital gains cannot recur from today's starting point. It is a headline that overstates the forward return, so it gets zero weight rather than its 17% blend share. There is no credit loss for Treasuries, so nothing is netted twice.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0259 | -0.253 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0186 | +0.019 | price against its 10-month moving average |
| mean_reversion | -0.2690 | +0.748 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0259 | -0.889 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The signals are mixed and net mildly positive (+0.12). Valuation (yield_level +0.54) and mean reversion (+0.75, after a roughly 37% three-year drawdown) support a return at or above the starting yield. Momentum (-0.25) and relative momentum (-0.89, among the weakest of the 18) argue against tilting higher. The macro alignment signals are essentially zero, consistent with TLT's unstable relation to the regime dimensions. Net, the signals confirm anchoring on the yield. They do not justify moving toward the historical or regime figures, and I hedge only slightly above the pure yield candidate. No flow or positioning view is claimed, since none can be sourced.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0030 | -0.163 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0193 | +0.000 | correlation with the growth score (-0.02) times its level today (-0.00) |
| inflation_alignment | +0.1464 | -0.033 | correlation with the inflation score (+0.15) times its level today (-0.23) |
| monetary_policy_alignment | +0.0078 | -0.002 | correlation with the monetary_policy score (+0.01) times its level today (-0.21) |
| financial_conditions_alignment | -0.0211 | -0.003 | correlation with the financial_conditions score (-0.02) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (12.55%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 7.73% | 0.30 | — | +3.53% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 6.39% | 0.25 | 10% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.33% a year (all months +3.79%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.35% | 0.40 | 15% | Equilibrium excess return +0.15% at a 4.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.43% | 0.80 | 75% | 4.64% starting yield - 0.00% expected credit loss + 0.79% variance add-back (mean of DGS20, DGS30). |
| `auto_blend` | 5.72% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 75%, `bl_equilibrium` 15%, `regime_adjusted` 10%. Final estimate 5.36%, inside the hard [4.35, 7.73] range Exhibit 4 requires.

> Under the ratified IPS, I set 5.36% for Long-Term Treasuries, built around the yield building block at 75%. Its starting yield of 4.64% plus a 0.79pp variance add-back gives the arithmetic 5.43%, and the starting yield is the strongest single predictor of bond return.

The 3-year horizon is short against a duration near 17 years. Realised return will therefore be dominated by the yield path, and the uncertainty around this point is wide. Convexity gives an asymmetric upside in a deflationary shock, which the 12.55% covariance volatility does not capture.

The other weights:
- **BL equilibrium (15%):** reflects the near-zero term premium of recent years and the hedge value of duration in a CAPM portfolio.
- **Regime-adjusted (10%):** admits some late-cycle forward evidence.
- **Historical ERP (0%):** excluded as structurally biased by the 1990-2021 bond bull market.

The result sits slightly below the 5.72% auto-blend and within the [4.35, 7.73] range. The asset's drawdown exceeded 45% in 2020-2023, so it is not a low-risk defensive holding. Portfolios that hold it remain subject to the IPS -25% drawdown limit.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.35% | the most pessimistic available candidate is `bl_equilibrium` at 4.35%, -1.01pp against the judged estimate. Equilibrium excess return +0.15% at a 4.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| **base** | 5.36% | The judge's estimate, 5.36%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 7.73% | the most optimistic available candidate is `historical_erp` at 7.73%, +2.37pp against the judged estimate. +3.53% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **The most rate-sensitive asset in the universe.** Duration around sixteen to seventeen years, so a 100bp move in yields is worth roughly 16% of price. Nothing else here responds to rates on that scale.
2. **A 'safe' asset with equity-like drawdown.** The 2020-2023 decline exceeded 45% peak to trough, deeper than most equity sleeves suffered in the same window. Any narrative calling this a defensive holding has to address that, and the -25% IPS drawdown limit applies to portfolios holding it.
3. **Convexity makes the response asymmetric.** For large yield moves the price gain from falling yields exceeds the loss from an equal rise. That is a genuine positive for a tail hedge and it is invisible to a covariance matrix, which sees only symmetric variance.
4. **The term premium is the judgement call.** Expected return decomposes into the expected average short rate plus a term premium, and estimates of that premium have been near zero or negative for much of the past decade. Say what you assume for it; it is the difference between this sleeve and intermediate Treasuries.
5. **A poor inflation hedge and a good deflation hedge.** The longest nominal duration means the largest loss if inflation surprises upward, and the largest gain in a deflationary growth shock. It is a bet on the direction of that surprise.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp:mcti[b20ret/b30ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `TLT` (etf): 2002-08-31 to 2025-02-28, 271 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
