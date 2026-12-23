# International Corporates — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.01%** over 3 years, nominal, against expected volatility of 9.23%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 60%, `bl_equilibrium` 20%, `regime_adjusted` 20%). The 5 available candidates span 4.84%–6.37% (1.53pp), described as **tight** dispersion.

## 2. The asset class

**International Corporates** (fixed income), tracked by `PICB` against S&P International Corporate Bond.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** local long yields (German, UK) plus a credit spread proxied from US IG
- **Return history from** 1986-10-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 reads late-cycle with stagflationary risk, but only at low confidence (0.35). Late-cycle tilts toward the valuation (yield) and regime-adjusted methods, and both are weighted here. For an unhedged, mostly EUR-denominated corporate index, the regime matters through two channels. First, the dollar: policy uncertainty and sticky US inflation have mixed implications for EUR/USD. Second, European IG spreads, which tend to widen late-cycle. The regime-adjusted candidate's late-cycle excess return (+0.36% versus +1.36% unconditional) agrees, as does the negative regime_fit signal (-0.11), so it gets a 20% weight. Because regime confidence is low, it is not allowed to dominate. Recession probability of 20-35% supports keeping some weight on the equilibrium anchor rather than chasing either tail.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 2.03% | 7.99% | -0.32 | -0.39 | -7.1% | -4.1% | 67% |
| 3y (36m) | -3.21% | 13.54% | -0.49 | -0.61 | -25.4% | -8.2% | 53% |
| 5y (60m) | -2.05% | 12.59% | -0.31 | -0.39 | -34.9% | -8.6% | 53% |
| 10y (120m) | -0.36% | 10.24% | -0.16 | -0.22 | -34.9% | -8.6% | 52% |
| since_1990 (422m) | 4.52% | 9.29% | 0.23 | 0.34 | -34.9% | -8.6% | 57% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_sovereigns | +0.88 | cash | +0.05 |
| usd_em_debt | +0.84 | commodities | +0.28 |
| ig_corporates | +0.83 | short_treasuries | +0.44 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +2.4836 | +0.250 | IRLTLT01DEM156N: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The starting yield is the main anchor. The candidate's local yield is 3.57%, the mean of the German and UK 10-year yields, which is well above its post-2010 history (yield_level +0.25). The 0.94% spread is a proxy taken from the US IG OAS (BAMLC0A0CM), because no comparable non-US series has the history. European credit cycles are correlated with US ones but not identical, and the estimate inherits that approximation. The 0.10% expected credit loss is already netted in the candidate, so I do not subtract default risk a second time. A key caveat is that this is a local-currency yield on an unhedged USD holding. The USD return also carries the EUR/GBP versus USD move, which no candidate forecasts. Under uncovered parity, a low-rate euro would appreciate and lift the USD return toward US-rate levels. Empirically the carry premium partly offsets this. I treat the currency leg as roughly zero expected return but large risk, which is why the yield block is the anchor rather than being adjusted upward. historical_erp (6.37%) gets zero weight: it is built on 1990-2025, a secular fall in European yields and largely a period of dollar weakness. Neither condition is repeatable from today's starting point.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0103 | -0.073 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0053 | -0.150 | price against its 10-month moving average |
| mean_reversion | -0.0711 | +0.520 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0103 | -0.667 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is essentially neutral (+0.03). Valuation (yield_level +0.25) and mean reversion (+0.52, after a -25% 3-year drawdown) point modestly up. Trend (-0.15), momentum (-0.07) and especially relative momentum (-0.67) point down, and the macro alignment signals are all near zero. That split confirms a mid-to-lower-range estimate. It does not justify moving above the yield anchor on the strength of the rebound signal, nor cutting to the bottom of the range. Fund flows and positioning are not available to this pipeline, so no flow view is claimed.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0016 | -0.115 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.1071 | +0.000 | correlation with the growth score (-0.11) times its level today (-0.00) |
| inflation_alignment | +0.1862 | -0.042 | correlation with the inflation score (+0.19) times its level today (-0.23) |
| monetary_policy_alignment | -0.0094 | +0.002 | correlation with the monetary_policy score (-0.01) times its level today (-0.21) |
| financial_conditions_alignment | +0.2219 | +0.034 | correlation with the financial_conditions score (+0.22) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (9.23%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 6.37% | 0.30 | — | +2.17% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.91% | 0.25 | 20% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.36% a year (all months +1.36%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 5.61% | 0.40 | 20% | Equilibrium excess return +1.41% at a 0.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 4.84% | 0.48 | 60% | 3.57% starting yield + 0.94% spread - 0.10% expected credit loss + 0.43% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding). |
| `auto_blend` | 5.39% | 0.38 | — | Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 60%, `bl_equilibrium` 20%, `regime_adjusted` 20%. Final estimate 5.01%, inside the hard [4.84, 6.37] range Exhibit 4 requires.

> I use a custom blend: yield_building_block 60%, bl_equilibrium 20%, regime_adjusted 20%, historical_erp 0%. This gives 5.01%, inside the [4.84, 6.37] range. The starting yield is the strongest single predictor for a bond over a 3-year horizon near its duration, so it carries the most weight. I nudge it up slightly through the CAPM equilibrium (5.61%) and the late-cycle regime estimate (4.91%). The historical method is excluded as backward-looking over a period of falling yields and a weaker dollar. Dispersion is tight at 1.53pp, so the choice moves the number by tenths of a point, not whole points. Currency is the dominant risk, ahead of credit. With 9.23% volatility mostly driven by FX, the estimate is a carry-plus-spread figure with wide outcomes around it, and confidence is medium rather than high. This is the thinnest index in the fixed-income sleeve, and its history is noisy. Its currency leg duplicates intl_sovereigns and its credit leg duplicates ig_corporates. I deliberately keep the estimate at about 5.0%, below where US IG yields sit, so it does not imply this asset is clearly preferable to holding those two separately. Governing IPS status is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.84% | the most pessimistic available candidate is `yield_building_block` at 4.84%, -0.17pp against the judged estimate. 3.57% starting yield + 0.94% spread - 0.10% expected credit loss + 0.43% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding). |
| **base** | 5.01% | The judge's estimate, 5.01%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 6.37% | the most optimistic available candidate is `historical_erp` at 6.37%, +1.36pp against the judged estimate. +2.17% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Currency dominates, then credit.** Unhedged like `intl_sovereigns`, so the dollar is the first driver and the credit spread is the second. Two sources of risk, neither of them the one a reader expects from the name.
2. **Our credit input is a proxy and you should say so.** `config/signals.yaml` uses the US IG spread (`BAMLC0A0CM`) for this asset because no comparable non-US series has the history. European credit cycles are correlated with but not identical to US ones, and the estimate inherits that approximation.
3. **Mostly EUR-denominated issuance,** so this is largely a euro position with European corporate credit attached, not a globally diversified one.
4. **The thinnest index in the fixed-income sleeve.** Less liquid and more narrowly held than LQD, which makes the index history noisier and the tracking of any real portfolio looser.
5. **Marginal value over holding `intl_sovereigns` and `ig_corporates` separately is small.** Its currency leg duplicates the first and its credit leg duplicates the second. If your estimate implies it is clearly preferable to both, explain what it adds that they do not.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `RPIBX` (active_fund): 1986-10-31 to 2010-06-30, 285 months
- `PICB` (etf): 2010-07-31 to 2025-02-28, 176 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
