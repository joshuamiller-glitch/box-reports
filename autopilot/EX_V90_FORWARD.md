# EX_V90_FORWARD (EX-FIT, 3 Dec 2026): honest forward value of v90 vs v84; exact TG, caps scaled

Grid: 16 exact sets (R90): Asia = all 8 combos of MX02 2/4, N0122 2/4, MX16 3/6 (v84 = 4/4/3, built from TL3_EXS_SN1_AS84, stack cap by the builder rule), NY AM = 8 combos of NY-FIB 2/4, NMD03 8/16, NYC27 off/3 (v84 = 4/8/off; caps x L/22); London and NY PM unchanged (v84 = v90). Whole book = sum of the independent session sets, 64 combos. Identity: v84 +3,971k / 38.2k / 104.0 and v90 +4,034k / 29.9k / 135.1 reproduce. Code code/ex_fit/r90_sets.py, r91_forward.py. Pseudo-forward cuts at H3..H0 = 2024-10-30, 2025-04-30, 2025-10-30, 2026-04-30 (the last four half-year points counted back from 2026-10-30); training = all data from 2023-09-01 BEFORE the cut; the pick is made on training only (rule 1: best training income per DD; rule 2: lowest training DD at training income >= 97% of v84's); 'after' = the next 6 months (and, second line, cut to 2026-10-31); DD, income and score computed inside the after-window; ratio = pick / v84 over the same window. The family is the two-level family between v84 and v90 (the pre-named endpoints), not the full lots grid (label).

```
identity v84 +3971k DD 38.2k score 104.0 | v90 +4034k DD 29.9k score 135.1

(1) LEAVE-ONE-OUT (v90 with one change reverted to v84)
| change reverted | income | % v90 | DD | ww | wd | score | DD vs v90 |
|---|---|---|---|---|---|---|---|
| v90 (all six) | +4034k | 100.0% | 29.9k | -21.4k | -24.7k | 135.1 | +0.0k |
| MX02 2->4 | +4175k | 103.5% | 37.5k | -20.4k | -24.5k | 111.3 | +7.7k |
| N0122 2->4 | +4128k | 102.3% | 30.7k | -21.6k | -25.9k | 134.4 | +0.8k |
| MX16 6->3 | +3881k | 96.2% | 27.6k | -19.7k | -22.8k | 140.8 | -2.3k |
| NY-FIB 2->4 | +4392k | 108.9% | 31.0k | -21.5k | -27.1k | 141.8 | +1.1k |
| NMD03 16->8 | +3732k | 92.5% | 32.7k | -20.2k | -24.7k | 114.1 | +2.8k |
| NYC27 off | +3832k | 95.0% | 30.9k | -22.8k | -28.3k | 124.1 | +1.0k |

(2) PSEUDO-FORWARD: re-pick the 64-combo family (2 levels per weight: MX02 2/4, N0122 2/4, MX16 3/6, NY-FIB 2/4, NMD03 8/16, NYC27 off/3) on data BEFORE the cut; evaluate AFTER
| cut | rule | picked (MX02,N0122,MX16 / NYFIB,NMD03,NYC27) | window | DD pick | DD v84 | DD ratio pick/v84 | income pick/v84 | score pick | score v84 |
|---|---|---|---|---|---|---|---|---|---|
| 2024-10-30 | pick score | 2/2/6 / 2/16/3 | next 6m | 27.0k | 38.2k | 0.71 | 71.4% | 20.3 | 20.1 |
| 2024-10-30 | pick score | 2/2/6 / 2/16/3 | to end | 29.9k | 38.2k | 0.78 | 100.3% | 100.0 | 77.9 |
| 2024-10-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/3 | next 6m | 27.0k | 38.2k | 0.71 | 71.4% | 20.3 | 20.1 |
| 2024-10-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/3 | to end | 29.9k | 38.2k | 0.78 | 100.3% | 100.0 | 77.9 |
| 2024-10-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | next 6m | 27.0k | 38.2k | 0.71 | 71.4% | 20.3 | 20.1 |
| 2024-10-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | to end | 29.9k | 38.2k | 0.78 | 100.3% | 100.0 | 77.9 |
| 2025-04-30 | pick score | 2/2/6 / 2/16/0 | next 6m | 26.5k | 31.9k | 0.83 | 97.2% | 23.5 | 20.1 |
| 2025-04-30 | pick score | 2/2/6 / 2/16/0 | to end | 30.9k | 35.5k | 0.87 | 96.0% | 68.7 | 62.3 |
| 2025-04-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/0 | next 6m | 26.5k | 31.9k | 0.83 | 97.2% | 23.5 | 20.1 |
| 2025-04-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/0 | to end | 30.9k | 35.5k | 0.87 | 96.0% | 68.7 | 62.3 |
| 2025-04-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | next 6m | 28.5k | 31.9k | 0.89 | 107.2% | 24.1 | 20.1 |
| 2025-04-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | to end | 29.9k | 35.5k | 0.84 | 110.7% | 82.0 | 62.3 |
| 2025-10-30 | pick score | 2/2/6 / 2/16/0 | next 6m | 29.7k | 35.5k | 0.84 | 95.0% | 22.4 | 19.7 |
| 2025-10-30 | pick score | 2/2/6 / 2/16/0 | to end | 30.9k | 35.5k | 0.87 | 95.5% | 48.6 | 44.3 |
| 2025-10-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/0 | next 6m | 29.7k | 35.5k | 0.84 | 95.0% | 22.4 | 19.7 |
| 2025-10-30 | pick DD-first (>=97% of v84 income) | 2/2/6 / 2/16/0 | to end | 30.9k | 35.5k | 0.87 | 95.5% | 48.6 | 44.3 |
| 2025-10-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | next 6m | 22.9k | 35.5k | 0.64 | 114.1% | 34.9 | 19.7 |
| 2025-10-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | to end | 29.9k | 35.5k | 0.84 | 112.2% | 59.0 | 44.3 |
| 2026-04-30 | pick score | 2/2/3 / 2/16/3 | next 6m | 27.6k | 29.7k | 0.93 | 106.1% | 34.5 | 30.2 |
| 2026-04-30 | pick score | 2/2/3 / 2/16/3 | to end | 27.6k | 29.7k | 0.93 | 106.8% | 35.1 | 30.5 |
| 2026-04-30 | pick DD-first (>=97% of v84 income) | 2/4/3 / 2/16/3 | next 6m | 26.1k | 29.7k | 0.88 | 109.8% | 37.8 | 30.2 |
| 2026-04-30 | pick DD-first (>=97% of v84 income) | 2/4/3 / 2/16/3 | to end | 26.1k | 29.7k | 0.88 | 110.5% | 38.4 | 30.5 |
| 2026-04-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | next 6m | 29.9k | 29.7k | 1.01 | 109.8% | 33.0 | 30.2 |
| 2026-04-30 | v90 as given (picked on all 37 m) | 2/2/6 / 2/16/3 | to end | 29.9k | 29.7k | 1.01 | 110.5% | 33.5 | 30.5 |
MEAN DD ratio pick score next 6m 0.83 (min 0.71 max 0.93), wins(<1) 4/4
MEAN DD ratio pick score to end 0.86 (min 0.78 max 0.93), wins(<1) 4/4
MEAN DD ratio pick DD-first (>=97% of v84 income) next 6m 0.81 (min 0.71 max 0.88), wins(<1) 4/4
MEAN DD ratio pick DD-first (>=97% of v84 income) to end 0.85 (min 0.78 max 0.88), wins(<1) 4/4
MEAN DD ratio v90 as given (picked on all 37 m) next 6m 0.81 (min 0.64 max 1.01), wins(<1) 3/4
MEAN DD ratio v90 as given (picked on all 37 m) to end 0.87 (min 0.78 max 1.01), wins(<1) 3/4

(3) small steps after each cut (no re-pick): ratio to v90 and to v84 after-DD
| step | cut | window | DD | DD/v90 | DD/v84 | income/v90 |
|---|---|---|---|---|---|---|
| v90 | 2024-10-30 | next 6m | 27.0k | 1.00 | 0.71 | 100.0% |
| v90 | 2024-10-30 | to end | 29.9k | 1.00 | 0.78 | 100.0% |
| v90 | 2025-04-30 | next 6m | 28.5k | 1.00 | 0.89 | 100.0% |
| v90 | 2025-04-30 | to end | 29.9k | 1.00 | 0.84 | 100.0% |
| v90 | 2025-10-30 | next 6m | 22.9k | 1.00 | 0.64 | 100.0% |
| v90 | 2025-10-30 | to end | 29.9k | 1.00 | 0.84 | 100.0% |
| v90 | 2026-04-30 | next 6m | 29.9k | 1.00 | 1.01 | 100.0% |
| v90 | 2026-04-30 | to end | 29.9k | 1.00 | 1.01 | 100.0% |
| d (MX02 give-back) | 2024-10-30 | next 6m | 25.0k | 0.92 | 0.65 | 99.0% |
| d (MX02 give-back) | 2024-10-30 | to end | 27.7k | 0.93 | 0.73 | 98.2% |
| d (MX02 give-back) | 2025-04-30 | next 6m | 25.4k | 0.89 | 0.80 | 97.2% |
| d (MX02 give-back) | 2025-04-30 | to end | 27.7k | 0.93 | 0.78 | 98.0% |
| d (MX02 give-back) | 2025-10-30 | next 6m | 22.9k | 1.00 | 0.64 | 97.1% |
| d (MX02 give-back) | 2025-10-30 | to end | 27.7k | 0.93 | 0.78 | 98.3% |
| d (MX02 give-back) | 2026-04-30 | next 6m | 27.7k | 0.93 | 0.93 | 99.1% |
| d (MX02 give-back) | 2026-04-30 | to end | 27.7k | 0.93 | 0.93 | 99.2% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2024-10-30 | next 6m | 25.7k | 0.95 | 0.67 | 98.6% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2024-10-30 | to end | 26.0k | 0.87 | 0.68 | 97.9% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2025-04-30 | next 6m | 25.5k | 0.89 | 0.80 | 96.1% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2025-04-30 | to end | 26.0k | 0.87 | 0.73 | 97.7% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2025-10-30 | next 6m | 22.9k | 1.00 | 0.64 | 97.1% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2025-10-30 | to end | 26.0k | 0.87 | 0.73 | 98.3% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2026-04-30 | next 6m | 26.0k | 0.87 | 0.87 | 99.2% |
| abd (LNA03 3, BOND x0.75, MX02 gb) | 2026-04-30 | to end | 26.0k | 0.87 | 0.87 | 99.2% |
| abcd | 2024-10-30 | next 6m | 25.7k | 0.95 | 0.67 | 97.7% |
| abcd | 2024-10-30 | to end | 26.7k | 0.89 | 0.70 | 98.4% |
| abcd | 2025-04-30 | next 6m | 25.5k | 0.89 | 0.80 | 95.5% |
| abcd | 2025-04-30 | to end | 26.7k | 0.89 | 0.75 | 98.6% |
| abcd | 2025-10-30 | next 6m | 23.4k | 1.03 | 0.66 | 100.1% |
| abcd | 2025-10-30 | to end | 26.7k | 0.89 | 0.75 | 99.8% |
| abcd | 2026-04-30 | next 6m | 26.7k | 0.89 | 0.90 | 99.2% |
| abcd | 2026-04-30 | to end | 26.7k | 0.89 | 0.90 | 99.3% |
```

## Verdict (one line)
Out of sample expect about half to two-thirds of the in-sample -22%: re-picked each time from past data the family beat v84's after-DD in 4 of 4 cuts, mean DD ratio 0.81-0.83 over the next 6 months (-17% to -19%) and 0.85-0.86 to the end (-14% to -15%), with a range of 0.71-0.93, and the picks were stable (v90's weights 3 of 4 times); but the newest window is the weak one: v90 as given had DD ratio 1.01 vs v84 after 2026-04-30 (the 29.9k episode), so the last six months alone give no cut; plan on roughly -10% to -15% (DD about 32-34k on v84's 38.2k), not -22%.
Leave-one-out: MX02 4->2 is the main DD lever (+7.7k when reverted, 37.5k) and NMD03 16 (+2.8k, also +302k income), NYC27 +1.0k, NY-FIB 2 +1.1k (but -358k income), N0122 +0.8k, MX16 6 is the one change that ADDS DD (-2.3k when reverted to 3, at 96.2% income). Small steps: MX02 give-back after each cut 0.92 / 0.89 / 1.00 / 0.93 of v90's next-6-month DD (0.93 to end each time) at income 97-99%; abd 0.95 / 0.89 / 1.00 / 0.87 (0.87-0.87 to end) at 96-99%; the steps keep a 7-13% DD edge to the end in all four cuts but give nothing in the 2025-10 half-year.
