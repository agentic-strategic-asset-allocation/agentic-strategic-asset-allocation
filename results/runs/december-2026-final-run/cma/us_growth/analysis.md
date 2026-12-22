# US Growth — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 8.83%** over 3 years, nominal, against expected volatility of 16.95%. Judge confidence **low**, selection by **custom blend** (`implied_erp_cape` 30%, `inverse_gordon` 30%, `bl_equilibrium` 30%, `historical_erp` 5%, `regime_adjusted` 5%). The 6 available candidates span 8.03%–13.94% (5.92pp), described as **moderate** dispersion.

## 2. The asset class

**US Growth** (equity), tracked by `IWF` against Russell 1000 Growth.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (+)
- **Primary valuation lens:** CAPE and the implied ERP; both will read expensive, and the question is how much to mark down
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32): flat growth, sticky inflation (-0.17) and restrictive real policy (-0.32). The rule-based prior is still expansion. Exhibit 4 says late cycle should tilt toward the valuation and regime-adjusted methods. For US Growth, though, the regime_adjusted candidate (13.94%) is conditioned on past 'expansion' months, which is the label stage 1 is moving away from, and it carries no valuation information. Its 0.72 credibility weight mostly restates the strong post-1990 growth record. US Growth is the longest-duration equity sleeve, and its risk runs through the discount-rate channel. Restrictive real policy with inflation that will not come down is the setting in which that duration costs the most, and a 20-35% recession probability adds a tail that expansion-conditioned history does not price. I therefore give regime_adjusted only 5%, take the late-cycle tilt through the valuation methods, and keep a 30% Black-Litterman anchor because it is the regime-neutral equilibrium.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -6.23% | 19.46% | -0.43 | -0.67 | -12.8% | -6.1% | 33% |
| 3y (36m) | 15.76% | 16.40% | 0.72 | 1.21 | -12.8% | -8.4% | 61% |
| 5y (60m) | 8.85% | 19.45% | 0.34 | 0.51 | -30.7% | -12.2% | 57% |
| 10y (120m) | 16.58% | 18.05% | 0.81 | 1.30 | -30.7% | -12.2% | 66% |
| since_1990 (443m) | 10.87% | 16.88% | 0.54 | 0.80 | -61.9% | -17.8% | 61% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| us_large_cap | +0.94 | cash | -0.01 |
| us_small_cap | +0.76 | short_treasuries | +0.10 |
| us_value | +0.72 | gold | +0.15 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> Valuation is the deciding input for this sleeve (Key consideration 1). IWF's trailing earnings yield of 4.13% sits below the 4.28% T-bill. This is exactly the case Key consideration 4 describes: measured against cash, the implied equity premium is roughly zero before the inflation and variance terms are added. The CAPE-style build (8.06%) and the inverse-Gordon build (8.03%) agree closely, and both form the floor of the range. That agreement is information, not an outlier, so together they get 60% weight, matching the paper's split for this asset. One caveat runs the other way: inverse_gordon sets valuation change to 0% because the sleeve has no long valuation history. It assumes multiples hold steady at a starting point that is plausibly the richest in the universe. If anything it overstates the return, and a derating term would push it lower. The contract floor of 8.03% stops the estimate going below the valuation candidates. That floor is the main reason my markdown is not larger than it is.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0064 | -0.351 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0545 | -0.560 | price against its 10-month moving average |
| mean_reversion | +0.4813 | -0.177 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0064 | -0.111 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> Signals lean against the backward-looking candidates. Trend is -0.56 (price below its 10-month average), 12-1 momentum is -0.35, relative momentum is -0.11 and mean reversion is -0.18 after a strong 3-year run. The trailing year returned -6.2% with a -12.8% drawdown. The macro alignment signals are close to zero, and the only positive score is regime_fit (+0.27), which again depends on the expansion label. The composite of -0.12 supports the valuation methods and gives no reason to lean toward historical_erp (13.33%) or regime_adjusted (13.94%). Each gets a token 5%, which keeps the long-run growth premium in view without letting it drive the estimate. No fund-flow or positioning view is claimed, because the pipeline does not source one.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0069 | +0.269 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0784 | -0.006 | correlation with the growth score (-0.08) times its level today (+0.07) |
| inflation_alignment | +0.1523 | -0.026 | correlation with the inflation score (+0.15) times its level today (-0.17) |
| monetary_policy_alignment | +0.0704 | -0.022 | correlation with the monetary_policy score (+0.07) times its level today (-0.32) |
| financial_conditions_alignment | +0.2844 | -0.006 | correlation with the financial_conditions score (+0.28) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (16.95%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 13.33% | 0.50 | 5% | +9.05% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 13.94% | 0.40 | 5% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +9.86% a year (all months +9.15%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 8.79% | 0.40 | 30% | Equilibrium excess return +4.51% at a 7.2% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 8.03% | 0.42 | 30% | 0.73% dividends +1.27% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.44% variance add-back (net payout from WRDS 2025-12, rolled forward by IWF's price change; no long valuation history, drift 0). |
| `implied_erp_cape` | 8.06% | 0.35 | 30% | 4.13% real earnings yield (IWF trailing earnings yield) + 2.5% expected inflation + 1.44% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.60% | 0.42 | — | Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%. |

## 10. The judgment

Selection: **custom blend** — `implied_erp_cape` 30%, `inverse_gordon` 30%, `bl_equilibrium` 30%, `historical_erp` 5%, `regime_adjusted` 5%. Final estimate 8.83%, inside the hard [8.03, 13.94] range Exhibit 4 requires.

> Custom blend: 30% implied ERP/CAPE, 30% inverse Gordon, 30% Black-Litterman, 5% historical ERP and 5% regime-adjusted, giving 8.83%. That is 1.77pp below the 10.60% auto-blend, close to the paper's -2.0pp, the largest markdown in the universe. It is the deepest cut available here, because the range floor is 8.03% and the estimate cannot go much further down. The candidate spread is moderate (5.92pp) rather than wide, because both valuation builds already sit near 8%. Further reasons I kept the auto-blend's heavy 43% on the two historical methods off the estimate: 1990-2026 was a period of rerating, falling rates and mega-cap tech dominance, all of which flatter a backward-looking premium for growth. Concentration is extreme, with the top ten names able to exceed half the index, so effective breadth is low and the realised volatility of 16.95% may understate the idiosyncratic tail. US Growth also correlates above 0.9 with US Large Cap. It is a duration-heavy, valuation-stretched tilt on large cap, not a separate diversifier. Its expected return should sit below US Large Cap's judged CMA so that portfolio construction does not reward the overlap. Confidence is low: the regime call is weak, the Gordon build omits a derating term, the earnings yield is a trailing ETF proxy rather than a CAPE, and there is no survey consensus. The IPS is ratified, so this CMA operates under governing policy.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 8.03% | the most pessimistic available candidate is `inverse_gordon` at 8.03%, -0.80pp against the judged estimate. 0.73% dividends +1.27% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 1.44% variance add-back (net payout from WRDS 2025-12, rolled forward by IWF's price change; no long valuation history, drift 0). |
| **base** | 8.83% | The judge's estimate, 8.83%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 13.94% | the most optimistic available candidate is `regime_adjusted` at 13.94%, +5.11pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +9.86% a year (all months +9.15%); credibility weight 0.72, plus 4.28% T-bill. |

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
- `IWF` (etf): 2000-06-30 to 2026-11-30, 318 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
