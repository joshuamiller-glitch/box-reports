# WALKFORWARD_PICK_EXGATE_v5 (EX-GATE; London lab copy, NO-HALT (NH) runs; same rule and definitions as v1 to v4: 183-day window, loser = negative R against no gate in ANY earlier calendar half-year, sensitivity = previous half-year only, 14-day decisions 2025-07-03 to 2026-11-19, 37 periods, no gate never a pick; fixed before any result was looked at)
Data: EX-LON's London lab no-halt runs (relay_export GATE_RUNS_LONDON_NH_table_nohalt_29months.csv sha256 09474a3f2114..., trades file d117ffa0...; the run directories on serverC, mirrored to box 1): reference S1B-COMB_LONDON_LLHIST_NH_EXLON; gates S1B-COMB_LONDON_GLMAIN_{ST70_3m (live), SQZ_3m, HULL16_5m, ZLEMA8_5m}_NH_EXLON; 29 months 2024-07..2026-12 without 2025-11; R = gross / (lots x 20 x stop) with EX-LON's stops (LO-CRUDE 90, LO-BOND 120, kolnb09 60).
## Whole span by half-year, total R (EX-LON's table; the 'last 6 months from tape end' row overlaps the half-year rows and is NOT added; the last half-year row runs to the tape end)
| run | 2024H2 | 2025H1 | 2025H2 | 2026H1 | 2026H2 to tape end | SUM of the five half-year rows |
|---|---|---|---|---|---|---|
| NO GATE (reference) | 11.17 | -0.40 | 0.16 | 33.94 | 8.82 | 53.69 |
| ST70 x 1.5 3m (live) | 8.25 | -3.07 | -4.37 | 16.75 | 3.07 | 20.63 |
| Squeeze 3m | 4.44 | 7.61 | -0.84 | 25.57 | 8.77 | 45.55 |
| Hull 16 5m | 9.94 | 7.66 | -2.63 | 24.32 | 10.64 | 49.93 |
| ZLEMA8 5m | 6.07 | 0.59 | 0.05 | 19.17 | -2.87 | 23.01 |
Change against no gate by half-year: live -2.92 / -2.67 / -4.53 / -17.19 / -5.75 (sum -33.06); Squeeze -6.73 / +8.01 / -1.00 / -8.37 / -0.05 (sum -8.14); Hull 16 -1.23 / +8.06 / -2.79 / -9.62 / +1.82 (sum -3.76); ZLEMA8 -5.10 / +0.99 / -0.11 / -14.77 / -11.69 (sum -30.68).
## Walk-forward of the pick (37 periods, 2025-07-03 to 2026-12-03)
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 1,828 | +42.49 | 9.44 | -4.18 | 0 | 37 of 37 (no gate held throughout) |
| CHAIN, sensitivity (previous half-year only) | 1,490 | +31.34 | 9.44 | -4.18 | 3 | 23 of 37 |
| NO GATE, same periods | 1,828 | +42.49 | 9.44 | -4.18 | | |
| LIVE gate (ST70 3m) fixed | 1,142 | +15.01 | 6.41 | -4.04 | | |
Hindsight-fixed over the same 37 periods (scale only): Squeeze +32.84 / 9.36, Hull 16 +32.67 / 7.45, ZLEMA8 +15.59 / 10.26, live +15.01 / 6.41.
READING: every gate was a loser against no gate in at least one earlier half-year (2024H2 for all four), so in the main definition the chain holds no gate in all 37 periods and equals no gate. The sensitivity definition (only the previous half-year) lets the chain switch 3 times and it earns 11.15 R LESS than no gate. The same as on the halted copy (+43.19 R chain = no gate; sensitivity +32.04 R): the no-halt run changes no conclusion. Files (relay_export): PICKWF_LONDONLAB_NH_<periods|summary|fixed_top8>_v1.csv. Not run: London near-target on the no-halt copy (EX-LON has not delivered), London KO copy on no-halt, NY PM, NY AM near-target (jobs still running).
