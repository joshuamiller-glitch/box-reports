# WHOLE_TRADE_MANAGER_SECTIONS_1_4_EXGATE_v1 (19:47Z) - EX-GATE sections 1-4 of the whole-trade manager design

Research only. Engine facts below were read from the engine overlay code (outputs/code/th_ls, modules fp3m / fp3n) and from the K15 cell configs; every claim marked TESTED was run in the exact engine. The lead's decisions D1-D3 are taken as given.

## Section 2 (first, because 1 and 3 rest on it): what the engine overlay can run TODAY

Decision cadence: the overlay is a decide() hook asked at each engine decision second (one second grid). It returns ONE action per decision second; the order fills 1.0 s later (LAT_FILL). An action named for second s is run at the first decision second at or after s.

| menu action (D2 name) | engine action | status | exact rounding |
|---|---|---|---|
| close | 'all' (flag action takerest) | EXISTS, tested in all take rows | closes the whole open position at market |
| sell_third | 'part' (flag cutthird) | EXISTS, tested | q = max(1, min(pos-1, int(pos/3))); never the last lot; needs pos >= 2 |
| sell_half | 'part' (flag cuthalf) | EXISTS, tested | q = max(1, int(pos x 0.5)); needs pos >= 2 |
| sell_two_thirds | 'part' (flag cuttwothirds) | EXISTS, tested | q = max(1, min(pos-1, int(pos x 2/3))); needs pos >= 2 |
| stop_entry | 'tighten' to_R = 0 (flag tighten; after the half: tighten_after_half) | EXISTS, tested (Asia / NP protect rows) | stop to the entry price, only if it tightens (never loosens). If the price is already on the losing side of the entry the stop is marketable: the position exits at once (my label treats it as a market exit) |
| tighten_1 / tighten_2 | 'tighten' to_R = -0.5 / -0.25 (flags tighten_m50 / tighten_m25; tighten_m75 also exists) | EXISTS (run in EX-GATE's early-stop pilots) | stop at -0.5 R / -0.25 R / -0.75 R from the entry (R = the trade's original stop distance), only if it tightens. A step RELATIVE to the current stop (current stop + k x 0.25 R toward the price) does not exist; it is a 5-line addition and I propose the absolute levels above because they are monotone by construction |
| hold | no action | trivial | |

Lots: engine lot counts are integers; for the lot counts of the sessions: 2 lots: third 1, half 1, two thirds 1; 3: 1 / 1 / 2; 4: 1 / 2 / 2; 5: 1 / 2 / 3; 6: 2 / 3 / 4; 7: 2 / 3 / 4; 8: 2 / 4 / 5; 9: 3 / 4 / 6; 16: 5 / 8 / 10. One-lot trades can only hold, stop_entry, tighten or close.

SEQUENCES in one trade: YES, with limits. The flag overlay (fp3m) is once per trade; fp3j has four slots (flags, flags2, flags3, flags4), each its own flag file and action, each once. The combined action 'cutthird_be' (new module fp3n, TESTED: 31 of 31 trades logged the sale then the stop move one second later) shows two consecutive actions. A general per-action overlay (one flag file per menu action, each once, ties at one second resolved by D2) is a small build (about an hour with a test) that I will write as module fp3o when the training labels are done: it is what the vote needs, because a manager committee asks all seven actions every second and the engine then needs one rule for 'two actions voted in the same second' (D2 order, one action per second, the others wait for the next decision second). Say go and I build it first.

THE BARE TRADE with the fixed half sale OFF: YES, config only, TESTED. The fixed rules of a K15 cell live in each book's manager params: ir = {uwclock, rcut, noprog, ptake [0.5, 0.5, null] (the half sale at best open >= 0.5 T and then the stop of the rest to entry), lockbe [...] (stop to entry at fractions of T)} and manager params gb / cutat / tr (give-back, checkpoint cut, trail) plus the checklist rules inside decide() (peaklock, stepin, lockI, sh_pull, gate). I built cells TL3_V157BARE_<SK>_{H,N} (module fp3n) with gb / cutat / tr removed and ir = {uwclock} only: Asia September 2026 replay: exit names Stop 91, Target 37, UWTime 106, ExAlgoAll_uwclock 55, RollFlat 1 (no Half-sale, no cutat, no noprog, no stall); no algo log entries except the time exit. The base on the same month has Stop 122, 'neverworked' 50, UWTime 50, Target 20, uwclock 19, cutat 9, stall 4, noprog 3. Bare gross +58.4k vs base +12.4k in that month; and the bare run has 290 trades against 278: the entry set differs again (the entry-set rule of EXGATE_ENTRYSET_SPLIT_ALL_v1.txt applies: label values are per trade, not income). Bare cells for Asia and NY PM, all months 2024-07..2026-12, are running now as training-label generation with the per-second state dump on.

