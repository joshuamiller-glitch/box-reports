# Why the early-cut sets act less in Nov-Dec: diagnosis (EX-LON v1)

**Plain answer.** (1) The v1b early-cut set (the one my V1 read-out picked and the lines of the relay's "v1b-type" sets) really acts less since late October: Asia v1b fires on 0-3.3 trades per 100 in four of the six weeks from 11-02 (0, 1.0, 2.0, 3.3; 11.4 in the week of 11-30, 1.8 in the week of 12-07) (it was 6-18 per 100 in September and early October). This is NOT an artefact of missing rows: every Asia trade in the period has per-second inputs, price paths and scores. The cause is a real change in the inputs: the trees member of the committee scores higher in the first 300 s from the week of 10-19 on (median of its first-300-s peak 0.065 before, 0.12-0.19 in November), but the linear member does not move (0.052-0.061), and the committee needs both members above their lines for 5 seconds in a row: share of trades where that happens fell from about 0.19 to 0.05-0.09. (2) London v1b has 0 acts on 44 + 16 trades in Nov-Dec; the expected number at its Sep-Oct rate (5-17 per 100) is 3-4 fires, so zero is unlikely but not far out (small sample); London score peaks show no shift. (3) The shipped AS_cut3_h300s is a different object (stop-300 members, fitted 2026-12-15 on all rows): its 38 per 100 (vote, all trades) is the OUT-OF-FOLD rate; the final fit scored on the same trades acts on far more (below). So: the v1b set idles, the h300s set does not; which of the two the relay runs I cannot see (only the relay knows the installed list; my V1 read-out picked v1b, the mirror carries h300s since about 18:05Z).

## 1. Asia v1b, by week (committee = both members above their frozen lines, K = 5, first fire; out-of-fold scores; all 1,090 Asia trades since 2026-09-01 have secin rows, paths and scores: 0 skipped)

| week from | trades | scored | fires | acts per 100 (scored = all) | median first-300-s peak, trees | median peak, linear anchor | share of trades where both members cross their lines for 5 s |
|---|---|---|---|---|---|---|---|
| 2026-08-31 | 54 | 54 | 9 | 16.7 | 0.066 | 0.052 | 0.259 |
| 2026-09-07 | 76 | 76 | 9 | 11.8 | 0.064 | 0.052 | 0.184 |
| 2026-09-14 | 55 | 55 | 10 | 18.2 | 0.065 | 0.052 | 0.182 |
| 2026-09-21 | 56 | 56 | 8 | 14.3 | 0.065 | 0.053 | 0.196 |
| 2026-09-28 | 74 | 74 | 5 | 6.8 | 0.061 | 0.054 | 0.189 |
| 2026-10-05 | 66 | 66 | 7 | 10.6 | 0.062 | 0.054 | 0.197 |
| 2026-10-12 | 70 | 70 | 6 | 8.6 | 0.066 | 0.054 | 0.171 |
| 2026-10-19 | 76 | 76 | 4 | 5.3 | 0.077 | 0.057 | 0.118 |
| 2026-10-26 | 98 | 98 | 5 | 5.1 | 0.070 | 0.056 | 0.122 |
| 2026-11-02 | 37 | 37 | 0 | 0.0 | 0.188 | 0.055 | 0.054 |
| 2026-11-09 | 101 | 101 | 1 | 1.0 | 0.116 | 0.058 | 0.089 |
| 2026-11-16 | 99 | 99 | 2 | 2.0 | 0.144 | 0.061 | 0.081 |
| 2026-11-23 | 92 | 92 | 3 | 3.3 | 0.132 | 0.060 | 0.065 |
| 2026-11-30 | 79 | 79 | 9 | 11.4 | 0.069 | 0.057 | 0.152 |
| 2026-12-07 | 57 | 57 | 1 | 1.8 | 0.116 | 0.060 | 0.158 |

Lines: trees 0.1037, linear 0.0779 (V1READ_AW_cut3_v1b.json). Pooled over the whole period the set acted on 14.2 per 100 (1,817 trades since July: 7.3 per 100).

## 2. Which inputs moved (Asia, seconds 60-300 of every trade, medians September-October against November-December, shift in units of the September-October spread)

| input | median Sep-Oct | median Nov-Dec | shift in IQR |
|---|---|---|---|
| N12_rng60R | 0.183 | 0.350 | +1.00 |
| N1_pbR | 0.139 | 0.279 | +0.72 |
| gbT | 0.106 | 0.208 | +0.66 |
| wR | 0.156 | 0.287 | +0.60 |
| pkR | 0.125 | 0.246 | +0.56 |
| pkT | 0.096 | 0.200 | +0.56 |
| life_left | 1602.363 | 458.000 | -0.43 |
| F1_es5 | 0.010 | 0.024 | +0.41 |

The range and peak features in R units rise by half to one spread (N12_rng60R +1.0, N1_pbR +0.7, gbT +0.7, wR +0.6, pkR +0.6, pkT +0.6): trades in Nov-Dec swing more within 60-300 s relative to their stop distance, and have fewer seconds left (life_left -0.4). The cross-market inputs move little (F1_es5 +0.4, F4_ym5 +0.3; NaN share 0.01-0.04 in Nov-Dec, 0.0 before; V_take is 90 % NaN in Nov-Dec). This is a real change in what the committee sees, not missing rows.

## 3. Asia h300s (shipped), the coverage hole and the real act rate

- Coverage: 201 of 1,090 Asia trades since 09-01 (18 %) have no row in trainscores / the OOF set of h300s (v1b has all of them): the stop-300 label table is missing for those trades (the build drops rows without a label; 38 of the 101 trades of the week 11-09 and 24 of 57 of the week 12-07), plus 8 trades of 5 s or less and 22 of 60 s or less. They all have per-second inputs and paths, and the live pack scores every second regardless. So my weekly 38 per 100 (vote, all trades as denominator, out-of-fold) counts these 18 % as never acting, which understates; 46 per 100 (scored trades only) is the other end.
- The final fit scored on all trades since 09-01 (my own replay: trees + linear final models, isotonic calibration, plain vote at the frozen lines_vote LOW lines, K = 5): LOW 59.5 per 100 on all trades (57.3 on the scored, 69.7 on the 201 unscored trades, which were never in its training), MEDIUM 34.3, HIGH 19.6; November weeks 63-87 per 100 at LOW. The scored part is in-sample (inflated); the 201 unscored trades are not in the training set and still read 70 per 100 at LOW and 48 at MEDIUM. So the shipped final fit very probably acts on far more than the out-of-fold 38 / 31.0 per 100 the manifest and my forward page quote: the isotonic map and the lines were built from out-of-fold scores, the final fit's scores are spread differently. This is unverified against live fires: the daily check on live trades from 12-10 (FORWARD_TEST_ASIA_CUT_EXLON_v3.md) is the test: if the live LOW rate is near 60-70 per 100 rather than 38, the dial is too loose and the rate-targeted line is the fix.

| week from | trades | out-of-fold scored | final-fit LOW per 100 (all trades) | final-fit MEDIUM | final-fit HIGH |
|---|---|---|---|---|---|
| 2026-08-31 | 54 | 47 | 46.3 | 18.5 | 3.7 |
| 2026-09-07 | 76 | 75 | 39.5 | 18.4 | 6.6 |
| 2026-09-14 | 55 | 53 | 30.9 | 9.1 | 5.5 |
| 2026-09-21 | 56 | 54 | 37.5 | 26.8 | 10.7 |
| 2026-09-28 | 74 | 67 | 58.1 | 32.4 | 14.9 |
| 2026-10-05 | 66 | 55 | 42.4 | 19.7 | 15.2 |
| 2026-10-12 | 70 | 60 | 52.9 | 28.6 | 14.3 |
| 2026-10-19 | 76 | 66 | 56.6 | 26.3 | 17.1 |
| 2026-10-26 | 98 | 87 | 60.2 | 31.6 | 16.3 |
| 2026-11-02 | 37 | 23 | 86.5 | 56.8 | 43.2 |
| 2026-11-09 | 101 | 63 | 75.2 | 48.5 | 26.7 |
| 2026-11-16 | 99 | 63 | 81.8 | 56.6 | 35.4 |
| 2026-11-23 | 92 | 77 | 69.6 | 42.4 | 21.7 |
| 2026-11-30 | 79 | 66 | 63.3 | 39.2 | 26.6 |
| 2026-12-07 | 57 | 33 | 75.4 | 45.6 | 33.3 |

## 4. London v1b

| week from | trades | fires | acts per 100 | median peak, trees | median peak, anchor | share both cross |
|---|---|---|---|---|---|---|
| 2026-08-31 | 38 | 4 | 10.5 | 0.068 | 0.042 | 0.105 |
| 2026-09-07 | 42 | 4 | 9.5 | 0.062 | 0.042 | 0.190 |
| 2026-09-14 | 35 | 5 | 14.3 | 0.072 | 0.042 | 0.143 |
| 2026-09-21 | 22 | 2 | 9.1 | 0.057 | 0.043 | 0.091 |
| 2026-09-28 | 42 | 4 | 9.5 | 0.071 | 0.043 | 0.095 |
| 2026-10-05 | 24 | 1 | 4.2 | 0.064 | 0.045 | 0.042 |
| 2026-10-12 | 28 | 2 | 7.1 | 0.091 | 0.045 | 0.071 |
| 2026-10-19 | 40 | 7 | 17.5 | 0.069 | 0.043 | 0.225 |
| 2026-10-26 | 29 | 2 | 6.9 | 0.075 | 0.043 | 0.069 |
| 2026-11-02 | 16 | 0 | 0.0 | 0.071 | 0.046 | 0.000 |
| 2026-11-09 | 12 | 0 | 0.0 | 0.071 | 0.053 | 0.000 |
| 2026-11-16 | 4 | 0 | 0.0 | 0.270 | 0.056 | 0.250 |
| 2026-11-23 | 10 | 0 | 0.0 | 0.069 | 0.046 | 0.000 |
| 2026-11-30 | 14 | 0 | 0.0 | 0.100 | 0.045 | 0.000 |
| 2026-12-07 | 4 | 0 | 0.0 | 0.089 | 0.041 | 0.000 |

London has 0 fires on 44 + 16 trades in Nov-Dec. All London trades are scored with paths. The first-300-s peaks do not shift (trees 0.06-0.10, anchor 0.04-0.05), and the same range inputs shift as in Asia (N12_rng60R +1.2 spreads, wR +1.0, N1_pbR +0.7). With so few trades (4-16 a week) I cannot call this a drift: the expected fires at the Sep-Oct rate are 3-4, so zero has a probability of about 3-7 %. Reading: unproven.

## What to do

- The v1b-type sets idle in Nov-Dec for a real reason (trees up, linear flat, so the committee does not agree). If the relay runs v1b, its act rate since 10-26 is about 0-3 per 100 against the 14 per 100 it was built for; it is a committee-agreement problem, not a data hole.
- If the relay runs h300s, the risk is the opposite: possibly far MORE cuts than the 31-38 per 100 quoted. Watch the first live days.
- Not done: a live fires file does not exist yet; I did not check the relay logs.

Files: /mnt/l2/l2vast/_work_exlon/DIAG_NOVDEC.pkl, DIAG2.pkl, scripts diag.py and diag2.py, logs/diag.log.
