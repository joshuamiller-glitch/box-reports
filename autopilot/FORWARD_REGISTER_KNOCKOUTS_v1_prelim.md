# FORWARD_REGISTER_KNOCKOUTS - paper register of the current knock-outs (EX-OOS, 2026-11-30; research only, no build change)

Start date: first trading day after the data cap 2026-11-13 (tape lists end at the cap; no later days were on disk in the pool lists, so the first untouched slice is the first live-tape days after 2026-11-13). Population is the 11,546-cell pool sample, not the full ladder population; only 16 cells pass (net>0 in P0/P1/P2 with >=1 trade/session, P1 and P2 >=60% of P0 net $/session), so the register holds 16 not 50; the 44 thin cells (>=0.5/session) are listed second.
Definition per cell: cid = pool row | base__variant__bracket__s0 (row = bar row, base = trigger module + WITH/INV, variant = filter set, bracket = e/c/p cell). Recompute: hf_template/hf_bulk.py with a cells.csv row,base,variant,cell on the tape (corrected lists, fee 0.242 pt, 1 lot), then net per trade since 2026-11-14.
Expected net per trade band: the walk-forward says plan for roughly 0 to +1.5 pt/trade (P0 values +0.2..+1.4 pt with SE ~1.3-3.4 each; walk-forward keeps >=50% of net in about 48% of picks): treat anything >= +1 pt/trade after 100 trades as confirmation, <= 0 after 100 trades as failure.

## Main (>=1 trade/session)
1. uni_20_40 | trend_hma_turn_WITH | vwap+ema200+vr800_1.5+B_ma_ema | larger-target e_t60_s60_T0_cd5 | P0 +1.20 pt/trade over 866 trades, R/DD 0.7
2. gren_7_21 | momentum_stoch_INV | ema200+vr100_1.2+B_supertrend | larger-target e_t120_s30_T0_cd5 | P0 +1.25 pt/trade over 1060 trades, R/DD 0.7
3. uni_7_21 | sw_L10R20_INV | ema200+vr100_1.2 | half-at-target p_t5_s30_cd5 | P0 +1.42 pt/trade over 413 trades, R/DD 0.5
4. rv1m_5_3 | trend_macd_INV | vr800_1.3+B_ma_kama | half-at-target p_t5_s30_cd5 | P0 +0.84 pt/trade over 520 trades, R/DD 0.4
5. vsess_80 | trend_hma_turn_INV | vwap+B_ma_kama | larger-target e_t60_s60_T0_cd5 | P0 +0.61 pt/trade over 331 trades, R/DD 0.3
6. rv_25_3 | trend_heikin_WITH | vr800_1.5+B_supertrend | larger-target e_t120_s60_T0_cd5 | P0 +0.94 pt/trade over 512 trades, R/DD 0.3
7. lbk_10_4 | trend_hma_turn_INV | vwap+ema500+vr100_1.5+B_psar | wide c_t12_s60_cd1 | P0 +0.23 pt/trade over 768 trades, R/DD 0.3
8. gren_7_28 | sw_L3R8_WITH | vwap+ema200+vr800_1.3+B_supertrend | larger-target e_t40_s60_T0_cd5 | P0 +0.23 pt/trade over 1256 trades, R/DD 0.3
9. uni_10_30 | bands_donchian_WITH | ema500+vr800_1.5+dlt+B_ma_kama | larger-target e_t120_s30_T0_cd5 | P0 +0.42 pt/trade over 1085 trades, R/DD 0.3
10. rv1m_12_12 | momentum_cci_WITH | ema100+vr100_1.5+B_ma_kama | half-at-target p_t8_s22_cd5 | P0 +0.53 pt/trade over 461 trades, R/DD 0.3
11. uni_7_28 | sw_L5R10_WITH | ema100+vr800_1+B_adx_di | half-at-target p_t2_s30_cd5 | P0 +0.34 pt/trade over 509 trades, R/DD 0.2
12. gren_10_30 | bands_keltner_WITH | ema100+vr100_1.2+B_supertrend | larger-target e_t60_s120_T0_cd5 | P0 +0.75 pt/trade over 627 trades, R/DD 0.2
13. uni_40_120 | trend_heikin_WITH | vr800_1.3+dlt+B_psar | larger-target e_t40_s60_T0_cd5 | P0 +0.35 pt/trade over 654 trades, R/DD 0.2
14. cusum_28 | trend_hma_turn_INV | vwap+ema100+B_adx_di | half-at-target p_t3.75_s15_cd5 | P0 +0.17 pt/trade over 309 trades, R/DD 0.1
15. gren_5_10 | momentum_stoch_WITH | ema100+vr1000_1.3 | half-at-target p_t3.75_s30_cd5 | P0 +0.19 pt/trade over 565 trades, R/DD 0.1
16. lbk_20_2 | trend_ma_ema_WITH | vwap+ema200+vr800_1.5+B_psar | larger-target e_t120_s60_T0_cd5 | P0 +0.52 pt/trade over 513 trades, R/DD 0.1

