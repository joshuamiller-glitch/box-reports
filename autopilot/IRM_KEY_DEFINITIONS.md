**RETRACTION 02:33Z: the part5pt gain figures in this file are wrong (bug, see top of IRM_PROTECTION.md); the definitions of the other keys and the trace format stand. part5pt is NOT recommended.**

# IRM_KEY_DEFINITIONS: exact definitions of the delivered protection keys that do not exist in the build (W-IRM, research only)

Common clock (as the engine manager, IR_MANAGEMENT_KEYS): the manager runs at most once per second per open trade, at the FIRST print of each new exchange second after the fill second (state: open P&L in points in the trade direction, best / worst open P&L so far, seconds since the fill, price of that print). One action per second; the first rule that fires ends the trade (later rules not evaluated) except `part`, which sells half and lets the trade continue. A market exit goes out at that moment and fills at the first print >= decision + latency on the book side (buy at the ask = print or print + 1 tick by aggressor side, sell at the bid), so a resting-order model is NOT what these keys are. Resting orders (the original 150 pt stop, the 4-6 pt target, any tightened stop) are checked on EVERY print. Evaluated latency 150 ms; the same rows at 0.5 / 1.0 / 2.0 s manager-exit latency are within +-$150 and +-0.4 income/DD (IRM_PROTECTION.md ADDENDUM B, table "delay"). Order inside the second: tstop / pulls, ts, scr, spd, struct, part, xs, imb, sup, trailing keys (step, tstep, chand, swing, bar, recov), cutat, stuck. Units: 1 pt = 4 ticks = $20 per NQ lot. R = 150 pt (the book's stop) where a relay key is written in R.
## part (relay key `part`; half-lot cut): NOT RECOMMENDED
- The relay key exists (`part`: open <= -x R and >= 2 lots -> sell max(1, int(lots x frac)) at market, once, ir_mgr.py). IRM tested -3 / -4 / -5 / -6 / -8 / -10 / -20 / -49.5 pt with half or one-third of the lots at 1 s and 5 s sampling: every variant LOWERS income and income/DD against the bare book on every ranked book and every bar-book survivor (ADDENDUM C). The earlier "5 pt = 2-5x" claim was a simulator bug (retracted). Definition kept only so the relay can read the tests.

## trend0.5 (entry side, new; relay 1911Z "still to add")
- Definition: at the signal, trade direction d = +1 / -1; M = (signal-time print - first print of the session segment) x d, in points, where the session segment is the engine's session (Asia 18:00-02:00 ET, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00; the segment open = its first print); F = median over the previous 20 sessions of the SAME session code of (high - low of the segment), needs >= 5 sessions else the gate is off. BLOCK (signal dropped, not delayed) when M <= -0.5 x F: no entry against a day that has already moved 0.5 typical sessions the other way.
- NY09: 27 of 605 entries removed (32 signals meet the line); it cost $397 and cut max DD 1,557 -> 905 in-sample (see the affected-trades table); it was not picked on fold A (the fold-A pick used recov10pt_b2), so treat as LEAD.

## cutat (relay key cutat, exists as CUT [15, 0.5])
- One check at the first decision second after 15 min in the trade: open P&L <= -75 pt (-0.5 R) -> market exit (ExAlgoAll_cutat). Key form in the build: cutat [15, 0.5]. IRM variants: cut5m_20pt = [5 min, -20 pt], cut5m_10pt = [5 min, -10 pt], cut15m_30pt, cut30m_30pt.

## tstep (relay key tstep with new values)
- Value tstep10m_25 / tstep5m_25 / tstep10m_50 = every N minutes the resting stop moves F of its ORIGINAL distance (150 pt) toward the entry: after n = floor(minutes since fill / N) steps the stop is at entry - d x 150 pt x max(0, 1 - n x F); tightens only; once the distance is used up the stop is the entry price (breakeven). Relay value: every 10 min, 25% of the original distance, entry after 40 min.
- If the new level is already crossed by the current print, leave at market (the tighten rule).

## chand3 (relay key chand with 1-minute clock bars)
- Event books have no own bar. Definition used: ATR = mean 1-minute high-low range over the 30 minutes ending 2 s before the signal (fixed for the trade); once the best open profit > 0, the resting stop trails to (entry + d x (best price move - 3 x ATR)); tightens only; checked at each decision second; if the level is already crossed leave at market. For a book with its own bars use the relay form chand 3.0 ATR on the book's bar.

## scr60_b2 (relay key scr = SCRR worstR / backR)
- Once the worst open P&L has been <= -60 pt (-0.4 R), leave at market at the first decision second where the open P&L is >= -2 pt (relay value: worst -0.4 R, back to -0.1 R = -15 pt; this is a tighter "back" level). Key form: scr [-0.4 R, -0.013 R].

## spd25pt_60s (relay key spd)
- At a decision second: open P&L < 0 and the print of 60 s earlier (first print at or after t - 60 s, not before the fill) is >= 25 pt against the trade relative to the current print -> market exit (ExAlgoAll_speed). Relay value: 60 s, 0.25 R = 37.5 pt; here 25 pt = 0.167 R.

## step_f75_g10pt (relay key step with new values)
- Best open profit >= 75% of the target (3.0 pt of a 4 pt target; 4.5 pt of 6) -> resting stop moves to entry - 10 pt (one step, tightens only). The relay ladder (25 / 50 / 75% -> -0.5 R / -0.25 R / entry) is the `step_relay` row.

## pull_scratch_fix15m / pull_mkt_fix30m (hold-time pull, order 2150Z)
- pull_scratch_fix15m: at the first decision second at or after 15 min in the trade, if the target has not filled: if open P&L >= 0 leave at market; else move the target to the entry price (scratch when offered) and the stop to (worst adverse excursion so far + 1 tick) beyond entry. pull_mkt_fix30m: at 30 min leave at market. Variants from the book's own winners' time-to-target (p75 / p90 / p95, expanding window, only winners already closed, >= 30 winners) replace the fixed minutes: the table rows pull_{mkt,scratch,uw}_{p75,p90,p95}. These pulls LOSE income on every ranked book alone (late winners are worth more than the losers released); only fixed 15 / 30 min inside the NP03 / NP06 in-sample stacks, NOT picked out-of-sample.

## kmax2 (relay key kmax)
- No entry after 2 managed losses in the session day (day rolled at 18:00 ET): a managed loss = an exit at a loss by a manager market exit (time cap, ExAlgo* exits) or a tightened stop; a full stop (the 150 pt stop) counts in dcap / cool, not kmax. A blocked signal is dropped. NP06: 5 signals dropped in 42 months inside the stack part5pt + pull_scratch_fix15m (+$919); alone it never fires in the bare NP06 book.

## Hold time
- hold to the session bell = no tstop key (relay TSP = none); 60 min = tstop 60. Per-book rows in IRM_PROTECTION.md section 2.

## xs / imb / sup2 (readings now matched to the engine)
- xs (matched to code/th_ls/ir_mgr.py + code/th_dync/algo_xi.py, 02:40Z): evaluated only when open R <= minR (-0.1 R; IRM uw = 5 pt or 15 pt) and sec - last_evaluation >= 15 s, where last_evaluation is set only when an evaluation runs (first under-water second is evaluated at once). Leaders ES_mid, RTY_mid, YM_c from the per-second feed, value read at lag 1 s (feed config) with stale limits (ES / RTY 5 s, YM 150 s; IRM used age <= 30 s for all three). move = side x (P(now) - P(entry second)) / (sigma x sqrt(max(now - entry_second, 60) / 60)); sigma = POPULATION std (ddof 0) of d = P(t) - P(t - 60) over t = now - 7200, now - 7170, ..., now - 30 (240 samples), finite pairs only, valid when > 30 pairs, computed lazily at the first evaluation in each epoch 10-minute bucket (now // 600) and cached for the bucket (IRM: cached per trade; the engine caches per book manager, so a second trade in the same bucket reuses the first one's sigma: differences small). Fires when >= 2 leaders are valid and every valid leader has move <= -k (need = all). Persistence off. IRM now computes exactly this (sig30).
- imb / sup2: checked against code/th_ls/ir_mgr.py: imb needs open < 0 and imb10 against by >= thr in EACH of the last N seconds (rows sec - 0 .. sec - N + 1, each read at lag); sup: own-side 3-level size (bs3 long / as3 short) < frac x mean of the 3 s before the fill (entry value >= 6) in each of the last N seconds, open < 0. IRM first read the L2 feed at lag 0 (sup2 on AS02 looked strong); at the engine's documented 2 s lag (feed bucket start + 1 s + 1 s) sup2 costs income on AS02 (-$2,295 in the corrected stack run) and is not delivered.


# VECTORS (per-second traces on real trades; sampled rows: first 3 seconds, every 60 s, last 12 seconds)

Each trace: seconds since the fill, first-print NQ price, open P&L in points in the trade direction, best / worst open P&L so far, the key's own level, and the decision. The manager evaluates once per second at the first print of the second; market exits fill at that print + 150 ms (est. fill on the book side); resting stops are checked on every print (so the exit may precede the last listed second). Trades are sampled from the stack runs (hold-to-bell base).


## part5pt on IR_NY09

Trade: fill 2026-03-02 16:28:31 UTC, side short, entry 24853.75, bare net $-3,005 -> managed net $-1,557

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 24853.75 | 0 | 0 | 0 | -5.00 |  |
| 0 | 24855.25 | -1.5 | 0.5 | -1.5 | -5.00 |  |
| 1 | 24857.25 | -3.5 | 0.5 | -3.5 | -5.00 |  |
| 5 | 24854.75 | -1 | 1.75 | -6 | -5.00 |  |
| 6 | 24859.00 | -5.25 | 1.75 | -6 | -5.00 | SELL HALF at market (first second open <= -5.00) |
| 60 | 24865.75 | -12 | 1.75 | -18.75 | -5.00 |  |
| 120 | 24891.75 | -38 | 1.75 | -42.5 | -5.00 |  |
| 180 | 24878.25 | -24.5 | 1.75 | -42.5 | -5.00 |  |
| 240 | 24877.25 | -23.5 | 1.75 | -42.5 | -5.00 |  |
| 300 | 24867.50 | -13.75 | 1.75 | -42.5 | -5.00 |  |
| 360 | 24891.50 | -37.75 | 1.75 | -43 | -5.00 |  |
| 420 | 24894.50 | -40.75 | 1.75 | -56.5 | -5.00 |  |
| 480 | 24923.00 | -69.25 | 1.75 | -74.75 | -5.00 |  |
| 541 | 24935.00 | -81.25 | 1.75 | -89 | -5.00 |  |
| 600 | 24950.00 | -96.25 | 1.75 | -100.25 | -5.00 |  |
| 660 | 24953.50 | -99.75 | 1.75 | -110.5 | -5.00 |  |
| 720 | 24980.50 | -126.75 | 1.75 | -132 | -5.00 |  |
| 780 | 24991.25 | -137.5 | 1.75 | -137.75 | -5.00 |  |
| 796 | 25001.00 | -147.25 | 1.75 | -149.75 | -5.00 |  |
| 797 | 25000.00 | -146.25 | 1.75 | -149.75 | -5.00 |  |
| 799 | 25001.00 | -147.25 | 1.75 | -149.75 | -5.00 |  |
| 799 | 25000.75 | -147 | 1.75 | -149.75 | -5.00 |  |
| 800 | 25001.50 | -147.75 | 1.75 | -149.75 | -5.00 |  |
| 801 | 25001.00 | -147.25 | 1.75 | -149.75 | -5.00 |  |
| 802 | 25002.00 | -148.25 | 1.75 | -149.75 | -5.00 |  |
| 803 | 25001.25 | -147.5 | 1.75 | -149.75 | -5.00 |  |
| 804 | 25003.00 | -149.25 | 1.75 | -149.75 | -5.00 |  |
| 805 | 25001.25 | -147.5 | 1.75 | -149.75 | -5.00 |  |
| 806 | 25001.00 | -147.25 | 1.75 | -149.75 | -5.00 |  |
| 807 | 25001.75 | -148 | 1.75 | -149.75 | -5.00 | EXIT: part5pt (ty 2, reason 0) net $-1,557 |

Trade: fill 2024-02-29 16:40:17 UTC, side short, entry 17900.50, bare net $-1,685 -> managed net $-905

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 17900.50 | 0 | 0 | 0 | -5.00 |  |
| 1 | 17902.00 | -1.5 | 0.5 | -3.5 | -5.00 |  |
| 2 | 17906.25 | -5.75 | 0.5 | -5.75 | -5.00 | SELL HALF at market (first second open <= -5.00) |
| 61 | 17903.00 | -2.5 | 2.25 | -10 | -5.00 |  |
| 121 | 17923.50 | -23 | 2.25 | -30.25 | -5.00 |  |
| 181 | 17924.75 | -24.25 | 2.25 | -30.25 | -5.00 |  |
| 240 | 17924.75 | -24.25 | 2.25 | -30.25 | -5.00 |  |
| 301 | 17931.25 | -30.75 | 2.25 | -37.5 | -5.00 |  |
| 361 | 17928.75 | -28.25 | 2.25 | -37.5 | -5.00 |  |
| 420 | 17938.25 | -37.75 | 2.25 | -40.5 | -5.00 |  |
| 480 | 17949.25 | -48.75 | 2.25 | -51.5 | -5.00 |  |
| 540 | 17953.00 | -52.5 | 2.25 | -55.5 | -5.00 |  |
| 600 | 17960.50 | -60 | 2.25 | -65.75 | -5.00 |  |
| 660 | 17961.50 | -61 | 2.25 | -65.75 | -5.00 |  |
| 721 | 17962.50 | -62 | 2.25 | -68.75 | -5.00 |  |
| 781 | 17969.00 | -68.5 | 2.25 | -69.5 | -5.00 |  |
| 840 | 17971.00 | -70.5 | 2.25 | -73.75 | -5.00 |  |
| 901 | 17976.75 | -76.25 | 2.25 | -77.25 | -5.00 |  |
| 961 | 17978.25 | -77.75 | 2.25 | -78.25 | -5.00 |  |
| 1020 | 17978.00 | -77.5 | 2.25 | -82.5 | -5.00 |  |
| 1080 | 17981.25 | -80.75 | 2.25 | -82.75 | -5.00 |  |
| 1140 | 17974.75 | -74.25 | 2.25 | -82.75 | -5.00 |  |
| 1172 | 17984.75 | -84.25 | 2.25 | -84.5 | -5.00 |  |
| 1173 | 17985.75 | -85.25 | 2.25 | -85.5 | -5.00 |  |
| 1174 | 17987.25 | -86.75 | 2.25 | -86.75 | -5.00 |  |
| 1175 | 17987.50 | -87 | 2.25 | -87.5 | -5.00 |  |
| 1176 | 17986.50 | -86 | 2.25 | -87.5 | -5.00 |  |
| 1177 | 17986.75 | -86.25 | 2.25 | -87.5 | -5.00 |  |
| 1178 | 17987.50 | -87 | 2.25 | -87.5 | -5.00 |  |
| 1179 | 17986.00 | -85.5 | 2.25 | -87.5 | -5.00 |  |
| 1180 | 17986.75 | -86.25 | 2.25 | -87.5 | -5.00 |  |
| 1181 | 17985.75 | -85.25 | 2.25 | -87.5 | -5.00 |  |
| 1182 | 17985.25 | -84.75 | 2.25 | -87.5 | -5.00 |  |
| 1183 | 17984.25 | -83.75 | 2.25 | -87.5 | -5.00 | EXIT: part5pt (ty 4, reason 0) net $-905 |


## cut15m_75pt on IR_NY09

Trade: fill 2024-02-29 16:40:17 UTC, side short, entry 17900.50, bare net $-1,685 -> managed net $-1,535

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 17900.50 | 0 | 0 | 0 | -75.00 (checked once after 15:00) |  |
| 1 | 17902.00 | -1.5 | 0.5 | -3.5 | -75.00 (checked once after 15:00) |  |
| 2 | 17906.25 | -5.75 | 0.5 | -5.75 | -75.00 (checked once after 15:00) |  |
| 61 | 17903.00 | -2.5 | 2.25 | -10 | -75.00 (checked once after 15:00) |  |
| 121 | 17923.50 | -23 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 181 | 17924.75 | -24.25 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 240 | 17924.75 | -24.25 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 301 | 17931.25 | -30.75 | 2.25 | -37.5 | -75.00 (checked once after 15:00) |  |
| 361 | 17928.75 | -28.25 | 2.25 | -37.5 | -75.00 (checked once after 15:00) |  |
| 420 | 17938.25 | -37.75 | 2.25 | -40.5 | -75.00 (checked once after 15:00) |  |
| 480 | 17949.25 | -48.75 | 2.25 | -51.5 | -75.00 (checked once after 15:00) |  |
| 540 | 17953.00 | -52.5 | 2.25 | -55.5 | -75.00 (checked once after 15:00) |  |
| 600 | 17960.50 | -60 | 2.25 | -65.75 | -75.00 (checked once after 15:00) |  |
| 660 | 17961.50 | -61 | 2.25 | -65.75 | -75.00 (checked once after 15:00) |  |
| 721 | 17962.50 | -62 | 2.25 | -68.75 | -75.00 (checked once after 15:00) |  |
| 781 | 17969.00 | -68.5 | 2.25 | -69.5 | -75.00 (checked once after 15:00) |  |
| 840 | 17971.00 | -70.5 | 2.25 | -73.75 | -75.00 (checked once after 15:00) |  |
| 890 | 17974.75 | -74.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 891 | 17974.00 | -73.5 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 892 | 17972.75 | -72.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 893 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 894 | 17974.50 | -74 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 895 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 896 | 17974.25 | -73.75 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 897 | 17975.00 | -74.5 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 898 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 899 | 17974.75 | -74.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 900 | 17977.75 | -77.25 | 2.25 | -77.25 | -75.00 (checked once after 15:00) |  |
| 901 | 17976.75 | -76.25 | 2.25 | -77.25 | -75.00 (checked once after 15:00) | EXIT: cut15m_75pt (ty 7, reason 16) net $-1,535 |


## tstep10m_25 on IR_NY06

Trade: fill 2024-05-02 14:09:23 UTC, side short, entry 17388.75, bare net $-3,005 -> managed net $-2,255

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 17389.00 | -0.25 | 0 | -0.25 | -150 (stop, pts vs entry) |  |
| 1 | 17390.00 | -1.25 | 1.75 | -1.25 | -150 (stop, pts vs entry) |  |
| 2 | 17392.25 | -3.5 | 1.75 | -4 | -150 (stop, pts vs entry) |  |
| 61 | 17406.75 | -18 | 1.75 | -25 | -150 (stop, pts vs entry) |  |
| 121 | 17426.25 | -37.5 | 1.75 | -39.25 | -150 (stop, pts vs entry) |  |
| 180 | 17426.50 | -37.75 | 1.75 | -50.5 | -150 (stop, pts vs entry) |  |
| 241 | 17440.25 | -51.5 | 1.75 | -53.75 | -150 (stop, pts vs entry) |  |
| 301 | 17454.00 | -65.25 | 1.75 | -68.25 | -150 (stop, pts vs entry) |  |
| 361 | 17458.00 | -69.25 | 1.75 | -73.75 | -150 (stop, pts vs entry) |  |
| 421 | 17460.75 | -72 | 1.75 | -83.25 | -150 (stop, pts vs entry) |  |
| 480 | 17454.50 | -65.75 | 1.75 | -83.25 | -150 (stop, pts vs entry) |  |
| 541 | 17451.00 | -62.25 | 1.75 | -83.25 | -150 (stop, pts vs entry) |  |
| 600 | 17451.50 | -62.75 | 1.75 | -83.25 | -112.5 (stop, pts vs entry) |  |
| 661 | 17453.50 | -64.75 | 1.75 | -83.25 | -112.5 (stop, pts vs entry) |  |
| 721 | 17443.25 | -54.5 | 1.75 | -83.25 | -112.5 (stop, pts vs entry) |  |
| 781 | 17446.00 | -57.25 | 1.75 | -83.25 | -112.5 (stop, pts vs entry) |  |
| 841 | 17469.75 | -81 | 1.75 | -83.25 | -112.5 (stop, pts vs entry) |  |
| 901 | 17490.25 | -101.5 | 1.75 | -103.75 | -112.5 (stop, pts vs entry) |  |
| 930 | 17492.50 | -103.75 | 1.75 | -106.5 | -112.5 (stop, pts vs entry) |  |
| 931 | 17491.75 | -103 | 1.75 | -106.5 | -112.5 (stop, pts vs entry) |  |
| 932 | 17492.75 | -104 | 1.75 | -106.5 | -112.5 (stop, pts vs entry) |  |
| 933 | 17492.00 | -103.25 | 1.75 | -106.5 | -112.5 (stop, pts vs entry) |  |
| 934 | 17493.50 | -104.75 | 1.75 | -106.5 | -112.5 (stop, pts vs entry) |  |
| 935 | 17495.00 | -106.25 | 1.75 | -107 | -112.5 (stop, pts vs entry) |  |
| 936 | 17495.50 | -106.75 | 1.75 | -108 | -112.5 (stop, pts vs entry) |  |
| 937 | 17497.00 | -108.25 | 1.75 | -109.25 | -112.5 (stop, pts vs entry) |  |
| 938 | 17495.75 | -107 | 1.75 | -109.25 | -112.5 (stop, pts vs entry) |  |
| 939 | 17494.25 | -105.5 | 1.75 | -109.25 | -112.5 (stop, pts vs entry) |  |
| 940 | 17496.25 | -107.5 | 1.75 | -109.25 | -112.5 (stop, pts vs entry) |  |
| 941 | 17499.75 | -111 | 1.75 | -111 | -112.5 (stop, pts vs entry) | EXIT: tstep10m_25 (ty 6, reason 11) net $-2,255 |

Trade: fill 2026-04-29 15:12:07 UTC, side short, entry 27223.50, bare net $75 -> managed net $-935

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 27223.75 | -0.25 | 0 | -0.25 | -150 (stop, pts vs entry) |  |
| 1 | 27225.25 | -1.75 | 0.5 | -1.75 | -150 (stop, pts vs entry) |  |
| 2 | 27227.25 | -3.75 | 0.5 | -3.75 | -150 (stop, pts vs entry) |  |
| 61 | 27239.50 | -16 | 0.5 | -17 | -150 (stop, pts vs entry) |  |
| 120 | 27236.00 | -12.5 | 0.5 | -17 | -150 (stop, pts vs entry) |  |
| 181 | 27231.50 | -8 | 0.5 | -17 | -150 (stop, pts vs entry) |  |
| 241 | 27245.00 | -21.5 | 3.75 | -24.25 | -150 (stop, pts vs entry) |  |
| 301 | 27255.00 | -31.5 | 3.75 | -32.5 | -150 (stop, pts vs entry) |  |
| 360 | 27254.75 | -31.25 | 3.75 | -37.75 | -150 (stop, pts vs entry) |  |
| 421 | 27246.00 | -22.5 | 3.75 | -38.5 | -150 (stop, pts vs entry) |  |
| 480 | 27263.00 | -39.5 | 3.75 | -42.5 | -150 (stop, pts vs entry) |  |
| 540 | 27259.75 | -36.25 | 3.75 | -42.5 | -150 (stop, pts vs entry) |  |
| 601 | 27268.25 | -44.75 | 3.75 | -48 | -112.5 (stop, pts vs entry) |  |
| 661 | 27261.50 | -38 | 3.75 | -48 | -112.5 (stop, pts vs entry) |  |
| 720 | 27274.50 | -51 | 3.75 | -51 | -112.5 (stop, pts vs entry) |  |
| 781 | 27272.00 | -48.5 | 3.75 | -52.25 | -112.5 (stop, pts vs entry) |  |
| 841 | 27274.00 | -50.5 | 3.75 | -53.5 | -112.5 (stop, pts vs entry) |  |
| 901 | 27281.25 | -57.75 | 3.75 | -58.5 | -112.5 (stop, pts vs entry) |  |
| 961 | 27266.75 | -43.25 | 3.75 | -59 | -112.5 (stop, pts vs entry) |  |
| 1021 | 27268.00 | -44.5 | 3.75 | -59 | -112.5 (stop, pts vs entry) |  |
| 1081 | 27284.25 | -60.75 | 3.75 | -63.5 | -112.5 (stop, pts vs entry) |  |
| 1141 | 27290.00 | -66.5 | 3.75 | -67.25 | -112.5 (stop, pts vs entry) |  |
| 1201 | 27275.75 | -52.25 | 3.75 | -68 | -75 (stop, pts vs entry) |  |
| 1261 | 27280.00 | -56.5 | 3.75 | -68 | -75 (stop, pts vs entry) |  |
| 1321 | 27279.00 | -55.5 | 3.75 | -68 | -75 (stop, pts vs entry) |  |
| 1380 | 27286.00 | -62.5 | 3.75 | -68 | -75 (stop, pts vs entry) |  |
| 1440 | 27291.00 | -67.5 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1500 | 27288.50 | -65 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1560 | 27282.50 | -59 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1621 | 27272.75 | -49.25 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1681 | 27283.75 | -60.25 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1741 | 27278.50 | -55 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1790 | 27273.25 | -49.75 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1791 | 27273.25 | -49.75 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1792 | 27271.75 | -48.25 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1793 | 27271.00 | -47.5 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1794 | 27270.25 | -46.75 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1795 | 27269.75 | -46.25 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1796 | 27270.25 | -46.75 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1797 | 27270.25 | -46.75 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1798 | 27270.50 | -47 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1799 | 27270.00 | -46.5 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1800 | 27270.50 | -47 | 3.75 | -69.75 | -75 (stop, pts vs entry) |  |
| 1801 | 27269.50 | -46 | 3.75 | -69.75 | -37.5 (stop, pts vs entry) | EXIT: tstep10m_25 (ty 7, reason 11) net $-935 |


## pull_scratch_fix15m on IR_NP06

Trade: fill 2025-03-11 16:43:04 UTC, side long, entry 19409.75, bare net $-3,005 -> managed net $-2,310

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 19409.75 | 0 | 0 | 0 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1 | 19406.25 | -3.5 | 1.75 | -3.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 2 | 19411.25 | 1.5 | 4.75 | -3.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 60 | 19372.75 | -37 | 4.75 | -38.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 120 | 19361.25 | -48.5 | 4.75 | -51.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 181 | 19370.00 | -39.75 | 4.75 | -51.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 240 | 19368.25 | -41.5 | 4.75 | -51.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 301 | 19374.50 | -35.25 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 361 | 19369.00 | -40.75 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 421 | 19378.25 | -31.5 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 480 | 19379.00 | -30.75 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 541 | 19389.00 | -20.75 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 600 | 19366.00 | -43.75 | 4.75 | -57.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 661 | 19321.50 | -88.25 | 4.75 | -93 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 721 | 19339.50 | -70.25 | 4.75 | -101 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 781 | 19348.25 | -61.5 | 4.75 | -101 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 840 | 19325.50 | -84.25 | 4.75 | -101 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 901 | 19297.00 | -112.75 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 960 | 19309.25 | -100.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1021 | 19318.25 | -91.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1081 | 19315.25 | -94.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1141 | 19306.75 | -103 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1142 | 19306.25 | -103.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1143 | 19304.50 | -105.25 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1144 | 19302.50 | -107.25 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1145 | 19304.00 | -105.75 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1146 | 19303.25 | -106.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1147 | 19302.50 | -107.25 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1148 | 19303.00 | -106.75 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1149 | 19302.25 | -107.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1150 | 19304.25 | -105.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1151 | 19303.50 | -106.25 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1152 | 19304.25 | -105.5 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1153 | 19300.75 | -109 | 4.75 | -113.75 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 | EXIT: pull_scratch_fix15m (ty 6, reason 18) net $-2,310 |

Trade: fill 2024-02-01 19:41:06 UTC, side short, entry 17400.75, bare net $-795 -> managed net $-635

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 17401.00 | -0.25 | 0 | -0.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1 | 17401.00 | -0.25 | 0 | -1 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 2 | 17402.00 | -1.25 | 0 | -1.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 61 | 17400.50 | 0.25 | 2.75 | -3.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 121 | 17403.25 | -2.5 | 2.75 | -3.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 181 | 17404.50 | -3.75 | 2.75 | -5.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 241 | 17404.25 | -3.5 | 2.75 | -5.5 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 301 | 17414.75 | -14 | 2.75 | -16 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 361 | 17424.25 | -23.5 | 2.75 | -24 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 420 | 17430.50 | -29.75 | 2.75 | -30 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 481 | 17427.50 | -26.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 541 | 17422.00 | -21.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 600 | 17426.75 | -26 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 661 | 17426.25 | -25.5 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 720 | 17427.50 | -26.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 780 | 17426.50 | -25.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 840 | 17423.25 | -22.5 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 900 | 17427.75 | -27 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 960 | 17424.00 | -23.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 999 | 17429.00 | -28.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1000 | 17429.50 | -28.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1001 | 17429.50 | -28.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1002 | 17430.50 | -29.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1002 | 17430.50 | -29.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1004 | 17431.00 | -30.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1005 | 17430.50 | -29.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1005 | 17430.00 | -29.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1007 | 17430.00 | -29.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1008 | 17431.25 | -30.5 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1009 | 17431.50 | -30.75 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 |  |
| 1009 | 17432.00 | -31.25 | 2.75 | -31.25 | decision at 900 s: open>=0 exit, else target->entry, stop->worst+1 | EXIT: pull_scratch_fix15m (ty 6, reason 18) net $-635 |


## chand3 on IR_NY01

Trade: fill 2026-07-21 14:10:39 UTC, side short, entry 29068.25, bare net $-3,005 -> managed net $-1,895

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 29068.25 | 0 | 0 | 0 | inactive (best<=0), ATR 32.6 pts |  |
| 1 | 29067.25 | 1 | 1.25 | -1.5 | -96.69 (trail, pts vs entry; ATR 32.6 pts) |  |
| 2 | 29067.75 | 0.5 | 1.25 | -1.5 | -96.69 (trail, pts vs entry; ATR 32.6 pts) |  |
| 61 | 29080.25 | -12 | 4 | -21.25 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 120 | 29091.00 | -22.75 | 4 | -32.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 180 | 29098.25 | -30 | 4 | -34.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 241 | 29124.25 | -56 | 4 | -69 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 301 | 29083.75 | -15.5 | 4 | -69 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 361 | 29075.75 | -7.5 | 4 | -69 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 420 | 29076.25 | -8 | 4 | -69 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 481 | 29147.00 | -78.75 | 4 | -80.5 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 486 | 29149.25 | -81 | 4 | -84.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 487 | 29146.25 | -78 | 4 | -84.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 488 | 29149.50 | -81.25 | 4 | -84.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 489 | 29154.50 | -86.25 | 4 | -87.5 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 490 | 29155.00 | -86.75 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 491 | 29152.50 | -84.25 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 492 | 29154.75 | -86.5 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 493 | 29155.50 | -87.25 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 494 | 29154.25 | -86 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 495 | 29154.25 | -86 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 496 | 29155.25 | -87 | 4 | -89.75 | -93.94 (trail, pts vs entry; ATR 32.6 pts) |  |
| 497 | 29161.50 | -93.25 | 4 | -93.25 | -93.94 (trail, pts vs entry; ATR 32.6 pts) | EXIT: chand3 (ty 6, reason 12) net $-1,895 |

Trade: fill 2024-12-03 15:08:14 UTC, side long, entry 21219.75, bare net $75 -> managed net $-685

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 21219.75 | 0 | 0 | 0 | inactive (best<=0), ATR 12.3 pts |  |
| 0 | 21219.00 | -0.75 | 0.5 | -0.75 | -36.54 (trail, pts vs entry; ATR 12.3 pts) |  |
| 2 | 21218.25 | -1.5 | 0.5 | -2 | -36.54 (trail, pts vs entry; ATR 12.3 pts) |  |
| 60 | 21220.00 | 0.25 | 1 | -6 | -36.04 (trail, pts vs entry; ATR 12.3 pts) |  |
| 120 | 21203.00 | -16.75 | 1 | -16.75 | -36.04 (trail, pts vs entry; ATR 12.3 pts) |  |
| 181 | 21205.75 | -14 | 1 | -22.75 | -36.04 (trail, pts vs entry; ATR 12.3 pts) |  |
| 240 | 21218.25 | -1.5 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 300 | 21216.00 | -3.75 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 361 | 21207.50 | -12.25 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 420 | 21215.00 | -4.75 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 481 | 21216.75 | -3 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 541 | 21217.75 | -2 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 600 | 21211.25 | -8.5 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 660 | 21207.25 | -12.5 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 720 | 21199.50 | -20.25 | 3.25 | -22.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 728 | 21196.50 | -23.25 | 3.25 | -24.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 729 | 21193.25 | -26.5 | 3.25 | -26.75 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 730 | 21192.75 | -27 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 731 | 21192.50 | -27.25 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 732 | 21192.75 | -27 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 734 | 21194.00 | -25.75 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 735 | 21193.75 | -26 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 736 | 21194.25 | -25.5 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 736 | 21194.00 | -25.75 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 737 | 21192.00 | -27.75 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 738 | 21193.50 | -26.25 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) |  |
| 739 | 21193.75 | -26 | 3.25 | -28.5 | -33.79 (trail, pts vs entry; ATR 12.3 pts) | EXIT: chand3 (ty 6, reason 12) net $-685 |


## scr60_b2 on IR_NY01

Trade: fill 2025-07-31 13:46:30 UTC, side short, entry 23611.25, bare net $75 -> managed net $-50

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 23611.50 | -0.25 | 0 | -0.25 | not armed (worst>-60) |  |
| 0 | 23611.25 | 0 | 0 | -0.25 | not armed (worst>-60) |  |
| 1 | 23615.00 | -3.75 | 0.5 | -4 | not armed (worst>-60) |  |
| 60 | 23632.00 | -20.75 | 0.5 | -21.25 | not armed (worst>-60) |  |
| 120 | 23648.50 | -37.25 | 0.5 | -40.5 | not armed (worst>-60) |  |
| 180 | 23651.75 | -40.5 | 0.5 | -50 | not armed (worst>-60) |  |
| 240 | 23656.75 | -45.5 | 0.5 | -50 | not armed (worst>-60) |  |
| 300 | 23654.50 | -43.25 | 0.5 | -53 | not armed (worst>-60) |  |
| 360 | 23673.00 | -61.75 | 0.5 | -63.75 | armed |  |
| 420 | 23685.00 | -73.75 | 0.5 | -73.75 | armed |  |
| 480 | 23686.75 | -75.5 | 0.5 | -81.5 | armed |  |
| 540 | 23682.00 | -70.75 | 0.5 | -81.5 | armed |  |
| 600 | 23683.50 | -72.25 | 0.5 | -81.5 | armed |  |
| 660 | 23697.50 | -86.25 | 0.5 | -88.5 | armed |  |
| 720 | 23691.25 | -80 | 0.5 | -93.75 | armed |  |
| 780 | 23689.50 | -78.25 | 0.5 | -93.75 | armed |  |
| 840 | 23671.50 | -60.25 | 0.5 | -93.75 | armed |  |
| 900 | 23675.50 | -64.25 | 0.5 | -93.75 | armed |  |
| 960 | 23682.50 | -71.25 | 0.5 | -93.75 | armed |  |
| 1020 | 23685.00 | -73.75 | 0.5 | -93.75 | armed |  |
| 1080 | 23682.50 | -71.25 | 0.5 | -93.75 | armed |  |
| 1140 | 23668.50 | -57.25 | 0.5 | -93.75 | armed |  |
| 1200 | 23672.00 | -60.75 | 0.5 | -93.75 | armed |  |
| 1260 | 23692.75 | -81.5 | 0.5 | -93.75 | armed |  |
| 1320 | 23687.75 | -76.5 | 0.5 | -93.75 | armed |  |
| 1380 | 23690.50 | -79.25 | 0.5 | -93.75 | armed |  |
| 1440 | 23677.50 | -66.25 | 0.5 | -93.75 | armed |  |
| 1500 | 23678.50 | -67.25 | 0.5 | -93.75 | armed |  |
| 1560 | 23655.00 | -43.75 | 0.5 | -93.75 | armed |  |
| 1620 | 23666.00 | -54.75 | 0.5 | -93.75 | armed |  |
| 1680 | 23670.75 | -59.5 | 0.5 | -93.75 | armed |  |
| 1740 | 23670.50 | -59.25 | 0.5 | -93.75 | armed |  |
| 1800 | 23675.75 | -64.5 | 0.5 | -93.75 | armed |  |
| 1860 | 23670.50 | -59.25 | 0.5 | -93.75 | armed |  |
| 1921 | 23666.00 | -54.75 | 0.5 | -93.75 | armed |  |
| 1981 | 23667.75 | -56.5 | 0.5 | -93.75 | armed |  |
| 2040 | 23669.00 | -57.75 | 0.5 | -93.75 | armed |  |
| 2100 | 23645.75 | -34.5 | 0.5 | -93.75 | armed |  |
| 2160 | 23637.00 | -25.75 | 0.5 | -93.75 | armed |  |
| 2220 | 23653.50 | -42.25 | 0.5 | -93.75 | armed |  |
| 2280 | 23650.00 | -38.75 | 0.5 | -93.75 | armed |  |
| 2340 | 23642.75 | -31.5 | 0.5 | -93.75 | armed |  |
| 2400 | 23638.00 | -26.75 | 0.5 | -93.75 | armed |  |
| 2460 | 23634.00 | -22.75 | 0.5 | -93.75 | armed |  |
| 2520 | 23650.50 | -39.25 | 0.5 | -93.75 | armed |  |
| 2581 | 23641.00 | -29.75 | 0.5 | -93.75 | armed |  |
| 2640 | 23649.50 | -38.25 | 0.5 | -93.75 | armed |  |
| 2700 | 23649.00 | -37.75 | 0.5 | -93.75 | armed |  |
| 2760 | 23648.50 | -37.25 | 0.5 | -93.75 | armed |  |
| 2820 | 23634.25 | -23 | 0.5 | -93.75 | armed |  |
| 2880 | 23620.00 | -8.75 | 0.5 | -93.75 | armed |  |
| 2922 | 23620.50 | -9.25 | 0.5 | -93.75 | armed |  |
| 2923 | 23622.25 | -11 | 0.5 | -93.75 | armed |  |
| 2924 | 23620.50 | -9.25 | 0.5 | -93.75 | armed |  |
| 2925 | 23617.00 | -5.75 | 0.5 | -93.75 | armed |  |
| 2926 | 23615.00 | -3.75 | 0.5 | -93.75 | armed |  |
| 2927 | 23615.50 | -4.25 | 0.5 | -93.75 | armed |  |
| 2928 | 23615.50 | -4.25 | 0.5 | -93.75 | armed |  |
| 2929 | 23617.00 | -5.75 | 0.5 | -93.75 | armed |  |
| 2930 | 23617.25 | -6 | 0.5 | -93.75 | armed |  |
| 2931 | 23614.75 | -3.5 | 0.5 | -93.75 | armed |  |
| 2932 | 23613.00 | -1.75 | 0.5 | -93.75 | armed |  |
| 2933 | 23612.50 | -1.25 | 0.5 | -93.75 | armed | EXIT: scr60_b2 (ty 7, reason 3) net $-50 |

Trade: fill 2025-04-02 14:07:26 UTC, side long, entry 19588.50, bare net $75 -> managed net $-30

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 19588.25 | -0.25 | 0 | -0.25 | not armed (worst>-60) |  |
| 1 | 19587.75 | -0.75 | 0.25 | -0.75 | not armed (worst>-60) |  |
| 2 | 19588.25 | -0.25 | 0.75 | -2.25 | not armed (worst>-60) |  |
| 61 | 19552.50 | -36 | 0.75 | -38.75 | not armed (worst>-60) |  |
| 121 | 19532.00 | -56.5 | 0.75 | -57.5 | not armed (worst>-60) |  |
| 181 | 19533.00 | -55.5 | 0.75 | -70.25 | armed |  |
| 241 | 19503.25 | -85.25 | 0.75 | -97.25 | armed |  |
| 301 | 19526.25 | -62.25 | 0.75 | -97.25 | armed |  |
| 361 | 19534.25 | -54.25 | 0.75 | -97.25 | armed |  |
| 421 | 19520.50 | -68 | 0.75 | -97.25 | armed |  |
| 481 | 19528.25 | -60.25 | 0.75 | -97.25 | armed |  |
| 541 | 19550.50 | -38 | 0.75 | -97.25 | armed |  |
| 601 | 19560.75 | -27.75 | 0.75 | -97.25 | armed |  |
| 661 | 19570.50 | -18 | 0.75 | -97.25 | armed |  |
| 721 | 19551.50 | -37 | 0.75 | -97.25 | armed |  |
| 781 | 19557.25 | -31.25 | 0.75 | -97.25 | armed |  |
| 840 | 19570.00 | -18.5 | 0.75 | -97.25 | armed |  |
| 901 | 19569.50 | -19 | 0.75 | -97.25 | armed |  |
| 956 | 19573.00 | -15.5 | 0.75 | -97.25 | armed |  |
| 957 | 19576.25 | -12.25 | 0.75 | -97.25 | armed |  |
| 958 | 19574.00 | -14.5 | 0.75 | -97.25 | armed |  |
| 959 | 19576.25 | -12.25 | 0.75 | -97.25 | armed |  |
| 960 | 19577.75 | -10.75 | 0.75 | -97.25 | armed |  |
| 961 | 19577.50 | -11 | 0.75 | -97.25 | armed |  |
| 962 | 19578.25 | -10.25 | 0.75 | -97.25 | armed |  |
| 963 | 19579.00 | -9.5 | 0.75 | -97.25 | armed |  |
| 964 | 19581.75 | -6.75 | 0.75 | -97.25 | armed |  |
| 965 | 19585.00 | -3.5 | 0.75 | -97.25 | armed |  |
| 966 | 19586.00 | -2.5 | 0.75 | -97.25 | armed |  |
| 967 | 19587.00 | -1.5 | 0.75 | -97.25 | armed | EXIT: scr60_b2 (ty 7, reason 3) net $-30 |


## spd25pt_60s on IR_NP03

Trade: fill 2025-04-28 19:15:07 UTC, side short, entry 19472.25, bare net $-1,045 -> managed net $-1,460

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 19472.25 | 0 | 0 | 0 | move vs 60 s ago 0.00 pt (cut at >= 25.00 and open<0) |  |
| 1 | 19472.00 | 0.25 | 0.75 | -0.75 | move vs 60 s ago -0.25 pt (cut at >= 25.00 and open<0) |  |
| 2 | 19472.25 | 0 | 0.75 | -0.75 | move vs 60 s ago 0.00 pt (cut at >= 25.00 and open<0) |  |
| 61 | 19473.75 | -1.5 | 2.25 | -9.25 | move vs 60 s ago 1.00 pt (cut at >= 25.00 and open<0) |  |
| 121 | 19477.25 | -5 | 2.25 | -9.75 | move vs 60 s ago 3.50 pt (cut at >= 25.00 and open<0) |  |
| 181 | 19477.50 | -5.25 | 2.25 | -9.75 | move vs 60 s ago 0.00 pt (cut at >= 25.00 and open<0) |  |
| 241 | 19485.00 | -12.75 | 2.25 | -14.25 | move vs 60 s ago 7.50 pt (cut at >= 25.00 and open<0) |  |
| 301 | 19486.25 | -14 | 2.25 | -15.75 | move vs 60 s ago 0.75 pt (cut at >= 25.00 and open<0) |  |
| 361 | 19496.50 | -24.25 | 2.25 | -27 | move vs 60 s ago 10.25 pt (cut at >= 25.00 and open<0) |  |
| 421 | 19504.25 | -32 | 2.25 | -34.25 | move vs 60 s ago 7.75 pt (cut at >= 25.00 and open<0) |  |
| 481 | 19508.75 | -36.5 | 2.25 | -38.5 | move vs 60 s ago 4.50 pt (cut at >= 25.00 and open<0) |  |
| 541 | 19504.75 | -32.5 | 2.25 | -41.5 | move vs 60 s ago -4.00 pt (cut at >= 25.00 and open<0) |  |
| 601 | 19503.50 | -31.25 | 2.25 | -41.5 | move vs 60 s ago -1.25 pt (cut at >= 25.00 and open<0) |  |
| 661 | 19509.00 | -36.75 | 2.25 | -41.5 | move vs 60 s ago 5.25 pt (cut at >= 25.00 and open<0) |  |
| 721 | 19511.00 | -38.75 | 2.25 | -41.5 | move vs 60 s ago 2.00 pt (cut at >= 25.00 and open<0) |  |
| 781 | 19511.50 | -39.25 | 2.25 | -41.5 | move vs 60 s ago 1.75 pt (cut at >= 25.00 and open<0) |  |
| 841 | 19512.50 | -40.25 | 2.25 | -42.25 | move vs 60 s ago 1.00 pt (cut at >= 25.00 and open<0) |  |
| 901 | 19506.50 | -34.25 | 2.25 | -42.25 | move vs 60 s ago -5.50 pt (cut at >= 25.00 and open<0) |  |
| 961 | 19514.00 | -41.75 | 2.25 | -42.25 | move vs 60 s ago 7.50 pt (cut at >= 25.00 and open<0) |  |
| 1021 | 19508.50 | -36.25 | 2.25 | -44 | move vs 60 s ago -5.00 pt (cut at >= 25.00 and open<0) |  |
| 1081 | 19514.00 | -41.75 | 2.25 | -45.25 | move vs 60 s ago 5.00 pt (cut at >= 25.00 and open<0) |  |
| 1141 | 19514.50 | -42.25 | 2.25 | -46.75 | move vs 60 s ago 0.50 pt (cut at >= 25.00 and open<0) |  |
| 1201 | 19503.75 | -31.5 | 2.25 | -47.75 | move vs 60 s ago -10.75 pt (cut at >= 25.00 and open<0) |  |
| 1261 | 19513.25 | -41 | 2.25 | -51.75 | move vs 60 s ago 9.50 pt (cut at >= 25.00 and open<0) |  |
| 1321 | 19507.50 | -35.25 | 2.25 | -51.75 | move vs 60 s ago -6.50 pt (cut at >= 25.00 and open<0) |  |
| 1380 | 19508.50 | -36.25 | 2.25 | -51.75 | move vs 60 s ago 1.00 pt (cut at >= 25.00 and open<0) |  |
| 1441 | 19509.25 | -37 | 2.25 | -51.75 | move vs 60 s ago 1.25 pt (cut at >= 25.00 and open<0) |  |
| 1501 | 19510.75 | -38.5 | 2.25 | -51.75 | move vs 60 s ago 1.50 pt (cut at >= 25.00 and open<0) |  |
| 1561 | 19517.25 | -45 | 2.25 | -51.75 | move vs 60 s ago 6.50 pt (cut at >= 25.00 and open<0) |  |
| 1621 | 19518.25 | -46 | 2.25 | -51.75 | move vs 60 s ago 0.50 pt (cut at >= 25.00 and open<0) |  |
| 1681 | 19519.25 | -47 | 2.25 | -51.75 | move vs 60 s ago 1.00 pt (cut at >= 25.00 and open<0) |  |
| 1741 | 19516.50 | -44.25 | 2.25 | -51.75 | move vs 60 s ago -4.50 pt (cut at >= 25.00 and open<0) |  |
| 1801 | 19517.25 | -45 | 2.25 | -51.75 | move vs 60 s ago 0.75 pt (cut at >= 25.00 and open<0) |  |
| 1861 | 19523.50 | -51.25 | 2.25 | -56.5 | move vs 60 s ago 6.25 pt (cut at >= 25.00 and open<0) |  |
| 1921 | 19528.25 | -56 | 2.25 | -62 | move vs 60 s ago 4.75 pt (cut at >= 25.00 and open<0) |  |
| 1980 | 19526.00 | -53.75 | 2.25 | -62 | move vs 60 s ago -2.25 pt (cut at >= 25.00 and open<0) |  |
| 2041 | 19524.25 | -52 | 2.25 | -62 | move vs 60 s ago -1.25 pt (cut at >= 25.00 and open<0) |  |
| 2083 | 19524.25 | -52 | 2.25 | -62 | move vs 60 s ago 4.00 pt (cut at >= 25.00 and open<0) |  |
| 2084 | 19524.75 | -52.5 | 2.25 | -62 | move vs 60 s ago 6.75 pt (cut at >= 25.00 and open<0) |  |
| 2085 | 19525.00 | -52.75 | 2.25 | -62 | move vs 60 s ago 6.75 pt (cut at >= 25.00 and open<0) |  |
| 2086 | 19526.25 | -54 | 2.25 | -62 | move vs 60 s ago 8.00 pt (cut at >= 25.00 and open<0) |  |
| 2087 | 19525.25 | -53 | 2.25 | -62 | move vs 60 s ago 6.75 pt (cut at >= 25.00 and open<0) |  |
| 2088 | 19526.75 | -54.5 | 2.25 | -62 | move vs 60 s ago 7.75 pt (cut at >= 25.00 and open<0) |  |
| 2089 | 19526.50 | -54.25 | 2.25 | -62 | move vs 60 s ago 7.00 pt (cut at >= 25.00 and open<0) |  |
| 2090 | 19525.75 | -53.5 | 2.25 | -62 | move vs 60 s ago 6.25 pt (cut at >= 25.00 and open<0) |  |
| 2091 | 19526.00 | -53.75 | 2.25 | -62 | move vs 60 s ago 7.75 pt (cut at >= 25.00 and open<0) |  |
| 2092 | 19528.00 | -55.75 | 2.25 | -62 | move vs 60 s ago 9.25 pt (cut at >= 25.00 and open<0) |  |
| 2093 | 19526.50 | -54.25 | 2.25 | -62 | move vs 60 s ago 8.00 pt (cut at >= 25.00 and open<0) |  |
| 2094 | 19547.75 | -75.5 | 2.25 | -76.5 | move vs 60 s ago 28.75 pt (cut at >= 25.00 and open<0) | EXIT: spd25pt_60s (ty 7, reason 4) net $-1,460 |

Trade: fill 2026-03-03 18:30:01 UTC, side short, entry 24744.75, bare net $75 -> managed net $-640

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 24744.75 | 0 | 0 | 0 | move vs 60 s ago 0.00 pt (cut at >= 25.00 and open<0) |  |
| 0 | 24745.50 | -0.75 | 0 | -0.75 | move vs 60 s ago 0.75 pt (cut at >= 25.00 and open<0) |  |
| 1 | 24746.00 | -1.25 | 0 | -2.5 | move vs 60 s ago 1.25 pt (cut at >= 25.00 and open<0) |  |
| 60 | 24752.00 | -7.25 | 2.75 | -9.75 | move vs 60 s ago 5.50 pt (cut at >= 25.00 and open<0) |  |
| 120 | 24757.75 | -13 | 2.75 | -15.75 | move vs 60 s ago 5.75 pt (cut at >= 25.00 and open<0) |  |
| 181 | 24765.50 | -20.75 | 2.75 | -26 | move vs 60 s ago 7.25 pt (cut at >= 25.00 and open<0) |  |
| 191 | 24768.25 | -23.5 | 2.75 | -26 | move vs 60 s ago 15.00 pt (cut at >= 25.00 and open<0) |  |
| 192 | 24767.25 | -22.5 | 2.75 | -26 | move vs 60 s ago 14.25 pt (cut at >= 25.00 and open<0) |  |
| 193 | 24765.75 | -21 | 2.75 | -26 | move vs 60 s ago 14.00 pt (cut at >= 25.00 and open<0) |  |
| 194 | 24765.00 | -20.25 | 2.75 | -26 | move vs 60 s ago 14.00 pt (cut at >= 25.00 and open<0) |  |
| 195 | 24765.00 | -20.25 | 2.75 | -26 | move vs 60 s ago 13.25 pt (cut at >= 25.00 and open<0) |  |
| 197 | 24765.25 | -20.5 | 2.75 | -26 | move vs 60 s ago 15.00 pt (cut at >= 25.00 and open<0) |  |
| 198 | 24766.00 | -21.25 | 2.75 | -26 | move vs 60 s ago 16.50 pt (cut at >= 25.00 and open<0) |  |
| 198 | 24764.25 | -19.5 | 2.75 | -26 | move vs 60 s ago 15.50 pt (cut at >= 25.00 and open<0) |  |
| 199 | 24766.00 | -21.25 | 2.75 | -26 | move vs 60 s ago 15.50 pt (cut at >= 25.00 and open<0) |  |
| 200 | 24767.50 | -22.75 | 2.75 | -26 | move vs 60 s ago 18.25 pt (cut at >= 25.00 and open<0) |  |
| 201 | 24768.75 | -24 | 2.75 | -26 | move vs 60 s ago 20.25 pt (cut at >= 25.00 and open<0) |  |
| 202 | 24778.25 | -33.5 | 2.75 | -33.75 | move vs 60 s ago 30.00 pt (cut at >= 25.00 and open<0) | EXIT: spd25pt_60s (ty 7, reason 4) net $-640 |


## step_f75_g10pt on IR_NP03

Trade: fill 2025-11-19 17:15:02 UTC, side long, entry 24616.25, bare net $75 -> managed net $-225

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 24616.25 | 0 | 0 | 0 | -150.00 (stop) |  |
| 1 | 24617.00 | 0.75 | 1 | -1 | -150.00 (stop) |  |
| 2 | 24617.75 | 1.5 | 3 | -1 | -10 (stop) after best>=3.00 |  |
| 2 | 24616.75 | 0.5 | 3 | -1 | -10 (stop) after best>=3.00 |  |
| 4 | 24615.25 | -1 | 3 | -2.75 | -10 (stop) after best>=3.00 |  |
| 5 | 24614.50 | -1.75 | 3 | -2.75 | -10 (stop) after best>=3.00 |  |
| 6 | 24611.00 | -5.25 | 3 | -6.75 | -10 (stop) after best>=3.00 |  |
| 6 | 24609.75 | -6.5 | 3 | -7.5 | -10 (stop) after best>=3.00 |  |
| 8 | 24611.00 | -5.25 | 3 | -7.5 | -10 (stop) after best>=3.00 |  |
| 9 | 24608.50 | -7.75 | 3 | -9 | -10 (stop) after best>=3.00 |  |
| 9 | 24609.75 | -6.5 | 3 | -9 | -10 (stop) after best>=3.00 |  |
| 11 | 24609.25 | -7 | 3 | -9 | -10 (stop) after best>=3.00 |  |
| 11 | 24606.75 | -9.5 | 3 | -9.75 | -10 (stop) after best>=3.00 |  |
| 12 | 24609.25 | -7 | 3 | -9.75 | -10 (stop) after best>=3.00 | EXIT: step_f75_g10pt (ty 6, reason 10) net $-225 |

Trade: fill 2024-03-04 20:45:01 UTC, side long, entry 18285.75, bare net $-550 -> managed net $-205

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 18285.50 | -0.25 | 0 | -0.25 | -150.00 (stop) |  |
| 1 | 18285.00 | -0.75 | 0.25 | -1.25 | -150.00 (stop) |  |
| 2 | 18286.75 | 1 | 1.75 | -1.25 | -150.00 (stop) |  |
| 61 | 18280.00 | -5.75 | 4 | -7 | -10 (stop) after best>=3.00 |  |
| 121 | 18284.00 | -1.75 | 4 | -7 | -10 (stop) after best>=3.00 |  |
| 129 | 18280.25 | -5.5 | 4 | -7 | -10 (stop) after best>=3.00 |  |
| 130 | 18277.25 | -8.5 | 4 | -8.5 | -10 (stop) after best>=3.00 |  |
| 131 | 18277.75 | -8 | 4 | -8.5 | -10 (stop) after best>=3.00 |  |
| 132 | 18278.25 | -7.5 | 4 | -8.5 | -10 (stop) after best>=3.00 |  |
| 133 | 18277.75 | -8 | 4 | -8.5 | -10 (stop) after best>=3.00 |  |
| 134 | 18276.25 | -9.5 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 135 | 18277.00 | -8.75 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 136 | 18276.25 | -9.5 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 137 | 18277.25 | -8.5 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 138 | 18277.50 | -8.25 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 139 | 18278.50 | -7.25 | 4 | -9.75 | -10 (stop) after best>=3.00 |  |
| 140 | 18277.00 | -8.75 | 4 | -9.75 | -10 (stop) after best>=3.00 | EXIT: step_f75_g10pt (ty 6, reason 10) net $-205 |


## trend0.5 on IR_NY09 (entry side): blocked signals

| signal time (UTC) | side | session open to signal, trade direction (pt) | F: median session range of last 20 same-code sessions (pt) | block line -0.5 x F (pt) | decision |
|---|---|---|---|---|---|
| 2023-06-09 14:41:12 | short | -60.25 | 119.12 | -59.56 | BLOCK |
| 2023-10-02 15:37:54 | short | -115.50 | 133.75 | -66.88 | BLOCK |
| 2023-11-07 16:47:54 | short | -83.50 | 138.50 | -69.25 | BLOCK |
| 2023-12-05 16:20:59 | short | -74.00 | 112.88 | -56.44 | BLOCK |
| 2024-01-02 15:00:49 | long | -79.75 | 118.00 | -59.00 | BLOCK |
| 2024-01-11 15:20:20 | long | -94.00 | 108.38 | -54.19 | BLOCK |
| 2024-04-03 15:56:05 | short | -158.50 | 142.12 | -71.06 | BLOCK |
| 2024-07-01 14:18:34 | long | -80.25 | 139.12 | -69.56 | BLOCK |
| 2024-09-06 15:00:45 | long | -320.50 | 228.50 | -114.25 | BLOCK |
| 2024-10-04 14:17:29 | long | -106.50 | 201.75 | -100.88 | BLOCK |
| 2024-11-01 14:43:45 | short | -113.25 | 171.25 | -85.62 | BLOCK |
| 2024-11-18 16:52:58 | short | -100.00 | 168.88 | -84.44 | BLOCK |

32 signals meet the block line in 42 months (27 of them would have been entries of the bare book; the rest fell inside an open trade); gain/cost: IRM_affected.md.


## kmax2 on IR_NP06 (entry side): the entries dropped after 2 managed losses in the session day (day = ET day rolled at 18:00; shown inside the stack part5pt + pull_scratch_fix15m, whose exits make the losses)

| dropped signal (UTC) | day key | managed losses already taken that day (entry UTC : $) |
|---|---|---|
| 2023-08-22 19:41:03 | 20230822 | 16:16:27 : -422; 17:15:19 : -342 |
| 2023-08-22 19:44:55 | 20230822 | 16:16:27 : -422; 17:15:19 : -342 |
| 2024-08-27 19:32:50 | 20240827 | 17:15:17 : -535; 19:04:34 : -285 |
| 2024-08-27 19:53:43 | 20240827 | 17:15:17 : -535; 19:04:34 : -285 |
| 2024-12-26 20:59:54 | 20241226 | 18:01:48 : -350; 19:34:49 : -482 |

5 signals dropped in 42 months.


## ADDITIONAL CODE FACTS checked in ir_mgr.py (02:40Z) that differ from IRM's simulator (all minor; none changes a conclusion)
- tstop: first rule; mins >= N -> exit all (winner or loser). IRM tx = same (time cap exit at the first print >= N min).
- ts: at mins >= N: if open >= 0 and not yet: stop to entry AND arm; if open < 0: arm; later, armed and open >= 0 -> market exit ("tscratch"). IRM's ts exits only when it was under water at the N-min check; the engine also arms after the break-even tighten.
- tstep: k = floor(mins / N), acts once per new k; level = entry - side x R x max(0, 1 - frac x k); applied only if >= 0.25 pt (1 tick) tighter than the current stop and than the last level (tgt_stop). Same as IRM except IRM does not enforce the 1-tick minimum.
- recov: once per trade, when worst R <= -x and open R >= -0.05 R: stop = worst decision-second price - side x 0.25 pt. IRM's worst is the tick-level extreme and recovers to within a fixed pt band.
- chand / swing / psar: need the book's own bars (xbars); evaluated every 5 s only when price is beyond entry in the trade direction (open > 0, not best > 0); level = best price - side x k x ATR of the last closed bar of the book's bars. IRM's chand uses a 1-minute clock-bar ATR (mean range of the 30 min before the signal) and best > 0 each second: an approximation. The only delivered stack with chand (NY01) is retracted with the part stacks; if the relay codes chand it should use the book's own bars.
- spd: price = first stored decision-second price at or after now - 60 s (history of decision seconds), same as IRM within one second.
