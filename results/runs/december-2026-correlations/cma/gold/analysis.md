# Gold — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.87%** over 3 years, nominal, against expected volatility of 17.92%. Judge confidence **low**, selection by **custom blend** (`bl_equilibrium` 80%, `regime_adjusted` 20%). The 4 available candidates span 5.54%–8.75% (3.21pp), described as **moderate** dispersion.

## 2. The asset class

**Gold** (real assets), tracked by `GLD` against LBMA Gold Price PM.

- **Macro sensitivity:** Growth (0), Rates (--), Inflation (+), Dollar (--)
- **Primary valuation lens:** no cash flow: real yields (`DFII10`), inflation expectations (`T5YIFR`) and the dollar (`DTWEXBGS`)
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle, but at low confidence (0.32). The rule-based prior is still expansion, and the regime_adjusted candidate conditions on expansion months. Gold's own regime-specific forward excess return after expansion months is only +1.48% a year. The candidate's 7.20% comes mostly from credibility shrinkage toward the 1990-2026 unconditional +6.64%, which is a sample dominated by two secular gold bull markets. That regime-specific premium sits close to BL's +1.26%, so both estimates point to a small premium over cash. The late-cycle features in the macro view are restrictive real policy (monetary_policy -0.32) and inflation not accelerating (inflation -0.17). These cut against gold through the real-yield channel rather than for it. Recession risk of 20-35% is gold's main upside tail, but it is a tail and not the base case. I keep regime_adjusted at only 20% weight because its headline is shrinkage-driven, and I tilt the blend toward the equilibrium anchor.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -14.37% | 27.94% | -0.56 | -0.75 | -31.3% | -11.7% | 42% |
| 3y (36m) | 20.73% | 20.03% | 0.83 | 1.36 | -31.3% | -11.7% | 64% |
| 5y (60m) | 14.95% | 17.92% | 0.66 | 1.10 | -31.3% | -11.7% | 57% |
| 10y (120m) | 11.51% | 15.54% | 0.62 | 1.07 | -31.3% | -11.7% | 52% |
| since_1990 (443m) | 5.73% | 18.10% | 0.25 | 0.38 | -43.6% | -17.9% | 50% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_sovereigns | +0.51 | us_small_cap | +0.05 |
| intl_corporates | +0.49 | commodities | +0.08 |
| emerging_markets | +0.40 | cash | +0.13 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Gold has no cash flow, so there is no valuation in the yield sense. Its lens is the real 10-year yield, inflation expectations and the dollar. With T-bills at 4.28% and real policy restrictive, the opportunity cost of holding a zero-coupon real asset is high. Long-run, gold's real return is close to zero, with a small negative storage carry. At roughly 2.3-2.5% breakeven inflation, a purchasing-power-preserving nominal return would be about 2.5-3% geometric. Adding back half the variance at 17.9% volatility (about 1.6pp) gives roughly 4-4.5% arithmetic. That lies below the lowest available candidate, 5.54%. The range constraint therefore already forces an implied positive real return, so I sit near the floor rather than adding to that claim. The 36-month run of +20.7% a year took price well above its long-run real trend. Elevated central-bank buying is price-insensitive and absent from pre-2010 history, and it argues against assuming full reversion. It does not argue for extrapolating the recent rally. Inverse_gordon and implied_erp_cape are structurally inapplicable: no dividends, earnings or buybacks. Yield_building_block and survey_consensus do not exist for this asset. I gave no weight to any of them.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0524 | -0.455 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.1614 | -0.840 | price against its 10-month moving average |
| mean_reversion | +0.6295 | -0.435 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0524 | -0.889 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> Signals point down and confirm a low estimate. The composite is -0.43. Trend is -0.84, with price below its 10-month average after a 31% drawdown. Relative momentum is -0.89, near the bottom of the 18 asset classes. The mean-reversion signal is -0.43 after a stretched three-year run. The macro alignment signals are all near zero, consistent with gold having weak correlation to the growth, inflation-score and financial-conditions dimensions. Regime_fit at -0.20 says expansion-labelled months have historically been below-average for gold. Nothing in the signal set argues for the upper half of the range. The bearish technicals over a 3-year horizon are noisy, though, and the range constraint stops me going below 5.54% anyway. I therefore express the signals by weighting the lowest candidate most heavily.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0051 | -0.199 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.1521 | -0.011 | correlation with the growth score (-0.15) times its level today (+0.07) |
| inflation_alignment | +0.0720 | -0.013 | correlation with the inflation score (+0.07) times its level today (-0.17) |
| monetary_policy_alignment | +0.0364 | -0.012 | correlation with the monetary_policy score (+0.04) times its level today (-0.32) |
| financial_conditions_alignment | +0.0379 | -0.001 | correlation with the financial_conditions score (+0.04) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (17.92%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 8.75% | 0.50 | — | +4.47% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 7.20% | 0.40 | 20% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +1.48% a year (all months +6.64%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.54% | 0.40 | 80% | Equilibrium excess return +1.26% at a 7.6% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to real_assets |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to real_assets |
| `survey_consensus` | — | — | — | unavailable: not applicable to real_assets |
| `yield_building_block` | — | — | — | unavailable: not applicable to real_assets |
| `auto_blend` | 7.28% | 0.44 | — | Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%. |

## 10. The judgment

Selection: **custom blend** — `bl_equilibrium` 80%, `regime_adjusted` 20%. Final estimate 5.87%, inside the hard [5.54, 8.75] range Exhibit 4 requires.

> Custom blend: 80% bl_equilibrium (5.54%) and 20% regime_adjusted (7.20%), giving 5.87%, near the bottom of the 5.54-8.75% range. I gave historical_erp zero weight. Its +4.47% excess over T-bills across 1990-2026 measures a price trend through two secular gold bull markets, not a premium earned from a cash flow. Gold has no yield to anchor such a premium, so treating that trend as a forward return would assert a regime change. The auto-blend (7.28%) gives that method its largest single weight (38%), so I did not accept it. BL is the most defensible anchor. Gold's near-zero correlation with the equity-heavy market portfolio (-0.02 with US large cap) earns it only a small CAPM premium of +1.26%. That matches its role as a diversifier rather than a return source. The return-based optimisers will see a modest gold return, while risk-based PC methods will still allocate to it for its diversification. That disagreement is expected and correct. The small regime_adjusted weight acknowledges structural central-bank demand and the recession tail. Even 5.87% arithmetic implies about 4.3% geometric, a real return of roughly +1.5-2% a year, already above gold's long-run near-zero real return. That is a further reason not to move higher. Confidence is low: only three candidates are available, none is cash-flow based, the BL weight uses ETF AUM inflated by the recent rally, and volatility is 17.9%. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.54% | the most pessimistic available candidate is `bl_equilibrium` at 5.54%, -0.33pp against the judged estimate. Equilibrium excess return +1.26% at a 7.6% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| **base** | 5.87% | The judge's estimate, 5.87%, by custom blend across 4 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 8.75% | the most optimistic available candidate is `historical_erp` at 8.75%, +2.88pp against the judged estimate. +4.47% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **There is no cash flow, so every discounted-cash-flow method is inapplicable.** No dividend, no earnings, no coupon. The inverse-Gordon and implied-ERP candidates cannot speak to this asset at all, and a historical-ERP method is measuring a price trend rather than a premium. Build the estimate from real rates, inflation expectations and the dollar, and say which candidates you discarded as structurally inapplicable.
2. **The real 10-year yield is the strongest single driver.** Gold is a zero-coupon real asset, so its price moves against the real opportunity cost of holding it. `DFII10` is in the `cma_series` for exactly that reason.
3. **Central banks have become a large, price-insensitive buyer.** Official-sector demand responds to reserve policy rather than to price, which supports the market in ways the pre-2010 history does not contain.
4. **Its portfolio role is the diversification, not the return.** Correlation with US large cap is roughly zero on our matrix (-0.02), which is why risk-based PC methods give it weight that return-based methods will not justify. Expect that disagreement and address it.
5. **Long-run real return is close to zero, and storage is a small negative carry.** Gold preserves purchasing power over very long periods rather than compounding it. A CMA that implies a sustained real return materially above zero is making a claim about a regime change, not about an asset with a yield.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `worldbank:Gold` (monthly_average_price): 1980-01-31 to 1986-04-30, 76 months
- `crsp:CEF(69251)` (bullion_fund): 1986-05-31 to 2000-08-31, 172 months
- `GC=F` (futures): 2000-09-30 to 2004-11-30, 51 months
- `GLD` (etf): 2004-12-31 to 2026-11-30, 264 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
