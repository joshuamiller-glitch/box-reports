# HF_EXACT_READS - exact-engine reads of EX-HF cells (book MF1, 1 lot, 43 months 2023-04..2026-10; each cell: trades / net pt per trade after the 0.242 pt fee / win rate)

The engine takes the tape-blocked signals of the stack at the bar close + 1 s, fixed stop/target bracket, bell exit, engine fills and exits. In-sample best-of-many cells; audit and walk-forward pending.

| set | stack (row / trigger / filters / bracket) | all | earlier 2023-04..2025-09 | later 2025-10.. | L6M | L3M |
|---|---|---|---|---|---|---|
| V2_pnf_7_1 | bands_donchian_INV__ema100+vr100_1.2+B_supertrend__e_t120_s120_T0_cd5__s0.parquet | 279 / 8.57 / 0.49 | 155 / 6.66 / 0.49 | 124 / 10.96 / 0.49 | 52 / 9.35 / 0.46 | 29 / 21.54 / 0.59 |
| V2_pnf_7_2 | structure_inside_WITH__ema500+vr100_1.2+B_supertrend__e_t120_s60_T0_cd5__s0.parquet | 374 / 8.40 / 0.50 | 194 / 8.27 / 0.52 | 180 / 8.54 / 0.48 | 91 / 12.28 / 0.48 | 40 / 20.00 / 0.55 |
| V2_pnf_7_3 | structure_inside_WITH__lb20+vr100_1.2+dlt+B_supertrend__e_t120_s120_T0_cd5__s0.parquet | 260 / 10.17 / 0.55 | 130 / 7.43 / 0.55 | 130 / 12.91 / 0.55 | 66 / 13.13 / 0.55 | 27 / 37.52 / 0.70 |
| V2_pnf_7_4 | sw_L7R15_WITH__vr800_1+dlt+B_supertrend__e_t120_s120_T0_cd5__s0.parquet | 287 / 7.48 / 0.52 | 135 / 7.93 / 0.55 | 152 / 7.08 / 0.49 | 73 / 8.97 / 0.52 | 42 / 14.69 / 0.57 |
| V2_time_m_240_5 | momentum_cci_WITH__bare__e_t120_s120_T0_cd5__s0.parquet | 85 / 15.13 / 0.60 | 53 / 9.62 / 0.60 | 32 / 24.26 / 0.59 | 17 / 23.74 / 0.59 | 8 / 16.51 / 0.50 |
| V2_time_m_240_6 | momentum_cci_WITH__bare__e_t120_s60_T0_cd5__s0.parquet | 85 / 17.62 / 0.60 | 53 / 11.47 / 0.60 | 32 / 27.80 / 0.59 | 17 / 28.23 / 0.59 | 8 / 24.35 / 0.50 |
| V2_time_m_240_7 | momentum_cci_WITH__vr100_1.5__e_t120_s15_T0_cd5__s0.parquet | 84 / 9.78 / 0.45 | 52 / 8.05 / 0.44 | 32 / 12.59 / 0.47 | 17 / 16.93 / 0.53 | 8 / 17.57 / 0.50 |
| V2_time_m_240_8 | momentum_cci_WITH__vr100_1.5__e_t120_s30_T0_cd5__s0.parquet | 84 / 13.04 / 0.52 | 52 / 9.99 / 0.56 | 32 / 18.00 / 0.47 | 17 / 26.11 / 0.53 | 8 / 18.29 / 0.38 |
| V2_vol_2600_9 | pullback_ema_WITH__ema500+dlt__e_t60_s60_T0_cd5__s0.parquet | 345 / 8.63 / 0.59 | 198 / 6.60 / 0.58 | 147 / 11.37 / 0.60 | 77 / 17.31 / 0.65 | 40 / 24.08 / 0.70 |
| V2_vol_2600_10 | pullback_ema_WITH__ema500+vr100_1.5+dlt__e_t120_s30_T0_cd5__s0.parquet | 311 / 5.87 / 0.50 | 182 / 6.51 / 0.55 | 129 / 4.96 / 0.44 | 70 / 5.91 / 0.44 | 36 / 10.04 / 0.44 |
| V2_vol_2600_11 | pullback_ema_WITH__ema500+vr800_1.5+dlt__e_t120_s60_T0_cd5__s0.parquet | 292 / 9.16 / 0.53 | 169 / 8.03 / 0.57 | 123 / 10.72 / 0.49 | 66 / 15.11 / 0.53 | 34 / 26.47 / 0.59 |
| V2_vol_2600_12 | pullback_ema_WITH__ema500+vr800_1.5+dlt__e_t60_s30_T0_cd5__s0.parquet | 305 / 7.51 / 0.50 | 173 / 7.73 / 0.55 | 132 / 7.21 / 0.43 | 69 / 10.39 / 0.46 | 35 / 9.74 / 0.46 |
| V2_G3090 | trend_hma_turn_INV__vwap+ema100+vr800_1.5+B_supertrend__a_t8_s30_cd5 | 1788 / 0.44 / 0.79 | 534 / -0.35 / 0.77 | 1254 / 0.77 / 0.81 | 815 / 0.81 / 0.81 | 357 / 0.98 / 0.82 |

EX-NT8 sets (TL3_HF_NT8_*): EMA_M market rv_12_7 8/40: 1,938 trades, net +0.44 (E +0.18, L +0.57, L6M +0.66, L3M +1.46); limit variants negative in the engine.
