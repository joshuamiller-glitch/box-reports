# AUDIT CAP TABLE BY EXLON (EX-LON, 12 Dec 2026; independent recompute of lots = max(1, min(plan, floor(10000 / (stop x 20)))) for the 25 books; sources read: SUNDAY_BUILD_LIST_FINAL_v7.md and _v10n.md (the PER BOOK lines), FIRST_NIGHT_CHECKLIST_v13.md row 3; cross-checked stops and plans against my chain constants (Asia / London, ten books: ASRSI 60 x 18, LOCRUDE 90 x 24, ASPNF 45 x 18, ASFADE 45 x 3, LOBOND 120 x 6, RDO6 60 x 18, MX16 30 x 18, N0122 60 x 6, LNB09 60 x 6, V3B16 60 x 9) and EX-NYPM's NY constants (EXNYPM_cap_by_book.py: NY-NODE 90 x 18, NP-DELTA 60 x 18, NP-BOND 120 x 12, NP-DOW 80 x 18, NMC01 120 x 12, NY-FIB 120 x 6))
RESULT: 0 DIFFERENCES. The 23 books of the checklist row 3 equal my recompute (stop, plan and cap lots); the per-book cap lines in v7 and v10n equal it for the 24 books that state one; NP-WICK states a formula (per-trade stop from the signal bar), not a number. The two books NOT in the checklist table are NY-RSI (stop 60, plan 4, cap 4) and NP-WICK (stop 26.5 per trade, plan 4: cap 4 for any signal stop up to 125 points): they are not in the scores bundle either; the checklist should say 'not in the SIZE-line table: NY-RSI, NP-WICK: cap = plan' so a missing line is not read as a fault.
LIMIT OF THE CHECK: the stops and plans are read from the build list itself and cross-checked against two independent code constants (my chain and EX-NYPM's cap script); I did NOT have the constants table the relay's v159 code reads (SMALL_FEATURE_BOOK is a feature definition file, not a lots table), so a typo inside the relay's code table cannot be excluded: the first night's SIZE line is that test. If the relay's code file is posted I will recompute against it in one pass.
THE SIZE LINE THE RELAY SHOULD SEE (plan_lots and cap_lots for every book; cap_bound = 1 on 15 of the 25 books; clip books: clip fires when range2 > R/2: KO-FIB 15 points, AS-RSI 30 points; lots_after_clip = round half up of half the capped lots, minimum 1)
| book | session | stop (points) | plan_lots | cap_lots | cap_bound | clip_book | R/2 pts / lots_after_clip if fired | checklist row 3 cap |
|---|---|---|---|---|---|---|---|---|
| AS-RSI | ASIA | 60 | 18 | 8 | 1 | yes | 30 / 4 | 8 |
| NY-OFI | NY_AM | 60 | 9 | 8 | 1 | no | - | 8 |
| LO-CRUDE | LONDON | 90 | 24 | 5 | 1 | no | - | 5 |
| NP-DOW | NY_PM | 80 | 18 | 6 | 1 | no | - | 6 |
| NP-DELTA | NY_PM | 60 | 18 | 8 | 1 | no | - | 8 |
| NP-BOND | NY_PM | 120 | 12 | 4 | 1 | no | - | 4 |
| AS-PNF | ASIA | 45 | 18 | 11 | 1 | no | - | 11 |
| AS-FADE | ASIA | 45 | 3 | 3 | 0 | no | - | 3 |
| NY-FIB | NY_AM | 120 | 6 | 4 | 1 | no | - | 4 |
| NY-BOLL | NY_AM | 120 | 6 | 4 | 1 | no | - | 4 |
| NY-NODE | NY_AM | 90 | 18 | 5 | 1 | no | - | 5 |
| NY-EMA | NY_AM | 80 | 6 | 6 | 0 | no | - | 6 |
| LO-IMB | LONDON | 45 | 3 | 3 | 0 | no | - | 3 |
| LO-BOND | LONDON | 120 | 6 | 4 | 1 | no | - | 4 |
| KO-RVWB | ASIA | 60 | 18 | 8 | 1 | log only | - | 8 |
| KO-FIB | ASIA | 30 | 18 | 16 | 1 | yes | 15 / 8 | 16 |
| KO-FADE | ASIA | 60 | 6 | 6 | 0 | no | - | 6 |
| konmc01 | NY_AM | 120 | 12 | 4 | 1 | no | - | 4 |
| konma04 | NY_AM | 60 | 3 | 3 | 0 | no | - | 3 |
| kolnb09 | LONDON | 60 | 6 | 6 | 0 | no | - | 6 |
| KO-V3B16 | ASIA | 60 | 9 | 8 | 1 | no | - | 8 |
| KO-NPA04 | NY_PM | 25 | 6 | 6 | 0 | no | - | 6 |
| KO-NK2 | NY_AM | 120 | 3 | 3 | 0 | no | - | 3 |
| NY-RSI | NY_AM | 60 | 4 | 4 | 0 | no | - | NOT IN CHECKLIST |
| NP-WICK | NY_PM | 26.5 | 4 | 4 | 0 | no | - | NOT IN CHECKLIST |
THE FIRST SIZE LINES OF THE NIGHT (Asia opens Sunday 13 Dec 23:00Z): (1) KO-FIB: plan 18, cap 16, cap_bound 1; the FIRST decision after the load has NO two-bar window: clip_window_ok = 0, clip_fired = 0, lots_after_clip = 16; later fires: 8. (2) AS-RSI: plan 18, cap 8, cap_bound 1; first decision clip_window_ok = 0, lots 8; later fires: 4. (3) KO-RVWB: plan 18, cap 8, cap_bound 1, range2 logged, clip_fired = 0 ALWAYS. (4) AS-PNF: 18 -> 11. (5) AS-FADE 3 -> 3 (cap_bound 0); KO-FADE 6 -> 6. (6) KO-V3B16 9 -> 8. lots_after_sizers is then the lots after the older sizers: on the cluster books these are plain halves: KO-FIB 16 -> 8 if the choppy / chop sizer is on (round half up), and the AC1P half after the 3rd stop halves again (8 -> 4). THE SIZE LINE's plan_lots is the TABLE plan (not the live sizers' lots): a live line showing plan_lots different from the table is a table / code difference to post, not a cap fault.
NOTES: (a) 15 of 25 books are cap-bound; the cap does not bind on AS-FADE, KO-FADE, LO-IMB, kolnb09, NY-EMA, konma04, KO-NK2, KO-NPA04, NY-RSI, NP-WICK. (b) floor, not round: 10,000 / (45 x 20) = 11.1 -> 11 (AS-PNF); 10,000 / (30 x 20) = 16.7 -> 16 (KO-FIB, not 17); 10,000 / (120 x 20) = 4.17 -> 4; 10,000 / (80 x 20) = 6.25 -> 6; 10,000 / (90 x 20) = 5.6 -> 5 (not 6). A relay that rounds would show 17 / 6 on KO-FIB / LO-CRUDE: the two most likely wrong numbers. (c) NP-WICK: stop varies per trade; cap_lots = max(1, min(4, floor(10000 / (stop x 20)))).
