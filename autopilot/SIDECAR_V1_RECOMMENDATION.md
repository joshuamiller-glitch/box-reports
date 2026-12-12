# SIDECAR V1 RECOMMENDATION (EX-LON, 12 Dec 2026; research only; for W-OPS to build bundle_v002)

Nothing here changes the execution server, a live chart, a key, spend or data. Every number is a TAPE result on EX-LON's ten Asia / London books (MX16, N0122, V3B16, AS-RSI, AS-PNF, AS-FADE, RDO6, LO-CRUDE, LO-BOND, LNB09) at the base lots, walk-forward on closed trades; the live rows are the 189 Asia / London live trades of 23 Nov - 11 Dec. Objective columns are shown first in the posts; income is the price.

## 1. Models to ship (strategy-only inputs; folders /mnt/l2/l2vast/_models/<target>_<family>/strategy_only_final/)
| model (target folder) | what its score means | asked | inputs (features.json) | hold-out AUC (mean of lgbm + xgb + cat + logit) |
|---|---|---|---|---|
| f_entry_straight_stop | at the fill: the trade goes straight to its stop (stop exit, best never T/6) | once, at the fill | 48 (FEATURE_BOOK section 10) | 0.682 |
| a_rest_worse | closing now beats holding (the rest of the trade ends below the open profit) | every 30 s while a trade is open (research grid 30, 60, 120, ... 7,200 s; any second works) | 53 (sections 1-6) | 0.665 |
| d_straight_stop | the trade goes straight to its stop | at 5 / 10 / 20 / 60 s after the fill (t is an input) | 53 | 0.779 |
| c_best_next_h1 | the best open profit is final for the next minute and a give-back of >= R/6 follows | only when open profit is within 0.1 R of the best and best > 0 | 53 | 0.732 |
| b_stop_before_target (optional) | the trade ends at its stop | every 30 s | 53 | 0.741 |
NOT recommended: e_add_pays (no add cell), c_best_next_h15 (acts on 3 percent of trades), g_next_trade_loses / g_session_giveback (weak: 0.61-0.67 out of sample; keep as a log-only read), the cross-market `full` sets (RTY / NKD / 6J / CL / ZN / ZB / 6E / GC add nothing: ensemble AUC within 0.01 and worse on c).

## 2. Family: the MEAN OF FOUR calibrated models (lgbm, xgb, cat, logit); drop the MLP
Hold-out AUC (entries from 2026-07-01; trained before 2026-05-01; calibrated May-June): a: all five 0.664, trees only 0.663, trees + logit 0.665, lgbm alone 0.660, logistic alone 0.648. b: 0.741 / 0.743 / 0.741 / 0.741 / 0.707. c1: 0.732 / 0.730 / 0.732 / 0.726 / 0.718. d: 0.778 / 0.777 / 0.779 / 0.776 / 0.768. f_entry: 0.684 / 0.677 / 0.682 / 0.667 / 0.676. So the plain mean of lgbm + xgb + cat + logit equals the five-model mean within 0.002 (the MLP is the weakest, 0.60-0.65, and the largest per-score cost); ONE LightGBM ALONE loses 0.004-0.017 (0.004 on a, b, d; 0.006 on c1; 0.017 on f_entry): if the sidecar must be minimal, ship lgbm alone for a, b, c1, d and the four-model mean only for f_entry; a LOGISTIC model alone loses 0.02-0.03 on b and c: not enough. A logistic stack on the calibration window does not beat the plain mean (0.663 vs 0.664 on a, 0.742 vs 0.741 on b). One pooled model for all books (a model per book type or the book id as an input changes AUC by 0.004 or less).

