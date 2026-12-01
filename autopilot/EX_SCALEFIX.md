# EX_SCALEFIX: the frozen stats_day scale (2025-11-07..2026-04-30): scope, rebuild, re-score of the knock-out cells, live scale (EX-SCALEFIX 2026-12-01 05:45Z; research only, no addresses; tape estimator = ko_eval path, 1 lot, fee in, periods as in KNOCKOUT_TOP100_ASIA.md)

Defect found by EX-PACKS (KO_SCALE_AND_PRINT_COUNT.md section D). Everything below was run on server C at nice 19; nothing was written over stored rows; the stored tables and rows are untouched.

## 1. Answer first
* The defect is real and larger than first reported. stats_day (and stats_sess) lack 122 trade dates, 4 more stored rows are partial-day fragments, and the trade store itself has a hole (11-02..11-04 and 11-05 until 16:00 UTC) that is filled here from the purchased NQ MBO files. Corrected tables: autopilot/EX_SCALEFIX_stats_day_fixed.csv (937 rows) and /mnt/l2/l2vast/_scalefix/out2/ on server C.
* 150 trade dates with bars have a different bar size after the fix: all 127 dates of P1, 19 of 130 dates of P0 (12 at the start 05-13..05-28, 7 at the end 11-05..11-13), 4 of 4 tail dates of P2 (11-07..11-12). P3 and P4 are untouched (the rebuilt P3/P4 numbers equal the stored ones to the dollar, which is the control).
* 1,873,364 of the 2,697,316 Asia population cells (69.5%) sit on scale-built rows; 6,605 of the 9,292 pass-60 cells (floor >= 1/session, 71%) are on scale-built rows.
* Re-score of the 306 distinct scale-built cells of the BOTH-sided and TOP-100 tables (17 more catalogue-filter cells cannot be run by the estimator): pass-60 after the fix 108 of 306 (35%); the whole of the loss is in P1 (sum of P1 net 4.93 M to 2.75 M, median P1 0.48 of P0 after vs 0.83 before), P0 sum moves -6%, P2 -3%.
* KO_PACK_1 (BOTH25 wrenko_10) HOLDS: P0 34,323 / P1 30,629 / P2 25,388 / P3 20,806 / P4 25,593, pass-60 yes. KO_PACK_3 (BOTH4 dchg_10) FAILS: P1 falls from 9,089 to 218 (max DD 9,303), pass-60 no.
* Of the 20 scale-built cells in the BOTH top 30, 6 still pass-60 (BOTH7 vol_500, 13 renko_40, 18 dchg_10, 20 vol_500, 25 wrenko_10, 29 swing_atr_0.25); 14 fall out.
* The exact-engine rerun of the corrected KO_PACK_1 and KO_PACK_3 cells is queued (84 rows, class -5); results not in yet (see section 9).

## 2. Scope: which dates, why (item 1)
| what | dates | note |
|---|---|---|
| no stats_day row, trade file present | 122: 2025-11-07, 2025-11-11..2026-04-30 | the stored table jumps 2025-11-10 -> 2026-05-01 (172 days) |
| stored row is a partial-day fragment | 4: 2025-11-06 (n 4,929, rng 71.75 vs true 624.50), 2025-11-10 (n 7,513, rng 94.00 vs 491.50), 2026-05-01 (n 328,334 vs 338,436, rng same), 2026-11-05 (rng 788.00 vs 2,007.50, cause is the store hole in the next row) | the stored rows hold only the pre-00:00-UTC piece (file 2025-11-05 and 2025-11-09 only), i.e. the table was built when those day files did not exist yet |
| no trade file at all (store hole) | 2026-11-01 (the Sunday-evening hour), 11-02, 11-03, 11-04, and 11-05 00:00..16:00 UTC (the store file 20261105 starts 16:00:00 UTC) | the 2026-11-05 crash (28,300 -> 26,730 between 14:00 and 16:00 UTC) is inside the hole; the stored 11-05 row (788 pts) therefore missed it |
| stats_sess (session volume scale for the vsess rows) | same gap (4,825 rows vs 5,579 needed) | |
| the other stats copies (_bars_rm, _bars_rm_dol, _d8spec, _d8spec/runstats, _d8spec/typetest) | 812 rows each, same 172-day gap | D8 / run-merged rows have the same defect; not rebuilt here |

