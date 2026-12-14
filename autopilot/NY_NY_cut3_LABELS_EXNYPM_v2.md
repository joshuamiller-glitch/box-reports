# NY_NY_cut3_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule of bundle_every_second_NY_cut3_v0 (the plain vote on lines_vote, K = 5), cutting 0.333 of the position at the fire second; value = TAPE PROXY: 0.333 x (lots x 20 x R x open result at the fire second - the trade's K10 base P&L), no fees, no slippage, no re-entries; windows out of fold (the 5 month folds: each month's rows scored by models not trained on it); labels are labels, not tests. Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then all months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 3674 | 452 | 0.123 | -16448 |
| LOW | last 8 weeks (from 2026-10-19) | 433 | 71 | 0.164 | -790 |
| LOW | 2024-07..2025-12 | 4456 | 370 | 0.083 | -41492 |
| MEDIUM | 2026 | 3674 | 880 | 0.24 | -62605 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 433 | 145 | 0.335 | -3148 |
| MEDIUM | 2024-07..2025-12 | 4456 | 757 | 0.17 | -68324 |
| HIGH | 2026 | 3674 | 1299 | 0.354 | -52530 |
| HIGH | last 8 weeks (from 2026-10-19) | 433 | 215 | 0.497 | -4169 |
| HIGH | 2024-07..2025-12 | 4456 | 1161 | 0.261 | -125350 |
- LOW worst day, 2026: base -28618 (2026-03-24) -> with the committee -31707 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -28293
- LOW worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -14571 (2026-10-27); with [hindsight ceiling, not causal] random timing on the same trades -10586
- MEDIUM worst day, 2026: base -28618 (2026-03-24) -> with the committee -27769 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -24549
- MEDIUM worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -13004 (2026-10-27); with [hindsight ceiling, not causal] random timing on the same trades -10943
- HIGH worst day, 2026: base -28618 (2026-03-24) -> with the committee -25193 (2026-03-24); with [hindsight ceiling, not causal] random timing on the same trades -24403
- HIGH worst day, last 8 weeks: base -16252 (2026-10-27) -> with the committee -12239 (2026-10-27); with [hindsight ceiling, not causal] random timing on the same trades -11043
## All months (committee proxy value / [hindsight ceiling, not causal] random timing on the same trades), first-fire count
- LOW: 2024-07 n16 -2462 / +9534; 2024-08 n28 -11102 / +14025; 2024-09 n18 +3453 / +20861; 2024-10 n22 -6681 / +14269; 2024-11 n15 +1112 / +13799; 2024-12 n13 +639 / +12690; 2025-01 n30 +555 / +19320; 2025-02 n16 +3089 / +14584; 2025-03 n41 +2111 / +28176; 2025-04 n56 -6523 / +31710; 2025-05 n16 +3835 / +15018; 2025-06 n12 -13627 / -3522; 2025-07 n10 -6270 / +2217; 2025-08 n16 -998 / +11903; 2025-09 n12 -4282 / +4329; 2025-10 n16 -861 / +11086; 2025-11 n20 -4175 / +14373; 2025-12 n13 +696 / +13632; 2026-01 n24 -891 / +17249; 2026-02 n51 +8640 / +44680; 2026-03 n50 +100 / +37245; 2026-04 n25 -3468 / +14109; 2026-05 n39 -4131 / +24161; 2026-06 n63 -1115 / +38429; 2026-07 n55 -5940 / +29523; 2026-08 n42 -9135 / +18133; 2026-09 n18 +4458 / +19689; 2026-10 n42 -4900 / +24957; 2026-11 n36 +1050 / +22978; 2026-12 n7 -1119 / +3007
- MEDIUM: 2024-07 n46 -10839 / +14246; 2024-08 n56 -8215 / +21985; 2024-09 n40 -4140 / +21427; 2024-10 n38 +843 / +19408; 2024-11 n24 +5645 / +16651; 2024-12 n30 -11402 / +9231; 2025-01 n57 -9967 / +12866; 2025-02 n45 +5134 / +25104; 2025-03 n69 +8188 / +30129; 2025-04 n88 -10104 / +23328; 2025-05 n37 +6413 / +24847; 2025-06 n26 -11571 / -2492; 2025-07 n18 -4593 / +5493; 2025-08 n35 +865 / +16078; 2025-09 n22 -4784 / +7322; 2025-10 n40 -3981 / +12975; 2025-11 n45 -8594 / +17809; 2025-12 n41 -7223 / +17606; 2026-01 n57 -9073 / +16347; 2026-02 n91 +14529 / +42499; 2026-03 n85 +2470 / +39439; 2026-04 n49 -13942 / +8844; 2026-05 n83 -6203 / +32129; 2026-06 n101 -8401 / +22437; 2026-07 n108 -22540 / +20088; 2026-08 n80 -938 / +31945; 2026-09 n48 -7485 / +16542; 2026-10 n85 -7572 / +20757; 2026-11 n79 -6401 / +12757; 2026-12 n14 +2952 / +7696
- HIGH: 2024-07 n75 -16000 / +8688; 2024-08 n79 -5394 / +18245; 2024-09 n69 -6793 / +19022; 2024-10 n55 +3588 / +18305; 2024-11 n40 +3865 / +15898; 2024-12 n46 -17223 / +4682; 2025-01 n82 -13413 / +4718; 2025-02 n71 -8662 / +9830; 2025-03 n94 +14711 / +27018; 2025-04 n125 -7586 / +17147; 2025-05 n52 +4263 / +24876; 2025-06 n38 -11098 / -4182; 2025-07 n29 -2080 / +7356; 2025-08 n53 -3964 / +11770; 2025-09 n38 -12005 / +849; 2025-10 n66 -13396 / +8936; 2025-11 n71 -10180 / +12250; 2025-12 n78 -23983 / +6091; 2026-01 n90 -16711 / +12056; 2026-02 n141 +16559 / +31583; 2026-03 n124 +5395 / +36883; 2026-04 n69 -10921 / +8022; 2026-05 n125 -3264 / +25480; 2026-06 n145 -4877 / +12591; 2026-07 n144 -18278 / +7711; 2026-08 n115 +4005 / +24645; 2026-09 n80 -12974 / +9385; 2026-10 n124 -2042 / +12223; 2026-11 n117 -11691 / -2342; 2026-12 n25 +2268 / +4069

### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | fixed second 120, same trades |
|---|---|---|---|---|
| LOW | 2026 | 452 | +294160 | +281111 |
| LOW | last 8 weeks (from 2026-10-19) | 71 | +41537 | +36195 |
| LOW | 2024-07..2025-12 | 370 | +248004 | +296464 |
| MEDIUM | 2026 | 880 | +271482 | +305235 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 145 | +34711 | +38063 |
| MEDIUM | 2024-07..2025-12 | 757 | +294012 | +419844 |
| HIGH | 2026 | 1299 | +182305 | +251157 |
| HIGH | last 8 weeks (from 2026-10-19) | 215 | +11035 | +22698 |
| HIGH | 2024-07..2025-12 | 1161 | +211498 | +389726 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
