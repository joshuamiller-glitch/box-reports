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


# MATCH VECTORS for xs / tstop / scr (W-SUNDAY-LS; replay of ir_mgr.IR on the engine trade, 1-s NQ tape and the real screen feeds; per-second state; xs moves are side-signed sigma since entry: negative = against the trade)


### xs (NP-YM TL3_DX_NP_MF3_ir_xs_M; value {"xs": [1.5]})

#### xs NP-YM: EXIT (the key fires)
book MF3 SHORT 3 lots, entry 30598.92 at epoch 1790706603 (2026-09-29 18:30:03 UTC); engine exit ExAlgoAll_screens at 30657.83 (epoch 1790707279) ; replay fires at epoch 1790707278: all:screens.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1790706604,30599.0,-0.001,0.0,-0.001,0.0,-0.15,-0.0,-0.0,hold
1790706605,30598.25,0.008,0.008,-0.001,0.0,-0.15,0.1,-0.0,hold
1790706606,30597.5,0.018,0.018,-0.001,0.1,-0.15,-0.0,-0.0,hold
1790707249,30645.25,-0.579,0.221,-0.601,10.8,-1.84,-1.32,-1.76,hold
1790707250,30644.25,-0.567,0.221,-0.601,10.8,-1.84,-1.34,-1.76,hold
1790707251,30646.5,-0.595,0.221,-0.601,10.8,-1.82,-1.31,-1.76,hold
1790707252,30647.25,-0.604,0.221,-0.604,10.8,-1.92,-1.39,-1.76,hold
1790707253,30646.75,-0.598,0.221,-0.604,10.8,-1.96,-1.39,-1.76,hold
1790707254,30648.25,-0.617,0.221,-0.617,10.8,-1.92,-1.38,-1.76,hold
1790707255,30650.75,-0.648,0.221,-0.648,10.9,-1.96,-1.41,-1.76,hold
1790707256,30649.0,-0.626,0.221,-0.648,10.9,-2.04,-1.46,-1.76,hold
1790707257,30649.0,-0.626,0.221,-0.648,10.9,-2.0,-1.42,-1.75,hold
1790707258,30646.5,-0.595,0.221,-0.648,10.9,-2.04,-1.43,-1.75,hold
1790707259,30647.0,-0.601,0.221,-0.648,10.9,-1.95,-1.34,-1.75,hold
1790707260,30649.75,-0.635,0.221,-0.648,10.9,-1.95,-1.36,-1.75,hold
1790707261,30648.25,-0.617,0.221,-0.648,11.0,-2.03,-1.41,-2.35,hold
1790707262,30648.5,-0.62,0.221,-0.648,11.0,-1.95,-1.35,-2.35,hold
1790707263,30649.0,-0.626,0.221,-0.648,11.0,-1.95,-1.38,-2.34,hold
1790707264,30650.5,-0.645,0.221,-0.648,11.0,-1.99,-1.38,-2.34,hold
1790707265,30650.25,-0.642,0.221,-0.648,11.0,-2.03,-1.42,-2.34,hold
1790707266,30651.25,-0.654,0.221,-0.654,11.1,-2.02,-1.42,-2.34,hold
1790707267,30653.0,-0.676,0.221,-0.676,11.1,-2.08,-1.47,-2.34,hold
1790707268,30652.0,-0.664,0.221,-0.676,11.1,-2.1,-1.51,-2.34,hold
1790707269,30653.25,-0.679,0.221,-0.679,11.1,-2.06,-1.49,-2.33,hold
1790707270,30655.75,-0.71,0.221,-0.71,11.1,-2.1,-1.48,-2.33,hold
1790707271,30658.5,-0.745,0.221,-0.745,11.1,-2.14,-1.56,-2.33,hold
1790707272,30657.75,-0.735,0.221,-0.745,11.2,-2.22,-1.61,-2.33,hold
1790707273,30657.25,-0.729,0.221,-0.745,11.2,-2.22,-1.64,-2.33,hold
1790707274,30659.0,-0.751,0.221,-0.751,11.2,-2.18,-1.6,-2.33,hold
1790707275,30659.75,-0.76,0.221,-0.76,11.2,-2.26,-1.66,-2.32,hold
1790707276,30659.5,-0.757,0.221,-0.76,11.2,-2.3,-1.69,-2.32,hold
1790707277,30658.5,-0.745,0.221,-0.76,11.2,-2.29,-1.72,-2.32,hold
1790707278,30658.75,-0.748,0.221,-0.76,11.2,-2.25,-1.72,-2.32,all:screens
```

#### xs NP-YM: FULL STOP (key did not fire)
book MF3 SHORT 3 lots, entry 28071.08 at epoch 1785168003 (2026-07-27 16:00:03 UTC); engine exit Stop at 28150.17 (epoch 1785168663) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1785168004,28081.25,-0.127,0.0,-0.127,0.0,-0.08,-0.06,-0.0,hold
1785168005,28084.75,-0.171,0.0,-0.171,0.0,-0.55,-0.5,-0.0,hold
1785168006,28084.25,-0.165,0.0,-0.171,0.1,-0.71,-0.56,-0.0,hold
1785168635,28143.25,-0.902,0.139,-0.902,10.5,-0.97,-0.55,-1.03,hold
1785168636,28143.5,-0.905,0.139,-0.905,10.6,-1.01,-0.56,-1.03,hold
1785168637,28142.75,-0.896,0.139,-0.905,10.6,-1.01,-0.55,-1.03,hold
1785168638,28144.0,-0.911,0.139,-0.911,10.6,-1.0,-0.54,-1.02,hold
1785168639,28143.5,-0.905,0.139,-0.911,10.6,-1.02,-0.56,-1.02,hold
1785168640,28142.75,-0.896,0.139,-0.911,10.6,-1.0,-0.54,-1.02,hold
1785168641,28140.25,-0.865,0.139,-0.911,10.6,-1.0,-0.54,-1.02,hold
1785168642,28141.5,-0.88,0.139,-0.911,10.7,-1.0,-0.54,-1.02,hold
1785168643,28141.25,-0.877,0.139,-0.911,10.7,-1.01,-0.56,-1.02,hold
1785168644,28141.5,-0.88,0.139,-0.911,10.7,-1.0,-0.54,-1.02,hold
1785168645,28143.25,-0.902,0.139,-0.911,10.7,-1.0,-0.57,-1.02,hold
1785168646,28142.25,-0.89,0.139,-0.911,10.7,-1.0,-0.59,-1.02,hold
1785168647,28142.75,-0.896,0.139,-0.911,10.7,-1.0,-0.6,-1.02,hold
1785168648,28146.5,-0.943,0.139,-0.943,10.8,-1.0,-0.59,-1.02,hold
1785168649,28147.25,-0.952,0.139,-0.952,10.8,-1.02,-0.6,-1.02,hold
1785168650,28146.75,-0.946,0.139,-0.952,10.8,-1.05,-0.6,-1.01,hold
1785168651,28146.0,-0.936,0.139,-0.952,10.8,-1.04,-0.6,-1.01,hold
1785168652,28145.5,-0.93,0.139,-0.952,10.8,-1.04,-0.59,-1.01,hold
1785168653,28148.75,-0.971,0.139,-0.971,10.8,-1.02,-0.6,-1.01,hold
1785168654,28147.25,-0.952,0.139,-0.971,10.8,-1.04,-0.6,-1.01,hold
1785168655,28147.5,-0.955,0.139,-0.971,10.9,-1.04,-0.6,-1.01,hold
1785168656,28147.5,-0.955,0.139,-0.971,10.9,-1.04,-0.6,-1.01,hold
1785168657,28148.75,-0.971,0.139,-0.971,10.9,-1.04,-0.63,-1.01,hold
1785168658,28147.5,-0.955,0.139,-0.971,10.9,-1.06,-0.66,-1.01,hold
1785168659,28149.75,-0.983,0.139,-0.983,10.9,-1.06,-0.66,-1.01,hold
1785168660,28148.0,-0.961,0.139,-0.983,10.9,-1.07,-0.67,-1.01,hold
1785168661,28148.0,-0.961,0.139,-0.983,11.0,-1.04,-0.65,-1.04,hold
1785168662,28148.75,-0.971,0.139,-0.983,11.0,-1.01,-0.65,-1.04,hold
1785168663,28150.0,-0.986,0.139,-0.986,11.0,-1.06,-0.68,-1.04,hold
1785168664,28151.0,-0.999,0.139,-0.999,11.0,-1.06,-0.69,-1.04,hold
```

