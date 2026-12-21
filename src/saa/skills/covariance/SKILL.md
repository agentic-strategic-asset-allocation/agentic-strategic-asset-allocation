# Covariance Skill

Used by: the covariance agent (stage 3), the Black-Litterman CMA method (implied returns need a
covariance matrix), every portfolio-construction agent, and the CRO agent (ex-ante volatility
and tracking error). Paper reference: Ang, Azimbayev & Kim (2026) §3.1 step 3 — "A covariance
agent estimates the asset class covariance matrix using historical data and macro forecasts."

## What it does

Computes every candidate estimator of the annualised 18 x 18 covariance matrix on the same
point-in-time data, writes the chosen one as `pc/covariance.json`, and writes a comparison of
all of them to `reports/covariance.md` so the choice is auditable. Deterministic; no LLM.

```bash
uv run saa-skill covariance                                   # Ledoit-Wolf, all history, today
uv run saa-skill covariance --as-of 2020-04-01                # point-in-time
uv run saa-skill covariance --method exponential --halflife-months 60
uv run saa-skill covariance --method regime_conditional \
    --regime-history results/runs/<run>/macro/regime_history.json --regime recession
```

## Estimators

| Method | What it does | When it helps |
|---|---|---|
| `ledoit_wolf` (default) | Sample covariance shrunk toward a constant-correlation target: each asset keeps its own variance, correlations are pulled toward their average by an analytically optimal amount (Ledoit & Wolf 2004) | Always safe; repairs singular samples |
| `sample` | Unbiased sample covariance over the window | Long windows with no shared proxies |
| `exponential` | Recent months weigh more; a month `halflife_months` old counts half | Reacting to a change in volatility regime |
| `regime_conditional` | Ledoit-Wolf on only the months the macro agent labelled with the given regime | How assets moved in regimes like this one; in a calm regime it sees too little risk (decision 64) |
| `regime_blend` | Each regime's Ledoit-Wolf matrix mixed by probability, plus the spread between the regimes' means (law of total covariance). Probabilities: the macro agent's confidence on its regime, the rest by base rates, recession at its recession probability | The "macro forecasts" route of §3.1 that keeps the call's uncertainty (decision 65) |
| `recent_volatility` | Ledoit-Wolf correlations with exponentially weighted volatilities (6-month half-life), the RiskMetrics practice | Volatility clusters; correlations need a long sample (decision 65) |

The constant-correlation target matters here: asset-class volatilities run from 0.6% (cash) to
over 20% (equities, REITs), and an identity-style target would drag them toward each other.

## Units

`matrix` is decimal-squared — a 20% volatility is a variance of 0.04 — which is what optimisers
consume. `volatilities_pct` is percent, and the contract validator checks the two agree, so a
matrix written in percent-squared (100x off) is rejected rather than silently used.

## Why these defaults: out-of-sample evidence

Tested on real 1993-2026 data. At each year-end, each estimator was fitted on data up to that
date only; the minimum-variance portfolio of the 17 risky assets was formed from it, and its
realised volatility over the next 12 months measured (the standard test: a better risk forecast
gives a lower realised volatility). Also measured: the error forecasting the 60/30/10
benchmark's volatility, matrix conditioning, and how often the matrix was singular.

On the 18 years every estimator could handle (2008-2025):

| Estimator | Min-variance realised vol | Benchmark vol error | Condition number | Gross leverage | Singular years (of 22) |
|---|---|---|---|---|---|
| Exponential, 60-month half-life | 0.86% | 3.42 pp | 4,309 | 1.83 | 4 |
| Ledoit-Wolf, 5 years | 0.89% | 3.91 pp | 3,292 | 1.33 | 0 |
| Exponential, 36-month half-life | 0.88% | 3.50 pp | 6,566 | 1.84 | 4 |
| **Ledoit-Wolf, all history** | 0.92% | **3.31 pp** | **1,691** | 1.49 | **0** |
| Sample, 10 years | 0.96% | 3.41 pp | 10,159 | 1.94 | 4 |
| Ledoit-Wolf, 10 years | 0.96% | 3.45 pp | 2,759 | 1.38 | 0 |
| Exponential, 12-month half-life | 0.97% | 3.84 pp | 15,778 | 2.14 | 4 |

Reading it:

- **Risk forecasts are close.** Realised volatilities span about 0.1 percentage points — within
  noise over 18 annual observations — so forecasting skill alone does not pick a winner.
- **Robustness decides it.** Sample and exponential estimators were singular in every year
  before 2008, because International Sovereigns and International Corporates share a proxy fund
  (identical returns) until 2007. That rules them out for the first twelve years of the paper's
  1996-2026 backtest. Ledoit-Wolf was never singular.
- **Ledoit-Wolf over all history** gave the best-conditioned matrices, the most accurate
  benchmark-volatility forecast, and moderate leverage, so optimisers built on it behave.
- **Exponential weighting** is kept as the reactive alternative, with a 60-month half-life,
  which beat 36, 24 and 12.

## Validating the estimates, not just the choice (decision 63)

