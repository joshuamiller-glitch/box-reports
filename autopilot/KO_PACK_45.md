# KO_PACK_45: V3N0160 (dlt_30 EXACT-SPLIT, levels_vwap_break_63797, filters ema100+vr100_1.2+B_heikin, bracket e_t120_s120_T0_cd5) - Asia V3 exact-positive (EX-PACKS, 2026-12-02; research only)

**EXACT ENGINE (V3B12 = TL3_HF_V3B12, 1 lot, book MF1, fee in, 42 months, P0 to 10-30, in-sample; EX-GATE Asia_GATE_V3C_exact.csv):** P0..P4 +45,564 / +32,800 / +16,219 / +12,953 / +17,099; Aug-Oct 2023 +2,410, Jan-Mar 2025 +2,891; max DD 19,644; worst week 6,684; 42 months +132,766; 944 trades; long share 0.55; all five periods positive True; exact correlation with the baseline mix 0.20.
**Gate (Asia_GATE_PASS_V3.csv):** gate_status PASS, GATE_PASS_FULL = True, GATE_FULL1 = True; volume-clock cell on EXACT-SPLIT run-merged bars (N +-2% held in the gate). BOUNDARY-SENSITIVE: the edge depends on reproducing the builder bar for bar (code below). Rows in this page's vector/signals are local rebuilds (corrected scale, MBO-filled hole days) of the exact-split xR row; tape columns are not shown because the local rows start 2026-08.

## Definitions
Cell: row `dlt_30`, base `LAD_levels_vwap_break_63797_both_WITH`, filter set `ema100+vr100_1.2+B_heikin`, bracket `e_t120_s120_T0_cd5`. Bar row threshold rule for this row: bar closes when |cumulative signed volume| reaches 30 x s_vol(td) contracts (mode 1).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR regenerates this)
#### Builder code and rule (EXACT-SPLIT, run-merged prints)
```
# code/ex_rm/split_build.py (verbatim): prints(), k_split(), the row table and build()
def prints(ts, px, sz, side, iid, key, mode):
    n = len(ts); same = np.r_[False, (key[1:] == key[:-1]) & (iid[1:] == iid[:-1]) & (px[1:] == px[:-1]) & (side[1:] == side[:-1])]
    if mode == 'T': same[:] = False
    s = np.flatnonzero(~same); e = np.r_[s[1:], n] - 1
    sz2 = np.add.reduceat(sz.astype(np.int64), s)
    nxt = np.r_[ts[s[1:]], ts[-1]]; lastin = np.r_[(key[s[1:]] != key[s[:-1]]) | (iid[s[1:]] != iid[s[:-1]]), True]
    known = np.where(lastin, ts[e], nxt)
    return ts[s], known, px[s], sz2, side[s], iid[s], key[s], s
@njit(cache=True)
def k_split(t0s, kts, px, sz, side, iid, key, unit, thr, mode, cap):
    nn = len(px); out = np.zeros((cap, NC), np.int64); nb = 0; opn = False; bidx = 0
    o = h = l = c = 0; vol = 0; n = 0; dlt = 0; t0 = 0; cum = 0.0
    for i in range(nn):
        if i > 0 and (key[i] != key[i-1] or iid[i] != iid[i-1]):
            if opn:
                _emit(out, nb, key[i-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[i-1], kts[i-1], iid[i-1], 1); nb += 1
            opn = False; bidx = 0; cum = 0.0
        rem = sz[i]; p = px[i]; s = side[i]; first = True
        while rem > 0:
            if not opn:
                opn = True; o = p; h = p; l = p; vol = 0; n = 0; dlt = 0; t0 = t0s[i]; cum = 0.0
            if mode == 0: need = int(np.ceil((thr[i] - cum) / unit[i] - 1e-9))
            else:
                if s > 0: need = int(np.ceil(thr[i] - cum - 1e-9))
                elif s < 0: need = int(np.ceil(thr[i] + cum - 1e-9))
                else: need = rem + 1
            if need < 1: need = 1
            take = need if rem >= need else rem
            if p > h: h = p
            if p < l: l = p
            c = p; vol += take; n += 1; dlt += s * take
            if mode == 0: cum += unit[i] * take
            else: cum += s * take
            rem -= take
            if take == need:
                _emit(out, nb, key[i], bidx, o, h, l, c, vol, n, dlt, t0, kts[i], kts[i], iid[i], 0); nb += 1; bidx += 1; opn = False; cum = 0.0
    if opn:
        _emit(out, nb, key[nn-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[nn-1], kts[nn-1], iid[nn-1], 1); nb += 1
    return out[:nb]
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
def build(ym):
    r = BM.month_trades(ym)
    if r is None: return
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
    sc = BM.scales()
    for conv in CONVS:
        t0s, kts, p2, s2, d2, i2, k2, ix0 = prints(ts, px, sz, sd, iid, key, conv)
        tdp = td[ix0]; ix = np.minimum(np.searchsorted(sc['td'], tdp), len(sc['td']) - 1); codep = code[ix0]
        svol = np.zeros(len(p2))
        for cd in range(6):
            m = codep == cd; svol[m] = sc['sess_vol'][cd][ix[m]]
        for nm, fam, P in ROWS:
            if SEL and nm not in SEL: continue
            unit = np.ones(len(p2)); mode = 0
            if fam == 'vol': thr = P * sc['s_vol'][ix]
            elif fam == 'vsess': thr = np.maximum(svol / P, 1.0)
            elif fam == 'dlt': thr = P * sc['s_vol'][ix]; mode = 1
            else: thr = P * 300000.0 * sc['s_dol'][ix]; unit = p2 * 5.0
            thr = thr * JIT
            o = k_split(t0s, kts, p2, s2, d2, i2, k2, unit, thr, mode, len(p2) + 10)
            df = BM.finish(o, nm)
            if df is None: continue
            d = '%s/x%s%s/%s/' % (OUT, conv, ('' if JIT == 1 else 'j%g' % JIT), nm); os.makedirs(d, exist_ok=True); df.to_parquet(d + ym + '.parquet', compression='zstd', index=False)
    print('built', ym, flush=True)
```
- Rule in words (all from the code above): (1) PRINT = D8 run merge: consecutive records with the same price AND the same aggressor side, no time condition, never across a session (sess_id) or contract change; size summed; the merged print's ts = FIRST record; its KNOWN time = the first record of the NEXT print (last print of a session = its own last record). (2) THRESHOLD per print = max(sess_vol(td, session code) / 50, 1.0) contracts, sess_vol = median of the previous 20 corrected stats_sess volumes of THAT session code (>= 5 positive, else nearest valid, bfill/ffill); N_eff = ceil(threshold - 1e-9) contracts remaining. (3) CROSSING PRINT IS SPLIT: need = ceil(thr - cum); if the print's remaining size >= need, take = need: the bar closes with `take` contracts of this print at THIS print's price (high/low/close include that price, delta += side x take, vol += take, n += 1), the REMAINDER (rem - take) opens the NEXT bar at the SAME price and side (o = h = l = p, delta = side x remainder carried into the next bar) and the loop repeats if the remainder alone crosses again; so every full bar holds exactly N_eff contracts. (4) Known time of a closing bar = the known time of the print that carried the closing contracts (xR: the first record of the next print; xT = raw T records: the record's own ts). (5) Resets: cum, open bar and bidx reset at every session or contract change; the unfinished last bar of the session is emitted with part = 1 (known at its last print, never a signal bar). (6) Scale: thresholds change only at the trading-date roll (18:00 ET), from the corrected tables.

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row dlt_30, 311118 bars, row first bar 2026-08-02 18:00:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_vwap_break_63797_both_WITH; filter set ema100+vr100_1.2+B_heikin; mask 262210)
- last PASS signal bar of this run = 307935 (2026-11-12 23:58:47 ET); base signals in eligible Asia bars 1614, pass 664 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3N0160: row dlt_30, trigger trig_levels_vwap / break / {"n": 3, "k": 0.5}, filter set ema100+vr100_1.2+B_heikin
#### Trigger: trig_levels_vwap variant break {"n": 3, "k": 0.5}; WITH (module side traded as emitted)
- trig_levels_vwap.py is a shim to triggers_d/lv_vwap.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['VWAP0__V', 'RVWAP0__V', 'LVWAP0__V', 'YVWAP__V', 'AVPDH__V', 'AVPDL__V', 'WVWAP__V', 'MVWAP__V']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD family D level trigger: vwap. Session (18:00), RTH (09:30), London (02:00), prior-day, weekly, monthly and prior-day-extreme-anchored VWAPs, centre lines."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='vwap'; OWNER='W-GRIDD'; DATA_NEED='none (VWAPs from 1-min typical price x volume of the live chart)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['VWAP0__V','RVWAP0__V','LVWAP0__V','YVWAP__V','AVPDH__V','AVPDL__V','WVWAP__V','MVWAP__V']
signal_fn,state_fn=LB.make(LINES)

