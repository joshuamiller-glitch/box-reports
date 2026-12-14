# NY_NY_take_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule (plain vote on lines_vote, K = 5) of bundle_every_second_NY_take_v1, action take_runner = close the runner (the half left after the half sale, taken as half of the lots) at the fire second instead of at the base exit. Value = TAPE PROXY: 0.5 x lots x 20 x R x (open result at the fire second - open result at the base exit second), no fees, no slippage; positive = the trade gave back and taking paid. Out of fold (5 month folds). Labels, not tests (no test is a gate). Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | post-half trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 1788 | 217 | 0.121 | +15602 |
| LOW | last 8 weeks (from 2026-10-19) | 168 | 16 | 0.095 | +3682 |
| LOW | 2024-07..2025-12 | 1962 | 196 | 0.1 | +9872 |
| MEDIUM | 2026 | 1788 | 418 | 0.234 | +6350 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 168 | 45 | 0.268 | +4130 |
| MEDIUM | 2024-07..2025-12 | 1962 | 411 | 0.209 | -23527 |
| HIGH | 2026 | 1788 | 621 | 0.347 | +17995 |
| HIGH | last 8 weeks (from 2026-10-19) | 168 | 66 | 0.393 | -1550 |
| HIGH | 2024-07..2025-12 | 1962 | 622 | 0.317 | -48904 |
- LOW worst day, 2026: base 194 (2026-08-17) -> with the committee 219 (2026-08-17); with [hindsight ceiling, not causal] random timing on the same trades 370
- LOW worst day, last 8 weeks: base 1521 (2026-11-05) -> with the committee 1521 (2026-11-05); with [hindsight ceiling, not causal] random timing on the same trades 1521
- LOW months (n committee / random): 2024-07 n17 -1560 / -506; 2024-08 n10 -7670 / -177; 2024-09 n16 +2360 / +7337; 2024-10 n9 +1900 / +4962; 2024-11 n8 +1487 / +4067; 2024-12 n11 +239 / +688; 2025-01 n10 +3100 / +5676; 2025-02 n15 +9305 / +7942; 2025-03 n16 -1612 / +2877; 2025-04 n21 +4467 / +5677; 2025-05 n6 +875 / +6078; 2025-06 n11 +1745 / +4156; 2025-07 n4 -370 / +585; 2025-08 n8 +2125 / +3853; 2025-09 n11 -4992 / +933; 2025-10 n8 +154 / +4299; 2025-12 n15 -1682 / +7739; 2026-01 n19 -4595 / +5146; 2026-02 n25 -12230 / -1523; 2026-03 n21 +6650 / +20228; 2026-04 n20 +2390 / +9241; 2026-05 n23 +4272 / +10104; 2026-06 n21 -2344 / +1970; 2026-07 n32 +10105 / +17173; 2026-08 n19 -1729 / +7983; 2026-09 n13 +1187 / +5800; 2026-10 n16 +10145 / +12439; 2026-11 n8 +1752 / +2364
- MEDIUM worst day, 2026: base 194 (2026-08-17) -> with the committee 370 (2026-07-03); with [hindsight ceiling, not causal] random timing on the same trades 370
- MEDIUM worst day, last 8 weeks: base 1521 (2026-11-05) -> with the committee 1521 (2026-11-05); with [hindsight ceiling, not causal] random timing on the same trades 1521
- MEDIUM months (n committee / random): 2024-07 n31 -6112 / -2864; 2024-08 n27 -8270 / +706; 2024-09 n32 +4052 / +7376; 2024-10 n22 -1002 / +6931; 2024-11 n16 +649 / +2712; 2024-12 n25 -1774 / +357; 2025-01 n19 +7277 / +7400; 2025-02 n35 +1797 / +5143; 2025-03 n31 +990 / +4430; 2025-04 n43 -945 / +607; 2025-05 n12 +784 / +5980; 2025-06 n14 +370 / +4739; 2025-07 n13 +839 / +1753; 2025-08 n18 -1912 / -512; 2025-09 n16 -6532 / -221; 2025-10 n22 -4497 / +1527; 2025-12 n35 -9242 / +3289; 2026-01 n42 -4620 / +5076; 2026-02 n45 -20975 / -1616; 2026-03 n37 +5715 / +19478; 2026-04 n28 +1894 / +7994; 2026-05 n43 +13752 / +12300; 2026-06 n38 -6755 / -740; 2026-07 n60 -957 / +5809; 2026-08 n31 +2915 / +9228; 2026-09 n29 +817 / +5688; 2026-10 n44 +10022 / +13512; 2026-11 n19 +5852 / +5932; 2026-12 n2 -1312 / -964
- HIGH worst day, 2026: base 194 (2026-08-17) -> with the committee 370 (2026-07-03); with [hindsight ceiling, not causal] random timing on the same trades 370
- HIGH worst day, last 8 weeks: base 1521 (2026-11-05) -> with the committee 1521 (2026-11-05); with [hindsight ceiling, not causal] random timing on the same trades 1521
- HIGH months (n committee / random): 2024-07 n43 -2324 / +677; 2024-08 n37 -7765 / -4672; 2024-09 n43 +7215 / +7377; 2024-10 n36 -1590 / +7547; 2024-11 n28 -3319 / +2032; 2024-12 n35 -9457 / -1804; 2025-01 n27 +8287 / +6408; 2025-02 n52 -5837 / +2863; 2025-03 n44 +3795 / +4190; 2025-04 n60 -8140 / -2705; 2025-05 n20 +567 / +6771; 2025-06 n24 -6560 / +395; 2025-07 n29 -4597 / -4045; 2025-08 n31 -3752 / -4229; 2025-09 n26 -3747 / -843; 2025-10 n32 -3132 / +1257; 2025-12 n55 -8544 / +4025; 2026-01 n65 -9292 / +1110; 2026-02 n69 -14207 / -2488; 2026-03 n59 +3432 / +16957; 2026-04 n44 +6680 / +5747; 2026-05 n60 +10350 / +8503; 2026-06 n53 -4507 / -139; 2026-07 n92 +5197 / +3992; 2026-08 n43 +6639 / +11112; 2026-09 n43 +4712 / +8198; 2026-10 n61 +9907 / +10879; 2026-11 n28 +942 / +5570; 2026-12 n4 -1860 / -2024
## Caveats
The random-timing and first-second columns use the trades the committee flagged, so they measure selection; a feasible random-timing control that does not use the fire second to pick trades is EX-GATE's exact run. Runner size 0.5 of the lots is my reading of the half sale; the exact engine value is EX-GATE's label. Trades missing from the cut table (5 of them) use the median lots and a zero base in the day totals. Hindsight act rate target: 0.221 per trade.


### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | take at the first post-half second, same trades |
|---|---|---|---|---|
| LOW | 2026 | 217 | +90928 | +179137 |
| LOW | last 8 weeks (from 2026-10-19) | 16 | +5435 | +11987 |
| LOW | 2024-07..2025-12 | 196 | +66191 | +125970 |
| MEDIUM | 2026 | 418 | +81699 | +194897 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 45 | +7746 | +18202 |
| MEDIUM | 2024-07..2025-12 | 411 | +49358 | +130912 |
| HIGH | 2026 | 621 | +67420 | +179587 |
| HIGH | last 8 weeks (from 2026-10-19) | 66 | +5033 | +15455 |
| HIGH | 2024-07..2025-12 | 622 | +25246 | +91050 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
