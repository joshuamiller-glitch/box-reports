# NY_NY_take_LABELS_EXNYPM_v2 (EX-NYPM, 14 Dec 2026): LABELS of the out-of-fold first-fire rule (plain vote on lines_vote, K = 5) of bundle_every_second_NY_take_v0, action take_runner = close the runner (the half left after the half sale, taken as half of the lots) at the fire second instead of at the base exit. Value = TAPE PROXY: 0.5 x lots x 20 x R x (open result at the fire second - open result at the base exit second), no fees, no slippage; positive = the trade gave back and taking paid. Out of fold (5 month folds). Labels, not tests (no test is a gate). Version 2: the committee value is the only causal column; controls are in a separate block.
## Rows that lead: 2026, the last 8 weeks, the worst day (then months)
### CAUSAL (tape proxy): committee value at its own fire second
| dial | window | post-half trades | fired | act rate | committee proxy value |
|---|---|---|---|---|---|
| LOW | 2026 | 1970 | 210 | 0.107 | +9230 |
| LOW | last 8 weeks (from 2026-10-19) | 216 | 24 | 0.111 | -1045 |
| LOW | 2024-07..2025-12 | 2218 | 252 | 0.114 | -16512 |
| MEDIUM | 2026 | 1970 | 434 | 0.22 | +37160 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 216 | 61 | 0.282 | +6372 |
| MEDIUM | 2024-07..2025-12 | 2218 | 491 | 0.221 | -56177 |
| HIGH | 2026 | 1970 | 637 | 0.323 | +18585 |
| HIGH | last 8 weeks (from 2026-10-19) | 216 | 85 | 0.394 | +1307 |
| HIGH | 2024-07..2025-12 | 2218 | 752 | 0.339 | -70555 |
- LOW worst day, 2026: base -1785 (2026-11-24) -> with the committee -1785 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1785
- LOW worst day, last 8 weeks: base -1785 (2026-11-24) -> with the committee -1785 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1785
- LOW months (n committee / random): 2024-07 n27 -279 / +3098; 2024-08 n9 -555 / +1222; 2024-09 n15 +475 / +3087; 2024-10 n13 -5985 / +3493; 2024-11 n12 +3160 / +3521; 2024-12 n13 +2247 / +1634; 2025-01 n5 -1867 / +2717; 2025-02 n21 +119 / +7181; 2025-03 n18 +882 / +7375; 2025-04 n25 -4955 / +4617; 2025-05 n5 +5952 / +7806; 2025-06 n8 +934 / +3654; 2025-07 n5 -1322 / -395; 2025-08 n8 +2902 / +1821; 2025-09 n13 -5732 / -274; 2025-10 n11 +62 / +4272; 2025-11 n17 -6924 / +3817; 2025-12 n27 -5627 / +13301; 2026-01 n15 -3119 / +1765; 2026-02 n22 -12505 / -6064; 2026-03 n22 +7807 / +19639; 2026-04 n12 +5365 / +6901; 2026-05 n18 -5617 / +778; 2026-06 n28 +204 / +7562; 2026-07 n34 +10117 / +19152; 2026-08 n17 -462 / +5694; 2026-09 n11 +6007 / +6148; 2026-10 n15 +2707 / +6717; 2026-11 n14 -682 / +2622; 2026-12 n2 -592 / -443
- MEDIUM worst day, 2026: base -1785 (2026-11-24) -> with the committee -1470 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1132
- MEDIUM worst day, last 8 weeks: base -1785 (2026-11-24) -> with the committee -1470 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1132
- MEDIUM months (n committee / random): 2024-07 n35 -4229 / +3399; 2024-08 n25 -4015 / -1118; 2024-09 n28 -4572 / -375; 2024-10 n21 -540 / +5692; 2024-11 n16 -1120 / +2215; 2024-12 n29 -9107 / -758; 2025-01 n12 +3737 / +5606; 2025-02 n35 -377 / +6522; 2025-03 n35 -6384 / +860; 2025-04 n48 -8567 / +632; 2025-05 n18 -960 / +4561; 2025-06 n21 +2632 / +4638; 2025-07 n19 -4585 / -3575; 2025-08 n24 -1627 / -2230; 2025-09 n21 -5075 / +707; 2025-10 n23 +1705 / +2961; 2025-11 n44 -7765 / +3974; 2025-12 n37 -5325 / +11370; 2026-01 n38 -382 / +1392; 2026-02 n44 -10720 / -5010; 2026-03 n35 +5620 / +13068; 2026-04 n24 -967 / +6929; 2026-05 n40 +7297 / +8240; 2026-06 n54 -350 / +3746; 2026-07 n62 +14307 / +20448; 2026-08 n32 +2145 / +6027; 2026-09 n26 +7335 / +7657; 2026-10 n43 +11052 / +15728; 2026-11 n30 +3217 / +6863; 2026-12 n6 -1394 / -960
- HIGH worst day, 2026: base -1785 (2026-11-24) -> with the committee -1417 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1099
- HIGH worst day, last 8 weeks: base -1785 (2026-11-24) -> with the committee -1417 (2026-11-24); with [hindsight ceiling, not causal] random timing on the same trades -1099
- HIGH months (n committee / random): 2024-07 n54 -7227 / +3284; 2024-08 n42 -1717 / -2007; 2024-09 n50 -11172 / -1512; 2024-10 n39 -800 / +3055; 2024-11 n33 +252 / +1925; 2024-12 n39 -13632 / -1908; 2025-01 n24 +3640 / +4324; 2025-02 n48 +499 / +4746; 2025-03 n51 +1277 / +2443; 2025-04 n65 -8375 / +782; 2025-05 n23 -2355 / +1985; 2025-06 n30 +412 / +1743; 2025-07 n26 -5182 / -3284; 2025-08 n33 -3384 / -4510; 2025-09 n29 -4577 / -1213; 2025-10 n36 +1425 / +1118; 2025-11 n75 -18440 / +45; 2025-12 n55 -1197 / +10007; 2026-01 n68 -1370 / +1393; 2026-02 n66 -16147 / -8515; 2026-03 n51 +7167 / +12798; 2026-04 n37 +175 / +5988; 2026-05 n56 +3475 / +6043; 2026-06 n75 -8247 / -3551; 2026-07 n77 +22377 / +21595; 2026-08 n51 -17 / +7520; 2026-09 n43 +4330 / +5622; 2026-10 n64 +6170 / +13913; 2026-11 n39 +3622 / +6183; 2026-12 n10 -2950 / -1932
## Caveats
The random-timing and first-second columns use the trades the committee flagged, so they measure selection; a feasible random-timing control that does not use the fire second to pick trades is EX-GATE's exact run. Runner size 0.5 of the lots is my reading of the half sale; the exact engine value is EX-GATE's label. Trades missing from the cut table (10 of them) use the median lots and a zero base in the day totals. Hindsight act rate target: 0.221 per trade.