def make(line_names, extra=None, leg_lines=None):
    """line_names: list of line store names (raw-price minute arrays, see fd_levels / fd_zones / fd_profile) or callables f(b)->list of arrays."""
    def levels(b):
        out=[]
        for nm in line_names:
            if callable(nm): out+=nm(b)
            elif FC.have(nm): out.append(FC.line_at(b,nm))
        return out
    def _ev(bars,params):
        b=iface.as_arrays(bars)
        var=params['variant']; nat=var.endswith('_native'); base=var.replace('_native','')
        u=FC.unit(b) if nat else np.full(len(b['c']),U0)
        n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool); FIRED=np.full(n,np.nan)
        for L in levels(b):
            lg,sh=FC.level_events(b,L,u,base,params); m=(lg|sh)&np.isnan(FIRED); FIRED[m]=L[m]; LG|=lg; SH|=sh
        b['_fired']=FIRED
        if leg_lines:
            A=FC.line_at(b,leg_lines[0]); Bv=FC.line_at(b,leg_lines[1]); b['_leg']=np.abs(A-Bv)/leg_lines[2]
        return b,LG,SH
    def signal_fn(bars,params):
        b,LG,SH=_ev(bars,params); return FC.events_to_frame(b,LG,SH,fired=b.get('_fired'),leg=b.get('_leg'))
    def state_fn(bars,params):
        b,LG,SH=_ev(bars,params); s=np.zeros(len(LG),np.int8); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); 
        import pandas as pd
        x=pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values; return x.astype(np.int8)
    return signal_fn,state_fn
def decision_s(b):
    """T0 per bar in whole seconds (int64); -1 for bar 0 without t_open."""
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    pc=np.r_[-1,tc[:-1]]
    if 't_open' in b and b['t_open'] is not None:
        to=np.asarray(b['t_open'],dtype=np.int64)//10**9; t0=np.maximum(pc,to)
        t0=np.minimum(t0,tc)       # never later than the bar's own close
    else: t0=pc
    return t0
def line_index(b,maxstale=120):
    """minute-grid index i of the last minute START <= decision time T0 (the line entry at i uses minutes < i only), ok mask."""
    t0=decision_s(b); ts=nq_ts()
    i=np.searchsorted(ts,t0,'right')-1; ok=(i>=0)&(t0>=0)
    i=np.clip(i,0,len(ts)-1); ok&=(t0-ts[i])<=maxstale; return i,ok
def line_at(b,name,maxstale=120):
    """raw-price line value at each bar's decision time (NaN when unavailable)."""
    i,ok=line_index(b,maxstale); a=line(name)
    return np.where(ok,np.asarray(a)[i],np.nan).astype(np.float64)
def unit(b,n=100):
    """bar-native measuring stick: trailing (past-only) median bar range in points, floor 0.5 pt"""
    k=('U',n,len(b['h']),int(b['t_close'][0]),int(b['t_close'][-1]),float(np.sum(b['h'][:64]-b['l'][:64])))
    def f():
        import pandas as pd
        r=pd.Series(b['h']-b['l']); u=r.rolling(n,min_periods=20).median().shift(1).values
        return np.where(np.isfinite(u),np.maximum(u,0.5),np.nan)
    return _load(k,f)
def edge(m):
    m=np.asarray(m,bool).copy(); e=m.copy(); e[1:]&=~m[:-1]; e[0]=False; return e
def shift(x,k,fill=np.nan):
    """x[j-k] aligned to j"""
    y=np.full(len(x),fill,dtype=x.dtype if x.dtype!=bool else bool)
    if k==0: return x.copy()
    y[k:]=x[:-k]; return y
def level_events(b,L,u,variant,p):
    """L = float array (level at each bar's decision time, NaN none). Returns (long_mask,short_mask) of EVENT bars (edge)."""
    o,h,l,c=b['o'],b['h'],b['l'],b['c']; ok=np.isfinite(L)&np.isfinite(u); Ls=np.where(ok,L,0.0)
    pc=shift(c,1,np.nan)
    if variant=='break':
        k=p.get('k',0.0)*u; N=int(p.get('n',1))
        up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
        lu=up.copy(); ld=dn.copy()
        for m in range(1,N):
            lu&=shift(c,m,np.nan)>Ls+k; ld&=shift(c,m,np.nan)<Ls-k
        fu=shift(c,N,np.nan)<=Ls+k; fd=shift(c,N,np.nan)>=Ls-k   # fresh: the bar before the hold sequence was not beyond
        return edge(lu&fu&np.isfinite(shift(c,N,np.nan))),edge(ld&fd&np.isfinite(shift(c,N,np.nan)))
    tol=p.get('tol',0.0)*u
    if variant=='reject':
        body=p.get('conf','close')=='body'
        sh=(pc<Ls)&(h>=Ls-tol)&(c<Ls)&ok; lg=(pc>Ls)&(l<=Ls+tol)&(c>Ls)&ok
        if body: sh&=c<o; lg&=c>o
        return edge(lg),edge(sh)
    M=int(p.get('M',3)); k=p.get('k',0.0)*u
    up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
    if variant=='retest':
        ru=roll_any(edge(up),M); rd=roll_any(edge(dn),M)
        lg=ru&(l<=Ls+tol)&(c>Ls)&(c>=o)&ok; sh=rd&(h>=Ls-tol)&(c<Ls)&(c<=o)&ok
        return edge(lg),edge(sh)
    if variant=='false_break':
        ru=roll_any(up,M); rd=roll_any(dn,M)
        sh=ru&(c<Ls)&ok; lg=rd&(c>Ls)&ok          # failed upside break -> short ; failed downside break -> long
        return edge(lg),edge(sh)
    raise ValueError(variant)
U0=5.0
```
```
# fd_levels.py: the VWAP line builds (verbatim)
# ---- VWAPs (typical price x volume, 1-min), sigma bands; value at minute i uses minutes < i of the anchor period
def vwap_anchored(start_mask):
    pid=np.cumsum(start_mask)
    pv=S(typ*v).groupby(pid).cumsum().values; vv_=S(v).groupby(pid).cumsum().values; p2=S(typ*typ*v).groupby(pid).cumsum().values
    vw=pv/np.maximum(vv_,1e-9); sg=np.sqrt(np.maximum(p2/np.maximum(vv_,1e-9)-vw**2,0))
    def sh(x): y=np.r_[np.nan,x[:-1]]; y[start_mask]=np.nan; return y
    return sh(vw),sh(sg),sh(vv_)
