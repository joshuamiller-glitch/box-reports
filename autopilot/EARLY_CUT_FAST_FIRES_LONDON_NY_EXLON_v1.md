# Fast fires of the live early cuts: London, NY AM, NY PM (EX-LON v1, research only)

Same split as ASIA_CUT_FAST_FIRES_EXLON_v2.md (job 1 d): the live V1 cut sets (v1b / v0b committees: both members above their lines, or the live committee odds above the committee line, K = 5 consecutive seconds, first fire per trade), stored OUT-OF-FOLD scores, by seconds since the fill and WITH / AGAINST / unknown the 3-minute and 15-minute trail at the fill (EX-GATE ENTRY_TRAIL4_READINGS), fast / slow = 3-minute ATR relative at or above / below its median. Every row carries "fires asked / fires with a defined right"; right = cut_right. Window: last six months = since 2026-06-10, and all history. Per 100 = per 100 trades of the window. NY: the V1 LOW dial is the tightest line (NY AM LOW 0.538 = first-fire target 0.101; NY PM LOW 0.339 = 0.153); in the NY tables cut_right is defined for only about 40 % of fires after 2026-11-05. The London table uses the V1 live committee lines (first-fire rate 0.158).

**Plain answer.** London: the live v1b committee has NO first fire in the first 300 s at all (63 asked fires in the last six months, every one later, right 0.52): no fast-fire issue. NY AM LOW fires in the first 60 s on 3.4 trades per 100 (64 asked / 40 defined, right 0.80); NY PM LOW on 8.2 per 100 (55 / 53, right 0.57), with the 0-30 s bucket at 6.1 per 100 and right 0.525: the NY PM LOW dial is the one that fires early and is near a coin in the first 30 s.

## London v1b, last six months (716 trades)

| bucket | factor | level | fires asked / defined | per 100 | right |
|---|---|---|---|---|---|
| 0-30 s | all | all | 0 / 0 | 0.0 | - |
| 30-60 s | all | all | 0 / 0 | 0.0 | - |
| 60-300 s | all | all | 0 / 0 | 0.0 | - |
| later | all | all | 63 / 62 | 8.8 | 0.516 |

## NY AM LOW (line 0.538), last six months (1,876 trades)

| bucket | factor | level | fires asked / defined | per 100 | right |
|---|---|---|---|---|---|
| 0-30 s | all | all | 27 / 17 | 1.4 | 0.647 |
| 30-60 s | all | all | 37 / 23 | 2.0 | 0.913 |
| 60-300 s | all | all | 124 / 79 | 6.6 | 0.747 |
| later | all | all | 76 / 35 | 4.1 | 0.886 |

## NY AM LOW (line 0.538): first 60 s by the 3-minute trail

| bucket | factor | level | fires asked / defined | per 100 | right |
|---|---|---|---|---|---|
| 0-60 s | 3-min trail | WITH | 19 / 19 | 1.0 | 0.895 |
| 0-60 s | 3-min trail | AGAINST | 7 / 7 | 0.4 | 1.000 |
| 0-60 s | 3-min trail | unknown | 38 / 14 | 2.0 | 0.571 |

MEDIUM / HIGH, first 60 s, NY AM: MEDIUM (line 0.315): 218 asked / 135 defined, 11.6 per 100, right 0.607; HIGH (line 0.167): 427 asked / 262 defined, 22.8 per 100, right 0.531

## NY PM LOW (line 0.339), last six months (667 trades)

| bucket | factor | level | fires asked / defined | per 100 | right |
|---|---|---|---|---|---|
| 0-30 s | all | all | 41 / 40 | 6.1 | 0.525 |
| 30-60 s | all | all | 14 / 13 | 2.1 | 0.692 |
| 60-300 s | all | all | 46 / 36 | 6.9 | 0.722 |
| later | all | all | 48 / 36 | 7.2 | 0.750 |

## NY PM LOW (line 0.339): first 60 s by the 3-minute trail

| bucket | factor | level | fires asked / defined | per 100 | right |
|---|---|---|---|---|---|
| 0-60 s | 3-min trail | WITH | 30 / 30 | 4.5 | 0.567 |
| 0-60 s | 3-min trail | AGAINST | 9 / 9 | 1.3 | 0.444 |
| 0-60 s | 3-min trail | unknown | 16 / 14 | 2.4 | 0.643 |

MEDIUM / HIGH, first 60 s, NY PM: MEDIUM (line 0.155): 156 asked / 135 defined, 23.4 per 100, right 0.489; HIGH (line 0.062): 251 asked / 210 defined, 37.6 per 100, right 0.486

The full tables (all dials, buckets, trail, volatility, both windows) are in /mnt/l2/l2vast/_work_exlon/FAST_FIRES_NY_v1b.csv and FAST_FIRES_LO_v1b.csv; scripts fast_ny.py and fast_lo.py. Not done: the NY packs' own final-fit replay (only EX-NYPM holds the final models); these are out-of-fold rows.
