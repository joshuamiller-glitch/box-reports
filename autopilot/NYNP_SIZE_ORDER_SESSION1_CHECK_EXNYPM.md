# SIZE ORDER: WHAT THE FIRST NY / NP SESSIONS SHOW (EX-NYPM, 12 Dec 2026)
Exact order = plan -> cap -> ER half of the capped size (round half up, min 1). Relay order = plan -> ER half -> cap. HIGH at ER >= 0.30 (NY AM) or 0.40 (NY PM). The order is told apart ONLY by a LOW entry (ER below the threshold) on a book where the table differs; a HIGH entry gives the same lots in both.

| book | session | cap | HIGH lots (both orders) | LOW lots EXACT | LOW lots RELAY | tells the order apart? | ER state needed |
|---|---|---|---|---|---|---|---|
| NY-NODE | AM | 5 | 5 | 3 | 5 | YES | ER < 0.30: 3 = exact, 5 = relay |
| NY-OFI | AM | 8 | 8 | 4 | 5 | YES | ER < 0.30: 4 exact, 5 relay |
| NY-BOLL | AM | 4 | 4 | 2 | 3 | YES | ER < 0.30: 2 exact, 3 relay |
| NY-FIB | AM | 4 | 4 | 2 | 3 | YES | ER < 0.30: 2 exact, 3 relay |
| konmc01 | AM | 4 | 4 | 2 | 4 | YES | ER < 0.30: 2 exact, 4 relay |
| NP-DELTA | PM | 8 | 8 | 4 | 8 | YES | ER < 0.40: 4 exact, 8 relay |
| NP-DOW | PM | 6 | 6 | 3 | 6 | YES | ER < 0.40: 3 exact, 6 relay |
| NP-BOND | PM | 4 | 4 | 2 | 4 | YES | ER < 0.40: 2 exact, 4 relay |
| NY-EMA | AM | 6 | 6 | 3 | 3 | CANNOT TELL THE ORDER | same lots both ways |
| konma04 | AM | 8 (plan 3) | 3 | 2 | 2 | CANNOT TELL | same |
| KO-NK2 | AM | 4 (plan 3) | 3 | 2 | 2 | CANNOT TELL | same |
| KO-NPA04 | PM | 20 (plan 6) | 6 | 3 | 3 | CANNOT TELL | same (cap never binds) |

How often a session shows it (ER-LOW entries are about 72% of NY / NP entries on the tape): NODE alone makes 5.0 entries a day on average, 2 in 3 of them LOW, so the first NY AM session should show several decisive NODE lines. A session with one or two LOW entries on NODE, OFI, DELTA, DOW, BOND, BOLL, FIB or konmc01 settles it. A HIGH-only session settles nothing. Check on the SIZE line: ER value, plan_lots, cap_lots, cap_bound, lots after the ER step.


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
