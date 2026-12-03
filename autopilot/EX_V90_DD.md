# EX_V90_DD: weights and exit keys on the v90 base (order 3 Dec 14:48Z items 2 and 4; exact, size-neutral, caps lots-scaled; target = lower whole-book max DD and worst week at income >= 97%)

v90 = TL3_EXS_SN1_AS84_F2 + TL3_EXS_SN1_LO + TL3_EXF_R61_NY_f2d16_c3_SN + TL3_EXS_SN1_NP: income +3974k / max DD 29.9k / worst week -21.4k / score 133.1 (L26 +947k, L13 +472k; episode-removed 125.7).

## A. NY PM weights (NP-BOND 4, NP-DOW 6; one book changed at a time; stream caps x f, stack profit cap 11,200 x lots / 10)

| set | form | L13 | L26 | income | % of v90 | max DD | worst week | score | held-out score / DD | WF | episode-removed | DD <= v90 at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NP | v90 as is | +472k | +947k | +3974k | 100.0% | 29.9k | -21.4k | 133.1 | 0 / 10 | 0% | 125.7 | no |
| NPW_B05 | BOND x0.5 (lots 2 / 1) | +435k | +914k | +3837k | 96.5% | 31.6k | -26.7k | 121.6 | 5 / 5 | 39% | 115.1 | no |
| NPW_B075 | BOND x0.75 | +468k | +947k | +3964k | 99.7% | 28.5k | -22.3k | 139.0 | 6 / 8 | 37% | 131.4 | YES |
| NPW_B125 | BOND x1.25 | +507k | +1006k | +4132k | 104.0% | 35.0k | -19.1k | 118.1 | 1 / 1 | 37% | 111.5 | no |
| NPW_B15 | BOND x1.5 | +516k | +991k | +4135k | 104.0% | 38.4k | -18.1k | 107.7 | 1 / 1 | 34% | 101.5 | no |
| NPW_D05 | DOW x0.5 | +463k | +937k | +3819k | 96.1% | 32.5k | -17.7k | 117.4 | 3 / 3 | 37% | 110.8 | no |
| NPW_D075 | DOW x0.75 | +474k | +947k | +3932k | 98.9% | 30.8k | -21.2k | 127.5 | 2 / 2 | 36% | 120.3 | no |
| NPW_D125 | DOW x1.25 | +483k | +966k | +4082k | 102.7% | 32.4k | -24.7k | 126.1 | 6 / 4 | 45% | 119.2 | no |
| NPW_D15 | DOW x1.5 | +493k | +990k | +4183k | 105.3% | 33.6k | -28.0k | 124.6 | 4 / 2 | 34% | 117.7 | no |

Nested (pick = lowest training DD at training income >= 97% of v90, read on the 2 other periods): test DD <= v90 in 5 / 10 splits, test income >= 97% in 6 / 10. Picks: BOND x0.5 (lots 2 / 1), BOND x0.75, BOND x0.5 (lots 2 / 1), BOND x0.75, BOND x0.5 (lots 2 / 1), BOND x0.75, DOW x0.5, BOND x0.5 (lots 2 / 1), v90 as is, v90 as is

## B. Asia exit keys (v90 Asia keys: MX16 gb [arm 0.5, keep 0.85] + cut-at [15 min, 0.5]; MX02 cut-at [30, 0.5]; N0122 trail [0.5, 1.0] + cut-at [15, 0.5]; N0083 none)

