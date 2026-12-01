# EX_RDO2: exact-engine read of TL3_HF_RDO1..30 (new Asia both-sided top 30 on corrected-scale bars), replacement / 4th-book / baskets, NY AM redo, KO packs (EX-RDO2, 2026-12-01; research only; tables first, caveats last)

Sources: HF_RDO30_SETS.csv (the 30 cells), EX_REDO.md / EX_REDO_TOP100.md (tape selection on corrected bars), EX_BOTH_EXITS.md (BOTH-cell conventions), EX_STACK.md Addendum 8 (replacement test). Code: code/ex_rdo2/rdo_read.py (reads), code/ex_rdo2/rdo_page.py (these tables). Per-cell CSVs: autopilot/EX_RDO2_cells.csv, EX_RDO2_repl.csv, EX_RDO2_baskets.csv, EX_RDO2_live.pkl. mf_inject lot defect (AUD_LOTS.md: only lots > 1) does not touch these 1-lot sets.

## 1. Answer first
* Queue: all 1,260 RDO rows (30 sets x 42 months) were already DONE in the natural queue (stamps 06:54Z..07:12Z 2026-12-01) before this task started. No class -3 move was needed; I did not append to rows_c00_top.txt and did not run reorder.py (nothing blocked, nothing to move). ETA: none, complete.
* Exact engine, new top 30: positive in all five periods P0..P4: 14 of 30 (RDO 2, 4, 5, 6, 9, 12, 15, 16, 17, 18, 21, 22, 25, 30); positive in BOTH worst NQ quarters (Aug-Oct 2023, Jan-Mar 2025): 11 of 30 (4, 5, 6, 14, 15, 18, 21, 23, 25, 27, 29); BOTH conditions: 7 of 30 (RDO 4, 5, 6, 15, 18, 21, 25). 27 of 30 have P0 > 0, 29 of 30 P1 > 0, 30 of 30 P2 > 0, but 15 of 30 are negative in P3 or P4 (the read-only years) and 3 are negative in P0 on the exact engine (RDO10 -489, RDO24 -1,107, RDO29 -4,267). RDO7 (pasl_10) is net negative over 42 months (-1.5k on a 27.5k drawdown).
* Of the 7 BOTH cells, four are old cells found again on the corrected bars (RDO4 = BOTH8 / KO_PACK_4, RDO5 = BOTH10 / pack 7, RDO21 = BOTH19 / pack 5; RDO6 is a wrenko_10 sibling of BOTH25 / pack 1 with other filters and bracket). Truly unpacked: RDO15 (vol_500 own-book avwap break), RDO18 (vol_2600 VWAP break 1274, bare), RDO25 (vsess_30 vote 3-of-5, bare), and RDO6 as the sibling. BOTH7 (RDO10) and BOTH13 (RDO29) FAIL on the exact engine here (P0 negative); BOTH25 itself is not in the RDO list (RDO6 is the nearest cell).
* Exact vs tape: exact P0 net is 0.79 of the tape total over the 30 cells (551k vs 699k; same months), median per cell 0.89; exact takes 93% of the tape trades (median). Cells with ratio < 0.5: RDO3 0.49, RDO5 0.45, RDO7 0.36, RDO11 0.27, RDO12 0.41, RDO10 -0.10, RDO24 -0.04, RDO29 -0.27. Among the 7 BOTH cells the ratio is 0.45 (RDO5), 0.82, 0.98, 1.02, 1.07, 1.34, 1.46.
* Replacement (item 3): NO cell replaces AS-NR7, AS-RSI or AS-PNF. Asia 42-month income after replacement: NR7 667k..823k, RSI 869k..1,026k, PNF 600k..757k versus live 1,070k; L6M after replacing NR7 231k..275k, RSI 316k..360k, PNF 324k..369k versus live 443k. The one thing that improves is L3M when NR7 is replaced (live NR7 is -7.4k in L3M; Asia L3M 82k -> 85k..110k), at the price of L6M -170k..-210k.
* 4th book on the Asia row: adds -1.5k..+155k of 42-month income (RDO7 is the only negative) (best RDO4 +155k, RDO27 +145k, RDO6 +122k, RDO30 +121k); Asia max DD stays 50.6k..58.2k versus live 51.1k (only RDO10 and RDO25 are not higher). On the v47 joint: income -1.5k..+155k, max DD 91.3k..104.4k versus live 98.3k (18 of 30 lower, by up to 7k, but the lowest is RDO20, which is -27.8k in P3); L3M joint DD 51.4k..58.3k versus 53.5k (10 of 30 lower, best RDO8 -2.1k). For the 7 BOTH cells: joint ALL DD 97.9k..101.1k, joint L3M DD 52.2k..55.3k: no change that is distinguishable from noise. Both halves (alone, fold A 2023-04..2025-09 and fold B 2025-10..): positive in both for 24 of 30 (fold A negative: RDO7, 8, 9, 10, 28; fold B negative: RDO29).
* Baskets (exact, one cell per row+trigger, 26 distinct, ranked on fold A return/DD): N = 5 / 10 / 20 equal lots alone 42m +536k / +894k / +1,408k with max DD 29k / 42k / 67k; added to the joint: income +537k / +894k / +1,408k, max DD 103.6k / 109.6k / 117.3k versus 98.3k, worst week 57.7k / 64.9k / 92.0k versus 56.4k, L3M joint DD 58.0k / 65.9k / 83.9k versus 53.5k. Inverse-DD lots: DD 104.6k / 107.0k / 102.4k, worst week 58.8k / 62.2k / 79.5k. So the baskets add income and add drawdown; they do not lower the joint drawdown at any size.
* Controls: shifted-null basket (tape, 21 day shifts): 0 of 21 null baskets reach the real basket in fold A, fold B, L6M, L3M for all six basket types (resolution 5%); null baskets are not worthless (fold A median +65k..+78k, fold B +16k..+103k) but L3M null medians are -18k..-31k against real +69k..+179k (tape). Random-basket control (300 both-mode cells that meet the floors and do not pass-60; 1,000 draws): the real basket beats at least 99% of random baskets in fold B, L6M and L3M; this pool is weak (random medians are NEGATIVE, fold B -33k..-134k), so it is the lesser control. Selection windows P0..P2 (and so L3M, L6M, fold B) are in-sample for the cell pick: only P3, P4 and 2023..2025-04 are untouched.
* NY AM and packs: see sections 7 and 8.

