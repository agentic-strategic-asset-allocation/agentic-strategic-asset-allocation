# Long-Term Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.84%** over 3 years, nominal, against expected volatility of 12.43%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 85%, `bl_equilibrium` 15%). The 5 available candidates span 4.44%–8.47% (4.04pp), described as **moderate** dispersion.

## 2. The asset class

**Long-Term Treasuries** (fixed income), tracked by `TLT` against ICE US Treasury 20+ Year.

- **Macro sensitivity:** Growth (-), Rates (---), Inflation (---), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS20`, `DGS30`) and the term premium
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32). The rule-based prior is still expansion, growth is flat rather than falling, inflation is sticky and real policy is restrictive. Recession odds are 20-35%. For the longest-duration asset in the universe this is a two-sided bet on the direction of the inflation surprise. Sticky inflation and a restrictive Fed argue against a fast drop in long yields. The recession tail is where this sleeve earns its keep, as the best deflation hedge here, helped by convexity on large rallies. Late-cycle logic tilts toward the valuation-anchored method, which for a bond is the starting yield. I give regime_adjusted (8.47) no weight for three reasons. It conditions on the 'expansion' label rather than the late-cycle call. Its +4.58% forward excess return comes from 1990-2020 expansions that sat inside a 35-year secular fall in yields. And the regime classification itself has low confidence.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -5.40% | 11.82% | -0.73 | -0.93 | -12.1% | -5.4% | 50% |
| 3y (36m) | 0.41% | 12.21% | -0.26 | -0.35 | -13.4% | -6.5% | 58% |
| 5y (60m) | -8.39% | 14.74% | -0.79 | -0.97 | -42.0% | -9.4% | 47% |
| 10y (120m) | -0.99% | 13.44% | -0.19 | -0.27 | -47.6% | -9.4% | 52% |
| since_1990 (443m) | 5.21% | 12.12% | 0.25 | 0.39 | -47.6% | -13.1% | 57% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intermediate_treasuries | +0.93 | commodities | -0.30 |
| ig_corporates | +0.76 | cash | +0.06 |
| short_treasuries | +0.69 | us_value | +0.11 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +5.3000 | +0.715 | DGS30: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The yield level is the valuation lens here. The 20/30-year average of 5.31% is high against post-1990 history: the yield_level signal is +0.72 and the 5-year return is -8.4%, so much of the repricing is behind us. My term premium assumption: the curve offers about 100bp over the 4.28% bill. Allowing for the bill rate drifting lower over time, I assume a modest positive term premium of roughly 0.5-1.0pp. That is above the near-zero or negative estimates of the last decade, but not a full restoration. This premium is what separates this sleeve from intermediate Treasuries. historical_erp (7.35) gets no weight because its +3.07% excess return was earned while yields fell from about 8% to about 2%. That capital-gain tailwind cannot repeat from a much lower starting point, and the 10-year -1% annual return shows the reverse. bl_equilibrium (4.44) gets 15%. It is a CAPM artifact of the hedging role, but it is a useful check that a near-zero term premium is a live possibility when stock-bond correlation turns negative again. One caveat: the 3-year horizon is well short of the 16-17 year duration. Yield changes over the horizon therefore dominate starting carry, since 100bp is worth about 16% of price, and that is why confidence is capped at medium.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0492 | -0.322 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0100 | -0.177 | price against its 10-month moving average |
| mean_reversion | +0.0339 | +0.203 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0492 | -0.778 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> Signals are split along the usual valuation-versus-momentum line. Valuation is clearly bullish (yield level +0.72), and the 36-month mean-reversion signal is mildly positive (+0.20). Technicals are bearish: 12-1 momentum is -0.32, trend -0.18, and relative momentum ranks near the bottom of the 18 assets (-0.78). The macro alignment signals are all close to zero, because measured correlations with the dimension scores are tiny. The composite is +0.19. Over a 3-year horizon valuation should outweigh 12-month momentum for a bond, which supports anchoring on the starting yield. The weak trend argues against leaning above it, for example toward the historical or regime methods. I hedge slightly below the yield anchor rather than above it.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0018 | +0.098 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0262 | -0.002 | correlation with the growth score (-0.03) times its level today (+0.07) |
| inflation_alignment | +0.1602 | -0.028 | correlation with the inflation score (+0.16) times its level today (-0.17) |
| monetary_policy_alignment | +0.0245 | -0.008 | correlation with the monetary_policy score (+0.02) times its level today (-0.32) |
| financial_conditions_alignment | +0.0124 | -0.000 | correlation with the financial_conditions score (+0.01) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (12.43%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 7.35% | 0.30 | — | +3.07% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 8.47% | 0.25 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +4.58% a year (all months +3.20%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 4.44% | 0.40 | 15% | Equilibrium excess return +0.16% at a 3.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 6.09% | 0.80 | 85% | 5.31% starting yield - 0.00% expected credit loss + 0.77% variance add-back (mean of DGS20, DGS30). |
| `auto_blend` | 6.27% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 85%, `bl_equilibrium` 15%. Final estimate 5.84%, inside the hard [4.44, 8.47] range Exhibit 4 requires.

> For a Treasury held over a horizon near duration, the starting yield is the strongest single predictor. yield_building_block (6.09%: 5.31% yield, zero credit loss, 0.77pp variance add-back to arithmetic) carries 85% of the weight. I depart from it modestly, giving 15% to bl_equilibrium (4.44%), for two specific reasons. First, the 3-year horizon is roughly a fifth of the 16-17 year duration, so the yield is a weaker guide than at a horizon equal to duration. Second, sticky inflation and restrictive policy leave real risk that the term premium compresses back toward the near-zero levels of the last decade. The result is 0.85×6.09 + 0.15×4.44 = 5.84%, about 1.56pp of arithmetic excess return over the 4.28% bill at 12.43% volatility, an implied Sharpe near 0.13. I set historical_erp and regime_adjusted to zero, not just down-weighted, because both are structurally inflated by the 1990-2026 secular yield decline, and regime_adjusted also conditions on the wrong regime label. Covariance volatility understates two features of this sleeve. It is a 'safe' asset with equity-like drawdowns (-47.6% peak to trough, well beyond the IPS -25% limit if held in size). And its convexity makes the payoff asymmetric, which favours its tail-hedge role in a deflationary shock. Portfolio construction should weigh both rather than read the 5.84% at face value. The governing IPS (config/ips.yaml) is ratified. Confidence is medium.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.44% | the most pessimistic available candidate is `bl_equilibrium` at 4.44%, -1.40pp against the judged estimate. Equilibrium excess return +0.16% at a 3.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| **base** | 5.84% | The judge's estimate, 5.84%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 8.47% | the most optimistic available candidate is `regime_adjusted` at 8.47%, +2.63pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +4.58% a year (all months +3.20%); credibility weight 0.72, plus 4.28% T-bill. |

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
- `TLT` (etf): 2002-08-31 to 2026-11-30, 292 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
