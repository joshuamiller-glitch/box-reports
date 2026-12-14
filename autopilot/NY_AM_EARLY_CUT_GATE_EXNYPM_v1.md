# NY_AM_EARLY_CUT_GATE_EXNYPM_v1: the NY AM version of the early-cut gate (EX-NYPM, 14 Dec 2026 ~13:50Z box clock). Monotone LightGBM (opR, pkR, opT, pkT, N1_pbR -1; wR +1) on the 43 CAUSAL inputs (30 in-trade + 6 desk frozen at the entry + 7 range from the audited recipe; no opening-range leak; true NY-FIB stop), target = full stop before the half, trained pooled and PER BOOK (8 books), three fixed ends 2025-12 / 2026-03 / 2026-06 (HL 6 months), actions cut half / third / two thirds at the table looks 60 / 180 / 600 s after the fill (before the half sale, 2+ lots), LOW (5 pct) and MEDIUM (10 pct) dials, first step above the threshold, once per trade. K10 DAY-LEVEL screen first: base day P&L of all 9,818 NY AM trades (entry ET date) + the flagged deltas of the same day, for the days after each end, 13w and 8w. 36 cells (3 actions x 2 kinds x 2 dials x 3 ends). Scripts nyam_cutgate.py in code/ex_nypm_bundle/; logs ncg_*.log. Chain.
NOTE on the looks: the exact step tables for the cut actions have only 60 / 180 / 600 s; a 300 s look does not exist in them (it would need a new EX-GATE table), so it was not run.
## Result: NO SEAT, no flag file
- Worst night not worse in BOTH the after-end window and the 13w window: 4 of 36 cells, all MEDIUM (cut half per-book end 2026-06; cut third per-book end 2026-06; cut third pooled ends 2026-03 and 2026-06), each by only +0.2k to +1.4k, and each with income -1.1k to -46.7k (after-end -16k to -47k).
- Income positive in both the after-end and 13w windows: 0 of 36 cells.
- 8w (reported): income and worst night both improve in 8 of 36 cells (mostly pooled LOW / MEDIUM ends 2025-12 and 2026-06): +0.4k to +8.1k income, +1.1k to +4.3k worst night, only recent weeks.
- Median after-end income by (action, kind, dial) is negative in every one of the 12 combinations: cut half pooled LOW -34.9k / -64.5k / -26.4k by end, per-book LOW -45.5k / -25.8k / -9.6k; cut two thirds pooled MEDIUM -158.2k / -84.3k / -48.2k; the least bad rows are per-book LOW (-5.5k to -9.6k for the 2026-06 end).
- Pooled LOW makes the worst night WORSE in 13w in every end for cut half and cut two thirds (-6.1k, -4.6k, -6.5k; -7.7k, -5.3k, -8.1k): the gate cuts a winner on an already bad night.
- Per-book models (percentile of the book's own scores, 5 / 10 percent per book) lose less than pooled but still lose in all windows; they do not find a book where the cut pays.
## Why NY AM differs from NY PM
Flag precision: on NY PM DELTA 24 of 35 flags were base full stops (69 percent) and only 4 winners were cut; on NY AM the gate flags a full stop for about every winner it cuts (cut half pooled LOW: 228 full stops avoided against 132 winners cut, 146 against 101, 89 against 49; per-book LOW 168 against 144, 102 against 82, 76 against 55; MEDIUM about 1:1). NY AM winners are 77 percent of trades and each gives +1.3k to +1.9k at K10 while a full stop costs about -4.5k, so a 1:1 trade of cuts costs more in the winners than it saves; and in the full stack the early stops free re-entries (EX-GATE's finding for the stop forms). The monotone constraints do not repair NY AM the way they did NY PM DELTA, where the stops come with early adverse excursion.
## (c) Per-book NY PM first-hour pattern (K10, 2026, entry 12:00 to 13:00 ET against later entries)
| book | window | trades | full-stop rate | USD | per trade |
|---|---|---|---|---|---|
| NP-DELTA | 12:00-13:00 | 177 | 14.1% | +24.1k | +136 |
| NP-DELTA | after 13:00 | 362 | 16.6% | +27.2k | +75 |
| NP-DOW | 12:00-13:00 | 96 | 13.5% | -7.2k | -74 |
| NP-DOW | after 13:00 | 201 | 6.5% | +18.7k | +92 |
| NP-BOND | 12:00-13:00 | 100 | 12.0% | +91.4k | +913 |
| NP-BOND | after 13:00 | 115 | 12.2% | +10.5k | +90 |
| KO-NPA04 | 12:00-13:00 | 60 | 23.3% | -1.9k | -31 |
| KO-NPA04 | after 13:00 | 233 | 20.6% | +14.0k | +60 |
The ten worst NY PM nights of 2026 (K10) lose -126.0k; NP-DELTA carries -85.6k of it (68 percent; 25 trades, 6 full stops), NP-DOW -23.4k, BOND -10.0k, KO-NPA04 -7.0k. Entries start at 12:00 ET (the 17:00 UTC session open), there is no morning window. NP-BOND's first hour is the best slice of any NY PM book (+91.4k of its +101.8k, 100 trades; the K15 event list of BOND ends 11-03). The first-hour full-stop rates are not higher than later ones except DOW (13.5 against 6.5 percent) and KO-NPA04 (23.3 against 20.6 percent): NY PM bad nights are DELTA nights, not first-hour nights. (NY AM per-book first hour: NY_AM_SOFT_HALT_EXNYPM_v1.md.)
