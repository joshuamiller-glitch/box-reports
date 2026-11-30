# HF_WINRATE - Asia win-rate / 1:4-1:5 frontier (EX-HF; orders 1505Z + 1556Z merged; posted 16:1xZ, first Asia table, 389 bar rows done)

## ANSWER FIRST (Asia, TAPE estimator, measured fills, fee 0.242 pt, in-sample on both halves; brackets = the tight family a: targets 2/3.75/5/8 x stops 8/15/22/30, cooldown 5; the dedicated neg-R grid n (targets 2-10 x stops 3-6x target, 28 brackets) is running on C and D and will be merged here)
* HEADLINE: best at >= 10 trades/session: 79.4% win (later half; 77.2% earlier) at bracket 8/30 vs 79.2% needed to break even on its own fills: net +0.12 E / +0.07 L pt/trade, but L6M -0.17 and L3M -0.67 (lbk_5_2 line-break row, swing L7/R15 INVERSE + 2-of-3 agreement of Heikin/HMA-turn/KAMA + VWAP + vol regime) = break-even, not an edge. At >= 20/session: 79.0% vs 79.5% needed (net -0.14 E / -0.18 L, gren_5_40 HMA-turn INV + EMA500 + vol regime + ADX agree). At >= 40/session: 78.3% vs 79.4% (net -0.41). At >= 5/session: 81.4% vs 79.5% needed, net +0.73 E / +0.72 L (L6M +0.67, L3M +0.33; gren_30_90 HMA-turn INV + VWAP + EMA100 + vol + supertrend agree, bracket 8/30, 5.8 trades/session): the only clearly positive row and it is below the 10-per-session floor.
* NO stack gets near 85-90%: the win rate of the best stacks sits 0.5-3 points above their bare trigger (random-skip band +/-0.7-1.5 pt at these counts); at 3.75/15 break-even on measured fills is ~83% and the best >= 10/session stack reaches ~79%.
* Closest triggers at >= 10/session and bar types are in section 0 (trend flips INV: PSAR, HMA turn, Heikin, MA cross; momentum Williams %R / stochastic INV; swing L7/R15 INV with agreement stacks; bars: grid-renko (gren), RV 5-12 bodies, UniRenko, line-break rows, 5-10-point range-like bars). Time bars are far behind (time_m_1 needs 83.7% and wins 75.3%).
* Which conditions move win rate: section 3 (Heikin agreement, MA/HMA/PSAR agreement, slow vol regimes +0.2 to +0.5 pt; lookback-break and EMA500 -1.5 pt).
* NY AM, London, NY PM: NOT run yet (Asia first). The same passes take ~2.5 h per session on C+D; they start after the n (neg-R) merge below.
* Signal lists for EX-NT8: /mnt/l2/l2vast/_hf/nt8e/<row>/ on server C (68 stacks of the first frontier; the new frontier stacks are being added); unblocked signal dumps on request.
* Files: stats /mnt/l2/l2vast/_hf/stack2_a_win/<row>/<base>.npz (and stack2_n_win/ for the neg-R grid) on C and D: ST[variant, cell, 1, bucket(5), (n, sum_gross_pts, n_inst, wins)].


TAPE estimator, causal entry (first print >= known_ts + 1 s), MEASURED slip, fee 0.242 pt, Asia only, family a (target 2-8 x stop 8-30, cooldown 0/5/10 bars, cap 11/session), win = trade gross > 0 (target hit). Earlier half = 2023-04..2025-09 (E), later = 2025-10..2026-10 (L). IN-SAMPLE on both halves: a stack is selected on min(winE, winL). RANDOM-SKIP BAND: a stack with n trades whose bare trigger wins p0 gets p0 +/- 2 sqrt(p0(1-p0)/n) from skipping trades at random (analytic); z = (win - p0) / sqrt(p0(1-p0)/n).

Rows in this table: 389 bar rows, 17232 row x base files (partial: the win-rate pass is still running; ETA at the end). Bare triggers (all rows x bases): mean win rate E 0.747, L 0.752; best bare win rate L 1.000 (over brackets, cooldown variants).

## 0. HEADLINE (order 1556Z): how close does ANY trigger on ANY bar row get to break-even, by trades-per-session floor (Asia; neg-R shapes stop = 3-6 x target and targets 2-10 pt; measured fills; fee 0.242 pt). Best = highest min(net E, net L) per trade. need_wr = win rate that would make net 0 on these fills = win rate - net/(target+stop)

|   floor | row        | trigger            | stack                                         | bracket   |   tps |   winE |   winL |   need_winL |   bare_winL | bandL       |   netE |   netL |   netL6M |   netL3M |
|--------:|:-----------|:-------------------|:----------------------------------------------|:----------|------:|-------:|-------:|------------:|------------:|:------------|-------:|-------:|---------:|---------:|
|      40 | gren_7_42  | trend_psar_INV     | vr1000_1.3                                    | 8/30      | 42.17 |  0.771 |  0.783 |       0.794 |       0.782 | 0.774-0.789 | -0.414 | -0.412 |   -0.393 |   -0.402 |
|      20 | gren_5_40  | trend_hma_turn_INV | ema500+vr100_1.2+B_adx_di                     | 8/30      | 21.29 |  0.775 |  0.79  |       0.795 |       0.782 | 0.771-0.792 | -0.144 | -0.178 |   -0.436 |   -0.522 |
|      10 | lbk_5_2    | sw_L7R15_INV       | K2of3[heikin,hma_turn,ma_kama]+vwap+vr800_1.3 | 8/30      | 10.5  |  0.772 |  0.794 |       0.792 |       0.772 | 0.757-0.787 |  0.116 |  0.074 |   -0.172 |   -0.674 |
|       5 | gren_30_90 | trend_hma_turn_INV | vwap+ema100+vr800_1.5+B_supertrend            | 8/30      |  5.8  |  0.804 |  0.814 |       0.795 |       0.791 | 0.770-0.813 |  0.726 |  0.723 |    0.674 |    0.333 |

Closest TRIGGERS at >= 40 trades/session (best stack each; neg-R shapes):

| trg                   | row       | variant                           | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |   netL6M |   netL3M |
|:----------------------|:----------|:----------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|---------:|---------:|
| trend_psar(inv)       | gren_7_42 | vr1000_1.3                        | a_t8_s30_cd5 |   42.17 | 0.771 | 0.783 |     0.794 | -0.414 | -0.412 |   -0.393 |   -0.402 |
| trend_ma_kama         | rv_5_5    | ema500+vr100_1.2+dlt              | a_t8_s30_cd5 |   41.47 | 0.768 | 0.783 |     0.795 | -0.403 | -0.429 |   -0.494 |   -0.988 |
| momentum_willr(inv)   | gren_7_28 | ema500+vr1000_1.3+B_macd          | a_t8_s30_cd5 |   41.84 | 0.769 | 0.787 |     0.795 | -0.439 | -0.31  |   -0.368 |   -0.393 |
| momentum_stoch(inv)   | uni_7_30  | vr100_1.2+dlt+B_macd              | a_t8_s30_cd5 |   40.04 | 0.772 | 0.783 |     0.796 | -0.474 | -0.506 |   -0.492 |   -0.711 |
| trend_supertrend(inv) | lbk_20_1  | vwap                              | a_t8_s30_cd5 |   42.31 | 0.76  | 0.785 |     0.793 | -0.508 | -0.308 |   -0.461 |   -0.656 |
| trend_hma_turn(inv)   | uni_5_40  | B_heikin                          | a_t8_s30_cd5 |   46.06 | 0.767 | 0.781 |     0.795 | -0.518 | -0.503 |   -0.463 |   -0.317 |
| trend_psar            | uni_7_23  | ema500+dlt+B_hma_turn             | a_t8_s30_cd5 |   40.32 | 0.765 | 0.785 |     0.794 | -0.524 | -0.34  |   -0.341 |   -0.363 |
| trend_heikin          | rv_5_4    | ema500+vr800_1.3+dlt+B_supertrend | a_t8_s30_cd5 |   40.94 | 0.765 | 0.78  |     0.794 | -0.524 | -0.535 |   -0.611 |   -0.982 |
| trend_ma_ema(inv)     | lbk_10_2  | vwap+vr800_1.5+B_heikin           | a_t8_s30_cd5 |   42.95 | 0.759 | 0.786 |     0.794 | -0.538 | -0.283 |   -0.451 |   -0.594 |
| trend_macd            | uni_5_15  | ema500+vr1000_1.3+dlt+B_hma_turn  | a_t8_s30_cd5 |   44.25 | 0.765 | 0.781 |     0.795 | -0.543 | -0.529 |   -0.543 |   -0.676 |
Closest BAR TYPES at >= 40 trades/session:

| rt   | row       | base                 | variant              | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |
|:-----|:----------|:---------------------|:---------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|
| gren | gren_7_42 | trend_psar_INV       | vr1000_1.3           | a_t8_s30_cd5 |   42.17 | 0.771 | 0.783 |     0.794 | -0.414 | -0.412 |
| rv   | rv_5_5    | trend_ma_kama_WITH   | ema500+vr100_1.2+dlt | a_t8_s30_cd5 |   41.47 | 0.768 | 0.783 |     0.795 | -0.403 | -0.429 |
| uni  | uni_7_30  | momentum_stoch_INV   | vr100_1.2+dlt+B_macd | a_t8_s30_cd5 |   40.04 | 0.772 | 0.783 |     0.796 | -0.474 | -0.506 |
| lbk  | lbk_20_1  | trend_supertrend_INV | vwap                 | a_t8_s30_cd5 |   42.31 | 0.76  | 0.785 |     0.793 | -0.508 | -0.308 |
| time | time_m_1  | momentum_willr_WITH  | vr800_1.5            | a_t2_s8_cd5  |   40.33 | 0.755 | 0.753 |     0.837 | -0.8   | -0.84  |

Closest TRIGGERS at >= 20 trades/session (best stack each; neg-R shapes):

