# THE FIRM PIECES: WHAT TO EXPECT, IN PLAIN WORDS (v3; EX-NYPM, 12 Dec 2026; replaces v2; dollars per 32 weeks (about 7 months) at the cap-10k lots, exact engine; CAP FROM THE CANONICAL v4 LADDER (EXGATE_R25_ladder_rows_v4_all_sessions.csv); WL05 FROM THE 124-WEEK WEEKLY FILE (EXGATE_WL05_weekly_124_v1.csv); the live lots are larger on NODE (9 or 18 lots against 5 at the cap))

## 1. NODE: move the stop to the entry price once the trade is up 15 points (half of the 30-point reference target)
- WHAT IT DOES: a NODE trade that has been 15 points in profit and falls back is closed at about the entry price instead of a bigger loss; it also cuts some trades that would have come back and won.
- EXPECTED SIZE: about +8,000 per 32 weeks (+248 a week over the 92 other weeks); the 32 tested weeks made +30,800 and were better than the typical stretch (the typical 32-week stretch is +11,800).
- ACROSS EVERY 32-WEEK STRETCH OF THE HISTORY (93 stretches): WORST -8,400 (29 Jul 2024 - 3 Mar 2025), MIDDLE +11,800, BEST +25,300 (4 May - 7 Dec 2026); negative in 5 of 100 stretches.
- UP-SIDE: last 13 weeks +27,700; last 6 weeks +11,200.
- HOW OFTEN IT HELPS: positive in only 48 percent of weeks (44 of the 92 other weeks; 47 negative); the three best other weeks are 90 percent of the other-weeks total: a few big weeks carry it; the median good week +1,700, the median bad week -1,000.
- HOW SURE: the sign holds in 95 of 100 stretches; about 7 in 10 if weeks are drawn at random from the other 92 (-13,700 to +30,400 for a 32-week sum).
- WHAT COULD GO WRONG: a few weeks carry it; the live NODE lacked the half and the first stop on older builds (7-10 Dec).

## 2. OFI: the same, with the stop to the entry price once up 30 points
- EXPECTED SIZE: about +4,800 per 32 weeks (+149 a week over the other 91 weeks); the tested 32 weeks +25,800.
- ACROSS EVERY 32-WEEK STRETCH (89): WORST -14,300 (1 Sep 2025 - 4 May 2026), MIDDLE +7,200, BEST +34,300 (9 Mar - 12 Oct 2026); negative in 25 of 100 stretches.
- UP-SIDE: last 13 weeks +9,800; last 6 weeks +470.
- HOW OFTEN: positive in 47 percent of the other weeks; the three best other weeks are 165 percent of the total.
- HOW SURE: 75 of 100 stretches positive; 0.64 for random draws of the other weeks (-16,000 to +26,700).

## 3. THE DOLLAR CAP (no entry may risk more than 10,000 dollars at its stop)
- WHAT IT DOES: it makes the biggest trades smaller; it trades income for a lower worst day and a smaller biggest loss.
- EXACT, NY AM BOOKS (v4 ladder, 1 Jul 2024 - 9 Dec 2026): CAP 8k: income 1,175,800, worst day -23,300, biggest loss -8,000; CAP 10k: 1,387,600, -29,800, -9,800; CAP 12k: 1,757,300, -35,800, -12,000; CAP 15k: 1,979,400, -41,700, -14,600. Per 32 weeks (history x 32 / 124): about 303,000 / 358,000 / 454,000 / 511,000; in the last 13 weeks 54,500 / 42,600 / 49,000 / 64,000 (about 134,000 / 105,000 / 121,000 / 158,000 per 32 weeks at that rate). Each step up buys income and costs a bigger worst day: no free level.
- WHAT THE CAP COSTS AGAINST NO CAP AT ALL (exact weekly file, the five WL05 books, 124 weeks): they make 688,600 at the 10k cap and 1,766,500 with no cap: the cap gives up 1,077,900 (about 8,700 a week; 61 percent); NODE keeps 30 percent of its uncapped income, DOW 35, DELTA 39, BOLL 65, OFI 86; the cap beats no-cap in only 51 of 124 weeks; over a 32-week stretch the cost is typically 278,000 and in the worst stretch (4 May - 7 Dec 2026) 549,000 (the recent big-winner weeks). What the cap buys: on the 15 worst days of the 32 tested weeks it cuts the loss by about 40 percent (the replay of the live lots: worst day -80,500 -> -47,700, biggest loss -32,800 -> -9,800, 55 percent of the income kept: not exact).
- HOW SURE: certain in direction; the level is Josh's choice. WHAT COULD GO WRONG: the income given up is large against an uncapped book in a winning regime.
