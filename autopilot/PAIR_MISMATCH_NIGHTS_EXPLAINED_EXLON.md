# PAIR MISMATCH NIGHTS EXPLAINED (EX-LON, 12 Dec 2026; the four nights where my tape pair differs from EX-GATE KC10 per-night counts: 20 Nov, 14 Oct, 17 Nov, 24 Nov (day labels); my tape = chain, EX-GATE trades file = EXGATE_PAIR60KC10_pernight_trades_v1.csv with his book CODES (B1, MF2, ...) and entry times; matched by entry time within 3 s)

## 2026-11-20 (session key 2026-11-19): my counted stops 7; my dropped 10 halved 4; exact dropped 13 halved 1
counted stop exits (mine, UTC): KO-FIB 23:38:51 -31 pts (stop 30), KO-FIB 00:08:22 -28 pts (stop 30), AS-FADE 00:09:37 -45 pts (stop 45), KO-RVWB 00:30:01 -60 pts (stop 60), KO-FIB 02:22:14 -30 pts (stop 30), KO-FIB 03:31:39 -28 pts (stop 30), KO-FIB 04:00:23 -28 pts (stop 30)
| entry UTC | exact says | tape book | my pair says |
|---|---|---|---|
| 00:09:53 | dropped | KO-RVWB | dropped |
| 00:30:26 | dropped | AS-FADE | dropped |
| 00:30:50 | dropped | KO-FIB | dropped |
| 01:07:03 | dropped | AS-FADE | dropped |
| 01:08:01 | dropped | AS-FADE | dropped |
| 01:11:12 | dropped | AS-FADE | dropped |
| 02:15:35 | dropped | AS-FADE | halved |
| 02:16:30 | dropped | KO-FIB | halved |
| 02:22:58 | dropped | AS-FADE | dropped |
| 02:35:53 | dropped | KO-RVWB | dropped |
| 03:25:08 | halved | AS-FADE | halved |
| 03:26:02 | dropped | KO-FIB | halved |
| 03:55:25 | dropped | KO-FIB | dropped |
| 04:09:46 | dropped | AS-FADE | dropped |
DIFFERING ROWS (exact vs mine) with seconds since the last counted stop exit before the entry (60-minute boundary = 3600 s) and the price test margin of the counted stops:
- 02:15:35 exact dropped; mine halved; count of my counted stops before it 4; seconds since the last counted stop exit 6334.0
- 02:16:30 exact dropped; mine halved; count of my counted stops before it 4; seconds since the last counted stop exit 6389.0
- 03:26:02 exact dropped; mine halved; count of my counted stops before it 5; seconds since the last counted stop exit 3828.0
stop-order exits with last price between 0.8 and 1.2 x stop (price-test sensitivity): KO-FIB 23:38:51 1.04 of stop (counted), KO-FIB 00:08:22 0.93 of stop (counted), AS-FADE 00:09:37 1.01 of stop (counted), KO-RVWB 00:30:01 1.00 of stop (counted), KO-FIB 02:22:14 1.02 of stop (counted), KO-FIB 03:31:39 0.95 of stop (counted), KO-FIB 04:00:23 0.94 of stop (counted)
stop-order exits NOT counted at 0.5-0.9 x stop (the lock exits after a half): AS-FADE 23:47:29 0.50, AS-FADE 01:08:35 0.53

## 2026-10-14 (session key 2026-10-13): my counted stops 3; my dropped 6 halved 3; exact dropped 7 halved 2
counted stop exits (mine, UTC): KO-FIB 23:20:38 -28 pts (stop 30), AS-FADE 00:11:21 -44 pts (stop 45), KO-RVWB 00:11:59 -60 pts (stop 60)
| entry UTC | exact says | tape book | my pair says |
|---|---|---|---|
| 00:16:15 | dropped | KO-FIB | dropped |
| 00:28:41 | dropped | KO-RVWB | dropped |
| 00:30:09 | dropped | AS-RSI | dropped |
| 00:41:53 | dropped | AS-PNF | dropped |
| 00:44:02 | dropped | KO-FADE | dropped |
| 01:06:42 | dropped | AS-FADE | dropped |
| 01:31:10 | halved | AS-PNF | halved |
| 01:58:01 | dropped | AS-FADE | halved |
| 05:46:26 | halved | KO-RVWB | halved |
DIFFERING ROWS (exact vs mine) with seconds since the last counted stop exit before the entry (60-minute boundary = 3600 s) and the price test margin of the counted stops:
- 01:58:01 exact dropped; mine halved; count of my counted stops before it 3; seconds since the last counted stop exit 6362.0
stop-order exits with last price between 0.8 and 1.2 x stop (price-test sensitivity): KO-FIB 23:20:38 0.95 of stop (counted), KO-RVWB 00:11:59 1.00 of stop (counted), AS-FADE 00:11:21 0.98 of stop (counted)
stop-order exits NOT counted at 0.5-0.9 x stop (the lock exits after a half): none

