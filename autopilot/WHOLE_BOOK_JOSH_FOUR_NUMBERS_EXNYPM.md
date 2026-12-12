# WHOLE-BOOK JOSH FOUR NUMBERS, SUNDAY MIX (EX-NYPM, 12 Dec 2026; exact trade lists; cap 10k)
FILES: Asia base = EXGATE_KC10_BASE_TRADES_69N_v1.csv (964 trades); Asia with pair = EXGATE_PAIR60KCV_TRADES_69N_v1.csv (819 trades); NY AM = EXGATE_NYAM_K10_item2_ON_trades.csv; NY PM = EXGATE_NYPM_K10_trades_v1.csv. LONDON IS MISSING: there is no London trade list on disk (only the ladder rows), so the whole book here is ASIA + NY AM + NY PM; London adds about +314 a day over the last 60 days on the ladder row (18.9k / 60), no day-level data: EX-GATE please post the London K10 trade list. The 69-night file holds 60 distinct night labels (14 Sep - 9 Dec; EX-LON's note); 58 of them have both NY sessions in the lists: ALL BELOW IS 58 TRADING DAYS (14 Sep - 8 Dec 2026), not 69.
DAY-ALIGNMENT RULE: trading day D = the CME trading day. Asia session of night_label D is the one that starts at 18:00 ET on the previous calendar evening (22:00 UTC in summer, 23:00 UTC in winter; e.g. entries 2026-09-13 22:00 UTC carry label 2026-09-14) and runs to 02:00 ET on D; NY AM and NY PM trades belong to D by the ET calendar date of their entry (09:30-12:00 and 12:00-16:00 ET). So the Sunday evening Asia session is added to Monday's NY sessions. Day net = sum of net_usd (net of fees) of all trades of the sessions in D. The 'last 25' = the last 25 of the 58 days (29 Oct - 8 Dec).
CLOSED-TRADE PEAK STAND-IN: the day's cumulative net by exit time (all sessions merged), peak = max(0, highest value), a day counts as below half when its final value is under half the peak; no open-trade marks (not in the lists). It reproduced the ladder on NY (53.2 vs 53.4%; 34.0 vs 34.0). Max drawdown = peak to trough of the cumulative DAILY net (end-of-day), so it is smaller than an intraday drawdown. Largest loss = the lowest net_usd of one trade.
+50%-TO-FULL-STOP: Asia lists carry no best_pts, so it cannot be computed here (EX-LON: 0 of 912 Asia half-reachers ended at a full stop on the 32-week tape); NY AM / NY PM: 0 of the half-reachers (NYNP_JOSH_FOUR_NUMBERS_EXNYPM.md).
## 58 trading days (14 Sep - 8 Dec 2026)
| scope | income | per day | worst day | best day | largest loss | days below half | max drawdown (daily) | day p10 / median / p90 | losing days | trades a day |
|---|---|---|---|---|---|---|---|---|---|---|
| Asia, no pair | +108,046 | +1,862 | -35,879 | +56,055 | -10,008 | 31% (18) | 96,381 | -26,580 / +2,031 / +29,359 | 48% | 16.2 |
| Asia, with pair | +132,979 | +2,292 | -34,573 | +56,055 | -10,008 | 31% (18) | 93,824 | -17,893 / -3,058 / +29,359 | 53% | 13.7 |
| NY AM | +42,886 | +739 | -21,989 | +27,742 | -9,638 | 57% (33) | 50,026 | -10,136 / +1,096 / +14,011 | 47% | 13.2 |
| NY PM | +112,724 | +1,943 | -13,131 | +18,640 | -9,569 | 36% (21) | 20,367 | -6,961 / +427 / +11,942 | 43% | 5.0 |
| NY AM + PM | +155,611 | +2,682 | -23,316 | +37,817 | -9,638 | 55% (32) | 35,020 | -11,801 / +2,084 / +19,464 | 47% | 18.3 |
| WHOLE BOOK, no pair (Asia + NY) | +263,657 | +4,545 | -39,394 | +61,238 | -10,008 | 40% (23) | 96,100 | -28,697 / +517 / +40,107 | 48% | 34.4 |
| WHOLE BOOK, with pair | +288,590 | +4,975 | -36,542 | +61,238 | -10,008 | 38% (22) | 89,911 | -21,633 / +1,311 / +40,107 | 48% | 31.9 |
## Last 25 trading days (29 Oct - 8 Dec 2026)
| scope | income | per day | worst day | largest loss | days below half | max drawdown (daily) | day p10 / median / p90 | losing days |
|---|---|---|---|---|---|---|---|---|
| Asia, no pair | -20,301 | -812 | -35,879 | -10,008 | 36% | 83,151 | -23,866 / +1,864 / +21,218 | 48% |
| Asia, with pair | +5,097 | +203 | -21,962 | -10,008 | 40% | 48,509 | -15,201 / -3,677 / +22,992 | 60% |
| NY AM | +33,616 | +1,344 | -10,762 | -9,599 | 56% | 19,033 | -7,197 / +943 / +10,868 | 48% |
| NY PM | +29,519 | +1,180 | -7,098 | -9,518 | 40% | 13,096 | -6,153 / -147 / +11,511 | 56% |
| NY AM + PM | +63,135 | +2,525 | -14,935 | -9,599 | 52% | 24,151 | -9,821 / +751 / +17,678 | 48% |
| WHOLE BOOK, no pair | +42,834 | +1,713 | -33,234 | -10,008 | 48% | 63,060 | -22,168 / -2,302 / +30,707 | 52% |
| WHOLE BOOK, with pair | +68,232 | +2,729 | -21,065 | -10,008 | 48% | 43,687 | -15,927 / -800 / +26,441 | 52% |
READ: the pair adds +24.9k over the 58 days (+1.2k to +3.4k a night shifted from the worst nights: whole-book worst day -39.4k -> -36.5k; over the last 25 days worst day -33.2k -> -21.1k and daily drawdown 63k -> 44k) and is consistent with EX-GATE's KC10 pair delta (+27.5k on 69 nights, +25.0k if the six entries were taken at half). The whole book's worst day is an Asia + NY AM day, and Asia is the largest day-to-day swing (day p10 -26.6k, p90 +29.4k); NY adds a steadier +2.7k a day with worst day -23.3k. In the last 25 days Asia without the pair lost -20.3k while NY earned +63.1k. The share below half of the whole book (38-40%) is lower than NY AM alone (57%) because the Asia and NY P/L peaks happen at different hours. Small sample (58 days, 25 days): bands, not forecasts; London excluded.
