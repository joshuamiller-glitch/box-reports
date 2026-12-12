# PRE-HALF CUT-HALF: PATH vs EXACT, ALL BOOKS (EX-NYPM skeleton, 12 Dec 2026; to be filled as EX-GATE's exact rows land ~19:30Z)
Path = my cap-lot replay on the observed legs, HIGH-size entries, 32 weeks (path (tape), NOT exact); cell names: cut<seconds>_q = cut half at that many seconds if the trade has never been up and is down a quarter of its stop; _t = a third. Exact column = EX-GATE exact cell, 32-week delta income (the exact cell uses its own T parameter: C30 T25 = 30 s, quarter; compare _q rows). PENDING = the exact row has not landed. 'all five' = the five books' sum (DOW + DELTA only for the exact C30 rows).

| cell | book | path 32 wk | exact 32 wk | exact history (124 wk) / last 13 wk | sign match | path / exact size |
|---|---|---|---|---|---|---|
| cut30_q | NY-NODE | -8,948 | PENDING | PENDING | | |
| cut30_q | NP-DELTA | +1,580 | -14,540 | history -32,680; 13 wk -7,505 (C30 T25) | FILL | FILL |
| cut30_q | NP-BOND | +0 | PENDING | PENDING | | |
| cut30_q | NP-DOW | +7,088 | +1,990 | history +1,385; 13 wk -2,695 (exact cell C30 T25) | FILL | FILL |
| cut30_q | konmc01 | +0 | PENDING | PENDING | | |
| cut30_q | all five | -280 | -12,550 (DOW + DELTA only) | history -31,295; 13 wk -10,200 | FILL | FILL |
| cut30_t | NY-NODE | -2,752 | PENDING | PENDING | | |
| cut30_t | NP-DELTA | +0 | PENDING | PENDING | | |
| cut30_t | NP-BOND | +0 | PENDING | PENDING | | |
| cut30_t | NP-DOW | +5,745 | PENDING | PENDING | | |
| cut30_t | konmc01 | +0 | PENDING | PENDING | | |
| cut30_t | all five | +2,992 | PENDING | PENDING | | |
| cut60_q | NY-NODE | -12,840 | -12,850 | NODE C60 T25 file: history -42,085; 13 wk -7,915 | FILL | FILL |
| cut60_q | NP-DELTA | +3,780 | PENDING | PENDING | | |
| cut60_q | NP-BOND | -3,985 | PENDING | PENDING | | |
| cut60_q | NP-DOW | +5,858 | PENDING | PENDING | | |
| cut60_q | konmc01 | +0 | PENDING | PENDING | | |
| cut60_q | all five | -7,188 | PENDING | PENDING | | |
| cut60_t | NY-NODE | -9,712 | -9,680 | history -37,490; 13 wk -7,915 | FILL | FILL |
| cut60_t | NP-DELTA | -520 | PENDING | PENDING | | |
| cut60_t | NP-BOND | +0 | PENDING | PENDING | | |
| cut60_t | NP-DOW | +4,560 | PENDING | PENDING | | |
| cut60_t | konmc01 | +0 | PENDING | PENDING | | |
| cut60_t | all five | -5,672 | PENDING | PENDING | | |
| cut120_q | NY-NODE | -22,042 | PENDING | PENDING | | |
| cut120_q | NP-DELTA | +4,140 | PENDING | PENDING | | |
| cut120_q | NP-BOND | -4,015 | PENDING | PENDING | | |
| cut120_q | NP-DOW | +2,782 | PENDING | PENDING | | |
| cut120_q | konmc01 | +0 | PENDING | PENDING | | |
| cut120_q | all five | -19,135 | PENDING | PENDING | | |
| cut120_t | NY-NODE | -16,178 | PENDING | PENDING | | |
| cut120_t | NP-DELTA | +2,680 | PENDING | PENDING | | |
| cut120_t | NP-BOND | +0 | PENDING | PENDING | | |
| cut120_t | NP-DOW | -638 | PENDING | PENDING | | |
| cut120_t | konmc01 | +0 | PENDING | PENDING | | |
| cut120_t | all five | -14,135 | PENDING | PENDING | | |

Filled so far: NODE C60 q / t (path -12,840 / -9,712 vs exact -12,850 / -9,680: sign and size match); DOW C30 (sign match, path about 3x too big); DELTA C30 (path +1,580 vs exact -14,540: sign miss); all-five C30 (path -280 vs exact -12,550 on DOW + DELTA).
Fill rule when a row lands: sign match = same sign on the 32-week delta; size = path / exact. Use the table to update PATH_vs_EXACT_TRACK_RECORD_EXNYPM.md: any cell with sign miss or size ratio outside 0.5-2 = path cannot be trusted for that book / window.
Step-in cells (step60, step120) have no exact counterpart yet: path -86k / -97k, keep OFF.