## 2026-11-17 (session key 2026-11-16): my counted stops 7; my dropped 8 halved 4; exact dropped 9 halved 3
counted stop exits (mine, UTC): AS-FADE 23:03:29 -45 pts (stop 45), KO-FIB 00:16:38 -30 pts (stop 30), AS-FADE 00:41:16 -44 pts (stop 45), AS-FADE 02:56:21 -45 pts (stop 45), AS-FADE 03:44:35 -45 pts (stop 45), KO-FIB 04:20:00 -30 pts (stop 30), KO-FIB 05:25:17 -29 pts (stop 30)
| entry UTC | exact says | tape book | my pair says |
|---|---|---|---|
| 00:56:14 | dropped | AS-FADE | dropped |
| 01:12:14 | dropped | KO-RVWB | dropped |
| 01:12:16 | dropped | KO-FIB | dropped |
| 01:21:22 | dropped | AS-RSI | dropped |
| 01:42:27 | dropped | AS-FADE | halved |
| 01:47:53 | halved | AS-FADE | halved |
| 01:48:02 | halved | KO-FADE | halved |
| 02:38:47 | halved | AS-FADE | halved |
| 03:14:27 | dropped | AS-FADE | dropped |
| 03:36:41 | dropped | AS-FADE | dropped |
| 04:17:02 | dropped | KO-FIB | dropped |
| 05:19:06 | dropped | KO-FIB | dropped |
DIFFERING ROWS (exact vs mine) with seconds since the last counted stop exit before the entry (60-minute boundary = 3600 s) and the price test margin of the counted stops:
- 01:42:27 exact dropped; mine halved; count of my counted stops before it 3; seconds since the last counted stop exit 3671.0
stop-order exits with last price between 0.8 and 1.2 x stop (price-test sensitivity): AS-FADE 23:03:29 0.99 of stop (counted), KO-FIB 00:16:38 0.98 of stop (counted), AS-FADE 00:41:16 0.98 of stop (counted), AS-FADE 02:56:21 1.01 of stop (counted), AS-FADE 03:44:35 1.00 of stop (counted), KO-FIB 04:20:00 1.00 of stop (counted), KO-FIB 05:25:17 0.97 of stop (counted)
stop-order exits NOT counted at 0.5-0.9 x stop (the lock exits after a half): AS-FADE 23:05:08 0.68, AS-FADE 01:04:29 0.50

## 2026-11-24 (session key 2026-11-23): my counted stops 4; my dropped 4 halved 4; exact dropped 5 halved 3
counted stop exits (mine, UTC): AS-FADE 00:34:44 -44 pts (stop 45), AS-FADE 00:43:26 -45 pts (stop 45), AS-FADE 02:10:14 -44 pts (stop 45), AS-RSI 03:26:53 -59 pts (stop 60)
| entry UTC | exact says | tape book | my pair says |
|---|---|---|---|
| 02:10:58 | dropped | AS-FADE | dropped |
| 02:18:02 | dropped | KO-FADE | dropped |
| 02:53:28 | dropped | AS-FADE | dropped |
| 02:59:58 | dropped | KO-RVWB | dropped |
| 03:15:15 | halved | AS-RSI | halved |
| 05:01:46 | halved | KO-FIB | halved |
| 06:04:17 | halved | AS-FADE | halved |
| 06:50:52 | dropped | KO-RVWB | halved |
DIFFERING ROWS (exact vs mine) with seconds since the last counted stop exit before the entry (60-minute boundary = 3600 s) and the price test margin of the counted stops:
- 06:50:52 exact dropped; mine halved; count of my counted stops before it 4; seconds since the last counted stop exit 12239.0
stop-order exits with last price between 0.8 and 1.2 x stop (price-test sensitivity): AS-FADE 00:34:44 0.97 of stop (counted), AS-FADE 00:43:26 1.00 of stop (counted), AS-FADE 02:10:14 0.98 of stop (counted), AS-RSI 03:26:53 0.99 of stop (counted)
stop-order exits NOT counted at 0.5-0.9 x stop (the lock exits after a half): KO-FADE 02:27:38 0.50

