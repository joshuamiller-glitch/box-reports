# (v2: every number sourced from EXGATE_NYAM_K10_item2_ON_trades.csv, the exact K10 trade list, 607 days, unless a file is named) NY AM, MONDAY 14 DEC: WHAT YOU WILL SEE (EX-NYPM, 12 Dec 2026; exact K10 file: 607 days; cap 10k; order plan -> cap -> clip -> opening/chop half -> ER half -> zone half; ER threshold 0.30)
| book | cap | HIGH / LOW lots | HIGH share | active days | entries per active day (p10-p90, max) | last-25-day entries per day | exit words (exact) | WL05 |
|---|---|---|---|---|---|---|---|---|
| NY-NODE | 5 | 5 / 3 | 32% | 472 of 607 | 4.4 (1-8, max 28) | 4.4 | Stop 96%, UWTime 3% | ON |
| NY-FIB | 4 | 4 / 2 | 36% | 594 | 3.4 (1-6, max 15) | 3.0 | Stop 87%, UWTime 10%, tstop 3% | off |
| konma04 | 8 (plan 3) | 3 / 2 (1 on some) | 20% | 447 | 2.5 (1-5, max 8) | 1.6 | Stop 79%, neverworked 7%, Target 5%, uwclock 5% | off |
| NY-OFI | 8 | 8 / 4 | 37% | 560 | 2.3 (1-4, max 10) | 0.6 | Stop 88%, UWTime 7%, neverworked 4% | ON |
| NY-EMA | 6 | 6 / 3 | 9% | 174 | 1.6 (1-3, max 4) | 0.4 | Stop 49%, Target 45%, UWTime 4% | off |
| NY-BOLL | 4 | 4 / 2 | 29% | 177 | 1.4 (1-2, max 4) | 0.3 | Target 38%, Stop 35%, UWTime 18% | off |
| konmc01 | 4 | 4 / 2 | 19% | 356 | 1.2 (1-2, max 4) | 0.6 | Target 40%, Stop 40%, UWTime 8% | off |
| KO-NK2 | 4 (plan 3) | 3 / 2 | 35% | 418 | 1.1 (1-1, max 2) | 0.8 | Target 50%, Stop 37%, uwclock 8% | off |
Session: about 13 entries a day (p10 6, median 12, p90 22; last 25 days 11.8); first hour (09:30-10:30 ET) 9.4 entries (NY_AM_FIRST_HOUR_BANDS_EXNYPM.md).
Size lines to expect: SIZE with plan_lots (NODE 18, OFI 9, BOLL 6, EMA 6, FIB 6, konmc01 12, konma04 3, NK2 3), cap_lots (5, 8, 4, 6, 4, 4, 8, 4), cap_bound 1 on NODE / OFI HIGH / BOLL / FIB / konmc01; then the ER half line "CHOPPY-MARKET SIZER: efficiency ratio x < 0.30 -> lots a -> b" on LOW entries (NODE 5 -> 3, OFI 8 -> 4, ...). Any NODE entry above 5 lots or OFI above 8 = lots above cap.
WL05 lines (NODE and OFI only): on a trade that prints +15 (NODE) / +30 (OFI): the half is sold (NODE 5 lots sells 2 holds 3; OFI 8 sells 4 holds 4; LOW NODE 3 lots sells 1 holds 2; LOW OFI 4 sells 2), then "WINNER LOCK armed: book, rule arm 0.5 T, best, held seconds, old stop, new stop" and the stop-change line to the entry price. Count of armed lines = count of stop moves to entry.
Bands for the day (exact, cap 10k, K10 file): median +207; p10 -10,729, p25 -5,689, p75 +9,123, p90 +18,235; last 25 days p10 -5,036 / p90 +10,868; worst day on record -29,826 (15 worst days sum about -312k over 607 days); biggest single loss -9,759; max drawdown on record 134,998; 49% of days lose; 53% of days end below half their intraday peak. A losing Monday inside -10.7k is inside the band.
Abnormal: lots above cap; NODE LOW at 5 lots (ER half not applied) or HIGH at 3; WL05 armed line without a stop move to entry; more than 28 entries on NODE in a day (the history maximum); a Stop exit below entry on a WL05 book after the arm.

Sources: lots, HIGH share, entries, exit words, day bands: EXGATE_NYAM_K10_item2_ON_trades.csv; worst day, biggest loss, drawdown, days below half: EXGATE_R25_ladder_rows_v4_all_sessions.csv; first hour and first three: NY_AM_FIRST_HOUR_BANDS_EXNYPM.md (same list); WL05 counts: EXGATE_WL05_weekly_124_v1.csv and the same list (saved side).
