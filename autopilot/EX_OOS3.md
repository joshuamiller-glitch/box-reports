# EX_OOS3 - walk-forward exit pick (Asia both-sided cells), NY AM both-sided exact, London / NY PM refresh (EX-OOS3, 2026-12-01)
Research and shadow only. Exact engine 1 lot per cell, fee 4.84 per trade, books MF1, months 2023-04..2026-10 (2025-11 absent in every set and left out of every comparison). Tape = hf_bulk2 estimator, 1 lot, fee in.

## 1. WALK-FORWARD EXIT PICK, ASIA BOTH-SIDED PLATEAU CELLS (item 1)
**Verdict: NO exit rule passes the 58% gate.** For each of the 10 cells and 9 variants (bare fixed bracket + T60, T180, CH2, CH4, LT50, LT30, BR3, CH3T180; exact trades from EX_BOTH_EXITS.md) the exit is chosen for each period only from trades before it (6-month lookback, refit every 2 weeks or monthly; picks: best return/DD with DD floor 200, best net, lowest DD), plus the fixed rules always LT30 / LT50 / CH4. Evaluation 2023-10-02..2026-10-30 (80 two-week periods per cell). Best pooled share of periods better than bare is 42% (always CH4), the best walk-forward pick is 30-36%; no cell reaches 58% under any rule on the strict share (best single cell-rule 52%, vol_500 always CH4, whose net is 98% of bare but not better); only 2 of 80 cell-rules reach 58% when ties (periods where the pick equals bare) are dropped (vol_500 net-pick 61% of 41 differing periods, net -5% vs bare; time_m_7 always LT50 60% of 58, net equal to bare), and both fail the share-of-all-periods version.

### 1A. Pooled by rule (10 cells; period = 2 weeks (or 30 days), lookback 6 months, evaluation 2023-10-02..2026-10-30; periods with no trades in bare and chosen are dropped; share = share of periods where the pick/rule is strictly better than bare; gate 58%)

| rule | mean share better | cells with share >= 58% | mean share among periods that differ | cells >= 58% (differ) | cells with L6M share >= 58% | median WF net / bare net | cells with WF max DD <= bare | cells with net >= 90% of bare AND DD <= bare | mean shifted-null share (choice shifted +-1..12 periods) | passes gate |
|---|---|---|---|---|---|---|---|---|---|---|
| R/DD 2-wk | 30% | 0 | 42% | 0 | 2 | 0.70 | 5 | 1 | 32% | NO |
| net 2-wk | 22% | 0 | 43% | 1 | 1 | 0.79 | 4 | 2 | 26% | NO |
| min DD 2-wk | 36% | 0 | 37% | 0 | 0 | 0.37 | 6 | 0 | 37% | NO |
| R/DD monthly | 26% | 0 | 35% | 0 | 1 | 0.71 | 9 | 1 | 29% | NO |
| net monthly | 22% | 0 | 36% | 0 | 3 | 0.84 | 7 | 3 | 23% | NO |
| always LT30 | 37% | 0 | 39% | 0 | 2 | 0.61 | 5 | 2 | n/a | NO |
| always LT50 | 37% | 0 | 45% | 1 | 4 | 0.85 | 7 | 4 | n/a | NO |
| always CH4 | 42% | 0 | 45% | 0 | 0 | 0.73 | 7 | 3 | n/a | NO |

### 1B. Per cell, R/DD pick refit every 2 weeks on the prior 6 months, and the fixed rules (bare = fixed bracket, same months)

| BOTH # | row | rule | periods | better / worse / tie | share better | share L6M (12 periods) | WF net / bare net | WF max DD / bare max DD | share of null choices (shifted) median / max | P(null net gain >= real) | exits switched (of ~80) | bare picked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 25 | wrenko_10 | R/DD 2-wk | 80 | 34 / 42 / 4 | 42% | 42% | 90,644 / 138,859 | 9,547 / 17,281 | 42% / 48% | 0.88 | 23 | 4% |
| 25 | wrenko_10 | net 2-wk | 80 | 23 / 18 / 39 | 29% | 42% | 143,551 / 138,859 | 13,342 / 17,281 | 27% / 36% | 0.54 | 13 | 48% |
| 25 | wrenko_10 | always LT30 | 80 | 36 / 38 / 6 | 45% | 58% | 127,853 / 138,859 | 9,971 / 17,281 | n/a | n/a | 0 | 0% |
| 25 | wrenko_10 | always LT50 | 80 | 34 / 32 / 14 | 42% | 42% | 133,325 / 138,859 | 20,459 / 17,281 | n/a | n/a | 0 | 0% |
| 25 | wrenko_10 | always CH4 | 80 | 35 / 45 / 0 | 44% | 50% | 94,615 / 138,859 | 9,839 / 17,281 | n/a | n/a | 0 | 0% |
| 12 | tick_300 | R/DD 2-wk | 80 | 24 / 35 / 21 | 30% | 42% | 48,974 / 62,734 | 7,035 / 5,771 | 34% / 41% | 0.50 | 20 | 17% |
| 12 | tick_300 | net 2-wk | 80 | 14 / 30 / 36 | 18% | 25% | 47,434 / 62,734 | 6,005 / 5,771 | 26% / 31% | 0.67 | 25 | 40% |
| 12 | tick_300 | always LT30 | 80 | 29 / 51 / 0 | 36% | 50% | 19,909 / 62,734 | 6,212 / 5,771 | n/a | n/a | 0 | 0% |
| 12 | tick_300 | always LT50 | 80 | 27 / 53 / 0 | 34% | 25% | 37,104 / 62,734 | 5,759 / 5,771 | n/a | n/a | 0 | 0% |
| 12 | tick_300 | always CH4 | 80 | 36 / 36 / 8 | 45% | 50% | 49,289 / 62,734 | 5,202 / 5,771 | n/a | n/a | 0 | 0% |
| 4 | dchg_10 | R/DD 2-wk | 81 | 28 / 30 / 23 | 35% | 50% | 43,624 / 54,383 | 4,838 / 6,896 | 32% / 40% | 0.38 | 17 | 22% |
| 4 | dchg_10 | net 2-wk | 81 | 8 / 17 / 56 | 10% | 8% | 41,050 / 54,383 | 6,896 / 6,896 | 13% / 20% | 1.00 | 16 | 65% |
| 4 | dchg_10 | always LT30 | 81 | 18 / 63 / 0 | 22% | 25% | -6,106 / 54,383 | 13,687 / 6,896 | n/a | n/a | 0 | 0% |
| 4 | dchg_10 | always LT50 | 81 | 24 / 57 / 0 | 30% | 25% | 16,370 / 54,383 | 7,717 / 6,896 | n/a | n/a | 0 | 0% |
| 4 | dchg_10 | always CH4 | 81 | 31 / 45 / 5 | 38% | 50% | 32,048 / 54,383 | 8,330 / 6,896 | n/a | n/a | 0 | 0% |
| 20 | vol_500 | R/DD 2-wk | 80 | 28 / 27 / 25 | 35% | 42% | 79,121 / 112,205 | 11,266 / 13,081 | 37% / 49% | 0.92 | 26 | 23% |
| 20 | vol_500 | net 2-wk | 80 | 25 / 16 / 39 | 31% | 50% | 106,370 / 112,205 | 11,301 / 13,081 | 35% / 44% | 0.67 | 15 | 38% |
| 20 | vol_500 | always LT30 | 80 | 25 / 47 / 8 | 31% | 25% | 59,129 / 112,205 | 13,494 / 13,081 | n/a | n/a | 0 | 0% |
| 20 | vol_500 | always LT50 | 80 | 30 / 33 / 17 | 38% | 42% | 89,200 / 112,205 | 11,779 / 13,081 | n/a | n/a | 0 | 0% |
| 20 | vol_500 | always CH4 | 80 | 42 / 32 / 6 | 52% | 50% | 110,080 / 112,205 | 11,301 / 13,081 | n/a | n/a | 0 | 0% |
| 19 | time_m_7 | R/DD 2-wk | 81 | 26 / 32 / 23 | 32% | 58% | 68,885 / 91,037 | 10,855 / 12,370 | 35% / 46% | 0.79 | 34 | 19% |
| 19 | time_m_7 | net 2-wk | 81 | 23 / 22 / 36 | 28% | 58% | 70,053 / 91,037 | 12,245 / 12,370 | 27% / 37% | 1.00 | 22 | 40% |
| 19 | time_m_7 | always LT30 | 81 | 32 / 42 / 7 | 40% | 42% | 66,217 / 91,037 | 12,355 / 12,370 | n/a | n/a | 0 | 0% |
| 19 | time_m_7 | always LT50 | 81 | 35 / 23 / 23 | 43% | 58% | 91,002 / 91,037 | 12,245 / 12,370 | n/a | n/a | 0 | 0% |
| 19 | time_m_7 | always CH4 | 81 | 36 / 31 / 14 | 44% | 25% | 87,704 / 91,037 | 12,370 / 12,370 | n/a | n/a | 0 | 0% |
| 10 | tm15 | R/DD 2-wk | 80 | 32 / 33 / 15 | 40% | 58% | 73,513 / 72,638 | 10,114 / 10,816 | 42% / 49% | 0.67 | 18 | 12% |
| 10 | tm15 | net 2-wk | 80 | 24 / 30 / 26 | 30% | 50% | 64,047 / 72,638 | 10,114 / 10,816 | 35% / 44% | 0.92 | 23 | 28% |
| 10 | tm15 | always LT30 | 80 | 39 / 35 / 6 | 49% | 67% | 83,338 / 72,638 | 9,289 / 10,816 | n/a | n/a | 0 | 0% |
| 10 | tm15 | always LT50 | 80 | 34 / 29 / 17 | 42% | 75% | 71,477 / 72,638 | 9,050 / 10,816 | n/a | n/a | 0 | 0% |
| 10 | tm15 | always CH4 | 80 | 30 / 50 / 0 | 38% | 42% | -5,877 / 72,638 | 14,483 / 10,816 | n/a | n/a | 0 | 0% |
| 8 | tm30 | R/DD 2-wk | 80 | 6 / 25 / 49 | 8% | 0% | 105,324 / 151,868 | 20,655 / 17,796 | 16% / 20% | 0.96 | 23 | 56% |
| 8 | tm30 | net 2-wk | 80 | 4 / 14 / 62 | 5% | 0% | 128,034 / 151,868 | 20,914 / 17,796 | 11% / 16% | 1.00 | 15 | 72% |
| 8 | tm30 | always LT30 | 80 | 28 / 49 / 3 | 35% | 25% | 101,447 / 151,868 | 12,370 / 17,796 | n/a | n/a | 0 | 0% |
| 8 | tm30 | always LT50 | 80 | 28 / 33 / 19 | 35% | 58% | 137,021 / 151,868 | 16,697 / 17,796 | n/a | n/a | 0 | 0% |
| 8 | tm30 | always CH4 | 80 | 26 / 54 / 0 | 32% | 50% | -4,018 / 151,868 | 18,522 / 17,796 | n/a | n/a | 0 | 0% |
| 3 | vsess_80 | R/DD 2-wk | 80 | 28 / 28 / 24 | 35% | 42% | 52,913 / 81,778 | 14,815 / 14,755 | 38% / 48% | 1.00 | 25 | 21% |
| 3 | vsess_80 | net 2-wk | 80 | 28 / 22 / 30 | 35% | 42% | 66,027 / 81,778 | 15,477 / 14,755 | 36% / 50% | 0.92 | 24 | 25% |
| 3 | vsess_80 | always LT30 | 80 | 26 / 47 / 7 | 32% | 42% | 51,272 / 81,778 | 16,528 / 14,755 | n/a | n/a | 0 | 0% |
| 3 | vsess_80 | always LT50 | 80 | 39 / 29 / 12 | 49% | 67% | 83,030 / 81,778 | 13,845 / 14,755 | n/a | n/a | 0 | 0% |
| 3 | vsess_80 | always CH4 | 80 | 39 / 34 / 7 | 49% | 42% | 69,031 / 81,778 | 12,509 / 14,755 | n/a | n/a | 0 | 0% |
| 17 | vsess_600 | R/DD 2-wk | 80 | 13 / 29 / 38 | 16% | 25% | 72,099 / 133,895 | 28,779 / 28,143 | 24% / 26% | 0.75 | 17 | 46% |
| 17 | vsess_600 | net 2-wk | 80 | 15 / 23 / 42 | 19% | 42% | 104,283 / 133,895 | 30,525 / 28,143 | 22% / 30% | 0.62 | 14 | 49% |
| 17 | vsess_600 | always LT30 | 80 | 32 / 42 / 6 | 40% | 33% | 79,601 / 133,895 | 18,996 / 28,143 | n/a | n/a | 0 | 0% |
| 17 | vsess_600 | always LT50 | 80 | 24 / 44 / 12 | 30% | 25% | 91,073 / 133,895 | 33,554 / 28,143 | n/a | n/a | 0 | 0% |
| 17 | vsess_600 | always CH4 | 80 | 29 / 51 / 0 | 36% | 33% | 27,804 / 133,895 | 17,150 / 28,143 | n/a | n/a | 0 | 0% |
| 27 | trend_20 | R/DD 2-wk | 81 | 18 / 29 / 34 | 22% | 25% | 19,518 / 36,090 | 15,018 / 13,022 | 24% / 33% | 0.75 | 23 | 36% |
| 27 | trend_20 | net 2-wk | 81 | 16 / 30 / 35 | 20% | 0% | 13,023 / 36,090 | 15,843 / 13,022 | 25% / 32% | 0.96 | 27 | 38% |
| 27 | trend_20 | always LT30 | 81 | 28 / 53 / 0 | 35% | 50% | -9,383 / 36,090 | 16,598 / 13,022 | n/a | n/a | 0 | 0% |
| 27 | trend_20 | always LT50 | 81 | 24 / 57 / 0 | 30% | 42% | -583 / 36,090 | 10,060 / 13,022 | n/a | n/a | 0 | 0% |
| 27 | trend_20 | always CH4 | 81 | 33 / 33 / 15 | 41% | 42% | 35,923 / 36,090 | 9,343 / 13,022 | n/a | n/a | 0 | 0% |