Why (inference, flagged): stats.py is a one-shot pre-pass over the trade store. The stored table has fragments for 2025-11-06 and 2025-11-10, which exist only if it was built when the store ended at the 2025-11-05 file (+ the 11-09 Sunday piece). Months 2025-11-06..2026-04-30 were added to the store afterwards and stats.py was not re-run; a later top-up appended 2026-05-01.. only. I cannot read the history of the run; the table's content is the evidence.

Which builders read the scale (code/th_bars/build_month.py scales()): s_rng from stats_day.rng (renko, mrenko, urenko, frenko, wrenko, rng, dchg, kagi, cusum, mom, pnf, lbrk, trend, pasl, swing_atr via abs_rng); s_n (tick, tib, vib, dib, trb, vrb, drb); s_vol (vol, dlt, tsf, cdr); s_dol (dol); abs_rv (vnorm); sess_vol from stats_sess (vsess). NOT scale-built: time_s_*, time_m_*, tm* rows, swing_pct_*. Lookup rule that causes the freeze: np.searchsorted(table td, td) returns the NEXT existing row (2026-05-01) whose trailing 20 rows end at 2025-11-10, so every bar of a missing date used the scale of 2025-11-10 (brick wrenko_10 = 19-20 ticks for six months); after 05-01 the 20-row windows still contained pre-gap rows until 2026-05-28.

| population (Asia reg_stats5, servers C + D) | cells | share |
|---|---|---|
| scale-built rows (125 rows) | 1,873,364 | 69.5% |
| time rows (time_s, time_m, tm*; 27 rows) | 810,512 | 30.0% |
| swing_pct (2 rows) | 13,440 | 0.5% |
| total | 2,697,316 | |
| pass-60 cells, floor >= 1/session: on scale-built rows / on time + swing_pct rows | 6,605 / 2,687 (of 9,292) | |
| pass-60 floor >= 2 | 1,220 / 468 (of 1,688) | |
| pass-60 floor >= 4 | 36 / 27 (of 63) | |
| pass-60 floor >= 0.5 | 23,938 / 9,012 (of 32,950) | |

By type (scale-built cells): vol 230,364; pnf 163,120; renko 155,776; rng 138,185; tick 128,710; vsess 127,017; kagi 92,691; cusum 83,328; dchg 65,811; dol 62,903; drb 61,502; dlt 58,916; urenko 52,136; dib 49,335; wrenko 45,650; mom 45,384; swing_atr 41,664; mrenko 40,208; pasl 38,944; tib 38,175; lbrk 36,288; cdr 36,128; vrb 35,433; frenko 34,944; trend 10,752. The NY AM, London, NY PM and null populations are built on the same stored rows and carry the same defect (not counted here; KNOCKOUT_NYAM.md population 6.35 M cells). Exact sets built from these rows: TL3_HF_BOTH1..30 (20 of 30 on scale-built rows) and TL3_HF_NYB1..30 (about 25 of 30).

Where the stored rule moved the brick (wrenko_10 / dchg_10 theta, ticks; tick_300 prints per bar):
| month | dates changed | brick stored | brick fixed | tick_300 stored | tick_300 fixed |
|---|---|---|---|---|---|
| 2025-11 | 16 of 20 | 19.1 | 23.8 | 305 | 325 |
| 2025-12 | 22 of 22 | 19.0 | 20.0 | 305 | 297 |
| 2026-01 | 21 of 21 | 19.0 | 15.4 | 305 | 237 |
| 2026-02 | 20 of 20 | 19.0 | 21.4 | 305 | 309 |
| 2026-03 | 22 of 22 | 19.0 | 24.5 | 305 | 325 |
| 2026-04 | 22 of 22 | 19.0 | 24.1 | 305 | 305 |
| 2026-05 | 20 of 21 (to 05-28) | 21.8 | 23.1 | 300 | 303 |
| 2026-11 (11-05..11-13) | 7 of 7 | 28.8 | 30.4 | 395 | 412 |
Per date in P1 the fixed/stored brick ratio runs 0.74..1.53 (median 1.16); the stored scale was not biased in one direction, it was wrong in both (too large in Jan 2026, too small Mar-Apr).

