# FLAG_CHEAPER_ACTIONS_R_EXGATE_v1 (EX-GATE; is a smaller size, an earlier exit or the early cut worth doing on the flagged entries, in R? research only)
READING FIRST (plain): NOTHING IS POSITIVE. (1) A smaller size on the flagged entries is linear in the flagged R, so it inherits the SKIP result of FLAG_ACTION_R_EXGATE_v1: the sum R of the flagged is positive in 19 of 24 cells, so scaling them down loses R in most cells (0.25 of size costs a quarter of what skipping costs), with no cell above zero at 90%. (2) An earlier exit on the flagged entries (60 / 120 / 300 s; loss or not-above rules) is about zero or negative: over the 252 dial and table cells (12 rules x 3 windows x 7 arms) the median change is -0.17 R per 100 entries (range -3.8 to +1.5); 59 cells are positive, only 2 have a 90% interval above zero (Asia never-seen, T = 60 s with the loss rule at -0.5 R: +0.73 and +0.51 per 100, on 4 to 6 fired trades; two cells of 252 is what chance gives, and that window resamples entries, not months). (3) The Asia early cut already acts on the flagged entries more often (fire rate 0.35 among flagged entries against 0.21 among unflagged since 09-01), but its R on the flagged fires is not better than on the unflagged fires (mean change per fired trade -0.01 to -0.04 against +0.01): the entry flag adds no R through it. So in R the entry flag is not worth acting on, by size, by earlier exit or through the cut; the false flags (winners among the flagged) cost what the avoided full stops save.
## (1) Size scale on the flagged entries (R change per 100 entries; linear: change = -scale x summed flagged R / entries x 100; the interval scales the same way)
| session | window | arm | flagged | 0.25 | 0.5 | 0.75 | 90% interval at 0.5 |
|---|---|---|---|---|---|---|---|
| ASIA | last six months | model dial DIAL1 (line 0.636) | 131 | +0.07 | +0.13 | +0.20 | [-0.47, +0.85] |
| ASIA | last six months | model dial DIAL2 (line 0.669) | 109 | -0.12 | -0.24 | -0.36 | [-0.72, +0.45] |
| ASIA | last six months | state table (KO-FIB book rule) | 228 | +0.19 | +0.37 | +0.56 | [-0.73, +1.76] |
| ASIA | all entries (month folds) | model dial DIAL1 (line 0.636) | 415 | -0.14 | -0.29 | -0.43 | [-0.83, +0.23] |
| ASIA | all entries (month folds) | model dial DIAL2 (line 0.669) | 332 | -0.15 | -0.29 | -0.44 | [-0.83, +0.20] |
| ASIA | all entries (month folds) | state table (KO-FIB book rule) | 1005 | -0.30 | -0.59 | -0.89 | [-1.24, +0.07] |
| ASIA | never-seen 11-05..12-09 | model dial DIAL1 (line 0.636) | 74 | -0.98 | -1.95 | -2.93 | [-5.77, +1.62] |
| ASIA | never-seen 11-05..12-09 | model dial DIAL2 (line 0.669) | 65 | -0.76 | -1.52 | -2.29 | [-5.12, +1.90] |
| ASIA | never-seen 11-05..12-09 | state table (KO-FIB book rule) | 63 | -0.42 | -0.83 | -1.25 | [-4.41, +2.51] |
| NYAM | last six months | model dial LOW (line 0.482) | 101 | -0.41 | -0.82 | -1.23 | [-2.64, +1.15] |
| NYAM | last six months | model dial MEDIUM (line 0.506) | 89 | -0.43 | -0.87 | -1.30 | [-2.82, +1.21] |
| NYAM | last six months | model dial HIGH (line 0.611) | 46 | +0.40 | +0.80 | +1.21 | [-0.95, +2.46] |
| NYAM | last six months | state table (NY-OFI cells) | 93 | -0.01 | -0.02 | -0.03 | [-1.90, +1.69] |
| NYAM | all entries (month folds) | model dial LOW (line 0.482) | 422 | -0.30 | -0.60 | -0.91 | [-1.47, +0.29] |
| NYAM | all entries (month folds) | model dial MEDIUM (line 0.506) | 375 | -0.36 | -0.72 | -1.08 | [-1.56, +0.11] |
| NYAM | all entries (month folds) | model dial HIGH (line 0.611) | 196 | +0.00 | +0.00 | +0.00 | [-0.69, +0.68] |
| NYAM | all entries (month folds) | state table (NY-OFI cells) | 557 | -0.42 | -0.84 | -1.26 | [-1.72, -0.03] |
| NYAM | never-seen 11-05..12-09 | model dial LOW (line 0.482) | 21 | -3.71 | -7.42 | -11.14 | [-17.71, +1.06] |
| NYAM | never-seen 11-05..12-09 | model dial MEDIUM (line 0.506) | 18 | -4.59 | -9.17 | -13.76 | [-19.93, -0.44] |
| NYAM | never-seen 11-05..12-09 | model dial HIGH (line 0.611) | 9 | -3.75 | -7.50 | -11.25 | [-18.08, +0.76] |
| NYAM | never-seen 11-05..12-09 | state table (NY-OFI cells) | 7 | -3.35 | -6.69 | -10.04 | [-16.94, +1.52] |
| NYPM | last six months | state table (KO-NPA04 LONG) | 69 | -0.54 | -1.08 | -1.62 | [-1.87, -0.35] |
| NYPM | all entries (month folds) | state table (KO-NPA04 LONG) | 388 | -0.30 | -0.60 | -0.89 | [-1.04, -0.18] |
| NYPM | never-seen 11-05..12-09 | state table (KO-NPA04 LONG) | 5 | +0.35 | +0.69 | +1.04 | [-1.68, +3.63] |

