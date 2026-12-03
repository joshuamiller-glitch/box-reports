# KO_PACK_V2_pnf_7_1: V2_pnf_7_1 x3 (Asia add, row pnf_7 = point-and-figure columns, Donchian band break INVERTED = fade of the 20-bar breakout, filters ema100 + vr100 <= 1.2 + B_supertrend, bracket e_t120_s120_T0_cd5), build pack (EX-NYPM, 2026-12-03; research only)

**Labels.** EXACT size-neutral whole book on v93 (EX-FIT R98 TL3_EXF_R98_AS_V2_pnf_7_1_x3_TG; autopilot/session_proc/EX_V93_GATES_rows.csv): v93 + V2_pnf_7_1 x3 = +3,954k / DD 28.3k / worst week -20.3k / 103.2% of v93 income / score 139.6, exact-series luck 30 of 30, held-out 10 / 10 (EX-FIT gate rows). Exact 1-lot bare cell (HF set TL3_HF_V2_pnf_7_1): P0 +10,508, P1 +13,313, P2 +9,486 (Asia session), all three half-years positive. TAPE numbers below are the tape chain (1 lot, fee in), NOT the exact engine. STATUS: the plain 120 / 120 bracket is what the exact set ran; the managed form from EX-GATE / EX-FIT replaces it when decided.
**DATA GAP (keep):** the tape bar store on the research box has no bars for 20261102, 20261103, 20261104 and only partial data for 20261105 (the Asia session of 20261105 has 0 bars); lists below are empty / partial there. Check the port on 20261030, 20261106, 20261109, 20261110.
**Bar row built with the CORRECTED live scale** (s_rng 6 Nov 2.9295, 9 Nov 3.0483, 10 Nov 3.2657; bars for 2026-11 rebuilt from the trade store with th_bars/build_month.py and the corrected stats; earlier months are the stored rows).

## BUILD SPEC
- Bar row pnf_7: point-and-figure columns, box = max(1, round(7 x s_rng(td))) ticks, 3-box reversal; box on the dates asked: 20261106 21 ticks (5.25 pt), 20261109 21 ticks (5.25 pt), 20261110 23 ticks (5.75 pt); the stored column bars have heights that are multiples of the box (measured modal heights 10.5 / 15.75 / 21.0 pt on 6 / 9 Nov and 11.5 / 17.25 / 23.0 pt on 10 Nov). Bars per trading date (all sessions / Asia session): 20261106 1,451 / 488, 20261109 828 / 380, 20261110 648 / 82 (the Asia session of 10 Nov covers 18:00 ET 9 Nov to 02:00 ET 10 Nov; 20261105 Asia: 0 bars in the store).
- Session: Asia 18:00-02:00 ET (sess_id % 10 == 0, part 0), flat at 02:00 ET. Asia OPEN DELAY 15 min applies: signals whose entry falls in [18:00:00, 18:15:00) ET are dropped (the exact event file holds 234 entries after the filter).
- Signal bar: a CLOSED column bar, known at the print that confirms the reversal (t_close = known_ts); MARKET entry stamped t_close + 1 s.
- Trigger: module trig_bands_donchian with its DEFAULTS (variant 'break', n = 20, buf = 0.0), side INVERTED (trade side = - module side: a fade of the Donchian breakout); base tag bands_donchian_INV of hf_stack (run_stack BASEMODS: module defaults, WITH and INV). Filters (all must PASS, on the trade side): ema100 side, vr100 <= 1.2 (ATR14 / ATR100), B_supertrend state in the trade direction.
- Bracket: cell e_t120_s120_T0_cd5: target 120 pt, stop 120 pt fixed points from the fill, no time exit, cooldown cd5 (semantics in the code-level section below).
- Exit keys / manager used by the exact set: 'G keep = none, arm = none' (no profit key); PLAIN ls_mgr, rr 1.0 (= 120 / 120), sess AS: NOT the session's IR manager; no cut key.
- Lots: 3 (tag MF10 in the set; lots-scaled x k at the ladder).
- Layers (exact set TL3_EXF_R98_AS_V2_pnf_7_1_x3_TG, size-neutral fills + size-neutral target switch): Asia stack loss cap 21,000 over the five Asia tags (6 x the median of stop pts x $20 x lots over the books: lots-scaled, x k at the ladder); sizer thr 0.4 lo 0.5 (half-up, min 1 lot); dl_joint consec N = 3 (halt the book after 3 consecutive full-stop losses of the session) on all five tags; per-stream day caps off; no zone keys; the v93 Asia books around it: MX02 2, MX16 6 (15 min), N0122 2 (60 min), N0083 8.
- No-entry windows: none beyond the 15-min open delay.

## MANAGED-FORM NOTE
The plain 120 / 120 is a placeholder: the order says the managed form (G keep / arm, trail, cut, time exit) from EX-GATE / EX-FIT replaces it. Nothing here changes the trigger, filters or bar row.

## BAR BUILDER (pnf_7), verbatim from code/th_bars
```
# th_bars/kernels.py k_pnf
@njit(cache=True)
def k_pnf(ts,px,sz,side,iid,key,box,cap):
    """point-and-figure columns: box ticks, 3-box reversal. One bar per completed column (o = column start level, c = column extreme), known at the print that confirms the reversal."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; lvl=0; st=0; vol=0;n=0;dlt=0;t0=0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]; B=box[i]
        if not started:
            started=True; d=0; lvl=p; st=p; vol=0;n=0;dlt=0;t0=ts[i]
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        if d==0:
            if p>=lvl+B: d=1; st=lvl; lvl=lvl+((p-lvl)//B)*B
            elif p<=lvl-B: d=-1; st=lvl; lvl=lvl-((lvl-p)//B)*B
        elif d==1:
            if p>=lvl+B: lvl=lvl+((p-lvl)//B)*B
            elif p<=lvl-3*B:
                _emit(out,nb,key[i],bidx,st,lvl,st,lvl,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1
                st=lvl-B; lvl=lvl-((lvl-p)//B)*B; d=-1; vol=0;n=0;dlt=0;t0=ts[i]
        else:
            if p<=lvl-B: lvl=lvl-((lvl-p)//B)*B
            elif p>=lvl+3*B:
                _emit(out,nb,key[i],bidx,st,st,lvl,lvl,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1
                st=lvl+B; lvl=lvl+((p-lvl)//B)*B; d=1; vol=0;n=0;dlt=0;t0=ts[i]
    return out[:nb]
# th_bars/kernels.py _emit (NC = 14 columns)
NC=14
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part

@njit(cache=True)
# th_bars/build_month.py scales()
def scales():
    d=pd.read_parquet(BARS+'stats_day.parquet').sort_values('td').reset_index(drop=True)
    s=pd.read_parquet(BARS+'stats_sess.parquet')
    out={'td':d.td.values}
    for c in ('vol','n','dol','rng','rv'):
        x=d[c].values.astype(float); r0=np.median(x[:60]); tr=np.full(len(x),r0)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        out['abs_'+c]=tr; out['s_'+c]=tr/r0
    sv={}
    for code in range(6):
        q=s[s.code==code].set_index('td').vol.reindex(d.td.values)
        x=q.values.astype(float); tr=np.full(len(x),np.nan)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        f=pd.Series(tr).bfill().ffill().values; sv[code]=f
    out['sess_vol']=sv
    return out
# th_bars/common.py sessionize (session code and trading date)
def sessionize(ts):
    """ET session clock: returns tdate (int yyyymmdd, trading date = ET+6h), code 0 Asia 18-02, 1 London 02-08:30, 2 pre 08:30-09:30, 3 NYAM 09:30-12, 4 NYPM 12-16, 5 close 16-17 (17-18 = halt: code 5)"""
    idx=pd.DatetimeIndex(ts.astype('datetime64[ns]')).tz_localize('UTC').tz_convert('America/New_York')
    m=(idx.hour*60+idx.minute).values.astype(np.int32)
    code=np.full(len(ts),0,np.int8)
    code[(m>=120)]=1; code[m>=510]=2; code[m>=570]=3; code[m>=720]=4; code[m>=960]=5; code[m>=1080]=0
    sh=(idx+pd.Timedelta(hours=6))
    td=(sh.year*10000+sh.month*100+sh.day).values.astype(np.int64)
    return td,code
# th_bars/build_month.py: how the row is built (pnf: box = max(1, round(p x s_rng)) ticks, p = 7)
        for p in [5,7,10,14,20,28,40,56]: save(f'pnf_{p}',k_pnf(ts,px,sz,side,iid,key,np.maximum(1,np.round(p*S['rng'])).astype(np.int64),cap))
```

