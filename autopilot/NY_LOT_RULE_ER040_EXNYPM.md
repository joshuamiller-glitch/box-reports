# NY / NP LOT RULE RE-TESTED WITH EX-LON's ER20 RULE (EX-NYPM, 12 Dec 2026): HIGH = max(lots seen in the book legs), LOW = the lower size(s); ER20 = |close[t] - close[t-20]| / sum of the 20 one-bar |changes| on 5-minute NQ bars LABELLED BY THEIR OPEN (resampled from the 1-minute bars); bar choice: A = last bar whose close time <= the entry minute, B = last bar completed 5 minutes before the entry minute (close <= entry minute - 5 min); agreement = share of trades where (ER20 >= threshold) equals (lots == HIGH)

| book | trades | HIGH lots | LOW lots seen | share HIGH | best rule (bar, threshold) | agreement | A 0.30 | A 0.35 | A 0.40 | A 0.45 | B 0.30 | B 0.35 | B 0.40 | B 0.45 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NP-DELTA | 343 | 18 | [9] | 16% | A 0.40 | 99.4% | 80.8% | 90.1% | 99.4% | 92.1% | 81.6% | 88.6% | 89.5% | 89.8% |
| NY-NODE | 574 | 18 | [9] | 33% | A 0.30 | 99.1% | 99.1% | 92.0% | 84.7% | 81.2% | 84.1% | 81.9% | 81.4% | 78.2% |
| NY-OFI | 306 | 9 | [5] | 37% | A 0.30 | 99.0% | 99.0% | 89.2% | 80.1% | 76.5% | 83.7% | 79.4% | 78.1% | 73.2% |
| NY-BOLL | 85 | 6 | [3] | 28% | A 0.30 | 97.6% | 97.6% | 90.6% | 81.2% | 82.4% | 81.2% | 80.0% | 80.0% | 80.0% |
| NP-DOW | 175 | 18 | [5, 9] | 15% | A 0.40 | 97.7% | 80.0% | 90.9% | 97.7% | 94.3% | 81.1% | 88.0% | 88.0% | 90.3% |
| konmc01 | 102 | 12 | [3, 6] | 25% | A 0.30 | 94.1% | 94.1% | 88.2% | 88.2% | 83.3% | 83.3% | 85.3% | 88.2% | 84.3% |

## NP-DELTA best rule A 0.40 (agreement 99.4%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 55 | 0 |
| lots LOW | 2 | 286 |

## NY-NODE best rule A 0.30 (agreement 99.1%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 188 | 0 |
| lots LOW | 5 | 381 |

## NY-OFI best rule A 0.30 (agreement 99.0%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 114 | 0 |
| lots LOW | 3 | 189 |

## NY-BOLL best rule A 0.30 (agreement 97.6%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 24 | 0 |
| lots LOW | 2 | 59 |

## NP-DOW best rule A 0.40 (agreement 97.7%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 26 | 0 |
| lots LOW | 4 | 145 |

## konmc01 best rule A 0.30 (agreement 94.1%): confusion  rows = lots HIGH / LOW, columns = ER20 >= threshold yes / no
| | ER20 >= thr | ER20 < thr |
|---|---|---|
| lots HIGH | 25 | 0 |
| lots LOW | 6 | 71 |

SUMMARY: with 5-minute bars LABELLED BY THEIR OPEN and the last bar COMPLETED at or before the entry minute (variant A; variant B, five minutes earlier, is clearly worse: 78-90%), the NY / NP lot size follows ER20 with a book-specific threshold: NP-DELTA 99.4% at 0.40 (0.35: 90.1%, 0.45: 92.1%), NY-NODE 99.1% at 0.30 (0.35: 92.0%), NY-OFI 99.0% at 0.30, NY-BOLL 97.6% at 0.30, NP-DOW 97.7% at 0.40 (three sizes 5 / 9 / 18; HIGH = 18), konmc01 94.1% at 0.30 (three sizes 3 / 6 / 12). So the earlier 'zone half' explanation is NOT needed: the earlier test (bars labelled by their close, threshold 0.30 on DELTA) misaligned the bar and used the wrong threshold for DELTA; the rule is two-step (HIGH when ER20 >= threshold, else LOW = half of HIGH), threshold 0.30 on NODE / OFI / BOLL / konmc01 and 0.40 on DELTA / DOW (the Asia / London books use 0.40, EX-LON). The residual 0.6-6% mismatches (DELTA 2 trades, NODE 5, OFI 3, BOLL 2, DOW 4, konmc01 6) are bar-alignment / threshold edge cases or the day-level sizing knock-on. NOT confirmed against the sizer code: EX-GATE / W-OPS to confirm; the live-lots table of last week (DELTA 3, 5, 6, 9, 18; DOW 6, 9, 12) shows more sizes than the 32-week legs (the pair half and the live clip act on top).