Reading: (a) the pick almost never beats bare: walk-forward net is 70-85% of bare in the median, drawdown is lower than bare in about half of the cells but with >= 90% of the net AND lower DD in at most 3 of 10 cells for any walk-forward pick; (b) the shifted-null of the choice rule (the same sequence of picks moved by 1..12 periods either way) gives about the same share of better periods as the real picks (32% vs 30% for R/DD), i.e. the picks carry no timing information; P(null net gain >= real) is 0.3-1.0 in the per-cell table; (c) the always-LT50 / always-CH4 rules cut max DD in 7 of 10 cells and keep net >= 90% of bare together with DD <= bare in 4 / 3 cells (these are the in-sample EX_BOTH_EXITS improvers, now judged period by period: they win fewer than half the periods, they help only by trimming the big losing periods); (d) the lowest-DD rule shows why DD-first picking fails here: it chooses the tightest exits and gives up 63% of the net. Raw data: code/ex_oos3/wf_summary.csv, wf_detail.csv; code wf_exits.py.

## 2. NY AM BOTH-SIDED, TOP 30 BALANCED CELLS ON THE EXACT ENGINE (item 2)
Cells: the 30 best balanced (long share 35-65% in P0, P1, P2) both-mode NY AM pass-60 cells at >= 1 trade/session per period ranked on P0 return/DD (identical streams and repeated trigger/bracket removed; table of KNOCKOUT_BOTH_SIDED_SESSIONS.md), cell k = rank. Tape lists regenerated with hf_bulk2 (session 3) and reproduce the table P0 net to the dollar for all 30. Exact sets TL3_HF_NYB<k>_<row>: events from the tape trades (same recipe as TL3_HF_BOTH: hf_engine_events2, TL3_EV_JL3 clone + mf_inject), 1 lot, 42 months (2023-04..2026-10 without 2025-11), 1,260 rows, all DONE. P0 = 2026-05-13..2026-10-30 (exact stops at 10-30; tape columns cut to the same window and months). Worst NQ quarters: Aug-Oct 2023 (QA), Jan-Mar 2025 (QB).

### 2.1 HEADLINES
1. Exact is below tape in the recent period, as in Asia: median exact / tape net P0 0.77 (trades exact / tape 0.69), P1 0.95, P2 1.00, all 42 months 1.05. The engine skips ~30% of the P0 tape signals; the cells with the most trades (renko_14, 357 -> 222) lose the most.
2. Positive in all five periods P0..P4 on the exact engine: 6 of 30 (cells 2,3,4,6,10,29); positive in both worst NQ quarters: 6 of 30 (1,4,7,17,25,27); both: 1 (4). All 30 are positive over the 42 months (the selection used P0-P2 only). The pre-selection years P3 and P4 are negative for many cells (tape pass-60 was P0..P2).
3. Shorts do not lose in these cells (balanced by construction): see long / short columns.

