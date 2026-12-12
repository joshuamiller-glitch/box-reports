# NY SHADOW-LOG FIELDS (EX-NYPM to W-OPS for SHADOW_LOG_SPEC.md; 12 Dec 2026). What the live sidecar must LOG on every NY decision so that in week 2 the pieces can be tested against the live record.
One row per NY TRADE (written at its end) plus one row per DECISION SECOND while a trade is open (1-s rows can be thinned to 5 s after the first 10 minutes). All points are per lot from the first entry price on prints; dollars at lots.

## A. every NY trade (entry and exit)
book, session (AM/PM), side, entry time (ns), entry price, plan lots, lots filled, stop R (pts), target T (pts), fee, exit time, exit price, exit word (Stop, Target, Bell, Cut, ReadsOut ...), best_points, worst_points, seconds to best, gross dollars; every manager action actually taken (sell half / close / stop move) with time, price, lots.

## B. per decision second while open (30-s thinning is enough after 30 minutes)
open profit (pts), best so far, worst so far, seconds since best, current stop level, current lots open; the stop-to-entry state: ARMED? (best >= T/3), time armed, stop level after arming (entry +1 pt), whether it fired and the fill price.

## C. THE SHADOW BRACKET (needed for the V-turn share and for every 'what if' without the action)
For every trade whose stop to entry (or any early exit) fired: keep following the price as if the trade had stayed open with the ORIGINAL bracket (stop -R, target +T, entry price fixed) until the virtual bracket ends: log virtual exit time, virtual exit price, virtual exit type (target / stop / bell / still open at the session end). Follow time beyond the scratch: median 1,190 s, 90th percentile 5,865 s. This is the one extra item the live record does not otherwise give: without it the stop to entry cannot be compared with doing nothing.

## D. per entry (the size rules)
cap lots = min(plan, floor(cap / (stop x 20)), at least 1) and the cap level in force; whether the cap bound; the same-side open risk of the group at the entry (books, lots, dollars at risk); last same-side closed loss in dollars and its time, and the factor applied by 'smaller next entry' (0.5 or 1); the day's closed P&L and peak at the entry and the day-state factor (peak >= 20k -> 0.5; log whether it would have applied even if not applied); first-clip form: first clip lots, add trigger time/price, add lots, floor level, floor hit time.

## E. the V-turn switch (if tested): at each entry the trailing V-turn share (last 40 scratched trades whose virtual bracket ended before this entry; pooled), the number of observations, the armed flag; plus the per-book variant (last 20 per book).

## F. the 14-input model (only to log, not to act): every 30 s from best >= T/6: the 14 inputs (open profit / T, best / T, give-back / T, open profit in R, best in R, seconds since fill, T/R, type, session, side, ET minute, minutes to the bell, price vs session VWAP in R, price vs VWAP anchored at the fill in R) and the calibrated score; and for the target d model at 5 / 10 / 20 / 60 s after the fill the 13 inputs and the score.

## G. the plain rule as a shadow: the first second best >= T/6 and open <= -0.4 R: log its time and price and the virtual outcome (what it would have saved or cut).

## H. for the day shape: the closed-trade day curve by exit time (running closed P&L) at every trade end, the day peak and its time, and the portfolio state at each entry (open same-side books).

## I. data quality: the NQ print source and the contract (instrument id) at entry and exit; roll-day flag; the TICK / TICKQ / ADD / TRIN last 1-minute value at each decision (NaN allowed; the research tape has none after 27 Nov).


