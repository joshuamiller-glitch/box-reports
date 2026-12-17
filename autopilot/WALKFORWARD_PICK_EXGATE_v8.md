# WALKFORWARD_PICK_EXGATE_v8 (EX-GATE; NY PM gates and per-book brakes: the pick walk-forward on the full 30 months)
Replaces the "cannot be run" statement of v7 (v7 had only 13 months of brake runs). Data: EX-NYPM's NY PM runs S1B-COMB_NP_LLH4F_<run> on 30 months each (all 33 needed runs complete: reference EXNYPM = no gate, live gate PM2, gate candidates PM1, PM3..PM6 and Q1..Q7, brakes BR<n><R|F240|F15>); mirror of EX-NYPM's runs_rf; R = gross / (stop x 20 x lots) with nt_tables.py's stops, entries on 2026-11-25 excluded, drawdown in exit order. Same fixed rule as v1 to v6: every two weeks (37 periods, 2025-07-03 to 2026-11-19) the pick uses only runs that ended before the period: loser = negative against the reference in any earlier half-year; pick = best average of the non-losers, else the reference; "sensitivity" = previous half-year only. Code walkforward_v2.py (same as walkforward.py except that an empty trades file counts as no trades).
## Results (total R / worst drawdown R / worst week R over the 37 periods)
| row | trades | total R | worst drawdown R | worst week R | switches |
|---|---|---|---|---|---|
| GATES chain, main rule | 5,704 | 180.58 | 29.61 | -13.44 | 0 (stays on no gate in all 37 periods) |
| GATES chain, previous half-year only | 4,847 | 158.23 | 26.32 | -9.87 | 9 (27 periods on no gate) |
| no gate (reference EXNYPM), same periods | 5,704 | 180.58 | 29.61 | -13.44 | |
| live gate PM2 fixed, same periods | 2,713 | 76.30 | 26.19 | -8.55 | |
| BRAKES chain, main rule (on the live gate PM2) | 2,588 | 77.50 | 26.39 | -8.47 | 16 |
| BRAKES chain, previous half-year only | 2,594 | 77.77 | 26.39 | -8.47 | 19 |
| PM2 (no brake), same periods | 2,713 | 76.30 | 26.19 | -8.55 | |
Fixed sets in hindsight (for scale; not available to the chain): gates PM5 111.70 / 23.94, PM6 105.80 / 21.81, Q7 86.75 / 16.32, Q6 81.84 / 14.09, Q3 91.07 / 43.56; brakes BR2F15 85.80 / 23.03, BR5F15 84.67 / 20.91, BR4R 80.95 / 23.12.
## Reading (facts only)
- Gates: no candidate is picked in any period (no earlier non-loser beats no gate under the rule), so the chain equals no gate. The live gate PM2 costs 104 R against no gate over these periods and has 3.4 R less drawdown (26.19 against 29.61).
- Brakes: the chain gains 1.20 R and costs 0.20 R of drawdown against PM2 (77.50 / 26.39 against 76.30 / 26.19); it picks BR2F15 in 18 periods, BR4R in 10, BR2F240 in 7, BR4F240 and BR1R in 1 each. In the last 6 months (12 periods from 2026-06-09) it gains 1.98 R (40.43 against 38.45). That is within the size of the period-to-period noise; it is not a result on its own.
Files (relay_export, new names): PICKWF_NYPM_GATES_{periods,summary,fixed_top8}_v2.csv and PICKWF_NYPM_BRAKES_{periods,summary,fixed_top8}_v2.csv.
