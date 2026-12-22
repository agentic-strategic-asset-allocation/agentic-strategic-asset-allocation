# US Large Cap — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 7.51%** over 3 years, nominal, against expected volatility of 14.75%. Judge confidence **medium**, selection by **custom blend** (`inverse_gordon` 20%, `implied_erp_cape` 25%, `survey_consensus` 20%, `bl_equilibrium` 20%, `historical_erp` 15%). The 7 available candidates span 3.83%–13.09% (9.27pp), described as **wide** dispersion.

## 2. The asset class

**US Large Cap** (equity), tracked by `SPY` against S&P 500 (paper uses Bloomberg SPTR Index).

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (+)
- **Primary valuation lens:** CAPE and the implied ERP; `market/fund_snapshot` supplies the ETF P/E
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32). Monetary policy is the most negative dimension (-0.32), with sticky inflation, while growth is flat rather than falling. Exhibit 4 tilts late-cycle judgments toward valuation and regime-adjusted methods. The regime_adjusted candidate here, though, is conditioned on the 155 past months labelled expansion, because the rule-based prior is expansion. It therefore embeds the forward returns of an expansion that the judged view says may be ending. It also sits at the top of the range (13.09%), only 0.33pp above the unconditional historical figure, so it adds almost no regime-specific information. I give it zero weight. Low regime confidence argues against swinging hard in either direction, so I keep real weight on BL equilibrium and survey consensus, which are regime-neutral anchors. Restrictive real policy matters for this sleeve in particular. Its tech and AI tilt makes it a long-duration asset that is sensitive to real yields, which is another reason not to extrapolate expansion-era returns.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 8.40% | 13.89% | 0.38 | 0.79 | -5.8% | -4.9% | 50% |
| 3y (36m) | 18.53% | 11.83% | 1.14 | 2.20 | -7.6% | -5.6% | 67% |
| 5y (60m) | 11.46% | 15.55% | 0.53 | 0.83 | -23.9% | -9.2% | 62% |
| 10y (120m) | 14.56% | 15.36% | 0.81 | 1.27 | -23.9% | -12.5% | 69% |
| since_1990 (443m) | 10.62% | 14.67% | 0.58 | 0.86 | -50.8% | -16.5% | 65% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_growth | +0.94 | cash | -0.02 |
| us_value | +0.91 | short_treasuries | +0.10 |
| us_small_cap | +0.86 | gold | +0.16 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| cape | +40.3366 | -0.775 | Shiller CAPE, inverted: expensive is bearish for forward return |

The judge's valuation assessment:

