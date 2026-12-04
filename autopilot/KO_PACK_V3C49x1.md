# KO_PACK_V3C49x1: V3C49 = Asia tape-speed FOLLOW on 120-session-volume (vsess_120 exact-split T-record) bars, filters vwap + lb20 + vr1000_1.3 + dlt + B_psar, bracket e_t40_s60_T0_cd5 (target 40 / stop 60 points, session-end flat), no L2, 1 lot - build pack (EX-GATE 21:29Z; research only; exact engine)

## VERIFICATION (answer first)
VERIFIED: 1,146 of 1,146 stored V3C49 events reproduced exactly (stored-only 0, rebuilt-only 0; 809 of 809 before 2025-11, Nov 5-13 5 of 5) on the corrected-scale vsess_120 exact-split bars rebuilt from the tape (split_build.py with a vsess_120 row, T-record convention; stats_day_fix2 / stats_sess_fix2 for 2025-11..2026-10; the old-scale bars reproduce only 962 of 1,146). Forward events 11-16..12-02: 10.

## FACTS, BRACKET, KEY, LAYERS
- Cell V3C49 (HF cell, events HF_V3C49.parquet 1,146 events 2023..2026-11-13; trigger trig_tape_speed follow = feat_c tape feature, filters vwap, lb20, vr1000_1.3, dlt, B_psar; row vsess_120 = bar closes at exactly N = ceil(Asia session volume scale / 120) contracts with the crossing print SPLIT (EX-RM exact-split, T record convention, split_build.py), scale from the corrected stats table stats_day_fix2 / stats_sess_fix2). No L2.
- Exact add set TL3_EXF_R349_ADD_AS_V3C49_x1_TG; v108 forward patch TL3_EXF_R710_AS_04_TG (EX-FIT) / TL3_FW2_R710_AS_04_TG: stream MF60, 1 lot, ls_mgr rr 0.667 (target 40 / stop 60), NO key (no gb / tr / cut): plain bracket.
- Entry: market at the signal-bar close + 1 s (v96 Asia 15-minute delay: no entry 18:00-18:15 ET), target 40 points, stop 60 points, session end 02:00 ET flat, cooldown 5 bars.
- Layers (Asia exact set): stack cap loss 29,000 (28,000 + 1,000 x 1 lot), tags incl MF60; DLC halt consec N 3 per book; sizer 0.40 / 0.5 inert at 1 lot.
- Forward 11-16..12-02: 10 events; v108 Asia set + V3C49: see the forward trade list below (R710_AS_04 forward set).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_120`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s60_T0_cd5`: target 40 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 16 eligible Asia signals listed (the date has 132 base signals in all sessions; the other 116 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_psar (value) | ALL | TAKEN
2026-10-29 20:43:40 | 717991 | E | -1 | -1 | PASS c28984.25<vw29086.65 | PASS  | BLOCK vr1.489 | PASS dlt-260 | PASS state-1 | BLOCK | -
2026-10-29 20:46:10 | 717994 | E | -1 | -1 | PASS c28970.00<vw29081.75 | PASS  | BLOCK vr1.436 | PASS dlt-234 | PASS state-1 | BLOCK | -
2026-10-29 21:00:03 | 718002 | E | -1 | -1 | PASS c28945.25<vw29069.05 | PASS  | PASS vr1.259 | BLOCK dlt10 | PASS state-1 | BLOCK | -
2026-10-29 21:01:43 | 718005 | E | -1 | -1 | PASS c28940.00<vw29064.14 | BLOCK  | PASS vr1.166 | PASS dlt-408 | PASS state-1 | BLOCK | -
2026-10-29 21:03:11 | 718010 | E | +1 | +1 | BLOCK c28917.00>vw29055.34 | BLOCK  | PASS vr1.028 | PASS dlt134 | BLOCK state-1 | BLOCK | -
2026-10-29 21:04:52 | 718012 | E | -1 | -1 | PASS c28905.75<vw29051.75 | PASS  | PASS vr1.033 | PASS dlt-206 | PASS state-1 | PASS | TAKEN
2026-10-29 21:06:18 | 718014 | E | -1 | -1 | PASS c28865.00<vw29047.80 | PASS  | PASS vr1.123 | PASS dlt-68 | PASS state-1 | PASS | -
2026-10-29 21:06:46 | 718015 | E | +1 | +1 | BLOCK c28884.00>vw29045.77 | BLOCK  | PASS vr1.137 | PASS dlt68 | BLOCK state-1 | BLOCK | -
2026-10-29 21:18:25 | 718024 | E | +1 | +1 | BLOCK c28878.50>vw29031.23 | BLOCK  | PASS vr1.218 | BLOCK dlt-70 | BLOCK state-1 | BLOCK | -
2026-10-29 21:22:02 | 718027 | E | -1 | -1 | PASS c28852.50<vw29026.11 | PASS  | PASS vr1.174 | PASS dlt-38 | PASS state-1 | PASS | TAKEN
2026-10-29 21:22:33 | 718028 | E | +1 | +1 | BLOCK c28852.75>vw29024.28 | BLOCK  | PASS vr1.161 | BLOCK dlt-46 | BLOCK state-1 | BLOCK | -
2026-10-29 21:25:09 | 718031 | E | -1 | -1 | PASS c28840.75<vw29019.03 | BLOCK  | PASS vr1.096 | PASS dlt-200 | PASS state-1 | BLOCK | -
2026-10-29 21:36:38 | 718039 | E | +1 | +1 | BLOCK c28910.25>vw29009.03 | BLOCK  | PASS vr1.152 | PASS dlt224 | PASS state+1 | BLOCK | -
2026-10-29 21:38:04 | 718041 | E | -1 | -1 | PASS c28866.00<vw29006.78 | BLOCK  | PASS vr1.192 | PASS dlt-126 | BLOCK state+1 | BLOCK | -
2026-10-29 21:39:22 | 718043 | E | +1 | +1 | BLOCK c28864.00>vw29004.25 | BLOCK  | PASS vr1.172 | PASS dlt38 | BLOCK state-1 | BLOCK | -
2026-10-30 00:10:07 | 718110 | E | +1 | +1 | BLOCK c28941.75>vw28964.56 | BLOCK  | PASS vr0.999 | PASS dlt362 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261106: 1 eligible Asia signals listed (the date has 98 base signals in all sessions; the other 97 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_psar (value) | ALL | TAKEN
2026-11-05 20:06:03 | 719774 | E | +1 | +1 | PASS c26933.25>vw26707.39 | BLOCK  | BLOCK vr1.892 | PASS dlt248 | PASS state+1 | BLOCK | -
```
##### trading date 20261109: 4 eligible Asia signals listed (the date has 111 base signals in all sessions; the other 107 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_psar (value) | ALL | TAKEN
2026-11-08 18:00:05 | 720647 | E | +1 | +1 | PASS c26957.00>vw26930.17 | BLOCK  | PASS vr0.964 | PASS dlt153 | BLOCK state-1 | BLOCK | -
2026-11-08 19:49:09 | 720699 | E | +1 | +1 | PASS c27039.00>vw27011.08 | BLOCK  | BLOCK vr1.881 | PASS dlt126 | PASS state+1 | BLOCK | -
2026-11-08 20:00:26 | 720705 | E | +1 | +1 | PASS c27124.00>vw27017.85 | PASS  | BLOCK vr1.641 | PASS dlt98 | PASS state+1 | BLOCK | -
2026-11-08 21:06:00 | 720734 | E | +1 | +1 | PASS c27200.00>vw27031.61 | PASS  | BLOCK vr1.327 | PASS dlt208 | PASS state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible Asia signals listed (the date has 77 base signals in all sessions; the other 75 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_psar (value) | ALL | TAKEN
2026-11-09 20:05:32 | 721492 | E | -1 | -1 | PASS c28009.00<vw28040.96 | BLOCK  | PASS vr1.051 | PASS dlt-66 | BLOCK state+1 | BLOCK | -
2026-11-09 20:40:16 | 721505 | E | +1 | +1 | BLOCK c28022.00>vw28023.76 | BLOCK  | PASS vr1.193 | PASS dlt504 | PASS state+1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXF_R710_AS_04_TG (Oct) / TL3_FW2_R710_AS_04_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-29 21:04:54 | -1 | 1 | 28903.75 | 21:06:18 | 28863.75 | Target | 800
2026-10-29 21:22:04 | -1 | 1 | 28855.00 | 21:36:33 | 28907.25 | Stop | -1045
```
### FORWARD 11-16..12-02: 10 trades, net -3243 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-17 21:48:45 | -1 | 1 | 27099.50 | 21:55:52 | 27160.25 | Stop | -1215
2026-11-19 01:59:16 | +1 | 1 | 27687.00 | 02:00:01 | 27699.25 | UWTime | 245
2026-11-20 00:04:32 | -1 | 1 | 26319.00 | 00:15:48 | 26279.00 | Target | 800
2026-11-26 20:29:23 | +1 | 1 | 26448.50 | 21:00:10 | 26488.50 | Target | 800
2026-11-26 21:24:18 | +1 | 1 | 26623.75 | 21:48:05 | 26663.75 | Target | 800
2026-11-26 22:32:10 | +1 | 1 | 26753.75 | 22:37:07 | 26693.75 | Stop | -1200
2026-11-27 00:22:11 | +1 | 1 | 26838.50 | 01:48:46 | 26778.75 | Stop | -1195
2026-11-29 21:17:03 | -1 | 1 | 26910.00 | 21:53:35 | 26969.50 | Stop | -1190
2026-11-30 00:06:01 | +1 | 1 | 27093.00 | 00:27:20 | 27033.00 | Stop | -1200
2026-11-30 01:31:35 | +1 | 1 | 27141.50 | 02:00:01 | 27149.50 | UWTime | 160
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_120, 733741 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-12-02 12:30:01 ET; base LAD_tape_speed_follow_19410_both_WITH; filter set vwap+lb20+vr1000_1.3+dlt+B_psar; mask 71697)
- last PASS signal bar of this run = 732180 (2026-11-30 01:31:33 ET); base signals in eligible Asia bars 7423, pass 2647 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3C49: row vsess_120, trigger trig_tape_speed / follow / {"f": 2.0, "L": 100}, filter set vwap+lb20+vr1000_1.3+dlt+B_psar
#### Trigger: trig_tape_speed variant follow {"f": 2.0, "L": 100} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_tape_speed.py and helpers (verbatim)
# W-GRIDC shim: implementation in triggers_c/defs.py (spec tape_speed). Features: /mnt/l2/l2vast/_bars/feat_c/<row>/ (triggers_c/featc.py).
import os, sys
_H = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, _H); sys.path.insert(0, os.path.dirname(_H))
from triggers_c.defs import install
install(globals(), 'tape_speed')