### 2.2 TABLE: exact per cell (net $ / max DD $ per period, entry-based; Q = NQ quarter net)
| k | row | trigger | bracket | P0 n | P0 net / DD | P1 net | P2 net | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | 42m net / DD | P0 longs / shorts | P1 longs / shorts | P2 longs / shorts | P0 tape net | exact/tape P0 | P1 | P2 | all five > 0 | both Q > 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tm20 | bands_atrchan_break_ema_40590 | c_t6_s150_cd1 | 91 | 9,505 / 860 | 10,346 | 5,284 | 1,514 | -5,194 | 639 | 2,624 | 22,369 / 14,683 | 4,322 / 5,182 | 7,332 / 3,014 | 5,994 / -709 | 12,513 | 0.76 | 0.78 | 0.94 | no | yes |
| 2 | rng_56 | levels_vwap_break_native_36908 INV | c_t8_s150_cd1 | 86 | 11,404 / 930 | 9,626 | 9,932 | 644 | 3,330 | -6,028 | 1,637 | 21,699 / 24,139 | 6,828 / 4,576 | 6,517 / 3,110 | 4,259 / 5,673 | 17,569 | 0.65 | 0.70 | 0.97 | yes | no |
| 3 | dol_350 | levels_channel_break_55298 INV | c_t4_s150_cd1 | 110 | 1,553 / 5,213 | 5,514 | 5,581 | 3,238 | 4,162 | -8,131 | -1,382 | 8,813 / 17,252 | 3,759 / -2,207 | 2,514 / 3,000 | 3,551 / 2,031 | 9,257 | 0.17 | 1.02 | 0.97 | yes | no |
| 4 | renko_14 | structure_fvg_retest_61905 | e_t60_s120_T0_cd5 | 222 | 47,526 / 6,009 | 37,377 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 176,786 / 28,817 | 19,095 / 28,431 | 24,283 / 13,094 | 14,074 / 28,845 | 60,777 | 0.78 | 0.95 | 1.15 | yes | yes |
| 5 | rng_56 | levels_vwap_break_native_36908 INV | c_t6_s150_cd1 | 86 | 8,044 / 930 | 10,647 | 9,578 | -1,796 | 871 | -3,253 | -3 | 17,220 / 19,556 | 4,828 / 3,216 | 4,837 / 5,810 | 5,285 / 4,293 | 12,284 | 0.65 | 0.96 | 1.12 | no | no |
| 6 | renko_14 | structure_fvg_retest_91582 | e_t60_s120_T60_cd5 | 229 | 46,847 / 5,994 | 28,968 | 41,931 | 14,270 | 31,758 | -906 | 4,655 | 167,523 / 24,420 | 18,360 / 28,486 | 20,084 / 8,885 | 12,283 / 29,648 | 58,982 | 0.79 | 1.02 | 1.17 | yes | no |
| 7 | renko_28 | bands_donchian_break_native_39768 | c_t12_s150_cd1 | 91 | 9,270 / 5,504 | 18,518 | 11,609 | 15,352 | -4,882 | 1,339 | 3,157 | 69,156 / 10,307 | 2,407 / 6,862 | 9,649 / 8,869 | 17,593 / -5,984 | 21,447 | 0.43 | 1.05 | 0.62 | no | yes |
| 8 | rng_20 | levels_profile_va_false_break_native_16517 | c_t12_s150_cd1 | 108 | 8,672 / 7,789 | 18,425 | 11,954 | -3,066 | 200 | -4,521 | -7,953 | 41,391 / 11,330 | -599 / 9,271 | 13,582 / 4,843 | 7,447 / 4,507 | 20,286 | 0.43 | 1.19 | 0.82 | no | no |
| 9 | rng_14 | structure_fvg_cont_29075 INV | c_t12_s150_cd1 | 99 | 8,771 / 3,269 | 13,893 | 8,462 | -10,227 | -18,638 | 10,057 | -7,579 | 8,576 / 35,294 | -990 / 9,761 | 8,758 / 5,135 | 10,835 / -2,373 | 22,358 | 0.39 | 0.82 | 0.71 | no | no |
| 10 | tick_500 | levels_vwap_break_native_63797 INV | d_x25_T10_cd1 | 127 | 14,615 / 2,688 | 15,937 | 10,847 | 2,217 | 2,376 | -7,919 | -824 | 27,037 / 25,953 | 11,375 / 3,241 | 2,852 / 13,085 | 8,087 / 2,760 | 17,088 | 0.86 | 1.34 | 0.98 | yes | no |
| 11 | tick_500 | levels_vwap_break_native_63797 INV | d_x25_T35_cd1 | 127 | 14,995 / 2,688 | 13,542 | 14,101 | -378 | 6,291 | -4,160 | -2,194 | 35,048 / 19,151 | 11,310 / 3,686 | 2,217 / 11,325 | 9,231 / 4,869 | 17,084 | 0.88 | 1.56 | 1.04 | no | no |
| 12 | tick_500 | levels_vwap_break_native_63797 INV | d_x25_T60_cd1 | 127 | 14,995 / 2,688 | 13,417 | 13,840 | -378 | 6,076 | -4,940 | -2,194 | 36,687 / 17,752 | 11,310 / 3,686 | 2,217 / 11,200 | 8,751 / 5,089 | 17,084 | 0.88 | 1.56 | 1.06 | no | no |
| 13 | tick_500 | levels_vwap_break_native_63797 INV | d_x25_T20_cd1 | 127 | 14,995 / 2,688 | 13,242 | 13,101 | -78 | 5,811 | -4,334 | -2,194 | 34,637 / 19,031 | 11,310 / 3,686 | 2,217 / 11,025 | 9,161 / 3,940 | 17,084 | 0.88 | 1.58 | 1.01 | no | no |
| 14 | renko_10 | levels_vwap_break_63797 | c_t12_s100_cd1 | 247 | 16,390 / 5,403 | 9,624 | 14,326 | -10,374 | -6,486 | 2,955 | -2,032 | 27,554 / 23,731 | 11,185 / 5,205 | 8,145 / 1,479 | 5,859 / 8,466 | 33,336 | 0.49 | 0.57 | 0.94 | no | no |
| 15 | tick_500 | levels_session_hl_break_36908 INV | c_t8_s150_cd1 | 131 | 18,801 / 560 | 10,179 | 7,952 | -14,342 | -2,026 | -444 | -10,284 | 20,174 / 23,662 | 8,745 / 10,056 | 11,807 / -1,628 | 2,466 / 5,485 | 18,274 | 1.03 | 0.81 | 0.82 | no | no |
| 16 | cdr_160 | momentum_er_trend_z_native_32267 | d_x25_T20_cd1 | 121 | 11,724 / 3,287 | 7,054 | 11,492 | -5,121 | -846 | 562 | -2,179 | 16,522 / 16,353 | 5,153 / 6,571 | 3,257 / 3,797 | 3,997 / 7,495 | 15,071 | 0.78 | 0.81 | 1.11 | no | no |
| 17 | pnf_10 | book_cancel_net_follow_84033 | e_t60_s120_T60_cd5 | 140 | 39,662 / 10,957 | 31,486 | 27,921 | -459 | 42,456 | 4,077 | 3,916 | 113,832 / 35,982 | 8,279 / 31,384 | 25,011 / 6,475 | 20,401 / 7,521 | 44,904 | 0.88 | 1.58 | 1.50 | no | yes |
| 18 | cdr_160 | momentum_er_trend_native_32267 | d_x25_T20_cd1 | 122 | 11,225 / 3,287 | 6,558 | 11,492 | -5,616 | -846 | 562 | -2,179 | 15,242 / 16,353 | 5,153 / 6,071 | 2,762 / 3,797 | 3,997 / 7,495 | 14,561 | 0.77 | 0.80 | 1.11 | no | no |
| 19 | vsess_120 | structure_level_round_break_68628 INV | c_t12_s150_cd1 | 146 | 20,738 / 3,494 | 18,840 | 10,591 | -28,304 | 10,291 | -4,329 | -19,786 | 27,513 / 32,202 | 8,316 / 12,422 | 12,353 / 6,487 | 3,733 / 6,857 | 19,728 | 1.05 | 1.03 | 0.90 | no | no |
| 20 | tick_300 | levels_profile_nodes_break_21023 | c_t12_s150_cd1 | 221 | 21,180 / 3,709 | 12,728 | 25,682 | -18,420 | -3,870 | -465 | -14,602 | 44,180 / 37,758 | 4,942 / 16,238 | 15,585 / -2,857 | 11,130 / 14,552 | 22,370 | 0.95 | 0.98 | 0.99 | no | no |
| 21 | tib_10000 | book_ofi_follow_sm_35822 | c_t12_s100_cd1 | 195 | 20,171 / 3,175 | 11,826 | 10,258 | -1,165 | -153 | 7,446 | -1,959 | 38,207 / 17,992 | 8,171 / 12,001 | 5,781 / 6,045 | 5,411 / 4,846 | 24,524 | 0.82 | 0.79 | 1.07 | no | no |
| 22 | cdr_160 | momentum_er_trend_z_native_32267 | d_x25_T35_cd1 | 121 | 10,749 / 3,287 | 7,334 | 11,872 | -5,756 | 234 | 577 | -2,399 | 17,486 / 17,953 | 4,418 / 6,331 | 3,537 / 3,797 | 4,677 / 7,195 | 14,462 | 0.74 | 0.84 | 1.03 | no | no |
| 23 | cdr_160 | momentum_er_trend_z_native_32267 | d_x25_T60_cd1 | 121 | 10,749 / 3,287 | 7,774 | 11,002 | -5,756 | -266 | 782 | -2,399 | 17,005 / 18,363 | 4,418 / 6,331 | 3,977 / 3,797 | 3,807 / 7,195 | 14,462 | 0.74 | 0.84 | 1.01 | no | no |
| 24 | renko_28 | trend_heikin_run_29983 | c_t8_s150_cd1 | 97 | 13,676 / 365 | 11,777 | 8,099 | -2,967 | -7,473 | 1,515 | -5,868 | 19,175 / 19,186 | 5,817 / 7,859 | 7,283 / 4,494 | 491 / 7,607 | 15,978 | 0.86 | 1.28 | 0.83 | no | no |
| 25 | swing_pct_5 | levels_vwap_break_36935 | e_t120_s120_T60_cd5 | 137 | 46,512 / 12,386 | 46,210 | 43,181 | 4,150 | -24,463 | 1,645 | 4,337 | 146,871 / 36,136 | 12,531 / 33,981 | 26,826 / 19,384 | 32,478 / 10,703 | 60,941 | 0.76 | 1.20 | 0.95 | no | yes |
| 26 | cdr_160 | momentum_er_trend_z_native_32267 | d_x25_T10_cd1 | 105 | 7,612 / 2,767 | 9,602 | 8,381 | -5,017 | -653 | 2,231 | -805 | 15,446 / 12,064 | 3,802 / 3,810 | 6,810 / 2,792 | 2,691 / 5,690 | 12,462 | 0.61 | 0.90 | 1.38 | no | no |
| 27 | rng_40 | momentum_willr_break_39962 | c_t12_s100_cd1 | 127 | 6,500 / 3,533 | 19,536 | 11,074 | 11,653 | -11,245 | 3,252 | 5,348 | 38,848 / 34,183 | 1,404 / 5,097 | 12,839 / 6,697 | 2,886 / 8,188 | 15,952 | 0.41 | 1.77 | 1.00 | no | yes |
| 28 | mom_14 | manual_cci_go_55560 | e_t40_s120_T60_cd5 | 165 | 33,451 / 8,664 | 54,115 | 25,558 | 22,535 | -6,689 | -12,801 | 3,633 | 109,959 / 49,851 | 11,091 / 22,360 | 35,421 / 18,695 | 4,195 / 21,364 | 48,918 | 0.68 | 0.88 | 0.86 | no | no |
| 29 | dchg_40 | levels_profile_nodes_false_break_native_51317 | c_t12_s150_cd1 | 93 | 13,690 / 2,960 | 6,897 | 9,504 | 19,737 | 2,997 | -1,204 | 11,990 | 57,263 / 9,394 | 5,541 / 8,149 | 4,849 / 2,049 | 7,989 / 1,514 | 16,583 | 0.83 | 0.77 | 1.04 | yes | no |
| 30 | cdr_160 | momentum_er_trend_native_32267 | d_x25_T60_cd1 | 122 | 10,250 / 3,287 | 7,278 | 11,002 | -6,252 | -266 | 782 | -2,399 | 15,540 / 18,363 | 4,418 / 5,831 | 3,482 / 3,797 | 3,807 / 7,195 | 13,951 | 0.73 | 0.83 | 1.01 | no | no |

### 2.3 TABLE: VALUE vs the live NY AM books (true v47 row TL3_DX_NY_SBK4_K1T30, books MF1 MF2 MF4 MF5 at 2-4 lots) and the v47 all-day joint (cells at 1 lot, exact, 42 months, Nov 2025 zero everywhere)
Live NY AM row: L3M 209,442 / DD 78,756, L6M 865,164 / DD 78,756, 2026 863,167, 42m 2,280,660 / DD 113,020 (weekly DD 104,401), foldA 1,181,134, foldB 1,099,526. Joint: L3M 565,387, L6M 1,731,194, 42m 4,578,874 / DD 98,342. Per live book (income / max DD): MF1 L6M 321,222 / 89,559, 42m 1,098,211 / 112,106; MF2 L6M 125,957 / 44,429, 42m 218,857 / 109,856; MF4 L6M 352,686 / 40,389, 42m 591,954 / 139,739; MF5 L6M 65,300 / 24,207, 42m 371,636 / 95,524.

