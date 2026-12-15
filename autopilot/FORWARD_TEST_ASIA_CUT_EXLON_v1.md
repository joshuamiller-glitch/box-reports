# Forward read of the Asia early-cut pack AS_cut3_h300s by month (EX-LON v1)

**READ THIS FIRST: this is NOT yet a never-seen test.** The shipped pack (AS_cut3_h300s, final fit built 2026-12-15 about 17:50Z) was fitted on EVERY Asia trade row up to the last night in the tables, **2026-12-09** (build_early_pack.py: final fit on all rows). So Nov and early Dec 2026 are INSIDE the shipped fit's training data, and the only genuinely unseen Asia trades are those after 2026-12-09, for which I have no per-second input rows (my per-second tables, secin, end at 2026-12-09). The scores used below are the stored **out-of-fold** committee_p of the pack (trainscores_AS_cut3_h300s.parquet: each row scored by members that did not see its fold), read with the shipped frozen lines.json (LOW 0.1223, MEDIUM 0.3699, HIGH 0.6101) and K = 5, first fire per trade. So the months are out-of-fold reads of the shipped lines and members, not the final fit scoring unseen days. A true forward test needs per-second input rows for Asia trades after 2026-12-09, or a refit whose training stops before the test window; I have not built either.

Right = EX-GATE cut_right (exit counted). Fires per 100 = first fires per 100 trades of the month. Training rate = manifest first-fire rates at the three dials (33.7 / 17.5 / 6.0). Target touched = fires on trades that later ended at the target / target trades. Stop-before = full-stop trades fired before the stop by minute 1 / 2 / 5 / 10 (% of full-stop trades). No profit table.

## Dial LOW (training rate 33.7 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 360 | 50.6 | 0.753 | 136 | 7 / 35 | 23.1 / 27.9 / 36.2 / 41.9 |
| 2026-08 | 258 | 38.8 | 0.630 | 206 | 2 / 22 | 16.7 / 20.3 / 29.0 / 38.4 |
| 2026-09 | 270 | 37.8 | 0.706 | 311 | 5 / 20 | 15.0 / 17.5 / 21.7 / 23.3 |
| 2026-10 | 294 | 45.6 | 0.746 | 166 | 5 / 31 | 23.4 / 25.7 / 32.7 / 38.0 |
| 2026-11 | 240 | 54.6 | 0.756 | 55 | 6 / 31 | 38.8 / 46.7 / 53.9 / 59.2 |
| 2026-12 | 85 | 55.3 | 0.745 | 47 | 4 / 9 | 34.4 / 37.5 / 48.4 / 51.6 |
| 2026-07..12 | 1507 | 46.2 | 0.727 | 120 | 29 / 148 | 24.6 / 28.8 / 36.4 / 41.8 |
| 2026-01..06 | 1526 | 40.3 | 0.696 | 140 | 13 / 143 | 21.9 / 27.5 / 34.4 / 38.0 |
| 2024-07..2026-12 (all) | 6223 | 34.3 | 0.696 | 150 | 66 / 466 | 21.3 / 25.4 / 31.5 / 35.5 |

## Dial MEDIUM (training rate 17.5 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 360 | 30.3 | 0.833 | 322 | 3 / 35 | 6.6 / 9.6 / 16.6 / 22.3 |
| 2026-08 | 258 | 19.0 | 0.755 | 517 | 0 / 22 | 5.8 / 6.5 / 12.3 / 17.4 |
| 2026-09 | 270 | 20.4 | 0.927 | 835 | 1 / 20 | 4.2 / 5.8 / 8.3 / 12.5 |
| 2026-10 | 294 | 23.8 | 0.857 | 378 | 2 / 31 | 4.7 / 7.0 / 12.9 / 17.0 |
| 2026-11 | 240 | 33.8 | 0.840 | 114 | 1 / 31 | 19.1 / 23.0 / 31.6 / 36.2 |
| 2026-12 | 85 | 34.1 | 0.931 | 173 | 0 / 9 | 10.9 / 18.8 / 25.0 / 32.8 |
| 2026-07..12 | 1507 | 26.1 | 0.849 | 304 | 7 / 148 | 8.2 / 11.1 / 17.3 / 22.3 |
| 2026-01..06 | 1526 | 22.3 | 0.820 | 416 | 4 / 143 | 5.9 / 8.4 / 14.1 / 19.9 |
| 2024-07..2026-12 (all) | 6223 | 18.0 | 0.826 | 371 | 15 / 466 | 6.6 / 9.0 / 14.2 / 18.8 |

