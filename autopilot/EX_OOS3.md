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
