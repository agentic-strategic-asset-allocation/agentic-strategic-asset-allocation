# Board memo — strategic asset allocation

Run `december-2026-correlations`, as of 2026-12-21. Recommended by the CIO agent; ensemble
**composite score**.

## Recommendation
We recommend the 'composite-score' blend. It combines ten of the fifteen candidate portfolios, each weighted by how highly the peer reviewers and the scoring framework rated it. We chose breadth over the single highest-return option. The economic outlook is uncertain, and this blend does not depend on any one model being right. A small adjustment was needed to bring it within policy: about 6.7% of the portfolio was shifted between candidates, towards the better-rated ones.

## Expected performance against the benchmark
Expected return is about 6.7% a year, about 0.9 percentage points above the policy target of inflation plus 3%. Expected volatility is 8.0%, which sits right at the bottom of the permitted 8-12% range. Against the 60% US equity / 30% Treasury / 10% corporate bond benchmark, we expect the portfolio to differ by about 3.9 percentage points in a typical year. Because it holds less equity than the benchmark, it should lag in strong stock market rallies and fall less in equity-led sell-offs. In historical testing, the worst peak-to-trough loss was -23.4%, against a policy limit of -25%.

## Macro rationale
Our economic team judges that we are late in the economic cycle, but its confidence in that call is low (0.32 on a 0-to-1 scale). Late-cycle periods often bring uncertain returns and sudden shifts, such as interest rates and stocks falling together, as in 2022. With low conviction, we preferred a blend spread across many investment approaches over a portfolio built around one forecast.

## Largest positions
The largest holdings are intermediate-term US Treasuries (about 17%), US large-company stocks (about 13%) and long-term US Treasuries (about 7%). The rest is spread across corporate bonds, international bonds and stocks, real assets and other holdings, roughly 15 assets in effective terms. The largest contributing approach is the tail-loss-minimising (CVaR) portfolio, at about 17% of the blend.

## Changes since the last review
No previous recommended allocation is recorded for this run, so this is the first recommendation under the ratified policy (IPS v0.2). Before blending, the five shortlisted approaches were revised in response to peer review. To meet the volatility floor, the blend was then shifted modestly towards two highly rated approaches (inverse volatility and CVaR minimisation) and away from two weaker ones (maximum Sharpe and maximum entropy).

## Key risks to monitor
- Stocks and bonds falling together, as in 2022. Much of the portfolio is in bonds that are meant to cushion stock losses, and they would not do so.
- Little room on the loss limit: the historical worst loss of -23.4% is only about 1.6 points from the -25% policy limit.
- Volatility sits exactly at the 8% policy floor. Calmer markets could push the portfolio below it and require a rebalance.
- The economic outlook rests on a low-confidence call (0.32). The forecasts behind expected returns inherit that uncertainty.
- Corporate and international bonds share exposure to credit spreads. A credit-widening episode would hit several holdings at once.
- Some of the underlying approaches lean on historical returns from an unusually favourable 1993-2026 period for bonds.

## Rebalancing plan
We will rebalance quarterly, as the policy requires. At each review we will refresh the risk estimates and re-check every policy limit: volatility between 8% and 12%, worst historical loss no worse than -25%, tracking error to the benchmark at most 6%, expected return above inflation plus 3%, and long-only with no leverage or derivatives. We will also check the conditions listed as invalidating this recommendation. If volatility drifts below 8% or the stock-bond correlation turns positive, we will bring the allocation back to the Board between quarters.

## IPS compliance
The governing policy is IPS v0.2, which is ratified. The recommended allocation complies with every hard limit:
- Expected real return is above inflation plus 3%.
- Ex-ante volatility is 8.00%, within the 8% floor and 12% ceiling, sitting at the floor.
- Backtest maximum drawdown is -23.4%, within the -25% limit.
- Tracking error to the benchmark is 3.90%, within the 6% limit.
- The portfolio is long-only, with no leverage and no derivatives.

The blend reached compliance after a disclosed reweighting. 6.7% of the portfolio was shifted between candidate approaches, and its pre-repair volatility was 7.62%.

