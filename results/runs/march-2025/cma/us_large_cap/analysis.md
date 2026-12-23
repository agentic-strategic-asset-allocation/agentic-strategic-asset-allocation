# US Large Cap — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 7.53%** over 3 years, nominal, against expected volatility of 14.85%. Judge confidence **medium**, selection by **custom blend** (`inverse_gordon` 25%, `implied_erp_cape` 20%, `survey_consensus` 20%, `bl_equilibrium` 15%, `regime_adjusted` 15%, `historical_erp` 5%). The 7 available candidates span 4.45%–12.60% (8.15pp), described as **wide** dispersion.

## 2. The asset class

**US Large Cap** (equity), tracked by `SPY` against S&P 500 (paper uses Bloomberg SPTR Index).

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (+)
- **Primary valuation lens:** CAPE and the implied ERP; `market/fund_snapshot` supplies the ETF P/E
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). Growth is flat, inflation and policy scores are mildly negative, and financial conditions are still supportive. Exhibit 4 tilts late-cycle judgments toward the valuation and regime-adjusted methods, so the two valuation candidates together carry 45%. Two things keep me from leaning on regime_adjusted. First, the regime label itself is uncertain. Second, regime_adjusted (11.21%) is already shrunk heavily toward the 1990-2026 unconditional premium (credibility 0.65), so most of its level is the same strong-sample history that drives historical_erp. I hold it at 15%, near its auto-blend share. The 6.48% forward excess return after past late-cycle months is still informative: it sits about 1.5pp below the unconditional premium. The S&P 500 is tech/AI-heavy and long-duration (consideration 3), so a sticky-inflation outcome that keeps real yields high is the main regime risk. That argues against the historical methods rather than for them.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 18.45% | 10.53% | 1.21 | 2.25 | -4.0% | -4.0% | 67% |
| 3y (36m) | 12.45% | 16.96% | 0.54 | 0.81 | -20.2% | -9.2% | 64% |
| 5y (60m) | 16.69% | 17.74% | 0.82 | 1.32 | -23.9% | -12.5% | 65% |
| 10y (120m) | 12.87% | 15.23% | 0.76 | 1.18 | -23.9% | -12.5% | 69% |
| since_1990 (422m) | 10.46% | 14.76% | 0.57 | 0.84 | -50.8% | -16.5% | 65% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_growth | +0.96 | cash | +0.00 |
| us_value | +0.93 | short_treasuries | +0.08 |
| intl_developed | +0.86 | gold | +0.12 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| cape | +37.7112 | -0.790 | Shiller CAPE, inverted: expensive is bearish for forward return |

The judge's valuation assessment:

> Valuations are stretched. CAPE is 37.7, the valuation signal is -0.79, and the real earnings yield is only 2.65%. That favours the valuation-based candidates, which is why inverse_gordon gets the largest single weight. Inverse_gordon already uses net payout: 1.11% dividends plus 1.45% net buybacks. So consideration 4 is satisfied and I do not add anything for buybacks. It also contains a -3.62pp valuation-change term, which assumes CAPE reverts to 26.1 over ten years. Over a 3-year horizon that reversion is slow and uncertain, and the paper's guidance says mean reversion is real but rarely completes in three years. So I do not weight Gordon or CAPE alone, which would put the estimate near 4.5-6%. I blend them with survey_consensus (8.10%) and bl_equilibrium (8.49%). Those two are forward-looking or equilibrium anchors that are not purely backward-looking. Concentration also matters (consideration 2): the top ten names are about a third of the index, so this aggregate multiple reflects a few mega-cap growth companies. That raises the chance of a sharp de-rating rather than a smooth drift. It supports keeping the estimate below the confidence-weighted blend.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1883 | +0.288 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0459 | +0.028 | price against its 10-month moving average |
| mean_reversion | +0.3962 | -0.182 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1883 | +0.778 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is -0.21 and splits cleanly. Valuation is strongly bearish (CAPE -0.79), and the 36-month mean-reversion signal is mildly bearish (-0.18). Momentum is positive (12-1 at +0.29, relative momentum +0.78 against the other 17 assets), but trend is flat (+0.03). The macro alignment signals are all near zero, so they add little information. Momentum is a short-horizon signal and does not offset a 3-year valuation headwind. However, it does argue against placing the estimate at the bottom of the range. The net bearish tilt confirms the direction of the valuation methods. I therefore land below the 8.25% auto-blend but well above the Gordon floor. On the dollar (consideration 5): a strong dollar would hurt multinational earnings, since about 40% of revenue comes from abroad, even if index returns hold up on safe-haven flows. I do not read the dollar's positive return sensitivity as earnings support.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0008 | +0.036 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0514 | +0.000 | correlation with the growth score (-0.05) times its level today (-0.00) |
| inflation_alignment | +0.0674 | -0.015 | correlation with the inflation score (+0.07) times its level today (-0.23) |
| monetary_policy_alignment | +0.0374 | -0.008 | correlation with the monetary_policy score (+0.04) times its level today (-0.21) |
| financial_conditions_alignment | +0.3463 | +0.054 | correlation with the financial_conditions score (+0.35) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (14.85%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.60% | 0.50 | 5% | +8.40% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 11.21% | 0.40 | 15% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +6.48% a year (all months +8.00%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 8.49% | 0.40 | 15% | Equilibrium excess return +4.29% at a 49.7% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 4.45% | 0.60 | 25% | 1.11% dividends +1.45% net buybacks + 2.1% real growth + 2.3% inflation -3.62% valuation change + 1.10% variance add-back (net payout from WRDS 2025-02; CAPE 37.7 reverting to 26.1 over 10y). |
| `implied_erp_cape` | 6.05% | 0.50 | 20% | 2.65% real earnings yield (1/CAPE, CAPE 37.7) + 2.3% expected inflation + 1.10% variance add-back. |
| `survey_consensus` | 8.10% | 0.50 | 20% | SPF median STOCK10 7.00% a year over 10 years + 1.10% variance add-back. |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 8.25% | 0.49 | — | Confidence-weighted average of 6 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 14%, inverse_gordon 21%, implied_erp_cape 17%, survey_consensus 17%. |

## 10. The judgment

Selection: **custom blend** — `inverse_gordon` 25%, `implied_erp_cape` 20%, `survey_consensus` 20%, `bl_equilibrium` 15%, `regime_adjusted` 15%, `historical_erp` 5%. Final estimate 7.53%, inside the hard [4.45, 12.60] range Exhibit 4 requires.

> The final estimate is 7.53%, a custom blend that sits slightly below the 8.25% auto-blend and inside the [4.45, 12.60] range. The 8.15pp dispersion is information, not noise. On one side, historical_erp (12.60%) and much of regime_adjusted reflect an unusually strong 1990-2026 equity sample, and starting valuations are now far richer. On the other, Gordon (4.45%) and CAPE (6.05%) build in multiple compression that a 3-year horizon may not see. Weights: 25% Gordon and 20% CAPE carry the valuation lens. Gordon is the stronger of the two because it uses net payout, per consideration 4. Survey (20%) and Black-Litterman (15%) serve as external and equilibrium anchors. The Black-Litterman weights are an ETF-AUM proxy, so it gets no more than its auto-blend share. Regime_adjusted keeps 15% because the regime call is low-confidence. Historical_erp is cut to 5%: a long-run premium is a poor guide at a CAPE near 38. The implied excess return over the 4.20% T-bill is about 3.3pp, a Sharpe of about 0.22 at 14.85% volatility. That is modest but consistent with the valuation evidence. Because the S&P 500 is 60% of the IPS benchmark (consideration 1), I avoided an extreme estimate in either direction. The result moves only about 0.7pp from the mechanical blend, and every step of that move is justified above. Downside risks include concentration and tech/AI duration sensitivity to real yields. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 4.45% | the most pessimistic available candidate is `inverse_gordon` at 4.45%, -3.08pp against the judged estimate. 1.11% dividends +1.45% net buybacks + 2.1% real growth + 2.3% inflation -3.62% valuation change + 1.10% variance add-back (net payout from WRDS 2025-02; CAPE 37.7 reverting to 26.1 over 10y). |
| **base** | 7.53% | The judge's estimate, 7.53%, by custom blend across 7 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.60% | the most optimistic available candidate is `historical_erp` at 12.60%, +5.07pp against the judged estimate. +8.40% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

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
- `SPY` (etf): 1993-02-28 to 2025-02-28, 385 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
