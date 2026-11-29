# IRX_H_AUDIT (IRX_, 29 Nov 2026, answer to the AUD question on IRX_H011 / H012 / H002 / H003; EXACT-ENGINE trade-level replay, 2 lots)

**ANSWER FIRST: I find NO accounting or look-ahead artefact in the trade lists; the size comes from TRADE FREQUENCY on a 5-point wick-renko row that grows over time, plus a momentum-continuation edge, and it is strongly regime-dependent. I would still NOT pack H011 / H012 (the two are the same trade stream on two renko variants) or H002 / H003 until AUD finishes.**

## Trade-level checks (all four Asia sets H011, H012, H002, H003; the 42-month exact sets)
| check | H011 wrenko_20 fib15 25/90 | H012 trend_20 fib15 25/90 | H002 mom_20 vwap 25/150 | H003 vsess_200 profile_va 25/150 |
|---|---|---|---|---|
| trades / net / weekly DD | 2,880 / $385.0k / -$14.3k | 2,881 / $373.9k / -$14.3k | 2,115 / $237.6k / -$49.5k | 1,661 / $212.7k / -$22.1k |
| overlapping trades (entry before previous exit) | 0 | 0 | 0 | 0 |
| duplicate entry seconds / duplicate signal seconds | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| gross - net per trade | $2.36 on every trade (engine fee) | same | same | same |
| stop trades: loss in points (stop 90 / 150) | mean -88.6, worst -93.0 | -88.5 / -93.0 | -148.4 / -151.9 | -148.6 / -151.6 |
| largest 20 winners | all $1,003 (= 25 pt x 2 lots x $20 + fee gap) | same | same | same |
| exits | 1,888 target / 678 bell / 307 stop / 7 roll-flat | similar | 1,406 / 608 / 96 / 5 | 1,101 / 484 / 71 / 5 |
| entry = signal second + 1.000 s | yes (all) | yes | yes | yes |
So: no trade overlaps another, no signal or entry is counted twice, stops are charged at the stop level plus slippage (-88.6 pt on a 90 pt stop includes the book walk), no winner exceeds the 25 pt target, and the engine fee is constant.

## Why the numbers are large (from my code)
1. **Frequency.** The `wrenko_20` row is a wick-Renko with brick = max(2, round(20 x s_rng)) ticks, about 5 points in 2023 and larger later; it makes 346 (2023), 415, 454, 465 (2026) bricks per day over six segments, and the fib15 `break_native` trigger (n = 3 closes beyond a line by k = 0.5 x the native unit = trailing median brick range, a few ticks) fires on any 3 consecutive bricks beyond ANY of nine nearby Fibonacci lines: effectively "3 bricks in one direction near a level". Events per year: 1,188 (2023, 9 months), 2,001, 2,768, 3,445 (2026). H011 trades per day: 1.5 (2023), 2.1, 3.3, **5.9 (2026)**. 2026 alone is $200.8k of the $385.0k and 185 of the 307 stops.
2. **Edge by quarter:** positive in every quarter 2024Q2..2026Q4 (net $3.6k..$61.0k per quarter); win rate 64-79%. Quick-sim check on the same cell (1-s path, independent simulator, months to 2025-09): 1,518 trades $137.7k; EXACT to 2025-09: 1,465 trades $166.6k: the same order, so the size is not an engine artefact.
3. **Opening-print signals.** 297 of the 2,880 trades (10%) signal in the first second of the Asia session (18:00:00): the wick-renko makes several 5 pt bricks in milliseconds from the reopening prints (e.g. 5 Apr 2023: bricks at 18:00:00.0098 and .0706), so 3 bricks can complete within 70 ms; the engine then enters at 18:00:01 by walking the book. They earned $17.9k at 71% wins; that is a fill-model risk at the reopen but not the driver. Decision-time rule: the fib lines use the previous brick's close time; nothing repaints.
4. **No repainting found:** lines are known at the start of the minute from confirmed pivots (2 bars after); the bar compares its own close with a frozen line; the brick closes on the breaching print and the engine enters one second later.
5. **What would make it look better than it is:** (a) bell exits (678, 24% of trades) are the loss side and carry heavy tails; (b) the edge is momentum-continuation in a regime where volatility rose (NQ 13k to 30k): a 5 pt brick row in 2026 gets larger moves per brick; (c) selection: H011 is one of 19 round-two cells with p only <= 0.35 at both cuts (weak chance charge), so 3-10x the round-one books is partly the selection of the best of many on a high-frequency row; (d) at 5.9 trades/day the real fill quality (1 s delay after a brick completes in a fast market) matters more than for any 4-20 trade/month book; a market order 1 s after a 5 pt brick completes is the kind of fill that the exact engine walks the book for, but the live feed may differ.
6. **H002 / H003:** 2026 is much weaker for H002 (net $53.0k vs $116.5k in 2025, 72 of 96 stops in 2026), and its weekly DD is $49.5k; H003 has $22.1k DD. Not extraordinary, not clean.
Files: code in code/irx/ (this audit's one-off scripts are inline in the session; IRX_hlib.py loads the sets), data irx/f/.
