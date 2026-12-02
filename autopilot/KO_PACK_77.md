# KO_PACK_77: NMC09 (NY AM, pasl_10, levels_vwap_bands_false_break_native_51317, filters ema100+vr100_1.5+dlt+B_macd, bracket d_x25_T10_cd1, INV) - NY AM add-on candidate for NY-FIB (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_ALL_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +15,314 / +9,433 / +12,221 / +5,242 / +4,991; Aug-Oct 2023 +2,415, Jan-Mar 2025 +717; max DD 12,442; worst week 3,532; 42 months +50,088; 1455 trades; long share 0.54; all five periods positive True; corr with NY-FIB +0.031, with the stack +0.113. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out 6/10, income +10.1%, DD -1.9%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +5,624 on 120 trades; tape chain, not the exact engine).
**Direction label:** INV = the module side is flipped = trade WITH the break that the module calls failed (long after the up-break, short after the down-break): these are trend-style entries, NOT fades. Do not call this cell a fade.
Family note (EX-LON2): these 7 NY AM cells are 6 distinct triggers; NMA06 / NMA07 / NMA09 share the regchan_break family (daily correlation 0.39-0.74); correlations among the 7 are 0.00-0.18 outside that family.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `pasl_10`, base `LAD_levels_vwap_bands_false_break_native_51317_both_INV`, filter set `ema100+vr100_1.5+dlt+B_macd`, bracket `d_x25_T10_cd1`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

## Bar row: pasl_10 (price-action swing legs; scale-dependent)
```
# th_bars/kernels.py k_pasl (verbatim)
@njit(cache=True)
def k_pasl(ts,px,sz,side,iid,key,thmin,kf,cap):
    """price-action swing legs: like directional-change legs, but the reversal needed to confirm a pivot is max(thmin, kf * length of the previous completed leg) ticks (a retrace of kf of the last leg = a pivot)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; ext=0; st=0; vol=0;n=0;dlt=0;t0=0; ehi=0; elo=0; te=0; last=0.0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]
        if not started:
            started=True; d=0; ehi=p; elo=p; st=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]; last=0.0
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        th=max(float(thmin[i]),kf*last)
        if d==0:
            if p>ehi: ehi=p
            if p<elo: elo=p
            if p-elo>=th: d=1; st=elo; ext=p; te=ts[i]
            elif ehi-p>=th: d=-1; st=ehi; ext=p; te=ts[i]
        elif d==1:
            if p>ext: ext=p; te=ts[i]
            elif ext-p>=th:
                _emit(out,nb,key[i],bidx,st,ext,st,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(ext-st); st=ext; d=-1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
        else:
            if p<ext: ext=p; te=ts[i]
            elif p-ext>=th:
                _emit(out,nb,key[i],bidx,st,st,ext,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(st-ext); st=ext; d=1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
    return out[:nb]
# th_bars/kernels.py _emit (verbatim)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
# th_bars/build_month.py call: save(f'pasl_{p}', k_pasl(ts,px,sz,side,iid,key,rs(p),0.5,cap)) with rs = lambda p: np.maximum(2,np.round(p*S['rng'])).astype(np.int64); p = 10
```
Plain description: prices in ticks. thmin = max(2, round(10 x s_rng(td))) ticks per print (table below), kf = 0.5. The reversal needed to confirm a pivot is th = max(thmin, 0.5 x length of the previous completed leg) ticks. A leg is emitted (one bar per completed swing leg: open = leg start, close = leg extreme, high/low accordingly) when price retraces th from the running extreme; known_ts = the retracing print's time (the bar is known when the reversal is confirmed, not at the extreme); the next leg starts at the old extreme. d = 0 start: direction set when price moves th off the running low/high. Session or contract change restarts the state (started = False, last = 0). ENTRY is at the closing of that confirmation print: market order stamped t_close + 1 s.
| trading date | abs_rng (points, median of prior 20 table rows) | s_rng = abs_rng / 191.5 | thmin = max(2, round(10 x s_rng)) ticks | in points |
|---|---|---|---|---|
| 20261106 | 561.000 | 2.929504 | 29 | 7.25 |
| 20261109 | 583.750 | 3.048303 | 30 | 7.50 |
| 20261110 | 625.375 | 3.265666 | 33 | 8.25 |
 Rule: s_rng(td) = median of the prior up to 20 rows of the corrected stats table `rng` (rows > 0, at least 5; else the median of the first 60 rows) / R0, R0 rng = 191.5 pt (autopilot/EX_SCALEFIX_stats_day_fixed.csv); one value per trading date, the same for every session of that date; np.round is half-to-even. Arithmetic only (no in-sample / held-out label).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=3 regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pasl_10, 36985 bars, row first bar 2026-08-02 18:00:00 ET, last bar 2026-11-13 16:36:15 ET; base LAD_levels_vwap_bands_false_break_native_51317_both_INV; filter set ema100+vr100_1.5+dlt+B_macd; mask 20610)
