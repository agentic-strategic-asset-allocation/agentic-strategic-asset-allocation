# US Growth — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 8.00%** over 3 years, nominal, against expected volatility of 16.86%. Judge confidence **low**, selection by **custom blend** (`historical_erp` 5%, `regime_adjusted` 5%, `bl_equilibrium` 30%, `inverse_gordon` 30%, `implied_erp_cape` 30%). The 6 available candidates span 6.06%–13.45% (7.39pp), described as **wide** dispersion.

## 2. The asset class

**US Growth** (equity), tracked by `IWF` against Russell 1000 Growth.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (+)
- **Primary valuation lens:** CAPE and the implied ERP; both will read expensive, and the question is how much to mark down
- **Return history from** 1980-01-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 reads late-cycle with stagflationary risk, at low confidence (0.35). Exhibit 4 tilts late-cycle toward valuation and regime-adjusted methods. US Growth is the longest-duration equity sleeve, so its risk runs mainly through the discount-rate channel. Sticky core inflation and a tighter policy score (-0.21) hold up the rate a growth multiple is discounted at. That argues against assuming the multiple holds, let alone expands. The regime_adjusted candidate (11.94%) rests on 111 late-cycle months whose following three years were dominated by the 1990s and post-2010 rerating of growth stocks. Its conditional excess (+7.28%) is only modestly below the unconditional figure, and with a credibility weight of 0.65 it stays close to the historical premium. I give it 5% rather than the late-cycle default tilt. The low regime confidence also argues against a large regime bet in either direction, so equilibrium (Black-Litterman) carries a large neutral weight.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 19.76% | 12.68% | 1.11 | 2.16 | -4.2% | -4.2% | 67% |
| 3y (36m) | 14.64% | 19.81% | 0.58 | 0.90 | -23.9% | -12.2% | 61% |
| 5y (60m) | 19.46% | 20.49% | 0.85 | 1.42 | -30.7% | -12.2% | 62% |
| 10y (120m) | 15.80% | 17.13% | 0.84 | 1.37 | -30.7% | -12.2% | 65% |
| since_1990 (422m) | 11.04% | 16.80% | 0.55 | 0.82 | -61.9% | -17.8% | 61% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_large_cap | +0.96 | cash | +0.04 |
| us_value | +0.79 | gold | +0.12 |
| us_small_cap | +0.78 | short_treasuries | +0.13 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> This is the most expensive sleeve in the universe, and both valuation candidates say so. implied_erp_cape is built on a 2.34% real earnings yield, roughly 1.9pp below the 4.20% T-bill, so on a nominal basis the implied excess return is about 0.4% before the variance add-back. inverse_gordon (7.62%) is if anything generous. Its payout yield is only 1.80% (0.76% dividends plus 1.04% net buybacks), and it books zero valuation change because there is no long CAPE history for this sleeve. Any mean reversion in growth multiples would push it lower, not higher. As Key consideration 4 warns, the 6.06% CAPE figure is not an error to be averaged away. It is the information that defines the bottom of the widest candidate range in the universe. Mean reversion is slow over a 3-year horizon, so I do not go all the way to the valuation floor. I put 60% on the two valuation methods, matching the Exhibit 8 judge, and 30% on the equilibrium (BL) prior. Historical ERP (13.45%) is cut to 5%. Its 1990-2025 sample captures a secular multiple expansion and falling rates that cannot repeat from today's starting point, as the 10-year 15.8% and 5-year 19.5% trailing returns show.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.2251 | +0.320 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0474 | -0.010 | price against its 10-month moving average |
| mean_reversion | +0.4703 | -0.238 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.2251 | +0.889 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is mildly positive (+0.17), and almost all of it is technical: relative momentum is very strong (+0.89, top of the 18 sleeves) and 12-1 momentum is positive (+0.32). Against that, mean reversion is negative (-0.24) after a stretched 36-month run, trend is flat (-0.01), and every macro alignment signal is near zero. Momentum is a short-horizon effect and says little about a 3-year arithmetic return. Valuation is the dominant 3-year driver and points the other way, so I hedge against the momentum rather than follow it. The signals are one reason I stop at about 8% rather than marking down further toward the 6.06% floor. No flow or positioning view is claimed, as none is sourced.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0004 | -0.017 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0732 | +0.000 | correlation with the growth score (-0.07) times its level today (-0.00) |
| inflation_alignment | +0.1006 | -0.023 | correlation with the inflation score (+0.10) times its level today (-0.23) |
| monetary_policy_alignment | +0.0367 | -0.008 | correlation with the monetary_policy score (+0.04) times its level today (-0.21) |
| financial_conditions_alignment | +0.3131 | +0.048 | correlation with the financial_conditions score (+0.31) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (16.86%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 13.45% | 0.50 | 5% | +9.25% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 11.94% | 0.40 | 5% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +7.28% a year (all months +8.59%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 8.76% | 0.40 | 30% | Equilibrium excess return +4.56% at a 8.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 7.62% | 0.42 | 30% | 0.76% dividends +1.04% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.42% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0). |
| `implied_erp_cape` | 6.06% | 0.35 | 30% | 2.34% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.42% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 9.82% | 0.42 | — | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 5%, `regime_adjusted` 5%, `bl_equilibrium` 30%, `inverse_gordon` 30%, `implied_erp_cape` 30%. Final estimate 8.00%, inside the hard [6.06, 13.45] range Exhibit 4 requires.

> Final estimate 8.00%, a custom blend: 30% inverse_gordon, 30% implied_erp_cape, 30% bl_equilibrium, 5% regime_adjusted and 5% historical_erp. This is a 1.82pp markdown from the 9.82% auto-blend. The confidence-weighted blend gives the two backward-looking methods 43% between them, and both embed a 35-year rerating of growth multiples. Following Key consideration 1 and Exhibit 8 (60% on valuation, 5% on historical ERP, a -2.0% markdown), I shift that weight to the valuation and equilibrium candidates. Only this asset's candidates are visible here, so I cannot confirm that this markdown is the largest among the equity sleeves. It is sized to be, and the downstream validation should check it against US Large Cap. The estimate implies an excess return of 3.8% over the 4.20% T-bill and a Sharpe ratio of about 0.23 at 16.86% volatility. That is lower than US Large Cap should carry, consistent with US Growth being the most expensive and longest-duration sleeve. Two features of the asset matter for the portfolio-construction (PC) agents. First, the top ten names can exceed half the index, so this is a concentrated mega-cap technology position, and effective breadth is far below the constituent count (Key consideration 3). Second, US Growth correlates above 0.9 with US Large Cap, so holding both concentrates rather than diversifies (Key consideration 5). Neither appears in a single expected return. Confidence is low given the 7.39pp dispersion, the 0.35 regime confidence and the zero valuation-drift assumption in the Gordon build. Governing policy is config/ips.yaml, which is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 6.06% | the most pessimistic available candidate is `implied_erp_cape` at 6.06%, -1.94pp against the judged estimate. 2.34% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.42% variance add-back. |
| **base** | 8.00% | The judge's estimate, 8.00%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 13.45% | the most optimistic available candidate is `historical_erp` at 13.45%, +5.45pp against the judged estimate. +9.25% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **The most expensive sleeve, and the paper's largest markdown.** Exhibit 8 gives US Growth a -2.0% adjustment to the auto-blend, the largest in the universe, with the judge putting 60% weight on valuation methods and 5% on the historical ERP. If your markdown here is not the largest of the equity sleeves, justify why.
2. **Longest-duration equity in the universe.** The most rate-sensitive equity sleeve on the discount-rate channel, as distinct from US Small Cap's coverage-ratio channel.
3. **Extreme concentration.** The top ten names can exceed half the index, so this is a concentrated position in a handful of mega-cap technology companies, not a diversified growth exposure. Effective breadth is far below the nominal constituent count.
4. **Valuation methods can produce very low or negative estimates.** When the earnings yield sits near or below the risk-free rate, the implied-ERP and inverse-Gordon builds return an equity premium near zero. That is information, not an error, but it is also why the candidate range for this asset is the widest in the universe. Do not let one extreme candidate drag the blend without saying so.
5. **It overlaps US Large Cap almost completely.** The two correlate above 0.9, so growth is a tilt on top of large cap rather than a separate holding. A portfolio holding both is concentrating, and the PC agents will not see that unless the CMAs make the overlap clear.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `french:6_Portfolios_2x3[BIG LoBM]` (academic_index): 1980-01-31 to 1992-10-31, 154 months
- `VIGRX` (index_fund): 1992-11-30 to 2000-05-31, 91 months
- `IWF` (etf): 2000-06-30 to 2025-02-28, 297 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