Columns: change vs live in income (L3M, L6M, 42m, foldA = 2023-04..2025-09 pre-selection years), change in max daily DD (L6M and 42m) and in weekly DD (L6M) when the cell is ADDED as an extra book to the NY AM row, and when it REPLACES MF5 (weakest L6M) or MF2; last two columns: ADD to the joint (42m income / change in joint max DD).
| k | row | alone L3M | alone L6M | alone 42m / DD | ADD dL3M | dL6M | d42m | dfoldA | dDD L6M | dDD 42m | dwDD L6M | REPL MF5 dL6M | d42m | dDD 42m | dwDD L6M | REPL MF2 dL6M | d42m | dDD 42m | dwDD L6M | JOINT ADD d42m | dDD 42m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tm20 | 5,244 | 8,257 | 22,369 / 14,453 | 5,243 | 8,258 | 22,368 | 518 | -691 | -680 | -1,036 | -57,042 | -349,268 | 7,973 | 9,149 | -117,700 | -196,489 | 44,340 | 15,621 | 22,368 | -116 |
| 2 | rng_56 | 5,431 | 9,350 | 21,699 / 24,139 | 5,430 | 9,350 | 21,699 | -3,356 | -620 | -262 | -1,707 | -55,950 | -349,937 | 9,652 | 8,479 | -116,608 | -197,158 | 45,320 | 15,966 | 21,700 | -156 |
| 3 | dol_350 | 4,511 | 2,455 | 8,813 / 17,177 | 4,511 | 2,454 | 8,812 | 1,870 | -827 | 236 | -751 | -62,846 | -362,824 | 8,889 | 9,434 | -123,502 | -210,045 | 45,138 | 15,821 | 8,813 | -150 |
| 4 | renko_14 | 15,918 | 56,708 | 176,786 / 28,817 | 15,918 | 56,708 | 176,786 | 73,763 | 793 | 240 | 1,012 | -8,592 | -194,851 | 8,722 | 11,197 | -69,248 | -42,072 | 50,629 | 14,065 | 176,786 | -7,172 |
| 5 | rng_56 | 4,031 | 8,850 | 17,220 / 19,556 | 4,030 | 8,850 | 17,219 | -4,296 | -460 | 338 | -1,267 | -56,450 | -354,417 | 9,327 | 8,919 | -117,108 | -201,638 | 45,584 | 16,206 | 17,220 | -116 |
| 6 | renko_14 | 13,639 | 57,120 | 167,523 / 23,401 | 13,638 | 57,120 | 167,522 | 72,671 | -692 | 1,314 | -1,528 | -8,180 | -204,114 | 11,831 | 8,657 | -68,838 | -51,335 | 48,015 | 15,005 | 167,523 | -7,172 |
| 7 | renko_28 | 6,686 | 11,621 | 69,156 / 10,307 | 6,686 | 11,622 | 69,156 | 38,220 | -2,587 | -280 | -3,527 | -53,678 | -302,481 | 12,367 | 6,658 | -114,336 | -149,702 | 38,034 | 15,727 | 69,156 | -470 |
| 8 | rng_20 | 8,158 | 8,672 | 41,391 / 11,330 | 8,158 | 8,672 | 41,390 | 14,960 | -470 | -2,975 | -1,881 | -56,628 | -330,246 | 5,398 | 8,304 | -117,284 | -177,467 | 43,544 | 15,021 | 41,391 | -236 |
| 9 | rng_14 | 2,287 | 11,358 | 8,576 / 35,285 | 2,287 | 11,358 | 8,576 | -11,799 | -2,116 | 422 | -517 | -53,942 | -363,060 | 9,075 | 9,668 | -114,600 | -210,282 | 46,185 | 15,492 | 8,576 | 0 |
| 10 | tick_500 | 7,719 | 15,161 | 27,037 / 25,828 | 7,719 | 15,162 | 27,036 | -10,608 | -3,961 | 3,123 | -1,577 | -50,138 | -344,600 | 7,730 | 8,608 | -110,796 | -191,821 | 54,749 | 16,385 | 27,037 | 960 |
| 11 | tick_500 | 8,099 | 15,541 | 35,048 / 18,866 | 8,099 | 15,542 | 35,048 | -587 | -3,961 | 1,089 | -1,577 | -49,758 | -336,588 | 9,110 | 8,608 | -110,416 | -183,809 | 54,270 | 16,385 | 35,048 | 960 |
| 12 | tick_500 | 8,099 | 15,541 | 36,687 / 17,466 | 8,099 | 15,542 | 36,687 | 477 | -3,961 | 304 | -1,577 | -49,758 | -334,949 | 9,235 | 8,608 | -110,416 | -182,170 | 53,485 | 16,385 | 36,688 | 960 |
| 13 | tick_500 | 8,099 | 15,541 | 34,637 / 18,772 | 8,099 | 15,542 | 34,636 | -1,138 | -3,961 | 2,054 | -1,577 | -49,758 | -337,000 | 9,480 | 8,608 | -110,416 | -184,221 | 54,969 | 16,385 | 34,637 | 960 |
| 14 | renko_10 | 7,613 | 19,682 | 27,554 / 23,025 | 7,613 | 19,682 | 27,554 | -2,126 | -4,503 | -4,157 | -5,705 | -45,618 | -344,083 | 13,401 | 4,812 | -106,276 | -191,304 | 39,129 | 16,696 | 27,554 | 1,630 |
| 15 | tick_500 | 8,875 | 19,577 | 20,174 / 23,662 | 8,875 | 19,576 | 20,174 | -7,824 | -1,396 | -29 | -1,677 | -45,722 | -351,463 | 9,603 | 8,508 | -106,380 | -198,684 | 44,355 | 15,111 | 20,174 | -776 |
| 16 | cdr_160 | 8,625 | 11,316 | 16,522 / 16,343 | 8,625 | 11,316 | 16,522 | -5,157 | 975 | 117 | 444 | -53,984 | -355,115 | 10,617 | 10,629 | -114,640 | -202,336 | 48,752 | 15,591 | 16,522 | 974 |
| 17 | pnf_10 | 17,218 | 41,769 | 113,832 / 35,982 | 17,218 | 41,768 | 113,831 | 29,284 | -916 | 2,516 | 5,652 | -23,530 | -257,805 | 11,168 | 15,838 | -84,188 | -105,026 | 52,359 | 19,021 | 113,832 | -2,390 |
| 18 | cdr_160 | 8,125 | 10,817 | 15,242 / 16,343 | 8,125 | 10,816 | 15,242 | -5,442 | 975 | 117 | 444 | -54,482 | -356,395 | 10,617 | 10,629 | -115,140 | -203,616 | 48,752 | 15,591 | 15,242 | 974 |
| 19 | vsess_120 | 4,699 | 22,620 | 27,513 / 32,202 | 4,699 | 22,620 | 27,512 | -12,547 | -2,116 | -4,783 | -4,468 | -42,680 | -344,124 | 5,040 | 5,717 | -103,338 | -191,345 | 43,254 | 14,551 | 27,513 | -940 |
| 20 | tick_300 | 9,775 | 21,886 | 44,180 / 36,950 | 9,775 | 21,886 | 44,180 | 3,934 | -1,060 | -3,260 | -2,929 | -43,414 | -327,456 | 12,794 | 6,893 | -104,072 | -174,678 | 45,815 | 14,070 | 44,180 | -1,412 |
| 21 | tib_10000 | 4,651 | 23,531 | 38,207 / 17,757 | 4,651 | 23,530 | 38,207 | 10,055 | -367 | 217 | -3,770 | -41,768 | -333,429 | 9,364 | 6,415 | -102,426 | -180,650 | 43,460 | 16,691 | 38,208 | -940 |
| 22 | cdr_160 | 7,650 | 10,341 | 17,486 / 17,944 | 7,650 | 10,342 | 17,485 | -4,053 | 975 | -214 | 444 | -54,958 | -354,151 | 10,447 | 10,629 | -115,616 | -201,372 | 51,217 | 15,591 | 17,486 | 974 |
| 23 | cdr_160 | 7,650 | 10,341 | 17,005 / 18,354 | 7,650 | 10,342 | 17,005 | -4,818 | 975 | 586 | 444 | -54,958 | -354,631 | 10,007 | 10,629 | -115,616 | -201,852 | 51,918 | 15,591 | 17,006 | 974 |
| 24 | renko_28 | 7,788 | 14,162 | 19,175 / 19,031 | 7,788 | 14,162 | 19,175 | -11,398 | -465 | -299 | -976 | -51,138 | -352,462 | 9,770 | 9,209 | -111,796 | -199,683 | 45,582 | 15,576 | 19,175 | -466 |
| 25 | swing_pct_5 | 14,855 | 56,208 | 146,871 / 36,136 | 14,855 | 56,208 | 146,870 | 33,693 | -3,976 | -6,154 | -6,172 | -9,092 | -224,766 | 2,499 | -1,767 | -69,750 | -71,987 | 33,682 | 17,930 | 146,871 | -2,420 |
| 26 | cdr_160 | 6,193 | 8,924 | 15,446 / 12,064 | 6,193 | 8,924 | 15,446 | -4,893 | 975 | -813 | -116 | -56,376 | -356,190 | 10,298 | 10,069 | -117,034 | -203,412 | 49,977 | 16,086 | 15,446 | 0 |
| 27 | rng_40 | 1,019 | 8,974 | 38,848 / 34,070 | 1,019 | 8,974 | 38,848 | 11,606 | 804 | -1,028 | 1,662 | -56,326 | -332,789 | 8,377 | 11,847 | -116,984 | -180,010 | 50,589 | 15,492 | 38,848 | -236 |
| 28 | mom_14 | 14,095 | 41,245 | 109,959 / 48,560 | 14,095 | 41,244 | 109,958 | 21,250 | -806 | 6,840 | -4,232 | -24,054 | -261,678 | 7,760 | 4,486 | -84,712 | -108,899 | 56,266 | 13,236 | 109,959 | -776 |
| 29 | dchg_40 | 3,010 | 13,925 | 57,263 / 8,689 | 3,010 | 13,926 | 57,262 | 32,150 | -1,031 | -2,257 | -2,822 | -51,374 | -314,374 | 8,892 | 7,364 | -112,032 | -161,595 | 47,586 | 15,021 | 57,264 | -236 |
| 30 | cdr_160 | 7,150 | 9,842 | 15,540 / 18,354 | 7,150 | 9,842 | 15,540 | -5,289 | 975 | 586 | 444 | -55,458 | -356,096 | 10,007 | 10,629 | -116,116 | -203,318 | 51,918 | 15,591 | 15,540 | 974 |

