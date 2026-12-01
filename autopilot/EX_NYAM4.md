# EX_NYAM4: NY AM pre-selection fix (ladP), whole-population pass, null, recall (EX-NYAM4, 2026-12-01; tables first, caveats after; research only)

Full tables with clusters, WIDE flags, convention tags, long/short splits: KNOCKOUT_NYAM_V3.md. Labels: tape estimator, 1 lot, $4.84/lot, corrected scale, in-sample (pass test), P3/P4 read-only; rows [T-rec] price rows, [run-merged] print rows.

Rules and labels (every number): ENGINE = TAPE estimator (hf_core walks, 1 lot, per-lot round-trip fee $4.84), corrected-scale NY AM bars, NY AM session code 3, sessions P0 130 / P1 126 / P2 132; P0 = 2026-05-13..11-13, P1 = 2025-11-13..2026-05-12, P2 = 2025-05-13..11-12, P3 / P4 = the two earlier half-years (READ-ONLY). Every pass number below is IN-SAMPLE (the pass rule is itself the test; selection on P0, test on P1 and P2). Pass-60 = net > 0 in P0, P1 and P2 and P1, P2 >= 60% of P0 net. Floors 1 / 2 / 4 / 0.5 = trades per session in EACH of P0, P1, P2. Balanced = 35-65% long trades in each of P0, P1, P2. Narrow = stop <= 2x target; **WIDE** = stop > 2x target (e.g. c_t12_s150 = 12-point target, 150-point stop, about 1 trade per session: a wide-stop scalp whose P0 drawdown is often $0 because the stop was never hit; its R/DD is net / max(DD, $1) and is NOT comparable). Print convention per row, shown in every table row: [T-rec] = price-built rows (rng, renko, wrenko, urenko, mrenko, frenko, kagi, pnf, swing, lbrk, pasl, cusum, dchg, mom, trend) on T-record bars (convention-proof by construction, not measured here); [run-merged] = print-count / print-sum rows (vol, vsess, dol, dlt, cdr, dib, tib, drb, vrb) on the run-merged D8 bars; tick_* rows are run-merged AND flagged NON-PORTABLE (tick-count bars are not portable to NT8 per EX_RM). EXACT-SPLIT volume / delta rows (EX_RM) are NOT in this table; they would replace the run-merged vol / vsess / dlt / cdr rows in a V3b on LEAD's OK.

PRE-SELECTION (new, replaces the stored pick): ladP = the ladder pass re-run with period-aligned buckets. Every variant x cell of every ladder file is scored EXACTLY for the pass rule (n, net, long count, max drawdown for P0..P4) in the ladder blocking loop itself; nothing is capped; bulk (hf_bulk2, ext-file L2 reader) is run only for ranked candidates (top 3,000 per table per server) and reproduces the ladP numbers cell by cell (candidate identity check: 39,981 cells, 0 mismatches in n / net / max DD / long count, P0..P4). Population: 8,078 ladder files (C 4,764 + D 3,314) = 1,085,037,624 combos on the stored-reader ladder (1,087,672,104 with the ext-file L2 reader).

## RECALL TABLE (share of true passers kept; truth = bulk cell by cell; tape, 1 lot, in-sample; floor 1, pass-60 / balanced)
| sample | combos | passers pass-60 / balanced | STORED PICK: cells kept, passers kept | old-bucket proxy: cells kept, passers kept | ladP: cells scored, passers kept |
|---|---|---|---|---|---|
| (a) cdr_160, the same 2 ladder files as EX-NYAM3 | 145,224 | 2,465 / 2,353 | 1,344 (0.9%), 2 (0.08%) / 2 | 11,302 (7.8%), 667 (27%) / 657 | all, 100% |
| (b1) rng_80 range, 2 files | 136,224 | 154 / 94 | 1,344, 0 / 0 | 7,427, 18 (12%) / 9 | all, 100% |
| (b2) vol_6000 volume, 2 files | 175,248 | 322 / 249 | 1,344, 4 (1.2%) / 4 | 7,356, 28 (9%) / 28 | all, 100% |
| (b3) dlt_250 delta, 2 files | 162,864 | 590 / 454 | 1,344, 3 (0.5%) / 2 | 19,608, 371 (63%) / 303 | all, 100% |
| (b4) renko_40 renko, 2 files | 174,744 | 273 / 261 | 1,344, 0 / 0 | 4,861, 57 (21%) / 56 | all, 100% |
| (b5) tick_800 tick-count, 1 file | 46,512 | 551 / 440 | 672, 0 / 0 | 4,239, 165 (30%) / 134 | all, 100% |
| (b) total | 695,592 | 1,890 / 1,498 | 6,048, 7 (0.4%) / 6 | 43,491 (6.3%), 639 (34%) / 530 | all, 100% |
| ASIA, random 60 Asia ladder files (1,601,064 combos, 155/155/158 sessions) | 1,601,064 | 335 / 96 | 40,250 (2.5%), 4 (1.2%) / 3 (3%) | 64,461, 140 (42%) / 36 | all, 100% |
Identity ladP vs bulk (n, net, max DD, long count, P0..P4): (a) 145,224 / 145,224; (b) 55,981 / 55,981 (ext-file L2); day-shift +7 6,000 / 6,000; Asia 5,376 / 5,376; final candidates 39,981 / 39,981; max abs difference 9e-11 dollars. Cost: ladP 0.05-0.21 ms CPU per variant x cell vs bulk 14 ms per cell.


