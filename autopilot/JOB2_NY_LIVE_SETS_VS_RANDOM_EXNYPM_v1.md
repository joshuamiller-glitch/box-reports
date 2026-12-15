# JOB2_NY_LIVE_SETS_VS_RANDOM_EXNYPM_v1: do the live NY committee sets beat a random second? (EX-NYPM, 15 Dec 2026)

Reference row = RANDOM SECOND: random scores fired with the same rule (K = 5 consecutive seconds, once per trade) at the same fire rate as the live set, 5 draws (the harder reference: the right share of a random second is the base rate of the right definition). Live = the set's stored out-of-fold committee scores at its own LOW rate (take NY AM 11.05 / NY PM 15.95, give-back 6.5 / 11.3, early cut 10.1 / 15.3 first-fire per 100 trades; stop-to-entry 1.1 / 3.65 and 10 per 100). Walk-forward test periods after the cuts 2026-02-19 and 2026-06-15 (live scores are month-fold out-of-fold, not walk-forward). Right per set: take = take_right, give-back = take_right_nocost (its own label), early cut = cut_right, stop-to-entry = protect_right share among asked fires. "Beats random" = live right above the highest of the 5 random draws; nothing is claimed with fewer than 50 asked fires. State-only = LightGBM on path state alone (opR, pkR, wR, times, side), 5 seeds, mean. No profit tables.

## Table