### 2.4 TABLE: BASKETS (exact, 1 lot per cell, one cell per distinct bar row + trigger, ranked on fold A 2023-04..2025-09 return/DD; equal and inverse-DD lots with the same total lots)
| N | lots | basket alone: L3M / L6M / foldB / 42m income | alone max DD (L6M / foldB / 42m) | weekly DD foldB | NY AM + basket: L6M / 42m income, 42m max DD (live 113,020) | joint + basket: L6M / 42m income, 42m max DD (live 98,342) |
|---|---|---|---|---|---|---|
| 5 | eq | 47,411 / 148,047 / 280,353 / 512,118 | 15,129 / 29,585 / 54,286 | 25,761 | 1,013,211 / 2,792,778, 113,732 | 1,879,241 / 5,090,992, 90,438 |
| 5 | invdd | 37,723 / 104,608 / 209,800 / 400,293 | 11,274 / 17,640 / 29,815 | 17,563 | 969,773 / 2,680,952, 106,246 | 1,835,803 / 4,979,168, 94,978 |
| 10 | eq | 99,251 / 319,773 / 622,180 / 959,835 | 13,459 / 31,865 / 112,249 | 18,216 | 1,184,937 / 3,240,494, 141,746 | 2,050,967 / 5,538,709, 121,734 |
| 10 | invdd | 80,109 / 242,034 / 473,488 / 797,561 | 11,720 / 21,218 / 70,107 | 18,234 | 1,107,198 / 3,078,221, 120,311 | 1,973,228 / 5,376,436, 119,275 |
| 20 | eq | 165,886 / 448,060 / 872,903 / 1,182,913 | 12,835 / 32,672 / 148,274 | 22,535 | 1,313,225 / 3,463,572, 163,284 | 2,179,254 / 5,761,786, 125,046 |
| 20 | invdd | 147,252 / 368,928 / 728,612 / 1,050,227 | 11,241 / 26,244 / 110,645 | 18,399 | 1,234,093 / 3,330,886, 143,713 | 2,100,123 / 5,629,101, 123,780 |

### 2.5 TABLE: BASKET vs RANDOM both-mode basket and vs SHIFTED-NULL basket (TAPE lists of the same cells, 1 lot, fee in; random pool = 300 random both-mode NY AM cells that meet the >= 1/session floor in all three periods but do NOT pass pass-60 (150 per server); null = the same cells with the signals shifted +1..+21 calendar days (cell-specific day-shift, 21 shifts; resolution 1/21 = 5%), same cells, same lots)
| N | lots | real tape basket foldB / L6M / L3M | random baskets median foldB / L6M / L3M | share of random >= real foldB / L6M / L3M | null median foldA / foldB / L6M / L3M | share of null >= real foldA / foldB / L6M / L3M | share of null >= real on foldB income / weekly DD | real foldB weekly DD (tape) vs null median |
|---|---|---|---|---|---|---|---|---|
| 5 | eq | 333,099 / 198,483 / 52,288 | 16,376 / 51,597 / 16,937 | 0.0% / 1.4% / 14.6% | -21,606 / -4,388 / -22,043 / -13,101 | 0% / 0% / 0% / 0% | 0% | 39,057 vs 55,124 |
| 5 | invdd | 257,459 / 151,699 / 47,240 | 26,560 / 58,263 / 18,385 | 0.4% / 6.0% / 17.6% | -22,639 / -489 / -12,266 / -9,165 | 0% / 0% / 0% / 0% | 0% | 26,934 vs 36,523 |
| 10 | eq | 705,799 / 425,801 / 127,345 | 40,970 / 114,420 / 39,476 | 0.0% / 0.0% / 4.4% | -48,538 / -19,947 / -45,137 / -30,655 | 0% / 0% / 0% / 0% | 0% | 46,857 vs 81,176 |
| 10 | invdd | 555,942 / 336,551 / 104,712 | 37,211 / 109,781 / 38,853 | 0.0% / 0.5% / 8.9% | -55,764 / 6,843 / -18,695 / -24,118 | 0% / 0% / 0% / 0% | 0% | 39,103 vs 62,002 |
| 20 | eq | 1,036,585 / 616,043 / 206,028 | 82,891 / 218,716 / 78,638 | 0.0% / 0.1% / 3.2% | -76,925 / -22,610 / -44,302 / -39,845 | 0% / 0% / 0% / 0% | 0% | 27,420 vs 108,919 |
| 20 | invdd | 883,491 / 522,470 / 183,729 | 72,399 / 219,361 / 74,383 | 0.0% / 0.9% / 5.0% | -94,565 / -37,116 / -39,030 / -31,210 | 0% / 0% / 0% / 0% | 0% | 25,054 vs 89,297 |

### 2.6 READING (NY AM)
- Replacement is not comparable at 1 lot: the live NY AM books run at 2-4 lots (average MF1 3.9, MF2 3.4, MF4 3.8, MF5 2.3 in 2026-06), so "replace" columns show a large income loss by construction. Linear scale-up (EX_STACK section 1 convention, approximation, caps and sizer ignored) of the best cell, k4 renko_14 FVG retest e_t60_s120: x2.3 gives L6M +130k vs MF5 +65k, 42 months +407k vs MF5 +372k, max DD 66k vs 95.5k; x3.4 against MF2: 42m +610k vs +219k, DD 99k vs 110k. No other cell comes close to that (next: k25 swing_pct_5 42m +147k DD 36k, k17 pnf_10 +114k DD 36k, k28 mom_14 +110k DD 49k).
- As an ADDED extra book at 1 lot, k4 and k6 (both renko_14 FVG retest) add L6M +57k, 42 months +177k / +168k, and lower the all-day joint max DD by $7.2k (joint DD 98.3k -> 91.2k); the other 28 cells add +9k..+147k over 42 months with joint max DD change from -2.4k to +1.6k, i.e. no systematic drawdown change. The renko_14 pair is one idea (same trigger FVG retest, two filter sets, 2,172 / 2,456 tape trades).
- Pre-selection years: foldA (2023-04..2025-09) of the baskets is positive (N=5 +232k, N=10 +338k, N=20 +310k equal lots) but at 54k / 112k / 148k max DD; 24 of 30 cells lose money in P3 or P4 (19 in P3, 16 in P4). The recent-window pick works on NQ's NY AM trend structure of 2025-26 (the long-only twin of all this is the known long-book-in-disguise issue, here controlled by the 35-65% balance filter).
- BASKET vs RANDOM / NULL (tape): the real baskets beat every shifted-null basket on every window and size (0 of 21 null baskets reach the real income in foldA, foldB, L6M or L3M; real foldB weekly DD is below the null median, 27k vs 109k at N=20; resolution 5%). Against random both-mode floor cells (not pass-60) the real baskets beat 99.6-100% of random on foldB, 94-100% on L6M, and 82-97% on L3M (share of random >= real 3-18% at L3M; N=5 equal 14.6%, N=5 inverse-DD 17.6%), i.e. in the last three months the 5-cell baskets are not distinguishable from random both-mode baskets. The null baskets are NOT zero: foldA null medians are negative (-22k to -95k) because day-shifted signals trade the same sessions, but the fixed brackets lose; this makes the null a strong reference for these cells and the real baskets clear it.
- Exact vs tape: the exact engine takes ~69% of the P0 tape trades and 77% of P0 net (P1 95%, P2 100%, 42 months 105%); the tape baskets above overstate the L3M / L6M recent edge by roughly the P0 ratio. The exact baskets in 2.4 are the headline numbers.

## 3. LONDON AND NY PM BOTH-SIDED, REFRESHED WITH SERVER C (item 3)
Counts, balanced both-mode pass-60 (long share 35-65% in each of P0, P1, P2): London D only -> C+D: >= 0.5/session 375 -> 960, >= 1 43 -> 224, >= 2 13 -> 66, >= 4 4 -> 16. NY PM D only -> C+D: >= 0.5 1,316 -> 4,057, >= 1 465 -> 1,314, >= 2 130 -> 382, >= 4 35 -> 101. Cell counts read: London 603,545 (C) + D, NY PM 278,885 (C) + D. Tape, 1 lot, fee in; exact not run; no null; same pre-selection caveat (ranking window starts 19 days before P0).

### London (C + D): both-mode, pass-60, long share 35-65% in each of P0, P1, P2 (balanced). Balanced passers by floor (trades per session in P0, P1 and P2 each): >= 0.5: 960, >= 1: 224, >= 2: 66, >= 4: 16. Shorts lose in all three periods (long book in disguise): 18 of 960 at >= 0.5.

