# CMA method candidates as of 2025-03-31

Arithmetic expected annual return, nominal, percent; 3-year horizon. A dash means the method does not apply or lacks data (reasons below). Current regime: late_cycle; Black-Litterman risk aversion: 2.50.

| Asset | Vol | Hist | Regime | BL | Gordon | CAPE | Survey | Yield | Blend | Range |
|---|---|---|---|---|---|---|---|---|---|---|
| us_large_cap | 14.9 | 12.6 | 11.2 | 8.5 | 4.4 | 6.1 | 8.1 | - | 8.3 | 4.4-12.6 |
| us_small_cap | 19.6 | 12.3 | 10.6 | 9.0 | 8.0 | - | - | - | 10.1 | 8.0-12.3 |
| us_value | 15.0 | 11.9 | 10.3 | 8.2 | 9.9 | 9.3 | - | - | 10.0 | 8.2-11.9 |
| us_growth | 16.9 | 13.5 | 11.9 | 8.8 | 7.6 | 6.1 | - | - | 9.8 | 6.1-13.5 |
| intl_developed | 16.2 | 8.0 | 7.1 | 8.2 | 8.7 | 9.4 | - | - | 8.2 | 7.1-9.4 |
| emerging_markets | 22.3 | 10.7 | 9.0 | 9.1 | 9.8 | 11.4 | - | - | 10.0 | 9.0-11.4 |
| short_treasuries | 1.7 | 5.1 | 4.9 | 4.2 | - | - | - | 4.0 | 4.3 | 4.0-5.1 |
| intermediate_treasuries | 6.5 | 6.9 | 6.1 | 4.3 | - | - | 4.2 | 4.4 | 4.9 | 4.2-6.9 |
| long_treasuries | 12.5 | 7.7 | 6.4 | 4.4 | - | - | - | 5.4 | 5.7 | 4.4-7.7 |
| ig_corporates | 7.2 | 7.2 | 6.2 | 5.2 | - | - | - | 5.3 | 5.7 | 5.2-7.2 |
| hy_corporates | 8.6 | 8.1 | 6.9 | 6.0 | - | - | - | 5.3 | 6.2 | 5.3-8.1 |
| intl_sovereigns | 8.5 | 5.7 | 4.3 | 5.3 | - | - | - | 3.4 | 4.5 | 3.4-5.7 |
| intl_corporates | 9.2 | 6.4 | 4.9 | 5.6 | - | - | - | 4.8 | 5.4 | 4.8-6.4 |
| usd_em_debt | 14.3 | 10.8 | 9.9 | 6.8 | - | - | - | 5.8 | 7.7 | 5.8-10.8 |
| reits | 19.2 | 12.6 | 10.7 | 7.9 | 7.9 | 6.2 | - | - | 9.5 | 6.2-12.6 |
| gold | 17.5 | 8.3 | 10.3 | 5.3 | - | - | - | - | 8.0 | 5.3-10.3 |
| commodities | 19.0 | 5.7 | 7.8 | 6.1 | - | - | - | - | 6.5 | 5.7-7.8 |
| cash | 0.6 | 4.1 | 4.1 | 4.2 | - | - | 3.2 | 4.2 | 4.0 | 3.2-4.2 |

## Rationales

### us_large_cap

