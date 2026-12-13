# NY bracket stop per book and the fill gap (EX-NYPM, 13 Dec 2026; for the relay 1705Z questions (a) and (b))
## (a) R per book: code constant vs the stop distance implied by the label file (exc_pts / exc_over_stop), all rows
| book | R in my table (points) | label-implied R min / median / max | stop column min / max | rows |
|---|---|---|---|---|
| KO-NK2 | 120 | 120.0 / 120.0 / 120.0 | 120.0 / 120.0 | 110281 |
| NY-BOLL | 120 | 120.0 / 120.0 / 120.0 | 120.0 / 120.0 | 49623 |
| NY-EMA | 80 | 80.0 / 80.0 / 80.0 | 80.0 / 80.0 | 20995 |
| NY-FIB | 120 | 120.0 / 120.0 / 120.0 | 120.0 / 120.0 | 768869 |
| NY-NODE | 90 | 90.0 / 90.0 / 90.0 | 90.0 / 90.0 | 164684 |
| NY-OFI | 60 | 60.0 / 60.0 / 60.0 | 60.0 / 60.0 | 188967 |
| konma04 | 60 | 60.0 / 60.0 / 60.0 | 60.0 / 60.0 | 117231 |
| konmc01 | 120 | 120.0 / 120.0 / 120.0 | 120.0 / 120.0 | 167327 |
| KO-NPA04 | 25 | 25.0 / 25.0 / 25.0 | 25.0 / 25.0 | 107790 |
| NP-BOND | 120 | 120.0 / 120.0 / 120.0 | 120.0 / 120.0 | 548900 |
| NP-DELTA | 60 | 60.0 / 60.0 / 60.0 | 60.0 / 60.0 | 453277 |
| NP-DOW | 80 | 80.0 / 80.0 / 80.0 | 80.0 / 80.0 | 430140 |

Every book has ONE constant stop distance in the training labels (min = median = max): no per-signal or variable bracket in any of the 12 NY books. The table equals the relay book tables in NYRUN_INPUTS_FINAL.md lines 42-43. I cannot read the live strategy constants: the relay confirms v162 uses the bracket stop per book.

## (b) fill: engine fill price (label entry_px) vs the first print at or after the entry time (the price training opR / N3 use), side-adjusted, points
| book | n trades | median abs gap | p99 abs gap | max abs gap | median signed | p99 abs gap in R |
|---|---|---|---|---|---|---|
| KO-NK2 | 705 | 1.0 | 7.0 | 9.75 | -0.25 | 0.058 |
| KO-NPA04 | 1233 | 0.5 | 6.25 | 15.75 | -0.25 | 0.25 |
| NP-BOND | 685 | 0.75 | 6.08 | 14.0 | -0.25 | 0.051 |
| NP-DELTA | 1224 | 0.75 | 6.192 | 23.25 | -0.25 | 0.103 |
| NP-DOW | 1379 | 0.75 | 7.75 | 50.25 | -0.25 | 0.097 |
| NY-BOLL | 252 | 1.25 | 11.225 | 13.25 | -0.25 | 0.094 |
| NY-EMA | 282 | 1.5 | 9.285 | 12.0 | -0.5 | 0.116 |
| NY-FIB | 2768 | 1.0 | 9.0 | 34.25 | -0.25 | 0.075 |
| NY-NODE | 2081 | 1.5 | 10.8 | 42.75 | -0.25 | 0.12 |
| NY-OFI | 1281 | 1.25 | 8.0 | 12.5 | -0.25 | 0.133 |
| konma04 | 1507 | 1.0 | 8.735 | 45.75 | -0.25 | 0.146 |
| konmc01 | 662 | 1.0 | 9.097 | 13.0 | -0.25 | 0.076 |

Median gap 0.5 to 1.5 points (0.5 to 2 percent of R); p99 gap 6 to 11 points (5 to 15 percent of R); the exception in R terms is KO-NPA04 (R = 25 points): p99 6.25 points = 0.25 R, median 0.5 point = 0.02 R. Largest single gaps 34 to 50 points (NY-FIB, NY-NODE, konma04, NP-DOW) in fast markets. This is engine fill against the print, not live average fill against engine fill (unknown to me): the live gap adds real slippage; the effect on N3 and opR is gap / R (0.02 R median).