## Whole population, exact (combos)
files 7,968, combos 1,051,867,872
| floor / session | cells meeting floor | net>0 in P0,P1,P2 | pass-60 | long | short | both-mode | pass-80 | balanced 35-65% long (pass-60) | pass-60 narrow (stop<=2x tgt) | pass-60 WIDE | balanced narrow |
|---|---|---|---|---|---|---|---|---|---|---|---|
| >= 1 | 492,541,979 | 33,970,703 | 18,524,609 | 12,792,934 | 507,356 | 5,224,319 | 15,402,440 | 4,933,411 | 11,623,057 | 6,901,552 | 3,408,601 |
| >= 2 | 256,416,195 | 9,466,148 | 5,107,499 | 2,802,212 | 84,828 | 2,220,459 | 4,275,914 | 2,162,243 | 2,586,698 | 2,520,801 | 1,300,793 |
| >= 4 | 95,783,628 | 1,085,137 | 590,357 | 227,112 | 5,331 | 357,914 | 498,772 | 348,921 | 192,651 | 397,706 | 137,757 |
| >= 0.5 | 722,333,551 | 61,766,608 | 34,142,862 | 24,904,407 | 1,540,582 | 7,697,873 | 28,501,537 | 6,893,823 | 22,910,501 | 11,232,361 | 4,834,099 |


## Day-shift null, same pre-selection, same rows
rows: 35 every-4th rows (22 C + 13 D); 18 of them are print-count rows scored on RUN-MERGED bars, 17 price rows on T-record bars; combos real 286,204,176
| floor | combos meeting floor real | null (ds7 / ds14 / ds21) | pass-60 real | pass-60 null (ds7 / ds14 / ds21) | ratio real / null mean | balanced real | balanced null | ratio |
|---|---|---|---|---|---|---|---|---|
| >= 1 | 142,846,106 | 120,090,329 / 118,532,519 / 119,179,729 | 5,328,893 | 3,812,106 / 2,852,954 / 3,255,263 | 1.61x | 1,293,134 | 1,540,148 / 1,081,971 / 1,595,045 | 0.92x |
| >= 2 | 75,379,037 | 50,463,773 / 49,651,395 / 49,807,699 | 1,453,702 | 975,091 / 703,495 / 905,449 | 1.69x | 539,267 | 545,414 / 361,676 / 581,881 | 1.09x |
| >= 4 | 28,503,481 | 14,381,934 / 14,055,307 / 14,234,154 | 163,634 | 104,589 / 72,305 / 97,132 | 1.79x | 85,511 | 71,681 / 42,915 / 70,502 | 1.39x |
| >= 0.5 | 204,740,316 | 207,413,346 / 205,165,638 / 206,370,663 | 9,602,998 | 8,027,782 / 6,327,216 / 6,672,249 | 1.37x | 1,750,936 | 2,321,641 / 1,770,578 / 2,426,156 | 0.81x |