st_day=np.r_[True,np.diff(dayid)!=0]
vw,sg,cv=vwap_anchored(st_day); ok=(tord>=30)&(cv>2000)
put('VWAP0','V',np.where(ok,vw,np.nan))
for k in (1,2,3): put('VWAP%d'%k,'U',np.where(ok,vw+k*sg,np.nan)); put('VWAP%d'%k,'D',np.where(ok,vw-k*sg,np.nan))
st_rth=np.r_[False,(tord[1:]==930)&(tord[:-1]!=930)]; rw,rs,rc=vwap_anchored(st_rth); okr=(tord>=945)&(tord<1320)&(rc>2000)
put('RVWAP0','V',np.where(okr,rw,np.nan))
for k in (1,2): put('RVWAP%d'%k,'U',np.where(okr,rw+k*rs,np.nan)); put('RVWAP%d'%k,'D',np.where(okr,rw-k*rs,np.nan))
st_lon=np.r_[False,(tord[1:]==480)&(tord[:-1]!=480)]; lw,ls_,lc=vwap_anchored(st_lon); okl=(tord>=495)&(tord<1320)&(lc>1000)
put('LVWAP0','V',np.where(okl,lw,np.nan))
for k in (1,2): put('LVWAP%d'%k,'U',np.where(okl,lw+k*ls_,np.nan)); put('LVWAP%d'%k,'D',np.where(okl,lw-k*ls_,np.nan))
wkk=dd.wk.values; st_wk=np.r_[True,wkk[1:]!=wkk[:-1]]; ww,wsg,wc=vwap_anchored(st_wk); put('WVWAP','V',np.where(wc>20000,ww,np.nan))
mok=dd.mo.values; st_mo=np.r_[True,mok[1:]!=mok[:-1]]; mw,msg,mc_=vwap_anchored(st_mo); put('MVWAP','V',np.where(mc_>20000,mw,np.nan))
# anchored at the prior RTH day's high / low bar: anchor minute known the next label day; VWAP from the anchor to now, used for the whole next label day
def anchor_pd(extreme):
    # per-day index of the extreme minute within RTH
    ix=np.full(ndays,-1)
    arr=np.where(rth,(h if extreme=='H' else -l),-np.inf)
    df=pd.DataFrame(dict(d=dayid,a=arr,i=np.arange(n)))
    idx=df.loc[df.groupby('d').a.idxmax(),['d','i']]; 
    ok_=np.isfinite(arr[idx.i.values]); ix[idx.d.values[ok_]]=idx.i.values[ok_]
    return ix
for ex,nm in (('H','AVPDH'),('L','AVPDL')):
    ix=anchor_pd(ex); out=np.full(n,np.nan)
    cpv=np.cumsum(typ*v); cv_=np.cumsum(v)
    for d in range(1,ndays):
