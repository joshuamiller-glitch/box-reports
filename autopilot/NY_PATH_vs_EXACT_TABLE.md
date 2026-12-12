# NY PATH vs EXACT RUNNING TABLE (EX-NYPM; updated as EX-GATE exact cells land; one line each: sign agree?, ratio exact / path)
| cell | path (EX-NYPM) | exact (EX-GATE) | sign agree | exact / path | note |
|---|---|---|---|---|---|
| BE0 NY-NODE | +40.3k | +32.0k | yes | 0.79 | weekly sign agreement 77 percent, correlation 0.81 |
| BE0 NY-OFI | +32.9k | +27.4k | yes | 0.83 | 82 percent, corr 0.95 |
| BE0 NY-BOLL | +21.3k | +12.5k | yes | 0.59 | 50 percent, corr 0.91 (small n) |
| BE0 NP-DOW | +30.0k | +11.3k | yes | 0.38 | 78 percent, corr 0.94 |
| BE0 NP-DELTA | -2.2k | +6.6k | NO | - | 67 percent, corr 0.84; small |
| BE0 NY-EMA | -8.7k | -7.0k | yes | 0.80 | 41 percent, corr 0.84 |
| BE0 konmc01 | -14.2k | -7.8k | yes | 0.55 | 82 percent, corr 0.79 |
| BE0 konma04 | -4.6k | -6.9k | yes | 1.49 | 58 percent, corr 0.68 |
| BE0 KO-NK2 | -6.0k | -9.2k | yes | 1.54 | 62 percent, corr 0.87 |
| BE0 NY-FIB | 0 (stop +45 above entry) | -9.4k | n/a | - | ARTEFACT of the added lockbe item (identical BE0 / BE10 / BE25) |
| BE0 saved / cut, NODE | +131.5k / -91.3k (28 / 47 trades) | +90.8k / -59.6k (46 / 70) | yes | 0.69 / 0.65 | exact changes more trades (re-entries) |
| BE0 saved / cut, OFI | +51.6k / -18.7k (25 / 14) | +47.0k / -19.6k (28 / 9) | yes | 0.91 / 1.05 | |
| HC120 NY-OFI / NP-DELTA / NP-DOW / konmc01 / NY-BOLL | +27.1k / +42.0k / +30.7k / +15.0k / +4.4k | pending (EX-GATE) | | | request NY_LOCK_GRID_CELLS_REQUEST.md section B |
| HC120 NY-FIB | -0.6k | pending (EX-GATE) | | | |
| 0.75 T half-of-the-rest, NY-NODE / NP-DELTA | not run on path | -22.5k / -9.8k | | | exact says NO |
Note: exact / path is 0.4-0.8 on the positive BE0 books (not 0.2-0.3); W-OPS's chain (+77.9k NODE) is a different lot base (chain at label lots, observed exit): exact / W-OPS chain 0.41.

## LB0 (live-key form of BE0, EX-GATE EXGATE_LB0_*_v1.csv, 17:20Z) vs BE0 exact vs path BE0 (NY / NP books; exact / path)
| book | path BE0 | exact BE0 | exact LB0 | LB0 / BE0 | sign path = exact | LB0 saved / cut (n; $) |
|---|---|---|---|---|---|---|
| NY-NODE | +40.3k | +32.0k | +30.8k (LOO +30.8k, 32 of 32 weeks) | 0.96 | yes | 199 / 204; +102.3k / -72.3k |
| NY-OFI | +32.9k | +27.4k | +25.8k | 0.94 | yes | 89 / 76; +51.2k / -25.4k |
| NY-BOLL | +21.3k | +12.5k | +12.1k | 0.97 | yes | 33 / 22; +17.0k / -4.9k |
| NP-DOW | +30.0k | +11.3k | +10.9k (LOO +10.9k) | 0.97 | yes | 54 / 53; +28.9k / -16.9k |
| NP-DELTA | -2.2k | +6.6k | +6.8k | 1.04 | NO | 97 / 78; +39.9k / -33.1k |
| NY-EMA | -8.7k | -7.0k | -7.0k | 1.00 | yes | 39 / 37; +10.8k / -17.7k |
| konmc01 | -14.2k | -7.8k | -8.4k | 1.07 | yes | 26 / 35; +9.6k / -17.9k |
| konma04 | -4.6k | -6.9k | -7.5k | 1.10 | yes | 74 / 76; +15.5k / -20.8k |
| KO-NK2 | -6.0k | -9.2k | -10.1k | 1.10 | yes | 33 / 48; +6.9k / -17.0k |
| NY-FIB | 0 | -9.4k | -9.4k (13 changed: the same 7 saved / 6 cut as BE0) | 1.00 | n/a | 7 / 6; +6.3k / -15.7k |
| KO-NPA04 | -1.5k | +0.04k | -1.2k | - | - | 0 / 1 |
READ: the live-key form LB0 reproduces the added-item BE0 within 10 percent on every NY / NP book (and the exact 13 NY-FIB trades are identical): my n_locks side-effect estimate (zero disabled exits among the half-reachers) is CONFIRMED: the added item and the existing-key form do not differ through n_locks. The NY-FIB -9.4k is therefore NOT a BE or n_locks effect; it is the same 13 trades in both forms: something about those 13 FIB trades (not the lock level) changes in the exact engine: per-trade diff needed (EX-GATE): hypothesis now = re-entry mix / the first-touch second of the lock arm on trades whose best crosses 0.5 T of a different T (exact T for FIB may differ from 120).
NY session LB0 total +26.3k (18 weeks +, 14 -); NP +20.2k (19 +, 12 -); BE0 NY +31.7k.

