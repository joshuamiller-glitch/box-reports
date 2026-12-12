# NY small-input definitions (EX-NYPM, for W-OPS's SMALL_FEATURE_BOOK.md), 12 Dec 2026
Decision grid: 30 s after entry for a/b/e (best >= T/6 only), 5/10/20/60 s for d. All prices = last trade print at the decision second (1-s path close). Points are NQ points, quarter-point ticks. Per-lot unless stated (ratios are unit-free, so lots cancel).
- opT: open profit in points (side-signed, vs entry fill) / T (book target or reference distance). Per lot, unit-free.
- opR: same open profit / R (stop distance in points).
- pkT: best open profit so far (running max of side-signed last print minus entry) / T, clipped at 0.
- pkR: pkT * T / R (best in stop units).
- gbT: give-back = (best - open) / best (0..1+) times pkT, i.e. (best-open)/T. 0 at the best.
- bestR, worstR (d model only): running best / worst open profit in stop units R (worst <= 0).
- age: seconds since the fill (fill second = 0).
- T_over_R: book constant, target (or reference) distance / stop distance in points.
- word: book type constant, 1 = trend book (NY-NODE, NY-FIB, NMC01, NY-BOLL, NK2), 0 = fade book (NY-EMA, NMA04, NY-OFI, NP-DELTA, NP-DOW, NP-BOND, NPA04).
- sess: 0 = NY AM book, 1 = NY PM book (book name starts NP).
- side: +1 long, -1 short.
- hr: ET minutes since 00:00 America/New_York at the decision second (09:30 = 570). ET, DST-aware.
- tobell: 960 - hr (minutes to 16:00 ET, the equity-close bell; negative after). The AM books use the same 16:00 bell, not 12:00.
- nsame / nopp: count of OTHER NY-set book trades open at the decision second, same / opposite side as this trade (entered before the decision, not yet exited). Count, not lots.
- res_day_k: closed result so far on the ET calendar day of the decision, in thousands of dollars, sum of 'bare_pnl_recorded' (bare bracket at plan lots) of all NY-set trades with exit time <= decision second. Resets at 00:00 ET (NOTE: the sized engine uses the 23:00Z trading-day key; one of them must be chosen for live: 23:00Z is the live one). Includes both sessions (AM and PM) together.
NOT BUILT yet (asked in the note): closed dollars of the SESSION alone, and the book's own last result. They need the exact trade list; I can build them from the 12-month paths (bare) if W-OPS wants them.
- day_k / sess_k / last_k (added 12 Dec): closed result in points per lot / 1000 (sum over trades, bare bracket at 1 lot; multiply by lots*20 for $) of trades whose EXIT time (entry + end_sec of the 1-s path; NOT the path-file end stamp, which is the session bell for every trade) is <= the decision second and on the same trading-day key: all NY books (day), the decision book's session AM/PM (sess), the decision book's own last closed trade (last, 0 if none). Key = 23:00Z trading day (default) or 00:00 ET calendar day: identical for NY (no NY trade exits between 23:00Z and 05:00Z), so the key choice does not matter for NY.

## Age and the sampling rule (12 Dec, for the sidecar)
- AGE: `age` is SECONDS since the fill (fill second = 0), NOT divided by the book's pace. Rows are asked at 30, 60, ..., 1,800 s. (Asia / London in the bundle use pace-units; NY does not.) The d targets use age 5 / 10 / 20 / 60 s.
- WHEN TO ASK THE SIDECAR FOR AN NY a / b / e SCORE: at every decision second that is a multiple of 30 s after the fill (30, 60, ... 1,800), while the trade is alive, AND the best open profit since the fill (running max of the side-signed last print minus the fill, per lot, at that second) is >= T/6 (T = the book's target / reference distance in points: pkT >= 1/6). Before the best has reached T/6 the strategy must NOT ask (the model was never trained on those rows); after 1,800 s it does not ask. The sampling is on the 30-s clock of the fill, not on a wall clock. Inputs use the state AT that second including that second's print in best.
- The d score is asked at 5, 10, 20 and 60 s after the fill only, with no best >= T/6 condition (d is the 'straight to the stop' flag).
- Float precision: my tables hold the inputs as float32 and the recompute is float64; the NY b score moved by 2.5e-3 on 1 of 200 rows (NY-NODE, gbT 0.1167) because one input sat on a tree threshold: the sidecar must compute in float64 from the raw prints; a test vector within 3e-4 needs the input to ~1e-7. Compute best >= T/6 as best >= T/6 - 1e-9.

## FLOAT64 (for SMALL_FEATURE_BOOK.md)
Compute every input in float64 from the raw prints (fill, last print, best, worst as running max / min of the last print, per lot, side-signed). Do not store inputs as float32 between steps: one NY b score of 200 test rows moved by 2.5e-3 (tolerance 3e-4) from a float32 input on a tree threshold. The research tables keep float32 on disk; the models were trained on those float32 values, so compare to a float32 round trip of the float64 value when a test vector is within about 1e-7 of a threshold.

## R AND T PER NY BOOK (12 Dec, from the relay's table, DIRECTIVE_20261212_0235Z.md section 1; THE SIDECAR FEEDS THESE)
R = the stop in points (per lot, the distance from the fill to the stop). T = the target in points, or for a book with no target order the REFERENCE distance (the 'ref' in the relay table: the distance of the trailing / give-back exit). T/6 for the sampling rule, opT, pkT, gbT use T; opR, pkR use R; T_over_R = T / R.
NY-OFI R 60, T ref 60. NP-DOW R 80, T ref 40. NP-DELTA R 60, T 60. NP-BOND R 120, T ref 120. NY-FIB R 120, T 120. NY-BOLL R 120, T 60. NY-NODE R 90, T ref 30. NY-EMA R 80, T 40. konmc01 (NMC01) R 120, T 60. konma04 (NMA04) R 60, T 40. KO-NPA04 (NPA04) R 25, T 25. KO-NK2 (NK2) R 120, T 40.
THE BUNDLE'S MODELS (bundle_v005b_small NY sets) WERE TRAINED WITH MY PATH BRACKETS, WHICH DIFFER FROM THE RELAY TABLE ON TWO BOOKS ONLY: NP-DOW (path R 40, T 40: relay R 80, T ref 40, so opR, pkR and T_over_R were 2x too large / T_over_R 1.0 instead of 0.5) and NP-BOND (path R 60, T 60: relay R 120, T ref 120, so every T-scaled input and the best >= T/6 sampling threshold, 20 points instead of 10, differ). All ten other books agree. The retrained table with the relay R / T for those two books is /mnt/l2/l2vast/_exnypm_ny_train/ny_small_train_relayR.parquet (the two books alone: ny_small_relayR_dow_bond.parquet).
UPDATE: bundle_v005b_small (SHA-256 of SHA256SUMS 402e2e8b...c84d) has the NY rows recalibrated on the relay-R table (ny_small_train_relayR.parquet); the statement above that the v005 models were trained on path brackets describes the superseded v005.