## 2. Exact tables, replacement, baskets
### T1. Exact engine, TL3_HF_RDO1..30 (1 lot, book MF1, fee 4.84/trade, 42 months 2023-04..2026-10 without 2025-11; P0 = 2026-05-13..10-30 (exact runs end 2026-10-30), P1 2025-11-13..2026-05-12 (2025-11 absent), P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12; Q23 = Aug-Oct 2023, Q25 = Jan-Mar 2025)
| RDO | row | trigger (base) | filter set | bracket | P0 n | P0 net | P0 DD | P0 R/DD | P1 net | P2 net | P3 net | P4 net | Q23 | Q25 | 42m net | 42m DD | 42m R/DD | all 5 | both Q | exact/tape P0 | seen before |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | rng_20 | structure_swing_bos_92491_both_WITH | vwap+ema200+vr800_1+dlt | e_t40_s60_T0_cd5 | 330 | 31,253 | 12,224 | 2.6 | 42,295 | 19,607 | -1,415 | -2,875 | 1,852 | -9,131 | 97,016 | 26,901 | 3.6 | no | no | 0.96 |  |
| 2 | tm240 | bands_bollinger_walk_25825_both_WITH | B_psar&B_adx_di | e_t120_s30_T0_cd5 | 222 | 42,031 | 5,847 | 7.2 | 23,401 | 9,140 | 2,346 | 5,751 | -2,113 | -8,368 | 89,000 | 21,376 | 4.2 | YES | no | 1.06 | BOTH1 (pack 6) |
| 3 | time_s_5 | pullback_ema_count_native_53648_both_WITH | ema200+lb20+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 285 | 18,496 | 11,501 | 1.6 | 19,276 | 12,589 | -1,961 | 17,927 | -1,252 | -1,947 | 75,007 | 16,182 | 4.6 | no | no | 0.49 | BOTH2 |
| 4 | tm30 | bands_vwap_break_55586_both_WITH | ema100+vr800_1+B_macd | e_t120_s60_T0_cd5 | 240 | 34,783 | 11,251 | 3.1 | 38,384 | 17,998 | 5,320 | 30,131 | 321 | 5,579 | 155,199 | 17,796 | 8.7 | YES | YES | 1.02 | BOTH8 (pack 4) |
| 5 | tm15 | levels_book_walls_loose_break_25839_both_INV | vwap+ema200+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 152 | 12,929 | 6,702 | 1.9 | 19,187 | 11,944 | 10,591 | 5,873 | 3,589 | 8,591 | 70,020 | 10,816 | 6.5 | YES | YES | 0.45 | BOTH10 (pack 7) |
| 6 | wrenko_10 | levels_vwap_bands_break_native_55298_both_WITH | vwap+ema200+dlt+B_supertrend | e_t60_s60_T0_cd5 | 424 | 35,528 | 12,504 | 2.8 | 20,692 | 16,989 | 18,404 | 11,912 | 6,881 | 11,383 | 122,337 | 14,243 | 8.6 | YES | YES | 0.98 | BOTH25 family (pack 1), other filters/bracket |
| 7 | pasl_10 | bands_envelope_break_sma_16099_both_WITH | vwap+ema500+lb20+vr800_1.3+dlt+B_hma_turn | d_x25_T60_cd1 | 367 | 5,739 | 7,016 | 0.8 | 9,386 | 4,765 | -3,259 | -9,198 | -5,572 | -3,255 | -1,517 | 27,522 | -0.1 | no | no | 0.36 |  |
| 8 | dchg_10 | levels_stack_reject_96666_both_WITH | vwap+ema200+vr800_1+B_supertrend | c_t12_s60_cd1 | 262 | 8,837 | 6,467 | 1.4 | 19,625 | 4,023 | -1,285 | -6,066 | -2,216 | 330 | 20,923 | 16,050 | 1.3 | no | no | 0.74 |  |
| 9 | renko_10 | levels_gaps_break_native_1274_both_WITH | vwap+ema200+lb20+dlt+B_supertrend | d_x25_T35_cd1 | 287 | 16,571 | 6,050 | 2.7 | 5,207 | 6,335 | 1,066 | 3,252 | -2,726 | 2,735 | 23,046 | 10,301 | 2.2 | YES | no | 0.97 |  |
| 10 | vol_500 | momentum_rsi_mom_58935_both_WITH | vwap+vr800_1.3+dlt+B_macd | c_t4_s100_cd1 | 162 | -489 | 3,660 | -0.1 | 4,022 | 5,471 | -6,464 | -232 | 582 | -2,349 | 3,307 | 13,526 | 0.2 | no | no | -0.10 | BOTH7 |
| 11 | dlt_100 | barnative_delta_run_19764_both_WITH | bare | e_t60_s15_T0_cd5 | 309 | 5,119 | 6,615 | 0.8 | 12,881 | 9,740 | -3,493 | 5,047 | -1,634 | 5,605 | 33,324 | 7,403 | 4.5 | no | no | 0.27 |  |
| 12 | dlt_100 | barnative_delta_run_19764_both_WITH | bare | e_t120_s15_T0_cd5 | 273 | 11,859 | 6,738 | 1.8 | 24,248 | 5,606 | 1,180 | 3,901 | -1,784 | 9,334 | 50,574 | 8,452 | 6.0 | YES | no | 0.41 |  |
| 13 | cusum_28 | levels_vwap_break_native_98160_both_WITH | vwap+ema200+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | 177 | 8,003 | 2,784 | 2.9 | 5,105 | 3,632 | 8,014 | -933 | -193 | 3,182 | 23,638 | 4,089 | 5.8 | no | no | 1.02 |  |
| 14 | vol_500 | bands_bollinger_break_native_33008_both_WITH | bare | e_t40_s120_T60_cd5 | 486 | 13,998 | 16,004 | 0.9 | 24,532 | 12,088 | 3,366 | -5,503 | 800 | 6,153 | 49,187 | 28,196 | 1.7 | no | YES | 0.55 |  |
| 15 | vol_500 | barnative_avwap_break_75770_both_WITH | B_supertrend&B_adx_di+vwap+ema200 | e_t120_s30_T0_cd5 | 209 | 33,063 | 10,114 | 3.3 | 22,602 | 8,163 | 11,476 | 12,365 | 749 | 365 | 95,976 | 10,114 | 9.5 | YES | YES | 1.46 | BOTH20 family, other hash/filters |
| 16 | time_s_5 | pullback_ema_count_native_53648_both_WITH | ema500+lb20+vr800_1+B_ma_kama | e_t120_s30_T0_cd5 | 298 | 26,608 | 9,830 | 2.7 | 19,107 | 14,117 | 1,984 | 18,711 | -6,841 | -51 | 84,377 | 16,086 | 5.2 | YES | no | 0.71 |  |
| 17 | dol_350 | levels_swsr5_break_21023_both_INV | vwap+ema500+vr100_1.5+B_macd | d_x25_T60_cd1 | 221 | 20,085 | 4,467 | 4.5 | 8,617 | 8,054 | 176 | 218 | -7 | 782 | 33,677 | 7,294 | 4.6 | YES | no | 1.23 |  |
| 18 | vol_2600 | levels_vwap_break_1274_both_WITH | bare | e_t40_s15_T0_cd5 | 267 | 11,988 | 6,600 | 1.8 | 14,368 | 7,338 | 5,850 | 10,604 | 397 | 2,451 | 49,354 | 6,600 | 7.5 | YES | YES | 1.07 |  |
| 19 | pasl_10 | bands_envelope_break_sma_16099_both_WITH | vwap+ema500+vr800_1+dlt+B_hma_turn | c_t12_s40_cd1 | 329 | 10,038 | 4,528 | 2.2 | 10,312 | 5,061 | -8,172 | 3,946 | -1,875 | -3,912 | 26,281 | 12,661 | 2.1 | no | no | 0.90 |  |
| 20 | tick_300 | levels_vwap_break_native_1274_both_WITH | bare | e_t60_s120_T0_cd5 | 321 | 30,791 | 13,193 | 2.3 | 34,863 | 13,267 | -27,843 | 13,967 | 5,606 | -22,210 | 77,712 | 39,461 | 2.0 | no | no | 0.93 |  |
| 21 | time_m_7 | barnative_delta_run_19764_both_WITH | bare | e_t120_s30_T0_cd5 | 182 | 24,439 | 12,370 | 2.0 | 21,708 | 20,195 | 5,704 | 13,166 | 1,267 | 4,975 | 92,130 | 12,370 | 7.4 | YES | YES | 0.82 | BOTH19 (pack 5) |
| 22 | vsess_50 | levels_vwap_reject_20990_both_WITH | bare | e_t60_s30_T0_cd5 | 310 | 21,715 | 7,286 | 3.0 | 17,470 | 17,236 | 8,206 | 27,534 | -630 | 531 | 94,457 | 12,236 | 7.7 | YES | no | 0.81 |  |
| 23 | time_m_7 | momentum_er_trend_z_native_23130_both_WITH | bare | e_t120_s30_T0_cd5 | 261 | 27,997 | 8,571 | 3.3 | 17,806 | 5,207 | -7,791 | 5,397 | 2,710 | 4,488 | 58,574 | 12,918 | 4.5 | no | YES | 1.05 | BOTH21 family |
| 24 | time_m_7 | bands_bollinger_walk_70204_both_WITH | bare | e_t120_s15_T0_cd5 | 235 | -1,107 | 12,266 | -0.1 | 13,670 | 6,924 | -6,736 | 6,899 | -1,665 | 945 | 24,425 | 12,266 | 2.0 | no | no | -0.04 | BOTH22 |
| 25 | vsess_30 | momentum_mvote_v3of5_76438_both_WITH | bare | e_t20_s60_T0_cd5 | 295 | 23,292 | 5,391 | 4.3 | 7,098 | 7,860 | 9,408 | 11,828 | 2,912 | 1,020 | 70,811 | 10,570 | 6.7 | YES | YES | 1.34 |  |
| 26 | cusum_28 | levels_vwap_break_63797_both_WITH | vwap+ema100+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | 210 | 14,229 | 3,988 | 3.6 | 8,098 | 6,745 | 5,419 | -1,499 | -1,192 | 438 | 28,990 | 7,988 | 3.6 | no | no | 1.31 |  |
| 27 | tm30 | bands_vwap_break_55586_both_WITH | vr100_1.2+dlt+B_heikin | e_t120_s60_T0_cd5 | 270 | 28,898 | 14,510 | 2.0 | 42,265 | 20,299 | -1,772 | 18,757 | 386 | 9,914 | 143,969 | 26,145 | 5.5 | no | YES | 0.99 | BOTH8 family |
| 28 | swing_atr_0.25 | bands_atrchan_break_ext_40590_both_WITH | vwap+ema200+lb100+vr800_1+dlt+B_supertrend | d_x15_T35_cd1 | 202 | 5,607 | 2,100 | 2.7 | 1,757 | 3,666 | -5,524 | 996 | -938 | -2,827 | 5,335 | 8,689 | 0.6 | no | no | 0.73 |  |
| 29 | renko_40 | levels_profile_nodes_break_55298_both_WITH | bare | e_t120_s15_T0_cd5 | 204 | -4,267 | 8,030 | -0.5 | -924 | 5,306 | 1,989 | 1,288 | 453 | 6,914 | 6,948 | 14,709 | 0.5 | no | YES | -0.27 | BOTH13 |
| 30 | tick_300 | momentum_stoch_zone_break_native_56266_both_WITH | bare | e_t40_s60_T0_cd5 | 591 | 33,390 | 11,754 | 2.8 | 13,659 | 12,865 | 12,233 | 18,199 | 4,829 | -2,900 | 119,865 | 19,989 | 6.0 | YES | no | 0.88 |  |

