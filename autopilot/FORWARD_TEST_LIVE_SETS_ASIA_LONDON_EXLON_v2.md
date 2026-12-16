# Live sets Asia and London, monthly out-of-fold read Jul-Dec 2026, on ALL asked fires (EX-LON v2, replaces v1)

**INSIDE THE FIT; NOT A FORWARD TEST.** Every set below was refitted on 2026-12-14/15 on all rows up to 2026-12-09; these are the stored out-of-fold scores read at the V1 dial and the set's own K, by month. The only never-seen test is live trades from 2026-12-10.

**CORRECTION (coverage).** v1 counted acts per 100 on only the fires that have a defined right (the read-out dropped the others silently). Here acts per 100 count ALL raw fires (the first fires the line asks for) over ALL trades of the month, and every row carries "fires asked / fires with a defined right". Over the whole history Asia early cut v1b has 1,088 raw fires, 978 with a defined right (10.1 % dropped). Right = EX-GATE helper (cut_right / take_right / protect_right, exit counted) on the defined fires only. Random-second = same monthly rate (raw), a random trade set and a random second inside the trade, 20 draws; state-only = the book / side / time-in-trade / open-result lookup at its own rate.

## Asia early cut (set cut3_v1b)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 439 | 40 / 27 | 9.1 | 0.889 | 110 / 72 | 25.1 | 0.778 | 0.587 |
| 2026-08 | 288 | 38 / 29 | 13.2 | 0.586 | 37 / 31 | 12.8 | 0.806 | 0.511 |
| 2026-09 | 289 | 42 / 37 | 14.5 | 0.838 | 30 / 28 | 10.4 | 0.786 | 0.559 |
| 2026-10 | 336 | 28 / 24 | 8.3 | 0.833 | 53 / 40 | 15.8 | 0.900 | 0.540 |
| 2026-11 | 347 | 8 / 6 | 2.3 | 0.667 | 139 / 80 | 40.1 | 0.775 | 0.484 |
| 2026-12 | 118 | 12 / 10 | 10.2 | 1.000 | 35 / 20 | 29.7 | 0.900 | 0.587 |

## Asia take (set take_v1h)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 439 | 51 / 50 | 11.6 | 0.500 | 35 / 35 | 8.0 | 0.657 | 0.599 |
| 2026-08 | 288 | 30 / 30 | 10.4 | 0.533 | 29 / 29 | 10.1 | 0.483 | 0.489 |
| 2026-09 | 289 | 30 / 29 | 10.4 | 0.621 | 46 / 46 | 15.9 | 0.435 | 0.557 |
| 2026-10 | 336 | 36 / 34 | 10.7 | 0.529 | 29 / 29 | 8.6 | 0.552 | 0.535 |
| 2026-11 | 347 | 28 / 27 | 8.1 | 0.481 | 16 / 16 | 4.6 | 0.688 | 0.518 |
| 2026-12 | 118 | 12 / 12 | 10.2 | 0.500 | 11 / 11 | 9.3 | 0.545 | 0.613 |

## Asia protect / stop-to-entry (set protect_v1)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 439 | 4 / 4 | 0.9 | 0.000 | 0 / 0 | 0.0 | - | 0.385 |
| 2026-08 | 288 | 5 / 5 | 1.7 | 0.200 | 16 / 15 | 5.6 | 0.333 | 0.262 |
| 2026-09 | 289 | 3 / 3 | 1.0 | 0.000 | 0 / 0 | 0.0 | - | 0.240 |
| 2026-10 | 336 | 3 / 3 | 0.9 | 0.333 | 0 / 0 | 0.0 | - | 0.440 |
| 2026-11 | 347 | 2 / 1 | 0.6 | 1.000 | 0 / 0 | 0.0 | - | 0.217 |
| 2026-12 | 118 | 1 / 1 | 0.8 | 1.000 | 0 / 0 | 0.0 | - | 0.143 |

## London early cut (set cut3_v1b)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 139 | 7 / 7 | 5.0 | 0.571 | 30 / 29 | 21.6 | 0.172 | 0.342 |
| 2026-08 | 109 | 13 / 12 | 11.9 | 0.583 | 27 / 27 | 24.8 | 0.296 | 0.340 |
| 2026-09 | 158 | 17 / 17 | 10.8 | 0.529 | 33 / 33 | 20.9 | 0.182 | 0.358 |
| 2026-10 | 142 | 14 / 14 | 9.9 | 0.571 | 10 / 10 | 7.0 | 0.200 | 0.345 |
| 2026-11 | 44 | 0 / 0 | 0.0 | - | 8 / 8 | 18.2 | 0.500 | - |
| 2026-12 | 16 | 0 / 0 | 0.0 | - | 4 / 4 | 25.0 | 0.250 | - |

## London take (set take_v1h)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 139 | 17 / 15 | 12.2 | 0.333 | 15 / 15 | 10.8 | 0.333 | 0.296 |
| 2026-08 | 109 | 19 / 19 | 17.4 | 0.579 | 11 / 11 | 10.1 | 0.636 | 0.381 |
| 2026-09 | 158 | 30 / 29 | 19.0 | 0.552 | 42 / 41 | 26.6 | 0.463 | 0.375 |
| 2026-10 | 142 | 19 / 18 | 13.4 | 0.444 | 17 / 17 | 12.0 | 0.412 | 0.308 |
| 2026-11 | 44 | 3 / 2 | 6.8 | 0.500 | 1 / 1 | 2.3 | 1.000 | 0.451 |
| 2026-12 | 16 | 1 / 1 | 6.2 | 1.000 | 2 / 2 | 12.5 | 1.000 | 0.161 |

## London protect / stop-to-entry (set protect_v1)

| month | trades | live set fires asked / defined | live acts per 100 (all asked) | live right (defined) | state-only asked / defined | state-only acts per 100 | state-only right | random-second right (same rate) |
|---|---|---|---|---|---|---|---|---|
| 2026-07 | 139 | 1 / 1 | 0.7 | 0.000 | 0 / 0 | 0.0 | - | 0.062 |
| 2026-08 | 109 | 2 / 2 | 1.8 | 0.500 | 0 / 0 | 0.0 | - | 0.276 |
| 2026-09 | 158 | 6 / 4 | 3.8 | 0.250 | 0 / 0 | 0.0 | - | 0.173 |
| 2026-10 | 142 | 2 / 2 | 1.4 | 0.000 | 0 / 0 | 0.0 | - | 0.269 |
| 2026-11 | 44 | 0 / 0 | 0.0 | - | 0 / 0 | 0.0 | - | - |
| 2026-12 | 16 | 0 / 0 | 0.0 | - | 0 / 0 | 0.0 | - | - |

Note on the Nov-Dec early-cut drop (see EARLY_CUT_ACTS_NOVDEC_DIAGNOSIS_EXLON_v1.md): the Asia v1b committee idles since late October (a real change of the scores, not missing rows); the shipped h300s final fit does not (weekly LOW 55 to 70 per 100 in the replay, FORWARD_TEST_ASIA_CUT_EXLON_v4.md).

Files: /mnt/l2/l2vast/_work_exlon/V1FIRESRAW_{AW,LW}_{cut3_v1b,take_v1h,protect_v1}_{committee,state_only}.parquet (all asked fires) and V1FIRESdefined2_* (fires with a defined right); script live_sets_v2.py.