## NARROW (stop <= 2x target) both-sided balanced, floor 1, top 10 clusters
| # | row | variant | bracket | P0 | P1 | P2 | P3 | P4 | P0 DD | P0 n/sess | R/DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | vol_350 | B_supertrend&B_adx_di+vwap+L2_swp | e_t60_s120_T60_cd5 | +61.5k | +62.4k | +37.6k | +32.5k | -2.4k | 9.6k | 4.1 | 6.4 |
| 2 | tick_2000 | B_supertrend&B_ma_kama+L2_micmid | e_t60_s120_T60_cd5 | +39.3k | +45.4k | +25.4k | +11.0k | +5.1k | 6.3k | 1.1 | 6.2 |
| 3 | dol_350 | ema100+vr800_1+dlt+B_ma_kama | e_t120_s30_T0_cd5 | +37.4k | +24.5k | +23.7k | +10.7k | +14.9k | 6.2k | 1.4 | 6.0 |
| 4 | tick_500 | vwap+vr1000_1.3+B_hma_turn | e_t120_s120_T0_cd5 | +96.1k | +60.6k | +79.7k | +7.6k | +3.7k | 16.1k | 2.3 | 6.0 |
| 5 | tick_300 | vr800_1.5 | e_t60_s60_T0_cd5 | +37.6k | +22.6k | +23.4k | -18.4k | -25.6k | 6.4k | 1.8 | 5.9 |
| 6 | pasl_10 | lb20+vr800_1.3+dlt+B_adx_di | e_t120_s15_T0_cd5 | +28.3k | +18.9k | +17.5k | +23.0k | +1.6k | 4.9k | 1.6 | 5.8 |
| 7 | tick_500 | K2of3[macd,adx_di,hma_turn] | e_t120_s120_T60_cd5 | +96.5k | +72.8k | +88.0k | +24.5k | -19.8k | 17.0k | 2.7 | 5.7 |
| 8 | swing_pct_5 | vwap+vr800_1 | e_t120_s120_T60_cd5 | +66.3k | +44.5k | +54.6k | -12.7k | -20.9k | 11.8k | 1.8 | 5.6 |
| 9 | dib_400 | vwap+vr800_1+B_supertrend | e_t60_s60_T0_cd5 | +41.7k | +32.7k | +26.0k | +4.1k | +2.4k | 7.5k | 1.4 | 5.6 |
| 10 | vol_2600 | vwap+vr100_1.2+B_psar | e_t120_s120_T60_cd5 | +64.5k | +39.7k | +44.0k | +16.3k | -9.0k | 11.6k | 1.7 | 5.6 |

## NARROW balanced floor 2, top 10
| # | row | variant | bracket | P0 | P1 | P2 | P3 | P4 | P0 DD | P0 n/sess | R/DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | vol_350 | B_supertrend&B_adx_di+vwap+L2_swp | e_t60_s120_T60_cd5 | +61.5k | +62.4k | +37.6k | +32.5k | -2.4k | 9.6k | 4.1 | 6.4 |
| 2 | tick_500 | K2of3[macd,adx_di,hma_turn] | e_t120_s120_T60_cd5 | +96.5k | +72.8k | +88.0k | +24.5k | -19.8k | 17.0k | 2.7 | 5.7 |
| 3 | vol_500 | L2_micmid+B_supertrend | e_t60_s120_T60_cd5 | +57.3k | +42.9k | +37.6k | -1.6k | +44.1k | 10.5k | 3.1 | 5.5 |
| 4 | tick_500 | vwap+vr1000_1.3 | e_t120_s120_T60_cd5 | +96.0k | +59.1k | +76.5k | -29.8k | -11.1k | 17.9k | 2.6 | 5.4 |
| 5 | cdr_160 | vwap+vr100_1.2+B_hma_turn | e_t120_s120_T60_cd5 | +87.7k | +89.5k | +53.5k | +27.6k | -0.3k | 17.1k | 2.5 | 5.1 |
| 6 | vol_350 | B_supertrend&B_macd+vwap+L2_ofi5 | e_t120_s120_T60_cd5 | +74.7k | +60.0k | +59.0k | +56.0k | -1.9k | 14.6k | 3.5 | 5.1 |
| 7 | renko_14 | B_heikin&B_hma_turn+vwap+L2_ofi5 | e_t60_s120_T60_cd5 | +59.9k | +52.8k | +36.9k | +9.7k | +26.1k | 11.8k | 3.2 | 5.1 |
| 8 | vol_350 | B_adx_di&B_hma_turn+vwap+vr800_1.3+L2_ofi5 | e_t60_s120_T60_cd5 | +62.4k | +44.7k | +44.9k | +23.4k | +1.8k | 12.4k | 4.4 | 5.0 |
| 9 | tick_300 | K3of5[supertrend,macd,ma_ema,psar,adx_di]+vwap | e_t60_s15_T0_cd5 | +19.6k | +14.8k | +11.8k | +15.4k | +8.7k | 4.0k | 2.3 | 4.9 |
| 10 | tick_500 | B_supertrend&B_macd | e_t120_s120_T60_cd5 | +80.8k | +59.0k | +54.9k | +24.3k | -14.1k | 16.6k | 3.5 | 4.9 |

