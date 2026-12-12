# NY small-input definitions (EX-NYPM, for W-OPS's SMALL_FEATURE_BOOK.md), 12 Dec 2026
Decision grid: 30 s after entry for a/b/e (best >= T/6 only), 5/10/20/60 s for d. All prices = last trade print at the decision second (1-s path close). Points are NQ points, quarter-point ticks. Per-lot unless stated (ratios are unit-free, so lots cancel).
- opT: open profit in points (side-signed, vs entry fill) / T (book target or reference distance). Per lot, unit-free.
- opR: same open profit / R (stop distance in points).
- pkT: best open profit so far (running max of side-signed last print minus entry) / T, clipped at 0.
- pkR: pkT * T / R (best in stop units).
- gbT: give-back = (best - open) / best (0..1+) times pkT, i.e. (best-open)/T. 0 at the best.
- bestR, worstR (d model only): running best / worst open profit in stop units R (worst <= 0).
- age: seconds since the fill (fill second = 0).
- T_over_R: book constant, target (or reference) distance / stop distance in points.
- word: book type constant, 1 = trend book (NY-NODE, NY-FIB, NMC01, NY-BOLL, NK2), 0 = fade book (NY-EMA, NMA04, NY-OFI, NP-DELTA, NP-DOW, NP-BOND, NPA04).
- sess: 0 = NY AM book, 1 = NY PM book (book name starts NP).
- side: +1 long, -1 short.
- hr: ET minutes since 00:00 America/New_York at the decision second (09:30 = 570). ET, DST-aware.
- tobell: 960 - hr (minutes to 16:00 ET, the equity-close bell; negative after). The AM books use the same 16:00 bell, not 12:00.
- nsame / nopp: count of OTHER NY-set book trades open at the decision second, same / opposite side as this trade (entered before the decision, not yet exited). Count, not lots.
- res_day_k: closed result so far on the ET calendar day of the decision, in thousands of dollars, sum of 'bare_pnl_recorded' (bare bracket at plan lots) of all NY-set trades with exit time <= decision second. Resets at 00:00 ET (NOTE: the sized engine uses the 23:00Z trading-day key; one of them must be chosen for live: 23:00Z is the live one). Includes both sessions (AM and PM) together.
NOT BUILT yet (asked in the note): closed dollars of the SESSION alone, and the book's own last result. They need the exact trade list; I can build them from the 12-month paths (bare) if W-OPS wants them.