The corrected s_rng (EX_SCALEFIX_stats_day_fixed.csv) replaces the stored stats table in scales().

## CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env, SESS=0, BARS_DIR = corrected pnf_7 row; base registered through code/hf/with_keys.py)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pnf_7, 533558 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:50 ET; base LAD_bands_donchian_break_38106_both_INV; filter set ema100+vr100_1.2+B_supertrend; mask 8258)
- last PASS signal bar of this run = 532425 (2026-11-11 19:29:14 ET); base signals in eligible Asia bars 10053, pass 416 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V2_pnf_7_1: row pnf_7, trigger trig_bands_donchian / break / {"n": 20, "buf": 0.0}, filter set ema100+vr100_1.2+B_supertrend
#### Trigger: trig_bands_donchian variant break {"n": 20, "buf": 0.0} (INVERSE); module source verbatim:
```
# trig_bands_donchian.py, bandlib_wgrida, ind helpers (verbatim)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'donchian'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break', n=20, buf=0.0)
# buf = extra margin beyond the PRIOR n-bar extreme, in ATR(14) units (plain) / native-vol units (native)
_pl = [dict(n=n, buf=f) for n in (10, 20, 40, 60) for f in (0.0, 0.25, 0.5)]
_nt = [dict(clk=c, buf=f) for c in (5, 10, 20, 40) for f in (0.0, 0.25, 0.5)]
GRID = {'break': _pl, 'fade': _pl, 'break_native': _nt, 'fade_native': _nt}
GRID_AXES = ('n|clk', 'buf')
def _bands(b, bars, p, kind, sub, native):
    c = b['c']
    if native:
        L = B.clk_to_len(p['clk'], B.spb_ref(b, bars)); u = B.native_unit(b, bars, L)   # price: brick x pace; activity: per-bar close-to-close sd
        if B.fam(bars) != 'price': u = u / np.sqrt(L)
    else:
        L = p['n']; u = ind.atr(b['h'], b['l'], c, 14)
    hh = ind.rmax(b['h'], L); ll = ind.rmin(b['l'], L)
    sh = lambda x: np.r_[np.nan, x[:-1]]        # channel in force at bar i = extremes of bars i-L..i-1 (prior N)
    return sh(hh) + p['buf'] * sh(u), sh(ll) - p['buf'] * sh(u)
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
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"n": 20, "buf": 0.0}; events from bandlib.events kind 'break' (N 2 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 6, 13. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
532366 | 2026-11-11 18:06:15 | 28260.25 | 28260.25 | 28225.75 | 28225.75 | 616 | 16 | 0 | 28237.83 | 28382.22 | 35.092 | 34.247 | 33.478 | 1.025 | 1.048 | 1 | 28317.75 | 28156.75 | 1 | 0 | 0 | L0S0
532367 | 2026-11-11 18:06:29 | 28231.50 | 28248.75 | 28231.50 | 28248.75 | 131 | -1 | 0 | 28237.95 | 28379.58 | 34.228 | 34.134 | 33.465 | 1.003 | 1.023 | 1 | 28317.75 | 28156.75 | 1 | 0 | 0 | L0S0
532368 | 2026-11-11 18:06:51 | 28243.00 | 28243.00 | 28202.75 | 28202.75 | 339 | -33 | 0 | 28236.68 | 28376.08 | 35.069 | 34.253 | 33.481 | 1.024 | 1.047 | -1 | 28317.75 | 28156.75 | 1 | 0 | 0 | L0S1
532369 | 2026-11-11 18:08:27 | 28208.50 | 28231.50 | 28208.50 | 28231.50 | 744 | 40 | 0 | 28235.23 | 28373.22 | 34.618 | 34.198 | 33.475 | 1.012 | 1.034 | -1 | 28317.75 | 28156.75 | 1 | 0 | 0 | L0S1
532370 | 2026-11-11 18:08:35 | 28225.75 | 28225.75 | 28214.25 | 28214.25 | 70 | 42 | 0 | 28235.05 | 28370.07 | 33.377 | 34.028 | 33.454 | 0.981 | 0.998 | -1 | 28317.75 | 28156.75 | 1 | 0 | 0 | L0S1
532371 | 2026-11-11 18:09:02 | 28220.00 | 28237.25 | 28220.00 | 28237.25 | 203 | 31 | 0 | 28234.94 | 28367.44 | 32.636 | 33.918 | 33.441 | 0.962 | 0.976 | -1 | 28317.75 | 28162.50 | 1 | 0 | 0 | L0S1
532372 | 2026-11-11 18:09:34 | 28231.50 | 28231.50 | 28197.00 | 28197.00 | 447 | -83 | 0 | 28233.33 | 28364.06 | 33.180 | 33.982 | 33.450 | 0.976 | 0.992 | -1 | 28317.75 | 28202.75 | 1 | -1 | 1 | L0S1
532373 | 2026-11-11 18:10:23 | 28202.75 | 28214.25 | 28202.75 | 28214.25 | 325 | -1 | 0 | 28232.35 | 28361.10 | 32.042 | 33.814 | 33.430 | 0.948 | 0.958 | -1 | 28317.75 | 28197.00 | 1 | 0 | 0 | L0S1
532374 | 2026-11-11 18:10:27 | 28208.50 | 28208.50 | 28197.00 | 28197.00 | 100 | 84 | 0 | 28231.94 | 28357.85 | 30.985 | 33.649 | 33.409 | 0.921 | 0.927 | -1 | 28317.75 | 28197.00 | 1 | 0 | 0 | L0S1
532375 | 2026-11-11 18:10:41 | 28202.75 | 28214.25 | 28202.75 | 28214.25 | 112 | -50 | 0 | 28231.63 | 28355.00 | 30.004 | 33.485 | 33.389 | 0.896 | 0.899 | -1 | 28317.75 | 28197.00 | 1 | 0 | 0 | L0S1
532376 | 2026-11-11 18:11:10 | 28208.50 | 28208.50 | 28179.75 | 28179.75 | 258 | -32 | 0 | 28230.28 | 28351.53 | 30.325 | 33.495 | 33.391 | 0.905 | 0.908 | -1 | 28317.75 | 28197.00 | 1 | -1 | 1 | L0S1
532377 | 2026-11-11 18:11:39 | 28185.50 | 28197.00 | 28185.50 | 28197.00 | 127 | -13 | 0 | 28229.71 | 28348.47 | 29.391 | 33.332 | 33.370 | 0.882 | 0.881 | -1 | 28317.75 | 28179.75 | 1 | 0 | 0 | L0S1
532378 | 2026-11-11 18:13:37 | 28191.25 | 28191.25 | 28145.25 | 28145.25 | 977 | -63 | 0 | 28222.37 | 28344.45 | 30.988 | 33.516 | 33.393 | 0.925 | 0.928 | -1 | 28317.75 | 28179.75 | 1 | -1 | 1 | L0S1
532379 | 2026-11-11 18:13:57 | 28151.00 | 28168.25 | 28151.00 | 28168.25 | 258 | 14 | 0 | 28220.74 | 28340.96 | 30.418 | 33.411 | 33.380 | 0.910 | 0.911 | -1 | 28317.75 | 28145.25 | 1 | 0 | 0 | L0S1
532380 | 2026-11-11 18:14:10 | 28162.50 | 28162.50 | 28151.00 | 28151.00 | 140 | -22 | 0 | 28219.77 | 28337.20 | 29.477 | 33.250 | 33.360 | 0.887 | 0.884 | -1 | 28317.75 | 28145.25 | 1 | 0 | 0 | L0S1
532381 | 2026-11-11 18:14:44 | 28156.75 | 28174.00 | 28156.75 | 28174.00 | 226 | 24 | 0 | 28218.59 | 28333.97 | 29.015 | 33.147 | 33.347 | 0.875 | 0.870 | -1 | 28317.75 | 28145.25 | 1 | 0 | 0 | L0S1
532382 | 2026-11-11 18:15:18 | 28168.25 | 28168.25 | 28133.75 | 28133.75 | 434 | -148 | 0 | 28215.48 | 28330.00 | 29.817 | 33.218 | 33.356 | 0.898 | 0.894 | -1 | 28312.00 | 28145.25 | 1 | -1 | 1 | L0S1
532383 | 2026-11-11 18:15:50 | 28139.50 | 28174.00 | 28139.50 | 28174.00 | 303 | -11 | 0 | 28213.96 | 28326.91 | 30.562 | 33.289 | 33.365 | 0.918 | 0.916 | -1 | 28266.00 | 28133.75 | 1 | 0 | 0 | L0S1
532384 | 2026-11-11 18:16:20 | 28168.25 | 28168.25 | 28156.75 | 28156.75 | 150 | 54 | 0 | 28213.22 | 28323.54 | 29.611 | 33.128 | 33.344 | 0.894 | 0.888 | -1 | 28266.00 | 28133.75 | 1 | 0 | 0 | L0S1
532385 | 2026-11-11 18:17:28 | 28162.50 | 28185.50 | 28162.50 | 28185.50 | 365 | 131 | 0 | 28212.05 | 28320.81 | 29.550 | 33.084 | 33.339 | 0.893 | 0.886 | -1 | 28266.00 | 28133.75 | 1 | 0 | 0 | L0S1
532386 | 2026-11-11 18:19:28 | 28179.75 | 28179.75 | 28162.50 | 28162.50 | 582 | -28 | 0 | 28209.86 | 28317.67 | 29.082 | 32.984 | 33.326 | 0.882 | 0.873 | -1 | 28260.25 | 28133.75 | 1 | 0 | 0 | L0S1
532387 | 2026-11-11 18:20:42 | 28168.25 | 28185.50 | 28168.25 | 28185.50 | 370 | -2 | 0 | 28208.94 | 28315.06 | 28.648 | 32.884 | 33.313 | 0.871 | 0.860 | -1 | 28248.75 | 28133.75 | 1 | 0 | 0 | L0S1
532388 | 2026-11-11 18:21:18 | 28179.75 | 28179.75 | 28162.50 | 28162.50 | 123 | 3 | 0 | 28208.52 | 28312.04 | 28.244 | 32.785 | 33.300 | 0.862 | 0.848 | -1 | 28243.00 | 28133.75 | 1 | 0 | 0 | L0S1
532389 | 2026-11-11 18:21:53 | 28168.25 | 28191.25 | 28168.25 | 28191.25 | 243 | 47 | 0 | 28208.04 | 28309.64 | 28.280 | 32.745 | 33.294 | 0.864 | 0.849 | -1 | 28237.25 | 28133.75 | 1 | 0 | 0 | L0S1
532390 | 2026-11-11 18:22:17 | 28185.50 | 28185.50 | 28162.50 | 28162.50 | 101 | -9 | 0 | 28207.73 | 28306.73 | 28.314 | 32.705 | 33.289 | 0.866 | 0.851 | -1 | 28237.25 | 28133.75 | 1 | 0 | 0 | L0S1
532391 | 2026-11-11 18:22:33 | 28168.25 | 28179.75 | 28168.25 | 28179.75 | 82 | -40 | 0 | 28207.52 | 28304.22 | 27.524 | 32.550 | 33.269 | 0.846 | 0.827 | -1 | 28237.25 | 28133.75 | 1 | 0 | 0 | L0S1
532392 | 2026-11-11 18:22:58 | 28174.00 | 28174.00 | 28162.50 | 28162.50 | 71 | 11 | 0 | 28207.29 | 28301.41 | 26.790 | 32.397 | 33.249 | 0.827 | 0.806 | -1 | 28231.50 | 28133.75 | 1 | 0 | 0 | L0S1
532393 | 2026-11-11 18:24:08 | 28168.25 | 28237.25 | 28168.25 | 28237.25 | 993 | 371 | 0 | 28207.80 | 28300.14 | 30.216 | 32.821 | 33.300 | 0.921 | 0.907 | -1 | 28214.25 | 28133.75 | 1 | 1 | -1 | L0S1
532394 | 2026-11-11 18:26:13 | 28231.50 | 28231.50 | 28191.25 | 28191.25 | 756 | -88 | 0 | 28207.63 | 28297.98 | 31.343 | 32.952 | 33.316 | 0.951 | 0.941 | -1 | 28237.25 | 28133.75 | 1 | 0 | 0 | L0S1
532395 | 2026-11-11 18:31:29 | 28197.00 | 28283.25 | 28197.00 | 28283.25 | 2234 | 46 | 0 | 28213.93 | 28297.69 | 35.676 | 33.543 | 33.390 | 1.064 | 1.068 | 1 | 28237.25 | 28133.75 | 1 | 1 | -1 | L0S0
532396 | 2026-11-11 18:32:11 | 28277.50 | 28277.50 | 28260.25 | 28260.25 | 216 | -22 | 0 | 28214.60 | 28296.95 | 34.770 | 33.437 | 33.377 | 1.040 | 1.042 | 1 | 28283.25 | 28133.75 | 1 | 0 | 0 | L0S0
532397 | 2026-11-11 18:33:02 | 28266.00 | 28294.75 | 28266.00 | 28294.75 | 319 | 31 | 0 | 28215.91 | 28296.91 | 34.751 | 33.448 | 33.378 | 1.039 | 1.041 | 1 | 28283.25 | 28133.75 | 1 | 1 | -1 | L0S0
532398 | 2026-11-11 18:34:38 | 28289.00 | 28289.00 | 28266.00 | 28266.00 | 431 | 17 | 0 | 28217.32 | 28296.29 | 34.322 | 33.401 | 33.372 | 1.028 | 1.028 | 1 | 28294.75 | 28133.75 | 1 | 0 | 0 | L0S0
532399 | 2026-11-11 18:35:09 | 28271.75 | 28283.25 | 28271.75 | 28283.25 | 108 | -34 | 0 | 28217.70 | 28296.04 | 33.103 | 33.240 | 33.352 | 0.996 | 0.993 | 1 | 28294.75 | 28133.75 | 1 | 0 | 0 | L0S0
532400 | 2026-11-11 18:36:03 | 28277.50 | 28277.50 | 28243.00 | 28243.00 | 392 | -64 | 0 | 28218.50 | 28294.99 | 33.613 | 33.310 | 33.361 | 1.009 | 1.008 | 1 | 28294.75 | 28133.75 | 1 | 0 | 0 | L0S0
532401 | 2026-11-11 18:36:33 | 28248.75 | 28271.75 | 28248.75 | 28271.75 | 189 | 33 | 0 | 28218.97 | 28294.53 | 33.266 | 33.264 | 33.355 | 1.000 | 0.997 | 1 | 28294.75 | 28133.75 | 1 | 0 | 0 | L0S0
532402 | 2026-11-11 18:38:29 | 28266.00 | 28266.00 | 28197.00 | 28197.00 | 786 | -172 | 0 | 28219.01 | 28292.59 | 36.229 | 33.679 | 33.407 | 1.076 | 1.084 | 1 | 28294.75 | 28133.75 | 1 | 0 | 0 | L0S0
532403 | 2026-11-11 18:40:42 | 28202.75 | 28248.75 | 28202.75 | 28248.75 | 790 | 2 | 0 | 28219.59 | 28291.73 | 37.338 | 33.860 | 33.430 | 1.103 | 1.117 | 1 | 28294.75 | 28139.50 | 1 | 0 | 0 | L0S0
532404 | 2026-11-11 18:41:19 | 28243.00 | 28243.00 | 28220.00 | 28220.00 | 153 | -23 | 0 | 28219.65 | 28290.31 | 36.724 | 33.809 | 33.424 | 1.086 | 1.099 | 1 | 28294.75 | 28156.75 | 1 | 0 | 0 | L0S0
532405 | 2026-11-11 18:43:28 | 28225.75 | 28237.25 | 28225.75 | 28237.25 | 380 | -14 | 0 | 28219.90 | 28289.26 | 35.333 | 33.643 | 33.404 | 1.050 | 1.058 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532406 | 2026-11-11 18:45:09 | 28231.50 | 28231.50 | 28202.75 | 28202.75 | 483 | 19 | 0 | 28219.73 | 28287.54 | 35.274 | 33.651 | 33.405 | 1.048 | 1.056 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532407 | 2026-11-11 18:45:36 | 28208.50 | 28225.75 | 28208.50 | 28225.75 | 142 | 34 | 0 | 28219.73 | 28286.32 | 34.397 | 33.545 | 33.392 | 1.025 | 1.030 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532408 | 2026-11-11 18:48:55 | 28220.00 | 28220.00 | 28208.50 | 28208.50 | 598 | -2 | 0 | 28219.53 | 28284.78 | 33.172 | 33.382 | 33.372 | 0.994 | 0.994 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532409 | 2026-11-11 18:49:55 | 28214.25 | 28225.75 | 28214.25 | 28225.75 | 334 | -76 | 0 | 28219.56 | 28283.61 | 32.035 | 33.221 | 33.352 | 0.964 | 0.961 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532410 | 2026-11-11 18:50:39 | 28220.00 | 28220.00 | 28208.50 | 28208.50 | 213 | -11 | 0 | 28219.49 | 28282.12 | 30.979 | 33.061 | 33.331 | 0.937 | 0.929 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532411 | 2026-11-11 18:51:12 | 28214.25 | 28231.50 | 28214.25 | 28231.50 | 106 | 4 | 0 | 28219.52 | 28281.12 | 30.409 | 32.960 | 33.319 | 0.923 | 0.913 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532412 | 2026-11-11 18:52:36 | 28225.75 | 28225.75 | 28208.50 | 28208.50 | 251 | -37 | 0 | 28219.46 | 28279.68 | 29.880 | 32.861 | 33.306 | 0.909 | 0.897 | 1 | 28294.75 | 28162.50 | 1 | 0 | 0 | L0S0
532413 | 2026-11-11 18:54:13 | 28214.25 | 28243.00 | 28214.25 | 28243.00 | 451 | 45 | 0 | 28219.74 | 28278.95 | 30.210 | 32.877 | 33.307 | 0.919 | 0.907 | 1 | 28294.75 | 28168.25 | 1 | 0 | 0 | L0S0
532414 | 2026-11-11 19:00:11 | 28237.25 | 28237.25 | 28197.00 | 28197.00 | 965 | -65 | 0 | 28219.36 | 28277.33 | 31.338 | 33.008 | 33.323 | 0.949 | 0.940 | 1 | 28294.75 | 28191.25 | 1 | 0 | 0 | L0S0
532415 | 2026-11-11 19:02:06 | 28202.75 | 28248.75 | 28202.75 | 28248.75 | 796 | 152 | 0 | 28219.81 | 28276.77 | 32.796 | 33.196 | 33.346 | 0.988 | 0.983 | 1 | 28294.75 | 28197.00 | 1 | 0 | 0 | L0S0
532416 | 2026-11-11 19:03:26 | 28243.00 | 28243.00 | 28231.50 | 28231.50 | 409 | 75 | 0 | 28220.07 | 28275.87 | 31.685 | 33.036 | 33.326 | 0.959 | 0.951 | 1 | 28294.75 | 28197.00 | 1 | 0 | 0 | L0S0
532417 | 2026-11-11 19:03:57 | 28237.25 | 28248.75 | 28237.25 | 28248.75 | 114 | -2 | 0 | 28220.18 | 28275.33 | 30.654 | 32.879 | 33.306 | 0.932 | 0.920 | 1 | 28294.75 | 28197.00 | 1 | 0 | 0 | L0S0
532418 | 2026-11-11 19:04:38 | 28243.00 | 28243.00 | 28231.50 | 28231.50 | 162 | 38 | 0 | 28220.28 | 28274.46 | 29.697 | 32.722 | 33.286 | 0.908 | 0.892 | 1 | 28289.00 | 28197.00 | 1 | 0 | 0 | L0S0
532419 | 2026-11-11 19:05:42 | 28237.25 | 28248.75 | 28237.25 | 28248.75 | 146 | -26 | 0 | 28220.42 | 28273.96 | 28.808 | 32.567 | 33.266 | 0.885 | 0.866 | 1 | 28283.25 | 28197.00 | 1 | 0 | 0 | L0S0
532420 | 2026-11-11 19:06:04 | 28243.00 | 28243.00 | 28231.50 | 28231.50 | 85 | 25 | 0 | 28220.47 | 28273.11 | 27.982 | 32.414 | 33.246 | 0.863 | 0.842 | 1 | 28277.50 | 28197.00 | 1 | 0 | 0 | L0S0
532421 | 2026-11-11 19:07:27 | 28237.25 | 28260.25 | 28237.25 | 28260.25 | 493 | -53 | 0 | 28221.07 | 28272.86 | 28.037 | 32.378 | 33.240 | 0.866 | 0.843 | 1 | 28271.75 | 28197.00 | 1 | 0 | 0 | L0S0
532422 | 2026-11-11 19:13:33 | 28254.50 | 28254.50 | 28168.25 | 28168.25 | 1652 | -60 | 0 | 28219.64 | 28270.79 | 32.606 | 32.974 | 33.314 | 0.989 | 0.979 | -1 | 28266.00 | 28197.00 | 1 | -1 | 1 | L0S1
532423 | 2026-11-11 19:18:43 | 28174.00 | 28248.75 | 28174.00 | 28248.75 | 1301 | 25 | 0 | 28219.83 | 28270.35 | 36.027 | 33.449 | 33.373 | 1.077 | 1.080 | -1 | 28260.25 | 28168.25 | 1 | 0 | 0 | L0S1
532424 | 2026-11-11 19:20:10 | 28243.00 | 28243.00 | 28231.50 | 28231.50 | 260 | 74 | 0 | 28219.97 | 28269.58 | 34.686 | 33.287 | 33.352 | 1.042 | 1.040 | -1 | 28260.25 | 28168.25 | 1 | 0 | 0 | L0S1
532425 | 2026-11-11 19:29:14 | 28237.25 | 28266.00 | 28237.25 | 28266.00 | 1438 | 152 | 0 | 28221.67 | 28269.51 | 34.672 | 33.299 | 33.354 | 1.041 | 1.040 | -1 | 28260.25 | 28168.25 | 1 | 1 | -1 | L0S1
```


