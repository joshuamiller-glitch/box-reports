# IR_MANAGEMENT_KEYS (W-SUNDAY-LS, inverted-R track, orders 1908Z + 1911Z): the management-of-the-loser layer, ONE value per key, written down before any scoring

Design goal (1911Z): the far stop is only the safety backstop; a book's management set is picked by FEWEST FULL STOPS first (full stops per 100 trades and per month; aim < 1 per 100), then max DD, then income. Manager code: code/th_ls/ir_mgr.py (class IR, on the dx_algo hook), entry-side gates code/th_ls/dx_algo_ir.py, builder code/th_ls/ir_build.py. Every loser leaves under a NAME (exit_name): ExAlgoAll_<key> or the far stop `Stop` (= FULL STOP when the loss >= 0.75 x the stop).

| key | value (fixed) | definition |
|---|---|---|
| ts | 30 min | time scratch: 30 min after the fill and not at target: in profit / flat -> stop to entry; under water -> leave at market when price is back at entry or better |
| tstop | 60 min | hard time stop: still open 60 min after the fill -> leave at market |
| spd | 60 s, 0.25 R | adverse-speed cut: price moved >= 0.25 x the stop against the trade within the last 60 s and the trade is under water -> leave at market |
| scr | worst -0.4 R, back to -0.1 R | scratch after an adverse move |
| struct | buf 1.0 pt | structure break: price beyond the extreme of the 5 one-minute bars before the signal (low for a long, high for a short) by > 1 pt against -> leave at market |
| xs | k 1.5 sigma | screens: under water by >= 0.1 R and ES, RTY (YM) each >= 1.5 sigma against since entry (2 valid) -> leave at market (xi family starts 2023-09) |
| part | -0.33 R, half the lots | partial cut: at open <= -0.33 x the stop sell half the lots at market (needs >= 2 lots) |
| stuck | 30 min, best < 0.25 R | existing key |
| cutat | 15 min, open <= -0.5 R | existing key |
| cool | 15 min | no entry (any side) within 15 min after a full stop |
| kmax | 2 | no entry after 2 managed losses in the session (ET day from 18:00) |
| dcap | 1 | no entry after 1 full stop that day |
| L1 | part + struct + tstop | layered defence, exits |
| L2 | L1 + xs + cool + kmax + dcap | layered defence + entry-side prevention |
| L3 | L2 + ts + spd | all |
Still to add when the candidate cells exist (W-PLAN-AS): entry-side trend (no fade against a trend day: signed move since the day open >= 0.5 x the session's forecast range) and vol (no entry above 1.5 x the book's causal median volatility) as events filters.
Rows: books that are already inverted-R in the live mix: NY-NODE 90/30, LO-CRUDE 90/30, NP-MACD 90/30, NP-YM 80/40, LO-ZB 120/60; sets TL3_DX_<S>_<tag>_ir_<code>_M (the book's stream on its own bracket, live Trade Health as live) vs the live mix as run; 42 months (xs, L2, L3 from 2023-09).

## EXACT DEFINITIONS AND ORDER OF EVALUATION (addendum 7, 1923Z; code/th_ls/ir_mgr.py, ls_mgr.py, dx_algo_ir.py, th_dynexit/dx_algo.py)
Clock: the manager runs at most ONCE PER SECOND of the engine clock on every open trade of the book (dx_algo: on a print that falls in a new second after the fill second); state = open result in R (R = the trade's stop distance risk0), best / worst open result so far, minutes since the fill (fill = the entry fill), price of this print. Market exits go out at that moment through the engine's market-exit model (LAT_FILL 1.0 s, slippage as the engine's); the far stop stays a resting stop. One action per second; the FIRST rule that fires ends the trade (later rules are not evaluated); every rule fires at most once per trade except the pending time scratch.
ORDER INSIDE THE SECOND (first to last): 1 tstop, 2 ts, 3 scr, 4 spd, 5 struct, 6 part, 7 xs, then the ls_mgr rules cutat, stuck (and, when set, gb / tr / lv / rg / xi, not used in the inverted-R rows). Hook order around it (dx_algo): engine stop / target orders and the live Trade Health of the book first, then the manager; a rule that wants to exit while the engine already has an exit pending is dropped.
1 tstop (60 min): when minutes since fill >= 60 -> market exit, exit_name ExAlgoAll_tstop, winner or loser.
2 ts (30 min): when minutes >= 30: if open >= 0 and not yet done -> stop to entry (action tighten to_R 0.0, resting stop, exit name Stop at a profit or flat); if open < 0 -> pending: the first second after that with open >= 0 -> market exit ExAlgoAll_tscratch.
3 scr (worst -0.4 R, back to -0.1 R): once the worst open result has been <= -0.4 R and the open result is >= -0.1 R again -> market exit ExAlgoAll_scratch.
4 spd (60 s, 0.25 R): open < 0 and the price one minute ago (the stored price of the first second inside the last 60 s) is >= 0.25 x the stop against the trade relative to the current price -> market exit ExAlgoAll_speed.
5 struct (buf 1.0 pt): per-entry structure level STR = lowest low (long) / highest high (short) of the last 5 one-minute bars closed at least 2 s before the signal (file LS_/IR_<S>_<book>_str.parquet column STR); current price beyond STR by more than 1.0 pt against -> market exit ExAlgoAll_struct.
6 part (-0.33 R, half): open <= -0.33 R and lots >= 2 and not yet done -> sell max(1, int(0.5 x lots)) at market (ExAlgoPart), the rest keeps all other rules.
7 xs (1.5 sigma, once per 15 s): open <= -0.1 R and every valid leader of ES, RTY, YM (>= 2 valid; feeds age1s, lag 1 s) has a 5-minute move since the entry second against the trade of >= 1.5 sigma (sigma = std of its 60-s moves over the previous 2 h scaled to the horizon, as XI1) -> market exit ExAlgoAll_screens.
cutat (15 min, 0.5 R): ONE check at the first second after 15 min: open <= -0.5 R -> market exit ExAlgoAll_cutat.
stuck (30 min, 0.25 R): at the first second after 30 min: best open < 0.25 R and open < 0 -> market exit ExAlgoAll_stuck.
ENTRY SIDE (dx_algo_ir.py, checked when the book's next signal arrives): cool 15 = no entry (either side) within 15 min after a FULL STOP (Stop exit at a loss >= 0.75 x the trade's stop); kmax 2 = no entry after 2 managed losses (ExAlgo* exit at a loss) in the same session day (ET day rolled at 18:00); dcap 1 = no entry after 1 full stop in the same session day. A blocked signal is dropped (not delayed) and logged 'REENTRY blocked'.
Every loser leaves under a name: ExAlgoAll_<tscratch|scratch|speed|struct|screens|cutat|stuck|tstop>, ExAlgoPart (partial), Stop = FULL STOP when the loss >= 0.75 x S0 (otherwise a tightened stop), UWTime = session end, EarlyCut = the book's live Trade Health.

## TRAILING KEYS (addendum 9, 1959Z) - ir_mgr.py, one value each, evaluated after the exit keys and before stuck / cutat
| key | value | definition |
|---|---|---|
| step | 25 / 50 / 75 % of the small target -> stop to -0.5 R / -0.25 R / entry | 1a step-in by favourable move: best open profit >= 25% of the target distance T0 -> resting stop to entry - 0.5 stop; >= 50% -> entry - 0.25 stop; >= 75% -> entry (one step per second, only tightens) |
| tstep | every 10 min, 25% of the remaining distance | 1b step-in by time: each 10 minutes the stop moves 25% of its ORIGINAL distance toward entry (to entry after 40 min) |
| chand | 3.0 ATR | 1c bar trail on the BOOK'S OWN bars (xbars of the cell: tc, atr, sl, sh, ln_psar): stop = best price - 3 x ATR of the last closed bar (checked each 5 s, only tightens, only in profit) |
| swing | 1.0 pt | 1c stop behind the last confirmed swing low (long) / high (short) of the book's bars by 1 pt; a swing already broken at that moment = leave at market (the tighten rule) |
| psar | 1.0 pt | 1c stop behind the parabolic-SAR line of the book's bars by 1 pt |
| recov | 0.3 R | 1d after an adverse excursion of >= 0.3 R that recovers to within 0.05 R of entry: stop to 1 tick beyond that excursion's extreme |
| tinst (events with NO target) | 25 % of T0 | 2 trail instead of the fixed target: once the best open profit reaches the small target distance the trail 0.25 x T0 behind the best takes over (persistent resting-stop ratchet); compared with the fixed target on the same signals = the live row |
| runner (events with NO target) | 25 % of T0 | 3 target then runner: at the small-target distance sell half the lots at market (needs >= 2 lots; with 1 lot the whole trade goes straight to the trail), the rest trails 0.25 x T0 behind the best; at live lots 3 / 6 half = 1 / 3 |
| T1 | step + recov + tstep | stack |
| T2 | T1 + swing | stack |
| LT | L1 + T1 + entry side | stack |
## L2 / L3 KEYS (addendum 8, 1957Z) - per-second feed ir_l2_<YYYY-MM>.parquet (ir_l2feed.py from tables/NQ/1s), read at lag 2 s (bucket start + 1 s + 1 s feed lag)
| key | needs | value | definition |
|---|---|---|---|
| imb | L2 (10-level depth) | 10 s, 0.30 | under water and the 10-level imbalance has been against the trade by >= 0.30 in each of the last 10 seconds -> leave at market (exit ExAlgoAll_imbflip) |
| sup2 | L2 | 0.4, 3 s | the resting size at the first 3 levels on the trade's own side (bid for a long) has stayed below 40% of its value at entry (mean of the 3 s before the fill; entry value >= 6 contracts) for 3 s while under water -> leave (ExAlgoAll_support) |
| sup3 | L3 (order-by-order: cancels vs fills) | same + pulled | as sup2 and, over the last 5 s, size CANCELLED on that side exceeds size removed by trades (pulled, not eaten) |
| swp | L3 (sweeps from trades + book messages) | 100 contracts / 5 s | under water and adverse sweep volume (sell sweeps for a long) >= 100 contracts in the last 5 s -> leave (ExAlgoAll_sweep); 100 = about the 99.99th percentile of one second in 2023-04..2024-02 |
| abs2 | L2 | 15 s, 3 ticks | in profit, within 3 ticks (0.75 pt) of the target distance for 15 s without fill, and the opposing size at the first 3 levels is >= 2 x its median of the previous minute -> take at market (ExAlgoAll_absorb); only meaningful with the target kept |
| abs3 | L3 (refills) | same | as abs2 with >= 3 refills in the last 10 s instead of the size test |
| l2tr | L2 | 0.30 | in profit (best >= 25% of T0) and the imbalance against >= 0.30 for 5 s -> stop to entry + 50% of the best (tightens only; loosening when the book supports is not possible with a tighten-only hook and is not tested) |
Target placement in front of resting size (addendum 8 item 5): NOT built. The 10-level table sees only 2.5 pts; targets of 4-30 pts need the MBO wall columns of W-DYNX8 (mbo_cols); W-PLAN-AS / IR2 own placement by size.
## SLEEVE KEYS (addendum 12, 2006Z) in dx_algo_ir.py (entry side): dlcap = daily realised loss cap in R (R = each trade's own stop; scales with lots); dcap = full stops per day; aside = list of the long-target books' tags: no entry while one of them is open in the SAME direction (stand-aside rule; the half-lots version is not built).