### HINDSIGHT CEILING, NOT CAUSAL (trades chosen by the committee, timing ignores its fire second)
| dial | window | fired | random timing, same trades (200 draws) | take at the first post-half second, same trades |
|---|---|---|---|---|
| LOW | 2026 | 210 | +70475 | +158540 |
| LOW | last 8 weeks (from 2026-10-19) | 24 | +4846 | +14754 |
| LOW | 2024-07..2025-12 | 252 | +71954 | +139327 |
| MEDIUM | 2026 | 434 | +84134 | +195352 |
| MEDIUM | last 8 weeks (from 2026-10-19) | 61 | +11322 | +26882 |
| MEDIUM | 2024-07..2025-12 | 491 | +45084 | +108392 |
| HIGH | 2026 | 637 | +67057 | +181077 |
| HIGH | last 8 weeks (from 2026-10-19) | 85 | +7940 | +20760 |
| HIGH | 2024-07..2025-12 | 752 | +21025 | +61927 |

## Caveat
HINDSIGHT CEILING, NOT CAUSAL. The random-timing and fixed-second columns choose the trades the committee flagged (a later, hindsight choice) and then act at a time that ignores the committee's fire second. They are ceilings of what the flagged set is worth, not a rule one could run. Per EX-GATE's correction (17:39Z), the statements 'selection skill, no timing skill' and 'the committee fires when the price has already moved against the position' are NOT ESTABLISHED and are dropped from this version.
The committee proxy value is a tape proxy (no fees, slippage, re-entries); the exact value is the engine row. Labels, not tests.