```
- Event `break` (n 3, k 0.5, u = 5.0 pt fixed): LONG when the closes of bars j, j-1 .. j-n+1 are all > L + k*u and the close of bar j-n is <= L + k*u (all compared with the SAME bar-j level and u), then edge (first bar of a run); SHORT mirrored with L - k*u; first line with an event = fired.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_heikin.py (verbatim)
"""Heikin-Ashi colour: run = N consecutive same-colour HA candles (event on the Nth bar of a run), flip_after_run = first opposite-colour candle after a run of >= N; each + _native. W-GRIDA.
keys: len (=N candles), width (min HA body in vol units for a candle to set its colour; smaller bodies carry the previous colour)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "heikin"
DEFAULTS = dict(variant="run", len=3, width=0.0)
GRID = {"run": [dict(len=n, width=w) for n in (2, 3, 4, 5) for w in (0.0, 0.1, 0.25)],
        "flip_after_run": [dict(len=n, width=w) for n in (2, 3, 4, 6, 8) for w in (0.0, 0.1, 0.25)]}
GRID["run_native"] = [dict(p) for p in GRID["run"]]; GRID["flip_after_run_native"] = [dict(p) for p in GRID["flip_after_run"]]
GRID_AXES = ("len", "width")
def _ev(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; w = float(params["width"])
    thr = w * tc.vol(bars, b, v, 14) if w > 0 else np.zeros(len(b["c"]))
    col = tc.ha_colour(b["o"], b["h"], b["l"], b["c"], thr)
    return b, tc.run_events(col, int(params["len"]), v.startswith("flip"))
def state_fn(bars, params): return _ev(bars, params)[1][0]
def signal_fn(bars, params):
    b, (st, ev) = _ev(bars, params); return ind.to_frame(ev == 1, ev == -1, b["t_close"])

# ind.to_frame (verbatim)
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
# trend_common.ha_colour (verbatim)
@nb.njit(cache=True)
def ha_colour(o, h, l, c, thr):
    """Heikin-Ashi colour stream with hysteresis: colour = sign(hac-hao) if |body| >= thr[i] else carry previous (0 at start / NaN thr -> 0 carry)."""
    n = len(o); col = np.zeros(n, np.int8); ho = (o[0] + c[0]) / 2.0; pc_ = (o[0] + h[0] + l[0] + c[0]) / 4.0; cur = 0
    for i in range(n):
        hc = (o[i] + h[i] + l[i] + c[i]) / 4.0
        if i > 0: ho = (ho + pc_) / 2.0
        pc_ = hc; b = hc - ho
        if not np.isnan(thr[i]) and abs(b) >= thr[i] and b != 0.0: cur = 1 if b > 0 else -1
        col[i] = cur
    return col
# trend_common.run_events (verbatim)
@nb.njit(cache=True)
def run_events(col, N, after_run):
    """returns state array (+1/-1/0, held from last event) and event flags.
    after_run=False: event when colour has held N consecutive bars (run length == N), colour after a change.
    after_run=True : event on the first bar of a new colour when the previous run was >= N."""
    n = len(col); st = np.zeros(n, np.int8); ev = np.zeros(n, np.int8); r = 0; cur = 0
    for i in range(n):
        if i == 0 or col[i] == col[i - 1]: r += 1
        else:
            if after_run and col[i - 1] != 0 and r >= N and col[i] != 0: ev[i] = col[i]
            r = 1
        if (not after_run) and r == N and col[i] != 0: ev[i] = col[i]
        if ev[i] != 0: cur = ev[i]
        st[i] = cur
    return st, ev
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
# session end used for the 'flat at 02:00 ET' exit: gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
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
- Flat at 02:00 ET: end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 6, 18. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_heikin | VWAP0 | RVWAP0 | LVWAP0 | YVWAP | AVPDH | AVPDL | WVWAP | MVWAP | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
307876 | 2026-11-12 22:45:44 | 28410.25 | 28413.00 | 28400.75 | 28411.00 | 209 | 35 | 0 | 28511.58 | 28468.40 | 12.974 | 11.627 | 9.884 | 1.116 | 1.313 | 1 | 28511.84 | . | . | 28394.44 | 28458.52 | 28408.19 | 28046.51 | 27721.63 | . | 0 | 0 | 0 | 0 | L0S0
307877 | 2026-11-12 22:50:00 | 28411.50 | 28418.00 | 28401.75 | 28401.75 | 461 | -35 | 0 | 28510.62 | 28467.08 | 13.208 | 11.673 | 9.892 | 1.131 | 1.335 | 1 | 28511.45 | . | . | 28394.44 | 28458.49 | 28408.19 | 28046.53 | 27721.66 | . | 0 | 0 | 0 | 0 | L0S0
307878 | 2026-11-12 22:51:02 | 28401.50 | 28404.00 | 28398.50 | 28398.50 | 85 | -35 | 0 | 28510.43 | 28465.72 | 12.657 | 11.611 | 9.886 | 1.090 | 1.280 | 1 | 28510.42 | . | . | 28394.44 | 28458.41 | 28408.19 | 28046.60 | 27721.74 | . | 0 | 0 | 0 | 0 | L0S0
307879 | 2026-11-12 22:51:07 | 28398.50 | 28398.50 | 28393.25 | 28393.25 | 41 | -35 | 0 | 28510.34 | 28464.29 | 12.128 | 11.548 | 9.880 | 1.050 | 1.227 | 1 | 28510.21 | . | . | 28394.44 | 28458.40 | 28408.19 | 28046.61 | 27721.76 | AVPDL__V | 0 | 1 | -1 | -1 | L0S0
307880 | 2026-11-12 22:51:24 | 28393.25 | 28394.75 | 28388.50 | 28389.50 | 77 | -35 | 0 | 28510.16 | 28462.80 | 11.708 | 11.495 | 9.876 | 1.019 | 1.186 | -1 | 28510.21 | . | . | 28394.44 | 28458.40 | 28408.19 | 28046.61 | 27721.76 | . | 0 | 0 | 0 | 0 | L0S1
307881 | 2026-11-12 22:51:43 | 28389.00 | 28389.25 | 28383.50 | 28383.50 | 85 | -35 | 0 | 28509.95 | 28461.23 | 11.300 | 11.440 | 9.871 | 0.988 | 1.145 | -1 | 28510.21 | . | . | 28394.44 | 28458.40 | 28408.19 | 28046.61 | 27721.76 | . | 0 | 0 | 0 | 0 | L0S1
307882 | 2026-11-12 22:51:52 | 28383.25 | 28383.25 | 28376.00 | 28376.00 | 91 | -35 | 0 | 28509.71 | 28459.55 | 11.029 | 11.400 | 9.868 | 0.967 | 1.118 | -1 | 28510.21 | . | . | 28394.44 | 28458.40 | 28408.19 | 28046.61 | 27721.76 | YVWAP__V | 0 | 1 | -1 | -1 | L0S1
307883 | 2026-11-12 22:54:12 | 28375.75 | 28378.50 | 28360.25 | 28360.25 | 427 | -35 | 0 | 28508.50 | 28457.58 | 11.545 | 11.469 | 9.879 | 1.007 | 1.169 | -1 | 28510.21 | . | . | 28394.44 | 28458.40 | 28408.19 | 28046.61 | 27721.76 | . | 0 | 0 | 0 | 0 | L0S1
307884 | 2026-11-12 22:55:59 | 28359.75 | 28374.25 | 28354.00 | 28354.00 | 323 | -35 | 0 | 28507.57 | 28455.53 | 12.167 | 11.557 | 9.892 | 1.053 | 1.230 | -1 | 28508.40 | . | . | 28394.44 | 28458.22 | 28408.15 | 28046.69 | 27721.86 | . | 0 | 0 | 0 | 0 | L0S1
307885 | 2026-11-12 22:59:45 | 28354.25 | 28369.25 | 28350.25 | 28359.75 | 499 | -35 | 0 | 28506.14 | 28453.63 | 12.655 | 11.631 | 9.903 | 1.088 | 1.278 | -1 | 28507.84 | . | . | 28394.44 | 28458.16 | 28408.14 | 28046.71 | 27721.89 | . | 0 | 0 | 0 | 0 | L0S1
307886 | 2026-11-12 23:00:01 | 28359.50 | 28361.00 | 28350.00 | 28350.00 | 73 | -35 | 0 | 28505.92 | 28451.58 | 12.536 | 11.625 | 9.904 | 1.078 | 1.266 | -1 | 28506.21 | . | . | 28394.44 | 28457.99 | 28408.09 | 28046.77 | 27721.98 | . | 0 | 0 | 0 | 0 | L0S1
307887 | 2026-11-12 23:00:19 | 28350.00 | 28354.25 | 28342.00 | 28342.50 | 131 | -35 | 0 | 28505.52 | 28449.42 | 12.516 | 11.631 | 9.907 | 1.076 | 1.263 | -1 | 28505.80 | . | . | 28394.44 | 28457.94 | 28408.08 | 28046.79 | 27722.00 | . | 0 | 0 | 0 | 0 | L0S1
307888 | 2026-11-12 23:00:22 | 28342.25 | 28342.25 | 28335.75 | 28335.75 | 39 | -35 | 0 | 28505.39 | 28447.17 | 12.104 | 11.582 | 9.903 | 1.045 | 1.222 | -1 | 28505.80 | . | . | 28394.44 | 28457.94 | 28408.08 | 28046.79 | 27722.00 | . | 0 | 0 | 0 | 0 | L0S1
307889 | 2026-11-12 23:00:50 | 28335.75 | 28345.75 | 28334.00 | 28334.00 | 133 | -35 | 0 | 28504.97 | 28444.93 | 12.079 | 11.584 | 9.906 | 1.043 | 1.219 | -1 | 28505.80 | . | . | 28394.44 | 28457.94 | 28408.08 | 28046.79 | 27722.00 | . | 0 | 0 | 0 | 0 | L0S1
307890 | 2026-11-12 23:02:24 | 28334.00 | 28336.00 | 28316.75 | 28316.75 | 461 | -35 | 0 | 28503.37 | 28442.39 | 12.591 | 11.661 | 9.917 | 1.080 | 1.270 | -1 | 28505.80 | . | . | 28394.44 | 28457.94 | 28408.08 | 28046.79 | 27722.00 | . | 0 | 0 | 0 | 0 | L0S1
307891 | 2026-11-12 23:03:07 | 28316.75 | 28331.50 | 28315.25 | 28331.50 | 221 | 35 | 0 | 28502.63 | 28440.19 | 12.852 | 11.706 | 9.925 | 1.098 | 1.295 | -1 | 28503.88 | . | . | 28394.44 | 28457.71 | 28408.00 | 28046.85 | 27722.08 | . | 0 | 0 | 0 | 0 | L0S1
307892 | 2026-11-12 23:04:05 | 28331.50 | 28350.00 | 28327.75 | 28350.00 | 269 | 35 | 0 | 28501.81 | 28438.41 | 13.524 | 11.812 | 9.941 | 1.145 | 1.360 | -1 | 28502.72 | . | . | 28394.44 | 28457.57 | 28407.95 | 28046.88 | 27722.13 | . | 0 | 0 | 0 | 0 | L0S1
307893 | 2026-11-12 23:04:08 | 28348.75 | 28355.00 | 28348.25 | 28354.50 | 45 | 35 | 0 | 28501.69 | 28436.75 | 13.040 | 11.761 | 9.937 | 1.109 | 1.312 | -1 | 28501.70 | . | . | 28394.44 | 28457.45 | 28407.91 | 28046.91 | 27722.18 | . | 0 | 0 | 0 | 0 | L0S1
307894 | 2026-11-12 23:04:17 | 28354.50 | 28357.75 | 28351.75 | 28356.25 | 67 | 35 | 0 | 28501.50 | 28435.15 | 12.537 | 11.704 | 9.932 | 1.071 | 1.262 | 1 | 28501.70 | . | . | 28394.44 | 28457.45 | 28407.91 | 28046.91 | 27722.18 | . | 0 | 0 | 0 | 0 | L0S0
307895 | 2026-11-12 23:04:25 | 28356.50 | 28364.00 | 28355.50 | 28364.00 | 69 | 35 | 0 | 28501.32 | 28433.74 | 12.249 | 11.672 | 9.930 | 1.049 | 1.234 | 1 | 28501.70 | . | . | 28394.44 | 28457.45 | 28407.91 | 28046.91 | 27722.18 | . | 0 | 0 | 0 | 0 | L0S0
307896 | 2026-11-12 23:04:31 | 28364.25 | 28367.00 | 28361.75 | 28362.50 | 63 | -35 | 0 | 28501.16 | 28432.33 | 11.749 | 11.607 | 9.924 | 1.012 | 1.184 | 1 | 28501.70 | . | . | 28394.44 | 28457.45 | 28407.91 | 28046.91 | 27722.18 | . | 0 | 0 | 0 | 0 | L0S0
307897 | 2026-11-12 23:06:02 | 28362.50 | 28373.00 | 28352.00 | 28359.75 | 285 | -35 | 0 | 28500.41 | 28430.90 | 12.410 | 11.701 | 9.938 | 1.061 | 1.249 | 1 | 28501.70 | . | . | 28394.44 | 28457.45 | 28407.91 | 28046.91 | 27722.18 | . | 0 | 0 | 0 | 0 | L0S0
307898 | 2026-11-12 23:06:33 | 28359.50 | 28360.00 | 28348.75 | 28350.25 | 125 | -35 | 0 | 28500.07 | 28429.30 | 12.327 | 11.697 | 9.940 | 1.054 | 1.240 | 1 | 28500.29 | . | . | 28394.44 | 28457.29 | 28407.86 | 28046.97 | 27722.25 | . | 0 | 0 | 0 | 0 | L0S0
307899 | 2026-11-12 23:06:33 | 28350.00 | 28351.25 | 28349.00 | 28351.25 | 49 | 35 | 0 | 28499.93 | 28427.75 | 11.607 | 11.602 | 9.930 | 1.000 | 1.169 | 1 | 28500.29 | . | . | 28394.44 | 28457.29 | 28407.86 | 28046.97 | 27722.25 | . | 0 | 0 | 0 | 0 | L0S0
307900 | 2026-11-12 23:07:51 | 28351.25 | 28360.25 | 28343.25 | 28343.25 | 241 | -35 | 0 | 28499.26 | 28426.08 | 11.992 | 11.656 | 9.939 | 1.029 | 1.207 | -1 | 28500.29 | . | . | 28394.44 | 28457.29 | 28407.86 | 28046.97 | 27722.25 | . | 0 | 0 | 0 | 0 | L0S1
307901 | 2026-11-12 23:08:24 | 28343.00 | 28346.00 | 28335.00 | 28336.25 | 115 | -35 | 0 | 28498.91 | 28424.30 | 11.921 | 11.650 | 9.940 | 1.023 | 1.199 | -1 | 28499.54 | . | . | 28394.44 | 28457.20 | 28407.84 | 28047.00 | 27722.29 | . | 0 | 0 | 0 | 0 | L0S1
307902 | 2026-11-12 23:09:11 | 28336.25 | 28341.25 | 28327.50 | 28341.25 | 153 | 35 | 0 | 28498.46 | 28422.66 | 12.052 | 11.671 | 9.945 | 1.033 | 1.212 | -1 | 28498.90 | . | . | 28394.44 | 28457.12 | 28407.81 | 28047.02 | 27722.33 | . | 0 | 0 | 0 | 0 | L0S1
307903 | 2026-11-12 23:10:48 | 28341.50 | 28344.50 | 28330.50 | 28344.25 | 147 | 35 | 0 | 28498.03 | 28421.10 | 12.191 | 11.694 | 9.950 | 1.043 | 1.225 | -1 | 28498.41 | . | . | 28394.44 | 28457.06 | 28407.79 | 28047.04 | 27722.35 | . | 0 | 0 | 0 | 0 | L0S1
307904 | 2026-11-12 23:15:43 | 28343.75 | 28357.75 | 28334.00 | 28357.75 | 499 | 35 | 0 | 28496.68 | 28419.85 | 13.017 | 11.815 | 9.967 | 1.102 | 1.306 | -1 | 28498.09 | . | . | 28394.44 | 28457.02 | 28407.78 | 28047.05 | 27722.37 | . | 0 | 0 | 0 | 0 | L0S1
307905 | 2026-11-12 23:15:45 | 28358.00 | 28359.75 | 28357.75 | 28359.50 | 39 | 35 | 0 | 28496.58 | 28418.65 | 12.230 | 11.716 | 9.957 | 1.044 | 1.228 | -1 | 28496.73 | . | . | 28394.44 | 28456.85 | 28407.72 | 28047.10 | 27722.44 | . | 0 | 0 | 0 | 0 | L0S1
307906 | 2026-11-12 23:16:56 | 28359.75 | 28365.75 | 28341.00 | 28341.00 | 225 | -35 | 0 | 28495.98 | 28417.12 | 13.124 | 11.847 | 9.976 | 1.108 | 1.316 | 1 | 28496.73 | . | . | 28394.44 | 28456.85 | 28407.72 | 28047.10 | 27722.44 | . | 0 | 0 | 0 | 0 | L0S0
307907 | 2026-11-12 23:21:20 | 28341.00 | 28371.75 | 28339.50 | 28371.75 | 565 | 35 | 0 | 28494.61 | 28416.22 | 14.490 | 12.051 | 10.004 | 1.202 | 1.449 | 1 | 28496.15 | . | . | 28394.44 | 28456.78 | 28407.70 | 28047.12 | 27722.47 | . | 0 | 0 | 0 | 0 | L0S0
307908 | 2026-11-12 23:21:22 | 28372.00 | 28374.75 | 28370.25 | 28374.75 | 45 | 35 | 0 | 28494.51 | 28415.40 | 13.777 | 11.975 | 9.997 | 1.150 | 1.378 | 1 | 28494.53 | . | . | 28394.44 | 28456.58 | 28407.64 | 28047.19 | 27722.56 | . | 0 | 0 | 0 | 0 | L0S0
307909 | 2026-11-12 23:22:16 | 28374.50 | 28379.00 | 28370.50 | 28376.50 | 195 | 35 | 0 | 28494.09 | 28414.63 | 13.400 | 11.941 | 9.995 | 1.122 | 1.341 | 1 | 28494.53 | . | . | 28394.44 | 28456.58 | 28407.64 | 28047.19 | 27722.56 | . | 0 | 0 | 0 | 0 | L0S0
307910 | 2026-11-12 23:23:15 | 28376.50 | 28376.50 | 28360.50 | 28362.25 | 117 | -35 | 0 | 28493.83 | 28413.59 | 13.585 | 11.981 | 10.002 | 1.134 | 1.358 | 1 | 28493.99 | . | . | 28394.44 | 28456.51 | 28407.63 | 28047.22 | 27722.60 | . | 0 | 0 | 0 | 0 | L0S0
307911 | 2026-11-12 23:23:52 | 28360.25 | 28361.75 | 28354.00 | 28354.00 | 93 | -35 | 0 | 28493.60 | 28412.41 | 13.204 | 11.944 | 10.000 | 1.106 | 1.320 | 1 | 28493.60 | . | . | 28394.44 | 28456.47 | 28407.62 | 28047.24 | 27722.62 | . | 0 | 0 | 0 | 0 | L0S0
307912 | 2026-11-12 23:25:00 | 28354.00 | 28363.75 | 28350.00 | 28350.00 | 133 | -35 | 0 | 28493.27 | 28411.17 | 13.243 | 11.962 | 10.005 | 1.107 | 1.324 | -1 | 28493.60 | . | . | 28394.44 | 28456.47 | 28407.62 | 28047.24 | 27722.62 | . | 0 | 0 | 0 | 0 | L0S1
307913 | 2026-11-12 23:28:33 | 28350.00 | 28375.00 | 28349.50 | 28375.00 | 351 | 35 | 0 | 28492.48 | 28410.46 | 14.119 | 12.097 | 10.024 | 1.167 | 1.408 | -1 | 28493.07 | . | . | 28394.44 | 28456.40 | 28407.60 | 28047.26 | 27722.66 | . | 0 | 0 | 0 | 0 | L0S1
307914 | 2026-11-12 23:28:56 | 28375.00 | 28379.75 | 28371.75 | 28379.75 | 71 | 35 | 0 | 28492.34 | 28409.85 | 13.682 | 12.056 | 10.022 | 1.135 | 1.365 | -1 | 28492.35 | . | . | 28394.44 | 28456.31 | 28407.57 | 28047.29 | 27722.70 | . | 0 | 0 | 0 | 0 | L0S1
307915 | 2026-11-12 23:31:14 | 28379.50 | 28381.75 | 28362.00 | 28365.75 | 195 | -35 | 0 | 28491.92 | 28408.98 | 14.115 | 12.133 | 10.034 | 1.163 | 1.407 | 1 | 28492.35 | . | . | 28394.44 | 28456.31 | 28407.57 | 28047.29 | 27722.70 | . | 0 | 0 | 0 | 0 | L0S0
307916 | 2026-11-12 23:31:16 | 28365.75 | 28366.25 | 28360.00 | 28360.00 | 45 | -35 | 0 | 28491.82 | 28408.01 | 13.553 | 12.074 | 10.029 | 1.122 | 1.351 | 1 | 28491.68 | . | . | 28394.44 | 28456.22 | 28407.55 | 28047.33 | 27722.75 | . | 0 | 0 | 0 | 0 | L0S0
307917 | 2026-11-12 23:32:40 | 28359.50 | 28379.25 | 28358.00 | 28379.25 | 137 | 35 | 0 | 28491.53 | 28407.44 | 14.103 | 12.166 | 10.043 | 1.159 | 1.404 | 1 | 28491.68 | . | . | 28394.44 | 28456.22 | 28407.55 | 28047.33 | 27722.75 | . | 0 | 0 | 0 | 0 | L0S0
307918 | 2026-11-12 23:32:44 | 28378.75 | 28384.75 | 28378.75 | 28384.75 | 43 | 35 | 0 | 28491.45 | 28406.99 | 13.524 | 12.104 | 10.038 | 1.117 | 1.347 | 1 | 28491.40 | . | . | 28394.44 | 28456.19 | 28407.54 | 28047.34 | 27722.77 | . | 0 | 0 | 0 | 0 | L0S0
307919 | 2026-11-12 23:37:55 | 28384.75 | 28387.00 | 28373.75 | 28377.75 | 487 | -35 | 0 | 28490.50 | 28406.41 | 13.505 | 12.116 | 10.042 | 1.115 | 1.345 | 1 | 28491.40 | . | . | 28394.44 | 28456.19 | 28407.54 | 28047.34 | 27722.77 | . | 0 | 0 | 0 | 0 | L0S0
307920 | 2026-11-12 23:39:09 | 28377.00 | 28383.25 | 28374.50 | 28377.75 | 85 | 35 | 0 | 28490.33 | 28405.84 | 13.165 | 12.082 | 10.040 | 1.090 | 1.311 | 1 | 28490.40 | . | . | 28394.44 | 28456.07 | 28407.52 | 28047.40 | 27722.85 | . | 0 | 0 | 0 | 0 | L0S0
307921 | 2026-11-12 23:40:05 | 28377.75 | 28378.25 | 28366.75 | 28366.75 | 63 | -35 | 0 | 28490.20 | 28405.07 | 13.046 | 12.076 | 10.042 | 1.080 | 1.299 | 1 | 28490.05 | . | . | 28394.44 | 28456.03 | 28407.51 | 28047.43 | 27722.88 | . | 0 | 0 | 0 | 0 | L0S0
307922 | 2026-11-12 23:40:37 | 28366.50 | 28368.25 | 28357.00 | 28357.00 | 111 | -35 | 0 | 28489.95 | 28404.12 | 12.918 | 12.068 | 10.044 | 1.070 | 1.286 | 1 | 28489.93 | . | . | 28394.44 | 28456.01 | 28407.50 | 28047.43 | 27722.88 | . | 0 | 0 | 0 | 0 | L0S0
307923 | 2026-11-12 23:41:21 | 28357.00 | 28362.25 | 28355.00 | 28355.00 | 121 | -35 | 0 | 28489.68 | 28403.14 | 12.513 | 12.020 | 10.040 | 1.041 | 1.246 | -1 | 28489.93 | . | . | 28394.44 | 28456.01 | 28407.50 | 28047.43 | 27722.88 | . | 0 | 0 | 0 | 0 | L0S1
307924 | 2026-11-12 23:43:54 | 28355.00 | 28364.50 | 28349.50 | 28364.50 | 313 | 35 | 0 | 28488.98 | 28402.38 | 12.691 | 12.050 | 10.046 | 1.053 | 1.263 | -1 | 28489.56 | . | . | 28394.44 | 28455.96 | 28407.49 | 28047.45 | 27722.91 | . | 0 | 0 | 0 | 0 | L0S1
307925 | 2026-11-12 23:46:27 | 28365.25 | 28374.75 | 28353.75 | 28374.75 | 239 | 35 | 0 | 28488.48 | 28401.83 | 13.284 | 12.139 | 10.060 | 1.094 | 1.320 | -1 | 28488.92 | . | . | 28394.44 | 28455.88 | 28407.46 | 28047.48 | 27722.95 | . | 0 | 0 | 0 | 0 | L0S1
307926 | 2026-11-12 23:46:47 | 28374.75 | 28380.50 | 28374.75 | 28380.50 | 57 | 35 | 0 | 28488.37 | 28401.41 | 12.746 | 12.075 | 10.055 | 1.056 | 1.268 | -1 | 28488.32 | . | . | 28394.44 | 28455.80 | 28407.44 | 28047.51 | 27722.99 | . | 0 | 0 | 0 | 0 | L0S1
307927 | 2026-11-12 23:47:09 | 28380.50 | 28381.75 | 28367.25 | 28367.25 | 63 | -35 | 0 | 28488.25 | 28400.73 | 12.871 | 12.100 | 10.060 | 1.064 | 1.279 | 1 | 28488.32 | . | . | 28394.44 | 28455.80 | 28407.44 | 28047.51 | 27722.99 | . | 0 | 0 | 0 | 0 | L0S0
307928 | 2026-11-12 23:50:51 | 28368.25 | 28384.00 | 28363.25 | 28380.50 | 223 | 35 | 0 | 28487.82 | 28400.33 | 13.434 | 12.186 | 10.074 | 1.102 | 1.334 | 1 | 28488.01 | . | . | 28394.44 | 28455.76 | 28407.43 | 28047.53 | 27723.02 | . | 0 | 0 | 0 | 0 | L0S0
307929 | 2026-11-12 23:51:13 | 28379.50 | 28386.75 | 28374.75 | 28386.75 | 85 | 35 | 0 | 28487.67 | 28400.06 | 13.332 | 12.184 | 10.076 | 1.094 | 1.323 | 1 | 28487.61 | . | . | 28394.44 | 28455.70 | 28407.42 | 28047.55 | 27723.04 | . | 0 | 0 | 0 | 0 | L0S0
307930 | 2026-11-12 23:51:14 | 28386.75 | 28392.50 | 28386.75 | 28392.50 | 37 | 35 | 0 | 28487.61 | 28399.91 | 12.790 | 12.120 | 10.071 | 1.055 | 1.270 | 1 | 28487.42 | . | . | 28394.44 | 28455.68 | 28407.41 | 28047.56 | 27723.06 | . | 0 | 0 | 0 | 0 | L0S0
307931 | 2026-11-12 23:51:17 | 28392.75 | 28395.00 | 28390.00 | 28392.50 | 55 | 35 | 0 | 28487.52 | 28399.77 | 12.234 | 12.049 | 10.064 | 1.015 | 1.216 | 1 | 28487.42 | . | . | 28394.44 | 28455.68 | 28407.41 | 28047.56 | 27723.06 | . | 0 | 0 | 0 | 0 | L0S0
307932 | 2026-11-12 23:51:42 | 28391.50 | 28396.25 | 28389.50 | 28392.75 | 97 | -35 | 0 | 28487.37 | 28399.63 | 11.842 | 11.996 | 10.060 | 0.987 | 1.177 | 1 | 28487.42 | . | . | 28394.44 | 28455.68 | 28407.41 | 28047.56 | 27723.06 | . | 0 | 0 | 0 | 0 | L0S0
307933 | 2026-11-12 23:57:01 | 28392.25 | 28399.50 | 28378.75 | 28382.50 | 507 | 35 | 0 | 28486.51 | 28399.29 | 12.478 | 12.083 | 10.074 | 1.033 | 1.239 | 1 | 28487.42 | . | . | 28394.44 | 28455.68 | 28407.41 | 28047.56 | 27723.06 | . | 0 | 0 | 0 | 0 | L0S0
307934 | 2026-11-12 23:57:41 | 28381.25 | 28381.25 | 28367.75 | 28367.75 | 117 | -35 | 0 | 28486.29 | 28398.66 | 12.641 | 12.110 | 10.079 | 1.044 | 1.254 | 1 | 28486.22 | . | . | 28394.44 | 28455.53 | 28407.39 | 28047.65 | 27723.18 | . | 0 | 0 | 0 | 0 | L0S0
307935 | 2026-11-12 23:58:47 | 28368.75 | 28370.00 | 28355.50 | 28366.50 | 239 | 35 | 0 | 28485.80 | 28398.03 | 12.773 | 12.134 | 10.085 | 1.053 | 1.267 | -1 | 28486.22 | . | . | 28394.44 | 28455.53 | 28407.39 | 28047.65 | 27723.18 | YVWAP__V | 0 | 1 | -1 | -1 | L0S1
```