### T2. Long / short split of the exact net (net $ by side)
| RDO | row | P0 long | P0 short | P1 long | P1 short | P2 long | P2 short | 42m long | 42m short |
|---|---|---|---|---|---|---|---|---|---|
| 1 | rng_20 | 13,495 | 17,758 | 14,499 | 27,796 | 14,650 | 4,957 | 37,140 | 59,875 |
| 2 | tm240 | 18,233 | 23,798 | 8,243 | 15,158 | 5,505 | 3,635 | 49,208 | 39,792 |
| 3 | time_s_5 | 10,909 | 7,587 | 15,350 | 3,926 | 10,071 | 2,518 | 55,254 | 19,753 |
| 4 | tm30 | 16,264 | 18,519 | 16,035 | 22,350 | 16,029 | 1,970 | 94,463 | 60,736 |
| 5 | tm15 | 3,148 | 9,781 | 14,261 | 4,926 | 18,801 | -6,856 | 60,777 | 9,243 |
| 6 | wrenko_10 | 11,221 | 24,306 | 10,197 | 10,495 | 13,826 | 3,162 | 69,313 | 53,024 |
| 7 | pasl_10 | 4,321 | 1,417 | 10,479 | -1,093 | 2,591 | 2,173 | 14,507 | -16,024 |
| 8 | dchg_10 | 7,567 | 1,270 | 6,632 | 12,993 | 1,905 | 2,117 | 3,460 | 17,463 |
| 9 | renko_10 | 7,300 | 9,271 | 1,466 | 3,741 | 4,412 | 1,923 | 15,696 | 7,350 |
| 10 | vol_500 | -2,060 | 1,571 | 2,768 | 1,254 | 4,159 | 1,312 | 2,751 | 556 |
| 11 | dlt_100 | 4,370 | 749 | 10,800 | 2,080 | 8,388 | 1,351 | 27,982 | 5,342 |
| 12 | dlt_100 | 8,791 | 3,067 | 14,234 | 10,014 | 8,198 | -2,591 | 38,530 | 12,044 |
| 13 | cusum_28 | 4,157 | 3,846 | 1,513 | 3,591 | 780 | 2,852 | 10,080 | 13,558 |
| 14 | vol_500 | -1,983 | 15,980 | 5,504 | 19,028 | 12,076 | 12 | 24,365 | 24,822 |
| 15 | vol_500 | 17,381 | 15,682 | 12,623 | 9,979 | 3,613 | 4,550 | 62,384 | 33,592 |
| 16 | time_s_5 | 22,131 | 4,477 | 7,935 | 11,172 | 12,618 | 1,499 | 74,908 | 9,469 |
| 17 | dol_350 | 8,101 | 11,985 | 1,856 | 6,761 | 3,310 | 4,744 | 13,198 | 20,479 |
| 18 | vol_2600 | -1,238 | 13,226 | 4,957 | 9,412 | 8,071 | -733 | 19,354 | 30,000 |
| 19 | pasl_10 | 7,520 | 2,517 | 9,686 | 626 | 655 | 4,406 | 22,420 | 3,861 |
| 20 | tick_300 | 5,404 | 25,388 | 13,393 | 21,470 | 17,444 | -4,178 | 53,474 | 24,238 |
| 21 | time_m_7 | 439 | 24,000 | 7,088 | 14,620 | 18,464 | 1,731 | 39,447 | 52,683 |
| 22 | vsess_50 | 17,794 | 3,920 | 10,905 | 6,564 | 14,994 | 2,241 | 59,351 | 35,106 |
| 23 | time_m_7 | 10,731 | 17,266 | 2,220 | 15,586 | 2,820 | 2,386 | 21,429 | 37,145 |
| 24 | time_m_7 | -4,805 | 3,698 | 9,664 | 4,006 | 6,012 | 912 | 18,058 | 6,367 |
| 25 | vsess_30 | 12,325 | 10,967 | 4,651 | 2,447 | 11,127 | -3,268 | 55,726 | 15,085 |
| 26 | cusum_28 | 4,268 | 9,961 | 2,410 | 5,687 | 3,031 | 3,714 | 7,427 | 21,564 |
| 27 | tm30 | -4,448 | 33,347 | 17,411 | 24,855 | 14,668 | 5,631 | 70,347 | 73,622 |
| 28 | swing_atr_0.25 | 2,520 | 3,088 | -1,738 | 3,496 | 5,050 | -1,385 | 7,857 | -2,522 |
| 29 | renko_40 | 3,855 | -8,123 | -2,971 | 2,047 | 5,833 | -527 | 11,162 | -4,214 |
| 30 | tick_300 | 16,367 | 17,023 | -1,080 | 14,740 | 8,403 | 4,462 | 57,163 | 62,702 |

