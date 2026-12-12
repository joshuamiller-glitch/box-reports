# AL PAIR LIVE REPLAY (EX-LON, 12 Dec 2026): the live public trades through the reference machine

LIVE REPLAY THROUGH THE REFERENCE MACHINE (EX-LON; public file LIVE550_TRADES_TAPE_BEST_WORST.csv, the six cluster books, Asia nights 24 Nov - 11 Dec 2026; signals = the live fills at their live lots (live lots already carry the live sizers and no cap / clip); pause 30 min, count 3, strict stop = last exit price >= 0.9 R against the first entry price; PAIR acts: blocked = the live trade would not exist, halved = lots_pair vs live lots; effects are in live gross dollars of the affected trades (halved: half of the result); NOT a re-run of the build: a tape of what the rule would have touched):
| night (session key) | cluster trades | strict stops | armed (count >= 3) | blocked signals (ET, book, min after last stop, live result) | halved entries (ET, book, lots live -> pair, live result) | effect on the live result of the blocked trades (+ = saved, - = winners removed) | effect of halving (half of the live result of the halved trades; + = saved) |
|---|---|---|---|---|---|---|---|
| 2026-11-23 | 2 | 0 | no | none | none | 0 | 0 |
| 2026-11-24 | 18 | 3 | yes | 24 Nov 20:41 AS-PNF 10 min +1405; 24 Nov 20:34 AS-FADE 3 min +900; 24 Nov 20:49 AS-PNF 18 min +1330; 24 Nov 20:43 AS-RSI 12 min +3600 | 24 Nov 23:50 AS-RSI 3->2 +3605 | -7235 | -1802 |
| 2026-11-25 | 5 | 0 | no | none | none | 0 | 0 |
| 2026-11-26 | 4 | 0 | no | none | none | 0 | 0 |
| 2026-11-29 | 2 | 0 | no | none | none | 0 | 0 |
| 2026-11-30 | 5 | 1 | no | none | none | 0 | 0 |
| 2026-12-01 | 3 | 1 | no | none | none | 0 | 0 |
| 2026-12-02 | 4 | 3 | yes | none | none | -0 | +0 |
| 2026-12-03 | 7 | 5 | yes | none | 03 Dec 20:08 KO-FIB 3->2 -1825; 03 Dec 21:11 KO-FIB 3->2 +7195; 04 Dec 00:32 KO-FIB 3->2 -1800; 04 Dec 01:49 KO-FIB 3->2 +1425 | -0 | -2498 |
| 2026-12-06 | 6 | 5 | yes | 06 Dec 22:21 KO-FIB 21 min -7405 | 06 Dec 21:35 KO-FIB 12->6 -7435 | +7405 | +3718 |
| 2026-12-07 | 7 | 5 | yes | 07 Dec 20:28 KO-FADE 14 min -4880; 07 Dec 21:24 KO-FADE 23 min +9595 | 07 Dec 21:00 KO-FIB 12->6 +28810; 07 Dec 22:52 KO-FIB 12->6 -7365 | -4715 | -10722 |
| 2026-12-08 | 2 | 1 | no | none | none | 0 | 0 |
| 2026-12-09 | 5 | 3 | yes | none | none | -0 | +0 |
| 2026-12-10 | 30 | 4 | yes | 10 Dec 22:45 AS-FADE 3 min -1495; 10 Dec 23:00 AS-FADE 17 min +395; 10 Dec 23:10 AS-PNF 28 min +4280 | 10 Dec 23:55 AS-FADE 3->2 -1395; 11 Dec 00:01 AS-FADE 3->2 -2790; 11 Dec 00:00 AS-PNF 9->5 +4200; 11 Dec 00:00 KO-FIB 9->5 +7625; 11 Dec 01:11 KO-RVWB 18->9 -13945; 11 Dec 01:47 AS-FADE 3->2 -1365 | -3180 | +3835 |
TOTAL: 100 cluster trades; 10 blocked, 14 halved; NET EFFECT of the pair on the live cluster result (blocked results taken out, halved results halved; + = the pair would have SAVED that much): -15195 (live cluster result +110695)
READ: the pair would have been armed (count >= 3) on 7 of the 14 Asia nights of the window (24 Nov, 2 / 3 / 6 / 7 / 9 / 10 Dec) and would have touched 6 of them (blocked 10 cluster signals, halved 14 entries); the net effect on the live cluster result is NEGATIVE: -15.2k of +110.7k: 24 Nov -9.0k (four winners blocked, a +3.6k AS-RSI halved), 3 Dec -2.5k (winners halved), 7 Dec -15.4k (the +28.8k KO-FIB runner halved, the +9.6k KO-FADE blocked), 10-11 Dec +0.7k (a -13.9k KO-RVWB halved against blocked winners), 6 Dec +11.1k (a -7.4k KO-FIB blocked, a -7.4k halved). THE LIVE WINDOW CANNOT TEST THE RULE (19 days, three days carry it; live lots carry no cap or clip; the strategy never ran the pair): it shows the rule fires on most nights with 3+ stops and that its cost on this window was dominated by the 7 Dec KO-FIB +28.8k runner the half would have cut.
