# International Developed — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 8.45%** over 3 years, nominal, against expected volatility of 15.97%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 30%, `regime_adjusted` 25%, `bl_equilibrium` 20%, `inverse_gordon` 15%, `implied_erp_cape` 10%). The 6 available candidates span 7.93%–9.74% (1.81pp), described as **tight** dispersion.

## 2. The asset class

**International Developed** (equity), tracked by `EFA` against MSCI EAFE.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** CAPE against the US; local long yields (German, Japanese, UK) as the discount rate
- **Return history from** 1983-02-28 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32), with a rule-based prior of expansion and flat rather than falling growth. Exhibit 4's late-cycle tilt favours regime-adjusted and valuation methods. I give regime_adjusted 25%, above its 21% auto-blend share. Its 3.34% forward excess return after expansion months is below the unconditional 4.45%, which is a sensible late-cycle haircut for a pro-cyclical, Growth(+) asset. I do not push the weight further, for two reasons: the regime call is weak, and the candidate is conditioned on the expansion label rather than late cycle. EAFE's Dollar(--) and Rates(-) sensitivities make it vulnerable if restrictive real policy (monetary_policy -0.32) keeps the dollar firm. That argues against leaning toward the top of the range.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 9.12% | 13.47% | 0.44 | 0.62 | -7.8% | -7.8% | 67% |
| 3y (36m) | 15.07% | 11.23% | 0.93 | 1.43 | -8.4% | -7.8% | 69% |
| 5y (60m) | 8.88% | 15.44% | 0.38 | 0.57 | -27.2% | -9.2% | 62% |
| 10y (120m) | 9.03% | 14.95% | 0.49 | 0.73 | -27.6% | -14.1% | 64% |
| since_1990 (443m) | 5.74% | 15.98% | 0.26 | 0.37 | -57.4% | -20.8% | 59% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.87 | cash | +0.00 |
| us_large_cap | +0.83 | long_treasuries | +0.23 |
| intl_corporates | +0.82 | short_treasuries | +0.24 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> The two valuation methods sit at the top of the range: implied_erp_cape at 9.74% and inverse_gordon at 8.80%. Key consideration 4 applies directly. EAFE always screens cheap against the US, and much of that discount reflects structural features that will not close: less technology, more financials, industrials and staples, and governance differences. So a valuation-tilted method will favour it whatever the cycle. The 9.74% figure also rests on a trailing EFA earnings yield, not a cyclically adjusted one, so it is sensitive to current-cycle earnings. For these reasons I cut implied_erp_cape to 10% from its 18% auto-blend share, despite the late-cycle instinct to lean on valuation. The Gordon candidate uses dividends only, with no buyback data and no valuation drift. It stays near its blend weight at 15%, as a cash-flow anchor that probably understates total payout slightly. One sentiment-driven part of the discount may revert over time: Japanese governance reform and European rerating. But a 3-year horizon is short for that to play out. Key consideration 5 matters here too: the candidates' risk-free leg is the 4.28% US T-bill, not Bund, JGB or Gilt yields, which mostly sit lower. A build-up anchored to local rates would come out somewhat lower. That is one more reason to stay in the lower-middle of the range.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1244 | +0.179 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0211 | -0.248 | price against its 10-month moving average |
| mean_reversion | +0.4429 | -0.511 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1244 | +0.556 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is close to neutral at +0.08 and does not support a directional tilt. Relative momentum is strong (+0.56) and 12-1 momentum is mildly positive (+0.18). Against that, the mean-reversion signal is -0.51 after a 15.1% annualised 3-year run, and price sits below its 10-month trend (-0.25). That mix fits an asset that has had a strong, partly currency-aided stretch and is now losing short-term trend. It argues against chasing the recent 3-year return, and in favour of an estimate slightly below the auto-blend rather than above it. The macro alignment signals are all near zero, so they confirm nothing either way.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0041 | +0.175 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0657 | -0.005 | correlation with the growth score (-0.07) times its level today (+0.07) |
| inflation_alignment | +0.1153 | -0.020 | correlation with the inflation score (+0.12) times its level today (-0.17) |
| monetary_policy_alignment | +0.0408 | -0.013 | correlation with the monetary_policy score (+0.04) times its level today (-0.32) |
| financial_conditions_alignment | +0.3355 | -0.007 | correlation with the financial_conditions score (+0.34) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (15.97%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 8.42% | 0.50 | 30% | +4.14% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 7.93% | 0.40 | 25% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +3.34% a year (all months +4.45%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 8.24% | 0.40 | 20% | Equilibrium excess return +3.96% at a 4.7% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 8.80% | 0.29 | 15% | 2.93% dividends +0.00% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.28% variance add-back (dividends from WRDS 2026-11; no buyback data; no long valuation history, drift 0). |
| `implied_erp_cape` | 9.74% | 0.35 | 10% | 5.98% real earnings yield (EFA trailing earnings yield) + 2.5% expected inflation + 1.28% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 8.58% | 0.40 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 30%, `regime_adjusted` 25%, `bl_equilibrium` 20%, `inverse_gordon` 15%, `implied_erp_cape` 10%. Final estimate 8.45%, inside the hard [7.93, 9.74] range Exhibit 4 requires.

> Dispersion is tight (1.81pp), so method choice moves the answer only modestly. I apply a custom blend: historical_erp 30%, regime_adjusted 25%, bl_equilibrium 20%, inverse_gordon 15% and implied_erp_cape 10%. This gives 8.45%, about 0.13pp below the 8.58% auto-blend. The markdown comes mainly from down-weighting the CAPE-style candidate, for the structural-discount reasons in Key consideration 4, and is in the spirit of the paper's small -0.3% adjustment. Neither Europe (about 60%) nor Japan (about a fifth) drives a separate view here: the European energy-cost drag and Japanese governance tailwind roughly offset at this horizon. Currency (Key consideration 1): the estimate assumes no deliberate currency contribution. The forward-looking candidates forecast no FX move. The historical and regime candidates embed whatever dollar path occurred since 1990 in their realised USD returns, which I treat as roughly neutral rather than as a forecast. Currency remains a first-order source of the 15.97% volatility, not of the expected return. Key consideration 5: the build-ups use the US T-bill, not local long yields, which is a mild upward bias I lean against. The result lies inside [7.93, 9.74]. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 7.93% | the most pessimistic available candidate is `regime_adjusted` at 7.93%, -0.52pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +3.34% a year (all months +4.45%); credibility weight 0.72, plus 4.28% T-bill. |
| **base** | 8.45% | The judge's estimate, 8.45%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 9.74% | the most optimistic available candidate is `implied_erp_cape` at 9.74%, +1.29pp against the judged estimate. 5.98% real earnings yield (EFA trailing earnings yield) + 2.5% expected inflation + 1.28% variance add-back. |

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
- `EFA` (etf): 2001-09-30 to 2026-11-30, 303 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
