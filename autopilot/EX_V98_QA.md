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

## 4. Print-based vs bar-based RTH range, and the extension to 11-16..12-03 (order 0130Z)
Prints: the mbp-10 trade prints (NQ_mbp10_extra, action T, front instrument by traded size, 09:30-16:00 ET, 390 distinct RTH minutes) vs the 1-minute bars: 2026-11-12: print R 607.75 = bar R 607.75; 2026-11-13: 703.75 = 703.75 (identical highs and lows; the bars are built from the same prints). The tape for 11-16 .. 12-02 EXISTS as 4-hour mbp-10 chunks (NQ_mbp10_extra, 11-12 .. 12-02; 12-02 only to 13:00Z; none for 12-03); the extraction is running (about 2-3 minutes per day): print R for 11-16 481.50, 11-17 692.50, 11-18 403.75, 11-19 1,278.75, 11-20 1,527.75 so far. Extended state (bar R to 11-13, print R after): 11-16 1.311, 11-17 0.954, 11-18 1.372, 11-19 0.824, 11-20 2.533 (state for 11-23 = 2.883): no NP-DOW half day in 11-16..11-20. The rest (11-23 .. 12-02) is added in MORNING.md when the extraction finishes.
## 5. v99 = v98 (= v97F) + LNJ18 x1 + NPA10 x2, and the MX16 slot (exact TG)
```
v98 (= v97F) +4347k DD 26.0k ww -17.6k wd -25.8k L13 DD 21.9k L26 DD 21.9k score 167.4
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| A: v98 + LNJ18 x1 + NPA10 x2 | +4408k | 101.4% | 26.9k | -17.0k | -24.8k | 22.8k / 22.8k | 163.7 | 6/10, 5/10 | 27/30 | | WF 75/77/77
|    v98 + LNJ18 x1 only | +4355k | 100.2% | 26.9k | -17.0k | -25.8k | 21.9k / 21.9k | 161.7 | 6/10, 6/10 | 24/30 | | WF 49/69/92
|    v98 + NPA10 x2 only | +4401k | 101.2% | 26.0k | -17.6k | -24.8k | 22.8k / 22.8k | 169.4 | 9/10, 9/10 | 28/30 | | WF 73/73/77
LADDER of A:
x1 +4408k DD 26.9k (x1.00) ww -17.0k wd -24.8k score 163.7
x2 +8533k DD 50.7k (x1.88) ww -34.0k wd -46.8k score 168.3
x3 +12918k DD 77.6k (x2.88) ww -48.7k wd -71.6k score 166.4
x5 +21270k DD 128.4k (x4.77) ww -82.7k wd -118.4k score 165.7
NESTED over {A, LNJ18, NPA10}: picked 4/10; test DD<=v98 0, income>=97% 4, mean test DD +3.7%; picks ['A', None, 'LNJ18', None, 'A', None, None, 'A', None, None]

C. MX16 slot: lots and replacement on the v97 Asia (all else v98); stack cap 1,000 x lots
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| MX16 6 -> 5 | +4325k | 99.5% | 26.0k | -17.6k | -25.8k | 21.3k / 21.6k | 166.5 | 1/10, 10/10 | 20/30 | | WF 48/50/54
| MX16 6 -> 4 | +4217k | 97.0% | 25.8k | -18.4k | -25.8k | 21.6k / 21.6k | 163.1 | 1/10, 8/10 | 30/30 | | WF 34/42/23
| MX16 4 + V3C18d15 +2 lots | +4302k | 99.0% | 26.1k | -18.6k | -26.1k | 21.9k / 21.9k | 164.6 | 6/10, 6/10 | 29/30 | | WF 55/62/54
| MX16 4 + V2 +2 lots | +4281k | 98.5% | 25.8k | -18.5k | -25.8k | 24.0k / 24.0k | 165.6 | 5/10, 10/10 | 30/30 | | WF 48/73/62
| MX16 4 + MX02 +1, N0083 +1 | +4378k | 100.7% | 27.7k | -20.8k | -24.5k | 24.7k / 24.7k | 158.1 | 5/10, 5/10 | 16/30 | | WF 40/31/15
| MX16 removed (no replacement) | +3956k | 91.0% | 30.0k | -20.2k | -25.8k | 30.0k / 30.0k | 131.8 | 0/10, 4/10 | 30/30 | | WF 30/31/15
| MX16 -> MX25 x6 | +3968k | 91.3% | 27.9k | -19.9k | -25.0k | 26.6k / 26.6k | 142.1 | 0/10, 3/10 | 30/30 | | WF 27/27/15
| MX16 -> RDO10 x5 | +3991k | 91.8% | 29.6k | -20.2k | -25.6k | 29.6k / 29.6k | 135.0 | 0/10, 6/10 | 30/30 | | WF 36/35/15
| MX16 -> BOTH7_vol_500 x6 | +4012k | 92.3% | 29.6k | -20.2k | -25.6k | 29.6k / 29.6k | 135.7 | 0/10, 6/10 | 30/30 | | WF 36/35/15
NESTED over the MX16 rows: picked 8/10; test DD<=v98 2, income>=97% 7, mean test DD +2.6%; picks [None, 'MX16 4 + V3C18d15 +2 lots', 'MX16 4 + V2 +2 lots', 'MX16 4 + MX02 +1, N0083 +1', 'MX16 4 + MX02 +1, N0083 +1', 'MX16 4 + MX02 +1, N0083 +1', 'MX16 6 -> 4', None, 'MX16 4 + V3C18d15 +2 lots', 'MX16 4 + MX02 +1, N0083 +1']

```
FIRST LINE: v99 = +4,408k (101.4% of v98) / DD 26.9k (v98 26.0k: +0.9k WORSE) / ww -17.0k / wd -24.8k / L13 DD 22.8k / L26 DD 22.8k / score 163.7; held-out 6/10 and 5/10; luck 27/30; WF 75% / 77% / 77%; ladder DD x1.88 / x2.88 / x4.77 (x2 +8,533k / 50.7k, x3 +12,918k / 77.6k, x5 +21,393k / 128.4k; scores 166-168); nested over {v99, LNJ18 alone, NPA10 alone}: picked 4/10, test DD <= v98 in 0, mean test DD +3.7%. Reading: on top of v98 the survivors add income (+1.4%) but no DD cut: NPA10 x2 alone is neutral on DD (26.0k, held-out 9/10 and 9/10, luck 28, income +1.2%) and LNJ18 x1 alone RAISES DD to 26.9k (held-out 6/10, 6/10): the deep v98 episodes are not touched by them any more (they were found on v96). C. MX16 slot: nothing passes: lots 6 -> 5 leaves DD 26.0k (99.5% income, held-out score 1/10), 6 -> 4 25.8k at 97.0% (held-out 1/10, 8/10, WF 34%); freed lots on V3C18d15 / V2 / MX02 / N0083 lower DD by 0 to 0.2k at best (or raise it); removing MX16 loses 9% income and raises DD to 30.0k; replacing it with MX25 x6 / RDO10 x5 / BOTH7_vol_500 x6 loses 7.7-8.7% income (DD 27.9-29.6k): MX16 carries its slot.
