# International Developed — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 8.13%** over 3 years, nominal, against expected volatility of 16.19%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 25%, `regime_adjusted` 25%, `bl_equilibrium` 20%, `inverse_gordon` 15%, `implied_erp_cape` 15%). The 6 available candidates span 7.08%–9.45% (2.37pp), described as **tight** dispersion.

## 2. The asset class

**International Developed** (equity), tracked by `EFA` against MSCI EAFE.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** CAPE against the US; local long yields (German, Japanese, UK) as the discount rate
- **Return history from** 1983-02-28 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but at low confidence (0.35). Exhibit 4 tilts late-cycle toward regime-adjusted and valuation methods. For EAFE the regime-adjusted candidate is the most cautious at 7.08%, because past late-cycle months were followed by about 2.3% a year of excess return against 4.0% unconditionally. That fits the asset's profile: Growth (+), Inflation (-), and a heavy weight in cyclical financials and industrials that tend to lag as cycles turn. I raised regime_adjusted from 21% to 25% of the blend. I did not go further, because the regime confidence is low and the measured growth and monetary-policy alignments are close to zero. Europe (about 60%) and Japan (about a fifth) are also at different points in their cycles, and averaging them into one regime label weakens its predictive power.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 8.91% | 11.91% | 0.37 | 0.56 | -8.4% | -5.3% | 58% |
| 3y (36m) | 6.73% | 17.60% | 0.22 | 0.33 | -22.2% | -9.2% | 56% |
| 5y (60m) | 8.65% | 17.74% | 0.41 | 0.63 | -27.6% | -14.1% | 58% |
| 10y (120m) | 5.29% | 15.20% | 0.30 | 0.43 | -27.6% | -14.1% | 58% |
| since_1990 (422m) | 5.25% | 16.17% | 0.23 | 0.33 | -57.4% | -20.8% | 58% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.88 | cash | +0.02 |
| us_large_cap | +0.86 | short_treasuries | +0.17 |
| emerging_markets | +0.81 | long_treasuries | +0.18 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> The valuation methods sit at the top of the range: inverse Gordon 8.72% and implied ERP 9.45%, the latter from a 5.84% aggregate earnings yield. Key consideration 4 applies directly. EAFE always looks cheap against the US, and much of that gap is structural: less technology, more financials, industrials and staples, and weaker governance. So the high earnings-yield figure is not a mean-reversion opportunity at face value, and I cut implied_erp_cape from 18% to 15%. The Gordon candidate cuts both ways. It is dividends only, with net buybacks counted as zero, which understates payout given rising Japanese buybacks under governance reform. It also assumes no valuation drift and applies US SPF growth and inflation. I kept it at 15%. On key consideration 5: every candidate's build-up uses the 4.20% US T-bill as the risk-free base, not Bund, JGB or Gilt yields, which are lower. The US-dollar framing is correct for an unhedged USD share class, but it means none of the candidates is anchored to local discount rates.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0626 | -0.000 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0323 | +0.043 | price against its 10-month moving average |
| mean_reversion | +0.2407 | -0.056 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0626 | +0.000 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is +0.01, which is neutral. Trend (+0.04) and financial-conditions alignment (+0.06) are mildly positive. Mean reversion (-0.06) is mildly negative after a decent 1-year run (8.9%). Momentum and relative momentum are flat. Nothing in the signals confirms or contradicts the direction of the methods, so they argue against moving away from the centre of a tight range. That supports a small markdown from the blend rather than a large one either way.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0005 | +0.019 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0253 | +0.000 | correlation with the growth score (-0.03) times its level today (-0.00) |
| inflation_alignment | +0.0524 | -0.012 | correlation with the inflation score (+0.05) times its level today (-0.23) |
| monetary_policy_alignment | -0.0011 | +0.000 | correlation with the monetary_policy score (-0.00) times its level today (-0.21) |
| financial_conditions_alignment | +0.3564 | +0.055 | correlation with the financial_conditions score (+0.36) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (16.19%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 7.96% | 0.50 | 25% | +3.76% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 7.08% | 0.40 | 25% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +2.26% a year (all months +4.02%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 8.23% | 0.40 | 20% | Equilibrium excess return +4.03% at a 4.5% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 8.72% | 0.29 | 15% | 3.01% dividends +0.00% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.31% variance add-back (dividends from WRDS 2025-02; no buyback data; no long valuation history, drift 0). |
| `implied_erp_cape` | 9.45% | 0.35 | 15% | 5.84% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.31% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 8.22% | 0.40 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 25%, `regime_adjusted` 25%, `bl_equilibrium` 20%, `inverse_gordon` 15%, `implied_erp_cape` 15%. Final estimate 8.13%, inside the hard [7.08, 9.45] range Exhibit 4 requires.

> Dispersion is tight at 2.37pp, so the choice matters only at the margin, and the auto-blend's 8.22% is a reasonable anchor. I used a custom blend: historical_erp 25%, regime_adjusted 25%, bl_equilibrium 20%, inverse_gordon 15%, implied_erp_cape 15%. The result is 8.13%, about 0.1pp below the blend. That is in line with the paper's small -0.3% markdown for this asset. The markdown reflects two things. First, extra weight on the cautious late-cycle regime evidence. Second, less weight on the earnings-yield method, because EAFE's structural valuation discount from sector mix and governance should not be read as mean-reverting upside. Currency: the estimate assumes no expected contribution from currency, neither positive nor negative. The candidates are USD-based with a US T-bill risk-free rate, and none forecasts the dollar. The dollar is a first-order source of the 16.19% volatility for this unhedged USD share class, and it explains much of EAFE's historical gap against the US. At about 3.9pp over the T-bill and 16.2% volatility, the implied Sharpe ratio is about 0.24. That is consistent with EAFE's long-run history (0.23 since 1990). Confidence is medium: the range is tight and coherent, but the regime call is low-confidence and the inputs have gaps (dividends only, US growth applied abroad). The governing IPS is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 7.08% | the most pessimistic available candidate is `regime_adjusted` at 7.08%, -1.05pp against the judged estimate. After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +2.26% a year (all months +4.02%); credibility weight 0.65, plus 4.20% T-bill. |
| **base** | 8.13% | The judge's estimate, 8.13%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 9.45% | the most optimistic available candidate is `implied_erp_cape` at 9.45%, +1.32pp against the judged estimate. 5.84% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.31% variance add-back. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Unhedged, so currency is part of the asset.** The USD share class means the dollar is a first-order driver of both return and volatility. A large part of any historical outperformance or underperformance against the US is currency, not equity. State whether your estimate assumes a currency contribution and of what sign.
2. **Japan and Europe are the index.** Europe is roughly 60% and Japan roughly a fifth, so this is a bet on two quite different cycles aggregated into one number, with Japanese corporate governance reform and European energy costs pulling in different directions.
3. **A structurally different sector mix.** Much less technology and much more financials, industrials and staples than the S&P 500. That alone explains a large part of the persistent valuation discount, so the discount is not automatically an opportunity.
4. **It will always look cheap on CAPE.** EAFE has traded below the US on CAPE for most of the past two decades. A valuation-tilted method will therefore always favour it. The judgement you have to make is how much of the gap is sector mix and governance (structural, not closing) versus sentiment (mean-reverting). The paper's judge marked it down only -0.3%.
5. **The CMA uses local long yields.** `IRLTLT01DEM156N`, `IRLTLT01JPM156N` and `IRLTLT01GBM156N` stand in for the local risk-free rates, so a build-up method here is anchored to Bund, JGB and Gilt yields rather than to Treasuries.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp_fund:RINSX` (active_fund): 1983-02-28 to 2001-08-31, 223 months
- `EFA` (etf): 2001-09-30 to 2025-02-28, 282 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
