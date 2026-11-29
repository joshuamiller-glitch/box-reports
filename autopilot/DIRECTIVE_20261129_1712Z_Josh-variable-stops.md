# Order 1712Z 29 Nov: ALL variable stops for the inverted-R books (research only; runs AFTER the ten-book packs of 1708Z are delivered; replaces and widens 1702Z)
Josh, 17:00Z today (verbatim): "then have variable stops tested next after you ship that - ATR and more sophositcated ones - all variable stops". Earlier today (verbatim): "what was common with Maxalgo was 10 or 20pt target with a 300-400% ATR stop".
The rest is written by the relay (Claude), not typed by Josh.

Sequence: 1708Z packs first (nothing here delays them). Then this, on every free server, on the ten chosen books and inside the wider book search (1658Z), targets 10-25 pt.

A. INITIAL STOP set from the market at entry (fixed for the trade):
  1. k x ATR, k = 2 .. 5 in steps of 0.5; ATR(14) of the book's own bar row, of 1-minute bars, of 5-minute bars, and of the session so far.
  2. Structure: beyond the last swing low / high of the book's row (N = 3, 5, 8 bars each side) plus a buffer of 0.25 / 0.5 ATR; beyond the session extreme; beyond the prior-day high / low, the Asia high / low, the overnight high / low; beyond the session VWAP band (1, 2, 3 sd); beyond the nearest high-volume node of the session profile.
  3. Volatility regime: stop = fixed points x (today's expected range / median range), expected range from the last 20 sessions of the same type and from the overnight range.
  4. Bands / channels: opposite Keltner or Bollinger band of the row, Donchian N, Chandelier (highest high - k ATR).
  5. Order book where the feed allows (L2 only, no L3): beyond the nearest large resting level within X points at entry.
B. STOP THAT MOVES during the trade:
  6. Chandelier / ATR trail (k 2-5), parabolic step, trail by swing lows of the row, trail to VWAP.
  7. Time decay: stop steps in every 5 / 10 / 15 min (tstep), or tightens to k x ATR after T minutes without a new best price.
  8. Volatility expansion: widen once (by 0.5-1 ATR) when ATR jumps after entry instead of being stopped by noise; and the reverse (tighten when ATR collapses).
  9. Cross-market: tighten to breakeven-minus-X or exit when ES / RTY / YM move against the trade by k sigma (the xs key), tighten when delta of the row runs against the trade.
  10. Break-even and partial rules: stop to entry - X after +Y pt; half off at +Y with the rest on a trail.
C. RULES OF THE TEST: exact engine, 2 lots, each book alone and the ten jointly; like for like against the fixed stop the book was found with (100 / 150 / 200); pick on earlier months, read on later months; report income, weekly max DD in dollars, worst week, full stops per 100, largest loss, average loss, share of positive weeks, and results per year (2023 quiet .. late-2026 busy) to show whether a variable stop removes the dependence on the volatility level. Nothing dropped at the one-family screen: best two families per book go to a joint stage (initial stop x moving rule).
D. OUTPUT: per book one line the relay can code (the exact key and its definition, as in IR_MANAGEMENT_KEYS.md), with vectors (5 trades where the variable stop changed the outcome, with the stop level at each step). Where nothing beats the fixed stop, say so and give the best variable stop with its cost.
E. Hourly LEAD TO JOSH: which families are finished and the best so far.
Label every number exact-engine / in-sample / forward.