| trg                   | row       | variant                        | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |   netL6M |   netL3M |
|:----------------------|:----------|:-------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|---------:|---------:|
| trend_hma_turn(inv)   | gren_5_40 | ema500+vr100_1.2+B_adx_di      | a_t8_s30_cd5 |   21.29 | 0.775 | 0.79  |     0.795 | -0.144 | -0.178 |   -0.436 |   -0.522 |
| trend_heikin          | lbk_5_8   | ema200+vr800_1.3+dlt+B_ma_ema  | a_t8_s30_cd5 |   20.01 | 0.772 | 0.79  |     0.795 | -0.148 | -0.198 |   -0.041 |   -0.02  |
| momentum_willr        | rv_5_9    | ema500+vr100_1.2+dlt+B_ma_ema  | a_t8_s30_cd5 |   21.18 | 0.771 | 0.79  |     0.795 | -0.201 | -0.186 |    0.009 |   -0.523 |
| trend_ma_kama(inv)    | gren_5_40 | ema500+vr100_1.2+B_adx_di      | a_t8_s30_cd5 |   20.32 | 0.776 | 0.791 |     0.796 | -0.168 | -0.204 |   -0.43  |   -0.453 |
| sw_L10R20             | lbk_5_2   | B_adx_di&B_ma_kama+vwap        | a_t8_s30_cd5 |   20.14 | 0.769 | 0.788 |     0.793 | -0.15  | -0.212 |   -0.232 |   -0.11  |
| sw_L7R15              | lbk_5_2   | vwap+ema500+vr800_1.5+B_adx_di | a_t8_s30_cd5 |   20.26 | 0.765 | 0.787 |     0.793 | -0.158 | -0.23  |   -0.427 |   -0.373 |
| trend_ma_kama         | uni_7_56  | ema500+vr100_1.2+B_ma_ema      | a_t8_s30_cd5 |   21.1  | 0.773 | 0.788 |     0.795 | -0.147 | -0.235 |   -0.141 |   -0.209 |
| trend_heikin(inv)     | lbk_10_2  | vwap+vr800_1                   | a_t8_s30_cd5 |   25.36 | 0.766 | 0.786 |     0.793 | -0.23  | -0.245 |   -0.5   |   -0.473 |
| momentum_stoch        | rv_5_8    | ema500+vr100_1.2               | a_t8_s30_cd5 |   22.99 | 0.779 | 0.788 |     0.794 | -0.184 | -0.246 |   -0.384 |   -0.416 |
| trend_supertrend(inv) | lbk_20_1  | vwap+ema500+vr800_1.3          | a_t8_s30_cd5 |   26.85 | 0.762 | 0.788 |     0.793 | -0.257 | -0.181 |   -0.334 |   -0.851 |
Closest BAR TYPES at >= 20 trades/session:

| rt     | row       | base                | variant                       | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |
|:-------|:----------|:--------------------|:------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|
| gren   | gren_5_40 | trend_hma_turn_INV  | ema500+vr100_1.2+B_adx_di     | a_t8_s30_cd5 |   21.29 | 0.775 | 0.79  |     0.795 | -0.144 | -0.178 |
| lbk    | lbk_5_8   | trend_heikin_WITH   | ema200+vr800_1.3+dlt+B_ma_ema | a_t8_s30_cd5 |   20.01 | 0.772 | 0.79  |     0.795 | -0.148 | -0.198 |
| rv     | rv_5_9    | momentum_willr_WITH | ema500+vr100_1.2+dlt+B_ma_ema | a_t8_s30_cd5 |   21.18 | 0.771 | 0.79  |     0.795 | -0.201 | -0.186 |
| uni    | uni_7_56  | trend_ma_kama_WITH  | ema500+vr100_1.2+B_ma_ema     | a_t8_s30_cd5 |   21.1  | 0.773 | 0.788 |     0.795 | -0.147 | -0.235 |
| time   | time_m_1  | trend_heikin_WITH   | ema500+vr800_1.5              | a_t5_s30_cd5 |   20.8  | 0.823 | 0.85  |     0.861 | -0.391 | -0.395 |
| renko  | renko_10  | momentum_willr_INV  | B_ma_ema&B_heikin             | a_t8_s30_cd5 |   21.97 | 0.762 | 0.783 |     0.794 | -0.524 | -0.413 |
| trend  | trend_10  | momentum_willr_INV  | B_ma_ema&B_hma_turn           | a_t8_s30_cd5 |   21.13 | 0.76  | 0.783 |     0.794 | -0.6   | -0.409 |
| wrenko | wrenko_10 | momentum_willr_INV  | B_ma_ema&B_hma_turn           | a_t8_s30_cd5 |   21.14 | 0.76  | 0.783 |     0.794 | -0.602 | -0.399 |
| frenko | frenko_20 | momentum_willr_INV  | K4of8                         | a_t5_s30_cd5 |   21.15 | 0.827 | 0.846 |     0.862 | -0.646 | -0.568 |
| kagi   | kagi_14   | momentum_willr_INV  | vwap+vr100_1.2                | a_t5_s30_cd5 |   21.71 | 0.822 | 0.844 |     0.862 | -0.661 | -0.638 |

Closest TRIGGERS at >= 10 trades/session (best stack each; neg-R shapes):

| trg                 | row      | variant                                       | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |   netL6M |   netL3M |
|:--------------------|:---------|:----------------------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|---------:|---------:|
| sw_L7R15(inv)       | lbk_5_2  | K2of3[heikin,hma_turn,ma_kama]+vwap+vr800_1.3 | a_t8_s30_cd5 |   10.5  | 0.772 | 0.794 |     0.792 |  0.116 |  0.074 |   -0.172 |   -0.674 |
| trend_heikin(inv)   | lbk_10_2 | vwap+vr800_1+B_adx_di                         | a_t8_s30_cd5 |   10.04 | 0.776 | 0.793 |     0.79  |  0.073 |  0.078 |    0.009 |    0.176 |
| trend_ma_kama       | time_m_1 | vwap+ema200+vr100_1.5                         | a_t8_s30_cd5 |   11.18 | 0.758 | 0.795 |     0.791 |  0.055 |  0.14  |    0.246 |    0.239 |
| trend_ma_ema        | time_m_1 | vwap+ema500+vr800_1                           | a_t8_s30_cd5 |   10.42 | 0.756 | 0.79  |     0.786 |  0.051 |  0.158 |    0.38  |    0.332 |
| momentum_rsi(inv)   | lbk_5_8  | vr1000_1.3+B_adx_di                           | a_t8_s30_cd5 |   11.23 | 0.785 | 0.797 |     0.795 |  0.047 |  0.099 |    0.028 |   -0.13  |
| sw_L3R8(inv)        | lbk_10_4 | vwap+ema500+vr800_1.3                         | a_t8_s30_cd5 |   10.08 | 0.779 | 0.797 |     0.796 |  0.049 |  0.027 |   -0.161 |    0.308 |
| momentum_willr(inv) | cvdr_50  | vwap+ema500+vr100_1.5+B_psar                  | a_t8_s30_cd5 |   10.69 | 0.757 | 0.8   |     0.793 |  0.025 |  0.292 |    0.249 |    0.124 |
| sw_L5R10(inv)       | lbk_40_1 | vwap+ema500+B_heikin                          | a_t8_s30_cd5 |   10.32 | 0.766 | 0.793 |     0.793 |  0.125 | -0.009 |    0.108 |    0.095 |
| trend_psar(inv)     | lbk_5_8  | B_ma_ema&B_adx_di                             | a_t8_s30_cd5 |   12.75 | 0.785 | 0.794 |     0.795 |  0.07  | -0.015 |    0.299 |    0.189 |
| trend_macd          | time_m_1 | vwap+ema500+vr100_1.5                         | a_t8_s30_cd5 |   10.01 | 0.757 | 0.785 |     0.785 |  0.131 | -0.019 |    0.162 |    0.167 |
Closest BAR TYPES at >= 10 trades/session:

| rt     | row        | base               | variant                                       | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |
|:-------|:-----------|:-------------------|:----------------------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|
| lbk    | lbk_5_2    | sw_L7R15_INV       | K2of3[heikin,hma_turn,ma_kama]+vwap+vr800_1.3 | a_t8_s30_cd5 |   10.5  | 0.772 | 0.794 |     0.792 |  0.116 |  0.074 |
| time   | time_m_1   | trend_ma_kama_WITH | vwap+ema200+vr100_1.5                         | a_t8_s30_cd5 |   11.18 | 0.758 | 0.795 |     0.791 |  0.055 |  0.14  |
| cvdr   | cvdr_50    | momentum_willr_INV | vwap+ema500+vr100_1.5+B_psar                  | a_t8_s30_cd5 |   10.69 | 0.757 | 0.8   |     0.793 |  0.025 |  0.292 |
| rv     | rv_5_10    | momentum_rsi_INV   | ema500+vr800_1.5+B_adx_di                     | a_t8_s30_cd5 |   11.18 | 0.786 | 0.795 |     0.795 |  0.316 | -0     |
| mrenko | mrenko_14  | momentum_willr_INV | B_ma_ema&B_hma_turn+vwap+ema200               | a_t8_s30_cd5 |   10.89 | 0.763 | 0.794 |     0.793 | -0.005 |  0.013 |
| vsess  | vsess_200  | momentum_willr_INV | ema500+vr100_1.5+B_hma_turn                   | a_t8_s30_cd5 |   10.09 | 0.761 | 0.79  |     0.79  | -0.057 | -0.001 |
| uni    | uni_7_42   | momentum_cci_INV   | ema200+vr100_1.2+B_adx_di                     | a_t8_s30_cd5 |   10.3  | 0.782 | 0.794 |     0.794 | -0.071 | -0.016 |
| gren   | gren_14_56 | trend_macd_WITH    | vwap+ema500+vr100_1.5+dlt+B_ma_ema            | a_t8_s30_cd5 |   10.34 | 0.777 | 0.793 |     0.795 |  0.005 | -0.085 |
| kagi   | kagi_14    | momentum_cci_WITH  | B_heikin&B_hma_turn+vwap+ema200+vr800_1.3+dlt | a_t8_s30_cd5 |   10.6  | 0.765 | 0.794 |     0.796 | -0.119 | -0.096 |
| rng    | rng_28     | momentum_willr_INV | vwap+vr100_1.2+B_ma_kama                      | a_t8_s30_cd5 |   10.06 | 0.762 | 0.793 |     0.791 | -0.161 |  0.1   |

Closest TRIGGERS at >= 5 trades/session (best stack each; neg-R shapes):

