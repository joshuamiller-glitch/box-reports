# RULE_BY_BOOK_R_EXNYPM_v1: the trail rule book by book in R (EX-NYPM, 16 Dec 2026; JOB B of the 0130Z order; research only, no live change)

**Top line.** At 90 percent, gating by the trail rule does not pay in R in any session. Gate-everything with the primary rule loses 0.9 to 2.9 R per 100 entries pooled (interval [-2.94, -0.94]; NY AM, NY PM and London each wholly below zero; Asia [-3.46, +0.20]). The per-book walk-forward (gate only books where blocked R was lower over the trailing six months) is no better than no gating: primary rule pooled [-1.24, +0.03] R per 100, and for the uniform 1, 3, 5 and 15 minute trails the interval is wholly BELOW zero (the selection picks books that stop being worse). No walk-forward cell is above zero. Two books are clear in the last window: **NY-OFI** (blocked R -29.3 vs kept +23.5 per 100, gap interval -93 to -12; pooled -1.1 vs +14.9, interval -32 to +0.3) and **KO-FIB** (Asia, -34.9 vs +11.6, interval -76 to -17; pooled 6.7 vs 6.7: a recent regime, not a stable edge). In several books the rule blocks the BETTER entries (Asia AS-FADE last six months blocked +14.7 vs kept +1.1, interval +3 to +24; NY AM konma04 pooled +12.4 vs +4.4, interval +2 to +15; London kolnb09 pooled +16.0 vs +5.0, interval +4 to +18).