## SPEC: every eligible Asia signal on 2026-10-30, 11-02..05, 11-06, 11-09, 11-10 (code/hf/ko_spec.py; tape chain, 1 lot, in-sample)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104, 20261105, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pnf_7`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 28 eligible Asia signals listed (the date has 121 base signals in all sessions; the other 93 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-10-29 18:00:32 | 527535 | E | -1 | +1 | BLOCK c29112.50 ema100 29245.14 | PASS vr1.094 | BLOCK state-1 | BLOCK | -
2026-10-29 18:19:59 | 527543 | E | -1 | +1 | BLOCK c29108.00 ema100 29230.26 | PASS vr1.176 | BLOCK state-1 | BLOCK | -
2026-10-29 18:35:30 | 527545 | E | -1 | +1 | BLOCK c29081.00 ema100 29225.55 | BLOCK vr1.218 | BLOCK state-1 | BLOCK | -
2026-10-29 18:46:00 | 527547 | E | -1 | +1 | BLOCK c29045.00 ema100 29219.69 | BLOCK vr1.252 | BLOCK state-1 | BLOCK | -
2026-10-29 18:55:34 | 527553 | E | -1 | +1 | BLOCK c29040.50 ema100 29200.92 | PASS vr1.060 | BLOCK state-1 | BLOCK | -
2026-10-29 19:02:43 | 527555 | E | -1 | +1 | BLOCK c29036.00 ema100 29194.89 | PASS vr1.017 | BLOCK state-1 | BLOCK | -
2026-10-29 19:05:07 | 527557 | E | -1 | +1 | BLOCK c29031.50 ema100 29188.84 | PASS vr0.961 | BLOCK state-1 | BLOCK | -
2026-10-29 20:22:27 | 527583 | E | -1 | +1 | BLOCK c29058.50 ema100 29151.18 | PASS vr0.944 | PASS state+1 | BLOCK | -
2026-10-29 20:24:20 | 527585 | E | -1 | +1 | BLOCK c29040.50 ema100 29147.45 | PASS vr0.930 | BLOCK state-1 | BLOCK | -
2026-10-29 20:27:28 | 527587 | E | -1 | +1 | BLOCK c29036.00 ema100 29143.61 | PASS vr0.926 | BLOCK state-1 | BLOCK | -
2026-10-29 20:44:06 | 527593 | E | -1 | +1 | BLOCK c28982.00 ema100 29132.56 | PASS vr1.056 | BLOCK state-1 | BLOCK | -
2026-10-29 20:47:12 | 527595 | E | -1 | +1 | BLOCK c28964.00 ema100 29126.73 | PASS vr1.063 | BLOCK state-1 | BLOCK | -
2026-10-29 21:00:47 | 527599 | E | -1 | +1 | BLOCK c28941.50 ema100 29114.72 | PASS vr1.068 | BLOCK state-1 | BLOCK | -
2026-10-29 21:02:37 | 527601 | E | -1 | +1 | BLOCK c28914.50 ema100 29107.66 | PASS vr1.055 | BLOCK state-1 | BLOCK | -
2026-10-29 21:03:41 | 527603 | E | -1 | +1 | BLOCK c28910.00 ema100 29100.25 | PASS vr0.995 | BLOCK state-1 | BLOCK | -
2026-10-29 21:04:56 | 527605 | E | -1 | +1 | BLOCK c28896.50 ema100 29092.79 | PASS vr0.964 | BLOCK state-1 | BLOCK | -
2026-10-29 21:06:29 | 527607 | E | -1 | +1 | BLOCK c28865.00 ema100 29084.91 | PASS vr1.014 | BLOCK state-1 | BLOCK | -
2026-10-29 21:22:35 | 527621 | E | -1 | +1 | BLOCK c28842.50 ema100 29037.75 | PASS vr0.944 | BLOCK state-1 | BLOCK | -
2026-10-29 21:25:32 | 527623 | E | -1 | +1 | BLOCK c28833.50 ema100 29030.35 | PASS vr0.950 | BLOCK state-1 | BLOCK | -
2026-10-29 21:49:21 | 527635 | E | -1 | +1 | BLOCK c28824.50 ema100 28997.75 | PASS vr1.112 | BLOCK state-1 | BLOCK | -
2026-10-29 22:43:19 | 527652 | E | +1 | -1 | PASS c28923.50 ema100 28962.23 | PASS vr0.997 | PASS state-1 | PASS | TAKEN
2026-10-29 23:30:24 | 527666 | E | +1 | -1 | BLOCK c28955.00 ema100 28948.40 | PASS vr0.993 | BLOCK state+1 | BLOCK | -
2026-10-29 23:45:03 | 527670 | E | +1 | -1 | BLOCK c28968.50 ema100 28947.12 | PASS vr1.059 | BLOCK state+1 | BLOCK | -
2026-10-30 00:30:17 | 527676 | E | +1 | -1 | BLOCK c29013.50 ema100 28948.07 | PASS vr1.137 | BLOCK state+1 | BLOCK | -
2026-10-30 00:53:38 | 527682 | E | +1 | -1 | BLOCK c29031.50 ema100 28954.91 | PASS vr1.003 | BLOCK state+1 | BLOCK | -
2026-10-30 01:07:38 | 527688 | E | +1 | -1 | BLOCK c29040.50 ema100 28961.90 | PASS vr0.950 | BLOCK state+1 | BLOCK | -
2026-10-30 01:45:56 | 527697 | E | -1 | +1 | PASS c28986.50 ema100 28969.92 | PASS vr0.912 | PASS state+1 | PASS | TAKEN
2026-10-30 01:59:31 | 527699 | E | -1 | +1 | BLOCK c28964.00 ema100 28970.38 | PASS vr0.917 | PASS state+1 | BLOCK | -
```
##### trading date 20261102: 0 eligible Asia signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible Asia signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible Asia signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
```
##### trading date 20261105: 0 eligible Asia signals listed (the date has 119 base signals in all sessions; the other 119 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
```
##### trading date 20261106: 77 eligible Asia signals listed (the date has 239 base signals in all sessions; the other 162 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-05 18:02:40 | 529109 | E | +1 | -1 | BLOCK c26713.75 ema100 26674.27 | PASS vr1.134 | BLOCK state+1 | BLOCK | -
2026-11-05 18:10:16 | 529124 | E | -1 | +1 | BLOCK c26524.75 ema100 26661.19 | BLOCK vr1.219 | BLOCK state-1 | BLOCK | -
2026-11-05 18:10:57 | 529126 | E | -1 | +1 | BLOCK c26509.00 ema100 26656.34 | BLOCK vr1.242 | BLOCK state-1 | BLOCK | -
2026-11-05 18:11:27 | 529128 | E | -1 | +1 | BLOCK c26503.75 ema100 26651.07 | BLOCK vr1.208 | BLOCK state-1 | BLOCK | -
2026-11-05 18:12:45 | 529130 | E | -1 | +1 | BLOCK c26493.25 ema100 26645.39 | PASS vr1.135 | BLOCK state-1 | BLOCK | -
2026-11-05 18:17:57 | 529144 | E | -1 | +1 | BLOCK c26451.25 ema100 26621.26 | PASS vr1.044 | BLOCK state-1 | BLOCK | -
2026-11-05 18:19:17 | 529150 | E | -1 | +1 | BLOCK c26367.25 ema100 26602.89 | PASS vr1.113 | BLOCK state-1 | BLOCK | -
2026-11-05 18:23:42 | 529167 | E | +1 | -1 | PASS c26524.75 ema100 26560.35 | PASS vr0.945 | BLOCK state+1 | BLOCK | -
2026-11-05 18:26:10 | 529171 | E | +1 | -1 | BLOCK c26635.00 ema100 26559.00 | PASS vr1.077 | BLOCK state+1 | BLOCK | -
2026-11-05 18:27:49 | 529173 | E | +1 | -1 | BLOCK c26640.25 ema100 26560.66 | BLOCK vr1.205 | BLOCK state+1 | BLOCK | -
2026-11-05 18:37:51 | 529196 | E | -1 | +1 | BLOCK c26472.25 ema100 26557.79 | PASS vr1.166 | BLOCK state-1 | BLOCK | -
2026-11-05 18:38:19 | 529198 | E | -1 | +1 | BLOCK c26467.00 ema100 26554.64 | PASS vr1.087 | BLOCK state-1 | BLOCK | -
2026-11-05 18:45:08 | 529209 | E | +1 | -1 | BLOCK c26619.25 ema100 26553.09 | PASS vr1.010 | BLOCK state+1 | BLOCK | -
2026-11-05 18:50:20 | 529224 | E | -1 | +1 | BLOCK c26524.75 ema100 26556.78 | PASS vr0.848 | PASS state+1 | BLOCK | -
2026-11-05 18:51:36 | 529226 | E | -1 | +1 | BLOCK c26514.25 ema100 26556.03 | PASS vr0.899 | PASS state+1 | BLOCK | -
2026-11-05 18:56:25 | 529237 | E | +1 | -1 | BLOCK c26603.50 ema100 26556.23 | PASS vr0.836 | BLOCK state+1 | BLOCK | -
2026-11-05 18:58:03 | 529241 | E | +1 | -1 | BLOCK c26624.50 ema100 26558.38 | PASS vr0.889 | BLOCK state+1 | BLOCK | -
2026-11-05 18:59:59 | 529243 | E | +1 | -1 | BLOCK c26635.00 ema100 26560.37 | PASS vr0.956 | BLOCK state+1 | BLOCK | -
2026-11-05 19:00:01 | 529245 | E | +1 | -1 | BLOCK c26656.00 ema100 26563.41 | PASS vr0.938 | BLOCK state+1 | BLOCK | -
2026-11-05 19:00:10 | 529247 | E | +1 | -1 | BLOCK c26671.75 ema100 26567.04 | PASS vr0.913 | BLOCK state+1 | BLOCK | -
2026-11-05 19:02:03 | 529251 | E | +1 | -1 | BLOCK c26692.75 ema100 26573.21 | PASS vr0.982 | BLOCK state+1 | BLOCK | -
2026-11-05 19:02:53 | 529253 | E | +1 | -1 | BLOCK c26708.50 ema100 26577.70 | PASS vr0.989 | BLOCK state+1 | BLOCK | -
2026-11-05 19:03:39 | 529255 | E | +1 | -1 | BLOCK c26719.00 ema100 26582.63 | PASS vr0.966 | BLOCK state+1 | BLOCK | -
2026-11-05 19:04:20 | 529257 | E | +1 | -1 | BLOCK c26745.25 ema100 26588.19 | PASS vr0.958 | BLOCK state+1 | BLOCK | -
2026-11-05 19:08:00 | 529263 | E | +1 | -1 | BLOCK c26787.25 ema100 26604.20 | PASS vr1.053 | BLOCK state+1 | BLOCK | -
2026-11-05 19:10:55 | 529267 | E | +1 | -1 | BLOCK c26797.75 ema100 26617.49 | PASS vr1.009 | BLOCK state+1 | BLOCK | -
2026-11-05 19:11:53 | 529269 | E | +1 | -1 | BLOCK c26808.25 ema100 26624.35 | PASS vr0.984 | BLOCK state+1 | BLOCK | -
2026-11-05 19:12:42 | 529271 | E | +1 | -1 | BLOCK c26818.75 ema100 26631.47 | PASS vr0.944 | BLOCK state+1 | BLOCK | -
2026-11-05 19:16:09 | 529275 | E | +1 | -1 | BLOCK c26850.25 ema100 26643.71 | PASS vr1.128 | BLOCK state+1 | BLOCK | -
2026-11-05 19:16:27 | 529277 | E | +1 | -1 | BLOCK c26876.50 ema100 26652.03 | PASS vr1.095 | BLOCK state+1 | BLOCK | -
2026-11-05 19:17:56 | 529279 | E | +1 | -1 | BLOCK c26881.75 ema100 26660.12 | PASS vr1.119 | BLOCK state+1 | BLOCK | -
2026-11-05 19:27:18 | 529295 | E | +1 | -1 | BLOCK c26892.25 ema100 26710.88 | PASS vr0.985 | BLOCK state+1 | BLOCK | -
2026-11-05 19:28:14 | 529297 | E | +1 | -1 | BLOCK c26918.50 ema100 26718.21 | PASS vr0.973 | BLOCK state+1 | BLOCK | -
2026-11-05 19:32:38 | 529303 | E | +1 | -1 | BLOCK c26939.50 ema100 26737.01 | PASS vr1.064 | BLOCK state+1 | BLOCK | -
2026-11-05 19:36:11 | 529307 | E | +1 | -1 | BLOCK c26960.50 ema100 26750.70 | PASS vr1.084 | BLOCK state+1 | BLOCK | -
2026-11-05 19:38:30 | 529309 | E | +1 | -1 | BLOCK c26976.25 ema100 26758.52 | PASS vr1.110 | BLOCK state+1 | BLOCK | -
2026-11-05 19:39:22 | 529311 | E | +1 | -1 | BLOCK c26981.50 ema100 26766.55 | PASS vr1.095 | BLOCK state+1 | BLOCK | -
2026-11-05 19:50:43 | 529324 | E | -1 | +1 | PASS c26850.25 ema100 26801.44 | PASS vr1.008 | BLOCK state-1 | BLOCK | -
2026-11-05 20:04:33 | 529348 | E | -1 | +1 | BLOCK c26818.75 ema100 26829.64 | PASS vr0.880 | BLOCK state-1 | BLOCK | -
2026-11-05 20:05:44 | 529351 | E | +1 | -1 | BLOCK c26913.25 ema100 26831.68 | PASS vr0.980 | PASS state-1 | BLOCK | -
2026-11-05 20:06:05 | 529353 | E | +1 | -1 | BLOCK c26944.75 ema100 26835.20 | PASS vr0.981 | BLOCK state+1 | BLOCK | -
2026-11-05 20:06:29 | 529355 | E | +1 | -1 | BLOCK c26955.25 ema100 26839.40 | PASS vr0.941 | BLOCK state+1 | BLOCK | -
2026-11-05 20:08:04 | 529357 | E | +1 | -1 | BLOCK c26992.00 ema100 26843.65 | PASS vr1.088 | BLOCK state+1 | BLOCK | -
2026-11-05 20:23:07 | 529382 | E | -1 | +1 | BLOCK c26866.00 ema100 26875.15 | PASS vr1.057 | BLOCK state-1 | BLOCK | -
2026-11-05 20:25:32 | 529386 | E | -1 | +1 | BLOCK c26845.00 ema100 26875.53 | PASS vr1.015 | BLOCK state-1 | BLOCK | -
2026-11-05 20:35:01 | 529395 | E | +1 | -1 | BLOCK c26971.00 ema100 26878.79 | BLOCK vr1.225 | BLOCK state+1 | BLOCK | -
2026-11-05 20:53:27 | 529411 | E | +1 | -1 | BLOCK c26986.75 ema100 26892.22 | PASS vr0.978 | BLOCK state+1 | BLOCK | -
2026-11-05 20:55:25 | 529413 | E | +1 | -1 | BLOCK c27007.75 ema100 26895.94 | PASS vr0.972 | BLOCK state+1 | BLOCK | -
2026-11-05 21:03:26 | 529419 | E | +1 | -1 | BLOCK c27039.25 ema100 26903.54 | PASS vr1.159 | BLOCK state+1 | BLOCK | -
2026-11-05 21:13:08 | 529427 | E | +1 | -1 | BLOCK c27070.75 ema100 26920.23 | PASS vr1.075 | BLOCK state+1 | BLOCK | -
2026-11-05 21:22:52 | 529433 | E | +1 | -1 | BLOCK c27112.75 ema100 26935.56 | PASS vr1.082 | BLOCK state+1 | BLOCK | -
2026-11-05 21:23:47 | 529435 | E | +1 | -1 | BLOCK c27123.25 ema100 26942.41 | PASS vr1.023 | BLOCK state+1 | BLOCK | -
2026-11-05 21:25:08 | 529437 | E | +1 | -1 | BLOCK c27128.50 ema100 26949.30 | PASS vr0.963 | BLOCK state+1 | BLOCK | -
2026-11-05 21:30:01 | 529439 | E | +1 | -1 | BLOCK c27133.75 ema100 26955.82 | PASS vr0.966 | BLOCK state+1 | BLOCK | -
2026-11-05 21:38:44 | 529447 | E | +1 | -1 | BLOCK c27139.00 ema100 26978.21 | PASS vr0.970 | BLOCK state+1 | BLOCK | -
2026-11-05 21:53:37 | 529455 | E | +1 | -1 | BLOCK c27154.75 ema100 26995.44 | PASS vr1.003 | BLOCK state+1 | BLOCK | -
2026-11-05 22:14:07 | 529466 | E | -1 | +1 | PASS c27049.75 ema100 27015.47 | PASS vr1.013 | PASS state+1 | PASS | TAKEN
2026-11-05 22:19:53 | 529468 | E | -1 | +1 | PASS c27028.75 ema100 27017.11 | PASS vr1.055 | BLOCK state-1 | BLOCK | -
2026-11-05 22:21:47 | 529470 | E | -1 | +1 | BLOCK c27013.00 ema100 27017.56 | PASS vr1.010 | BLOCK state-1 | BLOCK | -
2026-11-05 22:25:46 | 529474 | E | -1 | +1 | BLOCK c26992.00 ema100 27017.40 | PASS vr0.925 | BLOCK state-1 | BLOCK | -
2026-11-05 22:27:58 | 529476 | E | -1 | +1 | BLOCK c26981.50 ema100 27016.60 | PASS vr0.908 | BLOCK state-1 | BLOCK | -
2026-11-05 22:36:40 | 529486 | E | -1 | +1 | BLOCK c26960.50 ema100 27012.91 | PASS vr0.803 | BLOCK state-1 | BLOCK | -
2026-11-05 22:45:45 | 529492 | E | -1 | +1 | BLOCK c26955.25 ema100 27008.46 | PASS vr0.814 | BLOCK state-1 | BLOCK | -
2026-11-05 22:53:47 | 529497 | E | +1 | -1 | BLOCK c27018.25 ema100 27006.31 | PASS vr0.873 | PASS state-1 | BLOCK | -
2026-11-05 23:01:55 | 529504 | E | -1 | +1 | BLOCK c26950.00 ema100 27002.65 | PASS vr0.951 | BLOCK state-1 | BLOCK | -
2026-11-05 23:05:32 | 529506 | E | -1 | +1 | BLOCK c26923.75 ema100 27000.57 | PASS vr0.985 | BLOCK state-1 | BLOCK | -
2026-11-05 23:32:59 | 529525 | E | +1 | -1 | BLOCK c27002.50 ema100 26991.21 | PASS vr0.927 | PASS state-1 | BLOCK | -
2026-11-05 23:33:37 | 529527 | E | +1 | -1 | BLOCK c27007.75 ema100 26991.45 | PASS vr0.885 | PASS state-1 | BLOCK | -
2026-11-05 23:34:45 | 529529 | E | +1 | -1 | BLOCK c27023.50 ema100 26992.09 | PASS vr0.871 | PASS state-1 | BLOCK | -
2026-11-05 23:48:03 | 529537 | E | +1 | -1 | BLOCK c27028.75 ema100 26993.77 | PASS vr0.837 | PASS state-1 | BLOCK | -
2026-11-05 23:51:11 | 529539 | E | +1 | -1 | BLOCK c27034.00 ema100 26994.94 | PASS vr0.809 | PASS state-1 | BLOCK | -
2026-11-06 00:00:20 | 529543 | E | +1 | -1 | BLOCK c27049.75 ema100 26996.96 | PASS vr0.869 | BLOCK state+1 | BLOCK | -
2026-11-06 00:04:45 | 529545 | E | +1 | -1 | BLOCK c27055.00 ema100 26998.32 | PASS vr0.939 | BLOCK state+1 | BLOCK | -
2026-11-06 00:15:41 | 529552 | E | -1 | +1 | BLOCK c26939.50 ema100 26999.45 | PASS vr0.969 | BLOCK state-1 | BLOCK | -
2026-11-06 00:25:00 | 529554 | E | -1 | +1 | BLOCK c26929.00 ema100 26998.02 | PASS vr1.091 | BLOCK state-1 | BLOCK | -
2026-11-06 00:33:05 | 529556 | E | -1 | +1 | BLOCK c26908.00 ema100 26995.91 | PASS vr1.192 | BLOCK state-1 | BLOCK | -
2026-11-06 01:48:10 | 529583 | E | +1 | -1 | BLOCK c26986.75 ema100 26976.25 | PASS vr1.037 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 60 eligible Asia signals listed (the date has 141 base signals in all sessions; the other 81 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-08 18:00:00 | 530548 | E | -1 | +1 | BLOCK c26873.25 ema100 27139.36 | BLOCK vr1.387 | BLOCK state-1 | BLOCK | -
2026-11-08 18:00:45 | 530556 | E | -1 | +1 | BLOCK c26831.25 ema100 27103.00 | BLOCK vr1.378 | BLOCK state-1 | BLOCK | -
2026-11-08 18:01:07 | 530558 | E | -1 | +1 | BLOCK c26820.75 ema100 27092.64 | BLOCK vr1.322 | BLOCK state-1 | BLOCK | -
2026-11-08 18:03:40 | 530569 | E | +1 | -1 | PASS c26983.50 ema100 27054.59 | BLOCK vr1.247 | BLOCK state+1 | BLOCK | -
2026-11-08 18:04:58 | 530573 | E | +1 | -1 | BLOCK c27062.25 ema100 27050.09 | BLOCK vr1.210 | BLOCK state+1 | BLOCK | -
2026-11-08 18:05:08 | 530575 | E | +1 | -1 | BLOCK c27093.75 ema100 27050.88 | PASS vr1.175 | BLOCK state+1 | BLOCK | -
2026-11-08 18:05:21 | 530577 | E | +1 | -1 | BLOCK c27099.00 ema100 27052.26 | PASS vr1.117 | BLOCK state+1 | BLOCK | -
2026-11-08 18:06:33 | 530585 | E | +1 | -1 | BLOCK c27120.00 ema100 27056.78 | PASS vr1.040 | BLOCK state+1 | BLOCK | -
2026-11-08 18:07:47 | 530587 | E | +1 | -1 | BLOCK c27146.25 ema100 27059.17 | PASS vr1.074 | BLOCK state+1 | BLOCK | -
2026-11-08 18:11:17 | 530595 | E | +1 | -1 | BLOCK c27172.50 ema100 27068.17 | PASS vr1.121 | BLOCK state+1 | BLOCK | -
2026-11-08 18:21:37 | 530607 | E | +1 | -1 | BLOCK c27198.75 ema100 27082.00 | PASS vr1.069 | BLOCK state+1 | BLOCK | -
2026-11-08 18:38:28 | 530624 | E | -1 | +1 | BLOCK c27015.00 ema100 27099.38 | PASS vr1.198 | BLOCK state-1 | BLOCK | -
2026-11-08 18:40:48 | 530626 | E | -1 | +1 | BLOCK c26999.25 ema100 27096.37 | PASS vr1.185 | BLOCK state-1 | BLOCK | -
2026-11-08 18:44:01 | 530630 | E | -1 | +1 | BLOCK c26967.75 ema100 27090.57 | BLOCK vr1.214 | BLOCK state-1 | BLOCK | -
2026-11-08 18:44:15 | 530632 | E | -1 | +1 | BLOCK c26957.25 ema100 27086.16 | PASS vr1.188 | BLOCK state-1 | BLOCK | -
2026-11-08 18:45:47 | 530638 | E | -1 | +1 | BLOCK c26925.75 ema100 27072.23 | PASS vr1.036 | BLOCK state-1 | BLOCK | -
2026-11-08 18:50:20 | 530646 | E | -1 | +1 | BLOCK c26920.50 ema100 27054.85 | PASS vr1.093 | BLOCK state-1 | BLOCK | -
2026-11-08 18:50:30 | 530648 | E | -1 | +1 | BLOCK c26915.25 ema100 27049.78 | PASS vr1.023 | BLOCK state-1 | BLOCK | -
2026-11-08 19:00:07 | 530665 | E | +1 | -1 | PASS c26983.50 ema100 27019.58 | PASS vr0.932 | PASS state-1 | PASS | TAKEN
2026-11-08 19:00:42 | 530667 | E | +1 | -1 | PASS c26994.00 ema100 27017.56 | PASS vr0.985 | PASS state-1 | PASS | -
2026-11-08 19:02:12 | 530672 | E | -1 | +1 | BLOCK c26910.00 ema100 27011.89 | PASS vr1.061 | BLOCK state-1 | BLOCK | -
2026-11-08 19:06:42 | 530685 | E | +1 | -1 | BLOCK c27030.75 ema100 27002.90 | PASS vr0.939 | BLOCK state+1 | BLOCK | -
2026-11-08 19:11:16 | 530693 | E | +1 | -1 | BLOCK c27051.75 ema100 27003.29 | PASS vr0.990 | BLOCK state+1 | BLOCK | -
2026-11-08 19:16:07 | 530703 | E | +1 | -1 | BLOCK c27057.00 ema100 27007.29 | PASS vr0.977 | BLOCK state+1 | BLOCK | -
2026-11-08 19:20:57 | 530710 | E | -1 | +1 | BLOCK c26946.75 ema100 27009.26 | PASS vr1.007 | BLOCK state-1 | BLOCK | -
2026-11-08 19:38:29 | 530736 | E | -1 | +1 | BLOCK c26883.75 ema100 26999.67 | PASS vr1.019 | BLOCK state-1 | BLOCK | -
2026-11-08 19:48:57 | 530749 | E | +1 | -1 | BLOCK c27041.25 ema100 26986.47 | PASS vr1.030 | BLOCK state+1 | BLOCK | -
2026-11-08 19:50:05 | 530751 | E | +1 | -1 | BLOCK c27051.75 ema100 26988.52 | PASS vr0.982 | BLOCK state+1 | BLOCK | -
2026-11-08 19:52:34 | 530753 | E | +1 | -1 | BLOCK c27067.50 ema100 26990.70 | PASS vr1.008 | BLOCK state+1 | BLOCK | -
2026-11-08 19:52:55 | 530755 | E | +1 | -1 | BLOCK c27078.00 ema100 26993.61 | PASS vr0.964 | BLOCK state+1 | BLOCK | -
2026-11-08 19:56:05 | 530759 | E | +1 | -1 | BLOCK c27088.50 ema100 26999.71 | PASS vr0.876 | BLOCK state+1 | BLOCK | -
2026-11-08 19:57:37 | 530761 | E | +1 | -1 | BLOCK c27104.25 ema100 27003.09 | PASS vr0.881 | BLOCK state+1 | BLOCK | -
2026-11-08 20:00:12 | 530763 | E | +1 | -1 | BLOCK c27151.50 ema100 27007.69 | PASS vr0.926 | BLOCK state+1 | BLOCK | -
2026-11-08 20:14:52 | 530776 | E | -1 | +1 | BLOCK c26988.75 ema100 27031.06 | PASS vr1.068 | BLOCK state-1 | BLOCK | -
2026-11-08 20:17:19 | 530778 | E | -1 | +1 | BLOCK c26931.00 ema100 27028.67 | PASS vr1.122 | BLOCK state-1 | BLOCK | -
2026-11-08 20:31:20 | 530796 | E | -1 | +1 | BLOCK c26925.75 ema100 27008.60 | PASS vr0.984 | BLOCK state-1 | BLOCK | -
2026-11-08 20:39:41 | 530799 | E | +1 | -1 | BLOCK c27057.00 ema100 27008.48 | PASS vr1.137 | BLOCK state+1 | BLOCK | -
2026-11-08 20:41:20 | 530801 | E | +1 | -1 | BLOCK c27083.25 ema100 27010.60 | PASS vr1.105 | BLOCK state+1 | BLOCK | -
2026-11-08 20:43:32 | 530803 | E | +1 | -1 | BLOCK c27114.75 ema100 27013.77 | PASS vr1.087 | BLOCK state+1 | BLOCK | -
2026-11-08 20:45:39 | 530805 | E | +1 | -1 | BLOCK c27130.50 ema100 27017.53 | PASS vr1.080 | BLOCK state+1 | BLOCK | -
2026-11-08 20:53:06 | 530807 | E | +1 | -1 | BLOCK c27146.25 ema100 27021.76 | PASS vr1.073 | BLOCK state+1 | BLOCK | -
2026-11-08 20:57:29 | 530809 | E | +1 | -1 | BLOCK c27151.50 ema100 27026.03 | PASS vr1.085 | BLOCK state+1 | BLOCK | -
2026-11-08 21:01:17 | 530811 | E | +1 | -1 | BLOCK c27156.75 ema100 27030.34 | PASS vr1.095 | BLOCK state+1 | BLOCK | -
2026-11-08 21:06:03 | 530813 | E | +1 | -1 | BLOCK c27209.25 ema100 27035.93 | PASS vr1.133 | BLOCK state+1 | BLOCK | -
2026-11-08 21:10:56 | 530817 | E | +1 | -1 | BLOCK c27214.50 ema100 27048.26 | PASS vr1.047 | BLOCK state+1 | BLOCK | -
2026-11-08 21:13:39 | 530819 | E | +1 | -1 | BLOCK c27230.25 ema100 27054.78 | PASS vr1.007 | BLOCK state+1 | BLOCK | -
2026-11-08 21:20:42 | 530821 | E | +1 | -1 | BLOCK c27251.25 ema100 27061.67 | PASS vr1.002 | BLOCK state+1 | BLOCK | -
2026-11-08 21:24:14 | 530823 | E | +1 | -1 | BLOCK c27282.75 ema100 27069.22 | PASS vr1.035 | BLOCK state+1 | BLOCK | -
2026-11-08 21:27:48 | 530825 | E | +1 | -1 | BLOCK c27309.00 ema100 27077.60 | PASS vr1.053 | BLOCK state+1 | BLOCK | -
2026-11-08 21:34:30 | 530829 | E | +1 | -1 | BLOCK c27314.25 ema100 27094.70 | PASS vr0.968 | BLOCK state+1 | BLOCK | -
2026-11-08 22:16:49 | 530848 | E | -1 | +1 | PASS c27235.50 ema100 27148.35 | PASS vr0.817 | PASS state+1 | PASS | TAKEN
2026-11-08 22:24:03 | 530852 | E | -1 | +1 | PASS c27230.25 ema100 27156.14 | PASS vr0.799 | PASS state+1 | PASS | -
2026-11-08 22:34:47 | 530857 | E | +1 | -1 | BLOCK c27288.00 ema100 27165.33 | PASS vr0.849 | BLOCK state+1 | BLOCK | -
2026-11-08 23:00:33 | 530864 | E | -1 | +1 | PASS c27198.75 ema100 27176.37 | PASS vr0.936 | BLOCK state-1 | BLOCK | -
2026-11-09 00:06:24 | 530884 | E | -1 | +1 | BLOCK c27172.50 ema100 27192.93 | PASS vr0.999 | BLOCK state-1 | BLOCK | -
2026-11-09 00:12:06 | 530886 | E | -1 | +1 | BLOCK c27130.50 ema100 27191.61 | PASS vr1.024 | BLOCK state-1 | BLOCK | -
2026-11-09 00:54:26 | 530904 | E | -1 | +1 | BLOCK c27093.75 ema100 27182.09 | PASS vr0.957 | BLOCK state-1 | BLOCK | -
2026-11-09 00:59:40 | 530908 | E | -1 | +1 | BLOCK c27088.50 ema100 27176.19 | PASS vr0.908 | BLOCK state-1 | BLOCK | -
2026-11-09 01:19:51 | 530916 | E | -1 | +1 | BLOCK c27072.75 ema100 27165.71 | PASS vr0.962 | BLOCK state-1 | BLOCK | -
2026-11-09 01:37:50 | 530922 | E | -1 | +1 | BLOCK c27051.75 ema100 27157.83 | PASS vr1.094 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261110: 7 eligible Asia signals listed (the date has 87 base signals in all sessions; the other 80 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 19:06:31 | 531388 | E | +1 | -1 | BLOCK c28104.25 ema100 28012.21 | PASS vr1.040 | BLOCK state+1 | BLOCK | -
2026-11-09 19:54:27 | 531395 | E | -1 | +1 | BLOCK c27972.00 ema100 28016.23 | PASS vr1.108 | BLOCK state-1 | BLOCK | -
2026-11-09 20:12:09 | 531407 | E | -1 | +1 | BLOCK c27931.75 ema100 28013.08 | PASS vr1.134 | BLOCK state-1 | BLOCK | -
2026-11-09 21:18:25 | 531426 | E | +1 | -1 | BLOCK c28041.00 ema100 28008.66 | PASS vr1.004 | PASS state-1 | BLOCK | -
2026-11-09 22:16:39 | 531431 | E | -1 | +1 | BLOCK c27960.50 ema100 28006.35 | PASS vr1.061 | BLOCK state-1 | BLOCK | -
2026-11-09 22:51:02 | 531433 | E | -1 | +1 | BLOCK c27874.25 ema100 28003.29 | PASS vr1.175 | BLOCK state-1 | BLOCK | -
2026-11-10 00:52:58 | 531450 | E | +1 | -1 | BLOCK c28046.75 ema100 27987.19 | PASS vr1.054 | BLOCK state+1 | BLOCK | -
```