| trg                 | row        | variant                                | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |   netL6M |   netL3M |
|:--------------------|:-----------|:---------------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|---------:|---------:|
| trend_hma_turn(inv) | gren_30_90 | vwap+ema100+vr800_1.5+B_supertrend     | a_t8_s30_cd5 |    5.8  | 0.804 | 0.814 |     0.795 |  0.726 |  0.723 |    0.674 |    0.333 |
| momentum_willr(inv) | cvdr_50    | ema500+vr1000_1.3+B_ma_kama            | a_t8_s30_cd5 |    5.95 | 0.76  | 0.81  |     0.79  |  0.551 |  0.782 |    0.579 |   -0.069 |
| trend_hma_turn      | time_m_3   | vwap+ema200+vr800_1.5+dlt              | a_t8_s30_cd5 |    5.09 | 0.754 | 0.802 |     0.786 |  0.547 |  0.611 |    0.819 |    0.406 |
| trend_psar(inv)     | lbk_5_8    | vr800_1.5+dlt+B_hma_turn               | a_t8_s30_cd5 |    5.43 | 0.789 | 0.808 |     0.794 |  0.545 |  0.542 |    0.478 |   -0.229 |
| momentum_cci        | rv_20_10   | vr800_1.5+dlt+B_psar                   | a_t8_s30_cd5 |    5.02 | 0.792 | 0.817 |     0.796 |  0.525 |  0.825 |    1.487 |    1.033 |
| trend_macd(inv)     | cvdr_50    | vwap+ema500+vr100_1.2+B_supertrend     | a_t8_s30_cd5 |    5.11 | 0.753 | 0.799 |     0.786 |  0.517 |  0.505 |    0.394 |   -0.219 |
| pullback_ema        | uni_10_60  | vwap+ema200+vr100_1.5+dlt+B_supertrend | a_t8_s30_cd5 |    5.05 | 0.793 | 0.808 |     0.796 |  0.828 |  0.465 |    0.287 |   -1.082 |
| momentum_roc        | rv_15_9    | ema100+vr800_1.5+dlt+B_heikin          | a_t8_s30_cd5 |    5.05 | 0.779 | 0.807 |     0.795 |  0.482 |  0.462 |    0.426 |   -0.22  |
| bands_donchian      | rv_20_9    | vr800_1.3+B_heikin                     | a_t8_s30_cd5 |    5.04 | 0.809 | 0.807 |     0.795 |  0.828 |  0.442 |    0.987 |    0.422 |
| sw_L7R15            | rv_12_7    | vwap+ema100+vr800_1.3+dlt+B_supertrend | a_t8_s30_cd5 |    5.29 | 0.793 | 0.803 |     0.792 |  0.486 |  0.431 |    0.579 |    0.427 |
Closest BAR TYPES at >= 5 trades/session:

| rt    | row        | base                | variant                                                   | cell         |   tps_L |   wrE |   wrL |   need_wr |   netE |   netL |
|:------|:-----------|:--------------------|:----------------------------------------------------------|:-------------|--------:|------:|------:|----------:|-------:|-------:|
| gren  | gren_30_90 | trend_hma_turn_INV  | vwap+ema100+vr800_1.5+B_supertrend                        | a_t8_s30_cd5 |    5.8  | 0.804 | 0.814 |     0.795 |  0.726 |  0.723 |
| cvdr  | cvdr_50    | momentum_willr_INV  | ema500+vr1000_1.3+B_ma_kama                               | a_t8_s30_cd5 |    5.95 | 0.76  | 0.81  |     0.79  |  0.551 |  0.782 |
| time  | time_m_3   | trend_hma_turn_WITH | vwap+ema200+vr800_1.5+dlt                                 | a_t8_s30_cd5 |    5.09 | 0.754 | 0.802 |     0.786 |  0.547 |  0.611 |
| lbk   | lbk_5_8    | trend_psar_INV      | vr800_1.5+dlt+B_hma_turn                                  | a_t8_s30_cd5 |    5.43 | 0.789 | 0.808 |     0.794 |  0.545 |  0.542 |
| rv    | rv_30_3    | trend_hma_turn_INV  | K3of5[psar,adx_di,heikin,hma_turn,ma_kama]+vwap+vr800_1.3 | a_t8_s30_cd5 |    5.17 | 0.815 | 0.807 |     0.793 |  0.923 |  0.53  |
| uni   | uni_10_60  | pullback_ema_WITH   | vwap+ema200+vr100_1.5+dlt+B_supertrend                    | a_t8_s30_cd5 |    5.05 | 0.793 | 0.808 |     0.796 |  0.828 |  0.465 |
| kagi  | kagi_14    | sw_L7R15_WITH       | ema500+lb20+vr800_1.3+B_heikin                            | a_t8_s30_cd5 |    5    | 0.767 | 0.804 |     0.793 |  0.528 |  0.425 |
| vol   | vol_500    | momentum_cci_WITH   | vwap+ema100+vr100_1.5+B_psar                              | a_t8_s30_cd5 |    5.3  | 0.762 | 0.8   |     0.791 |  0.367 |  0.356 |
| trend | trend_10   | trend_macd_INV      | vwap+ema500+vr1000_1.3+B_adx_di                           | a_t8_s30_cd5 |    5.9  | 0.783 | 0.801 |     0.791 |  0.34  |  0.362 |
| vsess | vsess_200  | trend_psar_WITH     | vwap+ema500+vr100_1.2+B_ma_ema                            | a_t8_s30_cd5 |    5.17 | 0.751 | 0.803 |     0.795 |  0.357 |  0.297 |

## 1. FRONTIER by trades-per-session floor (later half), Asia

|   floor | kind                         | row       |   wrE |   wrL |   bareL | bandL       |   netE |   netL |   netL6M |   netL3M |   tps |    nL |
|--------:|:-----------------------------|:----------|------:|------:|--------:|:------------|-------:|-------:|---------:|---------:|------:|------:|
|      40 | best win rate (any)          | rv_5_18   | 0.921 | 0.923 |   0.921 | 0.916-0.926 | -0.688 | -0.693 |   -0.764 |   -0.582 | 40.04 | 11491 |
|      40 | best with z>2 in BOTH halves | gren_5_20 | 0.919 | 0.922 |   0.916 | 0.911-0.921 | -0.674 | -0.724 |   -0.871 |   -0.84  | 40.67 | 11672 |
|      20 | best win rate (any)          | lbk_10_4  | 0.927 | 0.925 |   0.923 | 0.916-0.930 | -0.362 | -0.61  |   -0.815 |   -0.997 | 20.02 |  5687 |
|      20 | best with z>2 in BOTH halves | uni_7_56  | 0.922 | 0.922 |   0.913 | 0.906-0.920 | -0.493 | -0.756 |   -0.803 |   -0.844 | 21.91 |  6267 |
|      10 | best win rate (any)          | lbk_10_4  | 0.934 | 0.934 |   0.925 | 0.915-0.934 | -0.126 | -0.302 |   -0.563 |   -0.836 | 11.44 |  3180 |
|      10 | best with z>2 in BOTH halves | lbk_10_4  | 0.933 | 0.932 |   0.921 | 0.911-0.930 | -0.179 | -0.368 |   -0.636 |   -0.834 | 12.19 |  3389 |
|       5 | best win rate (any)          | rv_30_3   | 0.939 | 0.94  |   0.929 | 0.915-0.944 | -0.14  | -0.162 |   -0.174 |   -0.438 |  5.02 |  1239 |
|       5 | best with z>2 in BOTH halves | lbk_3_8   | 0.942 | 0.939 |   0.917 | 0.900-0.933 | -0.017 | -0.193 |   -0.228 |   -0.013 |  5.21 |  1094 |

## 1b. PER BRACKET (cooldown 5): the template bracket 3.75/15 and its neighbours, best stack per floor by min(win E, win L); break-even win rate is about (stop + 0.6)/(target + stop) on measured fills (3.75/15: ~82%); a win rate is only worth something above break-even

