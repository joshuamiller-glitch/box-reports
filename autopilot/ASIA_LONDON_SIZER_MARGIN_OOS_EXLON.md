# OUT-OF-SAMPLE CHECK OF THE PER-BOOK MARGIN (KO-FIB / AS-RSI / AS-FADE) (EX-LON, 12 Dec 2026; chain level at CAP lots, 32 weeks in date order; description only, not a recommendation)
Rule tested: HIGH only when ER >= margin for these three books (others at 0.40). FIT: choose the margin from {0.40, 0.45, 0.50, 0.55, 0.60} per book that maximises the INCOME change at cap lots in the training weeks; APPLY to the other weeks; report income change vs the 0.40 rule and the change on the test period's own 5 worst days. Also the FIXED margin 0.50 (the earlier in-sample choice).

| split | book | margin fitted on train | train income change | TEST income change (fitted margin) | TEST income change (fixed 0.50) |
|---|---|---|---|---|---|
| weeks 1-16 -> 17-32 | KO-FIB | 0.60 | +14558 | +1735 | +5347 |
| weeks 1-16 -> 17-32 | AS-RSI | 0.40 | +0 | +0 | +0 |
| weeks 1-16 -> 17-32 | AS-FADE | 0.50 | +3857 | +8057 | +8057 |
| weeks 1-16 -> 17-32 | ALL THREE | | | +9792 | +13404 |
| weeks 17-32 -> 1-16 | KO-FIB | 0.45 | +20986 | +11053 | +5568 |
| weeks 17-32 -> 1-16 | AS-RSI | 0.40 | +0 | +0 | +0 |
| weeks 17-32 -> 1-16 | AS-FADE | 0.50 | +8057 | +3857 | +3857 |
| weeks 17-32 -> 1-16 | ALL THREE | | | +14910 | +9425 |
| 1-8 -> 9-16 | KO-FIB | 0.45 | +1048 | +10005 | +14133 |
| 1-8 -> 9-16 | AS-RSI | 0.40 | +0 | +0 | +0 |
| 1-8 -> 9-16 | AS-FADE | 0.50 | +3988 | -132 | -132 |
| 1-8 -> 9-16 | ALL THREE | | | +9874 | +14001 |
| 1-16 -> 17-24 | KO-FIB | 0.60 | +14558 | +4795 | +706 |
| 1-16 -> 17-24 | AS-RSI | 0.40 | +0 | +0 | +0 |
| 1-16 -> 17-24 | AS-FADE | 0.50 | +3857 | +5130 | +5130 |
| 1-16 -> 17-24 | ALL THREE | | | +9925 | +5836 |
| 1-24 -> 25-32 | KO-FIB | 0.60 | +19353 | -3060 | +4641 |
| 1-24 -> 25-32 | AS-RSI | 0.40 | +0 | +0 | +0 |
| 1-24 -> 25-32 | AS-FADE | 0.50 | +8987 | +2927 | +2927 |
| 1-24 -> 25-32 | ALL THREE | | | -133 | +7568 |

TEST-PERIOD TOTAL positive in 4 of 5 splits with the fitted margin, 5 of 5 with the fixed 0.50 margin. Test-period worst days: see below.

## WORST-DAY EFFECT IN THE TEST HALVES (the 5 worst days of each test half, cap lots, fixed 0.50 on the three books)
- weeks 1-16 -> 17-32 test: day change +4129 over the test half's 5 worst days (income change +13404 over the half)
- weeks 17-32 -> 1-16 test: day change +0 over the test half's 5 worst days (income change +9425 over the half)

READING: sign and size above; the fitted margin per book is unstable if the chosen margin changes between train blocks; the fixed 0.50 is the in-sample number out of sample. Description only.
CAVEATS: (1) the fixed 0.50 margin was chosen after looking at all 32 weeks (ASIA_LONDON_SIZER_THRESHOLD_SENSITIVITY_EXLON.md), so the five "tests" are not independent of that choice; the fitted-margin column is the honest out-of-sample number. (2) AS-RSI shows 0 at cap lots (LOW 9 and HIGH 18 are both above the cap 8): the margin cannot matter there. (3) KO-FIB's fitted margin moves (0.45 / 0.60) between splits; AS-FADE's is stable at 0.50 (cap 3 vs LOW 2: only one lot of difference, +3.9k to +8.1k per half). (4) The size of the effect is about +6k to +15k per half-sample at cap lots with the fitted margin (mean about +9k), -0.1k in the last block (1-24 -> 25-32). Sign: positive in 4 of 5 splits (fitted), 5 of 5 (fixed). The worst-day effect is about 0 to +4k on the test halves' own 5 worst days: it helps income slightly and the worst days barely. Description only.