## 3. Rule check and rebuild (item 2)
* Rule recomputed from the raw trade files on server C (every one of the 1,130 files, same code as stats.py, parallel): rows for the 812 stored dates match the stored table on vol, n, dol, rv, rng EXACTLY (to the unit) for 809 dates; the 3 differences are the fragments above (11-06, 11-10 of 2025; 05-01 of 2026). stats_sess likewise (4,825 stored rows, 3 differ). The rule is therefore confirmed: rng = max over (UTC-day file, contract) pieces of (max px - min px)/4.
* Raw files: all weekday files exist for 2025-11-07..2026-04-30 (the 122 dates are fully rebuildable). Missing files: 2026-11-01..11-04 and 2026-11-05 until 16:00 UTC. Fallback used: the four purchased NQ MBO files (NQZ6_mbo_2026110123..2026110516), T records only (action T), same 0.25 tick price grid. Validation: in the 5-minute overlap with the store (16:00:00.0025..16:05 UTC on 11-05) the MBO file has 15,685 T records and the store 15,685, prices identical on all of them. The patched UTC-day files (11-01 piece, 11-02, 11-03, 11-04, 11-05 = MBO until 16:00 + store from 16:00) went through the unchanged stats rule. Side column of those patched files is only the MBO side letter and is not used by the stats. 
* Corrected rows for the new days (pts, larger-UTC-piece rule | full trading-date range): 11-02 789.50 | 789.50; 11-03 411.25 | 411.25; 11-04 1,353.25 | 1,353.25; 11-05 2,007.50 | 2,098.50 (stored was 788.00). Output: autopilot/EX_SCALEFIX_stats_day_fixed.csv (td, vol, n, dol, rv, rng, full-range, stored values, status, 20-row medians and s_rng under both rules).
* Bar rows rebuilt (new directories, stored rows never overwritten): months 2025-11 .. 2026-05 and 2026-11 for all scale-built types (tick, vol, dol, vsess, dlt, vnorm, rng, renko family, tib/vib/dib/trb/vrb/drb, cdr, cusum, dchg, kagi, swing, mom, pnf, lbrk, trend, pasl), server C /mnt/l2/l2vast/_scalefix/fix and fix2. Control: rebuilding 2026-03 wrenko_10, dchg_10, wrenko_28 with the STORED stats reproduces the stored parquet rows exactly (all columns). The evaluation series per row = stored months outside the rebuilt range + rebuilt months (symlinks), so indicator state (EMA500, ATR800) carries through correctly. 2026-11-02..11-05 bars were not rebuilt (the store has no data for them; 11-05 stays partial).

## 4. KO_PACK_1 and KO_PACK_3: tape P0..P4 before vs after
Old = stored rows, reproduces the pack's tape values exactly (control; P0 38,580 / 13,322). Periods P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12.

KO_PACK_1, BOTH25, wrenko_10, levels VWAP-bands break both, ema100 + Supertrend, e_t120_s60_T0_cd5
| period | trades old / new | net old | net new | max DD old | max DD new | R/DD old | R/DD new | longs old / new | shorts old / new |
|---|---|---|---|---|---|---|---|---|---|
| P0 | 393 / 397 | 38,580 | 34,323 | 17,281 | 17,281 | 2.2 | 2.0 | 16,170 / 14,723 | 22,410 / 19,600 |
| P1 | 260 / 254 | 29,461 | 30,629 | 23,251 | 27,259 | 1.3 | 1.1 | 14,894 / 25,377 | 14,567 / 5,252 |
| P2 | 173 / 173 | 25,733 | 25,388 | 6,994 | 6,994 | 3.7 | 3.6 | 18,263 / 18,073 | 7,470 / 7,315 |
| P3 | 231 / 231 | 20,806 | 20,806 | 15,897 | 15,897 | 1.3 | 1.3 | 12,485 / 12,485 | 8,321 / 8,321 |
| P4 | 181 / 181 | 25,593 | 25,593 | 6,886 | 6,886 | 3.7 | 3.7 | 22,014 / 22,014 | 3,579 / 3,579 |
Pass-60: P1 / P0 = 0.89, P2 / P0 = 0.74: holds. All five periods positive on tape. Changes: P0 -11%, P1 max DD +17% (27,259), the P1 short side shrinks (14,567 to 5,252), longs carry P1.

