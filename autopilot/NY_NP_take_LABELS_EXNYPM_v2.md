# NY_NP_take_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule (plain vote on lines_vote, K = 5) of bundle_every_second_NP_take_v0, action take_runner = close the runner (the half left after the half sale, taken as half of the lots) at the fire second instead of at the base exit. Value = TAPE PROXY: 0.5 x lots x 20 x R x (open result at the fire second - open result at the base exit second), no fees, no slippage; positive = the trade gave back and taking paid. Out of fold (5 month folds). Labels, not tests (no test is a gate). Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | post-half trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 690 | 126 | 0.183 | -32447 |
| LOW | last 8 weeks (from 2026-10-19) | 95 | 14 | 0.147 | +110 |
| LOW | 2024-07..2025-12 | 1006 | 145 | 0.144 | -5267 |
| MEDIUM | 2026 | 690 | 246 | 0.357 | -40447 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 95 | 36 | 0.379 | -5787 |
| MEDIUM | 2024-07..2025-12 | 1006 | 296 | 0.294 | -23360 |
| HIGH | 2026 | 690 | 349 | 0.506 | -23845 |
| HIGH | last 8 weeks (from 2026-10-19) | 95 | 49 | 0.516 | -1452 |
| HIGH | 2024-07..2025-12 | 1006 | 463 | 0.46 | -35277 |
- LOW worst day, 2026: base -1235 (2026-04-14) -> with the committee -980 (2026-09-22); with [hindsight ceiling, not causal] random timing on the same trades -930
- LOW worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 1200 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 1200
- LOW months (n committee / random): 2024-07 n4 +112 / +942; 2024-08 n7 +3657 / +5738; 2024-09 n5 -5557 / -7926; 2024-10 n6 +1462 / +4963; 2024-11 n8 -1407 / +1260; 2024-12 n11 -707 / +2436; 2025-01 n7 +712 / +2327; 2025-02 n9 -2380 / +1230; 2025-03 n8 -1817 / +2323; 2025-04 n13 +2152 / +7211; 2025-05 n15 +772 / +5480; 2025-06 n4 +190 / +2837; 2025-07 n8 -234 / +1332; 2025-08 n9 +912 / +2577; 2025-09 n6 -4287 / -463; 2025-10 n9 -842 / +3963; 2025-11 n4 +660 / +2825; 2025-12 n12 +1335 / +2135; 2026-01 n13 -3200 / -1309; 2026-02 n12 -3402 / +324; 2026-03 n13 -1380 / +3993; 2026-04 n9 -365 / +5260; 2026-05 n11 -4790 / +154; 2026-06 n9 +1975 / +3583; 2026-07 n20 -17350 / -7605; 2026-08 n4 +3392 / +3531; 2026-09 n11 +552 / +4001; 2026-10 n15 -6212 / -1861; 2026-11 n6 +1922 / +3229; 2026-12 n3 -3590 / -2556
- MEDIUM worst day, 2026: base -1235 (2026-04-14) -> with the committee -995 (2026-09-15); with [hindsight ceiling, not causal] random timing on the same trades -520
- MEDIUM worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 1200 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 1200
- MEDIUM months (n committee / random): 2024-07 n11 -2412 / +2614; 2024-08 n17 +4780 / +9114; 2024-09 n15 -1937 / -5768; 2024-10 n8 +2142 / +4806; 2024-11 n13 -867 / +1423; 2024-12 n19 +1437 / +5683; 2025-01 n12 -1477 / +2506; 2025-02 n16 -349 / +1345; 2025-03 n19 +2450 / +10252; 2025-04 n24 -7710 / +1092; 2025-05 n26 -6047 / +2193; 2025-06 n14 -3535 / +2742; 2025-07 n15 -2860 / +2235; 2025-08 n16 -1072 / +2880; 2025-09 n12 -2230 / +1138; 2025-10 n20 +79 / +6124; 2025-11 n12 +1552 / +10025; 2025-12 n27 -5302 / -649; 2026-01 n18 -2 / +654; 2026-02 n19 -232 / +4174; 2026-03 n27 -8105 / +1289; 2026-04 n15 +4227 / +7228; 2026-05 n26 -6992 / +1692; 2026-06 n20 +3580 / +8196; 2026-07 n30 -12645 / -3130; 2026-08 n12 +1035 / +3139; 2026-09 n23 +240 / +6343; 2026-10 n39 -15682 / -2076; 2026-11 n13 -920 / +4564; 2026-12 n4 -4950 / -3714
- HIGH worst day, 2026: base -1235 (2026-04-14) -> with the committee -575 (2026-09-22); with [hindsight ceiling, not causal] random timing on the same trades -470
- HIGH worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 1200 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 1200
- HIGH months (n committee / random): 2024-07 n24 -3972 / +2252; 2024-08 n25 +4610 / +7073; 2024-09 n22 -9510 / -7027; 2024-10 n22 +7500 / +10854; 2024-11 n19 +85 / +939; 2024-12 n27 +6667 / +7970; 2025-01 n18 -2212 / +1182; 2025-02 n30 -2135 / +3117; 2025-03 n30 -910 / +6688; 2025-04 n37 -15565 / -3026; 2025-05 n32 -5375 / +2022; 2025-06 n24 -5140 / +792; 2025-07 n24 +1580 / +2491; 2025-08 n25 -4565 / +49; 2025-09 n15 -687 / +1748; 2025-10 n27 +4717 / +6389; 2025-11 n28 -4272 / +10856; 2025-12 n34 -6092 / -130; 2026-01 n28 -5715 / -2496; 2026-02 n30 -2645 / +2666; 2026-03 n36 -5110 / +5202; 2026-04 n22 +5820 / +8304; 2026-05 n41 -1697 / +5973; 2026-06 n34 +3412 / +11285; 2026-07 n38 -7064 / -3896; 2026-08 n18 +1222 / +2445; 2026-09 n25 +3320 / +6615; 2026-10 n52 -10092 / -1338; 2026-11 n20 -25 / +7000; 2026-12 n5 -5270 / -4719
## Caveats
The random-timing and first-second columns use the trades the committee flagged, so they measure selection; a feasible random-timing control that does not use the fire second to pick trades is EX-GATE's exact run. Runner size 0.5 of the lots is my reading of the half sale; the exact engine value is EX-GATE's label. Trades missing from the cut table (5 of them) use the median lots and a zero base in the day totals. Hindsight act rate target: 0.319 per trade.


### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | take at the first post-half second, same trades |
|---|---|---|---|---|
| LOW | 2026 | 126 | +10744 | +43617 |
| LOW | last 8 weeks (from 2026-10-19) | 14 | +2368 | +10260 |
| LOW | 2024-07..2025-12 | 145 | +41197 | +75970 |
| MEDIUM | 2026 | 246 | +28360 | +81545 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 36 | +4183 | +13602 |
| MEDIUM | 2024-07..2025-12 | 296 | +59762 | +109892 |
| HIGH | 2026 | 349 | +37043 | +82422 |
| HIGH | last 8 weeks (from 2026-10-19) | 49 | +5681 | +13435 |
| HIGH | 2024-07..2025-12 | 463 | +54243 | +106325 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
