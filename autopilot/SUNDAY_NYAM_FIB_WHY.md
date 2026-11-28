# SUNDAY NY AM FIB WHY (W-SUNDAY-MX) 28 Nov 17:09Z

Mixes: NY AM drift removed + NODE g67a70; NY-FIB on its bracket (TL3_DX_NY_JM_c_node, max DD -137k) vs NY-FIB g75a30 no target (TL3_DX_NY_FIN_c_nodefib30, max DD -193k). Exact engine, p484 daily P&L by exit day.

## bracket: max DD -$137,104, peak 2026-03-23 -> trough 2026-04-10 (18 days)

| slice | trades | net $ |
|---|---|---|
| book MF1 | 30 | -$93,356 |
| book MF2 | 32 | $27,177 |
| book MF4 | 63 | -$23,776 |
| book MF5 | 57 | -$47,150 |
| NY-FIB exit BookLock | 1 | -$12,129 |
| NY-FIB exit DayHalt | 1 | $6,201 |
| NY-FIB exit Stop | 14 | -$135,416 |
| NY-FIB exit Target | 8 | $64,674 |
| NY-FIB exit UWTime | 6 | -$16,687 |

## g75a30: max DD -$193,041, peak 2025-12-17 -> trough 2026-01-21 (35 days)

| slice | trades | net $ |
|---|---|---|
| book MF1 | 80 | -$75,783 |
| book MF2 | 61 | -$60,659 |
| book MF4 | 112 | -$76,532 |
| book MF5 | 50 | $19,934 |
| NY-FIB fresh entry | 38 | -$7,776 |
| NY-FIB RE-ENTRY (same side within 15 min of its last exit) | 42 | -$68,006 |
| NY-FIB exit DayHalt | 1 | $2,925 |
| NY-FIB exit Stop | 65 | -$35,326 |
| NY-FIB exit UWTime | 14 | -$43,382 |

## The g75a30 drawdown window (2025-12-17 to 2026-01-21) in BOTH rows

| book | bracket trades / net | g75a30 trades / net | difference |
|---|---|---|---|
| MF1 | 46 / -$29,229 | 80 / -$75,783 | -$46,553 |
| MF2 | 62 / -$57,074 | 61 / -$60,659 | -$3,585 |
| MF4 | 115 / -$71,351 | 112 / -$76,532 | -$5,181 |
| MF5 | 53 / $23,965 | 50 / $19,934 | -$4,031 |
| ALL | 276 / -$133,689 | 303 / -$193,041 | -$59,351 |

## Whole sample, NY-FIB only (42 months)

| row | trades | net $ | worst single day $ | mean per trade $ |
|---|---|---|---|---|
| bracket | 1677 | $1,097,033 | -$36,025 | $654 |
| g75a30 fresh | 1696 | $774,244 | -$28,808 | $457 |
| g75a30 re-entry | 2036 | $274,968 | -$33,322 | $135 |

Other books in the g75a30 row vs bracket row (net $ whole sample): MF2 $369,009 vs $401,285; MF4 $686,778 vs $702,898; MF5 $237,871 vs $248,806

Worst 8 days (daily net, whole mix): bracket 2025-07-14 -$45,043, 2026-01-13 -$43,490, 2026-02-20 -$41,778, 2024-10-02 -$39,242, 2026-08-13 -$39,095, 2026-07-13 -$37,976, 2024-04-12 -$37,591, 2026-06-24 -$37,442 | g75a30 2026-09-25 -$48,721, 2025-07-14 -$45,043, 2026-08-13 -$39,095, 2024-10-02 -$38,524, 2024-12-19 -$38,522, 2024-04-12 -$37,591, 2026-06-24 -$37,442, 2026-03-17 -$37,259

