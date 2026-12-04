# KO_PACK_NMU10x1: NMU10 (variant of the EX-LON2 NY AM ladder = cluster rep NG99): NY AM Bollinger-walk on vsess_30 exact-split volume bars, filters B_supertrend & B_psar + vwap + vr800_1.3, bracket e_t120_s60_T0_cd5 (target 120 / stop 60 points, 12:00 ET flat), no L2, 1 lot, not counted by chop (a) - build pack (EX-GATE 22:22Z; research only; exact engine)

## VERIFICATION (answer first)
VERIFIED to 99.0%: 546 of 552 stored NMU10 events reproduced exactly (every event up to 2026-11-06; the 6 differing events are all Nov 9-13 stamps, the last five stored days: stored-only 6 / rebuilt-only 6 with offsets of 17 to 992 s; the stored last-week events were produced before the corrected scale rows for those days existed). Bars: vsess_30 exact-split T-record (xs/xT) with the corrected stats for 2025-11..2026-10. The old-scale stored rows give only 402 of 552. Forward events 11-16..12-02: 9.

## FACTS, BRACKET, KEY, LAYERS
- Cell NMU10 = ladder cell NG99 (NYAM_GATE_V3_T1.csv cid NG99: row vsess_30, base LAD_bands_bollinger_walk_70204_both_WITH, variant B_supertrend&B_psar+vwap+vr800_1.3, cell e_t120_s60_T0_cd5; tierFULL1); stored events HF_NMU10.parquet 552 events 2023-04-03..2026-11-13, stop 60 / target 120, 1 lot, NY AM entries 09:30-11:51 ET. No L2 token. (The name 'NMU10' = EX-LON2's index of the 35 cluster representatives; the NMU number is not in any cell table: the definition was recovered by matching the stored events against the nine FULL-1 cells with a 120 / 60 bracket.)
- Bars: vsess_30 = volume bars of exactly N = ceil(session volume scale / 30) contracts with the crossing print SPLIT (EX-RM exact-split, T-record convention; split_build.py rows list includes vsess_30; scale from stats_sess; history 2023-04..2026-10 from the stored exact-split rows and the corrected-stats rebuild give the same events).
- Exact set TL3_EXF_R712_NY_11_TG (EX-FIT, v108 NY AM + NMU10 as MF60 at 1 lot, NOT counted by chop (a) / not halved), forward TL3_FW2_R712_NY_11_TG.
- Entry: market at the signal-bar close + 1 s, 1 lot, target 120 points, stop 60 points, flat 12:00 ET, cooldown 5 bars. No key (plain LS manager).
- Layers: NY AM stack cap with MF60 (lots-scaled: caps x L / 29); sizer 0.30 inert at 1 lot; MF60 outside the governor and the chop count / lots lists (nc).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 3 eligible NY AM signals listed (the date has 13 base signals in all sessions; the other 10 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-10-30 09:33:08 | 181965 | E | -1 | -1 | PASS c28723.25<vw28903.92 | PASS vr0.623 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-10-30 10:19:21 | 181982 | E | -1 | -1 | PASS c28689.75<vw28852.73 | PASS vr1.298 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-10-30 11:42:47 | 182001 | E | -1 | -1 | PASS c28630.75<vw28817.29 | BLOCK vr1.388 | PASS state-1 | PASS state-1 | BLOCK | -
```
##### trading date 20261106: 2 eligible NY AM signals listed (the date has 9 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-06 09:45:23 | 182426 | E | +1 | +1 | PASS c27308.00>vw27029.02 | BLOCK vr1.345 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-06 10:36:04 | 182442 | E | -1 | -1 | PASS c27086.00<vw27098.87 | BLOCK vr1.839 | PASS state-1 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 2 eligible NY AM signals listed (the date has 9 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-09 09:38:02 | 182625 | E | +1 | +1 | PASS c27548.00>vw27176.16 | PASS vr0.950 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-09 11:03:13 | 182645 | E | +1 | +1 | PASS c28010.75>vw27423.95 | PASS vr1.167 | PASS state+1 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 7 base signals in all sessions; the other 5 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-10 10:01:50 | 182838 | E | +1 | +1 | PASS c28076.50>vw27869.50 | PASS vr1.296 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-10 10:48:17 | 182848 | E | -1 | -1 | PASS c27776.75<vw27889.78 | BLOCK vr1.541 | PASS state-1 | PASS state-1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXF_R712_NY_11_TG (Oct) / TL3_FW2_R712_NY_11_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 09:33:10 | -1 | 1 | 28725.00 | 09:39:02 | 28783.50 | Stop | -1170
2026-11-09 09:35:25 | +1 | 1 | 27491.50 | 09:42:20 | 27611.50 | Target | 2400
2026-11-09 11:01:23 | +1 | 1 | 27987.50 | 11:06:03 | 27930.00 | Stop | -1150
```
### FORWARD 11-16..12-02: 9 trades, net 4931 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-17 10:17:04 | -1 | 1 | 27159.00 | 10:33:19 | 27039.00 | Target | 2400
2026-11-18 09:39:36 | -1 | 1 | 27113.00 | 09:45:10 | 26993.00 | Target | 2400
2026-11-20 09:36:18 | -1 | 1 | 26191.50 | 09:36:52 | 26249.75 | Stop | -1165
2026-11-20 09:59:48 | +1 | 1 | 26434.75 | 10:01:30 | 26375.25 | Stop | -1190
2026-11-25 09:36:37 | -1 | 1 | 25189.50 | 12:00:00 | 25183.50 | Stop | 120
2026-11-27 09:38:15 | -1 | 1 | 26349.75 | 09:47:02 | 26229.75 | Target | 2400
2026-11-27 10:46:49 | +1 | 1 | 26597.75 | 10:49:59 | 26537.50 | Stop | -1205
2026-12-01 09:52:27 | +1 | 1 | 27315.75 | 09:59:05 | 27435.75 | Target | 2400
2026-12-02 09:41:50 | -1 | 1 | 27323.25 | 09:46:17 | 27382.50 | Stop | -1185
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_30, 185836 bars, row first bar 2023-04-02 18:00:15 ET, last bar 2026-12-02 12:30:01 ET; base LAD_bands_bollinger_walk_70204_both_WITH; filter set B_supertrend&B_psar+vwap+vr800_1.3; mask 74241)
- last PASS signal bar of this run = 185815 (2026-12-02 09:56:58 ET); base signals in eligible Asia bars 1306, pass 653 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMU10: row vsess_30, trigger trig_bands_bollinger / walk / {"n": 10, "k": 1.5, "N": 3}, filter set B_supertrend&B_psar+vwap+vr800_1.3
#### Trigger: trig_bands_bollinger variant walk {"n": 10, "k": 1.5, "N": 3} (WITH); module source verbatim:
```
# trig_bands_bollinger.py, bandlib_wgrida, ind helpers (verbatim)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'bollinger'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break', n=20, k=2.0)
_pl = [dict(n=n, k=k) for n in (10, 14, 20, 30) for k in (1.5, 2.0, 2.5)]
_wk = [dict(n=n, k=k, N=m) for n in (10, 20, 30) for k in (1.5, 2.0) for m in (2, 3)]
_nt = [dict(clk=c, k=k) for c in (5, 10, 20, 40) for k in (1.5, 2.0, 2.5)]
_nw = [dict(clk=c, k=k, N=m) for c in (5, 10, 20) for k in (1.5, 2.0) for m in (2, 3)]
GRID = {'break': _pl, 'fade': _pl, 'walk': _wk, 'break_native': _nt, 'fade_native': _nt, 'walk_native': _nw}
GRID_AXES = ('n|clk', 'k')   # plain: SMA length in bars; native: lookback in clock minutes (bars = minutes*60/median spb of the first 2000 bars); k x population stdev of close
def _bands(b, bars, p, kind, sub, native):
    c = b['c']
    if native:
        L = B.clk_to_len(p['clk'], B.spb_ref(b, bars)); m = ind.sma(c, L); s = B.roll_sd_cumsum(c - c[0], L)
    else:
        m = ind.sma(c, p['n']); s = ind.rolling_std(c, p['n'], 0)
    return m + p['k'] * s, m - p['k'] * s
signal_fn, state_fn = B.make(_bands)

def parse(variant):
    p = variant.split('_'); native = p[-1] == 'native'
    if native: p = p[:-1]
    return p[0], (p[1] if len(p) > 1 else ''), native
def fam(bars): return bars.attrs.get('family', 'time') if hasattr(bars, 'attrs') else 'time'
def spb_ref(b, bars):
    s = np.asarray(b['spb'], float) if 'spb' in b else np.r_[np.nan, np.diff(b['t_close']) / 1e9]
    s = s[:W_REF]; s = s[np.isfinite(s) & (s > 0)]
    return float(np.median(s)) if len(s) else 60.0
def clk_to_len(clk_min, sref): return int(np.clip(round(clk_min * 60.0 / sref), 3, 600))
def roll_sd_cumsum(x, n):
    x = np.asarray(x, float); o = np.full(len(x), np.nan)
    if len(x) < n: return o
    c1 = np.cumsum(np.insert(x, 0, 0.0)); c2 = np.cumsum(np.insert(x * x, 0, 0.0))
    m = (c1[n:] - c1[:-n]) / n; v = (c2[n:] - c2[:-n]) / n - m * m
    o[n - 1:] = np.sqrt(np.maximum(v, 0.0)); return o
def native_unit(b, bars, L):
    """volatility unit in POINTS for k=1 under the bar-native measuring stick.
    price family: brick size x pace factor (EMA(1/spb,L)/EMA(1/spb,4L) clipped .5..2; fast bricks = vol up). activity/time: stdev of close-to-close per bar x sqrt(L)."""
    c = b['c']
    if fam(bars) == 'price':
        size = bars.attrs.get('size', None)
        size = float(size) if size else float(np.median(b['h'] - b['l']) or 1.0)
        s = np.asarray(b['spb'], float) if 'spb' in b else np.r_[1.0, np.diff(b['t_close']) / 1e9]
        rate = 1.0 / np.maximum(np.nan_to_num(s, nan=60.0), 0.5)
        pace = np.clip(ind.ema(rate, L) / ind.ema(rate, 4 * L), 0.5, 2.0)
        return size * pace
    d = np.diff(c, prepend=c[0]); d[0] = 0.0
    return roll_sd_cumsum(d, L) * np.sqrt(L)
def warm(b, native):
    m = np.ones(len(b['c']), bool)
    if native: m[:W_REF] = False
    return m
def run_len(out):
    """consecutive-True run length ending at each bar"""
    i = np.arange(len(out)); lf = np.maximum.accumulate(np.where(~out, i, -1)); return np.where(out, i - lf, 0)
def events(kind, c, up, lo, n_walk=2):
    """edge events from a channel in force at each bar (up/lo arrays, NaN = not ready).
    break: close crosses outside (first outside close). fade: close re-enters after an outside close (short after upper, long after lower).
    walk: n_walk-th consecutive close outside (long above up, short below lo)."""
    ok = ~(np.isnan(up) | np.isnan(lo)); ok_prev = np.r_[False, ok[:-1]]
    ou = ok & (c > up); ol = ok & (c < lo)
    if kind == 'break':
        lg = ind.edge(ou); sh = ind.edge(ol)
    elif kind == 'fade':
        pu = np.r_[False, ou[:-1]]; pl = np.r_[False, ol[:-1]]
        sh = pu & ~ou; lg = pl & ~ol
    elif kind == 'walk':
        lg = (run_len(ou) == n_walk); sh = (run_len(ol) == n_walk)
    else: raise ValueError(kind)
    both = lg & sh; lg = lg & ~both; sh = sh & ~both
    return lg, sh
def make(bands_fn):
    """bands_fn(b, bars, params, kind, sub, native) -> (up, lo) arrays (levels in force at each bar; NaN when not ready). Returns (signal_fn, state_fn)."""
    def _ev(bars, params):
        b = iface.as_arrays(bars); kind, sub, native = parse(params['variant'])
        up, lo = bands_fn(b, bars, params, kind, sub, native)
        lg, sh = events(kind, b['c'], up, lo, params.get('N', 2))
        w = warm(b, native); return b, lg & w, sh & w
    def signal_fn(bars, params):
        b, lg, sh = _ev(bars, params); f = ind.to_frame(lg, sh, b['t_close'])
        return iface.out_frame(f['side'].values, f['bar_idx'].values, b['t_close'])
    def state_fn(bars, params):
        b, lg, sh = _ev(bars, params); return state_from(lg, sh)
    return signal_fn, state_fn
def vwap_sess(h, l, c, v, sess_id):
    """cumulative VWAP reset at every sess_id change (typical price); returns vwap and cumulative-volume-weighted std."""
    tp = (h + l + c) / 3.0; chg = np.r_[True, sess_id[1:] != sess_id[:-1]]; g = np.cumsum(chg)
    pv = tp * v; import pandas as pd
    s = pd.Series(pv).groupby(g).cumsum().to_numpy(); sv = pd.Series(v).groupby(g).cumsum().to_numpy(); s2 = pd.Series(tp * tp * v).groupby(g).cumsum().to_numpy()
    w = s / np.where(sv > 0, sv, np.nan); var = np.maximum(s2 / np.where(sv > 0, sv, np.nan) - w * w, 0); return w, np.sqrt(var)
def edge(cond):
    cond = np.asarray(cond, bool); return cond & ~np.r_[False, cond[:-1]]
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
@nb.njit(cache=True)
def ema(x, n):
    a = 2.0 / (n + 1.0); o = np.empty(len(x)); o[:] = np.nan; s = np.nan
    for i in range(len(x)):
        if np.isnan(x[i]): continue
        s = x[i] if np.isnan(s) else a * x[i] + (1 - a) * s
        o[i] = s
    return o
def sma(x, n):
    y, f = _seg(x); o = np.full(len(x), np.nan)
    if len(y) >= n:
        off = y[0]; c = np.cumsum(np.insert(y - off, 0, 0.0)); o[f + n - 1:] = (c[n:] - c[:-n]) / n + off
    return o
def _seg(x):
    """leading-NaN-safe: returns (valid array offset-removed, first index, offset); interior NaN forward filled."""
    x = np.asarray(x, float); ok = ~np.isnan(x); f = int(np.argmax(ok)) if ok.any() else len(x)
    y = x[f:].copy(); nn = np.isnan(y)
    if nn.any():
        idx = np.where(~nn, np.arange(len(y)), 0); np.maximum.accumulate(idx, out=idx); y = y[idx]
    return y, f
```
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"n": 10, "k": 1.5, "N": 3}; events from bandlib.events kind 'walk' (N 3 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_supertrend.py (verbatim)
"""Supertrend flip (close crosses trailing band). variants: plain (Wilder ATR len x mult) / native (price: brick*tempo unit, len=bricks; activity: stdev unit, len=clock minutes). W-GRIDA."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "supertrend"
DEFAULTS = dict(variant="plain", len=10, width=3.0)
GRID = {"plain": [dict(len=n, width=m) for n in (7, 10, 14, 20, 30) for m in (2.0, 3.0, 4.0)],
        "native": [dict(len=n, width=m) for n in (7, 10, 14, 20, 30) for m in (2.0, 3.0, 4.5)]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]
    a = tc.vol(bars, b, "st_native" if v == "native" else "plain", params["len"])
    _, d = ind.supertrend(b["h"], b["l"], b["c"], a, float(params["width"])); return d.astype(np.int8)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.supertrend (verbatim)
@nb.njit(cache=True)
def supertrend(h, l, c, a, mult):
    """returns (line, dir) dir +1 up-trend (line below price) / -1; a = ATR array. Flip when close crosses the line."""
    n = len(c); line = np.full(n, np.nan); d = np.zeros(n, np.int8); fu = np.nan; fl = np.nan; dr = 1
    for i in range(n):
        if np.isnan(a[i]): continue
        hl2 = (h[i] + l[i]) / 2; bu = hl2 + mult * a[i]; bl = hl2 - mult * a[i]
        if np.isnan(fu):
            fu = bu; fl = bl; dr = 1 if c[i] >= hl2 else -1
        else:
            fu = bu if (bu < fu or c[i - 1] > fu) else fu
            fl = bl if (bl > fl or c[i - 1] < fl) else fl
            if dr == 1 and c[i] < fl: dr = -1
            elif dr == -1 and c[i] > fu: dr = 1
        line[i] = fl if dr == 1 else fu; d[i] = dr
    return line, d
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)
# trend_common.vol (verbatim)
def vol(bars, b, variant, L=14):
    """volatility unit array in points (NaN while warming)."""
    h, l, c = b['h'], b['l'], b['c']
    if not eff_native(bars, variant): return ind.atr(h, l, c, max(int(L), 2))
    if fam(bars) == 'price':
        B = ind.ema(ind.tr(h, l, c), 200); d = dts(b); L = max(int(L), 2)
        f = np.sqrt(ind.ema(d, 8 * L) / ind.ema(d, L)); return B * np.clip(f, 0.5, 2.0)
    dc = np.diff(c, prepend=c[0]); dc[0] = 0.0; Lb = leff(bars, b, L, variant)
    s = ind.rolling_std(dc, max(Lb, 3), 0); return np.maximum(s, 1e-9)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:15 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (3,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 3 (NY AM, 09:30-12:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
- Flat at the session end (NY AM: 12:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 9, 13, 16. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | state_psar | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
185756 | 2026-12-02 01:08:52 | 27326.75 | 27329.25 | 27280.00 | 27306.50 | 3120 | -250 | 0 | 27413.43 | 47.850 | 46.596 | 59.433 | 1.027 | 0.805 | -1 | -1 | 27375.17 | 27289.48 | 1 | 0 | 0 | L0S1
185757 | 2026-12-02 01:44:00 | 27306.50 | 27321.75 | 27280.75 | 27316.25 | 3120 | -240 | 0 | 27408.77 | 47.361 | 46.540 | 59.410 | 1.018 | 0.797 | -1 | -1 | 27363.45 | 27289.20 | 1 | 0 | 0 | L0S1
185758 | 2026-12-02 01:59:58 | 27316.50 | 27320.25 | 27289.25 | 27293.00 | 1563 | -95 | 1 | 27406.47 | 46.192 | 46.385 | 59.375 | 0.996 | 0.778 | -1 | -1 | 27355.12 | 27284.03 | 1 | 0 | 0 | L0S1
185759 | 2026-12-02 02:12:26 | 27292.25 | 27310.75 | 27253.75 | 27257.50 | 2565 | -427 | 0 | 27401.99 | 46.964 | 46.491 | 59.372 | 1.010 | 0.791 | -1 | -1 | 27359.27 | 27268.68 | 1 | 0 | 0 | L0S1
185760 | 2026-12-02 02:22:09 | 27257.50 | 27270.00 | 27233.75 | 27242.75 | 2565 | -291 | 0 | 27396.99 | 46.199 | 46.388 | 59.343 | 0.996 | 0.779 | -1 | -1 | 27363.95 | 27257.45 | 1 | 0 | 0 | L0S1
185761 | 2026-12-02 02:46:40 | 27242.50 | 27280.00 | 27237.25 | 27280.00 | 2565 | 147 | 0 | 27392.83 | 45.952 | 46.352 | 59.322 | 0.991 | 0.775 | -1 | -1 | 27361.52 | 27252.03 | 1 | 0 | 0 | L0S1
185762 | 2026-12-02 03:01:38 | 27276.50 | 27348.00 | 27260.75 | 27338.25 | 2565 | 245 | 0 | 27390.46 | 48.902 | 46.761 | 59.357 | 1.046 | 0.824 | -1 | 1 | 27356.15 | 27253.55 | 1 | 0 | 0 | L0S0
185763 | 2026-12-02 03:11:14 | 27338.25 | 27360.75 | 27328.25 | 27354.00 | 2565 | 63 | 0 | 27389.19 | 47.731 | 46.618 | 59.324 | 1.024 | 0.805 | -1 | 1 | 27357.08 | 27253.22 | 1 | 0 | 0 | L0S0
185764 | 2026-12-02 03:26:00 | 27354.25 | 27360.00 | 27298.75 | 27312.00 | 2565 | -303 | 0 | 27387.29 | 48.696 | 46.765 | 59.326 | 1.041 | 0.821 | -1 | 1 | 27352.67 | 27252.93 | 1 | 0 | 0 | L0S0
185765 | 2026-12-02 03:42:41 | 27313.25 | 27358.75 | 27286.25 | 27287.00 | 2565 | 63 | 0 | 27385.14 | 50.397 | 47.022 | 59.342 | 1.072 | 0.849 | -1 | 1 | 27347.37 | 27250.08 | 1 | 0 | 0 | L0S0
185766 | 2026-12-02 04:00:32 | 27286.50 | 27316.75 | 27271.50 | 27300.75 | 2565 | 59 | 0 | 27382.71 | 50.029 | 47.004 | 59.325 | 1.064 | 0.843 | -1 | 1 | 27346.65 | 27249.65 | 1 | 0 | 0 | L0S0
185767 | 2026-12-02 04:15:00 | 27300.75 | 27337.50 | 27279.50 | 27320.75 | 2565 | 269 | 0 | 27380.85 | 50.598 | 47.114 | 59.323 | 1.074 | 0.853 | -1 | 1 | 27347.52 | 27249.68 | 1 | 0 | 0 | L0S0
185768 | 2026-12-02 04:34:04 | 27321.00 | 27344.00 | 27280.25 | 27296.25 | 2565 | -49 | 0 | 27378.93 | 51.538 | 47.281 | 59.329 | 1.090 | 0.869 | -1 | 1 | 27347.78 | 27250.07 | 1 | 0 | 0 | L0S0
185769 | 2026-12-02 04:59:43 | 27295.50 | 27297.50 | 27261.00 | 27277.75 | 2565 | -69 | 0 | 27376.40 | 50.464 | 47.173 | 59.300 | 1.070 | 0.851 | -1 | -1 | 27346.70 | 27255.20 | 1 | 0 | 0 | L0S1
185770 | 2026-12-02 05:21:09 | 27278.25 | 27288.00 | 27244.00 | 27246.50 | 2565 | -137 | 0 | 27373.52 | 50.002 | 47.141 | 59.281 | 1.061 | 0.843 | -1 | -1 | 27346.02 | 27256.63 | 1 | 0 | 0 | L0S1
185771 | 2026-12-02 05:42:10 | 27247.25 | 27298.75 | 27243.25 | 27290.00 | 2565 | 75 | 0 | 27371.20 | 50.395 | 47.225 | 59.276 | 1.067 | 0.850 | -1 | -1 | 27346.16 | 27258.49 | 1 | 0 | 0 | L0S1
185772 | 2026-12-02 06:04:08 | 27290.00 | 27304.25 | 27263.50 | 27293.25 | 2565 | 29 | 0 | 27369.23 | 49.706 | 47.160 | 59.253 | 1.054 | 0.839 | -1 | -1 | 27337.88 | 27257.77 | 1 | 0 | 0 | L0S1
185773 | 2026-12-02 06:25:17 | 27293.75 | 27323.00 | 27278.25 | 27323.00 | 2565 | 129 | 0 | 27367.82 | 49.352 | 47.136 | 59.235 | 1.047 | 0.833 | -1 | -1 | 27326.59 | 27262.86 | 1 | 0 | 0 | L0S1
185774 | 2026-12-02 06:48:36 | 27323.25 | 27356.25 | 27308.00 | 27354.00 | 2565 | 433 | 0 | 27367.19 | 49.273 | 47.147 | 59.221 | 1.045 | 0.832 | -1 | 1 | 27340.14 | 27257.71 | 1 | 0 | 0 | L0S0
185775 | 2026-12-02 06:57:16 | 27354.00 | 27384.75 | 27352.75 | 27376.75 | 2565 | 353 | 0 | 27367.28 | 48.039 | 46.995 | 59.187 | 1.022 | 0.812 | -1 | 1 | 27361.27 | 27254.53 | 1 | 0 | 0 | L0S0
185776 | 2026-12-02 07:14:08 | 27376.50 | 27380.75 | 27336.50 | 27369.00 | 2565 | -7 | 0 | 27367.17 | 47.769 | 46.968 | 59.169 | 1.017 | 0.807 | -1 | 1 | 27374.49 | 27254.96 | 1 | 0 | 0 | L0S0
185777 | 2026-12-02 07:23:05 | 27370.25 | 27442.50 | 27366.50 | 27428.00 | 2565 | 469 | 0 | 27368.12 | 49.785 | 47.258 | 59.190 | 1.053 | 0.841 | 1 | 1 | 27404.14 | 27246.76 | 1 | 0 | 0 | L1S0
185778 | 2026-12-02 07:33:41 | 27428.00 | 27431.25 | 27390.00 | 27430.75 | 2565 | -85 | 0 | 27369.13 | 49.175 | 47.198 | 59.167 | 1.042 | 0.831 | 1 | 1 | 27428.83 | 27248.97 | 1 | 0 | 0 | L1S0
185779 | 2026-12-02 07:53:23 | 27429.75 | 27438.75 | 27414.75 | 27429.75 | 2565 | -9 | 0 | 27370.31 | 47.377 | 46.966 | 59.123 | 1.009 | 0.801 | 1 | 1 | 27446.75 | 27261.45 | 1 | 0 | 0 | L1S0
185780 | 2026-12-02 08:04:47 | 27429.75 | 27434.50 | 27371.00 | 27371.00 | 2565 | -163 | 0 | 27370.74 | 48.529 | 47.132 | 59.129 | 1.030 | 0.821 | 1 | 1 | 27442.01 | 27291.09 | 1 | 0 | 0 | L1S0
185781 | 2026-12-02 08:15:30 | 27371.25 | 27405.75 | 27364.75 | 27405.50 | 2565 | -23 | 0 | 27371.16 | 47.991 | 47.070 | 59.106 | 1.020 | 0.812 | 1 | 1 | 27444.56 | 27311.64 | 1 | 0 | 0 | L1S0
185782 | 2026-12-02 08:24:27 | 27406.25 | 27461.75 | 27401.00 | 27454.00 | 2565 | 283 | 0 | 27372.44 | 48.902 | 47.207 | 59.108 | 1.036 | 0.827 | 1 | 1 | 27453.44 | 27334.91 | 1 | 0 | 0 | L1S0
185783 | 2026-12-02 08:29:59 | 27454.25 | 27467.25 | 27448.75 | 27463.25 | 1584 | -16 | 1 | 27373.46 | 46.731 | 46.920 | 59.057 | 0.996 | 0.791 | 1 | 1 | 27463.00 | 27353.40 | 1 | 0 | 0 | L1S0
185784 | 2026-12-02 08:32:16 | 27462.50 | 27482.25 | 27452.25 | 27482.25 | 866 | 124 | 0 | 27374.08 | 45.536 | 46.751 | 59.021 | 0.974 | 0.772 | 1 | 1 | 27477.65 | 27364.40 | 1 | 1 | 1 | L1S0
185785 | 2026-12-02 08:33:36 | 27482.25 | 27495.00 | 27479.00 | 27495.00 | 866 | 100 | 0 | 27374.81 | 43.426 | 46.443 | 58.967 | 0.935 | 0.736 | 1 | 1 | 27493.53 | 27372.17 | 1 | 0 | 0 | L1S0
185786 | 2026-12-02 08:35:39 | 27495.00 | 27507.75 | 27485.25 | 27489.25 | 866 | -142 | 0 | 27375.55 | 41.931 | 46.204 | 58.922 | 0.908 | 0.712 | 1 | 1 | 27501.04 | 27388.71 | 1 | 0 | 0 | L1S0
185787 | 2026-12-02 08:38:04 | 27489.25 | 27495.75 | 27481.50 | 27487.50 | 866 | -38 | 0 | 27376.25 | 39.954 | 45.884 | 58.866 | 0.871 | 0.679 | 1 | 1 | 27509.30 | 27392.35 | 1 | 0 | 0 | L1S0
185788 | 2026-12-02 08:41:00 | 27487.50 | 27497.25 | 27479.50 | 27492.00 | 866 | 76 | 0 | 27376.94 | 38.368 | 45.603 | 58.814 | 0.841 | 0.652 | 1 | 1 | 27517.17 | 27396.73 | 1 | 0 | 0 | L1S0
185789 | 2026-12-02 08:44:39 | 27492.00 | 27509.75 | 27484.00 | 27509.50 | 866 | 98 | 0 | 27377.70 | 37.467 | 45.404 | 58.773 | 0.825 | 0.637 | 1 | 1 | 27527.68 | 27402.17 | 1 | 0 | 0 | L1S0
185790 | 2026-12-02 08:47:59 | 27509.00 | 27509.50 | 27482.00 | 27483.50 | 866 | -102 | 0 | 27378.39 | 36.755 | 45.225 | 58.734 | 0.813 | 0.626 | 1 | 1 | 27517.96 | 27434.39 | 1 | 0 | 0 | L1S0
185791 | 2026-12-02 08:50:11 | 27484.00 | 27486.50 | 27456.25 | 27459.25 | 866 | -118 | 0 | 27378.93 | 36.290 | 45.076 | 58.698 | 0.805 | 0.618 | 1 | 1 | 27506.48 | 27456.62 | 1 | 0 | 0 | L1S0
185792 | 2026-12-02 08:54:07 | 27458.75 | 27482.00 | 27453.50 | 27478.50 | 866 | 180 | 0 | 27379.49 | 35.734 | 44.910 | 58.661 | 0.796 | 0.609 | 1 | -1 | 27504.96 | 27463.04 | 1 | 0 | 0 | L0S0
185793 | 2026-12-02 08:58:38 | 27478.75 | 27488.25 | 27470.25 | 27476.25 | 866 | -16 | 0 | 27380.08 | 34.467 | 44.641 | 58.610 | 0.772 | 0.588 | 1 | -1 | 27504.06 | 27466.54 | 1 | 0 | 0 | L0S0
185794 | 2026-12-02 09:01:53 | 27476.00 | 27493.25 | 27471.25 | 27483.75 | 866 | -38 | 0 | 27380.68 | 33.577 | 44.414 | 58.564 | 0.756 | 0.573 | 1 | -1 | 27504.17 | 27466.73 | 1 | 0 | 0 | L0S0
185795 | 2026-12-02 09:04:38 | 27481.50 | 27491.75 | 27460.75 | 27465.50 | 866 | -86 | 0 | 27381.23 | 33.393 | 44.280 | 58.530 | 0.754 | 0.571 | 1 | -1 | 27502.50 | 27462.50 | 1 | 0 | 0 | L0S0
185796 | 2026-12-02 09:07:33 | 27464.00 | 27467.50 | 27447.25 | 27448.00 | 866 | -98 | 0 | 27381.65 | 32.454 | 44.040 | 58.482 | 0.737 | 0.555 | 1 | -1 | 27503.26 | 27453.49 | 1 | 0 | 0 | L0S0
185797 | 2026-12-02 09:11:15 | 27446.75 | 27450.25 | 27428.00 | 27431.00 | 866 | -140 | 0 | 27381.97 | 31.725 | 43.822 | 58.436 | 0.724 | 0.543 | 1 | -1 | 27504.87 | 27440.58 | 1 | 0 | 0 | L0S0
185798 | 2026-12-02 09:14:34 | 27431.25 | 27435.25 | 27423.25 | 27430.00 | 866 | 44 | 0 | 27382.25 | 30.316 | 43.504 | 58.378 | 0.697 | 0.519 | 1 | -1 | 27502.22 | 27430.83 | 1 | -1 | -1 | L0S0
185799 | 2026-12-02 09:18:45 | 27429.50 | 27441.75 | 27422.75 | 27426.50 | 866 | -4 | 0 | 27382.53 | 29.508 | 43.259 | 58.329 | 0.682 | 0.506 | 1 | -1 | 27490.85 | 27425.60 | 1 | 0 | 0 | L0S0
185800 | 2026-12-02 09:22:04 | 27426.00 | 27430.50 | 27415.75 | 27429.25 | 866 | 66 | 0 | 27382.77 | 28.454 | 42.974 | 58.275 | 0.662 | 0.488 | 1 | -1 | 27485.10 | 27420.50 | 1 | 0 | 0 | L0S0
185801 | 2026-12-02 09:24:10 | 27428.50 | 27431.75 | 27406.25 | 27411.75 | 866 | -150 | 0 | 27382.96 | 28.243 | 42.799 | 58.234 | 0.660 | 0.485 | 1 | -1 | 27484.96 | 27411.14 | 1 | 0 | 0 | L0S0
185802 | 2026-12-02 09:25:27 | 27411.50 | 27415.50 | 27403.50 | 27404.25 | 866 | 2 | 0 | 27383.10 | 27.082 | 42.491 | 58.176 | 0.637 | 0.466 | 1 | -1 | 27478.85 | 27402.40 | 1 | 0 | 0 | L0S0
185803 | 2026-12-02 09:26:44 | 27404.50 | 27407.00 | 27397.25 | 27397.75 | 866 | -42 | 0 | 27383.20 | 25.844 | 42.164 | 58.115 | 0.613 | 0.445 | 1 | -1 | 27470.86 | 27394.69 | 1 | 0 | 0 | L0S0
185804 | 2026-12-02 09:27:44 | 27398.25 | 27400.25 | 27382.25 | 27397.50 | 866 | 12 | 0 | 27383.26 | 25.284 | 41.922 | 58.065 | 0.603 | 0.435 | 1 | -1 | 27455.43 | 27392.87 | 1 | 0 | 0 | L0S0
185805 | 2026-12-02 09:28:19 | 27397.25 | 27410.75 | 27376.50 | 27383.25 | 866 | 8 | 0 | 27383.30 | 25.925 | 41.845 | 58.036 | 0.620 | 0.447 | -1 | -1 | 27444.52 | 27387.33 | 1 | 0 | 0 | L0S1
185806 | 2026-12-02 09:29:23 | 27382.75 | 27388.75 | 27372.00 | 27377.00 | 866 | 0 | 0 | 27383.28 | 25.269 | 41.594 | 57.984 | 0.608 | 0.436 | -1 | -1 | 27437.35 | 27380.30 | 1 | 0 | 0 | L0S1
185807 | 2026-12-02 09:29:59 | 27377.25 | 27386.75 | 27372.25 | 27382.50 | 803 | -65 | 1 | 27383.26 | 24.500 | 41.323 | 57.930 | 0.593 | 0.423 | -1 | -1 | 27432.37 | 27375.58 | 1 | 0 | 0 | L0S1
185808 | 2026-12-02 09:32:27 | 27382.00 | 27458.00 | 27378.75 | 27436.75 | 11428 | 764 | 0 | 27386.06 | 28.411 | 41.703 | 57.956 | 0.681 | 0.490 | -1 | 1 | 27434.56 | 27374.74 | 1 | 0 | 0 | L0S0
185809 | 2026-12-02 09:35:37 | 27437.00 | 27459.00 | 27337.25 | 27353.25 | 11428 | -450 | 0 | 27385.87 | 35.078 | 42.503 | 58.036 | 0.825 | 0.604 | -1 | -1 | 27432.83 | 27361.82 | 1 | 0 | 0 | L0S1
185810 | 2026-12-02 09:38:45 | 27352.50 | 27374.25 | 27315.75 | 27340.25 | 11428 | -120 | 0 | 27383.34 | 36.751 | 42.663 | 58.037 | 0.861 | 0.633 | -1 | -1 | 27428.25 | 27348.60 | 1 | 0 | 0 | L0S1
185811 | 2026-12-02 09:41:48 | 27340.25 | 27353.75 | 27290.50 | 27321.75 | 11428 | 80 | 0 | 27379.88 | 38.644 | 42.869 | 58.043 | 0.901 | 0.666 | -1 | -1 | 27427.19 | 27331.66 | 1 | -1 | -1 | L0S1
185812 | 2026-12-02 09:45:28 | 27321.75 | 27371.50 | 27304.75 | 27361.50 | 11428 | 400 | 0 | 27378.07 | 40.651 | 43.108 | 58.054 | 0.943 | 0.700 | -1 | -1 | 27421.78 | 27328.52 | 1 | 0 | 0 | L0S1
185813 | 2026-12-02 09:49:13 | 27362.00 | 27492.25 | 27345.25 | 27483.75 | 11428 | 1134 | 0 | 27381.23 | 48.248 | 44.147 | 58.165 | 1.093 | 0.829 | 1 | 1 | 27451.18 | 27316.32 | 1 | 0 | 0 | L1S0
185814 | 2026-12-02 09:52:32 | 27484.25 | 27544.25 | 27480.50 | 27521.50 | 11428 | 330 | 0 | 27387.69 | 49.355 | 44.343 | 58.172 | 1.113 | 0.848 | 1 | 1 | 27487.95 | 27304.35 | 1 | 0 | 0 | L1S0
185815 | 2026-12-02 09:56:58 | 27520.75 | 27553.00 | 27498.50 | 27534.50 | 11428 | 24 | 0 | 27394.17 | 49.722 | 44.444 | 58.167 | 1.119 | 0.855 | 1 | 1 | 27521.65 | 27300.90 | 1 | 1 | 1 | L1S0
```

