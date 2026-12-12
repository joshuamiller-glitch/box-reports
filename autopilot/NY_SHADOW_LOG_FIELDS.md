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