## FINDINGS (EX-LON; the four nights, six entries: 20 Nov 02:15:35 and 02:16:30 and 03:26:02 UTC, 14 Oct 01:58:01, 17 Nov 01:42:27, 24 Nov 06:50:52; in every case the EXACT engine DROPS the entry and my tape HALVES it)
1. NOT the 60-minute boundary: the seconds since my last counted stop at the six entries are 6334, 6389, 3828 (03:26:02 vs the stop at 02:22:14), 6362, 3671 and 12239 s: none within 1 s of 3600 (the nearest are 71 s and 228 s after it; 17 Nov 01:42:27 vs the AS-FADE stop exit 00:41:16).
2. NOT the same-second rule: no stop exit falls within the second of any of the six entries.
3. NOT the price test at the threshold: the counted stops on those nights have exit prices at 0.93-1.04 x stop; the uncounted stop-order exits near the six entries sit at 0.46-0.53 x stop (AS-FADE runner stopped at the -0.5 R lock after the half: 20 Nov 01:21:27 -20.5 pts, 14 Oct 01:25:04 -21.8, 17 Nov 01:04:29 -22.5, 24 Nov 06:20:22 -21.0) and one time exit at 0.88 x stop (KO-RVWB UWTime 02:38:36 on 20 Nov): none is between 0.88 and 0.9 except that one.
4. THE PATTERN: each of the six entries has, within 60 minutes before it, a stop-order exit of an AS-FADE runner at the lock (about 0.5 x stop) or the KO-RVWB time exit at 0.88: i.e. EX-GATE's engine behaves as if that exit counted. I tested the natural alternative reading 'at least 0.9 x the stop IN FORCE after the half (the lock distance: AS-FADE 22.5, KO-RVWB 30, AS-PNF 22.5)': it OVERCOUNTS (dropped 253 vs exact 159) and matches only 33 of 62 nights (strict original-stop rule 58 of 62, word-only 8 of 62): REJECTED.
5. WHAT REMAINS: on two nights (20 Nov, 14 Oct) EX-GATE has re-sequenced new entries (n_new 2 and 3) that are not in my tape and can add counted stops; on the other two (17 Nov, 24 Nov) n_new = 0. The likeliest cause on all four is that the engine's exit price for runner legs (the last exit by the stop order) differs from my IMPLIED runner price (derived from the average exit and the partial) by a few points, which moves a stop-order exit across 0.9 x stop; or the engine clock for the 60 minutes starts from a different exit time. This cannot be decided from the tape: it is a SPEC-CHECK for EX-GATE, not a spec ambiguity in the rule text (the rule line stands: count = last exit by the stop order AND price >= 0.9 x the book stop against the FIRST entry price; boundary exclusive: blocked while stop_exit < signal < stop_exit + 3600 s; a signal at exactly +3600 s is allowed at half).
REQUEST TO EX-GATE: for the four nights (20 Nov, 14 Oct, 17 Nov, 24 Nov labels) list EVERY counted stop in his engine (book, trade entry time, exit second, exit price, first entry price, ratio exit / stop) and the pause windows he applied; or just confirm for these six entries which stop opened the pause (book and exit time). If the stop is an AS-FADE runner exit at about 0.5 x stop or the KO-RVWB time exit at 0.88, the engine counts it and the spec line needs the word 'the stop order' to include the lock stop order with its price compared against the first entry, i.e. the rule is not strict 0.9 x the book stop for the half-managed books: in that case tell the relay which.
THE EXACT LINE THE RELAY CODES (unchanged until EX-GATE answers): counted stop = the trade's LAST exit was by the stop ORDER and its price was at least 0.9 x the book's stop (the original stop distance, e.g. AS-FADE 45 points) against the FIRST entry price; time, target, trail, manual and model exits never count; blocked while stop_exit < signal_second < stop_exit + 3600 s, a signal at exactly stop_exit + 3600 s is allowed at half; the half applies while the count of counted stops is 3 or more.