#### London, balanced >= 1 / session, top 15 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tib_10000 | manual_macd_sigcross_native_64413_both_INV | dlt+B_psar | e_t60_s60_T0_cd5 | 163 (58%) | 22,418 | 6,786 | 3.3 | 9,896 / 12,522 | 144 (59%) | 17,270 | 12,796 / 4,474 | 136 (60%) | 17,348 | 8,707 / 8,641 | -9,275 | -10,113 | -10,171 | 12,240 | no |
| 2 | tm30 | xmarket_rates_with_ZN_30847_both_INV | L2_swp+vr800_1.3+B_supertrend | e_t60_s120_T0_cd5 | 138 (57%) | 28,278 | 9,197 | 3.1 | 18,884 / 9,394 | 164 (52%) | 21,884 | 15,813 / 6,072 | 142 (46%) | 24,338 | 12,260 / 12,079 | -10,217 | 8,770 | 6,302 | 20,465 | no |
| 3 | tm420 | momentum_stoch_zone_break_native_63523_both_INV | B_macd&B_adx_di+L2_ofi5 | c_t12_s150_cd1 | 135 (51%) | 8,700 | 3,011 | 2.9 | 6,375 / 2,325 | 155 (48%) | 8,939 | 7,310 / 1,629 | 153 (44%) | 7,327 | 7,604 / -277 | 6,061 | 12,070 | 3,990 | 6,930 | no |
| 4 | time_m_7 | levels_fib5_reject_20990_both_INV | B_psar&B_ma_kama+vwap+L2_ofi5 | c_t12_s100_cd1 | 149 (60%) | 11,208 | 4,958 | 2.3 | 4,916 / 6,292 | 148 (54%) | 10,305 | 4,046 / 6,259 | 173 (54%) | 6,871 | 7,364 / -493 | -3,233 | -12,720 | 6,538 | 8,583 | no |
| 5 | wrenko_10 | trend_ma_hma_price_native_29345_both_INV | B_adx_di&B_heikin+vwap+ema200 | d_x25_T60_cd1 | 175 (54%) | 9,362 | 4,180 | 2.2 | 4,765 / 4,597 | 199 (61%) | 9,006 | 1,501 / 7,505 | 136 (56%) | 6,404 | 2,158 / 4,246 | -11,577 | -5,279 | -5,668 | 5,487 | no |
| 6 | vsess_200 | xmarket_rates_with_ZB_19780_both_INV | ema500+vr1000_1.3+B_hma_turn | e_t120_s120_T0_cd5 | 159 (56%) | 23,702 | 11,882 | 2.0 | 13,989 / 9,714 | 161 (55%) | 22,590 | 7,455 / 15,135 | 140 (59%) | 17,217 | 10,702 / 6,516 | -14,099 | 3,367 | -809 | 9,920 | no |
| 7 | vsess_300 | levels_round_retest_12339_both_WITH | bare | e_t120_s60_T0_cd5 | 370 (49%) | 37,454 | 21,165 | 1.8 | 14,739 / 22,715 | 265 (51%) | 70,668 | 45,932 / 24,735 | 170 (52%) | 28,202 | 13,685 / 14,518 | -23,444 | -26,355 | -21,948 | 35,659 | no |
| 8 | dib_2000 | book_imb_delta_fade_46390_both_WITH | K3of5[supertrend,macd,ma_ema,psar,adx_di]+vwap+ema200+vr800_1.3+dlt+L2_imb5 | c_t8_s100_cd1 | 185 (57%) | 7,293 | 4,226 | 1.7 | 4,673 / 2,620 | 197 (46%) | 8,528 | 4,165 / 4,363 | 152 (50%) | 5,175 | 592 / 4,584 | -5,420 | -1,640 | -8,051 | 4,408 | no |
| 9 | renko_14 | book_sweep_resil_follow_73686_both_WITH | bare | e_t60_s120_T60_cd5 | 412 (50%) | 18,782 | 11,782 | 1.6 | 17,338 / 1,444 | 453 (50%) | 12,227 | 9,598 / 2,629 | 374 (47%) | 17,199 | 14,358 / 2,841 | -5,995 | -10,436 | -16,021 | 21,138 | no |
| 10 | renko_56 | book_ice_follow_38572_both_WITH | bare | e_t60_s30_T60_cd5 | 197 (54%) | 10,565 | 7,262 | 1.5 | 10,274 / 290 | 193 (49%) | 7,063 | 4,137 / 2,926 | 164 (48%) | 7,967 | -2,508 / 10,475 | -10,157 | 518 | -7,191 | -1,869 | no |
| 11 | vsess_120 | levels_opens_false_break_native_16517_both_WITH | ema100+vr800_1.5+dlt+B_adx_di | c_t12_s60_cd1 | 146 (55%) | 8,477 | 6,145 | 1.4 | 7,429 / 1,048 | 167 (55%) | 8,961 | 5,866 / 3,095 | 153 (54%) | 8,181 | 6,320 / 1,861 | -7,456 | -9,204 | -2,387 | -2,894 | no |
| 12 | vsess_120 | levels_opens_false_break_native_16517_both_WITH | bare | e_t60_s30_T0_cd5 | 281 (53%) | 10,952 | 7,957 | 1.4 | 869 / 10,083 | 259 (49%) | 20,754 | 3,000 / 17,753 | 197 (53%) | 19,965 | 18,919 / 1,045 | -5,698 | -10,541 | -10,207 | 3,660 | no |
| 13 | mom_40 | book_imb_delta_fade_26778_both_WITH | bare | e_t120_s30_T0_cd5 | 221 (48%) | 14,035 | 12,142 | 1.2 | 7,642 / 6,393 | 236 (45%) | 29,648 | 14,489 / 15,159 | 167 (53%) | 15,896 | 11,633 / 4,263 | -15,746 | 3,992 | -11,365 | -3,727 | no |
| 14 | vsess_50 | xmarket_commod_against_CL_78666_both_WITH | bare | e_t40_s120_T0_cd5 | 202 (51%) | 12,496 | 10,912 | 1.1 | 9,788 / 2,707 | 167 (46%) | 24,474 | 12,166 / 12,307 | 158 (57%) | 10,311 | 7,180 / 3,132 | -4,978 | 4,149 | -4,929 | 6,783 | no |
| 15 | vsess_300 | levels_round_retest_12339_both_WITH | bare | e_t60_s60_T0_cd5 | 520 (49%) | 22,261 | 19,684 | 1.1 | 9,137 / 13,123 | 370 (55%) | 60,325 | 24,591 / 35,735 | 210 (54%) | 28,031 | 16,282 / 11,749 | -37,925 | -22,181 | -17,414 | 33,478 | no |

#### London, balanced >= 2 / session, top 10 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | renko_14 | book_sweep_resil_follow_73686_both_WITH | bare | e_t60_s120_T60_cd5 | 412 (50%) | 18,782 | 11,782 | 1.6 | 17,338 / 1,444 | 453 (50%) | 12,227 | 9,598 / 2,629 | 374 (47%) | 17,199 | 14,358 / 2,841 | -5,995 | -10,436 | -16,021 | 21,138 | no |
| 2 | tm60 | xmarket_rates_with_ZN_30847_both_WITH | bare | e_t40_s60_T0_cd5 | 932 (51%) | 17,692 | 16,252 | 1.1 | 10,847 / 6,845 | 717 (50%) | 31,562 | 18,991 / 12,572 | 413 (54%) | 22,790 | 18,469 / 4,321 | 6,908 | 12,319 | -16,882 | 6,293 | no |
| 3 | dchg_20 | momentum_libosc_stochrsi_80387_both_WITH | bare | e_t60_s60_T60_cd5 | 716 (50%) | 17,876 | 18,176 | 1.0 | 8,341 / 9,535 | 662 (52%) | 18,155 | 30,210 / -12,056 | 549 (50%) | 20,457 | 4,989 / 15,468 | -6,907 | 9,537 | -3,298 | 6,428 | no |
| 4 | vsess_120 | levels_opens_false_break_native_16517_both_WITH | bare | e_t40_s30_T60_cd5 | 311 (52%) | 9,438 | 10,273 | 0.9 | -2,064 / 11,502 | 305 (52%) | 15,204 | -1,762 / 16,966 | 284 (51%) | 5,785 | 8,665 / -2,881 | -6,952 | -12,495 | 2,860 | 4,845 | no |
| 5 | mrenko_20 | book_pslope_fade_11561_both_WITH | bare | e_t20_s120_T60_cd5 | 387 (54%) | 9,192 | 11,077 | 0.8 | 8,854 / 338 | 395 (52%) | 19,539 | 15,006 / 4,533 | 279 (48%) | 13,545 | 14,803 / -1,259 | -15,906 | 939 | -9,714 | 6,417 | no |
| 6 | mrenko_20 | book_pslope_fade_11561_both_WITH | bare | d_x25_T10_cd1 | 541 (54%) | 5,224 | 7,072 | 0.7 | 12,108 / -6,884 | 554 (53%) | 3,144 | 5,478 / -2,334 | 403 (52%) | 4,484 | 2,587 / 1,897 | -6,436 | -4,810 | -2,415 | 8,927 | no |
| 7 | dltor_B320 | levels_zones_break_63797_both_WITH | bare | c_t12_s60_cd1 | 309 (51%) | 5,199 | 7,057 | 0.7 | 1,797 / 3,402 | 301 (48%) | 4,838 | 5,771 / -933 | 312 (54%) | 11,530 | 12,172 / -642 | -3,745 | -5,028 | -1,480 | -2,432 | no |
| 8 | mrenko_20 | book_pslope_fade_11561_both_WITH | bare | d_x25_T35_cd1 | 525 (54%) | 6,215 | 8,995 | 0.7 | 9,540 / -3,325 | 534 (52%) | 11,428 | 9,859 / 1,568 | 369 (52%) | 7,471 | 7,181 / 290 | -18,014 | -5,092 | -7,308 | 11,611 | no |
| 9 | dchg_20 | momentum_libosc_stochrsi_80387_both_WITH | bare | e_t20_s120_T60_cd5 | 885 (52%) | 12,559 | 18,984 | 0.7 | 10,428 / 2,132 | 863 (52%) | 11,751 | 25,753 / -14,002 | 644 (51%) | 7,963 | 7,340 / 623 | 14,749 | -8,402 | 330 | 28,278 | no |
| 10 | rng_20 | book_pslope_fade_sm_35822_both_INV | bare | e_t120_s60_T60_cd5 | 813 (47%) | 12,167 | 18,912 | 0.6 | 3,844 / 8,323 | 755 (50%) | 25,000 | 34,535 / -9,535 | 681 (47%) | 12,501 | 6,433 / 6,068 | 25,986 | 3,776 | 5,296 | 7,511 | no |