|   target |   stop |   floor |   breakeven |   bare_winL |   best_winE |   best_winL |    z_E |   z_L |   tps |   netE |   netL | any_z2_both   |
|---------:|-------:|--------:|------------:|------------:|------------:|------------:|-------:|------:|------:|-------:|-------:|:--------------|
|     2    |      8 |      40 |       0.86  |       0.747 |       0.76  |       0.76  | -0.31  | 3.302 | 43.95 | -0.753 | -0.803 | True          |
|     2    |      8 |      20 |       0.86  |       0.747 |       0.769 |       0.766 |  0.829 | 3.589 | 23.45 | -0.656 | -0.727 | True          |
|     2    |      8 |      10 |       0.86  |       0.757 |       0.772 |       0.773 |  1.565 | 2.006 | 10.17 | -0.646 | -0.63  | True          |
|     2    |      8 |       5 |       0.86  |       0.764 |       0.789 |       0.787 |  1.252 | 1.896 |  5.37 | -0.474 | -0.499 | True          |
|     2    |     15 |      40 |       0.918 |       0.851 |       0.857 |       0.855 |  0.819 | 1.266 | 46.43 | -0.682 | -0.767 | True          |
|     2    |     15 |      20 |       0.918 |       0.858 |       0.865 |       0.862 |  1.316 | 0.804 | 20.49 | -0.56  | -0.658 | True          |
|     2    |     15 |      10 |       0.918 |       0.858 |       0.871 |       0.87  |  1.809 | 2.078 | 12.05 | -0.446 | -0.501 | True          |
|     2    |     15 |       5 |       0.918 |       0.849 |       0.888 |       0.88  |  2.225 | 2.952 |  5.41 | -0.123 | -0.356 | True          |
|     2    |     22 |      40 |       0.942 |       0.895 |       0.896 |       0.896 |  0.417 | 0.421 | 40    | -0.703 | -0.769 | True          |
|     2    |     22 |      20 |       0.942 |       0.899 |       0.905 |       0.903 |  1.242 | 0.903 | 20.29 | -0.426 | -0.599 | True          |
|     2    |     22 |      10 |       0.942 |       0.899 |       0.912 |       0.912 |  1.884 | 2.36  | 11.99 | -0.265 | -0.381 | True          |
|     2    |     22 |       5 |       0.942 |       0.899 |       0.923 |       0.919 |  1.672 | 2.364 |  5.28 | -0.103 | -0.234 | True          |
|     2    |     30 |      40 |       0.956 |       0.916 |       0.919 |       0.922 |  2.271 | 2.225 | 40.67 | -0.674 | -0.724 | True          |
|     2    |     30 |      20 |       0.956 |       0.923 |       0.927 |       0.925 |  1.151 | 0.681 | 20.02 | -0.362 | -0.61  | True          |
|     2    |     30 |      10 |       0.956 |       0.923 |       0.933 |       0.934 |  1.853 | 2.408 | 11.91 | -0.165 | -0.328 | True          |
|     2    |     30 |       5 |       0.956 |       0.924 |       0.939 |       0.938 |  1.542 | 1.979 |  5.4  | -0.194 | -0.204 | True          |
|     3.75 |      8 |      40 |       0.732 |       0.651 |       0.66  |       0.661 |  1.005 | 2.311 | 41.59 | -0.717 | -0.749 | True          |
|     3.75 |      8 |      20 |       0.732 |       0.647 |       0.665 |       0.665 |  2.57  | 2.989 | 22.79 | -0.659 | -0.731 | True          |
|     3.75 |      8 |      10 |       0.732 |       0.659 |       0.673 |       0.678 |  1.836 | 1.981 | 10.12 | -0.576 | -0.632 | True          |
|     3.75 |      8 |       5 |       0.732 |       0.649 |       0.694 |       0.687 |  1.985 | 2.693 |  5.18 | -0.349 | -0.37  | True          |
|     3.75 |     15 |      40 |       0.832 |       0.776 |       0.783 |       0.781 |  1.955 | 1.545 | 52.61 | -0.609 | -0.683 | True          |
|     3.75 |     15 |      20 |       0.832 |       0.775 |       0.793 |       0.788 |  1.995 | 2.463 | 23.16 | -0.446 | -0.591 | True          |
|     3.75 |     15 |      10 |       0.832 |       0.79  |       0.793 |       0.793 |  0.992 | 0.397 | 10.46 | -0.496 | -0.485 | True          |
|     3.75 |     15 |       5 |       0.832 |       0.775 |       0.806 |       0.808 |  1.83  | 2.872 |  5.63 | -0.263 | -0.201 | True          |
|     3.75 |     22 |      40 |       0.878 |       0.836 |       0.837 |       0.837 |  0.058 | 0.083 | 45.74 | -0.681 | -0.746 | True          |
|     3.75 |     22 |      20 |       0.878 |       0.836 |       0.842 |       0.846 |  1.872 | 2.17  | 22.95 | -0.485 | -0.529 | True          |
|     3.75 |     22 |      10 |       0.878 |       0.836 |       0.848 |       0.855 |  1.182 | 2.669 | 10.85 | -0.25  | -0.269 | True          |
|     3.75 |     22 |       5 |       0.878 |       0.838 |       0.862 |       0.862 |  1.169 | 2.202 |  5.22 | -0.013 | -0.09  | True          |
|     3.75 |     30 |      40 |       0.907 |       0.867 |       0.872 |       0.873 |  3.943 | 1.975 | 43.97 | -0.444 | -0.816 | True          |
|     3.75 |     30 |      20 |       0.907 |       0.867 |       0.877 |       0.877 |  2.91  | 2.322 | 22.46 | -0.297 | -0.668 | True          |
|     3.75 |     30 |      10 |       0.907 |       0.874 |       0.885 |       0.885 |  0.609 | 1.657 | 10.23 | -0.164 | -0.327 | True          |
|     3.75 |     30 |       5 |       0.907 |       0.877 |       0.901 |       0.897 |  2.542 | 2.133 |  5.33 |  0.293 |  0.084 | True          |
|     5    |      8 |      40 |       0.662 |       0.593 |       0.604 |       0.602 |  1.909 | 2.015 | 40.51 | -0.654 | -0.742 | True          |
|     5    |      8 |      20 |       0.662 |       0.593 |       0.608 |       0.607 |  1.81  | 2.309 | 21.7  | -0.596 | -0.654 | True          |
|     5    |      8 |      10 |       0.662 |       0.606 |       0.618 |       0.619 |  2.078 | 1.498 | 11.09 | -0.52  | -0.587 | True          |
|     5    |      8 |       5 |       0.662 |       0.61  |       0.633 |       0.628 |  1.546 | 1.281 |  5.27 | -0.259 | -0.344 | True          |
|     5    |     15 |      40 |       0.78  |       0.729 |       0.735 |       0.735 |  0.501 | 1.589 | 40.32 | -0.609 | -0.692 | True          |
|     5    |     15 |      20 |       0.78  |       0.721 |       0.744 |       0.742 |  1.949 | 3.442 | 20.28 | -0.37  | -0.58  | True          |
|     5    |     15 |      10 |       0.78  |       0.737 |       0.755 |       0.751 |  0.775 | 1.678 | 10.47 | -0.284 | -0.403 | True          |
|     5    |     15 |       5 |       0.78  |       0.738 |       0.767 |       0.768 |  1.728 | 2.349 |  5.33 |  0.025 | -0.062 | True          |
|     5    |     22 |      40 |       0.837 |       0.795 |       0.799 |       0.802 |  1.714 | 1.85  | 40.61 | -0.711 | -0.644 | True          |
|     5    |     22 |      20 |       0.837 |       0.79  |       0.803 |       0.806 |  2.588 | 3.256 | 24.25 | -0.364 | -0.548 | True          |
|     5    |     22 |      10 |       0.837 |       0.804 |       0.818 |       0.813 |  2.916 | 1.18  | 10.02 | -0.053 | -0.358 | True          |
|     5    |     22 |       5 |       0.837 |       0.795 |       0.825 |       0.825 |  2.307 | 2.641 |  5.41 |  0.129 | -0.054 | True          |
|     5    |     30 |      40 |       0.874 |       0.838 |       0.839 |       0.839 |  0.828 | 0.448 | 56.18 | -0.596 | -0.834 | True          |
|     5    |     30 |      20 |       0.874 |       0.831 |       0.846 |       0.846 |  4.077 | 3.128 | 20.54 | -0.112 | -0.574 | True          |
|     5    |     30 |      10 |       0.874 |       0.847 |       0.857 |       0.854 |  1.604 | 1.102 | 10.61 |  0.054 | -0.294 | True          |
|     5    |     30 |       5 |       0.874 |       0.838 |       0.866 |       0.866 |  2.505 | 2.695 |  5.32 |  0.452 |  0.129 | True          |
|     8    |      8 |      40 |       0.538 |       0.486 |       0.5   |       0.504 |  2.282 | 4.06  | 45.77 | -0.561 | -0.529 | True          |
|     8    |      8 |      20 |       0.538 |       0.491 |       0.508 |       0.508 |  3.487 | 2.859 | 24.49 | -0.486 | -0.501 | True          |
|     8    |      8 |      10 |       0.538 |       0.489 |       0.518 |       0.516 |  2.444 | 3.072 | 11.99 | -0.259 | -0.338 | True          |
|     8    |      8 |       5 |       0.538 |       0.512 |       0.529 |       0.544 |  2.122 | 2.273 |  5.68 | -0.232 |  0.128 | True          |
|     8    |     15 |      40 |       0.678 |       0.636 |       0.646 |       0.646 |  1.836 | 2.257 | 40.02 | -0.481 | -0.586 | True          |
|     8    |     15 |      20 |       0.678 |       0.631 |       0.654 |       0.655 |  2.952 | 4.104 | 22.5  | -0.247 | -0.385 | True          |
|     8    |     15 |      10 |       0.678 |       0.641 |       0.663 |       0.663 |  1.986 | 2.549 | 10.98 | -0.083 | -0.205 | True          |
|     8    |     15 |       5 |       0.678 |       0.66  |       0.678 |       0.679 |  1.412 | 1.388 |  5.13 |  0.126 |  0.158 | True          |
|     8    |     22 |      40 |       0.753 |       0.719 |       0.72  |       0.721 |  1.651 | 0.519 | 41.71 | -0.605 | -0.739 | True          |
|     8    |     22 |      20 |       0.753 |       0.725 |       0.729 |       0.729 |  2.325 | 0.725 | 22.74 | -0.286 | -0.462 | True          |
|     8    |     22 |      10 |       0.753 |       0.728 |       0.742 |       0.744 |  2.258 | 1.769 | 10.95 | -0.211 | -0.11  | True          |
|     8    |     22 |       5 |       0.753 |       0.729 |       0.756 |       0.754 |  2.658 | 2.117 |  5.61 |  0.592 |  0.296 | True          |
|     8    |     30 |      40 |       0.805 |       0.772 |       0.772 |       0.774 |  2.114 | 0.548 | 40.46 | -0.467 | -0.86  | True          |
|     8    |     30 |      20 |       0.805 |       0.78  |       0.782 |       0.784 |  2.199 | 0.839 | 21.94 | -0.084 | -0.365 | True          |
|     8    |     30 |      10 |       0.805 |       0.784 |       0.795 |       0.791 |  0.781 | 0.899 | 10.67 |  0.357 | -0.137 | True          |
|     8    |     30 |       5 |       0.805 |       0.789 |       0.817 |       0.807 |  2.147 | 1.508 |  5.04 |  0.934 |  0.519 | True          |

Template bracket 3.75/15, cooldown 5: the 20 best stacks by min(win E, win L) with >=10 trades per session (later half)

