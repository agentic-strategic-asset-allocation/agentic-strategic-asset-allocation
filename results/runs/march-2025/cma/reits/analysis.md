# REITs — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.06%** over 3 years, nominal, against expected volatility of 19.25%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 10%, `regime_adjusted` 25%, `bl_equilibrium` 25%, `inverse_gordon` 40%). The 6 available candidates span 6.20%–12.55% (6.35pp), described as **wide** dispersion.

## 2. The asset class

**REITs** (real assets), tracked by `VNQ` against MSCI US IMI Real Estate 25/50.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (+), Dollar (0)
- **Primary valuation lens:** the dividend yield plus NOI growth; cap rates against the real 10-year yield (`DFII10`)
- **Return history from** 1986-12-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 classifies the regime as late-cycle with stagflationary risk, but only at low confidence (0.35). Exhibit 4 tilts late-cycle judgments toward valuation and regime-adjusted methods, so the income-based Gordon build carries the largest weight and regime_adjusted carries a meaningful one. Regime_adjusted (10.69%) already shrinks the late-cycle forward premium (+5.35% excess) toward the unconditional premium at a 0.65 credibility weight. Given how uncertain the regime call is, I did not lean on it further. For REITs the stagflation tail matters more than the late-cycle label. A rates (--) asset is hurt if sticky core inflation keeps real yields high, while its inflation (+) exposure through rent resets is slow to show up. That asymmetry argues against the top of the range. The measured macro alignments are close to zero (correlations with the dimension scores of 0.04-0.30), so the regime enters through method choice rather than a directional overlay.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 14.11% | 17.79% | 0.56 | 0.78 | -8.4% | -8.4% | 75% |
| 3y (36m) | 1.03% | 21.36% | -0.04 | -0.06 | -28.4% | -12.9% | 56% |
| 5y (60m) | 5.36% | 21.64% | 0.23 | 0.33 | -32.8% | -19.4% | 62% |
| 10y (120m) | 5.31% | 18.08% | 0.28 | 0.40 | -32.8% | -19.4% | 58% |
| since_1990 (422m) | 9.64% | 18.76% | 0.44 | 0.65 | -68.3% | -31.7% | 61% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_value | +0.79 | cash | -0.03 |
| us_large_cap | +0.78 | gold | +0.18 |
| us_small_cap | +0.74 | short_treasuries | +0.22 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Key consideration 2 rules out GAAP earnings for REITs: depreciation on long-lived property makes the earnings yield understate cash earnings. I therefore gave implied_erp_cape (6.20%, built on a 2.05% WRDS earnings yield the method itself flags as understated) zero weight rather than letting it pull the blend down at its 11% auto-blend share. The right lens is dividend yield plus NOI growth, and inverse_gordon is the closest candidate to that build. It combines a 3.49% dividend yield, nominal growth of 4.4% (2.1% real plus 2.3% inflation), the 1.85% variance add-back and a -1.87% net buyback term. The negative buyback term reflects sustained net equity issuance: the distribution requirement forces REITs to fund growth externally, so per-share dilution is real and should not be added back. The Gordon number is also not depressed by a valuation-drift term, since drift is set to 0. A 3.49% dividend yield sits below the 4.20% T-bill. That points to a thin cushion for cap rates against a still-elevated real 10-year yield (DFII10), which is consideration 3's lens, rather than to deep value. Against that, the weak 3-year record (1.03% a year, a 28% drawdown) suggests some of the rate repricing and any discount to private NAV has already occurred (consideration 5). This is a reason not to go below the equilibrium and Gordon figures, though not to adopt the historical premium. Historical_erp (12.55%) is downweighted to 10% for two reasons. It is earned on a 1990-2025 sample with a secular fall in real yields, which flattered a rate-sensitive levered asset. It also describes an index dominated by office and regional retail, whereas today's index is weighted toward industrial, data centres and towers (consideration 4).

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1104 | +0.052 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0431 | +0.033 | price against its 10-month moving average |
| mean_reversion | +0.0966 | +0.358 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1104 | +0.444 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite is only +0.10 and contains no meaningful macro signal: all four dimension alignments are within ±0.05, and regime_fit is -0.04. The positive tilt comes from two technical signals. Mean_reversion is +0.36 because the 36-month return is depressed, and relative_momentum is +0.44, reflecting the recent 14% one-year rebound against the other asset classes. Trend (+0.03) and 12-1 momentum (+0.05) are essentially neutral. This modestly supports keeping the estimate in the middle of the range rather than near the valuation floor. It is too weak and too technical to justify moving toward the historical premium. The net effect is to confirm a mid-range figure slightly below the auto-blend, without a further hedge.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0012 | -0.043 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | +0.0942 | -0.000 | correlation with the growth score (+0.09) times its level today (-0.00) |
| inflation_alignment | +0.0423 | -0.010 | correlation with the inflation score (+0.04) times its level today (-0.23) |
| monetary_policy_alignment | +0.0355 | -0.007 | correlation with the monetary_policy score (+0.04) times its level today (-0.21) |
| financial_conditions_alignment | +0.2971 | +0.046 | correlation with the financial_conditions score (+0.30) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (19.25%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 12.55% | 0.50 | 10% | +8.35% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 10.69% | 0.40 | 25% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.35% a year (all months +8.61%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 7.95% | 0.40 | 25% | Equilibrium excess return +3.75% at a 2.8% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 7.87% | 0.42 | 40% | 3.49% dividends -1.87% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.85% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | 6.20% | 0.21 | — | 2.05% real earnings yield (aggregate earnings yield from WRDS 2025-02; REIT earnings are net of depreciation, so this understates) + 2.3% expected inflation + 1.85% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: not applicable to real_assets |
| `yield_building_block` | — | — | — | unavailable: not applicable to real_assets |
| `auto_blend` | 9.50% | 0.41 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 22%, implied_erp_cape 11%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 10%, `regime_adjusted` 25%, `bl_equilibrium` 25%, `inverse_gordon` 40%. Final estimate 9.06%, inside the hard [6.20, 12.55] range Exhibit 4 requires.

> I chose a custom blend: inverse_gordon 40%, regime_adjusted 25%, bl_equilibrium 25%, historical_erp 10% and implied_erp_cape 0%. The final estimate is 9.06%, about 0.44pp below the 9.50% auto-blend and within [6.20, 12.55]. The two main departures from the auto-blend follow the asset file. First, the CAPE/earnings-yield candidate gets zero weight because GAAP earnings are structurally inapplicable to REITs (consideration 2). Second, historical_erp is cut from 26% to 10% because its premium reflects a falling-yield era and an obsolete property mix (consideration 4). The Gordon build, which is closest to dividend yield plus NOI growth, gets the largest weight. Equilibrium carries 25%, which is reasonable for a levered real-asset equity with a 0.65 correlation to US large cap that should earn an equity-like but not superior premium (consideration 1). The implied excess return over the 4.20% T-bill is about 4.9%, a Sharpe of roughly 0.25 at 19.25% volatility. That is plausible for an asset whose income yield currently trails cash. Confidence is medium. The core candidates cluster between 7.9% and 10.7% once the inapplicable method is removed, but the regime call itself is low-confidence and the dispersion is wide. The governing IPS (config/ips.yaml) is ratified, and the estimate is consistent with it.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 6.20% | the most pessimistic available candidate is `implied_erp_cape` at 6.20%, -2.86pp against the judged estimate. 2.05% real earnings yield (aggregate earnings yield from WRDS 2025-02; REIT earnings are net of depreciation, so this understates) + 2.3% expected inflation + 1.85% variance add-back. |
| **base** | 9.06% | The judge's estimate, 9.06%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 12.55% | the most optimistic available candidate is `historical_erp` at 12.55%, +3.49pp against the judged estimate. +8.35% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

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
- `VNQ` (etf): 2004-10-31 to 2025-02-28, 245 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
