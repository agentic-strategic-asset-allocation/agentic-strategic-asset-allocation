# US Small Cap — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.59%** over 3 years, nominal, against expected volatility of 19.44%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 15%, `regime_adjusted` 15%, `bl_equilibrium` 30%, `inverse_gordon` 30%, `implied_erp_cape` 10%). The 6 available candidates span 6.84%–12.54% (5.69pp), described as **moderate** dispersion.

## 2. The asset class

**US Small Cap** (equity), tracked by `IWM` against Russell 2000.

- **Macro sensitivity:** Growth (++), Rates (--), Inflation (-), Dollar (+)
- **Primary valuation lens:** relative valuation against large cap; price/book and EV/sales are more usable than P/E
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls the regime late_cycle, but only at low confidence (0.32). The rule-based prior is still expansion, and growth is flat rather than falling. The regime_adjusted candidate (12.04%) conditions on 155 past expansion months, which is the less likely reading today. Even under expansion it only matches the unconditional premium, and its 0.72 credibility weight pulls it back toward the historical figure, so it adds little independent information. For US Small Cap, Exhibit 4's late-cycle tilt toward valuation and regime-sensitive methods matters more than for any other equity sleeve. This index carries the most floating-rate and short-maturity debt in the equity universe (key consideration 3). With the monetary_policy score at -0.32 and real policy restrictive, higher short rates hit interest coverage directly, not just the discount rate. With recession odds of 20-35% and the strongest growth exposure in the universe (++), the downside skew is larger than for large cap. I therefore cut regime_adjusted and historical_erp to 15% each and moved weight to the equilibrium and cash-flow methods.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 11.11% | 17.02% | 0.48 | 0.93 | -8.7% | -5.2% | 58% |
| 3y (36m) | 16.33% | 18.55% | 0.68 | 1.21 | -19.0% | -8.4% | 61% |
| 5y (60m) | 5.93% | 20.75% | 0.19 | 0.30 | -25.1% | -9.9% | 55% |
| 10y (120m) | 8.95% | 20.62% | 0.40 | 0.60 | -32.3% | -21.5% | 63% |
| since_1990 (443m) | 9.49% | 19.38% | 0.43 | 0.62 | -52.5% | -21.5% | 62% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.89 | cash | -0.05 |
| us_large_cap | +0.86 | short_treasuries | +0.05 |
| intl_developed | +0.77 | gold | +0.05 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> I judged this asset relative to large cap and to corporate debt, as consideration 1 directs. The implied_erp_cape candidate (11.35%) rests on IWM's trailing earnings yield of 6.97%. The vendor P/E behind that figure excludes loss-makers, and roughly 40% of Russell 2000 constituents have negative trailing earnings (consideration 2). The 6.97% is therefore the earnings yield of the profitable subset, not the index's true claim on earnings. I treat it as a relative-value marker, not a return forecast, and gave it only 10%. On that profitable-subset yield, small caps roughly match a high-yield bond's starting yield in this environment while taking full equity volatility (19.4%). That is not a compelling relative-value case. The inverse_gordon candidate (6.84%) is low for a structural reason, not a data error: net buybacks are -0.87%, meaning small caps dilute shareholders through issuance. That drag is real and recurring, so I weighted it at 30% rather than dismissing it as an outlier. It assumes no valuation drift because no long valuation history exists. Price/book and EV/sales, the preferred lens, are not among the computed inputs, so I make no claim about the size of the discount to large cap. The final 9.59% is about 1.3pp above the US Large Cap blend (about 8.3%). That is a size premium consistent with a roughly 4-5pp volatility gap, not a call that small caps are deeply cheap.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1391 | +0.130 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0132 | -0.264 | price against its 10-month moving average |
| mean_reversion | +0.5067 | -0.442 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1391 | +0.667 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is essentially neutral at +0.07, and the components split. Relative momentum is strong (+0.67): small caps rank well against the other 17 classes after a 16.3% annualised 3-year run. Against that, the 36-month mean-reversion signal is -0.44 and price sits below its 10-month trend (-0.26), so the recent run looks stretched and is losing trend support. The macro alignment signals are all slightly negative or zero, led by inflation and monetary policy at -0.03 each. Those two are exactly the exposures the description flags: rates (--) and inflation (-). Nothing here confirms the high end of the range, where historical_erp and regime_adjusted sit. The signals instead support hedging below the 10.41% auto-blend, while the positive relative momentum argues against going all the way to the Gordon floor.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0028 | +0.097 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0620 | -0.004 | correlation with the growth score (-0.06) times its level today (+0.07) |
| inflation_alignment | +0.1565 | -0.027 | correlation with the inflation score (+0.16) times its level today (-0.17) |
| monetary_policy_alignment | +0.0916 | -0.029 | correlation with the monetary_policy score (+0.09) times its level today (-0.32) |
| financial_conditions_alignment | +0.2767 | -0.006 | correlation with the financial_conditions score (+0.28) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (19.44%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.54% | 0.50 | 15% | +8.26% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 12.04% | 0.40 | 15% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +7.65% a year (all months +8.04%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 9.05% | 0.40 | 30% | Equilibrium excess return +4.77% at a 4.8% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 6.84% | 0.42 | 30% | 1.23% dividends -0.87% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.89% variance add-back (net payout from WRDS 2025-12, rolled forward by IWM's price change; no long valuation history, drift 0). |
| `implied_erp_cape` | 11.35% | 0.35 | 10% | 6.97% real earnings yield (IWM trailing earnings yield) + 2.5% expected inflation + 1.89% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.41% | 0.42 | — | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 15%, `regime_adjusted` 15%, `bl_equilibrium` 30%, `inverse_gordon` 30%, `implied_erp_cape` 10%. Final estimate 9.59%, inside the hard [6.84, 12.54] range Exhibit 4 requires.

> Dispersion is moderate at 5.69pp, from 6.84% to 12.54%. The auto-blend of 10.41% weights by each method's own confidence and takes no view on whether its assumptions hold for this asset. I made three adjustments. First, implied_erp_cape is cut to 10%: its earnings yield comes from the profitable subset of an index in which about 40% of names lose money, so it overstates the index's claim on earnings (consideration 2). Second, historical_erp and regime_adjusted are cut to 15% each. Both draw on the 1990-2026 sample, in which falling rates flattered the most rate-sensitive equity sleeve, and regime_adjusted conditions on an expansion label that stage 1 now doubts. Third, bl_equilibrium and inverse_gordon get 30% each. The equilibrium view needs no small-cap earnings data, and the Gordon candidate captures the persistent share dilution peculiar to small caps. The result is 9.59%, inside the [6.84, 12.54] range. That implies an excess return of about 5.3pp over the 4.28% T-bill and a Sharpe ratio near 0.27, a modest premium over large cap and an unexciting one against high-yield debt. I hold confidence at medium, not higher, because the regime call is low-confidence and the preferred valuation lens (P/B, EV/sales) is not among the computed inputs. The governing IPS (config/ips.yaml) is ratified; this estimate is made under it.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 6.84% | the most pessimistic available candidate is `inverse_gordon` at 6.84%, -2.75pp against the judged estimate. 1.23% dividends -0.87% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.89% variance add-back (net payout from WRDS 2025-12, rolled forward by IWM's price change; no long valuation history, drift 0). |
| **base** | 9.59% | The judge's estimate, 9.59%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.54% | the most optimistic available candidate is `historical_erp` at 12.54%, +2.95pp against the judged estimate. +8.26% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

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
- `IWM` (etf): 2000-06-30 to 2026-11-30, 318 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
