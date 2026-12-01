# EX_REDO: corrected-scale population redo, Asia (EX-REDO 2026-12-01 ~07:30Z; tape estimator = hf_bulk2, 1 lot, fee $4.84 in, Asia session 0; research only, servers C/D at nice 19, new dirs only, stored rows and stats untouched; no addresses)

Tables first, caveats last. Periods P0 2026-05-13..11-13 (155 sessions), P1 2025-11-13..2026-05-12 (155), P2 2025-05-13..11-12 (158), P3 / P4 read only. Pass-60 = net > 0 in P0, P1, P2 and P1, P2 net >= 60% of P0 net (raw $, the rule that reproduces the stored counts exactly); floors = trades per session in each of P0, P1, P2. 'Old' = stored reg_stats5 (frozen bars), 'new' = same pipeline on corrected bars (stored-rule larger-UTC-piece scale, EX_SCALEFIX_stats_day_fixed).

## 1. Answer first
* Controls pass (section 9): bar rebuild with stored stats = stored rows (488 of 488 row-months identical); ladder + pick + stats pipeline on stored-equal bars = stored reg_stats5 (8,064 of 8,064 cells, 0 mismatches); aggregator = stored whole-population counts (9,292 / 14,343 / 6,447 / 4,913).
* Population-level pass-60 counts do NOT fall on corrected bars: scale-built rows (125 rows, 1,802,448 new vs 1,802,900 old comparable cells) pass-60 at >=1/session 6,555 -> 6,672, >=2: 1,214 -> 1,210, >=4: 36 -> 35, >=0.5: 23,295 -> 22,759. The EX_SCALEFIX drop (306 -> 108 table cells) is specific cells: only 31% of the old pass-60 cells (2,008 of 6,555 at >=1) pass again; the population refills with different cells. Old P1 of the table cells was selection plus frozen-scale luck.
* Real vs shifted-signal null (22 null rows, per cell at pass-60): >=1/session 880 vs 216 (4.1x) old -> 1,119 vs 272 (4.1x) new: UNCHANGED; >=2: 4.6x -> 3.7x; >=4: 5.0x -> 1.2x (5 vs 4 cells, no information); >=0.5: 3.2x -> 2.3x. Both-sided balanced (35-65%% long in P0,P1,P2), same rows, >=1: real 267 vs null 102 (2.6x) new; old line 7.1x (327 vs 46, before balance). The 6.7x / 7.1x both-sided ratio does not survive: null both-mode passers rise 46 -> 102 on corrected bars.
* Read-only P3 (positive share of real same-row passers at >=1): 59% old -> 46% new (null passers 31% old, 36% new); P4 80% -> 82%. Persistence outside the selection window is weaker than the 02:52Z reading; whole-population passers unchanged (P3 44% -> 43%).
* New both-sided top 30 (cluster de-dup, >=1/session): only 7 of the old 30 cells (12 at row+trigger level) are in it; 21 of 30 are scale-built rows, 9 time rows (unchanged). Day-shift null: 628 cell-shift runs of the 30 cells (21 shifts), 14 pass-60 (2.2%% of runs, 6.9%% of floor-meeting runs); real cells pass by construction. Tape baskets 5/10/20 beat every day-shift null basket (0 of 20) and 99%+ of 1,000 random both-mode baskets in foldA, foldB, L6M and L3M (old 02:44Z line: beat random in L6M, not in L3M; different random pool).
* Full trading-date-range (NT H-L) rule on 76 top cells (19 range-scaled rows): all 76 pass-60 under the piece rule, 36 under the full-range rule; P0 sum -39%, P1 -26%, P2 -20%; P0..P4 all positive 18 of 76 under both rules.
* Exact engine: TL3_HF_RDO1..30, 1,260 rows queued in natural order (>= 400 rows, no class -5; reorder.py --dry clean). Not DONE at write time; exact baskets not yet read.

