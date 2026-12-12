# SIZER THRESHOLD BY SESSION (relay 1815Z: Asia 0.40, London 0.30, NY AM 0.30, NY PM 0.40): CHECK ON ALL 12 NY / NP BOOKS (EX-NYPM, 12 Dec 2026; legs lots vs ER20 bar A; session assigned by the book session of the legs: NY AM books = those whose entries sit in the NY AM window, NY PM books = NP session)

| book | session | live threshold | sizes (trades) | agreement at the session threshold | at 0.30 | at 0.40 |
|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 0.30 | {9: 386, 18: 188} | 99.1% | 99.1% | 84.7% |
| NY-OFI | NY AM | 0.30 | {5: 192, 9: 114} | 99.0% | 99.0% | 80.1% |
| NY-BOLL | NY AM | 0.30 | {3: 61, 6: 24} | 97.6% | 97.6% | 81.2% |
| konmc01 | NY AM | 0.30 | {3: 12, 6: 65, 12: 25} | 94.1% | 94.1% | 88.2% |
| NY-EMA | NY AM | 0.30 | {3: 102, 6: 11} | 98.2% | 98.2% | 91.2% |
| NY-FIB | NY AM | 0.30 | {2: 38, 3: 275, 6: 174} | 97.3% | 97.3% | 86.2% |
| konma04 | NY AM | 0.30 | {1: 53, 2: 174, 3: 55} | 94.0% | 94.0% | 87.9% |
| KO-NK2 | NY AM | 0.30 | {2: 76, 3: 38} | 99.1% | 99.1% | 83.3% |
| NP-DELTA | NY PM | 0.40 | {9: 288, 18: 55} | 99.4% | 80.8% | 99.4% |
| NP-DOW | NY PM | 0.40 | {5: 14, 9: 135, 18: 26} | 97.7% | 80.0% | 97.7% |
| NP-BOND | NY PM | 0.40 | {3: 1, 6: 90, 12: 24} | 100.0% | 89.6% | 100.0% |
| KO-NPA04 | NY PM | 0.40 | {3: 179, 6: 15} | 99.5% | 86.1% | 99.5% |

READ: with the live session thresholds every NY AM book with a ladder agrees at 0.30 and every NY PM book at 0.40 (see the first agreement column); KO-NPA04 (NY PM) and NP-BOND (NY PM) test the 0.40 rule on sizes 3 / 6 and 6 / 12; books with one or no clear ladder (konma04: 1 / 2 / 3 lots; NY-FIB 2 / 3 / 6; KO-NK2 2 / 3; NY-EMA 3 / 6) have plan sizes of 1-6 lots where rounding (round half up, minimum 1) and the other session sizers blur the two steps.