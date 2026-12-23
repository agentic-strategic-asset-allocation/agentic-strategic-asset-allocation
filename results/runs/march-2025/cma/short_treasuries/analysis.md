# Short-Term Treasuries — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 4.00%** over 3 years, nominal, against expected volatility of 1.71%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 85%, `bl_equilibrium` 15%). The 5 available candidates span 3.96%–5.14% (1.18pp), described as **tight** dispersion.

## 2. The asset class

**Short-Term Treasuries** (fixed income), tracked by `SHY` against ICE US Treasury 1-3 Year.

- **Macro sensitivity:** Growth (-), Rates (-), Inflation (-), Dollar (0)
- **Primary valuation lens:** the yield level (`DGS1`, `DGS2`, `DGS3`); carry is almost the whole return
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The late-cycle call is low-confidence (0.35) with stagflationary risk and a 20-35% recession probability. For a 1-3 year Treasury sleeve the regime matters through the path of short rates, not through a premium. The 1-3 year yield (3.95%) sits below the 4.20% T-bill, so the market already prices some easing over the horizon. Key consideration 5 applies: if the Fed cuts, coupons and maturities reinvest at lower rates. The ~1.9-year duration recovers part of that as price gain early on, but over three years the starting yield, not today's bill rate, is the better anchor. The regime_adjusted candidate (4.86%) adds a +0.60% late-cycle excess return to today's T-bill. That excess was earned in past late-cycle windows when short yields were falling from higher levels and the curve was not inverted against bills. I give it no weight rather than letting a low-confidence regime label lift a carry-driven estimate.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 5.15% | 1.81% | 0.11 | 0.15 | -0.6% | -0.6% | 83% |
| 3y (36m) | 2.09% | 2.42% | -0.92 | -1.04 | -3.6% | -1.4% | 64% |
| 5y (60m) | 1.19% | 2.02% | -0.72 | -0.85 | -5.4% | -1.4% | 55% |
| 10y (120m) | 1.34% | 1.59% | -0.32 | -0.40 | -5.4% | -1.4% | 59% |
| since_1990 (422m) | 3.68% | 1.79% | 0.58 | 0.96 | -5.4% | -1.4% | 73% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intermediate_treasuries | +0.84 | commodities | -0.24 |
| long_treasuries | +0.70 | us_small_cap | -0.01 |
| ig_corporates | +0.62 | us_value | +0.01 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +3.8900 | +0.529 | DGS2: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The valuation lens is the yield level: the mean of DGS1/DGS2/DGS3 is 3.95%, and the yield_level signal (+0.53) says this is high against the asset's own history. That supports a solid nominal carry, but carry is close to the whole return (consideration 1), so the estimate should sit near 3.95%, not above it. Roll-down (consideration 4) adds roughly nothing today. With 1-3 year yields at or below the 3-month bill, the front of the curve is flat to inverted, so the roll is not positive and I add nothing for it. historical_erp (5.14%) is structurally inflated for this purpose. Its +0.94% excess return comes from 1990-2026, a secular fall in yields that repeatedly handed short bonds price gains. It also stacks that excess on a 4.20% bill that exceeds today's 1-3 year yield. I give it zero weight. bl_equilibrium (4.20%) is a CAPM equilibrium with a ~0% premium, equal to the current bill. It is a reasonable cross-check on the upper side, so it gets a small weight.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0431 | +0.533 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0187 | +0.518 | price against its 10-month moving average |
| mean_reversion | +0.0629 | -0.118 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0431 | -0.333 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is mildly positive (+0.28), driven by yield_level (+0.53), momentum (+0.53) and trend (+0.52). These reflect the recent 5.15% one-year return as yields came off their highs, plus an attractive starting yield. The macro alignment signals are all near zero, consistent with an asset whose return is mostly mechanical carry. Relative momentum (-0.33) and mean reversion (-0.12) lean slightly negative. Positive momentum for a short bond mostly records rate declines that have already happened. It does not justify projecting further price gains on top of carry, so I treat the signals as confirming the carry-based anchor rather than as grounds to move toward the historical or regime candidates.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0001 | -0.033 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.2821 | +0.000 | correlation with the growth score (-0.28) times its level today (-0.00) |
| inflation_alignment | +0.1531 | -0.035 | correlation with the inflation score (+0.15) times its level today (-0.23) |
| monetary_policy_alignment | -0.0931 | +0.019 | correlation with the monetary_policy score (-0.09) times its level today (-0.21) |
| financial_conditions_alignment | -0.0419 | -0.006 | correlation with the financial_conditions score (-0.04) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (1.71%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 5.14% | 0.30 | — | +0.94% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.86% | 0.25 | — | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.60% a year (all months +0.77%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.20% | 0.40 | 15% | Equilibrium excess return -0.00% at a 1.8% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 3.96% | 0.80 | 85% | 3.95% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3). |
| `auto_blend` | 4.35% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 85%, `bl_equilibrium` 15%. Final estimate 4.00%, inside the hard [3.96, 5.14] range Exhibit 4 requires.

> I chose a custom blend of yield_building_block (85%) and bl_equilibrium (15%), giving 4.00%, inside the [3.96, 5.14] range. For a fixed-income asset at a horizon close to its duration, the starting yield is the strongest single predictor. It also carries the highest stated confidence (0.80), and dispersion is tight (1.18pp). I depart from it only slightly toward the 4.20% equilibrium, to allow for modest price gains if the priced easing arrives early in the horizon. I exclude historical_erp and regime_adjusted. Both add back-tested excess returns earned during a secular decline in yields, on top of a T-bill that currently exceeds the 1-3 year yield. That would overstate carry, which is the actual return here. The auto-blend (4.35%) gives those two methods 31% weight by their own confidence, which is why I override it.

Sharpe flag for downstream PC agents (consideration 2): on the auto-blend inputs this sleeve shows the highest ex-ante Sharpe in the universe (~0.52), because a small premium is divided by 1.71% volatility. At 4.00%, the premium over today's 4.20% bill is slightly negative. Against a lower expected cash path it is small and positive. Either way the ratio is very sensitive to the risk-free assumption, and return-optimised methods should not be allowed to crowd into this sleeve on that basis.

The asset is also a near-substitute for cash (consideration 3). Large combined weights in short_treasuries and cash amount to one position with reinvestment risk, not diversification. Confidence is medium_high: carry makes this one of the most reliable CMAs in the universe, but the inverted front end and the uncertain easing path leave real reinvestment uncertainty. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.96% | the most pessimistic available candidate is `yield_building_block` at 3.96%, -0.04pp against the judged estimate. 3.95% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3). |
| **base** | 4.00% | The judge's estimate, 4.00%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 5.14% | the most optimistic available candidate is `historical_erp` at 5.14%, +1.14pp against the judged estimate. +0.94% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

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
- `SHY` (etf): 2002-08-31 to 2025-02-28, 271 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
