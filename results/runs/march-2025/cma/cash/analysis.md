# Cash — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 3.79%** over 3 years, nominal, against expected volatility of 0.63%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 60%, `survey_consensus` 40%). The 6 available candidates span 3.17%–4.20% (1.03pp), described as **tight** dispersion.

## 2. The asset class

**Cash** (cash), tracked by `BIL` against Bloomberg 1-3 Month US Treasury Bill.

- **Macro sensitivity:** Growth (0), Rates (+), Inflation (0), Dollar (0)
- **Primary valuation lens:** the policy path: `DTB3`, `DGS1MO` and `DFF`
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The regime is late-cycle with stagflationary risk, held at low confidence (0.35), with a recession probability of 20-35%. For cash the regime matters only through the policy path. The monetary_policy score of -0.21 and flat growth point to a Fed more likely to cut than to hike over 36 months. Sticky core inflation limits how fast it can cut, and the recession tail pushes the other way, toward faster cuts. Exhibit 4's tilt toward regime-adjusted methods does not transfer to cash. The regime_adjusted candidate is just today's 4.20% T-bill plus a -0.08% excess over itself: it carries no regime-conditional view of where the bill rate goes. The regime's information enters this estimate as an expected decline in the overnight rate, not through that method.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 4.99% | 0.15% | 0.41 | 0.62 | 0.0% | 0.3% | 100% |
| 3y (36m) | 4.07% | 0.49% | -1.31 | -1.35 | -0.0% | -0.0% | 97% |
| 5y (60m) | 2.43% | 0.69% | -1.26 | -1.39 | -0.2% | -0.0% | 67% |
| 10y (120m) | 1.68% | 0.56% | -1.57 | -1.60 | -0.2% | -0.0% | 70% |
| since_1990 (422m) | 2.61% | 0.66% | -0.75 | -0.97 | -0.4% | -0.2% | 77% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| short_treasuries | +0.34 | commodities | -0.15 |
| gold | +0.16 | us_small_cap | -0.06 |
| intermediate_treasuries | +0.10 | us_value | -0.04 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.2000 | +0.592 | DTB3: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> Cash has no valuation to stretch or compress. Its lens is the policy path (DTB3, DGS1MO, DFF). Today's 4.20% bill yield sits high against its own post-2008 history (yield_level +0.59). Key consideration 2 is the binding instruction here: a 3-year CMA must average the expected overnight-rate path, not quote the spot bill yield. The spot yield is the right figure for year one and an upper anchor for years two and three if easing proceeds. The SPF BILL10 of 3.17% is a 10-year average that embeds a lower long-run neutral rate. That is too low as a pure 3-year figure, but it is a fresh (Q1 2025) external read of where bills settle. The tight 1.03pp spread is a horizon mismatch between a spot yield and a decade average, not a data problem. A 60/40 blend gives 3.79%, close to the roughly 3.9% 3-year Treasury yield less a small term premium, so it is consistent with a market-implied average bill path of about 3.8%.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0455 | +0.751 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0171 | +0.675 | price against its 10-month moving average |
| mean_reversion | +0.1201 | -0.780 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0455 | -0.222 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite of +0.41 is driven by trend (+0.68), momentum (+0.75), regime_fit (+0.49) and yield_level (+0.59). For cash these describe the trailing accrual at a high bill rate, not a forecast that rates stay there. Bill returns have little momentum that is independent of the policy rate. Mean_reversion (-0.78) is the more relevant technical signal here: a 36-month run of elevated bill returns is what a cutting cycle erodes. The macro alignments are small and positive, with monetary_policy_alignment at +0.15. That signal comes from cash's strong positive link to tighter policy combined with a mildly easing score, which reads as a modest headwind to future bill yields rather than support for them. On balance the signals confirm that 2025 accrues near 4.2% but do not argue against a declining path. I therefore hedge below the spot yield rather than accept the positive composite at face value.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0005 | +0.495 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.2686 | +0.000 | correlation with the growth score (-0.27) times its level today (-0.00) |
| inflation_alignment | -0.3511 | +0.080 | correlation with the inflation score (-0.35) times its level today (-0.23) |
| monetary_policy_alignment | -0.7072 | +0.145 | correlation with the monetary_policy score (-0.71) times its level today (-0.21) |
| financial_conditions_alignment | +0.2322 | +0.036 | correlation with the financial_conditions score (+0.23) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (0.63%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 4.10% | 0.30 | — | -0.10% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 4.12% | 0.25 | — | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.08% a year (all months -0.09%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 4.20% | 0.40 | — | Equilibrium excess return +0.00% at a 3.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to cash |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to cash |
| `survey_consensus` | 3.17% | 0.50 | 40% | SPF median BILL10 3.17% a year over 10 years + 0.00% variance add-back. |
| `yield_building_block` | 4.20% | 0.80 | 60% | 4.20% starting yield - 0.00% expected credit loss + 0.00% variance add-back (mean of DTB3). |
| `auto_blend` | 3.95% | 0.53 | — | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 60%, `survey_consensus` 40%. Final estimate 3.79%, inside the hard [3.17, 4.20] range Exhibit 4 requires.

> The final CMA is 3.79%: 60% yield_building_block (4.20%) and 40% survey_consensus (3.17%). It represents the expected average T-bill rate over three years, with no risk premium, per key consideration 2.

Three candidates get zero weight: historical_erp, regime_adjusted and bl_equilibrium. Each is the 4.20% T-bill plus an excess return over itself that is essentially zero. Weighting them would merely re-count the spot yield. That redundancy is why the auto-blend (3.95%) leans too heavily on today's rate.

The spot yield anchors year one. The survey pulls the average toward a lower settled rate, which is consistent with a modest cutting cycle under a late-cycle, easing-tilted macro view. The result sits near the market-implied 3-year average.

Key consideration 1 makes this the most consequential CMA in the universe. Under decision 38 it is the Sharpe-ratio risk-free rate for all 18 assets, so it must be a horizon-consistent policy path. Quoting 4.20% would understate every risky asset's excess return over three years. The blend also avoids taking a recession-sized cut as the base case.

Considerations 3-5 do not change the number but bear on how it is used:
- Cash's roughly 0.63% volatility is the universe floor. Variance-minimising PC methods will gravitate to it absent IPS floors, and that is a construction issue, not a CMA issue.
- At about 3.8% nominal against CPI near 3%, cash fails the CPI + 3% objective by construction.
- Its role is liquidity and optionality, not return.

The governing IPS (config/ips.yaml) is ratified. Confidence is medium-high: the asset is near-mechanical, but the path's slope depends on a low-confidence regime call with a meaningful recession tail. The bull/bear range runs from about 4.2% (no cuts) to the low-3s (recessionary easing).

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.17% | the most pessimistic available candidate is `survey_consensus` at 3.17%, -0.62pp against the judged estimate. SPF median BILL10 3.17% a year over 10 years + 0.00% variance add-back. |
| **base** | 3.79% | The judge's estimate, 3.79%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 4.20% | the most optimistic available candidate is `bl_equilibrium` at 4.20%, +0.41pp against the judged estimate. Equilibrium excess return +0.00% at a 3.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **This asset's CMA *is* the risk-free rate the whole pipeline uses.** Decision 38 sets the Sharpe-ratio denominator's risk-free rate to this asset's own judged CMA, because cash is the risk-free asset of this universe. Two different numbers for one thing gave cash a negative Sharpe and made every return-optimised method treat it as strictly dominated. Your estimate therefore reprices the risk-adjusted ranking of all eighteen assets - the most consequential CMA in the set, and the one least likely to look that way.
2. **The build-up is the expected average overnight rate, not a premium over anything.** There is no risk premium to estimate. The forward curve and the macro agent's monetary-policy score are the inputs, and the horizon matters: a 3-year CMA has to average the expected path, not quote today's bill yield.
3. **It sets the volatility floor of the universe at 0.62%,** about a thirty-sixth of emerging markets'. That is why every variance-minimising PC method converges on it when the IPS sets no asset-class floors, and why four of our candidates hold 62-92% cash. The CMA is not the cause, but your rationale is the right place to note the consequence.
4. **It fails the IPS return objective by construction.** A bill yield minus expected inflation does not clear CPI + 3% in any ordinary state, so a portfolio that holds much of it cannot meet the objective. That is a true statement about the asset, not a defect in it.
5. **It is the funding and liquidity account, not a return-seeking holding.** The honest case for cash is optionality and the ability to meet obligations without selling, neither of which appears in an expected-return number.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp:mcti[t30ret]` (index): 1980-01-31 to 2007-05-31, 329 months
- `BIL` (etf): 2007-06-30 to 2025-02-28, 213 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
