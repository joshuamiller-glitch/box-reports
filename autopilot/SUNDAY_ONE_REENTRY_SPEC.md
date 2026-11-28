# SUNDAY ONE-RE-ENTRY SPEC (ASIA) (W-SUNDAY-MX)

Result of the rule on the Asia build (exact engine, 42 months): max DD -$51k (build -$67k, as sent -$61k), income $1.066M (build $1.079M), give-back losers 259 (build 333, as sent 514), full stops 1,089 (build 1,273). Code: code/th_sunday/mx_algo.py (mode one_new_extreme, sesskey true, start 18:00); sets TL3_DX_AS_R6_BUILD (without) and TL3_DX_AS_R6_BUILD_ONE (with).

## Exact definition (as coded)
1. SCOPE: applied separately to each of the three Asia books (AS-NR7, AS-RSI, AS-VWAPBRK), each with its own state. State per book: (session key, side of its last ratcheted-stop exit, used flag).
2. FIRST ENTRY: any entry of the book in a session when no ratcheted-stop exit has happened yet in that session (the book has no state) is not touched, whatever happened before it (wins, losses, other exits).
3. WHAT ARMS THE RULE: only a trade of the book that closes on its RESTING STOP after the exit manager (tr / g ratchet) has moved that stop at least once (exit name Stop, ratcheted). Not armed by: a full stop at the original stop level, a target, a market exit of a manager or loss key (ExAlgoAll_*), the bell flatten (UWTime), a policy exit, or a stop moved only by the live profit lock LK (ev_profit lock; it does not set the ratchet flag). Win or loss does not matter (a ratcheted stop can close at a small loss or a profit). Arming stores the side of that exit; a later ratcheted exit of the other side REPLACES the stored side (the used flag is kept inside the same session).
4. RE-ENTRY: after arming, any new signal of the SAME side as the stored side in the same session is a re-entry. Signals of the other side are free and do not clear the state.
5. NEW SESSION EXTREME: a re-entry is allowed only when, at the signal second, the last NQ trade print (print level, not a bar close, no margin) is at or beyond the highest print (for a long) / lowest print (for a short) of all NQ prints since the session start (18:00 ET of the session day) up to and including that print. Equal counts. Longs need the session high, shorts the session low.
6. ONE PER SESSION: the first allowed re-entry sets used = 1. After that every same-side signal of that book in that session is refused (state stays until the session ends, also after the re-entry trade has exited).
7. REFUSED SIGNALS: the signal is dropped on its own (no order, no queue, no memory). The next same-side signal is judged afresh at its own second, so a refused signal does not become valid later when the extreme is made; only a LATER signal can use the extreme. Refused signals are not skipped "for the rest of the session": only while the rule above says so (state armed and the signal is not at the extreme, or the one re-entry is used).
8. SESSION BOUNDARY: session day key = (ET time - 18:00).date, so one session = 18:00 ET to the next 18:00 ET (Asia trades 18:00 to 02:00 ET; entries after midnight belong to the session that began the evening before). The state and the extreme restart at 18:00 ET each day.
9. RESTART (live build): the state is held in memory in the engine run; it is not persisted. A live implementation must rebuild it after a restart from the book fills since 18:00 ET: find the book last trade that closed on a ratcheted stop (exit price better than the original stop level by more than the stop slippage, or any stop exit after a logged ratchet move), take its side, count same-side entries after it (used = 1 if any), and recompute the session high / low from the NQ prints since 18:00 ET. If that cannot be rebuilt, refuse same-side signals until the next 18:00 ET (the conservative choice).

## Vectors (any month, newest first; engine rows: ONE set trades; extreme check from the 1-s NQ tape: the engine tests every print, the tape sees the last print and the high / low of each second, so a case within about one tick can differ)

### ALLOWED: first (MF2 AS-RSI), SHORT 3 lots
Prior trade of the book exited on its ratcheted Stop at 2026-03-30 19:08:45 ET (epoch s 1774912125) at 23036.42, gross $1980 (original stop level 23129.42). Same-side signal at 2026-03-30 20:12:22 ET (epoch s 1774915942). Session start 2026-03-30 18:00 ET (epoch s 1774908000). At the signal second: last print 23016.00, session low 23014.00, distance to the extreme 2.00 pts -> NOT at the extreme. Engine ONE row: the re-entry trade EXISTS (allowed). The engine tests its own print array (s.px) and judged the extreme made; the 1-s table shows 2.00 pts from it, so the live build must test on the live last-trade print stream, at print level, not on 1-s bars.
```csv
ts_s,et,last,session_high,session_low
1774908000,18:00:00,23118.12,23118.12,23118.12
1774912124,19:08:44,23033.5,23147.75,23021.25
1774912125,19:08:45,23032.25,23147.75,23021.25
1774912185,19:09:45,23035.0,23147.75,23021.25
1774912425,19:13:45,23039.0,23147.75,23021.25
1774915912,20:11:52,23028.25,23147.75,23021.25
1774915937,20:12:17,23027.75,23147.75,23021.25
1774915941,20:12:21,23014.0,23147.75,23014.0
1774915942,20:12:22,23013.75,23147.75,23012.5
```

### REFUSED: a refused re-entry (MF1 AS-NR7), LONG 3 lots
Prior trade of the book exited on its ratcheted Stop at 2026-09-30 20:05:11 ET (epoch s 1790813111) at 30795.00, gross $1590 (original stop level 30715.25). Same-side signal at 2026-09-30 20:40:08 ET (epoch s 1790815208). Session start 2026-09-30 18:00 ET (epoch s 1790805600). At the signal second: last print 30744.50, session high 30825.00, distance to the extreme 80.50 pts -> NOT at the extreme. Engine ONE row: the build trade at this signal is MISSING (refused).
```csv
ts_s,et,last,session_high,session_low
1790813110,20:05:10,30797.25,30825.0,30795.75
1790813111,20:05:11,30795.5,30825.0,30795.5
1790813171,20:06:11,30794.5,30825.0,30787.25
1790813411,20:10:11,30794.38,30825.0,30782.0
1790815178,20:39:38,30742.5,30825.0,30724.75
1790815203,20:40:03,30743.38,30825.0,30724.75
1790815207,20:40:07,30744.62,30825.0,30724.75
1790815208,20:40:08,30746.25,30825.0,30724.75
```

### NO RE-ENTRY SESSION: session 20260826 (18:00 ET 20260826 to the next day): 6 trades in both sets, no ratcheted-stop exit, so the rule never armed and the ONE set equals the build
| book | side | lots | entry ET | exit ET | exit | gross |
|---|---|---|---|---|---|---|
| AS-VWAPBRK | SHORT | 3 | 08-26 18:04:51 | 18:35:02 | Stop | $-2470 |
| AS-NR7 | LONG | 3 | 08-26 18:36:03 | 20:15:23 | Stop | $-2335 |
| AS-VWAPBRK | SHORT | 3 | 08-26 22:07:54 | 23:24:57 | Stop | $-2635 |
| AS-NR7 | SHORT | 3 | 08-26 22:44:03 | 23:24:41 | Stop | $-2310 |
| AS-NR7 | LONG | 2 | 08-27 00:20:03 | 00:39:59 | Stop | $-1600 |
| AS-NR7 | SHORT | 6 | 08-27 01:04:03 | 02:00:01 | UWTime | $4755 |