### T3. Exact vs tape (same months: 2025-11 and 2026-11 excluded from the tape side)
| RDO | P0 exact net | P0 tape net | ratio | P0 exact n | P0 tape n | n ratio | 42m exact | 42m tape | ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 31,253 | 32,614 | 0.96 | 330 | 343 | 0.96 | 97,016 | 94,112 | 1.03 |
| 2 | 42,031 | 39,768 | 1.06 | 222 | 238 | 0.93 | 89,000 | 98,861 | 0.90 |
| 3 | 18,496 | 37,991 | 0.49 | 285 | 372 | 0.77 | 75,007 | 106,115 | 0.71 |
| 4 | 34,783 | 33,979 | 1.02 | 240 | 262 | 0.92 | 155,199 | 156,189 | 0.99 |
| 5 | 12,929 | 28,575 | 0.45 | 152 | 168 | 0.90 | 70,020 | 99,170 | 0.71 |
| 6 | 35,528 | 36,102 | 0.98 | 424 | 450 | 0.94 | 122,337 | 123,194 | 0.99 |
| 7 | 5,739 | 15,998 | 0.36 | 367 | 396 | 0.93 | -1,517 | 28,185 | -0.05 |
| 8 | 8,837 | 11,965 | 0.74 | 262 | 270 | 0.97 | 20,923 | 26,024 | 0.80 |
| 9 | 16,571 | 17,091 | 0.97 | 287 | 297 | 0.97 | 23,046 | 28,853 | 0.80 |
| 10 | -489 | 4,763 | -0.10 | 162 | 163 | 0.99 | 3,307 | 4,259 | 0.78 |
| 11 | 5,119 | 18,964 | 0.27 | 309 | 378 | 0.82 | 33,324 | 58,315 | 0.57 |
| 12 | 11,859 | 28,615 | 0.41 | 273 | 346 | 0.79 | 50,574 | 77,717 | 0.65 |
| 13 | 8,003 | 7,838 | 1.02 | 177 | 184 | 0.96 | 23,638 | 26,884 | 0.88 |
| 14 | 13,998 | 25,333 | 0.55 | 486 | 499 | 0.97 | 49,187 | 78,814 | 0.62 |
| 15 | 33,063 | 22,592 | 1.46 | 209 | 232 | 0.90 | 95,976 | 93,373 | 1.03 |
| 16 | 26,608 | 37,519 | 0.71 | 298 | 362 | 0.82 | 84,377 | 104,069 | 0.81 |
| 17 | 20,085 | 16,317 | 1.23 | 221 | 228 | 0.97 | 33,677 | 31,822 | 1.06 |
| 18 | 11,988 | 11,226 | 1.07 | 267 | 301 | 0.89 | 49,354 | 53,551 | 0.92 |
| 19 | 10,038 | 11,182 | 0.90 | 329 | 345 | 0.95 | 26,281 | 36,701 | 0.72 |
| 20 | 30,791 | 32,991 | 0.93 | 321 | 326 | 0.98 | 77,712 | 100,806 | 0.77 |
| 21 | 24,439 | 29,769 | 0.82 | 182 | 193 | 0.94 | 92,130 | 99,406 | 0.93 |
| 22 | 21,715 | 26,670 | 0.81 | 310 | 342 | 0.91 | 94,457 | 104,696 | 0.90 |
| 23 | 27,997 | 26,612 | 1.05 | 261 | 300 | 0.87 | 58,574 | 65,472 | 0.89 |
| 24 | -1,107 | 25,528 | -0.04 | 235 | 286 | 0.82 | 24,425 | 79,998 | 0.31 |
| 25 | 23,292 | 17,396 | 1.34 | 295 | 300 | 0.98 | 70,811 | 70,832 | 1.00 |
| 26 | 14,229 | 10,883 | 1.31 | 210 | 216 | 0.97 | 28,990 | 26,437 | 1.10 |
| 27 | 28,898 | 29,139 | 0.99 | 270 | 303 | 0.89 | 143,969 | 142,681 | 1.01 |
| 28 | 5,607 | 7,701 | 0.73 | 202 | 223 | 0.91 | 5,335 | 13,631 | 0.39 |
| 29 | -4,267 | 15,681 | -0.27 | 204 | 257 | 0.79 | 6,948 | 62,899 | 0.11 |
| 30 | 33,390 | 38,105 | 0.88 | 591 | 638 | 0.93 | 119,865 | 141,458 | 0.85 |
Median exact/tape: P0 0.89, 42m 0.83, trades 0.93; sums P0 0.79, 42m 0.82.

### T4. Replacement / 4th book (exact, 1 lot, 2025-11 zeroed in every series incl. live rows). Live reference
| series | L3M net / DD / weekly DD | L6M net / DD | 2026 net / DD | ALL net / DD / worst week | foldA net | foldB net |
|---|---|---|---|---|---|---|
| live Asia row (NR7+RSI+PNF) | 82,420 / 31,290 / 28,844 | 443,443 / 31,290 | 596,552 / 40,812 | 1,070,252 / 51,117 / 36,512 | 398,788 | 671,465 |
| AS-NR7 (MF1) | -7,415 / 39,379 / 33,532 | 207,254 / 39,379 | 203,219 / 40,448 | 402,119 / 61,703 / 21,251 | 178,918 | 223,200 |
| AS-RSI (MF2) | 56,750 / 9,868 / 6,737 | 122,238 / 9,868 | 124,712 / 21,321 | 199,519 / 39,477 / 12,202 | 65,376 | 134,143 |
| AS-PNF (MF3) | 33,085 / 28,159 / 24,914 | 113,951 / 29,670 | 268,621 / 29,670 | 468,615 / 43,793 / 20,728 | 154,493 | 314,122 |
| v47 all-day joint | 565,387 / 53,509 / 31,517 | 1,731,194 / 53,509 | 1,978,700 / 98,342 | 4,578,874 / 98,342 / 56,445 | 2,171,488 | 2,407,386 |

