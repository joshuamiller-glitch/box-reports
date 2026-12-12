# EXTRA SIZING LAYER IDENTIFIED? (EX-LON, 12 Dec 2026; exact base KC10 trades (EXGATE_KC10_BASE_TRADES_69N_v1.csv) matched to tape trades by book and entry time; tape lots = the replay plan lots (HIGH / LOW by ER20 >= 0.40), cap lots = min(plan, cap table); half = round half up of cap lots / 2; clip test: range2 of the two completed one-minute bars before the fill (KO-FIB > 15 pts, AS-RSI > 30); lots wording corrected: the exact cells use the engine's lots after plan, cap, clip and sizers (EX-GATE), NOT box lots)

## KO-FIB (n=151 matched): exact lots vs tape cap lots (cap 16)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 9 | {4: 77, 8: 43} | 0% | 0% | 0% | 100% | 64% (n 120 with range2) |
| 16 | {8: 13, 16: 18} | 58% | 42% | 0% | 0% | 42% (n 30 with range2) |
- range2 ABOVE the clip threshold: n=90, exact = cap lots 0%, = half 14%, = quarter 0%
- range2 AT OR BELOW: n=60, exact = cap lots 28%, = half 0%, = quarter 0%

## AS-RSI (n=66 matched): exact lots vs tape cap lots (cap 8)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 8 | {2: 19, 4: 38, 8: 9} | 14% | 58% | 29% | 0% | 33% (n 66 with range2) |
- range2 ABOVE the clip threshold: n=22, exact = cap lots 0%, = half 14%, = quarter 86%
- range2 AT OR BELOW: n=44, exact = cap lots 20%, = half 80%, = quarter 0%

## KO-RVWB (n=174 matched): exact lots vs tape cap lots (cap 8)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 8 | {4: 127, 8: 47} | 27% | 73% | 0% | 0% | no clip on this book |

## AS-PNF (n=115 matched): exact lots vs tape cap lots (cap 11)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 9 | {6: 92} | 0% | 0% | 0% | 100% | no clip on this book |
| 11 | {11: 23} | 100% | 0% | 0% | 0% | no clip on this book |

## AS-FADE (n=320 matched): exact lots vs tape cap lots (cap 3)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 2 | {2: 268} | 100% | 0% | 0% | 0% | no clip on this book |
| 3 | {3: 52} | 100% | 0% | 0% | 0% | no clip on this book |

## KO-FADE (n=41 matched): exact lots vs tape cap lots (cap 6)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 3 | {3: 27} | 100% | 0% | 0% | 0% | no clip on this book |
| 6 | {6: 14} | 100% | 0% | 0% | 0% | no clip on this book |

## KO-V3B16 (n=36 matched): exact lots vs tape cap lots (cap 8)
| tape cap lots | exact lots distribution | share of exact = cap lots | share = half of cap lots | share = quarter | other | clip fired by range2 (share of entries with range2 above the threshold) |
|---|---|---|---|---|---|---|
| 5 | {4: 29} | 0% | 0% | 0% | 100% | no clip on this book |
| 8 | {8: 7} | 100% | 0% | 0% | 0% | no clip on this book |

## WHAT EXPLAINS THE EXACT LOTS (crosstabs of the exact trades against the tape ER state and range2; EX-LON)
1. THE CLIP EXPLAINS ONE HALVING, EXACTLY. KO-FIB: among LOW-size entries (tape cap 9) exact lots are 8 when range2 <= 15 (43 of 43) and 4 when range2 > 15 (77 of 77); among HIGH-size (cap 16) 16 when range2 <= 15 (18 of 18) and 8 when range2 > 15 (13 of 13): 100% of 151 KO-FIB entries. AS-RSI: exact 8 / 4 / 2: with range2 <= 30: 4 on 35 LOW and 8 on 9 HIGH entries; with range2 > 30: 2 on 19 (and 4 on 3 HIGH): the clip halves again. The TAPE's cap lots do not include the clip (so the tape lots of clipped entries are twice the exact ones): this is the 'extra layer' on KO-FIB and AS-RSI and it is the live v160 clip (KO-FIB range2 > 15, AS-RSI > 30).
2. THE REST IS A DIFFERENT LOW-SIZE LOT TABLE, NOT A DYNAMIC SIZER. Within each book and each ER state the exact lots are CONSTANT (no stack / same-idea / S3 / choppy-market variation shows): exact LOW (ER20 < 0.40, no clip) / HIGH: KO-FIB 8 / 16 (tape 9 / 18 capped 16); KO-RVWB 4 / 8 (tape 9 / 18 capped 8: 125 of 126 LOW entries at 4, 46 of 48 HIGH at 8); AS-RSI 4 / 8 (tape 9 / 18 capped 8); AS-PNF 6 / 11 (tape 9 / 18 capped 11: 92 of 92 LOW at 6, 23 of 23 HIGH at 11); KO-V3B16 4 / 8 (tape 5 / 9 capped 8); AS-FADE 2 / 3 and KO-FADE 3 / 6 = tape. So on KO-RVWB, AS-RSI and AS-PNF the exact engine's LOW plan is SMALLER than the tape's (4 / 4 / 6 vs 9 / 9 / 9) and the HIGH cap-limited size equals the tape's; on KO-FIB 8 vs 9 (rounding; clip separate).
3. BOOK BY BOOK: KO-FIB: clip (100%) + LOW plan 8 vs 9; KO-RVWB: LOW plan 4 vs 9 (cap 8) (no clip, no dynamic layer); AS-RSI: clip + LOW plan 4 vs 9; AS-PNF: LOW plan 6 vs 9; KO-V3B16: LOW plan 4 vs 5; AS-FADE, KO-FADE: none.
4. WHAT THIS MEANS FOR THE LIVE v161 LOTS (relay question 45): the LIVE lots last week (EXGATE_LOTS_EXACT_VS_LIVE_v1.csv, live medians: KO-RVWB 9, max 18; AS-PNF 3-18, max 18; KO-FIB 10.5, max 24) follow the 9 / 18 plan ladder of the TAPE, not the exact cell's 4 / 8 (KO-RVWB) or 6 / 11 (AS-PNF): so IF the live Sunday build trades plan 9 / 18 capped (16 / 8 / 11 / 8), its LOW-size tickets on KO-RVWB, AS-RSI and AS-PNF are about 2.0x, 2.0x and 1.5x the exact cell's (8 vs 4, 8 vs 4, 9 vs 6), and the clip halves are the same. The exact dollars then understate the live dollars by about that factor on those books (about 1.37 overall, EXACT_vs_TAPE_LOTS_RATIO_EXLON.md). THE EXACT LOW-SIZE LOT TABLE (KO-FIB 8, KO-RVWB 4, AS-RSI 4, AS-PNF 6, KO-V3B16 4) IS THE QUESTION FOR THE RELAY: does the live v161 lot table have those LOW sizes? If it does, live = exact; the live-week lots (9 / 18) say it did not on v142.
