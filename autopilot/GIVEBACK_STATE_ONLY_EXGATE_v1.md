# GIVEBACK_STATE_ONLY_EXGATE_v1 (EX-GATE, 1915Z part 2: the best STATE-ONLY give-back as a plain table; counts and shares only; research only)
Label: giveback_right from my V1 helper (EXGATE_ROWFX_<SESSION>_v1), rows where it is defined (the -1 'not applicable' rows masked): the rest of the bare trade ends below the open result at this second. State cell = book x side x time-in-trade bucket (0-60, 60-300, 300-900, 900-1,800, 1,800-3,600, over 3,600 s) x open-result bucket (<= 0, 0-0.15, 0.15-0.3, 0.3-0.5, 0.5-1.0, over 1.0 R) x progress-to-target bin (the ROWFX bin; -1 where the book has no target). Cells chosen on entries BEFORE 2026-03-01 only: at least 40 distinct trades and a k = 25-shrunk right share of at least 0.55 (shrunk toward the session's pooled right share). Then read on the entries from 2026-03-01 (test) and from 2026-06-14 (last six months) with the SAME cells (no refit). 'Right' = share of the rows in the selected cells that were right; 'trades touched per 100' = distinct trades that spent at least one second in a selected cell, per 100 trades of the period; 'target trades touched' = target trades among them against all target trades. Files: GB_STATE_SUMMARY_EXGATE_v1.csv, GB_STATE_CELLS_EXGATE_v1.csv (the top cells per session).
| session | selected cells | period | rows in cells | right (base of all rows) | trades touched per 100 | target trades touched |
|---|---|---|---|---|---|---|
| Asia | 62 | train (before 2026-03-01) | 496,056 | 0.595 (0.284) | 73.5 | 271 of 417 |
| Asia | | test since 2026-03-01 | 284,591 | 0.577 (0.335) | 71.1 | 424 of 633 |
| Asia | | last six months | 173,515 | 0.551 (0.315) | 70.5 | 283 of 422 |
| London | 2 | train | 17,072 | 0.569 (0.305) | 22.1 | 12 of 306 |
| London | | test | 9,507 | 0.383 (0.301) | 21.7 | 12 of 272 |
| London | | last six months | 5,891 | 0.352 (0.305) | 21.6 | 10 of 153 |
| NY AM | 8 | train | 89,953 | 0.596 (0.200) | 12.1 | 0 of 997 |
| NY AM | | test | 24,910 | 0.443 (0.217) | 9.0 | 0 of 799 |
| NY AM | | last six months | 13,138 | 0.465 (0.217) | 9.9 | 0 of 480 |
| NY PM | 18 | train | 192,637 | 0.590 (0.292) | 52.8 | 167 of 429 |
| NY PM | | test | 73,937 | 0.474 (0.273) | 53.1 | 129 of 268 |
| NY PM | | last six months | 44,824 | 0.429 (0.289) | 55.7 | 94 of 182 |
Top cells (train right, shrunk): Asia AS-PNF short 60-300 s / open 0.3-0.5 R (0.725 on 65 trades), AS-PNF short 0-60 s / 0-0.15 R (0.709 on 237), KO-FIB short 60-300 s / 0-0.15 R / progress bin 0 (0.754 on 126); London LO-CRUDE short 900-1,800 s / progress 1 (0.569), LO-BOND short 0-60 s (0.569); NY AM NY-NODE short 0-60 s / 0.3-0.5 R (0.687 on 63), NY-OFI long 0-60 s (0.626); NY PM NP-DELTA short 60-300 s / 0.3-0.5 R (0.648), NP-DOW short 300-900 s (0.626).
READ: a state table alone finds give-back cells of 0.55-0.60 in training, but the right share falls to 0.35-0.58 out of time (NY AM 0.44-0.47 against a 0.22 base, London 0.35-0.38 against 0.30), and the cells touch many trades (Asia 71 per 100, NY PM 53 per 100) and most of the target trades in Asia and NY PM (67% and 48-52%): a state-only give-back is a weak baseline that flags most trades, not a flag. The 5-per-100 floor is met only because the cells are broad. Not measured: money; a fire rule with K seconds and one fire per trade (this is a row-level state read); the momentum-input retry (EX-LON's rows; feature files sent).