Per cell (alone; added to the Asia row; replacing NR7 / RSI / PNF on the Asia row; added to the joint; joint with NR7 replaced). dd = max daily-close DD of the series in the window, ALL = 2023-04..2026-10.
| RDO | row | alone L3M | alone L6M | alone ALL | foldA | foldB | Asia+cell L3M net / wDD | Asia+cell L6M net | Asia+cell ALL net / DD | repl NR7 L6M / ALL / DD | repl RSI L6M / ALL / DD | repl PNF L6M / ALL / DD | joint+cell L3M DD | L6M DD | 2026 DD | ALL net / DD / worst wk | joint repl NR7 ALL net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | rng_20 | 4,448 | 28,120 | 97,016 | 22,153 | 74,863 | 86,868 / 33,153 | 471,563 | 1,167,268 / 56,178 | 264,309 / 765,150 / 85,079 | 349,326 / 967,749 / 53,066 | 357,612 / 698,654 / 50,536 | 55,868 | 55,868 | 92,775 | 4,675,890 / 92,776 / 55,056 | 4,273,772 / 110,215 |
| 2 | tm240 | 15,783 | 39,208 | 89,000 | 20,423 | 68,577 | 98,203 / 23,349 | 482,651 | 1,159,252 / 53,907 | 275,397 / 757,133 / 75,089 | 360,413 / 959,733 / 49,024 | 368,699 / 690,638 / 50,191 | 53,663 | 53,663 | 98,181 | 4,667,874 / 98,181 / 57,140 | 4,265,755 / 104,933 |
| 3 | time_s_5 | 9,576 | 21,274 | 77,402 | 33,973 | 43,429 | 91,997 / 24,355 | 464,717 | 1,147,655 / 53,622 | 257,463 / 745,536 / 68,468 | 342,479 / 948,136 / 57,316 | 350,766 / 679,040 / 52,242 | 53,568 | 53,568 | 98,920 | 4,656,276 / 98,920 / 58,258 | 4,254,158 / 100,560 |
| 4 | tm30 | 3,868 | 39,181 | 155,199 | 78,261 | 76,938 | 86,288 / 20,480 | 482,624 | 1,225,452 / 53,412 | 275,370 / 823,333 / 48,393 | 360,386 / 1,025,932 / 56,464 | 368,672 / 756,837 / 44,813 | 54,228 | 54,228 | 97,916 | 4,734,073 / 97,916 / 52,803 | 4,331,954 / 105,865 |
| 5 | tm15 | 745 | 10,672 | 70,020 | 37,923 | 32,097 | 83,165 / 30,791 | 454,115 | 1,140,272 / 56,634 | 246,861 / 738,154 / 54,665 | 331,877 / 940,753 / 54,204 | 340,163 / 671,658 / 51,314 | 54,693 | 54,693 | 98,781 | 4,648,894 / 98,781 / 56,989 | 4,246,776 / 101,020 |
| 6 | wrenko_10 | 5,030 | 32,976 | 122,337 | 57,636 | 64,701 | 87,450 / 32,773 | 476,419 | 1,192,590 / 53,382 | 269,165 / 790,471 / 55,888 | 354,181 / 993,071 / 55,958 | 362,468 / 723,975 / 50,284 | 55,073 | 55,073 | 99,995 | 4,701,212 / 99,994 / 57,282 | 4,299,093 / 101,215 |
| 7 | pasl_10 | -3,382 | 5,966 | -1,517 | -20,334 | 18,818 | 79,039 / 28,158 | 449,410 | 1,068,736 / 56,340 | 242,155 / 666,617 / 74,114 | 327,172 / 869,217 / 55,715 | 335,458 / 600,121 / 50,818 | 54,238 | 54,238 | 98,356 | 4,577,358 / 98,356 / 56,308 | 4,175,239 / 105,118 |
| 8 | dchg_10 | 5,875 | 9,149 | 20,923 | -10,113 | 31,036 | 88,296 / 27,857 | 452,593 | 1,091,176 / 56,447 | 245,338 / 689,057 / 69,497 | 330,355 / 891,657 / 60,466 | 338,641 / 622,561 / 54,565 | 51,432 | 51,432 | 97,446 | 4,599,797 / 97,446 / 55,664 | 4,197,678 / 107,442 |
| 9 | renko_10 | 4,440 | 16,328 | 23,046 | -1,850 | 24,896 | 86,860 / 27,665 | 459,772 | 1,093,298 / 51,994 | 252,517 / 691,179 / 58,550 | 337,534 / 893,779 / 56,391 | 345,820 / 624,684 / 50,238 | 54,023 | 54,023 | 98,035 | 4,601,920 / 98,035 / 55,644 | 4,199,801 / 98,526 |
| 10 | vol_500 | 476 | 298 | 3,307 | -3,082 | 6,389 | 82,896 / 27,567 | 443,741 | 1,073,559 / 50,839 | 236,487 / 671,440 / 68,744 | 321,503 / 874,040 / 53,603 | 329,790 / 604,945 / 48,978 | 52,908 | 52,908 | 98,116 | 4,582,181 / 98,116 / 55,994 | 4,180,062 / 105,248 |
| 11 | dlt_100 | 834 | 9,732 | 33,324 | 11,952 | 21,373 | 83,254 / 25,563 | 453,175 | 1,103,577 / 53,589 | 245,921 / 701,458 / 59,230 | 330,938 / 904,058 / 55,743 | 339,224 / 634,962 / 52,826 | 55,808 | 55,808 | 95,691 | 4,612,198 / 95,691 / 55,788 | 4,210,080 / 103,300 |
| 12 | dlt_100 | 472 | 17,116 | 50,574 | 15,141 | 35,433 | 82,892 / 24,704 | 460,559 | 1,120,826 / 53,399 | 253,305 / 718,708 / 56,527 | 338,322 / 921,307 / 57,349 | 346,608 / 652,212 / 54,012 | 55,808 | 55,808 | 95,491 | 4,629,448 / 95,491 / 55,788 | 4,227,329 / 103,300 |
| 13 | cusum_28 | 5,562 | 9,034 | 23,638 | 10,701 | 12,938 | 87,982 / 27,635 | 452,477 | 1,093,891 / 53,290 | 245,223 / 691,772 / 59,430 | 330,240 / 894,372 / 52,326 | 338,526 / 625,276 / 47,788 | 53,014 | 53,014 | 98,342 | 4,602,512 / 98,342 / 56,940 | 4,200,394 / 102,917 |
| 14 | vol_500 | 8,448 | 13,642 | 48,137 | 5,921 | 42,216 | 90,868 / 27,901 | 457,085 | 1,118,390 / 57,925 | 249,831 / 716,271 / 81,095 | 334,847 / 918,870 / 52,437 | 343,134 / 649,775 / 54,210 | 53,733 | 53,732 | 95,509 | 4,627,011 / 95,509 / 57,092 | 4,224,892 / 107,035 |
| 15 | vol_500 | 1,678 | 35,056 | 95,976 | 34,940 | 61,036 | 84,098 / 30,850 | 478,499 | 1,166,229 / 56,964 | 271,244 / 764,110 / 54,358 | 356,261 / 966,710 / 53,126 | 364,547 / 697,614 / 49,914 | 53,144 | 53,144 | 99,960 | 4,674,850 / 99,960 / 57,358 | 4,272,732 / 102,995 |
| 16 | time_s_5 | 2,253 | 27,886 | 84,377 | 30,546 | 53,831 | 84,673 / 33,953 | 471,329 | 1,154,630 / 52,950 | 264,075 / 752,511 / 61,475 | 349,091 / 955,111 / 55,686 | 357,378 / 686,015 / 52,073 | 53,573 | 53,573 | 97,740 | 4,663,252 / 97,740 / 56,383 | 4,261,133 / 100,644 |
| 17 | dol_350 | 13,265 | 21,903 | 33,677 | 1,896 | 31,781 | 95,685 / 26,660 | 465,346 | 1,103,930 / 54,468 | 258,092 / 701,811 / 64,854 | 343,108 / 904,410 / 53,180 | 351,394 / 635,315 / 49,397 | 53,899 | 53,899 | 97,475 | 4,612,552 / 97,475 / 55,001 | 4,210,432 / 104,244 |
| 18 | vol_2600 | 2,483 | 12,961 | 49,044 | 20,932 | 28,113 | 84,903 / 29,069 | 456,404 | 1,119,297 / 54,911 | 249,150 / 717,178 / 60,694 | 334,166 / 919,778 / 54,168 | 342,453 / 650,682 / 51,412 | 52,208 | 52,208 | 98,891 | 4,627,918 / 98,891 / 58,209 | 4,225,800 / 100,455 |
| 19 | pasl_10 | 8,580 | 9,065 | 26,281 | 1,289 | 24,992 | 91,000 / 26,933 | 452,508 | 1,096,534 / 53,633 | 245,254 / 694,415 / 65,481 | 330,270 / 897,014 / 58,249 | 338,557 / 627,919 / 54,198 | 53,567 | 53,567 | 98,106 | 4,605,156 / 98,106 / 55,613 | 4,203,036 / 101,590 |
| 20 | tick_300 | 5,331 | 30,944 | 75,303 | 6,968 | 68,335 | 87,751 / 27,960 | 474,387 | 1,145,555 / 52,304 | 267,133 / 743,436 / 72,562 | 352,149 / 946,036 / 53,459 | 360,436 / 676,940 / 46,863 | 55,253 | 55,254 | 91,280 | 4,654,177 / 91,281 / 59,340 | 4,252,058 / 96,002 |
| 21 | time_m_7 | 9,031 | 28,091 | 92,130 | 44,273 | 47,857 | 91,451 / 26,095 | 471,534 | 1,162,383 / 54,584 | 264,280 / 760,264 / 55,321 | 349,297 / 962,864 / 56,711 | 357,583 / 693,768 / 55,854 | 55,299 | 55,298 | 101,095 | 4,671,005 / 101,096 / 57,473 | 4,268,886 / 101,440 |
| 22 | vsess_50 | 1,244 | 27,168 | 93,852 | 48,644 | 45,208 | 83,665 / 28,539 | 470,611 | 1,164,104 / 58,181 | 263,357 / 761,986 / 55,438 | 348,373 / 964,585 / 53,937 | 356,660 / 695,490 / 45,272 | 56,483 | 56,483 | 97,325 | 4,672,726 / 97,325 / 55,678 | 4,270,607 / 96,009 |
| 23 | time_m_7 | 6,771 | 27,169 | 58,574 | 13,361 | 45,213 | 89,192 / 31,034 | 470,612 | 1,128,827 / 55,324 | 263,358 / 726,708 / 64,412 | 348,375 / 929,308 / 62,245 | 356,661 / 660,212 / 55,608 | 58,258 | 58,258 | 99,935 | 4,637,448 / 99,935 / 56,763 | 4,235,330 / 105,306 |
| 24 | time_m_7 | -4,376 | 490 | 24,425 | 12,151 | 12,274 | 78,044 / 29,055 | 443,933 | 1,094,677 / 51,630 | 236,679 / 692,558 / 64,362 | 321,695 / 895,158 / 57,183 | 329,982 / 626,062 / 50,223 | 54,959 | 54,958 | 97,941 | 4,603,299 / 97,941 / 55,249 | 4,201,180 / 102,535 |
| 25 | vsess_30 | 20,065 | 22,155 | 70,811 | 40,602 | 30,209 | 102,486 / 30,169 | 465,598 | 1,141,063 / 50,608 | 258,344 / 738,944 / 58,196 | 343,361 / 941,544 / 48,846 | 351,647 / 672,449 / 47,012 | 52,728 | 52,728 | 97,955 | 4,649,686 / 97,955 / 56,333 | 4,247,566 / 104,309 |
| 26 | cusum_28 | 8,888 | 15,935 | 28,990 | 6,424 | 22,566 | 91,309 / 28,814 | 459,378 | 1,099,243 / 54,708 | 252,124 / 697,124 / 62,819 | 337,140 / 899,724 / 50,464 | 345,426 / 630,628 / 45,717 | 52,924 | 52,924 | 98,342 | 4,607,864 / 98,342 / 56,930 | 4,205,746 / 104,810 |
| 27 | tm30 | -4,430 | 37,010 | 145,155 | 72,006 | 73,149 | 77,990 / 25,809 | 480,454 | 1,215,407 / 53,750 | 273,199 / 813,288 / 51,124 | 358,216 / 1,015,888 / 61,553 | 366,502 / 746,793 / 45,614 | 53,004 | 53,004 | 97,916 | 4,724,029 / 97,916 / 53,853 | 4,321,910 / 102,860 |
| 28 | swing_atr_0.25 | 1,986 | 5,738 | 5,335 | -5,397 | 10,732 | 84,406 / 28,431 | 449,181 | 1,075,588 / 51,537 | 241,927 / 673,469 / 66,494 | 326,943 / 876,068 / 55,124 | 335,230 / 606,973 / 50,561 | 53,214 | 53,214 | 99,286 | 4,584,209 / 99,286 / 57,353 | 4,182,090 / 102,679 |
| 29 | renko_40 | -3,406 | -5,551 | 6,948 | 14,224 | -7,276 | 79,014 / 27,617 | 437,892 | 1,077,200 / 52,725 | 230,638 / 675,082 / 53,970 | 315,654 / 877,681 / 56,397 | 323,941 / 608,586 / 46,995 | 53,319 | 53,319 | 97,741 | 4,585,822 / 97,741 / 56,664 | 4,183,703 / 103,165 |
| 30 | tick_300 | 9,441 | 24,839 | 120,661 | 67,338 | 53,323 | 91,862 / 28,418 | 468,282 | 1,190,913 / 51,946 | 261,028 / 788,794 / 73,448 | 346,044 / 991,394 / 47,702 | 354,331 / 722,298 / 47,010 | 55,733 | 55,733 | 104,369 | 4,699,535 / 104,369 / 61,401 | 4,297,416 / 106,463 |

