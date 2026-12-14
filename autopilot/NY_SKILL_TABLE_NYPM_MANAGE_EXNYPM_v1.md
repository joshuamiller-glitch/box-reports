# NY_SKILL_TABLE_NYPM_MANAGE_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): what the NY PM manage pack 1 lines isolate, OUT OF FOLD
Tape values (EX-GATE bare labels _v2, net of the per-act cost, usd per initial lot), NOT engine-calibrated. Not a gate: a statement of what the lines isolate. Rows = every wall second of the NY PM bare trades (roll-day trades excluded), score = the member's out-of-fold raw output (Spearman, decile lift) or its calibrated score (lines). The sells are derived (fraction x the close score): their rank statistics equal the close ones.
## 1. Rank skill per member and action (all available rows; Spearman on every 7th row)
| action | member | rows | Spearman with own value | mean own value, top 10% by score ($/lot) | mean own value, all rows ($/lot) | lift ($/lot) |
|---|---|---|---|---|---|---|
| close | trees | 5088521 | -0.011 | -43.3 | -49.2 | +5.9 |
| close | linear | 5088521 | +0.025 | -130.8 | -49.2 | -81.7 |
| close | knn | 5088521 | +0.030 | -50.8 | -49.2 | -1.7 |
| close | maha | 5088521 | +0.048 | -51.7 | -49.2 | -2.6 |
| close | committee (mean of the voters) | 5088521 | +0.051 | -25.3 | -49.2 | +23.9 |
| stop_entry | trees | 5088521 | +0.013 | -22.1 | -25.1 | +2.9 |
| stop_entry | linear | 5088521 | +0.036 | -40.3 | -25.1 | -15.2 |
| stop_entry | knn | 5088521 | +0.016 | -98.5 | -25.1 | -73.4 |
| stop_entry | committee (mean of the voters) | 5088521 | +0.035 | -27.2 | -25.1 | -2.1 |
| tighten_1 | trees | 5088521 | +0.008 | -89.3 | -17.5 | -71.7 |
| tighten_1 | linear | 5088521 | +0.068 | -91.1 | -17.5 | -73.6 |
| tighten_1 | knn | 5088521 | +0.078 | -39.2 | -17.5 | -21.7 |
| tighten_1 | committee (mean of the voters) | 5088521 | +0.087 | -40.1 | -17.5 | -22.6 |
| tighten_2 | trees | 5088521 | -0.001 | -115.9 | -24.1 | -91.7 |
| tighten_2 | linear | 5088521 | +0.037 | -64.5 | -24.1 | -40.3 |
| tighten_2 | knn | 5088521 | +0.027 | -32.6 | -24.1 | -8.4 |
| tighten_2 | committee (mean of the voters) | 5088521 | +0.045 | -92.6 | -24.1 | -68.4 |
| sell_third | trees | 5088521 | -0.010 | -8.0 | -18.5 | +10.4 |
| sell_third | linear | 5088521 | +0.019 | -39.0 | -18.5 | -20.5 |
| sell_third | knn | 5088521 | +0.032 | -18.5 | -18.5 | -0.1 |
| sell_third | maha | 5088521 | +0.045 | -15.7 | -18.5 | +2.8 |
| sell_third | committee (mean of the voters) | 5088521 | +0.035 | -22.0 | -18.5 | -3.6 |
| sell_half | trees | 5088521 | -0.011 | -18.3 | -27.0 | +8.7 |
| sell_half | linear | 5088521 | +0.021 | -62.7 | -27.0 | -35.6 |
| sell_half | knn | 5088521 | +0.035 | -21.9 | -27.0 | +5.2 |
| sell_half | maha | 5088521 | +0.049 | -28.9 | -27.0 | -1.9 |
| sell_half | committee (mean of the voters) | 5088521 | +0.038 | -33.7 | -27.0 | -6.6 |
| sell_two_thirds | trees | 5088521 | -0.011 | -27.3 | -36.0 | +8.7 |
| sell_two_thirds | linear | 5088521 | +0.023 | -87.2 | -36.0 | -51.2 |
| sell_two_thirds | knn | 5088521 | +0.030 | -36.9 | -36.0 | -0.9 |
| sell_two_thirds | maha | 5088521 | +0.047 | -35.8 | -36.0 | +0.2 |
| sell_two_thirds | committee (mean of the voters) | 5088521 | +0.035 | -50.0 | -36.0 | -14.0 |
## 2. Rows above the vote line against below, per dial (all rows): the vote = at least S members above their own line
| action | dial | share of rows above | mean own value above ($/lot) | mean own value below ($/lot) | difference |
|---|---|---|---|---|---|
| close | XLOW | 0.014 | -416.1 | -44.1 | -372.0 |
| close | LOW | 0.043 | -85.0 | -47.6 | -37.4 |
| close | MEDIUM | 0.200 | -60.5 | -46.3 | -14.2 |
| close | HIGH | 0.690 | -65.7 | -12.4 | -53.2 |
| stop_entry | XLOW | 0.016 | -359.2 | -19.7 | -339.5 |
| stop_entry | LOW | 0.046 | -116.7 | -20.6 | -96.1 |
| stop_entry | MEDIUM | 0.139 | -6.0 | -28.2 | +22.2 |
| stop_entry | HIGH | 0.291 | -10.0 | -31.3 | +21.3 |
| tighten_1 | XLOW | 0.005 | -127.7 | -17.0 | -110.6 |
| tighten_1 | LOW | 0.012 | -343.3 | -13.6 | -329.8 |
| tighten_1 | MEDIUM | 0.025 | -211.4 | -12.5 | -198.9 |
| tighten_1 | HIGH | 0.046 | -135.6 | -11.8 | -123.8 |
| tighten_2 | XLOW | 0.009 | -429.0 | -20.4 | -408.6 |
| tighten_2 | LOW | 0.023 | -288.3 | -18.0 | -270.3 |
| tighten_2 | MEDIUM | 0.066 | -98.2 | -18.9 | -79.3 |
| tighten_2 | HIGH | 0.138 | -46.9 | -20.5 | -26.3 |
| sell_third | XLOW | 0.015 | -125.5 | -16.8 | -108.7 |
| sell_third | LOW | 0.044 | -77.2 | -15.8 | -61.5 |
| sell_third | MEDIUM | 0.123 | -47.8 | -14.4 | -33.4 |
| sell_third | HIGH | 0.257 | -31.1 | -14.1 | -17.1 |
| sell_half | XLOW | 0.020 | -184.0 | -23.8 | -160.2 |
| sell_half | LOW | 0.052 | -111.1 | -22.4 | -88.7 |
| sell_half | MEDIUM | 0.155 | -66.2 | -19.8 | -46.3 |
| sell_half | HIGH | 0.321 | -41.2 | -20.4 | -20.8 |
| sell_two_thirds | XLOW | 0.026 | -238.1 | -30.7 | -207.5 |
| sell_two_thirds | LOW | 0.079 | -144.6 | -26.7 | -117.9 |
| sell_two_thirds | MEDIUM | 0.246 | -70.7 | -24.7 | -46.0 |
| sell_two_thirds | HIGH | 0.651 | -38.6 | -31.2 | -7.4 |
## 3. The committee's first-fire rows per dial (the second the action first fires in a trade): mean own value at the fire against the mean over all rows
| action | dial | trades fired | mean own value at the fire ($/lot) | mean own value, all rows ($/lot) | share of fires with value > 0 |
|---|---|---|---|---|---|
| close | XLOW | 434 | -114.4 | -49.2 | 0.615 |
| close | LOW | 866 | -144.2 | -49.2 | 0.603 |
| close | MEDIUM | 1734 | -95.0 | -49.2 | 0.583 |
| close | HIGH | 2478 | -79.0 | -49.2 | 0.545 |
| stop_entry | XLOW | 311 | -202.7 | -25.1 | 0.550 |
| stop_entry | LOW | 622 | -70.9 | -25.1 | 0.571 |
| stop_entry | MEDIUM | 1268 | -61.3 | -25.1 | 0.556 |
| stop_entry | HIGH | 1869 | -71.9 | -25.1 | 0.538 |
| tighten_1 | XLOW | 156 | -140.5 | -17.5 | 0.564 |
| tighten_1 | LOW | 334 | -15.5 | -17.5 | 0.596 |
| tighten_1 | MEDIUM | 606 | -53.7 | -17.5 | 0.550 |
| tighten_1 | HIGH | 909 | -44.6 | -17.5 | 0.512 |
| tighten_2 | XLOW | 249 | -145.2 | -24.1 | 0.550 |
| tighten_2 | LOW | 498 | -8.2 | -24.1 | 0.558 |
| tighten_2 | MEDIUM | 994 | -44.5 | -24.1 | 0.525 |
| tighten_2 | HIGH | 1493 | -26.4 | -24.1 | 0.509 |
| sell_third | XLOW | 273 | -57.9 | -18.5 | 0.538 |
| sell_third | LOW | 547 | -34.4 | -18.5 | 0.558 |
| sell_third | MEDIUM | 1095 | -30.1 | -18.5 | 0.583 |
| sell_third | HIGH | 1647 | -26.7 | -18.5 | 0.573 |
| sell_half | XLOW | 308 | -62.5 | -27.0 | 0.545 |
| sell_half | LOW | 616 | -67.3 | -27.0 | 0.565 |
| sell_half | MEDIUM | 1233 | -40.2 | -27.0 | 0.590 |
| sell_half | HIGH | 1845 | -48.9 | -27.0 | 0.559 |
| sell_two_thirds | XLOW | 398 | -84.0 | -36.0 | 0.553 |
| sell_two_thirds | LOW | 796 | -92.1 | -36.0 | 0.574 |
| sell_two_thirds | MEDIUM | 1590 | -60.4 | -36.0 | 0.572 |
| sell_two_thirds | HIGH | 2386 | -56.2 | -36.0 | 0.545 |
## Reading (EX-NYPM)
- Rank skill is near zero. Spearman of every member with its own action's value is between -0.01 and +0.09 (committee +0.035 to +0.087); the top decile of the committee score has a LOWER mean value than all rows for stop_entry (-$2), tighten_1 (-$23), tighten_2 (-$68) and the derived sells (-$4 to -$14); only for close is it higher (+$24 per lot above the all-rows mean).
- The mean own value of ALL rows is negative net of the per-act cost (close -$49 per lot, stop_entry -$25, tighten about -$18 to -$24): on average acting is worse than holding to the bare exit; the 52-66% of trades whose best row pays > $1,000 are a hindsight statement, not an average.
- The vote lines isolate rows whose own value is LOWER than the rest at every dial in section 2 (difference negative; the only positive differences are stop_entry at MEDIUM and HIGH, +$22 and +$21), and in section 3 the mean own value at the first fire is below the all-row mean in every row except tighten_1 and tighten_2 at LOW (-15.5 and -8.2 against -17.5 and -24.1).
- The share of first fires with value > 0 is 51-62%, about the share of positive rows (52% for close). So on this table the lines do not isolate better moments to act; they select rows with a larger left tail. This is a statement of what pack 1 lines do on the bare NY PM labels; it is not a promise or a test of the strategy.
