# Board memo — strategic asset allocation

Run `march-2025`, as of 2025-03-31. Recommended by the CIO agent; ensemble
**composite score**.

## Recommendation
We recommend adopting the 'composite-score' blend. It combines all 15 candidate portfolios, weighting each by how well it was rated in the peer review and on our scoring rubric. In practice most of the weight goes to the four best-rated approaches:
- a resampled efficient-frontier portfolio;
- risk parity;
- CVaR (tail-loss) minimisation;
- tail-risk parity.
The two lowest-rated proposals are effectively excluded. The blend meets every hard limit in the Investment Policy Statement without any adjustment. We chose it over higher-returning alternatives because it gives the most room under the drawdown limit and does not depend on a single approach or on an uncertain economic forecast.

## Expected performance against the benchmark
Forecast figures for the recommended portfolio:
- expected annual return of about 6.4%;
- expected volatility of about 8.7%, near the lower end of the IPS's 8%-12% band.
It is designed to stay close to the 60% US large-cap / 30% intermediate Treasury / 10% investment-grade corporate benchmark in risk terms. Its expected tracking error is 3.7%, well within the 6% limit. That means in a typical year its return could differ from the benchmark's by roughly 3-4 percentage points in either direction.

It holds less in US large-cap stocks than the benchmark and spreads more across shorter-dated bonds, credit, international assets and real assets. It should therefore lag in a strong US equity rally and hold up better when US stocks fall.

In a historical simulation with quarterly rebalancing, its worst peak-to-trough loss was -22.8% against the -25% policy limit, with a Sharpe ratio of 0.60. These are estimates, not promises.

## Macro rationale
Our macro analysis judges the economy to be in a late-cycle phase. Growth is maturing, credit spreads are tight and future returns are harder to forecast. However, the analysis holds this view with low confidence (0.35 on a 0-1 scale). We therefore avoided a portfolio that bets heavily on that call or on any single return forecast. Instead, we chose a broad blend of methods that our internal reviewers rated most highly, accepting slightly lower expected return in exchange for resilience if the forecast is wrong.

## Largest positions
The largest holdings are:
- intermediate-term US Treasuries, about 12%;
- US large-cap stocks, about 9%;
- short-term US Treasuries, about 8%.
The rest is spread widely, equivalent to about 16-17 equally sized holdings, across US value, growth and small-cap stocks, international and emerging-market equities, investment-grade and high-yield credit, international bonds, long Treasuries, gold, commodities, real estate and cash.

By approach, the largest single contributor is the resampled efficient-frontier method at about 15% of the blend.

## Changes since the last review
This is the first allocation recommended under the ratified IPS v0.2. No prior recommended allocation was provided for comparison in this cycle. Within this review, the five shortlisted managers' approaches were revised after peer review before being blended, and the recommendation uses those revised versions.

## Key risks to monitor
- A simultaneous fall in stocks and bonds, as in 2022. Much of the portfolio's protection assumes bonds rise when stocks fall. If inflation or interest rates surprise upward, both could lose together and the drawdown could approach the -25% limit.
- Low confidence in the economic outlook. The macro view behind the return forecasts is uncertain (confidence 0.35), so forecast returns may be wrong in the same direction across several assets.
- Lagging a strong US equity rally. The portfolio holds materially less US large-cap equity than the benchmark.
- Credit spread widening in a late-cycle slowdown, which would hit the corporate, high-yield and emerging-market debt holdings together.
- Volatility drifting below the 8% policy floor in calm markets. Today it is 8.7%, with about 0.7 points of margin.
- Some ingredient portfolios were revised and have not had their historical drawdown re-checked individually. The blended portfolio itself has been checked and complies.

## Rebalancing plan
Rebalance quarterly back to the recommended weights, per the IPS. At each quarter-end we will re-estimate:
- volatility, which must stay between 8% and 12%;
- tracking error, which must stay at or below 6%;
- drawdown against the -25% limit;
- expected real return against CPI + 3%.
An out-of-cycle review will be triggered if any invalidation condition is met: a change in the macro regime call, volatility outside 8.2%-11.5%, drawdown worse than -23%, tracking error above 5%, a sustained positive stock-bond correlation, or a major revision to return assumptions.

## IPS compliance
Governing policy: IPS v0.2, ratified.

The recommended portfolio complies with every hard limit:
- expected real return at least CPI + 3%;
- ex-ante volatility of 8.66%, within the 8% floor and 12% ceiling;
- historical-simulation maximum drawdown of -22.8%, no worse than the -25% limit;
- ex-ante tracking error of 3.66% against the 6% maximum;
- long-only, no leverage, no derivatives.
No repair or adjustment was needed to achieve compliance.