### T5. Baskets (exact 1-lot series combined linearly; one cell per row+trigger, ranked on foldA return/DD; equal lots or inverse-DD lots (mean weight 1))
| N | lots | keys (RDO numbers) | alone L3M / L6M / ALL | alone foldA net / DD | alone foldB net / DD | Asia+basket ALL net / DD / weekly DD | joint+basket L3M DD | L6M DD | 2026 DD | ALL net / DD / worst wk | joint foldA net / foldB net |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | eq | 21,6,25,4,15 | 39,671 / 157,458 / 536,454 | 255,713 / 20,422 | 280,741 / 29,173 | 1,606,706 / 61,814 / 55,632 | 58,017 | 58,017 | 103,555 | 5,115,328 / 103,555 / 57,701 | 2,427,200 / 2,688,128 |
| 5 | invdd | 21,6,25,4,15 | 42,978 / 151,868 / 501,829 | 236,986 / 20,590 | 264,843 / 26,800 | 1,572,081 / 61,389 / 55,348 | 57,342 | 57,342 | 104,640 | 5,080,703 / 104,640 / 58,822 | 2,408,474 / 2,672,229 |
| 10 | eq | 21,6,25,4,15,22,5,30,18,13 | 59,147 / 242,132 / 893,669 | 441,250 / 36,549 | 452,419 / 42,073 | 1,963,921 / 81,191 / 74,488 | 65,875 | 65,875 | 109,554 | 5,472,543 / 109,554 / 64,867 | 2,612,738 / 2,859,805 |
| 10 | invdd | 21,6,25,4,15,22,5,30,18,13 | 59,687 / 213,105 / 748,557 | 361,144 / 35,503 | 387,414 / 30,797 | 1,818,810 / 80,224 / 74,298 | 57,419 | 57,419 | 107,035 | 5,327,432 / 107,035 / 62,174 | 2,532,632 / 2,794,800 |
| 20 | eq | 21,6,25,4,15,22,5,30,18,13,29,3,12,24,23,2,26,1,17,14 | 119,016 / 421,437 / 1,408,411 | 586,918 / 67,211 | 821,493 / 59,849 | 2,478,664 / 100,051 / 90,883 | 83,896 | 83,896 | 116,283 | 5,987,286 / 117,264 / 92,042 | 2,758,406 / 3,228,880 |
| 20 | invdd | 21,6,25,4,15,22,5,30,18,13,29,3,12,24,23,2,26,1,17,14 | 114,580 / 372,605 / 1,199,168 | 511,602 / 64,561 | 687,566 / 40,834 | 2,269,421 / 101,678 / 94,995 | 70,245 | 70,245 | 100,647 | 5,778,042 / 102,398 / 79,519 | 2,683,090 / 3,094,952 |

