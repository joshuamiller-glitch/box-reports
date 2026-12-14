# NY_NY_cut2_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule of bundle_every_second_NY_cut2_v0 (the plain vote on lines_vote, K = 5), cutting 0.500 of the position at the fire second; value = TAPE PROXY: 0.500 x (lots x 20 x R x open result at the fire second - the trade's K10 base P&L), no fees, no slippage, no re-entries; windows out of fold (the 5 month folds: each month's rows scored by models not trained on it); labels are labels, not tests. Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then all months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 3674 | 543 | 0.148 | -56024 |
| LOW | last 8 weeks (from 2026-10-19) | 433 | 83 | 0.192 | +699 |
| LOW | 2024-07..2025-12 | 4456 | 436 | 0.098 | -41995 |
| MEDIUM | 2026 | 3674 | 1050 | 0.286 | -121632 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 433 | 174 | 0.402 | -7693 |
| MEDIUM | 2024-07..2025-12 | 4456 | 909 | 0.204 | -151521 |
| HIGH | 2026 | 3674 | 1541 | 0.419 | -79322 |
| HIGH | last 8 weeks (from 2026-10-19) | 433 | 253 | 0.584 | -4322 |
| HIGH | 2024-07..2025-12 | 4456 | 1398 | 0.314 | -242273 |
- LOW worst day, 2026: base -28618 (2026-03-24) -> with the committee -31722 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -24679
- LOW worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -12960 (2026-10-27); with [hindsight ceiling, not causal] random timing on the same trades -8260
- MEDIUM worst day, 2026: base -28618 (2026-03-24) -> with the committee -23862 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -20733
- MEDIUM worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -10298 (2026-10-27); with [hindsight ceiling, not causal] random timing on the same trades -8940
- HIGH worst day, 2026: base -28618 (2026-03-24) -> with the committee -21625 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -20324
- HIGH worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -10165 (2026-10-19); with [hindsight ceiling, not causal] random timing on the same trades -9317
## All months (committee proxy value / [hindsight ceiling, not causal] random timing on the same trades), first-fire count
- LOW: 2024-07 n24 -8228 / +19821; 2024-08 n34 -16690 / +27814; 2024-09 n21 +7968 / +36668; 2024-10 n24 -7202 / +21467; 2024-11 n15 +3740 / +20906; 2024-12 n17 -592 / +21289; 2025-01 n34 -1619 / +27584; 2025-02 n19 +7574 / +29936; 2025-03 n46 +6662 / +45820; 2025-04 n64 -6014 / +52028; 2025-05 n20 +8175 / +29509; 2025-06 n15 -19476 / -3354; 2025-07 n11 -7073 / +5636; 2025-08 n18 +663 / +19628; 2025-09 n14 -8806 / +6273; 2025-10 n18 -1575 / +18155; 2025-11 n25 -2819 / +28796; 2025-12 n17 +3313 / +26950; 2026-01 n34 -9096 / +29326; 2026-02 n60 +17151 / +77897; 2026-03 n59 +3866 / +66813; 2026-04 n29 -12428 / +15364; 2026-05 n50 -11603 / +42621; 2026-06 n69 +522 / +58300; 2026-07 n64 -10825 / +46449; 2026-08 n51 -9320 / +40082; 2026-09 n24 -8290 / +21459; 2026-10 n53 -16693 / +40340; 2026-11 n40 +620 / +32022; 2026-12 n10 +71 / +11040
- MEDIUM: 2024-07 n56 -18390 / +17979; 2024-08 n66 -16854 / +30107; 2024-09 n55 -6239 / +39026; 2024-10 n42 +7177 / +30311; 2024-11 n33 +8889 / +28857; 2024-12 n36 -20743 / +10330; 2025-01 n65 -19464 / +14590; 2025-02 n52 +986 / +29453; 2025-03 n75 +14742 / +42084; 2025-04 n99 -15627 / +29050; 2025-05 n41 +9341 / +35215; 2025-06 n30 -18272 / -6716; 2025-07 n22 -2832 / +11168; 2025-08 n43 -8189 / +17608; 2025-09 n31 -13078 / +8829; 2025-10 n52 -14172 / +15569; 2025-11 n53 -13442 / +24515; 2025-12 n58 -25352 / +23077; 2026-01 n65 -16967 / +21662; 2026-02 n115 +11840 / +53993; 2026-03 n104 +9902 / +66454; 2026-04 n62 -25788 / +14582; 2026-05 n99 -16662 / +42135; 2026-06 n117 -11222 / +30571; 2026-07 n125 -34178 / +24453; 2026-08 n93 +5956 / +49397; 2026-09 n59 -22191 / +17937; 2026-10 n94 -11504 / +25757; 2026-11 n97 -11806 / +13399; 2026-12 n20 +988 / +7523
- HIGH: 2024-07 n90 -25438 / +4329; 2024-08 n102 -19300 / +22415; 2024-09 n84 -13927 / +23424; 2024-10 n72 -12991 / +12395; 2024-11 n54 +2750 / +21203; 2024-12 n53 -27550 / -299; 2025-01 n87 -7321 / +4390; 2025-02 n87 -18354 / +8097; 2025-03 n115 +22434 / +33621; 2025-04 n143 -3036 / +19945; 2025-05 n62 -7504 / +25510; 2025-06 n44 -7336 / -1579; 2025-07 n40 -5892 / +7375; 2025-08 n65 -16848 / +6340; 2025-09 n43 -12300 / +1435; 2025-10 n77 -9286 / +16898; 2025-11 n83 -32168 / +2262; 2025-12 n97 -48206 / -4911; 2026-01 n109 -25158 / +5871; 2026-02 n159 +22108 / +34372; 2026-03 n142 +16642 / +46990; 2026-04 n83 -9078 / +14326; 2026-05 n149 -3679 / +26782; 2026-06 n176 -10867 / +3659; 2026-07 n172 -32233 / -99; 2026-08 n132 +10492 / +27967; 2026-09 n104 -39124 / -4420; 2026-10 n147 +8891 / +15155; 2026-11 n137 -17062 / -12353; 2026-12 n31 -254 / +1386

### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | fixed second 120, same trades |
|---|---|---|---|---|
| LOW | 2026 | 543 | +481711 | +471340 |
| LOW | last 8 weeks (from 2026-10-19) | 83 | +70919 | +62724 |
| LOW | 2024-07..2025-12 | 436 | +434926 | +527430 |
| MEDIUM | 2026 | 1050 | +367862 | +423148 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 174 | +39855 | +47357 |
| MEDIUM | 2024-07..2025-12 | 909 | +401050 | +606624 |
| HIGH | 2026 | 1541 | +159637 | +300107 |
| HIGH | last 8 weeks (from 2026-10-19) | 253 | +1161 | +26155 |
| HIGH | 2024-07..2025-12 | 1398 | +202848 | +527282 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