## WL05 (EX-GATE, 17:24Z; the relay's form: existing winner lock arm 0.667 T -> 0.5 T, keep 0) = LB0 on every NY / NP book (identical dollars: NODE +30,755, OFI +25,810, BOLL +12,135, DOW +10,911, DELTA +6,820, KO-NK2 -10,115, EMA -6,950, FIB -9,403, konma04 -7,543, konmc01 -8,380): my path BE0 sign agrees on 8 of 9 (DELTA the exception); WL05 / path ratio: NODE 0.76, OFI 0.78, BOLL 0.57, DOW 0.36. Live week 7-9 Dec exact WL05 +2.9k; my path replay of 7-11 Dec (both sides, NODE / OFI / BOLL / DOW) +9.1k net, +20.5k on the 10 Dec NODE string (days 10-11 not in the exact rows).
## NY-FIB HC (EX-GATE): HC60 -16.0k exact vs my path HC60 -8.9k (HC120 path -0.6k): sign agrees, exact / path 1.8 (exact larger: lots doubling).
## NY-FIB -9.4k = cross-book sizing knock-on (EX-GATE). CHECK IN MY LEGS: (1) my path replay of BE0 on the 35 FIB half-reachers: NONE returns to entry (all exit by the gb Stop at +49 to +100 pts per lot, n_locks 0): BE0 cannot bind on FIB. (2) FIB lots in the observed legs: 3 lots 275 trades, 6 lots 174, 2 lots 38; 79 of 150 FIB days have lots above 3 and 66 days mix lot sizes; the share of 6-lot FIB entries rises with the same-day CLOSED P/L of the other NY / NP books before the FIB entry: 28 percent when that P/L < -5k, 20 percent -5k..0, 18 percent 0..5k, 40 percent 5k..15k, 44 percent > 15k: the sizing responds to the other books' same-day results, so a BE0 that changes NODE / OFI exits changes FIB lots (3 <-> 6) on those days: mechanism CONFIRMED in direction from my legs; the driving books are the NY AM books whose exits BE0 moves (NODE the largest: +/-$ per day). 

## NY-FIB BE0 DIFF (EXGATE_NYFIB_BE0_DIFF_v1.csv, 17:31Z, 49 rows): same entries, same exit words (Stop / UWTime), same exit prices (exit_ns_equal True), lots_be0 = 2 x lots_base on every row (1 -> 2, 2 -> 4): the -9.4k is pure sizing (gross exactly doubles: e.g. +2,255 -> +4,510; -1,315 -> -2,630). Matches my legs finding (no FIB half-reacher returns to entry; lots follow other books' same-day P/L). Sizing noise in the exact rows therefore scales with the book's per-trade dollars: NY-FIB -9.4k.

## CORRECTION (W-OPS check of EXGATE_NYFIB_BE0_DIFF_v1.csv): lots are 2x on 45 of 49 rows and 0.5x on 4; net gross -11.3k (not 'every row doubled'); the cell total -9.4k is the sum of the pure-sizing changes: the conclusion (same entries and exits, only the lots differ: sizing knock-on) stands.
## HC120 NY EXACT (EXGATE_HC120_NY_rows_v1.csv, cut half at 120 s; exact / path; path HC120 from EX-NYPM prehalf stage)
| book | path 32 wk | exact 32 wk (weeks +/-; history; 13 wk; 6 wk) | sign agree | exact / path | note |
|---|---|---|---|---|---|
| NY-OFI | +27.1k | +18.3k (14 / 4; history -19.2k; 13 wk +8.0k; 6 wk 0) | yes | 0.67 | history window NEGATIVE: the +18.3k is the 32 sampled weeks only: unstable across windows |
| NP-DELTA | +42.0k | +8.6k (11 / 9; history +28.4k; 13 wk +0.6k; 6 wk -0.7k) | yes | 0.20 | recent windows about 0 |
| konmc01 | +15.0k | +5.4k (5 / 1; history -3.1k; 13 wk +1.4k; 6 wk +2.9k) | yes | 0.36 | 6 trades |
| NY-BOLL | +4.4k | +4.3k (2 / 2; history +0.8k; 13 wk +3.3k) | yes | 0.98 | 5 trades |
| NP-DOW | +30.7k | +1.6k (8 / 3; history -3.0k; 13 wk -6.0k) | yes (weak) | 0.05 | path overstates 20x: do not rely |
| NY-NODE / NY-FIB / NY-EMA / konma04 / KO-NK2 | NODE -69.7k, FIB -0.6k, EMA +3.5k, konma04 -1.9k, NK2 -2.3k | 0 (no cut fires or cell excluded) | n/a | - | consistent with 'no cut' on NODE (path hurts) |
READ: signs agree 5 of 5; the path overstates by 1.5x to 20x (OFI 0.67, BOLL 0.98, konmc01 0.36, DELTA 0.20, DOW 0.05): HC120 exact is small and window-unstable (OFI history -19.2k): CHAIN-LEAD at best; do not code.
