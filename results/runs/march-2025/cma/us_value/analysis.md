# US Value — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.91%** over 3 years, nominal, against expected volatility of 15.01%. Judge confidence **medium**, selection by **custom blend** (`inverse_gordon` 35%, `regime_adjusted` 25%, `implied_erp_cape` 20%, `historical_erp` 10%, `bl_equilibrium` 10%). The 6 available candidates span 8.24%–11.89% (3.65pp), described as **moderate** dispersion.

## 2. The asset class

**US Value** (equity), tracked by `IWD` against Russell 1000 Value.

- **Macro sensitivity:** Growth (+), Rates (+), Inflation (+), Dollar (0)
- **Primary valuation lens:** the value-growth spread; dividend yield carries more of the total return
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but at low confidence (0.35) and with a 20-35% recession probability. Exhibit 4 tilts late-cycle judgments toward valuation and regime-adjusted methods. I give the regime-adjusted candidate (10.27%) a quarter of the weight and do not lean on it harder, because the regime call is weak. Its forward-looking construction is sound: it uses excess returns over the three years after past late-cycle months, 5.41% against 7.31% unconditionally, and shrinks that by credibility. Value's sector mix also shapes how this regime plays out. Financials (bank net interest margins), energy (oil) and industrials dominate the index. A late cycle with sticky inflation and no rate cuts is a better backdrop for this short-duration sleeve than for growth, consistent with its positive Rates and Inflation sensitivity. An outright downturn would still hit financials and cyclicals hard. That two-sided risk argues for a central estimate below the long-run historical figure, not one at either extreme.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 15.66% | 14.07% | 0.76 | 1.21 | -6.9% | -6.9% | 67% |
| 3y (36m) | 8.47% | 16.91% | 0.32 | 0.48 | -17.2% | -8.8% | 58% |
| 5y (60m) | 12.23% | 18.36% | 0.58 | 0.89 | -17.8% | -17.4% | 58% |
| 10y (120m) | 8.76% | 15.66% | 0.50 | 0.74 | -26.7% | -17.4% | 62% |
| since_1990 (422m) | 9.65% | 14.94% | 0.51 | 0.74 | -55.4% | -17.4% | 64% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_large_cap | +0.93 | cash | -0.04 |
| us_small_cap | +0.90 | short_treasuries | +0.01 |
| intl_developed | +0.88 | intermediate_treasuries | +0.04 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Consideration 4 applies directly. Dividends plus net buybacks (2.00% + 2.37%) make up a larger share of value's expected return than for the other equity sleeves. That makes the inverse-Gordon build, at 9.89% with WRDS net payout as of 2025-02, the most reliable single anchor here, so it carries the largest weight (35%). Its valuation-change term is zero because there is no long valuation history for this sleeve. I accept that rather than imposing a reversion view. The earnings-yield method (9.33%) uses an aggregate WRDS E/P of 5.90%, about a 17x multiple. That is a credible level for value rather than a stretched one, and it corroborates the Gordon figure, so it gets 20%. On consideration 3, I do not treat a wide book-based value-growth spread as a cheapness signal to be harvested. Part of that spread reflects book value's failure to capture intangible capital, which is concentrated in growth names. So I add no value-spread mean-reversion premium on top of the cash-flow methods. Valuations are neither stretched nor clearly cheap in cash-flow terms, so I keep the estimate near the yield-based methods.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1512 | +0.218 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0478 | +0.090 | price against its 10-month moving average |
| mean_reversion | +0.2866 | -0.028 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1512 | +0.667 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is mildly positive (+0.18), driven almost entirely by technicals: relative momentum +0.67 (value ranks well against the other 17 assets) and 12-1 momentum +0.22. The macro alignment signals are near zero. Value's measured correlations with the growth, inflation and policy scores are tiny, so today's stagflation-leaning scores say little in either direction. Momentum supports not cutting the estimate below the yield-based anchors. It is a 1-year signal, though, and the 3-year horizon is longer than momentum's usual persistence. I therefore use it as confirmation of a mid-range estimate and do not add an upward tilt toward the 11.89% historical figure. The 3-year realised return of 8.47% also sits below the since-1990 9.65%, a reminder that recent strength is short-lived.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0020 | +0.092 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0264 | +0.000 | correlation with the growth score (-0.03) times its level today (-0.00) |
| inflation_alignment | +0.0404 | -0.009 | correlation with the inflation score (+0.04) times its level today (-0.23) |
| monetary_policy_alignment | +0.0370 | -0.008 | correlation with the monetary_policy score (+0.04) times its level today (-0.21) |
| financial_conditions_alignment | +0.3475 | +0.054 | correlation with the financial_conditions score (+0.35) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (15.01%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 11.89% | 0.50 | 10% | +7.69% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.27% | 0.40 | 25% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.41% a year (all months +7.31%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 8.24% | 0.40 | 10% | Equilibrium excess return +4.04% at a 4.9% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 9.89% | 0.42 | 35% | 2.00% dividends +2.37% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.13% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | 9.33% | 0.35 | 20% | 5.90% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.13% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.03% | 0.42 | — | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## 10. The judgment

Selection: **custom blend** — `inverse_gordon` 35%, `regime_adjusted` 25%, `implied_erp_cape` 20%, `historical_erp` 10%, `bl_equilibrium` 10%. Final estimate 9.91%, inside the hard [8.24, 11.89] range Exhibit 4 requires.

> Final estimate 9.91%, within the moderate 3.65pp candidate range of 8.24% to 11.89%, and close to but slightly below the 10.03% auto-blend. Weights:
- Inverse-Gordon, 35%: favoured per consideration 4, since payout is a large share of value's return.
- Regime-adjusted, 25%: reflects the late-cycle tilt, capped because the regime confidence is low.
- Implied earnings yield, 20%: a valuation cross-check.
- Historical ERP, 10%: cut from the blend's 24%. Its 7.69% excess return comes from a 1990-2025 sample that its own realised history (9.65% total since 1990) undercuts.
- Black-Litterman, 10%: cut to 10%. It rests on a 4.9% ETF-AUM weight, a proxy for value's market size, and it ignores the double-counting of names split across the Russell Value and Growth indices (consideration 5).
The implied excess return of about 5.7% over a 4.20% T-bill, at 15.0% volatility, gives a Sharpe ratio near 0.38. That is plausible for a cyclical equity sleeve. Consideration 1 holds: nothing in the estimate implies value is hurt by higher rates. Consideration 2 is reflected in the regime discussion: the return partly depends on bank margins and oil, not only on a style premium. Governing IPS status: ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 8.24% | the most pessimistic available candidate is `bl_equilibrium` at 8.24%, -1.67pp against the judged estimate. Equilibrium excess return +4.04% at a 4.9% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| **base** | 9.91% | The judge's estimate, 9.91%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 11.89% | the most optimistic available candidate is `historical_erp` at 11.89%, +1.98pp against the judged estimate. +7.69% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Short-duration equity.** Value's cash flows arrive sooner than growth's, so it is the one equity sleeve that can benefit from higher rates. Expect its sign on Rates to be the opposite of US Growth's, and treat an estimate that implies otherwise as suspect.
2. **Sector composition is the exposure.** Financials, energy and industrials dominate, so this is partly a bet on bank net interest margins and on the oil price rather than on a style premium in the abstract.
3. **Book value measures less than it used to.** Value screens built on book value penalise firms whose capital is intangible, and intangible investment has grown as a share of the economy. A wide book-based value spread may be a measurement artefact rather than an opportunity. Say which reading you take.
4. **Dividend yield is a larger share of expected return** than for the other equity sleeves, which makes the inverse-Gordon build more reliable here than it is for growth.
5. **Style indices overlap.** Russell splits some companies across both the Value and Growth indices, so this sleeve and `us_growth` are not mutually exclusive holdings and their combined weight double-counts those names.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `french:6_Portfolios_2x3[BIG HiBM]` (academic_index): 1980-01-31 to 1992-10-31, 154 months
- `VIVAX` (index_fund): 1992-11-30 to 2000-05-31, 91 months
- `IWD` (etf): 2000-06-30 to 2025-02-28, 297 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