## Dial HIGH (training rate 6.0 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 360 | 12.2 | 0.791 | 298 | 1 / 35 | 3.1 / 5.7 / 8.3 / 12.2 |
| 2026-08 | 258 | 5.0 | 0.846 | 468 | 0 / 22 | 2.2 / 2.9 / 3.6 / 7.2 |
| 2026-09 | 270 | 4.4 | 0.833 | 490 | 1 / 20 | 0.8 / 2.5 / 2.5 / 3.3 |
| 2026-10 | 294 | 7.1 | 0.952 | 371 | 0 / 31 | 1.2 / 1.8 / 4.1 / 8.2 |
| 2026-11 | 240 | 18.3 | 0.909 | 168 | 1 / 31 | 9.2 / 11.8 / 16.4 / 21.7 |
| 2026-12 | 85 | 17.6 | 1.000 | 281 | 0 / 9 | 3.1 / 6.2 / 14.1 / 21.9 |
| 2026-07..12 | 1507 | 9.9 | 0.878 | 284 | 3 / 148 | 3.3 / 5.1 / 7.8 / 11.8 |
| 2026-01..06 | 1526 | 8.1 | 0.918 | 384 | 1 / 143 | 2.0 / 3.5 / 5.2 / 8.8 |
| 2024-07..2026-12 (all) | 6223 | 6.6 | 0.897 | 331 | 6 / 466 | 2.4 / 3.8 / 5.8 / 8.7 |

## Act-rate drift

- LOW: pooled over all 6,223 trades the rate is 34.3 per 100 (training 33.7: consistent). It has run higher since: 40.3 per 100 for 2026-01..06, 46.2 for 2026-07..12 (month range 37.8-55.3; Nov 54.6, Dec 55.3 on 85 trades). MEDIUM 22.3 -> 26.1 (Nov 33.8), HIGH 8.1 -> 9.9 (Nov 18.3). My July-to-December LOW figure (46.2) is not the 37.7 the lead quoted: it may be a different set of trades or the plain vote against the committee line, so check which one the live pack acts on.
- Right share at LOW is steady at 0.70-0.75 (0.727 July-Dec), median fire about 120-310 s, target trades touched 29 of 148 July-December: so the extra cuts are not worse by right share, they are just more of them. The share of full stops cut before the stop rises in November (minute 10: 59 % at LOW).
- **Option, not a change: a rate-targeted LOW line.** A committee line of 0.582 (from the 2026-09-01 onward score distribution, out-of-fold) holds LOW at 11.9 per 100 on those 889 trades (the shipped LOW line gives 46.6 there). At 0.582: right 0.915, median fire 280 s, target trades touched 2 of 91, full stops cut before the stop by minute 1 / 2 / 5 / 10 = 4.5 / 6.7 / 9.9 / 14.8 %. The line is set on the same months it is read on, so it is a rate description, not an out-of-sample result. That line is close to the shipped HIGH line (0.610), which already sits at 9.9 per 100 July-December at right 0.878.

## What I cannot say yet

- Whether the shipped final fit holds on trades it has not seen (after 2026-12-09): no input rows exist for them here.
- Per-month right shares rest on 47-182 fires (Dec 47), so single months move by several points.

Files: box 1 /mnt/l2/l2vast/_exlon_box1/work/FWD_AS_CUT.csv (all months, all dials), fwd_cut.py; serverC copy of the scores /mnt/l2/l2vast/_exlon_kofade/ff/oof/trainscores_AS_cut3_h300s.parquet.
