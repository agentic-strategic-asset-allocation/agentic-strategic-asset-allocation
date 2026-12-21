# USD Emerging Market Debt — investment case

_13-section investment case (Ang, Azimbayev & Kim 2026, Exhibit 3). Horizon 3 years, nominal. Section contents are our reconstruction; the paper names the report without listing its sections._

## 1. Recommendation

**Expected return 7.44%** over 3 years, nominal, against expected volatility of 13.96%. Judge confidence **medium**, selection by **custom blend** (`yield_building_block` 60%, `bl_equilibrium` 20%, `historical_erp` 10%, `regime_adjusted` 10%). The 5 available candidates span 6.71%–10.56% (3.84pp), described as **moderate** dispersion.

## 2. The asset class

**USD Emerging Market Debt** (fixed income), tracked by `EMB` against J.P. Morgan EMBI Global Core.

- **Macro sensitivity:** Growth (+), Rates (--), Inflation (-), Dollar (-)
- **Primary valuation lens:** the yield level (`DGS10`) and an EM corporate spread (`BAMLEMCBPIEY`)
- **Return history from** 1993-06-30 to 2026-11-30

## 3. Macro view

**Late-cycle** — borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over. Confidence low (0.32); recession probability 20–35%. Dimension scores: growth +0.071 · inflation -0.174 · monetary_policy -0.319 · financial_conditions -0.021.

The judge's reading of what that implies for this asset:

> Stage 1 calls a borderline late cycle at low confidence (0.32): restrictive real policy (monetary_policy -0.32), sticky inflation and flat growth, with a 20-35% recession probability. For a dollar sovereign index this mix bears on both legs. On the rate leg, restrictive policy with sticky inflation limits how far Treasury yields can fall, so I do not assume duration gains beyond the starting yield. On the spread leg, late cycle with a firm dollar is when EM issuers' funding conditions tighten. Late-cycle logic tilts toward the valuation-anchored method, here the starting yield, and away from backward-looking premia. The regime_adjusted candidate conditions on 'expansion', the rule-based prior, not on the late-cycle call. It also rests on 155 months from an index that only starts in 1993 (consideration 4), and much of that sample sits in the Brady-to-index-inclusion spread compression era. I therefore cap it at 10%, below its auto-blend weight of 17%.

## 4. Return and risk history

| Window | Return | Volatility | Sharpe | Sortino | Max drawdown | Worst month | Hit rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1y (12m) | -1.11% | 6.84% | -0.67 | -0.78 | -4.6% | -3.7% | 67% |
| 3y (36m) | 7.39% | 6.60% | 0.46 | 0.66 | -4.6% | -3.7% | 69% |
| 5y (60m) | 1.72% | 10.36% | -0.16 | -0.22 | -25.1% | -6.7% | 58% |
| 10y (120m) | 2.99% | 10.04% | 0.10 | 0.13 | -26.7% | -15.0% | 61% |
| since_1990 (402m) | 8.00% | 13.98% | 0.45 | 0.60 | -39.6% | -35.9% | 67% |

## 5. Correlations and portfolio role

Over the 10y window, against the other 17 asset classes:

| Most correlated | | Least correlated | |
|---|---:|---|---:|
| ig_corporates | +0.86 | cash | +0.08 |
| hy_corporates | +0.85 | commodities | +0.24 |
| intl_corporates | +0.84 | gold | +0.36 |

## 6. Valuation and fundamentals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| yield_level | +4.9000 | +0.719 | DGS10: starting yield against its own history: the dominant predictor of bond return |
| credit_spread | +1.0300 | +0.672 | BAMLC0A0CM: credit spread against its own history: wide compensates more |

The judge's valuation assessment:

> The yield building block's 6.74% starting yield is the main anchor. It is roughly 2.5pp over the 4.28% T-bill. It splits into a US rate leg (DGS10 high against its own history, yield_level signal +0.72) and an EM spread leg. Because duration is about seven years, close to and beyond the 3-year horizon, starting yield is the best single guide to return. The candidate does have two weaknesses. First, its yield comes from the ICE EM corporate series (BAMLEMCBPIEY), not from EMB's sovereign holdings, so it is a proxy, and this is the EM series I relied on for valuation. Second, its 1.00% credit-loss deduction is a corporate-style default-times-recovery estimate, which transfers poorly to negotiated sovereign restructurings (consideration 2). The two errors roughly offset rather than bias one way: a sovereign index carries more investment-grade names but lumpier tail events. I take the 1.00% as given rather than subtracting any further loss allowance, to avoid double-counting. The 10.56% historical figure is inflated by structural spread compression from 1990s levels and the secular fall in US yields. Neither can repeat from today's starting point, so it gets only a small weight.

## 7. Technical signals

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| momentum_12_1 | -0.0000 | -0.271 | 11-month return skipping the last 1, vs. its own history |
| trend | -0.0169 | -0.370 | price against its 10-month moving average |
| mean_reversion | +0.2210 | -0.181 | 36-month return, inverted: a stretched run tends to revert |
| relative_momentum | -0.0000 | -0.222 | momentum rank against the other 17 asset classes |

The judge on how the signals line up against the methods:

> The signals split cleanly. Valuation is bullish: yield level +0.72 and credit spread +0.67. However, the spread signal uses the US IG OAS (BAMLC0A0CM) as a proxy, because the EM OAS history is short (consideration 5), so it describes US corporate rather than EM sovereign spreads. Technicals are uniformly negative: trend -0.37, momentum -0.27, relative momentum -0.22, mean reversion -0.18. The 1-year return of -1.1% confirms weak recent price action. Macro alignment is near zero. The valuation signals support anchoring on yield rather than drifting below it. The negative technicals and the dollar-funding risk (consideration 1) argue against leaning toward the high historical candidates. Together they support a final number modestly above the yield block, about 0.7pp, but well below the 8.04% auto-blend.