- last PASS signal bar of this run = 36764 (2026-11-13 11:04:00 ET); base signals in eligible NY AM bars 2902, pass 146 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMC09: row pasl_10, trigger trig_levels_vwap_bands / false_break_native / {"M": 2, "k": 0.5}, filter set ema100+vr100_1.5+dlt+B_macd
#### Trigger: trig_levels_vwap_bands variant false_break_native {"M": 2, "k": 0.5}; the cell is INVERSE (module side flipped, filters / entry / bracket on the flipped side)
- trig_levels_vwap_bands.py is a shim to triggers_d/lv_vwap_bands.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['VWAP1__U', 'VWAP1__D', 'VWAP2__U', 'VWAP2__D', 'RVWAP1__U', 'RVWAP1__D', 'RVWAP2__U', 'RVWAP2__D', 'LVWAP1__U', 'LVWAP1__D', 'LVWAP2__U', 'LVWAP2__D']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD family D level trigger: vwap_bands. +-1 / +-2 sigma bands of session, RTH and London anchored VWAPs (break / re-entry fade / walk the band = break n=3)."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='vwap_bands'; OWNER='W-GRIDD'; DATA_NEED='none'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['VWAP1__U','VWAP1__D','VWAP2__U','VWAP2__D','RVWAP1__U','RVWAP1__D','RVWAP2__U','RVWAP2__D','LVWAP1__U','LVWAP1__D','LVWAP2__U','LVWAP2__D']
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
- Event `false_break` (M 2, k 0.5, u = median(h-l) of the previous 100 bars, floor 0.5, NaN first ~20 bars (bar-native)): up_j = close_j > L_j + k*u, dn_j = close_j < L_j - k*u (k*u = 0.5 u here); roll_any(m, M) = True at bar j if m was True at some bar j-M .. j-1; SHORT (failed upside break) = roll_any(up, M) & (close_j < L_j); LONG (failed downside break) = roll_any(dn, M) & (close_j > L_j); then edge() (first bar of a run). The trade is the FADE of the failed break (short after a failed up-break). The cell's side convention (WITH or INV) then applies: INV flips it again.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_macd.py (verbatim)
"""MACD flips: zero (line zero cross), signal (line/signal cross = histogram sign flip), hist_turn (histogram direction change); each + _native. W-GRIDA.
keys: len (=fast; slow=round(fast*26/12), signal=round(fast*9/12)), width (hysteresis / min-move in vol units: zero & signal: band on macd / hist; hist_turn: min hist change per bar)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "macd"
DEFAULTS = dict(variant="signal", len=12, width=0.0)
_L = (6, 8, 12, 19, 26)
GRID = {"zero": [dict(len=n, width=w) for n in _L for w in (0.0, 0.1, 0.25)],
        "signal": [dict(len=n, width=w) for n in _L for w in (0.0, 0.05, 0.15)],
        "hist_turn": [dict(len=n, width=w) for n in _L for w in (0.0, 0.01, 0.03)]}
GRID["zero_native"] = [dict(p) for p in GRID["zero"]]; GRID["signal_native"] = [dict(p) for p in GRID["signal"]]; GRID["hist_turn_native"] = [dict(p) for p in GRID["hist_turn"]]
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); f = tc.leff(bars, b, params["len"], v)
    sl = max(int(round(f * 26 / 12)), f + 1); sg = max(int(round(f * 9 / 12)), 2); m, s, hh = ind.macd(b["c"], f, sl, sg); w = float(params["width"])
    a = w * tc.vol(bars, b, v, 14) if w > 0 else 0.0
    if base == "zero": return tc.hold(m > a, m < -a)
    if base == "signal": return tc.hold(hh > a, hh < -a)
    d = np.diff(hh, prepend=np.nan); return tc.hold(d > a, d < -a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.macd (verbatim)
def macd(c, fast=12, slow=26, sig=9):
    m = ema(c, fast) - ema(c, slow); s = ema(m, sig); return m, s, m - s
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 7, 12, 14. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_macd | VWAP1_U | VWAP1_D | VWAP2_U | VWAP2_D | RVWAP1_U | RVWAP1_D | RVWAP2_U | RVWAP2_D | LVWAP1_U | LVWAP1_D | LVWAP2_U | LVWAP2_D | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
36705 | 2026-11-13 10:43:32 | 27807.00 | 27807.00 | 27790.00 | 27790.00 | 42 | 22 | 0 | 28174.10 | 27953.67 | 27.150 | 38.813 | 33.564 | 0.699 | 0.809 | 1 | 28440.61 | 27924.40 | 28698.71 | 27666.30 | 28221.42 | 27815.64 | 28424.31 | 27612.75 | 28369.16 | 27876.54 | 28615.47 | 27630.23 | . | 0 | 0 | 0 | 0 | L0S0
36706 | 2026-11-13 10:43:46 | 27790.00 | 27812.75 | 27790.00 | 27812.75 | 332 | 8 | 0 | 28173.80 | 27950.88 | 26.835 | 38.653 | 33.551 | 0.694 | 0.800 | 1 | 28440.61 | 27924.40 | 28698.71 | 27666.30 | 28221.42 | 27815.64 | 28424.31 | 27612.75 | 28369.16 | 27876.54 | 28615.47 | 27630.23 | . | 0 | 0 | 0 | 0 | L0S0
36707 | 2026-11-13 10:43:55 | 27812.75 | 27812.75 | 27796.75 | 27796.75 | 209 | 29 | 0 | 28173.61 | 27947.82 | 26.061 | 38.426 | 33.529 | 0.678 | 0.777 | 1 | 28440.61 | 27924.40 | 28698.71 | 27666.30 | 28221.42 | 27815.64 | 28424.31 | 27612.75 | 28369.16 | 27876.54 | 28615.47 | 27630.23 | . | 0 | 0 | 0 | 0 | L0S0
36708 | 2026-11-13 10:43:56 | 27796.75 | 27815.00 | 27796.75 | 27815.00 | 119 | 41 | 0 | 28173.51 | 27945.19 | 25.503 | 38.225 | 33.510 | 0.667 | 0.761 | 1 | 28440.61 | 27924.40 | 28698.71 | 27666.30 | 28221.42 | 27815.64 | 28424.31 | 27612.75 | 28369.16 | 27876.54 | 28615.47 | 27630.23 | . | 0 | 0 | 0 | 0 | L0S0
36709 | 2026-11-13 10:44:12 | 27815.00 | 27815.00 | 27762.50 | 27762.50 | 950 | -222 | 0 | 28172.60 | 27941.58 | 27.432 | 38.367 | 33.533 | 0.715 | 0.818 | 1 | 28440.61 | 27924.40 | 28698.71 | 27666.30 | 28221.42 | 27815.64 | 28424.31 | 27612.75 | 28369.16 | 27876.54 | 28615.47 | 27630.23 | . | 0 | 0 | 0 | 0 | L0S0
36710 | 2026-11-13 10:46:04 | 27762.50 | 27825.00 | 27762.50 | 27825.00 | 4025 | 283 | 0 | 28169.02 | 27939.27 | 29.937 | 38.609 | 33.569 | 0.775 | 0.892 | 1 | 28439.45 | 27921.68 | 28698.33 | 27662.80 | 28219.69 | 27813.63 | 28422.71 | 27610.61 | 28367.69 | 27873.98 | 28614.55 | 27627.12 | RVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36711 | 2026-11-13 10:47:02 | 27825.00 | 27825.00 | 27765.75 | 27765.75 | 2351 | -85 | 0 | 28166.86 | 27935.83 | 32.030 | 38.815 | 33.602 | 0.825 | 0.953 | -1 | 28437.00 | 27915.99 | 28697.51 | 27655.48 | 28216.08 | 27809.43 | 28419.41 | 27606.10 | 28364.62 | 27868.62 | 28612.62 | 27620.62 | . | 0 | 0 | 0 | 0 | L0S1
36712 | 2026-11-13 10:48:05 | 27765.75 | 27820.50 | 27765.75 | 27820.50 | 2189 | -21 | 0 | 28164.96 | 27933.55 | 33.653 | 38.974 | 33.628 | 0.863 | 1.001 | 1 | 28435.76 | 27912.97 | 28697.16 | 27651.57 | 28214.25 | 27807.12 | 28417.82 | 27603.56 | 28363.06 | 27865.75 | 28611.71 | 27617.10 | RVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36713 | 2026-11-13 10:48:38 | 27820.50 | 27820.50 | 27773.50 | 27773.50 | 1071 | 37 | 0 | 28164.00 | 27930.38 | 34.607 | 39.055 | 33.645 | 0.886 | 1.029 | -1 | 28434.59 | 27910.47 | 28696.65 | 27648.41 | 28212.59 | 27805.37 | 28416.20 | 27601.75 | 28361.61 | 27863.43 | 28610.69 | 27614.34 | . | 0 | 0 | 0 | 0 | L0S0
36714 | 2026-11-13 10:51:03 | 27773.50 | 27841.75 | 27773.50 | 27841.75 | 5642 | 404 | 0 | 28159.43 | 27928.62 | 37.010 | 39.347 | 33.688 | 0.941 | 1.099 | 1 | 28434.59 | 27910.47 | 28696.65 | 27648.41 | 28212.59 | 27805.37 | 28416.20 | 27601.75 | 28361.61 | 27863.43 | 28610.69 | 27614.34 | RVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36715 | 2026-11-13 10:51:53 | 27841.75 | 27841.75 | 27815.00 | 27815.00 | 1902 | 12 | 0 | 28157.94 | 27926.37 | 36.277 | 39.221 | 33.679 | 0.925 | 1.077 | 1 | 28430.85 | 27903.44 | 28694.56 | 27639.73 | 28207.52 | 27800.84 | 28410.86 | 27597.50 | 28357.07 | 27857.04 | 28607.08 | 27607.03 | . | 0 | 0 | 0 | 0 | L0S0
36716 | 2026-11-13 10:52:05 | 27815.00 | 27869.25 | 27815.00 | 27869.25 | 943 | 227 | 0 | 28157.27 | 27925.24 | 37.561 | 39.371 | 33.705 | 0.954 | 1.114 | 1 | 28430.85 | 27903.44 | 28694.56 | 27639.73 | 28207.52 | 27800.84 | 28410.86 | 27597.50 | 28357.07 | 27857.04 | 28607.08 | 27607.03 | LVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36717 | 2026-11-13 10:52:18 | 27869.25 | 27869.25 | 27855.50 | 27855.50 | 559 | 207 | 0 | 28156.88 | 27923.86 | 35.860 | 39.115 | 33.680 | 0.917 | 1.065 | 1 | 28429.25 | 27901.10 | 28693.32 | 27637.03 | 28205.51 | 27799.71 | 28408.41 | 27596.80 | 28355.17 | 27855.04 | 28605.24 | 27604.98 | . | 0 | 0 | 0 | 0 | L0S0
36718 | 2026-11-13 10:52:19 | 27855.50 | 27883.50 | 27855.50 | 27883.50 | 96 | -16 | 0 | 28156.82 | 27923.06 | 35.298 | 39.004 | 33.673 | 0.905 | 1.048 | 1 | 28429.25 | 27901.10 | 28693.32 | 27637.03 | 28205.51 | 27799.71 | 28408.41 | 27596.80 | 28355.17 | 27855.04 | 28605.24 | 27604.98 | . | 0 | 0 | 0 | 0 | L0S0
36719 | 2026-11-13 10:52:53 | 27883.50 | 27883.50 | 27833.50 | 27833.50 | 1654 | -162 | 0 | 28155.64 | 27921.29 | 36.349 | 39.114 | 33.693 | 0.929 | 1.079 | 1 | 28429.25 | 27901.10 | 28693.32 | 27637.03 | 28205.51 | 27799.71 | 28408.41 | 27596.80 | 28355.17 | 27855.04 | 28605.24 | 27604.98 | LVWAP1__D | 0 | 1 | -1 | 1 | L0S0
36720 | 2026-11-13 10:53:29 | 27833.50 | 27873.75 | 27833.50 | 27873.75 | 1556 | 14 | 0 | 28154.58 | 27920.35 | 36.627 | 39.125 | 33.702 | 0.936 | 1.087 | 1 | 28429.25 | 27901.10 | 28693.32 | 27637.03 | 28205.51 | 27799.71 | 28408.41 | 27596.80 | 28355.17 | 27855.04 | 28605.24 | 27604.98 | LVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36721 | 2026-11-13 10:53:43 | 27873.75 | 27873.75 | 27813.25 | 27813.25 | 766 | -54 | 0 | 28154.01 | 27918.23 | 38.332 | 39.339 | 33.735 | 0.974 | 1.136 | 1 | 28427.59 | 27898.85 | 28691.97 | 27634.47 | 28203.50 | 27798.70 | 28405.89 | 27596.30 | 28353.25 | 27853.14 | 28603.30 | 27603.09 | LVWAP1__D | 0 | 1 | -1 | 1 | L0S0
36722 | 2026-11-13 10:54:07 | 27813.25 | 27841.75 | 27813.25 | 27841.75 | 1079 | -149 | 0 | 28153.21 | 27916.71 | 37.630 | 39.230 | 33.729 | 0.959 | 1.116 | 1 | 28427.59 | 27898.85 | 28691.97 | 27634.47 | 28203.50 | 27798.70 | 28405.89 | 27596.30 | 28353.25 | 27853.14 | 28603.30 | 27603.09 | . | 0 | 0 | 0 | 0 | L0S0
36723 | 2026-11-13 10:54:10 | 27841.75 | 27841.75 | 27806.00 | 27806.00 | 138 | 24 | 0 | 28153.11 | 27914.52 | 37.496 | 39.195 | 33.731 | 0.957 | 1.112 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S0
36724 | 2026-11-13 10:54:31 | 27806.00 | 27821.00 | 27806.00 | 27821.00 | 571 | -51 | 0 | 28152.66 | 27912.67 | 35.889 | 38.954 | 33.708 | 0.921 | 1.065 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S1
36725 | 2026-11-13 10:54:33 | 27821.00 | 27821.00 | 27798.25 | 27798.25 | 101 | -29 | 0 | 28152.58 | 27910.40 | 34.951 | 38.791 | 33.694 | 0.901 | 1.037 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S1
36726 | 2026-11-13 10:54:54 | 27798.25 | 27811.75 | 27798.25 | 27811.75 | 434 | 46 | 0 | 28152.24 | 27908.45 | 33.418 | 38.539 | 33.669 | 0.867 | 0.993 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S0
36727 | 2026-11-13 10:54:57 | 27811.75 | 27811.75 | 27792.00 | 27792.00 | 138 | -26 | 0 | 28152.13 | 27906.14 | 32.442 | 38.351 | 33.651 | 0.846 | 0.964 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S1
36728 | 2026-11-13 10:55:00 | 27792.00 | 27800.50 | 27792.00 | 27800.50 | 95 | -27 | 0 | 28152.05 | 27904.05 | 30.732 | 38.052 | 33.620 | 0.808 | 0.914 | -1 | 28426.04 | 27896.54 | 28690.79 | 27631.78 | 28201.56 | 27797.52 | 28403.59 | 27595.49 | 28351.42 | 27851.15 | 28601.56 | 27601.01 | . | 0 | 0 | 0 | 0 | L0S1
36729 | 2026-11-13 10:55:02 | 27800.50 | 27800.50 | 27787.75 | 27787.75 | 97 | 5 | 0 | 28151.97 | 27901.75 | 29.447 | 37.799 | 33.594 | 0.779 | 0.877 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36730 | 2026-11-13 10:55:06 | 27787.75 | 27804.25 | 27787.75 | 27804.25 | 105 | 17 | 0 | 28151.89 | 27899.82 | 28.523 | 37.586 | 33.572 | 0.759 | 0.850 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36731 | 2026-11-13 10:55:11 | 27804.25 | 27804.25 | 27795.50 | 27795.50 | 120 | 8 | 0 | 28151.79 | 27897.75 | 27.110 | 37.298 | 33.541 | 0.727 | 0.808 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36732 | 2026-11-13 10:55:15 | 27795.50 | 27808.75 | 27795.50 | 27808.75 | 106 | 20 | 0 | 28151.70 | 27895.99 | 26.120 | 37.057 | 33.516 | 0.705 | 0.779 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36733 | 2026-11-13 10:55:21 | 27808.75 | 27808.75 | 27786.75 | 27786.75 | 160 | -22 | 0 | 28151.57 | 27893.83 | 25.826 | 36.907 | 33.502 | 0.700 | 0.771 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S1
36734 | 2026-11-13 10:55:35 | 27786.75 | 27797.00 | 27786.75 | 27797.00 | 305 | -43 | 0 | 28151.32 | 27891.91 | 24.713 | 36.640 | 33.473 | 0.674 | 0.738 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S1
36735 | 2026-11-13 10:55:37 | 27797.00 | 27797.00 | 27783.25 | 27783.25 | 127 | 27 | 0 | 28151.22 | 27889.76 | 23.930 | 36.411 | 33.448 | 0.657 | 0.715 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36736 | 2026-11-13 10:55:49 | 27783.25 | 27799.75 | 27783.25 | 27799.75 | 215 | 25 | 0 | 28151.04 | 27887.97 | 23.400 | 36.212 | 33.427 | 0.646 | 0.700 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S0
36737 | 2026-11-13 10:55:56 | 27799.75 | 27799.75 | 27773.75 | 27773.75 | 266 | -60 | 0 | 28150.82 | 27885.71 | 23.585 | 36.110 | 33.417 | 0.653 | 0.706 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | . | 0 | 0 | 0 | 0 | L0S1
36738 | 2026-11-13 10:56:03 | 27773.75 | 27808.25 | 27773.75 | 27808.25 | 355 | 57 | 0 | 28150.53 | 27884.18 | 24.365 | 36.094 | 33.419 | 0.675 | 0.729 | -1 | 28424.98 | 27894.61 | 28690.17 | 27629.42 | 28200.18 | 27796.28 | 28402.13 | 27594.32 | 28350.15 | 27849.40 | 28600.53 | 27599.03 | RVWAP1__D | 1 | 0 | 1 | -1 | L0S0
36739 | 2026-11-13 10:56:22 | 27808.25 | 27808.25 | 27794.50 | 27794.50 | 380 | 34 | 0 | 28150.23 | 27882.40 | 23.607 | 35.870 | 33.394 | 0.658 | 0.707 | -1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36740 | 2026-11-13 10:56:26 | 27794.50 | 27824.75 | 27794.50 | 27824.75 | 288 | 12 | 0 | 28150.01 | 27881.26 | 24.081 | 35.814 | 33.390 | 0.672 | 0.721 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36741 | 2026-11-13 10:56:34 | 27824.75 | 27824.75 | 27815.25 | 27815.25 | 256 | 32 | 0 | 28149.81 | 27879.95 | 23.040 | 35.551 | 33.360 | 0.648 | 0.691 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36742 | 2026-11-13 10:56:36 | 27815.25 | 27831.75 | 27815.25 | 27831.75 | 70 | -22 | 0 | 28149.76 | 27879.00 | 22.573 | 35.361 | 33.339 | 0.638 | 0.677 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36743 | 2026-11-13 10:56:38 | 27831.75 | 27831.75 | 27823.25 | 27823.25 | 67 | 15 | 0 | 28149.71 | 27877.90 | 21.567 | 35.092 | 33.308 | 0.615 | 0.648 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36744 | 2026-11-13 10:56:41 | 27823.25 | 27834.00 | 27823.25 | 27834.00 | 72 | 0 | 0 | 28149.66 | 27877.03 | 20.795 | 34.849 | 33.280 | 0.597 | 0.625 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36745 | 2026-11-13 10:56:50 | 27834.00 | 27834.00 | 27811.25 | 27811.25 | 272 | -8 | 0 | 28149.46 | 27875.72 | 20.934 | 34.728 | 33.267 | 0.603 | 0.629 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36746 | 2026-11-13 10:56:54 | 27811.25 | 27820.50 | 27811.25 | 27820.50 | 136 | -32 | 0 | 28149.35 | 27874.63 | 20.100 | 34.473 | 33.237 | 0.583 | 0.605 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36747 | 2026-11-13 10:56:57 | 27820.50 | 27820.50 | 27808.50 | 27808.50 | 53 | 7 | 0 | 28149.31 | 27873.32 | 19.521 | 34.248 | 33.210 | 0.570 | 0.588 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36748 | 2026-11-13 10:57:10 | 27808.50 | 27826.75 | 27808.50 | 27826.75 | 382 | -68 | 0 | 28149.03 | 27872.40 | 19.430 | 34.088 | 33.192 | 0.570 | 0.585 | 1 | 28424.04 | 27892.76 | 28689.68 | 27627.12 | 28198.93 | 27795.00 | 28400.90 | 27593.04 | 28349.02 | 27847.71 | 28599.68 | 27597.05 | . | 0 | 0 | 0 | 0 | L0S0
36749 | 2026-11-13 10:57:15 | 27826.75 | 27826.75 | 27816.25 | 27816.25 | 105 | 25 | 0 | 28148.95 | 27871.29 | 18.793 | 33.852 | 33.163 | 0.555 | 0.567 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36750 | 2026-11-13 10:57:22 | 27816.25 | 27839.25 | 27816.25 | 27839.25 | 242 | 36 | 0 | 28148.77 | 27870.65 | 19.093 | 33.744 | 33.151 | 0.566 | 0.576 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36751 | 2026-11-13 10:57:26 | 27839.25 | 27839.25 | 27821.50 | 27821.50 | 146 | 6 | 0 | 28148.67 | 27869.68 | 18.997 | 33.584 | 33.131 | 0.566 | 0.573 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36752 | 2026-11-13 10:57:28 | 27821.50 | 27833.25 | 27821.50 | 27833.25 | 72 | -10 | 0 | 28148.62 | 27868.96 | 18.479 | 33.365 | 33.105 | 0.554 | 0.558 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36753 | 2026-11-13 10:57:31 | 27833.25 | 27833.25 | 27810.75 | 27810.75 | 126 | -18 | 0 | 28148.52 | 27867.80 | 18.767 | 33.257 | 33.091 | 0.564 | 0.567 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36754 | 2026-11-13 10:57:43 | 27810.75 | 27834.75 | 27810.75 | 27834.75 | 257 | 47 | 0 | 28148.33 | 27867.15 | 19.140 | 33.164 | 33.080 | 0.577 | 0.579 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36755 | 2026-11-13 10:57:56 | 27834.75 | 27834.75 | 27807.25 | 27807.25 | 305 | 1 | 0 | 28148.10 | 27865.96 | 19.738 | 33.108 | 33.073 | 0.596 | 0.597 | -1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36756 | 2026-11-13 10:58:27 | 27807.25 | 27844.50 | 27807.25 | 27844.50 | 670 | 0 | 0 | 28147.62 | 27865.54 | 20.988 | 33.149 | 33.078 | 0.633 | 0.635 | 1 | 28423.03 | 27891.04 | 28689.02 | 27625.04 | 28197.64 | 27793.95 | 28399.49 | 27592.11 | 28347.82 | 27846.17 | 28598.65 | 27595.35 | . | 0 | 0 | 0 | 0 | L0S0
36757 | 2026-11-13 10:59:24 | 27844.50 | 27844.50 | 27820.00 | 27820.00 | 1032 | 2 | 0 | 28146.88 | 27864.64 | 21.239 | 33.063 | 33.068 | 0.642 | 0.642 | 1 | 28422.11 | 27889.56 | 28688.39 | 27623.28 | 28196.50 | 27793.10 | 28398.20 | 27591.39 | 28346.75 | 27844.87 | 28597.68 | 27593.93 | . | 0 | 0 | 0 | 0 | L0S0
36758 | 2026-11-13 10:59:29 | 27820.00 | 27839.25 | 27820.00 | 27839.25 | 114 | -2 | 0 | 28146.80 | 27864.13 | 21.097 | 32.924 | 33.050 | 0.641 | 0.638 | 1 | 28421.44 | 27888.54 | 28687.88 | 27622.09 | 28195.67 | 27792.54 | 28397.23 | 27590.98 | 28345.96 | 27843.98 | 28596.94 | 27592.99 | . | 0 | 0 | 0 | 0 | L0S0
36759 | 2026-11-13 10:59:38 | 27839.25 | 27839.25 | 27822.75 | 27822.75 | 161 | 5 | 0 | 28146.68 | 27863.32 | 20.769 | 32.760 | 33.030 | 0.634 | 0.629 | 1 | 28421.44 | 27888.54 | 28687.88 | 27622.09 | 28195.67 | 27792.54 | 28397.23 | 27590.98 | 28345.96 | 27843.98 | 28596.94 | 27592.99 | . | 0 | 0 | 0 | 0 | L0S0
36760 | 2026-11-13 10:59:55 | 27822.75 | 27838.75 | 27822.75 | 27838.75 | 247 | 15 | 0 | 28146.51 | 27862.83 | 20.428 | 32.593 | 33.008 | 0.627 | 0.619 | 1 | 28421.44 | 27888.54 | 28687.88 | 27622.09 | 28195.67 | 27792.54 | 28397.23 | 27590.98 | 28345.96 | 27843.98 | 28596.94 | 27592.99 | . | 0 | 0 | 0 | 0 | L0S0
36761 | 2026-11-13 11:00:14 | 27838.75 | 27838.75 | 27798.25 | 27798.25 | 750 | -86 | 0 | 28145.94 | 27861.55 | 21.862 | 32.672 | 33.018 | 0.669 | 0.662 | -1 | 28421.44 | 27888.54 | 28687.88 | 27622.09 | 28195.67 | 27792.54 | 28397.23 | 27590.98 | 28345.96 | 27843.98 | 28596.94 | 27592.99 | . | 0 | 0 | 0 | 0 | L0S1
36762 | 2026-11-13 11:01:02 | 27798.25 | 27833.75 | 27798.25 | 27833.75 | 1093 | 67 | 0 | 28145.15 | 27861.00 | 22.836 | 32.700 | 33.021 | 0.698 | 0.692 | -1 | 28420.85 | 27887.65 | 28687.44 | 27621.06 | 28194.95 | 27792.07 | 28396.38 | 27590.63 | 28345.27 | 27843.22 | 28596.29 | 27592.19 | . | 0 | 0 | 0 | 0 | L0S0
36763 | 2026-11-13 11:02:16 | 27833.75 | 27833.75 | 27767.75 | 27767.75 | 2572 | -84 | 0 | 28143.11 | 27859.15 | 25.919 | 33.033 | 33.062 | 0.785 | 0.784 | -1 | 28419.91 | 27886.16 | 28686.78 | 27619.29 | 28193.79 | 27791.21 | 28395.07 | 27589.93 | 28344.17 | 27841.91 | 28595.30 | 27590.78 | RVWAP1__D | 0 | 1 | -1 | 1 | L0S1
36764 | 2026-11-13 11:04:00 | 27767.75 | 27800.25 | 27767.75 | 27800.25 | 2219 | -105 | 0 | 28141.36 | 27857.99 | 26.389 | 33.028 | 33.061 | 0.799 | 0.798 | -1 | 28418.78 | 27884.03 | 28686.16 | 27616.65 | 28192.34 | 27789.76 | 28393.63 | 27588.46 | 28342.83 | 27839.96 | 28594.27 | 27588.52 | RVWAP1__D | 1 | 0 | 1 | -1 | L0S1
```


## SPEC (NMC09; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pasl_10`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `d_x25_T10_cd1`: target = stop = 25 pt, time exit 10 min after the fill; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 72 eligible NY AM signals listed (the date has 190 base signals in all sessions; the other 118 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.5 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-06 09:30:00 | 33836 | E | -1 | +1 | PASS c27180.00 ema100 27129.34 | BLOCK vr1.836 | PASS dlt85 | PASS state+1 | BLOCK | -
2026-11-06 09:30:00 | 33837 | E | -1 | +1 | PASS c27166.25 ema100 27130.07 | BLOCK vr1.743 | PASS dlt5 | PASS state+1 | BLOCK | -
2026-11-06 09:30:00 | 33838 | E | +1 | -1 | BLOCK c27186.25 ema100 27131.19 | BLOCK vr1.665 | PASS dlt-81 | BLOCK state+1 | BLOCK | -
2026-11-06 09:30:27 | 33842 | E | +1 | -1 | BLOCK c27179.25 ema100 27132.71 | BLOCK vr1.599 | BLOCK dlt74 | BLOCK state+1 | BLOCK | -
2026-11-06 09:31:00 | 33844 | E | +1 | -1 | BLOCK c27179.25 ema100 27133.59 | BLOCK vr1.552 | PASS dlt-76 | BLOCK state+1 | BLOCK | -
2026-11-06 09:33:41 | 33854 | E | +1 | -1 | BLOCK c27192.25 ema100 27136.01 | PASS vr1.417 | BLOCK dlt214 | BLOCK state+1 | BLOCK | -
2026-11-06 09:42:53 | 33856 | E | +1 | -1 | BLOCK c27307.75 ema100 27137.50 | BLOCK vr1.831 | BLOCK dlt1368 | BLOCK state+1 | BLOCK | -
2026-11-06 09:45:32 | 33857 | E | -1 | +1 | PASS c27208.25 ema100 27138.90 | BLOCK vr1.846 | PASS dlt420 | PASS state+1 | BLOCK | -
2026-11-06 09:50:01 | 33858 | E | +1 | -1 | BLOCK c27388.00 ema100 27143.84 | BLOCK vr1.955 | PASS dlt-280 | BLOCK state+1 | BLOCK | -
2026-11-06 09:51:00 | 33859 | E | -1 | +1 | PASS c27307.75 ema100 27147.08 | BLOCK vr1.931 | PASS dlt26 | PASS state+1 | BLOCK | -
2026-11-06 09:52:29 | 33860 | E | +1 | -1 | BLOCK c27403.75 ema100 27152.17 | BLOCK vr1.926 | BLOCK dlt58 | BLOCK state+1 | BLOCK | -
2026-11-06 09:53:07 | 33861 | E | -1 | +1 | PASS c27356.75 ema100 27156.22 | BLOCK vr1.863 | PASS dlt95 | PASS state+1 | BLOCK | -
2026-11-06 09:54:00 | 33866 | E | +1 | -1 | BLOCK c27425.00 ema100 27180.28 | BLOCK vr1.526 | BLOCK dlt41 | BLOCK state+1 | BLOCK | -
2026-11-06 09:54:32 | 33871 | E | -1 | +1 | PASS c27364.50 ema100 27200.61 | PASS vr1.250 | BLOCK dlt-27 | BLOCK state-1 | BLOCK | -
2026-11-06 09:55:11 | 33877 | E | -1 | +1 | PASS c27321.50 ema100 27217.27 | PASS vr1.006 | BLOCK dlt-96 | BLOCK state-1 | BLOCK | -
2026-11-06 09:55:24 | 33878 | E | +1 | -1 | BLOCK c27349.00 ema100 27219.87 | PASS vr0.985 | PASS dlt-16 | PASS state-1 | BLOCK | -
2026-11-06 09:55:37 | 33881 | E | -1 | +1 | PASS c27332.25 ema100 27226.84 | PASS vr0.899 | PASS dlt2 | BLOCK state-1 | BLOCK | -
2026-11-06 09:55:47 | 33883 | E | -1 | +1 | PASS c27332.25 ema100 27231.42 | PASS vr0.861 | PASS dlt3 | BLOCK state-1 | BLOCK | -
2026-11-06 09:56:03 | 33885 | E | -1 | +1 | PASS c27306.25 ema100 27235.28 | PASS vr0.865 | BLOCK dlt-61 | BLOCK state-1 | BLOCK | -
2026-11-06 09:57:26 | 33895 | E | -1 | +1 | PASS c27273.25 ema100 27245.89 | PASS vr0.726 | BLOCK dlt-10 | BLOCK state-1 | BLOCK | -
2026-11-06 09:58:26 | 33902 | E | +1 | -1 | BLOCK c27344.00 ema100 27254.42 | PASS vr0.700 | BLOCK dlt44 | BLOCK state+1 | BLOCK | -
2026-11-06 10:00:00 | 33918 | E | +1 | -1 | BLOCK c27360.00 ema100 27276.37 | PASS vr0.604 | BLOCK dlt126 | BLOCK state+1 | BLOCK | -
2026-11-06 10:00:03 | 33919 | E | -1 | +1 | PASS c27333.00 ema100 27277.49 | PASS vr0.618 | PASS dlt40 | PASS state+1 | PASS | TAKEN
2026-11-06 10:00:16 | 33921 | E | -1 | +1 | PASS c27341.75 ema100 27280.60 | PASS vr0.670 | BLOCK dlt-14 | PASS state+1 | BLOCK | -
2026-11-06 10:00:19 | 33923 | E | -1 | +1 | PASS c27342.25 ema100 27283.43 | PASS vr0.667 | BLOCK dlt-4 | PASS state+1 | BLOCK | -
2026-11-06 10:00:29 | 33925 | E | -1 | +1 | PASS c27325.50 ema100 27285.78 | PASS vr0.690 | PASS dlt3 | BLOCK state-1 | BLOCK | -
2026-11-06 10:00:58 | 33926 | E | +1 | -1 | BLOCK c27382.50 ema100 27287.69 | PASS vr0.754 | BLOCK dlt130 | BLOCK state+1 | BLOCK | -
2026-11-06 10:01:27 | 33927 | E | -1 | +1 | PASS c27326.50 ema100 27288.46 | PASS vr0.811 | BLOCK dlt-39 | BLOCK state-1 | BLOCK | -
2026-11-06 10:01:43 | 33928 | E | +1 | -1 | BLOCK c27358.00 ema100 27289.84 | PASS vr0.819 | PASS dlt-54 | PASS state-1 | BLOCK | -
2026-11-06 10:01:55 | 33929 | E | -1 | +1 | BLOCK c27283.75 ema100 27289.72 | PASS vr0.903 | BLOCK dlt-156 | BLOCK state-1 | BLOCK | -
2026-11-06 10:03:23 | 33931 | E | -1 | +1 | BLOCK c27261.00 ema100 27289.60 | PASS vr0.936 | PASS dlt15 | BLOCK state-1 | BLOCK | -
2026-11-06 10:03:53 | 33932 | E | +1 | -1 | BLOCK c27303.25 ema100 27289.87 | PASS vr0.953 | BLOCK dlt21 | PASS state-1 | BLOCK | -
2026-11-06 10:03:58 | 33933 | E | -1 | +1 | BLOCK c27273.75 ema100 27289.55 | PASS vr0.946 | PASS dlt10 | BLOCK state-1 | BLOCK | -
2026-11-06 10:03:59 | 33934 | E | +1 | -1 | BLOCK c27300.00 ema100 27289.76 | PASS vr0.934 | PASS dlt-53 | PASS state-1 | BLOCK | -
2026-11-06 10:04:41 | 33948 | E | +1 | -1 | BLOCK c27296.25 ema100 27289.45 | PASS vr0.633 | BLOCK dlt7 | BLOCK state+1 | BLOCK | -
2026-11-06 10:04:59 | 33949 | E | -1 | +1 | BLOCK c27261.75 ema100 27288.90 | PASS vr0.664 | BLOCK dlt-83 | BLOCK state-1 | BLOCK | -
2026-11-06 10:05:19 | 33950 | E | +1 | -1 | PASS c27279.00 ema100 27288.70 | PASS vr0.658 | PASS dlt-45 | PASS state-1 | PASS | TAKEN
2026-11-06 10:05:57 | 33952 | E | +1 | -1 | PASS c27281.00 ema100 27287.64 | PASS vr0.729 | PASS dlt-18 | PASS state-1 | PASS | -
2026-11-06 10:10:39 | 33958 | E | +1 | -1 | BLOCK c27301.50 ema100 27282.40 | PASS vr1.108 | BLOCK dlt595 | BLOCK state+1 | BLOCK | -
2026-11-06 10:12:13 | 33959 | E | -1 | +1 | BLOCK c27182.50 ema100 27280.43 | PASS vr1.247 | BLOCK dlt-165 | BLOCK state-1 | BLOCK | -
2026-11-06 10:16:33 | 33960 | E | +1 | -1 | BLOCK c27321.50 ema100 27281.24 | PASS vr1.400 | BLOCK dlt173 | BLOCK state+1 | BLOCK | -
2026-11-06 10:19:41 | 33961 | E | -1 | +1 | BLOCK c27209.50 ema100 27279.82 | PASS vr1.491 | PASS dlt49 | PASS state+1 | BLOCK | -
2026-11-06 10:21:55 | 33962 | E | +1 | -1 | BLOCK c27314.00 ema100 27280.50 | BLOCK vr1.559 | PASS dlt-141 | BLOCK state+1 | BLOCK | -
2026-11-06 10:22:22 | 33963 | E | -1 | +1 | BLOCK c27245.25 ema100 27279.80 | BLOCK vr1.565 | PASS dlt42 | PASS state+1 | BLOCK | -
2026-11-06 10:23:34 | 33964 | E | +1 | -1 | BLOCK c27304.50 ema100 27280.29 | BLOCK vr1.557 | BLOCK dlt12 | BLOCK state+1 | BLOCK | -
2026-11-06 10:31:46 | 33969 | E | -1 | +1 | BLOCK c27096.00 ema100 27274.98 | BLOCK vr1.728 | BLOCK dlt-716 | BLOCK state-1 | BLOCK | -
2026-11-06 10:36:03 | 33971 | E | -1 | +1 | BLOCK c27057.25 ema100 27268.37 | BLOCK vr1.730 | PASS dlt108 | BLOCK state-1 | BLOCK | -
2026-11-06 10:41:14 | 33972 | E | +1 | -1 | PASS c27169.75 ema100 27266.42 | BLOCK vr1.770 | BLOCK dlt115 | PASS state-1 | BLOCK | -
2026-11-06 10:42:31 | 33973 | E | -1 | +1 | BLOCK c27094.25 ema100 27263.01 | BLOCK vr1.758 | PASS dlt3 | BLOCK state-1 | BLOCK | -
2026-11-06 10:45:01 | 33974 | E | +1 | -1 | PASS c27182.25 ema100 27261.41 | BLOCK vr1.761 | PASS dlt-309 | PASS state-1 | BLOCK | -
2026-11-06 10:46:01 | 33975 | E | -1 | +1 | BLOCK c27138.75 ema100 27258.98 | BLOCK vr1.708 | PASS dlt54 | BLOCK state-1 | BLOCK | -
2026-11-06 10:50:27 | 33978 | E | +1 | -1 | BLOCK c27293.75 ema100 27257.61 | BLOCK vr1.742 | BLOCK dlt145 | BLOCK state+1 | BLOCK | -
2026-11-06 10:52:34 | 33980 | E | +1 | -1 | BLOCK c27320.00 ema100 27258.83 | BLOCK vr1.655 | BLOCK dlt47 | BLOCK state+1 | BLOCK | -
2026-11-06 10:54:17 | 33981 | E | -1 | +1 | BLOCK c27238.25 ema100 27258.42 | BLOCK vr1.654 | BLOCK dlt-209 | PASS state+1 | BLOCK | -
2026-11-06 11:12:53 | 34041 | E | -1 | +1 | BLOCK c27121.00 ema100 27208.71 | PASS vr0.768 | BLOCK dlt-217 | BLOCK state-1 | BLOCK | -
2026-11-06 11:15:10 | 34044 | E | +1 | -1 | PASS c27166.00 ema100 27204.69 | PASS vr0.825 | BLOCK dlt106 | PASS state-1 | BLOCK | -
2026-11-06 11:18:05 | 34061 | E | -1 | +1 | BLOCK c27115.25 ema100 27190.59 | PASS vr0.701 | BLOCK dlt-94 | BLOCK state-1 | BLOCK | -
2026-11-06 11:20:29 | 34062 | E | +1 | -1 | PASS c27148.75 ema100 27189.76 | PASS vr0.721 | PASS dlt-42 | PASS state-1 | PASS | TAKEN
2026-11-06 11:22:23 | 34064 | E | +1 | -1 | BLOCK c27192.50 ema100 27188.17 | PASS vr0.875 | BLOCK dlt347 | BLOCK state+1 | BLOCK | -
2026-11-06 11:31:19 | 34068 | E | +1 | -1 | BLOCK c27309.25 ema100 27191.85 | PASS vr1.222 | BLOCK dlt260 | BLOCK state+1 | BLOCK | -
2026-11-06 11:33:31 | 34069 | E | -1 | +1 | PASS c27262.25 ema100 27193.25 | PASS vr1.222 | BLOCK dlt-149 | PASS state+1 | BLOCK | -
2026-11-06 11:34:05 | 34070 | E | +1 | -1 | BLOCK c27317.00 ema100 27195.70 | PASS vr1.235 | PASS dlt-56 | BLOCK state+1 | BLOCK | -
2026-11-06 11:34:20 | 34071 | E | -1 | +1 | PASS c27282.00 ema100 27197.41 | PASS vr1.215 | BLOCK dlt-65 | PASS state+1 | BLOCK | -
2026-11-06 11:34:39 | 34072 | E | +1 | -1 | BLOCK c27317.75 ema100 27199.79 | PASS vr1.197 | PASS dlt-21 | BLOCK state+1 | BLOCK | -
2026-11-06 11:35:09 | 34073 | E | -1 | +1 | PASS c27290.00 ema100 27201.58 | PASS vr1.168 | BLOCK dlt-91 | PASS state+1 | BLOCK | -
2026-11-06 11:35:26 | 34074 | E | +1 | -1 | BLOCK c27323.75 ema100 27204.00 | PASS vr1.151 | BLOCK dlt73 | BLOCK state+1 | BLOCK | -
2026-11-06 11:36:22 | 34075 | E | -1 | +1 | PASS c27277.75 ema100 27205.46 | PASS vr1.155 | BLOCK dlt-225 | PASS state+1 | BLOCK | -
2026-11-06 11:36:45 | 34076 | E | +1 | -1 | BLOCK c27307.25 ema100 27207.47 | PASS vr1.131 | BLOCK dlt30 | BLOCK state+1 | BLOCK | -
2026-11-06 11:36:56 | 34077 | E | -1 | +1 | PASS c27282.75 ema100 27208.96 | PASS vr1.102 | PASS dlt1 | PASS state+1 | PASS | TAKEN
2026-11-06 11:40:34 | 34080 | E | +1 | -1 | BLOCK c27306.25 ema100 27213.43 | PASS vr1.095 | PASS dlt-27 | PASS state-1 | BLOCK | -
2026-11-06 11:46:49 | 34081 | E | -1 | +1 | PASS c27214.00 ema100 27213.44 | PASS vr1.178 | BLOCK dlt-24 | BLOCK state-1 | BLOCK | -
2026-11-06 11:54:11 | 34088 | E | +1 | -1 | BLOCK c27294.00 ema100 27218.98 | PASS vr1.149 | BLOCK dlt22 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 24 eligible NY AM signals listed (the date has 108 base signals in all sessions; the other 84 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.5 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-09 09:31:07 | 34746 | E | -1 | +1 | PASS c27316.25 ema100 27285.41 | PASS vr0.887 | PASS dlt50 | BLOCK state-1 | BLOCK | -
2026-11-09 09:32:00 | 34748 | E | -1 | +1 | PASS c27327.00 ema100 27288.23 | PASS vr1.012 | BLOCK dlt-33 | BLOCK state-1 | BLOCK | -
2026-11-09 09:34:10 | 34751 | E | +1 | -1 | BLOCK c27476.25 ema100 27295.25 | PASS vr1.206 | BLOCK dlt520 | BLOCK state+1 | BLOCK | -
2026-11-09 09:35:16 | 34752 | E | -1 | +1 | PASS c27438.75 ema100 27298.10 | PASS vr1.194 | PASS dlt122 | PASS state+1 | PASS | TAKEN
2026-11-09 09:35:20 | 34753 | E | +1 | -1 | BLOCK c27507.25 ema100 27302.24 | PASS vr1.233 | BLOCK dlt155 | BLOCK state+1 | BLOCK | -
2026-11-09 09:37:17 | 34765 | E | +1 | -1 | BLOCK c27556.75 ema100 27346.02 | PASS vr0.942 | BLOCK dlt21 | BLOCK state+1 | BLOCK | -
2026-11-09 09:45:35 | 34795 | E | +1 | -1 | BLOCK c27706.00 ema100 27461.87 | PASS vr0.844 | BLOCK dlt154 | BLOCK state+1 | BLOCK | -
2026-11-09 09:46:21 | 34796 | E | -1 | +1 | PASS c27640.50 ema100 27465.41 | PASS vr0.917 | BLOCK dlt-379 | PASS state+1 | BLOCK | -
2026-11-09 09:53:24 | 34797 | E | +1 | -1 | BLOCK c27774.50 ema100 27471.53 | PASS vr1.107 | BLOCK dlt51 | BLOCK state+1 | BLOCK | -
2026-11-09 09:56:51 | 34798 | E | -1 | +1 | PASS c27716.75 ema100 27476.38 | PASS vr1.141 | PASS dlt79 | PASS state+1 | PASS | TAKEN
2026-11-09 10:02:11 | 34800 | E | -1 | +1 | PASS c27729.75 ema100 27487.63 | PASS vr1.252 | BLOCK dlt-41 | PASS state+1 | BLOCK | -
2026-11-09 10:04:23 | 34802 | E | -1 | +1 | PASS c27739.50 ema100 27498.28 | PASS vr1.246 | BLOCK dlt-29 | PASS state+1 | BLOCK | -
2026-11-09 10:04:33 | 34803 | E | +1 | -1 | BLOCK c27768.00 ema100 27503.62 | PASS vr1.217 | PASS dlt-15 | BLOCK state+1 | BLOCK | -
2026-11-09 10:04:46 | 34804 | E | -1 | +1 | PASS c27744.75 ema100 27508.39 | PASS vr1.181 | PASS dlt19 | PASS state+1 | PASS | TAKEN
2026-11-09 10:05:50 | 34816 | E | -1 | +1 | PASS c27735.50 ema100 27561.40 | PASS vr0.794 | BLOCK dlt-67 | BLOCK state-1 | BLOCK | -
2026-11-09 10:11:21 | 34825 | E | +1 | -1 | BLOCK c27811.75 ema100 27589.74 | PASS vr1.035 | BLOCK dlt539 | PASS state-1 | BLOCK | -
2026-11-09 10:25:14 | 34838 | E | -1 | +1 | PASS c27801.25 ema100 27643.66 | PASS vr1.023 | BLOCK dlt-73 | BLOCK state-1 | BLOCK | -
2026-11-09 10:38:46 | 34848 | E | -1 | +1 | PASS c27828.75 ema100 27680.33 | PASS vr1.050 | PASS dlt24 | BLOCK state-1 | BLOCK | -
2026-11-09 10:39:15 | 34850 | E | -1 | +1 | PASS c27818.50 ema100 27686.32 | PASS vr1.010 | BLOCK dlt-225 | BLOCK state-1 | BLOCK | -
2026-11-09 10:41:50 | 34866 | E | -1 | +1 | PASS c27814.25 ema100 27727.27 | PASS vr0.680 | BLOCK dlt-27 | BLOCK state-1 | BLOCK | -
2026-11-09 10:44:12 | 34867 | E | +1 | -1 | BLOCK c27874.25 ema100 27730.18 | PASS vr0.762 | BLOCK dlt176 | PASS state-1 | BLOCK | -
2026-11-09 10:46:15 | 34868 | E | -1 | +1 | PASS c27836.50 ema100 27732.29 | PASS vr0.792 | BLOCK dlt-182 | BLOCK state-1 | BLOCK | -
2026-11-09 11:00:34 | 34869 | E | +1 | -1 | BLOCK c27996.50 ema100 27737.52 | PASS vr1.056 | BLOCK dlt282 | BLOCK state+1 | BLOCK | -
2026-11-09 11:43:28 | 34870 | E | -1 | +1 | PASS c27820.00 ema100 27739.15 | PASS vr1.309 | BLOCK dlt-1184 | PASS state+1 | BLOCK | -
```
##### trading date 20261110: 39 eligible NY AM signals listed (the date has 130 base signals in all sessions; the other 91 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.5 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-10 09:30:01 | 35067 | E | +1 | -1 | PASS c27780.75 ema100 27905.89 | BLOCK vr1.891 | BLOCK dlt141 | PASS state-1 | BLOCK | -
2026-11-10 09:30:37 | 35068 | E | -1 | +1 | BLOCK c27705.75 ema100 27901.93 | BLOCK vr1.856 | BLOCK dlt-300 | BLOCK state-1 | BLOCK | -
2026-11-10 09:30:51 | 35070 | E | -1 | +1 | BLOCK c27670.75 ema100 27894.04 | BLOCK vr1.729 | BLOCK dlt-113 | BLOCK state-1 | BLOCK | -
2026-11-10 09:32:46 | 35079 | E | +1 | -1 | PASS c27707.25 ema100 27857.39 | PASS vr1.241 | BLOCK dlt240 | BLOCK state+1 | BLOCK | -
2026-11-10 09:33:46 | 35081 | E | +1 | -1 | PASS c27698.00 ema100 27850.37 | PASS vr1.202 | PASS dlt-38 | BLOCK state+1 | BLOCK | -
2026-11-10 09:34:09 | 35083 | E | +1 | -1 | PASS c27736.50 ema100 27844.60 | PASS vr1.179 | BLOCK dlt193 | BLOCK state+1 | BLOCK | -
2026-11-10 09:34:23 | 35085 | E | +1 | -1 | PASS c27765.25 ema100 27840.64 | PASS vr1.113 | BLOCK dlt56 | BLOCK state+1 | BLOCK | -
2026-11-10 09:34:38 | 35086 | E | -1 | +1 | BLOCK c27732.25 ema100 27838.49 | PASS vr1.088 | BLOCK dlt-80 | PASS state+1 | BLOCK | -
2026-11-10 09:35:23 | 35090 | E | -1 | +1 | BLOCK c27736.25 ema100 27832.36 | PASS vr1.033 | BLOCK dlt-38 | PASS state+1 | BLOCK | -
2026-11-10 09:35:40 | 35094 | E | -1 | +1 | BLOCK c27733.25 ema100 27825.76 | PASS vr0.919 | BLOCK dlt-23 | PASS state+1 | BLOCK | -
2026-11-10 09:46:23 | 35128 | E | -1 | +1 | BLOCK c27803.25 ema100 27814.71 | PASS vr0.810 | BLOCK dlt-66 | BLOCK state-1 | BLOCK | -
2026-11-10 09:47:14 | 35131 | E | +1 | -1 | BLOCK c27815.75 ema100 27814.43 | PASS vr0.804 | PASS dlt-52 | PASS state-1 | BLOCK | -
2026-11-10 09:50:13 | 35139 | E | +1 | -1 | BLOCK c27833.25 ema100 27810.63 | PASS vr0.881 | BLOCK dlt21 | PASS state-1 | BLOCK | -
2026-11-10 09:51:59 | 35141 | E | +1 | -1 | BLOCK c27850.50 ema100 27810.90 | PASS vr0.942 | PASS dlt-28 | BLOCK state+1 | BLOCK | -
2026-11-10 09:53:02 | 35142 | E | -1 | +1 | BLOCK c27796.00 ema100 27810.61 | PASS vr0.963 | PASS dlt1 | PASS state+1 | BLOCK | -
2026-11-10 09:54:11 | 35143 | E | +1 | -1 | BLOCK c27881.75 ema100 27812.01 | PASS vr1.026 | BLOCK dlt183 | BLOCK state+1 | BLOCK | -
2026-11-10 09:55:38 | 35145 | E | +1 | -1 | BLOCK c27947.75 ema100 27815.21 | PASS vr1.115 | BLOCK dlt297 | BLOCK state+1 | BLOCK | -
2026-11-10 09:56:56 | 35146 | E | -1 | +1 | PASS c27910.50 ema100 27817.10 | PASS vr1.098 | PASS dlt20 | PASS state+1 | PASS | TAKEN
2026-11-10 09:59:39 | 35149 | E | +1 | -1 | BLOCK c28016.75 ema100 27826.49 | PASS vr1.113 | BLOCK dlt186 | BLOCK state+1 | BLOCK | -
2026-11-10 10:00:44 | 35153 | E | +1 | -1 | BLOCK c28050.00 ema100 27841.30 | PASS vr1.037 | BLOCK dlt213 | BLOCK state+1 | BLOCK | -
2026-11-10 10:02:17 | 35166 | E | -1 | +1 | PASS c28040.50 ema100 27891.77 | PASS vr0.746 | BLOCK dlt-162 | BLOCK state-1 | BLOCK | -
2026-11-10 10:02:25 | 35168 | E | -1 | +1 | PASS c28025.75 ema100 27897.52 | PASS vr0.713 | BLOCK dlt-8 | BLOCK state-1 | BLOCK | -
2026-11-10 10:03:04 | 35174 | E | -1 | +1 | PASS c28032.25 ema100 27914.11 | PASS vr0.644 | BLOCK dlt-7 | BLOCK state-1 | BLOCK | -
2026-11-10 10:03:32 | 35176 | E | -1 | +1 | PASS c27993.00 ema100 27918.32 | PASS vr0.691 | BLOCK dlt-283 | BLOCK state-1 | BLOCK | -
2026-11-10 10:05:58 | 35177 | E | +1 | -1 | BLOCK c28080.00 ema100 27921.53 | PASS vr0.791 | BLOCK dlt295 | PASS state-1 | BLOCK | -
2026-11-10 10:07:43 | 35178 | E | -1 | +1 | PASS c28008.25 ema100 27923.24 | PASS vr0.857 | PASS dlt53 | BLOCK state-1 | BLOCK | -
2026-11-10 10:09:52 | 35180 | E | -1 | +1 | PASS c28005.50 ema100 27927.70 | PASS vr0.942 | BLOCK dlt-154 | BLOCK state-1 | BLOCK | -
2026-11-10 10:13:18 | 35182 | E | -1 | +1 | PASS c27994.00 ema100 27931.54 | PASS vr1.002 | BLOCK dlt-49 | BLOCK state-1 | BLOCK | -
2026-11-10 10:14:25 | 35184 | E | -1 | +1 | PASS c27999.00 ema100 27934.89 | PASS vr0.996 | PASS dlt12 | BLOCK state-1 | BLOCK | -
2026-11-10 10:14:47 | 35186 | E | -1 | +1 | PASS c27999.25 ema100 27937.83 | PASS vr0.941 | PASS dlt7 | BLOCK state-1 | BLOCK | -
2026-11-10 10:15:26 | 35188 | E | -1 | +1 | PASS c27985.50 ema100 27940.39 | PASS vr0.916 | BLOCK dlt-167 | BLOCK state-1 | BLOCK | -
2026-11-10 10:15:44 | 35189 | E | +1 | -1 | BLOCK c28007.00 ema100 27941.71 | PASS vr0.893 | BLOCK dlt45 | PASS state-1 | BLOCK | -
2026-11-10 10:16:57 | 35195 | E | +1 | -1 | BLOCK c27994.00 ema100 27945.69 | PASS vr0.829 | BLOCK dlt94 | PASS state-1 | BLOCK | -
2026-11-10 10:17:30 | 35198 | E | -1 | +1 | PASS c27972.50 ema100 27947.89 | PASS vr0.799 | BLOCK dlt-9 | BLOCK state-1 | BLOCK | -
2026-11-10 10:21:00 | 35213 | E | +1 | -1 | BLOCK c27994.25 ema100 27954.02 | PASS vr0.735 | BLOCK dlt114 | BLOCK state+1 | BLOCK | -
2026-11-10 10:21:25 | 35216 | E | -1 | +1 | PASS c27984.75 ema100 27956.00 | PASS vr0.705 | BLOCK dlt-28 | PASS state+1 | BLOCK | -
2026-11-10 10:23:08 | 35221 | E | +1 | -1 | BLOCK c27993.75 ema100 27958.98 | PASS vr0.705 | BLOCK dlt107 | BLOCK state+1 | BLOCK | -
2026-11-10 10:50:37 | 35228 | E | -1 | +1 | BLOCK c27707.00 ema100 27951.51 | PASS vr1.452 | BLOCK dlt-1581 | BLOCK state-1 | BLOCK | -
2026-11-10 11:39:04 | 35229 | E | +1 | -1 | PASS c27852.75 ema100 27949.55 | BLOCK vr1.569 | PASS dlt-735 | PASS state-1 | BLOCK | -
```



## BAR-SIZE CONFIRMATION (EX-LON2 2026-12-02T13:45Z)
thmin = max(2, round(10 x s_rng(td))) ticks, kf 0.5: s_rng and the rounded values verified against th_bars.build_month.scales() on the corrected stats table (fix2stats, main rule): 20261106 s_rng 2.9295 -> 29 ticks (7.25 pt); 20261109 3.0483 -> 30 ticks (7.50 pt); 20261110 3.2657 -> 33 ticks (8.25 pt). Same values as the table above. Under the full-range rule (not the NT8 rule) the 20261110 s_rng would be 3.3087 (33 ticks as well).