### T6. Basket vs random basket and vs shifted-null basket (TAPE series of the same cells, 1 lot; 21 day shifts +1..+21 calendar days; random = 300 both-mode cells that meet >=1/session and do NOT pass-60, 1,000 draws)
| N | lots | real tape foldA / foldB / L6M / L3M | shifted-null median foldA / foldB / L6M / L3M | share of 21 null baskets >= real (A/B/L6M/L3M) | real foldB weekly DD / null median | share null >= real foldB inc/weekly DD | random median foldB / L6M / L3M | share of 1,000 random >= real (foldB / L6M / L3M) | random median foldB weekly DD |
|---|---|---|---|---|---|---|---|---|---|
| 5 | eq | 263,699 / 286,933 / 150,930 / 68,648 | 78,359 / 39,921 / 13,225 / -20,350 | 0% / 0% / 0% / 0% | 30,905 / 40,150 | 0% | -33,723 / -8,550 / -3,111 | 0.1% / 0.2% / 0.2% | 56,173 |
| 5 | invdd | 244,811 / 272,235 / 145,499 / 70,324 | 64,997 / 40,909 / 13,015 / -18,169 | 0% / 0% / 0% / 0% | 26,302 / 34,424 | 0% | -32,933 / -6,216 / -656 | 0.0% / 0.3% / 0.3% | 57,068 |
| 10 | eq | 473,013 / 500,845 / 256,770 / 95,424 | 75,922 / 16,120 / -8,048 / -31,136 | 0% / 0% / 0% / 0% | 41,306 / 61,344 | 0% | -62,074 / -11,317 / -2,279 | 0.0% / 0.0% / 0.4% | 97,190 |
| 10 | invdd | 391,832 / 423,683 / 223,858 / 86,411 | 64,587 / 33,833 / 6,784 / -24,769 | 0% / 0% / 0% / 0% | 28,576 / 49,889 | 0% | -60,494 / -8,741 / -3,366 | 0.0% / 0.0% / 1.0% | 94,346 |
| 20 | eq | 710,035 / 980,043 / 505,554 / 178,764 | 70,232 / 72,559 / 21,969 / -28,837 | 0% / 0% / 0% / 0% | 62,056 / 112,364 | 0% | -133,734 / -25,968 / -7,705 | 0.0% / 0.0% / 0.0% | 175,755 |
| 20 | invdd | 625,181 / 825,921 / 440,415 / 163,950 | 78,557 / 103,239 / 52,994 / -27,458 | 0% / 0% / 0% / 0% | 43,675 / 87,216 | 0% | -120,175 / -22,416 / -5,712 | 0.0% / 0.0% / 0.1% | 171,178 |

## 7. NY AM redo and k4 (item 4)
STATUS: k4 population null COMPLETE (all 21 shifts); NY AM aggregate for all 139 rows COMPLETE (7b). Both-sided balanced tables and the NY null ratio are not re-run (see 7b).

### 7a. k4 (renko_14, structure_fvg_retest 61905 both WITH, B_ma_ema&B_heikin+vwap+L2_ofi5, e_t60_s120_T0_cd5) against its population, corrected bars, tape, 21 day shifts (+1..+21 calendar days of the same 84,672 renko_14 stat rows)
Rules: NY AM sessions P0 130 / P1 126 / P2 132; floor >= 1 trade/session in each of P0, P1, P2; pass-60 = net > 0 in P0, P1, P2 and P1, P2 >= 60% of P0; balanced = 35-65% long trades in each of P0, P1, P2. Code: code/ex_rdo2/k4_popnull.py (runs on the server that holds the stats).

| quantity | real | 21 shifts: median | min .. max | share of shifts >= real |
|---|---|---|---|---|
| cells meeting the floor | 20,971 | 17,033 | 15,125 .. 29,897 | n/a |
| pass-60 cells | 711 | 623 | 270 .. 2,130 | 8 of 21 (38%) |
| balanced pass-60 cells | 301 | 308 | 116 .. 1,620 | 12 of 21 (57%) |
| best P0 return/maxDD among balanced pass-60 cells | 4.16 (= k4) | 2.52 | 1.23 .. 4.30 | 2 of 21 (4.21 in shift 2, 4.30 in shift 20) |

* k4 on corrected bars: P0 +54,419 on max DD 13,082 (R/DD 4.16), rank 1 of the 301 real balanced pass-60 cells by P0 return/DD, but only rank 332 of 7,076 balanced cells at the floor if the pass-60 gate is dropped.
* The population null does NOT show an excess: the balanced pass-60 count is 301 real vs a null median of 308 (the earlier 5-shift reading of 'about 1.4x' is gone with the other 16 shifts: 57% of shifts have at least the real count); the pass-60 count excess is 711 vs 623 (1.14x).
* k4 as the best of its population: the best balanced pass-60 P0 return/DD of the real population (4.16) is matched or beaten by 2 of 21 null populations (4.21, 4.30), null median 2.52. So k4 is the best cell of its population, but the same selection applied to a day-shifted population finds a best cell as good as k4 about 1 time in 10 (2 of 21). The old reading (real best 8.4 vs null max 6.9, 0 of 21) does not hold on corrected bars: k4 does NOT stand out as the best of its population at the 5% level (resolution 1/21).
* Cell-level day-shift null (EX_REDO section 11, unchanged): k4's own P0 real +54.4k vs null median -10.9k (max +15.3k), 0 of 21 shifts reach it in P0, P1, P2, P4. So the cell is not noise as a fixed rule; the population selection that picked it is.
* L2 caveat: k4 has an L2_ofi5 filter, so for signals after 2026-10-11 its state is NaN (no trade): the P0 tail 2026-10-12..11-13 is missing from every number here, real and null alike.

