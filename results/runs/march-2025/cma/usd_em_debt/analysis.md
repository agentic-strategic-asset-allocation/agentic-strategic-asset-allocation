# USD Emerging Market Debt — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 6.73%** over 3 years, nominal, against expected volatility of 14.27%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 50%, `bl_equilibrium` 35%, `regime_adjusted` 15%). The 5 available candidates span 5.77%–10.78% (5.01pp), described as **moderate** dispersion.

## 2. The asset class

**USD Emerging Market Debt** (fixed income), tracked by `EMB` against J.P. Morgan EMBI Global Core.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (-)
- **Primary valuation lens:** the yield level (`DGS10`) and an EM corporate spread (`BAMLEMCBPIEY`)
- **Return history from** 1993-06-30 to 2025-02-28

## 3. Macro view

**Late-cycle** — late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty. Confidence low (0.35); recession probability 20–35%. Dimension scores: growth -0.001 · inflation -0.226 · monetary_policy -0.205 · financial_conditions +0.155.

The judge's reading of what that implies for this asset:

> The macro view is late-cycle with stagflationary risk, at low confidence (0.35) and a 20-35% recession probability. For EM sovereigns this cuts both ways, so it calls for caution rather than a directional tilt. Sticky inflation and a hawkish-leaning Fed keep the US-rate leg (duration near 7 years) exposed. A growth stumble or a dollar spike would widen spreads, because it tightens issuer funding even though the bonds are dollar-denominated. That is the indirect dollar channel in consideration 1. Exhibit 4 tilts late-cycle toward valuation methods and regime-adjusted ones. Here the valuation anchor is the starting yield, so yield_building_block takes the largest weight. regime_adjusted is kept at only 15% because it has just 111 late-cycle months, all post-1993 and dominated by the 1990s spread-compression era (consideration 4). Its 5.27% conditional premium sits below the 6.50% unconditional premium, which confirms late cycle has been a weaker-than-average entry point for this asset. The regime_fit signal of -0.04 agrees.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | 10.10% | 7.12% | 0.71 | 1.05 | -2.9% | -2.4% | 67% |
| 3y (36m) | 2.63% | 11.96% | -0.07 | -0.11 | -17.9% | -6.7% | 53% |
| 5y (60m) | 0.34% | 13.01% | -0.10 | -0.14 | -26.7% | -15.0% | 55% |
| 10y (120m) | 2.77% | 10.10% | 0.14 | 0.19 | -26.7% | -15.0% | 59% |
| since_1990 (381m) | 8.19% | 14.29% | 0.46 | 0.61 | -39.6% | -35.9% | 67% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| ig_corporates | +0.86 | cash | +0.07 |
| intl_corporates | +0.84 | commodities | +0.31 |
| hy_corporates | +0.83 | short_treasuries | +0.35 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.2700 | +0.545 | DGS10: starting yield against its own history: the dominant predictor of bond return |

The judge's valuation assessment:

