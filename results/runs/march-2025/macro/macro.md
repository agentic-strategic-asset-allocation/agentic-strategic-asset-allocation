# Macro View

**Regime:** late_cycle late-cycle with stagflationary risk: flat growth, sticky core inflation, and a sharp rise in short-horizon inflation expectations and policy uncertainty  
**Confidence:** low (0.35)  
**Recession probability:** 20–35%  
**As of:** 2025-03-31 (data through 2025-02-28)  
**IPS:** v0.2 (ratified)

## Dimension scores

| dimension | score | indicators | point-in-time | rationale |
|---|---|---|---|---|
| growth | -0.001 | 11 | 0/11 | The near-zero composite hides a split. Hard monthly activity (CFNAI, industrial production, claims, Sahm) is roughly neutral to slightly positive. Forward-looking and lagged measures are weaker: GDPNow, real GDP, JOLTS openings and consumer sentiment all read negative. GDPNow and JOLTS end in January and real GDP in October 2024, so the soft side is partly stale and may understate deterioration. |
| inflation | -0.226 | 9 | 0/9 | Negative means inflation is not contained. Core CPI and core PCE remain above their historical norm, and short-horizon expectations (Michigan 1-year, 5-year breakeven) are the weakest components. Long-run 5y5y expectations remain anchored, so this reads as a near-term price shock rather than de-anchoring. |
| monetary_policy | -0.205 | 7 | 0/7 | The direction is easing: the fed funds upper bound is down from its 2024 peak and scores strongly positive. Levels are still restrictive, with the policy rate, real yields and balance-sheet runoff all negative, and curve spreads only recently disinverted. We read this as restrictive policy that is loosening slowly and has paused, not as easy policy. |
| financial_conditions | +0.155 | 5 | 0/5 | Mildly loose, led by tight Baa credit spreads and benign NFCI and stress indices. A strong dollar is a partial offset and VIX is neutral. These readings end in February, before March's equity drawdown and volatility pickup. |

## Narrative

We keep the rule-based late_cycle call and add a stagflationary-risk qualifier. Confidence is low: our score of 0.35 is only modestly above the deterministic 0.27.

The growth composite is effectively zero, which is the main source of uncertainty. Any small move decides which rule fires. The zero also masks a divergence:
- Hard monthly activity (Chicago Fed index, industrial production, jobless claims, Sahm rule) is roughly flat to slightly positive.
- Forward-looking and slower data are clearly weaker: the GDPNow nowcast, JOLTS openings and especially consumer sentiment.
- Several of the weak series are stale. GDPNow and JOLTS end in January and real GDP in October 2024, against a February data_end and a March as-of date.

We read this as an economy that has stopped accelerating, with expectations-sensitive data turning first. That is a late-cycle shape, not steady expansion.

Inflation is the reason for the qualifier. Remember the sign convention: the negative inflation score means price pressure, not calm. Core CPI and core PCE remain above historical norms. Short-horizon expectations, Michigan 1-year and 5-year breakevens, are the weakest readings in the dimension, consistent with tariff-driven price fears. Long-run 5y5y expectations stay anchored.

Monetary policy shows the level-versus-direction distinction:
- The Fed cut through late 2024, and the target-range change scores clearly easing.
- The policy rate, real yields and ongoing balance-sheet runoff remain restrictive.
- The curve has only recently left inversion. We treat that as a late-cycle marker, not a recession signal.

With inflation expectations rising, further easing is constrained. That is the classic late-cycle squeeze.

Financial conditions are the main counterweight. Credit spreads are tight, NFCI and the stress indices are benign, and only the strong dollar leans against them. Because financial conditions lead activity, they argue against an imminent recession and anchor the lower end of our 20-35% recession probability range. These readings run only through February, however. Any March widening in spreads or rise in volatility would be the first signal to cut confidence further and move the risk read toward contraction.

Two notes on the inputs. First, the prompt says the label has held for 2 of the last 13 months. The regime path actually shows late_cycle in 12 of 13 months, broken only by a one-month expansion print in December 2024, so the 2 appears to count the current consecutive run. The regime is persistent but sits near a threshold. Second, the growth momentum figure of +0.087 is labelled as spanning 362 months, which is likely a labelling artifact. We give it little weight against the visible split in the table. All series come from latest vintages, which is appropriate for a live run.

Governing policy is config/ips.yaml, which is ratified.

## Key risks

- Tariff escalation lifting near-term inflation while hitting confidence and capex, pushing the regime toward stagflation
- Soft-data weakness (sentiment, JOLTS, GDPNow) spreading into payrolls and unemployment; watch claims and the Sahm indicator
- Financial conditions tightening from February's loose reading: a March volatility spike or credit-spread widening would lead activity lower
- The Fed staying on hold longer because of inflation expectations, keeping real rates restrictive into a slowdown
- Stale coverage: GDP data end in October 2024 and GDPNow and JOLTS in January, so the growth composite may lag a turning point
- Growth composite sitting essentially on the threshold, so the label could flip to expansion or a contraction regime on small revisions

## Provenance

- Scored history: 1995-01-31 to 2025-02-28 (362 months)
- Point-in-time scoring: no (latest vintage)
- Datasets: macro/fred_observations
- Model: claude-opus-5-5 (effort high), $0.0902