## NARROW balanced floor 4, top 10
| # | row | variant | bracket | P0 | P1 | P2 | P3 | P4 | P0 DD | P0 n/sess | R/DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | dchg_28 | B_heikin&B_ma_kama | e_t20_s30_T60_cd5 | +26.3k | +20.5k | +16.0k | +9.0k | +5.4k | 5.9k | 7.3 | 4.4 |
| 2 | rng_20 | L2_micmid+ema200+B_supertrend | e_t40_s30_T0_cd5 | +28.5k | +27.3k | +20.6k | +8.6k | +35.7k | 7.5k | 4.3 | 3.8 |
| 3 | dib_3500 | K2of3[psar,adx_di,heikin]+vwap+ema200+vr800_1.3+dlt+L2_micmid | e_t20_s30_T60_cd5 | +20.9k | +14.9k | +15.4k | -24.0k | -20.1k | 5.8k | 4.5 | 3.6 |
| 4 | dib_400 | L2_ofi5+vr800_1.3+dlt+B_macd | e_t60_s120_T60_cd5 | +78.0k | +78.9k | +84.2k | -13.6k | -11.1k | 24.8k | 6.8 | 3.1 |
| 5 | dchg_28 | ema100+vr1000_1.3+B_hma_turn | e_t40_s30_T60_cd5 | +29.1k | +18.8k | +34.9k | +10.2k | +10.9k | 9.5k | 6.5 | 3.1 |
| 6 | pnf_5 | B_heikin&B_hma_turn+vwap | d_x25_T20_cd1 | +17.5k | +11.7k | +11.9k | +7.1k | -2.4k | 5.8k | 5.9 | 3.0 |
| 7 | swing_atr_0.1 | vwap+ema500+lb20+vr800_1.5+dlt+B_adx_di | e_t120_s15_T0_cd5 | +33.6k | +25.5k | +21.0k | -2.1k | -8.6k | 11.6k | 5.4 | 2.9 |
| 8 | dol_350 | L2_micmid+ema200+vr800_1.3+dlt | e_t20_s30_T60_cd5 | +18.5k | +13.8k | +19.9k | -9.1k | +6.2k | 6.5k | 4.2 | 2.9 |
| 9 | kagi_56 | K2of3[heikin,hma_turn,ma_kama]+vwap+vr800_1.3 | d_x25_T10_cd1 | +31.1k | +19.7k | +19.9k | -4.2k | -18.7k | 11.2k | 9.3 | 2.8 |
| 10 | drb_400 | B_supertrend&B_heikin+L2_micmid | e_t20_s15_T60_cd5 | +14.1k | +9.2k | +12.2k | -9.6k | +4.4k | 5.2k | 6.8 | 2.7 |

## Balanced floor 1 incl. WIDE-stop rows (flagged in V3), top 10 by R/DD
| # | row | variant | bracket | P0 | P1 | P2 | P3 | P4 | P0 DD | P0 n/sess | R/DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | cusum_28 | B_psar&B_ma_kama+vwap | c_t4_s150_cd1 | +12.4k | +8.2k | +8.5k | +0.8k | +3.5k | 0.0k | 1.3 | 12401.4 |
| 2 | vol_4000 | vwap+vr100_1.2 | c_t4_s150_cd1 | +10.0k | +6.6k | +6.7k | +0.9k | +5.7k | 0.5k | 1.1 | 21.0 |
| 3 | renko_14 | B_adx_di&B_heikin+vwap+ema200 | c_t4_s150_cd1 | +9.4k | +6.4k | +7.5k | -2.8k | -8.6k | 0.6k | 1.1 | 14.5 |
| 4 | rng_10 | L2_bigd+vwap+dlt+B_macd | c_t4_s150_cd1 | +10.6k | +8.9k | +6.4k | +1.1k | -5.6k | 0.8k | 1.2 | 12.9 |
| 5 | dol_500 | B_psar&B_heikin | c_t4_s100_cd1 | +7.9k | +5.1k | +7.3k | +1.1k | +2.6k | 0.8k | 1.0 | 9.8 |
| 6 | vol_500 | B_supertrend&B_heikin | c_t12_s150_cd1 | +28.8k | +20.4k | +20.2k | +10.2k | +3.7k | 3.0k | 1.8 | 9.6 |
| 7 | dchg_28 | vwap+vr100_1.2+B_supertrend | e_t40_s120_T0_cd5 | +38.2k | +32.5k | +32.6k | -15.5k | -10.6k | 4.8k | 1.2 | 7.9 |
| 8 | vol_500 | vwap+B_psar | c_t8_s150_cd1 | +23.2k | +13.9k | +17.3k | +4.2k | +3.1k | 3.0k | 1.7 | 7.7 |
| 9 | drb_1200 | vwap+vr1000_1.3+B_adx_di | e_t20_s60_T0_cd5 | +20.2k | +15.7k | +12.1k | +1.7k | -0.7k | 2.7k | 1.1 | 7.6 |
| 10 | pnf_7 | ema100+lb20+dlt+B_adx_di | c_t12_s60_cd1 | +21.8k | +14.0k | +13.3k | +5.7k | +5.5k | 3.0k | 2.1 | 7.3 |

