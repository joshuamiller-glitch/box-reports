# THE THREE FIRM PIECES: WHAT TO EXPECT, IN PLAIN WORDS (EX-NYPM, 12 Dec 2026; dollars per 32 weeks (about 7 months) at the cap-10k lots; numbers from the exact engine rows (the exact test runs on the 10k-cap sizes); the live lots are larger on NODE (9 or 18 lots against 5), so the same rule can be worth up to about 2x more on NODE at live lots, and about the same on OFI)

## 1. NODE: move the stop to the entry price once the trade is up 15 points (the half of the 30-point reference target)
- WHAT IT DOES: when a NODE trade has been 15 points in profit and then falls back, it is closed at about the entry price instead of running on to a bigger loss. It also cuts some trades that would have come back and won.
- EXPECTED SIZE: about +8,000 dollars per 32 weeks (the long-run rate: +248 dollars a week over the 92 weeks outside the 32 tested weeks). In the 32 tested weeks it made +30,800 (+961 a week), but those weeks were the best part of the history: do not plan on that.
- UP-SIDE: in the last 13 weeks it made +27,700 (about +2,100 a week) and in the last 6 weeks +11,200.
- HOW OFTEN IT HELPS: it changed the result on about 1 NODE trade in 8; in the 32 tested weeks it helped in 19 weeks, hurt in 12 and did nothing in 1; the best week was +7,200 and the worst week -3,200.
- WORST 32-WEEK WINDOW IN THE HISTORY: cannot be computed yet (weekly rows exist for the 32 tested weeks only; EX-GATE is sending the 124-week file); the 92 other weeks together made +22,800 (positive).
- HOW SURE: high for the sign (the ranges of week-to-week variation put the 32-week total between +4,500 and +59,500; positive in 97 of 100 resamples); about 1 in 3 weeks it costs money.
- WHAT COULD GO WRONG: a few big weeks carry the total (the top 3 weeks are 61 percent of the 32-week gain); the live NODE did not have the half or the 0.33-target stop in the week of 7-10 Dec (older builds), so the first weeks of the new build must be watched; the figures are the 10k-cap sizes.

## 2. OFI (NY-OFI): the same stop-to-entry at 30 points (half of its 60-point target)
- WHAT IT DOES: as for NODE, on the OFI book.
- EXPECTED SIZE: about +4,800 dollars per 32 weeks (long-run rate +149 a week over the 92 other weeks); in the 32 tested weeks +25,800 (+807 a week).
- UP-SIDE: last 13 weeks +9,800; last 6 weeks only +470.
- HOW OFTEN: it changed the result on about 1 OFI trade in 8; helped in 13 of the 32 tested weeks, hurt in 8, did nothing in 11; best week +8,100, worst week -3,400.
- WORST 32-WEEK WINDOW: cannot be computed yet (see above); the 92 other weeks made +13,700.
- HOW SURE: the sign is as sure as NODE's (the 32-week total between +7,700 and +48,300; positive in 99 of 100 resamples); the size is small and the last 6 weeks add almost nothing.
- WHAT COULD GO WRONG: concentrated in a few weeks (the top 3 weeks, +8,100, +7,500 and +4,600, are 74 percent of the 32-week gain); in the last 6 weeks it did almost nothing.

## 3. THE DOLLAR CAP (no entry may risk more than 10,000 dollars at its stop)
- WHAT IT DOES: it makes the biggest trades smaller. It does not make money: it trades income for a lower worst day and a smaller biggest loss.
- EXPECTED SIZE (exact engine, NY AM books, history 124 weeks): at a 10k cap the worst day is -32,900 and the biggest single loss -9,800; at 15k it is -44,000 and -14,600; at 8k -28,700 and -8,000. Income over the 124 weeks: 1,635,000 at 10k, 2,331,000 at 15k, 1,377,000 at 8k (about +420,000 per 32 weeks at 10k): each step down in the cap costs income and buys a smaller worst day.
- LAST WEEK'S LIVE TRADES WERE NOT CAPPED: NODE traded 9 and 18 lots (risk 16,200 and 32,400 dollars at its stop) against 5 lots at the cap. On the replay of the 32 weeks, applying the 10k cap to the live lots keeps 55 percent of the income and cuts the worst day from -80,500 to -47,700 and the biggest loss from -32,800 to -9,800 (replay, not exact).
- HOW OFTEN IT HELPS: on the 15 worst days of the 32 weeks (all were large losers entered early in the trade) it cuts the loss by 40 percent on average; it never raises a worst day.
- HOW SURE: certain in direction (arithmetic of smaller lots); the level is Josh's choice.
- WHAT COULD GO WRONG: it also shrinks the winners: 45 percent of the replay income is given up; the 8k cap is already low on 18-lot books.
