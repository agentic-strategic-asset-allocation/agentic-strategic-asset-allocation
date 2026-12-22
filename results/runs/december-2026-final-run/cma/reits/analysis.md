# REITs — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.30%** over 3 years, nominal, against expected volatility of 18.96%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 15%, `regime_adjusted` 20%, `bl_equilibrium` 30%, `inverse_gordon` 35%). The 6 available candidates span 7.74%–12.31% (4.56pp), described as **moderate** dispersion.

## 2. The asset class

**REITs** (real assets), tracked by `VNQ` against MSCI US IMI Real Estate 25/50.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (+), Dollar (0)
- **Primary valuation lens:** the dividend yield plus NOI growth; cap rates against the real 10-year yield (`DFII10`)
- **Return history from** 1986-12-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32): growth is flat, not rolling over, and monetary policy (-0.32) is the most restrictive dimension. For REITs the rates exposure is the strongest one (Rates --), and leverage amplifies it, so a regime defined by restrictive real policy and sticky inflation matters more here than flat growth does. Exhibit 4 tilts late-cycle judgments toward valuation and regime-adjusted methods. However, the regime_adjusted candidate (11.65%) is conditioned on the 'expansion' label, which is the rule-based prior and not the late-cycle call the judge made. It also sits only about 0.7pp below the unconditional historical figure because the credibility weight of 0.72 keeps it close to that mean. I therefore keep it at a moderate 20% and do not raise it. Given the low regime confidence and a recession probability of 20-35%, I also avoid a hard late-cycle markdown below the cash-flow anchor. The weight moves toward the cash-flow and equilibrium methods, not to an extreme.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 8.11% | 15.78% | 0.33 | 0.52 | -8.6% | -6.3% | 58% |
| 3y (36m) | 9.41% | 15.21% | 0.38 | 0.57 | -9.1% | -8.4% | 67% |
| 5y (60m) | 1.61% | 19.03% | -0.03 | -0.04 | -32.8% | -12.9% | 57% |
| 10y (120m) | 5.83% | 17.63% | 0.27 | 0.38 | -32.8% | -19.4% | 62% |
| since_1990 (443m) | 9.39% | 18.51% | 0.43 | 0.63 | -68.3% | -31.7% | 61% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.83 | cash | -0.04 |
| us_small_cap | +0.77 | gold | +0.18 |
| us_large_cap | +0.77 | short_treasuries | +0.25 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Following consideration 2, GAAP earnings are not a valid lens for REITs, because depreciation on long-lived property depresses reported earnings. The implied_erp_cape candidate (7.74%) is built on VNQ's trailing GAAP earnings yield, and its own rationale says it understates. I set its weight to zero. It still counts toward the range bound, but it does not inform the point estimate. The right build is dividend yield plus NOI growth, which is closest to inverse_gordon: a 3.53% dividend yield, GDP-linked nominal growth of about 4.6%, and the variance add-back. That candidate subtracts 2.14% of net issuance. REITs must distribute most of their income and so fund growth by issuing equity, which makes the dilution a real per-share drag. Because growth is aggregate rather than per share, the netting is broadly coherent, though it may be slightly conservative. On that basis it earns the largest single weight (35%). Black-Litterman (8.0%) is an independent, valuation-agnostic cross-check and lands at almost the same level, so I give it 30%. On cap rates against DFII10 (consideration 3): real 10-year yields remain restrictive, so the cap-rate spread over real yields is thin by post-2010 standards. That argues against rewarding the long-run historical premium. The 5-year return of 1.6% and the 32.8% drawdown show that some of this repricing has already happened. I have no NAV discount data to judge whether listed REITs now trade below private values (consideration 5), so I make no claim in either direction.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0767 | +0.000 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0196 | -0.051 | price against its 10-month moving average |
| mean_reversion | +0.3047 | -0.060 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0767 | +0.333 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is +0.06, effectively neutral. Each macro alignment signal is near zero, because REITs' measured correlations with the dimension scores are weak (0.05-0.31) and today's dimension levels are small. They neither confirm nor contradict the rate-sensitivity concern raised in the valuation section. Relative momentum (+0.33) is the only meaningful positive: REITs are ranking well against the other 17 classes after a solid 1- and 3-year recovery (8.1% and 9.4%). Trend (-0.05) and mean reversion (-0.06) are mildly negative, consistent with a recovery that is not stretched. The signals do not justify moving toward the historical end of the range. Equally, they give no reason to cut to the cash-flow floor, so I hedge with a blend near the middle of the range rather than taking a directional view.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0030 | +0.108 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | +0.0886 | +0.006 | correlation with the growth score (+0.09) times its level today (+0.07) |
| inflation_alignment | +0.0544 | -0.009 | correlation with the inflation score (+0.05) times its level today (-0.17) |
| monetary_policy_alignment | +0.0579 | -0.018 | correlation with the monetary_policy score (+0.06) times its level today (-0.32) |
| financial_conditions_alignment | +0.3130 | -0.007 | correlation with the financial_conditions score (+0.31) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (18.96%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.31% | 0.50 | 15% | +8.03% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 11.65% | 0.40 | 20% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +7.02% a year (all months +8.28%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 8.00% | 0.40 | 30% | Equilibrium excess return +3.72% at a 4.4% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 7.78% | 0.42 | 35% | 3.53% dividends -2.14% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.80% variance add-back (net payout from WRDS 2025-12, rolled forward by VNQ's price change; no long valuation history, drift 0). |
| `implied_erp_cape` | 7.74% | 0.21 | — | 3.46% real earnings yield (VNQ trailing earnings yield; REIT earnings are net of depreciation, so this understates) + 2.5% expected inflation + 1.80% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: not applicable to real_assets |
| `yield_building_block` | — | — | — | unavailable: not applicable to real_assets |
| `auto_blend` | 9.79% | 0.41 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 22%, implied_erp_cape 11%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 15%, `regime_adjusted` 20%, `bl_equilibrium` 30%, `inverse_gordon` 35%. Final estimate 9.30%, inside the hard [7.74, 12.31] range Exhibit 4 requires.

> I chose a custom blend: inverse_gordon 35%, bl_equilibrium 30%, regime_adjusted 20%, historical_erp 15%, implied_erp_cape 0%. The final estimate is 9.30%, about 0.5pp below the 9.79% auto-blend and inside the 7.74-12.31% range. I zeroed implied_erp_cape because a GAAP earnings yield is structurally inapplicable to REITs (consideration 2). The auto-blend still gave it 11%; its low value was offset elsewhere, but its premise is wrong for this asset. I down-weighted historical_erp (12.31%) for three reasons. First, its 1990-2026 sample spans a secular fall in real yields that inflated a rate-sensitive, levered asset (consideration 1). Second, the index's property mix has shifted from office and retail toward industrial, data centres and towers, so the long history describes a different asset (consideration 4). Third, real yields today are restrictive, not falling. I anchored the estimate on the dividend-plus-growth build (inverse_gordon) and the equilibrium cross-check, which agree at about 8%. I kept partial weight on the historical and regime methods because the modern index has higher-growth property types than the dividend-plus-GDP build assumes, and because the regime call is low-confidence. The result implies a Sharpe ratio of about 0.26 at 18.96% volatility, in line with REITs' 10-year realised 0.27 and below the since-1990 0.43. That is appropriate for a levered real-asset equity with a 0.65 correlation to US large cap. Confidence is medium: dispersion is moderate and two independent anchors converge, but the regime call is weak and REIT cash-flow inputs are coarse. No fund-flow or NAV-discount view is claimed, because none can be sourced. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 7.74% | the most pessimistic available candidate is `implied_erp_cape` at 7.74%, -1.56pp against the judged estimate. 3.46% real earnings yield (VNQ trailing earnings yield; REIT earnings are net of depreciation, so this understates) + 2.5% expected inflation + 1.80% variance add-back. |
| **base** | 9.30% | The judge's estimate, 9.30%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.31% | the most optimistic available candidate is `historical_erp` at 12.31%, +3.01pp against the judged estimate. +8.03% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **A levered real-asset equity, not a bond substitute.** Correlation of 0.65 with US large cap on our matrix. REITs are equities whose underlying assets happen to be buildings, and balance-sheet leverage amplifies both the rate sensitivity and the equity beta.
2. **Use FFO or AFFO, not GAAP earnings.** Depreciation on long-lived property makes reported earnings and therefore P/E and CAPE close to meaningless for this sector. Dividend yield plus net-operating-income growth is the right build, and the payout is constrained by the REIT distribution requirement.
3. **Cap rates trade against real yields,** which is why `DFII10` is in this asset's `cma_series`. The valuation question is the spread between property cap rates and the real 10-year yield, not the nominal level of rates.
4. **The property mix has changed fundamentally.** Weight has moved away from office and regional retail toward industrial, data centres and communication towers, so sector betas and yields estimated on the long history describe a different asset class from today's index. The paper's judge marked REITs down only -0.2%; ours marked them -0.68%.
5. **Public and private valuations diverge for long stretches.** Listed REITs reprice daily and can trade at a sustained discount or premium to appraised NAV. A discount is information about the forward return, and it is also a reason the listed series is more volatile than the underlying property.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `FRESX` (active_fund): 1986-12-31 to 1996-05-31, 114 months
- `VGSIX` (index_fund): 1996-06-30 to 2004-09-30, 100 months
- `VNQ` (etf): 2004-10-31 to 2026-11-30, 266 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
