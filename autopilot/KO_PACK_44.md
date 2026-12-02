# KO_PACK_44: V3N0494 (vsess_50 EXACT-SPLIT, levels_vwap_reject_20990, filters vwap+ema200+vr1000_1.3+B_ma_ema, bracket e_t40_s60_T0_cd5) - Asia V3 exact-positive (EX-PACKS, 2026-12-02; research only)

**EXACT ENGINE (V3B02 = TL3_HF_V3B02, 1 lot, book MF1, fee in, 42 months, P0 to 10-30, in-sample; EX-GATE Asia_GATE_V3C_exact.csv):** P0..P4 +14,819 / +14,017 / +8,267 / +18,564 / +6,327; Aug-Oct 2023 +1,236, Jan-Mar 2025 +3,227; max DD 14,527; worst week 4,789; 42 months +78,179; 1023 trades; long share 0.59; all five periods positive True; exact correlation with the baseline mix 0.25.
**Gate (Asia_GATE_PASS_V3.csv):** gate_status PASS, GATE_PASS_FULL = True, GATE_FULL1 = True; volume-clock cell on EXACT-SPLIT run-merged bars (N +-2% held in the gate). BOUNDARY-SENSITIVE: the edge depends on reproducing the builder bar for bar (code below). Rows in this page's vector/signals are local rebuilds (corrected scale, MBO-filled hole days) of the exact-split xR row; tape columns are not shown because the local rows start 2026-08.