### 7b. NY AM population aggregate, all 139 scale-built rows (server C 87 rows finished after the first write of this page; D 52 rows from EX_REDO section 11), tape, old = stored reg_stats5_nyam, new = corrected bars
| floor / session | cells meeting floor old / new | net>0 in P0,P1,P2 old / new | pass-60 old / new | of which both-mode old / new | long old / new | short old / new | pass-80 old / new |
|---|---|---|---|---|---|---|---|
| >= 1 | 1,176,616 / 1,124,487 | 212,924 / 203,540 | 50,726 / 48,900 | 20,404 / 19,564 | 28,440 / 27,056 | 1,882 / 2,280 | 30,714 / 29,434 |
| >= 2 | 572,821 / 547,730 | 35,170 / 34,091 | 9,587 / 9,394 | 5,182 / 5,246 | 4,095 / 3,714 | 310 / 434 | 6,504 / 6,542 |
| >= 4 | 307,930 / 292,633 | 5,321 / 4,523 | 1,378 / 1,432 | 906 / 1,014 | 430 / 353 | 42 / 65 | 1,060 / 1,085 |
| >= 0.5 | 3,211,600 / 3,079,570 | 868,834 / 833,066 | 207,062 / 193,614 | 53,514 / 51,783 | 136,626 / 124,787 | 16,922 / 17,044 | 122,212 / 112,767 |

Split at >= 1: D rows (52) pass-60 21,658 -> 24,046 (+11%); C rows (87) 29,068 -> 24,854 (-14%); C cells 3,190,978 old vs 3,101,392 new (not like for like: the pick of top variants per row changes with the bars). Whole NY AM: pass-60 -3.6% at >= 1, -2.0% at >= 2, +3.9% at >= 4; both-mode -4.1% / +1.2% / +11.9%. As for Asia, population counts do not collapse on corrected bars. NOT produced: NY both-sided balanced top tables and a NY shifted-signal null ratio (no NY null rows exist in the redo; multi-hour run, not started).

## 8. KO packs for the best 3 new cells (item 5)
Selection rule: among the 7 cells positive in all five periods AND both worst quarters on the exact engine (RDO 4, 5, 6, 15, 18, 21, 25), drop those that already have a pack (RDO4 = BOTH8 = KO_PACK_4, RDO5 = BOTH10 = KO_PACK_7, RDO21 = BOTH19 = KO_PACK_5; none of BOTH25 / 7 / 13 is itself in the list) and rank the rest by exact 42-month return/maxDD: RDO15 9.5, RDO6 8.6, RDO18 7.5 (next: RDO25 vsess_30 vote 3-of-5, 6.7, not packed).

| pack | cell | bars | trigger | filter set | bracket | exact P0 / P1 / P2 / P3 / P4 net $ | Q23 / Q25 | 42m net / DD |
|---|---|---|---|---|---|---|---|---|
| KO_PACK_9 | RDO15 vol_500 | 500 x s_vol-contract volume bars (corrected scale) | barnative_avwap break {anchor day, k 1.0} both WITH | B_supertrend & B_adx_di + vwap + ema200 | e_t120_s30_T0_cd5 | 33,063 / 22,602 / 8,163 / 11,476 / 12,365 | +749 / +365 | 95,976 / 10,114 |
| KO_PACK_10 | RDO6 wrenko_10 | wicked Renko, brick = max(2, round(10 x s_rng)) ticks (corrected scale) | levels_vwap_bands break_native {n 2, k 0.25} both WITH | vwap + ema200 + dlt + B_supertrend | e_t60_s60_T0_cd5 | 35,528 / 20,692 / 16,989 / 18,404 / 11,912 | +6,881 / +11,383 | 122,337 / 14,243 |
| KO_PACK_11 | RDO18 vol_2600 | 2600 x s_vol-contract volume bars (corrected scale) | levels_vwap break {n 2, k 0.5} both WITH | bare | e_t40_s15_T0_cd5 | 11,988 / 14,368 / 7,338 / 5,850 / 10,604 | +397 / +2,451 | 49,354 / 6,600 |

Each pack has the KO_PACK_4 format: status + weak spots, exact-vs-tape period table, definitions, bar row, trigger, filters, tape-blocked signal rule and bracket (shared text), then VECTORS (code/ex_rdo2/ko_pack4v.py = ko_pack.py on the corrected rows: counts, last 30 PASS and 30 BLOCKED signals with every filter state, 60-bar vector) and the EX-RDO2 code-level appendix (code/ex_rdo2/ko_pack4.py: verbatim module source for trigger, helper functions, filter states, bar builder, scale table with the observed bar sizes on 3 recent dates, session / cooldown code, extended 60-bar vector). Checks that passed in the generator: own recompute of the trigger equal to the module output (assert), PSAR / Supertrend numba copies equal to ind.* (assert), Supertrend warm-up convergence from K = 100 bars, bar sizes on 2026-11-11..13 equal the thresholds computed from the corrected scale table (vol_500: 603 / 584 / 571 contracts; vol_2600: 3,131 / 3,034 / 2,967; wrenko_10 brick 33 / 33 / 34 ticks). Run on server D at nice 19 (all three in under 2 minutes); nothing written outside new files.
* Counts (Asia eligible signal bars / pass the mask / tape trades): RDO15 6,996 / 2,710 / 1,094; RDO6 19,183 / 7,113 / 1,741; RDO18 3,090 / 3,090 / 1,453.
* Caveats specific to the packs: (1) core.prep (triggers_b) takes the contract id for the roll back-adjustment from the STORED row of the same name matched on (sess_id, bidx) when the frame has no iid; the corrected rows carry none, so on rebuilt dates the roll adjustment of the avwap trigger (KO_PACK_9) comes from the stored row's iid at the same (sess_id, bidx) - this is how the tape and the exact events were produced, a port on continuous contracts does not need it; (2) the wrenko VWAP lines of KO_PACK_10 and the vwap lines of KO_PACK_11 come from the 1-minute line store, not from the bars; (3) RDO6 is the sibling of BOTH25 / KO_PACK_1 (same row and trigger), so the two are not independent candidates.

## 9. Caveats
* Exact sets run 2023-04..2026-10 with 2025-11 absent in all 30 sets (and in the live rows, which are zeroed for that month in every series here); P0 therefore ends 2026-10-30 and P1 starts 2025-11-13 with the November hole. Tape sides of T3 use the same months.
* The 30 cells are a selected population (EX_REDO pass-60 on P0..P2 + balance + top-30 by P0 R/DD): P0, P1, P2, L3M, L6M and fold B are in-sample for the pick; P3, P4, fold A before 2025-05 and the 2023 / early-2025 quarters are the untouched part. The 'positive in five periods' count is therefore not an out-of-sample hit rate.
* Replacement / add numbers combine 1-lot exact series linearly on a daily grid (exit time, Asia trading day); baskets likewise (no cross-book engine interaction, as in EX_STACK Addendum 8). The live rows are the true v47 Asia row (TL3_DX_AS_LATE_off MF1 / MF2 / MF3; checked equal to the REG Asia series) and the v47 non-FT joint (repl.REG).
* Basket null and random controls use TAPE series of the same cells (the exact per-trade lists of the shifted cells do not exist); the random pool is non-pass-60 cells (weak by construction); null resolution 1/21.
* Cell identity with the old BOTH list is by (row, base, filter set, bracket); RDO5 differs from BOTH10 only in the base tag text ('native' in the name), same trigger, filter and bracket.
* mf_inject lot defect (AUD_LOTS.md) irrelevant: 1-lot sets. Box-1 writes: ~40 MB scratch copies of tape lists, 5 small CSVs, the scripts. No purchases, no execution-server access.
* Integrity after the 08:03Z unmount / 08:35Z-09:13Z outage (checked 13:30Z): all 30 RDO sets have 42 month dirs, 1,260 of 1,260 with DONE and non-empty readable trades.parquet and mlog.parquet; nothing mid-write, nothing re-queued, nothing deleted. Servers C and D stayed up; the NY AM bulk on C finished meanwhile.
