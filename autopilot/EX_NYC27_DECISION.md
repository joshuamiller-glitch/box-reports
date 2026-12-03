# EX_NYC27_DECISION: decision support for NYC27 (EX-LONB, order 1300Z item 5; research only, engine, size-neutral, in-sample, 2023-09..2026-10)

Base v87 = TL3_EXS_SN1_AS84 + TL3_EXS_SN1_LO + TL3_EXF_R22_NY_joint_SN (NME03 x2 + NMC10 x2 + NYC27 x3) + TL3_EXS_SN1_NP: exact +4,587k / DD 33.9k / worst week -24.3k / score 135.5; v84 = +3,925k / 38.2k / 102.8. NYC27 1 lot = exact TL3_HF_NYC27 book MF1 (standalone: layers off). Everything labelled 'linear' = v87 minus (3 - w) x the 1-lot series (the exact rows with layers are requested from EX-FIT; the EX-FIT exact row without NYC27, NME03 x2 + NMC10 x2, is +4,380k / DD 41.8k / score 104.7, so the linear w = 0 below (38.8k) is MORE optimistic than the exact row). Episodes: 2026-02-13..20, 2026-03-10..25, 2026-09-04..10 (31 trading days).

## READ FIRST
1. Standalone, NYC27 is a volatile 1-lot book: +65k over 37 months, max DD 52.1k at 1 lot (x3: +195k, DD 156k); 22 of 37 months positive outside the episodes.
2. Its whole-book value is the 31 episode days: v87 with NYC27 x3 but the three episodes' NYC27 P&L removed = +4,560k / DD 38.8k / worst week -38.8k / 117.5, the same DD and worst week as removing NYC27 altogether (+4,392k / 38.8k / -38.8k / 113.1). So the whole DD cut (38.8k -> 33.9k) and the whole worst-week cut (-38.8k -> -24.3k) in the linear read come from the three 2026 episodes (NYC27 x3 earned +17.2k, +2.6k, +6.7k there; the book as a whole lost -34k in them with NYC27 and -61k in v84). Outside the episodes NYC27 x3 adds +168k over 1,126 days and no DD change.
3. Smaller NYC27 keeps part of it (linear): x2 DD 34.8k / ww -27.3k / score 130.0; x1 DD 36.1k / ww -33.1k / score 123.4; x0 38.8k / -38.8k / 113.1. Exact rows requested.
4. Would v87 have been picked before each episode? Yes on the linear walk-forward: held-out score > v84 8-10 of 10 and DD <= v84 8-10 of 10, equal-DD WF(a) 67-71% (plain WF(b) 44-51%). Against the no-NYC27 row it also would have been picked each time (held-out 8-10 of 10, WF(a) 69-74%, WF(b) 58-63%). The earlier DD cut (before Feb 2026: 31.6k vs 36.8k) came from earlier episodes (e.g. Mar 2025), not from these three.
5. Decision frame: NYC27 is one book whose DD value rests on a handful of weeks (earlier and 2026); it holds out and would have been picked, but a different 2026 would have left it a +65k / DD 52k standalone book. 27/30 luck-test result is the relay's; this table does not re-run it.

