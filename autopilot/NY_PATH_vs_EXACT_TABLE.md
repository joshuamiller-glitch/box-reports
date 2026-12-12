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
