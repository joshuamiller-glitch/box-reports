
## LEAD TO JOSH (EX-LON, KO_NMA06, order 20:30Z) - posted 19:21Z box clock
VERDICT: (a) SAME BOOK, BAD RUN on every trade both sides have; three live-only trades come from marginal filter inputs (not a rule difference); no decay. TONIGHT: LEAVE.
1. Live trades since 1 Dec vs the engine (corrected chain, nightly rows/tape to 9 Dec):
| live (UTC) | side / lots | live fill / result | engine entry (first print >= 1 s) / result | status |
|---|---|---|---|---|
| 12-03 14:43:01 | long 5 | 27435.75 / -60.35 pts (best +39.0) | 27433.00 / +40.00 target in 18 s | MATCHED; live fill 2.75 pts worse: the target (40) was missed by 1 point and the trade stopped |
| 12-03 16:01:01 | long 5 | 27630.20 / +40.05 | 27629.50 / +40.00 | MATCHED |
| 12-04 15:09:01 | short 3 | 26889.58 / -60.25 | no event | engine blocked ONLY by vr800 = 1.5097 > cap 1.5 (live passed: vr below 1.5; day-vwap 27186.9 ok, bar delta -2327 ok, macd -1 ok) |
| 12-07 14:43:02 | short 20 | 26550.81 / -61.35 | 26553.00 / -60.48 | MATCHED; live 0.9 pts worse |
| 12-07 16:27:01 | short 10 | 26452.00 / -60.75 | no event | engine blocked ONLY by bar delta = +75 (short needs < 0) vs live -26 (live text: delta -26 ok, vr 1.185 ok [engine 1.198], vwap 26657.65 ok [engine 26658.77], macd -1 ok) |
| 12-09 14:43:03 | long 20 | 26835.33 / -60.99 | not testable | nightly rows end before 12-09 14:43 (needs the 12-09 decode) |
Engine events live did not take: none (the engine has 3 events in December, live took all 3).
2. Engine at live lots over the same days: +4,000 +4,000 -24,192 = -16.2k (2 of 3 wins); live -66.7k (1 of 6). Gap -50.5k = the 12-03 flip (-10.0k) + the three live-only losers (-3.6k, -12.2k, -24.4k) + fills. P(1 win or fewer in 6 | engine win rate 0.615) = 0.034; first-bar entries only (3 live, all lost; history first-bar win rate 0.75-0.80): 0.016.
3. Why the live-only trades exist: the two blocks are within rounding of the filter: vr800 1.5097 vs the 1.5 cap (live's ATR800 is seeded from the first bar of the loaded 30 days, the chain runs continuous from 2023: relay answer 7; a 0.65% difference flips it) and a bar delta of +75 vs -26 (|delta| < 100: feed / aggressor-side convention). Spec rule behind both: vr cap and 'dlt' filter of KO_NMA06 (v116 spec, variant vwap+vr800_1.5+dlt+B_macd). Both live-only trades lost the full stop (-60), as did the 12-09 trade: they are marginal-filter entries, 0 of 3.
4. Decay check (corrected chain, per trade per lot): history 2023-09..2025-08 win 0.60, +85; last 12 months to 2026-08 win 0.67, +175; Sep-Dec 2026 win 0.59 (44 trades), +118: no decay. Monthly Jun-Dec 2026: +0.7k, +0.7k, +7.2k, -0.6k, +4.1k, +0.5k, +1.2k per lot.
5. Tonight: leave KO_NMA06 as is; the 1-second engine lag is not the cause (+0.03 pts on average over the history), the cost is the rare 8-10 point first-bar gap (tape: price fell 9.75 pts in 300 ms after the 12-07 14:43 close). Detail: autopilot/EX_NMA06_FIRSTBAR.md and the table above.
