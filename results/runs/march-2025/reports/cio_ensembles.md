# CIO ensembles

Every ensemble of the candidate portfolios, profiled as a candidate is (§3.6). Only IPS-compliant ensembles may be recommended. One that breached a limit was repaired: first by shifting the least ensemble weight between candidates (reweighted), and only if no such mix complies by moving the allocation to the nearest compliant one (asset projection; decision 62). The score is the candidates' six-dimension composite (§4.4).

| ensemble | IPS | vol % | TE % | DD % | backtest Sharpe | return % | eff. N | candidates held | largest share | IPS repair | score | chosen | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| simple_average | pass | 8.93 | 3.42 | -23.8 | 0.60 | 6.54 | 15.8 | 15 | volatility_targeting 7% | - | 0.726 |  | - |
| inverse_tracking_error | pass | 8.76 | 3.70 | -23.4 | 0.58 | 6.43 | 17.0 | 15 | equal_weight 15% | - | 0.717 |  | - |
| backtest_sharpe_weighted | pass | 8.87 | 3.37 | -23.7 | 0.60 | 6.52 | 15.8 | 15 | cvar_minimization 9% | - | 0.730 |  | - |
| meta_optimization | pass | 8.00 | 4.35 | -23.3 | 0.62 | 6.97 | 5.0 | 3 | max_sharpe 83% | - | 0.688 |  | - |
| regime_conditional | pass | 8.56 | 3.38 | -23.4 | 0.62 | 6.48 | 15.0 | 13 | cvar_minimization 15% | reweighted from 9.46% vol, -26.9% DD: 13.3% of the ensemble moved between candidates (+3pp cvar_minimization, +2pp inverse_variance, -8pp adversarial_diversifier, -5pp market_cap_weight), 8.8% of the portfolio | 0.742 |  | reweighted into the IPS; it breached objectives.max_drawdown |
| composite_score | pass | 8.66 | 3.66 | -22.8 | 0.60 | 6.39 | 16.6 | 13 | resampled_efficient_frontier 15% | - | 0.721 | yes | - |
| trimmed_mean | pass | 8.71 | 3.63 | -23.1 | 0.60 | 6.42 | 16.3 | 13 | volatility_targeting 8% | - | 0.724 |  | - |
| single_method | pass | 8.25 | 4.23 | -24.2 | 0.58 | 6.56 | 14.9 | 1 | resampled_efficient_frontier 100% | - | 0.729 |  | - |