#### xs NP-YM: NEAR EXIT (under water, key did not fire, no full stop)
book MF3 SHORT 3 lots, entry 30096.33 at epoch 1786735803 (2026-08-14 19:30:03 UTC); engine exit UWTime at 30143.50 (epoch 1786737601) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1786735804,30096.25,0.001,0.001,0.0,0.0,-0.0,0.11,-0.0,hold
1786735805,30095.25,0.014,0.014,0.0,0.0,-0.0,0.11,-0.0,hold
1786735806,30095.0,0.017,0.017,0.0,0.1,-0.0,0.11,-0.0,hold
1786737573,30138.0,-0.521,0.064,-0.521,29.5,-0.06,-1.36,1.57,hold
1786737574,30136.75,-0.505,0.064,-0.521,29.5,-0.06,-1.45,1.57,hold
1786737575,30137.0,-0.508,0.064,-0.521,29.5,-0.12,-1.49,1.57,hold
1786737576,30137.25,-0.511,0.064,-0.521,29.6,-0.12,-1.45,1.57,hold
1786737577,30136.75,-0.505,0.064,-0.521,29.6,-0.12,-1.45,1.56,hold
1786737578,30137.0,-0.508,0.064,-0.521,29.6,-0.12,-1.38,1.56,hold
1786737579,30138.0,-0.521,0.064,-0.521,29.6,-0.12,-1.4,1.56,hold
1786737580,30137.0,-0.508,0.064,-0.521,29.6,-0.12,-1.45,1.56,hold
1786737581,30134.25,-0.474,0.064,-0.521,29.6,-0.06,-1.4,1.56,hold
1786737582,30136.5,-0.502,0.064,-0.521,29.6,0.19,-1.27,1.56,hold
1786737583,30136.75,-0.505,0.064,-0.521,29.7,0.06,-1.36,1.56,hold
1786737584,30138.0,-0.521,0.064,-0.521,29.7,-0.0,-1.32,1.56,hold
1786737585,30136.75,-0.505,0.064,-0.521,29.7,-0.0,-1.36,1.56,hold
1786737586,30139.25,-0.536,0.064,-0.536,29.7,0.12,-1.27,1.56,hold
1786737587,30140.75,-0.555,0.064,-0.555,29.7,-0.12,-1.31,1.56,hold
1786737588,30139.25,-0.536,0.064,-0.555,29.8,-0.31,-1.36,1.56,hold
1786737589,30141.25,-0.561,0.064,-0.561,29.8,-0.19,-1.31,1.56,hold
1786737590,30142.0,-0.571,0.064,-0.571,29.8,-0.31,-1.31,1.56,hold
1786737591,30143.75,-0.593,0.064,-0.593,29.8,-0.31,-1.31,1.56,hold
1786737592,30143.75,-0.593,0.064,-0.593,29.8,-0.37,-1.4,1.56,hold
1786737593,30145.25,-0.611,0.064,-0.611,29.8,-0.49,-1.44,1.56,hold
1786737594,30145.0,-0.608,0.064,-0.611,29.9,-0.49,-1.53,1.56,hold
1786737595,30144.0,-0.596,0.064,-0.611,29.9,-0.43,-1.53,1.56,hold
1786737596,30146.25,-0.624,0.064,-0.624,29.9,-0.37,-1.53,1.56,hold
1786737597,30146.5,-0.627,0.064,-0.627,29.9,-0.49,-1.65,1.56,hold
1786737598,30147.0,-0.633,0.064,-0.633,29.9,-0.55,-1.78,1.56,hold
1786737599,30144.75,-0.605,0.064,-0.633,29.9,-0.55,-1.87,1.56,hold
1786737600,30144.25,-0.599,0.064,-0.633,29.9,-0.36,-1.71,1.54,hold
1786737601,30145.0,-0.608,0.064,-0.633,30.0,-0.36,-1.67,0.8,hold
1786737602,30144.5,-0.602,0.064,-0.633,30.0,-0.42,-1.59,0.8,hold
```

### tstop (NY-NODE TL3_DX_NY_MF4_ir_tstop_M; value {"tstop": [60]})

#### tstop NY-NODE: EXIT (the key fires)
book MF4 SHORT 6 lots, entry 30182.42 at epoch 1786974005 (2026-08-17 13:40:05 UTC); engine exit ExAlgoAll_tstop at 30193.96 (epoch 1786977606) ; replay fires at epoch 1786977605: all:tstop.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1786974006,30170.0,0.138,0.138,0.0,0.0,0.96,0.15,-0.0,hold
1786974007,30171.25,0.124,0.138,0.0,0.0,0.96,-0.0,-0.0,hold
1786974008,30170.5,0.132,0.138,0.0,0.1,0.72,-0.31,-0.0,hold
1786977576,30198.0,-0.173,0.266,-0.784,59.5,0.37,-0.28,0.61,hold
1786977577,30198.75,-0.181,0.266,-0.784,59.5,0.37,-0.29,0.61,hold
1786977578,30199.0,-0.184,0.266,-0.784,59.5,0.37,-0.3,0.61,hold
1786977579,30199.5,-0.19,0.266,-0.784,59.6,0.37,-0.3,0.61,hold
1786977580,30199.5,-0.19,0.266,-0.784,59.6,0.37,-0.31,0.61,hold
1786977581,30199.25,-0.187,0.266,-0.784,59.6,0.37,-0.35,0.61,hold
1786977582,30199.75,-0.193,0.266,-0.784,59.6,0.35,-0.38,0.61,hold
1786977583,30201.25,-0.209,0.266,-0.784,59.6,0.33,-0.4,0.61,hold
1786977584,30197.25,-0.165,0.266,-0.784,59.6,0.33,-0.4,0.61,hold
1786977585,30198.375,-0.177,0.266,-0.784,59.7,0.37,-0.36,0.61,hold
1786977586,30199.25,-0.187,0.266,-0.784,59.7,0.37,-0.38,0.61,hold
1786977587,30198.75,-0.181,0.266,-0.784,59.7,0.35,-0.39,0.61,hold
1786977588,30198.25,-0.176,0.266,-0.784,59.7,0.37,-0.35,0.61,hold
1786977589,30198.25,-0.176,0.266,-0.784,59.7,0.35,-0.39,0.61,hold
1786977590,30197.0,-0.162,0.266,-0.784,59.8,0.35,-0.4,0.61,hold
1786977591,30196.25,-0.154,0.266,-0.784,59.8,0.35,-0.4,0.6,hold
1786977592,30197.75,-0.17,0.266,-0.784,59.8,0.35,-0.41,0.6,hold
1786977593,30197.25,-0.165,0.266,-0.784,59.8,0.32,-0.41,0.6,hold
1786977594,30198.5,-0.179,0.266,-0.784,59.8,0.35,-0.41,0.6,hold
1786977595,30196.5,-0.156,0.266,-0.784,59.8,0.35,-0.41,0.6,hold
1786977596,30195.0,-0.14,0.266,-0.784,59.9,0.37,-0.41,0.6,hold
1786977597,30195.25,-0.143,0.266,-0.784,59.9,0.39,-0.39,0.6,hold
1786977598,30195.75,-0.148,0.266,-0.784,59.9,0.38,-0.41,0.6,hold
1786977599,30194.75,-0.137,0.266,-0.784,59.9,0.39,-0.4,0.6,hold
1786977600,30194.25,-0.131,0.266,-0.784,59.9,0.41,-0.38,0.59,hold
1786977601,30193.75,-0.126,0.266,-0.784,59.9,0.41,-0.38,0.47,hold
1786977602,30194.0,-0.129,0.266,-0.784,60.0,0.41,-0.38,0.47,hold
1786977603,30193.25,-0.12,0.266,-0.784,60.0,0.41,-0.39,0.47,hold
1786977604,30193.5,-0.123,0.266,-0.784,60.0,0.41,-0.39,0.47,hold
1786977605,30193.5,-0.123,0.266,-0.784,60.0,0.41,-0.39,0.47,all:tstop
```