## 8. Macro sensitivity and regime fit

| Signal | Value | Score | Reading |
|---|---:|---:|---|
| regime_fit | +0.0009 | +0.047 | mean return in 161 past 'expansion' months vs. its unconditional mean |
| growth_alignment | -0.0021 | -0.000 | correlation with the growth score (-0.00) times its level today (+0.07) |
| inflation_alignment | +0.1591 | -0.028 | correlation with the inflation score (+0.16) times its level today (-0.17) |
| monetary_policy_alignment | -0.0380 | +0.012 | correlation with the monetary_policy score (-0.04) times its level today (-0.32) |
| financial_conditions_alignment | +0.3074 | -0.006 | correlation with the financial_conditions score (+0.31) times its level today (-0.02) |

_`by_regime` is empty in this run: the historical-analysis skill fills it only when a regime history is supplied, so the measured dimension alignments above are the whole of the regime evidence for this asset._

## 9. Capital market assumption: the candidates

Eight candidates are computed by script with no model involved (§3.3). Volatility (13.96%) comes from the covariance matrix, not from a candidate.

| Method | Estimate | Confidence | Judge weight | Note |
|---|---:|---:|---:|---|
| `historical_erp` | 10.56% | 0.30 | 10% | +6.28% mean excess return over T-bills across 402 months since 1993-06, plus the 4.28% T-bill yield. |
| `regime_adjusted` | 9.99% | 0.25 | 10% | After the 155 past months labelled expansion, excess returns over the next 3 years averaged +5.46% a year (all months +6.35%); credibility weight 0.72, plus 4.28% T-bill. |
| `bl_equilibrium` | 6.77% | 0.40 | 20% | Equilibrium excess return +2.49% at a 0.8% market weight and risk aversion 2.50, plus 4.28% T-bill. Weights are ETF sizes (fund snapshot AUM, 2026-12-17), a proxy for asset-class size. |
| `inverse_gordon` | — | — | — | unavailable: not applicable to fixed_income |
| `implied_erp_cape` | — | — | — | unavailable: not applicable to fixed_income |
| `survey_consensus` | — | — | — | unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative) |
| `yield_building_block` | 6.71% | 0.56 | 60% | 6.74% starting yield - 1.00% expected credit loss + 0.97% variance add-back (mean of BAMLEMCBPIEY; proxy yield). |
| `auto_blend` | 8.04% | 0.41 | — | Confidence-weighted average of 4 methods: historical_erp 20%, regime_adjusted 17%, bl_equilibrium 26%, yield_building_block 37%. |

## 10. The judgment

Selection: **custom blend** — `yield_building_block` 60%, `bl_equilibrium` 20%, `historical_erp` 10%, `regime_adjusted` 10%. Final estimate 7.44%, inside the hard [6.71, 10.56] range Exhibit 4 requires.

> For a roughly seven-year-duration dollar bond index at a 3-year horizon, the yield building block is the strongest candidate (6.71%), so it carries 60%. Black-Litterman (6.77%, 20%) independently lands in the same place and adds a cross-asset consistency check. Its ETF-weight equilibrium is a proxy, but it is not distorted by in-sample spread compression. Historical ERP (10.56%) and regime_adjusted (9.99%) get 10% each. Both are backward-looking estimates drawn from the shortest history in the universe (1993 onward). That history coincides with secular Treasury yield declines and EM spread compression from post-Brady levels. The regime candidate also conditions on expansion rather than today's late-cycle call. I keep a small weight on them to acknowledge that the proxy yield and sovereign-recovery dynamics leave real uncertainty in the yield anchor, not because their level is credible. Of the 7.44% total, about 4.3% is T-bill carry; the rest is term premium from the rate leg plus the EM spread leg, net of credit losses. The main downside risks are a Treasury selloff on sticky inflation (rate leg) and dollar-driven spread widening (spread leg), and these can coincide. Confidence is medium because the yield input is a corporate proxy for a sovereign index and the macro regime call itself is low-confidence. The final 7.44% lies within [6.71, 10.56]. The governing IPS (config/ips.yaml) is ratified.

## 11. Scenarios

| Scenario | Return | Derivation |
|---|---:|---|
| **bear** | 6.71% | the most pessimistic available candidate is `yield_building_block` at 6.71%, -0.73pp against the judged estimate. 6.74% starting yield - 1.00% expected credit loss + 0.97% variance add-back (mean of BAMLEMCBPIEY; proxy yield). |
| **base** | 7.44% | The judge's estimate, 7.44%, by custom blend across 5 available candidates. This is the recommendation and the number every downstream agent consumes. |
| **bull** | 10.56% | the most optimistic available candidate is `historical_erp` at 10.56%, +3.12pp against the judged estimate. +6.28% mean excess return over T-bills across 402 months since 1993-06, plus the 4.28% T-bill yield. |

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
- `EMB` (etf): 2008-01-31 to 2026-11-30, 227 months

**Known limitations of this case.**

- **No sentiment, flows or positioning.** Exhibit 3 step 5 sources these from a runtime web search; this pipeline reads data only through `DataStore` (decision 26), so the category is omitted rather than proxied.
- **The scenario range is methodological disagreement, not a stress test.** Tail risk is computed at the portfolio level by the CRO.
- **Expected volatility is the covariance matrix's**, estimated over the full history with Ledoit–Wolf shrinkage, so it is not conditioned on the current regime.
- **The governing IPS (v0.2) is ratified.**