## Thin (>=0.5 trade/session)
1. rv1m_12_15 | momentum_stoch_INV | vwap+ema100+vr1000_1.3+B_supertrend | half-at-target p_t5_s8_cd5 | P0 +0.72 pt/trade over 479 trades, R/DD 1.6
2. ha_time_m_10 | structure_orb_WITH | ema200+vr1000_1.3 | larger-target e_t120_s15_T0_cd5 | P0 +2.92 pt/trade over 99 trades, R/DD 1.1
3. rv1m_12_3 | momentum_stoch_INV | vwap+ema500+lb20+vr100_1.2+B_supertrend | half-at-target p_t5_s22_cd5 | P0 +1.49 pt/trade over 228 trades, R/DD 1.0
4. rv_12_3 | momentum_cci_INV | vwap+vr100_1.2+B_heikin | larger-target e_t40_s120_T0_cd5 | P0 +1.33 pt/trade over 405 trades, R/DD 0.7
5. uni_20_40 | trend_hma_turn_WITH | vwap+ema200+vr800_1.5+B_ma_ema | larger-target e_t60_s60_T0_cd5 | P0 +1.20 pt/trade over 866 trades, R/DD 0.7
6. gren_7_21 | momentum_stoch_INV | ema200+vr100_1.2+B_supertrend | larger-target e_t120_s30_T0_cd5 | P0 +1.25 pt/trade over 1060 trades, R/DD 0.7
7. rv1m_10_3 | trend_macd_INV | vwap+ema100+vr100_1.2+B_adx_di | half-at-target p_t3.75_s30_cd5 | P0 +1.32 pt/trade over 273 trades, R/DD 0.6
8. rv1m_10_19 | trend_heikin_WITH | ema500+vr800_1 | half-at-target p_t5_s15_cd5 | P0 +0.63 pt/trade over 346 trades, R/DD 0.6
9. ha_time_m_10 | bands_donchian_WITH | vwap+ema100+vr100_1.5 | larger-target e_t120_s60_T0_cd5 | P0 +2.74 pt/trade over 150 trades, R/DD 0.6
10. rv1m_12_18 | trend_psar_WITH | vwap+ema200+vr800_1.3+B_hma_turn | wide c_t6_s100_cd1 | P0 +0.63 pt/trade over 307 trades, R/DD 0.6
11. uni_7_21 | sw_L10R20_INV | ema200+vr100_1.2 | half-at-target p_t5_s30_cd5 | P0 +1.42 pt/trade over 413 trades, R/DD 0.5
12. gren_14_84 | sw_L5R10_WITH | ema500+lb20+B_psar | half-at-target p_t2_s30_cd5 | P0 +0.72 pt/trade over 380 trades, R/DD 0.5
13. rv1m_30_3 | momentum_stoch_INV | vwap+lb20+vr800_1.3+B_macd | larger-target e_t60_s120_T0_cd5 | P0 +1.89 pt/trade over 219 trades, R/DD 0.5
14. rv1m_5_3 | trend_macd_INV | vr800_1.3+B_ma_kama | half-at-target p_t5_s30_cd5 | P0 +0.84 pt/trade over 520 trades, R/DD 0.4
15. rv_10_19 | trend_psar_INV | vwap+ema100+lb20+vr100_1.5+B_supertrend | half-at-target p_t3.75_s30_cd5 | P0 +0.57 pt/trade over 382 trades, R/DD 0.4
16. rv1m_10_12 | momentum_stoch_INV | ema500+vr1000_1.3 | half-at-target p_t3.75_s30_cd5 | P0 +0.50 pt/trade over 364 trades, R/DD 0.4
17. rng_56 | momentum_roc_WITH | vwap+ema500+B_supertrend | half-at-target p_t3.75_s30_cd5 | P0 +1.23 pt/trade over 136 trades, R/DD 0.4
18. kagi_20 | momentum_cci_WITH | vwap+ema200+lb20+vr800_1+B_macd | half-at-target p_t8_s22_cd5 | P0 +0.85 pt/trade over 211 trades, R/DD 0.4
19. vsess_80 | trend_hma_turn_INV | vwap+B_ma_kama | larger-target e_t60_s60_T0_cd5 | P0 +0.61 pt/trade over 331 trades, R/DD 0.3
20. uni_30_60 | bands_vwap_WITH | ema100+vr100_1.5+B_adx_di | half-at-target p_t5_s30_cd5 | P0 +0.90 pt/trade over 217 trades, R/DD 0.3
21. rv1m_5_3 | momentum_cci_INV | ema200+B_hma_turn | larger-target e_t120_s30_T60_cd5 | P0 +1.11 pt/trade over 238 trades, R/DD 0.3
22. rv_25_3 | trend_heikin_WITH | vr800_1.5+B_supertrend | larger-target e_t120_s60_T0_cd5 | P0 +0.94 pt/trade over 512 trades, R/DD 0.3
23. lbk_10_4 | trend_hma_turn_INV | vwap+ema500+vr100_1.5+B_psar | wide c_t12_s60_cd1 | P0 +0.23 pt/trade over 768 trades, R/DD 0.3
24. gren_7_28 | sw_L3R8_WITH | vwap+ema200+vr800_1.3+B_supertrend | larger-target e_t40_s60_T0_cd5 | P0 +0.23 pt/trade over 1256 trades, R/DD 0.3
25. uni_10_30 | bands_donchian_WITH | ema500+vr800_1.5+dlt+B_ma_kama | larger-target e_t120_s30_T0_cd5 | P0 +0.42 pt/trade over 1085 trades, R/DD 0.3
26. rv1m_12_12 | momentum_cci_WITH | ema100+vr100_1.5+B_ma_kama | half-at-target p_t8_s22_cd5 | P0 +0.53 pt/trade over 461 trades, R/DD 0.3
27. ha_rng_40 | momentum_roc_INV | ema200+vr100_1.2 | wide c_t8_s100_cd1 | P0 +0.56 pt/trade over 180 trades, R/DD 0.2
28. vsess_120 | momentum_stoch_INV | lb100 | half-at-target p_t8_s30_cd5 | P0 +0.68 pt/trade over 165 trades, R/DD 0.2
29. uni_7_28 | sw_L5R10_WITH | ema100+vr800_1+B_adx_di | half-at-target p_t2_s30_cd5 | P0 +0.34 pt/trade over 509 trades, R/DD 0.2
30. rng_20 | sw_L7R15_INV | ema200+vr1000_1.3 | half-at-target p_t8_s30_cd5 | P0 +0.57 pt/trade over 162 trades, R/DD 0.2
31. gren_10_30 | bands_keltner_WITH | ema100+vr100_1.2+B_supertrend | larger-target e_t60_s120_T0_cd5 | P0 +0.75 pt/trade over 627 trades, R/DD 0.2
32. dol_500 | trend_psar_INV | vwap+ema500+vr100_1.5+B_macd | larger-target e_t40_s120_T60_cd5 | P0 +0.45 pt/trade over 218 trades, R/DD 0.2
33. uni_40_120 | trend_heikin_WITH | vr800_1.3+dlt+B_psar | larger-target e_t40_s60_T0_cd5 | P0 +0.35 pt/trade over 654 trades, R/DD 0.2
34. rv1m_20_15 | trend_heikin_WITH | vwap+vr100_1.5+B_hma_turn | larger-target e_t40_s15_T0_cd5 | P0 +0.28 pt/trade over 327 trades, R/DD 0.2
35. vib_10000 | trend_heikin_WITH | vwap+ema500+vr800_1.5+B_adx_di | larger-target e_t60_s60_T0_cd5 | P0 +0.52 pt/trade over 191 trades, R/DD 0.1
36. cusum_28 | trend_hma_turn_INV | vwap+ema100+B_adx_di | half-at-target p_t3.75_s15_cd5 | P0 +0.17 pt/trade over 309 trades, R/DD 0.1
37. gren_5_10 | momentum_stoch_WITH | ema100+vr1000_1.3 | half-at-target p_t3.75_s30_cd5 | P0 +0.19 pt/trade over 565 trades, R/DD 0.1
38. lbk_20_2 | trend_ma_ema_WITH | vwap+ema200+vr800_1.5+B_psar | larger-target e_t120_s60_T0_cd5 | P0 +0.52 pt/trade over 513 trades, R/DD 0.1
39. gren_40_160 | momentum_willr_INV | ema100+vr800_1.3+B_psar | half-at-target p_t8_s15_cd5 | P0 +0.13 pt/trade over 433 trades, R/DD 0.1
40. rv1m_12_10 | structure_breakout_WITH | vwap+ema100+vr1000_1.3+B_hma_turn | larger-target e_t60_s60_T0_cd5 | P0 +0.19 pt/trade over 433 trades, R/DD 0.1
41. gren_10_40 | sw_L5R10_INV | ema200+vr100_1.2+B_adx_di | half-at-target p_t2_s22_cd5 | P0 +0.19 pt/trade over 300 trades, R/DD 0.1
42. gren_7_28 | pullback_ema_INV | vwap+vr100_1.2+B_ma_kama | larger-target e_t120_s60_T0_cd5 | P0 +0.15 pt/trade over 488 trades, R/DD 0.0
43. rv_12_4 | sw_L10R20_WITH | vwap+ema500+lb100+dlt+B_supertrend | larger-target e_t20_s120_T60_cd5 | P0 +0.12 pt/trade over 431 trades, R/DD 0.0
44. uni_5_30 | trend_supertrend_INV | vr800_1+dlt+B_ma_kama | wide c_t12_s150_cd1 | P0 +0.04 pt/trade over 375 trades, R/DD 0.0