> The starting-yield candidate (5.75% yield, less a 1.00% loss, plus a 1.02% variance add-back) relies on BAMLEMCBPIEY. That is an EM corporate yield, a proxy for EMB's sovereign book. EMBI sovereign yields have generally run above the EM corporate index, because the corporate index is weighted to higher-rated issuers. So 5.77% likely understates carry, which is why I do not take it as a single method. The 1.00% expected credit loss is a corporate-style default-times-recovery haircut. Consideration 2 says this transfers poorly to sovereigns, whose losses come through negotiated restructurings. I treat it as a rough allowance rather than a precise figure, and I do not deduct any further loss on top of the spread. Splitting the legs (consideration 3): the rate leg is a 10-year Treasury near 4.2%, high against its own post-2008 history, hence the +0.54 yield_level signal. The spread leg provides the remainder of the carry. historical_erp (10.78%) captures 1993-2000s spread compression from Brady-era levels, which cannot repeat from today's spreads. The 10-year realised return is only 2.77%, so I give it zero weight.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | +0.0776 | +0.130 | 11-month return skipping the last 1, vs. its own history |
| trend | +0.0359 | +0.152 | price against its 10-month moving average |
| mean_reversion | +0.0985 | +0.263 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | +0.0776 | +0.111 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The composite of +0.27 is mildly supportive and leans on two things. The first is a high DGS10 starting yield, which bears on the rate leg only. The second is technicals: mean reversion is +0.26 after a weak 3-year run, and trend and momentum are modestly positive after a 10.1% trailing year. The macro alignment signals are all near zero. The spread signal in the signal layer is proxied by the US IG OAS, not an EM series (consideration 5), so the signals give no independent read on EM sovereign spreads. The CMA's yield input did use the EM corporate series. I let the signals support a blend above the raw yield candidate but not toward the historical figures. Fund-flow and positioning data are not available, and I make no claim about them.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | -0.0008 | -0.039 | mean return in 146 past 'late_cycle' months vs. its unconditional mean |
| growth_alignment | +0.0114 | -0.000 | correlation with the growth score (+0.01) times its level today (-0.00) |
| inflation_alignment | +0.1463 | -0.033 | correlation with the inflation score (+0.15) times its level today (-0.23) |
| monetary_policy_alignment | -0.0533 | +0.011 | correlation with the monetary_policy score (-0.05) times its level today (-0.21) |
| financial_conditions_alignment | +0.2684 | +0.042 | correlation with the financial_conditions score (+0.27) times its level today (+0.15) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (14.27%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 10.78% | 0.30 | — | +6.58% mean excess return over T-bills across 381 months since 1993-06, plus the 4.20% T-bill yield. |
| `regime_adjusted` | 9.90% | 0.25 | 15% | After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.27% a year (all months +6.50%); credibility weight 0.65, plus 4.20% T-bill. |
| `bl_equilibrium` | 6.75% | 0.40 | 35% | Equilibrium excess return +2.55% at a 1.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 5.77% | 0.56 | 50% | 5.75% starting yield - 1.00% expected credit loss + 1.02% variance add-back (mean of BAMLEMCBPIEY; proxy yield). |
| `auto_blend` | 7.71% | 0.41 | — | Confidence-weighted average of 4 methods: historical_erp 20%, regime_adjusted 17%, bl_equilibrium 26%, yield_building_block 37%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 50%, `bl_equilibrium` 35%, `regime_adjusted` 15%. Final estimate 6.73%, inside the hard [5.77, 10.78] range Exhibit 4 requires.

> The blend is yield_building_block 50%, bl_equilibrium 35% and regime_adjusted 15%, giving 6.73%, inside the [5.77, 10.78] range. The starting yield is the strongest single guide for a roughly 7-year-duration bond over a 3-year horizon, so it anchors the estimate. Taken alone it is biased low, for two reasons: it uses an EM corporate proxy rather than sovereign yields, and it subtracts a corporate-style 1% credit loss that fits poorly with sovereign restructuring dynamics. BL equilibrium (6.75%) is an independent, structure-based cross-check that sits just above the yield figure, and it receives the second-largest weight. regime_adjusted gets a small weight to reflect late-cycle conditional evidence, but its history is thin and comes from an earlier era. historical_erp is excluded because its premium reflects one-off spread compression since 1993. The result sits about 1pp below the auto-blend (7.71%), which gave the backward-looking methods 37% between them. Risks are two-sided and arrive through both the Treasury leg and spread widening tied to a strong dollar. Confidence is medium. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 5.77% | the most pessimistic available candidate is `yield_building_block` at 5.77%, -0.96pp against the judged estimate. 5.75% starting yield - 1.00% expected credit loss + 1.02% variance add-back (mean of BAMLEMCBPIEY; proxy yield). |
| **base** | 6.73% | The judge's estimate, 6.73%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 10.78% | the most optimistic available candidate is `historical_erp` at 10.78%, +4.05pp against the judged estimate. +6.58% mean excess return over T-bills across 381 months since 1993-06, plus the 4.20% T-bill yield. |

## 12. Key risks and what would invalidate the view

From this asset's own description file — the asset-class-specific instructions of Exhibit 3, which the judge was given before deciding:

1. **Dollar-denominated, so no direct currency translation - but strong indirect dollar sensitivity.** A strong dollar tightens the funding conditions of the issuers themselves, so the credit risk rises exactly when the currency would have hurt a local-currency index. The exposure is real; it just arrives through spreads rather than through FX.
2. **Sovereign credit is a political event, not a statistical one.** Defaults are negotiated restructurings with recoveries set by bargaining, so a default-rate-times-recovery calculation borrowed from corporate credit transfers poorly.
3. **It carries both US rate risk and spread risk.** Duration near seven years, so a Treasury selloff hits it alongside any spread widening. Separate the two legs in your rationale.
4. **The shortest history in the universe.** June 1993, which is 1993 onward only - no pre-Brady-era data, and the regime-conditional and backtest evidence for this asset is correspondingly thinner than for the Treasury sleeves. Weight the regime-adjusted method accordingly.
5. **Our spread signal is proxied.** FRED's EM corporate OAS has only a few years of history, so `config/signals.yaml` substitutes the US IG spread for the signal layer. The CMA methods use the EM series where it reaches; say which you relied on.

The `cma` contract carries no free-text notes field, so anything the judge wanted to flag beyond these appears in section 10's rationale.

## 13. Provenance and limitations

Return history is spliced from the longest-lived proxies backwards from the ETF (decision 3):

- `FNMIX` (active_fund): 1993-06-30 to 2007-12-31, 175 months
- `EMB` (etf): 2008-01-31 to 2025-02-28, 206 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