THE ENGINE'S WORKING STOP PRICE PER SECOND (for stop_distance_now): the overlay's dump option (ir['dump'] = name) writes one CSV row per decision second per trade into /mnt/l2/l2vast/_exgate_v157/state/<name>_<pid>_<book>.csv: columns tag, entry epoch second, decision epoch second, side, 0, price, open R, best R, worst R, lots open, lots at entry (q0), risk0 (the original stop distance in points), stop price (the engine's working stop at that second), session seconds left, then six trade-flow columns (cdelta, three windows) and two volume columns, n same-side books in trade, 0. So stop_distance_now = side x (price - stop price) is available per second from the bare replays; the Asia September test wrote 25,848 rows for one book. Files for the bare cells are named BAREAS_ / BARENP_.

## Section 1: the LABEL ARITHMETIC (bare trade, per second, per action)

Per trade: entry e (engine fill), side s, lots L, the BARE exit (engine replay with the fixed rules off): all lots exit at price p_bare at second T_bare, by Stop, Target or the time limit. HOLD value = 0 by definition (D1).
For a decision second t (fill 1.0 s later at the tape price P(t+1)), per lot dollars = 20 x side x (price - reference):
- close: value = 20 x L x s x (P(t+1) - p_bare)
- sell_third / half / two_thirds with q lots (rounding above): value = q x 20 x s x (P(t+1) - p_bare)  [the rest holds]
- stop_entry: if the price at the fill is beyond the entry and the bare price later returns to the entry before T_bare: all lots exit at e: value = L x 20 x s x (e - p_bare); if it never returns: 0; if the price at the fill is not beyond the entry: marketable, = close.
- tighten_1 / tighten_2 (stop at level K = -0.5 R / -0.25 R from the entry, only if it tightens): if the price later reaches K before T_bare: all lots exit at K: value = L x 20 x s x (K - p_bare); else 0; if the price at the fill is already beyond K (adverse): marketable = close.
No fees enter the values: the fee is per entry lot (4.84 per lot round trip) and is the same for every action.
The per-second BEST ACTION label = argmax over {hold = 0, close, sell_third, sell_half, sell_two_thirds, stop_entry, tighten_1, tighten_2} of the value; the label also keeps ALL seven values so the regret side (negative values, the opposite-risk the lead asked for) is in the training target and in D1's 'above its own calibrated line'. Ties: D2 order.
EXACT vs PROXY: EXACT engine replays: the bare trade itself (entry, p_bare, T_bare, exit name, the working stop per second, R) = the 'hold' baseline and the stop / target / time exits. TAPE PROXY: every per-second action value (price at t+1 from the corrected tape store3; roll-day trades flagged, ROLL_DAY_TRADES_EXGATE_v1.csv). ENGINE SCALE (calibrated): engine delta = 1.00 x tape - $30..45 per act for a sale / close (EXGATE_PILOT_VALUE_HEADS_v6.txt: take 1.00 / 0.99 / 1.00 x tape - $35-39 on London / NY AM / NY PM, cut half 0.994 / 0.993 x tape - $42 / - $28, third 1.00 x tape - $30, two thirds 0.99 x tape - $45); stop_entry and the tighten steps have NOT been calibrated against the engine (the 1955Z order stopped evaluation runs): until a small pilot is allowed treat them as sign and ordering only. The per-act cost (-$30..45) is in the calibration of the line, not in the value (D1: 'above its own calibrated line').
ENTRY-SET RULE: a manager that acts changes later entries (the engine's gates). The labels are per trade on the BARE replay, so they are not contaminated by it; any later exact row reports acted sum / replay-only / missing separately (EXGATE_ENTRYSET_SPLIT_ALL_v1.txt).

## Section 3: the REPEAT RULE for pack 1 (confirm with one addition)

CONFIRMED as the lead decided: bare states only, each action at most once per trade, sells may follow sells while a lot stays open, close ends the trade. Added by me:
1. 'A lot stays open' = after a sale at least one lot remains; a sale that would leave none is rejected by the engine's own min / max (never the last lot); the committee asks sells only while pos >= 2.
2. One action per decision second (the engine returns one action); two voted actions the same second are resolved by D2 and the loser is asked again the next second.
3. The stop actions are monotone: stop_entry after tighten_2 or tighten_1 is a tightening; a tighten after stop_entry is refused by 'only if it tightens'. So each stop level may be taken once and only in the tightening direction.
4. After an action the training label for the NEXT second is the label of the NEW state: the label arithmetic above is for bare states (no earlier action) only, as pack 1 says; for later states the baseline is the bare path from the current open lots and stop (the same formulas with L = lots open, the current stop). I will generate the bare-state labels first (Asia, NY PM) and the state-conditioned ones as pack 2.
5. The overlay must remember per trade which actions were taken (the D set already does this per name); fp3o keeps one flag per menu action.
6. Order frequency: engine order changes may be rate-limited: the manager config carries maxchg_per_min = 6 (stop changes per minute); I have not tested whether sales count against it; stop moves of the committee should be at most 6 a minute, which the once-per-action rule respects.

## Section 4: FIXED PROTECTIONS (confirm; reasons; engine names)

STAYS ON underneath (the manager cannot remove them):
| protection | engine name | reason |
|---|---|---|
| the original safety stop | the stop order of every entry (exit_name 'Stop'); the manager only tightens it (never loosens: 'only if it tightens') | the one protection that works if the sidecar, a feed or the committee is down; it is also the label's stop in the bare replay |
| the Target limit | Target order of every entry (exit_name 'Target', rr per book) | it is part of the bare trade (entry, stop and target); the manager may close earlier |
| the time limit | ir 'uwclock' (exit names UWTime / ExAlgoAll_uwclock; 14.8 to 119.6 minutes by book) | a wall-clock bound on every trade, independent of any model; also the bare trade's third exit |
| the per-entry risk cap | sizer (sizer_hooks thr / lo / hi, dx_sizeneutral) and lots from R | entry-side: limits what any manager can lose; the manager never sizes |
| the session budget and portfolio gates | lay_hooks stack_caps, dl_hooks consec / book / stack, ec_hooks, the open-risk gate (orisk hooks) and night halt (nhalt hooks) | entry-side portfolio gates: they block new entries after losses or when open risk is high; they are not exits |
| order-rate limit | maxchg_per_min = 6 in the manager config | stops a runaway committee from hammering orders |
REPLACED by the manager (off in the bare trade):
| rule | engine name | note |
|---|---|---|
| the fixed half sale and its stop to entry | ir ptake [0.5, 0.5, null] (+ ptbe) | the manager may sell a half at any time or never |
| stop to entry at fractions of the target | ir lockbe [...] | replaced by stop_entry and the tighten steps |
| the early loss cut and the no-progress exit | ir rcut [0.5, 1/6, t], ir noprog [t, 1/6] | replaced by sells / close; the manager learns when a stalled or losing trade should go |
| give-back, checkpoint cut, trail | manager params gb, cutat, tr; checklist rules in decide() (peaklock, stepin, stepin2, lockI, sh_pull, the gate bands) | the fixed checklist |
| the v1 checkpoint / committee packs of single actions | NYPM_cut_*, take, protect, giveback packs | folded into the one committee |
NOT SETTLED (Josh decides): whether the time limit 'uwclock' should also be replaced (its exit names UWTime / ExAlgoAll_uwclock are 35-45% of exits in the bare September replay); I keep it ON because it is a model-free bound and because the bare replay needs a terminal exit.

## What I need from W-OPS / the lead: say 'go' for (a) module fp3o (per-action flags, each once, D2 order, one action per second): about an hour, and (b) a small engine pilot of stop_entry and tighten_1 / 2 for the scale (Asia September, 120 offsets, 240 runs) if evaluation runs for calibration are allowed under the 1955Z order (it is calibration for the lines, not a pack score). Training labels (Asia, NY PM): the bare replays are running now; per-second label files follow.

## Addendum (19:47Z, relay 2000Z): the FALLBACK from the engine side = the 'minimal fixed set' (half sale + stop to entry after it)
In the engine config the minimal fixed set is ONE ir key per book on top of the bare trade (ir = {uwclock}): ir['ptake'] = [0.5, 0.5, 0.0] = at the first second best open profit >= 0.5 T sell int(0.5 x lots) lots (min 1, needs >= 2 lots), then once move the stop of the rest to the entry (the third element is the stop level in R; the K15 cells carry [0.5, 0.5, null], which means NO stop move after the half sale: in the K15 base the stop to entry comes from the lockbe fractions and the checklist instead). So the fallback differs from the live K15 base: the live base = ptake [0.5, 0.5, null] + lockbe + rcut + noprog + gb / cutat / tr + the checklist rules; the minimal set = ptake [0.5, 0.5, 0.0] only, plus the safe-ground items (stop, Target, uwclock, risk cap, entry gates). I can build and label the minimal-set cell (TL3_V157MIN_<SK>) as a config change in minutes; it is the bare trade plus that one key.