#### London, balanced >= 4 / session, top 8 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | dchg_20 | momentum_libosc_stochrsi_80387_both_WITH | bare | e_t60_s60_T60_cd5 | 716 (50%) | 17,876 | 18,176 | 1.0 | 8,341 / 9,535 | 662 (52%) | 18,155 | 30,210 / -12,056 | 549 (50%) | 20,457 | 4,989 / 15,468 | -6,907 | 9,537 | -3,298 | 6,428 | no |
| 2 | dchg_20 | momentum_libosc_stochrsi_80387_both_WITH | bare | e_t20_s120_T60_cd5 | 885 (52%) | 12,559 | 18,984 | 0.7 | 10,428 / 2,132 | 863 (52%) | 11,751 | 25,753 / -14,002 | 644 (51%) | 7,963 | 7,340 / 623 | 14,749 | -8,402 | 330 | 28,278 | no |
| 3 | rng_20 | book_pslope_fade_sm_35822_both_INV | bare | e_t120_s60_T60_cd5 | 813 (47%) | 12,167 | 18,912 | 0.6 | 3,844 / 8,323 | 755 (50%) | 25,000 | 34,535 / -9,535 | 681 (47%) | 12,501 | 6,433 / 6,068 | 25,986 | 3,776 | 5,296 | 7,511 | no |
| 4 | vsess_200 | xmarket_rates_with_ZB_19780_both_WITH | bare | e_t40_s120_T60_cd5 | 729 (51%) | 14,396 | 24,507 | 0.6 | -3,195 / 17,590 | 689 (49%) | 8,994 | 14,680 / -5,687 | 659 (53%) | 19,530 | 16,254 / 3,276 | -31,342 | 4,714 | -8,379 | -10,363 | no |
| 5 | tick_300 | book_micro_follow_sm_40465_both_INV | bare | e_t120_s30_T60_cd5 | 704 (53%) | 6,830 | 15,635 | 0.4 | 17,084 / -10,253 | 590 (51%) | 8,107 | 12,272 / -4,165 | 532 (49%) | 5,265 | 2,970 / 2,295 | -7,753 | -22,015 | -235 | 7,954 | no |
| 6 | mom_20 | xmarket_rates_with_ZB_19780_both_WITH | bare | e_t40_s30_T60_cd5 | 736 (52%) | 5,789 | 13,413 | 0.4 | -4,380 / 10,169 | 762 (49%) | 13,403 | 15,891 / -2,488 | 591 (51%) | 12,036 | 4,696 / 7,341 | -14,755 | -16,476 | 12,788 | 11,306 | no |
| 7 | tm20 | xmarket_rates_with_ZN_30847_both_WITH | bare | e_t20_s60_T0_cd5 | 1753 (50%) | 14,531 | 34,407 | 0.4 | 8,519 / 6,012 | 1329 (52%) | 25,520 | 17,821 / 7,698 | 794 (49%) | 14,600 | 19,743 / -5,144 | -22,459 | -361 | -26,449 | -759 | no |
| 8 | tm60 | xmarket_rates_with_ZN_30847_both_WITH | bare | e_t60_s120_T60_cd5 | 870 (50%) | 10,583 | 27,818 | 0.4 | 15,615 / -5,032 | 837 (53%) | 9,087 | 22,215 / -13,128 | 819 (50%) | 7,906 | 10,273 / -2,367 | -30,894 | 486 | -25,953 | -24,073 | YES |
### NY PM (C + D): both-mode, pass-60, long share 35-65% in each of P0, P1, P2 (balanced). Balanced passers by floor (trades per session in P0, P1 and P2 each): >= 0.5: 4057, >= 1: 1314, >= 2: 382, >= 4: 101. Shorts lose in all three periods (long book in disguise): 14 of 4057 at >= 0.5.

#### NYPM, balanced >= 1 / session, top 15 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | vol_4000 | book_ice_follow_56495_both_INV | B_adx_di&B_heikin+L2_ofi5 | e_t60_s120_T0_cd5 | 130 (52%) | 33,673 | 5,608 | 6.0 | 13,614 / 20,059 | 173 (52%) | 31,419 | 5,724 / 25,695 | 191 (52%) | 21,121 | 14,403 / 6,718 | 3,873 | -30,627 | 6,310 | 22,817 | no |
| 2 | renko_80 | book_ice_follow_56495_both_WITH | vr100_1.2+B_psar | c_t12_s150_cd1 | 142 (60%) | 17,426 | 3,200 | 5.4 | 9,036 / 8,391 | 172 (54%) | 19,490 | 11,880 / 7,610 | 164 (45%) | 10,677 | 6,226 / 4,451 | -23,672 | -4,530 | -26,414 | 7,780 | no |
| 3 | cusum_40 | tape_libvol_adline_74576_both_INV | vr800_1+dlt+B_psar | c_t12_s150_cd1 | 158 (51%) | 15,733 | 3,010 | 5.2 | 8,714 / 7,019 | 295 (44%) | 10,361 | 6,972 / 3,389 | 212 (51%) | 12,377 | 8,914 / 3,463 | 317 | -4,075 | 4,588 | 8,477 | no |
| 4 | vrb_240 | levels_fvg5_false_break_native_51317_both_WITH | B_supertrend&B_adx_di+L2_micmid | c_t8_s150_cd1 | 153 (50%) | 13,959 | 2,695 | 5.2 | 7,415 / 6,544 | 202 (52%) | 11,608 | 6,522 / 5,086 | 227 (44%) | 9,012 | 10,446 / -1,434 | 6,085 | 1,292 | -2,916 | 12,148 | no |
| 5 | time_m_10 | bands_avwap0930_fade_0930_native_35136_both_WITH | bare | e_t20_s60_T0_cd5 | 163 (47%) | 12,996 | 2,517 | 5.2 | -2,652 / 15,647 | 171 (49%) | 13,308 | 9,613 / 3,695 | 156 (47%) | 18,270 | 7,586 / 10,684 | -737 | 3,834 | 884 | 4,051 | no |
| 6 | time_m_10 | bands_avwap0930_fade_0930_native_30200_both_WITH | bare | e_t20_s120_T0_cd5 | 158 (46%) | 20,927 | 4,056 | 5.2 | 8,555 / 12,372 | 163 (50%) | 17,914 | 12,241 / 5,673 | 151 (47%) | 18,733 | 7,615 / 11,118 | -4,221 | 5,203 | -3,862 | 5,764 | no |
| 7 | frenko_28 | momentum_stoch_revert_20468_both_INV | vwap+ema500+dlt+B_macd | c_t12_s150_cd1 | 141 (43%) | 15,525 | 3,011 | 5.2 | 7,916 / 7,609 | 232 (44%) | 9,405 | 3,370 / 6,035 | 211 (39%) | 14,906 | 4,623 / 10,283 | 4,553 | 9,761 | 14,222 | 12,791 | no |
| 8 | time_s_5 | bands_atrchan_break_ext_66058_both_WITH | B_supertrend&B_heikin | e_t120_s120_T0_cd5 | 342 (51%) | 73,090 | 14,237 | 5.1 | 8,657 / 64,432 | 259 (47%) | 47,217 | 26,696 / 20,521 | 216 (52%) | 61,186 | 32,866 / 28,320 | -36,587 | 25,154 | -43,081 | 43,971 | no |
| 9 | time_m_10 | bands_avwap0930_fade_0930_native_73401_both_WITH | dlt | c_t12_s150_cd1 | 159 (43%) | 15,834 | 3,222 | 4.9 | 5,693 / 10,141 | 170 (46%) | 15,001 | 13,823 / 1,178 | 161 (45%) | 11,102 | 3,534 / 7,567 | -11,921 | 2,492 | -12,367 | 1,029 | no |
| 10 | urenko_14 | bands_atrchan_break_ext_native_17699_both_WITH | B_ma_ema&B_adx_di+L2_micmid | e_t60_s120_T0_cd5 | 164 (49%) | 39,120 | 8,164 | 4.8 | 6,008 / 33,112 | 288 (48%) | 31,522 | 17,858 / 13,664 | 249 (54%) | 46,018 | 19,509 / 26,509 | 52,549 | 21,974 | 30,712 | 14,623 | no |
| 11 | cusum_40 | tape_libvol_adline_74576_both_INV | B_macd&B_heikin+L2_micmid | e_t120_s120_T0_cd5 | 134 (50%) | 51,118 | 11,037 | 4.6 | 13,933 / 37,185 | 185 (54%) | 31,649 | 7,874 / 23,774 | 154 (51%) | 48,249 | 21,570 / 26,680 | 1,220 | 29,501 | 9,386 | 44,119 | no |
| 12 | vol_350 | levels_stack_break_native_31322_both_INV | L2_swp+vr800_1.3 | e_t40_s120_T60_cd5 | 326 (44%) | 42,010 | 9,082 | 4.6 | 8,386 / 33,625 | 345 (49%) | 39,039 | 19,693 / 19,346 | 331 (46%) | 25,918 | 6,353 / 19,566 | -13,181 | -15,471 | -21,680 | 28,211 | no |
| 13 | wrenko_20 | trend_ma_sma_cross_34820_both_INV | vr800_1+dlt | e_t40_s120_T0_cd5 | 137 (52%) | 30,740 | 6,713 | 4.6 | 10,208 / 20,532 | 171 (49%) | 18,895 | 16,427 / 2,468 | 161 (53%) | 23,726 | 11,570 / 12,156 | -3,770 | -13,417 | -4,788 | 6,346 | no |
| 14 | vrb_240 | bands_atrchan_break_ext_40590_both_INV | B_ma_ema&B_ma_kama+L2_ofi5 | e_t120_s120_T0_cd5 | 227 (48%) | 54,380 | 12,141 | 4.5 | 23,311 / 31,069 | 232 (49%) | 46,024 | 14,170 / 31,853 | 190 (50%) | 48,026 | 20,954 / 27,072 | 24,883 | -7,039 | -7,943 | 52,540 | no |
| 15 | time_m_10 | bands_avwap0930_fade_0930_native_86192_both_WITH | bare | e_t20_s120_T60_cd5 | 164 (48%) | 17,806 | 4,001 | 4.5 | 6,602 / 11,204 | 168 (48%) | 11,742 | 10,182 / 1,560 | 160 (46%) | 15,183 | 5,532 / 9,652 | -1,827 | 9,746 | -2,081 | 2,830 | no |