## #### TRADE LIST and BAR COUNTS (code/hf/pack_trades_nypm.py; cell e_t120_s120_T0_cd5, row pnf_7; tape chain, 1 lot, IN-SAMPLE dates; entry / exit prices = first tape print at / after the engine fill time, points = engine gross points (entry to exit, trade direction), session 0)

| trading date | bars (all sessions) | bars in book session | base signals (all) | base signals in session | trades taken | note |
|---|---|---|---|---|---|---|
| 20261030 | 700 | 165 | 121 | 28 | 2 |  |
| 20261102 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261103 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261104 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261105 | 862 | 0 | 119 | 0 | 0 |  |
| 20261106 | 1451 | 488 | 239 | 77 | 1 |  |
| 20261109 | 828 | 380 | 141 | 60 | 2 |  |
| 20261110 | 648 | 82 | 87 | 7 | 0 |  |

```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
20261030 | 2026-10-29 22:43:19 | -1 | 2026-10-29 22:43:20.737 | 28910.00 | 2026-10-30 00:51:17.361 | 29030.00 | -120.41 | 527652
20261030 | 2026-10-30 01:45:56 | +1 | 2026-10-30 01:46:00.523 | 28998.00 | 2026-10-30 01:59:59.476 | 28979.50 | -18.66 | 527697
20261106 | 2026-11-05 22:14:07 | +1 | 2026-11-05 22:14:08.998 | 27066.75 | 2026-11-05 23:04:00.363 | 26947.75 | -120.41 | 529466
20261109 | 2026-11-08 19:00:07 | -1 | 2026-11-08 19:00:08.558 | 26959.50 | 2026-11-08 19:52:48.838 | 27081.00 | -120.41 | 530665
20261109 | 2026-11-08 22:16:49 | +1 | 2026-11-08 22:16:52.067 | 27253.50 | 2026-11-09 00:11:46.500 | 27133.50 | -120.41 | 530848
```