## Definitions
Cell: row `vsess_50`, base `LAD_levels_vwap_reject_20990_both_WITH`, filter set `vwap+ema200+vr1000_1.3+B_ma_ema`, bracket `e_t40_s60_T0_cd5`. Bar row threshold rule for this row: threshold = max(sess_vol(td, session code)/50, 1) contracts, sess_vol = trailing-20 median of the corrected stats_sess volume of that session code.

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

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_50, 25897 bars, row first bar 2026-08-02 18:00:04 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_vwap_reject_20990_both_WITH; filter set vwap+ema200+vr1000_1.3+B_ma_ema; mask 34821)
- last PASS signal bar of this run = 25576 (2026-11-12 22:55:49 ET); base signals in eligible Asia bars 532, pass 238 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3N0494: row vsess_50, trigger trig_levels_vwap / reject / {"tol": 0.5, "conf": "body"}, filter set vwap+ema200+vr1000_1.3+B_ma_ema
#### Trigger: trig_levels_vwap variant reject {"tol": 0.5, "conf": "body"}; WITH (module side traded as emitted)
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
- Event `reject` (tol 0.5, conf body, u = 5.0 pt fixed, touch tolerance tol*u): SHORT when previous close < L, high >= L - tol*u, close < L (and close < open if conf = body); LONG when previous close > L, low <= L + tol*u, close > L (and close > open if body); edge; fade of the level.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_ma_ema.py (verbatim)
"""trend flips of EMA: price-vs-MA and fast/slow cross, with optional hysteresis band (vol units). W-GRIDA.
variants: price / cross (plain, ATR(14) unit) and price_native / cross_native (see trend_common docstring).
dict keys: len (=MA length / fast length), width (price*: hysteresis band in vol units; cross: slow/fast ratio; cross_native: hysteresis band in vol units, ratio fixed 3)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "ma_ema"
DEFAULTS = dict(variant="price", len=20, width=0.0)
GRID = {
 "price": [dict(len=n, width=w) for n in (10, 20, 50, 100) for w in (0.0, 0.25, 0.5)],
 "cross": [dict(len=n, width=r, hyst=0.0) for n in (5, 10, 20, 30) for r in (2, 3, 4)],
 "price_native": [dict(len=n, width=w) for n in (10, 20, 50, 100) for w in (0.25, 0.5, 1.0)],
 "cross_native": [dict(len=n, width=w, ratio=3) for n in (5, 10, 20, 30) for w in (0.25, 0.5, 1.0)],
}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); c = b["c"]
    if base == "price":
        m = tc.ma("ema", c, tc.leff(bars, b, params["len"], v)); w = float(params["width"])
        a = tc.vol(bars, b, v, 14) * w if w > 0 else 0.0
        return tc.hold(c > m + a, c < m - a)
    nf = tc.leff(bars, b, params["len"], v); r = params["ratio"] if v == "cross_native" else params["width"]
    f = tc.ma("ema", c, nf); s = tc.ma("ema", c, min(int(round(nf * r)), 300)); h = float(params["width"]) if v == "cross_native" else 0.0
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:04 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 2, 11, 15. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema200 | atr14 | atr100 | atr800 | vr100 | vr800 | state_ma_ema | VWAP0 | RVWAP0 | LVWAP0 | YVWAP | AVPDH | AVPDL | WVWAP | MVWAP | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
25517 | 2026-11-12 16:03:21 | 28418.50 | 28420.25 | 28406.50 | 28408.00 | 456 | -52 | 0 | 28338.64 | 28334.14 | 23.475 | 40.241 | 39.220 | 0.583 | 0.599 | 1 | 28338.68 | . | . | 28473.04 | 28372.84 | 28397.18 | 28036.37 | 27710.00 | . | 0 | 0 | 0 | 0 | L1S0
25518 | 2026-11-12 16:04:10 | 28407.75 | 28409.00 | 28390.75 | 28392.75 | 456 | -34 | 0 | 28338.68 | 28334.72 | 23.102 | 40.021 | 39.194 | 0.577 | 0.589 | 1 | 28338.78 | . | . | 28473.04 | 28372.88 | 28397.18 | 28036.51 | 27710.17 | . | 0 | 0 | 0 | 0 | L1S0
25519 | 2026-11-12 16:04:46 | 28393.75 | 28398.00 | 28375.75 | 28379.25 | 456 | -104 | 0 | 28338.71 | 28335.16 | 23.041 | 39.844 | 39.172 | 0.578 | 0.588 | -1 | 28338.85 | . | . | 28473.04 | 28372.90 | 28397.19 | 28036.60 | 27710.29 | AVPDL__V | 0 | 1 | -1 | -1 | L0S0
25520 | 2026-11-12 16:05:01 | 28379.25 | 28408.50 | 28378.25 | 28406.25 | 456 | 140 | 0 | 28338.75 | 28335.87 | 23.556 | 39.748 | 39.161 | 0.593 | 0.602 | 1 | 28338.85 | . | . | 28473.04 | 28372.90 | 28397.19 | 28036.60 | 27710.29 | . | 0 | 0 | 0 | 0 | L1S0
25521 | 2026-11-12 16:05:12 | 28406.25 | 28428.25 | 28402.50 | 28426.50 | 456 | -22 | 0 | 28338.80 | 28336.77 | 23.713 | 39.608 | 39.145 | 0.599 | 0.606 | 1 | 28338.90 | . | . | 28473.04 | 28372.92 | 28397.18 | 28036.70 | 27710.41 | . | 0 | 0 | 0 | 0 | L1S0
25522 | 2026-11-12 16:05:33 | 28426.50 | 28432.25 | 28414.00 | 28418.00 | 456 | -38 | 0 | 28338.86 | 28337.58 | 23.323 | 39.394 | 39.118 | 0.592 | 0.596 | 1 | 28338.90 | . | . | 28473.04 | 28372.92 | 28397.18 | 28036.70 | 27710.41 | . | 0 | 0 | 0 | 0 | L1S0
25523 | 2026-11-12 16:06:17 | 28418.50 | 28426.50 | 28415.00 | 28426.50 | 456 | 34 | 0 | 28338.91 | 28338.46 | 22.478 | 39.115 | 39.084 | 0.575 | 0.575 | 1 | 28338.90 | . | . | 28473.04 | 28372.92 | 28397.18 | 28036.70 | 27710.41 | . | 0 | 0 | 0 | 0 | L1S0
25524 | 2026-11-12 16:06:37 | 28426.50 | 28450.00 | 28422.50 | 28449.25 | 456 | 152 | 0 | 28338.98 | 28339.57 | 22.837 | 38.999 | 39.069 | 0.586 | 0.585 | 1 | 28339.05 | . | . | 28473.04 | 28372.98 | 28397.20 | 28036.89 | 27710.64 | . | 0 | 0 | 0 | 0 | L1S0
25525 | 2026-11-12 16:07:06 | 28448.25 | 28456.00 | 28435.00 | 28435.00 | 456 | -80 | 0 | 28339.04 | 28340.52 | 22.706 | 38.819 | 39.047 | 0.585 | 0.581 | 1 | 28339.05 | . | . | 28473.04 | 28372.98 | 28397.20 | 28036.89 | 27710.64 | . | 0 | 0 | 0 | 0 | L1S0
25526 | 2026-11-12 16:08:38 | 28434.75 | 28440.25 | 28426.75 | 28430.25 | 456 | 0 | 0 | 28339.11 | 28341.41 | 22.048 | 38.566 | 39.015 | 0.572 | 0.565 | 1 | 28339.21 | . | . | 28473.04 | 28373.07 | 28397.24 | 28037.05 | 27710.83 | . | 0 | 0 | 0 | 0 | L1S0
25527 | 2026-11-12 16:09:59 | 28431.00 | 28434.50 | 28421.00 | 28427.25 | 456 | 26 | 0 | 28339.16 | 28342.26 | 21.437 | 38.315 | 38.983 | 0.560 | 0.550 | 1 | 28339.25 | . | . | 28473.04 | 28373.09 | 28397.25 | 28037.09 | 27710.89 | . | 0 | 0 | 0 | 0 | L1S0
25528 | 2026-11-12 16:11:36 | 28426.00 | 28428.00 | 28420.50 | 28422.25 | 456 | 18 | 0 | 28339.22 | 28343.06 | 20.442 | 38.007 | 38.944 | 0.538 | 0.525 | 1 | 28339.28 | . | . | 28473.04 | 28373.11 | 28397.26 | 28037.12 | 27710.93 | . | 0 | 0 | 0 | 0 | L1S0
25529 | 2026-11-12 16:12:19 | 28423.25 | 28445.75 | 28423.25 | 28443.25 | 456 | 146 | 0 | 28339.28 | 28344.06 | 20.660 | 37.862 | 38.924 | 0.546 | 0.531 | 1 | 28339.36 | . | . | 28473.04 | 28373.15 | 28397.28 | 28037.22 | 27711.04 | . | 0 | 0 | 0 | 0 | L1S0
25530 | 2026-11-12 16:13:04 | 28443.25 | 28447.50 | 28432.75 | 28436.25 | 456 | -64 | 0 | 28339.35 | 28344.97 | 20.238 | 37.631 | 38.894 | 0.538 | 0.520 | 1 | 28339.42 | . | . | 28473.04 | 28373.17 | 28397.29 | 28037.28 | 27711.11 | . | 0 | 0 | 0 | 0 | L1S0
25531 | 2026-11-12 16:14:58 | 28435.75 | 28436.50 | 28424.25 | 28433.50 | 456 | -74 | 0 | 28339.41 | 28345.85 | 19.668 | 37.377 | 38.861 | 0.526 | 0.506 | 1 | 28339.51 | . | . | 28473.04 | 28373.23 | 28397.32 | 28037.37 | 27711.23 | . | 0 | 0 | 0 | 0 | L1S0
25532 | 2026-11-12 16:16:55 | 28433.50 | 28434.75 | 28408.75 | 28421.25 | 456 | -64 | 0 | 28339.46 | 28346.61 | 20.120 | 37.263 | 38.845 | 0.540 | 0.518 | 1 | 28339.54 | . | . | 28473.04 | 28373.24 | 28397.32 | 28037.40 | 27711.27 | . | 0 | 0 | 0 | 0 | L1S0
25533 | 2026-11-12 16:19:53 | 28420.75 | 28423.75 | 28400.50 | 28400.50 | 456 | -14 | 0 | 28339.50 | 28347.14 | 20.344 | 37.123 | 38.825 | 0.548 | 0.524 | -1 | 28339.60 | . | . | 28473.04 | 28373.27 | 28397.34 | 28037.47 | 27711.35 | . | 0 | 0 | 0 | 0 | L0S0
25534 | 2026-11-12 16:23:47 | 28400.50 | 28403.00 | 28384.00 | 28396.25 | 456 | -56 | 0 | 28339.54 | 28347.63 | 20.248 | 36.942 | 38.800 | 0.548 | 0.522 | -1 | 28339.66 | . | . | 28473.04 | 28373.30 | 28397.35 | 28037.54 | 27711.44 | . | 0 | 0 | 0 | 0 | L0S0
25535 | 2026-11-12 16:26:36 | 28395.25 | 28412.75 | 28394.25 | 28405.75 | 456 | 24 | 0 | 28339.58 | 28348.21 | 20.123 | 36.758 | 38.775 | 0.547 | 0.519 | -1 | 28339.70 | . | . | 28473.04 | 28373.31 | 28397.35 | 28037.61 | 27711.52 | . | 0 | 0 | 0 | 0 | L0S0
25536 | 2026-11-12 16:29:34 | 28405.75 | 28437.25 | 28402.75 | 28434.75 | 456 | -6 | 0 | 28339.64 | 28349.07 | 21.150 | 36.735 | 38.770 | 0.576 | 0.546 | 1 | 28339.74 | . | . | 28473.04 | 28373.33 | 28397.35 | 28037.66 | 27711.59 | . | 0 | 0 | 0 | 0 | L1S0
25537 | 2026-11-12 16:32:55 | 28434.50 | 28441.75 | 28432.00 | 28440.00 | 456 | 52 | 0 | 28339.70 | 28349.97 | 20.335 | 36.465 | 38.733 | 0.558 | 0.525 | 1 | 28339.80 | . | . | 28473.04 | 28373.36 | 28397.36 | 28037.73 | 27711.67 | . | 0 | 0 | 0 | 0 | L1S0
25538 | 2026-11-12 16:34:15 | 28440.50 | 28447.50 | 28427.50 | 28429.25 | 456 | -8 | 0 | 28339.76 | 28350.76 | 20.311 | 36.300 | 38.710 | 0.560 | 0.525 | 1 | 28339.86 | . | . | 28473.04 | 28373.39 | 28397.37 | 28037.79 | 27711.75 | . | 0 | 0 | 0 | 0 | L1S0
25539 | 2026-11-12 16:35:38 | 28429.00 | 28450.50 | 28424.50 | 28447.50 | 456 | 152 | 0 | 28339.83 | 28351.73 | 20.718 | 36.197 | 38.694 | 0.572 | 0.535 | 1 | 28339.90 | . | . | 28473.04 | 28373.41 | 28397.38 | 28037.83 | 27711.79 | . | 0 | 0 | 0 | 0 | L1S0
25540 | 2026-11-12 16:40:26 | 28447.25 | 28450.00 | 28421.75 | 28423.00 | 456 | -66 | 0 | 28339.89 | 28352.43 | 21.256 | 36.118 | 38.681 | 0.589 | 0.550 | 1 | 28339.98 | . | . | 28473.04 | 28373.46 | 28397.41 | 28037.92 | 27711.90 | . | 0 | 0 | 0 | 0 | L1S0
25541 | 2026-11-12 16:44:57 | 28422.75 | 28424.25 | 28414.50 | 28418.25 | 456 | -98 | 0 | 28339.94 | 28353.09 | 20.434 | 35.854 | 38.645 | 0.570 | 0.529 | -1 | 28340.05 | . | . | 28473.04 | 28373.49 | 28397.42 | 28037.99 | 27711.99 | . | 0 | 0 | 0 | 0 | L0S0
25542 | 2026-11-12 16:45:41 | 28418.25 | 28418.25 | 28395.75 | 28404.00 | 456 | -40 | 0 | 28339.98 | 28353.60 | 20.582 | 35.721 | 38.625 | 0.576 | 0.533 | -1 | 28340.10 | . | . | 28473.04 | 28373.52 | 28397.43 | 28038.05 | 27712.06 | . | 0 | 0 | 0 | 0 | L0S0
25543 | 2026-11-12 16:48:27 | 28403.75 | 28408.75 | 28398.50 | 28405.00 | 456 | -34 | 0 | 28340.02 | 28354.11 | 19.844 | 35.466 | 38.589 | 0.560 | 0.514 | -1 | 28340.12 | . | . | 28473.04 | 28373.52 | 28397.44 | 28038.07 | 27712.09 | AVPDL__V | 1 | 0 | 1 | 1 | L0S0
25544 | 2026-11-12 16:53:40 | 28404.25 | 28408.50 | 28395.75 | 28403.50 | 456 | 76 | 0 | 28340.06 | 28354.60 | 19.337 | 35.239 | 38.557 | 0.549 | 0.502 | -1 | 28340.19 | . | . | 28473.04 | 28373.55 | 28397.44 | 28038.18 | 27712.22 | . | 0 | 0 | 0 | 0 | L0S0
25545 | 2026-11-12 16:58:10 | 28403.50 | 28414.00 | 28403.25 | 28407.75 | 456 | -14 | 0 | 28340.11 | 28355.13 | 18.724 | 34.994 | 38.522 | 0.535 | 0.486 | -1 | 28340.23 | . | . | 28473.04 | 28373.57 | 28397.44 | 28038.23 | 27712.29 | . | 0 | 0 | 0 | 0 | L0S0
25546 | 2026-11-12 16:59:59 | 28406.75 | 28408.25 | 28399.75 | 28401.50 | 246 | -20 | 1 | 28340.13 | 28355.59 | 17.993 | 34.729 | 38.485 | 0.518 | 0.468 | -1 | 28340.27 | . | . | 28473.04 | 28373.59 | 28397.45 | 28038.30 | 27712.37 | . | 0 | 0 | 0 | 0 | L0S0
25547 | 2026-11-12 18:08:01 | 28399.25 | 28486.50 | 28393.50 | 28465.50 | 1703 | 287 | 0 | 28448.50 | 28356.68 | 23.351 | 35.312 | 38.553 | 0.661 | 0.606 | 1 | 28340.29 | . | . | 28473.04 | 28373.59 | 28397.45 | 28038.31 | 27712.39 | AVPDL__V | 1 | 0 | 1 | 1 | L1S0
25548 | 2026-11-12 18:21:49 | 28465.50 | 28488.00 | 28462.50 | 28474.25 | 1703 | -59 | 0 | 28461.71 | 28357.85 | 23.504 | 35.214 | 38.537 | 0.667 | 0.610 | 1 | . | . | . | 28394.44 | 28448.67 | 28398.37 | 28038.58 | 27712.71 | . | 0 | 0 | 0 | 0 | L1S0
25549 | 2026-11-12 18:33:09 | 28474.50 | 28507.75 | 28464.50 | 28504.75 | 1703 | 217 | 0 | 28471.92 | 28359.31 | 24.915 | 35.294 | 38.542 | 0.706 | 0.646 | 1 | . | . | . | 28394.44 | 28448.80 | 28398.58 | 28038.81 | 27712.97 | . | 0 | 0 | 0 | 0 | L1S0
25550 | 2026-11-12 18:38:34 | 28505.00 | 28554.75 | 28505.00 | 28543.50 | 1703 | 303 | 0 | 28487.54 | 28361.15 | 26.707 | 35.441 | 38.557 | 0.754 | 0.693 | 1 | 28468.88 | . | . | 28394.44 | 28449.06 | 28398.90 | 28039.11 | 27713.32 | . | 0 | 0 | 0 | 0 | L1S0
25551 | 2026-11-12 18:42:30 | 28543.50 | 28600.00 | 28534.00 | 28584.25 | 1703 | 181 | 0 | 28504.58 | 28363.37 | 29.513 | 35.747 | 38.591 | 0.826 | 0.765 | 1 | 28482.02 | . | . | 28394.44 | 28449.48 | 28399.27 | 28039.37 | 27713.61 | . | 0 | 0 | 0 | 0 | L1S0
25552 | 2026-11-12 18:45:44 | 28584.25 | 28607.75 | 28551.75 | 28568.50 | 1703 | -109 | 0 | 28516.49 | 28365.41 | 31.405 | 35.949 | 38.613 | 0.874 | 0.813 | 1 | 28492.62 | . | . | 28394.44 | 28449.93 | 28399.62 | 28039.59 | 27713.85 | . | 0 | 0 | 0 | 0 | L1S0
25553 | 2026-11-12 18:52:36 | 28568.75 | 28570.25 | 28513.25 | 28517.25 | 1703 | -237 | 0 | 28518.93 | 28366.92 | 33.233 | 36.160 | 38.636 | 0.919 | 0.860 | 1 | 28511.73 | . | . | 28394.44 | 28450.97 | 28400.40 | 28040.03 | 27714.31 | . | 0 | 0 | 0 | 0 | L0S0
25554 | 2026-11-12 19:00:32 | 28515.25 | 28565.00 | 28512.50 | 28562.50 | 1703 | 253 | 0 | 28522.40 | 28368.87 | 34.610 | 36.323 | 38.653 | 0.953 | 0.895 | 1 | 28515.48 | . | . | 28394.44 | 28451.52 | 28400.86 | 28040.34 | 27714.66 | VWAP0__V | 1 | 0 | 1 | 1 | L1S0
25555 | 2026-11-12 19:06:30 | 28561.75 | 28588.50 | 28558.25 | 28572.00 | 1703 | -101 | 0 | 28528.01 | 28370.89 | 34.298 | 36.262 | 38.643 | 0.946 | 0.888 | 1 | 28517.77 | . | . | 28394.44 | 28451.96 | 28401.23 | 28040.59 | 27714.94 | . | 0 | 0 | 0 | 0 | L1S0
25556 | 2026-11-12 19:16:54 | 28572.50 | 28593.00 | 28551.75 | 28572.75 | 1703 | -37 | 0 | 28532.46 | 28372.90 | 34.795 | 36.312 | 38.646 | 0.958 | 0.900 | 1 | 28524.05 | . | . | 28394.44 | 28452.71 | 28401.80 | 28040.92 | 27715.29 | . | 0 | 0 | 0 | 0 | L1S0
25557 | 2026-11-12 19:26:29 | 28572.25 | 28573.75 | 28521.50 | 28526.00 | 1703 | -209 | 0 | 28533.18 | 28374.42 | 36.042 | 36.472 | 38.663 | 0.988 | 0.932 | 1 | 28528.90 | . | . | 28394.44 | 28453.40 | 28402.34 | 28041.23 | 27715.62 | . | 0 | 0 | 0 | 0 | L0S0
25558 | 2026-11-12 19:35:50 | 28526.00 | 28527.50 | 28489.00 | 28489.00 | 1703 | -161 | 0 | 28530.57 | 28375.56 | 36.217 | 36.492 | 38.663 | 0.992 | 0.937 | -1 | 28531.33 | . | . | 28394.44 | 28454.08 | 28402.89 | 28041.59 | 27716.01 | . | 0 | 0 | 0 | 0 | L0S0
25559 | 2026-11-12 19:45:11 | 28489.00 | 28491.50 | 28453.00 | 28476.00 | 1703 | 39 | 0 | 28526.18 | 28376.56 | 36.380 | 36.512 | 38.662 | 0.996 | 0.941 | -1 | 28530.36 | . | . | 28394.44 | 28454.41 | 28403.21 | 28041.84 | 27716.29 | . | 0 | 0 | 0 | 0 | L0S0
25560 | 2026-11-12 19:58:50 | 28476.25 | 28503.75 | 28472.75 | 28499.75 | 1703 | 125 | 0 | 28523.74 | 28377.78 | 35.996 | 36.457 | 38.653 | 0.987 | 0.931 | 1 | 28525.77 | . | . | 28394.44 | 28454.58 | 28403.49 | 28042.15 | 27716.65 | . | 0 | 0 | 0 | 0 | L0S0
25561 | 2026-11-12 20:06:05 | 28500.00 | 28502.00 | 28446.25 | 28455.25 | 1703 | -253 | 0 | 28520.02 | 28378.55 | 37.407 | 36.650 | 38.674 | 1.021 | 0.967 | -1 | 28522.91 | . | . | 28394.44 | 28454.75 | 28403.75 | 28042.41 | 27716.95 | . | 0 | 0 | 0 | 0 | L0S0
25562 | 2026-11-12 20:14:24 | 28455.75 | 28514.00 | 28455.75 | 28510.00 | 1703 | 329 | 0 | 28518.34 | 28379.86 | 38.931 | 36.871 | 38.699 | 1.056 | 1.006 | 1 | 28519.66 | . | . | 28394.44 | 28454.88 | 28403.98 | 28042.67 | 27717.26 | AVPDH__V | 1 | 0 | 1 | 1 | L0S0
25563 | 2026-11-12 20:21:20 | 28510.00 | 28564.50 | 28505.25 | 28561.00 | 1703 | 109 | 0 | 28519.83 | 28381.66 | 40.383 | 37.095 | 38.725 | 1.089 | 1.043 | 1 | 28517.57 | . | . | 28394.44 | 28455.04 | 28404.22 | 28042.92 | 27717.55 | . | 0 | 0 | 0 | 0 | L1S0
25564 | 2026-11-12 20:30:35 | 28562.50 | 28572.00 | 28529.25 | 28561.00 | 1703 | -57 | 0 | 28521.73 | 28383.45 | 40.552 | 37.151 | 38.730 | 1.092 | 1.047 | 1 | 28518.23 | . | . | 28394.44 | 28455.46 | 28404.61 | 28043.21 | 27717.87 | . | 0 | 0 | 0 | 0 | L1S0
25565 | 2026-11-12 20:43:29 | 28561.00 | 28570.00 | 28532.25 | 28543.00 | 1703 | 51 | 0 | 28523.14 | 28385.04 | 40.352 | 37.157 | 38.729 | 1.086 | 1.042 | 1 | 28520.03 | . | . | 28394.44 | 28455.99 | 28405.06 | 28043.51 | 27718.20 | . | 0 | 0 | 0 | 0 | L1S0
25566 | 2026-11-12 21:00:01 | 28543.75 | 28573.25 | 28537.25 | 28570.00 | 1703 | 123 | 0 | 28524.99 | 28386.88 | 40.041 | 37.146 | 38.725 | 1.078 | 1.034 | 1 | 28521.91 | . | . | 28394.44 | 28456.58 | 28405.55 | 28043.83 | 27718.55 | . | 0 | 0 | 0 | 0 | L1S0
25567 | 2026-11-12 21:10:44 | 28569.25 | 28582.25 | 28545.00 | 28565.75 | 1703 | -121 | 0 | 28526.86 | 28388.66 | 39.842 | 37.147 | 38.724 | 1.073 | 1.029 | 1 | 28523.89 | . | . | 28394.44 | 28457.19 | 28406.05 | 28044.16 | 27718.90 | . | 0 | 0 | 0 | 0 | L1S0
25568 | 2026-11-12 21:18:07 | 28565.50 | 28567.50 | 28501.25 | 28512.25 | 1703 | -221 | 0 | 28526.87 | 28389.89 | 41.728 | 37.438 | 38.758 | 1.115 | 1.077 | -1 | 28525.76 | . | . | 28394.44 | 28457.75 | 28406.51 | 28044.44 | 27719.21 | . | 0 | 0 | 0 | 0 | L0S0
25569 | 2026-11-12 21:29:18 | 28510.00 | 28530.00 | 28484.25 | 28530.00 | 1703 | 107 | 0 | 28526.34 | 28391.28 | 42.015 | 37.521 | 38.767 | 1.120 | 1.084 | 1 | 28526.20 | . | . | 28394.44 | 28458.22 | 28406.94 | 28044.76 | 27719.56 | . | 0 | 0 | 0 | 0 | L1S0
25570 | 2026-11-12 21:44:14 | 28530.00 | 28548.00 | 28501.75 | 28503.50 | 1703 | -113 | 0 | 28525.98 | 28392.40 | 42.318 | 37.608 | 38.776 | 1.125 | 1.091 | -1 | 28525.48 | . | . | 28394.44 | 28458.50 | 28407.25 | 28045.03 | 27719.87 | . | 0 | 0 | 0 | 0 | L0S0
25571 | 2026-11-12 21:58:49 | 28503.25 | 28511.75 | 28460.75 | 28487.75 | 1703 | -55 | 0 | 28524.41 | 28393.35 | 42.938 | 37.742 | 38.791 | 1.138 | 1.107 | -1 | 28525.65 | . | . | 28394.44 | 28458.89 | 28407.63 | 28045.32 | 27720.20 | . | 0 | 0 | 0 | 0 | L0S0
25572 | 2026-11-12 22:12:14 | 28489.75 | 28510.75 | 28452.00 | 28465.25 | 1703 | -97 | 0 | 28522.55 | 28394.06 | 44.067 | 37.952 | 38.816 | 1.161 | 1.135 | -1 | 28524.08 | . | . | 28394.44 | 28459.04 | 28407.87 | 28045.59 | 27720.50 | . | 0 | 0 | 0 | 0 | L0S0
25573 | 2026-11-12 22:23:08 | 28465.25 | 28467.50 | 28421.75 | 28423.50 | 1703 | -129 | 0 | 28519.40 | 28394.35 | 44.187 | 38.030 | 38.825 | 1.162 | 1.138 | -1 | 28522.50 | . | . | 28394.44 | 28459.17 | 28408.10 | 28045.85 | 27720.81 | . | 0 | 0 | 0 | 0 | L0S0
25574 | 2026-11-12 22:34:00 | 28422.50 | 28428.25 | 28388.50 | 28389.50 | 1703 | -273 | 0 | 28515.21 | 28394.31 | 43.870 | 38.047 | 38.826 | 1.153 | 1.130 | -1 | 28519.52 | . | . | 28394.44 | 28459.08 | 28408.21 | 28046.09 | 27721.10 | . | 0 | 0 | 0 | 0 | L0S1
25575 | 2026-11-12 22:44:00 | 28388.50 | 28417.00 | 28384.25 | 28402.50 | 1703 | 217 | 0 | 28511.28 | 28394.39 | 43.076 | 37.994 | 38.819 | 1.134 | 1.110 | -1 | 28515.58 | . | . | 28394.44 | 28458.82 | 28408.21 | 28046.31 | 27721.38 | . | 0 | 0 | 0 | 0 | L0S0
25576 | 2026-11-12 22:55:49 | 28401.75 | 28418.00 | 28357.75 | 28358.50 | 1703 | -221 | 0 | 28506.84 | 28394.03 | 44.303 | 38.217 | 38.845 | 1.159 | 1.140 | -1 | 28511.61 | . | . | 28394.44 | 28458.50 | 28408.19 | 28046.52 | 27721.65 | AVPDL__V | 0 | 1 | -1 | -1 | L0S1
```



## SPEC 1732Z (V3N0494; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (NT8 tick files), EXACT-SPLIT run-merged rows.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_50`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s60_T0_cd5`: target 40 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 14 eligible Asia signals listed (the date has 67 base signals in all sessions; the other 53 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr1000<=1.3 (value) | B_ma_ema (value) | ALL | TAKEN
2026-11-05 18:58:18 | 23927 | E | +1 | +1 | PASS c26594.25>vw26546.24 | BLOCK c26594.25 ema200 26780.37 | BLOCK vr2.013 | PASS state+1 | BLOCK | -
2026-11-05 19:35:59 | 23939 | E | +1 | +1 | PASS c26956.00>vw26656.74 | PASS c26956.00 ema200 26785.03 | BLOCK vr1.967 | PASS state+1 | BLOCK | -
2026-11-05 19:46:10 | 23942 | E | -1 | -1 | BLOCK c26900.75<vw26684.60 | BLOCK c26900.75 ema200 26789.76 | BLOCK vr1.888 | BLOCK state+1 | BLOCK | -
2026-11-05 19:55:52 | 23944 | E | -1 | -1 | BLOCK c26877.75<vw26696.65 | BLOCK c26877.75 ema200 26791.51 | BLOCK vr1.834 | BLOCK state+1 | BLOCK | -
2026-11-05 20:10:41 | 23948 | E | -1 | -1 | BLOCK c26880.00<vw26718.38 | BLOCK c26880.00 ema200 26795.76 | BLOCK vr1.861 | BLOCK state+1 | BLOCK | -
2026-11-05 20:25:12 | 23951 | E | -1 | -1 | BLOCK c26847.25<vw26733.44 | BLOCK c26847.25 ema200 26799.12 | BLOCK vr2.000 | PASS state-1 | BLOCK | -
2026-11-05 20:57:30 | 23957 | E | -1 | -1 | BLOCK c26953.75<vw26759.25 | BLOCK c26953.75 ema200 26807.17 | BLOCK vr1.989 | BLOCK state+1 | BLOCK | -
2026-11-05 21:01:51 | 23958 | E | +1 | +1 | PASS c27000.75>vw26763.83 | PASS c27000.75 ema200 26809.10 | BLOCK vr2.023 | PASS state+1 | BLOCK | -
2026-11-05 21:19:07 | 23961 | E | +1 | +1 | PASS c27066.50>vw26780.00 | PASS c27066.50 ema200 26816.00 | BLOCK vr1.925 | PASS state+1 | BLOCK | -
2026-11-05 22:35:43 | 23973 | E | -1 | -1 | BLOCK c26965.00<vw26838.31 | BLOCK c26965.00 ema200 26845.61 | BLOCK vr1.689 | PASS state-1 | BLOCK | -
2026-11-05 23:02:13 | 23976 | E | -1 | -1 | BLOCK c26962.75<vw26844.80 | BLOCK c26962.75 ema200 26849.43 | BLOCK vr1.634 | PASS state-1 | BLOCK | -
2026-11-06 00:35:50 | 23985 | E | +1 | +1 | PASS c26979.00>vw26861.39 | PASS c26979.00 ema200 26861.03 | BLOCK vr1.625 | BLOCK state-1 | BLOCK | -
2026-11-06 01:10:19 | 23988 | E | -1 | -1 | BLOCK c26941.00<vw26865.36 | BLOCK c26941.00 ema200 26863.79 | BLOCK vr1.576 | PASS state-1 | BLOCK | -
2026-11-06 01:35:19 | 23990 | E | +1 | +1 | PASS c26935.00>vw26867.14 | PASS c26935.00 ema200 26865.21 | BLOCK vr1.535 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261110: 8 eligible Asia signals listed (the date has 54 base signals in all sessions; the other 46 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr1000<=1.3 (value) | B_ma_ema (value) | ALL | TAKEN
2026-11-09 18:51:48 | 24660 | E | +1 | +1 | PASS c28067.00>vw28056.06 | PASS c28067.00 ema200 27841.10 | PASS vr0.522 | PASS state+1 | PASS | TAKEN
2026-11-09 19:05:07 | 24661 | E | +1 | +1 | PASS c28095.00>vw28063.46 | PASS c28095.00 ema200 27843.63 | PASS vr0.583 | PASS state+1 | PASS | -
2026-11-09 20:08:21 | 24668 | E | -1 | -1 | PASS c28005.75<vw28040.42 | BLOCK c28005.75 ema200 27855.86 | PASS vr0.801 | PASS state-1 | BLOCK | -
2026-11-09 21:29:43 | 24676 | E | -1 | -1 | PASS c28013.50<vw28022.32 | BLOCK c28013.50 ema200 27866.62 | PASS vr1.010 | PASS state-1 | BLOCK | -
2026-11-09 21:45:05 | 24677 | E | -1 | -1 | PASS c28005.25<vw28021.28 | BLOCK c28005.25 ema200 27868.00 | PASS vr1.021 | PASS state-1 | BLOCK | -
2026-11-09 22:57:27 | 24683 | E | +1 | +1 | BLOCK c27907.75>vw28001.62 | PASS c27907.75 ema200 27871.61 | PASS vr1.038 | BLOCK state-1 | BLOCK | -
2026-11-09 23:20:29 | 24685 | E | +1 | +1 | BLOCK c27940.00>vw27995.32 | PASS c27940.00 ema200 27872.54 | PASS vr1.060 | BLOCK state-1 | BLOCK | -
2026-11-10 00:33:46 | 24689 | E | +1 | +1 | PASS c27997.50>vw27992.11 | PASS c27997.50 ema200 27876.65 | PASS vr1.037 | PASS state+1 | PASS | TAKEN
```

