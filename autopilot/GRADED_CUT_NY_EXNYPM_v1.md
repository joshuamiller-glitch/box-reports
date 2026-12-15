# GRADED_CUT_NY_EXNYPM_v1: the graded cut as an action for NY AM and NY PM (three steps, never the last lot) (EX-NYPM, 15 Dec 2026; counts only, no profit tables)

Set: the LIVE NY early-cut set (V1 cut3_v0b committee, stored out-of-fold scores, month folds; lines.json committee lines) read with the graded action of the Asia h300s pack: step 1 at the loosest line sells down to 2/3 of the INITIAL lots, step 2 at the middle line down to 1/3, step 3 at the tightest line down to 1/3; lots sold = open lots - max(1, floor(initial lots x share)), never the last lot, 0 if already at or below; open lots = initial lots, halved (initial - floor(initial / 2)) from the half-sale second; K = 5 consecutive seconds, first fire per line per trade. Lines (committee odds; NY AM: 0.167 / 0.315 / 0.538 at the first-fire rates 30.3% / 20.2% / 10.1%; NY PM: 0.062 / 0.155 / 0.339 at 45.9% / 30.6% / 15.3%): in the NY pack the 'LOW' dial is the TIGHTEST line, here the steps are ordered by odds. Worst-case loss reduction at the cut = (lots sold / initial lots) x (1 + open result in R) = the sold share of the distance to the original stop, in R of the initial risk and in ticks (x stop points / 0.25). Target touched = fired trades that end at the target (bare replay); full-stop trades cut = fired trades that end at the original stop. Lots: the cut tables' initial lots (mean about 3.3).

## NY AM, last six months: 1801 trades, 396 target trades, 281 full-stop trades

| step (dial name in the pack) | line | cuts per 100 trades | cuts that sell per 100 | lots sold per cut (initial lots) | worst-case loss reduction R / ticks | target trades touched (per 100, % of target trades) | full-stop trades cut (% of all) | median second |
|---|---|---|---|---|---|---|---|---|
| step 1 (loosest line) (HIGH) | 0.167 | 38.3 | 35.1 | 1.37 (3.4) | 0.272 / 89 | 92 (5.11, 23.2%) | 191 (68.0%) | 44 |
| step 2 (MEDIUM) | 0.315 | 26.4 | 24.5 | 2.30 (3.4) | 0.316 / 99 | 46 (2.55, 11.6%) | 149 (53.0%) | 87 |
| step 3 (tightest line) (LOW) | 0.538 | 13.6 | 12.8 | 2.40 (3.5) | 0.176 / 54 | 11 (0.61, 2.8%) | 96 (34.2%) | 135 |

## NY AM, all months: 8130 trades, 1697 target trades, 1177 full-stop trades

| step (dial name in the pack) | line | cuts per 100 trades | cuts that sell per 100 | lots sold per cut (initial lots) | worst-case loss reduction R / ticks | target trades touched (per 100, % of target trades) | full-stop trades cut (% of all) | median second |
|---|---|---|---|---|---|---|---|---|
| step 1 (loosest line) (HIGH) | 0.167 | 30.3 | 28.1 | 1.48 (3.6) | 0.262 / 81 | 301 (3.70, 17.7%) | 724 (61.5%) | 71 |
| step 2 (MEDIUM) | 0.315 | 20.2 | 19.1 | 2.47 (3.6) | 0.297 / 89 | 144 (1.77, 8.5%) | 555 (47.2%) | 131 |
| step 3 (tightest line) (LOW) | 0.538 | 10.1 | 9.6 | 2.58 (3.7) | 0.159 / 46 | 37 (0.46, 2.2%) | 349 (29.7%) | 196 |

## NY PM, last six months: 653 trades, 149 target trades, 132 full-stop trades

| step (dial name in the pack) | line | cuts per 100 trades | cuts that sell per 100 | lots sold per cut (initial lots) | worst-case loss reduction R / ticks | target trades touched (per 100, % of target trades) | full-stop trades cut (% of all) | median second |
|---|---|---|---|---|---|---|---|---|
| step 1 (loosest line) (HIGH) | 0.062 | 55.0 | 54.7 | 1.62 (3.9) | 0.347 / 70 | 98 (15.01, 65.8%) | 103 (78.0%) | 5 |
| step 2 (MEDIUM) | 0.155 | 40.6 | 40.6 | 2.73 (3.9) | 0.522 / 92 | 68 (10.41, 45.6%) | 85 (64.4%) | 42 |
| step 3 (tightest line) (LOW) | 0.339 | 20.8 | 20.8 | 2.80 (4.0) | 0.340 / 56 | 23 (3.52, 15.4%) | 57 (43.2%) | 130 |

## NY PM, all months: 3543 trades, 669 target trades, 685 full-stop trades

| step (dial name in the pack) | line | cuts per 100 trades | cuts that sell per 100 | lots sold per cut (initial lots) | worst-case loss reduction R / ticks | target trades touched (per 100, % of target trades) | full-stop trades cut (% of all) | median second |
|---|---|---|---|---|---|---|---|---|
| step 1 (loosest line) (HIGH) | 0.062 | 45.9 | 45.2 | 1.52 (3.9) | 0.314 / 63 | 389 (10.98, 58.1%) | 515 (75.2%) | 17 |
| step 2 (MEDIUM) | 0.155 | 30.6 | 30.6 | 2.69 (3.8) | 0.473 / 82 | 247 (6.97, 36.9%) | 415 (60.6%) | 70 |
| step 3 (tightest line) (LOW) | 0.339 | 15.3 | 15.3 | 2.73 (3.9) | 0.302 / 49 | 84 (2.37, 12.6%) | 284 (41.5%) | 151 |

## Reading

Each step on its own is the live set at that line (the same fires the live set already makes at its three dials: this page adds only the SELL SIZE and the loss reduction of the graded form). The floor (5 per 100) holds at every step in both sessions. NY AM: the tightest step cuts 10.1 per 100 trades and touches few target trades; the loosest step cuts 30 per 100 and touches more (see the table). The graded form sells a share of the lots at the loosest line and the rest only as the odds rise, so the target trades touched at the loosest line lose only a third of their lots: that is the point of the graded action; the target-trade COUNT touched is the same as the live set's at that line. Caveats: out-of-fold month folds (the lines come from the same pooled scores); the half-sale second is taken from the prot table; the distance uses the original stop at -1 R (the stop to entry is not simulated).

Rate drift: in the last six months the live NY sets cut more often than their first-fire rates in training (NY AM step 1 / 2 / 3: 38.3 / 26.4 / 13.6 per 100 vs 30.3 / 20.2 / 10.1; NY PM 55.0 / 40.6 / 20.8 vs 45.9 / 30.6 / 15.3), as for the Asia pack. Worst-case loss reduction (last six months) NY AM 0.27 / 0.32 / 0.18 R, NY PM 0.35 / 0.52 / 0.34 R; target trades touched per 100: NY AM 5.1 / 2.6 / 0.6, NY PM 15.0 / 10.4 / 3.5.