| set | form | L13 | L26 | income | % of v90 | max DD | worst week | score | held-out score / DD | WF | episode-removed | DD <= v90 at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AS84_F2 | v90 as is | +472k | +947k | +3974k | 100.0% | 29.9k | -21.4k | 133.1 | 0 / 10 | 3% | 125.7 | no |
| AS_K_m16_nogb | MX16 x6 nogb | +442k | +936k | +4035k | 101.5% | 43.0k | -21.4k | 93.9 | 5 / 6 | 45% | 88.6 | no |
| AS_K_m16_nocut | MX16 x6 nocut | +471k | +941k | +3974k | 100.0% | 30.3k | -21.4k | 131.0 | 4 / 6 | 19% | 123.7 | no |
| AS_K_m16_bare | MX16 x6 bare | +447k | +940k | +4038k | 101.6% | 41.6k | -21.4k | 97.1 | 4 / 5 | 42% | 91.8 | no |
| AS_K_m16_gb30_75 | MX16 x6 gb30_75 | +435k | +911k | +3856k | 97.0% | 28.5k | -21.4k | 135.3 | 3 / 8 | 45% | 127.6 | YES |
| AS_K_m16_gb50_75 | MX16 x6 gb50_75 | +469k | +948k | +3990k | 100.4% | 28.5k | -21.4k | 140.0 | 7 / 8 | 33% | 132.3 | YES |
| AS_K_m16_gb50_67 | MX16 x6 gb50_67 | +463k | +937k | +3970k | 99.9% | 28.6k | -21.4k | 138.7 | 6 / 8 | 30% | 131.0 | YES |
| AS_K_m16_gb75_85 | MX16 x6 gb75_85 | +481k | +937k | +4034k | 101.5% | 39.9k | -21.4k | 101.1 | 5 / 6 | 40% | 95.5 | no |
| AS_K_m16_cut15_75 | MX16 x6 cut15_75 | +468k | +936k | +3967k | 99.8% | 31.8k | -21.4k | 124.9 | 4 / 6 | 18% | 117.9 | no |
| AS_K_m16_cut30_50 | MX16 x6 cut30_50 | +474k | +928k | +3967k | 99.8% | 30.3k | -21.3k | 130.7 | 6 / 6 | 52% | 123.5 | no |
| AS_K_m16_cut15_25 | MX16 x6 cut15_25 | +457k | +917k | +3953k | 99.5% | 29.9k | -19.8k | 132.4 | 6 / 6 | 66% | 125.2 | no |
| AS_K_m16_tr50 | MX16 x6 tr50 | +472k | +947k | +3974k | 100.0% | 29.9k | -21.4k | 133.1 | 0 / 10 | 3% | 125.7 | no |
| AS_K_m02_nocut | MX02 x2 nocut | +475k | +954k | +3978k | 100.1% | 30.9k | -21.4k | 128.8 | 3 / 4 | 13% | 121.5 | no |
| AS_K_m02_cut15_50 | MX02 x2 cut15_50 | +473k | +953k | +3970k | 99.9% | 30.9k | -21.4k | 128.6 | 1 / 4 | 21% | 121.4 | no |
| AS_K_m02_cut30_75 | MX02 x2 cut30_75 | +475k | +954k | +3978k | 100.1% | 30.9k | -21.4k | 128.8 | 3 / 4 | 13% | 121.5 | no |
| AS_K_m02_gb50_75 | MX02 x2 gb50_75 | +467k | +943k | +3899k | 98.1% | 27.7k | -21.9k | 140.6 | 9 / 9 | 57% | 132.8 | YES |
| AS_K_n83_cut15_50 | N0083 x8 cut15_50 | +469k | +934k | +3950k | 99.4% | 29.9k | -21.4k | 132.3 | 1 / 10 | 21% | 124.8 | no |
| AS_K_n83_cut30_50 | N0083 x8 cut30_50 | +466k | +941k | +3950k | 99.4% | 31.8k | -24.5k | 124.3 | 0 / 6 | 12% | 117.3 | no |
| AS_K_n83_gb50_75 | N0083 x8 gb50_75 | +449k | +901k | +3766k | 94.7% | 37.9k | -22.9k | 99.5 | 0 / 0 | 22% | 93.7 | no |
| AS_K_n83_tr50 | N0083 x8 tr50 | +461k | +917k | +3899k | 98.1% | 31.1k | -21.4k | 125.5 | 2 / 6 | 27% | 118.4 | no |
| AS_K_n22_nocut | N0122 x2 nocut | +472k | +949k | +3978k | 100.1% | 29.9k | -21.4k | 133.2 | 7 / 10 | 7% | 125.8 | no |
| AS_K_n22_cut30_50 | N0122 x2 cut30_50 | +471k | +951k | +3973k | 100.0% | 29.9k | -21.4k | 133.1 | 4 / 10 | 15% | 125.6 | no |
| AS_K_n22_gb50_75 | N0122 x2 gb50_75 | +473k | +931k | +3951k | 99.4% | 32.6k | -21.4k | 121.0 | 1 / 6 | 28% | 114.2 | no |

Nested (pick = lowest training DD at training income >= 97% of v90, read on the 2 other periods): test DD <= v90 in 8 / 10 splits, test income >= 97% in 9 / 10. Picks: MX02 x2 gb50_75, MX16 x6 gb50_75, MX16 x6 gb50_75, MX02 x2 gb50_75, MX02 x2 gb50_75, MX16 x6 gb50_75, MX02 x2 gb50_75, MX02 x2 gb50_75, MX16 x6 cut15_25, MX02 x2 gb50_75
