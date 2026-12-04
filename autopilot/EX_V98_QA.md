# EX_V98_QA (EX-FIT, 4 Dec 2026; order 0055Z)

## 1-3. Answers on the prior-day-range state used by the exact rows
(1) The state is BAR-based, built from the 1-minute NQ bars (/mnt/l2/l2vast/_bars/time_m_1, bars built from the prints): front contract of each ET date by RTH volume, R = highest bar high minus lowest bar low over bars with start 09:30 <= t < 16:00 ET, in index points (ticks / 4); a day counts with >= 300 such minute bars. The 20-day median is pandas rolling(20, min_periods = 10).median() over the COUNTED ranges ending d-1: for 20 values (even) it is the MEAN OF THE MIDDLE TWO. ratio(d) = R(d-1) / median(R(d-20) .. R(d-1)) (d-1 = the last counted day before d). The bar file ends 2026-11-13, so the last 25 trading days available are 2026-10-07 .. 2026-11-13 (2026-11-16 .. 12-03 cannot be computed from the research bars; ratio for 11-16 = 1.311 from R(11-13) = 703.75). The days 2026-11-02 .. 11-04 are absent in the bars (no counted day), so R(d-1) for 11-05 is the 10-30 range.
```
bars end: 2026-11-13 | counted RTH days 898 | rolling median of an even window = mean of the middle two (pandas rolling(20).median)
| trading day d | R(d-1) pts | median of 20 counted ranges ending d-1 | ratio(d) | NP-DOW half (<= 0.75) |
|---|---|---|---|---|
| 2026-10-07 | 158.75 | 286.50 | 0.554 | YES |
| 2026-10-08 | 279.25 | 286.88 | 0.973 | no |
| 2026-10-09 | 577.75 | 298.25 | 1.937 | no |
| 2026-10-12 | 189.00 | 298.25 | 0.634 | YES |
| 2026-10-13 | 204.50 | 286.88 | 0.713 | YES |
| 2026-10-14 | 223.50 | 286.88 | 0.779 | no |
| 2026-10-15 | 582.75 | 286.88 | 2.031 | no |
| 2026-10-16 | 574.25 | 298.25 | 1.925 | no |
| 2026-10-19 | 777.00 | 314.38 | 2.472 | no |
| 2026-10-20 | 329.75 | 314.38 | 1.049 | no |
| 2026-10-21 | 511.75 | 328.25 | 1.559 | no |
| 2026-10-22 | 342.00 | 328.25 | 1.042 | no |
| 2026-10-23 | 561.75 | 328.25 | 1.711 | no |
| 2026-10-26 | 339.00 | 334.38 | 1.014 | no |
| 2026-10-27 | 406.75 | 334.38 | 1.216 | no |
| 2026-10-28 | 386.75 | 340.50 | 1.136 | no |
| 2026-10-29 | 241.75 | 340.50 | 0.710 | YES |
| 2026-10-30 | 272.00 | 334.38 | 0.813 | no |
| 2026-11-05 | 627.75 | 340.50 | 1.844 | no |
| 2026-11-06 | 640.00 | 364.38 | 1.756 | no |
| 2026-11-09 | 436.50 | 396.75 | 1.100 | no |
| 2026-11-10 | 813.00 | 421.62 | 1.928 | no |
| 2026-11-11 | 574.00 | 421.62 | 1.361 | no |
| 2026-11-12 | 498.00 | 467.25 | 1.066 | no |
| 2026-11-13 | 607.75 | 504.88 | 1.204 | no |
last counted day 2026-11-13 range 703.75; next day state (for the first day after the file) = 1.311
NP stack cap in the R220 row: ['{"tags": ["MF2", "MF3", "MF30"], "profit": 15680.0, "loss": 0.0}'] stream caps [('MF2', [84000.0, 25200.0]), ('MF3', [84000.0, 25200.0]), ('MF30', [56000.0, 16800.0])]
hook order: ['dx_sizeneutral', 'dx_sizeneutral_tgt', 'dx_algo_ir', 'wnt_hooks', 'lay_hooks', 'dl_hooks', 'dl_hooks', 'sizer_hooks']

```
(2) Yes: in the exact TL3_EXF_R220_NP_DOW75 row the DOW event lots are thinned FIRST (6 -> 3 on ratio <= 0.75 days, in the event file) and the ER sizer (thr 0.4, lo 0.5, half-up rounding) acts afterwards in the engine (hook order ... lay_hooks, dl_hooks, dl_hooks, sizer_hooks): 6 -> 3 -> 2 (floor(3 x 0.5 + 0.5) = 2) on a weak-sizer entry, 3 lots on a normal one. The NY PM stack profit stop stays at 15,680 (= 11,200 x 14 / 10, the full-lot value at 14 lots) on half-size days: the cap is a set constant, not rescaled by the day's lots; stream caps [84,000, 25,200] likewise unchanged.
(3) Holidays and days with < 300 RTH minute bars are NOT counted: they have no state (full size), and R(d-1) for the next counted day is the LAST COUNTED day before it (the median window also skips them).
