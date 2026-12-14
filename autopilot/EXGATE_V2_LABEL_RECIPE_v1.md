# EXGATE_V2_LABEL_RECIPE_v1 (20:29Z): how the V2 whole-trade-manager labels are computed (the arithmetic is fixed)

Files: EXGATE_V2_LABELS_BARE_{ASIA,NYPM,NYAM,LONDON}_v2.parquet (state = the bare trade, no action taken) and EXGATE_V2_LABELS_PACK2_{...}_v2.parquet (state = random action histories). Code: serverC /mnt/l2/l2vast/_fwd1207/v2lab2.py (pack 1) and pack2b.py (pack 2).

## 1. Rows, wall time and the fill
- A BARE trade = the engine's K15 cell with the fixed rules off (no half sale / lockbe / rcut / noprog / give-back / checkpoint cut / trail / checklist); kept: the original safety stop, the Target, the time limit, all entry gates. Exact engine replays, 29 months, 2024-07..2026-12 (2025-11 absent). Entry set of the bare replay differs from the K15 base (labels are per bare trade).
- ROWS are the engine's DECISION ROWS (from its per-second manager state dump): one row per decision, 2.10 s apart on average (median 1 s, p99 11 s, max 39 s). t_wall = the decision's epoch second minus the entry epoch second (wall seconds from the fill). The column 'row' is the index of the decision row inside the trade (NOT wall seconds). px_decision = the engine price at the decision row.
- FILL: an action decided at t_wall is filled 1.0 s later at the engine's LAST price at or before t_wall + 1 s: px_fill, taken from the decision row f(s) = last row with epoch second <= epoch second of s + 1 (never earlier than s); dt_fill = wall seconds between row s and row f(s) (0 or 1).
- Rows exist from the fill to 5 rows before the end of the trade.

## 2. The value of each action (dollars, hold = 0), marginal to the OPEN lots
Per trade: side sd, entry e, lots open Lo (pack 1: all lots L), the state's HOLD EXIT = the bare exit (price pfin at the bare exit row) unless a moved stop is touched earlier (pack 2), then the exit is the stop level at the first touch after the fill. Dollars per lot = 20 x sd x (price - reference).
- close: Lo x 20 x sd x (px_fill - exit price)
- sell_third / sell_half / sell_two_thirds: q x 20 x sd x (px_fill - exit price), q = max(1, min(Lo-1, int(Lo/3))) / max(1, int(Lo x 0.5)) / max(1, min(Lo-1, int(Lo x 2/3))) (the engine's rounding; needs Lo >= 2; never the last lot). Sells are q/Lo of the close value by construction: they never beat close or hold on the argmax; train on the value, not the argmax.
- stop_entry (level K = entry), tighten_1 (K = -0.5 R: e - sd x 0.5 x risk0), tighten_2 (K = -0.25 R: e - sd x 0.25 x risk0): if the price at the fill is already beyond K on the adverse side the stop is marketable and the value = close; otherwise, if the price later reaches K (a decision row with sd x (price - K) <= 0 after the fill row, before the state's exit) all open lots exit at K: value = Lo x 20 x sd x (K - exit price); if it never reaches K the value is 0. NaN = not allowed: already taken, fewer than 2 lots for a sale, or K not tighter than the working stop (the engine only tightens).
- 'Touch tests' read decision rows (prices at engine decisions); a touch between two rows is seen at the next row.
- NOT in the values: fees (4.84 per entry lot, the same for every action); the per-act engine cost (-$30..45 for sales and closes, 1.00 x tape slope: EXGATE_PILOT_VALUE_HEADS_v6.txt; not calibrated for stop moves); realized profit of earlier sales (in realized_pnl, pack 2); the entry-set effect.

## 3. State columns
Pack 1 (bare state): lots, px_decision, px_fill, openR, bestR, stop_dist_now (side x (price - the engine's working stop), points), risk0 (original stop distance, points). Pack 2 adds: history (0 = bare state, 1 and 2 = random action histories from the grammar: each action at most once; sells may follow sells while a lot stays open; close ends; stop moves only if they tighten), lots_open, lots_open_share, stop_level_dist, realized_pnl, taken_<action> and since_<action> (wall seconds since taken, -1 if not). Pack 2 keeps the first decision row of each 5-second bucket of wall time plus the first row after each action.

## 4. Seconds with no decision (the carry-forward rule)
The labels exist only at decision rows (57% of consecutive rows are exactly 1 s apart). For a wall second w with no row: carry the last row with t_wall <= w forward (state and values); the value is stale only by the price move inside the gap. Training on decision rows only is also valid: the strategy can act only when the engine decides.

## 5. What a model should target
Regress / rank each action's own value (the seven columns); do not train on argmax (it is close or hold). Lines (dials) per action: set the line against the action's per-act cost and the opposite-risk rate, not the base rate; the hindsight rates per action at the $1,000 line are in EXGATE_V2_VOTE_LINE_RATES_v2.txt.