## 2. Population counts, old vs new (tape)
Scale-built rows only (old excludes catalogue-pair cells of pnf_7 and D's vol_2600, which are not rebuilt):

| floor / session | cells meeting floor old / new | net>0 in P0,P1,P2 old / new | pass 40% old / new | pass 60% old / new | pass 80% old / new | pass 100% old / new |
|---|---|---|---|---|---|---|
| >= 1 | 269,243 / 263,304 | 26,196 / 25,681 | 10,220 / 10,003 | 6,555 / 6,672 | 4,621 / 4,759 | 3,506 / 3,563 |
| >= 2 | 110,302 / 107,375 | 3,947 / 3,649 | 1,655 / 1,667 | 1,214 / 1,210 | 908 / 876 | 689 / 691 |
| >= 4 | 34,801 / 34,103 | 70 / 123 | 41 / 43 | 36 / 35 | 29 / 29 | 26 / 27 |
| >= 0.5 | 622,435 / 608,357 | 114,089 / 114,517 | 39,788 / 38,591 | 23,295 / 22,759 | 14,798 / 14,434 | 10,215 / 10,098 |

Whole population = scale-built (above) + 29 time / swing_pct rows unchanged:

| floor / session | cells meeting floor old / new | net>0 in P0,P1,P2 old / new | pass 40% old / new | pass 60% old / new | pass 80% old / new | pass 100% old / new |
|---|---|---|---|---|---|---|
| >= 1 | 393,493 / 387,554 | 38,372 / 37,857 | 14,285 / 14,068 | 9,242 / 9,359 | 6,404 / 6,542 | 4,884 / 4,941 |
| >= 2 | 163,611 / 160,684 | 5,959 / 5,661 | 2,361 / 2,373 | 1,682 / 1,678 | 1,246 / 1,214 | 935 / 937 |
| >= 4 | 50,003 / 49,305 | 132 / 185 | 74 / 76 | 63 / 62 | 52 / 52 | 47 / 48 |
| >= 0.5 | 963,390 / 949,312 | 178,077 / 178,505 | 55,954 / 54,757 | 32,307 / 31,771 | 20,340 / 19,976 | 14,100 / 13,983 |

Pass-60 by effective side (scale-built, old / new): >=1: long 4920 / 4957, short 31 / 35, both 1604 / 1680; >=2: long 870 / 855, short 6 / 3, both 338 / 352; >=4: long 17 / 17, short 0 / 1, both 19 / 17; >=0.5: long 18612 / 17782, short 578 / 647, both 4105 / 4330

## 3. Real vs shifted-signal null (crc:1 bar shift, 22 null rows, same ladder files, same top-200 rule), old and new
OLD (frozen bars):

| floor / session | real cells meeting floor / null | net>0 all three real / null | pass 40% real / null | pass 60% real / null | pass 80% | pass 100% | ratio at 60% |
|---|---|---|---|---|---|---|---|
| >= 1 | 38,981 / 22,848 | 4,096 / 627 | 1,455 / 291 | 880 / 216 | 616 / 157 | 490 / 132 | 4.1x |
| >= 2 | 16,624 / 12,332 | 513 / 67 | 190 / 35 | 137 / 30 | 110 / 23 | 93 / 19 | 4.6x |
| >= 4 | 5,916 / 4,604 | 22 / 2 | 13 / 2 | 10 / 2 | 9 / 2 | 8 / 2 | 5.0x |
| >= 0.5 | 85,451 / 48,101 | 17,478 / 6,390 | 5,675 / 1,828 | 3,227 / 996 | 2,010 / 624 | 1,410 / 415 | 3.2x |

NEW (corrected bars):

| floor / session | real cells meeting floor / null | net>0 all three real / null | pass 40% real / null | pass 60% real / null | pass 80% | pass 100% | ratio at 60% |
|---|---|---|---|---|---|---|---|
| >= 1 | 39,076 / 24,318 | 4,516 / 996 | 1,721 / 373 | 1,119 / 272 | 824 / 228 | 623 / 187 | 4.1x |
| >= 2 | 16,294 / 12,175 | 587 / 97 | 235 / 61 | 178 / 48 | 147 / 46 | 121 / 40 | 3.7x |
| >= 4 | 5,903 / 4,461 | 29 / 6 | 8 / 5 | 5 / 4 | 5 / 4 | 5 / 3 | 1.2x |
| >= 0.5 | 83,585 / 53,573 | 17,090 / 7,682 | 5,746 / 2,536 | 3,395 / 1,468 | 2,255 / 967 | 1,643 / 679 | 2.3x |

Old null totals here (216 at >=1) differ slightly from the 206 printed in KNOCKOUT_TOP100_ASIA.md (different duplicate handling); real 880 reproduces exactly.

Both-sided balanced, same 22 rows, new: >=1 real 267 vs null 102; >=2 60 vs 11; >=4 4 vs 1; >=0.5 510 vs 413 (old 01:38Z line: 309 vs 46, 65 vs 4, 9 vs 0, 484 vs 159 on its own row set).

## 4. Weekly-permutation null (each cell's weekly P&L of P0..P2 permuted across weeks, mean of 5; floors unchanged)
All cells incl. top-200 ranked variants (not conservative: the P0-adjacent ranking inflates P0, permuting spreads it, so permuted passes MORE):

| floor | real pass-60 old / new | permuted (mean of 5) old / new | real / permuted old / new |
|---|---|---|---|
| >= 1 | 6,555 / 6,672 | 14738 / 14572 | 0.44 / 0.46 |
| >= 2 | 1,214 / 1,210 | 2087 / 1886 | 0.58 / 0.64 |
| >= 4 | 36 / 35 | 68 / 93 | 0.53 / 0.38 |
| >= 0.5 | 23,295 / 22,759 | 67161 / 68629 | 0.35 / 0.33 |

Bare cells only (not ranked; the clean comparison):

| floor | real pass-60 old / new | permuted (mean of 5) old / new | real / permuted old / new |
|---|---|---|---|
| >= 1 | 2,905 / 2,732 | 2341 / 2332 | 1.24 / 1.17 |
| >= 2 | 547 / 537 | 491 / 519 | 1.11 / 1.03 |
| >= 4 | 30 / 25 | 21 / 22 | 1.40 / 1.15 |
| >= 0.5 | 5,035 / 4,620 | 3842 / 3762 | 1.31 / 1.23 |

## 5. Where the old BOTH top 30 scale-built cells stand
Of the 20 scale-built old cells, 8 are in the redo population; on corrected bars (same numbers as EX_SCALEFIX, an independent cross-check): BOTH25 wrenko_10 P0..P4 34,323 / 30,629 / 25,388 / 20,806 / 25,593 pass; BOTH7 vol_500 and BOTH13 renko_40 pass; BOTH9, 11, 15, 16, 23 fail the rule. The other 12 are not in the redo population (outside bare / top 200 on corrected bars).

## 6. Both-sided balanced tables (35-65% long in each of P0,P1,P2), best cell per cluster
Cluster rule here: identical streams removed, then greedy by P0 R/DD, a cell joins a cluster when weekly-P&L correlation >= 0.8 over P0..P2 weeks (earlier cluster code was not archived, so cluster counts differ from the old pages). Counts of balanced pass-60 cells: >=1: 2,330 (old 2,283), >=2: 465 (455), >=4: 32 (34), >=0.5: 5,772 (5,672). Full top-100 tables for all eight table types: autopilot/EX_REDO_TOP100.md; every cell with all columns: autopilot/EX_REDO_cells.csv.

### BOTH-SIDED balanced (35-65% long in P0,P1,P2), floor >= 1 trade/session: 2,330 pass-60 cells; 500 candidates (top by P0 R/DD after identical-stream removal), 125 clusters; top 100 clusters, best cell per cluster

| # | row | trigger | filter set | bracket | cl | side | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P1 n | P1 net$ | P1 DD$ | P2 n | P2 net$ | P2 DD$ | P3 net$ | P4 net$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | rng_20 | structure_swing_bos_92491_both W | vwap+ema200+vr800_1+dlt | e_t40_s60_T0_cd5 | 2 | both | 370 (48%) | 40,021 | 9,027 | 4.4 | 264 | 31,264 | 10,082 | 179 | 24,354 | 8,004 | 449 | -1,333 |
| 2 | tm240 | bands_bollinger_walk_25825_both W | B_psar&B_adx_di | e_t120_s30_T0_cd5 | 1 | both | 253 (49%) | 39,203 | 9,867 | 4.0 | 188 | 27,359 | 16,005 | 173 | 25,774 | 6,459 | 4,393 | 3,137 |
| 3 | time_s_5 | pullback_ema_count_native_53648_both W | ema200+lb20+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 1 | both | 390 (53%) | 35,862 | 9,849 | 3.6 | 284 | 25,350 | 13,713 | 201 | 23,316 | 6,166 | 2,851 | 22,404 |
| 4 | tm30 | bands_vwap_break_55586_both W | ema100+vr800_1+B_macd | e_t120_s60_T0_cd5 | 9 | both | 280 (51%) | 38,440 | 11,646 | 3.3 | 210 | 35,715 | 15,849 | 162 | 30,299 | 9,261 | 4,232 | 31,240 |
| 5 | tm15 | levels_book_walls_loose_break_25839_both I | vwap+ema200+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 3 | both | 172 (55%) | 29,813 | 9,639 | 3.1 | 184 | 19,148 | 10,129 | 199 | 17,899 | 6,147 | 14,117 | 10,019 |
| 6 | wrenko_10 | levels_vwap_bands_break_native_55298_both W | vwap+ema200+dlt+B_supertrend | e_t60_s60_T0_cd5 | 1 | both | 481 (48%) | 40,262 | 13,166 | 3.1 | 303 | 26,792 | 19,181 | 200 | 24,416 | 6,154 | 9,643 | 14,198 |
| 7 | pasl_10 | bands_envelope_break_sma_16099_both W | vwap+ema500+lb20+vr800_1.3+dlt+B_hma_turn | d_x25_T60_cd1 | 3 | both | 409 (52%) | 15,368 | 5,043 | 3.0 | 291 | 16,887 | 6,156 | 217 | 11,640 | 7,600 | 1,667 | -5,545 |
| 8 | dchg_10 | levels_stack_reject_96666_both W | vwap+ema200+vr800_1+B_supertrend | c_t12_s60_cd1 | 3 | both | 283 (52%) | 13,570 | 4,613 | 2.9 | 272 | 18,321 | 5,351 | 281 | 9,623 | 8,279 | 4,588 | -6,878 |
| 9 | renko_10 | levels_gaps_break_native_1274_both W | vwap+ema200+lb20+dlt+B_supertrend | d_x25_T35_cd1 | 111 | both | 323 (56%) | 14,144 | 4,856 | 2.9 | 224 | 11,614 | 4,451 | 202 | 9,563 | 3,014 | 217 | 3,062 |
| 10 | vol_500 | momentum_rsi_mom_58935_both W | vwap+vr800_1.3+dlt+B_macd | c_t4_s100_cd1 | 8 | both | 176 (59%) | 5,741 | 2,012 | 2.9 | 220 | 4,877 | 2,722 | 201 | 4,940 | 2,887 | -11,827 | 2,127 |
| 11 | dlt_100 | barnative_delta_run_19764_both W | bare | e_t60_s15_T0_cd5 | 1 | both | 402 (50%) | 17,354 | 6,099 | 2.8 | 291 | 23,245 | 5,473 | 263 | 11,294 | 5,447 | -4,011 | 11,771 |
| 12 | dlt_100 | barnative_delta_run_19764_both W | bare | e_t120_s15_T0_cd5 | 1 | both | 369 (50%) | 24,011 | 8,709 | 2.8 | 260 | 36,947 | 5,991 | 237 | 14,419 | 5,452 | 2,145 | 3,475 |
| 13 | cusum_28 | levels_vwap_break_native_98160_both W | vwap+ema200+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | 2 | both | 186 (60%) | 7,816 | 2,873 | 2.7 | 163 | 5,276 | 3,958 | 169 | 5,034 | 3,059 | 9,562 | -668 |
| 14 | vol_500 | bands_bollinger_break_native_33008_both W | bare | e_t40_s120_T60_cd5 | 2 | both | 529 (48%) | 33,503 | 12,343 | 2.7 | 391 | 25,300 | 11,444 | 389 | 21,898 | 5,726 | 7,515 | -3,186 |
| 15 | vol_500 | barnative_avwap_break_75770_both W | B_supertrend&B_adx_di+vwap+ema200 | e_t120_s30_T0_cd5 | 1 | both | 246 (50%) | 29,024 | 10,791 | 2.7 | 186 | 20,641 | 7,227 | 158 | 27,246 | 4,303 | 17,925 | 2,521 |
| 16 | time_s_5 | pullback_ema_count_native_53648_both W | ema500+lb20+vr800_1+B_ma_kama | e_t120_s30_T0_cd5 | 5 | both | 385 (55%) | 35,761 | 13,301 | 2.7 | 281 | 29,099 | 14,198 | 227 | 23,964 | 11,676 | 4,130 | 19,989 |
| 17 | dol_350 | levels_swsr5_break_21023_both I | vwap+ema500+vr100_1.5+B_macd | d_x25_T60_cd1 | 1 | both | 243 (59%) | 13,587 | 5,138 | 2.6 | 224 | 11,386 | 5,622 | 162 | 9,634 | 3,162 | -544 | 490 |
| 18 | vol_2600 | levels_vwap_break_1274_both W | bare | e_t40_s15_T0_cd5 | 1 | both | 320 (50%) | 14,080 | 5,466 | 2.6 | 236 | 16,621 | 4,841 | 194 | 13,041 | 2,189 | 7,963 | 12,992 |
| 19 | pasl_10 | bands_envelope_break_sma_16099_both W | vwap+ema500+vr800_1+dlt+B_hma_turn | c_t12_s40_cd1 | 2 | both | 359 (47%) | 12,367 | 4,854 | 2.5 | 262 | 12,989 | 5,769 | 189 | 7,757 | 3,956 | -4,699 | 5,173 |
| 20 | tick_300 | levels_vwap_break_native_1274_both W | bare | e_t60_s120_T0_cd5 | 1 | both | 358 (47%) | 42,004 | 16,549 | 2.5 | 227 | 35,090 | 11,114 | 182 | 25,396 | 11,901 | -19,265 | 11,251 |
| 21 | time_m_7 | barnative_delta_run_19764_both W | bare | e_t120_s30_T0_cd5 | 1 | both | 209 (50%) | 28,347 | 11,303 | 2.5 | 165 | 28,542 | 5,712 | 170 | 26,298 | 5,925 | 6,055 | 7,532 |
| 22 | vsess_50 | levels_vwap_reject_20990_both W | bare | e_t60_s30_T0_cd5 | 1 | both | 366 (49%) | 29,973 | 12,054 | 2.5 | 280 | 24,640 | 10,127 | 243 | 18,789 | 6,511 | 7,709 | 27,402 |
| 23 | time_m_7 | momentum_er_trend_z_native_23130_both W | bare | e_t120_s30_T0_cd5 | 2 | both | 320 (49%) | 23,244 | 9,525 | 2.4 | 222 | 17,825 | 8,404 | 183 | 19,476 | 7,986 | -6,709 | 4,551 |
| 24 | time_m_7 | bands_bollinger_walk_70204_both W | bare | e_t120_s15_T0_cd5 | 3 | both | 299 (51%) | 24,145 | 9,908 | 2.4 | 222 | 20,803 | 6,881 | 203 | 25,842 | 4,092 | -4,565 | 9,686 |
| 25 | vsess_30 | momentum_mvote_v3of5_76438_both W | bare | e_t20_s60_T0_cd5 | 1 | both | 315 (52%) | 13,665 | 5,669 | 2.4 | 297 | 9,440 | 8,425 | 268 | 10,114 | 9,969 | 12,000 | 13,221 |
| 26 | cusum_28 | levels_vwap_break_63797_both W | vwap+ema100+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | 1 | both | 218 (53%) | 9,854 | 4,132 | 2.4 | 185 | 6,261 | 3,639 | 187 | 7,148 | 3,765 | 6,156 | -1,285 |
| 27 | tm30 | bands_vwap_break_55586_both W | vr100_1.2+dlt+B_heikin | e_t120_s60_T0_cd5 | 1 | both | 321 (51%) | 33,685 | 14,230 | 2.4 | 224 | 39,747 | 21,618 | 169 | 20,355 | 10,485 | -1,495 | 22,127 |
| 28 | swing_atr_0.25 | bands_atrchan_break_ext_40590_both W | vwap+ema200+lb100+vr800_1+dlt+B_supertrend | d_x15_T35_cd1 | 13 | both | 236 (44%) | 6,617 | 2,870 | 2.3 | 188 | 7,671 | 2,239 | 169 | 4,834 | 1,774 | -5,736 | 2,351 |
| 29 | renko_40 | levels_profile_nodes_break_55298_both W | bare | e_t120_s15_T0_cd5 | 1 | both | 280 (46%) | 16,476 | 7,191 | 2.3 | 163 | 11,955 | 11,486 | 158 | 12,629 | 9,320 | 16,810 | 3,235 |

### BOTH-SIDED balanced (35-65% long in P0,P1,P2), floor >= 4 trade/session: 32 pass-60 cells; 28 candidates (top by P0 R/DD after identical-stream removal), 21 clusters; top 21 clusters, best cell per cluster

| # | row | trigger | filter set | bracket | cl | side | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P1 n | P1 net$ | P1 DD$ | P2 n | P2 net$ | P2 DD$ | P3 net$ | P4 net$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | dol_350 | levels_swsr5_break_21023_both W | bare | e_t120_s120_T60_cd5 | 1 | both | 743 (52%) | 28,569 | 26,581 | 1.1 | 654 | 29,564 | 19,917 | 650 | 19,615 | 8,939 | 22,420 | -883 |
| 2 | dib_240 | momentum_mvote_v3of5_native_65625_both W | bare | e_t120_s60_T60_cd5 | 1 | both | 949 (52%) | 9,727 | 20,649 | 0.5 | 777 | 12,612 | 19,751 | 725 | 27,863 | 9,997 | 3,485 | 28,744 |
| 3 | tm240 | structure_libpattern_nr_81476_both W | bare | e_t40_s30_T60_cd5 | 1 | both | 766 (50%) | 7,846 | 21,252 | 0.4 | 670 | 14,794 | 6,073 | 641 | 5,591 | 8,966 | -13,337 | -12,578 |
| 4 | time_s_5 | pullback_ema_count_native_53648_both W | bare | e_t40_s30_T60_cd5 | 4 | both | 2803 (46%) | 12,368 | 35,148 | 0.4 | 1756 | 23,005 | 18,743 | 1338 | 14,500 | 14,545 | -48,226 | 1,186 |
| 5 | tick_300 | momentum_stoch_zone_break_native_56266_both W | bare | c_t8_s40_cd1 | 2 | both | 1429 (50%) | 5,601 | 17,233 | 0.3 | 995 | 8,980 | 11,672 | 724 | 12,040 | 7,642 | -5,258 | -909 |
| 6 | time_m_3 | momentum_mvote_v4of5_native_76438_both W | bare | c_t8_s40_cd1 | 1 | both | 1477 (49%) | 3,357 | 11,216 | 0.3 | 1084 | 7,810 | 9,860 | 829 | 7,916 | 5,945 | -2,969 | 6,216 |
| 7 | tm30 | bands_vwap_break_55586_both W | bare | e_t120_s60_T60_cd5 | 1 | both | 705 (51%) | 5,662 | 21,243 | 0.3 | 633 | 39,951 | 13,024 | 649 | 8,537 | 12,755 | -5,097 | 5,938 |
| 8 | time_s_5 | pullback_ema_count_native_53648_both W | bare | e_t20_s60_T0_cd5 | 1 | both | 2677 (45%) | 5,680 | 40,871 | 0.1 | 1367 | 23,370 | 17,126 | 749 | 21,231 | 12,095 | -6,510 | 8,795 |
| 9 | time_s_5 | pullback_ema_count_native_53648_both W | bare | e_t120_s60_T60_cd5 | 1 | both | 1275 (50%) | 4,700 | 53,720 | 0.1 | 1100 | 41,840 | 19,107 | 1085 | 14,393 | 14,840 | -16,626 | -6,835 |
| 10 | dib_240 | levels_vwap_reject_20990_both W | bare | e_t60_s30_T60_cd5 | 1 | both | 1032 (47%) | 2,130 | 26,413 | 0.1 | 709 | 35,189 | 10,750 | 675 | 19,495 | 4,684 | 6,858 | -16,743 |
| 11 | time_m_3 | momentum_mvote_v4of5_native_76438_both W | bare | e_t120_s60_T60_cd5 | 1 | both | 705 (52%) | 2,420 | 31,765 | 0.1 | 645 | 8,309 | 13,468 | 641 | 3,211 | 15,272 | -26,116 | 911 |
| 12 | rng_10 | structure_libpattern_threebar_97866_both W | vwap+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | 1 | both | 2015 (49%) | 2,831 | 43,489 | 0.1 | 1396 | 35,668 | 9,035 | 1055 | 2,501 | 15,094 | -800 | 2,298 |
| 13 | dchg_10 | bands_vwap_walk_27964_both W | bare | d_x25_T35_cd1 | 4 | both | 1144 (49%) | 1,935 | 30,456 | 0.1 | 896 | 6,619 | 13,711 | 755 | 14,532 | 6,935 | -10,003 | 3,419 |
| 14 | frenko_28 | momentum_stoch_zone_break_45458_both W | bare | e_t40_s60_T60_cd5 | 1 | both | 1215 (51%) | 2,151 | 45,745 | 0.0 | 829 | 6,127 | 19,664 | 684 | 12,960 | 13,009 | 9,655 | -27,790 |
| 15 | time_m_1 | bands_vwap_break_native_30200_both W | bare | e_t60_s30_T60_cd5 | 1 | both | 859 (50%) | 1,107 | 24,745 | 0.0 | 709 | 13,941 | 14,333 | 651 | 5,154 | 11,428 | 16,724 | 1,475 |
| 16 | time_m_1 | levels_vwap_break_63797_both W | bare | e_t20_s60_T60_cd5 | 1 | both | 915 (50%) | 948 | 24,467 | 0.0 | 673 | 2,699 | 18,333 | 652 | 5,982 | 7,870 | -4,242 | -2,044 |
| 17 | time_m_1 | bands_vwap_break_native_30200_both W | bare | e_t20_s60_T60_cd5 | 1 | both | 908 (49%) | 569 | 19,888 | 0.0 | 737 | 6,413 | 17,271 | 684 | 8,868 | 10,669 | -1,152 | 3,359 |
| 18 | renko_10 | structure_libpattern_threebar_97866_both W | bare | e_t40_s60_T60_cd5 | 1 | both | 1407 (51%) | 1,100 | 43,184 | 0.0 | 975 | 2,611 | 38,946 | 809 | 5,588 | 13,758 | -12,366 | 11,188 |
| 19 | frenko_28 | momentum_stoch_zone_break_45458_both W | bare | e_t60_s60_T60_cd5 | 1 | both | 1027 (52%) | 700 | 38,334 | 0.0 | 750 | 38,291 | 15,650 | 639 | 2,400 | 13,471 | 16,484 | 5,068 |
| 20 | dol_350 | levels_swsr5_break_native_21023_both W | bare | e_t60_s30_T60_cd5 | 1 | both | 1109 (53%) | 291 | 24,731 | 0.0 | 818 | 1,727 | 20,180 | 719 | 10,929 | 7,726 | -7,149 | -13,492 |

### ALL MODES, floor >= 1 trade/session: 9,359 pass-60 cells; 500 candidates (top by P0 R/DD after identical-stream removal), 142 clusters; top 100 clusters, best cell per cluster

| # | row | trigger | filter set | bracket | cl | side | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P1 n | P1 net$ | P1 DD$ | P2 n | P2 net$ | P2 DD$ | P3 net$ | P4 net$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | rng_14 | structure_swing_bos_92491_long W | ema500+lb20+vr800_1+dlt+B_supertrend | c_t12_s60_cd1 | 27 | long | 333 (100%) | 21,232 | 3,676 | 5.8 | 227 | 12,895 | 3,498 | 223 | 18,523 | 5,198 | -13,762 | -6,888 |
| 2 | rng_14 | tape_div_conf_follow_27246_long W | ema500+lb100+vr800_1+dlt | e_t20_s120_T0_cd5 | 3 | long | 270 (100%) | 29,309 | 5,730 | 5.1 | 198 | 18,467 | 6,381 | 167 | 18,580 | 5,637 | -18,084 | 77 |
| 3 | rng_14 | structure_swing_bos_92491_long W | lb100+vr800_1+dlt+B_hma_turn | c_t12_s60_cd1 | 9 | long | 235 (100%) | 11,894 | 2,588 | 4.6 | 183 | 9,427 | 4,247 | 162 | 13,569 | 2,889 | -15,872 | 728 |
| 4 | rng_20 | structure_swing_bos_92491_both W | vwap+ema200+vr800_1+dlt | e_t40_s60_T0_cd5 | 2 | both | 370 (48%) | 40,021 | 9,027 | 4.4 | 264 | 31,264 | 10,082 | 179 | 24,354 | 8,004 | 449 | -1,333 |
| 5 | vol_500 | structure_breakout_brk_9198_long W | vwap+vr800_1.3+dlt+B_macd | c_t4_s150_cd1 | 2 | long | 218 (100%) | 10,229 | 2,357 | 4.3 | 227 | 6,981 | 1,864 | 179 | 7,017 | 2,598 | -8,125 | 795 |
| 6 | rng_14 | tape_div_conf_follow_27246_long W | vwap+ema100+vr800_1+dlt+B_hma_turn | e_t120_s30_T0_cd5 | 30 | long | 309 (100%) | 34,295 | 7,926 | 4.3 | 208 | 37,070 | 7,254 | 181 | 20,889 | 5,845 | -3,552 | 11,421 |
| 7 | rng_10 | tape_speed_follow_native_60694_long W | vwap+ema200+lb100+B_adx_di | e_t120_s60_T60_cd5 | 1 | long | 209 (100%) | 25,369 | 5,904 | 4.3 | 184 | 23,010 | 6,245 | 162 | 15,786 | 3,777 | -2,140 | 4,275 |
| 8 | tm15 | momentum_mvote_v4of5_native_2562_long W | B_supertrend&B_macd | e_t120_s30_T0_cd5 | 32 | long | 247 (n/a) | 31,897 | 7,941 | 4.0 | 159 | 30,371 | 6,371 | 158 | 23,631 | 6,701 | -343 | 13,837 |
| 9 | tm240 | bands_bollinger_walk_25825_both W | B_psar&B_adx_di | e_t120_s30_T0_cd5 | 1 | both | 253 (49%) | 39,203 | 9,867 | 4.0 | 188 | 27,359 | 16,005 | 173 | 25,774 | 6,459 | 4,393 | 3,137 |
| 10 | rng_14 | tape_div_conf_follow_27246_long W | vwap+ema500+lb20+vr800_1+dlt+B_hma_turn | c_t12_s60_cd1 | 2 | long | 530 (100%) | 19,177 | 5,034 | 3.8 | 363 | 13,557 | 11,053 | 327 | 14,789 | 5,687 | -1,364 | 1,074 |
| 11 | rng_14 | structure_swing_bos_92491_long W | vwap+ema200+lb20+dlt+B_heikin | c_t12_s150_cd1 | 2 | long | 503 (100%) | 26,700 | 7,214 | 3.7 | 349 | 17,502 | 8,911 | 296 | 28,102 | 5,860 | -3,173 | 5,875 |
| 12 | tm15 | structure_inside_outside_38633_long W | vwap+ema200+lb20+vr100_1.2+B_heikin | e_t120_s15_T0_cd5 | 3 | long | 296 (n/a) | 21,265 | 5,785 | 3.7 | 213 | 17,769 | 8,380 | 187 | 22,309 | 4,702 | 6,200 | 14,565 |
| 13 | time_s_5 | pullback_ema_count_native_53648_both W | ema200+lb20+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 1 | both | 390 (53%) | 35,862 | 9,849 | 3.6 | 284 | 25,350 | 13,713 | 201 | 23,316 | 6,166 | 2,851 | 22,404 |
| 14 | rng_20 | pullback_ema_depth_65805_long W | ema500+lb20+vr800_1 | c_t8_s150_cd1 | 6 | long | 431 (100%) | 19,445 | 5,790 | 3.4 | 306 | 13,858 | 7,519 | 290 | 11,895 | 4,934 | 4,742 | 6,277 |
| 15 | rng_14 | structure_swing_bos_92491_long W | ema200+lb20+vr800_1+dlt+B_hma_turn | c_t12_s100_cd1 | 3 | long | 364 (100%) | 16,176 | 4,838 | 3.3 | 256 | 11,317 | 5,711 | 239 | 27,119 | 4,367 | -17,870 | -3,390 |
| 16 | cusum_40 | trend_libstack_ema_hold_75459_long W | bare | e_t20_s120_T60_cd5 | 2 | long | 308 (100%) | 18,529 | 5,576 | 3.3 | 224 | 21,838 | 7,480 | 207 | 14,627 | 4,557 | -4,364 | 4,254 |
| 17 | tm30 | bands_vwap_break_55586_both W | ema100+vr800_1+B_macd | e_t120_s60_T0_cd5 | 7 | both | 280 (51%) | 38,440 | 11,646 | 3.3 | 210 | 35,715 | 15,849 | 162 | 30,299 | 9,261 | 4,232 | 31,240 |
| 18 | dchg_10 | momentum_mvote_v4of5_native_76438_long W | vwap+lb20+vr800_1+dlt+B_psar | e_t120_s60_T60_cd5 | 10 | long | 186 (100%) | 31,002 | 9,430 | 3.3 | 179 | 18,843 | 5,077 | 178 | 19,586 | 3,609 | -2,790 | 4,816 |
| 19 | rng_14 | pullback_ema_depth_99547_long W | vwap+lb100+vr800_1+dlt+B_heikin | c_t8_s40_cd1 | 1 | long | 555 (100%) | 13,278 | 4,049 | 3.3 | 407 | 8,251 | 5,570 | 351 | 8,053 | 4,770 | -5,798 | 1,186 |
(All-modes tables are long-drift dominated: long-WITH cells with P3 -13k..-18k.)

## 7. Reference rows (live Asia books, exact engine; unaffected by bar scale, copied from KNOCKOUT_TOP100_ASIA.md)
AS-NR7 P0 58,690 / DD 12,233, P1 5,133, P2 (see old page); AS-RSI P0 37,068 / DD 2,678, P1 -2,326; AS-PNF P0 40,057 / DD 9,567, P1 42,343, P2 14,757. AS-PNF uses a pnf row only through its live spec (not re-derived here).

## 8. Day-shift null and baskets on the new top 30 (tape)

| N | lots | real foldA / foldB / L6M / L3M income $ | real max DD foldB / L6M $ | weekly DD foldB real / null median / random median $ | day-shift null median foldA / foldB / L6M / L3M $ | share of 20 null baskets >= real (A/B/L6M/L3M) | random baskets median L6M / L3M $ | share of 1,000 random >= real (B/L6M/L3M) |
|---|---|---|---|---|---|---|---|---|
| 5 | equal | 260,997 / 268,601 / 146,557 / 67,043 | 30,738 / 18,183 | 21,544 / 38,491 / 56,636 | 76,844 / 44,378 / 12,271 / -13,428 | 0% / 0% / 0% / 0% | -9,355 / -4,995 | 0.1% / 0.2% / 0.6% |
| 5 | invDD | 243,358 / 251,267 / 138,314 / 65,113 | 26,519 / 16,478 | 17,937 / 31,843 / 57,630 | 59,930 / 47,031 / 13,834 / -8,971 | 0% / 0% / 0% / 0% | -7,356 / -2,071 | 0.0% / 0.5% / 0.5% |
| 10 | equal | 497,457 / 522,574 / 271,967 / 104,312 | 60,608 / 30,592 | 46,439 / 64,125 / 97,481 | 66,885 / 26,848 / 4,879 / -26,123 | 0% / 0% / 0% / 0% | -14,151 / -4,754 | 0.0% / 0.0% / 0.2% |
| 10 | invDD | 454,863 / 477,281 / 254,371 / 98,078 | 49,812 / 27,253 | 38,435 / 55,589 / 95,155 | 58,410 / 59,453 / 19,169 / -15,712 | 0% / 0% / 0% / 0% | -12,146 / -6,894 | 0.0% / 0.0% / 0.9% |
| 20 | equal | 716,003 / 986,751 / 518,273 / 200,163 | 84,530 / 59,553 | 60,133 / 123,594 / 176,286 | 61,076 / 31,164 / 1,389 / -47,065 | 0% / 0% / 0% / 0% | -34,551 / -13,723 | 0.0% / 0.0% / 0.0% |
| 20 | invDD | 635,726 / 821,329 / 443,197 / 178,354 | 64,979 / 39,393 | 44,242 / 90,620 / 171,986 | 63,105 / 67,098 / 6,385 / -33,283 | 0% / 0% / 0% / 0% | -26,266 / -10,949 | 0.0% / 0.0% / 0.1% |

Day-shift null: signals of each of the 30 cells moved +1..+21 calendar days (20 complete shifts used in baskets; 21 in the per-cell count). Random pool: 300 both-mode cells (150 per server) meeting >=1/session in P0,P1,P2 and not pass-60, 1,000 random baskets per size. Nov 2025 masked everywhere (as the exact sets). foldA 2023-04..2025-09, foldB 2025-10.. (includes the selection periods P0..P2: in-sample for the cell pick), L6M from 2026-05-01, L3M from 2026-08-01. Ranking = fold-A return/DD, one cell per (row, trigger).

## 9. Full-range (NT H-L) variant, 76 top cells on range-scaled rows (main rule = larger UTC piece)
Pass-60: main 76 of 76, full-range 36 of 76. Sum over the 76 cells P0 1.36M -> 0.83M, P1 1.21M -> 0.90M, P2 1.11M -> 0.89M, P3 -0.26M -> -0.21M, P4 0.31M -> 0.28M. Selected top both-sided cells (P0 / P1 / P2 main -> full): #1 rng_20 40.0k/31.3k/24.4k -> 24.6k/10.6k/16.5k; #6 wrenko_10 40.3/26.8/24.4 -> 34.0/20.3/17.3; #8 dchg_10 13.6/18.3/9.6 -> 13.6/10.2/4.9; #13 cusum_28 7.8/5.3/5.0 -> 14.4/5.8/0.1; #29 renko_40 16.5/12.0/12.6 -> 13.3/9.4/9.4. Per-cell file: autopilot/EX_REDO_full_vs_main.csv. Non-range types (tick, vol, dol, vsess, dlt, tib...) do not depend on the range rule.

## 10. What changes vs the earlier lines
* 01:37Z / 01:38Z real vs null (4x per cell; both-sided 6.7x-7.1x): per-cell 4x at >=1/session HOLDS (4.1x old, 4.1x new); the >=2 and >=0.5 ratios soften (4.6x -> 3.7x, 3.2x -> 2.3x); the >=4 ratio (5x) is 5 vs 4 cells and is dropped; the both-sided ratio falls to 2.6-3.0x (null both-mode passers 46 -> 102).
* 02:43Z BOTH top 30: the list changes (7 of 30 cells remain; BOTH25 wrenko_10 holds, BOTH7, BOTH13 hold, BOTH4 dchg_10 fails, 12 not re-found). The 'positive in all five periods 13 of 30' count is void for the old scale-built cells; re-derive on RDO1..30 after the exact rows.
* 02:44Z baskets: tape baskets of the new top 30 beat day-shift null and random in all four windows incl. L3M; the old 'not in L3M' reading does not repeat in this tape table, but the exact basket (joint DD vs live $98k) is not yet read.
* k4 NY AM: cell-level day-shift null unchanged (0/21 in P0..P2, P4), but P0 R/DD 8.4 -> 4.2 on corrected bars and the population null is weaker (1 of 5 shifts so far reaches the real best R/DD); see section 11.

## 11. NY AM redo (k4 renko_14 FVG retest)
NY AM (session 3, sessions per period 130 / 126 / 132, real L2 state: every cell with an L2_* filter is NaN-state for signals after 2026-10-11, same as the stored NY AM table, so P0 of such cells misses 10-12..11-13). Done: server D half (52 scale-built NY AM rows, 2,223,291 cells; old stored 2,223,361) and the whole renko_14 row (server C). NOT done: the rest of server C's NY AM rows (87 rows; ladder still on rng_10, rng_14, vol_350, vol_500 when written; pick and stats follow) - results will appear in /mnt/l2/l2vast/_redo/stats_ny on C.

| NY AM, server D rows, tape | floor | cells meeting floor old / new | net>0 in all three old / new | pass-60 old / new | of which both-mode old / new | long old / new |
|---|---|---|---|---|---|---|
| >= 1 | | 505,002 / 511,762 | 91,169 / 94,085 | 21,658 / 24,046 | 8,099 / 8,767 | 12,733 / 14,152 |
| >= 2 | | 239,258 / 242,594 | 14,770 / 15,385 | 3,901 / 4,263 | 1,976 / 2,396 | 1,819 / 1,676 |
| >= 4 | | 126,627 / 127,496 | 2,236 / 2,314 | 627 / 779 | 460 / 559 | 154 / 185 |
| >= 0.5 | | 1,342,472 / 1,353,986 | 359,045 / 363,171 | 86,215 / 87,394 | 21,359 / 23,451 | 58,045 / 56,246 |

As for Asia, population pass-60 counts do not fall on corrected bars (they rise by 5-20% here).

**k4 (renko_14, structure_fvg_retest 61905 both WITH, B_ma_ema&B_heikin+vwap+L2_ofi5, e_t60_s120_T0_cd5), tape, corrected bars vs old (old = EX-NYK4 PART B):**

| | P0 n | P0 net | P0 DD | P0 R/DD | P1 net | P2 net | P3 net | P4 net |
|---|---|---|---|---|---|---|---|---|
| old (frozen bars) | 357 | 60,777 | 7,237 | 8.4 | 47,154 | 44,029 | 9,598 | 37,185 |
| corrected | 357 | 54,419 | 13,082 | 4.16 | 69,540 | 40,173 | 9,598 | 37,185 |

k4 still passes pass-60, balanced, >= 1/session, and is rank 1 of 301 balanced passers in the renko_14 both-mode population (21,504 cells, same cell count as the old population); P0 net -10%, P0 max DD +81% (R/DD 8.4 -> 4.2), P1 +47%. Cell-specific day-shift null (21 shifts, tape): P0 real 54,419 vs null median -10,930 (max +15,297), P(null >= real) 0/21 in P0, P1, P2, P4 and 8/21 in P3 (unchanged vs old); all of P0, P1, P2 positive in 3 of 21 shifts; null R/DD median -0.36, max 1.35 (real 4.16). So the cell-level null verdict is unchanged. Population null (same 21,504 cells, 21 day shifts; ONLY 5 of 21 shifts finished at write time, the rest keep running in /mnt/l2/l2vast/_redo/k4/popnd): balanced >= 1/session pass-60 cells real 301, shifts 393 / 136 / 180 / 245 / 254; best R/DD among balanced streams real 4.16, shifts 1.40 / 4.21 / 1.51 / 1.74 / 1.60. The old population-null reading (real 8.4 vs null max 6.9, 0/21 reach it; pass count 666 vs null median 285) is WEAKER on corrected bars: one of five shifts already reaches the real best R/DD (4.21 vs 4.16) and the pass-count excess over the null median is about 1.4x, not 2.3x. The exact NY AM k4 set (TL3_HF_NYB4) was not rerun.

## 12. Caveats
* Population selection (bases, ladder inputs lad_in) is the stored one; only bar rows changed. Stored Asia population has no L2-filter variants (L2 NaN), reproduced; no Asia cell is L2-filtered; L2 cells in NY AM are NaN after 2026-10-11 (ext file not read).
* Not rebuilt: catalogue-pair cells of pnf_7 (62,400 stored) and D's vol_2600 (864 bare + 7,200 catalogue, 26 stored pass-60 at >=1); time rows unchanged by construction; the stored 2026-11-02..05 bars do not exist (store hole), 11-05 partial.
* Null population differs slightly cell by cell from the stored one even on stored bars (cdr_600: 2,022 of 2,048 common, 0 value mismatches).
* Cluster rule is mine (section 6). Permuted-null ratios depend on ranking inflation (section 4).
* Tape only; exact TL3_HF_RDO rows pending; foldB overlaps the selection periods.
* Servers C and D at load; nothing on box 1 beyond small scratch and 1,260 queue rows. Code: /mnt/l2/l2vast/_redo/code on C and D.