## SPEC 1732Z (V3N0160; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (NT8 tick files), EXACT-SPLIT run-merged rows.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `dlt_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 60 eligible Asia signals listed (the date has 267 base signals in all sessions; the other 207 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_heikin (value) | ALL | TAKEN
2026-11-05 18:04:25 | 290686 | E | -1 | -1 | PASS c26610.50 ema100 26647.51 | BLOCK vr1.700 | BLOCK state+1 | BLOCK | -
2026-11-05 18:32:04 | 290796 | E | +1 | +1 | PASS c26588.75 ema100 26548.07 | PASS vr1.177 | BLOCK state-1 | BLOCK | -
2026-11-05 18:37:06 | 290802 | E | -1 | -1 | PASS c26527.00 ema100 26549.94 | BLOCK vr1.433 | PASS state-1 | BLOCK | -
2026-11-05 18:43:01 | 290815 | E | +1 | +1 | PASS c26564.75 ema100 26540.47 | BLOCK vr1.230 | PASS state+1 | BLOCK | -
2026-11-05 18:55:08 | 290833 | E | +1 | +1 | PASS c26565.75 ema100 26548.39 | BLOCK vr1.335 | BLOCK state-1 | BLOCK | -
2026-11-05 19:00:47 | 290850 | E | -1 | -1 | BLOCK c26627.25 ema100 26567.94 | PASS vr1.151 | BLOCK state+1 | BLOCK | -
2026-11-05 19:01:48 | 290855 | E | +1 | +1 | PASS c26688.50 ema100 26577.08 | PASS vr1.060 | PASS state+1 | PASS | TAKEN
2026-11-05 19:34:52 | 290958 | E | +1 | +1 | PASS c26947.00 ema100 26810.21 | PASS vr1.077 | PASS state+1 | PASS | TAKEN
2026-11-05 19:36:40 | 290964 | E | -1 | -1 | BLOCK c26948.50 ema100 26825.47 | PASS vr1.023 | BLOCK state+1 | BLOCK | -
2026-11-05 19:38:30 | 290967 | E | +1 | +1 | PASS c26962.25 ema100 26833.89 | PASS vr0.979 | PASS state+1 | PASS | -
2026-11-05 19:40:53 | 290974 | E | -1 | -1 | BLOCK c26947.75 ema100 26850.85 | PASS vr0.913 | PASS state-1 | BLOCK | -
2026-11-05 19:43:05 | 290980 | E | -1 | -1 | BLOCK c26930.00 ema100 26862.26 | PASS vr0.852 | PASS state-1 | BLOCK | -
2026-11-05 19:43:52 | 290985 | E | -1 | -1 | BLOCK c26950.00 ema100 26870.34 | PASS vr0.765 | BLOCK state+1 | BLOCK | -
2026-11-05 19:46:06 | 290997 | E | -1 | -1 | BLOCK c26900.00 ema100 26882.20 | PASS vr0.713 | PASS state-1 | BLOCK | -
2026-11-05 19:55:03 | 291021 | E | -1 | -1 | PASS c26877.25 ema100 26882.94 | PASS vr0.886 | PASS state-1 | PASS | -
2026-11-05 20:05:54 | 291049 | E | +1 | +1 | PASS c26942.50 ema100 26879.06 | PASS vr1.014 | PASS state+1 | PASS | TAKEN
2026-11-05 20:07:02 | 291056 | E | -1 | -1 | BLOCK c26938.00 ema100 26886.66 | PASS vr1.118 | PASS state-1 | BLOCK | -
2026-11-05 20:07:26 | 291058 | E | +1 | +1 | PASS c26945.50 ema100 26888.62 | PASS vr1.092 | BLOCK state-1 | BLOCK | -
2026-11-05 20:07:50 | 291063 | E | +1 | +1 | PASS c26981.25 ema100 26895.83 | PASS vr0.964 | PASS state+1 | PASS | -
2026-11-05 20:09:23 | 291069 | E | -1 | -1 | BLOCK c26914.75 ema100 26902.63 | PASS vr1.046 | PASS state-1 | BLOCK | -
2026-11-05 20:10:41 | 291075 | E | -1 | -1 | PASS c26880.00 ema100 26903.37 | PASS vr1.144 | PASS state-1 | PASS | -
2026-11-05 20:13:04 | 291081 | E | +1 | +1 | PASS c26922.25 ema100 26904.18 | PASS vr1.137 | PASS state+1 | PASS | -
2026-11-05 20:14:32 | 291087 | E | +1 | +1 | PASS c26992.25 ema100 26911.39 | PASS vr1.086 | PASS state+1 | PASS | -
2026-11-05 20:16:44 | 291091 | E | -1 | -1 | PASS c26911.25 ema100 26913.06 | PASS vr1.198 | PASS state-1 | PASS | -
2026-11-05 20:20:18 | 291097 | E | +1 | +1 | PASS c26941.75 ema100 26914.09 | PASS vr1.157 | BLOCK state-1 | BLOCK | -
2026-11-05 20:23:06 | 291102 | E | -1 | -1 | PASS c26873.00 ema100 26913.01 | PASS vr1.104 | PASS state-1 | PASS | -
2026-11-05 20:34:12 | 291117 | E | +1 | +1 | PASS c26953.75 ema100 26908.20 | BLOCK vr1.319 | PASS state+1 | BLOCK | -
2026-11-05 20:36:58 | 291122 | E | -1 | -1 | BLOCK c26914.75 ema100 26911.23 | BLOCK vr1.208 | BLOCK state+1 | BLOCK | -
2026-11-05 20:42:02 | 291127 | E | -1 | -1 | PASS c26888.00 ema100 26909.89 | PASS vr1.133 | PASS state-1 | PASS | -
2026-11-05 20:49:45 | 291134 | E | +1 | +1 | PASS c26952.50 ema100 26910.93 | PASS vr1.091 | PASS state+1 | PASS | -
2026-11-05 20:51:10 | 291137 | E | +1 | +1 | PASS c26970.25 ema100 26914.09 | PASS vr0.997 | PASS state+1 | PASS | -
2026-11-05 20:57:35 | 291157 | E | -1 | -1 | BLOCK c26944.75 ema100 26935.48 | PASS vr0.839 | PASS state-1 | BLOCK | -
2026-11-05 20:59:12 | 291162 | E | +1 | +1 | PASS c26964.75 ema100 26935.78 | PASS vr0.918 | BLOCK state-1 | BLOCK | -
2026-11-05 20:59:20 | 291164 | E | +1 | +1 | PASS c26976.00 ema100 26937.26 | PASS vr0.878 | PASS state+1 | PASS | -
2026-11-05 21:01:41 | 291170 | E | +1 | +1 | PASS c27010.25 ema100 26942.25 | PASS vr0.941 | PASS state+1 | PASS | -
2026-11-05 21:03:18 | 291173 | E | +1 | +1 | PASS c27022.00 ema100 26946.75 | PASS vr0.859 | PASS state+1 | PASS | -
2026-11-05 21:10:50 | 291181 | E | +1 | +1 | PASS c27055.50 ema100 26958.51 | PASS vr1.100 | PASS state+1 | PASS | -
2026-11-05 22:25:09 | 291283 | E | -1 | -1 | PASS c26992.75 ema100 27062.80 | PASS vr0.870 | PASS state-1 | PASS | TAKEN
2026-11-05 22:55:39 | 291301 | E | +1 | +1 | BLOCK c26983.75 ema100 27038.28 | PASS vr1.175 | PASS state+1 | BLOCK | -
2026-11-05 22:57:02 | 291303 | E | -1 | -1 | PASS c26962.75 ema100 27035.54 | PASS vr1.152 | BLOCK state+1 | BLOCK | -
2026-11-05 22:59:39 | 291307 | E | +1 | +1 | BLOCK c27008.50 ema100 27031.12 | PASS vr1.180 | BLOCK state-1 | BLOCK | -
2026-11-05 23:04:47 | 291314 | E | -1 | -1 | PASS c26926.25 ema100 27021.59 | PASS vr1.066 | PASS state-1 | PASS | -
2026-11-05 23:17:16 | 291320 | E | +1 | +1 | BLOCK c26976.75 ema100 27014.36 | BLOCK vr1.278 | PASS state+1 | BLOCK | -
2026-11-05 23:32:20 | 291330 | E | +1 | +1 | BLOCK c27000.75 ema100 27007.57 | BLOCK vr1.316 | PASS state+1 | BLOCK | -
2026-11-06 00:01:04 | 291346 | E | +1 | +1 | PASS c27018.50 ema100 27009.42 | BLOCK vr1.205 | PASS state+1 | BLOCK | -
2026-11-06 00:13:28 | 291360 | E | -1 | -1 | PASS c26976.75 ema100 27011.42 | PASS vr1.041 | PASS state-1 | PASS | -
2026-11-06 00:27:25 | 291371 | E | +1 | +1 | BLOCK c26967.75 ema100 27001.93 | PASS vr1.113 | BLOCK state-1 | BLOCK | -
2026-11-06 00:32:53 | 291375 | E | -1 | -1 | PASS c26914.50 ema100 26996.30 | PASS vr1.061 | PASS state-1 | PASS | -
2026-11-06 00:33:05 | 291376 | E | -1 | -1 | PASS c26922.50 ema100 26994.84 | PASS vr1.020 | PASS state-1 | PASS | -
2026-11-06 00:34:44 | 291380 | E | +1 | +1 | BLOCK c26943.00 ema100 26990.97 | PASS vr0.929 | PASS state+1 | BLOCK | -
2026-11-06 00:36:08 | 291384 | E | +1 | +1 | PASS c27008.50 ema100 26990.39 | PASS vr0.943 | PASS state+1 | PASS | -
2026-11-06 00:40:31 | 291393 | E | +1 | +1 | PASS c27016.25 ema100 26994.67 | PASS vr0.826 | PASS state+1 | PASS | -
2026-11-06 00:41:11 | 291396 | E | -1 | -1 | PASS c26984.50 ema100 26994.58 | PASS vr0.793 | PASS state-1 | PASS | -
2026-11-06 01:02:18 | 291409 | E | -1 | -1 | PASS c26915.75 ema100 26985.57 | PASS vr0.975 | PASS state-1 | PASS | -
2026-11-06 01:02:23 | 291410 | E | -1 | -1 | PASS c26920.25 ema100 26984.28 | PASS vr0.939 | PASS state-1 | PASS | -
2026-11-06 01:19:10 | 291423 | E | +1 | +1 | BLOCK c26944.50 ema100 26972.97 | PASS vr0.889 | PASS state+1 | BLOCK | -
2026-11-06 01:37:07 | 291428 | E | -1 | -1 | PASS c26930.75 ema100 26969.50 | PASS vr0.997 | PASS state-1 | PASS | -
2026-11-06 01:39:37 | 291430 | E | +1 | +1 | PASS c26974.75 ema100 26969.46 | PASS vr1.022 | BLOCK state-1 | BLOCK | -
2026-11-06 01:49:00 | 291436 | E | +1 | +1 | PASS c26977.25 ema100 26969.92 | PASS vr0.956 | PASS state+1 | PASS | -
2026-11-06 01:56:23 | 291441 | E | +1 | +1 | PASS c26991.75 ema100 26970.76 | PASS vr0.955 | PASS state+1 | PASS | -
```
##### trading date 20261110: 26 eligible Asia signals listed (the date has 179 base signals in all sessions; the other 153 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_heikin (value) | ALL | TAKEN
2026-11-09 18:09:32 | 298369 | E | +1 | +1 | PASS c28068.50 ema100 28021.52 | BLOCK vr1.671 | BLOCK state-1 | BLOCK | -
2026-11-09 18:31:51 | 298378 | E | -1 | -1 | PASS c28019.00 ema100 28024.33 | BLOCK vr1.602 | PASS state-1 | BLOCK | -
2026-11-09 18:35:56 | 298385 | E | +1 | +1 | PASS c28058.00 ema100 28026.60 | BLOCK vr1.438 | PASS state+1 | BLOCK | -
2026-11-09 18:37:04 | 298386 | E | +1 | +1 | PASS c28060.50 ema100 28027.27 | BLOCK vr1.403 | PASS state+1 | BLOCK | -
2026-11-09 18:46:54 | 298390 | E | +1 | +1 | PASS c28065.25 ema100 28029.03 | BLOCK vr1.586 | PASS state+1 | BLOCK | -
2026-11-09 18:51:38 | 298392 | E | +1 | +1 | PASS c28066.75 ema100 28030.35 | BLOCK vr1.541 | PASS state+1 | BLOCK | -
2026-11-09 19:19:13 | 298417 | E | -1 | -1 | BLOCK c28055.25 ema100 28050.51 | BLOCK vr1.284 | PASS state-1 | BLOCK | -
2026-11-09 19:31:15 | 298424 | E | -1 | -1 | PASS c28027.50 ema100 28050.15 | BLOCK vr1.296 | PASS state-1 | BLOCK | -
2026-11-09 19:32:32 | 298425 | E | -1 | -1 | PASS c28014.50 ema100 28049.44 | BLOCK vr1.337 | PASS state-1 | BLOCK | -
2026-11-09 20:03:19 | 298456 | E | -1 | -1 | PASS c28022.00 ema100 28031.05 | PASS vr1.160 | BLOCK state+1 | BLOCK | -
2026-11-09 20:05:20 | 298466 | E | -1 | -1 | PASS c28031.75 ema100 28032.43 | PASS vr0.818 | PASS state-1 | PASS | TAKEN
2026-11-09 20:45:47 | 298538 | E | -1 | -1 | PASS c27993.50 ema100 28008.70 | PASS vr0.776 | BLOCK state+1 | BLOCK | -
2026-11-09 21:13:24 | 298552 | E | +1 | +1 | PASS c28035.75 ema100 28009.38 | PASS vr1.098 | PASS state+1 | PASS | -
2026-11-09 21:24:43 | 298557 | E | -1 | -1 | BLOCK c28019.50 ema100 28011.28 | PASS vr1.160 | BLOCK state+1 | BLOCK | -
2026-11-09 21:40:00 | 298560 | E | -1 | -1 | PASS c27999.00 ema100 28010.89 | BLOCK vr1.259 | PASS state-1 | BLOCK | -
2026-11-09 21:56:08 | 298568 | E | -1 | -1 | PASS c27985.75 ema100 28009.05 | BLOCK vr1.277 | BLOCK state+1 | BLOCK | -
2026-11-09 22:43:35 | 298597 | E | -1 | -1 | PASS c27875.50 ema100 27974.08 | PASS vr0.887 | PASS state-1 | PASS | TAKEN
2026-11-09 22:46:32 | 298602 | E | +1 | +1 | BLOCK c27888.00 ema100 27964.91 | PASS vr0.894 | PASS state+1 | BLOCK | -
2026-11-09 22:51:49 | 298611 | E | +1 | +1 | BLOCK c27907.25 ema100 27952.26 | PASS vr0.826 | PASS state+1 | BLOCK | -
2026-11-09 22:55:31 | 298615 | E | +1 | +1 | BLOCK c27895.75 ema100 27948.44 | PASS vr0.947 | PASS state+1 | BLOCK | -
2026-11-09 23:20:03 | 298631 | E | +1 | +1 | BLOCK c27932.00 ema100 27938.03 | PASS vr0.991 | PASS state+1 | BLOCK | -
2026-11-10 00:26:36 | 298659 | E | +1 | +1 | PASS c28002.75 ema100 27949.50 | PASS vr1.159 | PASS state+1 | PASS | -
2026-11-10 00:36:17 | 298664 | E | +1 | +1 | PASS c28019.00 ema100 27954.78 | PASS vr1.095 | PASS state+1 | PASS | TAKEN
2026-11-10 00:40:11 | 298667 | E | +1 | +1 | PASS c28039.25 ema100 27959.31 | PASS vr1.068 | PASS state+1 | PASS | -
2026-11-10 01:12:26 | 298678 | E | -1 | -1 | BLOCK c28006.00 ema100 27972.95 | PASS vr1.119 | PASS state-1 | BLOCK | -
2026-11-10 01:18:30 | 298682 | E | -1 | -1 | BLOCK c27983.75 ema100 27974.06 | PASS vr1.088 | PASS state-1 | BLOCK | -
```