## Method
- Data: ENTRY_MODEL_TABLE_{NYAM,NYPM,ASIA,LONDON}_v2 (taken bare-engine entries 2024-07 to 2026-10; 15,351 entries; R = bare_R in multiples of the stop, engine bare result, no committee cuts, no slot effect). 'Last six months' = the tables' rec flag (2026-05..2026-10).
- Trails: stored readings with_trail_1/3/5/15 of the tables (Supertrend ATR 70 x 1.5, EX-GATE recipe). 30 and 60 minutes: my per-second build of the same trail on UTC-aligned bars (build_trail_side_more.py), reading NaN when the last finished bar ended more than 900 s before the signal minute (EX-GATE's v2 rule). Coverage = share of entries with a reading: 1 / 3 minute 100 percent, 5 minute 98.5, 15 minute 88.7, 30 minute 48.4, 60 minute 13.4 (EX-GATE: 45 / 19 on fades; mine on all books). Entries without a reading are counted as NOT blocked (as in FADES_SLOW_TRAIL).
- Blocked = side against the trail direction. 'Primary' = the rule as designed: 3-minute trail for non-fade books, 15-minute for fade books. R per 100 = 100 x mean R of the group. Interval = 90 percent normal interval of the gap (blocked - kept), per-entry standard errors.
- Walk-forward: each month from the 7th, trailing six months; gate a book only if blocked mean R < kept mean R with at least 10 blocked and 10 kept entries; score the next month; none = no gating, all = gate every book by the rule, WF = gate the selected books. R per 100 entries is the total R of the policy over the number of entries of the no-gating policy (blocked entries earn 0). 21 scored months (2025-01..2026-10; the tables start 2024-07 so six months of history are needed first), bootstrap of months 4,000 draws, 90 percent interval. The single-slot refill effect is NOT in these numbers (JOB 3 below).

## Table 1: primary rule by book (blocked vs kept, R per 100 entries)
GAP = blocked - kept; the 90 percent interval in brackets; a gap is clear only if the whole interval is on one side of zero (marked **).

| session | book | fade | window | entries | read | blocked n | blocked R | kept n | kept R | gap [90%] |
|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | KO-NK2 | no | last6m | 75 | 1.00 | 14 | +1.7 | 61 | +2.2 | -0.5 [-21, +20] |
| NY AM | KO-NK2 | no | pooled | 432 | 1.00 | 81 | +3.2 | 351 | +5.2 | -2.0 [-9, +5] |
| NY AM | NY-BOLL | yes | last6m | 97 | 0.87 | 21 | +8.6 | 76 | +9.0 | -0.5 [-16, +15] |
| NY AM | NY-BOLL | yes | pooled | 240 | 0.87 | 49 | +13.1 | 191 | +7.9 | +5.3 [-5, +16] |
| NY AM | NY-EMA | no | last6m | 105 | 1.00 | 16 | +22.2 | 89 | +4.2 | +18.0 [-3, +39] |
| NY AM | NY-EMA | no | pooled | 229 | 1.00 | 29 | +0.5 | 200 | +5.0 | -4.5 [-22, +13] |
| NY AM | NY-FIB | yes | last6m | 163 | 0.81 | 50 | +10.1 | 113 | +14.7 | -4.6 [-24, +15] |
| NY AM | NY-FIB | yes | pooled | 852 | 0.82 | 283 | +10.5 | 569 | +9.8 | +0.6 [-7, +9] |
| NY AM | NY-NODE | yes | last6m | 76 | 0.80 | 30 | -8.9 | 46 | +23.3 | -32.2 [-79, +14] |
| NY AM | NY-NODE | yes | pooled | 457 | 0.80 | 171 | +13.3 | 286 | +16.7 | -3.5 [-21, +14] |
| NY AM | NY-OFI | no | last6m | 93 | 1.00 | 41 | -29.3 | 52 | +23.5 | **-52.7 [-93, -12]** |
| NY AM | NY-OFI | no | pooled | 557 | 1.00 | 237 | -1.1 | 320 | +14.9 | -16.0 [-32, +0] |
| NY AM | konma04 | no | last6m | 201 | 1.00 | 60 | +7.1 | 141 | +1.4 | +5.6 [-9, +21] |
| NY AM | konma04 | no | pooled | 1064 | 1.00 | 259 | +12.4 | 805 | +4.4 | **+8.1 [+2, +15]** |
| NY AM | konmc01 | no | last6m | 71 | 1.00 | 32 | +7.0 | 39 | +2.0 | +5.1 [-15, +25] |
| NY AM | konmc01 | no | pooled | 415 | 1.00 | 196 | +11.0 | 219 | +10.4 | +0.6 [-6, +8] |
| NY PM | KO-NPA04 | no | last6m | 139 | 1.00 | 64 | +18.2 | 75 | +14.9 | +3.3 [-17, +24] |
| NY PM | KO-NPA04 | no | pooled | 778 | 1.00 | 281 | +5.3 | 497 | +12.7 | -7.3 [-16, +1] |
| NY PM | NP-BOND | no | last6m | 52 | 1.00 | 30 | +3.2 | 22 | +20.1 | -16.9 [-49, +15] |
| NY PM | NP-BOND | no | pooled | 336 | 1.00 | 181 | +1.6 | 155 | +5.2 | -3.5 [-15, +8] |
| NY PM | NP-DELTA | yes | last6m | 172 | 1.00 | 87 | +5.2 | 85 | +7.1 | -1.9 [-20, +16] |
| NY PM | NP-DELTA | yes | pooled | 891 | 1.00 | 461 | +1.2 | 430 | -4.2 | +5.4 [-2, +13] |
| NY PM | NP-DOW | no | last6m | 92 | 1.00 | 64 | +7.2 | 28 | +3.5 | +3.7 [-26, +33] |
| NY PM | NP-DOW | no | pooled | 607 | 1.00 | 413 | +14.5 | 194 | +5.8 | +8.7 [-3, +20] |
| Asia | AS-FADE | yes | last6m | 494 | 0.95 | 242 | +14.7 | 252 | +1.1 | **+13.6 [+3, +24]** |
| Asia | AS-FADE | yes | pooled | 1677 | 0.94 | 819 | +2.4 | 858 | +4.9 | -2.5 [-8, +3] |
| Asia | AS-PNF | yes | last6m | 206 | 0.96 | 85 | +18.8 | 121 | -1.6 | +20.4 [-18, +59] |
| Asia | AS-PNF | yes | pooled | 837 | 0.96 | 324 | -1.9 | 513 | +7.8 | -9.6 [-24, +5] |
| Asia | AS-RSI | yes | last6m | 98 | 0.90 | 12 | +28.7 | 86 | +11.1 | +17.6 [-17, +52] |
| Asia | AS-RSI | yes | pooled | 419 | 0.92 | 65 | +4.3 | 354 | +6.8 | -2.6 [-15, +10] |
| Asia | KO-FADE | yes | last6m | 77 | 0.95 | 18 | +28.8 | 59 | +17.2 | +11.6 [-31, +54] |
| Asia | KO-FADE | yes | pooled | 318 | 0.93 | 100 | +16.5 | 218 | +16.3 | +0.3 [-15, +15] |
| Asia | KO-FIB | yes | last6m | 228 | 0.92 | 80 | -34.9 | 148 | +11.6 | **-46.4 [-76, -17]** |
| Asia | KO-FIB | yes | pooled | 1005 | 0.92 | 354 | +6.7 | 651 | +6.7 | +0.0 [-14, +14] |
| Asia | KO-RVWB | yes | last6m | 282 | 0.93 | 72 | +11.2 | 210 | +4.2 | +7.0 [-9, +23] |
| Asia | KO-RVWB | yes | pooled | 1077 | 0.92 | 262 | +7.5 | 815 | +6.4 | +1.2 [-6, +8] |
| Asia | KO-V3B16 | no | last6m | 61 | 1.00 | 11 | -0.7 | 50 | +15.7 | -16.3 [-54, +21] |
| Asia | KO-V3B16 | no | pooled | 358 | 1.00 | 48 | -1.6 | 310 | +7.5 | -9.1 [-22, +4] |
| London | LO-BOND | no | last6m | 289 | 1.00 | 119 | +3.8 | 170 | +2.9 | +0.9 [-6, +8] |
| London | LO-BOND | no | pooled | 1299 | 1.00 | 621 | +1.4 | 678 | +0.4 | +1.0 [-2, +4] |
| London | LO-CRUDE | no | last6m | 174 | 1.00 | 40 | +3.8 | 134 | +8.6 | -4.8 [-15, +5] |
| London | LO-CRUDE | no | pooled | 780 | 1.00 | 318 | +0.4 | 462 | +4.2 | -3.7 [-8, +0] |
| London | kolnb09 | no | last6m | 131 | 1.00 | 42 | +17.0 | 89 | +0.6 | +16.4 [-1, +34] |
| London | kolnb09 | no | pooled | 721 | 1.00 | 218 | +16.0 | 503 | +5.0 | **+10.9 [+4, +18]** |

## Table 2: the same gap (blocked R minus kept R per 100) for every trail, last six months | pooled; `**` = interval clear of zero

| session | book | 1 min | 3 min | 5 min | 15 min | 30 min | 60 min |
|---|---|---|---|---|---|---|---|
| NY AM | KO-NK2 | -9 / +4 | -1 / -2 | +4 / +1 | +25** / +2 | -2 / -4 | +3 / +7 |
| NY AM | NY-BOLL | +20 / -1 | -24 / -11 | +38** / +9 | -0 / +5 | -10 / +2 | +43** / +18 |
| NY AM | NY-EMA | +9 / +2 | +18 / -4 | +17 / +13 | -2 / +1 | +10 / +3 | -18 / +1 |
| NY AM | NY-FIB | +17 / +6 | -12 / -9 | +1 / +4 | -5 / +1 | -11 / +2 | -67** / -24 |
| NY AM | NY-NODE | -58** / -22 | -71** / -10 | -56** / -3 | -32 / -3 | -7 / +0 | -111 / -8 |
| NY AM | NY-OFI | -15 / -9 | -53** / -16 | -66** / -8 | -26 / +1 | -38 / -21** | -100 / -19 |
| NY AM | konma04 | +21** / -1 | +6 / +8** | -24** / -2 | +6 / -1 | -5 / -1 | +7 / -15 |
| NY AM | konmc01 | +5 / +8** | +5 / +1 | -15 / -1 | -12 / +0 | -4 / -5 |  / -36 |
| NY PM | KO-NPA04 | -17 / -24 | +3 / -7 | +21 / +2 | -2 / +4 | -7 / +8 | +27 / +5 |
| NY PM | NP-BOND | -39** / +1 | -17 / -4 | -14 / -3 | +14 / +12** | +27 / +16** | +74** / +29** |
| NY PM | NP-DELTA | -4 / +7** | +17 / +6 | +25** / +4 | -2 / +5 | -2 / +8 | +10 / +1 |
| NY PM | NP-DOW | +2 / -0 | +4 / +9 | +28 / +16** | -22 / -5 | -7 / -4 | +1 / +16 |
| Asia | AS-FADE | +5 / -11** | +15** / -2 | +4 / -4 | +14** / -2 | -8 / -7** | +7 / -7 |
| Asia | AS-PNF | -20 / -13 | +101** / +24 | +9 / -4 | +20 / -10 | -5 / -11 | -17 / -4 |
| Asia | AS-RSI | -62** / -9 | -28 / -19** | +4 / -0 | +18 / -3 | +56** / +0 | -42** / -2 |
| Asia | KO-FADE | -4 / +11 | +12 / +7 | -72** / -15 | +12 / +0 | +17 / -14 | -7 / +5 |
| Asia | KO-FIB | -7 / +8 | +49 / -22** | -47** / -11 | -46** / +0 | -0 / +8 | -24 / +16 |
| Asia | KO-RVWB | +3 / +8 | -1 / +5 | -3 / -3 | +7 / +1 | +3 / -2 | -10 / +3 |
| Asia | KO-V3B16 | +19 / +1 | -16 / -9 | -71** / -1 | +34** / -5 | +27 / -6 | -66 / -24 |
| London | LO-BOND | +7 / -1 | +1 / +1 | +2 / -3 | -2 / -2 | +5 / -0 | +2 / -3 |
| London | LO-CRUDE | +6 / -3 | -5 / -4 | +3 / -4** | +12** / -1 | +9** / +1 | +15** / -5 |
| London | kolnb09 | +42** / +9 | +16 / +11** | +13 / +6 | +29** / -6 | +33** / +5 | +5 / -20 |

Coverage of the 30 and 60 minute readings per book (pooled) is in rule_by_book_table.csv (column cov); 60 minute reads on 13 percent of entries, so its gaps rest on few entries (blocked n often under 30).

## Table 3: walk-forward, R per 100 entries of each policy (21 months, bootstrap of months, 90 percent interval of the difference)

| trail | session | entries | no gating | gate everything | per-book WF | WF blocks per 100 | WF - none [90%] | WF - all [90%] | all - none [90%] |
|---|---|---|---|---|---|---|---|---|---|
| primary | NY AM | 3453 | +7.97 | +5.71 | +6.84 | 15.7 | [-2.23, -0.07] | [+0.01, +2.26] | [-4.06, -0.47] |
| primary | NY PM | 2039 | +6.02 | +3.30 | +4.12 | 27.8 | [-3.52, -0.24] | [-0.72, +2.33] | [-4.96, -0.35] |
| primary | Asia | 4741 | +6.27 | +4.65 | +6.54 | 19.4 | [-0.84, +1.40] | [+0.84, +2.92] | [-3.46, +0.20] |
| primary | London | 2321 | +3.42 | +1.72 | +2.95 | 11.9 | [-1.06, +0.11] | [+0.32, +2.18] | [-2.58, -0.77] |
| primary | ALL | 12554 | +6.17 | +4.18 | +5.56 | 18.4 | [-1.24, +0.03] | [+0.76, +1.97] | [-2.94, -0.94] |
| 3 min | NY AM | 3453 | +7.97 | +6.24 | +7.08 | 13.3 | [-2.48, +0.54] | [-0.18, +1.87] | [-3.63, -0.01] |
| 3 min | NY PM | 2039 | +6.02 | +2.81 | +4.94 | 26.4 | [-2.96, +0.79] | [+0.67, +3.66] | [-5.58, -0.91] |
| 3 min | Asia | 4741 | +6.27 | +5.51 | +5.26 | 9.1 | [-1.96, -0.02] | [-0.89, +0.41] | [-2.03, +0.57] |
| 3 min | London | 2321 | +3.42 | +1.72 | +2.95 | 11.9 | [-1.07, +0.14] | [+0.33, +2.14] | [-2.51, -0.72] |
| 3 min | ALL | 12554 | +6.17 | +4.57 | +5.28 | 13.6 | [-1.40, -0.32] | [+0.20, +1.23] | [-2.36, -0.73] |
| 15 min | NY AM | 3453 | +7.97 | +5.55 | +6.85 | 20.1 | [-2.53, +0.30] | [+0.21, +2.44] | [-4.22, -0.55] |
| 15 min | NY PM | 2039 | +6.02 | +2.22 | +3.11 | 22.4 | [-4.15, -1.66] | [-1.10, +3.06] | [-6.14, -1.38] |
| 15 min | Asia | 4741 | +6.27 | +4.59 | +6.60 | 19.2 | [-0.75, +1.44] | [+0.99, +3.00] | [-3.48, +0.09] |
| 15 min | London | 2321 | +3.42 | +2.97 | +3.51 | 21.0 | [-0.70, +0.85] | [+0.02, +1.08] | [-1.40, +0.55] |
| 15 min | ALL | 12554 | +6.17 | +4.17 | +5.53 | 20.3 | [-1.22, -0.07] | [+0.59, +2.16] | [-3.17, -0.81] |
| 5 min | NY AM | 3453 | +7.97 | +5.41 | +6.58 | 13.4 | [-2.81, -0.03] | [-0.10, +2.52] | [-4.59, -0.59] |
| 5 min | NY PM | 2039 | +6.02 | +1.00 | +5.00 | 25.3 | [-2.62, +0.63] | [+1.60, +6.52] | [-8.07, -2.04] |
| 5 min | Asia | 4741 | +6.27 | +6.14 | +6.31 | 13.7 | [-0.80, +0.92] | [-0.52, +0.94] | [-1.29, +1.05] |
| 5 min | London | 2321 | +3.42 | +2.35 | +3.41 | 27.7 | [-0.84, +0.74] | [+0.21, +1.88] | [-2.47, +0.18] |
| 5 min | ALL | 12554 | +6.17 | +4.40 | +5.64 | 18.1 | [-1.06, -0.02] | [+0.72, +1.73] | [-2.53, -0.99] |
| 1 min | NY AM | 3453 | +7.97 | +6.80 | +6.89 | 9.3 | [-2.08, -0.17] | [-0.55, +0.67] | [-2.33, +0.03] |
| 1 min | NY PM | 2039 | +6.02 | +3.45 | +3.46 | 16.9 | [-4.57, -0.74] | [-1.44, +1.53] | [-5.49, +0.31] |
| 1 min | Asia | 4741 | +6.27 | +4.83 | +6.24 | 8.5 | [-1.01, +0.90] | [+0.64, +2.29] | [-2.56, -0.32] |
| 1 min | London | 2321 | +3.42 | +2.68 | +3.08 | 21.3 | [-0.96, +0.28] | [-0.31, +1.10] | [-1.74, +0.31] |
| 1 min | ALL | 12554 | +6.17 | +4.75 | +5.38 | 12.4 | [-1.29, -0.28] | [+0.17, +1.09] | [-2.16, -0.67] |
| 30 min | NY AM | 3453 | +7.97 | +6.76 | +7.38 | 14.6 | [-1.47, +0.22] | [-0.67, +1.94] | [-2.97, +0.49] |
| 30 min | NY PM | 2039 | +6.02 | +2.50 | +4.53 | 10.1 | [-2.57, -0.50] | [+0.38, +3.70] | [-5.47, -1.48] |
| 30 min | Asia | 4741 | +6.27 | +6.12 | +6.01 | 10.8 | [-1.10, +0.59] | [-1.21, +0.94] | [-1.49, +1.42] |
| 30 min | London | 2321 | +3.42 | +2.61 | +3.22 | 9.2 | [-0.70, +0.30] | [+0.01, +1.18] | [-1.51, -0.07] |
| 30 min | ALL | 12554 | +6.17 | +5.06 | +5.63 | 11.4 | [-0.99, -0.08] | [-0.08, +1.20] | [-1.97, -0.23] |
| 60 min | NY AM | 3453 | +7.97 | +7.94 | +7.89 | 0.2 | [-0.15, -0.01] | [-0.41, +0.37] | [-0.45, +0.34] |
| 60 min | NY PM | 2039 | +6.02 | +4.86 | +5.67 | 3.0 | [-0.99, +0.31] | [-0.55, +2.02] | [-2.60, +0.30] |
| 60 min | Asia | 4741 | +6.27 | +5.77 | +6.05 | 2.9 | [-0.71, +0.24] | [-0.42, +1.06] | [-1.43, +0.41] |
| 60 min | London | 2321 | +3.42 | +3.55 | +3.43 | 3.9 | [-0.33, +0.32] | [-0.44, +0.23] | [-0.34, +0.56] |
| 60 min | ALL | 12554 | +6.17 | +5.81 | +6.01 | 2.4 | [-0.39, +0.07] | [-0.18, +0.60] | [-0.85, +0.11] |

Per book (primary rule, walk-forward; months gated of 21 and the R per 100 gain of WF and of gate-everything over no gating):

| session | book | scored entries | months gated | none | WF | gate all | WF gain | all gain |
|---|---|---|---|---|---|---|---|---|
| NY AM | KO-NK2 | 341 | 11 / 21 | +5.4 | +3.7 | +4.2 | -1.6 | -1.1 |
| NY AM | NY-BOLL | 229 | 0 / 10 | +9.8 | +9.8 | +7.0 | +0.0 | -2.8 |
| NY AM | NY-EMA | 217 | 5 / 10 | +5.5 | +4.8 | +5.5 | -0.7 | -0.1 |
| NY AM | NY-FIB | 679 | 13 / 21 | +10.8 | +9.4 | +8.3 | -1.5 | -2.5 |
| NY AM | NY-NODE | 347 | 13 / 21 | +12.2 | +14.0 | +11.2 | +1.7 | -1.0 |
| NY AM | NY-OFI | 432 | 13 / 21 | +3.6 | +3.7 | +3.7 | +0.1 | +0.1 |
| NY AM | konma04 | 857 | 7 / 21 | +6.2 | +4.8 | +2.8 | -1.4 | -3.4 |
| NY AM | konmc01 | 328 | 10 / 21 | +12.4 | +7.4 | +6.8 | -5.0 | -5.6 |
| NY PM | KO-NPA04 | 605 | 17 / 21 | +10.3 | +8.6 | +8.3 | -1.7 | -2.0 |
| NY PM | NP-BOND | 262 | 16 / 21 | +3.4 | +2.7 | +3.7 | -0.7 | +0.3 |
| NY PM | NP-DELTA | 704 | 8 / 21 | -0.9 | -2.4 | -0.7 | -1.5 | +0.2 |
| NY PM | NP-DOW | 468 | 10 / 21 | +12.4 | +8.9 | +2.7 | -3.5 | -9.7 |
| Asia | AS-FADE | 1449 | 16 / 21 | +5.4 | +5.8 | +3.2 | +0.4 | -2.2 |
| Asia | AS-PNF | 690 | 20 / 21 | +2.5 | +3.2 | +3.7 | +0.7 | +1.2 |
| Asia | AS-RSI | 349 | 10 / 21 | +7.4 | +6.2 | +6.2 | -1.2 | -1.2 |
| Asia | KO-FADE | 265 | 13 / 21 | +19.2 | +17.4 | +13.1 | -1.8 | -6.1 |
| Asia | KO-FIB | 811 | 5 / 21 | +6.3 | +7.0 | +4.2 | +0.7 | -2.1 |
| Asia | KO-RVWB | 897 | 12 / 21 | +5.5 | +6.2 | +3.8 | +0.6 | -1.7 |
| Asia | KO-V3B16 | 280 | 11 / 21 | +8.6 | +8.2 | +8.8 | -0.4 | +0.2 |
| London | LO-BOND | 1081 | 4 / 21 | +1.2 | +1.1 | +0.2 | -0.1 | -1.0 |
| London | LO-CRUDE | 645 | 14 / 21 | +2.6 | +1.6 | +2.8 | -1.0 | +0.3 |
| London | kolnb09 | 595 | 4 / 21 | +8.4 | +7.8 | +3.3 | -0.6 | -5.1 |

## The lists (as of the 2026-10 data end)
**Books the rule should gate today: NY-OFI only, and only as a one-book rule.** Evidence: last six months blocked -29.3 vs kept +23.5 R per 100 (n 41 vs 52; gap interval -93 to -12); pooled 2024-07..2026-10 -1.1 vs +14.9 (237 vs 320; interval -32 to +0.3). Honest limit: the book-level walk-forward gain is +0.08 R per 100 of NY-OFI entries (the gap was small before 2026): the case is the recent half year, not 21 stable months. NY-OFI has no target, so a blocked entry is a full-stop-or-time-exit trade (full stop 0.68 vs 0.58).
**Watch, do not gate yet: KO-FIB (Asia).** Last six months -34.9 vs +11.6 (80 vs 148; interval -76 to -17), pooled 6.7 vs 6.7 (354 vs 651): the gap appears only in the last window; per-book WF gate was on in 5 of 21 months and gained +0.7. Re-test at the 2026-11 data end.
**Leave alone (no book clears zero at 90 percent in the last window or pooled in the direction of 'blocked worse'):** NY AM KO-NK2, NY-BOLL, NY-EMA, NY-FIB, NY-NODE (last six months -8.9 vs +23.3 but interval -79 to +14; pooled 13.3 vs 16.7), konma04, konmc01; NY PM KO-NPA04, NP-BOND, NP-DELTA, NP-DOW; Asia AS-FADE (blocked +14.7 vs kept +1.1: the rule would BLOCK the better entries), AS-PNF, AS-RSI, KO-FADE, KO-RVWB, KO-V3B16; London LO-BOND, LO-CRUDE, kolnb09 (blocked +17.0 vs kept +0.7). In London, Asia fades and NY-EMA/konma04 the blocked entries are the BETTER ones in the last window; gating them costs R.
**Pooled reading:** gate-everything is below no gating for the primary, 1, 3, 5, 15 and 30 minute rules ('ALL' intervals wholly under zero; 60 minute [-0.85, +0.11] has 2 blocks per 100 entries). Per-book walk-forward is not above no gating in any cell (all 'WF - none' upper bounds are at most +1.44, Asia 15 minute [-0.75, +1.44]); for NY PM the 15-minute WF is wholly below. Slow trails (30, 60 minutes) read on 48 / 13 percent of entries and do not separate from zero.

## JOB 3 (slot effect of the gated engine): status
Gate-OFF identity test passed: set TLG_NP_H_OFF month 202609 reproduces the original TL3_V157BARE_NP_H trades (104 / 104; book, entry_ns, side, lots, entry_px, exit_ns, exit_px, exit_name, gross all equal), with the signal log on (11,110 signal rows). The gated six-month runs are queued on serverC; the extra entries taken because the slot was free and their R go into RULE_GATING_SLOT_EFFECT_EXNYPM_v2.md and then into this table as a v2 of this page (new name; this page is not edited after posting).

Files: serverC /tmp/rb/wb/rule_by_book*.py, rule_by_book_table.csv (every trail, window), rule_by_book_wf.csv, rule_wf_<trail>.csv (month rows), rule_by_book_wf_perbook.csv; trail sides: /mnt/l2/l2vast/_exnypm_box1/gate_code/trail_side_more.npz.
