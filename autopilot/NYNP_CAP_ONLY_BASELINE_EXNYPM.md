# NULL PACKAGE: THE CAP ONLY ON MONDAY, NO WL05, NO OTHER NEW PIECE (EX-NYPM, 12 Dec 2026)
Baseline for comparing anything else against. Exact engine, v4 ladder (EXGATE_R25_ladder_rows_v4_all_sessions.csv), plain K cell, cap 10k, no clip, no WL05, sizer on (exact order: cap, then ER half). Dollars are exact-engine at the cap-10k lots; last week's live P/L is not comparable (no cap then).

| session | window | days | income | per day | worst day | biggest loss | days below half the day's peak | max drawdown |
|---|---|---|---|---|---|---|---|---|
| NY AM | history 124 wk (to 9 Dec) | 607 | +1,387,574 | +2,286 | -29,826 | -9,759 | 53% | 134,998 |
| NY AM | last 13 wk | 60 | +42,565 | +709 | -21,989 | -9,639 | 55% | 52,383 |
| NY AM | last 6 wk | 25 | +47,084 | +1,883 | -10,116 | -9,599 | 48% | 26,232 |
| NY PM | history | 605 | +359,514 | +594 | -25,716 | -9,689 | 34% | 87,662 |
| NY PM | last 13 wk | 60 | +132,508 | +2,208 | -13,132 | -9,569 | 37% | 20,642 |
| NY PM | last 6 wk | 25 | +42,853 | +1,714 | -7,099 | -9,519 | 40% | 13,097 |

Per-session bands on the cap-only path (tape), NOT exact (NY_SESSION_BANDS_EXNYPM.md): NY AM last 25 sessions p10 -11.4k, median -0.7k, p90 +13.0k, 56% losing sessions, 12.5 trades; NY PM p10 -9.7k, median +0.0k, p90 +21.9k, 48% losing, 3.7 trades. Weekly (exact, WEEKLY_BANDS_K10_KC10.txt): NY AM weekly income p10 / p50 / p90 -22.2k / +11.1k / +41.4k, 29% negative weeks; NY PM -14.1k / +2.6k / +20.8k, 43% negative weeks.

How to use it: any added piece (WL05 on NODE / OFI etc.) is judged as the change from this table. WL05's exact gain on the five books is about +7.9k (NODE) / +4.8k (OFI) / -1.6k (BOLL) / -2.3k (DOW) / +2.1k (DELTA) per 32 weeks on the rest weeks (the tested 32 weeks are 3-4 times higher), so against a NY AM history income of +11.1k a week (median) it is small: about +0.4k a week for NODE and OFI together (12.7k per 32 weeks). Expectation for the first week with the cap only: NY AM about +11k median, with 29% chance of a losing week; NY PM about +2.6k median, 43% chance of a losing week; neither the cap nor WL05 can be read from one week.
Note on the PM history: +594 a day over 124 weeks but +2,208 a day over the last 13 weeks: the recent PM is far above its history; do not take the 13-week figure as the forward rate.
