# CAP LEVEL DECISION TABLE v2 (EX-NYPM, 12 Dec 2026): adds the NO-CAP column
Sources: EXGATE_K1_uncapped_ladder_rows_v1.csv (uncapped K1) and EXGATE_R25_ladder_rows_v4_all_sessions.csv (cap, plain K cell, no clip). Exact-engine box-lot dollars. The earlier table (CAP_LEVEL_DECISION_TABLE_EXNYPM.md) with the 8k / 12k / 15k rows stands; this file adds the no-cap comparison for the 10k cap. Session keys: NY = NY AM books, NP = NY PM books, AS = Asia, LO = London.

| session | window | income cap 10k | income no cap | cap keeps | worst day 10k | worst day no cap | biggest loss 10k | biggest loss no cap | max DD 10k | max DD no cap |
|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | history (124 wk) | 1,387,574 | 2,779,029 | 50% | -29,826 | -59,253 | -9,759 | -32,847 | 134,998 | 187,731 |
| NY AM | last 13 wk | 42,565 | 128,481 | 33% | -21,989 | -38,192 | -9,639 | -32,397 | 52,383 | 96,710 |
| NY AM | last 6 wk | 47,084 | 104,932 | 45% | -10,116 | -25,096 | -9,599 | -32,397 | 26,232 | 65,802 |
| NY PM | history | 359,514 | 961,581 | 37% | -25,716 | -50,096 | -9,689 | -29,067 | 87,662 | 208,250 |
| NY PM | last 13 wk | 132,508 | 336,713 | 39% | -13,132 | -25,153 | -9,569 | -28,707 | 20,642 | 50,036 |
| NY PM | last 6 wk | 42,853 | 119,050 | 36% | -7,099 | -15,972 | -9,519 | -21,417 | 13,097 | 29,148 |
| Asia | history | 1,952,424 | 3,066,541 | 64% | -50,226 | -87,464 | -10,173 | -22,137 | 161,756 | 259,428 |
| Asia | last 13 wk | 124,556 | 198,914 | 63% | -42,616 | -67,298 | -10,008 | -21,867 | 133,073 | 259,428 |
| Asia | last 6 wk | -34,544 | -39,994 | n/a (both negative) | -42,616 | -67,298 | -10,008 | -21,867 | 124,060 | 222,726 |
| London | history | 224,385 | 482,372 | 47% | -26,751 | -95,432 | -10,324 | -49,556 | 66,766 | 185,172 |
| London | last 13 wk | 18,862 | -3,956 | n/a (no-cap is negative) | -13,260 | -38,133 | -8,974 | -43,076 | 49,498 | 132,820 |
| London | last 6 wk | 2,863 | -35,835 | n/a | -8,431 | -38,133 | -8,974 | -43,076 | 19,336 | 78,333 |

READ (history, 124 weeks): the 10k cap keeps about half of the uncapped income on NY AM (50%), 37% on NY PM, 64% on Asia and 47% on London (the coordinator quoted 65% for Asia; the csv gives 63.7%). It cuts the worst day by 50% (NY AM), 49% (NY PM), 43% (Asia) and 72% (London), and the biggest single loss by about 70% to 80% everywhere. In the last 13 weeks London and Asia incomes are small or negative uncapped, so the ratio is not meaningful there; the cap's value in those windows is the loss side (London worst day -38k to -13k). NY PM gives up the most income per worst-day dollar saved: history 602k of income for 24.4k of worst day (about 25 per dollar); NY AM 1,391k for 29.4k (about 47 per dollar); Asia 1,114k for 37.2k (30); London 258k for 68.7k (3.8). So London is the session where the cap is cheap; NY AM is the most expensive per dollar of worst day (path and exact agree on rank order). Whether to raise or lower the cap stays Josh's call.
