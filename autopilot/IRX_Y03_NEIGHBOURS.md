# IRX_Y03_NEIGHBOURS (IRX_, 30 Nov 2026; research only; order 0007Z item 3)

Label for every number below: **TICK-TAPE** (IR2 convention: order at stamped signal second + 1 s + 150 ms, trade-through targets, 1 lot $4.84 shown x2 = 2 lots, 42 months 2023-04..2026-10), IN-SAMPLE, NOT drawdown-aware (the tape sim reports net and trades only). The causal EXACT rows for the cells flagged below are queued at class -4 as TL3_DX_<S>_IRX_Y7001..Y7015_A and will be read by the watcher (autopilot/IRX_FACTORY2_RESULTS.md); the exact numbers decide, not these.

Trigger everywhere: Keltner WALK native (clk 10 min -> EMA length L = round(600 s / median seconds-per-bar of the first 2,000 bars), width = k x population sd of close changes x sqrt(L), N = 2 consecutive closes outside, WITH), bracket as stated, stop 120 unless noted. Rows: the run-merged six-segment volume rows that exist (vol_350, vol_500, vol_750, vol_1100, vol_1700, vol_2600). **N = 600 and N = 900 rows do not exist in bars_c, so the 600-900 band is covered by the existing rows 500 / 750 / 1100 only; if the relay wants vol_600 / vol_900 built, say so (a new row is a relay build).**

## 1. ASIA, WITH, stop 120: tape net 2 lots ($) by row x Keltner width k x target (about 600 trades per cell)
| row | k | T6 | T8 | T10 | T12 |
|---|---|---|---|---|---|
| vol_350 | 0.70 | -118,293 | -118,619 | -103,806 | -126,706 |
| vol_350 | 0.85 | -77,260 | -50,075 | -37,319 | -77,086 |
| vol_350 | 1.00 | 9,741 | 774 | -1,481 | -3,008 |
| vol_350 | 1.20 | 2,851 | -4,230 | 979 | 8,378 |
| vol_350 | 1.40 | -6,136 | -9,666 | -7,947 | -3,857 |
| vol_500 | 0.70 | 20,192 | 11,678 | 23,952 | 27,863 |
| vol_500 | 0.85 | 33,853 | 31,866 | 32,116 | 51,149 |
| vol_500 | 1.00 | -4,775 | 9,812 | 15,999 | 625 |
| vol_500 | 1.20 | 24,421 | 26,020 | 36,939 | 41,848 |
| vol_500 | 1.40 | 6,711 | 13,551 | 21,121 | 25,101 |
| vol_750 | 0.70 | -617 | -1,877 | -9,977 | -19,285 |
| vol_750 | 0.85 | 8,445 | 31,062 | 49,070 | 51,096 |
| **vol_750** | **1.00 (Y03 / Y13)** | 33,724 | **46,674 (Y13)** | **58,483 (Y03)** | 78,522 |
| vol_750 | 1.20 | 21,173 | 28,603 | 39,152 | 50,782 |
| vol_750 | 1.40 | 8,621 | 15,491 | 11,910 | 17,670 |
| vol_1100 | 0.70 | 26,728 | 25,463 | 34,309 | 34,244 |
| vol_1100 | 0.85 | -29,398 | -30,170 | -34,690 | -14,503 |
| vol_1100 | 1.00 | -18,415 | -7,566 | -14,256 | -2,007 |
| vol_1100 | 1.20 | 8,409 | 12,049 | 11,978 | 16,458 |
| vol_1100 | 1.40 | 11,601 | 18,351 | 17,361 | 19,551 |

Reading: **Y03 sits on a ridge, not a spike, in the vol_750 row** (k 0.85-1.20 and T 8-12 all positive, $28k-$78k), but the plateau is NOT smooth across rows: vol_350 is negative at small k, vol_500 is positive at almost every cell, vol_1100 flips sign between k values (0.85-1.00 negative, 0.70 and 1.20-1.40 positive). The edge is a feature of the Keltner walk on mid-size volume bars in the Asia session, but the exact cell is row-specific. At T12 the tape is higher than at T10/T8 (more of the net comes from fewer, larger targets); the exact engine (Y03 at 10, Y13 at 8) is the DD-first read.

## 2. NY AM (09:30-12:00 ET) and NY PM (12:00-16:00 ET): the SAME trigger (k 1.0, clk 10, N 2), tape net 2 lots ($)
Fade is negative on every row of both sessions (-$9k to -$236k), so only WITH is shown.
| session | row | T6 S90 | T10 S90 | T12 S90 | T6 S120 | T10 S120 | T12 S120 |
|---|---|---|---|---|---|---|---|
| NY AM | vol_500 | -1,007 | -24,924 | -37,674 | 29,008 | -3,536 | -8,321 |
| NY AM | vol_750 | -1,858 | -81,570 | -57,905 | 3,913 | -62,441 | -29,159 |
| NY AM | vol_1100 | **54,032** | 35,082 | 13,506 | 34,539 | 10,503 | 1,902 |
| NY AM | vol_1700 | -14,543 | 1,539 | -14,420 | -35,326 | -27,230 | -29,710 |
| NY AM | vol_2600 | 11,393 | -28,674 | -14,240 | 8,974 | -49,769 | -20,546 |
| NY PM | vol_500 | -70,329 | -58,705 | -81,279 | -59,769 | -54,109 | -76,287 |
| NY PM | **vol_750** | 20,863 | **85,116** | 59,895 | 17,230 | **85,680** | 57,258 |
| NY PM | vol_1100 | -31,984 | -32,613 | -8,887 | -33,527 | -24,732 | -2,359 |
| NY PM | vol_1700 | -1,462 | 18,622 | 21,012 | -10,259 | 34,819 | 27,928 |
| NY PM | **vol_2600** | 19,547 | 48,454 | 56,246 | 23,073 | 58,027 | **74,918** |

Reading: **NY PM WITH is the interesting one**: vol_750, vol_1700 and vol_2600 are positive at every T10/T12 cell (vol_750 $57k-$86k, vol_2600 $48k-$75k) while vol_500 and vol_1100 are negative, so it is not a smooth plateau across rows (two of five rows fail). NY AM is positive only on vol_1100 at T6 (stop-heavy, 2,822 events), isolated, not a plateau: treat as noise until the exact row says otherwise. Caution: NY sessions carry far more trades (about 2,000-2,900 events), so the tape net is mostly a count effect; the exact weekly DD and stop count (13% stops in the earlier NY books) are the test.

## 3. Queued for the exact engine (causal, events +1 s, 2 lots, class -4, 630 rows)
IRX_Y7001-7008 Asia (vol_750 k0.85 T12; vol_750 k1.2 T10 and T12; vol_500 k0.85 T12; vol_500 k1.2 T12; vol_1100 k0.7 T10; vol_1100 k1.4 T12; vol_500 k1.0 T10), IRX_Y7009-7013 NY PM (vol_750 T10 S120, T10 S90, T12 S120; vol_2600 T12 S120; vol_1700 T10 S120), IRX_Y7014-7015 NY AM (vol_1100 T6 S90 / S120). Reads: IRX_FACTORY2_RESULTS.md (earlier / later / from 2025-10, weekly DD, stops, joint with the causal sleeve).

Vectors for a build are those of IRX_Y03_BUILD_PACK.md (same trigger, same warm-up rule; only the row's volume factor N, the width k, the session code and the bracket change).
