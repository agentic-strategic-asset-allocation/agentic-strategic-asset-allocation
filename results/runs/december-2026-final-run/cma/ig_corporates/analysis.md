# Investment-Grade Corporates — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 5.98%** over 3 years, nominal, against expected volatility of 7.13%. Judge confidence **medium_high**, selection by **custom blend** (`yield_building_block` 90%, `bl_equilibrium` 10%). The 5 available candidates span 5.25%–7.00% (1.75pp), described as **tight** dispersion.

## 2. The asset class

**Investment-Grade Corporates** (fixed income), tracked by `LQD` against iBoxx USD Liquid Investment Grade.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (0)
- **Primary valuation lens:** the yield level (`BAA`) and the credit spread (`BAMLC0A0CM`)
- **Return history from** 1980-01-31 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls the regime borderline late-cycle at low confidence (0.32): sticky inflation, restrictive real policy, flat growth and a 20-35% recession probability. The return comes through two legs. The Treasury leg, at roughly eight years of duration, gains if restrictive policy eases into a slowdown. The spread leg loses if late-cycle stress widens spreads and accelerates downgrades. Over three years these partly offset, so the regime does not justify a big move away from the starting yield. It does argue for a small haircut for downgrade and mark-to-market risk that a 0.10% loss assumption leaves out. Regime_adjusted (6.90%) is conditioned on past 'expansion' months, a label the macro agent explicitly doubts. It was also earned during the 1990-2026 secular fall in yields. I give it zero weight.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -2.61% | 5.73% | -1.08 | -1.19 | -6.0% | -3.4% | 67% |
| 3y (36m) | 3.84% | 6.50% | -0.05 | -0.07 | -6.0% | -3.4% | 67% |
| 5y (60m) | -0.84% | 9.85% | -0.44 | -0.57 | -21.9% | -6.7% | 55% |
| 10y (120m) | 2.44% | 8.27% | 0.03 | 0.05 | -23.3% | -6.7% | 59% |
| since_1990 (443m) | 5.35% | 6.91% | 0.39 | 0.60 | -23.3% | -10.7% | 64% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| usd_em_debt | +0.86 | commodities | +0.04 |
| intl_corporates | +0.83 | cash | +0.06 |
| intl_sovereigns | +0.81 | gold | +0.35 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +6.5100 | +0.476 | BAA: starting yield against its own history: the dominant predictor of bond return |
| credit_spread | +1.0300 | +0.672 | BAMLC0A0CM: credit spread against its own history: wide compensates more |

The judge's valuation assessment:

> Both valuation signals are positive. The BAMLC0A0CM spread scores +0.67, wide against its own history, and the BAA yield level scores +0.48, high against history. A 5.91% starting yield against a 4.28% T-bill means most of the yield is the Treasury leg, with a credit kicker on top. My view is mainly about the Treasury leg: the yield locked in now is the dominant predictor of return over a horizon near duration. Spread mean reversion makes the starting point favourable rather than capped (key consideration 4). Even so, I do not add a spread-tightening gain on top of the yield, for two reasons. The index's BBB share is now about half (key consideration 3), so 'wide against history' partly reflects lower quality rather than cheapness. And a late-cycle backdrop makes further widening as plausible as compression. Expected credit loss is small for IG (key consideration 2) and is netted only once, inside the building block.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0258 | -0.435 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0103 | -0.343 | price against its 10-month moving average |
| mean_reversion | +0.1195 | +0.042 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0258 | -0.556 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The signal composite is mildly positive (+0.10) but split. Valuation is clearly bullish (spread +0.67, yield +0.48), while the technicals are bearish: 12-1 momentum -0.44, relative momentum -0.56 and trend -0.34. These reflect a -2.6% trailing year as yields rose. The macro alignment signals are close to zero. Over a 3-year horizon I let valuation dominate, which confirms the yield-based anchor rather than the higher historical figures. The weak momentum and late-cycle risk are hedged with a modest tilt toward the lower bl_equilibrium figure rather than ignored. No flow or positioning view is claimed, since none can be sourced.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0006 | +0.058 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0522 | -0.004 | correlation with the growth score (-0.05) times its level today (+0.07) |
| inflation_alignment | +0.2027 | -0.035 | correlation with the inflation score (+0.20) times its level today (-0.17) |
| monetary_policy_alignment | +0.0003 | -0.000 | correlation with the monetary_policy score (+0.00) times its level today (-0.32) |
| financial_conditions_alignment | +0.1608 | -0.003 | correlation with the financial_conditions score (+0.16) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (7.13%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 7.00% | 0.30 | — | +2.72% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 6.90% | 0.25 | — | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +2.58% a year (all months +2.73%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 5.25% | 0.40 | 10% | Equilibrium excess return +0.97% at a 2.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 6.06% | 0.80 | 90% | 5.91% starting yield - 0.10% expected credit loss + 0.25% variance add-back (mean of BAMLC0A0CMEY). |
| `auto_blend` | 6.16% | 0.54 | — | Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 90%, `bl_equilibrium` 10%. Final estimate 5.98%, inside the hard [5.25, 7.00] range Exhibit 4 requires.

> Dispersion is tight (5.25-7.00%), and yield_building_block (6.06%, confidence 0.80) is structurally the right anchor for an eight-year-duration bond over a 3-year horizon. I weight it 90%. The other 10% goes to bl_equilibrium (5.25%) as a deliberate small haircut. It covers downgrade migration in a BBB-heavy index, possible late-cycle spread widening, and the mark-to-market risk at a horizon shorter than duration. I am aware that BL is a CAPM/ETF-weight construct and do not lean on it beyond this hedge. historical_erp (7.00%) and regime_adjusted (6.90%) get zero weight. Both were earned over a secular decline in yields, on a higher-quality index (key consideration 3), and regime_adjusted is conditioned on an expansion label the macro view disputes. The auto-blend (6.16%) gives those two 31% combined, which overstates the forward return. Result: 0.9 x 6.06 + 0.1 x 5.25 = 5.98%, within range, about 1.7pp over T-bills, against 7.13% volatility. Portfolio construction should note key consideration 5: with a 0.58 correlation to US large cap that rises in stress, this is not a Treasury substitute for equity hedging. Governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.25% | the most pessimistic available candidate is `bl_equilibrium` at 5.25%, -0.73pp against the judged estimate. Equilibrium excess return +0.97% at a 2.1% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| **base** | 5.98% | The judge's estimate, 5.98%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 7.00% | the most optimistic available candidate is `historical_erp` at 7.00%, +1.02pp against the judged estimate. +2.72% mean excess return over T-bills across 443 months since 1990-01, plus the 4.28% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Mostly a duration position with a credit kicker.** Duration around eight years, so Treasury yield moves drive more of the return than spread moves do. Decompose the estimate into the Treasury leg and the spread leg, and say which one your view is actually about.
2. **Expected return is the yield minus expected losses, and for IG those losses are small.** Investment-grade default rates are low enough that the spread is mostly compensation for illiquidity and mark-to-market risk rather than for credit loss. That makes the yield a better starting point here than it is for high yield.
3. **The index's credit quality has drifted down.** BBB-rated issuance has grown to roughly half of the investment-grade market, so today's index is lower quality than the one the long history was earned on. A historical-spread average therefore flatters it.
4. **Spreads are mean-reverting, which makes the starting point asymmetric.** Tight spreads cap the upside and leave the downside intact; wide spreads are where the forward return is. The credit-spread signal in `config/signals.yaml` scores wide as bullish for this reason.
5. **The diversification fails when it is needed.** Correlation with equities rises in stress - 0.58 with US large cap on our matrix, and higher in the worst months - so this is not a Treasury substitute for the purpose of hedging an equity drawdown.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `crsp_fund:ACCBX` (active_fund): 1980-01-31 to 2002-07-31, 271 months
- `LQD` (etf): 2002-08-31 to 2026-11-30, 292 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