KO_PACK_3, BOTH4, dchg_10, levels stack reject INVERSE, ema500 + vr800_1 + Supertrend, c_t12_s60_cd1
| period | trades old / new | net old | net new | max DD old | max DD new | R/DD old | R/DD new | longs old / new | shorts old / new |
|---|---|---|---|---|---|---|---|---|---|
| P0 | 220 / 222 | 13,322 | 13,792 | 3,760 | 3,760 | 3.5 | 3.7 | 6,463 / 7,404 | 6,859 / 6,388 |
| P1 | 236 / 191 | 9,089 | 218 | 5,392 | 9,303 | 1.7 | 0.0 | 10,276 / 5,535 | -1,187 / -5,317 |
| P2 | 248 / 247 | 12,539 | 12,631 | 4,876 | 4,876 | 2.6 | 2.6 | 6,329 / 6,656 | 6,210 / 5,975 |
| P3 | 147 / 147 | 6,046 | 6,046 | 3,411 | 3,411 | 1.8 | 1.8 | 9,674 / 9,674 | -3,628 / -3,628 |
| P4 | 180 / 180 | 4,127 | 4,127 | 6,841 | 6,841 | 0.6 | 0.6 | 2,105 / 2,105 | 2,022 / 2,022 |
Pass-60 fails (P1 / P0 = 0.016). The cell is no longer a candidate on the tape estimator. (The pack's "exact" P1 of 9,202 was injected from the frozen-size tape trades.)

## 5. BOTH top 30: the 20 scale-built cells, tape, net $ (10 time-row cells are not affected: BOTH1, 2, 8, 10, 19, 21, 22, 26, 28, 30)
| BOTH# | row | P0 old -> new | P1 old -> new | P2 old -> new | P3 (unchanged) | P4 (unchanged) | new P0 DD | new P1 DD | new P0 n | P1/P0 new | P2/P0 new | pass-60 new |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3 | vsess_80 | 28,870 -> 23,038 | 19,328 -> 13,786 | 18,925 -> 18,855 | 16,532 | 9,448 | 8,086 | 11,092 | 181 | 0.60 | 0.82 | no |
| 4 | dchg_10 | 13,322 -> 13,792 | 9,089 -> 218 | 12,539 -> 12,631 | 6,046 | 4,127 | 3,760 | 9,303 | 222 | 0.02 | 0.92 | no |
| 5 | pasl_10 | 19,648 -> 20,461 | 13,985 -> 1,708 | 11,954 -> 12,189 | 134 | 1,759 | 5,714 | 8,741 | 577 | 0.08 | 0.60 | no |
| 6 | tick_300 | 29,026 -> 27,970 | 17,634 -> 14,118 | 22,936 -> 20,020 | 8,011 | 12,119 | 8,474 | 15,704 | 263 | 0.50 | 0.72 | no |
| 7 | vol_500 | 6,814 -> 5,741 | 7,514 -> 4,877 | 4,714 -> 4,940 | -11,827 | 2,127 | 2,012 | 2,722 | 176 | 0.85 | 0.86 | YES |
| 9 | renko_10 | 33,511 -> 34,621 | 28,429 -> 7,639 | 21,815 -> 22,869 | -5,961 | 1,400 | 12,683 | 14,881 | 350 | 0.22 | 0.66 | no |
| 11 | dol_500 | 23,728 -> 22,718 | 15,348 -> 4,480 | 21,562 -> 24,904 | 9,812 | -4,756 | 7,861 | 20,074 | 433 | 0.20 | 1.10 | no |
| 12 | tick_300 | 15,103 -> 13,386 | 14,325 -> 5,894 | 12,299 -> 11,087 | 15,925 | 5,231 | 5,182 | 5,126 | 326 | 0.44 | 0.83 | no |
| 13 | renko_40 | 21,125 -> 16,476 | 23,818 -> 11,955 | 12,923 -> 12,629 | 16,810 | 3,235 | 7,191 | 11,486 | 280 | 0.73 | 0.77 | YES |
| 14 | cusum_28 | 19,505 -> 16,123 | 17,764 -> -11,230 | 12,043 -> 13,305 | 7,804 | 2,094 | 7,263 | 20,573 | 398 | -0.70 | 0.83 | no |
| 15 | renko_10 | 11,945 -> 13,667 | 11,097 -> 11,417 | 7,254 -> 7,272 | 2,083 | 4,398 | 4,856 | 4,965 | 344 | 0.84 | 0.53 | no |
| 16 | tick_800 | 21,798 -> 32,948 | 19,698 -> 2,708 | 14,217 -> 14,452 | -14,351 | 13,739 | 8,054 | 9,756 | 395 | 0.08 | 0.44 | no |
| 17 | vsess_600 | 45,936 -> 47,998 | 28,629 -> -9,225 | 28,435 -> 22,377 | 22,208 | 9,485 | 17,909 | 36,716 | 373 | -0.19 | 0.47 | no |
| 18 | dchg_10 | 32,439 -> 30,597 | 59,747 -> 31,677 | 20,724 -> 20,699 | -1,416 | 3,424 | 12,739 | 9,912 | 280 | 1.04 | 0.68 | YES |
| 20 | vol_500 | 33,114 -> 29,335 | 27,123 -> 26,415 | 31,864 -> 29,234 | 22,614 | -2,157 | 13,226 | 11,521 | 272 | 0.90 | 1.00 | YES |
| 23 | vol_500 | 27,321 -> 32,665 | 18,643 -> 13,332 | 21,182 -> 20,390 | 6,770 | -3,739 | 11,404 | 17,496 | 560 | 0.41 | 0.62 | no |
| 24 | tick_800 | 8,822 -> 9,985 | 6,322 -> 1,659 | 8,963 -> 8,963 | -3,971 | -1,558 | 4,252 | 5,321 | 364 | 0.17 | 0.90 | no |
| 25 | wrenko_10 | 38,580 -> 34,323 | 29,461 -> 30,629 | 25,733 -> 25,388 | 20,806 | 25,593 | 17,281 | 27,259 | 397 | 0.89 | 0.74 | YES |
| 27 | trend_20 | 19,969 -> 15,358 | 15,059 -> 5,466 | 12,536 -> 13,506 | 6,388 | 8,459 | 9,073 | 12,118 | 377 | 0.36 | 0.88 | no |
| 29 | swing_atr_0.25 | 9,764 -> 6,598 | 14,147 -> 8,056 | 8,387 -> 7,969 | -1,096 | 6,049 | 4,899 | 6,976 | 393 | 1.22 | 1.21 | YES |
(rule as in KNOCKOUT_TOP100_ASIA.md: net > 0 in P0, P1, P2 and P1, P2 >= 60% of P0 net; the rule reproduces 306 of 306 stored passes on the old rows, with the section trade floors.) The two best-record cells hold: BOTH25 is the only one of the 20 that stays positive in all five periods with P1 and P2 both >= 74% of P0; BOTH18 and BOTH20 hold but have a negative or near-zero P4/P3.

## 6. Asia top-100 and both-sided tables: all scale-built cells re-scored (pass-60 with the section's trade floor, no other change)
| table / section | cells in table | on time rows (unaffected) | on scale rows | re-scored | not re-scorable (catalogue filter sets) | pass-60 old (re-scored) | pass-60 new | P1 net < 0 new | P0 net <= 0 new |
|---|---|---|---|---|---|---|---|---|---|
| TOP100 MAIN >= 1/session | 100 | 29 | 71 | 69 | 2 | 69 | 24 | 10 | 0 |
| TOP100 >= 2 | 100 | 34 | 66 | 66 | 0 | 66 | 21 | 16 | 2 |
| TOP100 >= 4 | 32 | 14 | 18 | 18 | 0 | 18 | 7 | 7 | 3 |
| TOP100 APPENDIX >= 0.5 | 100 | 31 | 69 | 56 | 13 | 56 | 14 | 2 | 0 |
| BOTH-SIDED MAIN >= 1 | 84 | 23 | 61 | 61 | 0 | 61 | 17 | 12 | 0 |
| BOTH-SIDED >= 2 | 86 | 20 | 66 | 66 | 0 | 66 | 21 | 22 | 7 |
| BOTH-SIDED >= 4 | 14 | 6 | 8 | 8 | 0 | 8 | 3 | 4 | 1 |
| BOTH-SIDED APPENDIX >= 0.5 | 83 | 29 | 54 | 52 | 2 | 52 | 15 | 10 | 0 |
Distinct cells re-scored: 306 (rows 78). P0 sum old 5.49 M -> new 5.16 M; P1 4.93 M -> 2.75 M; P2 4.59 M -> 4.47 M; P3 / P4 unchanged. Median new/old: P0 0.9-1.0, P1 0.4-0.6. Over all 306 cells: P1 net < 0 in 62 (20%) after the fix vs 0 before; P0 net <= 0 in 12.

By row type (distinct cells; pass-60 after; median P1 new / old):
| type | cells | still pass-60 | P1 new/old | P0 new/old |
|---|---|---|---|---|
| vol | 38 | 8 | 0.52 | 0.99 |
| rng | 37 | 18 | 0.71 | 0.85 |
| vsess | 37 | 9 | 0.49 | 1.02 |
| tick | 36 | 12 | 0.50 | 1.02 |
| renko | 24 | 8 | 0.57 | 0.87 |
| kagi | 13 | 5 | 0.60 | 1.04 |
| dol | 13 | 5 | 0.43 | 0.96 |
| dchg | 13 | 6 | 0.02 | 0.96 |
| dlt | 12 | 9 | 0.96 | 0.93 |
| cusum | 12 | 2 | 0.41 | 0.77 |
| pnf | 9 | 2 | 0.49 | 0.93 |
| swing_atr | 8 | 3 | 0.41 | 0.82 |
| dib | 7 | 5 | 0.82 | 0.59 |
| pasl | 7 | 1 | 0.58 | 1.01 |
| mrenko | 6 | 2 | 0.23 | 0.71 |
| urenko | 6 | 0 | 0.19 | 0.89 |
| cdr | 5 | 3 | 0.95 | 0.90 |
| tib | 4 | 1 | 0.84 | 0.84 |
| frenko | 4 | 2 | 0.73 | 0.53 |
| wrenko | 4 | 3 | 1.87 | 1.02 |
| mom | 4 | 2 | 0.44 | 0.87 |
| lbrk | 3 | 1 | 0.81 | 1.20 |
| vrb | 2 | 1 | 0.44 | 0.63 |
| drb | 1 | 0 | 0.16 | 1.11 |
| trend | 1 | 0 | 0.36 | 0.77 |
Per-cell old and new P0..P4 (n, net, DD, long, short) for all 306: autopilot/EX_SCALEFIX_cells.csv.

## 7. Live scale (item 4): which basis is the reference, and the corrected 5.0927 comparison
Corrected 20-row medians of the daily range (points) and s_rng = median / 191.5 (R0 191.5 is the same under both rules):
| td | stored rng | corrected rng (larger UTC piece) | full trading-date range (NT H-L basis) | s_rng prior-20, stored table as built | s_rng prior-20 corrected, piece rule | s_rng prior-20 corrected, full rule | s_rng with the date included, full rule |
|---|---|---|---|---|---|---|---|
| 11-02 | (missing) | 789.50 | 789.50 | n/a | 2.65 | 2.77 | 2.93 |
| 11-03 | (missing) | 411.25 | 411.25 | n/a | 2.77 | 2.93 | 2.93 |
| 11-04 | (missing) | 1,353.25 | 1,353.25 | n/a | 2.77 | 2.93 | 3.05 |
| 11-05 | 788.00 | 2,007.50 | 2,098.50 | 2.65 | 2.93 | 3.05 | 3.05 |
| 11-06 | 803.75 | 803.75 | 1,058.50 | 2.77 | 2.93 | 3.05 | 3.33 |
| 11-09 | 1,378.00 | 1,378.00 | 1,378.00 | 2.93 | 3.05 | 3.33 | 3.76 |
| 11-10 | 593.00 | 593.00 | 593.00 | 3.05 | 3.27 | 3.76 | 3.76 |
| 11-11 | 779.00 | 779.00 | 849.25 | 3.05 | 3.27 | 3.76 | 3.76 |
| 11-12 | 638.50 | 638.50 | 638.50 | 3.10 | 3.27 | 3.76 | 3.76 |
| 11-13 | 897.75 | 897.75 | 912.50 | 3.22 | 3.38 | 3.76 | 3.76 |
The 5.0927 printed live on 30 Nov means a 20-day median of 975 pts. With the corrected table: the largest 20-day median in the whole 2023-04..2026-11-13 history is 764 (2026-07-02); only 26 of 937 days exceeded 975 pts, 4 of them inside 11-02..11-13 (11-04 1,353; 11-05 2,098; 11-06 1,058; 11-09 1,378). A 20-day window ending 11-30 holds about 10 days of 11-02..11-13 (those 4 above 975) and about 10 post-cap days; a median of 975 then needs about 6 of the ~10 post-cap days above 975 (3.4% of price). That is a demanding but possible regime (the first days of the crash were 1,000-2,000), so dates alone can explain 5.09 only if late November stayed that volatile; I cannot check, the store ends at 11-13. This REPLACES the earlier statement (KO_SCALE_AND_PRINT_COUNT.md section A: "only 2 of the 20 exceed 975", median 616 / 661 to 11-13): that used the wrong 11-05 row (788 instead of 2,098) and lacked 11-02..11-04. Corrected median to 11-13 (date included): 648 (piece) / 720 (full), s_rng 3.38 / 3.76.

Is the live (NT) scale the reference? For what the live book executes, yes: bars are what NinjaTrader builds from its own daily high-low, so any pass/fail claim about a live book has to be measured on that rule. The research table used the larger-UTC-piece rng; the NT-like rule is the full trading-date range (ratio 1.00 on most days, 0.76 on the worst, e.g. 11-06). It is not a cosmetic difference for the cells: rebuilding wrenko_10 and dchg_10 over the whole history on the full-range rule (corrected table, brick 31-35 ticks on 11-13 vs 32) gives (tape, net $):
| cell | scale | P0 | P1 | P2 | P3 | P4 | max DD P0 / P1 |
|---|---|---|---|---|---|---|---|
| BOTH25 wrenko_10 | stored (frozen) | 38,580 | 29,461 | 25,733 | 20,806 | 25,593 | 17,281 / 23,251 |
| BOTH25 | corrected piece rule | 34,323 | 30,629 | 25,388 | 20,806 | 25,593 | 17,281 / 27,259 |
| BOTH25 | corrected full-range (NT basis) | 24,760 | 28,549 | 18,839 | 14,078 | 22,595 | 18,159 / 25,871 |
| BOTH25 | corrected piece x 1.58 (live 5.09 vs our 3.22) | -9,433 | 35,813 | 14,128 | -10,265 | 19,237 | 25,665 / 21,431 |
| BOTH4 dchg_10 | stored | 13,322 | 9,089 | 12,539 | 6,046 | 4,127 | 3,760 / 5,392 |
| BOTH4 | corrected piece rule | 13,792 | 218 | 12,631 | 6,046 | 4,127 | 3,760 / 9,303 |
| BOTH4 | corrected full-range | 8,311 | -877 | 9,659 | 5,862 | 2,718 | 4,470 / 9,681 |
| BOTH4 | corrected x 1.58 | -1,510 | -3,696 | -1,581 | 5,348 | -6,124 | 6,601 / 8,358 |
Reading: BOTH25 keeps a positive record in all five periods on the NT-like full-range rule (P1 / P0 1.15, P2 / P0 0.76: pass-60) but P0 falls by 28% against the stored numbers; at a live scale 1.58 times ours (what 5.09 vs 3.2 would mean if it were a basis error) the cell has no P0 and no P3 edge. BOTH4 fails on both corrected scales. The ranking of BOTH25 as the best remaining wicked-Renko cell is stable; the dollar expectation is not (24.8k to 34.3k in P0 depending on a 3-8% brick difference). Sensitivity rows use the correction through 2026-10; the 11-06..11-13 scale in those two sensitivity series lacks the MBO-filled 11-02..11-05 rows (a few dates in P0).
What to compare to settle the basis: the NT daily high-low for 11-02..11-13 against the full-range column above (789.50, 411.25, 1,353.25, 2,098.50, 1,058.50, 1,378.00, 593.00, 849.25, 638.50, 912.50) and the list of 20 dates the live build holds.

## 8. What changes in earlier conclusions
1. KO_PACK_3 (BOTH4 dchg_10) is no longer a pass-60 candidate on corrected bars (P1 218). Withdraw it from the candidate list unless the exact rerun disagrees.
2. KO_PACK_1 (BOTH25 wrenko_10) stands, with lower P0 (34.3k, -11%), higher P1 drawdown (27.3k); on the NT-like full-range rule P0 is 24.8k. Its P1 / P2 / P3 / P4 are positive on every variant except the 1.58x scale.
3. The BOTH top-30 ranking and the "positive in all five periods 13 of 30" count change for the 20 scale-built cells: pass-60 6 of 20 (was 20 of 20); the all-five-positive count for those 20 falls where P1 turns negative (BOTH14, 17) and P1 collapses (BOTH4, 5, 9, 11, 16, 24).
4. Every pass-60 count for scale-built rows in KNOCKOUT_TOP100_ASIA.md and KNOCKOUT_BOTH_SIDED_ASIA.md (and the real-vs-null ratios built on them: the null used the same frozen rows) is overstated for P1; of the re-scored table cells about two thirds drop out. The 4.0x real/null at 60% is not re-derived here.
5. The earlier note that the live 5.0927 cannot come from dates (KO_SCALE_AND_PRINT_COUNT.md A) is withdrawn: wrong 11-05 row and missing 11-02..04; see section 7.
6. KO_PACK_2's conclusion (tick_300 edge needs exact T-record boundaries) is not changed in direction; its P1 numbers used frozen thresholds, were not re-run.

## 9. Exact engine rerun
Sets TL3_HF_SFX_BOTH25_wrenko_10 (1,531 events) and TL3_HF_SFX_BOTH4_dchg_10 (1,332 events): events from the corrected tape trade lists via hf_engine_events2 (clone of the TL3_HF_BOTH sets, only the events path differs; checked by a structural diff), 43 months each (2023-04..2026-10 without 2025-11), 84 rows appended through queue_rows_safe and to _dynexit/rows_c0000_top.txt (class -5; the file already listed 2,017 rows of an earlier run, my addition is 84), then reorder.py (--dry first, no error). Natural slot: behind the 1,148 leased/DONE rows. Not finished at the time of writing; compare TL3_HF_BOTH25_wrenko_10 and TL3_HF_BOTH4_dchg_10 against the SFX sets when DONE. Note the exact engine only injects the tape events: it will show the effect of the corrected signals, not of corrected bars inside the engine (it has none).

## 10. Caveats
* The old P1 was a selection period: pass-60 required P1 >= 60% of P0, so the stored P1 of the 306 cells was selected upward. After the fix P1 is a partly fresh draw. The decline mixes the defect with regression to the mean. Evidence: median net / P0 net for the same cells: P1 old 0.83, P1 new 0.48, P2 (also selected) 0.82, P3 -0.01, P4 0.37 (P3 / P4 never used). The corrected P1 behaves like an unselected period, which is the honest reading; the size of the pure defect effect cannot be separated from that without re-running the population.
* Only existing table cells were re-scored. The population selection (2.70 M cells, 1.87 M scale-built) was made on the frozen rows; cells that would pass on the corrected bars but were never in the tables are not found. A population redo needs the rebuilt rows for the 125 scale-built rows and an hf_bulk-style run on C and D (EX-HF stats took about 3 h); I did not start it. Decision for LEAD.
* 17 cells (long-only catalogue / K2of3 / OR-chain filter sets, none in BOTH top 30) cannot be run by the ko_eval estimator and were not re-scored.
* Tape estimator only for everything except the two queued exact sets; tape P0 here ends 11-13 (exact ends 10-30).
* 11-05 stays a partial day in the bar rows (store hole; the stats row is complete). 11-02..11-04 have no bars in the store. The bars for those four days were not built.
* Other stats copies (D8 / run-merged / dollar rows) share the gap and were not rebuilt. The live D8 book specs that depend on R0 (first 60 rows) are unaffected; D8 P1 rows are.
* The MBO-derived rows use T records of the purchased files; the trade store's own T-record definition matches on the 15,685-record overlap. The full-range column uses the contract with the most prints per date (one contract only on these dates).
* Cause (stats built before the later months existed) is inferred from the content of the table, not from a log.
* Writes: server C /mnt/l2/l2vast/_scalefix (about 2 GB incl. rebuilt rows; free space on C 27 TB); box 1 only: two event parquets (about 45 KB), two set JSONs (about 12 KB), 84 queue rows, two small CSVs in autopilot/. Nothing on box 1 /mnt/l2 beyond that. The stored stats_day.parquet and all stored rows are unchanged; a decision to replace them (or to switch the rule to the full range) is LEAD's.
* Files: autopilot/EX_SCALEFIX_stats_day_fixed.csv, autopilot/EX_SCALEFIX_cells.csv; scripts and per-row results on server C /mnt/l2/l2vast/_scalefix (stats_re2.py, rebuild.py, ko_sf.py, res_old.csv, res_new.csv, res_sens.csv).
