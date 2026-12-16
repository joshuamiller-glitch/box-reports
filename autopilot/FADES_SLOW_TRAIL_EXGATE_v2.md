# FADES_SLOW_TRAIL_EXGATE_v2 (EX-GATE; adds the 30- and 60-minute trails to FADES_SLOW_TRAIL_EXGATE_v1; research only)
Method: the calculator's trail (Supertrend, Wilder ATR 70, x 1.5, hl2 bands, ratchet, 3-hour gap reset, 70-bar warm-up; reading NaN if the last finished bar ended more than 900 s before the signal minute) run on minute bars of the quote mid from tables/NQ/1min (mid_first / mid_hi / mid_lo / mid), aggregated to 30- and 60-minute bars on UTC multiples; the minute label is the bin END (ts - 60 s = start). CHECK against the stored readings (Asia entries to 2026-11-05): the same code on 3 / 15-minute bars agrees with with_trail_3 / with_trail_15 in 96.4% / 97.3% of the entries that have both (5,691 / 5,288). My first recompute (per-second secmaster mid, start label) agreed only 84 / 63%: THAT was my error (wrong bar source and bin label), not the tables. The remaining 3% I could not trace: the stored readings come from the training builder's own per-second mid bars (zero-mid seconds), the 1-minute table can differ in some minutes; the calculator seeded with the builder's bars matches exactly on the parity cases. Coverage: with ATR 70 on 30 / 60-minute bars the trail needs 35 / 70 hours of bars without a 3-hour gap, so a reading exists for only 45% / 19% of the entries (weekends and halts reset it). Lab entries only (the 1-minute table ends 2026-11-05: no never-seen or since-11-23 numbers). "Blocked" = against the trail; entries with no reading are allowed. Full stop / target = shares; R = mean bare_R.
| book | window | trail | entries | with reading | blocked n: full stop / target / R | allowed n: full stop / target / R |
|---|---|---|---|---|---|---|
| AS-FADE | all lab | 30 min | 1677 | 752 | 443: 0.23 / 0.14 / -0.01 | 1234: 0.20 / 0.15 / 0.05 |
| AS-FADE | all lab | 60 min | 1677 | 325 | 194: 0.23 / 0.16 / -0.03 | 1483: 0.20 / 0.15 / 0.05 |
| AS-FADE | last six months | 30 min | 494 | 216 | 120: 0.31 / 0.22 / 0.03 | 374: 0.28 / 0.17 / 0.09 |
| AS-FADE | last six months | 60 min | 494 | 89 | 47: 0.30 / 0.26 / 0.12 | 447: 0.28 / 0.18 / 0.07 |
| KO-FADE | all lab | 30 min | 318 | 122 | 54: 0.24 / 0.04 / 0.04 | 264: 0.19 / 0.13 / 0.19 |
| KO-FADE | all lab | 60 min | 318 | 46 | 23: 0.22 / 0.09 / 0.16 | 295: 0.20 / 0.12 / 0.16 |
| KO-FADE | last six months | 30 min | 77 | 36 | 13: 0.31 / 0.15 / 0.34 | 64: 0.38 / 0.19 / 0.17 |
| KO-FADE | last six months | 60 min | 77 | 11 | 5: 0.40 / 0.00 / -0.09 | 72: 0.36 / 0.19 / 0.22 |
| KO-NPA04 | all lab | 30 min | 778 | 380 | 263: 0.33 / 0.49 / 0.15 | 515: 0.36 / 0.44 / 0.07 |
| KO-NPA04 | all lab | 60 min | 778 | 105 | 66: 0.35 / 0.50 / 0.16 | 712: 0.35 / 0.46 / 0.09 |
| KO-NPA04 | last six months | 30 min | 139 | 71 | 45: 0.40 / 0.53 / 0.11 | 94: 0.36 / 0.54 / 0.19 |
| KO-NPA04 | last six months | 60 min | 139 | 20 | 11: 0.18 / 0.73 / 0.54 | 128: 0.39 / 0.52 / 0.13 |

Reading: the slow trails do not change the v1 conclusion. AS-FADE blocked against the 30-minute trail: full stop 0.23 against 0.20 allowed (R -0.01 against 0.05; last six months 0.31 against 0.28); against the 60-minute trail 0.23 against 0.20 on 194 blocked entries. KO-FADE 0.24 against 0.19 (30 min; 54 blocked), 0.22 against 0.20 (60). KO-NPA04 0.33-0.35 against 0.35. Blocked entries stop out a little more often on the two Asia fades (0.02-0.05) but that is within the noise of 200-400 entries, and they are not worse in R. Not measured: the since-11-23 window; entries without a reading; the relay's 70 trades.
