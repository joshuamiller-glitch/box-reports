# EX_FADE: a FADE book for the Asia lineup that can be reproduced live (EX-FADE under LEAD, 1 Dec 2026; research only: nothing on execution servers or live charts, nothing bought; tables first, caveats last)

Answers EX-WALL's question. Orders: exact engine for (a) RDO5 perturbed variants, (b) mom_28 levels_vwap_reject_native, (c) the other pure-bar fade cells positive in all five tape periods; then the real-size lineup effect, bare vs bare with both live rows. Code: code/ex_fade/ (fd_tape.py tape lists on the corrected-scale bars, build_set.py / build_l6.py exact sets, fd_read.py cell tables, cell6.py, lineup_fd.py, mom_build.py, fd_tape_rm.py).

LABELS (every number): EXACT ENGINE = TL3_HF_FD* (event file from the tape trade list, TL3_EV_JL3 clone + mfq_inject, book MF1, fee $4.84 per trade in, 42 months 2023-04..2026-10 without 2025-11 = 42 rows per set). "1 lot" = TL3_HF_<set>; "real-size" = the exact 6-lot twin TL3_HF_<set>_L6 divided by 6 and multiplied by the lots (4 lots for the fade slot; EX_LINEUP2 convention, mfq_inject so BookLock R follows the lots). Periods by ENTRY date in the cell tables: P0 2026-05-13..2026-10-30 (exact runs end 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..2025-11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..2024-11-12; QA = Aug-Oct 2023, QB = Jan-Mar 2025 (the two worst NQ quarters). Lineup tables use the EX_LINEUP2 / EX_BARE day key (ET exit + 7 h; P0 to 2026-11-08). TAPE = hf_core tape estimator, 1 lot, fee .84/trade, P0..P4 to 2026-11-13. BAR CONVENTION: "T0 / stored" = corrected-scale rows with the stored print rule (volume-clock rows: the closing print stays in its bar); "xR" = EX-RM exact-split bars on D8 run-merged prints (EX_RM.md section 2: exact split makes T-record = run-merged = NT8 raw ticks). Price rows (mom_28, dchg_10, dchg_20) have no volume clock; EX-RM did not rebuild them. EVERYTHING IS IN-SAMPLE (cells were picked on P0..P2 of the tape; P3 / P4 were not in the pick).

## 1. Answer first
* RDO5 (own-book wall fade, 15 s snapshot grid) does NOT survive the snapshot-timing perturbations on the EXACT engine either. 1 lot P0 / P1 / P2 / P3 / P4: as stored +12.9k / +19.2k / +11.9k / +10.6k / +5.9k; epoch-aligned grid +0.0k (+$35) / +11.6k / +5.3k / +5.6k / +16.9k; jitter seed 1 -7.6k / +10.7k / +17.3k / +6.6k / +14.8k; phase +6 s -0.5k / +11.3k / +10.5k / +11.1k / +9.7k. Real size (4 lots) P0: +71.0k stored vs +3.4k / -38.5k / -13.6k, max DD 32.8k vs 73.7k / 91.5k / 84.2k (QA Aug-Oct 2023 is identical for all variants because the wall lines were only rebuilt from 2024-05; the Jan-Mar 2025 quarter moves: +22.0k real size stored vs +1.6k / -5.7k / +18.2k). In the real-size lineup the perturbed RDO5 slots give worst period +124.6k..+137.1k and max DD 68k..79k against +149.0k and 67.7k for stored RDO5 (section 5).
* THE FADE BOOK THAT PASSES: mom_28 levels_vwap_reject_native (price-momentum bars, VWAP-line reject both sides, bracket 60 target / 120 stop, no time exit). With the bar-delta filter (FD_M28: vwap + vr800_1 + dlt): positive in all five periods (1 lot +16.6k / +15.0k / +16.1k / +22.2k / +19.1k), BOTH worst quarters positive (+5.0k / +6.3k), both sides positive in P0, P3, P4, 1-lot max DD 10.5k, 539 trades (0.45-0.85 per session), exact / tape P0 0.61. Real size 4 lots: +57.9k / +60.2k / +59.6k / +77.3k / +68.9k, QA +13.1k, QB +22.7k, max DD 38.8k, worst week -17.1k, 42 months +326.5k. Without the delta filter (FD_M28N: vwap + vr800_1, nothing but price, bar volume): 5 of 5 periods (+15.6k / +18.8k / +12.0k / +21.2k / +21.1k), both quarters positive (+2.6k / +2.0k), max DD 13.7k at 1 lot; real size +52.3k / +72.8k / +45.9k / +72.7k / +76.6k, QA +5.9k, QB +5.0k, max DD 46.9k.
* In the real-size 18-lot lineup (RDO4 x2, RDO5 x4, RDO6 x2, RDO18 x6, RDO25 x4), taking RDO5's four lots with FD_M28 x4 beats RDO5 on every consistency measure: worst period +190.5k (vs +149.0k), worst week -34.0k (vs -49.9k), max DD 62.4k (vs 67.7k), % weeks positive 65% (vs 61%), income +1,211.6k (vs +1,145.9k); both lineup quarters positive (+33.5k / +66.9k). FD_M28N x4: +183.5k / -38.3k / 67.3k / +1,210.7k. Hedge RDO5 x2 + FD_M28 x2: worst period +169.7k, worst week -41.4k, max DD 59.5k (lowest DD of the full-income rows), +1,178.7k. Table 5 ranks every row.
* WHICH CELL IS REPRODUCIBLE ON A LIVE NT8 FEED, PLAINLY: no depth feed is needed by mom_28, vsess_50 or any cell below. FD_M28N is the cleanest: its inputs are prints (momentum bar: closes when a print is N ticks net from the bar open; N = daily-scale ticks from the stats table), VWAP lines and the bar-volume ratio; NO aggressor side, NO book. FD_M28 additionally needs the BAR DELTA (buy minus sell volume: NT8's bid/ask classification is not identical to the exchange aggressor flag; untested here). RDO22 / FD_V50AR (vsess_50 session-volume bars, bare) need NO filter but the volume clock: reproducible only with the EX-RM exact-split rule and, per EX_RM section 4, moving the bar size 2% costs RDO22 a period. RDO5 needs the depth feed AND a phase-fragile 15 s clock: not reproducible. A custom momentum-bar type has to be coded in NT8 (no EX-PACKS pack for mom_28 exists yet).
* BOTH WORST QUARTERS (exact, 1 lot, QA / QB): pass: RDO5 (+3.6k / +8.6k, but not live-reproducible), FD_M28 (+5.0k / +6.3k), FD_M28N (+2.6k / +2.0k), vsess_50 on exact-split run-merged bars FD_V22R (+1.5k / +1.7k, RDO22 bracket) and FD_V50AR (+2.0k / +6.2k, bracket 120 / 30); the three perturbed RDO5 variants pass both quarters too but have P0 <= 0. FAIL one: RDO22 on the stored rule (-0.6k / +0.5k), FD_V50A stored (-0.4k / +4.4k), FD_V50B, FD_V50C, FD_D10A, FD_D10B, FD_D20 (-0.8k / -3.3k), FD_DOL (+0.6k / -0.8k).
* WHAT FAILS, plainly: (1) mom_28 is NOT a plateau in bar size: same trigger, filter and bracket on mom_20 (P0 -22.8k, 2 of 5 periods), mom_40 (P3 -8.0k, 4 of 5), mom_56 (2 of 5) fail on the tape; and the boundary test (rebuild with N 27 / 29 instead of 28, i.e. -3.6% / +3.6%) keeps FD_M28 at 5 of 5 periods but cuts the five-period tape sum from +97.0k (control, rebuilt) to +38.6k (27) and +67.0k (29), while FD_M28N goes from 5 of 5 (+77.7k) to 2 of 5 (+14.4k) and 4 of 5 (+54.6k) (section 6). Brackets (e_t40_s120, e_t60_s60, e_t120_s120) and the filter (dropping dlt, adding vwap only) are a plateau. (2) The volume-clock cells FD_V50B, FD_V50C (T60 time exits) are not positive in all periods at real size (4 of 5, P3 negative), FD_D10A/B, FD_D20, FD_DOL fail a period or a quarter (FD_D20 and FD_DOL are long-only). (3) The mom_28 pick is in-sample on a corrected-scale row; its P3 / P4 (not in the pick) are +22.2k / +19.1k at 1 lot (the best periods), which is encouraging but is one draw. (4) Exact / tape P0: FD_M28 0.61, FD_M28N 0.82: expect the live port to land below the tape.
* RDO22 under the EX-RM rule is better than on the stored rule: FD_V22R 1 lot +23.2k / +15.3k / +13.2k / +7.5k / +25.5k, quarters +1.5k / +1.7k (stored rule QA -0.6k), max DD 9.9k; FD_V50AR +25.9k / +16.9k / +16.4k / +10.7k / +17.0k, quarters +2.0k / +6.2k, max DD 11.2k, 4-lot real size worst period +19.3k, max DD 47.3k. In the tape estimator the exact-split rule moves the RDO22 P1 from +24.6k (stored) to +10.4k and V50A P1 from +25.1k to +3.8k (xT / xR identical to within 0.5%): the cell is convention dependent, which is the EX-RM point.
* Queue: 11 sets + FD_M28N + FD_V22R + FD_V50AR = 14 sets, 1-lot and 6-lot twins = 28 sets x 42 rows = 1,176 rows, all DONE. Class: the first 924 rows (11 sets x 2 x 42) class -3 (> 400 rows), the follow-ups class -5 (84 + 168 rows, each batch < 400) plus 2 rows (two clone sets re-queued a month that was stuck on a lease; not needed in the end). Asia fit rows kept priority (reorder dry then real, sorted-equal check True each time).

## 2. Exact engine, 1 lot, T0 / stored bars (TL3_HF_*, book MF1, fee in; P0 to 2026-10-30; trades per session = trades / business days of the period; DD = max drawdown of the period's trade sequence)
Cells: RDO5 (stored), FD_R5EP / FD_R5J1 / FD_R5P6 = RDO5 with epoch-aligned grid / jitter seed 1 / phase +6 s (tape lists from the EX-WALL perturbed runs), FD_M28 (mom_28, LAD levels_vwap_reject_native_13953_both_WITH, vwap+vr800_1+dlt, e_t60_s120_T0_cd5), FD_M28N (same, vwap+vr800_1), RDO22 (vsess_50 bare e_t60_s30_T0), FD_V50A / B / C (vsess_50 bare, e_t120_s30_T0 / e_t60_s120_T60 / e_t120_s30_T60), FD_D10A (dchg_10 stack_reject vwap+vr800_1+dlt+B_psar c_t12_s60) / FD_D10B (vwap+ema100+vr800_1+B_ma_ema), FD_D20 (dchg_20 vwap_false_break long-only ema200+lb20+B_heikin e_t120_s30), FD_DOL (dol_500 swsr5 break INV long-only B_psar&B_adx_di+vwap d_x25_T60). The tape lists reproduce the EX-WALL tape P0..P4 to the dollar; the vsess_50 e_t60_s30 event file equals RDO22's (1,730 events).
| set | months | n | P0 | P1 | P2 | P3 | P4 | QA | QB | ALL | ALL maxDD | P0..P4 DD | P0 L/S | P3 L/S | P4 L/S | trades/sess P0..P4 | exact/tape P0 (tape P0) | ALL L/S |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO5 | 42 | 1281 | +12.9k | +19.2k | +11.9k | +10.6k | +5.9k | +3.6k | +8.6k | +70.0k | 10.8k | 6.7 9.6 5.7 5.8 10.8 | +3.1k/+9.8k | +9.0k/+1.6k | +10.6k/-4.7k | 1.24 1.44 1.48 1.48 1.58 | 0.45 (+28.6k) | +60.8k/+9.2k |
| FD_R5EP | 42 | 1268 | +0.0k | +11.6k | +5.3k | +5.6k | +16.9k | +3.6k | +0.7k | +49.1k | 21.4k | 21.4 8.8 11.2 9.3 4.8 | -5.9k/+5.9k | +3.1k/+2.5k | +17.2k/-0.3k | 1.26 1.38 1.54 1.43 1.51 | 0.02 (+1.6k) | +36.3k/+12.8k |
| FD_R5J1 | 42 | 1285 | -7.6k | +10.7k | +17.3k | +6.6k | +14.8k | +3.6k | +2.3k | +50.5k | 23.2k | 18.2 11.9 6.4 5.6 5.3 | -1.2k/-6.4k | +4.8k/+1.9k | +15.9k/-1.1k | 1.24 1.55 1.50 1.53 1.47 | -1.62 (+4.7k) | +49.5k/+1.0k |
| FD_R5P6 | 42 | 1321 | -0.5k | +11.3k | +10.5k | +11.1k | +9.7k | +3.6k | +7.6k | +51.4k | 19.9k | 19.9 10.8 6.6 7.1 7.2 | +2.7k/-3.2k | +4.7k/+6.4k | +14.4k/-4.7k | 1.35 1.57 1.56 1.52 1.55 | 0.13 (-3.5k) | +50.8k/+0.6k |
| FD_M28 | 42 | 539 | +16.6k | +15.0k | +16.1k | +22.2k | +19.1k | +5.0k | +6.3k | +93.7k | 10.5k | 10.0 10.5 7.7 2.4 2.3 | +4.2k/+12.4k | +9.7k/+12.5k | +5.7k/+13.4k | 0.85 0.64 0.73 0.45 0.53 | 0.61 (+27.2k) | +26.4k/+67.3k |
| FD_M28N | 42 | 574 | +15.6k | +18.8k | +12.0k | +21.2k | +21.1k | +2.6k | +2.0k | +93.0k | 13.7k | 13.7 8.1 7.9 2.8 2.1 | +4.3k/+11.3k | +8.3k/+12.9k | +8.1k/+13.0k | 0.91 0.70 0.75 0.49 0.60 | 0.82 (+19.0k) | +30.2k/+62.9k |
| RDO22 | 42 | 1605 | +21.7k | +17.5k | +17.2k | +8.2k | +27.5k | -0.6k | +0.5k | +94.5k | 12.2k | 7.3 10.9 6.0 9.1 5.2 | +17.8k/+3.9k | +2.1k/+6.2k | +13.8k/+13.7k | 2.52 2.11 1.79 1.98 1.62 | 0.81 (+26.7k) | +59.4k/+35.1k |
| FD_V50A | 42 | 1407 | +25.0k | +14.7k | +22.0k | +4.7k | +15.8k | -0.4k | +4.4k | +89.0k | 13.7k | 9.2 13.7 5.2 13.0 5.3 | +22.0k/+3.0k | +4.0k/+0.7k | +13.3k/+2.5k | 2.07 1.75 1.56 1.73 1.42 | 0.97 (+25.7k) | +74.1k/+14.9k |
| FD_V50B | 42 | 2399 | +5.4k | +21.8k | +12.0k | +0.5k | +4.6k | -4.3k | +1.2k | +26.7k | 25.0k | 25.0 6.3 11.6 16.6 10.3 | +0.7k/+4.7k | +5.9k/-5.3k | +8.6k/-4.0k | 2.62 2.49 2.65 2.53 2.55 | 0.53 (+10.1k) | +23.7k/+3.0k |
| FD_V50C | 42 | 2371 | +7.4k | +6.9k | +13.5k | +3.4k | +5.4k | -3.7k | +7.8k | +17.3k | 21.4k | 13.2 11.3 6.6 12.0 5.9 | +6.0k/+1.4k | -1.7k/+5.1k | +8.3k/-2.9k | 2.48 2.44 2.65 2.47 2.56 | 0.65 (+11.4k) | +24.1k/-6.9k |
| FD_D10A | 42 | 1208 | +2.8k | +8.1k | +3.9k | +6.2k | +6.6k | -2.6k | +6.6k | +30.1k | 10.2k | 3.6 3.8 10.2 3.1 5.4 | +0.5k/+2.3k | +6.2k/-0.0k | +3.4k/+3.2k | 1.28 1.31 1.58 1.20 1.42 | 0.57 (+5.0k) | +22.1k/+8.0k |
| FD_D10B | 42 | 1681 | +6.5k | +16.0k | +7.4k | -0.7k | +2.4k | -0.7k | +1.8k | +35.6k | 10.3k | 5.4 3.2 9.7 4.1 10.3 | +8.7k/-2.2k | -2.3k/+1.6k | +0.3k/+2.1k | 2.16 1.97 2.11 1.57 1.93 | 0.83 (+7.8k) | +22.8k/+12.9k |
| FD_D20 | 42 | 708 | +35.1k | +11.5k | +18.6k | +3.2k | +0.3k | -0.8k | -3.3k | +68.6k | 9.8k | 6.3 6.1 3.0 8.8 4.4 | +35.1k/+0.0k | +3.2k/+0.0k | +0.3k/+0.0k | 1.30 0.97 0.81 0.90 0.64 | 1.05 (+33.3k) | +68.6k/+0.0k |
| FD_DOL | 42 | 508 | +10.7k | +2.0k | +4.8k | +1.8k | +0.5k | +0.6k | -0.8k | +15.3k | 6.8k | 1.5 3.1 2.0 3.3 3.5 | +0.0k/+10.7k | +0.0k/+1.8k | +0.0k/+0.5k | 0.77 0.64 0.65 0.50 0.42 | 1.32 (+8.1k) | +0.0k/+15.3k |

## 3. Same sets on the EX-RM rule (exact-split, run-merged prints "xR"; vsess_50 only), exact engine 1 lot, and tape on xT / xR
Exact engine, 1 lot (FD_V22R = RDO22 cell, FD_V50AR = bracket 120 / 30; same columns as section 2):
| set | months | n | P0 | P1 | P2 | P3 | P4 | QA | QB | ALL | ALL maxDD | P0..P4 DD | P0 L/S | P3 L/S | P4 L/S | trades/sess P0..P4 | exact/tape P0 (tape P0) | ALL L/S |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FD_V22R | 42 | 1587 | +23.2k | +15.3k | +13.2k | +7.5k | +25.5k | +1.5k | +1.7k | +89.2k | 9.9k | 8.2 9.0 7.7 7.9 5.3 | +4.8k/+18.4k | +7.4k/+0.1k | +11.3k/+14.2k | 2.50 2.06 1.83 1.94 1.53 | 1.02 (+22.7k) | +39.0k/+50.2k |
| FD_V50AR | 42 | 1407 | +25.9k | +16.9k | +16.4k | +10.7k | +17.0k | +2.0k | +6.2k | +92.9k | 11.2k | 9.7 9.4 6.2 11.2 4.7 | +11.5k/+14.5k | +8.8k/+1.9k | +14.7k/+2.3k | 2.10 1.68 1.60 1.75 1.38 | 0.93 (+27.9k) | +56.2k/+36.7k |

Tape estimator, 1 lot, K periods to 11-13 (P0..P4), max DD = largest of the five periods; xT = exact-split on T records, xR = exact-split on run-merged prints (identical bars; only the known time differs):
| cell | conv | P0 | P1 | P2 | P3 | P4 | Q Aug-Oct23 | Q Jan-Mar25 | max DD | P0 trades | P0..P4 trades |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO22 e_t60_s30_T0 | xT | +26.6k | +10.4k | +10.5k | +8.7k | +28.5k | +1.1k | +1.0k | 10.4k | 358 | 1345 |
| V50A e_t120_s30_T0 | xT | +31.0k | +3.8k | +12.6k | +18.8k | +25.5k | +1.6k | +10.6k | 15.7k | 317 | 1192 |
| V50B e_t60_s120_T60 | xT | +10.2k | +15.6k | +5.0k | +23.5k | +5.2k | -4.8k | +12.4k | 23.0k | 343 | 1647 |
| V50C e_t120_s30_T60 | xT | +21.2k | +2.2k | +10.3k | +4.3k | +4.6k | -3.6k | +0.7k | 14.8k | 366 | 1737 |
| RDO22 e_t60_s30_T0 | xR | +26.6k | +10.4k | +11.4k | +8.8k | +27.6k | +1.1k | +1.0k | 10.4k | 358 | 1346 |
| V50A e_t120_s30_T0 | xR | +31.0k | +3.8k | +13.5k | +18.8k | +25.5k | +1.6k | +10.6k | 15.7k | 317 | 1193 |
| V50B e_t60_s120_T60 | xR | +10.3k | +15.7k | +4.8k | +23.5k | +5.0k | -4.8k | +12.3k | 22.9k | 343 | 1647 |
| V50C e_t120_s30_T60 | xR | +21.3k | +2.3k | +10.2k | +4.2k | +4.4k | -3.7k | +0.6k | 14.7k | 366 | 1737 |
Stored-rule tape (EX-WALL section 4): RDO22 +29.9k / +24.6k / +18.8k / +7.7k / +27.4k (e_t60_s30), V50A +23.5k / +25.1k / +15.7k / +9.8k / +23.8k, V50B +10.5k / +22.4k / +15.0k / +6.4k / +5.8k, V50C +12.7k / +16.7k / +16.5k / +1.3k / +6.8k. The exact-split rule changes P1 and P2 by 10-20k and P3 for V50B by +17k: this is the EX-RM convention effect, not noise of mine. LABEL: FD_M28, FD_M28N, FD_D*, FD_R5* are price rows or time rows: they were NOT rebuilt on exact-split bars (EX-RM built xT / xR only for vol_500, vol_2600, vsess_30, vsess_50, dlt_100, dol_350).

## 4. Real size (exact 6-lot twin / 6 x 4 lots), cells alone
| cell (4 lots, real-size) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | Q Aug-Oct 23 | Q Jan-Mar 25 | both Q + | max DD ALL | worst week | ALL net |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO5 | +71.0k | +69.6k | +35.3k | +35.8k | +21.0k | +21.0k | 5/5 | +15.2k | +22.0k | YES | 32.8k | -12.9k | +260.8k |
| RDO22 | +68.1k | +41.4k | +66.9k | +22.0k | +88.1k | +22.0k | 5/5 | -6.8k | +1.3k | no | 54.2k | -19.3k | +280.4k |
| FD_R5EP | +3.4k | +41.5k | +16.4k | +16.5k | +51.8k | +3.4k | 5/5 | +15.2k | +1.6k | YES | 73.7k | -17.3k | +159.6k |
| FD_R5J1 | -38.5k | +48.4k | +50.9k | +11.4k | +55.7k | -38.5k | 4/5 | +15.2k | -5.7k | no | 91.5k | -15.7k | +157.2k |
| FD_R5P6 | -13.6k | +47.6k | +25.1k | +23.9k | +28.8k | -13.6k | 4/5 | +15.2k | +18.2k | YES | 84.2k | -18.9k | +139.7k |
| FD_M28 | +57.9k | +60.2k | +59.6k | +77.3k | +68.9k | +57.9k | 5/5 | +13.1k | +22.7k | YES | 38.8k | -17.1k | +326.5k |
| FD_M28N | +52.3k | +72.8k | +45.9k | +72.7k | +76.6k | +45.9k | 5/5 | +5.9k | +5.0k | YES | 46.9k | -17.1k | +325.6k |
| FD_V22R | +81.4k | +15.2k | +59.5k | +18.0k | +86.3k | +15.2k | 5/5 | +3.3k | +4.4k | YES | 49.6k | -14.9k | +267.3k |
| FD_V50AR | +98.9k | +19.3k | +69.0k | +49.5k | +60.3k | +19.3k | 5/5 | +6.0k | +33.2k | YES | 47.3k | -23.2k | +303.6k |
| FD_V50A | +77.0k | +25.0k | +84.7k | +15.5k | +52.5k | +15.5k | 5/5 | -3.4k | +16.4k | no | 63.7k | -32.6k | +262.7k |
| FD_V50B | +5.4k | +51.9k | +40.7k | -9.5k | +5.7k | -9.5k | 4/5 | -17.0k | -0.3k | no | 109.1k | -19.3k | +30.7k |
| FD_V50C | +28.5k | +2.2k | +54.2k | -6.9k | +12.8k | -6.9k | 4/5 | -14.7k | +19.7k | no | 87.4k | -27.7k | +14.5k |
| FD_D10A | +5.8k | +29.0k | -4.3k | +13.1k | +23.3k | -4.3k | 4/5 | -11.2k | +15.2k | no | 43.9k | -12.8k | +61.1k |
| FD_D10B | +10.3k | +60.6k | +19.6k | -1.6k | -18.1k | -18.1k | 3/5 | -3.1k | +2.5k | no | 38.0k | -29.1k | +79.3k |
| FD_D20 | +108.7k | +11.3k | +65.1k | +15.9k | -1.1k | -1.1k | 4/5 | -3.4k | -8.0k | no | 40.2k | -17.9k | +201.9k |
| FD_DOL | +32.2k | +7.7k | +11.4k | +0.7k | +1.6k | +0.7k | 5/5 | +2.2k | -3.7k | no | 30.7k | -8.0k | +32.6k |
(FD_V22R / FD_V50AR are on the EX-RM exact-split bars; every other row is on the stored rule. RDO5 variants share QA because the lines before 2024-05 are the stored ones.)

## 5. Real-size 18-lot lineup with the RDO5 slot (4 lots) taken by each fade candidate, bare vs bare, both live rows (exact; others RDO4 x2, RDO6 x2, RDO18 x6, RDO25 x4 on the stored T-record rule; P0 to 2026-11-08; Q columns = the two worst NQ quarters of the whole lineup)
Ranked by consistency first (mean rank of worst-period net, worst week, ALL max DD; income only breaks ties), then income:
| rank | lineup slot (18 lots; others RDO4 x2, RDO6 x2, RDO18 x6, RDO25 x4 exact real-size) | worst period | periods + | worst week | ALL max DD | worst-period DD | Q Aug-Oct23 / Q Jan-Mar25 (lineup) | ALL net | mean rank (worst period, worst week, DD) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | RDO5 -> FD_M28 x4 [real-size] | +190.5k | 5/5 | -34.0k | 62.4k | 62.4k | +33.5k / +66.9k | +1211.6k | 2.7 |
| 2 | FD_M28 x2 + RDO22 x2 [real-size] | +162.8k | 5/5 | -37.8k | 63.1k | 63.1k | +23.5k / +56.2k | +1188.6k | 4.7 |
| 3 | RDO5 -> FD_M28N x4 [real-size] | +183.5k | 5/5 | -38.3k | 67.3k | 67.3k | +26.3k / +49.2k | +1210.7k | 5.0 |
| 4 | HEDGE RDO5 x2 + FD_M28 x2 [real-size] | +169.7k | 5/5 | -41.4k | 59.5k | 59.5k | +34.5k / +66.6k | +1178.7k | 5.0 |
| 5 | HEDGE RDO5 x2 + FD_M28N x2 [real-size] | +167.4k | 5/5 | -39.5k | 60.4k | 60.4k | +30.9k / +57.7k | +1178.3k | 5.0 |
| 6 | FD_M28 x2 + FD_V50A x2 [real-size] | +159.6k | 5/5 | -38.8k | 65.6k | 65.6k | +25.2k / +63.8k | +1179.7k | 7.3 |
| 7 | FD_M28N x2 + RDO22 x2 [real-size] | +160.5k | 5/5 | -39.9k | 63.5k | 63.5k | +19.9k / +47.4k | +1188.1k | 7.7 |
| 8 | FD_M28N x2 + FD_V22R x2 [real-size] | +158.5k | 5/5 | -41.9k | 62.0k | 62.0k | +25.0k / +48.9k | +1181.6k | 8.3 |
| 9 | RDO5 -> FD_DOL x4 [real-size] | +113.9k | 5/5 | -32.7k | 55.4k | 55.4k | +22.5k / +40.5k | +917.7k | 8.3 |
| 10 | RDO5 -> FD_V50AR x4 [real-size] | +162.6k | 5/5 | -42.9k | 79.6k | 79.6k | +26.4k / +77.4k | +1188.7k | 13.3 |
| 11 | ALL-NEW as picked (RDO5 x4 exact real-size) | +149.0k | 5/5 | -49.9k | 67.7k | 67.7k | +35.6k / +66.2k | +1145.9k | 13.7 |
| 12 | RDO5 -> FD_D10A x4 [real-size] | +126.2k | 5/5 | -39.2k | 71.3k | 71.3k | +9.1k / +59.5k | +946.2k | 14.0 |
| 13 | HEDGE RDO5 x2 + RDO22 x2 [real-size] | +142.1k | 5/5 | -45.4k | 71.0k | 67.0k | +24.6k / +55.9k | +1155.7k | 14.3 |
| 14 | HEDGE RDO5 x2 + FD_R5P6 x2 [real-size] | +143.0k | 5/5 | -52.3k | 69.9k | 69.9k | +35.6k / +64.3k | +1085.3k | 15.3 |
| 15 | no fade: RDO5 dropped, +4 lots RDO18 | +140.7k | 5/5 | -43.9k | 76.4k | 76.4k | +20.9k / +57.2k | +1024.2k | 15.3 |
| 16 | RDO5 -> RDO22 x4 [real-size] | +135.2k | 5/5 | -41.5k | 90.5k | 69.9k | +13.6k / +45.6k | +1165.5k | 16.7 |
| 17 | HEDGE RDO5 x2 + FD_V50A x2 [real-size] | +138.8k | 5/5 | -47.3k | 72.4k | 72.4k | +26.3k / +63.4k | +1146.8k | 16.7 |
| 18 | RDO5 -> FD_R5EP x4 [real-size] | +129.7k | 5/5 | -51.9k | 72.1k | 72.1k | +35.6k / +45.8k | +1044.7k | 18.3 |
| 19 | RDO5 -> FD_V22R x4 [real-size] | +131.1k | 5/5 | -45.5k | 79.0k | 79.0k | +23.7k / +48.6k | +1152.4k | 18.7 |
| 20 | RDO5 -> FD_V50B x4 [real-size] | +103.7k | 5/5 | -38.4k | 93.1k | 93.1k | +3.4k / +44.0k | +915.8k | 18.7 |
| 21 | RDO5 -> FD_V50A x4 [real-size] | +128.7k | 5/5 | -44.7k | 82.4k | 81.2k | +17.0k / +60.6k | +1147.8k | 19.0 |
| 22 | RDO5 -> FD_R5J1 x4 [real-size] | +124.6k | 5/5 | -52.9k | 68.4k | 68.4k | +35.6k / +38.5k | +1042.3k | 19.0 |
| 23 | RDO5 -> FD_R5P6 x4 [real-size] | +137.1k | 5/5 | -54.8k | 79.0k | 79.0k | +35.6k / +62.4k | +1024.8k | 19.7 |
| 24 | RDO5 -> FD_D20 x4 [real-size] | +128.3k | 5/5 | -56.5k | 76.2k | 76.2k | +17.0k / +36.2k | +1087.0k | 21.0 |
| 25 | RDO5 -> FD_D10B x4 [real-size] | +111.4k | 5/5 | -43.3k | 98.1k | 98.1k | +17.3k / +46.7k | +964.4k | 21.3 |
| 26 | RDO5 -> FD_V50C x4 [real-size] | +106.2k | 5/5 | -45.4k | 92.7k | 83.1k | +5.7k / +63.9k | +899.6k | 22.0 |

Full table (real-size rows + both live rows + 1-lot-scaled basis in the lineup_fd output):
| row | P0 | P1 | P2 | P3 | P4 | worst period | Q Aug-Oct 23 / Q Jan-Mar 25 | max DD within P0 / P1 / P2 / P3 / P4 | worst-period DD | worst week | % weeks + | periods + | ALL net | ALL max DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LIVE TRIO BARE (6+6+6, TL3_EXF_AL_BARE) | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | +27.2k / -59.9k | 108.0k / 93.0k / 74.4k / 116.1k / 78.6k | 116.1k | -76.0k | 64% | 5 / 5 | +1918.3k | 116.1k |
| LIVE TRIO AS BUILT (v47 layers) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | +41.7k / -8.5k | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k | 48.3k | -36.5k | 61% | 5 / 5 | +1070.3k | 51.1k |
| ALL-NEW as picked (RDO5 x4 exact real-size) | +288.8k | +242.1k | +172.8k | +149.0k | +150.5k | +149.0k | +35.6k / +66.2k | 39.1k / 66.0k / 41.0k / 46.7k / 67.7k | 67.7k | -49.9k | 61% | 5 / 5 | +1145.9k | 67.7k |
| no fade: RDO5 dropped, +4 lots RDO18 | +248.3k | +192.3k | +170.2k | +140.7k | +158.8k | +140.7k | +20.9k / +57.2k | 45.0k / 64.0k / 46.1k / 44.0k / 76.4k | 76.4k | -43.9k | 61% | 5 / 5 | +1024.2k | 76.4k |
| RDO5 -> RDO22 x4 [real-size] | +285.9k | +213.9k | +204.4k | +135.2k | +217.5k | +135.2k | +13.6k / +45.6k | 49.8k / 68.2k / 54.6k / 66.0k / 69.9k | 69.9k | -41.5k | 58% | 5 / 5 | +1165.5k | 90.5k |
| RDO5 -> FD_R5EP x4 [real-size] | +221.1k | +214.0k | +154.0k | +129.7k | +181.2k | +129.7k | +35.6k / +45.8k | 70.8k / 72.1k / 49.0k / 62.2k / 61.6k | 72.1k | -51.9k | 60% | 5 / 5 | +1044.7k | 72.1k |
| RDO5 -> FD_R5J1 x4 [real-size] | +179.2k | +220.9k | +188.4k | +124.6k | +185.1k | +124.6k | +35.6k / +38.5k | 48.2k / 68.4k / 52.7k / 52.2k / 64.6k | 68.4k | -52.9k | 62% | 5 / 5 | +1042.3k | 68.4k |
| RDO5 -> FD_R5P6 x4 [real-size] | +204.1k | +220.1k | +162.7k | +137.1k | +158.2k | +137.1k | +35.6k / +62.4k | 79.0k / 76.3k / 56.4k / 55.2k / 76.1k | 79.0k | -54.8k | 59% | 5 / 5 | +1024.8k | 79.0k |
| RDO5 -> FD_M28 x4 [real-size] | +275.6k | +232.8k | +197.1k | +190.5k | +198.3k | +190.5k | +33.5k / +66.9k | 53.0k / 50.9k / 62.4k / 37.6k / 59.7k | 62.4k | -34.0k | 65% | 5 / 5 | +1211.6k | 62.4k |
| RDO5 -> FD_M28N x4 [real-size] | +270.0k | +245.3k | +183.5k | +185.9k | +206.0k | +183.5k | +26.3k / +49.2k | 67.3k / 45.1k / 59.5k / 41.9k / 60.6k | 67.3k | -38.3k | 66% | 5 / 5 | +1210.7k | 67.3k |
| RDO5 -> FD_V22R x4 [real-size] | +299.1k | +187.8k | +197.0k | +131.1k | +215.7k | +131.1k | +23.7k / +48.6k | 43.4k / 79.0k / 64.6k / 56.6k / 66.5k | 79.0k | -45.5k | 58% | 5 / 5 | +1152.4k | 79.0k |
| RDO5 -> FD_V50AR x4 [real-size] | +316.7k | +191.8k | +206.6k | +162.6k | +189.7k | +162.6k | +26.4k / +77.4k | 51.2k / 79.6k / 59.0k / 67.6k / 72.5k | 79.6k | -42.9k | 58% | 5 / 5 | +1188.7k | 79.6k |
| RDO5 -> FD_V50A x4 [real-size] | +294.7k | +197.6k | +222.3k | +128.7k | +181.9k | +128.7k | +17.0k / +60.6k | 45.8k / 74.0k / 39.9k / 77.1k / 81.2k | 81.2k | -44.7k | 57% | 5 / 5 | +1147.8k | 82.4k |
| RDO5 -> FD_V50B x4 [real-size] | +223.2k | +224.4k | +178.2k | +103.7k | +135.1k | +103.7k | +3.4k / +44.0k | 87.2k / 55.3k / 72.4k / 85.1k / 93.1k | 93.1k | -38.4k | 59% | 5 / 5 | +915.8k | 93.1k |
| RDO5 -> FD_V50C x4 [real-size] | +246.3k | +174.7k | +191.7k | +106.2k | +142.3k | +106.2k | +5.7k / +63.9k | 72.3k / 71.3k / 56.3k / 73.9k / 83.1k | 83.1k | -45.4k | 58% | 5 / 5 | +899.6k | 92.7k |
| RDO5 -> FD_D10A x4 [real-size] | +223.5k | +201.5k | +133.3k | +126.2k | +152.7k | +126.2k | +9.1k / +59.5k | 38.6k / 54.9k / 71.3k / 36.8k / 66.8k | 71.3k | -39.2k | 63% | 5 / 5 | +946.2k | 71.3k |
| RDO5 -> FD_D10B x4 [real-size] | +228.0k | +233.1k | +157.1k | +111.5k | +111.4k | +111.4k | +17.3k / +46.7k | 46.5k / 58.3k / 67.5k / 46.6k / 98.1k | 98.1k | -43.3k | 62% | 5 / 5 | +964.4k | 98.1k |
| RDO5 -> FD_D20 x4 [real-size] | +326.5k | +183.8k | +202.7k | +129.1k | +128.3k | +128.3k | +17.0k / +36.2k | 47.8k / 74.3k / 38.1k / 47.0k / 76.2k | 76.2k | -56.5k | 64% | 5 / 5 | +1087.0k | 76.2k |
| RDO5 -> FD_DOL x4 [real-size] | +250.0k | +180.2k | +148.9k | +113.9k | +131.0k | +113.9k | +22.5k / +40.5k | 32.2k / 50.1k / 46.8k / 34.5k / 55.4k | 55.4k | -32.7k | 61% | 5 / 5 | +917.7k | 55.4k |
| HEDGE RDO5 x2 + RDO22 x2 [real-size] | +287.3k | +228.0k | +188.6k | +142.1k | +184.0k | +142.1k | +24.6k / +55.9k | 41.0k / 67.0k / 42.0k / 49.6k / 66.8k | 67.0k | -45.4k | 58% | 5 / 5 | +1155.7k | 71.0k |
| HEDGE RDO5 x2 + FD_M28 x2 [real-size] | +282.2k | +237.4k | +185.0k | +169.7k | +174.4k | +169.7k | +34.5k / +66.6k | 38.7k / 58.0k / 49.7k / 42.1k / 59.5k | 59.5k | -41.4k | 61% | 5 / 5 | +1178.7k | 59.5k |
| HEDGE RDO5 x2 + FD_M28N x2 [real-size] | +279.4k | +243.7k | +178.1k | +167.4k | +178.2k | +167.4k | +30.9k / +57.7k | 45.9k / 55.2k / 46.7k / 44.2k / 60.4k | 60.4k | -39.5k | 62% | 5 / 5 | +1178.3k | 60.4k |
| HEDGE RDO5 x2 + FD_V50A x2 [real-size] | +291.8k | +219.8k | +197.5k | +138.8k | +166.2k | +138.8k | +26.3k / +63.4k | 35.0k / 69.5k / 37.5k / 51.8k / 72.4k | 72.4k | -47.3k | 58% | 5 / 5 | +1146.8k | 72.4k |
| HEDGE RDO5 x2 + FD_R5P6 x2 [real-size] | +246.5k | +231.1k | +167.7k | +143.0k | +154.3k | +143.0k | +35.6k / +64.3k | 49.9k / 68.2k / 42.6k / 49.6k / 69.9k | 69.9k | -52.3k | 59% | 5 / 5 | +1085.3k | 69.9k |
| FD_M28 x2 + RDO22 x2 [real-size] | +280.7k | +223.3k | +200.7k | +162.8k | +207.9k | +162.8k | +23.5k / +56.2k | 45.9k / 59.5k / 54.7k / 49.3k / 63.1k | 63.1k | -37.8k | 61% | 5 / 5 | +1188.6k | 63.1k |
| FD_M28 x2 + FD_V50A x2 [real-size] | +285.2k | +215.2k | +209.7k | +159.6k | +190.1k | +159.6k | +25.2k / +63.8k | 40.2k / 61.6k / 48.6k / 52.8k / 65.6k | 65.6k | -38.8k | 60% | 5 / 5 | +1179.7k | 65.6k |
| FD_M28N x2 + RDO22 x2 [real-size] | +278.0k | +229.6k | +193.9k | +160.5k | +211.8k | +160.5k | +19.9k / +47.4k | 53.1k / 56.6k / 54.7k / 49.3k / 63.5k | 63.5k | -39.9k | 61% | 5 / 5 | +1188.1k | 63.5k |
| FD_M28N x2 + FD_V22R x2 [real-size] | +284.6k | +216.6k | +190.3k | +158.5k | +210.9k | +158.5k | +25.0k / +48.9k | 46.3k / 62.0k / 61.1k / 47.4k / 61.0k | 62.0k | -41.9k | 62% | 5 / 5 | +1181.6k | 62.0k |

Reading: FD_M28 x4 in the RDO5 slot (or RDO5 x2 + FD_M28 x2) is the only slot that improves the worst period, the worst week, max DD AND income at the same time. FD_M28N x4 is within 3k of it on the worst period and 5k on max DD. vsess_50 slots (RDO22, FD_V22R, FD_V50AR) add income and one adds DD (RDO22 slot: ALL max DD 90.5k, the drawdown sits in 2023-04..10 outside the five periods). The perturbed RDO5 slots lose 12-25k of worst period and add 1-12k of DD against stored RDO5: the lineup should not count on RDO5's stored series. NOTE mixed convention: the other four books are on the stored T-record rule; the lineups on EX-RM exact-split bars are EX_RM section 6 (tape) and EX-FIT.

## 6. mom_28: plateau and boundary-perturbation tests (tape, 1 lot, in-sample)
Plateau (P0..P4 to 11-13, stored corrected rows):
| variant | P0 | P1 | P2 | P3 | P4 | periods + | max DD of the five |
|---|---|---|---|---|---|---|---|
| mom_28 as FD_M28 (vwap+vr800_1+dlt, e_t60_s120) | +23.6k | +19.3k | +17.2k | +22.4k | +21.5k | 5/5 | 11.8k |
| bracket e_t40_s120 | +18.8k | +16.2k | +11.6k | +21.3k | +15.5k | 5/5 | 11.3k |
| bracket e_t60_s60 | +22.2k | +12.8k | +17.5k | +11.1k | +18.6k | 5/5 | 10.9k |
| bracket e_t120_s120 | +11.6k | +19.5k | +15.2k | +14.6k | +17.3k | 5/5 | 18.0k |
| mom_20 (same trigger / filter / bracket) | -22.8k | +9.1k | -1.4k | -4.7k | +17.3k | 2/5 | 42.0k |
| mom_40 | +6.8k | +9.6k | +12.2k | -8.0k | +9.8k | 4/5 | 13.8k |
| mom_56 | -2.7k | +1.2k | -7.7k | -7.1k | +3.7k | 2/5 | 13.0k |
| filter bare | +15.3k | -5.9k | -3.0k | +34.6k | +7.7k | 3/5 | 23.2k |
| filter vwap | +49.1k | +4.0k | +1.8k | +45.4k | +7.9k | 5/5 | 15.5k |
| filter vwap+vr800_1 (= FD_M28N) | +17.2k | +22.4k | +14.4k | +21.3k | +23.4k | 5/5 | 11.6k |
(brackets e_t90_s120 and e_t60_s90 are not in the exit grid.)

Boundary perturbation: mom rows rebuilt with the corrected stats (fullstats2) for p = 27 / 28 / 29 (N -3.6% / control / +3.6%), months 2024-02..2026-11 only, same code path, same cell. The rebuilt control is not bar-for-bar the stored row (stats differ slightly: e.g. 2026-10 9,259 vs 10,438 bars), so compare the three rows with each other:
| row (tape, 1 lot, rebuilt rows 2024-02..2026-11) | P0 | P1 | P2 | P3 | P4 | periods + | five-period sum | max DD of the five |
|---|---|---|---|---|---|---|---|---|
| FD_M28 (with dlt), N 27 (-3.6%) | +2.0k | +17.7k | +3.7k | +2.3k | +12.9k | 5/5 | +38.6k | 16.9k |
| FD_M28, N 28 (control, rebuilt) | +21.6k | +16.5k | +18.2k | +20.4k | +20.3k | 5/5 | +97.0k | 12.2k |
| FD_M28, N 29 (+3.6%) | +13.3k | +4.2k | +8.2k | +28.4k | +12.9k | 5/5 | +67.0k | 15.2k |
| FD_M28N (no dlt), N 27 | -9.6k | +14.2k | -2.7k | -2.6k | +15.1k | 2/5 | +14.4k | 23.4k |
| FD_M28N, N 28 (control, rebuilt) | +11.9k | +19.5k | +9.7k | +18.0k | +18.6k | 5/5 | +77.7k | 13.9k |
| FD_M28N, N 29 | +19.1k | +3.8k | -3.9k | +25.4k | +10.2k | 4/5 | +54.6k | 20.0k |
Reading: the sign survives a 3.6% change of the bar size only with the delta filter, and the income does not (-60% at N 27, -31% at N 29). By the EX-RM rule (a result that flips with a small boundary move should not sit in a lineup) FD_M28N is boundary-fragile and FD_M28 is borderline (no period flips, income collapses). The same rule applies to RDO22 (EX_RM section 4: 3 of 5 at +-2% volume size). The honest ranking for LIVE reproducibility is therefore: nothing here is boundary-robust; FD_M28 / FD_M28N have the best 5-period consistency but need an exactly matching momentum-bar builder (N from the stats table, prints not trades), the vsess_50 cells need the exact-split volume builder.

## 7. Which inputs each candidate needs
| cell | bar clock | filters | depth feed | aggressor side | NT8 live note |
|---|---|---|---|---|---|
| FD_M28N | mom_28 price-momentum bars (N ticks from stats table) | vwap + vr800_1 (bar volume ratio) | no | no | custom bar type; exact N must match (section 6) |
| FD_M28 | same | + bar delta sign | no | yes (bar delta) | NT8 bid / ask classification is not the exchange aggressor flag |
| RDO22 / FD_V22R / FD_V50AR | vsess_50 session-volume bars, exact split | none (bare) | no | no | exact-split volume bars (EX_RM); 2% size move costs periods |
| RDO5 and FD_R5* | tm15 time bars | vwap+ema200+vr800_1.5+B_adx_di | YES (10-level book, 15 s grid) | no | snapshot phase +-1 s changes about a third of trades; level-shifting book risk (ES / RTY levels in the NQ book on 2026-11-09) |
| FD_D10A / FD_D10B | dchg_10 price bars | vwap/ema/psar etc. (D10A has dlt) | no | D10A yes | fail a period or a quarter |
| FD_D20 / FD_DOL | dchg_20 price bars / dol_500 dollar bars | ema200+lb20+B_heikin / psar&adx_di+vwap | no | no | long-only; fail |

## 8. Sets, rows, queue (all DONE)
| sets (TL3_HF_...) | rows | class |
|---|---|---|
| FD_R5EP, FD_R5J1, FD_R5P6, FD_M28, FD_V50A, FD_V50B, FD_V50C, FD_D10A, FD_D10B, FD_D20, FD_DOL (1 lot) and the same eleven _L6 (6-lot twins) | 924 | -3 (rows_c00_top.txt; > 400 rows) |
| FD_M28N and FD_M28N_L6 | 84 | -5 (rows_c0000_top.txt; < 400) |
| FD_V22R, FD_V50AR and their _L6 | 168 | -5 |
| FD_R5J1X, FD_V50BX (clones, 1 month each, re-queued while a lease sat for 30 min) | 2 | -5 |
Each push: queue_rows_safe, append to the class file, reorder.py --dry, then real; sorted-equal check True every time; Asia fit rows untouched. Event files /mnt/l2/l2vast/_major_f/ev/HF_FD_*.parquet, set JSONs in .../exact/sets/TL3_HF_FD_*.json (hook mfq_inject, cap x6 on the twins).

## 9. Caveats
* In-sample: every cell was picked on P0..P2 of the tape; P3 / P4 were not in the pick but are one draw. The two worst quarters are in the exact engine only for the 1-lot sets and the twins.
* The mom_28 neighbours (mom_20 / 40 / 56) fail and the +-3.6% boundary test costs income: an edge that depends on the exact bar size has to be rebuilt bar for bar, with the same daily stats table, to be live. No EX-PACKS pack exists for mom_28; the builder, the stats table and the VWAP lines (VWAP-family reject, tol 0.5, body confirmation) must be specified before any coding.
* The lineup mixes conventions (fade slot stored T0 or EX-RM xR; the other four books stored T0). EX-RM's own lineups (tape x lots, no exact) and EX-FIT use the RM re-pick; this page does not repick the lineup, it only replaces the RDO5 slot.
* Perturbed RDO5 variants are the EX-WALL tape lists run through the exact engine (epoch grid, jitter seed 1, phase +6 s of 29 perturbations); the other 26 perturbations were not run exact. Q Aug-Oct 2023 for them is the unperturbed one (lines rebuilt from 2024-05).
* FD_M28N / FD_M28 mom boundary rows were rebuilt on stats fullstats2 on months 2024-02..2026-11 only (tape only, no exact); the exact engine was not run on the perturbed rows.
* 2025-11 is zeroed in all series (not in the 42 months). Two months of FD_R5J1 and FD_V50B sat on leases for 30 min; results are the first completed run (the clone rows were not needed).
* Exact vs tape P0: RDO5 0.45, FD_M28 0.61, FD_M28N 0.82, RDO22 0.81, FD_V22R 1.02, FD_V50AR 0.93, FD_V50A 0.97, FD_D20 1.05, FD_DOL 1.32, FD_R5EP 0.02, FD_R5J1 -1.62, FD_R5P6 0.13 (P0 window to 11-01).
* Server work only on C and D at nice 19; box 1 wrote only event files, set JSONs and queue rows (< 5 MB). Nothing deleted outside own scratch; no host names or addresses on this page.

## 10. ADDENDUM (order 2050Z, 1 Dec evening): NT8 ticks do not reproduce FD_M28; carry-form momentum bars
Labels: mom N = round(p x s_rng) ticks (corrected stats fix2); tape estimator = ko_sf.evalrow code path, 1 lot, fee .84, P0..P4 to 11-13; exact engine = TL3_HF_FDC_D (with dlt) / FDC_N (without), 1 lot, and _L6 twins /6 x 4 lots; in-sample. Code: code/ex_fade/path_split.py, momc_build.py, momc_eval.py.

### 10.1 Where the old rule splits from NT8 (item 1; Asia td 20261110, N = 91 ticks, same NT8 tick file)
* Our T-record row and NT8 raw agree on the first three bars: closes 18:00:00 28087.75, 18:00:04 28063.75, 18:28:00 28039.25 (within 14 ms). Bar 4 differs: T 18:35:46.239 28061.25, NT8 18:35:46.240 28062.00 (merged-print variants 28061.25). Bar counts: T records 61, NT8 raw 59, T prints merged on price 59.
* CAUSE (print by print): the old rule opens the next bar at the first print AFTER the closing print. After the 18:28:00 close the next prints sit inside a same-millisecond sweep: ours 28044.75, 28044.5 ... at 00.553, NT8 28047.75, 28047.5 ... at 00.552. Same price path, different chopping and stamping of the sweep, so the bar opens 0.75 pt apart (28038.50 vs 28039.25), closes at the next level (28061.25 vs 28062.00) and every later bar is shifted. N, scale and bar rule are not the cause; the open is a function of how a sweep is split into prints. This hits every bar after a sweep close, so the 9 listed signal bars do not exist on NT8.
* CARRY rule (next bar opens at the closing price; first bar of a session at its first print): T records and NT8 raw ticks both give 63 bars, 63 of 63 closes equal in price and within 50 ms.

### 10.2 Identity on all 44 months
Carry rows mom_27 / 28 / 29 built from T records and from run-merged prints (same price + side): 0 differences in session / bar index / O / H / L / C over 132 month-rows and 1,173,422 closed bars. (Only the unclosed end-of-session stub bar can differ: one 1-print stub in 2023-07.)

### 10.3 The VWAP-line reject fade on the carry row (tape, 1 lot; trigger levels_vwap_reject_native tol 0.0 close, bracket 60 / 120 no time exit)
| variant | P0 | P1 | P2 | P3 | P4 | Q Aug-Oct23 | Q Jan-Mar25 | max DD of five | gate verdict |
|---|---|---|---|---|---|---|---|---|---|
| old rule (stored row), with dlt | +23.6k | +19.3k | +17.2k | +22.4k | +21.5k | | | 11.8k | |
| CARRY, with dlt (N as built) | +26.2k | +28.0k | +8.8k | +6.4k | +5.7k | +1.6k | +3.1k | 11.0k | base pass |
| CARRY, without dlt | +21.0k | +26.2k | -1.4k | +7.5k | +10.4k | +1.6k | +3.1k | 14.5k | base FAIL (P2 -1.4k vs -10% of mean 1.27k) |
| with dlt, N 27 (-3.6%) | +13.9k | +4.4k | +3.7k | +15.9k | +15.6k | +3.5k | +2.8k | 13.0k | pass |
| with dlt, N 29 (+3.6%) | +7.4k | +9.6k | +5.7k | +13.0k | +10.3k | +2.1k | -2.3k | 11.3k | pass |
| with dlt, bracket t40 s120 | +21.0k | +29.2k | +6.7k | +8.0k | +4.6k | +0.8k | -0.4k | 9.5k | pass |
| with dlt, bracket t120 s120 | +20.3k | +27.8k | -1.3k | +19.6k | +6.9k | +1.7k | +3.7k | 14.4k | pass (4/5, -1.3k > -10% of mean) |
| with dlt, bracket t60 s60 | +16.4k | +21.1k | +10.4k | +0.3k | +4.8k | +1.5k | -3.6k | 12.3k | pass |
| with dlt, TOL 1.0 (trigger neighbour, base 62975) | +12.7k | +5.9k | -7.5k | +14.5k | +8.9k | +3.3k | +5.5k | 16.0k | FAIL (P2 -7.5k) |
| without dlt, N 27 | +7.6k | +13.2k | -5.1k | +20.4k | +16.9k | | | 15.6k | FAIL |
| without dlt, N 29 | +3.0k | +15.7k | +4.9k | +11.8k | +12.7k | | | 11.3k | pass |
| without dlt, tol 1.0 | +21.2k | -3.2k | -10.6k | +12.9k | +19.5k | | | 25.4k | FAIL |
GATE (code/gate rule: 5 of 5, or 4 of 5 with the fifth > -10% of the cell mean): with dlt the cell passes the bar-size and bracket steps and FAILS the trigger step (tol 1.0); without dlt it fails the base. So the fade is positive in every period on carry bars but its income falls 60-75% in P2..P4 against the old rule and it does NOT pass the full gate.

### 10.4 Exact engine on the carry row (TL3_HF_FDC_D, FDC_N; 1 lot; P0 to 10-30)
| set | trades | P0 | P1 | P2 | P3 | P4 | QA | QB | ALL | max DD | exact / tape P0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FDC_D (with dlt) | 561 | +10.7k | +22.5k | +7.9k | +5.0k | +5.6k | +1.4k | +0.6k | +61.0k | 13.1k | 0.38 |
| FDC_N (without dlt) | 600 | +7.5k | +21.2k | -0.3k | +6.2k | +10.3k | +1.4k | +0.7k | +56.8k | 16.6k | 0.33 |
Real size (4 lots): FDC_D +53.6k / +87.8k / +26.4k / +20.1k / +22.3k (5/5), QA -1.8k, QB +2.0k (fails Aug-Oct 2023 at real size), max DD 46.2k, worst week -14.6k; FDC_N 4/5 (P2 -8.9k), QA -1.8k, QB +1.1k.
Lineup (real-size 18 lots, RDO5 slot replaced; stored-rule other books): RDO5 -> FDC_D x4: worst period +133.3k (RDO5 +149.0k), worst week -37.4k (-49.9k), max DD 62.4k (67.7k), income +1,115.5k (+1,145.9k); RDO5 x2 + FDC_D x2: +141.2k / -43.6k / 64.7k / +1,130.7k; RDO5 -> FDC_N x4: +128.7k / -32.9k / 71.6k / +1,096.2k. Against the FD_M28 slot (+190.5k / -34.0k / 62.4k / +1,211.6k) the carry fade gives the same DD and a smaller worst week but 57k less worst period and 96k less income.

### 10.5 FD_V22R through the gate (item 3; code/gate, vsess_50 exact-split bars, EX_RM builder)
FD_V22R (RDO22 cell, bracket 60 / 30): FAIL. Bar size x0.98 gives P1 -15.5k; bracket step s-1 (e_t60_s15) fails; trigger step passes. FD_V50A (120 / 30): FAIL (bar x0.98 P1 -26.2k, trigger tol-1 and bracket s-1 fail). So vsess_50 VWAP reject is not a gated pass either. NOT DONE: the ladP true-passer list (time-bar / renko fades) was not available to this task; no ranking of gated fades was made.

### 10.6 Plain answer
On carry-form bars the mom_28 VWAP-reject fade survives as a positive result (5 of 5 periods with dlt, both worst quarters positive at 1 lot, N +-3.6% and bracket steps pass, T records = run-merged = NT8 raw identical) but it is much weaker than the old row (the old edge in P2..P4 was a bar-boundary artefact of the sweep splitting), fails the Aug-Oct 2023 quarter at real size, fails the tol-1.0 trigger step, and the exact engine reaches only 0.38 of the tape P0. By the gate rule no fade passes: do not force one into the lineup; FDC_D x4 or RDO5 x2 + FDC_D x2 is the best available shadow candidate (lower DD and worst week, lower income). Servers: <= 14 workers on C at nice 19; sets TL3_HF_FDC_D / FDC_N and _L6 (168 rows, class -5, all DONE).
