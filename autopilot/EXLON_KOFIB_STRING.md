# EX-LON KO-FIB STRING ANATOMY (box ~22:00Z; chain, real book, live-like lots; script kf_run.py; lead only)

KO-FIB STRING ANATOMY (chain, real book, live-like lots, history 2024-07..2026-10): nights where KO-FIB has >= 3 strict stops in the Asia session: 45 nights; the NEXT KO-FIB entry after the 3rd KO-FIB stop wins in 31% of them (mean -0.2k, +2R winners 13); features known at the 3rd stop; AUC for predicting that the next entry WINS (0.5 = random):
   minutes since the session start (18:00 ET)                 AUC 0.459
   range of NQ since the session open                         AUC 0.373
   net move of NQ since the open (points, signed)             AUC 0.581
   the three stops were on both sides (mixed)                 AUC 0.609
   the next entry is on the SAME side as the last stop        AUC 0.547
   the next entry is WITH the net move since the open         AUC 0.427
   minutes from the 3rd stop to the next entry                AUC 0.562
   random score: AUC 0.5 (500 draws p2.5 0.320, p97.5 0.697; n = 45 nights: any single AUC below about 0.70 is noise)
   next entry same side as the last stop = 0: 19 nights, next entry wins 26%, mean -0.7k
   next entry same side as the last stop = 1: 26 nights, next entry wins 35%, mean +0.1k
   stops on both sides = 0: 10 nights, next entry wins 10%, mean -2.3k
   stops on both sides = 1: 35 nights, next entry wins 37%, mean +0.4k
READ: NOTHING RECOGNISABLE BY THE 3RD STOP SEPARATES KO-FIB'S NEXT WINNER FROM ITS NEXT LOSER. On the 45 nights in which KO-FIB itself stopped 3 or more times, its next entry wins 31% of the time (its base rate: KO-FIB wins about 30% of its entries on this chain: the 3rd stop carries no information about the next entry) with a mean of -0.2k; the time since the session start (AUC 0.46), the range so far (0.37), the net move (0.58), the direction mix of the stops (0.61), 'next entry on the same side as the last stop' (0.55: wins 35% vs 26% when it is on the opposite side), the wait to the next entry (0.56) all sit inside the random band (0.32-0.70 at n = 45): no feature beats random. The only split with a visible gap is 'the three stops all on the SAME side' (10 nights): the next entry wins 10% (mean -2.3k) vs 37% (+0.4k) when the stops were on both sides, but ten nights is not a rule: a lead to RE-TEST on the exact engine with more nights, not a build. NO KO-FIB-ONLY RULE LEAD: no exact cell request (nothing beats random in two windows: the windows are too thin: 45 nights in 2.3 years, 6 in the last 13 weeks). The pair's KO-FIB cost (41 of 433 acted entries are +2R winners) stays the price of acting on KO-FIB; the exemption lead is PAIRX1 (PAIR_BOOK_CELLS_REQUEST.md).
