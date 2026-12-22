# Short-Term Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 4.65%** over 3 years, nominal, against expected volatility of 1.69%. Judge confidence **high**, selection by **custom blend** (`yield_building_block` 85%, `bl_equilibrium` 15%). The 5 available candidates span 4.28%–5.13% (0.86pp), described as **tight** dispersion.

## 2. The asset class

**Short-Term Treasuries** (fixed income), tracked by `SHY` against ICE US Treasury 1-3 Year.

- **Macro sensitivity:** Growth (-), Rates (-), Inflation (-), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS1`, `DGS2`, `DGS3`); carry is almost the whole return
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 reads late-cycle at low confidence (0.32): policy is restrictive in real terms (monetary_policy -0.32), inflation is sticky, growth is flat, and recession probability is 20-35%. For a roughly 2-year-duration sleeve, the regime matters through the reinvestment path, not the price path (Key consideration 5). Over a 3-year horizon the current 1-3 year yield is effectively locked for about two years. The final year reinvests at whatever the front end offers then. A late-cycle backdrop with restrictive real policy raises the odds that the Fed eases within the horizon, so the reinvestment yield in year three is more likely to sit below today's 4.70% than above it. The price gain from easing arrives early and is roughly offset by lower carry later. This argues for a small haircut to the starting yield, not an add-on. The regime_adjusted candidate keys on 'expansion' labels (the rule-based prior), not the judged late-cycle state. It also inherits the 1990-2026 secular decline in yields, so it is not the right instrument for this regime view, and I give it zero weight.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 1.70% | 1.34% | -1.52 | -1.62 | -0.5% | -0.5% | 83% |
| 3y (36m) | 3.79% | 1.60% | -0.37 | -0.46 | -0.6% | -0.6% | 81% |
| 5y (60m) | 2.02% | 2.09% | -0.95 | -1.08 | -4.9% | -1.4% | 67% |
| 10y (120m) | 1.77% | 1.65% | -0.45 | -0.56 | -5.4% | -1.4% | 63% |
| since_1990 (443m) | 3.64% | 1.77% | 0.53 | 0.87 | -5.4% | -1.4% | 73% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intermediate_treasuries | +0.85 | commodities | -0.26 |
| long_treasuries | +0.69 | us_small_cap | +0.05 |
| intl_sovereigns | +0.66 | us_value | +0.07 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.7100 | +0.706 | DGS2: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> Valuation for this asset is the yield level, and carry is almost the whole return (Key consideration 1). The mean of DGS1/DGS2/DGS3 is 4.70%, high against its own history; the yield_level signal is +0.71. The 1-3 year yield sits about 42bp above the 4.28% T-bill, so the very front of the curve slopes up. Roll-down is therefore modestly positive rather than negative (Key consideration 4). The yield_building_block captures the starting yield but not the roll, so on curve shape alone the estimate could sit a few basis points above 4.71%. Against that, the late-cycle reinvestment risk pulls it down. I treat these as roughly offsetting, with the reinvestment risk slightly larger given 20-35% recession odds. The historical candidates (5.13%, 5.04%) are built on 1990-2026 excess returns earned during a secular fall in yields, which flattered short-duration Treasuries through repeated price gains. Their components show this: excess returns of +0.68% to +0.85% that today's 42bp term spread cannot support without further rate declines. I set both to zero weight. BL equilibrium (4.28%, zero implied premium) is a CAPM artifact of a 1.7% market weight and a hedge-like covariance with the equity-heavy portfolio. It is still a useful lower anchor for a cash substitute, so it gets a small weight.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0160 | -0.043 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0066 | -0.026 | price against its 10-month moving average |
| mean_reversion | +0.1122 | -0.487 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0160 | +0.111 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is +0.22, and it is driven almost entirely by the valuation signal: the yield level at +0.71 is the dominant predictor of bond return. That confirms anchoring on the yield_building_block. The technical signals are weak or mildly negative. Mean_reversion at -0.49 says the 36-month run has been strong, which for a 1-3 year bond mostly reflects yields having been rebuilt from very low levels, not stretched pricing. Momentum (-0.04) and trend (-0.03) are near zero. Regime_fit (-0.22) says this sleeve has historically lagged its average during expansion months, consistent with carry being the only engine when cuts are not arriving. The macro alignment signals are all within ±0.03 and carry no information. The signals point the same way as the yield method, and nothing argues for departing upward from carry. The small negative technical and regime readings are consistent with the slight downward tilt from the BL weight.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0005 | -0.220 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.3066 | -0.022 | correlation with the growth score (-0.31) times its level today (+0.07) |
| inflation_alignment | +0.1959 | -0.034 | correlation with the inflation score (+0.20) times its level today (-0.17) |
| monetary_policy_alignment | -0.0678 | +0.022 | correlation with the monetary_policy score (-0.07) times its level today (-0.32) |
| financial_conditions_alignment | -0.0370 | +0.001 | correlation with the financial_conditions score (-0.04) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (1.69%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 5.13% | 0.30 | — | +0.85% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 5.04% | 0.25 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +0.79% a year (all months +0.68%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 4.28% | 0.40 | 15% | Equilibrium excess return -0.00% at a 1.7% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.71% | 0.80 | 85% | 4.70% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3). |
| `auto_blend` | 4.73% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 85%, `bl_equilibrium` 15%. Final estimate 4.65%, inside the hard [4.28, 5.13] range Exhibit 4 requires.

> Final estimate 4.65% = 0.85 × yield_building_block (4.71%) + 0.15 × bl_equilibrium (4.28%), within the [4.28, 5.13] range. This is a fixed-income sleeve with duration near two years and a 3-year horizon, so the starting yield is the strongest single predictor (Key consideration 1). I anchor on yield_building_block. It is a Treasury yield with zero credit loss and a negligible variance add-back, so no double-counting arises.

I depart from it only slightly, for a specific reason: reinvestment risk. Policy is restrictive, the regime is late-cycle and recession odds are 20-35%, so the final year of the horizon is more likely to reinvest below 4.70% (Key consideration 5). Positive roll-down from an upward-sloping 1-3 year curve partly offsets this (Key consideration 4). The 15% BL weight expresses the net haircut and keeps the estimate tethered to the T-bill, which this asset closely substitutes for.

I excluded historical_erp and regime_adjusted. Their 0.7-0.85pp excess returns come from a 36-year bull market in bonds that cannot repeat from a 42bp term spread. I also did not accept the auto-blend, because it gives those two methods 31% weight on confidence alone.

Sharpe flag for downstream PC agents (Key consideration 2): the implied excess return over T-bills is about 0.37pp on 1.69% volatility, a Sharpe of about 0.22 on this estimate. Volatility is tiny, so return-optimised methods will tend to crowd into this sleeve; the reference figure of about 0.52 on other inputs was the highest in the universe. The ratio is arithmetically correct but economically a carry trade on a near-cash asset, and position limits should bind rather than the optimiser's preference.

Cash substitution (Key consideration 3): short_treasuries and cash are highly correlated. Large combined weights are effectively one position with little independent diversification value.

Dispersion is tight (0.86pp), consistent with a near-mechanical CMA, so confidence is high.

Governing policy: config/ips.yaml, status ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.28% | the most pessimistic available candidate is `bl_equilibrium` at 4.28%, -0.37pp against the judged estimate. Equilibrium excess return -0.00% at a 1.7% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| **base** | 4.65% | The judge's estimate, 4.65%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 5.13% | the most optimistic available candidate is `historical_erp` at 5.13%, +0.48pp against the judged estimate. +0.85% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Carry is the return.** With duration near two years, price change is a small share of total return over a three-year horizon. The starting yield plus roll-down is close to the whole estimate, which makes this one of the most reliable CMAs in the universe.
2. **Watch the Sharpe ratio it implies.** On our inputs this asset has the highest ex-ante Sharpe of all eighteen - about 0.52 against 0.39 for the next best - because a small term premium divided by 1.7% volatility is a large ratio. That is arithmetically correct and it makes every return-optimised PC method crowd into it. Flag it in your rationale so the downstream agents are not surprised.
3. **It is a near-substitute for cash.** High correlation with `cash` and little independent diversification value. A portfolio holding large weights in both is holding one position.
4. **Roll-down matters when the curve slopes up.** A 3-year bond held for a year becomes a 2-year bond and is repriced at a lower yield, adding return beyond the coupon. An inverted curve reverses that, so the sign of the roll depends on the curve shape today.
5. **Reinvestment risk, not price risk, is the exposure.** Falling short rates hurt this sleeve over a 3-year horizon even though they raise its price today.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp:mcti[b2ret]` (index): 1980-01-31 to 2002-07-31, 271 months
- `SHY` (etf): 2002-08-31 to 2026-11-30, 292 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
