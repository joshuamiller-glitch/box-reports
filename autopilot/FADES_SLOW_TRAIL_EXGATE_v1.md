# FADES_SLOW_TRAIL_EXGATE_v1 (EX-GATE; fades with a slow trail: the simple rule, the strict form, the entry model at the same count; research only)
DEFINITIONS (asked / defined). Fade books covered: AS-FADE, KO-FADE (Asia), KO-NPA04 (NY PM), and for completeness the NY AM fade books NY-FIB, NY-NODE, NY-BOLL. NOT in the entry tables, so not measured: KO-NPA02, KO-V2PNF, NP-WICK (I have no entry rows for them: the engine entry tables hold only the books with entry-model sets). Simple rule = take the entry only if it is WITH the slow trail (the trail side equals the entry side; the table's with_trail_5 / with_trail_15); an entry with no trail reading is allowed. "Blocked" = against the slow trail. Strict form = with the slow trail AND against the fast trail (1 or 3 minute): shows how many entries are left. 30 and 60-minute TRAILS are NOT available: the tables hold readings at 1, 3, 5, 15 minutes only and my own re-computation of the Supertrend does not reproduce the stored 3 / 5 / 15 readings (agreement 0.84 / 0.78 / 0.63), so I give instead the proxies "with the 15-minute move" and "with the 60-minute move" (the mid moved in the entry's direction over the last 15 / 60 minutes: mv_sp15 / mv_sp60 > 0), clearly NOT trails. Full stop = the bare-replay trade ended at the original stop; target = ended at the target; R = bare_R, the result of the bare trade in R multiples of its initial risk (scales with lots; sum R = total over the entries). Model at the same count = the entry-model recipe (LightGBM + logistic; the shipped inputs of the session, all books of the session, out of fold by entry month; never-seen = trained on all lab entries) with the same number of flags as the rule blocks, taking the highest odds. Windows: all lab entries (to 2026-10-30), last six months (the rec flag), never-seen 2026-11-05..12-09, and since 2026-11-23 (the relay's live check window; 3-5 per book).
How to read: if the rule is useful, the BLOCKED entries have a higher full-stop share and lower R than the ALLOWED ones. Counts, shares, R below; no profit table.

## AS-FADE

**last six months (rec)**: 494 entries, full stop 0.28, target 0.18, mean R 0.08, sum R 38.46
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 134 | 0.31 / 0.23 / 0.10 | 360 | 0.28 / 0.17 / 0.07 | 0.37 / 0.11 |
| with 15-min trail | 242 | 0.25 / 0.20 / 0.15 | 252 | 0.31 / 0.17 / 0.01 | 0.34 / 0.08 |
| with 15-min move (proxy) | 54 | 0.17 / 0.19 / 0.27 | 440 | 0.30 / 0.18 / 0.05 | 0.39 / 0.08 |
| with 60-min move (proxy) | 140 | 0.27 / 0.20 / 0.11 | 354 | 0.29 / 0.18 / 0.07 | 0.37 / 0.10 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 19, 0.26, 0.11, -0.08; with 5-min and against 3-min: 20, 0.30, 0.05, 0.23; with 15-min and against 1-min: 20, 0.20, 0.15, 0.09; with 15-min and against 3-min: 29, 0.34, 0.21, 0.13

**never-seen 11-05..12-09**: 157 entries, full stop 0.42, target 0.23, mean R -0.07, sum R -11.01
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 56 | 0.55 / 0.07 / -0.39 | 101 | 0.35 / 0.32 / 0.11 | 0.32 / 0.17 |
| with 15-min trail | 74 | 0.42 / 0.20 / -0.06 | 83 | 0.42 / 0.25 / -0.08 | 0.36 / 0.07 |
| with 15-min move (proxy) | 27 | 0.30 / 0.30 / 0.19 | 130 | 0.45 / 0.22 / -0.12 | 0.33 / 0.26 |
| with 60-min move (proxy) | 48 | 0.46 / 0.23 / -0.04 | 109 | 0.40 / 0.23 / -0.08 | 0.35 / 0.12 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 9, 0.78, 0.11, -0.52; with 5-min and against 3-min: 8, 0.38, 0.25, 0.00; with 15-min and against 1-min: 7, 0.71, 0.14, -0.71; with 15-min and against 3-min: 15, 0.53, 0.13, -0.48

**since 2026-11-23**: 82 entries, full stop 0.37, target 0.26, mean R 0.06, sum R 4.80
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 22 | 0.45 / 0.09 / -0.02 | 60 | 0.33 / 0.32 / 0.09 | 0.23 / 0.53 |
| with 15-min trail | 34 | 0.35 / 0.21 / 0.01 | 48 | 0.38 / 0.29 / 0.09 | 0.29 / 0.34 |
| with 15-min move (proxy) | 16 | 0.25 / 0.31 / 0.39 | 66 | 0.39 / 0.24 / -0.02 | 0.25 / 0.49 |
| with 60-min move (proxy) | 27 | 0.33 / 0.22 / 0.18 | 55 | 0.38 / 0.27 / -0.00 | 0.22 / 0.53 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 3, 1.00, 0.00, -0.97; with 5-min and against 3-min: 2, 0.50, 0.00, -0.04; with 15-min and against 1-min: 3, 1.00, 0.00, -0.96; with 15-min and against 3-min: 4, 0.50, 0.00, -0.06

**all lab entries**: 1677 entries, full stop 0.21, target 0.15, mean R 0.04, sum R 62.22
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 522 | 0.25 / 0.16 / 0.01 | 1155 | 0.19 / 0.14 / 0.05 | 0.33 / 0.10 |
| with 15-min trail | 819 | 0.21 / 0.14 / 0.02 | 858 | 0.20 / 0.16 / 0.05 | 0.31 / 0.07 |
| with 15-min move (proxy) | 345 | 0.14 / 0.12 / 0.03 | 1332 | 0.22 / 0.16 / 0.04 | 0.33 / 0.14 |
| with 60-min move (proxy) | 540 | 0.20 / 0.14 / 0.02 | 1137 | 0.21 / 0.15 / 0.04 | 0.33 / 0.09 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 125, 0.14, 0.09, -0.07; with 5-min and against 3-min: 79, 0.25, 0.15, 0.06; with 15-min and against 1-min: 117, 0.18, 0.11, 0.01; with 15-min and against 3-min: 137, 0.26, 0.19, 0.06

## KO-FADE

**last six months (rec)**: 77 entries, full stop 0.36, target 0.18, mean R 0.20, sum R 15.31
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 8 | 0.75 / 0.12 / -0.44 | 69 | 0.32 / 0.19 / 0.27 | 0.38 / 0.69 |
| with 15-min trail | 18 | 0.39 / 0.22 / 0.29 | 59 | 0.36 / 0.17 / 0.17 | 0.44 / 0.50 |
| with 15-min move (proxy) | 42 | 0.40 / 0.21 / 0.18 | 35 | 0.31 / 0.14 / 0.23 | 0.48 / 0.22 |
| with 60-min move (proxy) | 10 | 0.70 / 0.10 / -0.21 | 67 | 0.31 / 0.19 / 0.26 | 0.40 / 0.65 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 49, 0.33, 0.18, 0.24; with 5-min and against 3-min: 10, 0.30, 0.20, 0.24; with 15-min and against 1-min: 40, 0.38, 0.15, 0.11; with 15-min and against 3-min: 10, 0.40, 0.20, 0.10

**never-seen 11-05..12-09**: 12 entries, full stop 0.50, target 0.42, mean R 0.28, sum R 3.38
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 1 | 1.00 / 0.00 / -1.02 | 11 | 0.45 / 0.45 / 0.40 | 1.00 / -1.01 |
| with 15-min trail | 2 | 0.50 / 0.50 / 0.50 | 10 | 0.50 / 0.40 / 0.24 | 0.50 / 0.50 |
| with 15-min move (proxy) | 4 | 0.25 / 0.50 / 0.59 | 8 | 0.62 / 0.38 / 0.13 | 0.50 / 0.50 |
| with 60-min move (proxy) | 0 | - / - / - | 12 | 0.50 / 0.42 / 0.28 | - |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 6, 0.33, 0.50, 0.57; with 5-min and against 3-min: 0, -, -, -; with 15-min and against 1-min: 6, 0.50, 0.33, 0.06; with 15-min and against 3-min: 0, -, -, -

**all lab entries**: 318 entries, full stop 0.20, target 0.11, mean R 0.16, sum R 51.98
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 28 | 0.29 / 0.07 / 0.03 | 290 | 0.19 / 0.12 / 0.18 | 0.54 / 0.21 |
| with 15-min trail | 100 | 0.20 / 0.13 / 0.17 | 218 | 0.20 / 0.11 / 0.16 | 0.45 / 0.13 |
| with 15-min move (proxy) | 128 | 0.25 / 0.14 / 0.15 | 190 | 0.17 / 0.09 / 0.17 | 0.39 / 0.21 |
| with 60-min move (proxy) | 37 | 0.30 / 0.08 / -0.02 | 281 | 0.19 / 0.12 / 0.19 | 0.54 / 0.14 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 201, 0.19, 0.13, 0.19; with 5-min and against 3-min: 26, 0.23, 0.15, 0.21; with 15-min and against 1-min: 148, 0.20, 0.11, 0.18; with 15-min and against 3-min: 23, 0.22, 0.17, 0.23

## KO-NPA04

**last six months (rec)**: 139 entries, full stop 0.37, target 0.54, mean R 0.16, sum R 22.81
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 98 | 0.33 / 0.56 / 0.23 | 41 | 0.49 / 0.49 / 0.02 | 0.39 / 0.17 |
| with 15-min trail | 104 | 0.38 / 0.54 / 0.16 | 35 | 0.34 / 0.54 / 0.18 | 0.40 / 0.13 |
| with 15-min move (proxy) | 6 | 0.33 / 0.67 / 0.34 | 133 | 0.38 / 0.53 / 0.16 | 0.33 / 0.35 |
| with 60-min move (proxy) | 85 | 0.38 / 0.56 / 0.19 | 54 | 0.37 / 0.50 / 0.12 | 0.36 / 0.22 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 1, 0.00, 1.00, 1.00; with 5-min and against 3-min: 8, 0.38, 0.50, 0.13; with 15-min and against 1-min: 0, -, -, -; with 15-min and against 3-min: 9, 0.11, 0.44, 0.20

**never-seen 11-05..12-09**: 12 entries, full stop 0.67, target 0.33, mean R -0.30, sum R -3.60
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 9 | 0.89 / 0.11 / -0.73 | 3 | 0.00 / 1.00 / 1.00 | 0.78 / -0.51 |
| with 15-min trail | 8 | 0.88 / 0.12 / -0.71 | 4 | 0.25 / 0.75 / 0.53 | 0.75 / -0.46 |
| with 15-min move (proxy) | 1 | 1.00 / 0.00 / -0.89 | 11 | 0.64 / 0.36 / -0.25 | 1.00 / -0.91 |
| with 60-min move (proxy) | 8 | 0.88 / 0.12 / -0.70 | 4 | 0.25 / 0.75 / 0.50 | 0.75 / -0.46 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 0, -, -, -; with 5-min and against 3-min: 0, -, -, -; with 15-min and against 1-min: 0, -, -, -; with 15-min and against 3-min: 2, 0.50, 0.50, 0.05

**all lab entries**: 778 entries, full stop 0.35, target 0.46, mean R 0.10, sum R 77.87
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 523 | 0.33 / 0.45 / 0.11 | 255 | 0.38 / 0.48 / 0.09 | 0.40 / 0.11 |
| with 15-min trail | 572 | 0.35 / 0.47 / 0.11 | 206 | 0.35 / 0.44 / 0.07 | 0.39 / 0.11 |
| with 15-min move (proxy) | 27 | 0.37 / 0.52 / 0.17 | 751 | 0.35 / 0.46 / 0.10 | 0.33 / 0.35 |
| with 60-min move (proxy) | 466 | 0.32 / 0.49 / 0.15 | 312 | 0.38 / 0.42 / 0.02 | 0.41 / 0.11 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 9, 0.44, 0.56, 0.12; with 5-min and against 3-min: 38, 0.37, 0.53, 0.16; with 15-min and against 1-min: 7, 0.57, 0.43, -0.11; with 15-min and against 3-min: 58, 0.28, 0.43, 0.08

## NY-FIB

**last six months (rec)**: 163 entries, full stop 0.33, target 0.42, mean R 0.13, sum R 21.67
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 31 | 0.39 / 0.48 / 0.14 | 132 | 0.31 / 0.41 / 0.13 | 0.45 / 0.05 |
| with 15-min trail | 50 | 0.38 / 0.42 / 0.10 | 113 | 0.30 / 0.42 / 0.15 | 0.44 / 0.05 |
| with 15-min move (proxy) | 30 | 0.37 / 0.37 / 0.06 | 133 | 0.32 / 0.44 / 0.15 | 0.47 / 0.02 |
| with 60-min move (proxy) | 27 | 0.33 / 0.48 / 0.22 | 136 | 0.32 / 0.41 / 0.12 | 0.52 / -0.09 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 15, 0.20, 0.47, 0.36; with 5-min and against 3-min: 9, 0.44, 0.22, -0.14; with 15-min and against 1-min: 13, 0.31, 0.46, 0.19; with 15-min and against 3-min: 17, 0.53, 0.35, -0.14

**never-seen 11-05..12-09**: 39 entries, full stop 0.44, target 0.46, mean R 0.03, sum R 1.18
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 9 | 0.33 / 0.67 / 0.34 | 30 | 0.47 / 0.40 / -0.06 | 0.44 / 0.12 |
| with 15-min trail | 8 | 0.38 / 0.50 / 0.19 | 31 | 0.45 / 0.45 / -0.01 | 0.38 / 0.26 |
| with 15-min move (proxy) | 12 | 0.33 / 0.42 / 0.11 | 27 | 0.48 / 0.48 / -0.01 | 0.50 / 0.02 |
| with 60-min move (proxy) | 12 | 0.58 / 0.33 / -0.23 | 27 | 0.37 / 0.52 / 0.15 | 0.50 / 0.02 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 3, 0.00, 0.67, 0.68; with 5-min and against 3-min: 2, 0.00, 0.50, 0.52; with 15-min and against 1-min: 2, 0.00, 0.50, 0.52; with 15-min and against 3-min: 4, 0.00, 0.75, 0.76

**since 2026-11-23**: 18 entries, full stop 0.39, target 0.44, mean R 0.07, sum R 1.31
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 5 | 0.20 / 0.80 / 0.60 | 13 | 0.46 / 0.31 / -0.13 | 0.20 / 0.60 |
| with 15-min trail | 5 | 0.40 / 0.40 / 0.10 | 13 | 0.38 / 0.46 / 0.06 | 0.20 / 0.60 |
| with 15-min move (proxy) | 8 | 0.12 / 0.50 / 0.41 | 10 | 0.60 / 0.40 / -0.20 | 0.38 / 0.25 |
| with 60-min move (proxy) | 7 | 0.43 / 0.43 / 0.01 | 11 | 0.36 / 0.45 / 0.11 | 0.43 / 0.15 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 3, 0.00, 0.67, 0.68; with 5-min and against 3-min: 2, 0.00, 0.50, 0.52; with 15-min and against 1-min: 1, 0.00, 0.00, 0.04; with 15-min and against 3-min: 3, 0.00, 0.67, 0.68

**all lab entries**: 852 entries, full stop 0.29, target 0.37, mean R 0.10, sum R 85.56
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 214 | 0.29 / 0.42 / 0.13 | 638 | 0.29 / 0.35 / 0.09 | 0.46 / 0.00 |
| with 15-min trail | 283 | 0.31 / 0.40 / 0.10 | 569 | 0.28 / 0.36 / 0.10 | 0.43 / 0.03 |
| with 15-min move (proxy) | 198 | 0.30 / 0.36 / 0.11 | 654 | 0.29 / 0.37 / 0.10 | 0.45 / 0.04 |
| with 60-min move (proxy) | 231 | 0.30 / 0.39 / 0.11 | 621 | 0.28 / 0.36 / 0.10 | 0.45 / 0.03 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 73, 0.22, 0.38, 0.16; with 5-min and against 3-min: 38, 0.47, 0.34, -0.14; with 15-min and against 1-min: 68, 0.29, 0.35, 0.02; with 15-min and against 3-min: 69, 0.43, 0.38, -0.08

## NY-NODE

**last six months (rec)**: 76 entries, full stop 0.57, target 0.00, mean R 0.11, sum R 8.03
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 22 | 0.64 / 0.00 / -0.29 | 54 | 0.54 / 0.00 / 0.27 | 0.64 / 0.15 |
| with 15-min trail | 30 | 0.63 / 0.00 / -0.09 | 46 | 0.52 / 0.00 / 0.23 | 0.70 / -0.07 |
| with 15-min move (proxy) | 12 | 0.67 / 0.00 / 0.03 | 64 | 0.55 / 0.00 / 0.12 | 0.67 / -0.10 |
| with 60-min move (proxy) | 16 | 0.69 / 0.00 / -0.09 | 60 | 0.53 / 0.00 / 0.16 | 0.69 / -0.01 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 6, 0.67, 0.00, -0.46; with 5-min and against 3-min: 3, 1.00, 0.00, -0.94; with 15-min and against 1-min: 3, 0.67, 0.00, -0.74; with 15-min and against 3-min: 4, 1.00, 0.00, -0.94

**never-seen 11-05..12-09**: 15 entries, full stop 0.67, target 0.00, mean R 0.90, sum R 13.55
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 6 | 0.83 / 0.00 / -0.13 | 9 | 0.56 / 0.00 / 1.59 | 0.67 / 0.89 |
| with 15-min trail | 4 | 0.50 / 0.00 / 1.40 | 11 | 0.73 / 0.00 / 0.72 | 0.50 / 1.83 |
| with 15-min move (proxy) | 0 | - / - / - | 15 | 0.67 / 0.00 / 0.90 | - |
| with 60-min move (proxy) | 1 | 1.00 / 0.00 / -0.98 | 14 | 0.64 / 0.00 / 1.04 | 1.00 / -0.92 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 0, -, -, -; with 5-min and against 3-min: 1, 1.00, 0.00, -0.98; with 15-min and against 1-min: 0, -, -, -; with 15-min and against 3-min: 3, 1.00, 0.00, -0.96

**all lab entries**: 457 entries, full stop 0.43, target 0.00, mean R 0.15, sum R 70.59
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 135 | 0.45 / 0.00 / 0.13 | 322 | 0.42 / 0.00 / 0.16 | 0.59 / 0.16 |
| with 15-min trail | 171 | 0.48 / 0.00 / 0.13 | 286 | 0.40 / 0.00 / 0.17 | 0.57 / 0.16 |
| with 15-min move (proxy) | 55 | 0.40 / 0.00 / 0.33 | 402 | 0.44 / 0.00 / 0.13 | 0.67 / -0.07 |
| with 60-min move (proxy) | 110 | 0.50 / 0.00 / 0.16 | 347 | 0.41 / 0.00 / 0.15 | 0.62 / 0.12 |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 26, 0.31, 0.00, 0.14; with 5-min and against 3-min: 30, 0.40, 0.00, 0.05; with 15-min and against 1-min: 23, 0.48, 0.00, -0.16; with 15-min and against 3-min: 40, 0.50, 0.00, -0.27

## NY-BOLL

**last six months (rec)**: 97 entries, full stop 0.11, target 0.52, mean R 0.09, sum R 8.67
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 3 | 0.00 / 0.67 / 0.46 | 94 | 0.12 / 0.51 / 0.08 | 0.33 / 0.00 |
| with 15-min trail | 21 | 0.05 / 0.43 / 0.09 | 76 | 0.13 / 0.54 / 0.09 | 0.24 / 0.05 |
| with 15-min move (proxy) | 1 | 0.00 / 0.00 / -0.15 | 96 | 0.11 / 0.52 / 0.09 | 0.00 / 0.50 |
| with 60-min move (proxy) | 0 | - / - / - | 97 | 0.11 / 0.52 / 0.09 | - |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 5, 0.00, 0.80, 0.28; with 5-min and against 3-min: 1, 0.00, 0.00, -0.15; with 15-min and against 1-min: 2, 0.00, 1.00, 0.50; with 15-min and against 3-min: 1, 0.00, 0.00, -0.15

**all lab entries**: 240 entries, full stop 0.13, target 0.53, mean R 0.09, sum R 21.45
| rule | blocked n | blocked full stop / target / mean R | allowed n | allowed full stop / target / mean R | model, same count: full stop / mean R of its flags |
|---|---|---|---|---|---|
| with 5-min trail | 9 | 0.11 / 0.67 / 0.18 | 231 | 0.13 / 0.52 / 0.09 | 0.22 / 0.17 |
| with 15-min trail | 49 | 0.10 / 0.57 / 0.13 | 191 | 0.14 / 0.51 / 0.08 | 0.24 / 0.10 |
| with 15-min move (proxy) | 2 | 0.00 / 0.00 / -0.07 | 238 | 0.13 / 0.53 / 0.09 | 0.00 / 0.50 |
| with 60-min move (proxy) | 0 | - / - / - | 240 | 0.13 / 0.53 / 0.09 | - |
Strict forms (entries left: n, full stop, target, mean R): with 5-min and against 1-min: 21, 0.19, 0.62, 0.08; with 5-min and against 3-min: 6, 0.17, 0.33, -0.01; with 15-min and against 1-min: 11, 0.18, 0.64, 0.15; with 15-min and against 3-min: 5, 0.20, 0.20, -0.12

## Reading (plain)
- The engine's bare-replay entries do NOT show the relay's live finding for the 15-minute trail. AS-FADE, all 1,677 lab entries: against the 15-minute trail 819 entries (full stop 0.21, mean R 0.02) and with it 858 (0.20, 0.05): no difference; last six months 0.25 against 0.31 full stop and mean R 0.15 against 0.01 (the AGAINST entries are the better ones there); never-seen 157 entries 0.42 / 0.42; since 2026-11-23 (82 entries) 0.35 against 0.38. KO-FADE (318 lab entries): 0.20 / 0.20, R 0.17 / 0.16: no difference. KO-NPA04 (778): 0.35 / 0.35, R 0.11 / 0.07; in the 12 never-seen entries the 8 against ones lost 0.88 (R -0.71) and the 4 with ones 0.25 (R +0.53): 12 entries, not a result. The 5-minute trail and the 15 / 60-minute move proxies are no better.
- The strict form leaves few entries (AS-FADE last six months 19-29 of 494; KO-NPA04 0-9 of 139; 12-month-and-longer samples are in the all-entries blocks) and its shares rest on 19-30 entries: not decisive either way.
- The entry model at the SAME count as the rule flags a higher full-stop share than the rule on AS-FADE (0.31-0.45 against the rule's 0.20-0.25 in the lab; 0.34-0.39 last six months) and on KO-FADE (0.45 against 0.20), and about the same on KO-NPA04 (0.39 against 0.35): in the lab the model, not the slow trail, separates the fades that stop out. Not measured: the relay's 70 live trades (a different trade set and window; 70 trades, six with the strict form); the 30 and 60-minute trails; KO-NPA02, KO-V2PNF, NP-WICK (no entry rows). So the live 15-minute result is not reproduced on 1,677 lab entries of AS-FADE; it may be a regime effect of the last weeks (since 11-23 the engine entries show 0.35 against 0.38): the lab says no difference, so treat the 15-minute rule as untested on history rather than proven.