## Caveats
1. IN-SAMPLE: all pass counts, ranks and P0 / P1 / P2 columns are the pass test itself; P3 / P4 are read-only and not a walk-forward. The null comparison is the only guard. DAY-SHIFT NULL RESULT (above): at the whole-population level the all-modes pass-60 count is 1.4-1.8x the shifted-signal null and the BOTH-SIDED BALANCED count is about 0.9x (floor 1), 1.1x (floor 2), 1.4x (floor 4), 0.8x (floor 0.5): with a rule this easy and 1.05 billion correlated combos, 'passes' alone are weak evidence at floors 1-2; the null was run on 35 rows (17 T-record, 18 run-merged), 3 shifts (+7 / +14 / +21 days); a null best-R/DD comparison (real vs null top cell) was NOT run.
2. COMBOS ARE NOT CELLS: a pass-60 combo is one (variant, bracket cell) of one trigger file; neighbouring brackets and variants of one trigger produce near-identical streams (identical streams removed, then greedy clusters at weekly-P&L correlation >= 0.8, best cell per cluster).
3. CANDIDATE DEPTH: tables are ranked inside the top 3,000 per table per server (bal_f1/f2/f4/f0.5, narrow versions, all_f1, narrow all_f1) by P0 net / max(P0 DD, $1) from the whole-population scoring; per-file cap in the scoring pass 1,500 (files at the cap: see summary json saturated_files, e.g. 898 of 8,078 files for bal_f1); the global top is therefore exact unless one file contributes more than 1,500 cells to a table's top 8,000 (not checked per table beyond the saturation counts).
4. R/DD uses max(P0 DD, $1): wide-stop scalps (c_t*_s100/150) show P0 DD of $0-$1k and R/DD in the thousands: flagged WIDE, not comparable; use the NARROW tables.
5. Run-merged rows: 110 base files on C (and more on D) have no run-merged ladder file because the base has < 150 signals (HF_MINSIG) on the larger run-merged bars; the bars_c builder's 17:00 ET boundary rule (last merged run assigned to the session of its FIRST record) was not verified; tick-count rows are non-portable.
6. Exact-split volume / delta rows (EX_RM) not built here; L2 variants use the ext-file reader (2026-10-12..11-05 included; ext files end 2026-11-05, so P0 L2 cells have no L2 state after 11-05).
7. Tape estimator, not the exact engine, 1 lot, $4.84 per lot fee; exact-engine, lots, worst-quarter columns for the finalists are NOT in this page (Q1-25 / worst full quarter columns are from the weekly series on tape).
8. P0 sessions 130 / P1 126 / P2 132 are the weekday counts used by EX-NYAM3 (floors use n / sessions).
9. Not done (queued behind LEAD): exact-split rebuild V3b; Asia ladP re-run (not started); NY AM lineup step incl. NY-FIB lineups (a) all-new and (b) NY-FIB kept + new cells chosen by mix effect, with at least one fade cell, rank consistency first, live NY AM stack as built and BARE as reference rows, NY-FIB alone on five periods and both worst quarters (DIRECTIVE_20261201_1645Z): needs the exact engine and the Asia-fit-first priority; not started.
