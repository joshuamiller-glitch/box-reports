# WALKBACK LONDON RUNNER TAKE (value form), mixed-family team, by book, dials and last 8 weeks held out (EX-LON, v1, chain level, 12 Dec 2026)

CAPTURE FIRST. London runner take: after the half is banked, a model of the expected remaining result (engine final per lot minus now, in stops) decides when to take the rest at the next print. Members: LightGBM (huber), ridge, extra trees (three families, one boosted), calibrated rank average (TEAM); dials = act on the surest 5 / 10 / 20 % of eligible trades (per-trade max score from held-out training trades; first crossing). Rolling = fit on months before, run on month M (Jan-Dec 2026, 12 unseen cells). HELDOUT8 = fit on weeks before 19 Oct 2026, run on the 8 weeks 19 Oct-11 Dec. London gap 2.32M over 12 months (HELDOUT8 gap 226,760). Chain level (about 0.2-0.7 of exact).

## A. Rolling unseen months, all books

|                 |   capture_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:----------------|-----------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('ET', 0.05)    |            0.007 |               21625 |                 9 |          -25812 |              -9899 |                91 |                0 |           1.847 |
| ('ET', 0.1)     |            0.007 |               12409 |                 8 |          -25812 |              -9899 |                93 |                0 |           3.119 |
| ('ET', 0.2)     |            0.002 |               11676 |                 8 |          -25812 |              -9899 |                94 |                0 |           4.239 |
| ('LGBM', 0.05)  |            0.005 |               15246 |                 8 |          -25812 |              -9899 |                91 |                0 |           1.612 |
| ('LGBM', 0.1)   |            0.003 |                8794 |                 9 |          -25812 |              -9899 |                90 |                0 |           2.651 |
| ('LGBM', 0.2)   |            0.002 |               13811 |                 7 |          -25812 |              -9899 |                88 |                0 |           4.29  |
| ('RIDGE', 0.05) |           -0.003 |               -2899 |                 4 |          -25812 |              -9899 |                89 |                0 |           1.888 |
| ('RIDGE', 0.1)  |            0.001 |                1423 |                 6 |          -25812 |              -9899 |                89 |                0 |           2.769 |
| ('RIDGE', 0.2)  |            0.011 |                6370 |                 7 |          -25812 |              -9899 |                89 |                0 |           4.999 |
| ('TEAM', 0.05)  |            0     |                3479 |                 7 |          -25812 |              -9899 |                89 |                0 |           1.837 |
| ('TEAM', 0.1)   |           -0     |                5347 |                 5 |          -25812 |              -9899 |                92 |                0 |           2.54  |
| ('TEAM', 0.2)   |            0.001 |                9548 |                 6 |          -25812 |              -9899 |                94 |                0 |           4.171 |

## B. Rolling, TEAM by book

|                    |   capture_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:-------------------|-----------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('LO-BOND', 0.05)  |           -0.001 |                1082 |                 4 |          -14457 |              -9899 |                61 |                0 |           4.177 |
| ('LO-BOND', 0.1)   |           -0     |                1164 |                 5 |          -14457 |              -9899 |                62 |                0 |           5.21  |
| ('LO-BOND', 0.2)   |            0.008 |                8141 |                 7 |          -14457 |              -9899 |                62 |                0 |           7.165 |
| ('LO-CRUDE', 0.05) |            0     |                 395 |                 1 |           -8899 |              -9074 |                34 |                0 |           0.233 |
| ('LO-CRUDE', 0.1)  |            0     |                 205 |                 2 |           -8899 |              -9074 |                34 |                0 |           0.283 |
| ('LO-CRUDE', 0.2)  |            0     |                  85 |                 1 |           -8899 |              -9074 |                34 |                0 |           0.283 |
| ('kolnb09', 0.05)  |            0     |                2002 |                 5 |           -9090 |              -7319 |                23 |                0 |           2.499 |
| ('kolnb09', 0.1)   |            0.002 |                3978 |                 6 |           -9090 |              -7319 |                23 |                0 |           3.197 |
| ('kolnb09', 0.2)   |           -0     |                1322 |                 5 |           -9090 |              -7319 |                23 |                0 |           5.707 |

## C. LAST 8 WEEKS HELD OUT (never in any fit), all books