One escalation rule is triggered and flagged here, as the policy requires. The economic team's regime confidence is 0.32, below the 0.4 threshold, so the return forecasts carry elevated uncertainty. The rule on selecting a low-scoring blend is not triggered: the chosen blend scores 0.751 against a 0.3 threshold. No unresolved hard violation requires escalation to the Board for decision.

## What would make this recommendation wrong
- At any quarterly review, ex-ante volatility below 8.0% or above 12.0% on refreshed covariances. It sits exactly at the floor today, so any downward drift breaks compliance.
- Realised or re-run backtest maximum drawdown worse than -24%, within 1 point of the -25% IPS limit, or a live drawdown from peak deeper than -15% within a quarter.
- Trailing 12-month correlation between US equities and intermediate Treasuries above +0.3, signalling that the bond ballast has stopped hedging.
- Expected real return falling below CPI+3%. This happens if the judged CMA return falls by more than about 0.9pp, or if CPI rises above about 3.7% with no change to the CMAs.
- The macro agent moves the regime away from late-cycle, for example to recession or recovery, with confidence of 0.5 or more. The case for a breadth-first blend chosen under 0.32 confidence would then need re-examining.
- Ex-ante tracking error to the 60/30/10 benchmark rising above 5%, approaching the 6% hard limit.
- A post-revision re-check showing that cvar_minimization or risk_parity, the ensemble's main ingredients, breach the drawdown limit.

## Escalations under the IPS
- regime_confidence_below: the macro agent's regime confidence is 0.32, below 0.4; action: flag_in_board_memo. Macro agent's regime confidence is low; downstream CMAs inherit that uncertainty.

## Dissenting views
- Meta-optimisation has the best ex-ante and backtest Sharpe and needed no IPS repair. A return-focused reader would pick it. I declined because it rests 48% on maximum_diversification, which breaches limits on its own, carries a reviewer-flagged technical misstatement, and is one concentrated real-rate bet.
- Regime-conditional has the highest composite score (0.759) and the lowest tracking error (3.79%). The difference from my choice is small. I preferred composite_score for its smaller repair and its lower reliance on a regime call made at 0.32 confidence.
- The ensemble's weight sits heavily on the shortlisted top-ranked methods, and those carry open questions. risk_parity and cvar_minimization were revised to ex-ante volatility below the 8% floor. Their backtest drawdowns, and tail_risk_parity's, were not re-checked after revision. The ensemble itself was re-checked and complies, but its ingredients are less settled than their vote ranks suggest.
- Reviewers found that cvar_minimization's 8.12% return floor is a hindsight forecast, about 1.8pp above the judged CMA return. The repair added weight to this method, which is now the ensemble's largest share at 17%.
- Black_litterman carries a reviewer-noted description error about its tuning objective. The reviewer did not show any weight or statistic to be wrong, and it remains an ingredient.
- Market_cap_weight was bottom-flagged on 14 of 15 ballots and breaches the drawdown limit at -40.9%. Its composite weight is small, and I do not regard it as a meaningful driver of this allocation.
- pc_researcher has an unreconciled technical error: its Sharpe exceeds the max-Sharpe optimum. The repair reduced its weight, which I support. Any residual weight inherits that doubt.
- Across reviews, the recurring premise risk is a 2022-style joint stock-bond selloff. A fixed-income-heavy blend like this one is exposed to it, and averaging across methods does not diversify it away.

## How this memo was checked
- 97 of 97 figures quoted above trace to the computed evidence the CIO was given.
- The deterministic rule would choose `regime_conditional`; the CIO departed from it for the reasons given in the recommendation.

## The allocation
| asset | weight |
|---|---|
| intermediate_treasuries | 17.4% |
| us_large_cap | 13.3% |
| long_treasuries | 7.0% |
| gold | 6.3% |
| ig_corporates | 5.5% |
| us_value | 5.5% |
| hy_corporates | 4.9% |
| intl_sovereigns | 4.7% |
| intl_corporates | 4.5% |
| commodities | 4.4% |
| us_growth | 4.2% |
| us_small_cap | 4.2% |
| reits | 4.2% |
| usd_em_debt | 3.7% |
| intl_developed | 3.5% |
| emerging_markets | 3.4% |
| short_treasuries | 2.2% |
| cash | 1.0% |
