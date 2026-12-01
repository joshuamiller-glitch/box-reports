# FORWARD_REGISTER_KNOCKOUTS v2 - paper register, top 50 pass-60 cells (EX-OOS, 2026-12-01; research only, no build change)

Source: KNOCKOUT_TOP100_ASIA.md v3 MAIN table (>= 1 trade/session; net > 0 in P0, P1, P2 and P1, P2 >= 60% of P0 net/session; ranked by P0 return/DD; best cell per cluster; identical trade streams removed). Selection window P0 = 2026-05-13..2026-11-13.
Start date: first Asia session after the data cap, 2026-11-14 (bars/prints beyond 2026-11-13 are not on disk in the research tape: the first untouched slice is read when they arrive; tape lists end 2026-11-13, exact runs end 2026-10-30).
Definition per cell: Asia ladder base file (bar row + trigger module with settings, WITH/INV, mode long/short/both), filter set (variant), bracket cell (family letter, target, stop, time exit, cooldown), 1 lot, entry first print >= signal ts + 1 s + measured slip, fee $4.84/trade. Recompute: add the row,base,variant,cell to a cells.csv and run hf_bulk2.py (server tape) or the exact sets TL3_HF_OOS<k> for the first 30 (ids in HF_OOS30_SETS.csv); net per trade since 2026-11-14.
Expected band (per 6 months per cell, exact, 1 lot, from the 30 exact sets): P0..P2 medians +$11k..+$17k and R/DD 2.3-3.3 are IN-SAMPLE; the honest band is the read-only periods: P4 median +$5.7k (26/30 positive) and P3 median -$0.4k (14/30 positive). Plan for -$8k..+$25k per 6 months per cell, about 0 to +3 pt/trade; LONG-only cells (20 of 30) should be expected to lose in a down regime (2023-08..10 and 2025-01..03: LONG cells -$43k / -$32k as a group, both-side cells +$11k / +$4k). Confirmation: >= +1 pt/trade after 100 trades and weekly DD within 1.5x the P0 DD; failure: net <= 0 after 100 trades.