| model   |   dial_q |   capture |   dollars_vs_engine |   worst_day |   largest_loss |   days_below_half |   plus50_to_full_stop |   income |   acts_per_week |   perfect_gap_dollars |
|:--------|---------:|----------:|--------------------:|------------:|---------------:|------------------:|----------------------:|---------:|----------------:|----------------------:|
| LGBM    |     0.05 |    -0.003 |                -711 |      -14575 |          -9679 |                12 |                     0 |   -22018 |           0.865 |                226760 |
| LGBM    |     0.1  |    -0.015 |               -3349 |      -15521 |          -9679 |                12 |                     0 |   -24656 |           2.596 |                226760 |
| LGBM    |     0.2  |    -0.01  |               -2263 |      -15207 |          -9679 |                12 |                     0 |   -23570 |           4.327 |                226760 |
| RIDGE   |     0.05 |     0     |                  53 |      -13975 |          -9679 |                12 |                     0 |   -21254 |           1.298 |                226760 |
| RIDGE   |     0.1  |     0.006 |                1375 |      -14125 |          -9679 |                12 |                     0 |   -19932 |           3.245 |                226760 |
| RIDGE   |     0.2  |     0.014 |                3186 |      -12266 |          -9679 |                12 |                     0 |   -18121 |           5.192 |                226760 |
| ET      |     0.05 |     0     |                   0 |      -13269 |          -9679 |                12 |                     0 |   -21307 |           0     |                226760 |
| ET      |     0.1  |     0     |                  38 |      -13269 |          -9679 |                12 |                     0 |   -21269 |           0.865 |                226760 |
| ET      |     0.2  |     0.01  |                2304 |      -13585 |          -9679 |                13 |                     0 |   -19003 |           3.461 |                226760 |
| TEAM    |     0.05 |     0     |                 111 |      -13585 |          -9679 |                12 |                     0 |   -21196 |           1.298 |                226760 |
| TEAM    |     0.1  |     0.008 |                1869 |      -13585 |          -9679 |                12 |                     0 |   -19438 |           1.947 |                226760 |
| TEAM    |     0.2  |    -0.003 |                -582 |      -14276 |          -9679 |                12 |                     0 |   -21889 |           3.894 |                226760 |

HELDOUT8, TEAM by book:

| scope    |   dial_q |   capture |   dollars_vs_engine |   acts_per_week |
|:---------|---------:|----------:|--------------------:|----------------:|
| LO-BOND  |     0.05 |     0.004 |                 427 |           2.406 |
| LO-CRUDE |     0.05 |     0     |                   0 |           0     |
| kolnb09  |     0.05 |    -0.006 |                -316 |           0.775 |
| LO-BOND  |     0.1  |     0.019 |                2215 |           3.368 |
| LO-CRUDE |     0.1  |     0     |                   0 |           0     |
| kolnb09  |     0.1  |    -0.006 |                -346 |           1.55  |
| LO-BOND  |     0.2  |     0.002 |                 189 |           6.255 |
| LO-CRUDE |     0.2  |     0     |                   0 |           0     |
| kolnb09  |     0.2  |    -0.014 |                -771 |           3.876 |

## READING
- The mixed team does NOT reproduce the earlier +0.8 % (+21k): rolling capture is about 0 for the team (+3.5k to +9.5k over 12 months, positive in 5-7 of 12 months), extra trees alone is the best member (5 % dial: +0.7 %, +21.6k, 9 of 12 months positive, 1.8 acts a week); LightGBM alone +15.2k at 5 %.
- By book (TEAM, 10 %): kolnb09 +4.0k (6 of 12 months), LO-BOND +1.2k, LO-CRUDE ~0 (0.3 acts a week).
- LAST 8 WEEKS HELD OUT: TEAM 10 % +0.8 % (+1.9k, 1.9 acts a week), ridge 20 % +1.4 % (+3.2k), extra trees ~0; LightGBM alone loses (-0.3 % to -1.5 %, -0.7k to -3.3k). Worst day and largest loss unchanged (-13.6k / -9,679); days below half unchanged (12).
- Verdict: London runner take is a weak LEAD (about +0.5 % of the gap, +2k to +21k a year depending on member and dial), not CONFIRMED: it does not move the worst day or the largest loss and the held-out 8 weeks is +1.9k. Compare M-SIZE (exact-confirmed): London +1.9k / 15 worst days +5.5k at 10 %, +7.1k / +13.2k at 20 %. Stop to entry on LO-BOND / kolnb09 (+9.6k, no model) is the same size of effect.
- Refit on all 12 months for a bundle: not run; given the held-out result I propose extra trees + ridge (no boosted member) at the 5-10 % dial if it ships at all. Files: wb_LO/london_runner.parquet.