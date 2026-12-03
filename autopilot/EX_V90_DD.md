# EX_V90_DD: weights and exit keys on the v90 base (order 3 Dec 14:48Z items 2 and 4; exact, size-neutral, caps lots-scaled; target = lower whole-book max DD and worst week at income >= 97%)

v90 = TL3_EXS_SN1_AS84_F2 + TL3_EXS_SN1_LO + TL3_EXF_R61_NY_f2d16_c3_SN + TL3_EXS_SN1_NP: income +3974k / max DD 29.9k / worst week -21.4k / score 133.1 (L26 +947k, L13 +472k; episode-removed 125.7).

## A. NY PM weights (NP-BOND 4, NP-DOW 6; one book changed at a time; stream caps x f, stack profit cap 11,200 x lots / 10)

| set | form | L13 | L26 | income | % of v90 | max DD | worst week | score | held-out score / DD | WF | episode-removed | DD <= v90 at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NP | v90 as is | +472k | +947k | +3974k | 100.0% | 29.9k | -21.4k | 133.1 | 0 / 10 | 0% | 125.7 | no |
| B05 | BOND x0.5 (lots 2 / 1) | running | | | | | | | | | | |
| B075 | BOND x0.75 | running | | | | | | | | | | |
| B125 | BOND x1.25 | running | | | | | | | | | | |
| B15 | BOND x1.5 | running | | | | | | | | | | |
| D05 | DOW x0.5 | running | | | | | | | | | | |
| D075 | DOW x0.75 | running | | | | | | | | | | |
| D125 | DOW x1.25 | running | | | | | | | | | | |
| D15 | DOW x1.5 | running | | | | | | | | | | |

## B. Asia exit keys (v90 Asia keys: MX16 gb [arm 0.5, keep 0.85] + cut-at [15 min, 0.5]; MX02 cut-at [30, 0.5]; N0122 trail [0.5, 1.0] + cut-at [15, 0.5]; N0083 none)

| set | form | L13 | L26 | income | % of v90 | max DD | worst week | score | held-out score / DD | WF | episode-removed | DD <= v90 at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AS84_F2 | v90 as is | +472k | +947k | +3974k | 100.0% | 29.9k | -21.4k | 133.1 | 0 / 10 | 3% | 125.7 | no |
| nogb | MX16 x6 nogb | running | | | | | | | | | | |
| nocut | MX16 x6 nocut | running | | | | | | | | | | |
| bare | MX16 x6 bare | running | | | | | | | | | | |
| 75 | MX16 x6 gb30_75 | running | | | | | | | | | | |
| 75 | MX16 x6 gb50_75 | running | | | | | | | | | | |
| 67 | MX16 x6 gb50_67 | running | | | | | | | | | | |
| 85 | MX16 x6 gb75_85 | running | | | | | | | | | | |
| 75 | MX16 x6 cut15_75 | running | | | | | | | | | | |
| 50 | MX16 x6 cut30_50 | running | | | | | | | | | | |
| 25 | MX16 x6 cut15_25 | running | | | | | | | | | | |
| tr50 | MX16 x6 tr50 | running | | | | | | | | | | |
| nocut | MX02 x2 nocut | running | | | | | | | | | | |
| 50 | MX02 x2 cut15_50 | running | | | | | | | | | | |
| 75 | MX02 x2 cut30_75 | running | | | | | | | | | | |
| 75 | MX02 x2 gb50_75 | running | | | | | | | | | | |
| 50 | N0083 x8 cut15_50 | running | | | | | | | | | | |
| 50 | N0083 x8 cut30_50 | running | | | | | | | | | | |
| 75 | N0083 x8 gb50_75 | running | | | | | | | | | | |
| tr50 | N0083 x8 tr50 | running | | | | | | | | | | |
| nocut | N0122 x2 nocut | running | | | | | | | | | | |
| 50 | N0122 x2 cut30_50 | running | | | | | | | | | | |
| 75 | N0122 x2 gb50_75 | running | | | | | | | | | | |
