# ASIA_GRINDER_SCREEN_EXLON_v1 (EX-LON, 14 Dec 2026): the Asia slow-loss exits (AS-PNF, KO-FIB, KO-RVWB)
Research only. Dollars of the exit-type tables = label-file engine dollars (K15-scale; the worst night matches EX-GATE's -46.7k). Model rows = exact K10 step-table deltas (chain of one act per trade at the first flagged step), 3-seed average, causal file, rolling 2026 months.

## (1) Exit-type table, three books, 2026 (all nights) and the 10 worst nights (-46.8k .. -30.4k: 2026-03-23, 08-10, 11-09, 02-05, 07-14, 09-14, 10-08, 01-20, 07-30, 11-20)
Slow-loss exit = algo exits ExAlgoAll_neverworked / uwclock / UWTime / cutat / noprog / stall with a loss. Counts, mean and sum of dollars:
| book | exit | 2026 n | mean | sum | worst-10 n | worst-10 sum |
|---|---|---|---|---|---|---|
| AS-PNF | neverworked | 43 | -3,444 | -148.1k | 3 | -10.9k |
| AS-PNF | uwclock | 19 | -2,566 | -48.8k | 2 | -7.3k |
| AS-PNF | cutat | 5 | -5,399 | -27.0k | 1 | -4.6k |
| AS-PNF | UWTime | 43 | +1,093 | +47.0k | 0 | 0 |
| AS-PNF | Stop (incl. locked profits) | 421 | +802 | +337.7k | 31 | -56.7k |
| KO-FIB | neverworked | 52 | -2,805 | -145.9k | 1 | -4.0k |
| KO-FIB | cutat | 39 | -2,811 | -109.6k | 0 | 0 |
| KO-FIB | UWTime | 25 | +2,898 | +72.4k | 0 | 0 |
| KO-FIB | Stop | 480 | +741 | +355.5k | 33 | -86.7k |
| KO-RVWB | neverworked | 61 | -3,640 | -222.0k | 3 | -8.7k |
| KO-RVWB | uwclock | 45 | -2,198 | -98.9k | 4 | -16.0k |
| KO-RVWB | cutat | 20 | -3,926 | -78.5k | 0 | 0 |
| KO-RVWB | UWTime | 187 | -375 | -70.1k | 25 | -87.8k |
| KO-RVWB | Stop | 227 | -275 | -62.4k | 12 | -28.5k |
| KO-RVWB | Target | 171 | +4,418 | +755.5k | 6 | +21.6k |
All books together 2026: 396 slow-loss trades (AS-PNF 87, KO-FIB 98, KO-RVWB 211), -1.41M dollars, mean life 29 to 38 minutes, NONE of them ever reached the half target (reached50 = 0.0 on all 396; 47.6 percent of all trades on these books do). On the 10 worst nights the three books lose -375k: AS-PNF stops -56.7k, KO-FIB stops -86.7k, KO-RVWB UWTime -87.8k and stops -28.5k are the big pieces; slow-loss exits (neverworked / uwclock / cutat) are only about -50k there, so the worst nights are driven by full stops and by KO-RVWB's UWTime exits, not by the neverworked grinders.

## (2) Model for 'will end by a slow loss' (3 books pooled, rolling 2026, 3 seeds, LOW 5 / MEDIUM 10 percent)
Action = the existing exact cut tables at the first flagged step (cut_half: 3y v3; cut_two_thirds: v4). K10 table universe, day-level screen:
- cut_half LOW: 129 acts (52.7 percent of acted trades end as slow losses; base rate of slow-loss among all trade rows about 21 percent), sum delta -32.4k (+/-2 se about 39.8k), worst night -36.0k -> -36.0k (13w -36.0k -> -36.0k, 8w -31.6k -> -31.6k), nights better / worse 51 / 42. MEDIUM: 237 acts, -23.9k (+/-55.9k), worst night unchanged, 8w -31.6k -> -28.6k.
- cut_two_thirds LOW: 134 acts, -28.3k (+/-50.7k), worst night unchanged; MEDIUM: 239 acts, -27.2k (+/-69.6k), worst night -36.0k -> -38.6k (WORSE), 13w -36.0k -> -38.6k.
- By book: KO-RVWB carries most of the loss (LOW cut_half -25.3k on 87 acts); KO-FIB about flat.
- The model picks slow losers (52 percent of its acts vs the base rate) and the cut gains +0.7k to +1.1k on those, but loses -1.2k to -1.5k on the other acts (trades that would have recovered), net negative; the signal is too weak to cut safely.
Screen verdict (day-level worst night must not be worse before any flag goes to EX-GATE): MEDIUM cut_two_thirds fails (worse); LOW cut_half and cut_two_thirds and MEDIUM cut_half leave the worst night unchanged with negative income: no read, NO flag file sent to EX-GATE. Files kept: /mnt/l2/l2vast/_exlon_kofade/ff/grinder_flags_AS_cut_half.csv, grinder_flags_AS_cut23.csv (not sent).

## (3) Does the take action end the losers early?
No: take is post-half only (N10 = 1), and all 396 slow-loss trades never reached the half. The take flags (rolling avg3, original and causal, LOW 40 / MEDIUM 81 acts on these three books in 2026) hit 0 of the slow-loss trades. The loser side is a pre-half problem; the pre-half actions (tighten_pre, cut_half) have all read negative on exact in these rounds.

## What would help (not tested): a SLOW-loss label cut at later steps (900 s - 1800 s), where the grinder is already 15-30 minutes old: the exact cut tables only exist at 60 / 180 / 600 s pre-half. EX-GATE could add cut_half / cut_all at 900 / 1800 / 2400 s pre-half; the label is then 'will end by neverworked / uwclock / UWTime / cutat with a loss' (mean life 29 to 38 minutes, so 900 s to 1800 s is the right window).