#### NYPM, balanced >= 2 / session, top 10 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | vol_350 | levels_stack_break_native_31322_both_INV | L2_swp+vr800_1.3 | e_t40_s120_T60_cd5 | 326 (44%) | 42,010 | 9,082 | 4.6 | 8,386 / 33,625 | 345 (49%) | 39,039 | 19,693 / 19,346 | 331 (46%) | 25,918 | 6,353 / 19,566 | -13,181 | -15,471 | -21,680 | 28,211 | no |
| 2 | vol_750 | momentum_stoch_revert_native_20468_both_INV | B_supertrend&B_psar+vwap+ema200+L2_ofi5 | c_t12_s100_cd1 | 270 (51%) | 12,423 | 3,905 | 3.2 | 6,856 / 5,567 | 318 (55%) | 12,413 | 1,642 / 10,770 | 322 (52%) | 7,560 | -2,784 / 10,345 | -10,943 | -11,163 | -4,856 | 14,023 | no |
| 3 | time_s_5 | bands_atrchan_break_ext_66058_both_WITH | ema500+lb100+vr800_1.3+B_heikin | c_t12_s150_cd1 | 360 (47%) | 21,035 | 6,782 | 3.1 | 7,771 / 13,264 | 324 (49%) | 12,887 | -703 / 13,590 | 290 (48%) | 16,508 | 18,762 / -2,253 | -16,789 | 6,883 | -10,188 | 6,238 | no |
| 4 | tick_3200 | manual_macd_sigcross_native_24075_both_WITH | bare | e_t60_s60_T0_cd5 | 464 (50%) | 28,479 | 10,355 | 2.8 | 15,342 / 13,137 | 399 (52%) | 31,016 | 3,330 / 27,686 | 337 (51%) | 20,386 | 14,633 / 5,753 | -13,268 | 3,014 | -11,523 | 17,483 | no |
| 5 | vol_350 | levels_stack_break_native_96666_both_WITH | B_ma_ema&B_psar+L2_micmid | c_t12_s100_cd1 | 411 (54%) | 20,851 | 8,308 | 2.5 | 5,302 / 15,548 | 517 (49%) | 12,913 | 2,436 / 10,477 | 525 (45%) | 12,757 | 8,272 / 4,485 | -4,307 | 3,106 | -5,431 | 17,693 | no |
| 6 | swing_atr_0.1 | tape_vpin_fade_native_40536_both_WITH | bare | c_t12_s60_cd1 | 780 (49%) | 26,186 | 10,567 | 2.5 | 10,502 / 15,684 | 938 (50%) | 17,122 | -4,827 / 21,949 | 682 (47%) | 17,651 | 3,465 / 14,186 | -29,697 | -2,787 | -19,666 | 4,465 | no |
| 7 | dol_500 | trend_ma_hma_cross_32184_both_WITH | bare | e_t120_s60_T0_cd5 | 529 (50%) | 46,802 | 19,476 | 2.4 | 12,488 / 34,314 | 413 (49%) | 39,375 | 25,714 / 13,661 | 304 (59%) | 46,598 | 31,100 / 15,499 | -9,290 | 39,573 | -41,629 | 37,776 | no |
| 8 | dlt_100 | levels_vwap_reject_13953_both_WITH | bare | e_t40_s60_T0_cd5 | 381 (51%) | 19,555 | 8,934 | 2.2 | -4,258 / 23,813 | 334 (50%) | 16,498 | -558 / 17,056 | 279 (49%) | 18,984 | 6,809 / 12,174 | 36,418 | -11 | 4,842 | 13,402 | no |
| 9 | swing_atr_0.1 | tape_vpin_fade_native_40536_both_WITH | bare | c_t8_s100_cd1 | 853 (51%) | 15,589 | 7,507 | 2.1 | 6,983 / 8,606 | 1034 (50%) | 24,210 | -3,475 / 27,685 | 773 (46%) | 12,652 | -466 / 13,118 | -34,791 | -7,914 | -6,913 | 7,207 | no |
| 10 | vrb_240 | levels_fvg5_false_break_native_51317_both_WITH | K3of5[supertrend,macd,ma_ema,psar,adx_di]+L2_micmid | c_t8_s150_cd1 | 265 (46%) | 9,025 | 4,610 | 2.0 | 2,679 / 6,346 | 338 (53%) | 11,726 | 10,651 / 1,075 | 366 (48%) | 7,959 | 12,196 / -4,237 | 538 | -900 | 2,142 | 11,567 | no |

#### NYPM, balanced >= 4 / session, top 8 (identical streams removed)

| # | row | trigger | filter set | bracket | P0 n (long%) | P0 net$ | P0 DD$ | R/DD | P0 longs / shorts net$ | P1 n (long%) | P1 net$ | P1 longs / shorts net$ | P2 n (long%) | P2 net$ | P2 longs / shorts net$ | P3 net$ | P4 net$ | NQ Q 2025-01..03 net$ | NQ Q 2026-04..06 net$ | shorts lose all 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | swing_atr_0.1 | tape_vpin_fade_native_40536_both_WITH | bare | c_t12_s60_cd1 | 780 (49%) | 26,186 | 10,567 | 2.5 | 10,502 / 15,684 | 938 (50%) | 17,122 | -4,827 / 21,949 | 682 (47%) | 17,651 | 3,465 / 14,186 | -29,697 | -2,787 | -19,666 | 4,465 | no |
| 2 | swing_atr_0.1 | tape_vpin_fade_native_40536_both_WITH | bare | c_t8_s100_cd1 | 853 (51%) | 15,589 | 7,507 | 2.1 | 6,983 / 8,606 | 1034 (50%) | 24,210 | -3,475 / 27,685 | 773 (46%) | 12,652 | -466 / 13,118 | -34,791 | -7,914 | -6,913 | 7,207 | no |
| 3 | tick_300 | tape_speed_follow_47429_both_INV | bare | e_t40_s60_T0_cd5 | 1060 (49%) | 41,911 | 22,311 | 1.9 | 9,200 / 32,711 | 900 (51%) | 44,414 | 21,736 / 22,678 | 652 (48%) | 29,006 | 7,623 / 21,383 | -61,480 | -16,471 | -30,401 | -7,069 | no |
| 4 | tm30 | tape_div_conf_fade_92534_both_WITH | bare | e_t20_s120_T60_cd5 | 898 (52%) | 25,338 | 15,971 | 1.6 | 8,303 / 17,035 | 827 (52%) | 30,401 | 8,759 / 21,641 | 761 (47%) | 17,034 | 400 / 16,633 | 11,255 | -13,037 | -14,891 | -1,055 | no |
| 5 | tm30 | tape_div_conf_fade_92534_both_WITH | bare | c_t12_s100_cd1 | 1175 (53%) | 25,104 | 16,204 | 1.5 | 13,388 / 11,716 | 1041 (54%) | 17,348 | 5,713 / 11,635 | 849 (48%) | 15,814 | -1,069 / 16,883 | 13,775 | -21,890 | -16,139 | -1,893 | no |
| 6 | vsess_200 | tape_div_conf_fade_30336_both_WITH | bare | e_t40_s60_T60_cd5 | 993 (50%) | 23,682 | 15,408 | 1.5 | -5,058 / 28,740 | 831 (51%) | 40,838 | 16,489 / 24,350 | 736 (48%) | 16,695 | 9,799 / 6,896 | -9,025 | -8,942 | -10,309 | 12,786 | no |
| 7 | drb_1200 | tape_run_runv_fade_55735_both_WITH | bare | c_t8_s40_cd1 | 528 (50%) | 7,008 | 5,326 | 1.3 | -1,641 / 8,649 | 588 (47%) | 11,364 | 11,845 / -481 | 602 (46%) | 4,440 | -2,254 / 6,694 | -1,258 | -1,492 | -8,631 | -2,983 | no |
| 8 | frenko_28 | momentum_stoch_revert_20468_both_WITH | bare | e_t20_s120_T0_cd5 | 912 (51%) | 23,838 | 18,126 | 1.3 | -8,187 / 32,025 | 837 (51%) | 28,675 | 7,087 / 21,588 | 670 (49%) | 18,245 | 11,523 / 6,722 | -21,811 | 11,695 | 3,328 | 2,247 | no |

## 4. CAVEATS
- Item 1: periods are calendar 14 / 30 days, lookback 182 days; only the 8 exit recipes + bare of EX_BOTH_EXITS.md were available (one parameter setting each), so this tests the choice among them, not new exits. The exact runs end 2026-10-30 and exclude 2025-11; periods with no trades in either series are dropped. The shifted null moves the label sequence (+-1..12 periods), keeping its mix, so it tests timing only.
- Item 2: the 30 cells are picked on P0..P2 tape (ranking window begins 19 days before P0): P0..P2 results are in-sample for the pick; P3 / P4 and foldA are the only untouched years (for the baskets foldA also serves as the ranking window, so basket foldA is in-sample for the ranking, foldB is not independent of the pick either). Nine of the 30 are clones (cdr_160 x5, tick_500 x4 with different time exits), so N=20 baskets are drawn one per (row, trigger): 22 distinct. The class -4 queue step (append to rows_c000_top + reorder.py) was blocked by the permission guard and NOT done (not retried); the 1,260 rows were pushed with queue_rows_safe only and ran in natural queue order. Box 1 writes: 30 set json + 30 event files + 1,260 exact row dirs (~2.5 MB per set, ~75 MB). Replacement and add-on tests use independent exact runs of the cell (not an in-mix engine run), same method as EX_BOTH30_REPL.
- Random basket pool for NY AM = 300 both-mode cells meeting the >= 1/session floor in P0..P2 but not pass-60 (150 per server, seed 17), tape only.
- Scratch on C / D: /mnt/l2/l2vast/_hf/{ny30,rand_ny30,null_day_ny30}* (small, mine, can be deleted).
- Data: code/ex_oos3/{wf_summary,wf_detail,nyam_cells,nyam_repl,nyam_baskets}.csv; scripts wf_exits.py, wf_page.py, ny_read.py, ny_page.py.
