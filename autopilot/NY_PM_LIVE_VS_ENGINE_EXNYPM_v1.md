# NY_PM_LIVE_VS_ENGINE_EXNYPM_v1: NY PM, live trades 2026-11-23 .. 12-11 against the engine (EX-NYPM, 14 Dec 2026 ~02:00Z). Base: EXGATE_LIVE_VS_ENGINE_v1.txt (K15 engine, twins = same book and side within 300 s). Live log ~/box-trades-public/trades_NQ.csv (69 NY PM trades, builds v22 .. v153); engine entries = the step-table base trades (K10 lots) of the same cell. Script live_vs_engine_np.py; table live_vs_engine_NY_PM.csv.
## What the engine fires and what live did (overlap window: live log start 11-23 23:00Z .. engine tape end 12-09)
The engine NY PM cell fires ONE book in this window, NP-DELTA: 31 entries (+6.4k at K10 lots). Why only one: the engine's entry events for the other three research books end earlier (last engine entry NP-DOW 2026-11-11, KO-NPA04 11-13, NP-BOND 11-03), so DOW / BOND / KO-NPA04 have no engine row after those dates although live ran them (DOW 14, BOND 2, KO-NPA04 2 in the window): an engine-side gap, not a live rule; EX-GATE should check whether those event files simply stop. NP-WICK: no engine book and no live trade in the log window.
| NP-DELTA engine entries (31) | count |
|---|---|
| live twin | 1 (11-24 18:30:32, live 3 lots vs engine 4) |
| half-day 2026-11-27 (engine enters 17:18 and 18:05 UTC, after the 13:00 ET early close; live had no NY PM trades that day) | 2 |
| live took some other NY PM trade that was still open at the entry time | 4 |
| live idle (nothing open, no DELTA trade) | 24 |
Live NP-DELTA trades by date: 3 on 11-24 (v22), then NONE from 11-25 through 12-09 (builds v34 .. v118), then 6 on 12-10 (v124 .. v135, 18 base lots) and 5 on 12-11 (v152t, v153). So the main reason for "engine fires, live skipped" is that NP-DELTA was not running in the live panel from 11-25 until the v126 build on 12-10: 28 of the 31 engine entries fall in that gap (the 24 + 4 above). It is a panel/build change, not a rule inside a run. The live NP-DELTA 12-10 / 12-11 trades (11 trades, +29.1k gross incl. one 18-lot Target +21.6k) have no engine twin because the tape ends 12-09.
## Live trades by book (log window), and lots against the base plan
| book | live trades | mean lots | mean base lots | live gross |
|---|---|---|---|---|
| NP-DELTA | 14 | 5.9 | 13.7 | +32.7k |
| NP-DOW | 17 | 4.8 | 12.4 | +14.8k |
| NP-ATR (not in the engine) | 12 | 3.3 | 6.7 | -15.2k |
| KO-NPA02 (not in the engine) | 13 | 6.6 | 13.2 | -12.8k |
| NP-MACD (not in the engine) | 6 | 2.7 | 3.0 | -11.4k |
| KO-NPA04 | 3 | 2.7 | 5.3 | +1.7k |
| KO-NPA10 (not in the engine) | 2 | 6.0 | 8.0 | +7.9k |
| NP-BOND | 2 | 1.0 | 4.0 | +2.5k |
Lots: live trades at roughly half the base plan in most trades (mean lots about 0.4 to 0.5 of base_lots: the live start-half / clip / zone-half layers are not in the engine's K15 plain cell: the engine's lots = K15 plan, live = base_lots x the live sizer), which alone makes the dollar comparison unlike for unlike. Not proven per trade: the log shows lots and base_lots, not which sizer layer cut them.
## Answer to "which NY PM books does the engine fire but live skipped, and why"
- NP-DELTA: 28 of 31 because the book was off in live from 11-25 to 12-09 (builds v34 .. v118); 2 on the 11-27 half-day (live skipped the early-close session; the engine did not); 1 twin.
- NP-DOW, NP-BOND, KO-NPA04: no engine entries after 11-03 .. 11-13 (engine gap); live fired them.
- NP-WICK: neither fires in the window.
- Live rules that are not in the engine and were not isolated here (clip, zone half, locks, opening-range halves): the log cannot separate them from the on/off book changes; 4 of the 31 engine DELTA entries coincide with another live NY PM trade still open (possible lock), 24 had nothing open at all.
## Consequence for the V9 cut (v163)
The live NY PM population in the window is dominated by DOW (17), DELTA (14, 11 of them after 12-10) and books that are not in the model (ATR, KO-NPA02, MACD, NPA10). The V9 cut model was trained on DELTA, DOW, BOND and KO-NPA04 entries only: on the live trades of the other four books it scores inputs it never saw (score distribution check below). Recommend that the live cut acts on those four books only (the relay's book_codes already limit it: KO-NPA04, NP-BOND, NP-DELTA, NP-DOW).