| row       | base                | variant                                    |   tps_L |   nE |   nL |   wrE |   wrL |   wrL6M |   wrL3M |   p0L |     zE |    zL |   netE |   netL |   netL6M |   netL3M |
|:----------|:--------------------|:-------------------------------------------|--------:|-----:|-----:|------:|------:|--------:|--------:|------:|-------:|------:|-------:|-------:|---------:|---------:|
| rv_12_6   | momentum_rsi_INV    | K3of5[psar,adx_di,heikin,hma_turn,ma_kama] |   10.46 | 1617 | 2855 | 0.793 | 0.793 |   0.791 |   0.8   | 0.79  |  0.992 | 0.397 | -0.496 | -0.485 |   -0.555 |   -0.373 |
| lbk_20_2  | sw_L7R15_INV        | vr800_1                                    |   10.84 | 1890 | 3045 | 0.794 | 0.792 |   0.78  |   0.777 | 0.781 |  1.162 | 1.442 | -0.361 | -0.487 |   -0.718 |   -0.763 |
| uni_20_40 | sw_L7R15_WITH       | ema100+vr800_1.3+B_macd                    |   10.48 | 1190 | 2736 | 0.797 | 0.792 |   0.793 |   0.784 | 0.781 |  1.106 | 1.301 | -0.418 | -0.545 |   -0.549 |   -0.707 |
| uni_20_40 | sw_L7R15_WITH       | ema100+B_macd                              |   10.48 | 1190 | 2736 | 0.797 | 0.792 |   0.793 |   0.784 | 0.781 |  1.106 | 1.301 | -0.418 | -0.545 |   -0.549 |   -0.707 |
| uni_7_42  | momentum_cci_INV    | ema200+vr100_1.5+B_adx_di                  |   11.98 | 1903 | 3258 | 0.791 | 0.793 |   0.781 |   0.776 | 0.773 |  2.932 | 2.681 | -0.477 | -0.496 |   -0.731 |   -0.825 |
| uni_7_42  | momentum_cci_INV    | ema200+vr800_1.5+B_adx_di                  |   11.97 | 1903 | 3255 | 0.791 | 0.793 |   0.781 |   0.776 | 0.773 |  2.932 | 2.695 | -0.477 | -0.494 |   -0.735 |   -0.829 |
| rv_5_14   | momentum_roc_INV    | ema200+vr1000_1.3                          |   10.01 | 1613 | 2802 | 0.799 | 0.791 |   0.79  |   0.778 | 0.781 |  1.315 | 1.307 | -0.334 | -0.532 |   -0.557 |   -0.775 |
| mrenko_14 | bands_bollinger_INV | vr100_1.5                                  |   10.4  | 3132 | 2984 | 0.792 | 0.791 |   0.784 |   0.789 | 0.79  |  0.023 | 0.213 | -0.568 | -0.508 |   -0.654 |   -0.525 |
| lbk_3_8   | momentum_roc_INV    | vr800_1+B_adx_di                           |   10.51 | 1743 | 2923 | 0.791 | 0.793 |   0.795 |   0.803 | 0.776 |  1.134 | 2.225 | -0.425 | -0.455 |   -0.419 |   -0.269 |
| rv_5_14   | momentum_roc_INV    | ema200+vr800_1.3                           |   10    | 1613 | 2801 | 0.8   | 0.791 |   0.79  |   0.779 | 0.781 |  1.375 | 1.297 | -0.322 | -0.533 |   -0.559 |   -0.758 |
| rv_5_12   | momentum_roc_INV    | vwap+ema200+vr800_1.5                      |   10.13 | 1234 | 2674 | 0.796 | 0.791 |   0.78  |   0.766 | 0.77  |  1.664 | 2.633 | -0.355 | -0.527 |   -0.729 |   -0.986 |
| mrenko_14 | bands_bollinger_INV | vr800_1.5                                  |   10.38 | 3122 | 2978 | 0.792 | 0.791 |   0.784 |   0.789 | 0.79  | -0.025 | 0.156 | -0.574 | -0.516 |   -0.657 |   -0.525 |
| rv_5_12   | momentum_roc_INV    | vwap+ema200                                |   10.21 | 1241 | 2695 | 0.796 | 0.791 |   0.781 |   0.766 | 0.77  |  1.697 | 2.616 | -0.349 | -0.536 |   -0.727 |   -0.987 |
| rv_12_6   | sw_L3R8_WITH        | vwap+ema100+dlt                            |   10.1  | 1327 | 2676 | 0.798 | 0.79  |   0.781 |   0.798 | 0.772 |  1.933 | 2.208 | -0.341 | -0.668 |   -0.917 |   -0.387 |
| rv_10_4   | momentum_roc_INV    | vr800_1+B_adx_di                           |   10.53 | 1598 | 2895 | 0.795 | 0.79  |   0.785 |   0.792 | 0.774 |  1.724 | 2.119 | -0.42  | -0.536 |   -0.631 |   -0.479 |
| rv_12_6   | sw_L3R8_WITH        | vwap+ema100+vr100_1.5+dlt                  |   10.09 | 1325 | 2675 | 0.798 | 0.79  |   0.781 |   0.798 | 0.772 |  1.905 | 2.198 | -0.347 | -0.669 |   -0.919 |   -0.387 |
| uni_7_28  | momentum_stoch_WITH | ema500+vr100_1.2+B_adx_di                  |   11.33 | 1700 | 3060 | 0.79  | 0.794 |   0.78  |   0.767 | 0.771 |  1.861 | 3     | -0.591 | -0.456 |   -0.746 |   -1.004 |
| lbk_5_8   | trend_psar_INV      | B_macd&B_ma_ema+vwap+vr800_1.3             |   10.84 | 2059 | 3045 | 0.795 | 0.79  |   0.783 |   0.787 | 0.771 |  2.607 | 2.467 | -0.315 | -0.559 |   -0.707 |   -0.637 |
| lbk_10_4  | sw_L3R8_INV         | ema500+vr800_1.3                           |   12.47 | 2193 | 3555 | 0.79  | 0.792 |   0.788 |   0.786 | 0.785 |  1.765 | 1.092 | -0.427 | -0.5   |   -0.606 |   -0.641 |
| rv_20_5   | trend_ma_ema_INV    | vr100_1.2                                  |   10.6  | 1868 | 3009 | 0.79  | 0.791 |   0.788 |   0.799 | 0.788 |  0.182 | 0.376 | -0.536 | -0.537 |   -0.605 |   -0.378 |

## 2. The 20 best stacks per floor, spelled out (ranked by min(win E, win L); z columns = distance from the same-count random-skip band)

### floor 40 trades per session

| row       | base                   | variant          | cell         |   tps_L |   nE |    nL |   wrE |   wrL |   wrL6M |   wrL3M |   p0E |   p0L |    zE |    zL |   netE |   netL |   netL6M |   netL3M |
|:----------|:-----------------------|:-----------------|:-------------|--------:|-----:|------:|------:|------:|--------:|--------:|------:|------:|------:|------:|-------:|-------:|---------:|---------:|
| rv_5_18   | bands_keltner_INV      | vr800_1.3        | a_t2_s30_cd0 |   40.04 | 6413 | 11491 | 0.921 | 0.923 |   0.921 |   0.926 | 0.92  | 0.921 | 0.364 | 0.808 | -0.688 | -0.693 |   -0.764 |   -0.582 |
| rv_5_18   | bands_keltner_INV      | vr1000_1.3       | a_t2_s30_cd0 |   40.03 | 6403 | 11489 | 0.921 | 0.923 |   0.921 |   0.926 | 0.92  | 0.921 | 0.327 | 0.768 | -0.692 | -0.697 |   -0.776 |   -0.59  |
| rv_5_18   | bands_keltner_INV      | vr800_1.5        | a_t2_s30_cd0 |   40.96 | 6653 | 11756 | 0.92  | 0.922 |   0.92  |   0.925 | 0.92  | 0.921 | 0.187 | 0.32  | -0.711 | -0.736 |   -0.81  |   -0.619 |
| rv_5_18   | bands_keltner_INV      | vr100_1.5        | a_t2_s30_cd0 |   41.22 | 6732 | 11829 | 0.92  | 0.922 |   0.919 |   0.925 | 0.92  | 0.921 | 0.066 | 0.277 | -0.728 | -0.741 |   -0.82  |   -0.629 |
| rv_5_18   | bands_keltner_INV      | bare             | a_t2_s30_cd0 |   41.47 | 6801 | 11903 | 0.92  | 0.921 |   0.919 |   0.924 | 0.92  | 0.921 | 0     | 0     | -0.738 | -0.765 |   -0.844 |   -0.661 |
| rv_5_17   | bands_keltner_INV      | vr800_1.3        | a_t2_s30_cd0 |   41.82 | 6743 | 12001 | 0.92  | 0.921 |   0.92  |   0.924 | 0.919 | 0.918 | 0.306 | 1     | -0.745 | -0.747 |   -0.791 |   -0.64  |
| rv_5_17   | bands_keltner_INV      | vr1000_1.3       | a_t2_s30_cd0 |   41.82 | 6733 | 12002 | 0.919 | 0.921 |   0.92  |   0.924 | 0.919 | 0.918 | 0.226 | 0.869 | -0.754 | -0.757 |   -0.801 |   -0.639 |
| rv_5_17   | bands_keltner_INV      | vr800_1.5        | a_t2_s30_cd0 |   42.62 | 6965 | 12233 | 0.919 | 0.919 |   0.919 |   0.924 | 0.919 | 0.918 | 0.129 | 0.36  | -0.771 | -0.801 |   -0.823 |   -0.651 |
| uni_7_30  | momentum_roc_INV       | vr800_1          | a_t2_s30_cd0 |   40.22 | 6696 | 11542 | 0.919 | 0.919 |   0.917 |   0.918 | 0.913 | 0.913 | 1.809 | 2.23  | -0.693 | -0.823 |   -0.899 |   -0.859 |
| rv_5_17   | bands_keltner_INV      | vr100_1.5        | a_t2_s30_cd0 |   42.85 | 7041 | 12298 | 0.919 | 0.919 |   0.918 |   0.923 | 0.919 | 0.918 | 0.093 | 0.205 | -0.778 | -0.815 |   -0.841 |   -0.661 |
| rv_5_20   | trend_heikin_INV       | vr800_1.5        | a_t2_s30_cd0 |   43.51 | 7468 | 12486 | 0.92  | 0.919 |   0.918 |   0.922 | 0.92  | 0.917 | 0.158 | 0.636 | -0.702 | -0.833 |   -0.88  |   -0.704 |
| gren_5_20 | sw_L5R10_INV           | ema500+vr800_1.5 | a_t2_s30_cd5 |   40.67 | 6802 | 11672 | 0.919 | 0.922 |   0.918 |   0.919 | 0.911 | 0.916 | 2.271 | 2.225 | -0.674 | -0.724 |   -0.871 |   -0.84  |
| rv_5_16   | bands_keltner_INV      | vr1000_1.3       | a_t2_s30_cd0 |   43.7  | 7005 | 12542 | 0.919 | 0.92  |   0.918 |   0.923 | 0.916 | 0.919 | 0.787 | 0.511 | -0.763 | -0.785 |   -0.857 |   -0.69  |
| gren_5_20 | sw_L5R10_INV           | ema500           | a_t2_s30_cd5 |   40.68 | 6805 | 11675 | 0.919 | 0.922 |   0.918 |   0.919 | 0.911 | 0.916 | 2.24  | 2.2   | -0.678 | -0.726 |   -0.875 |   -0.841 |
| gren_5_20 | sw_L5R10_INV           | ema500+vr100_1.5 | a_t2_s30_cd5 |   40.67 | 6804 | 11673 | 0.919 | 0.922 |   0.918 |   0.919 | 0.911 | 0.916 | 2.236 | 2.228 | -0.678 | -0.724 |   -0.871 |   -0.841 |
| uni_7_42  | momentum_stoch_WITH    | vr800_1          | a_t2_s30_cd5 |   41.89 | 6354 | 12021 | 0.919 | 0.918 |   0.917 |   0.922 | 0.916 | 0.917 | 0.905 | 0.633 | -0.776 | -0.841 |   -0.888 |   -0.733 |
| rv_5_6    | structure_breakout_INV | vr800_1          | a_t2_s30_cd0 |   46.38 | 7578 | 13312 | 0.918 | 0.92  |   0.917 |   0.92  | 0.915 | 0.917 | 1.193 | 1.205 | -0.805 | -0.795 |   -0.89  |   -0.774 |
| rv_5_16   | bands_keltner_INV      | vr800_1.3        | a_t2_s30_cd0 |   43.74 | 7013 | 12553 | 0.918 | 0.92  |   0.918 |   0.923 | 0.916 | 0.919 | 0.729 | 0.507 | -0.769 | -0.786 |   -0.859 |   -0.687 |
| rv_5_17   | bands_keltner_INV      | bare             | a_t2_s30_cd0 |   43.1  | 7113 | 12369 | 0.919 | 0.918 |   0.918 |   0.923 | 0.919 | 0.918 | 0     | 0     | -0.791 | -0.832 |   -0.857 |   -0.683 |
| rv_5_15   | momentum_cci_INV       | vr100_1.2        | a_t2_s30_cd5 |   40.42 | 6803 | 11600 | 0.918 | 0.921 |   0.919 |   0.922 | 0.918 | 0.919 | 0.231 | 0.635 | -0.727 | -0.75  |   -0.854 |   -0.717 |