- **historical_erp** 12.60% (confidence 0.50): +8.40% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 11.21% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +6.48% a year (all months +8.00%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 8.49% (confidence 0.40): Equilibrium excess return +4.29% at a 49.7% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 4.45% (confidence 0.60): 1.11% dividends +1.45% net buybacks + 2.1% real growth + 2.3% inflation -3.62% valuation change + 1.10% variance add-back (net payout from WRDS 2025-02; CAPE 37.7 reverting to 26.1 over 10y).
- **implied_erp_cape** 6.05% (confidence 0.50): 2.65% real earnings yield (1/CAPE, CAPE 37.7) + 2.3% expected inflation + 1.10% variance add-back.
- **survey_consensus** 8.10% (confidence 0.50): SPF median STOCK10 7.00% a year over 10 years + 1.10% variance add-back.
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 8.25% (confidence 0.49): Confidence-weighted average of 6 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 14%, inverse_gordon 21%, implied_erp_cape 17%, survey_consensus 17%.

### us_small_cap

- **historical_erp** 12.26% (confidence 0.50): +8.06% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 10.61% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.58% a year (all months +7.94%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 9.04% (confidence 0.40): Equilibrium excess return +4.84% at a 5.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 8.04% (confidence 0.42): 1.46% dividends +0.25% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.93% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0).
- **implied_erp_cape** unavailable: aggregate earnings are negative (WRDS 2025-02) and there is no fund snapshot
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 10.09% (confidence 0.43): Confidence-weighted average of 4 methods: historical_erp 29%, regime_adjusted 23%, bl_equilibrium 23%, inverse_gordon 24%.

### us_value

- **historical_erp** 11.89% (confidence 0.50): +7.69% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 10.27% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.41% a year (all months +7.31%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 8.24% (confidence 0.40): Equilibrium excess return +4.04% at a 4.9% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 9.89% (confidence 0.42): 2.00% dividends +2.37% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.13% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0).
- **implied_erp_cape** 9.33% (confidence 0.35): 5.90% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.13% variance add-back.
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 10.03% (confidence 0.42): Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%.

### us_growth

- **historical_erp** 13.45% (confidence 0.50): +9.25% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 11.94% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +7.28% a year (all months +8.59%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 8.76% (confidence 0.40): Equilibrium excess return +4.56% at a 8.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 7.62% (confidence 0.42): 0.76% dividends +1.04% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.42% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0).
- **implied_erp_cape** 6.06% (confidence 0.35): 2.34% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.42% variance add-back.
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 9.82% (confidence 0.42): Confidence-weighted average of 5 methods: historical_erp 24%, regime_adjusted 19%, bl_equilibrium 19%, inverse_gordon 20%, implied_erp_cape 17%.

### intl_developed

- **historical_erp** 7.96% (confidence 0.50): +3.76% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 7.08% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +2.26% a year (all months +4.02%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 8.23% (confidence 0.40): Equilibrium excess return +4.03% at a 4.5% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 8.72% (confidence 0.29): 3.01% dividends +0.00% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.31% variance add-back (dividends from WRDS 2025-02; no buyback data; no long valuation history, drift 0).
- **implied_erp_cape** 9.45% (confidence 0.35): 5.84% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 1.31% variance add-back.
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 8.22% (confidence 0.40): Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%.

### emerging_markets

- **historical_erp** 10.72% (confidence 0.50): +6.52% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 9.01% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +4.31% a year (all months +5.72%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 9.14% (confidence 0.40): Equilibrium excess return +4.94% at a 1.3% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 9.83% (confidence 0.29): 2.94% dividends +0.00% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 2.49% variance add-back (dividends from WRDS 2025-02; no buyback data; no long valuation history, drift 0).
- **implied_erp_cape** 11.43% (confidence 0.35): 6.64% real earnings yield (aggregate earnings yield from WRDS 2025-02) + 2.3% expected inflation + 2.49% variance add-back.
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** unavailable: not applicable to equity
- **auto_blend** 10.04% (confidence 0.40): Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 15%, implied_erp_cape 18%.

### short_treasuries

- **historical_erp** 5.14% (confidence 0.30): +0.94% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 4.86% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.60% a year (all months +0.77%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 4.20% (confidence 0.40): Equilibrium excess return -0.00% at a 1.8% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 3.96% (confidence 0.80): 3.95% starting yield - 0.00% expected credit loss + 0.01% variance add-back (mean of DGS1, DGS2, DGS3).
- **auto_blend** 4.35% (confidence 0.54): Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%.

### intermediate_treasuries

- **historical_erp** 6.87% (confidence 0.30): +2.67% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 6.08% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.48% a year (all months +2.62%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 4.29% (confidence 0.40): Equilibrium excess return +0.09% at a 2.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** 4.21% (confidence 0.50): SPF median BOND10 4.00% a year over 10 years + 0.21% variance add-back.
- **yield_building_block** 4.40% (confidence 0.80): 4.19% starting yield - 0.00% expected credit loss + 0.21% variance add-back (mean of DGS7, DGS10).
- **auto_blend** 4.86% (confidence 0.53): Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%.

### long_treasuries

- **historical_erp** 7.73% (confidence 0.30): +3.53% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 6.39% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.33% a year (all months +3.79%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 4.35% (confidence 0.40): Equilibrium excess return +0.15% at a 4.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 5.43% (confidence 0.80): 4.64% starting yield - 0.00% expected credit loss + 0.79% variance add-back (mean of DGS20, DGS30).
- **auto_blend** 5.72% (confidence 0.54): Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%.

### ig_corporates

- **historical_erp** 7.16% (confidence 0.30): +2.96% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 6.22% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +1.55% a year (all months +2.88%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 5.19% (confidence 0.40): Equilibrium excess return +0.99% at a 2.4% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 5.31% (confidence 0.80): 5.15% starting yield - 0.10% expected credit loss + 0.26% variance add-back (mean of BAMLC0A0CMEY).
- **auto_blend** 5.73% (confidence 0.54): Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%.

### hy_corporates

- **historical_erp** 8.11% (confidence 0.30): +3.91% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 6.91% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +2.34% a year (all months +3.38%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 6.00% (confidence 0.40): Equilibrium excess return +1.80% at a 1.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 5.34% (confidence 0.80): 7.47% starting yield - 2.50% expected credit loss + 0.37% variance add-back (mean of BAMLH0A0HYM2EY).
- **auto_blend** 6.19% (confidence 0.54): Confidence-weighted average of 4 methods: historical_erp 17%, regime_adjusted 14%, bl_equilibrium 23%, yield_building_block 46%.

### intl_sovereigns

- **historical_erp** 5.68% (confidence 0.30): +1.48% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 4.29% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.20% a year (all months +0.63%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 5.26% (confidence 0.40): Equilibrium excess return +1.06% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 3.36% (confidence 0.48): 3.00% starting yield - 0.00% expected credit loss + 0.36% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01JPM156N, IRLTLT01GBM156N, IRLTLT01FRM156N, IRLTLT01CAM156N; local-currency yield on an unhedged USD holding).
- **auto_blend** 4.54% (confidence 0.38): Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%.

### intl_corporates

- **historical_erp** 6.37% (confidence 0.30): +2.17% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 4.91% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +0.36% a year (all months +1.36%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 5.61% (confidence 0.40): Equilibrium excess return +1.41% at a 0.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 4.84% (confidence 0.48): 3.57% starting yield + 0.94% spread - 0.10% expected credit loss + 0.43% variance add-back (mean of IRLTLT01DEM156N, IRLTLT01GBM156N; + BAMLC0A0CM spread; local-currency yield on an unhedged USD holding).
- **auto_blend** 5.39% (confidence 0.38): Confidence-weighted average of 4 methods: historical_erp 21%, regime_adjusted 17%, bl_equilibrium 28%, yield_building_block 34%.

### usd_em_debt

- **historical_erp** 10.78% (confidence 0.30): +6.58% mean excess return over T-bills across 381 months since 1993-06, plus the 4.20% T-bill yield.
- **regime_adjusted** 9.90% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.27% a year (all months +6.50%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 6.75% (confidence 0.40): Equilibrium excess return +2.55% at a 1.2% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to fixed_income
- **implied_erp_cape** unavailable: not applicable to fixed_income
- **survey_consensus** unavailable: no public consensus forecast for this asset; the judge may use the macro agent's view instead (the paper's alternative)
- **yield_building_block** 5.77% (confidence 0.56): 5.75% starting yield - 1.00% expected credit loss + 1.02% variance add-back (mean of BAMLEMCBPIEY; proxy yield).
- **auto_blend** 7.71% (confidence 0.41): Confidence-weighted average of 4 methods: historical_erp 20%, regime_adjusted 17%, bl_equilibrium 26%, yield_building_block 37%.

### reits

- **historical_erp** 12.55% (confidence 0.50): +8.35% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 10.69% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +5.35% a year (all months +8.61%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 7.95% (confidence 0.40): Equilibrium excess return +3.75% at a 2.8% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** 7.87% (confidence 0.42): 3.49% dividends -1.87% net buybacks + 2.1% real growth + 2.3% inflation +0.00% valuation change + 1.85% variance add-back (net payout from WRDS 2025-02; no long valuation history, drift 0).
- **implied_erp_cape** 6.20% (confidence 0.21): 2.05% real earnings yield (aggregate earnings yield from WRDS 2025-02; REIT earnings are net of depreciation, so this understates) + 2.3% expected inflation + 1.85% variance add-back.
- **survey_consensus** unavailable: not applicable to real_assets
- **yield_building_block** unavailable: not applicable to real_assets
- **auto_blend** 9.50% (confidence 0.41): Confidence-weighted average of 5 methods: historical_erp 26%, regime_adjusted 21%, bl_equilibrium 21%, inverse_gordon 22%, implied_erp_cape 11%.

### gold

- **historical_erp** 8.28% (confidence 0.50): +4.08% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 10.32% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +6.37% a year (all months +5.66%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 5.31% (confidence 0.40): Equilibrium excess return +1.11% at a 6.6% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to real_assets
- **implied_erp_cape** unavailable: not applicable to real_assets
- **survey_consensus** unavailable: not applicable to real_assets
- **yield_building_block** unavailable: not applicable to real_assets
- **auto_blend** 7.99% (confidence 0.44): Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%.

### commodities

- **historical_erp** 5.70% (confidence 0.50): +1.50% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 7.82% (confidence 0.40): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged +3.77% a year (all months +3.33%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 6.06% (confidence 0.40): Equilibrium excess return +1.86% at a 0.1% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to real_assets
- **implied_erp_cape** unavailable: not applicable to real_assets
- **survey_consensus** unavailable: not applicable to real_assets
- **yield_building_block** unavailable: not applicable to real_assets
- **auto_blend** 6.46% (confidence 0.44): Confidence-weighted average of 3 methods: historical_erp 38%, regime_adjusted 31%, bl_equilibrium 31%.

### cash

- **historical_erp** 4.10% (confidence 0.30): -0.10% mean excess return over T-bills across 422 months since 1990-01, plus the 4.20% T-bill yield.
- **regime_adjusted** 4.12% (confidence 0.25): After the 111 past months labelled late_cycle, excess returns over the next 3 years averaged -0.08% a year (all months -0.09%); credibility weight 0.65, plus 4.20% T-bill.
- **bl_equilibrium** 4.20% (confidence 0.40): Equilibrium excess return +0.00% at a 3.0% market weight and risk aversion 2.50, plus 4.20% T-bill. Weights are ETF sizes (CRSP market value, 2025-02-28), a proxy for asset-class size.
- **inverse_gordon** unavailable: not applicable to cash
- **implied_erp_cape** unavailable: not applicable to cash
- **survey_consensus** 3.17% (confidence 0.50): SPF median BILL10 3.17% a year over 10 years + 0.00% variance add-back.
- **yield_building_block** 4.20% (confidence 0.80): 4.20% starting yield - 0.00% expected credit loss + 0.00% variance add-back (mean of DTB3).
- **auto_blend** 3.95% (confidence 0.53): Confidence-weighted average of 5 methods: historical_erp 13%, regime_adjusted 11%, bl_equilibrium 18%, survey_consensus 22%, yield_building_block 36%.

Method definitions and caveats: `src/saa/skills/cma_methods/SKILL.md`.