#### tstop NY-NODE: FULL STOP (key did not fire)
book MF4 LONG 6 lots, entry 29632.29 at epoch 1784128234 (2026-07-15 15:10:34 UTC); engine exit Stop at 29545.04 (epoch 1784128622) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1784128235,29631.0,-0.014,0.0,-0.014,0.0,0.05,-0.09,0.0,hold
1784128236,29633.25,0.011,0.011,-0.014,0.0,0.1,0.03,0.0,hold
1784128237,29634.0,0.019,0.019,-0.014,0.1,0.19,-0.03,0.0,hold
1784128594,29557.5,-0.831,0.127,-0.831,6.0,-1.67,-1.63,-1.09,hold
1784128595,29555.75,-0.85,0.127,-0.85,6.0,-1.75,-1.69,-1.08,hold
1784128596,29553.5,-0.875,0.127,-0.875,6.0,-1.78,-1.73,-1.08,hold
1784128597,29558.25,-0.823,0.127,-0.875,6.0,-1.82,-1.8,-1.08,hold
1784128598,29558.75,-0.817,0.127,-0.875,6.1,-1.74,-1.71,-1.08,hold
1784128599,29557.0,-0.837,0.127,-0.875,6.1,-1.78,-1.8,-1.08,hold
1784128600,29556.75,-0.839,0.127,-0.875,6.1,-1.81,-1.84,-1.08,hold
1784128601,29557.0,-0.837,0.127,-0.875,6.1,-1.77,-1.82,-1.07,hold
1784128602,29557.25,-0.834,0.127,-0.875,6.1,-1.77,-1.81,-1.07,hold
1784128603,29556.75,-0.839,0.127,-0.875,6.2,-1.73,-1.75,-1.07,hold
1784128604,29557.75,-0.828,0.127,-0.875,6.2,-1.72,-1.76,-1.07,hold
1784128605,29554.75,-0.862,0.127,-0.875,6.2,-1.64,-1.68,-1.07,hold
1784128606,29555.25,-0.856,0.127,-0.875,6.2,-1.72,-1.75,-1.07,hold
1784128607,29557.75,-0.828,0.127,-0.875,6.2,-1.72,-1.73,-1.07,hold
1784128608,29556.0,-0.848,0.127,-0.875,6.2,-1.68,-1.72,-1.06,hold
1784128609,29556.5,-0.842,0.127,-0.875,6.2,-1.75,-1.75,-1.06,hold
1784128610,29553.75,-0.873,0.127,-0.875,6.3,-1.71,-1.72,-1.06,hold
1784128611,29555.0,-0.859,0.127,-0.875,6.3,-1.79,-1.74,-1.06,hold
1784128612,29556.0,-0.848,0.127,-0.875,6.3,-1.74,-1.72,-1.06,hold
1784128613,29553.5,-0.875,0.127,-0.875,6.3,-1.74,-1.73,-1.06,hold
1784128614,29554.0,-0.87,0.127,-0.875,6.3,-1.78,-1.76,-1.06,hold
1784128615,29555.75,-0.85,0.127,-0.875,6.3,-1.78,-1.76,-1.05,hold
1784128616,29557.0,-0.837,0.127,-0.875,6.4,-1.77,-1.74,-1.05,hold
1784128617,29558.25,-0.823,0.127,-0.875,6.4,-1.73,-1.73,-1.05,hold
1784128618,29553.0,-0.881,0.127,-0.881,6.4,-1.73,-1.68,-1.05,hold
1784128619,29554.25,-0.867,0.127,-0.881,6.4,-1.77,-1.69,-1.05,hold
1784128620,29554.5,-0.864,0.127,-0.881,6.4,-1.76,-1.65,-1.05,hold
1784128621,29552.0,-0.892,0.127,-0.892,6.5,-1.76,-1.67,-0.94,hold
1784128622,29551.75,-0.895,0.127,-0.895,6.5,-1.84,-1.73,-0.94,hold
1784128623,29544.25,-0.978,0.127,-0.978,6.5,-1.87,-1.74,-0.94,hold
```

#### tstop NY-NODE: NEAR EXIT (under water, key did not fire, no full stop)
book MF4 LONG 3 lots, entry 30451.50 at epoch 1780586342 (2026-06-04 15:19:02 UTC); engine exit UWTime at 30413.58 (epoch 1780588801) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1780586343,30452.25,0.008,0.008,0.0,0.0,0.0,0.0,0.0,hold
1780586344,30454.5,0.033,0.033,0.0,0.0,0.11,0.05,0.0,hold
1780586345,30454.25,0.031,0.033,0.0,0.1,0.11,0.21,0.0,hold
1780588773,30417.0,-0.383,0.169,-0.972,40.5,-0.21,-0.88,0.07,hold
1780588774,30417.25,-0.381,0.169,-0.972,40.5,-0.17,-0.86,0.07,hold
1780588775,30416.5,-0.389,0.169,-0.972,40.5,-0.17,-0.86,0.07,hold
1780588776,30416.25,-0.392,0.169,-0.972,40.6,-0.19,-0.85,0.07,hold
1780588777,30417.0,-0.383,0.169,-0.972,40.6,-0.19,-0.86,0.07,hold
1780588778,30417.5,-0.378,0.169,-0.972,40.6,-0.19,-0.86,0.07,hold
1780588779,30414.25,-0.414,0.169,-0.972,40.6,-0.19,-0.86,0.07,hold
1780588780,30415.75,-0.397,0.169,-0.972,40.6,-0.21,-0.91,0.07,hold
1780588781,30414.5,-0.411,0.169,-0.972,40.6,-0.19,-0.89,0.07,hold
1780588782,30414.5,-0.411,0.169,-0.972,40.7,-0.21,-0.89,0.07,hold
1780588783,30414.0,-0.417,0.169,-0.972,40.7,-0.21,-0.88,0.07,hold
1780588784,30412.0,-0.439,0.169,-0.972,40.7,-0.21,-0.9,0.07,hold
1780588785,30412.25,-0.436,0.169,-0.972,40.7,-0.23,-0.91,0.07,hold
1780588786,30412.25,-0.436,0.169,-0.972,40.7,-0.24,-0.92,0.07,hold
1780588787,30411.75,-0.442,0.169,-0.972,40.8,-0.25,-0.92,0.07,hold
1780588788,30407.5,-0.489,0.169,-0.972,40.8,-0.27,-0.93,0.07,hold
1780588789,30407.5,-0.489,0.169,-0.972,40.8,-0.29,-0.94,0.07,hold
1780588790,30408.75,-0.475,0.169,-0.972,40.8,-0.29,-0.95,0.07,hold
1780588791,30408.5,-0.478,0.169,-0.972,40.8,-0.27,-0.94,0.07,hold
1780588792,30406.75,-0.497,0.169,-0.972,40.8,-0.27,-0.94,0.07,hold
1780588793,30407.25,-0.492,0.169,-0.972,40.9,-0.27,-0.94,0.07,hold
1780588794,30406.25,-0.503,0.169,-0.972,40.9,-0.27,-0.93,0.07,hold
1780588795,30407.5,-0.489,0.169,-0.972,40.9,-0.27,-0.93,0.07,hold
1780588796,30410.5,-0.456,0.169,-0.972,40.9,-0.27,-0.93,0.07,hold
1780588797,30410.75,-0.453,0.169,-0.972,40.9,-0.25,-0.92,0.07,hold
1780588798,30411.0,-0.45,0.169,-0.972,40.9,-0.25,-0.92,0.07,hold
1780588799,30412.75,-0.431,0.169,-0.972,41.0,-0.23,-0.91,0.07,hold
1780588800,30413.75,-0.419,0.169,-0.972,41.0,-0.22,-0.92,0.07,hold
1780588801,30414.75,-0.408,0.169,-0.972,41.0,-0.22,-0.93,0.09,hold
1780588802,30412.75,-0.431,0.169,-0.972,41.0,-0.22,-0.91,0.09,hold
```

