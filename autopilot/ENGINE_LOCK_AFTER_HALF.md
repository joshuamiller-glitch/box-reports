# ENGINE LOCK AFTER THE HALF, BOOK BY BOOK (EX-GATE, read from the K1/K10 set configs and the module code, 2026-12-12)

All 22 books: the engine sells half the lots (whole lots, min 1) at the first second the best open profit reaches 0.5 T (market, +1 s, one tick), once. `ptake` third item = null: the half itself does NOT move the stop. After the half the stop is whatever the standing rules give; all of them are RESTING STOP ORDERS that move only toward the price (never loosen) and print the exit word `Stop` when hit (price at or through the level; time exits print UWTime, `ExAlgoAll_uwclock/stall/tstop/neverworked/cutat/noprog` are whole-position exits by the clock/progress rules).

Rules that set the stop (module ir_mgr_live157_m + ls_mgr): (1) lockbe list: when the best open profit reaches frac x T the stop goes to entry + pts_R x R + pts_T x T (only if tighter); arms at the SECOND the frac is reached, not after the half; (2) gb [arm, keep]: once best >= arm x T the stop ratchets to keep x peak (every print); (3) tr [arm, k_R]: once best >= arm x T the stop trails k_R x R behind the best price; (4) original stop at -1 R until a rule moves it.

Stop level RIGHT AFTER THE HALF (the moment best = 0.5 T; the highest of the rules that are armed by then), in R from the entry (negative = below entry; R = the book stop in points), and what arms later:

| session | book | R pts | T pts | locks (arm at x T -> level) | trail (arm T, k R) | give-back gb (arm T, keep) | STOP right after the half | below entry? | breakeven (entry) arms at |
|---|---|---|---|---|---|---|---|---|---|
| AS | KO-FIB | 30 | 120 | arm 0.33T -> +0.00R (+0.0 pts); arm 0.50T -> +0.67R (+20.0 pts) |  | 0.50, keep 0.85 | +1.70 R (+51.0 pts) | no (at/above entry) | arm 0.33 T |
| AS | KO-FADE | 60 | 120 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) | 0.50, 1.00 |  | +0.00 R (+0.0 pts) | no (at/above entry) | arm 0.67 T |
| AS | KO-V3B16 | 60 | 60 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.50, keep 0.75 | +0.38 R (+22.5 pts) | no (at/above entry) | arm 0.67 T |
| AS | AS-RSI | 60 | 60 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.50, keep 0.67 | +0.34 R (+20.1 pts) | no (at/above entry) | arm 0.67 T |
| AS | AS-FADE | 45 | 45 | arm 0.33T -> -0.50R (-22.5 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | -0.50 R (-22.5 pts) | YES | arm 0.67 T |
| AS | KO-RVWB | 60 | 60 | arm 0.67T -> +0.00R (+0.0 pts) | 0.50, 1.00 |  | -0.50 R (-30.0 pts) | YES | arm 0.67 T |
| AS | AS-PNF | 45 | 45 | arm 0.33T -> -0.50R (-22.5 pts); arm 0.67T -> +0.00R (+0.0 pts); arm 1.00T -> +0.50R (+22.5 pts) | 0.50, 1.00 |  | -0.50 R (-22.5 pts) | YES | arm 0.67 T |
| LO | kolnb09 | 60 | 40 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.90, keep 0.85 | -0.50 R (-30.0 pts) | YES | arm 0.67 T |
| LO | LO-CRUDE | 90 | 30 | arm 0.50T -> +0.22R (+20.0 pts); arm 0.33T -> -0.50R (-45.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | +0.22 R (+20.0 pts) | no (at/above entry) | arm 0.50 T |
| LO | LO-BOND | 120 | 60 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.67T -> +0.00R (+0.0 pts); arm 1.00T -> +0.25R (+30.0 pts) | 0.50, 0.50 |  | -0.25 R (-30.0 pts) | YES | arm 0.67 T |
| NY | NY-FIB | 120 | 120 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.30, keep 0.75 | +0.38 R (+45.0 pts) | no (at/above entry) | arm 0.67 T |
| NY | konmc01 | 120 | 60 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.80, keep 0.30 | -0.50 R (-60.0 pts) | YES | arm 0.67 T |
| NY | konma04 | 60 | 40 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  | 0.70, keep 0.85 | -0.50 R (-30.0 pts) | YES | arm 0.67 T |
| NY | KO-NK2 | 120 | 40 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.67T -> +0.00R (+0.0 pts) | 0.50, 0.50 |  | -0.33 R (-40.0 pts) | YES | arm 0.67 T |
| NY | NY-NODE | 90 | 30 | arm 0.33T -> -0.50R (-45.0 pts); arm 0.67T -> +0.00R (+0.0 pts); arm 1.00T -> +0.17R (+15.0 pts) |  | 0.70, keep 0.67 | -0.50 R (-45.0 pts) | YES | arm 0.67 T |
| NY | NY-OFI | 60 | 60 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts); arm 1.00T -> +0.50R (+30.0 pts) |  | 0.70, keep 0.75 | -0.50 R (-30.0 pts) | YES | arm 0.67 T |
| NY | NY-BOLL | 120 | 60 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | -0.50 R (-60.0 pts) | YES | arm 0.67 T |
| NY | NY-EMA | 80 | 40 | arm 0.33T -> -0.50R (-40.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | -0.50 R (-40.0 pts) | YES | arm 0.67 T |
| NP | NP-BOND | 120 | 120 | arm 0.33T -> -0.50R (-60.0 pts); arm 0.50T -> +0.17R (+20.0 pts); arm 1.00T -> +0.50R (+60.0 pts) |  | 0.67, keep 0.75 | +0.17 R (+20.0 pts) | no (at/above entry) | arm 0.50 T |
| NP | NP-DOW | 80 | 40 | arm 0.33T -> -0.50R (-40.0 pts); arm 0.67T -> +0.00R (+0.0 pts); arm 1.00T -> +0.25R (+20.0 pts) |  | 0.70, keep 0.67 | -0.50 R (-40.0 pts) | YES | arm 0.67 T |
| NP | KO-NPA04 | 25 | 25 | arm 0.33T -> +0.00R (+0.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | +0.00 R (+0.0 pts) | no (at/above entry) | arm 0.33 T |
| NP | NP-DELTA | 60 | 60 | arm 0.33T -> -0.50R (-30.0 pts); arm 0.67T -> +0.00R (+0.0 pts) |  |  | -0.50 R (-30.0 pts) | YES | arm 0.67 T |

READ: (a) books whose stop right after the half is BELOW entry (the BE0.5 candidates): AS-FADE, KO-RVWB, AS-PNF (Asia); kolnb09, LO-BOND (London, -0.25 R); NY-NODE, NY-OFI, NY-BOLL, NY-EMA, konmc01, konma04, KO-NK2 (NY AM); NP-DOW, NP-DELTA (NY PM): the 0.5 R lock of the first third arms at 0.33 T and the breakeven lock only at 0.67 T. Between 0.5 T and 0.67 T the runner can give back the half-booked profit down to -0.5 R (e.g. NP-DELTA -30 pts, NY-NODE -45 pts, NY-BOLL -60 pts) before the engine exits. (b) books at or above entry after the half (BE0.5 changes nothing there unless the stop is exactly at entry): KO-FIB (+1.70 R = +51 pts by the give-back keep 0.85 armed at 0.5 T), KO-V3B16, AS-RSI (+0.3 R), NY-FIB (+0.38 R), LO-CRUDE (+0.22 R), NP-BOND (+0.17 R), KO-FADE and KO-NPA04 (entry). (c) EX-LON is right for the books in (b) and for KO-FADE / KO-NPA04; NOT right for the books in (a): in Asia AS-FADE, KO-RVWB, AS-PNF and in London LO-BOND the engine stop after the half is below entry. Exit word of every stop-out: `Stop`. The exit price of a stop-out is the resting stop level plus the stop-fill model (slippage), so a runner whose stop is at -0.5 R prints Stop at about -0.5 R.
Exact cells for BE0.5 (stop to entry immediately after the half, ptake third item 0.0) and entry + 0.10 R / + 0.25 R: TL3_V157BE_<session>_{BE0,BE10,BE25}_{H,N}, live cap cells, results to follow in MORNING.md.
