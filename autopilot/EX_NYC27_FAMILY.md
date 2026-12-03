# EX_NYC27_FAMILY: do the neighbours of NYC27 hold? (EX-GATE, order 0552Z (d); research only; tables first)

LABELS: TAPE estimator, 1 lot, $4.84/trade, corrected scale, NY AM (session 3), P0..P4 as KNOCKOUT, 5-period sums, IN-SAMPLE. NYC27 = row mrenko_20, trigger momentum_er trend_z (len 10, thr 0.3) INVERTED, filter B_hma_turn, bracket e_t60_s120_T60_cd5. Neighbours change ONE thing: er window len 8 / 12, er threshold 0.25 / 0.35, bar size mrenko_16 / mrenko_24 (= brick x0.8 / x1.2 of mrenko_20, built with the gate's scale builder, 44 months). Date-shift luck = 30 calendar-day shifts (+-3..31 d), the real cell must beat >= 27 of 30. For every neighbour the full e / c / d bracket grid (72) was run and the own best bracket (best net per max period DD with >= 4 positive periods, else best net) re-tested for luck.

## 1. Answer first
NYC27 is an ISLAND in its bar size and its er window; only the threshold neighbour 0.25 repeats it (same signals). Window len 12: -46.5k (1 of 5 periods positive); len 8: the trigger returns no signals in this feature set (the ER window grid is 10 / 20 / 30 / 50, 8 is not computable); thr 0.35: +16.9k (3 of 5, a quarter of NYC27); mrenko_16 -19.8k and mrenko_24 -26.4k (2 / 1 of 5 positive). On the luck test NYC27 sits at 27 of 30 at its own bracket, thr 0.25 at 27 of 30 (it is the same book), every other neighbour is far below (1 to 18 of 30). At NYC27's own best bracket e_t120_s120_T0 (+73.3k, 4 of 5 periods positive, worst period -13.9k, max DD 27.6k) the luck test FAILS: 17 of 30 on net (24 of 30 on net per DD), because the shifted copies earn a median +56k there: with a 120 / 120 bracket the NY AM entries earn from the session drift, the trigger adds little.

## 2. Table
| neighbour | bracket | real 5-period net $ | P0 / P1 / P2 / P3 / P4 | periods + | worst period $ | max period DD $ | trades | beats of 30 shifts: net / worst / net per DD | shifted median net $ |
|---|---|---|---|---|---|---|---|---|---|
| NYC27 (er trend_z len 10 thr 0.3, mrenko_20) | e_t60_s120_T60_cd5 (NYC27) | 75937 | 47125 / 51877 / 29818 / -43406 / -9477 | 3/5 | -43406 | 51030 | 986 | 27 / 2 / 27 | 5208 |
| NYC27 (er trend_z len 10 thr 0.3, mrenko_20) | e_t120_s120_T0_cd5 (own best) | 73295 | 25604 / 16281 / 29456 / 15820 / -13866 | 4/5 | -13866 | 27643 | 795 | 17 / 14 / 24 | 56452 |
| len 8 | e_t60_s120_T60_cd5 (NYC27) | 0 | 0 / 0 / 0 / 0 / 0 | 0/5 | 0 | 0 | 0 | 18 / 29 / 18 | -9066 |
| len 8 | e_t20_s15_T0_cd5 (own best) | 0 | 0 / 0 / 0 / 0 / 0 | 0/5 | 0 | 0 | 0 | 29 / 30 / 29 | -25450 |
| len 12 | e_t60_s120_T60_cd5 (NYC27) | -46533 | -7225 / 12307 / -17520 / -29779 / -4316 | 1/5 | -29779 | 40254 | 1032 | 1 / 13 / 2 | 17606 |
| len 12 | e_t120_s60_T60_cd5 (own best) | 37682 | 10879 / 42446 / 400 / 551 / -16594 | 4/5 | -16594 | 31285 | 1028 | 19 / 18 / 17 | 18104 |
| thr 0.25 | e_t60_s120_T60_cd5 (NYC27) | 76383 | 45930 / 51877 / 29818 / -41765 / -9477 | 3/5 | -41765 | 49389 | 985 | 27 / 3 / 27 | 8435 |
| thr 0.25 | e_t120_s120_T0_cd5 (own best) | 76611 | 28015 / 16281 / 29456 / 16725 / -13866 | 4/5 | -13866 | 27643 | 794 | 18 / 14 / 24 | 56452 |
| thr 0.35 | e_t60_s120_T60_cd5 (NYC27) | 16912 | 20133 / 35456 / 8549 / -38668 / -8558 | 3/5 | -38668 | 41562 | 721 | 18 / 4 / 17 | -3594 |
| mrenko_16 (brick x0.8) | e_t60_s120_T60_cd5 (NYC27) | -19781 | 2136 / 44921 / -21199 / -33914 / -11725 | 2/5 | -33914 | 51452 | 1341 | 7 / 11 / 7 | 7814 |
| mrenko_16 (brick x0.8) | e_t120_s15_T0_cd5 (own best) | 902 | -6958 / 6667 / -454 / -17633 / 19280 | 2/5 | -17633 | 30858 | 1782 | 15 / 19 / 15 | 904 |
| mrenko_24 (brick x1.2) | e_t60_s120_T60_cd5 (NYC27) | -26393 | 23209 / -16872 / -12180 / -1742 / -18808 | 1/5 | -18808 | 32403 | 761 | 7 / 18 / 4 | 26 |
| mrenko_24 (brick x1.2) | e_t120_s15_T0_cd5 (own best) | -5245 | -8287 / 3424 / -792 / 7306 / -6896 | 2/5 | -8287 | 24954 | 880 | 17 / 27 / 16 | -8818 |

## 3. Bracket search (72 brackets per neighbour): rank of NYC27's bracket e_t60_s120_T60 by net
NYC27 rank 3 of 72 (best e_t120_s120_T60 +76.7k; 14 brackets positive, 2 with >= 4 positive periods); thr 0.25 rank 3 (best e_t120_s120_T60 +81.4k); thr 0.35 rank 1 (+16.9k, 5 positive brackets, none with >= 4 positive periods); len 12 rank 70 of 72 (best e_t120_s60_T0 +40.4k); mrenko_16 rank 3 but all negative except 1 bracket (+0.9k); mrenko_24 rank 33, no positive bracket. Files: autopilot/session_proc/EX_NYC27_family_luck.csv and _grid.csv; code code/gate/nyc_family.py, luck_eval.py.

## 4. Caveats
Tape not exact; NYC27's P3 / P4 (-43.4k, -9.5k) are the older half-years that were not in its pick, so the book is positive in only 3 of 5 tape periods before any neighbour is tried; len 8 not computable; the neighbours of the row (brick x0.8 / x1.2) use rebuilt bars, rounding of the brick size to whole ticks is as in the stored builder. A flat family would show similar sign and size; here only one of six neighbours keeps the sign in 4+ periods, so I call NYC27 an island on this evidence. The exact rows (NY AM 1-lot sets) of the neighbours are not run: none of them is positive enough to deserve a slot.

## 5. DRIFT CHECK (3 Dec): how much of the P&L is NY AM time-of-day / long-bias drift? (NYC27 and the trio NME03, NMC10)
Benchmarks on the same bars, bracket, session window, trade count and time of day (30-minute bucket) as the real signals, 100 draws each: (A) random trigger, side as the real signal, (B) random trigger and random side (real long share), (C) always long. Tape, 1 lot, 5-period net, in-sample.
| book | benchmark | real net $ | signals | random median $ | p10 | p90 | max | median / real | real beats % of draws |
|---|---|---|---|---|---|---|---|---|---|
| NYC27 | random trigger (same hours, side as real) | 75937 | 1783 | -14569 | -71674 | 41866 | 81885 | -0.19 | 99.0 |
| NYC27 | random trigger + random side | 75937 | 1783 | -21594 | -62038 | 35202 | 80473 | -0.28 | 98.0 |
| NYC27 | always long, same bars | 75937 | 1783 | -10524 | -48838 | 30656 | 84521 | -0.14 | 99.0 |
| NME03 | random trigger (same hours, side as real) | 227818 | 6335 | -22296 | -102960 | 37782 | 180056 | -0.1 | 100.0 |
| NME03 | random trigger + random side | 227818 | 6335 | -10422 | -98808 | 65337 | 261883 | -0.05 | 99.0 |
| NME03 | always long, same bars | 227818 | 6335 | 15411 | -29613 | 60913 | 118211 | 0.07 | 100.0 |
| NMC10 | random trigger (same hours, side as real) | 99077 | 1445 | -16392 | -83549 | 31616 | 80037 | -0.17 | 100.0 |
| NMC10 | random trigger + random side | 99077 | 1445 | -13642 | -66335 | 43441 | 96553 | -0.14 | 100.0 |
| NMC10 | always long, same bars | 99077 | 1445 | 12278 | -25034 | 55787 | 80325 | 0.12 | 100.0 |

READ: the median random draw LOSES money for all three books at their own brackets (NYC27 -14.6k / -21.6k / -10.5k; NME03 -22.3k / -10.4k, always-long +15.4k = 7% of its +227.8k; NMC10 -16.4k / -13.6k, always-long +12.3k = 12% of +99.1k), so drift explains none to at most 12% of the P&L. But the random distribution is wide: NYC27's +75.9k is at the 98th percentile of the random-side draws (one draw of 100 reaches +81.9k, p90 +41.9k): the evidence for a trigger edge is thin (p about 0.02-0.05); NME03 +227.8k is at the 99th percentile (random max +180k); NMC10 +99.1k beats all 100 draws (max +80k) = the strongest of the three. At NYC27's wider bracket e_t120_s120_T0 (+73.3k) the random draws have p90 +71.0k, max +166k, and the real net ranks only 90th percentile (always-long median +9.5k = 13% of it): there the NY AM drift plus the wide bracket explains most of the P&L, which matches its failed date-shift luck (17 of 30). So NYC27's +75.9k is NOT drift at its own bracket (e_t60_s120_T60), but it is the weakest of the trio; NMC10 is the clearest.