### scr (LO-CRUDE TL3_DX_LO_MF1_ir_scr_M; value {"scr": [0.4, 0.1]})

#### scr LO-CRUDE: EXIT (the key fires)
book MF1 SHORT 8 lots, entry 29869.34 at epoch 1782977431 (2026-07-02 07:30:31 UTC); engine exit ExAlgoAll_scratch at 29875.78 (epoch 1782979213) ; replay fires at epoch 1782979213: all:scratch.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1782977432,29866.875,0.027,0.027,0.0,0.0,0.21,-0.0,-0.0,hold
1782977433,29867.25,0.023,0.027,0.0,0.0,0.42,0.18,-0.0,hold
1782977434,29866.5,0.032,0.032,0.0,0.1,0.42,0.46,-0.0,hold
1782979184,29889.25,-0.221,0.101,-0.835,29.2,-0.79,-1.48,-1.32,hold
1782979185,29889.0,-0.218,0.101,-0.835,29.2,-0.8,-1.49,-1.32,hold
1782979186,29889.0,-0.218,0.101,-0.835,29.2,-0.77,-1.46,-1.32,hold
1782979187,29889.375,-0.223,0.101,-0.835,29.3,-0.77,-1.49,-1.32,hold
1782979188,29890.625,-0.236,0.101,-0.835,29.3,-0.77,-1.49,-1.32,hold
1782979189,29890.125,-0.231,0.101,-0.835,29.3,-0.8,-1.51,-1.32,hold
1782979190,29889.25,-0.221,0.101,-0.835,29.3,-0.8,-1.51,-1.32,hold
1782979191,29889.75,-0.227,0.101,-0.835,29.3,-0.77,-1.49,-1.32,hold
1782979192,29888.5,-0.213,0.101,-0.835,29.4,-0.78,-1.51,-1.32,hold
1782979193,29888.875,-0.217,0.101,-0.835,29.4,-0.76,-1.51,-1.32,hold
1782979194,29888.75,-0.216,0.101,-0.835,29.4,-0.76,-1.46,-1.32,hold
1782979195,29891.25,-0.243,0.101,-0.835,29.4,-0.76,-1.46,-1.32,hold
1782979196,29892.0,-0.252,0.101,-0.835,29.4,-0.8,-1.49,-1.32,hold
1782979197,29891.5,-0.246,0.101,-0.835,29.4,-0.8,-1.49,-1.32,hold
1782979198,29893.0,-0.263,0.101,-0.835,29.4,-0.8,-1.49,-1.32,hold
1782979199,29893.125,-0.264,0.101,-0.835,29.5,-0.8,-1.49,-1.32,hold
1782979200,29891.25,-0.243,0.101,-0.835,29.5,-0.83,-1.5,-1.31,hold
1782979201,29895.0,-0.285,0.101,-0.835,29.5,-0.79,-1.47,-1.16,hold
1782979202,29895.0,-0.285,0.101,-0.835,29.5,-0.85,-1.51,-1.16,hold
1782979203,29897.0,-0.307,0.101,-0.835,29.5,-0.83,-1.56,-1.16,hold
1782979204,29898.25,-0.321,0.101,-0.835,29.6,-0.86,-1.54,-1.16,hold
1782979205,29898.75,-0.327,0.101,-0.835,29.6,-0.86,-1.57,-1.16,hold
1782979206,29893.25,-0.266,0.101,-0.835,29.6,-0.88,-1.54,-1.16,hold
1782979207,29884.5,-0.168,0.101,-0.835,29.6,-0.81,-1.54,-1.16,hold
1782979208,29886.0,-0.185,0.101,-0.835,29.6,-0.65,-1.39,-1.16,hold
1782979209,29883.5,-0.157,0.101,-0.835,29.6,-0.68,-1.39,-1.16,hold
1782979210,29881.25,-0.132,0.101,-0.835,29.6,-0.65,-1.4,-1.16,hold
1782979211,29880.0,-0.118,0.101,-0.835,29.7,-0.61,-1.37,-1.16,hold
1782979212,29878.5,-0.102,0.101,-0.835,29.7,-0.57,-1.3,-1.15,hold
1782979213,29874.0,-0.052,0.101,-0.835,29.7,-0.57,-1.31,-1.15,all:scratch
```

#### scr LO-CRUDE: FULL STOP (key did not fire)
book MF1 LONG 8 lots, entry 28746.59 at epoch 1785142567 (2026-07-27 08:56:07 UTC); engine exit Stop at 28659.00 (epoch 1785151797) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1785142568,28745.0,-0.018,0.0,-0.018,0.0,0.0,0.0,0.0,hold
1785142569,28744.0,-0.029,0.0,-0.029,0.0,-0.25,-0.33,0.0,hold
1785142570,28743.25,-0.037,0.0,-0.037,0.1,-0.25,-0.33,0.0,hold
1785151768,28675.5,-0.79,0.185,-0.795,153.3,-0.75,-0.4,0.92,hold
1785151769,28675.0,-0.795,0.185,-0.795,153.4,-0.75,-0.37,0.92,hold
1785151770,28674.25,-0.804,0.185,-0.804,153.4,-0.75,-0.4,0.92,hold
1785151771,28674.75,-0.798,0.185,-0.804,153.4,-0.75,-0.4,0.92,hold
1785151772,28675.25,-0.793,0.185,-0.804,153.4,-0.75,-0.39,0.92,hold
1785151773,28675.0,-0.795,0.185,-0.804,153.4,-0.72,-0.37,0.92,hold
1785151774,28675.625,-0.789,0.185,-0.804,153.4,-0.72,-0.39,0.92,hold
1785151775,28676.75,-0.776,0.185,-0.804,153.5,-0.72,-0.38,0.92,hold
1785151776,28674.75,-0.798,0.185,-0.804,153.5,-0.72,-0.39,0.92,hold
1785151777,28675.0,-0.795,0.185,-0.804,153.5,-0.72,-0.39,0.92,hold
1785151778,28674.5,-0.801,0.185,-0.804,153.5,-0.72,-0.39,0.92,hold
1785151779,28674.0,-0.807,0.185,-0.807,153.5,-0.72,-0.38,0.92,hold
1785151780,28675.25,-0.793,0.185,-0.807,153.6,-0.75,-0.37,0.92,hold
1785151781,28675.25,-0.793,0.185,-0.807,153.6,-0.75,-0.37,0.92,hold
1785151782,28674.25,-0.804,0.185,-0.807,153.6,-0.75,-0.37,0.92,hold
1785151783,28675.0,-0.795,0.185,-0.807,153.6,-0.79,-0.38,0.92,hold
1785151784,28675.125,-0.794,0.185,-0.807,153.6,-0.75,-0.37,0.92,hold
1785151785,28674.875,-0.797,0.185,-0.807,153.6,-0.75,-0.37,0.92,hold
1785151786,28674.25,-0.804,0.185,-0.807,153.7,-0.77,-0.38,0.92,hold
1785151787,28674.75,-0.798,0.185,-0.807,153.7,-0.79,-0.38,0.92,hold
1785151788,28674.75,-0.798,0.185,-0.807,153.7,-0.79,-0.38,0.92,hold
1785151790,28675.5,-0.79,0.185,-0.807,153.7,-0.79,-0.37,0.92,hold
1785151791,28675.0,-0.795,0.185,-0.807,153.7,-0.75,-0.37,0.92,hold
1785151792,28675.5,-0.79,0.185,-0.807,153.8,-0.77,-0.35,0.92,hold
1785151793,28675.75,-0.787,0.185,-0.807,153.8,-0.79,-0.37,0.92,hold
1785151794,28675.5,-0.79,0.185,-0.807,153.8,-0.79,-0.37,0.92,hold
1785151795,28674.75,-0.798,0.185,-0.807,153.8,-0.79,-0.37,0.92,hold
1785151796,28674.375,-0.802,0.185,-0.807,153.8,-0.79,-0.37,0.92,hold
1785151797,28672.0,-0.829,0.185,-0.829,153.8,-0.79,-0.37,0.92,hold
1785151798,28653.75,-1.032,0.185,-1.032,153.8,-0.88,-0.47,0.92,hold
```

