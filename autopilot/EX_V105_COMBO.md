# EX_V105_COMBO - NY-FIB lots 1 + NMA04 off + chop (a) cap 3 on v102c (exact row), ladder and planning table

**FIRST LINE - combo row (exact, NY AM = NY-FIB corrected at 1 lot, NMA04 off, NMC01 / NMA06 / NMD03 unchanged, chop (a) cap 3 ON, sizer 0.30, governor ON; other sessions v102):** income +4,148k (96.3% of v102c), DD 24.40k (v102c 27.82k: -3.4k), ww -16.48k (-19.20k), wd -23.69k, L13 +453k, L26 +846k, DD first / second half 24.4 / 24.3, half-years H0..H4 = 848 / 753 / 711 / 690 / 591k (knock-out passes), held-out 4 / 7, luck 30 of 30, WF 48 / 77 / 85%.
Discipline (on v102c): 10 deepest episodes 8 better / 2 worse (-4.2, -2.5, -8.7, -0.1, +0.1, -1.0, +1.8, -2.9, -0.6, -0.7k); with the two deepest episodes excluded DD v102c 25.1k -> combo 24.4k (the gain stays, 0.7k; each part alone lost it); week-block bootstrap P(DD lower) 81%; deepest-episode largest single day 47% share. Nested / first-half fit of the combination: not run (single-lot and NMA04 parts above: NY-FIB lots 1 picked 3 of 10, NMA04 off picked 10 of 10). Placebo for the pair not run: single-book -1 / -2 lot cuts of other books give -1.7k to -1.8k at best (one-book), the combo is a two-book cut.
Verdict: the combo is the best-supported NY AM DD cut on v102c (DD 24.4k = the v102 level, income -3.7%), still the sum of two weak screens: not validated as real. Josh's question: replace NY-FIB? Answer holds: reduce it to 1 lot AND drop NMA04 is what the data supports, not removal.

## Ladder rows (exact, all four sessions scaled with the ladder sets; NY AM = R441 / R445)
| ladder | v102c income | DD | ww | wd | combo income | DD | ww | wd |
|---|---|---|---|---|---|---|---|---|
| x1 | +4,308k | 27.82k | -19.20k | -23.64k | +4,148k | 24.40k | -16.48k | -23.69k |
| x2 | +8,293k | 58.07k | -41.26k | -44.39k | +7,896k | 49.32k | -32.51k | -44.18k |
| x3 | +12,623k | 85.03k | -61.46k | -66.26k | +12,016k | 73.64k | -47.00k | -65.28k |
| x5 | +20,886k | 143.10k | -102.70k | -110.65k | +19,710k | 144.79k | -79.49k | -109.46k |
(ladder DD is not linear in the ladder: x2 DD is 2.1-2.0x the x1 DD, x5 5.1-5.9x.)

## Bootstrap planning DD (k), week-block resampling, 2,000 draws, Nov 2025 absent from the pool
| book | 6m p50 / p90 / p99 | 12m p50 / p90 / p99 | 24m p50 / p90 / p99 |
|---|---|---|---|
| v102c x1 | 27.1 / 38.7 / 51.0 | 31.9 / 42.6 / 52.8 | 36.5 / 45.7 / 57.5 |
| v102c x2 | 53.1 / 75.5 / 99.5 | 62.0 / 84.4 / 108.1 | 71.4 / 89.9 / 112.4 |
| v102c x3 | 79.8 / 113.9 / 148.0 | 93.2 / 125.6 / 161.6 | 107.3 / 136.2 / 169.7 |
| v102c x5 | 132.6 / 189.4 / 249.9 | 154.9 / 209.4 / 269.2 | 178.4 / 226.6 / 282.1 |
| combo x1 | 25.6 / 36.6 / 47.1 | 30.2 / 40.8 / 52.2 | 34.4 / 43.3 / 55.6 |
| combo x2 | 49.6 / 69.7 / 89.8 | 57.5 / 78.1 / 98.5 | 65.9 / 82.5 / 105.5 |
| combo x3 | 74.4 / 105.1 / 134.9 | 87.3 / 116.9 / 149.2 | 100.2 / 125.0 / 158.5 |
| combo x5 | 124.1 / 175.8 / 231.4 | 146.3 / 198.0 / 251.8 | 169.3 / 210.4 / 272.0 |

Code: code/ex_fit/r445_combo.py (sets), r446_discipline.py, r448_combo.py (this table). Pending: nested / first-half fit and placebo of the pair; forward rows.