### floor 20 trades per session

| row        | base                   | variant                 | cell          |   tps_L |   nE |   nL |   wrE |   wrL |   wrL6M |   wrL3M |   p0E |   p0L |    zE |    zL |   netE |   netL |   netL6M |   netL3M |
|:-----------|:-----------------------|:------------------------|:--------------|--------:|-----:|-----:|------:|------:|--------:|--------:|------:|------:|------:|------:|-------:|-------:|---------:|---------:|
| lbk_10_4   | sw_L5R10_INV           | vr1000_1.3              | a_t2_s30_cd5  |   20.02 | 3338 | 5687 | 0.927 | 0.925 |   0.92  |   0.914 | 0.922 | 0.923 | 1.151 | 0.681 | -0.362 | -0.61  |   -0.815 |   -0.997 |
| lbk_10_4   | sw_L5R10_INV           | vr800_1.3               | a_t2_s30_cd5  |   20.13 | 3358 | 5716 | 0.927 | 0.925 |   0.92  |   0.914 | 0.922 | 0.923 | 1.12  | 0.642 | -0.368 | -0.615 |   -0.813 |   -1.001 |
| lbk_10_4   | sw_L5R10_INV           | vr100_1.2               | a_t2_s30_cd0  |   20.58 | 3423 | 5844 | 0.925 | 0.925 |   0.92  |   0.918 | 0.92  | 0.921 | 0.976 | 1.26  | -0.447 | -0.594 |   -0.776 |   -0.857 |
| rv_10_4    | structure_breakout_INV | vr800_1                 | a_t2_s30_cd0  |   22.15 | 3712 | 6336 | 0.927 | 0.925 |   0.922 |   0.918 | 0.919 | 0.92  | 1.822 | 1.509 | -0.502 | -0.641 |   -0.752 |   -0.848 |
| rv_10_4    | structure_breakout_INV | vr800_1                 | a_t2_s30_cd5  |   20.47 | 3404 | 5854 | 0.925 | 0.925 |   0.922 |   0.919 | 0.92  | 0.919 | 1.156 | 1.685 | -0.56  | -0.638 |   -0.728 |   -0.817 |
| gren_10_40 | structure_breakout_INV | vr800_1                 | a_t2_s30_cd0  |   21.18 | 3566 | 6079 | 0.925 | 0.925 |   0.923 |   0.923 | 0.919 | 0.918 | 1.269 | 1.823 | -0.538 | -0.648 |   -0.717 |   -0.698 |
| lbk_10_4   | sw_L5R10_INV           | vr1000_1.3              | a_t2_s30_cd0  |   22.05 | 3660 | 6262 | 0.925 | 0.924 |   0.919 |   0.916 | 0.92  | 0.921 | 0.936 | 1.035 | -0.445 | -0.618 |   -0.809 |   -0.909 |
| lbk_10_4   | sw_L5R10_INV           | vr800_1.3               | a_t2_s30_cd0  |   22.18 | 3682 | 6299 | 0.924 | 0.924 |   0.919 |   0.916 | 0.92  | 0.921 | 0.918 | 0.983 | -0.45  | -0.625 |   -0.809 |   -0.921 |
| rv_10_3    | sw_L3R8_INV            | ema500+vr800_1.5        | a_t2_s30_cd5  |   20    | 3131 | 5700 | 0.924 | 0.924 |   0.924 |   0.93  | 0.917 | 0.917 | 1.537 | 1.946 | -0.495 | -0.647 |   -0.69  |   -0.486 |
| rv_10_3    | sw_L3R8_INV            | ema500+vr100_1.5        | a_t2_s30_cd5  |   20.04 | 3146 | 5710 | 0.924 | 0.924 |   0.924 |   0.93  | 0.917 | 0.917 | 1.55  | 1.937 | -0.498 | -0.654 |   -0.69  |   -0.486 |
| rv_10_3    | sw_L3R8_INV            | ema500                  | a_t2_s30_cd5  |   20.05 | 3148 | 5713 | 0.924 | 0.924 |   0.924 |   0.93  | 0.917 | 0.917 | 1.56  | 1.9   | -0.496 | -0.658 |   -0.688 |   -0.486 |
| rv_5_12    | momentum_stoch_INV     | ema500+vr100_1.2+B_macd | a_t2_s30_cd10 |   20.56 | 2432 | 5613 | 0.924 | 0.923 |   0.926 |   0.927 | 0.922 | 0.912 | 0.297 | 2.92  | -0.625 | -0.66  |   -0.58  |   -0.549 |
| lbk_3_8    | bands_donchian_INV     | vr100_1.2+B_adx_di      | a_t2_s30_cd10 |   20.25 | 3458 | 5771 | 0.925 | 0.923 |   0.918 |   0.918 | 0.918 | 0.917 | 1.451 | 1.743 | -0.443 | -0.683 |   -0.842 |   -0.813 |
| lbk_3_8    | bands_donchian_INV     | vr1000_1.3+B_adx_di     | a_t2_s30_cd10 |   20.44 | 3506 | 5824 | 0.925 | 0.923 |   0.918 |   0.918 | 0.918 | 0.917 | 1.499 | 1.707 | -0.429 | -0.678 |   -0.838 |   -0.784 |
| lbk_3_8    | bands_donchian_INV     | vr800_1.3+B_adx_di      | a_t2_s30_cd10 |   20.47 | 3513 | 5833 | 0.924 | 0.923 |   0.918 |   0.919 | 0.918 | 0.917 | 1.41  | 1.694 | -0.443 | -0.68  |   -0.833 |   -0.778 |
| rv_5_14    | sw_L5R10_INV           | vr800_1.3               | a_t2_s30_cd10 |   21.74 | 3148 | 6195 | 0.925 | 0.923 |   0.92  |   0.918 | 0.919 | 0.921 | 1.235 | 0.653 | -0.489 | -0.705 |   -0.811 |   -0.846 |
| uni_7_30   | sw_L3R8_INV            | ema200+vr100_1.2        | a_t2_s30_cd10 |   20.22 | 3243 | 5763 | 0.923 | 0.923 |   0.918 |   0.92  | 0.911 | 0.918 | 2.356 | 1.512 | -0.572 | -0.707 |   -0.883 |   -0.827 |
| lbk_10_4   | sw_L5R10_INV           | vr800_1.5               | a_t2_s30_cd5  |   22.74 | 3770 | 6482 | 0.923 | 0.923 |   0.92  |   0.918 | 0.922 | 0.923 | 0.411 | 0.055 | -0.445 | -0.693 |   -0.822 |   -0.909 |
| rv_10_3    | bands_donchian_INV     | ema500                  | a_t2_s30_cd10 |   20.9  | 3557 | 5978 | 0.923 | 0.925 |   0.924 |   0.926 | 0.915 | 0.916 | 1.652 | 2.491 | -0.532 | -0.593 |   -0.659 |   -0.59  |
| rv_10_3    | bands_donchian_INV     | ema500+vr100_1.5        | a_t2_s30_cd10 |   20.88 | 3557 | 5973 | 0.923 | 0.925 |   0.924 |   0.926 | 0.915 | 0.916 | 1.652 | 2.473 | -0.532 | -0.595 |   -0.661 |   -0.59  |

### floor 10 trades per session