#### scr LO-CRUDE: NEAR EXIT (under water, key did not fire, no full stop)
book MF1 LONG 8 lots, entry 30698.81 at epoch 1790683288 (2026-09-29 12:01:28 UTC); engine exit UWTime at 30671.66 (epoch 1790685001) ; replay: no fire.
```csv
sec,px,openR,bestR,worstR,mins,ES,RTY,YM,decision
1790683289,30700.0,0.013,0.013,0.0,0.0,-0.1,0.0,0.0,hold
1790683290,30702.75,0.044,0.044,0.0,0.0,0.29,0.34,0.0,hold
1790683291,30700.75,0.022,0.044,0.0,0.1,0.67,0.75,0.0,hold
1790684973,30668.125,-0.341,0.205,-0.484,28.1,-1.11,-1.19,-1.19,hold
1790684974,30668.5,-0.337,0.205,-0.484,28.1,-1.11,-1.18,-1.19,hold
1790684975,30668.75,-0.334,0.205,-0.484,28.1,-1.11,-1.18,-1.19,hold
1790684976,30670.5,-0.315,0.205,-0.484,28.1,-1.09,-1.18,-1.19,hold
1790684977,30670.0,-0.32,0.205,-0.484,28.1,-1.07,-1.18,-1.19,hold
1790684978,30670.0,-0.32,0.205,-0.484,28.2,-1.07,-1.18,-1.19,hold
1790684979,30670.5,-0.315,0.205,-0.484,28.2,-1.07,-1.15,-1.19,hold
1790684980,30670.375,-0.316,0.205,-0.484,28.2,-1.07,-1.15,-1.19,hold
1790684981,30672.25,-0.295,0.205,-0.484,28.2,-1.07,-1.15,-1.19,hold
1790684982,30674.0,-0.276,0.205,-0.484,28.2,-1.02,-1.14,-1.19,hold
1790684983,30675.5,-0.259,0.205,-0.484,28.2,-0.96,-1.13,-1.19,hold
1790684984,30673.75,-0.278,0.205,-0.484,28.3,-0.96,-1.13,-1.19,hold
1790684985,30675.0,-0.265,0.205,-0.484,28.3,-0.96,-1.13,-1.19,hold
1790684986,30673.25,-0.284,0.205,-0.484,28.3,-0.96,-1.13,-1.19,hold
1790684987,30676.0,-0.253,0.205,-0.484,28.3,-0.92,-1.1,-1.19,hold
1790684988,30676.5,-0.248,0.205,-0.484,28.3,-0.92,-1.1,-1.19,hold
1790684989,30675.625,-0.258,0.205,-0.484,28.4,-0.92,-1.1,-1.19,hold
1790684990,30675.0,-0.265,0.205,-0.484,28.4,-0.92,-1.1,-1.19,hold
1790684991,30676.5,-0.248,0.205,-0.484,28.4,-0.89,-1.08,-1.19,hold
1790684992,30675.25,-0.262,0.205,-0.484,28.4,-0.89,-1.08,-1.19,hold
1790684993,30674.25,-0.273,0.205,-0.484,28.4,-0.96,-1.08,-1.19,hold
1790684994,30674.375,-0.272,0.205,-0.484,28.4,-0.92,-1.08,-1.19,hold
1790684995,30674.25,-0.273,0.205,-0.484,28.4,-0.92,-1.08,-1.19,hold
1790684996,30675.0,-0.265,0.205,-0.484,28.5,-0.92,-1.08,-1.19,hold
1790684997,30675.0,-0.265,0.205,-0.484,28.5,-0.92,-1.04,-1.19,hold
1790684998,30676.0,-0.253,0.205,-0.484,28.5,-0.92,-1.04,-1.19,hold
1790684999,30675.0,-0.265,0.205,-0.484,28.5,-0.9,-1.05,-1.19,hold
1790685000,30675.5,-0.259,0.205,-0.484,28.5,-0.9,-1.04,-1.17,hold
1790685001,30672.25,-0.295,0.205,-0.484,28.6,-0.9,-1.03,-0.89,hold
1790685002,30674.25,-0.273,0.205,-0.484,28.6,-0.93,-1.06,-0.89,hold
```

