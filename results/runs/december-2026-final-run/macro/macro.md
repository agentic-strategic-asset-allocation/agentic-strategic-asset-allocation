# Macro View

**Regime:** late_cycle borderline late-cycle with sticky inflation and restrictive real policy; the rule-based prior is expansion and growth is flat rather than rolling over  
**Confidence:** low (0.32)  
**Recession probability:** 20–35%  
**As of:** 2026-12-21 (data through 2026-11-30)  
**IPS:** v0.2 (ratified)

## Dimension scores

| dimension | score | indicators | point-in-time | rationale |
|---|---|---|---|---|
| growth | +0.071 | 11 | 0/11 | Barely positive composite: industrial production, retail sales, claims, the unemployment change and the Sahm rule are mildly supportive, while payrolls (highest weight), real GDP and GDPNow are mildly negative. This reads as flat, moderate growth with a soft payroll signal, not a broad expansion. GDP is stale at 2026-07-31. |
| inflation | -0.174 | 9 | 0/9 | Modestly above its history. Realised core PCE and headline PCE (October) are the clearest negatives, and household and Cleveland Fed expectations are elevated. Long-run 5y5y expectations remain anchored, so this is sticky inflation, not de-anchoring. |
| monetary_policy | -0.319 | 7 | 0/7 | The most restrictive dimension. The 10-year real yield is high, the funds rate level is restrictive and the curve is flat against its history. The target-range change is slightly easing, but rising 2-year yields show the market pulling against further easing, so the direction is mixed rather than clearly loosening. |
| financial_conditions | -0.021 | 7 | 0/7 | Neutral composite that hides a split. NFCI, the St. Louis stress index and the Baa-Treasury spread are benign, but high-yield and IG OAS are wide relative to history. Because conditions lead activity, I weight the credit-spread signal for the near-term risk read. |

## Narrative

I classify the US regime as late-cycle, with low confidence (0.32). This departs from the rule-based prior of expansion. The prior came from the expansion rule firing because the late-cycle rule's 'positive growth alongside an inflation or policy squeeze' condition just failed this month. I depart from it for four reasons. First, the deterministic confidence is only 0.37, which by construction means the scores sit near the deciding thresholds. Second, the same rules gave late-cycle in nine of the last thirteen months, including September and October. Third, nothing in the indicator table marks a cyclical turn: growth momentum is only +0.043. Fourth, the shape of the data is late-cycle. Policy is the most restrictive dimension, driven by high real yields, a restrictive funds rate and a flat curve. Inflation remains modestly above its history. Growth is barely positive. The November flip to expansion looks like a threshold crossing rather than a change in regime, and turning points near fixed thresholds are exactly where the rules do worst. I carry the label at low confidence rather than presenting it as crisp.

The growth composite hides a split, but a benign one so far. Payrolls, real GDP and GDPNow are soft. The unemployment change, claims, the Sahm rule, industrial production and retail sales are modestly supportive. This is moderate, flat growth with labour demand cooling at the margin, not a labour market rolling over. Coverage needs a caveat. Data end at 2026-11-30, 21 days before the as-of date, which is a normal lag. However, real GDP is only current to July, and CFNAI, GDPNow, JOLTS, PCE and sentiment end at October, so the growth read rests on monthly proxies. All series come from latest vintages, not point-in-time data. That is appropriate for a live run, but the numbers reflect revised history.

Financial conditions are where I take the near-term risk read, because they lead activity. The headline composite is neutral, and NFCI, the St. Louis stress index and the Baa spread are benign. However, high-yield OAS and, to a lesser extent, IG OAS are wide relative to history. That divergence inside credit is the signal I would watch most closely. Combined with a flat curve and high real yields, it argues against an expansion label. Against that, unemployment, claims and the Sahm rule show no labour-market break. I therefore set the recession probability at 20-35%, slightly below-to-around the §4.1 baseline at the low end, with upside if credit widening broadens.

For downstream agents, the practical message is caution about the label. The regime history oscillates, so regime-adjusted CMAs and regime-conditional statistics should be read with that noise in mind. Signals to watch for a firmer call are:
- credit spreads;
- the 2-year yield's pushback against easing;
- core PCE;
- whether payroll softness reaches unemployment and claims.

The governing IPS (config/ips.yaml) is ratified, so this view operates under fully approved policy.

## Key risks

- High-yield and IG OAS are wide while NFCI and BAA10Y look benign; further credit widening would be the earliest sign of a turn toward recession
- Payroll softness spreading to the unemployment rate, initial claims and the real-time Sahm indicator, which are still benign
- Sticky core PCE and elevated household and 10-year expected inflation could keep real yields high and stall policy easing; rising 2-year yields already hint at this
- Data gaps: real GDP is only current to 2026-07-31, and CFNAI, GDPNow, JOLTS, PCE and sentiment end at October, so the growth read leans on monthly proxies
- Regime whipsaw: the label has flipped between late_cycle and expansion four times in six months, so downstream methods keyed on the label risk turnover driven by threshold noise
- Consumer sentiment is weak while retail sales are firm; a convergence toward sentiment would remove one of growth's main supports

## Provenance

- Scored history: 1995-01-31 to 2026-11-30 (383 months)
- Point-in-time scoring: no (latest vintage)
- Datasets: macro/fred_observations
- Model: claude-opus-5-5 (effort high), $0.1236
