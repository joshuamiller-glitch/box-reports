# KO_PACK_46: V3N0242 (vsess_80 EXACT-SPLIT, levels_vwap_break_36935, filters ema200+vr100_1.2+B_ma_kama, bracket e_t40_s60_T0_cd5) - Asia V3 exact-positive (EX-PACKS, 2026-12-02; research only)

**EXACT ENGINE (V3B14 = TL3_HF_V3B14, 1 lot, book MF1, fee in, 42 months, P0 to 10-30, in-sample; EX-GATE Asia_GATE_V3C_exact.csv):** P0..P4 +21,274 / +30,498 / +10,621 / +12,273 / +7,352; Aug-Oct 2023 +2,166, Jan-Mar 2025 +5,676; max DD 10,719; worst week 4,423; 42 months +92,390; 1157 trades; long share 0.57; all five periods positive True; exact correlation with the baseline mix 0.29.
**Gate (Asia_GATE_PASS_V3.csv):** gate_status PASS, GATE_PASS_FULL = True, GATE_FULL1 = True; volume-clock cell on EXACT-SPLIT run-merged bars (N +-2% held in the gate). BOUNDARY-SENSITIVE: the edge depends on reproducing the builder bar for bar (code below). Rows in this page's vector/signals are local rebuilds (corrected scale, MBO-filled hole days) of the exact-split xR row; tape columns are not shown because the local rows start 2026-08.

## Definitions
Cell: row `vsess_80`, base `LAD_levels_vwap_break_36935_both_WITH`, filter set `ema200+vr100_1.2+B_ma_kama`, bracket `e_t40_s60_T0_cd5`. Bar row threshold rule for this row: threshold = max(sess_vol/80, 1) contracts (same sess_vol).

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

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_80, 41270 bars, row first bar 2026-08-02 18:00:01 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_vwap_break_36935_both_WITH; filter set ema200+vr100_1.2+B_ma_kama; mask 1048644)
- last PASS signal bar of this run = 40758 (2026-11-12 22:50:39 ET); base signals in eligible Asia bars 681, pass 219 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3N0242: row vsess_80, trigger trig_levels_vwap / break / {"n": 3, "k": 0.25}, filter set ema200+vr100_1.2+B_ma_kama
#### Trigger: trig_levels_vwap variant break {"n": 3, "k": 0.25}; WITH (module side traded as emitted)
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
- Event `break` (n 3, k 0.25, u = 5.0 pt fixed): LONG when the closes of bars j, j-1 .. j-n+1 are all > L + k*u and the close of bar j-n is <= L + k*u (all compared with the SAME bar-j level and u), then edge (first bar of a run); SHORT mirrored with L - k*u; first line with an event = fired.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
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

# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:01 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 2, 6, 20. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema200 | atr14 | atr100 | atr800 | vr100 | vr800 | state_ma_kama | VWAP0 | RVWAP0 | LVWAP0 | YVWAP | AVPDH | AVPDL | WVWAP | MVWAP | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
40699 | 2026-11-12 16:34:20 | 28441.50 | 28444.75 | 28424.50 | 28429.50 | 285 | -19 | 0 | 28339.53 | 28379.27 | 14.922 | 26.999 | 30.150 | 0.553 | 0.495 | 1 | 28339.90 | . | . | 28473.04 | 28373.41 | 28397.38 | 28037.83 | 27711.79 | . | 0 | 0 | 0 | 0 | L1S0
40700 | 2026-11-12 16:35:00 | 28429.50 | 28446.75 | 28428.50 | 28444.75 | 285 | 115 | 0 | 28339.57 | 28379.92 | 15.160 | 26.911 | 30.135 | 0.563 | 0.503 | 1 | 28339.90 | . | . | 28473.04 | 28373.41 | 28397.38 | 28037.83 | 27711.79 | . | 0 | 0 | 0 | 0 | L1S0
40701 | 2026-11-12 16:36:47 | 28445.25 | 28450.50 | 28426.75 | 28430.00 | 285 | -1 | 0 | 28339.61 | 28380.42 | 15.774 | 26.879 | 30.127 | 0.587 | 0.524 | 1 | 28339.98 | . | . | 28473.04 | 28373.46 | 28397.41 | 28037.92 | 27711.90 | . | 0 | 0 | 0 | 0 | L1S0
40702 | 2026-11-12 16:40:26 | 28430.00 | 28435.25 | 28421.75 | 28423.00 | 285 | -45 | 0 | 28339.64 | 28380.84 | 15.611 | 26.746 | 30.106 | 0.584 | 0.519 | 1 | 28340.01 | . | . | 28473.04 | 28373.47 | 28397.41 | 28037.95 | 27711.93 | . | 0 | 0 | 0 | 0 | L1S0
40703 | 2026-11-12 16:42:30 | 28422.75 | 28424.25 | 28414.50 | 28417.25 | 285 | -137 | 0 | 28339.67 | 28381.20 | 15.193 | 26.576 | 30.081 | 0.572 | 0.505 | 1 | 28340.05 | . | . | 28473.04 | 28373.49 | 28397.42 | 28037.99 | 27711.99 | . | 0 | 0 | 0 | 0 | L1S0
40704 | 2026-11-12 16:45:01 | 28417.75 | 28423.50 | 28406.25 | 28406.25 | 285 | -27 | 0 | 28339.70 | 28381.45 | 15.340 | 26.482 | 30.065 | 0.579 | 0.510 | -1 | 28340.07 | . | . | 28473.04 | 28373.50 | 28397.43 | 28038.02 | 27712.02 | . | 0 | 0 | 0 | 0 | L0S0
40705 | 2026-11-12 16:45:21 | 28406.25 | 28406.25 | 28395.75 | 28401.50 | 285 | 7 | 0 | 28339.73 | 28381.65 | 14.994 | 26.323 | 30.040 | 0.570 | 0.499 | -1 | 28340.12 | . | . | 28473.04 | 28373.52 | 28397.44 | 28038.07 | 27712.09 | . | 0 | 0 | 0 | 0 | L0S0
40706 | 2026-11-12 16:46:46 | 28403.25 | 28407.50 | 28400.00 | 28400.00 | 285 | 5 | 0 | 28339.75 | 28381.84 | 14.459 | 26.134 | 30.012 | 0.553 | 0.482 | -1 | 28340.12 | . | . | 28473.04 | 28373.52 | 28397.44 | 28038.07 | 27712.09 | . | 0 | 0 | 0 | 0 | L0S0
40707 | 2026-11-12 16:49:14 | 28400.00 | 28408.75 | 28398.50 | 28399.25 | 285 | -25 | 0 | 28339.78 | 28382.01 | 14.158 | 25.976 | 29.987 | 0.545 | 0.472 | -1 | 28340.16 | . | . | 28473.04 | 28373.54 | 28397.44 | 28038.13 | 27712.16 | . | 0 | 0 | 0 | 0 | L0S0
40708 | 2026-11-12 16:52:37 | 28399.25 | 28408.50 | 28395.75 | 28406.00 | 285 | 93 | 0 | 28339.80 | 28382.25 | 14.057 | 25.843 | 29.966 | 0.544 | 0.469 | -1 | 28340.19 | . | . | 28473.04 | 28373.55 | 28397.44 | 28038.19 | 27712.23 | . | 0 | 0 | 0 | 0 | L0S0
40709 | 2026-11-12 16:55:44 | 28406.00 | 28408.00 | 28401.75 | 28407.75 | 285 | 13 | 0 | 28339.83 | 28382.50 | 13.500 | 25.647 | 29.936 | 0.526 | 0.451 | -1 | 28340.21 | . | . | 28473.04 | 28373.56 | 28397.44 | 28038.21 | 27712.26 | . | 0 | 0 | 0 | 0 | L0S0
40710 | 2026-11-12 16:58:10 | 28407.75 | 28414.00 | 28406.75 | 28407.75 | 285 | -39 | 0 | 28339.86 | 28382.75 | 13.053 | 25.463 | 29.908 | 0.513 | 0.436 | -1 | 28340.24 | . | . | 28473.04 | 28373.57 | 28397.44 | 28038.26 | 27712.32 | . | 0 | 0 | 0 | 0 | L0S0
40711 | 2026-11-12 16:59:59 | 28406.75 | 28408.25 | 28399.75 | 28401.50 | 246 | -20 | 1 | 28339.88 | 28382.94 | 12.728 | 25.294 | 29.881 | 0.503 | 0.426 | -1 | 28340.27 | . | . | 28473.04 | 28373.59 | 28397.45 | 28038.30 | 27712.37 | . | 0 | 0 | 0 | 0 | L0S0
40712 | 2026-11-12 18:05:49 | 28399.25 | 28453.50 | 28393.50 | 28451.75 | 1065 | 159 | 0 | 28432.92 | 28383.62 | 16.105 | 25.641 | 29.919 | 0.628 | 0.538 | 1 | 28340.29 | . | . | 28473.04 | 28373.59 | 28397.45 | 28038.31 | 27712.39 | . | 0 | 0 | 0 | 0 | L1S0
40713 | 2026-11-12 18:11:05 | 28451.75 | 28488.00 | 28451.75 | 28473.75 | 1065 | 79 | 0 | 28452.04 | 28384.52 | 17.544 | 25.747 | 29.926 | 0.681 | 0.586 | 1 | . | . | . | 28394.44 | 28448.62 | 28398.26 | 28038.47 | 27712.58 | . | 0 | 0 | 0 | 0 | L1S0
40714 | 2026-11-12 18:21:10 | 28473.75 | 28481.00 | 28462.50 | 28473.00 | 1065 | -57 | 0 | 28458.75 | 28385.40 | 17.612 | 25.674 | 29.912 | 0.686 | 0.589 | 1 | . | . | . | 28394.44 | 28448.71 | 28398.43 | 28038.64 | 27712.78 | AVPDH__V | 1 | 0 | 1 | 1 | L1S0
40715 | 2026-11-12 18:30:04 | 28473.75 | 28497.00 | 28464.50 | 28497.00 | 1065 | 133 | 0 | 28465.60 | 28386.51 | 18.675 | 25.743 | 29.915 | 0.725 | 0.624 | 1 | . | . | . | 28394.44 | 28448.80 | 28398.58 | 28038.81 | 27712.97 | . | 0 | 0 | 0 | 0 | L1S0
40716 | 2026-11-12 18:34:09 | 28497.50 | 28514.50 | 28493.75 | 28511.50 | 1065 | 193 | 0 | 28473.80 | 28387.76 | 18.824 | 25.693 | 29.904 | 0.733 | 0.629 | 1 | 28462.84 | . | . | 28394.44 | 28448.91 | 28398.73 | 28038.97 | 27713.16 | . | 0 | 0 | 0 | 0 | L1S0
40717 | 2026-11-12 18:37:31 | 28511.75 | 28543.25 | 28509.75 | 28543.25 | 1065 | 205 | 0 | 28483.51 | 28389.30 | 19.872 | 25.771 | 29.908 | 0.771 | 0.664 | 1 | 28470.27 | . | . | 28394.44 | 28449.10 | 28398.94 | 28039.14 | 27713.35 | . | 0 | 0 | 0 | 0 | L1S0
40718 | 2026-11-12 18:41:06 | 28543.25 | 28554.75 | 28534.00 | 28548.75 | 1065 | 5 | 0 | 28492.42 | 28390.89 | 19.935 | 25.721 | 29.897 | 0.775 | 0.667 | 1 | 28477.19 | . | . | 28394.44 | 28449.32 | 28399.13 | 28039.28 | 27713.51 | . | 0 | 0 | 0 | 0 | L1S0
40719 | 2026-11-12 18:42:30 | 28548.00 | 28600.00 | 28547.50 | 28584.25 | 1065 | 207 | 0 | 28503.02 | 28392.81 | 22.261 | 25.988 | 29.925 | 0.857 | 0.744 | 1 | 28489.19 | . | . | 28394.44 | 28449.78 | 28399.51 | 28039.53 | 27713.78 | . | 0 | 0 | 0 | 0 | L1S0
40720 | 2026-11-12 18:43:51 | 28584.25 | 28607.75 | 28551.75 | 28554.25 | 1065 | -279 | 0 | 28510.60 | 28394.42 | 24.671 | 26.289 | 29.958 | 0.938 | 0.824 | 1 | 28492.62 | . | . | 28394.44 | 28449.93 | 28399.62 | 28039.59 | 27713.85 | . | 0 | 0 | 0 | 0 | L1S0
40721 | 2026-11-12 18:46:52 | 28554.50 | 28573.00 | 28533.00 | 28538.00 | 1065 | -15 | 0 | 28514.34 | 28395.85 | 25.766 | 26.426 | 29.970 | 0.975 | 0.860 | 1 | 28501.65 | . | . | 28394.44 | 28450.34 | 28399.92 | 28039.76 | 27714.02 | . | 0 | 0 | 0 | 0 | L1S0
40722 | 2026-11-12 18:51:02 | 28537.00 | 28550.00 | 28514.25 | 28516.50 | 1065 | -47 | 0 | 28515.48 | 28397.05 | 26.479 | 26.519 | 29.978 | 0.998 | 0.883 | 1 | 28512.83 | . | . | 28394.44 | 28451.06 | 28400.46 | 28040.06 | 27714.36 | . | 0 | 0 | 0 | 0 | L1S0
40723 | 2026-11-12 18:55:30 | 28516.50 | 28552.00 | 28512.50 | 28539.50 | 1065 | 199 | 0 | 28517.08 | 28398.47 | 27.409 | 26.649 | 29.990 | 1.029 | 0.914 | 1 | 28515.45 | . | . | 28394.44 | 28451.49 | 28400.83 | 28040.31 | 27714.63 | . | 0 | 0 | 0 | 0 | L1S0
40724 | 2026-11-12 19:01:03 | 28542.00 | 28577.00 | 28532.25 | 28576.25 | 1065 | 79 | 0 | 28520.53 | 28400.24 | 28.647 | 26.830 | 30.008 | 1.068 | 0.955 | 1 | 28516.68 | . | . | 28394.44 | 28451.77 | 28401.07 | 28040.49 | 27714.82 | . | 0 | 0 | 0 | 0 | L1S0
40725 | 2026-11-12 19:05:46 | 28575.25 | 28588.50 | 28563.50 | 28582.50 | 1065 | -7 | 0 | 28524.64 | 28402.05 | 28.387 | 26.811 | 30.002 | 1.059 | 0.946 | 1 | 28519.26 | . | . | 28394.44 | 28452.14 | 28401.38 | 28040.68 | 27715.03 | VWAP0__V | 1 | 0 | 1 | 1 | L1S0
40726 | 2026-11-12 19:10:56 | 28582.25 | 28587.00 | 28551.75 | 28565.00 | 1065 | -141 | 0 | 28527.53 | 28403.67 | 28.877 | 26.896 | 30.008 | 1.074 | 0.962 | 1 | 28522.54 | . | . | 28394.44 | 28452.53 | 28401.67 | 28040.85 | 27715.21 | . | 0 | 0 | 0 | 0 | L1S0
40727 | 2026-11-12 19:16:57 | 28565.00 | 28593.00 | 28553.50 | 28573.50 | 1065 | -21 | 0 | 28530.39 | 28405.36 | 29.636 | 27.022 | 30.020 | 1.097 | 0.987 | 1 | 28526.54 | . | . | 28394.44 | 28453.06 | 28402.08 | 28041.09 | 27715.47 | . | 0 | 0 | 0 | 0 | L1S0
40728 | 2026-11-12 19:21:59 | 28573.75 | 28573.75 | 28533.00 | 28534.25 | 1065 | -179 | 0 | 28531.37 | 28406.64 | 30.430 | 27.159 | 30.034 | 1.120 | 1.013 | 1 | 28528.90 | . | . | 28394.44 | 28453.40 | 28402.34 | 28041.23 | 27715.62 | . | 0 | 0 | 0 | 0 | L1S0
40729 | 2026-11-12 19:28:48 | 28533.75 | 28545.50 | 28517.75 | 28522.00 | 1065 | 19 | 0 | 28531.20 | 28407.79 | 30.238 | 27.165 | 30.031 | 1.113 | 1.007 | -1 | 28531.18 | . | . | 28394.44 | 28453.87 | 28402.71 | 28041.46 | 27715.87 | . | 0 | 0 | 0 | 0 | L0S0
40730 | 2026-11-12 19:35:34 | 28520.50 | 28524.00 | 28504.25 | 28505.00 | 1065 | -67 | 0 | 28530.14 | 28408.76 | 29.489 | 27.091 | 30.018 | 1.089 | 0.982 | -1 | 28531.17 | . | . | 28394.44 | 28454.18 | 28402.98 | 28041.66 | 27716.09 | . | 0 | 0 | 0 | 0 | L0S0
40731 | 2026-11-12 19:39:20 | 28505.00 | 28507.25 | 28475.50 | 28475.50 | 1065 | -51 | 0 | 28527.94 | 28409.42 | 29.651 | 27.138 | 30.020 | 1.093 | 0.988 | -1 | 28530.36 | . | . | 28394.44 | 28454.41 | 28403.21 | 28041.84 | 27716.29 | VWAP0__V | 0 | 1 | -1 | -1 | L0S0
40732 | 2026-11-12 19:46:24 | 28477.50 | 28487.75 | 28453.00 | 28486.25 | 1065 | -29 | 0 | 28525.45 | 28410.19 | 30.015 | 27.214 | 30.026 | 1.103 | 1.000 | -1 | 28528.02 | . | . | 28394.44 | 28454.54 | 28403.39 | 28042.02 | 27716.50 | . | 0 | 0 | 0 | 0 | L0S0
40733 | 2026-11-12 19:54:59 | 28487.00 | 28493.75 | 28472.75 | 28490.25 | 1065 | -5 | 0 | 28523.64 | 28410.98 | 29.371 | 27.151 | 30.015 | 1.082 | 0.979 | -1 | 28525.46 | . | . | 28394.44 | 28454.59 | 28403.52 | 28042.17 | 27716.68 | . | 0 | 0 | 0 | 0 | L0S0
40734 | 2026-11-12 20:03:09 | 28490.00 | 28503.75 | 28480.50 | 28489.50 | 1065 | -21 | 0 | 28522.23 | 28411.76 | 28.934 | 27.112 | 30.006 | 1.067 | 0.964 | -1 | 28523.55 | . | . | 28394.44 | 28454.69 | 28403.66 | 28042.33 | 27716.86 | . | 0 | 0 | 0 | 0 | L0S0
40735 | 2026-11-12 20:06:07 | 28488.25 | 28490.25 | 28446.25 | 28459.75 | 1065 | -111 | 0 | 28519.86 | 28412.24 | 30.010 | 27.281 | 30.024 | 1.100 | 1.000 | -1 | 28522.03 | . | . | 28394.44 | 28454.84 | 28403.86 | 28042.52 | 27717.08 | . | 0 | 0 | 0 | 0 | L0S0
40736 | 2026-11-12 20:11:51 | 28460.75 | 28507.00 | 28460.00 | 28495.25 | 1065 | 231 | 0 | 28518.57 | 28413.07 | 31.241 | 27.481 | 30.045 | 1.137 | 1.040 | -1 | 28519.66 | . | . | 28394.44 | 28454.88 | 28403.98 | 28042.67 | 27717.26 | . | 0 | 0 | 0 | 0 | L0S0
40737 | 2026-11-12 20:16:13 | 28495.00 | 28523.75 | 28469.75 | 28521.25 | 1065 | 101 | 0 | 28518.04 | 28414.14 | 32.867 | 27.746 | 30.075 | 1.185 | 1.093 | -1 | 28518.32 | . | . | 28394.44 | 28454.94 | 28404.10 | 28042.80 | 27717.41 | . | 0 | 0 | 0 | 0 | L0S0
40738 | 2026-11-12 20:20:43 | 28520.75 | 28554.75 | 28509.75 | 28554.75 | 1065 | 93 | 0 | 28518.85 | 28415.54 | 33.734 | 27.919 | 30.094 | 1.208 | 1.121 | 1 | 28517.51 | . | . | 28394.44 | 28455.14 | 28404.32 | 28043.01 | 27717.64 | . | 0 | 0 | 0 | 0 | L0S0
40739 | 2026-11-12 20:25:57 | 28554.75 | 28572.00 | 28542.00 | 28547.25 | 1065 | -59 | 0 | 28520.09 | 28416.85 | 33.467 | 27.940 | 30.094 | 1.198 | 1.112 | 1 | 28517.88 | . | . | 28394.44 | 28455.36 | 28404.53 | 28043.16 | 27717.81 | VWAP0__V | 1 | 0 | 1 | 1 | L1S0
40740 | 2026-11-12 20:31:53 | 28547.00 | 28568.25 | 28529.25 | 28561.75 | 1065 | 11 | 0 | 28521.23 | 28418.30 | 33.862 | 28.050 | 30.105 | 1.207 | 1.125 | 1 | 28519.32 | . | . | 28394.44 | 28455.73 | 28404.83 | 28043.35 | 27718.02 | . | 0 | 0 | 0 | 0 | L0S0
40741 | 2026-11-12 20:39:19 | 28562.00 | 28570.00 | 28532.25 | 28551.00 | 1065 | -1 | 0 | 28522.22 | 28419.62 | 34.140 | 28.147 | 30.114 | 1.213 | 1.134 | 1 | 28520.35 | . | . | 28394.44 | 28456.09 | 28405.14 | 28043.56 | 27718.26 | . | 0 | 0 | 0 | 0 | L0S0
40742 | 2026-11-12 20:48:49 | 28552.50 | 28565.00 | 28537.25 | 28555.50 | 1065 | 105 | 0 | 28523.20 | 28420.97 | 33.683 | 28.143 | 30.111 | 1.197 | 1.119 | 1 | 28521.55 | . | . | 28394.44 | 28456.46 | 28405.45 | 28043.77 | 27718.48 | . | 0 | 0 | 0 | 0 | L1S0
40743 | 2026-11-12 21:00:12 | 28555.75 | 28573.25 | 28552.75 | 28572.25 | 1065 | 79 | 0 | 28524.54 | 28422.47 | 32.742 | 28.067 | 30.099 | 1.167 | 1.088 | 1 | 28522.48 | . | . | 28394.44 | 28456.79 | 28405.72 | 28043.95 | 27718.68 | . | 0 | 0 | 0 | 0 | L1S0
40744 | 2026-11-12 21:06:42 | 28571.25 | 28582.25 | 28554.25 | 28564.00 | 1065 | -75 | 0 | 28525.83 | 28423.88 | 32.403 | 28.066 | 30.097 | 1.155 | 1.077 | 1 | 28523.89 | . | . | 28394.44 | 28457.19 | 28406.05 | 28044.16 | 27718.90 | . | 0 | 0 | 0 | 0 | L1S0
40745 | 2026-11-12 21:12:48 | 28566.75 | 28567.75 | 28542.25 | 28554.75 | 1065 | -139 | 0 | 28526.68 | 28425.18 | 31.910 | 28.040 | 30.091 | 1.138 | 1.060 | 1 | 28525.23 | . | . | 28394.44 | 28457.57 | 28406.35 | 28044.34 | 27719.10 | . | 0 | 0 | 0 | 0 | L1S0
40746 | 2026-11-12 21:17:07 | 28554.75 | 28555.25 | 28501.25 | 28515.25 | 1065 | -179 | 0 | 28526.60 | 28426.08 | 33.488 | 28.300 | 30.121 | 1.183 | 1.112 | -1 | 28526.16 | . | . | 28394.44 | 28457.90 | 28406.63 | 28044.52 | 27719.30 | . | 0 | 0 | 0 | 0 | L0S0
40747 | 2026-11-12 21:25:30 | 28515.50 | 28529.25 | 28487.75 | 28490.50 | 1065 | -123 | 0 | 28525.93 | 28426.72 | 34.060 | 28.432 | 30.135 | 1.198 | 1.130 | -1 | 28526.26 | . | . | 28394.44 | 28458.18 | 28406.90 | 28044.73 | 27719.52 | . | 0 | 0 | 0 | 0 | L0S0
40748 | 2026-11-12 21:30:30 | 28490.25 | 28540.25 | 28484.25 | 28524.25 | 1065 | 237 | 0 | 28525.67 | 28427.69 | 35.627 | 28.708 | 30.167 | 1.241 | 1.181 | -1 | 28526.02 | . | . | 28394.44 | 28458.35 | 28407.08 | 28044.88 | 27719.70 | VWAP0__V | 0 | 1 | -1 | -1 | L0S0
40749 | 2026-11-12 21:41:18 | 28523.25 | 28548.00 | 28520.00 | 28528.50 | 1065 | -29 | 0 | 28525.84 | 28428.69 | 35.082 | 28.701 | 30.165 | 1.222 | 1.163 | 1 | 28525.51 | . | . | 28394.44 | 28458.54 | 28407.29 | 28045.07 | 27719.91 | . | 0 | 0 | 0 | 0 | L0S0
40750 | 2026-11-12 21:51:14 | 28525.50 | 28529.50 | 28486.75 | 28487.75 | 1065 | -85 | 0 | 28525.21 | 28429.28 | 35.630 | 28.841 | 30.180 | 1.235 | 1.181 | -1 | 28525.73 | . | . | 28394.44 | 28458.80 | 28407.54 | 28045.25 | 27720.11 | . | 0 | 0 | 0 | 0 | L0S0
40751 | 2026-11-12 21:58:55 | 28487.50 | 28494.25 | 28460.75 | 28490.50 | 1065 | -25 | 0 | 28524.13 | 28429.89 | 35.478 | 28.888 | 30.185 | 1.228 | 1.175 | -1 | 28525.29 | . | . | 28394.44 | 28458.98 | 28407.73 | 28045.42 | 27720.31 | . | 0 | 0 | 0 | 0 | L0S0
40752 | 2026-11-12 22:08:37 | 28490.25 | 28510.75 | 28470.25 | 28476.25 | 1065 | -61 | 0 | 28523.19 | 28430.35 | 35.837 | 29.004 | 30.198 | 1.236 | 1.187 | -1 | 28524.08 | . | . | 28394.44 | 28459.04 | 28407.87 | 28045.59 | 27720.50 | VWAP0__V | 0 | 1 | -1 | -1 | L0S0
40753 | 2026-11-12 22:15:21 | 28476.75 | 28476.75 | 28445.75 | 28456.75 | 1065 | -45 | 0 | 28521.68 | 28430.61 | 35.491 | 29.024 | 30.199 | 1.223 | 1.175 | -1 | 28523.49 | . | . | 28394.44 | 28459.15 | 28408.02 | 28045.74 | 27720.67 | . | 0 | 0 | 0 | 0 | L0S0
40754 | 2026-11-12 22:22:41 | 28458.00 | 28458.75 | 28428.00 | 28429.75 | 1065 | -55 | 0 | 28519.76 | 28430.61 | 35.153 | 29.041 | 30.199 | 1.210 | 1.164 | -1 | 28521.82 | . | . | 28394.44 | 28459.17 | 28408.14 | 28045.91 | 27720.88 | . | 0 | 0 | 0 | 0 | L0S0
40755 | 2026-11-12 22:30:06 | 28431.00 | 28431.00 | 28404.75 | 28408.25 | 1065 | -151 | 0 | 28517.37 | 28430.38 | 34.517 | 29.013 | 30.194 | 1.190 | 1.143 | -1 | 28520.04 | . | . | 28394.44 | 28459.11 | 28408.20 | 28046.05 | 27721.05 | AVPDH__V | 0 | 1 | -1 | -1 | L0S1
40756 | 2026-11-12 22:35:02 | 28408.00 | 28422.25 | 28388.50 | 28401.75 | 1065 | -135 | 0 | 28514.85 | 28430.10 | 34.462 | 29.061 | 30.199 | 1.186 | 1.141 | -1 | 28517.68 | . | . | 28394.44 | 28458.97 | 28408.22 | 28046.20 | 27721.24 | . | 0 | 0 | 0 | 0 | L0S1
40757 | 2026-11-12 22:40:52 | 28401.75 | 28417.00 | 28387.25 | 28390.75 | 1065 | 99 | 0 | 28512.32 | 28429.71 | 34.125 | 29.067 | 30.198 | 1.174 | 1.130 | -1 | 28515.07 | . | . | 28394.44 | 28458.78 | 28408.21 | 28046.34 | 27721.41 | . | 0 | 0 | 0 | 0 | L0S1
40758 | 2026-11-12 22:50:39 | 28390.75 | 28418.00 | 28384.25 | 28401.50 | 1065 | 31 | 0 | 28509.96 | 28429.43 | 34.099 | 29.114 | 30.203 | 1.171 | 1.129 | -1 | 28512.86 | . | . | 28394.44 | 28458.61 | 28408.20 | 28046.46 | 27721.56 | AVPDL__V | 0 | 1 | -1 | -1 | L0S1
```



## SPEC 1732Z (V3N0242; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (NT8 tick files), EXACT-SPLIT run-merged rows.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_80`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s60_T0_cd5`: target 40 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 18 eligible Asia signals listed (the date has 85 base signals in all sessions; the other 67 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr100<=1.2 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-05 18:59:29 | 38131 | E | +1 | +1 | BLOCK c26629.50 ema200 26674.38 | BLOCK vr1.877 | PASS state+1 | BLOCK | -
2026-11-05 19:05:47 | 38135 | E | +1 | +1 | PASS c26694.50 ema200 26675.13 | BLOCK vr1.758 | PASS state+1 | BLOCK | -
2026-11-05 19:41:03 | 38152 | E | +1 | +1 | PASS c26941.75 ema200 26703.52 | BLOCK vr1.446 | PASS state+1 | BLOCK | -
2026-11-05 19:50:28 | 38156 | E | -1 | -1 | BLOCK c26854.50 ema200 26711.32 | BLOCK vr1.385 | BLOCK state+1 | BLOCK | -
2026-11-05 20:03:33 | 38160 | E | -1 | -1 | BLOCK c26889.50 ema200 26718.31 | BLOCK vr1.329 | BLOCK state+1 | BLOCK | -
2026-11-05 20:15:07 | 38166 | E | -1 | -1 | BLOCK c26941.50 ema200 26730.41 | BLOCK vr1.436 | BLOCK state+1 | BLOCK | -
2026-11-05 20:25:12 | 38169 | E | -1 | -1 | BLOCK c26847.25 ema200 26734.88 | BLOCK vr1.381 | PASS state-1 | BLOCK | -
2026-11-05 20:56:00 | 38178 | E | +1 | +1 | PASS c26980.50 ema200 26751.88 | BLOCK vr1.274 | PASS state+1 | BLOCK | -
2026-11-05 21:09:25 | 38182 | E | +1 | +1 | PASS c27031.25 ema200 26761.22 | BLOCK vr1.291 | PASS state+1 | BLOCK | -
2026-11-05 21:15:32 | 38184 | E | +1 | +1 | PASS c27021.00 ema200 26766.78 | BLOCK vr1.267 | PASS state+1 | BLOCK | -
2026-11-05 22:35:07 | 38204 | E | -1 | -1 | BLOCK c26983.75 ema200 26823.70 | PASS vr1.026 | PASS state-1 | BLOCK | -
2026-11-05 22:57:38 | 38208 | E | +1 | +1 | PASS c26970.75 ema200 26829.53 | PASS vr1.021 | BLOCK state-1 | BLOCK | -
2026-11-05 23:33:24 | 38214 | E | +1 | +1 | PASS c27007.00 ema200 26838.00 | PASS vr1.052 | PASS state+1 | PASS | TAKEN
2026-11-06 00:23:21 | 38221 | E | -1 | -1 | BLOCK c26939.75 ema200 26848.61 | PASS vr1.088 | PASS state-1 | BLOCK | -
2026-11-06 00:30:31 | 38222 | E | -1 | -1 | BLOCK c26940.50 ema200 26849.53 | PASS vr1.095 | PASS state-1 | BLOCK | -
2026-11-06 01:02:10 | 38227 | E | -1 | -1 | BLOCK c26920.25 ema200 26855.20 | PASS vr1.138 | PASS state-1 | BLOCK | -
2026-11-06 01:07:58 | 38228 | E | -1 | -1 | BLOCK c26945.75 ema200 26856.10 | PASS vr1.134 | PASS state-1 | BLOCK | -
2026-11-06 01:59:25 | 38234 | E | +1 | +1 | PASS c26987.00 ema200 26861.87 | PASS vr1.088 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261110: 11 eligible Asia signals listed (the date has 64 base signals in all sessions; the other 53 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr100<=1.2 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-09 19:03:24 | 39300 | E | +1 | +1 | PASS c28092.00 ema200 27948.30 | PASS vr1.134 | PASS state+1 | PASS | TAKEN
2026-11-09 19:08:36 | 39301 | E | +1 | +1 | PASS c28091.25 ema200 27949.72 | PASS vr1.183 | PASS state+1 | PASS | -
2026-11-09 19:37:42 | 39305 | E | -1 | -1 | BLOCK c28023.25 ema200 27953.48 | BLOCK vr1.314 | PASS state-1 | BLOCK | -
2026-11-09 19:47:07 | 39306 | E | -1 | -1 | BLOCK c28015.00 ema200 27954.09 | BLOCK vr1.318 | PASS state-1 | BLOCK | -
2026-11-09 21:55:02 | 39327 | E | -1 | -1 | BLOCK c27995.50 ema200 27962.61 | BLOCK vr1.497 | PASS state-1 | BLOCK | -
2026-11-09 23:00:10 | 39336 | E | +1 | +1 | BLOCK c27911.50 ema200 27959.20 | BLOCK vr1.360 | BLOCK state-1 | BLOCK | -
2026-11-09 23:07:11 | 39337 | E | +1 | +1 | BLOCK c27910.00 ema200 27958.71 | BLOCK vr1.334 | BLOCK state-1 | BLOCK | -
2026-11-09 23:41:06 | 39341 | E | +1 | +1 | BLOCK c27938.75 ema200 27957.64 | BLOCK vr1.344 | BLOCK state-1 | BLOCK | -
2026-11-10 00:45:16 | 39347 | E | +1 | +1 | PASS c28044.50 ema200 27960.05 | BLOCK vr1.320 | PASS state+1 | BLOCK | -
2026-11-10 00:55:28 | 39348 | E | +1 | +1 | PASS c28034.50 ema200 27960.80 | BLOCK vr1.305 | PASS state+1 | BLOCK | -
2026-11-10 01:26:51 | 39351 | E | -1 | -1 | BLOCK c28002.75 ema200 27961.78 | BLOCK vr1.356 | BLOCK state+1 | BLOCK | -
```