## (2) Earlier exit on the flagged entries only
Method: the per-second open-R path of each trade (Asia: EX-LON's secin files, NY AM: EX-NYPM's NY_cut cache; opR after the fill, 'wR' = worst so far). Rule at T seconds after the fill (T = 60 / 120 / 300), for trades still open at T: LOSS rule: exit at the open R if it is below -x R (x = 0.25, 0.5); NOT-ABOVE rule: exit if the open R is at or below +y R (y = 0, 0.25). Gain = open R at T minus the open R at the end of the path (a path-scale comparison: the path's last open R differs from bare_R by a median of 0.17 R (Asia) / 0.34 R (NY AM) because the path is the open R of the whole position and the bare result includes partial sales, so I do not subtract bare_R; the csv column gain_vs_bare_per100 does). Entries without a path (open less than T) are never fired. Gain per 100 entries of the window; the interval resamples months (entries for the never-seen weeks); 12 rules x 5-6 arms x 3 windows = 324 cells in the csv FLAG_CHEAPER_ACTIONS_EXIT_GRID_EXGATE_v1.csv. Path coverage: Asia 5,222 of 6,063 entries, NY AM 2,270 of 2,778 (the rest were closed within 60 s or lack a path).
Over the dial and table arms (252 cells): 59 cells have a positive point estimate, 2 have a 90% interval above zero. Typical gain by window (median over rules and arms): last six months -0.38, all entries -0.04, never-seen -0.16 R per 100.

| session | arm | window | rule T=120 s, loss x=0.5 | T=300 s, loss x=0.5 | T=120 s, not above 0 | T=300 s, not above 0 | best of 12 rules (selected in sample) |
|---|---|---|---|---|---|---|---|
| ASIA | dial DIAL1 | all entries (month folds) | -0.14 | -0.01 | -0.58 | -0.42 | +0.04 (T=60s, loss: open R < -x 0.25; P>0 0.60) |
| ASIA | dial DIAL1 | last six months | -0.57 | -0.24 | -0.75 | -1.25 | -0.04 (T=60s, loss: open R < -x 0.25; P>0 0.44) |
| ASIA | dial DIAL1 | never-seen 11-05..12-09 | -0.66 | +0.14 | +0.26 | -0.17 | +0.73 (T=60s, loss: open R < -x 0.50; P>0 0.99) |
| ASIA | dial DIAL2 | all entries (month folds) | -0.03 | +0.02 | -0.55 | -0.38 | +0.02 (T=300s, loss: open R < -x 0.50; P>0 0.68) |
| ASIA | dial DIAL2 | last six months | -0.24 | -0.06 | -0.76 | -1.22 | -0.06 (T=300s, loss: open R < -x 0.50; P>0 0.39) |
| ASIA | dial DIAL2 | never-seen 11-05..12-09 | -0.66 | +0.14 | -0.11 | -0.49 | +0.50 (T=60s, loss: open R < -x 0.50; P>0 0.99) |
| ASIA | state table (KO-FIB book rule) | all entries (month folds) | -0.06 | -0.03 | -0.68 | -0.69 | +0.04 (T=60s, loss: open R < -x 0.25; P>0 0.62) |
| ASIA | state table (KO-FIB book rule) | last six months | -0.35 | -0.16 | -0.70 | -1.31 | +0.38 (T=60s, not above +y 0.00; P>0 0.67) |
| ASIA | state table (KO-FIB book rule) | never-seen 11-05..12-09 | -0.66 | +0.25 | +1.39 | +0.23 | +1.54 (T=120s, not above +y 0.25; P>0 0.84) |
| NYAM | dial HIGH | all entries (month folds) | -0.02 | -0.05 | +0.02 | -0.01 | +0.04 (T=60s, loss: open R < -x 0.50; P>0 0.68) |
| NYAM | dial HIGH | last six months | -0.11 | -0.21 | -0.21 | -0.62 | +0.08 (T=60s, loss: open R < -x 0.50; P>0 0.67) |
| NYAM | dial HIGH | never-seen 11-05..12-09 | +0.29 | +0.00 | -0.30 | -0.82 | +0.29 (T=120s, loss: open R < -x 0.50; P>0 0.63) |
| NYAM | dial LOW | all entries (month folds) | +0.01 | -0.04 | +0.04 | -0.13 | +0.07 (T=60s, not above +y 0.25; P>0 0.55) |
| NYAM | dial LOW | last six months | -0.37 | -0.36 | -0.25 | -0.67 | -0.03 (T=60s, loss: open R < -x 0.50; P>0 0.34) |
| NYAM | dial LOW | never-seen 11-05..12-09 | +0.99 | +0.00 | -0.42 | -0.82 | +0.99 (T=120s, loss: open R < -x 0.50; P>0 0.87) |
| NYAM | dial MEDIUM | all entries (month folds) | -0.03 | -0.05 | +0.04 | -0.10 | +0.06 (T=300s, loss: open R < -x 0.25; P>0 0.67) |
| NYAM | dial MEDIUM | last six months | -0.37 | -0.42 | -0.30 | -0.85 | -0.03 (T=60s, loss: open R < -x 0.50; P>0 0.36) |
| NYAM | dial MEDIUM | never-seen 11-05..12-09 | +0.29 | +0.00 | -1.12 | -0.82 | +0.29 (T=120s, loss: open R < -x 0.50; P>0 0.62) |
| NYAM | state table (NY-OFI cells) | all entries (month folds) | -0.00 | -0.15 | +0.10 | -0.07 | +0.24 (T=300s, not above +y 0.25; P>0 0.75) |
| NYAM | state table (NY-OFI cells) | last six months | -0.32 | -0.42 | -0.15 | -0.46 | +0.56 (T=300s, not above +y 0.25; P>0 0.69) |
| NYAM | state table (NY-OFI cells) | never-seen 11-05..12-09 | +0.29 | +0.00 | -0.30 | -0.82 | +0.29 (T=120s, loss: open R < -x 0.50; P>0 0.65) |

Reading: the loss rules are about zero (they fire on few flagged trades); the not-above rules lose R per 100 on Asia in the lab windows (medians -0.35 and -0.55; the never-seen weeks +0.13 on few trades) because trades that sit at or below zero after a few minutes often recover; on NY AM the signs are mixed (medians -0.01 all entries, -0.36 last six months, -0.47 never-seen). The "best of 12" column is selected in sample and is not a result (P>0 shows how often a resample keeps it positive). Not tested: combined rules (loss and time), exits on the not-yet-flagged entries by the live odds at T, other books.
## (3) Does the entry flag add to the Asia early cut?
Fires: EX-LON's asked fires of the Asia cut3 head (EARLYCUT_AS_cut3_s1_live_oof, nights since 2026-09-01; 235 fires, 211 matched to the entries with an odds value, 131 with an open R at the fire second). The exit R after the cut is not stored; I take an illustrative cut that sells a share s (1/3 or 1/2) at the open R at the fire second: change = s x (open R at the fire second minus the open R at the path end), 'defined' only as an approximation (the live cut is a partial sale, not verified).
- Overlap: fire rate (fires per entry) is 0.345 among entries flagged by DIAL1 (39 of 113) and 0.207 among the unflagged: the cut already harvests flagged entries about 1.7 times as often (DIAL2: 0.340 against 0.211). 18.5% of the fires are DIAL1-flagged entries against 12.0% of all entries.
- Incremental R: on the flagged fires the illustrative cut changes R by -0.012 per fired trade at s = 1/3 (-0.017 at 1/2), on the unflagged fires by +0.008 (+0.013); DIAL2 -0.024 against +0.010. The flagged fires are 91% full stops (mean bare R -0.75) against 44% on the unflagged fires (-0.61): the cut and the flag select the same kind of trade, but the cut's R gain on them is not higher. So the flag does not add to the cut: nothing to gain in R from adding a flag action on top.
Not measured: the real exit R of the live cut; 23 flagged fires only (small).
