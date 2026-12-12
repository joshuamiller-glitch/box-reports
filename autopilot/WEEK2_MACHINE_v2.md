# WEEK2_MACHINE (W-OPS, 12 Dec 2026; research only; reads files, changes nothing live)
Script: code/week2_machine.py. It prints, per UTC day and for the whole window, the tables SCORES_FILE_USE.md promises.

## How to run (needs the project venv: pandas / numpy)
<repo>/.venv/bin/python code/week2_machine.py \
  --scores scores_NQ.csv --events events_NQ.csv --trades <home>/... \
  --tape /mnt/l2/l2vast/_nightly/trades_all --bundle /mnt/l2/l2vast/_bundles/bundle_v006_small [--day 2026-12-14] [--out report.txt]
Re-run when a new day's files land (about 15 s a day; the tape folder must hold the days read: YYYYMMDD.parquet, columns ts, px (quarter ticks), side). Any file may be left out; that section then prints SKIPPED. `--selftest` builds a made-up scores file in the relay's column order (/mnt/l2/l2vast/_wops_scratch/selftest_scores_NQ.csv) from the public 10-11 Dec trades and runs everything.

## What it prints
1. PARITY AUDIT: (a) every row's inputs-as-sent re-scored with bundle_eval.py (ensemble within 3e-4, same band); (b) 100 random rows (seed 20261220) with the inputs recomputed from the tape by the one price rule (within one tick on >= 95%; rows off by more than 1.25 pt listed); latency median / p99; missing-input rows; rows of out-of-set books.
2. MODEL READ: per target AUC per trade with a 200-draw trade bootstrap (90% interval) and reliability at 0.1 steps (a bin is judged only with >= 15 trades). Labels = the original-bracket continuation from the tape (a: rest worse than now; b: bracket result <= -0.9 R; d: the same and best < T/6).
3. SIZE-LOG CHECKS: cap lots against max(1, min(plan, floor(10000/(R x 20)))); largest single loss; clip share and tape recompute of the two-bar range for KO-FIB / AS-RSI (KO-RVWB log only); NY low-leg flag incidence; NY-NODE window and 5-a-day limit; NP-BOND at or after 15:00 ET.
4. N1 / N2 / N3 bound costs from action lines (rule, open, best, held, target, stop, book, side, entry_utc, lots): saved, cost, Sb/Lb and net, against the fixed removal rules (printed at the end of the section; N1 ratio 1.30).
5. ENTRY BANDS per week by session against the one band (investigate outside 0.5x-1.5x, only once 5 trading days are in).
6. Days and fail lines: worst day, negative-day share, weekly income and worst day, line (i) -75k, day-key hours, roll days (16 Dec).

## Input formats (tolerant; names lower-cased)
scores_NQ.csv: utc, build, book, entry_utc, target, t, ensemble, latency_ms, band (or answer_band), missing_inputs (or missing / n_missing), <model>_c, and the inputs as sent either one column per feature (opT, pkT, ...) or one 'inputs' column (JSON dict, 'k=v;k=v' or a list in the manifest order).
events_NQ.csv: utc, book, side, entry_utc, lots, rule (UNDER2M / NEVERWORKED / SLOW3M = N1; HALFSTOP = N2; PARTIAL = N3), open, best, held, target, stop; for N3 also sold_lots and sale_pts. If the relay's names differ, add an alias in load_events.

## Tested (12 Dec, 09:55Z) on the public 10-11 Dec trades (the public file has no event lines; N1-type lines were built from its exit words NeverWorked / Cut / ExitTimeStop) and the made-up scores file (2,192 rows). Three injected faults (a wrong opT, a wrong ensemble, an out-of-set book) were all caught; the clean day passes (max ensemble difference 5e-7; tape recompute within one tick on 100 of 100).
Limits: the events format is my guess until the first real file; the tape for a live day must be on the lead's box; N2 / N3 have no test lines yet; fail lines (e)-(g) need the shadow bare week and v153 exit words (not automated).

## Added 12 Dec ~12:00Z: section 7 NY WHAT-IF READINGS (EX-NYPM's definitions, autopilot/NY_MACHINE_TEST_CASES.md)
Only-unstopped (2+ full stops in the session, same book blocked), guard (book / side-30), N3 partial at T/2, cap-10k dollars, from the trades file alone. The count of full stops uses the 12 NY books only (NOT NY-BLOCK / NY-VA / NP-ATR): the output says so. Run with `--ny_ref autopilot/NY_MACHINE_TEST_ROWS.csv` to compare row by row: all 179 live NY trades reproduced, every column 0 mismatches (47 would_apply, 30 would_block, 19 guard-book, 24 guard side-30, 118 N3 fires; n3 dollars +10,295; cap-10k dollars +64,939 vs live +66,240). The script never writes bytecode into a bundle folder (sys.dont_write_bytecode): an early version briefly left a __pycache__ in bundle_v006_small (found and removed at 12:00Z; v006 is again 114 files, 20,392,402 bytes, SHA256SUMS 25e64a85...).
