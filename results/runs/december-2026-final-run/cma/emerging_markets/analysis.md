# Emerging Markets — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.54%** over 3 years, nominal, against expected volatility of 22.14%. Judge confidence **low**, selection by **custom blend** (`historical_erp` 25%, `regime_adjusted` 20%, `bl_equilibrium` 25%, `inverse_gordon` 30%). The 6 available candidates span 7.83%–27.68% (19.85pp), described as **wide** dispersion.

## 2. The asset class

**Emerging Markets** (equity), tracked by `EEM` against MSCI Emerging Markets.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** CAPE, which is the cheapest in the universe and has been for years
- **Return history from** 1989-07-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32), while the rule-based prior is still expansion. Growth is flat, inflation is sticky and real policy is restrictive. Exhibit 4 tilts a late cycle toward regime-adjusted and valuation methods. Here regime_adjusted (7.83%) is conditioned on expansion months, the rule-based label. Its forward-looking construction shows EM excess returns fading to +2.59% a year in the three years after expansion months. A restrictive-policy, late-cycle setting is usually worse for EM, because of the dollar and liquidity channel (consideration 3). So I keep it at a meaningful 20% weight as a downside anchor. I do not let it dominate: the regime call is low-confidence and the 155-month sample is thin for an asset with 22% volatility. The 20-35% recession probability argues against leaning on the long-run historical premium, so that premium gets only 25%.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 12.17% | 23.93% | 0.44 | 0.70 | -12.6% | -9.3% | 58% |
| 3y (36m) | 17.50% | 15.87% | 0.83 | 1.37 | -12.6% | -9.3% | 69% |
| 5y (60m) | 6.59% | 18.09% | 0.23 | 0.36 | -29.4% | -11.5% | 55% |
| 10y (120m) | 7.68% | 17.41% | 0.37 | 0.56 | -36.5% | -15.8% | 57% |
| since_1990 (443m) | 7.67% | 21.77% | 0.32 | 0.47 | -60.4% | -26.1% | 56% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_developed | +0.80 | cash | +0.00 |
| usd_em_debt | +0.72 | short_treasuries | +0.17 |
| intl_corporates | +0.71 | intermediate_treasuries | +0.19 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> EM is the cheapest equity market in the universe on CAPE (consideration 4), but the valuation candidate here is not usable. implied_erp_cape reports a 22.74% real earnings yield for EEM, which implies a P/E near 4.4. That is roughly a third of any plausible trailing P/E for the index, so the input is a data or proxy error (for example, an earnings field mis-scaled or polluted by one-offs), not a valuation signal. I gave it zero weight; including it would add about 3pp through the auto-blend's 18% weight. The only usable valuation-anchored candidate is inverse_gordon (9.46%), and it carries the largest weight at 30%, despite three weaknesses. It uses dividends only, with no buyback data; EM issuance dilution means zero net buybacks is, if anything, generous. It applies US SPF growth. It assumes no valuation drift, so it claims no rerating. This follows the paper's stance: the CAPE discount is treated mainly as compensation for governance, state ownership, capital-controls risk and China/Taiwan/Korea concentration (consideration 2), not as mispricing expected to close within 3 years. I see no specific catalyst to argue otherwise.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.1623 | +0.213 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0557 | -0.358 | price against its 10-month moving average |
| mean_reversion | +0.5247 | -0.469 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.1623 | +0.778 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite signal is mildly positive (+0.09) and internally split. Relative momentum is strong (+0.78) and 12-1 momentum is positive (+0.21), reflecting the strong 3-year run (17.5% annualised). Against that, price is below its 10-month trend (-0.36) and the 36-month mean-reversion signal is negative (-0.47), consistent with a stretched run that has started to roll over. The macro alignment signals are all near zero. On balance the signals neither confirm the upper candidates nor justify going to the floor, so I hedge toward the middle of the credible cluster (7.8-11.4%) rather than chasing recent performance. The 1-year volatility of 23.9% also reminds us that the recent Sharpe ratio is not representative.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0035 | +0.110 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.1157 | -0.008 | correlation with the growth score (-0.12) times its level today (+0.07) |
| inflation_alignment | +0.2048 | -0.036 | correlation with the inflation score (+0.20) times its level today (-0.17) |
| monetary_policy_alignment | +0.0912 | -0.029 | correlation with the monetary_policy score (+0.09) times its level today (-0.32) |
| financial_conditions_alignment | +0.2935 | -0.006 | correlation with the financial_conditions score (+0.29) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (22.14%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 11.35% | 0.50 | 25% | +7.07% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 7.83% | 0.40 | 20% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.59% a year (all months +6.05%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 9.21% | 0.40 | 25% | Equilibrium excess return +4.93% at a 1.7% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | 9.46% | 0.29 | 30% | 2.41% dividends +0.00% net buybacks + 2.1% real growth + 2.5% inflation +0.00% valuation change + 2.45% variance add-back (dividends from WRDS 2026-11; no buyback data; no long valuation history, drift 0). |
| `implied_erp_cape` | 27.68% | 0.35 | — | 22.74% real earnings yield (EEM trailing earnings yield) + 2.5% expected inflation + 2.45% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 12.84% | 0.40 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 25%, `regime_adjusted` 20%, `bl_equilibrium` 25%, `inverse_gordon` 30%. Final estimate 9.54%, inside the hard [7.83, 27.68] range Exhibit 4 requires.

> Final estimate: 9.54%, a custom blend of historical_erp 25%, regime_adjusted 20%, bl_equilibrium 25% and inverse_gordon 30%. implied_erp_cape is excluded because its 22.74% earnings yield is implausible and almost certainly an input error. Excluding it accounts for nearly all of the gap to the 12.84% auto-blend, and the auto-blend is inflated by that single outlier. The four retained candidates span 7.83-11.35%, which is moderate dispersion. The historical premium (11.35%) is capped at 25% for two reasons: it reflects the 1990s-2000s EM rerating and dollar weakness, and it stacks a high 4.28% T-bill on a full-sample premium. BL equilibrium (9.21%) is a reasonable neutral anchor, although the ETF-AUM market weight of 1.75% understates EM's true share. The result is an excess return over T-bills of about 5.3% at 22.1% volatility (consideration 1), a Sharpe ratio near 0.24. That is close to US large cap on a risk-adjusted basis, which fits a view that EM's cheapness is mostly risk compensation rather than free return. The estimate lies within [7.83, 27.68]. Confidence is low: the valuation input is broken, the regime call is borderline, and the dollar and China policy exposures (considerations 2 and 3) dominate the 3-year outcome. This is unhedged equity, so no carry or local-rate reasoning from usd_em_debt was used (consideration 5). The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 7.83% | the most pessimistic available candidate is `regime_adjusted` at 7.83%, -1.71pp against the judged estimate. After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.59% a year (all months +6.05%); credibility weight 0.72, plus 4.28% T-bill. |
| **base** | 9.54% | The judge's estimate, 9.54%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 27.68% | the most optimistic available candidate is `implied_erp_cape` at 27.68%, +18.14pp against the judged estimate. 22.74% real earnings yield (EEM trailing earnings yield) + 2.5% expected inflation + 2.45% variance add-back. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **The highest-volatility asset in the universe.** Around 22% annualised on our covariance matrix, against roughly 15% for US large cap. Any expected return has to be judged against that, and a risk-based PC method will give it a small weight however attractive the CMA.
2. **Three countries are most of the index.** China, Taiwan and Korea together run near 60% of weight, and Taiwan and Korea are concentrated in semiconductors. This is substantially a China policy position plus a semiconductor cycle position.
3. **The dollar and global liquidity dominate the short run.** EM equity is one of the most dollar-sensitive assets here: a strong dollar tightens local funding conditions and compresses multiples at the same time.
4. **Cheap for reasons that may not close.** Exhibit 8 puts EM at CAPE around 13, the cheapest in the universe, and yet the paper's judge marked it down only -0.2% - treating most of the discount as compensation for governance, state ownership and capital-controls risk rather than as mispricing. Reaching a very different conclusion needs an argument about why the discount should close.
5. **This is unhedged equity, not local-currency debt.** Do not import carry or local-rate reasoning from `usd_em_debt`; the two have different risk drivers despite the shared label.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `french:Emerging_5_Factors[Mkt-RF + RF]` (academic_index): 1989-07-31 to 1994-05-31, 59 months
- `VEIEX` (index_fund): 1994-06-30 to 2003-04-30, 107 months
- `EEM` (etf): 2003-05-31 to 2026-11-30, 283 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