| row        | base                   | variant                            | cell               |   tps_L |   nE |   nL |   wrE |   wrL |   wrL6M |   wrL3M |   p0E |   p0L |    zE |    zL |   netE |   netL |   netL6M |   netL3M |
|:-----------|:-----------------------|:-----------------------------------|:-------------------|--------:|-----:|-----:|------:|------:|--------:|--------:|------:|------:|------:|------:|-------:|-------:|---------:|---------:|
| lbk_10_4   | sw_L5R10_INV           | vr800_1                            | a_t2_s30_cd10      |   11.44 | 1845 | 3180 | 0.934 | 0.934 |   0.927 |   0.918 | 0.922 | 0.925 | 1.904 | 2.054 | -0.126 | -0.302 |   -0.563 |   -0.836 |
| lbk_10_4   | sw_L5R10_INV           | vr800_1                            | a_t2_s30_cd5       |   11.91 | 1909 | 3311 | 0.933 | 0.934 |   0.926 |   0.918 | 0.922 | 0.923 | 1.853 | 2.408 | -0.165 | -0.328 |   -0.595 |   -0.833 |
| lbk_10_4   | sw_L5R10_INV           | vr800_1                            | a_t2_s30_cd0       |   12.19 | 1963 | 3389 | 0.933 | 0.932 |   0.925 |   0.918 | 0.92  | 0.921 | 2.022 | 2.513 | -0.179 | -0.368 |   -0.636 |   -0.834 |
| lbk_3_8    | structure_breakout_INV | vr800_1+B_adx_di                   | a_t2_s30_cd0       |   10.77 | 1763 | 2962 | 0.931 | 0.932 |   0.926 |   0.935 | 0.917 | 0.918 | 2.12  | 2.92  | -0.318 | -0.385 |   -0.59  |   -0.269 |
| lbk_3_8    | sw_L3R8_INV            | vr800_1+B_adx_di                   | a_t2_s30_cd5       |   10.26 | 1651 | 2843 | 0.931 | 0.932 |   0.927 |   0.936 | 0.912 | 0.917 | 2.717 | 2.862 | -0.198 | -0.383 |   -0.569 |   -0.265 |
| lbk_3_8    | sw_L3R8_INV            | vr800_1+B_adx_di                   | a_t2_s30_cd0       |   12.06 | 1916 | 3340 | 0.931 | 0.932 |   0.928 |   0.933 | 0.913 | 0.917 | 2.792 | 3.172 | -0.19  | -0.373 |   -0.54  |   -0.369 |
| lbk_10_4   | sw_L7R15_INV           | vr800_1                            | a_t2_s30_cd10      |   10.1  | 1611 | 2838 | 0.929 | 0.931 |   0.925 |   0.917 | 0.917 | 0.922 | 1.829 | 1.633 | -0.262 | -0.471 |   -0.667 |   -0.909 |
| gren_14_56 | sw_L7R15_WITH          | ema200+dlt+B_supertrend            | a_t2_s30_cd0       |   10.16 | 1120 | 2592 | 0.93  | 0.929 |   0.928 |   0.93  | 0.912 | 0.919 | 2.126 | 1.953 | -0.292 | -0.543 |   -0.598 |   -0.527 |
| gren_14_56 | sw_L7R15_WITH          | ema200+vr100_1.2+dlt+B_supertrend  | a_t2_s30_cd0       |   10.05 | 1113 | 2562 | 0.93  | 0.929 |   0.927 |   0.93  | 0.912 | 0.919 | 2.068 | 1.932 | -0.305 | -0.545 |   -0.609 |   -0.518 |
| gren_14_56 | sw_L7R15_WITH          | ema200+vr800_1.3+dlt+B_supertrend  | a_t2_s30_cd0       |   10.15 | 1118 | 2588 | 0.93  | 0.929 |   0.927 |   0.929 | 0.912 | 0.919 | 2.11  | 1.931 | -0.295 | -0.547 |   -0.603 |   -0.532 |
| gren_14_56 | sw_L7R15_WITH          | ema200+vr1000_1.3+dlt+B_supertrend | a_t2_s30_cd0       |   10.15 | 1116 | 2588 | 0.93  | 0.929 |   0.927 |   0.929 | 0.912 | 0.919 | 2.093 | 1.931 | -0.299 | -0.547 |   -0.603 |   -0.532 |
| lbk_10_4   | sw_L7R15_INV           | vr800_1                            | a_t2_s30_cd5       |   10.35 | 1657 | 2908 | 0.929 | 0.93  |   0.925 |   0.916 | 0.918 | 0.92  | 1.647 | 1.876 | -0.284 | -0.496 |   -0.68  |   -0.963 |
| uni_7_30   | sw_L3R8_INV            | ema500+vr100_1.5+B_adx_di          | a_t2_s30_cd5       |   12.57 | 1939 | 3380 | 0.929 | 0.929 |   0.92  |   0.925 | 0.911 | 0.917 | 2.812 | 2.518 | -0.348 | -0.521 |   -0.821 |   -0.666 |
| uni_7_30   | sw_L3R8_INV            | ema500+vr100_1.5+B_adx_di          | a_t2_s30_cd10      |   11.31 | 1754 | 3042 | 0.933 | 0.929 |   0.918 |   0.921 | 0.911 | 0.918 | 3.261 | 2.209 | -0.224 | -0.516 |   -0.881 |   -0.804 |
| uni_7_30   | sw_L3R8_INV            | ema500+B_adx_di                    | a_t2_s30_cd5       |   12.57 | 1939 | 3381 | 0.929 | 0.928 |   0.92  |   0.924 | 0.911 | 0.917 | 2.812 | 2.461 | -0.348 | -0.531 |   -0.836 |   -0.697 |
| uni_7_30   | sw_L3R8_INV            | ema500+vr1000_1.3+B_adx_di         | a_t2_s30_cd10      |   11.26 | 1748 | 3030 | 0.933 | 0.928 |   0.918 |   0.921 | 0.911 | 0.918 | 3.222 | 2.148 | -0.231 | -0.525 |   -0.894 |   -0.817 |
| uni_7_30   | sw_L3R8_INV            | ema500+vr800_1.3+B_adx_di          | a_t2_s30_cd10      |   11.26 | 1747 | 3030 | 0.933 | 0.928 |   0.918 |   0.921 | 0.911 | 0.918 | 3.216 | 2.148 | -0.232 | -0.525 |   -0.894 |   -0.817 |
| uni_7_30   | sw_L3R8_INV            | ema500+B_adx_di                    | a_t2_s30_cd10      |   11.31 | 1754 | 3043 | 0.933 | 0.928 |   0.918 |   0.92  | 0.911 | 0.918 | 3.261 | 2.148 | -0.224 | -0.527 |   -0.898 |   -0.837 |
| lbk_10_4   | sw_L7R15_INV           | vr800_1                            | a_t2_s30_cd0       |   10.6  | 1699 | 2980 | 0.928 | 0.93  |   0.925 |   0.916 | 0.916 | 0.92  | 1.849 | 2.135 | -0.31  | -0.485 |   -0.658 |   -0.939 |
| uni_7_21   | sw_L10R20_INV          | vr800_1                            | a_t2_s30_cd5_cap11 |   10.07 | 2755 | 2881 | 0.929 | 0.928 |   0.922 |   0.919 | 0.91  | 0.923 | 3.495 | 1.081 | -0.33  | -0.543 |   -0.773 |   -0.879 |

### floor 5 trades per session

| row        | base               | variant                             | cell          |   tps_L |   nE |   nL |   wrE |   wrL |   wrL6M |   wrL3M |   p0E |   p0L |    zE |    zL |   netE |   netL |   netL6M |   netL3M |
|:-----------|:-------------------|:------------------------------------|:--------------|--------:|-----:|-----:|------:|------:|--------:|--------:|------:|------:|------:|------:|-------:|-------:|---------:|---------:|
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+vr800_1.5+B_supertrend  | a_t2_s30_cd10 |    5.02 |  528 | 1239 | 0.939 | 0.94  |   0.939 |   0.929 | 0.925 | 0.929 | 1.23  | 1.485 | -0.14  | -0.162 |   -0.174 |   -0.438 |
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+vr800_1.3+B_supertrend  | a_t2_s30_cd10 |    5    |  525 | 1236 | 0.939 | 0.941 |   0.939 |   0.929 | 0.925 | 0.929 | 1.197 | 1.574 | -0.151 | -0.14  |   -0.174 |   -0.438 |
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+vr1000_1.3+B_supertrend | a_t2_s30_cd10 |    5    |  525 | 1235 | 0.939 | 0.941 |   0.939 |   0.929 | 0.925 | 0.929 | 1.197 | 1.567 | -0.151 | -0.142 |   -0.174 |   -0.438 |
| lbk_3_8    | sw_L5R10_INV       | vwap+vr800_1+B_adx_di               | a_t2_s30_cd0  |    5.21 |  532 | 1094 | 0.942 | 0.939 |   0.938 |   0.943 | 0.917 | 0.917 | 2.095 | 2.66  | -0.017 | -0.193 |   -0.228 |   -0.013 |
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+vr100_1.2+B_ma_kama     | a_t2_s30_cd0  |    5.3  |  472 | 1257 | 0.939 | 0.94  |   0.935 |   0.921 | 0.924 | 0.924 | 1.194 | 2.136 | -0.061 | -0.146 |   -0.31  |   -0.679 |
| rv_10_15   | trend_ma_kama_INV  | vwap+ema100+vr100_1.5+B_heikin      | a_t2_s30_cd5  |    5.4  |  553 | 1280 | 0.939 | 0.938 |   0.935 |   0.929 | 0.921 | 0.924 | 1.542 | 1.979 | -0.194 | -0.204 |   -0.299 |   -0.422 |
| rv_10_15   | trend_ma_kama_INV  | vwap+ema100+B_heikin                | a_t2_s30_cd5  |    5.44 |  553 | 1290 | 0.939 | 0.938 |   0.935 |   0.93  | 0.921 | 0.924 | 1.542 | 1.947 | -0.194 | -0.214 |   -0.315 |   -0.396 |
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+B_supertrend            | a_t2_s30_cd10 |    5.02 |  532 | 1245 | 0.938 | 0.94  |   0.938 |   0.926 | 0.925 | 0.929 | 1.11  | 1.418 | -0.188 | -0.183 |   -0.21  |   -0.521 |
| rv_30_3    | trend_hma_turn_INV | vwap+ema100+vr100_1.5+B_supertrend  | a_t2_s30_cd10 |    5.01 |  532 | 1243 | 0.938 | 0.94  |   0.938 |   0.926 | 0.925 | 0.929 | 1.11  | 1.403 | -0.188 | -0.186 |   -0.212 |   -0.521 |
| rv_10_15   | trend_ma_kama_INV  | vwap+ema100+vr800_1.5+B_heikin      | a_t2_s30_cd5  |    5.29 |  547 | 1248 | 0.938 | 0.938 |   0.936 |   0.932 | 0.921 | 0.924 | 1.475 | 1.957 | -0.216 | -0.22  |   -0.3   |   -0.392 |
| rv_20_6    | trend_hma_turn_INV | ema200+vr100_1.5+B_supertrend       | a_t2_s30_cd5  |    5.69 |  930 | 1525 | 0.938 | 0.938 |   0.94  |   0.949 | 0.932 | 0.923 | 0.672 | 2.176 | -0.237 | -0.247 |   -0.18  |    0.141 |
| gren_30_90 | trend_hma_turn_INV | vwap+ema100+vr800_1.5+B_supertrend  | a_t2_s30_cd10 |    5.02 |  528 | 1230 | 0.938 | 0.941 |   0.941 |   0.931 | 0.919 | 0.929 | 1.577 | 1.594 | -0.147 | -0.155 |   -0.114 |   -0.358 |
| rv_10_15   | trend_ma_kama_INV  | vwap+ema100+vr800_1.5+B_heikin      | a_t2_s30_cd0  |    5.42 |  560 | 1278 | 0.938 | 0.937 |   0.935 |   0.929 | 0.922 | 0.925 | 1.398 | 1.671 | -0.228 | -0.25  |   -0.323 |   -0.499 |
| uni_10_30  | bands_keltner_INV  | ema200+B_adx_di                     | a_t2_s30_cd10 |    5.14 |  607 | 1207 | 0.937 | 0.938 |   0.934 |   0.921 | 0.914 | 0.916 | 2.037 | 2.724 | -0.125 | -0.169 |   -0.307 |   -0.646 |
| uni_10_30  | bands_keltner_INV  | ema200+vr100_1.2+B_adx_di           | a_t2_s30_cd10 |    5.12 |  607 | 1204 | 0.937 | 0.938 |   0.934 |   0.921 | 0.914 | 0.916 | 2.037 | 2.701 | -0.125 | -0.173 |   -0.312 |   -0.652 |
| rv_10_15   | trend_ma_ema_INV   | vwap+ema100+B_heikin                | a_t2_s30_cd10 |    5.05 |  519 | 1198 | 0.94  | 0.937 |   0.932 |   0.928 | 0.923 | 0.926 | 1.478 | 1.483 | -0.131 | -0.254 |   -0.395 |   -0.461 |
| rv_10_13   | trend_heikin_INV   | vwap+ema200+vr100_1.2               | a_t2_s30_cd10 |    5.03 |  577 | 1182 | 0.939 | 0.937 |   0.932 |   0.931 | 0.926 | 0.921 | 1.197 | 2.068 | -0.167 | -0.213 |   -0.426 |   -0.435 |
| rv_20_6    | trend_hma_turn_INV | ema200+vr800_1.5+B_supertrend       | a_t2_s30_cd5  |    5.65 |  924 | 1514 | 0.938 | 0.937 |   0.939 |   0.948 | 0.932 | 0.923 | 0.751 | 2.102 | -0.214 | -0.262 |   -0.187 |    0.135 |
| rv_20_6    | trend_hma_turn_INV | ema200+vr800_1.3+B_supertrend       | a_t2_s30_cd5  |    5.57 |  906 | 1481 | 0.939 | 0.937 |   0.94  |   0.95  | 0.932 | 0.923 | 0.862 | 2.073 | -0.18  | -0.263 |   -0.154 |    0.177 |
| rv_10_15   | trend_ma_ema_INV   | vwap+ema100+vr100_1.5+B_heikin      | a_t2_s30_cd10 |    5.04 |  519 | 1194 | 0.94  | 0.937 |   0.932 |   0.928 | 0.923 | 0.926 | 1.478 | 1.453 | -0.131 | -0.26  |   -0.406 |   -0.478 |

