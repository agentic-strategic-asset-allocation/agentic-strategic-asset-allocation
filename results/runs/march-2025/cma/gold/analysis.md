# Gold — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 6.05%** over 3 years, nominal, against expected volatility of 17.51%. Judge confidence **low**, selection by **custom blend** (`bl_equilibrium` 75%, `historical_erp` 25%). The 4 available candidates span 5.31%–10.32% (5.01pp), described as **moderate** dispersion.

## 2. The asset class

**Gold** (real assets), tracked by `GLD` against LBMA Gold Price PM.

- **Macro sensitivity:** Growth (0), Rates (--), Inflation (+), Dollar (--)
- **Primary valuation lens:** no cash flow: real yields (`DFII10`), inflation expectations (`T5YIFR`) and the dollar (`DTWEXBGS`)
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). Late-cycle logic would normally lift regime_adjusted, the 10.32% top of the range. For gold that candidate is the least trustworthy of the three. Its 111 late-cycle months sit inside a post-1990 sample dominated by gold's 2001-2011 and 2019-2025 bull runs. Its +6.37% forward excess is barely different from the +5.66% unconditional figure. The regime_fit signal, at +0.07, says the regime adds almost nothing for this asset. A low-confidence label paired with a method whose regime premium is mostly sample trend does not justify the top of the range, so regime_adjusted gets zero weight. Stagflation risk, a recession probability of 20-35% and policy uncertainty are the environment in which gold earns its hedge role. That supports a modestly positive excess return rather than a zero one, and it is why the estimate is not pinned at the floor.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 39.07% | 11.85% | 2.47 | 7.38 | -4.5% | -3.1% | 75% |
| 3y (36m) | 13.85% | 13.48% | 0.73 | 1.42 | -15.9% | -5.4% | 56% |
| 5y (60m) | 12.15% | 14.52% | 0.69 | 1.28 | -18.1% | -7.1% | 52% |
| 10y (120m) | 8.53% | 13.85% | 0.53 | 0.93 | -18.1% | -8.4% | 50% |
| since_1990 (422m) | 5.32% | 17.75% | 0.23 | 0.35 | -43.6% | -17.9% | 50% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_sovereigns | +0.57 | us_small_cap | -0.03 |
| intl_corporates | +0.45 | us_value | +0.09 |
| usd_em_debt | +0.42 | us_large_cap | +0.12 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Gold has no cash flow, so inverse_gordon, implied_erp_cape and yield_building_block are structurally inapplicable; the pipeline correctly marks them unavailable, along with survey_consensus. I discard them, and historical_erp is read as a price trend, not a premium (Key consideration 1). Through gold's own lens, the 10-year real yield (DFII10) near 2% is a high real opportunity cost by post-2008 standards. On the pre-2022 relationship it argues against further real appreciation (Key consideration 2). Gold rallied regardless, on price-insensitive central-bank reserve buying, which pre-2010 history does not contain (Key consideration 3). That buying explains the decoupling, but it is not a cash flow that compounds. Key consideration 5 anchors the estimate. A near-zero long-run real return, about 2.5-3% expected inflation, a small storage drag and a roughly 1.5pp arithmetic variance add-back at 17.5% volatility point to about 4-4.5% nominal. That is below the 5.31% floor, so even the lowest candidate, bl_equilibrium, already implies a slightly positive real return. The final estimate therefore leans heavily on it. Any estimate near 8-10% would be a claim of a sustained regime change in gold's real return, which I am not making.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.3228 | +0.661 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.1008 | +0.390 | price against its 10-month moving average |
| mean_reversion | +0.4179 | -0.206 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.3228 | +1.000 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal of +0.34 is driven entirely by technicals. Momentum_12_1 is +0.66, relative momentum is +1.00 (gold ranks first of 18) and trend is +0.39, after a 39% one-year return. Those signals support a positive near-term view, but momentum's predictive power fades well inside a 3-year horizon. The mean_reversion signal (-0.21) and a 3-year trailing return of 13.85%, far above the 5.32% post-1990 average, argue that much of the move has been pulled forward. Every macro-alignment signal is essentially zero (-0.01 to +0.01), because gold's measured correlation with the four dimension scores is negligible. The macro view therefore neither confirms nor contradicts the methods. I hedge against the momentum: the 25% historical_erp weight keeps the estimate above the equilibrium floor, but I do not extrapolate the recent run by weighting regime_adjusted.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0017 | +0.068 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.1075 | +0.000 | correlation with the growth score (-0.11) times its level today (-0.00) |
| inflation_alignment | +0.0176 | -0.004 | correlation with the inflation score (+0.02) times its level today (-0.23) |
| monetary_policy_alignment | -0.0426 | +0.009 | correlation with the monetary_policy score (-0.04) times its level today (-0.21) |
| financial_conditions_alignment | -0.0481 | -0.007 | correlation with the financial_conditions score (-0.05) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (17.51%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 8.28% | 0.50 | 25% | +4.08% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.32% | 0.40 | — | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +6.37% a year (all months +5.66%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.31% | 0.40 | 75% | Equilibrium excess return +1.11% at a 6.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to real_assets |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to real_assets |
| `survey_consensus` | — | — | — | unavailable: not applicable to real_assets |
| `yield_building_block` | — | — | — | unavailable: not applicable to real_assets |
| `auto_blend` | 7.99% | 0.44 | — | Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%. |

## 10. The judgment

Selection: **custom blend** — `bl_equilibrium` 75%, `historical_erp` 25%. Final estimate 6.05%, inside the hard [5.31, 10.32] range Exhibit 4 requires.

> Final estimate: 6.05% nominal arithmetic, built as 75% bl_equilibrium (5.31%) and 25% historical_erp (8.28%). The estimate lies within the [5.31, 10.32] range, and confidence is low, as the guidance for no-cash-flow assets requires. Only three candidates are available, and none measures a true expected cash return, so the choice is which of them is least distorted. bl_equilibrium is the most conservative of the three. It reflects gold's diversifying covariance at a 6.6% market weight and is closest to the long-run near-zero real-return anchor. historical_erp captures the post-1990 price trend and the newer central-bank demand regime. It gets a minority weight because 1990-2025 includes two secular gold bull markets. regime_adjusted gets zero weight: the regime call has low confidence, and its premium is mostly sample trend. The auto-blend (7.99%) would imply roughly 3.5-4% a year of real appreciation for three years. Key consideration 5 says that is a regime-change claim, not a forecast for an asset with no yield. Gold's case in the portfolio is diversification, with a correlation of about -0.02 to US large cap (Key consideration 4). Risk-based PC methods will allocate to it on that basis, and they should not be read as endorsing a higher return. The governing IPS (config/ips.yaml) is ratified, so this estimate is set under approved policy.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.31% | the most pessimistic available candidate is `bl_equilibrium` at 5.31%, -0.74pp against the judged estimate. Equilibrium excess return +1.11% at a 6.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| **base** | 6.05% | The judge's estimate, 6.05%, by custom blend across 4 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 10.32% | the most optimistic available candidate is `regime_adjusted` at 10.32%, +4.27pp against the judged estimate. After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +6.37% a year (all months +5.66%); credibility weight 0.65, plus 4.20% T-bill. |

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
- `GLD` (etf): 2004-12-31 to 2025-02-28, 243 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
