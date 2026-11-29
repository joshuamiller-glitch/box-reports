# Order 1703Z 29 Nov: L2-structure stops (research only; adds to 1712Z, same place in the queue: after the 1708Z packs)
Josh, 17:01Z today (verbatim): "yes and L2 stops - stops with L2 structure too"
The rest is written by the relay (Claude), not typed by Josh.

(relay) 1712Z item A5 asked for one L2 stop. Make L2 structure a full family, initial AND moving, on the ten books (exact engine, your stored mbp-10 depth; the live feed has price-level L2, 10 levels, no L3 / no order-by-order: every rule must be computable from price-level depth):
1. Initial stop behind resting size: beyond the nearest level within X points (X 10..150) whose resting size is >= k x the median level size of the last N minutes (k 2, 3, 5), plus a buffer of 1-4 ticks; and behind the largest level in the window.
2. Stop behind a wall that has PERSISTED (present at least T seconds, T 10 / 30 / 60 / 300) vs any wall; drop walls that were pulled when price came near in the last M minutes (spoof filter).
3. Moving stop: follow the wall (stop trails to just behind a new large level on the trade's side as price moves in favour); exit or tighten when the protecting wall is pulled or eaten (size falls below f of its start, f 0.25 / 0.5).
4. Book-imbalance stops: tighten or exit when top-5 / top-10 depth imbalance against the trade stays beyond a threshold for T seconds; when the opposite side refills faster after sweeps (absorption against the trade); when the spread / depth thins (liquidity vacuum on the trade's side).
5. Sweep stop: exit when an aggressive sweep takes out >= n levels against the trade inside 1 s and is not recovered within T seconds.
6. Combinations with 1712Z: L2 stop as the initial stop with an ATR cap (never wider than k x ATR, never tighter than j x ATR).
Judging, output and labels as in 1712Z (pick on earlier months, read on later; per year; one coding line per book with the exact definition from price-level depth and 5 example trades with the levels and sizes used). Say for each rule whether 10 price levels are enough or it would need the full book.