| set | session | cut | scope | fire rate | fires per 100 | asked fires (live) | live right | random second right (min-max, 5 draws) | state-only right | beats random? |
|---|---|---|---|---|---|---|---|---|---|---|
| TAKE | NY AM | 2026-02-19 | test period | live own rate | 11.0 | 107 | 0.505 | 0.295 (0.25-0.34) | 0.489 | YES |
| TAKE | NY AM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 10.0 | 56 | 0.500 | 0.311 (0.27-0.38) | 0.409 | YES |
| TAKE | NY AM | 2026-02-19 | since 2026-11-01 | live own rate | 9.4 | 2 | 0.000 | 0.067 (0.00-0.33) | 0.900 | n < 50: not claimed |
| TAKE | NY AM | 2026-06-15 | test period | live own rate | 10.9 | 61 | 0.508 | 0.306 (0.27-0.37) | 0.427 | YES |
| TAKE | NY AM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 10.9 | 61 | 0.508 | 0.306 (0.27-0.37) | 0.427 | YES |
| TAKE | NY AM | 2026-06-15 | since 2026-11-01 | live own rate | 9.4 | 2 | 0.000 | 0.067 (0.00-0.33) | 0.400 | n < 50: not claimed |
| TAKE | NY PM | 2026-02-19 | test period | live own rate | 15.6 | 73 | 0.452 | 0.360 (0.32-0.41) | 0.421 | YES |
| TAKE | NY PM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 16.1 | 44 | 0.432 | 0.302 (0.22-0.40) | 0.371 | n < 50: not claimed |
| TAKE | NY PM | 2026-02-19 | since 2026-11-01 | live own rate | 14.8 | 4 | 0.250 | 0.117 (0.00-0.33) | 0.273 | n < 50: not claimed |
| TAKE | NY PM | 2026-06-15 | test period | live own rate | 15.8 | 43 | 0.442 | 0.296 (0.21-0.43) | 0.401 | n < 50: not claimed |
| TAKE | NY PM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 15.8 | 43 | 0.442 | 0.296 (0.21-0.43) | 0.401 | n < 50: not claimed |
| TAKE | NY PM | 2026-06-15 | since 2026-11-01 | live own rate | 14.8 | 4 | 0.250 | 0.186 (0.00-0.43) | 0.323 | n < 50: not claimed |
| GIVE-BACK | NY AM | 2026-02-19 | test period | live own rate | 6.5 | 93 | 0.774 | 0.495 (0.44-0.54) | 0.693 | YES |
| GIVE-BACK | NY AM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 6.4 | 53 | 0.830 | 0.487 (0.40-0.57) | 0.747 | YES |
| GIVE-BACK | NY AM | 2026-02-19 | since 2026-11-01 | live own rate | 8.3 | 8 | 0.875 | 0.650 (0.33-1.00) | 0.950 | n < 50: not claimed |
| GIVE-BACK | NY AM | 2026-06-15 | test period | live own rate | 6.5 | 53 | 0.830 | 0.478 (0.37-0.58) | 0.773 | YES |
| GIVE-BACK | NY AM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 6.5 | 53 | 0.830 | 0.478 (0.37-0.58) | 0.773 | YES |
| GIVE-BACK | NY AM | 2026-06-15 | since 2026-11-01 | live own rate | 8.3 | 8 | 0.875 | 0.700 (0.25-1.00) | 1.000 | n < 50: not claimed |
| GIVE-BACK | NY PM | 2026-02-19 | test period | live own rate | 11.2 | 71 | 0.662 | 0.481 (0.43-0.52) | 0.588 | YES |
| GIVE-BACK | NY PM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 11.8 | 46 | 0.674 | 0.525 (0.46-0.58) | 0.636 | n < 50: not claimed |
| GIVE-BACK | NY PM | 2026-02-19 | since 2026-11-01 | live own rate | 19.4 | 12 | 0.583 | 0.461 (0.38-0.57) | 0.576 | n < 50: not claimed |
| GIVE-BACK | NY PM | 2026-06-15 | test period | live own rate | 11.2 | 43 | 0.744 | 0.516 (0.47-0.57) | 0.668 | n < 50: not claimed |
| GIVE-BACK | NY PM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 11.2 | 43 | 0.744 | 0.516 (0.47-0.57) | 0.668 | n < 50: not claimed |
| GIVE-BACK | NY PM | 2026-06-15 | since 2026-11-01 | live own rate | 19.4 | 12 | 0.583 | 0.432 (0.33-0.57) | 0.641 | n < 50: not claimed |
| EARLY CUT | NY AM | 2026-02-19 | test period | live own rate | 10.1 | 175 | 0.829 | 0.476 (0.44-0.51) | 0.874 | YES |
| EARLY CUT | NY AM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 10.4 | 109 | 0.817 | 0.469 (0.40-0.52) | 0.868 | YES |
| EARLY CUT | NY AM | 2026-02-19 | since 2026-11-01 | live own rate | 16.5 | 21 | 0.762 | 0.379 (0.00-0.57) | 0.906 | n < 50: not claimed |
| EARLY CUT | NY AM | 2026-06-15 | test period | live own rate | 10.0 | 106 | 0.821 | 0.464 (0.39-0.49) | 0.879 | YES |
| EARLY CUT | NY AM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 10.0 | 106 | 0.821 | 0.464 (0.39-0.49) | 0.879 | YES |
| EARLY CUT | NY AM | 2026-06-15 | since 2026-11-01 | live own rate | 15.8 | 21 | 0.762 | 0.379 (0.00-0.57) | 0.931 | n < 50: not claimed |
| EARLY CUT | NY PM | 2026-02-19 | test period | live own rate | 15.3 | 142 | 0.754 | 0.536 (0.49-0.61) | 0.778 | YES |
| EARLY CUT | NY PM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 16.7 | 91 | 0.725 | 0.524 (0.49-0.58) | 0.738 | YES |
| EARLY CUT | NY PM | 2026-02-19 | since 2026-11-01 | live own rate | 33.3 | 25 | 0.720 | 0.422 (0.29-0.57) | 0.830 | n < 50: not claimed |
| EARLY CUT | NY PM | 2026-06-15 | test period | live own rate | 15.2 | 85 | 0.741 | 0.527 (0.49-0.57) | 0.780 | YES |
| EARLY CUT | NY PM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 15.2 | 85 | 0.741 | 0.527 (0.49-0.57) | 0.780 | YES |
| EARLY CUT | NY PM | 2026-06-15 | since 2026-11-01 | live own rate | 31.1 | 23 | 0.696 | 0.465 (0.31-0.62) | 0.865 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-02-19 | test period | live own rate | 1.1 | 16 | 0.000 | 0.383 (0.17-0.50) | 0.000 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 0.7 | 6 | 0.000 | 0.800 (0.20-1.00) | 0.000 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-02-19 | test period | 10 per 100 | 10.0 | 53 | 0.302 | 0.463 (0.32-0.54) | 0.338 | no (below random) |
| STOP-TO-ENTRY | NY AM | 2026-02-19 | last six months (from 2026-06-14) | 10 per 100 | 9.6 | 27 | 0.185 | 0.487 (0.26-0.62) | 0.296 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-02-19 | since 2026-11-01 | 10 per 100 | 6.0 | 3 | 0.000 | 0.000 (0.00-0.00) | 0.000 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-06-15 | test period | live own rate | 1.1 | 8 | 0.125 | 0.850 (0.25-1.00) | 0.237 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 1.1 | 8 | 0.125 | 0.850 (0.25-1.00) | 0.237 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-06-15 | test period | 10 per 100 | 10.0 | 27 | 0.222 | 0.470 (0.24-0.58) | 0.289 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-06-15 | last six months (from 2026-06-14) | 10 per 100 | 10.0 | 27 | 0.222 | 0.470 (0.24-0.58) | 0.289 | n < 50: not claimed |
| STOP-TO-ENTRY | NY AM | 2026-06-15 | since 2026-11-01 | 10 per 100 | 6.0 | 1 | 0.000 | 0.000 (0.00-0.00) | 0.000 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-02-19 | test period | live own rate | 3.6 | 11 | 0.455 | 0.541 (0.40-0.83) | 0.205 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-02-19 | last six months (from 2026-06-14) | live own rate | 3.1 | 3 | 0.000 | 0.580 (0.40-1.00) | 0.297 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-02-19 | test period | 10 per 100 | 9.9 | 28 | 0.464 | 0.621 (0.44-0.84) | 0.402 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-02-19 | last six months (from 2026-06-14) | 10 per 100 | 9.2 | 15 | 0.333 | 0.627 (0.30-0.80) | 0.490 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-06-15 | test period | live own rate | 3.6 | 4 | 0.250 | 0.580 (0.40-0.67) | 0.192 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-06-15 | last six months (from 2026-06-14) | live own rate | 3.6 | 4 | 0.250 | 0.580 (0.40-0.67) | 0.192 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-06-15 | test period | 10 per 100 | 9.7 | 15 | 0.333 | 0.614 (0.33-0.80) | 0.379 | n < 50: not claimed |
| STOP-TO-ENTRY | NY PM | 2026-06-15 | last six months (from 2026-06-14) | 10 per 100 | 9.7 | 15 | 0.333 | 0.614 (0.33-0.80) | 0.379 | n < 50: not claimed |

## Reading

- TAKE NY AM, cut 2026-02-19, test period: live 0.505 vs random 0.295: YES.
- TAKE NY AM, cut 2026-06-15, test period: live 0.508 vs random 0.306: YES.
- TAKE NY PM, cut 2026-02-19, test period: live 0.452 vs random 0.360: YES.
- GIVE-BACK NY AM, cut 2026-02-19, test period: live 0.774 vs random 0.495: YES.
- GIVE-BACK NY AM, cut 2026-06-15, test period: live 0.830 vs random 0.478: YES.
- GIVE-BACK NY PM, cut 2026-02-19, test period: live 0.662 vs random 0.481: YES.
- EARLY CUT NY AM, cut 2026-02-19, test period: live 0.829 vs random 0.476: YES.
- EARLY CUT NY AM, cut 2026-06-15, test period: live 0.821 vs random 0.464: YES.
- EARLY CUT NY PM, cut 2026-02-19, test period: live 0.754 vs random 0.536: YES.
- EARLY CUT NY PM, cut 2026-06-15, test period: live 0.741 vs random 0.527: YES.