The test above ranks estimators against each other. `validate_estimators` asks of each one
whether its forecasts came true: at every year-end it is fitted on data to that date only, its
volatility forecast for the IPS benchmark and equal weight is compared with the volatility
realised over the next 12 months, and its correlations with those realised over the next 36.

A covariance matrix is volatilities on the diagonal and correlations off it, and each side is
graded on its own (decision 91). *Corr error* is the mean absolute error over **all 153**
off-diagonal pairs; *stock-bond* is the same for the US large cap / intermediate Treasuries
pair alone, the single number that most moves the benchmark and risk parity. *Worst pair* is
the pair that came out hardest most often, because a mean over 153 pairs hides a near-collinear
one and that is the pair an optimiser chokes on. As of 2026-12-17, year-ends 1999-2024:

| Estimator | Years | Realised / forecast | Mean abs log error | Corr error | Stock-bond | Worst pair |
|---|---|---|---|---|---|---|
| ledoit_wolf | 26 | 0.83 | 0.380 | 0.22 | 0.36 | long_treasuries / reits (0.64) |
| exponential (60m) | 26 | 0.83 | 0.385 | **0.20** | **0.30** | long_treasuries / intl_corporates (0.74) |
| regime_conditional | 22 | 0.90 | 0.365 | 0.24 | 0.39 | short_treasuries / commodities (0.74) |
| recent_volatility (6m) | 26 | 0.82 | **0.346** | 0.22 | 0.36 | long_treasuries / reits (0.64) |
| regime_blend | 26 | 0.86 | 0.356 | 0.24 | 0.40 | intl_developed / long_treasuries (0.85) |

**The single pair was not representative.** Every estimator forecasts the matrix as a whole
(0.20-0.24) far better than it forecasts the stock-bond pair (0.30-0.40), so reading the old
single-pair column as "the correlation error" overstated it by about half. The ranking
survives -- exponential is still best on correlations -- but its edge over Ledoit-Wolf is 0.02
across the matrix rather than the 0.06 the one pair suggested, which is well inside the noise.
The stock-bond pair keeps its own column because it is the one the mandate turns on, not
because it stands for the rest.

(The record fits the blend with a neutral 0.5 confidence on the label current at each year-end
and no recession override, since the macro agent's figures are not on record for past dates.
Recent volatility's half-life was chosen on this record: 3, 6, 9, 12 and 24 months gave
0.370, 0.346, 0.351, 0.358 and 0.370.)

The three original estimators forecast more benchmark risk than followed, by about a fifth at the median, because
the long windows include 2008 and 2020 (the caveat below). The exponential estimator tracks
correlations best on both measures -- the full-history stock-bond estimate sat at -0.02 to
-0.17 throughout, against realised -0.4 in the 2000s-2010s and +0.5 to +0.7 after 2020 -- and
the regime-conditional one is least biased on volatility. Every estimator's worst pair involves
long Treasuries, commodities or REITs: the assets whose relationship with the rest has moved
most since 1993. No estimator dominates, which is why the
choice is the covariance agent's (`agents/covariance/`), made against this record and the macro
regime, with Ledoit-Wolf the `--no-llm` default. The record is written into `covariance.json`
(`validation`) and `reports/covariance.md`.

Tested and rejected: annualising with an autocorrelation (Newey-West) correction instead of
x12. It triples cash's volatility (0.6% to 2.0%) but made one-year forecasts worse for every
diversified portfolio but the benchmark, and cash's one-year surprise given the starting T-bill
yield is only 1.2% (decision 61).

## Outputs

```
runs/<pipeline_run_id>/pc/covariance.json     the chosen estimator (contract `covariance`)
runs/<pipeline_run_id>/reports/covariance.md  every estimator side by side
```

`write_outputs` refuses a matrix that is not numerically positive definite (smallest eigenvalue
below 1e-10 of the largest); a plain `> 0` eigenvalue test passes rank-deficient matrices whose
smallest eigenvalue is 1e-20, which an optimiser then fails to invert.

## How agents should use it

- **Covariance agent:** start from `ledoit_wolf`; compare `exponential` in the report to judge
  whether volatility is currently elevated; use `regime_conditional` when the macro agent calls
  a recession, where correlations rise and diversification thins.
- **CMA agents (Black-Litterman):** implied returns are `risk_aversion x matrix x market_weights`;
  read the matrix in decimal units.
- **PC agents and CRO:** portfolio volatility is `100 * sqrt(w' matrix w)` percent.

## Caveats

- **Forecasts run high.** Every estimator over-predicted next-year benchmark volatility by a
  median 11-27%: long windows include 2008 and 2020, and most following years were calmer.
  Treat the IPS 8-12% volatility band with that bias in mind.
- **Regime-conditional estimates rest on few months.** Recessions since 1993 total a few dozen
  months, fewer than needed for 18 assets without shrinkage; the estimator always shrinks and
  refuses fewer than 24 months.
- **Pre-ETF months are proxies**, so early-sample correlations inherit their tracking error
  (`docs/asset_data_map.md`).