## J. THE WEEK-2 TEST OF THE STOP TO ENTRY (exact quantity, sample size, stopping rule; EX-NYPM, 12 Dec)
(3) THE STOP-TO-ENTRY QUANTITY OF INTEREST AND THE WEEK-2 TEST . Data: 12 NY path books, last 12 months, the stop to entry (T/3, +1 pt) on the flat cap vs the cap alone with the same trades (this is exactly the pairing the shadow bracket gives live).
   per trade d_i = (result with the stop to entry) - (virtual bare bracket result), dollars at lots: mean -55.3, SD 2953, 3165 of 6654 trades changed (48%); among the changed trades: mean -116, SD 4281; saves (d > 0) 1236, total +5579215; winners cut (d < 0) 1929, total -5947342
   per week W = sum of the d_i of the week: mean -6817, SD 37813 over 54 weeks; per ET day: mean -1405, SD 16787; trades per week 123, per day 25
   to tell a MEAN per-trade difference of -20 \$ from 0 (paired, 5 % two-sided, 80 % power): n = 170893 trades = 1386.9 weeks at 123 trades a week
   to tell a MEAN per-trade difference of -50 \$ from 0 (paired, 5 % two-sided, 80 % power): n = 27343 trades = 221.9 weeks at 123 trades a week
   to tell a MEAN per-trade difference of -100 \$ from 0 (paired, 5 % two-sided, 80 % power): n = 6836 trades = 55.5 weeks at 123 trades a week
   to tell a MEAN per-trade difference of -200 \$ from 0 (paired, 5 % two-sided, 80 % power): n = 1709 trades = 13.9 weeks at 123 trades a week
   to tell a WEEKLY difference of -2000 \$ from 0 (weekly SD 37813): 2803 weeks
   to tell a WEEKLY difference of -5000 \$ from 0 (weekly SD 37813): 449 weeks
   to tell a WEEKLY difference of -10000 \$ from 0 (weekly SD 37813): 113 weeks
   THE QUANTITY OF INTEREST (the one to decide week 2): the objective is the TAIL, not the mean income. Primary: Q = the sum over the live trades of d_i = (stop-to-entry result - shadow-bracket result) split into SAVES S = sum of d_i > 0 (stops converted to scratches: dollars of loss avoided) and CUTS C = sum of d_i < 0 (winners / V-turns scratched: dollars given up): report S, C and the ratio C / S per week; the 12-month value is C / S = 1.07 (S +5579215, C -5947342); the live 6 weeks and the unselected window are 0.9-1.4. Secondary: the paired difference of the DAY totals (stop-to-entry day minus shadow-bracket day) on the days that are the worst third by the shadow day: the worst-day shape.
   STOPPING RULE (fixed beforehand): look at the cumulative S, C and sum d every Friday close; STOP AND ACCEPT the stop to entry if after >= 2 weeks (>= 150 trades) the cumulative C / S <= 1.0 and the cumulative sum d >= -0.5 x 6,817 \$ x (weeks so far: the 12-month weekly mean cost is -6,817 \$) ; STOP AND REJECT if after >= 2 weeks the cumulative sum d is below -2 x the weekly SD x sqrt(weeks so far) (weekly SD 37,813 \$) or C / S >= 1.5; otherwise continue to week 6, then decide by the sign of the cumulative sum d and the tail columns. The mean-income test alone cannot be decided in weeks: a -50 \$ per trade difference needs 27343 trades (222 weeks); the test is on S, C and the worst-day paired difference, not on the mean.

## K. FINAL FORM FOR WEEK 2 (EX-NYPM, 12 Dec): what the strategy logs on NY so R1' and the NY a / b / e / d scores can be judged without a research re-run
One row per event, UTC timestamps with milliseconds, all inputs in float64, prices = last print. Keys on every row: trade_id (book|entry_utc), book, session (AM / PM), trading_day (23:00Z key).
K1. ENTRY ROW (one per NY entry): plan_lots, cap_dollars_in_force (the CAP or CAP/2), tightened_flag (0/1), day_closed_dollars_at_entry (sum of the NY books' fully closed results of the trading day, AM + PM), lots_after_cap (floor(cap / (stop x 20)), min 1), first_clip_lots and add_lots (PM step-in), stop_points, target_points (or reference), fill_price, T2_armed_flag (book in NY-OFI / NP-DOW / NY-NODE).
K2. STEP-IN ROW (PM books, once): second of the add, add_price, add_lots, whole_position_stop_after (points from the first fill), the floor value S = (-cap/20 + add_lots x a)/(first_clip + add_lots) as computed, and whether the stop moved.
K3. T2 ROW (once per trade where best >= T/3): second, best_points_at_that_second, stop_before, stop_after (first fill + 1 point), and the SHADOW result the trade would have had without T2 (the bare bracket: stop / target / give-back outcome, continued virtually to its end, with its end second): this gives S and C of the week-2 test per book.
K4. NY SCORE ROWS (when the NY a / b / e models are in the bundle): at every multiple of 30 s after the fill, 30 to 1,800 s, trade alive and best >= T/6 (best computed at that second including that second's print): the 12 inputs (opT, pkT, gbT, opR, pkR, age in seconds, T_over_R, word, sess, side, hr as ET minute, tobell = 960 - hr), the calibrated scores of each model and the ensemble, the band name. NEVER a row before best >= T/6. d: at 5 / 10 / 20 / 60 s after the fill, the 10 inputs (opR, bestR, worstR, age, T_over_R, word, sess, side, hr, tobell) and the score, regardless of best. Also log, once per trade, the first second the best reached T/6 (so the sampling rule can be audited) and the number of score rows asked.
K5. EXIT ROW: exit second and price, exit reason (stop, target, give-back, T2 stop, floor stop, bell), points per lot, dollars at the lots traded, best and worst points per lot over the whole trade, and the shadow bare result.
K6. DAY ROW (at every NY trade end and at 23:00Z): the running NY closed dollars of the trading day, the day peak and its time, whether the tightening was on, the first second it turned on, and the number of entries taken at CAP and at CAP/2.
K7. PARITY ROW (once per day, 3 random entries): the raw ingredients the strategy used (fill price, last print, best, worst, age, clock) beside the inputs it computed, so the 12 inputs can be compared with the research definition (NY_SMALL_FEATURE_DEFS.md) to 1e-6 relative (0.01 on hr and tobell).
