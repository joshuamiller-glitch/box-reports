# WALK_FORWARD_BOOTSTRAP_EXGATE_v1 (EX-GATE; is the model better than the rule and the table? bootstrap of the test months; research only)
Measured: from the walk-forward at the rule's count (WALK_FORWARD_MODEL_VS_RULE_VS_TABLE_EXGATE_v1 / the EXT run, same months): the test months are resampled with replacement 5,000 times; for each draw the pooled right share (full stops among the flagged, summed over the drawn months) of the shipped 2-member committee (seed 1) minus the rule, minus the (book, side) table and minus the book x 30-minute bucket table. 90% interval = 5th to 95th percentile of the draws; P(>0) = share of draws with a positive difference. Months are the unit (22-23 per session in all test months; 7-8 in the last six test months), so the interval is about month-to-month spread, not about trades. Windows 6 and 12 months.
| session | window | months | committee - rule: mean (90% interval), P(>0) | committee - (book, side) table | committee - bucket table |
|---|---|---|---|---|---|
| ASIA | 6 (all) | 23 | +0.300 (+0.254, +0.345), 1.00 | +0.021 (-0.002, +0.044), 0.93 | +0.265 (+0.236, +0.293), 1.00 |
| ASIA | 6 (last six) | 8 | +0.362 (+0.272, +0.446), 1.00 | +0.023 (+0.005, +0.042), 0.99 | +0.292 (+0.250, +0.335), 1.00 |
| ASIA | 12 (all) | 17 | +0.303 (+0.243, +0.362), 1.00 | +0.026 (+0.008, +0.044), 0.99 | +0.129 (+0.098, +0.156), 1.00 |
| ASIA | 12 (last six) | 8 | +0.362 (+0.270, +0.452), 1.00 | +0.034 (+0.016, +0.052), 1.00 | +0.171 (+0.144, +0.193), 1.00 |
| NYAM | 6 (all) | 22 | +0.170 (+0.132, +0.207), 1.00 | +0.038 (+0.011, +0.065), 0.99 | +0.024 (+0.007, +0.042), 0.99 |
| NYAM | 6 (last six) | 7 | +0.133 (+0.081, +0.186), 1.00 | +0.004 (-0.046, +0.053), 0.55 | +0.021 (-0.014, +0.059), 0.82 |
| NYAM | 12 (all) | 16 | +0.154 (+0.115, +0.195), 1.00 | +0.002 (-0.024, +0.027), 0.57 | +0.004 (-0.022, +0.028), 0.61 |
| NYAM | 12 (last six) | 7 | +0.124 (+0.077, +0.174), 1.00 | -0.019 (-0.063, +0.020), 0.23 | -0.005 (-0.046, +0.035), 0.44 |
| NYPM | 6 (all) | 22 | +0.124 (+0.103, +0.144), 1.00 | +0.046 (+0.026, +0.067), 1.00 | +0.096 (+0.077, +0.115), 1.00 |
| NYPM | 6 (last six) | 7 | +0.152 (+0.132, +0.172), 1.00 | +0.065 (+0.030, +0.115), 1.00 | +0.104 (+0.070, +0.144), 1.00 |
| NYPM | 12 (all) | 16 | +0.154 (+0.137, +0.171), 1.00 | +0.061 (+0.037, +0.086), 1.00 | +0.052 (+0.035, +0.070), 1.00 |
| NYPM | 12 (last six) | 7 | +0.155 (+0.135, +0.181), 1.00 | +0.054 (+0.014, +0.099), 0.99 | +0.047 (+0.021, +0.077), 1.00 |
| LONDON | 6 (all) | 22 | +0.083 (+0.062, +0.105), 1.00 | +0.007 (-0.003, +0.018), 0.87 | +0.100 (+0.081, +0.118), 1.00 |
| LONDON | 6 (last six) | 7 | +0.079 (+0.037, +0.125), 1.00 | -0.021 (-0.033, -0.009), 0.00 | +0.118 (+0.083, +0.157), 1.00 |
| LONDON | 12 (all) | 16 | +0.078 (+0.056, +0.101), 1.00 | +0.006 (-0.005, +0.017), 0.80 | +0.067 (+0.046, +0.088), 1.00 |
| LONDON | 12 (last six) | 7 | +0.083 (+0.040, +0.130), 1.00 | -0.012 (-0.022, -0.002), 0.02 | +0.074 (+0.049, +0.103), 1.00 |

Reading (from the table): committee minus RULE: the 90% interval is above zero in every session, window and period (Asia +0.30, NY AM +0.15 to +0.17, NY PM +0.12 to +0.15, London +0.08); that is the firm answer: the model is better than the rule. Committee minus the (book, side) TABLE: NY PM above zero in all four cells (+0.05 to +0.07); Asia above zero in 3 of 4 (+0.02 to +0.03; the all-months 6-month window just includes zero, -0.002); NY AM above zero only on the 6-month window over all months (+0.04) and about zero elsewhere (+0.00, the last six months -0.02 to +0.00: no edge); London includes zero over all months (+0.01) and the TABLE is better in the last six months (-0.02 to -0.01, interval below zero). So: better than the plain table on Asia and NY PM (small, +0.02 to +0.07), not distinguishable on NY AM, and the table wins London recently. Committee minus the BUCKET table: above zero on Asia, NY PM, London (+0.05 to +0.29), about +0.00 to +0.02 on NY AM (the bucket table is level with the model there). Months are the unit; 7-8 months in the last-six rows are thin.