Escalations:
- TRIGGERED, flagged as the IPS requires: the macro agent's regime confidence is 0.35, below the 0.4 threshold. Return assumptions inherit that uncertainty, and the board should weigh the forecasts accordingly.
- Not triggered: the 'CIO selects below composite' rule. The chosen blend scores 0.721 against the 0.3 threshold.
- Not triggered: the 'hard violation unresolved' rule. Compliant candidates and ensembles were available after the revision cycle.

## What would make this recommendation wrong
- The macro agent's regime call changes from late_cycle, or its confidence rises above 0.6 in any regime. Either would reopen the case for the regime-conditional ensemble.
- Ex-ante volatility of the held portfolio falls below 8.2% or rises above 11.5% at a quarterly re-estimate, putting it within reach of the 8%-12% band edges.
- Realised or re-run backtest drawdown worse than -23%, leaving less than 2 points of headroom to the -25% hard limit.
- Ex-ante tracking error to the 60/30/10 benchmark exceeds 5% against the 6% budget.
- The trailing 36-month correlation between US large-cap equities and intermediate Treasuries turns positive above +0.3. This would undercut the bond-equity diversification that the vote-leading candidates rely on.
- Any CMA for us_large_cap, intermediate_treasuries, ig_corporates or gold moves by more than 1 percentage point, or expected real return falls to within 0.5 points of the CPI + 3% floor.
- A re-check of the revised resampled_efficient_frontier, cvar_minimization, tail_risk_parity or inverse_variance backtests shows a breach of the -25% drawdown limit.

## Escalations under the IPS
- regime_confidence_below: the macro agent's regime confidence is 0.35, below 0.4; action: flag_in_board_memo. Macro agent's regime confidence is low; downstream CMAs inherit that uncertainty.

## Dissenting views
- Regime-conditional scores highest on the six-dimension rubric (0.742 vs 0.721) with the best backtest Sharpe among the averages. I set it aside because its tilt depends on a regime call at 0.35 confidence and it required an 8.8%-of-portfolio reweighting repair. If regime confidence rises above 0.6, it should be reconsidered.
- The paper's precedent (§4.4) chose inverse tracking-error weighting in a late-cycle regime. Here it scores lower (0.717), has less drawdown headroom (-23.4%) and puts its largest share in equal_weight, which breaches the drawdown limit on its own backtest.
- Meta-optimisation offers a 0.40 ex-ante Sharpe and 6.97% expected return. I declined it because 83% rests on max_sharpe, which reviewers flagged as a single-CMA corner bet and which breaches -25% drawdown standalone.
- Several reviewers (equal_weight on CVaR, hierarchical_risk_parity on tail-risk parity, pc_researcher on inverse variance, and the CROs) warn that the leading risk-based candidates depend on a negative stock-bond correlation drawn from a 1993-2025 bond bull market. A 2022-style joint rate and inflation shock would hurt the heavily weighted fixed-income sleeves alongside equities. This applies to the recommended blend. It is the main reason drawdown headroom weighed heavily in the choice, and it is an invalidation condition.
- The largest single ingredient, resampled_efficient_frontier, was criticised for tuning to the 8% volatility floor and for false precision. Its revised version sits at 8.25% volatility, but its backtest drawdown was not re-checked after revision. The same applies to CVaR, tail-risk parity and inverse variance.
- A reviewer found a technical error in CVaR minimisation: it overstated its independence from return estimates. Another reviewer suspected a degenerate covariance input in inverse variance (HY weighted above IG). Both carry meaningful weight in this ensemble through the vote.
- adversarial_diversifier was bottom-flagged on 10 of 15 ballots: 100% US equity, -53% drawdown. The composite weighting effectively excludes it, which I regard as appropriate rather than a loss of diversification.

## How this memo was checked
- 96 of 98 figures quoted above trace to the computed evidence the CIO was given; not traced: "lls below 8.2% or rises above 11.5% at a quarterly"; "call, volatility outside 8.2%-11.5%, drawdown wors"
- The deterministic rule would choose `regime_conditional`; the CIO departed from it for the reasons given in the recommendation.

## The allocation
| asset | weight |
|---|---|
| intermediate_treasuries | 12.1% |
| us_large_cap | 9.3% |
| short_treasuries | 7.6% |
| us_value | 7.3% |
| gold | 7.1% |
| long_treasuries | 6.9% |
| commodities | 5.4% |
| ig_corporates | 5.2% |
| us_growth | 4.7% |
| intl_sovereigns | 4.6% |
| hy_corporates | 4.3% |
| usd_em_debt | 4.1% |
| intl_corporates | 4.1% |
| emerging_markets | 4.0% |
| us_small_cap | 3.8% |
| reits | 3.4% |
| intl_developed | 3.3% |
| cash | 2.7% |
