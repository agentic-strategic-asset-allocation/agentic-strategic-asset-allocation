# US Value — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.54%** over 3 years, nominal, against expected volatility of 14.81%. Judge confidence **medium**, selection by **custom blend** (`inverse_gordon` 35%, `implied_erp_cape` 20%, `bl_equilibrium` 20%, `historical_erp` 15%, `regime_adjusted` 10%). The 6 available candidates span 8.23%–12.29% (4.06pp), described as **moderate** dispersion.

## 2. The asset class

**US Value** (equity), tracked by `IWD` against Russell 1000 Value.

- **Macro sensitivity:** Growth (+), Rates (+), Inflation (+), Dollar (0)
- **Primary valuation lens:** the value-growth spread; dividend yield carries more of the total return
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32). Real policy is restrictive (-0.32), inflation is sticky and growth is flat. Exhibit 4 tilts late-cycle judgments toward valuation and regime methods. Here the regime_adjusted candidate is conditioned on 'expansion' months, the rule-based prior, not on the late-cycle call the macro agent made. It therefore carries forward-return experience from a regime we may be leaving, so I cut it to 10% rather than leaning on it. Value is the short-duration equity sleeve, with Rates (+) and Inflation (+) sensitivities. Sticky inflation and higher-for-longer rates are a relative support versus growth: bank net interest margins and energy pricing hold up. That keeps me from going to the bottom of the range. Flat growth and a 20-35% recession probability argue against the top of the range, since financials and industrials are cyclical credit and earnings exposures.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 24.19% | 12.28% | 1.53 | 2.98 | -4.9% | -4.9% | 75% |
| 3y (36m) | 19.81% | 11.68% | 1.25 | 2.12 | -7.9% | -6.9% | 75% |
| 5y (60m) | 12.21% | 14.81% | 0.60 | 0.93 | -17.8% | -8.8% | 63% |
| 10y (120m) | 11.19% | 15.52% | 0.61 | 0.90 | -26.7% | -17.4% | 65% |
| since_1990 (443m) | 10.08% | 14.77% | 0.54 | 0.79 | -55.4% | -17.4% | 64% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_large_cap | +0.91 | cash | -0.03 |
| us_small_cap | +0.89 | short_treasuries | +0.07 |
| intl_developed | +0.87 | long_treasuries | +0.11 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Dividend yield and buybacks carry a large share of value's return (key consideration 4). That makes the inverse-Gordon build, a 3.38% net payout plus 4.6% nominal growth, the most structurally reliable candidate for this sleeve, and I give it the largest weight. Its valuation-change term is zero because no long valuation history exists outside US Large Cap. It is therefore neither penalised nor flattered for multiple drift. The IWD trailing earnings yield of 4.78% (about 21x P/E) is not cheap in absolute terms after a 24% one-year and 19.8% three-year run, and the implied-ERP candidate (8.37%) confirms the Gordon reading. On book value (key consideration 3), I treat a wide book-based value-growth spread partly as a measurement artefact of intangible-heavy growth firms. I do not add a spread-reversion premium on top of the yield-based builds. The 12.29% historical candidate embeds 1990-2026 multiple expansion and is down-weighted accordingly.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.2328 | +0.441 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0666 | +0.195 | price against its 10-month moving average |
| mean_reversion | +0.5675 | -0.569 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.2328 | +0.889 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> Signals are mildly positive (+0.24) but split. Momentum (+0.44), trend (+0.20) and especially relative momentum (+0.89, near the top of 18) support near-term strength, which matches the recent sector leadership of financials and energy. Mean reversion is firmly negative (-0.57) after a stretched 36-month run, and on a 3-year horizon that is the more relevant signal. The macro alignment signals are all essentially zero, so they give no directional confirmation. I hedge: the estimate sits above the valuation cluster (8.2-9.1%) to respect positive momentum and the rate-friendly composition, but well below the backward-looking cluster (12.0-12.3%) given the reversion signal.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0034 | +0.157 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0350 | -0.002 | correlation with the growth score (-0.03) times its level today (+0.07) |
| inflation_alignment | +0.0673 | -0.012 | correlation with the inflation score (+0.07) times its level today (-0.17) |
| monetary_policy_alignment | +0.0673 | -0.021 | correlation with the monetary_policy score (+0.07) times its level today (-0.32) |
| financial_conditions_alignment | +0.3540 | -0.007 | correlation with the financial_conditions score (+0.35) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (14.81%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.29% | 0.50 | 15% | +8.01% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 11.97% | 0.40 | 10% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +7.77% a year (all months +7.48%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 8.23% | 0.40 | 20% | Equilibrium excess return +3.95% at a 5.2% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 9.07% | 0.42 | 35% | 1.72% dividends +1.66% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.10% variance add-back (net payout from WRDS 2025-12, rolled forward by IWD's price change; no long valuation history, drift 0). |
| `implied_erp_cape` | 8.37% | 0.35 | 20% | 4.78% real earnings yield (IWD trailing earnings yield) + 2.5% expected inflation + 1.10% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.13% | 0.42 | — | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## 10. The judgment

Selection: **custom blend** — `inverse_gordon` 35%, `implied_erp_cape` 20%, `bl_equilibrium` 20%, `historical_erp` 15%, `regime_adjusted` 10%. Final estimate 9.54%, inside the hard [8.23, 12.29] range Exhibit 4 requires.

> Custom blend at 9.54%, inside the 8.23-12.29% range: inverse_gordon 35%, implied_erp_cape 20%, bl_equilibrium 20%, historical_erp 15%, regime_adjusted 10%. Against the 10.13% auto-blend, I shift weight from the two backward-looking methods toward the cash-flow builds. For value, dividends plus net buybacks make the Gordon method unusually dependable, and the historical and regime candidates reflect a period of falling yields and rising multiples that ended with value having just run about 20% a year for three years. The regime_adjusted candidate is also keyed to 'expansion' while the macro view is late cycle, a further reason to trim it. Black-Litterman keeps a 20% anchor, with the caveat that ETF AUM understates value's true market share. The result implies roughly a 5.3% excess return over the 4.28% T-bill and a Sharpe of about 0.36 at 14.81% volatility, which is plausible for a cyclical equity sleeve. Composition matters (key consideration 2): this is partly a bet on bank margins and oil, which the restrictive-rate, sticky-inflation backdrop modestly favours (key consideration 1). Users combining this sleeve with us_growth should remember the Russell style indices split some names across both (key consideration 5). Governed by the IPS, which is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 8.23% | the most pessimistic available candidate is `bl_equilibrium` at 8.23%, -1.31pp against the judged estimate. Equilibrium excess return +3.95% at a 5.2% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| **base** | 9.54% | The judge's estimate, 9.54%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.29% | the most optimistic available candidate is `historical_erp` at 12.29%, +2.75pp against the judged estimate. +8.01% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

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
- `IWD` (etf): 2000-06-30 to 2026-11-30, 318 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
