# KO_PACK_NMU13x1: NMU13 (= EX-LON2 T2 time cell NT8): NY AM Bollinger-regression-channel BREAK (stderr native) on 13-minute time bars (time_m_13), filters B_psar & B_ma_kama + vwap + vr800_1.3, bracket e_t120_s60_T0_cd5 (target 120 / stop 60 points, 12:00 ET flat), no L2, 1 lot, not counted by chop (a) - build pack (EX-GATE 22:22Z; research only; exact engine)

## VERIFICATION (answer first)
VERIFIED: 512 of 512 stored NMU13 events reproduced exactly (stored-only 0, rebuilt-only 0; 368 of 368 before 2025-11, Nov 5-13 1 of 1) on time_m_13 bars rebuilt from the tape chain (time bars are scale-free, so no corrected-scale rebuild is involved). The definition comes from EX-LON2's T2 time table (NT8). Forward events 11-16..12-02: 8.

## FACTS, BRACKET, KEY, LAYERS
- Cell NMU13 = NT8 (NYAM_GATE_V3_T2_time.csv: row time_m_13, base LAD_bands_regchan_break_stderr_native_87533_both_WITH, variant B_psar&B_ma_kama+vwap+vr800_1.3, cell e_t120_s60_T0_cd5; tier A / AB / FULL1 pass); stored events HF_NMU13.parquet 512 events 2023-04-28..2026-11-13, stop 60 / target 120, 1 lot, NY AM entries 09:43-11:53 ET. No L2.
- Bars: time_m_13 = 13-minute time bars (session-first-trade anchored; scale-free).
- Exact set TL3_EXF_R712_NY_12_TG (EX-FIT, v108 NY AM + NMU13 as MF60, 1 lot, not counted), forward TL3_FW2_R712_NY_12_TG.
- Entry: market at the signal-bar close + 1 s, target 120, stop 60 points, flat 12:00 ET, cooldown 5; no key.
- Layers: as NMU10 (stack cap lots-scaled, sizer inert at 1 lot, outside governor / chop lists).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_13`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 1 eligible NY AM signals listed (the date has 18 base signals in all sessions; the other 17 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_psar (value) | B_ma_kama (value) | ALL | TAKEN
2026-10-30 11:27:00 | 99324 | E | -1 | -1 | PASS c28705.00<vw28822.17 | BLOCK vr1.369 | PASS state-1 | PASS state-1 | BLOCK | -
```
##### trading date 20261106: 2 eligible NY AM signals listed (the date has 22 base signals in all sessions; the other 20 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_psar (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-06 09:43:00 | 99453 | E | +1 | +1 | PASS c27236.25>vw27030.47 | BLOCK vr1.618 | BLOCK state-1 | PASS state+1 | BLOCK | -
2026-11-06 10:35:00 | 99457 | E | -1 | -1 | PASS c27084.50<vw27097.93 | BLOCK vr1.999 | BLOCK state+1 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 3 eligible NY AM signals listed (the date has 25 base signals in all sessions; the other 22 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_psar (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-09 09:43:00 | 99561 | E | +1 | +1 | PASS c27591.00>vw27205.87 | BLOCK vr1.325 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-09 11:01:00 | 99567 | E | +1 | +1 | PASS c27965.75>vw27420.31 | BLOCK vr1.471 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-09 11:40:00 | 99570 | E | -1 | -1 | BLOCK c27858.50<vw27479.24 | BLOCK vr1.416 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 3 eligible NY AM signals listed (the date has 28 base signals in all sessions; the other 25 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_psar (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-10 09:43:00 | 99669 | E | +1 | +1 | BLOCK c27768.25>vw27862.27 | BLOCK vr1.399 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-10 10:48:00 | 99674 | E | -1 | -1 | PASS c27773.00<vw27892.19 | BLOCK vr1.723 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-10 11:40:00 | 99678 | E | -1 | -1 | PASS c27709.00<vw27873.02 | BLOCK vr1.695 | PASS state-1 | PASS state-1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXF_R712_NY_12_TG (Oct) / TL3_FW2_R712_NY_12_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $

```
### FORWARD 11-16..12-02: 8 trades, net -8624 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-16 09:43:02 | -1 | 1 | 27640.00 | 09:43:56 | 27697.75 | Stop | -1155
2026-11-17 10:22:02 | -1 | 1 | 27151.50 | 10:23:56 | 27208.75 | Stop | -1145
2026-11-18 09:43:02 | -1 | 1 | 27049.50 | 09:53:19 | 27107.50 | Stop | -1160
2026-11-26 09:56:02 | +1 | 1 | 26285.75 | 12:00:01 | 26264.00 | UWTime | -435
2026-11-27 11:53:02 | +1 | 1 | 26662.25 | 12:00:01 | 26604.75 | UWTime | -1150
2026-11-30 11:14:02 | +1 | 1 | 27085.75 | 11:27:55 | 27028.50 | Stop | -1145
2026-12-01 09:56:02 | +1 | 1 | 27390.50 | 10:02:08 | 27330.75 | Stop | -1195
2026-12-02 10:35:02 | -1 | 1 | 27322.25 | 10:58:05 | 27382.25 | Stop | -1200
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_13, 100029 bars, row first bar 2023-04-02 18:13:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_bands_regchan_break_stderr_native_87533_both_WITH; filter set B_psar&B_ma_kama+vwap+vr800_1.3; mask 1114625)
- last PASS signal bar of this run = 99993 (2026-11-13 09:43:00 ET); base signals in eligible Asia bars 2316, pass 670 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMU13: row time_m_13, trigger trig_bands_regchan / break_stderr_native / {"clk": 20, "k": 1.5}, filter set B_psar&B_ma_kama+vwap+vr800_1.3
#### BAR ROW time_m_13 (session-first-trade anchored buckets; th_bars/build_month.py time_bars, verbatim)
```
# th_bars/build_month.py time_bars (verbatim)
def time_bars(ts,px,sz,side,iid,key,P):
    n=len(ts); newseg=np.r_[True,(key[1:]!=key[:-1])|(iid[1:]!=iid[:-1])]
    segid=np.cumsum(newseg)-1; first=ts[np.flatnonzero(newseg)]; st=first[segid]
    bk=(ts-st)//int(P*1e9)
    chg=np.r_[True,(segid[1:]!=segid[:-1])|(bk[1:]!=bk[:-1])]; s=np.flatnonzero(chg); e=np.r_[s[1:],n]-1
    o=px[s];c=px[e];h=np.maximum.reduceat(px,s);l=np.minimum.reduceat(px,s);vol=np.add.reduceat(sz.astype(np.int64),s);cnt=e-s+1
    dl=np.add.reduceat((side*sz).astype(np.int64),s)
    bidx=np.zeros(len(s),np.int64); sg=segid[s]
    ch2=np.r_[True,sg[1:]!=sg[:-1]]; idx=np.arange(len(s)); bidx=idx-np.maximum.accumulate(np.where(ch2,idx,0))
    endb=st[s]+(bk[s]+1)*int(P*1e9); lastinseg=np.r_[sg[1:]!=sg[:-1],True]
    part=(lastinseg&(ts[e]<endb-0)).astype(np.int64)  # last bucket of a session is truncated by the session end
    known=np.where(part==1,ts[e],endb)
    out=np.zeros((len(s),NC),np.int64)
    out[:,0]=key[s];out[:,1]=bidx;out[:,2]=o;out[:,3]=h;out[:,4]=l;out[:,5]=c;out[:,6]=vol;out[:,7]=cnt;out[:,8]=dl;out[:,9]=ts[s];out[:,10]=ts[e];out[:,11]=known;out[:,12]=iid[s];out[:,13]=part
    return out
```
- time_m_13 = 13-minute buckets anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/period)), a bar exists only if it has a print, known at the bucket end, last truncated bucket of a session = part 1 (never a signal bar).
#### Trigger: trig_bands_regchan variant break_stderr_native {"clk": 20, "k": 1.5} (WITH); module source verbatim:
```
# trig_bands_regchan.py, bandlib_wgrida, ind helpers (verbatim)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'regchan'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break_linreg', n=30, k=2.0)
# *_linreg : rolling OLS endpoint +/- k*residual stdev (ind.linreg).  *_stderr : Standard Error Bands (Kaeppel): SMA(3) of the OLS endpoint +/- k*SEE, SEE = sqrt(SSE/(n-2)).
_pl = [dict(n=n, k=k) for n in (10, 20, 40) for k in (1.5, 2.0, 2.5)]
_nt = [dict(clk=c, k=k) for c in (5, 10, 20) for k in (1.5, 2.0, 2.5)]
GRID = {'break_linreg': _pl, 'fade_linreg': _pl, 'break_stderr': _pl, 'fade_stderr': _pl,
        'break_linreg_native': _nt, 'fade_linreg_native': _nt, 'break_stderr_native': _nt, 'fade_stderr_native': _nt}
GRID_AXES = ('n|clk', 'k')   # native: window chosen in clock minutes; on price-built bars residual stdev is floored at 0.5 brick
def _bands(b, bars, p, kind, sub, native):
    c = b['c']
    if native:
        L = max(B.clk_to_len(p['clk'], B.spb_ref(b, bars)), 4)
    else: L = max(p['n'], 4)
    sl, end, sd = ind.linreg(c, L)
    if native and B.fam(bars) == 'price':
        size = bars.attrs.get('size', None) or 1.0; sd = np.maximum(sd, 0.5 * float(size))
    if sub == 'stderr':
        see = sd * np.sqrt(L / (L - 2.0)); m = ind.sma(end, 3); return m + p['k'] * see, m - p['k'] * see
    return end + p['k'] * sd, end - p['k'] * sd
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
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"clk": 20, "k": 1.5}; events from bandlib.events kind 'break' (N 2 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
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
# trig_trend_ma_kama.py (verbatim)
"""trend flips of KAMA: price-vs-MA and fast/slow cross, with optional hysteresis band (vol units). W-GRIDA.
variants: price / cross (plain, ATR(14) unit) and price_native / cross_native (see trend_common docstring).
dict keys: len (=MA length / fast length), width (price*: hysteresis band in vol units; cross: slow/fast ratio; cross_native: hysteresis band in vol units, ratio fixed 3)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "ma_kama"
DEFAULTS = dict(variant="price", len=20, width=0.0)
GRID = {
 "price": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.0, 0.25, 0.5)],
 "cross": [dict(len=n, width=r, hyst=0.0) for n in (5, 10, 15, 25) for r in (2, 3, 4)],
 "price_native": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.25, 0.5, 1.0)],
 "cross_native": [dict(len=n, width=w, ratio=3) for n in (5, 10, 15, 25) for w in (0.25, 0.5, 1.0)],
}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); c = b["c"]
    if base == "price":
        m = tc.ma("kama", c, tc.leff(bars, b, params["len"], v)); w = float(params["width"])
        a = tc.vol(bars, b, v, 14) * w if w > 0 else 0.0
        return tc.hold(c > m + a, c < m - a)
    nf = tc.leff(bars, b, params["len"], v); r = params["ratio"] if v == "cross_native" else params["width"]
    f = tc.ma("kama", c, nf); s = tc.ma("kama", c, min(int(round(nf * r)), 300)); h = float(params["width"]) if v == "cross_native" else 0.0
    a = tc.vol(bars, b, v, 14) * h if h > 0 else 0.0
    return tc.hold(f > s + a, f < s - a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# trend_common.hold (verbatim)
@nb.njit(cache=True)
def hold(up, dn):
    o = np.zeros(len(up), np.int8); s = 0
    for i in range(len(up)):
        if up[i]: s = 1
        elif dn[i]: s = -1
        o[i] = s
    return o
# trend_common.leff (verbatim)
def leff(bars, b, n, variant):
    """effective lookback in bars"""
    n = float(n)
    if eff_native(bars, variant) and fam(bars) == 'activity': n = n * 60.0 / ref_spb(b)
    return int(min(max(round(n), 2), 300))
# trend_common.ma (verbatim)
def ma(kind, x, n):
    if kind == 'sma': return ind.sma(x, n)
    if kind == 'ema': return ind.ema(x, n)
    if kind == 'hma': return ind.hma(x, n)
    if kind == 't3': return ind.t3(x, n)
    if kind == 'kama': return ind.kama(x, n)
    raise ValueError(kind)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:13:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 9, 16, 20. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_psar | state_ma_kama | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
99934 | 2026-11-12 21:02:00 | 28555.75 | 28582.25 | 28552.75 | 28577.75 | 1446 | 118 | 0 | 28524.15 | 59.303 | 63.959 | 62.561 | 0.927 | 0.948 | -1 | 1 | 28583.52 | 28543.88 | 1 | 0 | 0 | L0S0
99935 | 2026-11-12 21:15:00 | 28579.00 | 28582.00 | 28528.75 | 28530.75 | 2219 | -327 | 0 | 28525.54 | 58.871 | 63.852 | 62.550 | 0.922 | 0.941 | -1 | 1 | 28597.89 | 28526.02 | 1 | 0 | 0 | L0S0
99936 | 2026-11-12 21:28:00 | 28529.25 | 28529.25 | 28484.25 | 28507.25 | 2152 | -86 | 0 | 28524.51 | 57.987 | 63.679 | 62.530 | 0.911 | 0.927 | -1 | 1 | 28576.46 | 28511.79 | 1 | -1 | -1 | L0S0
99937 | 2026-11-12 21:41:00 | 28507.50 | 28548.00 | 28507.50 | 28530.75 | 1542 | 98 | 0 | 28524.67 | 56.756 | 63.449 | 62.502 | 0.895 | 0.908 | -1 | 1 | 28562.80 | 28487.20 | 1 | 0 | 0 | L0S0
99938 | 2026-11-12 21:54:00 | 28529.25 | 28529.50 | 28460.75 | 28468.00 | 1728 | -234 | 0 | 28523.09 | 57.702 | 63.515 | 62.512 | 0.908 | 0.923 | -1 | 1 | 28541.28 | 28465.60 | 1 | 0 | 0 | L0S0
99939 | 2026-11-12 22:07:00 | 28464.25 | 28510.75 | 28464.25 | 28500.25 | 1258 | 142 | 0 | 28522.18 | 56.902 | 63.345 | 62.492 | 0.898 | 0.911 | -1 | 1 | 28538.38 | 28451.90 | 1 | 0 | 0 | L0S0
99940 | 2026-11-12 22:20:00 | 28498.25 | 28500.75 | 28432.25 | 28448.75 | 2016 | -142 | 0 | 28519.44 | 57.730 | 63.396 | 62.499 | 0.911 | 0.924 | -1 | -1 | 28518.93 | 28433.30 | 1 | 0 | 0 | L0S1
99941 | 2026-11-12 22:33:00 | 28449.50 | 28455.25 | 28396.00 | 28396.00 | 2022 | -338 | 0 | 28515.02 | 57.839 | 63.355 | 62.495 | 0.913 | 0.925 | -1 | -1 | 28501.47 | 28403.19 | 1 | -1 | -1 | L0S1
99942 | 2026-11-12 22:46:00 | 28395.50 | 28417.00 | 28384.25 | 28412.50 | 2148 | 176 | 0 | 28510.23 | 56.047 | 63.049 | 62.458 | 0.889 | 0.897 | -1 | -1 | 28459.74 | 28380.24 | 1 | 0 | 0 | L0S1
99943 | 2026-11-12 22:59:00 | 28414.00 | 28418.00 | 28350.25 | 28360.00 | 1965 | -291 | 0 | 28505.12 | 56.883 | 63.096 | 62.465 | 0.902 | 0.911 | -1 | -1 | 28423.44 | 28357.86 | 1 | 0 | 0 | L0S1
99944 | 2026-11-12 23:12:00 | 28360.00 | 28373.00 | 28315.25 | 28343.75 | 2897 | -97 | 0 | 28496.54 | 56.945 | 63.042 | 62.459 | 0.903 | 0.912 | -1 | -1 | 28398.91 | 28338.09 | 1 | 0 | 0 | L0S1
99945 | 2026-11-12 23:25:00 | 28343.75 | 28379.00 | 28336.25 | 28355.25 | 1770 | 64 | 0 | 28492.14 | 55.931 | 62.839 | 62.434 | 0.890 | 0.896 | -1 | -1 | 28385.07 | 28317.07 | 1 | 0 | 0 | L0S1
99946 | 2026-11-12 23:38:00 | 28355.00 | 28387.00 | 28349.50 | 28376.25 | 1361 | 15 | 0 | 28489.27 | 54.614 | 62.586 | 62.403 | 0.873 | 0.875 | -1 | -1 | 28371.62 | 28331.18 | 1 | 1 | 1 | L0S1
99947 | 2026-11-12 23:51:00 | 28375.00 | 28384.00 | 28349.50 | 28376.75 | 1312 | 34 | 0 | 28486.62 | 53.177 | 62.305 | 62.368 | 0.853 | 0.853 | -1 | -1 | 28372.04 | 28353.64 | 1 | 0 | 0 | L0S1
99948 | 2026-11-13 00:04:00 | 28378.00 | 28399.50 | 28349.00 | 28357.25 | 1868 | 18 | 0 | 28482.99 | 52.986 | 62.187 | 62.353 | 0.852 | 0.850 | -1 | -1 | 28393.55 | 28350.59 | 1 | 0 | 0 | L0S1
99949 | 2026-11-13 00:17:00 | 28357.75 | 28383.25 | 28352.75 | 28364.25 | 954 | 34 | 0 | 28481.19 | 51.380 | 61.870 | 62.313 | 0.830 | 0.825 | -1 | -1 | 28381.10 | 28358.00 | 1 | 0 | 0 | L0S1
99950 | 2026-11-13 00:30:00 | 28365.00 | 28370.25 | 28333.50 | 28337.25 | 1859 | -445 | 0 | 28477.26 | 50.335 | 61.619 | 62.281 | 0.817 | 0.808 | -1 | -1 | 28371.49 | 28341.71 | 1 | -1 | -1 | L0S1
99951 | 2026-11-13 00:43:00 | 28337.25 | 28344.00 | 28314.00 | 28322.00 | 2137 | -225 | 0 | 28472.36 | 48.883 | 61.303 | 62.241 | 0.797 | 0.785 | -1 | -1 | 28358.61 | 28326.54 | 1 | 0 | 0 | L0S1
99952 | 2026-11-13 00:56:00 | 28322.50 | 28339.25 | 28265.00 | 28265.50 | 2617 | -617 | 0 | 28465.37 | 50.694 | 61.432 | 62.256 | 0.825 | 0.814 | -1 | -1 | 28334.39 | 28294.25 | 1 | 0 | 0 | L0S1
99953 | 2026-11-13 01:09:00 | 28266.25 | 28294.75 | 28257.50 | 28267.00 | 2884 | -184 | 0 | 28457.58 | 49.734 | 61.190 | 62.225 | 0.813 | 0.799 | -1 | -1 | 28311.38 | 28261.06 | 1 | 0 | 0 | L0S1
99954 | 2026-11-13 01:22:00 | 28267.75 | 28309.25 | 28257.25 | 28301.00 | 2689 | -33 | 0 | 28451.45 | 49.896 | 61.099 | 62.212 | 0.817 | 0.802 | -1 | -1 | 28319.38 | 28222.63 | 1 | 0 | 0 | L0S1
99955 | 2026-11-13 01:35:00 | 28300.25 | 28323.75 | 28282.25 | 28306.75 | 2672 | 100 | 0 | 28446.31 | 49.296 | 60.903 | 62.186 | 0.809 | 0.793 | -1 | -1 | 28296.66 | 28267.49 | 1 | 1 | 1 | L0S1
99956 | 2026-11-13 01:48:00 | 28307.50 | 28317.00 | 28271.00 | 28280.25 | 1770 | -224 | 0 | 28442.76 | 49.061 | 60.754 | 62.166 | 0.808 | 0.789 | -1 | -1 | 28326.75 | 28262.55 | 1 | 0 | 0 | L0S1
99957 | 2026-11-13 01:59:59 | 28279.75 | 28352.50 | 28279.50 | 28348.75 | 1491 | 295 | 1 | 28440.60 | 50.771 | 60.876 | 62.180 | 0.834 | 0.817 | 1 | -1 | 28355.26 | 28265.41 | 1 | 0 | 0 | L0S0
99958 | 2026-11-13 02:13:00 | 28350.00 | 28373.00 | 28331.00 | 28368.50 | 2089 | 135 | 0 | 28438.48 | 50.144 | 60.687 | 62.154 | 0.826 | 0.807 | 1 | 1 | 28370.80 | 28286.80 | 1 | 0 | 0 | L0S0
99959 | 2026-11-13 02:26:00 | 28370.00 | 28392.50 | 28339.75 | 28347.25 | 2000 | -22 | 0 | 28436.61 | 50.330 | 60.608 | 62.143 | 0.830 | 0.810 | 1 | -1 | 28401.01 | 28305.74 | 1 | 0 | 0 | L0S0
99960 | 2026-11-13 02:39:00 | 28346.75 | 28363.75 | 28306.50 | 28316.00 | 1979 | -203 | 0 | 28434.12 | 50.825 | 60.574 | 62.136 | 0.839 | 0.818 | 1 | -1 | 28381.57 | 28325.51 | 1 | -1 | -1 | L0S0
99961 | 2026-11-13 02:52:00 | 28315.75 | 28345.75 | 28307.00 | 28342.00 | 1397 | 51 | 0 | 28432.48 | 49.962 | 60.356 | 62.107 | 0.828 | 0.804 | 1 | -1 | 28370.81 | 28311.40 | 1 | 0 | 0 | L0S0
99962 | 2026-11-13 03:05:00 | 28343.00 | 28365.75 | 28301.50 | 28317.00 | 1700 | 62 | 0 | 28430.48 | 50.983 | 60.395 | 62.110 | 0.844 | 0.821 | 1 | -1 | 28350.85 | 28299.07 | 1 | 0 | 0 | L0S0
99963 | 2026-11-13 03:18:00 | 28317.00 | 28343.00 | 28309.50 | 28314.50 | 1326 | -34 | 0 | 28428.90 | 49.734 | 60.126 | 62.074 | 0.827 | 0.801 | 1 | -1 | 28344.95 | 28298.80 | 1 | 0 | 0 | L0S0
99964 | 2026-11-13 03:31:00 | 28314.00 | 28320.75 | 28260.25 | 28284.25 | 2369 | -293 | 0 | 28425.30 | 50.503 | 60.130 | 62.072 | 0.840 | 0.814 | -1 | -1 | 28321.20 | 28296.72 | 1 | -1 | -1 | L0S1
99965 | 2026-11-13 03:44:00 | 28280.25 | 28297.00 | 28251.50 | 28277.00 | 1752 | -30 | 0 | 28422.52 | 50.146 | 59.984 | 62.051 | 0.836 | 0.808 | -1 | -1 | 28306.19 | 28281.59 | 1 | 0 | 0 | L0S1
99966 | 2026-11-13 03:57:00 | 28275.50 | 28294.00 | 28246.75 | 28261.25 | 1761 | 15 | 0 | 28419.68 | 49.939 | 59.856 | 62.033 | 0.834 | 0.805 | -1 | -1 | 28285.03 | 28263.59 | 1 | 0 | 0 | L0S1
99967 | 2026-11-13 04:10:00 | 28259.00 | 28324.50 | 28243.25 | 28304.75 | 2716 | 116 | 0 | 28416.14 | 52.175 | 60.070 | 62.057 | 0.869 | 0.841 | -1 | -1 | 28305.85 | 28243.16 | 1 | 0 | 0 | L0S1
99968 | 2026-11-13 04:23:00 | 28303.50 | 28354.50 | 28297.00 | 28305.75 | 1874 | 50 | 0 | 28414.33 | 52.556 | 60.044 | 62.051 | 0.875 | 0.847 | -1 | -1 | 28310.56 | 28259.13 | 1 | 0 | 0 | L0S1
99969 | 2026-11-13 04:36:00 | 28305.50 | 28345.00 | 28301.75 | 28345.00 | 1507 | -85 | 0 | 28413.10 | 51.891 | 59.876 | 62.028 | 0.867 | 0.837 | -1 | 1 | 28331.73 | 28293.17 | 1 | 1 | 1 | L0S0
99970 | 2026-11-13 04:49:00 | 28345.00 | 28360.00 | 28325.25 | 28325.25 | 1915 | 147 | 0 | 28411.70 | 50.667 | 59.625 | 61.994 | 0.850 | 0.817 | 1 | -1 | 28353.55 | 28302.44 | 1 | 0 | 0 | L0S0
99971 | 2026-11-13 05:02:00 | 28326.00 | 28347.50 | 28312.75 | 28346.25 | 1455 | 87 | 0 | 28410.65 | 49.530 | 59.376 | 61.960 | 0.834 | 0.799 | 1 | 1 | 28366.61 | 28315.49 | 1 | 0 | 0 | L0S0
99972 | 2026-11-13 05:15:00 | 28346.75 | 28370.00 | 28345.50 | 28363.75 | 2083 | -101 | 0 | 28409.66 | 47.742 | 59.028 | 61.913 | 0.809 | 0.771 | 1 | 1 | 28368.29 | 28323.56 | 1 | 0 | 0 | L0S0
99973 | 2026-11-13 05:28:00 | 28363.75 | 28381.50 | 28356.75 | 28362.75 | 1910 | -134 | 0 | 28408.92 | 46.100 | 58.685 | 61.866 | 0.786 | 0.745 | 1 | 1 | 28369.36 | 28344.96 | 1 | 0 | 0 | L0S0
99974 | 2026-11-13 05:41:00 | 28362.25 | 28375.75 | 28334.75 | 28365.50 | 1847 | 49 | 0 | 28408.09 | 45.735 | 58.508 | 61.840 | 0.782 | 0.740 | 1 | 1 | 28374.01 | 28355.14 | 1 | 0 | 0 | L0S0
99975 | 2026-11-13 05:54:00 | 28364.50 | 28389.00 | 28361.75 | 28376.75 | 1458 | 36 | 0 | 28407.67 | 44.415 | 58.195 | 61.797 | 0.763 | 0.719 | 1 | 1 | 28376.77 | 28363.58 | 1 | 0 | 0 | L0S0
99976 | 2026-11-13 06:07:00 | 28378.00 | 28416.75 | 28377.50 | 28414.00 | 1589 | 185 | 0 | 28407.60 | 44.100 | 58.014 | 61.770 | 0.760 | 0.714 | 1 | 1 | 28400.77 | 28363.25 | 1 | 1 | 1 | L1S0
99977 | 2026-11-13 06:20:00 | 28414.00 | 28439.00 | 28396.75 | 28418.25 | 2043 | 93 | 0 | 28407.79 | 43.967 | 57.856 | 61.745 | 0.760 | 0.712 | 1 | 1 | 28414.78 | 28385.82 | 1 | 0 | 0 | L1S0
99978 | 2026-11-13 06:33:00 | 28417.25 | 28422.00 | 28390.00 | 28390.50 | 1297 | -25 | 0 | 28407.71 | 43.113 | 57.597 | 61.708 | 0.749 | 0.699 | 1 | 1 | 28445.86 | 28376.91 | 1 | 0 | 0 | L0S0
99979 | 2026-11-13 06:46:00 | 28391.00 | 28402.25 | 28374.25 | 28401.75 | 1517 | 101 | 0 | 28407.52 | 42.033 | 57.301 | 61.666 | 0.734 | 0.682 | 1 | 1 | 28425.94 | 28391.46 | 1 | 0 | 0 | L0S0
99980 | 2026-11-13 06:59:00 | 28401.50 | 28444.00 | 28396.50 | 28437.25 | 2412 | 106 | 0 | 28407.88 | 42.424 | 57.203 | 61.648 | 0.742 | 0.688 | 1 | 1 | 28442.17 | 28374.72 | 1 | 0 | 0 | L1S0
99981 | 2026-11-13 07:12:00 | 28436.50 | 28469.75 | 28432.25 | 28453.00 | 3631 | -103 | 0 | 28409.15 | 42.072 | 57.006 | 61.618 | 0.738 | 0.683 | 1 | 1 | 28434.94 | 28413.53 | 1 | 1 | 1 | L1S0
99982 | 2026-11-13 07:25:00 | 28451.25 | 28459.50 | 28422.75 | 28432.00 | 1383 | -15 | 0 | 28409.47 | 41.692 | 56.804 | 61.587 | 0.734 | 0.677 | 1 | 1 | 28471.31 | 28410.84 | 1 | 0 | 0 | L1S0
99983 | 2026-11-13 07:38:00 | 28430.75 | 28433.75 | 28395.50 | 28397.25 | 1864 | -168 | 0 | 28409.46 | 41.446 | 56.618 | 61.558 | 0.732 | 0.673 | 1 | 1 | 28463.92 | 28409.26 | 1 | -1 | -1 | L0S0
99984 | 2026-11-13 07:51:00 | 28396.25 | 28407.50 | 28356.75 | 28373.50 | 2410 | 6 | 0 | 28408.90 | 42.111 | 56.560 | 61.544 | 0.745 | 0.684 | -1 | 1 | 28415.60 | 28403.50 | 1 | 0 | 0 | L0S0
99985 | 2026-11-13 08:04:00 | 28373.50 | 28406.75 | 28358.50 | 28405.00 | 1833 | 135 | 0 | 28408.64 | 42.549 | 56.476 | 61.528 | 0.753 | 0.692 | -1 | 1 | 28425.97 | 28352.63 | 1 | 0 | 0 | L0S0
99986 | 2026-11-13 08:17:00 | 28405.00 | 28418.25 | 28395.00 | 28398.25 | 1809 | -25 | 0 | 28408.58 | 41.171 | 56.144 | 61.480 | 0.733 | 0.670 | -1 | 1 | 28409.89 | 28362.01 | 1 | 0 | 0 | L0S0
99987 | 2026-11-13 08:29:58 | 28398.25 | 28446.00 | 28382.00 | 28429.50 | 3037 | -45 | 1 | 28408.81 | 42.801 | 56.223 | 61.483 | 0.761 | 0.696 | -1 | 1 | 28421.63 | 28385.47 | 1 | 1 | 1 | L0S0
99988 | 2026-11-13 08:43:00 | 28428.00 | 28583.75 | 28380.00 | 28498.50 | 11836 | 590 | 0 | 28415.03 | 54.298 | 57.698 | 61.661 | 0.941 | 0.881 | 1 | 1 | 28474.84 | 28394.49 | 1 | 0 | 0 | L1S0
99989 | 2026-11-13 08:56:00 | 28497.50 | 28501.75 | 28407.25 | 28425.00 | 8298 | -226 | 0 | 28416.59 | 57.169 | 58.066 | 61.702 | 0.985 | 0.927 | 1 | 1 | 28525.27 | 28385.08 | 1 | 0 | 0 | L1S0
99990 | 2026-11-13 09:09:00 | 28425.00 | 28444.50 | 28404.00 | 28443.00 | 4592 | -150 | 0 | 28416.98 | 55.979 | 57.890 | 61.675 | 0.967 | 0.908 | 1 | 1 | 28523.01 | 28399.54 | 1 | 0 | 0 | L1S0
99991 | 2026-11-13 09:22:00 | 28443.75 | 28472.75 | 28420.25 | 28451.25 | 5309 | -5 | 0 | 28417.96 | 55.730 | 57.836 | 61.664 | 0.964 | 0.904 | 1 | 1 | 28496.27 | 28397.15 | 1 | 0 | 0 | L1S0
99992 | 2026-11-13 09:29:59 | 28450.75 | 28459.75 | 28389.50 | 28390.75 | 5604 | -436 | 1 | 28417.81 | 56.767 | 57.961 | 61.675 | 0.979 | 0.920 | 1 | -1 | 28475.00 | 28387.16 | 1 | 0 | 0 | L0S0
99993 | 2026-11-13 09:43:00 | 28391.00 | 28399.00 | 28202.75 | 28236.25 | 51686 | -1136 | 0 | 28386.02 | 66.730 | 59.343 | 61.843 | 1.124 | 1.079 | -1 | -1 | 28462.32 | 28289.28 | 1 | -1 | -1 | L0S1
```