## Full output of code/ex_lonb/nyc27_decision.py
```
NYC27 1 lot exact: net +65k DD 52.1k; x3 net +195k DD 156.2k
check v84 +3925k / 38.2k ; v87 +4587k / 33.9k

## monthly P&L NYC27 (1 lot, x3) and v87 / v84 (k$)
         NYC27_1  NYC27_x3    v84    v87
2026-10      3.2       9.7   94.6  135.1
2026-09     11.0      32.9  141.6  188.2
2026-08      4.0      12.0  154.3  170.9
2026-07      5.5      16.5  152.3  207.4
2026-06      1.8       5.4  110.3  218.6
2026-05      4.4      13.3  209.2  224.6
2026-04     11.7      35.0  185.4  219.0
2026-03      4.5      13.5   54.9   85.2
2026-02     -6.2     -18.5  153.6  151.6
2026-01     27.4      82.2  155.1  268.6
2025-12      4.0      12.0  136.0  149.1
2025-11      0.0       0.0    0.0    0.0
2025-10     15.8      47.3  112.9  190.4
2025-09     -5.6     -16.7   83.8   79.7
2025-08     13.6      40.8  178.4  222.8
2025-07      8.2      24.6   66.9   84.8
2025-06     -0.1      -0.2   90.3   94.4
2025-05     -1.0      -2.9   96.8   70.7
2025-04     -8.5     -25.4  178.5  170.7
2025-03      2.0       6.0  162.6  192.3
2025-02    -12.2     -36.5  173.8  161.4
2025-01     -5.9     -17.7  107.8   99.4
2024-12     -6.6     -19.9   70.1   63.0
2024-11     -7.3     -22.0   61.8   54.6
2024-10     -4.7     -14.1   86.7   74.6
2024-09      0.4       1.1   43.9   34.5
2024-08      8.7      26.2  140.2  169.2
2024-07    -10.7     -32.0  169.0  165.3
2024-06      1.4       4.3   32.8   32.9
2024-05      1.0       3.0   54.4   56.6
2024-04      5.7      17.0   92.0  111.2
2024-03      0.4       1.2   14.6   45.3
2024-02     -3.2      -9.7   68.7   62.7
2024-01     -1.4      -4.2   30.7   25.2
2023-12     -0.9      -2.6   59.4   84.1
2023-11      4.8      14.4   42.4   75.9
2023-10     -7.4     -22.2   57.3   15.9
2023-09      7.0      20.9  101.7  130.9

## outside the three episodes
all      days 1157 NYC27 1 lot net +64.9k, x3 +194.8k; v84 +3925k; v87 +4587k; v87-v84 +662k
outside  days 1126 NYC27 1 lot net +56.1k, x3 +168.3k; v84 +3986k; v87 +4621k; v87-v84 +634k
inside   days 31 NYC27 1 lot net +8.8k, x3 +26.5k; v84 -61k; v87 -34k; v87-v84 +27k
NYC27 outside episodes only: 1 lot DD 52.1k, x3 DD 156.2k; positive months outside: 22 of 37
episode 2026-02-13..2026-02-20: NYC27 1 lot +5.7k (x3 +17.2k); v84 -16.5k; v87 -8.5k
episode 2026-03-10..2026-03-25: NYC27 1 lot +0.9k (x3 +2.6k); v84 -34.4k; v87 -17.0k
episode 2026-09-04..2026-09-10: NYC27 1 lot +2.2k (x3 +6.7k); v84 -10.6k; v87 -8.7k

## v87 with NYC27 at x w (LINEAR on exact v87 and the 1-lot NYC27)
 w  inc_k  dd_k  ww_k  score  L26_k  L26_dd  L13_k  L13_dd
 0   4392  38.8 -38.8  113.1   1053    32.2    440    32.2
 1   4457  36.1 -33.1  123.4   1080    31.6    458    31.2
 2   4522  34.8 -27.3  130.0   1107    31.6    476    30.2
 3   4587  33.9 -24.3  135.5   1134    31.6    494    29.1

## would v87 have been picked over v84 / over the no-NYC27 row, data ending before each episode (linear; training = all days before the episode start)
before 2026-02-13 | v87 vs v84           train income +3108k vs +2801k, DD 31.6k vs 38.2k, score 98.3 vs 73.4 | held-out score>base 9/10, DD<=base 8/10 | WF(a) 70% (b) 46% over 50 periods
before 2026-02-13 | v87 vs v87-noNYC27   train income +3108k vs +3067k, DD 31.6k vs 36.8k, score 98.3 vs 83.3 | held-out score>base 8/10, DD<=base 8/10 | WF(a) 70% (b) 58% over 50 periods
before 2026-02-13 | v87-noNYC27 vs v84   train income +3067k vs +2801k, DD 36.8k vs 38.2k, score 83.3 vs 73.4 | held-out score>base 9/10, DD<=base 8/10 | WF(a) 60% (b) 44% over 50 periods
before 2026-03-10 | v87 vs v84           train income +3230k vs +2898k, DD 33.9k vs 38.2k, score 95.4 vs 75.9 | held-out score>base 8/10, DD<=base 8/10 | WF(a) 67% (b) 44% over 52 periods
before 2026-03-10 | v87 vs v87-noNYC27   train income +3230k vs +3165k, DD 33.9k vs 38.8k, score 95.4 vs 81.5 | held-out score>base 9/10, DD<=base 10/10 | WF(a) 69% (b) 58% over 52 periods
before 2026-03-10 | v87-noNYC27 vs v84   train income +3165k vs +2898k, DD 38.8k vs 38.2k, score 81.5 vs 75.9 | held-out score>base 8/10, DD<=base 6/10 | WF(a) 58% (b) 44% over 52 periods
before 2026-09-04 | v87 vs v84           train income +4303k vs +3713k, DD 33.9k vs 38.2k, score 127.1 vs 97.2 | held-out score>base 10/10, DD<=base 10/10 | WF(a) 71% (b) 51% over 65 periods
before 2026-09-04 | v87 vs v87-noNYC27   train income +4303k vs +4147k, DD 33.9k vs 38.8k, score 127.1 vs 106.8 | held-out score>base 10/10, DD<=base 10/10 | WF(a) 74% (b) 63% over 65 periods
before 2026-09-04 | v87-noNYC27 vs v84   train income +4147k vs +3713k, DD 38.8k vs 38.2k, score 106.8 vs 97.2 | held-out score>base 9/10, DD<=base 4/10 | WF(a) 55% (b) 48% over 65 periods

## counterfactual: v87 with NYC27 x3 but its three-episode days removed (linear)
v87                                      +4587k / DD 33.9k / ww -24.3k / score 135.5
v87 minus NYC27 episode-day P&L (x3)     +4560k / DD 38.8k / ww -38.8k / score 117.5
v87 minus all NYC27 (w=0)                +4392k / DD 38.8k / ww -38.8k / score 113.1
```

## EXACT NYC27 x3 stream (EX-FIT: MF22 in TL3_EXF_R22_NY_joint_cap_SN, size-neutral, layers re-run; added 12:59Z)
MF22 (NYC27 x3) exact: net +206k over 37 months, standalone DD 156.7k; outside the three episodes +154.9k; inside +16.2k (2026-02-13..20) / +21.2k (03-10..25) / +14.0k (09-04..10) = +51.4k (the linear x3 read above gave +26.5k: the exact fills earn about twice as much in the episodes). Positive months 22 of 37. Months (k$, latest first): 2026-10 +9.2, 09 +38.9, 08 +3.5, 07 +13.2, 06 +47.9, 05 +16.0, 04 +26.9, 03 +39.8, 02 -27.8, 01 +69.9, 2025-12 +9.3, 11 0, 10 +36.8, 09 -13.6 ... Exact rows requested at x1 / x2 (TL3_EXF_R51_NY_n27x1_SN, _n27x2_SN; 74 rows, queue front) and x0 = TL3_EXF_R41_NY_e2c2_SN (+4,380k / 41.8k, same builder); x3 = R22_NY_joint_cap_SN (caps rescaled to 29 lots; stream cap 72,000 x L/29, stack cap 28,800 x L/22). Book ids: MF1 NY-FIB, MF6 NMC01, MF7 NMA04, MF8 NMA06, MF11 NMD03, MF20 NME03 x2, MF21 NMC10 x2, MF22 NYC27 x3.
