# NY_DESK_RANGE_RECIPE_EXNYPM_v1: the 13 desk-state and session-range inputs (EX-NYPM, 13 Dec 2026; research artefact: used only by the NYPM cut-fraction leads; no bundle)
Causal version (rebuilt 13 Dec after the opening-range leak was found). Parity: NY_DESK_RANGE_PARITY_EXNYPM_v1.csv (14 NY PM cases; stored feat3 values reproduced by independent code, max difference 0.0) and NY_DESK_RANGE_RAW_BARS_EXNYPM_v1.csv (the raw 1-minute bars of 3 of the cases; the 7 range inputs recomputed from that file alone: max difference 0.0). 200-row truncated-data audit: NY_CAUSALITY_AUDIT_EXNYPM_v1.md (0.0 / 6.7e-16).
## Decision instant and inputs it needs
Evaluated once per trade at the ENTRY (entry time E = the entry order time; the values are the same at every later second). R = the book's original stop distance in points (NYRUN_N3_CORRECTION_EXNYPM_v2.md). side = +1 / -1.
## A. Desk-state (the other books of the same session, same ET day)
Session = the books of the trade's own session (NY AM: NODE, OFI, FIB, BOLL, EMA, KO-NK2, konmc01, konma04; NY PM: DELTA, DOW, BOND, KO-NPA04). For each trade of the session record entry time, exit time (when the whole position was closed), side, lots at entry, R, and result pnl_R = realised P&L in dollars / (lots at entry x 20 x R points) (net of fees). full_stop = pnl_R <= -0.8.
- prior = trades of the session that ENTERED before E on the same ET day; done = prior with exit time <= E; open = prior with exit time > E.
1. DS_n_before = |prior| (count).
2. DS_stops_before = number of done trades with full_stop.
3. DS_min_since_stop = minutes from the latest exit time among done full-stop trades to E; 999 if there is none.
4. DS_pnl_before = sum of pnl_R over done trades (stop multiples; lot-invariant).
5. DS_open_same = |open| with side equal to this trade's side; 6. DS_open_opp = |open| with the opposite side.
Never missing (0 / 999 when empty). Research note: the research outcomes are the BASE engine outcomes (without any model action); live uses the realised ones.
## B. Session range (NQ 1-minute bars, front contract)
Bars: NQ 1-minute OHLCV of the front contract (the contract with the largest volume that ET day), regular trading hours 09:30-16:00 ET, stamp = bar START. Usable bars = RTH bars whose start is strictly before the entry minute (floor of E to the minute), i.e. completed minutes only. Need at least 3 usable bars and a previous trading day with RTH bars, else all seven RG inputs are missing and are fed as 0.
px = close of the last usable bar; hi / lo = max high / min low of the usable bars; vwap = sum(close x volume) / max(sum(volume), 1) over the usable bars; OR = the usable bars that start before 10:00 ET (mn < 600): oh / ol = their max high / min low (if none, both = px); pc / ph / pl = the previous RTH day's last close, RTH high, RTH low (previous day = the last earlier day with RTH bars, its own front contract).
7. RG_pos = (px - lo) / (hi - lo), 0.5 if hi = lo. 8. RG_range_R = (hi - lo) / R. 9. RG_vwap_R = side x (px - vwap) / R. 10. RG_or_R = side x (px - (oh + ol) / 2) / R. 11. RG_prior_close_R = side x (px - pc) / R. 12. RG_prior_hi_R = side x (px - ph) / R. 13. RG_prior_lo_R = side x (px - pl) / R.
Windows: all "before the entry minute", closed bars only. Units: the DS counts, minutes, stop multiples; RG_pos a fraction; the other six in stops.
## What the strategy can compute today and what needs plumbing (to be confirmed by the relay)
- Can (from its own trade log): the six DS inputs, provided the log keeps entry / exit times, side, lots, R and realised net P&L per trade per session; the full-stop test uses lots at entry.
- Needs NEW plumbing: the seven RG inputs: (i) 1-minute NQ bars aggregated since 09:30 ET from the print stream (the strategy keeps only 30 minutes of prints today), (ii) the previous RTH day's close, high and low carried across days (state at the close), (iii) a rule for the front contract at the roll. Parity in the research is exact (0.0) for these definitions.
