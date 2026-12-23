# US Small Cap — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.69%** over 3 years, nominal, against expected volatility of 19.63%. Judge confidence **low**, selection by **custom blend** (`historical_erp` 15%, `regime_adjusted` 30%, `bl_equilibrium` 25%, `inverse_gordon` 30%). The 5 available candidates span 8.04%–12.26% (4.22pp), described as **moderate** dispersion.

## 2. The asset class

**US Small Cap** (equity), tracked by `IWM` against Russell 2000.

- **Macro sensitivity:** Growth (++), Rates (--), Inflation (-), Dollar (+)
- **Primary valuation lens:** relative valuation against large cap; price/book and EV/sales are more usable than P/E
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35), with 20-35% recession odds. Exhibit 4 says late-cycle should tilt toward the regime-adjusted and valuation methods, so I raised regime_adjusted and inverse_gordon to 30% each, above their auto-blend weights of 23% and 24%. Regime_adjusted is predictive: it uses the three years after past late-cycle months, where the excess return was +5.58% against +7.94% unconditional. Its 111-month sample and 0.65 credibility weight are reasonable. Russell 2000 is the most rate-sensitive equity sleeve because of its floating-rate and short-maturity debt. With monetary policy scored at -0.21 and inflation sticky, short rates are unlikely to fall fast enough to relieve interest coverage. That risk sits on the downside, so I cut historical_erp rather than lean on it. I did not go further toward the Gordon floor because the regime call is low-confidence and growth is scored flat, not negative.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 6.60% | 21.36% | 0.17 | 0.28 | -11.0% | -8.4% | 50% |
| 3y (36m) | 3.22% | 23.29% | 0.07 | 0.11 | -19.0% | -9.9% | 47% |
| 5y (60m) | 9.36% | 24.42% | 0.38 | 0.59 | -27.0% | -21.5% | 58% |
| 10y (120m) | 7.18% | 20.74% | 0.35 | 0.52 | -32.3% | -21.5% | 62% |
| since_1990 (422m) | 9.18% | 19.55% | 0.41 | 0.60 | -52.5% | -21.5% | 62% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.90 | cash | -0.06 |
| us_large_cap | +0.86 | gold | -0.03 |
| us_growth | +0.78 | short_treasuries | -0.01 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> The asset file says index-level P/E and CAPE are unreliable here, because roughly 40% of constituents lose money. The pipeline agrees: implied_erp_cape is unavailable because WRDS aggregate earnings are negative, and I did not substitute any P/E-based figure. The primary lens is relative value against large cap on price/book and EV/sales. That discount is widely reported as historically wide, but no metric for it is in this run's inputs, so it enters only qualitatively. It argues against putting the estimate at the Gordon floor. Inverse_gordon (8.04%) is a building block of net payout plus nominal GDP. It has no valuation-drift term, since there is no long anchor outside US large cap, and the low payout reflects small firms retaining cash rather than a rich price. I treat it as a conservative anchor, not as a valuation signal. Against corporate debt, the 9.69% estimate is about 5.5pp over the 4.20% T-bill. That leaves only a modest premium over high-yield starting yields, which were in the high single digits at the as-of date (not in this run's inputs) and come with less than half the volatility. Small caps therefore earn their place mainly on the relative discount to large cap, not on beating credit outright.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1368 | +0.129 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0091 | -0.244 | price against its 10-month moving average |
| mean_reversion | +0.1726 | +0.282 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1368 | +0.556 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is weakly bullish at +0.10, and the macro alignment signals are all near zero. The asset's measured correlations with the dimension scores are small, so the macro picture gives no directional push. The technical signals conflict. Relative momentum (+0.56) and mean reversion (+0.28) are positive, the latter because a 3-year return of 3.2% a year leaves room for catch-up. Trend is negative (-0.24): price is below its 10-month moving average after the Q1 2025 drawdown. Mean reversion modestly supports not sitting at the bottom of the range, and the broken trend argues against the historical figure. Net, the signals neither confirm nor overturn the methods, so I did not move the estimate on them.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0007 | +0.023 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0542 | +0.000 | correlation with the growth score (-0.05) times its level today (-0.00) |
| inflation_alignment | +0.1236 | -0.028 | correlation with the inflation score (+0.12) times its level today (-0.23) |
| monetary_policy_alignment | +0.0639 | -0.013 | correlation with the monetary_policy score (+0.06) times its level today (-0.21) |
| financial_conditions_alignment | +0.2762 | +0.043 | correlation with the financial_conditions score (+0.28) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (19.63%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.26% | 0.50 | 15% | +8.06% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.61% | 0.40 | 30% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.58% a year (all months +7.94%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 9.04% | 0.40 | 25% | Equilibrium excess return +4.84% at a 5.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 8.04% | 0.42 | 30% | 1.46% dividends +0.25% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.93% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | — | — | — | unavailable: aggregate earnings are negative (WRDS 2025-02) and there is no fund snapshot |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.09% | 0.43 | — | Confidence-weighted average of 4 methods: historical_erp 29%, regime_adjusted 23%, bl_equilibrium 23%, inverse_gordon 24%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 15%, `regime_adjusted` 30%, `bl_equilibrium` 25%, `inverse_gordon` 30%. Final estimate 9.69%, inside the hard [8.04, 12.26] range Exhibit 4 requires.

> I used a custom blend: 15% historical_erp, 30% regime_adjusted, 25% bl_equilibrium and 30% inverse_gordon, giving 9.69%. That is slightly below the 10.09% auto-blend and inside the range of 8.04-12.26%.

The main departure is cutting historical_erp from 29% to 15%. Its +8.06% excess return comes from a 1990-2025 sample with a secular fall in rates, which flattered the most rate-sensitive equity sleeve. It also overstates the forward small-size premium, which has been weak for a decade (10-year return 7.18% against 9.18% since 1990).

Regime_adjusted and inverse_gordon get the late-cycle tilt. BL_equilibrium is kept at 25% as a cross-check consistent with the covariance matrix. Its 4.84% implied premium at a 5.3% ETF weight is reasonable for an asset with about 20% volatility.

Per the asset file, I excluded the CAPE route and did not proxy it with index P/E. The estimate is set against large cap and credit: it implies a Sharpe ratio of about 0.28, which is defensible only on the wide relative discount to large cap.

It is a mostly domestic asset with a direct short-rate channel, so in a stagflationary late cycle the risks are skewed down. Confidence is low given the 0.35 regime confidence and 19.6% volatility. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 8.04% | the most pessimistic available candidate is `inverse_gordon` at 8.04%, -1.65pp against the judged estimate. 1.46% dividends +0.25% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.93% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| **base** | 9.69% | The judge's estimate, 9.69%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.26% | the most optimistic available candidate is `historical_erp` at 12.26%, +2.57pp against the judged estimate. +8.06% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Judge it against large cap and against corporate debt, not in isolation.** §3.3 names this explicitly for this agent. The small-cap case is almost always a relative-value case: the discount to large cap, and whether small-cap earnings yields beat high-yield debt.
2. **A large minority of the index does not earn money.** The share of Russell 2000 constituents with negative trailing earnings is commonly cited near 40%, which makes index-level P/E and CAPE unstable or meaningless. Prefer price/book, EV/sales or the earnings yield of the profitable subset, and say which you used.
3. **The most rate-sensitive equity sleeve.** Small caps carry more floating-rate and shorter-maturity debt than large caps, so a rise in short rates hits interest coverage directly rather than only through the discount rate.
4. **Mostly domestic revenue.** Less direct dollar translation exposure than large cap, which makes it a cleaner read on the US cycle and a poor hedge against a weak dollar.
5. **June reconstitution.** The annual Russell rebalance moves names in and out mechanically, so a long price history embeds turnover effects that are not a holding return. It is a reason to trust the index total-return series over any reconstructed one.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `french:6_Portfolios_2x3[mean(SMALL LoBM, ME1 BM2, SMALL HiBM)]` (academic_index): 1980-01-31 to 1980-01-31, 1 months
- `NAESX` (index_fund): 1980-02-29 to 2000-05-31, 244 months
- `IWM` (etf): 2000-06-30 to 2025-02-28, 297 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