## 3. Which conditions move the win rate at equal trade count (change in win rate vs the bare trigger of the same cell; random skip moves it by 0 on average)

TOP 20 by min(change E, change L):

| stk                                                     |   cells |   dWinE |   dWinL |   share_z2_E |   share_z2_L |   share_z2_both |   depth |
|:--------------------------------------------------------|--------:|--------:|--------:|-------------:|-------------:|----------------:|--------:|
| B_ma_ema&B_heikin+vwap+ema200+vr800_1.3+dlt             |  202850 |  0.0035 |  0.0038 |       0.0261 |       0.0398 |          0.0016 |       6 |
| vwap+ema200+vr1000_1.3+B_heikin                         |  395359 |  0.0027 |  0.004  |       0.0216 |       0.0506 |          0.0015 |       5 |
| vwap+ema100+vr1000_1.3+dlt+B_heikin                     |  308544 |  0.0027 |  0.0027 |       0.0189 |       0.0333 |          0.0013 |       6 |
| vwap+ema100+vr100_1.2+B_supertrend                      |  499974 |  0.0026 |  0.0038 |       0.0192 |       0.0481 |          0.0018 |       5 |
| vwap+ema100+vr1000_1.3+B_supertrend                     |  429333 |  0.0025 |  0.0045 |       0.0181 |       0.0534 |          0.0018 |       5 |
| vwap+ema100+lb20+vr100_1.2+B_ma_kama                    |   45329 |  0.0025 |  0.0026 |       0.0214 |       0.0384 |          0.0003 |       6 |
| B_macd&B_ma_ema+vwap+ema200+vr800_1.3+dlt               |  173993 |  0.0025 |  0.0033 |       0.0288 |       0.0404 |          0.0021 |       6 |
| vwap+ema100+vr1000_1.3+B_heikin                         |  397483 |  0.0025 |  0.0045 |       0.0183 |       0.0543 |          0.0014 |       5 |
| vwap+ema200+vr1000_1.3+B_supertrend                     |  424164 |  0.0025 |  0.0041 |       0.0206 |       0.0516 |          0.0019 |       5 |
| vwap+ema200+vr100_1.2+B_supertrend                      |  495641 |  0.0025 |  0.0033 |       0.0206 |       0.0466 |          0.0019 |       5 |
| K2of3[supertrend,macd,ma_ema]+vwap+ema200+vr800_1.3+dlt |  435101 |  0.0025 |  0.0025 |       0.021  |       0.0352 |          0.0021 |       6 |
| vwap+ema100+vr100_1.2+dlt+B_macd                        |  357192 |  0.0026 |  0.0024 |       0.0221 |       0.0323 |          0.0014 |       6 |
| vwap+ema200+vr1000_1.3+dlt+B_heikin                     |  302116 |  0.0029 |  0.0024 |       0.0219 |       0.032  |          0.0013 |       6 |
| vwap+ema200+lb20+vr100_1.2+B_ma_kama                    |   45953 |  0.0029 |  0.0024 |       0.0258 |       0.039  |          0.0004 |       6 |
| vwap+ema500+vr1000_1.3+B_heikin                         |  386728 |  0.0023 |  0.003  |       0.0271 |       0.0501 |          0.0023 |       5 |
| vwap+ema500+lb20+vr100_1.2+B_ma_kama                    |   50974 |  0.0028 |  0.0023 |       0.034  |       0.0354 |          0.0009 |       6 |
| ema100+vr1000_1.3+B_heikin                              |  495516 |  0.0026 |  0.0023 |       0.0145 |       0.0303 |          0.001  |       4 |
| vwap+ema200+vr100_1.2+B_heikin                          |  471878 |  0.0023 |  0.0032 |       0.0208 |       0.0464 |          0.0014 |       5 |
| vwap+ema100+lb20+vr100_1.2+B_heikin                     |  171443 |  0.0024 |  0.0023 |       0.0169 |       0.0283 |          0.001  |       6 |
| B_supertrend&B_heikin+vwap+ema200+vr800_1.3+dlt         |  355320 |  0.0028 |  0.0023 |       0.0162 |       0.0239 |          0.0007 |       6 |

BOTTOM 10:

| stk                           |   cells |   dWinE |   dWinL |   share_z2_E |   share_z2_L |   share_z2_both |   depth |
|:------------------------------|--------:|--------:|--------:|-------------:|-------------:|----------------:|--------:|
| lb100+B_macd                  |  229696 | -0.0093 | -0.0017 |       0.0056 |       0.013  |          0.0001 |       3 |
| ema200+lb100+B_macd           |  223080 | -0.0092 | -0.0021 |       0.0055 |       0.0131 |          0.0002 |       4 |
| ema500+lb100+B_macd           |  215543 | -0.0082 | -0.0018 |       0.0078 |       0.0141 |          0.0004 |       4 |
| lb100+vr100_1.5+B_macd        |  200130 | -0.0077 |  0.0004 |       0.0048 |       0.0175 |          0.0001 |       4 |
| lb100+B_psar                  |  147957 | -0.0077 | -0.0014 |       0.0054 |       0.0134 |          0.0003 |       3 |
| ema200+lb100+vr100_1.5+B_macd |  195008 | -0.0076 | -0.0001 |       0.0047 |       0.0172 |          0.0001 |       5 |
| lb100+B_supertrend            |  212608 | -0.0075 | -0.0013 |       0.0055 |       0.0153 |          0.0003 |       3 |
| ema200+lb100+B_supertrend     |  202910 | -0.0075 | -0.0016 |       0.0052 |       0.015  |          0.0003 |       4 |
| ema200+lb100+B_psar           |  139772 | -0.0073 | -0.0017 |       0.0056 |       0.0139 |          0.0004 |       4 |
| lb100+B_hma_turn              |  207832 | -0.0072 | -0.0028 |       0.0055 |       0.0116 |          0.0002 |       3 |

Single conditions (one element on the trigger):

| stk          |   cells |   dWinE |   dWinL |   share_z2_E |   share_z2_L |   share_z2_both |   depth |
|:-------------|--------:|--------:|--------:|-------------:|-------------:|----------------:|--------:|
| vr1000_1.3   |  950083 |  0.0012 |  0.0013 |       0.0005 |       0.0007 |          0      |       2 |
| vr800_1.3    | 1010571 |  0.0011 |  0.0013 |       0.0005 |       0.0006 |          0      |       2 |
| vr800_1      |  890810 |  0.0011 |  0.0015 |       0.0094 |       0.0127 |          0.0003 |       2 |
| vr100_1.2    | 1010467 |  0.001  |  0.0011 |       0.0008 |       0.0007 |          0      |       2 |
| vr800_1.5    |  998324 |  0.0009 |  0.0009 |       0.0002 |       0.0001 |          0      |       2 |
| vr100_1.5    |  999090 |  0.0006 |  0.0006 |       0.0002 |       0.0001 |          0      |       2 |
| vwap         |  779030 |  0.0005 |  0.003  |       0.0073 |       0.0382 |          0.0008 |       2 |
| ema100       |  859910 |  0.0018 |  0.0002 |       0.0135 |       0.032  |          0.001  |       2 |
| B_heikin     |  766177 |  0.0001 |  0.0003 |       0.0082 |       0.0119 |          0.0005 |       2 |
| B_supertrend |  764553 | -0.0002 |  0.0006 |       0.0086 |       0.0119 |          0.0005 |       2 |
| B_adx_di     |  905443 | -0.0002 |  0.0013 |       0.0047 |       0.0089 |          0.0001 |       2 |
| B_ma_ema     |  568717 | -0.0003 |  0.001  |       0.006  |       0.0176 |          0.0004 |       2 |
| B_ma_kama    |  651438 |  0.0008 | -0.0006 |       0.0073 |       0.0078 |          0.0002 |       2 |
| ema200       |  903116 |  0.0026 | -0.0007 |       0.0153 |       0.0287 |          0.0013 |       2 |
| ema500       |  928951 |  0.0026 | -0.0011 |       0.0171 |       0.0274 |          0.0018 |       2 |
| dlt          |  791738 | -0.0009 | -0.0014 |       0.0036 |       0.0034 |          0      |       2 |
| B_macd       |  792052 | -0.0016 |  0.0005 |       0.0056 |       0.0078 |          0.0002 |       2 |
| B_hma_turn   |  716048 | -0.002  | -0.0003 |       0.0036 |       0.0067 |          0.0002 |       2 |
| B_psar       |  742242 | -0.0028 |  0      |       0.0031 |       0.0064 |          0      |       2 |
| lb20         |  330350 | -0.0032 | -0.0001 |       0.0043 |       0.0108 |          0.0002 |       2 |
| lb100        |  267523 | -0.0072 | -0.0022 |       0.0059 |       0.0134 |          0.0002 |       2 |

## 4. HOW FAR DOES THE BEST HONEST STACK GET

* floor >= 40/session: best any stack win E 0.921 / L 0.923 (bare 0.920 / 0.921, band L +/-0.005), net/trade E -0.69 L -0.69; best with z>2 both halves: win E 0.919 / L 0.922, net E -0.67 / L -0.72
* floor >= 20/session: best any stack win E 0.927 / L 0.925 (bare 0.922 / 0.923, band L +/-0.007), net/trade E -0.36 L -0.61; best with z>2 both halves: win E 0.922 / L 0.922, net E -0.49 / L -0.76
* floor >= 10/session: best any stack win E 0.934 / L 0.934 (bare 0.922 / 0.925, band L +/-0.009), net/trade E -0.13 L -0.30; best with z>2 both halves: win E 0.933 / L 0.932, net E -0.18 / L -0.37
* floor >= 5/session: best any stack win E 0.939 / L 0.940 (bare 0.925 / 0.929, band L +/-0.015), net/trade E -0.14 L -0.16; best with z>2 both halves: win E 0.942 / L 0.939, net E -0.02 / L -0.19