## 3. THE BAND TABLE (thresholds on the CALIBRATED ensemble probability; first second the condition holds; once per trade unless stated)
| band | action | evidence (objective columns first; price last) |
|---|---|---|
| f_entry_straight_stop >= 0.25 at the fill | enter at HALF the lots | 12-month walk-forward, 13 percent of the entries: full-stop$ +2.9M of 28.7M, best-before-red +2.8M, worst day +38k, losing run +22k, days below half-peak -1, largest loss 0; price -135k of 6.5M income |
| a_rest_worse >= 0.70 | SELL HALF (once; a 1-lot position: pull the stop to open profit minus a quarter of the stop) | hold-out (Jul-Dec, 3,008 trades, acts on 36 percent): full-stop$ +8.2M of 15.0M, worst day +70k, losing run +33k, largest loss 0, price +170k (it earned); 12-month walk-forward: full-stop$ +16.4M of 29.3M, worst day +50k, price -542k of 6.5M; LIVE 187 rows: full-stop$ +208k of 313k, worst day -5.9k (worse), price -17k |
| d_straight_stop >= 0.50 at 20 s (or at 60 s) | CLOSE ALL | 12-month walk-forward, 3 percent of trades (171 of 6,288) at 20 s: full-stop$ +1.5M, worst day +60k, losing run +18k, price +108k (it earns); at 60 s (4 percent): full-stop$ +1.9M, worst day -21k (worse), price +187k; at >= 0.3 at 20 s: acts on 12 percent, full-stop$ +5.4M, worst day +13k, price -447k |
| c_best_next_h1 >= 0.30 (at the best only) | SELL HALF (optional) | hold-out: acts on 31 percent of trades: full-stop$ +3.9M, worst day +14k, price -476k (TIGHTEN to the trail costs -921k): an EXPENSIVE band: ship it log-only first |
| b_stop_before_target >= 0.80 (optional) | CLOSE ALL | 12-month walk-forward: full-stop$ +10.2M, worst day +61k, price +82k (acts on 18 percent) |
Not model bands: the DOLLAR-RISK CAP PER TRADE (lots = min(base, floor(cap / (stop x 20))): see the post of this date: at a 10k cap LO-CRUDE 24 -> 5 lots turns its largest loss from -43.3k to -9.0k) and the GROUP OPEN-RISK CAP per side: these are sizing rules, they act on the largest single loss, which no score moves.

## 4. Inputs and what they need (full definitions: autopilot/FEATURE_BOOK.md)
All 53 inputs are computed from NQ prints with aggressor side, the strategy's own 1-minute bars (VWAP, session range, value area, ER, swings, EMA / MACD), ES and YM minute closes (x_ES_1/2/10, x_YM_1/2/10: ES / YM minute data), the clock and the strategy's own positions and results. ONE input needs data beyond the live session: `sweep` (prior-day RTH high / low from the previous day's stored 1-minute bars). NaN is allowed for every input (the trees route it to the default side; the logit imputes the training median stored in model.json). The five columns es2 / ym2 / nq2 / es10 / nq10 are NOT in these models. Internals (TICK, TICKQ, ADD, TRIN) are not inputs: these are Asia / London models; EX-NYPM's NY models can add them.

## 5. Calibration and the live window (what to expect)
On 1 Nov - 11 Dec (753 trades) the deciles are calibrated within 0.03-0.05 (a 0.81 -> 0.82, b 0.81 -> 0.85, d top quintile 0.44 -> 0.52). On the 187 live rows the top deciles hold (a 0.79 -> 0.72, b 0.77 -> 0.76, d 0.41 -> 0.49), the middle deciles of a are UNDER-predicted (0.38 -> 0.58): 0.7 means about 0.7 at the top, the middle band is cleaner than the score says. Scores are probabilities, not values: the money in a band depends on the action's price (the table above).

## 6. Retrain and gates (W-OPS section 8 applies; the `final` folders are the first fit)
Weekly, Saturday after the close: refit on all closed trades before the cut (rolling 12 months), recalibrate (isotonic) on the last 8 weeks, never use a trade whose exit is after the cut; a new bundle replaces the live one only if the test vectors reproduce, the ensemble AUC on the last 4 weeks is >= 0.58 (a, c1), >= 0.65 (b, d), >= 0.62 (f_entry) and within 0.03 of the live bundle's on the same weeks, the 10-decile calibration is within 0.05, and the objective columns of the last month are no worse than the live bundle's under the same band table.

## 7. What EX-LON could NOT test (so the sidecar should log, not act, until it has)
The combination of the five bands in one trade (the integrated month-by-month test combines the entry map and the sell-half band only); the live entry-second map (needs live session results at each fill); the effect on the live manager's own actions (v142 partials, ratchets, ReadsOut are inside the live baseline; a model sell-half on top of a manager reduce is not tested); slippage on the market orders the bands send.