## BAR SIZE TABLE for the Asia session, vsess_80 (added 03:34Z, order DIRECTIVE_20261202_0410Z item 5)
Derivation (code in the builder section above: `thr = np.maximum(svol / P, 1.0)` with P = 80, `svol[print] = sc['sess_vol'][session code][ix]`, N_eff = `ceil(thr - 1e-9)` contracts via `need`): for the Asia session (code 0) of trading date td, sess_vol(td) = MEDIAN of the Asia-session volumes (contracts, all prints) of the 20 table rows BEFORE td (rows with value > 0, at least 5, rows = corrected stats table incl. the repaired 122 dates and the MBO-filled 2026-11-02..05), trailing, whole-date constant; threshold = sess_vol / 80 (a float, NOT rounded in the table); the exact-split rule closes each bar at ceil(threshold) contracts and splits the crossing print.
```
td | prior 20 table dates | median Asia volume of those 20 (= sess_vol) | threshold = sess_vol/80 | N_eff = ceil | observed contracts per full Asia bar (local exact-split xR rows)
20261106 | 20261009 .. 20261105 | 81,574.0 | 1,019.675 | 1,020 | 1,020 on all 129 full bars
20261110 | 20261013 .. 20261109 | 86,371.5 | 1,079.644 | 1,080 | 1,080 on all 59 full bars
```
Prior-20 Asia volumes used for 20261110 (oldest first): 85,212 57,292 111,514 65,325 76,729 77,936 86,630 88,843 88,022 86,113 66,450 54,773 104,646 117,552 74,429 67,753 184,771 103,784 131,618 109,651; for 20261106 (oldest first): 56,511 61,613 85,212 57,292 111,514 65,325 76,729 77,936 86,630 88,843 88,022 86,113 66,450 54,773 104,646 117,552 74,429 67,753 184,771 103,784. Even count: np.median = mean of the 10th and 11th sorted values.
**Our N_eff EQUALS the relay's table: 1,020 for 20261106 and 1,080 for 20261110.** (The corrected table matters: the stored pre-fix table lacks the repaired days and the hole days 11-02..05.)
