# Cash — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 3.83%** over 3 years, nominal, against expected volatility of 0.62%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 65%, `survey_consensus` 35%). The 6 available candidates span 3.00%–4.28% (1.28pp), described as **tight** dispersion.

## 2. The asset class

**Cash** (cash), tracked by `BIL` against Bloomberg 1-3 Month US Treasury Bill.

- **Macro sensitivity:** Growth (0), Rates (+), Inflation (0), Dollar (0)
- **Primary valuation lens:** the policy path: `DTB3`, `DGS1MO` and `DFF`
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> For cash the regime matters only through the policy-rate path. Stage 1 calls a borderline late cycle at low confidence (0.32), with restrictive real policy (monetary_policy -0.32), sticky inflation, flat rather than falling growth, and a 20-35% recession probability. A late cycle with restrictive real rates usually ends with the policy rate drifting down over a 3-year window. A recession tail would speed that up. Sticky inflation slows it, and the realised 1y bill return of 3.68%, below today's 4.28% DTB3, suggests yields have not recently been falling. The right expectation is therefore a gradual glide below the spot yield, not a quick reset to the long-run level. The regime_adjusted candidate adds no information here: it conditions on 'expansion' labels and lands at spot minus 0.10pp, a rounding difference on the T-bill.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 3.68% | 0.10% | -1.09 | -1.29 | 0.0% | 0.3% | 100% |
| 3y (36m) | 4.37% | 0.20% | -0.37 | -0.49 | 0.0% | 0.3% | 100% |
| 5y (60m) | 3.80% | 0.46% | -1.21 | -1.27 | -0.0% | -0.0% | 93% |
| 10y (120m) | 2.36% | 0.55% | -1.37 | -1.46 | -0.2% | -0.0% | 82% |
| since_1990 (443m) | 2.67% | 0.65% | -0.75 | -0.96 | -0.4% | -0.2% | 79% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| short_treasuries | +0.35 | commodities | -0.16 |
| gold | +0.13 | us_small_cap | -0.05 |
| intermediate_treasuries | +0.10 | reits | -0.04 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.2800 | +0.621 | DTB3: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> Cash has no valuation in the equity sense. Its lens is the policy path (DTB3, DGS1MO, DFF). The 4.28% starting bill yield is high against its own post-1990 history (yield_level +0.62), so it sits well above the 3.00% SPF ten-year bill consensus. That gap is the whole dispersion, and it comes from horizon, not from a data error. The survey is a 10-year average and the bill is a 3-month spot rate. A 3-year CMA has to average the expected overnight path, which starts at 4.28% and drifts toward a long-run level near 3%. I put 65% weight on the starting yield and 35% on the survey anchor. Over three years the early, higher-rate years dominate the average, so the estimate sits much closer to spot than to the long-run anchor. I excluded historical_erp, regime_adjusted and bl_equilibrium. Each is the same 4.28% T-bill plus an excess return of roughly zero, because cash has no premium over itself. Weighting them would count the spot yield three more times and call it diversification, which is what pushes the auto-blend (3.97%) toward spot. No credit loss applies to T-bills.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0332 | +0.501 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0138 | +0.517 | price against its 10-month moving average |
| mean_reversion | +0.1286 | -0.707 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0332 | +0.222 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The positive composite (+0.30) comes mostly from yield_level (+0.62), trend (+0.52) and momentum (+0.50). For cash these just say that bill yields are high and have accrued steadily, which confirms a starting point near 4.28%. They say little about where the rate goes next. The most informative signal for the path is monetary_policy_alignment (+0.20). Cash returns rise with rates, and today's restrictive stance currently supports carry, but restrictive policy is also what precedes easing. Mean_reversion (-0.71) says the 3-year accrual is stretched against history, consistent with some downward drift in the path. Regime_fit (-0.27) reflects lower bill returns in past expansion months. On balance the signals support a near-spot start with a modest decline, which the 65/35 blend expresses. No flow or positioning data is available, and none is claimed.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0003 | -0.275 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.3935 | -0.028 | correlation with the growth score (-0.39) times its level today (+0.07) |
| inflation_alignment | -0.2135 | +0.037 | correlation with the inflation score (-0.21) times its level today (-0.17) |
| monetary_policy_alignment | -0.6383 | +0.204 | correlation with the monetary_policy score (-0.64) times its level today (-0.32) |
| financial_conditions_alignment | +0.1603 | -0.003 | correlation with the financial_conditions score (+0.16) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (0.62%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 4.18% | 0.30 | — | -0.10% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 4.18% | 0.25 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged -0.10% a year (all months -0.09%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 4.28% | 0.40 | — | Equilibrium excess return +0.00% at a 3.3% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to cash |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to cash |
| `survey_consensus` | 3.00% | 0.50 | 35% | SPF median BILL10 3.00% a year over 10 years + 0.00% variance add-back. |
| `yield_building_block` | 4.28% | 0.80 | 65% | 4.28% starting yield - 0.00% expected credit loss + 0.00% variance add-back (mean of DTB3). |
| `auto_blend` | 3.97% | 0.53 | — | Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 65%, `survey_consensus` 35%. Final estimate 3.83%, inside the hard [3.00, 4.28] range Exhibit 4 requires.

> Final estimate: 3.83%, a 0.65/0.35 blend of yield_building_block (4.28%) and survey_consensus (3.00%), inside the 3.00-4.28% range. The figure is meant as the expected average overnight rate over 3 years, per key consideration 2. Quoting the 4.28% spot yield would ignore a restrictive-policy, late-cycle setting in which easing is more likely than not over the horizon. Using the 3.00% survey would apply a 10-year average to a 3-year horizon. I dropped the three T-bill-plus-zero candidates because they are not independent evidence. The result sits slightly below the 3.97% auto-blend, which overweights spot through those duplicates. This is the most consequential CMA in the universe (consideration 1): decision 38 makes it the Sharpe-ratio risk-free rate for all 18 assets, so 3.83% rather than 4.28% raises every risky asset's implied excess return by about 0.45pp. Getting the path right matters more here than for any single risky asset. Cash's 0.62% volatility is the universe floor (consideration 3), so variance-minimising PC methods will gravitate to it unless the IPS sets asset-class bounds. That is a portfolio-construction issue, not something this CMA should distort. At 3.83% nominal, cash cannot meet the CPI + 3% objective under any ordinary inflation path (consideration 4). Its case rests on liquidity and optionality as the funding account (consideration 5), not return. Confidence is medium, not high. The start is mechanical, but the 3-year path depends on a policy call made under a low-confidence regime classification. The governing IPS is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 3.00% | the most pessimistic available candidate is `survey_consensus` at 3.00%, -0.83pp against the judged estimate. SPF median BILL10 3.00% a year over 10 years + 0.00% variance add-back. |
| **base** | 3.83% | The judge's estimate, 3.83%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 4.28% | the most optimistic available candidate is `bl_equilibrium` at 4.28%, +0.45pp against the judged estimate. Equilibrium excess return +0.00% at a 3.3% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **This asset's CMA *is* the risk-free rate the whole pipeline uses.** Decision 38 sets the Sharpe-ratio denominator's risk-free rate to this asset's own judged CMA, because cash is the risk-free asset of this universe. Two different numbers for one thing gave cash a negative Sharpe and made every return-optimised method treat it as strictly dominated. Your estimate therefore reprices the risk-adjusted ranking of all eighteen assets - the most consequential CMA in the set, and the one least likely to look that way.
2. **The build-up is the expected average overnight rate, not a premium over anything.** There is no risk premium to estimate. The forward curve and the macro agent's monetary-policy score are the inputs, and the horizon matters: a 3-year CMA has to average the expected path, not quote today's bill yield.
3. **It sets the volatility floor of the universe at 0.62%,** about a thirty-sixth of emerging markets'. That is why every variance-minimising PC method converges on it when the IPS sets no asset-class floors, and why four of our candidates hold 62-92% cash. The CMA is not the cause, but your rationale is the right place to note the consequence.
4. **It fails the IPS return objective by construction.** A bill yield minus expected inflation does not clear CPI + 3% in any ordinary state, so a portfolio that holds much of it cannot meet the objective. That is a true statement about the asset, not a defect in it.
5. **It is the funding and liquidity account, not a return-seeking holding.** The honest case for cash is optionality and the ability to meet obligations without selling, neither of which appears in an expected-return number.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp:mcti[t30ret]` (index): 1980-01-31 to 2007-05-31, 329 months
- `BIL` (etf): 2007-06-30 to 2026-11-30, 234 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
