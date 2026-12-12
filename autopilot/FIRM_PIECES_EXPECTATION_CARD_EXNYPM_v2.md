# THE THREE FIRM PIECES: WHAT TO EXPECT, IN PLAIN WORDS (v2; EX-NYPM, 12 Dec 2026; replaces v1; dollars per 32 weeks (about 7 months) at the cap-10k lots, exact engine; CAP NUMBERS FROM THE CANONICAL v4 LADDER (EXGATE_R25_ladder_rows_v4_all_sessions.csv); WL05 NUMBERS ALSO FROM THE 124-WEEK WEEKLY FILE (EXGATE_WL05_weekly_124_v1.csv); the live lots are larger on NODE (9 or 18 lots against 5), so the same rule can be worth up to about 2x more on NODE at live lots)

## 1. NODE: move the stop to the entry price once the trade is up 15 points (half of the 30-point reference target)
- WHAT IT DOES: a NODE trade that has been 15 points in profit and then falls back is closed at about the entry price instead of running on to a bigger loss; it also cuts some trades that would have come back and won.
- EXPECTED SIZE: about +8,000 dollars per 32 weeks (+248 a week over the 92 weeks outside the 32 tested weeks); the 32 tested weeks made +30,800 (+961 a week) and were the best part of the history: do not plan on that.
- UP-SIDE: last 13 weeks +27,700, last 6 weeks +11,200.
- ACROSS THE 124 WEEKS (new): positive in 48 percent of weeks (44 of the 92 other weeks; 47 negative): small losses most weeks, a few big gains: the median winning week +1,700, the median losing week -1,000; the five best of the other 92 weeks are more than the whole +22,800 of the rest (the gain is concentrated). Every contiguous 32-week window of the history (93 windows): worst -8,400, median +11,800, best +25,300; 5 percent of the windows are negative.
- HOW SURE: the sign is right in the great majority of 32-week stretches (95 of 100 contiguous windows) but only about 7 in 10 if weeks are drawn at random from the other 92 (the rest bootstrap: -13,700 to +30,400, P(positive) 0.71): the earlier 97-in-100 came from the 32 tested weeks alone and is too confident.
- WHAT COULD GO WRONG: a few big weeks carry the total; the live NODE did not have the half or the first stop on the older builds (7-10 Dec): watch the first weeks of the new build; the figures are the 10k-cap sizes.

## 2. OFI: the same stop-to-entry at 30 points (half of its 60-point target)
- EXPECTED SIZE: about +4,800 per 32 weeks (+149 a week over the other 91 weeks); the 32 tested weeks +25,800 (+807 a week).
- UP-SIDE: last 13 weeks +9,800; last 6 weeks only +470.
- ACROSS THE 120 WEEKS WITH DATA: positive in 47 percent of the other weeks (43 of 91; 47 negative); median winning week +1,230, median losing week -1,040; the top 5 weeks are 2.4 times the rest sum; contiguous 32-week windows (89): worst -14,300, median +7,200, best +34,300; 25 percent of the windows are negative.
- HOW SURE: the sign holds in 3 of 4 contiguous stretches (75 of 100 windows) and 0.64 for randomly drawn weeks of the rest (-16,000 to +26,700): lower than the 99-in-100 of the tested weeks.
- WHAT COULD GO WRONG: small and concentrated; last 6 weeks about zero.

## 3. THE DOLLAR CAP (no entry may risk more than 10,000 dollars at its stop)
- WHAT IT DOES: it makes the biggest trades smaller; it trades income for a lower worst day and a smaller biggest loss.
- EXACT, NY AM BOOKS (v4 ladder, history 1 Jul 2024 - 9 Dec 2026): CAP 8k: income 1,175,800, worst day -23,300, biggest loss -8,000; CAP 10k: 1,387,600, -29,800, -9,800; CAP 12k: 1,757,300, -35,800, -12,000; CAP 15k: 1,979,400, -41,700, -14,600. Per 32 weeks (history average = history x 32 / 124): about 303,400 at 8k, 358,100 at 10k, 453,500 at 12k, 510,900 at 15k; in the last 13 weeks the NY AM books made 54,500 at 8k, 42,600 at 10k, 49,000 at 12k and 64,000 at 15k (about 134,000 / 105,000 / 121,000 / 158,000 per 32 weeks at that rate): the recent income is below the history average. Each step up in the cap buys income and costs a bigger worst day: no free level.
- LAST WEEK'S LIVE TRADES WERE NOT CAPPED (NODE 9 and 18 lots against 5 at the cap): on the replay of the 32 tested weeks at live lots the 10k cap keeps 55 percent of the income and cuts the worst day -80,500 -> -47,700 and the biggest loss -32,800 -> -9,800 (replay, not exact).
- HOW OFTEN IT HELPS: on the 15 worst days of the 32 weeks (all early large losers) it cuts the total loss by about 40 percent.
- HOW SURE: certain in direction; the level is Josh's choice. WHAT COULD GO WRONG: it also shrinks winners (45 percent of the replay income given up).