> CAPE of 40.3 is near the top of its history. The CAPE signal is -0.77, and both valuation methods sit at the low end of the range: Gordon 3.83%, CAPE-implied 6.06%. In line with consideration 4, the Gordon build uses net payout: 0.97% dividends plus 1.33% net buybacks. A dividend-only build would understate income by about 1.3pp, so I accept the yield side as stated. The WRDS payout is from 2025-12 and rolled forward by SPY's price change, which makes it about a year stale but mechanically adjusted. Its low headline comes from the -4.15%/yr valuation-change term, which assumes CAPE reverts to 26.4 over 10 years. Mean reversion is real but slow, and over a 3-year horizon there is no strong reason to expect the reversion path to be front-loaded rather than delayed. Concentration also distorts the aggregate multiple (consideration 2): roughly a third of the index is a few mega-cap tech names whose earnings growth may partly justify higher multiples. So I weight Gordon at 0.20, close to its blend share but not above it. I put the largest single weight (0.25) on the CAPE earnings-yield method, which captures expensiveness without imposing a specific reversion timetable. Valuation and history disagree sharply, by about 9pp. I read that as information that the 1990-2026 historical premium, earned during a multiple expansion, is unlikely to repeat from here. It is not noise to be averaged away.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1197 | +0.043 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0073 | -0.237 | price against its 10-month moving average |
| mean_reversion | +0.5348 | -0.413 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1197 | +0.444 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is -0.27. The cape (-0.77), mean_reversion (-0.41, after a strong 3-year run of 18.5%/yr) and trend (-0.24) signals all point toward a below-history forward return. That confirms the decision to underweight historical_erp (0.15) and drop regime_adjusted. Relative momentum (+0.44) and regime_fit (+0.23) are the offsetting positives. US large caps are still leading the other 17 asset classes, and past expansion months have been good for them. This argues against going all the way to the valuation floor, so the estimate stays in the middle of the range. The macro alignment signals are near zero and add no directional information. Consistent with consideration 5, I read no dollar-driven earnings view into the return estimate.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0052 | +0.235 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0606 | -0.004 | correlation with the growth score (-0.06) times its level today (+0.07) |
| inflation_alignment | +0.1106 | -0.019 | correlation with the inflation score (+0.11) times its level today (-0.17) |
| monetary_policy_alignment | +0.0723 | -0.023 | correlation with the monetary_policy score (+0.07) times its level today (-0.32) |
| financial_conditions_alignment | +0.3396 | -0.007 | correlation with the financial_conditions score (+0.34) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (14.75%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.76% | 0.50 | 15% | +8.48% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 13.09% | 0.40 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +8.98% a year (all months +8.38%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 8.50% | 0.40 | 20% | Equilibrium excess return +4.22% at a 49.2% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 3.83% | 0.60 | 20% | 0.97% dividends +1.33% net buybacks + 2.1% real growth + 2.5% inflation -4.15% valuation change + 1.09% variance add-back (net payout from WRDS 2025-12, rolled forward by SPY's price change; CAPE 40.3 reverting to 26.4 over 10y). |
| `implied_erp_cape` | 6.06% | 0.50 | 25% | 2.48% real earnings yield (1/CAPE, CAPE 40.3) + 2.5% expected inflation + 1.09% variance add-back. |
| `survey_consensus` | 8.09% | 0.50 | 20% | SPF median STOCK10 7.00% a year over 10 years + 1.09% variance add-back. |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 8.41% | 0.49 | — | Confidence-weighted average of 6 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 14%, inverse_gordon 21%, implied_erp_cape 17%, survey_consensus 17%. |

## 10. The judgment

Selection: **custom blend** — `inverse_gordon` 20%, `implied_erp_cape` 25%, `survey_consensus` 20%, `bl_equilibrium` 20%, `historical_erp` 15%. Final estimate 7.51%, inside the hard [3.83, 13.09] range Exhibit 4 requires.

> I chose a custom blend: implied_erp_cape 0.25, inverse_gordon 0.20, survey_consensus 0.20, bl_equilibrium 0.20, historical_erp 0.15 and regime_adjusted 0. The result is 7.51%, inside the [3.83, 13.09] range and about 0.9pp below the 8.41% auto-blend. The cut from the auto-blend comes from removing the expansion-conditioned regime candidate, which conflicts with the late-cycle call and duplicates the historical estimate. The valuation methods are weighted to reflect CAPE above 40, while history keeps a minority voice because valuation reversion over 3 years is uncertain and momentum remains positive. The implied premium over the 4.28% T-bill is about 3.2pp, a Sharpe of about 0.22 at 14.75% volatility. That is modest but plausible for a richly valued, concentrated, long-duration index under restrictive real policy. It sits close to the paper's 7.9% blend and the 8.1% SPF survey. The SPF survey is a 10-year view that I take as broadly current, though its vintage is not stated. Because the S&P 500 is 60% of the IPS benchmark (consideration 1), I avoided an extreme estimate: any error here propagates into every tracking-error figure downstream. Confidence is medium, not high, given the wide 9.3pp dispersion and the low-confidence regime call. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.83% | the most pessimistic available candidate is `inverse_gordon` at 3.83%, -3.68pp against the judged estimate. 0.97% dividends +1.33% net buybacks + 2.1% real growth + 2.5% inflation -4.15% valuation change + 1.09% variance add-back (net payout from WRDS 2025-12, rolled forward by SPY's price change; CAPE 40.3 reverting to 26.4 over 10y). |
| **base** | 7.51% | The judge's estimate, 7.51%, by custom blend across 7 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 13.09% | the most optimistic available candidate is `regime_adjusted` at 13.09%, +5.58pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +8.98% a year (all months +8.38%); credibility weight 0.72, plus 4.28% T-bill. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **The S&P 500 is the benchmark.** Most investors compare everything against it, and it is 60% of the IPS benchmark, so an estimate here moves every tracking-error number in the pipeline.
2. **Concentration risk.** The top ten constituents have grown to roughly a third of index weight, so the index is far less diversified than its 500 names suggest and its return is increasingly a few companies' return.
3. **Technology and AI exposure.** Sector composition is heavily tilted toward technology and growth, which is why this sleeve behaves like a long-duration asset and sells off on rising real yields.
4. **Buyback yield is a real CMA component.** Net buybacks have run roughly 1-3% a year, so total shareholder yield materially exceeds the dividend yield. A Gordon-style build that uses dividends alone understates the return (decision 23 uses net payout for this reason).
5. **Dollar strength cuts multinational earnings.** Around 40% of revenue is earned abroad, so a strong dollar is a headwind to earnings even though the index's own return tends to hold up when the dollar rises on safe-haven flows. Do not read the return sign as an earnings sign.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `french:F-F_Research_Data_Factors[Mkt-RF + RF]` (academic_index): 1980-01-31 to 1980-01-31, 1 months
- `VFINX` (index_fund): 1980-02-29 to 1993-01-31, 156 months
- `SPY` (etf): 1993-02-28 to 2026-11-30, 406 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
