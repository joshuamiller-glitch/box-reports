# NY_NP_take_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule (plain vote on lines_vote, K = 5) of bundle_every_second_NP_take_v1, action take_runner = close the runner (the half left after the half sale, taken as half of the lots) at the fire second instead of at the base exit. Value = TAPE PROXY: 0.5 x lots x 20 x R x (open result at the fire second - open result at the base exit second), no fees, no slippage; positive = the trade gave back and taking paid. Out of fold (5 month folds). Labels, not tests (no test is a gate). Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | post-half trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 703 | 120 | 0.171 | -17442 |
| LOW | last 8 weeks (from 2026-10-19) | 95 | 13 | 0.137 | -5465 |
| LOW | 2024-07..2025-12 | 946 | 143 | 0.151 | -37835 |
| MEDIUM | 2026 | 703 | 249 | 0.354 | -26762 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 95 | 31 | 0.326 | -3802 |
| MEDIUM | 2024-07..2025-12 | 946 | 277 | 0.293 | -42865 |
| HIGH | 2026 | 703 | 345 | 0.491 | -24137 |
| HIGH | last 8 weeks (from 2026-10-19) | 95 | 44 | 0.463 | -8195 |
| HIGH | 2024-07..2025-12 | 946 | 445 | 0.47 | -67880 |
- LOW worst day, 2026: base -1235 (2026-04-14) -> with the committee -1235 (2026-04-14); with [hindsight ceiling, not causal] random timing on the same trades -1235
- LOW worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 1200 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 1200
- LOW months (n committee / random): 2024-07 n4 -802 / -125; 2024-08 n10 -1057 / +2508; 2024-09 n6 -4065 / -3376; 2024-10 n7 +1052 / +3869; 2024-11 n2 -1215 / +500; 2024-12 n6 -440 / +2407; 2025-01 n11 -1947 / +3876; 2025-02 n11 -2457 / +461; 2025-03 n10 -3340 / +3487; 2025-04 n16 -2627 / -1271; 2025-05 n8 -6857 / -558; 2025-06 n11 -494 / +1022; 2025-07 n6 -2002 / -1444; 2025-08 n9 -5655 / -1331; 2025-09 n2 -240 / +40; 2025-10 n13 -4505 / -1290; 2025-12 n11 -1180 / +1269; 2026-01 n12 -3277 / -821; 2026-02 n6 -4795 / -2967; 2026-03 n15 +1267 / +7441; 2026-04 n8 +3220 / +7419; 2026-05 n11 -1425 / +2307; 2026-06 n8 +5842 / +7569; 2026-07 n22 -9795 / -1486; 2026-08 n3 +3910 / +3971; 2026-09 n11 +869 / +4737; 2026-10 n16 -10590 / -4255; 2026-11 n6 -720 / +867; 2026-12 n2 -1950 / -1235
- MEDIUM worst day, 2026: base -1235 (2026-04-14) -> with the committee -1077 (2026-09-15); with [hindsight ceiling, not causal] random timing on the same trades -469
- MEDIUM worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 1200 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 1200
- MEDIUM months (n committee / random): 2024-07 n13 -4280 / -123; 2024-08 n16 +3657 / +6313; 2024-09 n9 -5807 / -5460; 2024-10 n13 +2345 / +8029; 2024-11 n11 -1014 / +2261; 2024-12 n17 +1117 / +8914; 2025-01 n21 -5450 / +949; 2025-02 n18 -2630 / +2662; 2025-03 n23 -1045 / +6729; 2025-04 n21 -7509 / -2682; 2025-05 n17 -4065 / +3617; 2025-06 n18 -2295 / +1466; 2025-07 n12 +297 / +2941; 2025-08 n18 -4509 / +154; 2025-09 n9 -3937 / -950; 2025-10 n18 -5077 / +2283; 2025-12 n23 -2660 / +1040; 2026-01 n19 -2015 / +562; 2026-02 n23 -3575 / +4327; 2026-03 n33 +892 / +12695; 2026-04 n11 +1035 / +7492; 2026-05 n25 -787 / +5173; 2026-06 n29 +982 / +11505; 2026-07 n32 -15127 / -4884; 2026-08 n8 +5960 / +5803; 2026-09 n21 +1177 / +7727; 2026-10 n31 -11315 / -1943; 2026-11 n15 -2270 / +4456; 2026-12 n2 -1720 / -1204
- HIGH worst day, 2026: base -1235 (2026-04-14) -> with the committee -935 (2026-04-14); with [hindsight ceiling, not causal] random timing on the same trades -477
- HIGH worst day, last 8 weeks: base 1200 (2026-10-26) -> with the committee 690 (2026-10-26); with [hindsight ceiling, not causal] random timing on the same trades 906
- HIGH months (n committee / random): 2024-07 n22 -5177 / +1962; 2024-08 n27 +2210 / +5986; 2024-09 n16 -6135 / -6783; 2024-10 n29 +3590 / +11904; 2024-11 n19 -1512 / +1807; 2024-12 n27 +1467 / +7019; 2025-01 n26 +1052 / +3636; 2025-02 n25 -5149 / +1819; 2025-03 n36 -6474 / +5557; 2025-04 n34 -17592 / -5568; 2025-05 n23 -2297 / +2683; 2025-06 n32 -8415 / -1181; 2025-07 n18 -1882 / +2290; 2025-08 n23 -4310 / +747; 2025-09 n18 -2552 / +1987; 2025-10 n32 -6469 / +3890; 2025-12 n38 -8230 / +13; 2026-01 n29 -5787 / -1595; 2026-02 n32 -2575 / +3863; 2026-03 n47 +4817 / +13172; 2026-04 n18 +6030 / +8433; 2026-05 n31 +1487 / +7300; 2026-06 n35 +5340 / +15516; 2026-07 n40 -13082 / -4603; 2026-08 n18 +657 / +3677; 2026-09 n25 +2432 / +7684; 2026-10 n48 -17597 / -2952; 2026-11 n19 -3040 / +4826; 2026-12 n3 -2820 / -2583
## Caveats
The random-timing and first-second columns use the trades the committee flagged, so they measure selection; a feasible random-timing control that does not use the fire second to pick trades is EX-GATE's exact run. Runner size 0.5 of the lots is my reading of the half sale; the exact engine value is EX-GATE's label. Trades missing from the cut table (1 of them) use the median lots and a zero base in the day totals. Hindsight act rate target: 0.319 per trade.


### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | take at the first post-half second, same trades |
|---|---|---|---|---|
| LOW | 2026 | 120 | +23547 | +55257 |
| LOW | last 8 weeks (from 2026-10-19) | 13 | -2645 | +1060 |
| LOW | 2024-07..2025-12 | 143 | +10045 | +38960 |
| MEDIUM | 2026 | 249 | +51711 | +109807 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 31 | +5441 | +13720 |
| MEDIUM | 2024-07..2025-12 | 277 | +38149 | +93100 |
| HIGH | 2026 | 345 | +52740 | +99315 |
| HIGH | last 8 weeks (from 2026-10-19) | 44 | +2377 | +9177 |
| HIGH | 2024-07..2025-12 | 445 | +37775 | +93505 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