# SPEC FOR THE RELAY: xs, tstop, scr, stk30 (orders 2053Z item 4, 2056Z item 2) - exact definitions a coder needs
Common: every open trade of the book is evaluated ONCE PER SECOND (on the first print of a new exchange second after the fill second). R = the book's STOP distance in points (not the target) = |entry - initial stop|. open R = side x (last price - average entry price) / R, best R = highest open R since the fill, worst R = lowest. minutes = (now - fill time) / 60. A market exit sends a market order for ALL remaining lots and cancels the stop / target / ratchet orders; the engine fill model applies (about 1 s latency, slippage as other market exits). Order of evaluation each second (first rule that fires wins, the rest are skipped): 1 tstop, 2 ts, 3 scr, 4 spd, 5 struct, 6 part, 7 xs (every 15 s), then cutat, stuck, then the build's give-back / trail ratchet code for that book (peaklock or trail) which moves the resting stop; the resting stop / target / lock orders of the build stay live all the time (the keys never remove them; a key that exits sends the market order, after which the stop is cancelled). If a stop or target fill happened in the same second the key does nothing (trade is closed).
## xs (ES / RTY / YM turn against the trade)
- Instruments: CME E-mini S&P (ES), E-mini Russell 2000 (RTY), E-mini Dow (YM), front quarterly contract (the same roll as the NQ contract). Prices: ES and RTY = MID of the top of book (quote mid, bid+ask)/2, one value per second (last known, max 5 s old); YM = last close of the 1-minute bar (max 150 s old; the feed is minute bars).
- Move: m_i(t) = side x (P_i(t) - P_i(t_entry)) / (sigma_i x sqrt(h/60)), h = max(t - t_entry, 60) seconds, t_entry = the entry fill second, P_i read with a 1 s lag (the bucket of second t-1). sigma_i = standard deviation of the 60-second price changes P_i(u) - P_i(u-60) sampled every 30 s over the previous 7,200 s (2 h), recomputed every 10 min (needs > 30 samples, else the instrument is NOT valid). m_i < 0 means against the trade.
- Fire: every 15 s while open R <= -0.1 and the trade is open: V = the leaders (ES, RTY, YM) with a valid m_i; fire when |V| >= 2 AND every m_i in V is <= -1.5 (xs15 default: all valid against) -> market exit, exit name ExAlgoAll_screens. Settings tested: k = 1.0 / 1.5 / 2.0, ES only, RTY only, any 2 of 3, NQ's own last 60 s must also be against, persistence 30 s, active also in profit, FX variant for Asia (ES, 6J, 6E with 6J polarity: yen up = against a long).
- Missing feed: an instrument with no value within its stale limit, or whose sigma cannot be computed, is simply not in V; with fewer than 2 valid leaders the key does nothing that second (it never fires on a missing feed; it is counted). The seconds with a missing feed are logged by the engine as algo_nmiss.
- Contracts / data the relay needs live: ES, RTY, YM quotes (or last) every second, 2 h of history for sigma at start (warm-up: until 30 samples exist the key is off).
## tstop (hard time stop)
- Fire when minutes since the fill >= 60 (settings tested 45 / 60 / 90): market exit, name ExAlgoAll_tstop, whether the trade is winning or losing; it does not wait for a bar.
## scr (scratch after an adverse move)
- Fire when worst R <= -0.4 (worst since the fill) AND open R >= -0.1 now (settings 0.4 / 0.1 and 0.25 / 0.05): market exit, name ExAlgoAll_scratch.
## stk30 (stuck trade) (LONDON LOSS KEY: LO-CRUDE, LO-IMB, LO-ZB)
- At the FIRST second with minutes >= 30 (once, not repeatedly): if best R < 0.25 (the trade never got more than a quarter of the stop distance in profit; R = the book's stop distance, LO-CRUDE 90 pts, LO MF2 45 pts, LO-ZB 120 pts) AND open R < 0 (under water now) -> market exit of all lots, name ExAlgoAll_stuck; otherwise never re-checked. The sibling cut15 = ONE check at the first second after 15 min: open R <= -0.5 -> market exit ExAlgoAll_cutat.
- On top of the London build: the loser key sits beside the build's keys (CRUDE gb / pl60k50 ratchet, MF2 tr50 + zone Half 50, ZB g75a50); the ratchet stop keeps working; stk30 acts only in minutes 30+ and only for trades that never went +0.25 R, i.e. before the ratchet arms (arm points are >= 0.3 x the target distance), so the two do not collide. Rows: TL3_DX_LO_<MF>_BLD_stk30_M on the London build (rows_c0_sun_ir_bld_*).
Match vectors: below (MATCH VECTORS section): per key one EXIT, one NEAR EXIT, one FULL STOP with per-second state.
