
## LEAD TO JOSH (EX-LON, KO_LNC08, order 20:30Z) - posted 19:25Z box clock
VERDICT: (a) SAME BOOK, BAD RUN on the two matched trades, with TWO filter-input disagreements (one engine-only winner, one live-only loser) that I cannot settle without live's signal / block lines; (d) mild: the last 3 months are negative on the chain; TONIGHT: LEAVE (1-4 lots, -7.0k).
1. Live vs engine (corrected chain; book live from 12-03 08:10):
| live (UTC) | side / lots | live fill -> exit / result | engine | status |
|---|---|---|---|---|
| 12-03 08:10:07 | long 1 | 27519.25 stop -120.25 | 27519.25 / -120.30 | MATCHED (all filters pass: ema500 ok, vr800 0.947 <= 1.0, adx_di +1) |
| 12-03 09:19:30 | (live flat, took nothing) | - | SHORT, entry 27394.25 -> target 27273.75, +120.00 | ENGINE-ONLY WINNER: engine passes every filter: ema500 ok, vr800 = 0.957 vs cap 1.0 (4% margin), B_adx_di -1 ok, bar delta -60; live did not trade: reason not visible to me |
| 12-04 10:54:32 | short 1 | 27109.00 stop -120.50 | NO EVENT | LIVE-ONLY LOSER: engine blocked by B_adx_di = +1 (bullish; a short needs -1); ema500 ok, vr800 0.976 ok, bar delta -46; live took it, so live's adx_di state was not +1 |
| 12-08 11:25:27 | long 4 | 26660.88 bell -27.50 | 26658.25 / -23.55 | MATCHED (live entry 2.6 pts worse; bell exit) |
2. Engine at live lots over the days since go-live: -2.4k, +2.4k (the winner live skipped), -1.9k = -1.9k; live -7.0k (3 trades): the gap -5.1k = the skipped +2.4k winner + the live-only -2.4k loser + fills (-0.3k). P(0 wins in 3 | 0.531) = 0.10 (0.14 at the last-6-month win rate 0.48).
3. The two disagreements are marginal filter inputs, not tested-spec differences by themselves: vr800 0.957 against a cap 1.0 (live's ATR800 seeded from the first bar of its loaded 30 days, relay answer 7) and the ADX / DI state (bullish in the engine, not bullish live). To settle: the live LNC08 signal / block lines for 12-03 09:19 and 12-04 10:54 (what vr, adx and ema500 live printed).
4. Decay (corrected chain, per lot per trade): history to 2026-08 n 471 win 0.531 +192; last 12 months n 168 win 0.518 +211; last 6 months n 75 win 0.48 +124 (+9.3k); last 3 months n 32 win 0.406 -116 (-3.7k); pass-60 knock-out TRUE (P0 +9.3k, P1 +26.1k, P2 +17.2k) but P0 is the weakest of the three. Mild weakening, not yet a decay.
5. Tonight: leave KO_LNC08; ask the relay for the two live lines above.