```
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_psar.py (verbatim)
"""Parabolic SAR flip (price touches SAR). Scale-free in price units, so no native variant (bar-native = same). W-GRIDA. keys: step (=af step), max, af0."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "psar"
DEFAULTS = dict(variant="flip", af0=0.02, step=0.02, max=0.2)
GRID = {"flip": [dict(af0=0.02, step=s, max=m) for s in (0.01, 0.02, 0.03, 0.04) for m in (0.1, 0.2, 0.3)]
                + [dict(af0=a, step=0.02, max=0.2) for a in (0.01, 0.03)]}
GRID_AXES = ("step", "max")
def state_fn(bars, params):
    b = iface.as_arrays(bars); _, d = ind.psar(b["h"], b["l"], float(params["af0"]), float(params["step"]), float(params["max"])); return d.astype(np.int8)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.psar (verbatim)
@nb.njit(cache=True)
def psar(h, l, af0=0.02, afstep=0.02, afmax=0.2):
    """returns (sar, dir) dir +1 long / -1 short; flips when price touches SAR."""
    n = len(h); sar = np.full(n, np.nan); d = np.zeros(n, np.int8)
    if n < 2: return sar, d
    dr = 1; ep = h[0]; s = l[0]; af = af0; sar[0] = s; d[0] = 1
    for i in range(1, n):
        s = s + af * (ep - s)
        if dr == 1:
            s = min(s, l[i - 1], l[i - 2] if i > 1 else l[i - 1])
            if l[i] < s: dr = -1; s = ep; ep = l[i]; af = af0
            elif h[i] > ep: ep = h[i]; af = min(af + afstep, afmax)
        else:
            s = max(s, h[i - 1], h[i - 2] if i > 1 else h[i - 1])
            if h[i] > s: dr = 1; s = ep; ep = h[i]; af = af0
            elif l[i] < ep: ep = l[i]; af = min(af + afstep, afmax)
        sar[i] = s; d[i] = dr
    return sar, d
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)

```
#### Filters, seeds and session behaviour as coded (items 8, 9)
```
# hf_core.py ema() and row_features() (verbatim)
def ema(x, n):
    return pd.Series(x).ewm(span=n, adjust=False).mean().to_numpy()
def row_features(ctx):
    b = ctx.b; c = b.c.values; h = b.h.values; l = b.l.values; v = b.v.values.astype(float)
    td = (ctx.sid // 10).astype(np.int64)
    e200 = ema(c, 200)
    # session (trading-day) VWAP of hlc3, volume weighted; bars with v==0 (multi-brick gaps) get weight 0
    tp = (h + l + c) / 3.0
    vw = np.empty(len(c)); cv = 0.0; cpv = 0.0
    for i in range(len(c)):
        if i == 0 or td[i] != td[i - 1]: cv = 0.0; cpv = 0.0
        cv += v[i]; cpv += v[i] * tp[i]
        vw[i] = cpv / cv if cv > 0 else tp[i]
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc)))
    atr = pd.Series(tr).ewm(alpha=1 / 14, adjust=False).mean().to_numpy()
    atr_s = pd.Series(tr).ewm(alpha=1 / 800, adjust=False).mean().to_numpy()
    return dict(td=td, e200=e200, vw=vw, atr=atr, c=c, h=h, l=l, vr=(atr / np.maximum(atr_s, 1e-9)) <= 1.3)
```
```
# hf_stack.py wilder() (verbatim) and the filter lines of build_words()
def wilder(x, n): return pd.Series(x).ewm(alpha=1.0 / n, adjust=False).mean().to_numpy()
        e = H.ema(c, L); setb(1 + i, c > e, c < e)
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc))); af = wilder(tr, 14)
    for i, (sl, x) in enumerate(VRS):
        ok = (af / np.maximum(wilder(tr, sl), 1e-9)) <= x; setb(6 + i, ok, ok)
    for i, nm in enumerate(BMODS):
            m = gjob.load_module(H.TG + f'/{nm}.py'); st = m.state_fn(b, dict(m.DEFAULTS)); setb(13 + i, st == 1, st == -1)
```
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (0,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 0 (Asia, 18:00-02:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
```
# hf_stack.py block5 (verbatim)
@nb.njit(cache=True)
def block5(upos, bidx, sess, tdv, ENT, XT, XBR, PT, XI, cell_k, cool, cap, sidx_of, ST):
    nc = len(cell_k); n = len(upos)
    last_t = np.full(nc, -1, np.int64); last_b = np.full(nc, -1, np.int64); cnt = np.zeros(nc, np.int64); inst = np.full(nc, -1, np.int64)
    for q in range(n):
        u = upos[q]; b = bidx[q]; si = sidx_of[sess[q] % 10]
        if si < 0: continue
        td = tdv[q]; bk = 0
        if td >= 20251001: bk = 1
        if td >= 20260101: bk = 2
        if td >= 20260424: bk = 3
        if td >= 20260724: bk = 4
        for c in range(nc):
            k = cell_k[c]
            if XI[u, k] < 0: continue
            if sess[q] != inst[c]:
                inst[c] = sess[q]; cnt[c] = 0; last_t[c] = -1; last_b[c] = -1; ST[c, si, bk, 2] += 1.0
            if ENT[u] <= last_t[c]: continue
            if b < last_b[c] + cool[c]: continue
            if cnt[c] >= cap[c]: continue
            cnt[c] += 1; last_t[c] = XT[u, k]; last_b[c] = XBR[u, k]
            p = PT[u, k]; ST[c, si, bk, 0] += 1.0; ST[c, si, bk, 1] += p; ST[c, si, bk, 3] += p * p
```
```
# session end used for the 'flat at session end' exit (02:00 Asia, 08:30 London, 12:00 NY AM): gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
_TH = np.array([120, 510, 570, 720, 960, 1080])
def sess_end_fast(t_ns):
    """exact copy of C.sess_end_ns evaluated on unique minutes (function depends on t only through floor-minute)"""
    t_ns = np.asarray(t_ns, np.int64); NS = 10 ** 9; mn = t_ns // (60 * NS)
    um, inv = np.unique(mn, return_inverse=True)
    t = pd.to_datetime(um * (60 * NS), unit='ns', utc=True).tz_convert('America/New_York')
    mod = (t.hour * 60 + t.minute).to_numpy()
    nxt = np.where(mod[:, None] < _TH[None, :], _TH[None, :], 10 ** 6).min(axis=1)
    nxt = np.where(nxt == 10 ** 6, 120 + 1440, nxt)
    return ((um * (60 * NS)) + (nxt - mod).astype(np.int64) * 60 * NS)[inv]
# walk_multi tail (verbatim):
    for a in range(K):
        if act[a]:
            x = tj[a] if tj[a] < ie else ie - 1
            if x <= i0: x = i0
            xi[a] = x; xp[a] = px[x] - s * 1.0
```
- Flat at the session end (Asia: 02:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 4, 11, 12, 16. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_psar | module side | trade side | bits (word & mask == mask) L,S
732121 | 2026-11-29 20:47:33 | 26995.25 | 27031.00 | 26995.25 | 27025.50 | 764 | -38 | 0 | 26954.39 | 35.713 | 36.798 | 33.293 | 0.971 | 1.073 | -1 | 0 | 0 | L0S0
732122 | 2026-11-29 20:49:33 | 27025.25 | 27038.25 | 26987.50 | 27033.50 | 764 | -72 | 0 | 26955.58 | 36.787 | 36.937 | 33.315 | 0.996 | 1.104 | 1 | 0 | 0 | L0S0
732123 | 2026-11-29 20:53:54 | 27033.50 | 27033.50 | 27000.00 | 27014.50 | 764 | -258 | 0 | 26956.66 | 36.552 | 36.903 | 33.315 | 0.991 | 1.097 | 1 | 0 | 0 | L0S0
732124 | 2026-11-29 20:57:54 | 27014.50 | 27028.00 | 26966.75 | 26969.75 | 764 | -244 | 0 | 26957.21 | 38.316 | 37.146 | 33.350 | 1.031 | 1.149 | 1 | 0 | 0 | L0S0
732125 | 2026-11-29 21:00:15 | 26970.50 | 26978.50 | 26957.75 | 26970.50 | 764 | 4 | 0 | 26957.41 | 37.062 | 36.982 | 33.334 | 1.002 | 1.112 | 1 | 0 | 0 | L0S0
732126 | 2026-11-29 21:03:19 | 26970.25 | 26991.25 | 26956.00 | 26961.25 | 764 | -10 | 0 | 26957.62 | 36.932 | 36.965 | 33.337 | 0.999 | 1.108 | 1 | 0 | 0 | L0S0
732127 | 2026-11-29 21:06:37 | 26957.50 | 26975.50 | 26945.50 | 26969.25 | 764 | -48 | 0 | 26957.71 | 36.437 | 36.895 | 33.332 | 0.988 | 1.093 | 1 | 0 | 0 | L0S0
732128 | 2026-11-29 21:10:33 | 26969.00 | 26976.75 | 26944.00 | 26950.25 | 764 | -32 | 0 | 26957.70 | 36.174 | 36.854 | 33.332 | 0.982 | 1.085 | 1 | 0 | 0 | L0S0
732129 | 2026-11-29 21:16:07 | 26951.25 | 26958.00 | 26937.00 | 26955.25 | 764 | -26 | 0 | 26957.58 | 35.090 | 36.695 | 33.316 | 0.956 | 1.053 | -1 | 0 | 0 | L0S0
732130 | 2026-11-29 21:17:01 | 26955.25 | 26961.25 | 26906.50 | 26911.25 | 764 | -320 | 0 | 26957.08 | 36.494 | 36.876 | 33.343 | 0.990 | 1.095 | -1 | -1 | -1 | L0S1
732131 | 2026-11-29 21:20:08 | 26912.50 | 26942.75 | 26910.00 | 26938.50 | 764 | 80 | 0 | 26956.67 | 36.227 | 36.835 | 33.342 | 0.983 | 1.087 | -1 | 0 | 0 | L0S0
732132 | 2026-11-29 21:23:53 | 26940.00 | 26964.75 | 26933.25 | 26939.25 | 764 | 30 | 0 | 26956.50 | 35.889 | 36.781 | 33.340 | 0.976 | 1.076 | -1 | 0 | 0 | L0S0
732133 | 2026-11-29 21:29:32 | 26939.50 | 26954.75 | 26924.50 | 26936.00 | 764 | -40 | 0 | 26956.22 | 35.486 | 36.716 | 33.336 | 0.967 | 1.065 | -1 | 0 | 0 | L0S0
732134 | 2026-11-29 21:34:12 | 26934.75 | 26960.00 | 26925.75 | 26958.75 | 764 | 62 | 0 | 26956.10 | 35.398 | 36.691 | 33.337 | 0.965 | 1.062 | -1 | 0 | 0 | L0S0
732135 | 2026-11-29 21:42:44 | 26958.75 | 26963.25 | 26931.25 | 26931.25 | 764 | -8 | 0 | 26955.89 | 35.155 | 36.645 | 33.336 | 0.959 | 1.055 | -1 | 0 | 0 | L0S0
732136 | 2026-11-29 21:50:56 | 26932.25 | 26957.25 | 26928.00 | 26952.00 | 764 | 58 | 0 | 26955.75 | 34.734 | 36.571 | 33.331 | 0.950 | 1.042 | -1 | 0 | 0 | L0S0
732137 | 2026-11-29 21:56:02 | 26952.00 | 26982.25 | 26943.50 | 26976.25 | 764 | 182 | 0 | 26955.91 | 35.020 | 36.592 | 33.337 | 0.957 | 1.050 | -1 | 0 | 0 | L0S0
732138 | 2026-11-29 22:01:20 | 26974.75 | 26993.50 | 26971.50 | 26983.75 | 764 | 94 | 0 | 26956.29 | 34.090 | 36.446 | 33.323 | 0.935 | 1.023 | -1 | 0 | 0 | L0S0
732139 | 2026-11-29 22:05:05 | 26983.75 | 27004.25 | 26983.25 | 26996.25 | 764 | 56 | 0 | 26956.83 | 33.155 | 36.292 | 33.308 | 0.914 | 0.995 | 1 | 0 | 0 | L0S0
732140 | 2026-11-29 22:11:26 | 26996.50 | 27003.00 | 26985.75 | 26993.75 | 764 | 24 | 0 | 26957.34 | 32.019 | 36.102 | 33.288 | 0.887 | 0.962 | 1 | 0 | 0 | L0S0
732141 | 2026-11-29 22:16:05 | 26993.75 | 27026.75 | 26985.75 | 27025.75 | 764 | 164 | 0 | 26958.09 | 32.661 | 36.151 | 33.297 | 0.903 | 0.981 | 1 | 0 | 0 | L0S0
732142 | 2026-11-29 22:21:35 | 27025.00 | 27033.50 | 27014.75 | 27030.75 | 764 | 72 | 0 | 26959.00 | 31.667 | 35.977 | 33.279 | 0.880 | 0.952 | 1 | 0 | 0 | L0S0
732143 | 2026-11-29 22:26:52 | 27031.00 | 27044.00 | 27024.50 | 27025.50 | 764 | 62 | 0 | 26959.95 | 30.798 | 35.812 | 33.262 | 0.860 | 0.926 | 1 | 0 | 0 | L0S0
732144 | 2026-11-29 22:29:51 | 27024.75 | 27024.75 | 26976.50 | 26976.50 | 764 | -146 | 0 | 26960.37 | 32.098 | 35.944 | 33.282 | 0.893 | 0.964 | 1 | 0 | 0 | L0S0
732145 | 2026-11-29 22:31:53 | 26976.25 | 27014.00 | 26975.00 | 26991.50 | 764 | 90 | 0 | 26960.80 | 32.591 | 35.974 | 33.289 | 0.906 | 0.979 | 1 | 0 | 0 | L0S0
732146 | 2026-11-29 22:38:50 | 26991.25 | 27011.75 | 26990.00 | 27001.25 | 764 | 70 | 0 | 26961.30 | 31.817 | 35.832 | 33.274 | 0.888 | 0.956 | 1 | 0 | 0 | L0S0
732147 | 2026-11-29 22:43:38 | 26999.75 | 27029.00 | 26996.75 | 27024.50 | 764 | 234 | 0 | 26962.00 | 31.848 | 35.796 | 33.273 | 0.890 | 0.957 | 1 | 0 | 0 | L0S0
732148 | 2026-11-29 22:49:13 | 27024.50 | 27030.00 | 27015.50 | 27015.50 | 764 | 48 | 0 | 26962.72 | 30.609 | 35.583 | 33.250 | 0.860 | 0.921 | 1 | 0 | 0 | L0S0
732149 | 2026-11-29 22:55:03 | 27015.50 | 27037.25 | 27010.00 | 27032.75 | 764 | 148 | 0 | 26963.50 | 30.369 | 35.500 | 33.242 | 0.855 | 0.914 | 1 | 0 | 0 | L0S0
732150 | 2026-11-29 22:59:01 | 27032.00 | 27035.50 | 26999.75 | 27007.00 | 764 | -108 | 0 | 26964.11 | 30.753 | 35.502 | 33.245 | 0.866 | 0.925 | 1 | 0 | 0 | L0S0
732151 | 2026-11-29 23:03:00 | 27007.00 | 27035.50 | 27007.00 | 27012.75 | 764 | 56 | 0 | 26964.75 | 30.592 | 35.432 | 33.239 | 0.863 | 0.920 | 1 | 0 | 0 | L0S0
732152 | 2026-11-29 23:07:54 | 27013.00 | 27042.50 | 27012.00 | 27030.50 | 764 | 80 | 0 | 26965.50 | 30.586 | 35.383 | 33.236 | 0.864 | 0.920 | 1 | 0 | 0 | L0S0
732153 | 2026-11-29 23:12:15 | 27030.00 | 27051.25 | 27030.00 | 27049.00 | 764 | 190 | 0 | 26966.41 | 29.919 | 35.242 | 33.221 | 0.849 | 0.901 | 1 | 0 | 0 | L1S0
732154 | 2026-11-29 23:15:56 | 27049.25 | 27071.50 | 27047.25 | 27061.50 | 764 | 168 | 0 | 26967.48 | 29.514 | 35.132 | 33.210 | 0.840 | 0.889 | 1 | 0 | 0 | L1S0
732155 | 2026-11-29 23:26:05 | 27062.50 | 27069.25 | 27049.25 | 27052.00 | 764 | -36 | 0 | 26968.50 | 28.834 | 34.980 | 33.193 | 0.824 | 0.869 | 1 | 0 | 0 | L0S0
732156 | 2026-11-29 23:35:40 | 27052.00 | 27060.75 | 27035.50 | 27051.00 | 764 | -76 | 0 | 26969.41 | 28.578 | 34.883 | 33.183 | 0.819 | 0.861 | 1 | 0 | 0 | L0S0
732157 | 2026-11-29 23:40:44 | 27051.75 | 27063.50 | 27050.25 | 27057.50 | 764 | 268 | 0 | 26970.38 | 27.483 | 34.667 | 33.158 | 0.793 | 0.829 | 1 | 0 | 0 | L0S0
732158 | 2026-11-29 23:51:09 | 27058.25 | 27062.00 | 27038.00 | 27048.00 | 764 | -52 | 0 | 26971.25 | 27.235 | 34.560 | 33.147 | 0.788 | 0.822 | 1 | 0 | 0 | L0S0
732159 | 2026-11-30 00:00:04 | 27048.25 | 27051.50 | 27026.75 | 27042.75 | 764 | -30 | 0 | 26972.00 | 27.057 | 34.462 | 33.136 | 0.785 | 0.817 | -1 | 0 | 0 | L0S0
732160 | 2026-11-30 00:04:21 | 27041.50 | 27070.00 | 27037.00 | 27070.00 | 764 | 66 | 0 | 26972.93 | 27.482 | 34.447 | 33.136 | 0.798 | 0.829 | -1 | 0 | 0 | L0S0
732161 | 2026-11-30 00:05:59 | 27070.00 | 27089.00 | 27066.25 | 27089.00 | 764 | 244 | 0 | 26974.09 | 27.144 | 34.330 | 33.123 | 0.791 | 0.819 | 1 | 1 | 1 | L1S0
732162 | 2026-11-30 00:07:54 | 27089.00 | 27097.75 | 27082.75 | 27095.50 | 764 | 64 | 0 | 26975.33 | 26.276 | 34.137 | 33.100 | 0.770 | 0.794 | 1 | 0 | 0 | L1S0
732163 | 2026-11-30 00:08:54 | 27096.25 | 27115.75 | 27092.00 | 27115.00 | 764 | 214 | 0 | 26976.71 | 26.096 | 34.033 | 33.089 | 0.767 | 0.789 | 1 | 1 | 1 | L1S0
732164 | 2026-11-30 00:10:59 | 27114.75 | 27120.00 | 27102.75 | 27110.75 | 764 | -136 | 0 | 26978.09 | 25.464 | 33.865 | 33.069 | 0.752 | 0.770 | 1 | 0 | 0 | L0S0
732165 | 2026-11-30 00:14:23 | 27109.50 | 27115.00 | 27088.00 | 27088.00 | 764 | -166 | 0 | 26979.31 | 25.574 | 33.797 | 33.061 | 0.757 | 0.774 | 1 | 0 | 0 | L0S0
732166 | 2026-11-30 00:19:20 | 27088.25 | 27088.50 | 27058.00 | 27074.25 | 764 | -42 | 0 | 26980.26 | 25.926 | 33.764 | 33.058 | 0.768 | 0.784 | 1 | 0 | 0 | L0S0
732167 | 2026-11-30 00:25:36 | 27074.25 | 27075.00 | 27048.00 | 27048.00 | 764 | -52 | 0 | 26981.03 | 26.002 | 33.696 | 33.051 | 0.772 | 0.787 | -1 | 0 | 0 | L0S0
732168 | 2026-11-30 00:28:00 | 27047.75 | 27055.00 | 27033.00 | 27039.50 | 764 | -120 | 0 | 26981.63 | 25.716 | 33.579 | 33.037 | 0.766 | 0.778 | -1 | 0 | 0 | L0S0
732169 | 2026-11-30 00:33:16 | 27039.50 | 27051.25 | 27024.50 | 27042.25 | 764 | -2 | 0 | 26982.20 | 25.790 | 33.511 | 33.029 | 0.770 | 0.781 | -1 | 0 | 0 | L0S0
732170 | 2026-11-30 00:39:00 | 27042.75 | 27075.50 | 27042.25 | 27067.00 | 764 | 108 | 0 | 26982.97 | 26.323 | 33.508 | 33.029 | 0.786 | 0.797 | -1 | 0 | 0 | L0S0
732171 | 2026-11-30 00:44:11 | 27068.25 | 27094.50 | 27058.25 | 27093.00 | 764 | 202 | 0 | 26983.92 | 27.032 | 33.536 | 33.033 | 0.806 | 0.818 | -1 | 0 | 0 | L0S0
732172 | 2026-11-30 00:48:02 | 27092.75 | 27109.25 | 27088.50 | 27098.00 | 764 | 18 | 0 | 26985.01 | 26.583 | 33.408 | 33.018 | 0.796 | 0.805 | 1 | 0 | 0 | L0S0
732173 | 2026-11-30 00:53:24 | 27097.75 | 27110.00 | 27094.50 | 27101.00 | 764 | 102 | 0 | 26986.12 | 25.792 | 33.229 | 32.996 | 0.776 | 0.782 | 1 | 0 | 0 | L0S0
732174 | 2026-11-30 01:02:29 | 27101.00 | 27114.00 | 27090.75 | 27094.25 | 764 | 122 | 0 | 26987.18 | 25.610 | 33.129 | 32.984 | 0.773 | 0.776 | 1 | 0 | 0 | L0S0
732175 | 2026-11-30 01:05:38 | 27094.00 | 27094.25 | 27070.50 | 27081.25 | 764 | 76 | 0 | 26988.06 | 25.477 | 33.035 | 32.972 | 0.771 | 0.773 | 1 | 0 | 0 | L0S0
732176 | 2026-11-30 01:09:45 | 27081.25 | 27103.75 | 27070.25 | 27085.50 | 764 | -32 | 0 | 26988.96 | 26.050 | 33.040 | 32.973 | 0.788 | 0.790 | 1 | 0 | 0 | L0S0
732177 | 2026-11-30 01:20:27 | 27086.25 | 27100.25 | 27072.25 | 27096.00 | 764 | 106 | 0 | 26989.87 | 26.190 | 32.989 | 32.967 | 0.794 | 0.794 | 1 | 0 | 0 | L0S0
732178 | 2026-11-30 01:26:47 | 27095.75 | 27118.75 | 27093.50 | 27118.75 | 764 | 60 | 0 | 26990.96 | 26.123 | 32.912 | 32.957 | 0.794 | 0.793 | 1 | 0 | 0 | L0S0
732179 | 2026-11-30 01:29:59 | 27118.75 | 27130.50 | 27111.00 | 27124.50 | 764 | 214 | 0 | 26992.13 | 25.649 | 32.778 | 32.940 | 0.783 | 0.779 | 1 | 0 | 0 | L1S0
732180 | 2026-11-30 01:31:33 | 27125.75 | 27151.25 | 27125.75 | 27141.00 | 764 | 128 | 0 | 26993.43 | 25.728 | 32.718 | 32.933 | 0.786 | 0.781 | 1 | 1 | 1 | L1S0
```