| # | row | trigger | filter set | bracket | cluster | P0 n | P0 net $ | P0 DD $ | P0 R/DD | P1 net $ | P2 net $ | P3 net $ | P4 net $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tick_300 | LAD_bands_vwap_break_native_35136_both_WITH | ema500+vr800_1.3+B_psar | c_t8_s60_cd1 | 6 | 168 | 8,855 | 1,494 | 5.9 | 7,127 | 6,242 | 3,041 | 3,747 |
| 2 | rng_14 | LAD_structure_swing_bos_92491_long_WITH | lb100+vr800_1 | c_t12_s100_cd1 | 45 | 240 | 16,399 | 3,614 | 4.5 | 11,533 | 20,647 | -22,835 | 1,024 |
| 3 | vsess_50 | LAD_momentum_mvote_v4of5_76438_long_WITH | bare | e_t120_s15_T0_cd5 | 1 | 242 | 30,815 | 7,151 | 4.3 | 21,045 | 21,831 | 5,895 | 26,854 |
| 4 | renko_10 | LAD_pullback_ema_depth_native_25030_long_WITH | ema100+vr800_1+dlt+B_ma_ema | e_t120_s120_T60_cd5 | 1 | 201 | 27,723 | 6,434 | 4.3 | 24,329 | 18,077 | -4,683 | 5,726 |
| 5 | dchg_20 | LAD_momentum_cci_brk_native_54400_long_WITH | vwap+ema200+vr800_1+dlt+B_supertrend | c_t6_s40_cd1 | 1 | 250 | 8,817 | 2,103 | 4.2 | 6,302 | 6,243 | -7,682 | -1,144 |
| 6 | vsess_120 | LAD_tape_sizemix_small_fade_84033_long_WITH | vwap+vr800_1 | c_t12_s40_cd1 | 64 | 220 | 14,494 | 3,461 | 4.2 | 12,292 | 10,252 | -10,503 | 2,125 |
| 7 | vsess_200 | LAD_barnative_run_cont_28519_long_WITH | B_supertrend&B_macd+vwap+ema200 | e_t120_s30_T0_cd5 | 11 | 236 | 41,153 | 9,828 | 4.2 | 25,310 | 30,185 | -18,089 | 23,397 |
| 8 | kagi_20 | LAD_levels_fibr_dev_false_break_native_10586_long_WITH | vwap+lb20+B_macd | e_t120_s120_T60_cd5 | 1 | 281 | 50,203 | 12,027 | 4.2 | 32,813 | 32,584 | 11,004 | 9,021 |
| 9 | renko_10 | LAD_pullback_ema_depth_native_69571_long_WITH | ema100+vr800_1+dlt+B_ma_ema | e_t120_s120_T60_cd5 | 3 | 203 | 27,302 | 6,562 | 4.2 | 24,329 | 17,130 | -2,240 | 6,278 |
| 10 | tm15 | LAD_momentum_mvote_v4of5_native_2562_long_WITH | B_supertrend&B_macd | e_t120_s30_T0_cd5 | 34 | 247 | 31,897 | 7,941 | 4.0 | 30,371 | 23,631 | -343 | 13,837 |
| 11 | tm240 | LAD_bands_bollinger_walk_25825_both_WITH | B_psar&B_adx_di | e_t120_s30_T0_cd5 | 1 | 253 | 39,203 | 9,867 | 4.0 | 27,359 | 25,774 | 4,393 | 3,137 |
| 12 | kagi_14 | LAD_bands_bollinger_break_68980_long_WITH | lb100+vr800_1+B_macd | c_t12_s60_cd1 | 9 | 229 | 13,806 | 3,531 | 3.9 | 9,407 | 10,955 | -9,283 | 1,474 |
| 13 | kagi_20 | LAD_bands_atrchan_break_ext_native_90416_long_WITH | vwap+lb20+B_macd | e_t120_s30_T0_cd5 | 2 | 210 | 34,101 | 8,733 | 3.9 | 37,002 | 20,796 | 4,605 | 16,300 |
| 14 | tick_300 | LAD_bands_vwap_break_native_86192_both_WITH | B_ma_ema&B_psar+vwap+ema200+vr800_1.3+dlt | c_t12_s60_cd1 | 11 | 164 | 10,918 | 2,854 | 3.8 | 6,661 | 12,318 | 6,254 | 8,230 |
| 15 | rng_14 | LAD_tape_div_conf_follow_27246_long_WITH | ema500+lb100+vr800_1+dlt+B_hma_turn | c_t12_s100_cd1 | 28 | 344 | 16,308 | 4,313 | 3.8 | 23,902 | 11,055 | -6,483 | -373 |
| 16 | tm15 | LAD_structure_inside_outside_38633_long_WITH | vwap+ema200+lb20+vr100_1.2+B_heikin | e_t120_s15_T0_cd5 | 3 | 296 | 21,265 | 5,785 | 3.7 | 17,769 | 22,309 | 6,200 | 14,565 |
| 17 | time_s_5 | LAD_pullback_ema_count_native_53648_both_WITH | ema200+lb20+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 15 | 390 | 35,862 | 9,849 | 3.6 | 25,350 | 23,316 | 2,851 | 22,404 |
| 18 | vsess_80 | LAD_trend_libstack_ema_hold_86224_both_WITH | vr100_1.2+B_supertrend | e_t120_s30_T0_cd5 | 3 | 182 | 28,870 | 8,086 | 3.6 | 19,328 | 18,925 | 16,532 | 9,448 |
| 19 | dchg_10 | LAD_levels_stack_reject_96666_both_INV | ema500+vr800_1+B_supertrend | c_t12_s60_cd1 | 1 | 220 | 13,322 | 3,760 | 3.5 | 9,089 | 12,539 | 6,046 | 4,127 |
| 20 | pasl_10 | LAD_bands_envelope_break_sma_16099_both_WITH | ema200+lb20+vr1000_1.3+B_heikin | c_t12_s40_cd1 | 10 | 578 | 19,648 | 5,714 | 3.4 | 13,985 | 11,954 | 134 | 1,759 |
| 21 | vol_500 | LAD_momentum_rsi_mom_58935_both_WITH | vwap+vr800_1.3+dlt+B_macd | c_t4_s100_cd1 | 4 | 171 | 6,814 | 2,012 | 3.4 | 7,514 | 4,714 | -11,827 | 2,127 |
| 22 | vsess_120 | LAD_bands_atrchan_break_ext_native_13365_long_WITH | vwap+vr100_1.2+B_supertrend | e_t120_s30_T0_cd5 | 2 | 161 | 24,959 | 7,374 | 3.4 | 15,229 | 20,206 | -527 | 9,815 |
| 23 | vsess_120 | LAD_levels_opens_false_break_native_16517_long_WITH | bare | e_t120_s15_T0_cd5 | 4 | 216 | 23,207 | 6,886 | 3.4 | 16,649 | 20,053 | -10,289 | 7,303 |
| 24 | kagi_14 | LAD_bands_bollinger_break_native_13365_long_WITH | lb100+vr800_1+B_macd | c_t12_s60_cd1 | 12 | 227 | 12,537 | 3,729 | 3.4 | 9,648 | 9,723 | -2,995 | 616 |
| 25 | tm30 | LAD_bands_vwap_break_55586_both_WITH | ema100+vr800_1+B_macd | e_t120_s60_T0_cd5 | 9 | 280 | 38,440 | 11,646 | 3.3 | 35,715 | 30,299 | 4,232 | 31,240 |
| 26 | tm120 | LAD_manual_macd_sigcross_native_64413_long_WITH | vwap+vr800_1.5+dlt+B_supertrend | e_t120_s30_T0_cd5 | 9 | 278 | 29,183 | 8,901 | 3.3 | 20,969 | 18,127 | 932 | 23,286 |
| 27 | mrenko_14 | LAD_trend_libstack_ema_hold_18325_long_WITH | bare | e_t120_s30_T0_cd5 | 2 | 429 | 47,639 | 14,789 | 3.2 | 29,070 | 29,747 | -172 | 17,875 |
| 28 | dchg_10 | LAD_momentum_mvote_v4of5_native_76438_long_WITH | lb20+vr800_1+dlt | c_t12_s60_cd1 | 14 | 270 | 10,366 | 3,232 | 3.2 | 6,858 | 6,753 | 8,322 | -3,880 |
| 29 | swing_atr_0.1 | LAD_momentum_rsi_mom_native_47558_long_WITH | vwap+lb100+vr800_1+B_hma_turn | e_t120_s15_T0_cd5 | 5 | 242 | 28,962 | 9,051 | 3.2 | 26,430 | 20,101 | -1,448 | 34,106 |
| 30 | renko_10 | LAD_structure_libpattern_threebar_97866_both_WITH | ema200+vr800_1+B_macd | e_t40_s120_T0_cd5 | 12 | 333 | 33,511 | 10,737 | 3.1 | 28,429 | 21,815 | -5,961 | 1,400 |
| 31 | cusum_14 | LAD_momentum_cci_brk_55513_long_WITH | B_psar&B_adx_di+vwap+ema200 | e_t120_s30_T0_cd5 | 1 | 329 | 36,621 | 11,772 | 3.1 | 29,791 | 26,271 | -8,198 | 16,574 |
| 32 | tm15 | LAD_levels_book_walls_loose_break_25839_both_INV | vwap+ema200+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5 | 4 | 172 | 29,813 | 9,639 | 3.1 | 19,148 | 17,899 | 14,117 | 10,019 |
| 33 | drb_700 | LAD_bands_envelope_break_sma_57394_long_WITH | K2of3[supertrend;psar;adx_di] | e_t120_s30_T0_cd5 | 7 | 286 | 28,681 | 9,276 | 3.1 | 19,896 | 18,473 | 14,404 | 22,892 |
| 34 | dol_500 | LAD_momentum_roc_break_native_4043_both_WITH | bare | e_t40_s60_T0_cd5 | 7 | 435 | 23,728 | 7,861 | 3.0 | 15,348 | 21,562 | 9,812 | -4,756 |
| 35 | dib_400 | LAD_bands_bollinger_break_17265_long_WITH | vwap+ema500+lb100+vr800_1.3+dlt+B_supertrend | c_t12_s60_cd1 | 26 | 442 | 21,202 | 7,056 | 3.0 | 14,397 | 13,533 | -4,352 | 8,231 |
| 36 | rng_10 | LAD_tape_speed_follow_native_60694_long_WITH | lb100+B_heikin | e_t120_s60_T0_cd5 | 19 | 308 | 43,987 | 15,414 | 2.9 | 34,199 | 27,503 | 7,317 | 13,133 |
| 37 | kagi_14 | LAD_tape_div_conf_follow_30336_long_WITH | ema500+lb100+vr800_1+dlt+B_heikin | c_t12_s40_cd1 | 14 | 252 | 11,982 | 4,231 | 2.8 | 7,435 | 7,982 | -10,125 | 1,602 |
| 38 | renko_40 | LAD_levels_profile_nodes_break_55298_both_WITH | bare | e_t120_s15_T0_cd5 | 1 | 284 | 21,125 | 7,469 | 2.8 | 23,818 | 12,923 | 16,810 | 3,235 |
| 39 | cusum_28 | LAD_momentum_mvote_v3of5_native_65625_both_WITH | vwap+ema500+dlt+B_psar | c_t8_s150_cd1 | 8 | 409 | 19,505 | 6,915 | 2.8 | 17,764 | 12,043 | 7,804 | 2,094 |
| 40 | renko_10 | LAD_levels_gaps_break_native_1274_both_WITH | vwap+ema200+lb20+B_heikin | d_x25_T35_cd1 | 45 | 348 | 11,945 | 4,252 | 2.8 | 11,097 | 7,254 | 2,083 | 4,398 |
| 41 | vol_1100 | LAD_momentum_mvote_v3of5_76438_long_WITH | bare | e_t20_s60_T0_cd5 | 3 | 303 | 15,773 | 5,651 | 2.8 | 11,492 | 18,664 | -471 | 10,521 |
| 42 | vsess_600 | LAD_xmarket_rates_against_ZN_19780_long_WITH | ema200+vr1000_1.3 | e_t120_s30_T0_cd5 | 5 | 155 | 17,855 | 6,455 | 2.8 | 18,673 | 24,605 | 2,031 | 27,773 |
| 43 | time_m_5 | LAD_bands_vwap_break_native_30200_long_WITH | bare | e_t120_s30_T0_cd5 | 1 | 249 | 23,825 | 8,637 | 2.8 | 23,058 | 18,449 | -2,873 | 24,302 |
| 44 | tm120 | LAD_trend_libstack_ema_stack_154_long_WITH | bare | c_t6_s60_cd1 | 1 | 297 | 6,986 | 2,567 | 2.7 | 5,792 | 6,174 | -6,815 | -7,367 |
| 45 | tick_800 | LAD_tape_delta_follow_84473_both_WITH | bare | e_t60_s30_T0_cd5 | 4 | 394 | 21,798 | 8,054 | 2.7 | 19,698 | 14,217 | -14,351 | 13,739 |
| 46 | pnf_7 | LAD_levels_vwap_break_63797_long_WITH | ema200+vr100_1.2+B_supertrend | d_x25_T60_cd1 | 8 | 318 | 11,506 | 4,300 | 2.7 | 9,167 | 15,106 | -3,248 | 6,819 |
| 47 | renko_10 | LAD_structure_libpattern_threebar_97866_long_WITH | vwap+vr800_1+B_macd | e_t120_s60_T60_cd5 | 19 | 215 | 26,625 | 10,017 | 2.7 | 16,493 | 17,922 | -744 | 8,828 |
| 48 | rng_10 | LAD_structure_libpattern_engulf_57885_long_WITH | vwap+ema500+vr800_1+dlt | e_t60_s60_T0_cd5 | 36 | 391 | 32,049 | 12,111 | 2.6 | 26,296 | 20,480 | 5,349 | 10,122 |
| 49 | tm15 | LAD_tape_stoprun_fade_30336_long_WITH | vwap+vr100_1.2+dlt+B_adx_di | e_t60_s30_T0_cd5 | 23 | 584 | 25,960 | 9,856 | 2.6 | 15,793 | 18,586 | -8,609 | 10,807 |
| 50 | tick_800 | LAD_bands_atrchan_break_ext_259_long_WITH | bare | e_t120_s15_T0_cd5 | 2 | 250 | 20,092 | 7,687 | 2.6 | 16,047 | 23,589 | 5,713 | -4,408 |
