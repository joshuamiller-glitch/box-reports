# NY / NP BOOK BY BOOK: WHAT TO CODE AND WHAT TO CHECK (EX-NYPM, 12 Dec 2026; the reader's version; the relay codes v161 from the spec)
Plain words. Dollars are exact-engine at the Sunday cap-10k lots unless a cell says path. "Rest rate" = the WL05 gain per 32 weeks in the 92 weeks that were NOT in the tested 32 (exact, EXGATE_WL05_weekly_124_v1.csv): the honest forward guess, not the tested number. Tier: FIRM = positive in the rest and in both halves; LOW = positive in the tested weeks only or flips; OFF = not coded for this book. No book has a pre-half piece (cut-half and step-in are NOT coded: step-in is negative everywhere, cut-half does not survive the exact test).

| book | session | sizer threshold (HIGH if ER >=) | plan lots HIGH / LOW | cap lots (stop) | WL05 | tested 32 weeks | rest rate per 32 weeks | log line to check |
|---|---|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 0.30 | 18 / 9 | 5 (90) | ON, FIRM | +30.8k | +7.9k (rest positive weeks 48%) | SIZE: plan, ER, cap_bound 1, lots 5; stop moves to entry once a print is 15 pts up |
| NY-OFI | NY AM | 0.30 | 9 / 5 | 8 (60) | ON, FIRM | +25.8k | +4.8k (47%) | SIZE: lots 8 HIGH, 5 LOW; stop to entry at +30 pts |
| NY-BOLL | NY AM | 0.30 | 6 / 3 | 4 (120) | ON, LOW | +12.1k | -1.6k (rest slightly negative) | stop to entry at +30 pts; ok if it never fires |
| NP-DOW | NY PM | 0.40 | 18 / 9 | 6 (80) | ON, LOW | +10.9k | -2.3k (rest negative) | stop to entry at +20 pts; 5 lots = second halving |
| NP-DELTA | NY PM | 0.40 | 18 / 9 | 8 (60) | ON, LOW | +6.8k | +2.1k (54% positive weeks) | stop to entry at +30 pts |
| konmc01 | NY AM | 0.30 | 12 / 6 | 4 (120) | OFF | - | - | SIZE: lots 4 whatever the ER |
| NY-EMA | NY AM | 0.30 | 6 / 3 | 6 (80) | OFF | - | - | cap does not bind (lots 6 / 3) |
| NY-FIB | NY AM | 0.30 | 6 / 3 | 4 (120) | OFF | - | - | lots 4 / 3 |
| konma04 | NY AM | 0.30 | 3 / 1-2 | 8 (60) (plan 3 is below the cap) | OFF | - | - | cap does not bind |
| KO-NK2 | NY AM | 0.30 | 3 / 2 | 4 (120) (plan 3) | OFF | - | - | cap does not bind |
| NP-BOND | NY PM | 0.40 | 12 / 6 | 4 (120) | OFF | - | - | lots 4 always; active on 4 days in 10 |
| KO-NPA04 | NY PM | 0.40 | 6 / 3 | 20 (25) (plan 6) | OFF | - | - | cap does not bind |

How to read it:
1. Code the sizer and the cap on all twelve books; the order is plan, ER half, other sizers, cap, clip. NODE, DELTA, DOW, BOND, konmc01 are capped at nearly every entry, so the ER half does not change their lots (5, 8, 6, 4, 4).
2. WL05 is the only manager piece on the NY / NP books. NODE and OFI are the firm ones: positive in the rest (+22.8k and +13.7k over 92 weeks) and in both halves of the test. BOLL, DOW and DELTA are ON because the total is positive, but their rest is flat or negative (BOLL -1.5k, DOW -6.5k, DELTA +6.0k over 92 weeks): expect about nothing from them and do not worry if they never fire.
3. Rest rate for NODE (+7.9k per 32 weeks) is a third of the tested +30.8k. Plan on the rest rate. About half of the weeks are positive; the three best weeks are about 90-200% of the rest sum, so the gain comes in lumps.
4. The half sells on the first print at or above 0.5 T and the stop moves to entry on the next one-second pass. The log tokens for the arm, the stop move and the working stop level are not named yet (relay); until they are, check the exit word: a trade that printed the arm and then ends at -0.5 R or worse with exit word Stop is a failure.
5. Open: rounding of the half on odd lots after the cap (NODE 5 lots: 3 left with half up) is relay question 46.
