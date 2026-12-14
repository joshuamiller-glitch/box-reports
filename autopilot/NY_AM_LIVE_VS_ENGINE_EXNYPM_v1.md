# NY_AM_LIVE_VS_ENGINE_EXNYPM_v1: per-book anatomy of the live NY AM nights 2026-11-23 .. 12-11 against the engine (EX-NYPM, 14 Dec 2026 ~02:10Z). Base EXGATE_LIVE_VS_ENGINE_v1.txt; live log trades_NQ.csv (NY AM 191 trades, 20 books); engine entries = step-table base trades (K10 lots) of the same cell (NODE, FIB, konma04, KO-NK2, konmc01 still fire in the window; NY-OFI, NY-BOLL, NY-EMA engine entries stop at 11-12/13). Script live_vs_engine_np.py NY_AM; table live_vs_engine_NY_AM.csv.
## Engine entries in the overlap window and the live response (twin = same book within 300 s)
| book | engine entries | live twin | live idle | another live NY AM trade open |
|---|---|---|---|---|
| NY-FIB | 43 | 28 | 6 | 9 |
| NY-NODE | 43 | 10 | 15 | 18 |
| konma04 | 17 | 10 | 4 | 3 |
| KO-NK2 | 11 | 2 | 5 | 4 |
| konmc01 | 4 | 2 | 2 | 0 |
FIB and konma04 are followed closely (65 and 59 percent twins); NODE is not (23 percent): live NODE trades on 11-27 (4), 12-02 (7) and then 29 on 12-10 and 7 on 12-11 (the live NODE book was on only a few days in the window, then switched on in force with 18+ lot plans); the 15 + 18 skipped engine NODE entries are mostly days when live NODE was not running. 18 of the NODE skips and 9 of the FIB skips occurred while another live NY AM trade was open: a concurrency/lock effect is possible but not isolated.
## Live books that are not in the engine (live gross in the log window)
konma06 -66.7k (6 trades, mean 10.5 lots), konmd03 -24.8k (4 trades, mean 18 lots), KO-NFA -12.0k, NY-VWAP -12.2k, NY-BLOCK -9.0k, NY-OFI -15.0k (engine entries end 11-13), NY-BOLL +10.3k, KO-NK2 +5.0k, konma04 +7.9k, NY-FIB +6.9k, NY-NODE +1.4k. The two large-lot books konma06 and konmd03 lost -91.6k in 10 trades: that is where the live NY AM money went, and neither is an engine book.
## Lots
live lots are about 0.55 of the base plan for FIB (3.3 of 5.8) and NODE (8.3 of 15.2); the engine runs the K15 plan; so again dollars are not like for like.
## Worst nights
The live all-books worst night is 2026-12-07 (-58.2k all sessions, EX-GATE); the large part of that is the large-lot books above, not the engine books (live on the engine books were +7.2k on that NY AM night).
