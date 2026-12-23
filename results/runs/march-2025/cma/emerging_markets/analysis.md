# Emerging Markets — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 9.75%** over 3 years, nominal, against expected volatility of 22.30%. Judge confidence **medium**, selection by **custom blend** (`historical_erp` 20%, `regime_adjusted` 30%, `bl_equilibrium` 25%, `inverse_gordon` 15%, `implied_erp_cape` 10%). The 6 available candidates span 9.01%–11.43% (2.42pp), described as **tight** dispersion.

## 2. The asset class

**Emerging Markets** (equity), tracked by `EEM` against MSCI Emerging Markets.

- **Macro sensitivity:** Growth (+), Rates (-), Inflation (-), Dollar (--)
- **Primary valuation lens:** CAPE, which is the cheapest in the universe and has been for years
- **Return history from** 1989-07-31 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> Stage 1 calls late-cycle with stagflationary risk, but only at low confidence (0.35). Exhibit 4 says late-cycle should tilt toward regime-adjusted and valuation methods, so regime_adjusted gets the largest weight (0.30). Its forward-looking construction matters here: across 111 past late-cycle months, EM excess returns over the following three years averaged 4.31%, against 5.72% unconditionally. That fits EM's profile of Rates (-), Inflation (-) and Dollar (--). Late-cycle tightening and sticky inflation tend to keep the dollar firm and global liquidity tight, which squeezes local funding and multiples together. Because the regime call is weak and recession probability is only 20-35%, I do not go all the way to the 9.01% floor. Black-Litterman (0.25) provides a second anchor that is independent of the regime and also sits near the low end. This is unhedged equity, so I import no carry or local-rate reasoning from usd_em_debt.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 10.63% | 8.68% | 0.65 | 1.11 | -7.3% | -3.1% | 67% |
| 3y (36m) | -0.15% | 17.87% | -0.16 | -0.23 | -26.2% | -11.5% | 47% |
| 5y (60m) | 3.53% | 18.05% | 0.14 | 0.20 | -36.5% | -15.8% | 55% |
| 10y (120m) | 2.84% | 17.17% | 0.14 | 0.21 | -36.5% | -15.8% | 52% |
| since_1990 (422m) | 6.99% | 21.90% | 0.30 | 0.43 | -60.4% | -26.1% | 55% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| intl_developed | +0.81 | cash | +0.00 |
| intl_corporates | +0.75 | short_treasuries | +0.17 |
| usd_em_debt | +0.74 | intermediate_treasuries | +0.17 |

## 6. Valuation and fundamentals

_No valuation signal was emitted for this asset._

The judge's valuation assessment:

> EM is the cheapest equity class in the universe, and Exhibit 4 would normally tilt toward valuation methods on that basis. Key consideration 4 argues against reading the cheapness as mispricing. Much of the discount compensates for governance, state ownership, capital controls and China policy risk, and that discount has persisted for years. The paper's judge accordingly marked EM down only about -0.2%. I have no argument for why the discount should close within 3 years, so the valuation-heavy implied_erp_cape (11.43%) gets only 0.10, for three reasons. First, it uses a one-year aggregate WRDS earnings yield rather than a true CAPE, so it is exposed to the semiconductor earnings cycle in Taiwan and Korea at a cyclical point. Second, the aggregate weights China A-shares at full market cap, unlike MSCI EM. Third, it assumes earnings convert fully to shareholder returns, which dilution in EM has historically prevented. inverse_gordon (9.83%) gets a modest 0.15. It uses dividends only with net buybacks set to zero, so it ignores dilution; it applies US SPF growth; and it carries no valuation-reversion term. Its confidence is low, but it is a cash-flow cross-check.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0934 | +0.041 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0144 | -0.065 | price against its 10-month moving average |
| mean_reversion | +0.0409 | +0.325 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0934 | +0.333 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> Signals are close to neutral, with a composite of +0.05. Two technical readings are mildly positive: mean reversion (+0.33) after a poor 36-month run of -0.15% a year, and relative momentum (+0.33). The macro alignments are all near zero, and regime_fit is -0.10, consistent with late-cycle underperformance. Trend is slightly negative (-0.07). Nothing in the signals argues for leaning to the top of the range, so the estimate stays modestly below the auto-blend. The positive technical readings and the 1-year recovery (+10.6%) are reasons not to cut to the regime-adjusted floor. The dollar and global liquidity are the dominant short-run drivers, and the signal set does not score them directly. That is a source of uncertainty in both directions.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0031 | -0.097 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | -0.0823 | +0.000 | correlation with the growth score (-0.08) times its level today (-0.00) |
| inflation_alignment | +0.1449 | -0.033 | correlation with the inflation score (+0.14) times its level today (-0.23) |
| monetary_policy_alignment | +0.0293 | -0.006 | correlation with the monetary_policy score (+0.03) times its level today (-0.21) |
| financial_conditions_alignment | +0.2707 | +0.042 | correlation with the financial_conditions score (+0.27) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (22.30%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 10.72% | 0.50 | 20% | +6.52% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 9.01% | 0.40 | 30% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +4.31% a year (all months +5.72%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 9.14% | 0.40 | 25% | Equilibrium excess return +4.94% at a 1.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | 9.83% | 0.29 | 15% | 2.94% dividends +0.00% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 2.49% variance add-back (dividends from WRDS 2025-02; no buyback data; no long valuation history, drift 0). |
| `implied_erp_cape` | 11.43% | 0.35 | 10% | 6.64% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 2.49% variance add-back. |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | — | — | — | unavailable: not applicable to equity |
| `auto_blend` | 10.04% | 0.40 | — | Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%. |

## 10. The judgment

Selection: **custom blend** — `historical_erp` 20%, `regime_adjusted` 30%, `bl_equilibrium` 25%, `inverse_gordon` 15%, `implied_erp_cape` 10%. Final estimate 9.75%, inside the hard [9.01, 11.43] range Exhibit 4 requires.

> Final estimate: 9.75% (custom blend, within the 9.01-11.43 range). Dispersion is tight at 2.42pp, so the choice turns mainly on tilting within a narrow band. The result sits about 0.3pp below the confidence-weighted auto-blend of 10.04%, consistent with the paper's small markdown for EM.

Why the tilt is downward:
- The late-cycle regime favours regime_adjusted and BL, both near 9.0-9.1%.
- historical_erp (10.72%, weight 0.20) is backward-looking and leans on the 2000s EM boom. Realised returns over the last 10 years were only 2.84% a year, so I under-weight it relative to its confidence.
- implied_erp_cape is cut to 0.10 because the cheapness reflects persistent governance, state-ownership and capital-controls discounts that I do not expect to close in 3 years. Its earnings input is also cyclical and China-A-share-weighted.

Risk context:
- At 22.3% volatility, the highest in the universe, the estimate implies a Sharpe of about 0.25 over the 4.20% T-bill. That is in line with EM's long-run realised Sharpe of about 0.30, so it is not presented as an attractive risk-adjusted bet.
- Risk-based construction methods will size EM small regardless.
- The position is essentially China policy plus the semiconductor cycle, with the dollar as the swing factor.

Confidence is medium. The tight dispersion supports the level, but the regime call is low-confidence and the valuation inputs are proxies. The governing IPS is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 9.01% | the most pessimistic available candidate is `regime_adjusted` at 9.01%, -0.74pp against the judged estimate. After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +4.31% a year (all months +5.72%); credibility weight 0.65, plus 4.20% T-bill. |
| **base** | 9.75% | The judge's estimate, 9.75%, by custom blend across 6 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 11.43% | the most optimistic available candidate is `implied_erp_cape` at 11.43%, +1.68pp against the judged estimate. 6.64% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 2.49% variance add-back. |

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
- `EEM` (etf): 2003-05-31 to 2025-02-28, 262 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
