# KO_PACK_79: NMD03 (NY AM, renko_40, levels_prior_day_false_break_native_51317, filters ema100+lb20+vr1000_1.3+dlt+B_macd, bracket e_t40_s15_T60_cd5, WITH) - NY AM FADE cell next to NY-FIB (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NMD_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +9,297 / +7,001 / +10,110 / +2,320 / +6,705; Aug-Oct 2023 +1,951, Jan-Mar 2025 +3,176; max DD 3,243; worst week 1,494; 42 months +45,828; 426 trades; long share 0.49; all five periods positive True; corr with NY-FIB +0.055, with the stack +0.100. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out 10/10 at 4 lots, income +13.8%, max DD -7.4%, worst block -2.1%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +6,275 on 31 trades; tape chain, not the exact engine).
**Direction label:** WITH = the module side as emitted = the FADE of the failed break (short after a failed up-break, long after a failed down-break).
Family note: NMD02 and NMD03 share the same row (renko_40) and the same trigger code (levels_prior_day false_break_native) and differ only in the filter set and bracket; they are one idea, not two. NY AM fade cells next to NY-FIB.
**Caveat:** local rows cover Aug-Nov 2026 only, so slow B states (macd) and the 20-bar break filter have a shorter warm-up than the full-history run; the full-history tape file (session_proc/NYAM_TAPE_SIGNALS_20261106_10.csv, EX-LON2 is appending NMD02 / NMD03 rows) is the reference for any disagreement. Not yet checked against it.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `renko_40`, base `LAD_levels_prior_day_false_break_native_51317_both_WITH`, filter set `ema100+lb20+vr1000_1.3+dlt+B_macd`, bracket `e_t40_s15_T60_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

## Bar row: renko_40 (classic Renko bricks; scale-dependent)
```
# th_bars/kernels.py k_renko (verbatim)
@njit(cache=True)
def k_renko(ts,px,sz,side,iid,key,B,R,O,wick,cap):
    """generalised Renko from prints. Trend brick: p>=bc+B -> [bc,bc+B]. Reversal: p<=bc-R -> new brick opens at bc-O, closes at bc-R (mirror for down).
    classic O=B,R=2B; median O=B/2,R=1.5B; UniRenko O=0,R=B; flex O=0,R=B/2. wick=1: high/low include raw print extremes since previous brick (BetterRenko style).
    A brick closes ON the breaching print (that print's volume belongs to the first brick it completes)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; bo=0; bc=0; d=0; vol=0;n=0;dlt=0;t0=0; rh=0; rl=0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]):
            started=False; bidx=0; vol=0;n=0;dlt=0
        p=px[i]
        if not started:
            started=True; bo=p; bc=p; d=0; vol=0;n=0;dlt=0;t0=ts[i]; rh=p; rl=p
        if n==0: t0=ts[i]; rh=p; rl=p
        if p>rh: rh=p
        if p<rl: rl=p
        vol+=sz[i]; n+=1; dlt+=side[i]*sz[i]
        while True:
            em=False; no=0; nc=0
            if d==0:
                if p>=bo+B[i]: no=bo; nc=bo+B[i]; d=1; em=True
                elif p<=bo-B[i]: no=bo; nc=bo-B[i]; d=-1; em=True
            elif d==1:
                if p>=bc+B[i]: no=bc; nc=bc+B[i]; em=True
                elif p<=bc-R[i]: no=bc-O[i]; nc=bc-R[i]; d=-1; em=True
            else:
                if p<=bc-B[i]: no=bc; nc=bc-B[i]; em=True
                elif p>=bc+R[i]: no=bc+O[i]; nc=bc+R[i]; d=1; em=True
            if not em: break
            hh=no if no>nc else nc; ll=no if no<nc else nc
            if wick==1:
                if rh>hh: hh=rh
                if rl<ll: ll=rl
            _emit(out,nb,key[i],bidx,no,hh,ll,nc,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1
            bo=no; bc=nc; vol=0;n=0;dlt=0;t0=ts[i]; rh=p; rl=p
            if nb>=cap-2: return out[:nb]
    return out[:nb]
# th_bars/kernels.py _emit (verbatim)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
# th_bars/build_month.py (verbatim): ('renko', lambda B: (B+0, 2*B, B, 0)) ; B = np.maximum(2, np.round(p*S['rng'])).astype(np.int64) ; save(f'{nm}_{p}', k_renko(ts,px,sz,side,iid,key,b,R,O,w,cap*2)) with p = 40
```
Plain description: brick B = max(2, round(40 x s_rng(td))) ticks per print (table below); classic Renko: a trend brick when price >= last close + B (up) / <= last close - B (down); a REVERSAL needs a move of R = 2B against the last close and the new brick opens at the old close (O = B) and closes at last close -/+ 2B (so a reversal brick is B tall, opened one brick away); no wicks (high/low = open/close); a brick closes ON the breaching print and known_ts = that print's time. Session/contract change restarts. ENTRY: market order stamped t_close + 1 s.
| trading date | abs_rng (points, median of prior 20 table rows) | s_rng = abs_rng / 191.5 | brick B = max(2, round(40 x s_rng)) ticks | in points |
|---|---|---|---|---|
| 20261106 | 561.000 | 2.929504 | 117 | 29.25 |
| 20261109 | 583.750 | 3.048303 | 122 | 30.50 |
| 20261110 | 625.375 | 3.265666 | 131 | 32.75 |
 Rule: s_rng(td) = median of the prior up to 20 rows of the corrected stats table `rng` (rows > 0, at least 5; else the median of the first 60 rows) / R0, R0 rng = 191.5 pt (autopilot/EX_SCALEFIX_stats_day_fixed.csv); one value per trading date, the same for every session of that date; np.round is half-to-even. Arithmetic only (no in-sample / held-out label).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=3 regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row renko_40, 7607 bars, row first bar 2026-08-02 18:00:01 ET, last bar 2026-11-13 16:46:42 ET; base LAD_levels_prior_day_false_break_native_51317_both_WITH; filter set ema100+lb20+vr1000_1.3+dlt+B_macd; mask 22546)
- last PASS signal bar of this run = 7547 (2026-11-13 10:03:06 ET); base signals in eligible NY AM bars 236, pass 37 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMD03: row renko_40, trigger trig_levels_prior_day / false_break_native / {"M": 2, "k": 0.5}, filter set ema100+lb20+vr1000_1.3+dlt+B_macd
#### Trigger: trig_levels_prior_day variant false_break_native {"M": 2, "k": 0.5}; WITH (module side traded as emitted)
- trig_levels_prior_day.py is a shim to triggers_d/lv_prior_day.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['PD_RTH__H', 'PD_RTH__L', 'PD_FULL__H', 'PD_FULL__L', 'PD_C__C']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD family D level trigger: prior_day. Prior-day RTH and full-session high/low and prior close."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='prior_day'; OWNER='W-GRIDD'; DATA_NEED='none (prior-day H/L/C computed from the live chart own bars)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['PD_RTH__H','PD_RTH__L','PD_FULL__H','PD_FULL__L','PD_C__C']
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:01 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 4, 11, 12, 14. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_macd | PD_RTH_H | PD_RTH_L | PD_FULL_H | PD_FULL_L | PD_C_C | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
7488 | 2026-11-12 16:02:57 | 28387.50 | 28420.25 | 28387.50 | 28420.25 | 5033 | 79 | 0 | 28337.05 | 28328.36 | 46.662 | 44.514 | 39.332 | 1.048 | 1.186 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S0
7489 | 2026-11-12 16:06:37 | 28420.25 | 28453.00 | 28420.25 | 28453.00 | 3646 | 64 | 0 | 28337.66 | 28330.83 | 45.668 | 44.396 | 39.323 | 1.029 | 1.161 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S0
7490 | 2026-11-12 16:22:08 | 28420.25 | 28420.25 | 28387.50 | 28387.50 | 4341 | -187 | 0 | 28338.08 | 28331.95 | 47.085 | 44.607 | 39.356 | 1.056 | 1.196 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S0
7491 | 2026-11-12 18:01:12 | 28399.25 | 28433.00 | 28399.25 | 28433.00 | 276 | 66 | 0 | 28421.75 | 28333.95 | 46.972 | 44.616 | 39.364 | 1.053 | 1.193 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S0
7492 | 2026-11-12 18:05:55 | 28433.00 | 28466.75 | 28433.00 | 28466.75 | 915 | 173 | 0 | 28447.68 | 28336.58 | 46.027 | 44.508 | 39.357 | 1.034 | 1.169 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 1 | 0 | 1 | 1 | L0S0
7493 | 2026-11-12 18:30:07 | 28466.75 | 28500.50 | 28466.75 | 28500.50 | 3108 | 102 | 0 | 28477.73 | 28339.83 | 45.150 | 44.400 | 39.350 | 1.017 | 1.147 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7494 | 2026-11-12 18:37:08 | 28500.50 | 28534.25 | 28500.50 | 28534.25 | 1823 | 307 | 0 | 28491.21 | 28343.68 | 44.336 | 44.293 | 39.343 | 1.001 | 1.127 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7495 | 2026-11-12 18:41:55 | 28534.25 | 28568.00 | 28534.25 | 28568.00 | 1653 | 155 | 0 | 28505.15 | 28348.12 | 43.580 | 44.188 | 39.336 | 0.986 | 1.108 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L1S0
7496 | 2026-11-12 18:43:05 | 28568.00 | 28601.75 | 28568.00 | 28601.75 | 1017 | 199 | 0 | 28515.02 | 28353.14 | 42.878 | 44.084 | 39.329 | 0.973 | 1.090 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L1S0
7497 | 2026-11-12 18:46:51 | 28568.00 | 28568.00 | 28534.25 | 28534.25 | 1811 | -361 | 0 | 28520.23 | 28356.73 | 44.637 | 44.318 | 39.364 | 1.007 | 1.134 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7498 | 2026-11-12 19:35:38 | 28534.25 | 28534.25 | 28500.50 | 28500.50 | 9678 | -214 | 0 | 28516.18 | 28359.58 | 43.859 | 44.212 | 39.357 | 0.992 | 1.114 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7499 | 2026-11-12 19:42:24 | 28500.50 | 28500.50 | 28466.75 | 28466.75 | 1343 | -99 | 0 | 28513.81 | 28361.70 | 43.137 | 44.107 | 39.350 | 0.978 | 1.096 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7500 | 2026-11-12 20:16:55 | 28500.50 | 28534.25 | 28500.50 | 28534.25 | 6243 | 287 | 0 | 28515.87 | 28365.12 | 44.877 | 44.341 | 39.385 | 1.012 | 1.139 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7501 | 2026-11-12 20:23:42 | 28534.25 | 28568.00 | 28534.25 | 28568.00 | 1448 | 66 | 0 | 28517.89 | 28369.13 | 44.082 | 44.235 | 39.378 | 0.997 | 1.119 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7502 | 2026-11-12 21:25:02 | 28534.25 | 28534.25 | 28500.50 | 28500.50 | 8862 | -294 | 0 | 28516.46 | 28371.74 | 45.755 | 44.468 | 39.413 | 1.029 | 1.161 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7503 | 2026-11-12 21:53:00 | 28500.50 | 28500.50 | 28466.75 | 28466.75 | 3760 | -74 | 0 | 28513.01 | 28373.62 | 44.897 | 44.361 | 39.406 | 1.012 | 1.139 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7504 | 2026-11-12 22:18:02 | 28466.75 | 28466.75 | 28433.00 | 28433.00 | 3133 | -55 | 0 | 28508.23 | 28374.79 | 44.101 | 44.255 | 39.399 | 0.997 | 1.119 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7505 | 2026-11-12 22:32:55 | 28433.00 | 28433.00 | 28399.25 | 28399.25 | 2288 | -272 | 0 | 28503.51 | 28375.28 | 43.362 | 44.150 | 39.392 | 0.982 | 1.101 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7506 | 2026-11-12 22:52:15 | 28399.25 | 28399.25 | 28365.50 | 28365.50 | 3147 | -69 | 0 | 28495.61 | 28375.08 | 42.675 | 44.046 | 39.385 | 0.969 | 1.084 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 0 | 1 | -1 | -1 | L0S0
7507 | 2026-11-12 23:00:51 | 28365.50 | 28365.50 | 28331.75 | 28331.75 | 1502 | -240 | 0 | 28491.21 | 28374.23 | 42.038 | 43.943 | 39.378 | 0.957 | 1.068 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7508 | 2026-11-12 23:52:33 | 28365.50 | 28399.25 | 28365.50 | 28399.25 | 7205 | 255 | 0 | 28478.65 | 28374.72 | 43.857 | 44.178 | 39.413 | 0.993 | 1.113 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 1 | 0 | 1 | 1 | L0S0
7509 | 2026-11-13 00:30:16 | 28365.50 | 28365.50 | 28331.75 | 28331.75 | 4405 | -479 | 0 | 28469.26 | 28373.87 | 45.545 | 44.412 | 39.448 | 1.026 | 1.155 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7510 | 2026-11-13 00:51:25 | 28331.75 | 28331.75 | 28298.00 | 28298.00 | 3332 | -516 | 0 | 28461.29 | 28372.37 | 44.703 | 44.305 | 39.441 | 1.009 | 1.133 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7511 | 2026-11-13 00:56:21 | 28298.00 | 28298.00 | 28264.25 | 28264.25 | 1500 | -338 | 0 | 28457.22 | 28370.23 | 43.920 | 44.199 | 39.434 | 0.994 | 1.114 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7512 | 2026-11-13 01:56:25 | 28298.00 | 28331.75 | 28298.00 | 28331.75 | 10744 | -102 | 0 | 28438.67 | 28369.46 | 45.605 | 44.432 | 39.469 | 1.026 | 1.155 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7513 | 2026-11-13 02:15:44 | 28350.00 | 28383.75 | 28350.00 | 28383.75 | 2372 | 144 | 0 | 28436.75 | 28369.75 | 46.062 | 44.508 | 39.485 | 1.035 | 1.167 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7514 | 2026-11-13 02:37:59 | 28350.00 | 28350.00 | 28316.25 | 28316.25 | 3444 | -202 | 0 | 28432.32 | 28368.69 | 47.593 | 44.738 | 39.520 | 1.064 | 1.204 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7515 | 2026-11-13 03:22:51 | 28316.25 | 28316.25 | 28282.50 | 28282.50 | 5346 | -44 | 0 | 28424.12 | 28366.98 | 46.604 | 44.628 | 39.512 | 1.044 | 1.179 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7516 | 2026-11-13 03:51:51 | 28282.50 | 28282.50 | 28248.75 | 28248.75 | 4553 | -315 | 0 | 28416.25 | 28364.64 | 45.686 | 44.519 | 39.505 | 1.026 | 1.156 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7517 | 2026-11-13 04:02:32 | 28282.50 | 28316.25 | 28282.50 | 28316.25 | 2102 | 144 | 0 | 28413.84 | 28363.68 | 47.244 | 44.749 | 39.540 | 1.056 | 1.195 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7518 | 2026-11-13 04:16:06 | 28316.25 | 28350.00 | 28316.25 | 28350.00 | 2047 | 225 | 0 | 28412.29 | 28363.41 | 46.280 | 44.639 | 39.533 | 1.037 | 1.171 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7519 | 2026-11-13 05:51:18 | 28350.00 | 28383.75 | 28350.00 | 28383.75 | 12757 | -103 | 0 | 28407.75 | 28363.81 | 45.385 | 44.530 | 39.526 | 1.019 | 1.148 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7520 | 2026-11-13 06:07:01 | 28383.75 | 28417.50 | 28383.75 | 28417.50 | 2121 | 195 | 0 | 28407.72 | 28364.88 | 44.554 | 44.423 | 39.519 | 1.003 | 1.127 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 1 | 0 | 1 | 1 | L0S0
7521 | 2026-11-13 07:00:00 | 28417.50 | 28451.25 | 28417.50 | 28451.25 | 7714 | 326 | 0 | 28409.77 | 28366.59 | 43.782 | 44.316 | 39.511 | 0.988 | 1.108 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7522 | 2026-11-13 07:45:34 | 28417.50 | 28417.50 | 28383.75 | 28383.75 | 7591 | -329 | 0 | 28408.90 | 28366.93 | 45.476 | 44.548 | 39.546 | 1.021 | 1.150 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 0 | 1 | -1 | -1 | L0S0
7523 | 2026-11-13 08:30:01 | 28428.00 | 28428.00 | 28394.25 | 28394.25 | 73 | -61 | 0 | 28408.90 | 28367.47 | 45.389 | 44.545 | 39.552 | 1.019 | 1.148 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7524 | 2026-11-13 08:30:03 | 28428.00 | 28461.75 | 28428.00 | 28461.75 | 153 | 29 | 0 | 28408.95 | 28369.34 | 46.968 | 44.774 | 39.587 | 1.049 | 1.186 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7525 | 2026-11-13 08:30:18 | 28461.75 | 28495.50 | 28461.75 | 28495.50 | 701 | 97 | 0 | 28409.35 | 28371.83 | 46.024 | 44.664 | 39.580 | 1.030 | 1.163 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L1S0
7526 | 2026-11-13 08:32:46 | 28495.50 | 28529.25 | 28495.50 | 28529.25 | 3137 | 279 | 0 | 28411.91 | 28374.95 | 45.147 | 44.555 | 39.573 | 1.013 | 1.141 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L1S0
7527 | 2026-11-13 08:33:10 | 28529.25 | 28563.00 | 28529.25 | 28563.00 | 653 | 213 | 0 | 28412.59 | 28378.67 | 44.333 | 44.447 | 39.565 | 0.997 | 1.121 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L1S0
7528 | 2026-11-13 08:42:26 | 28529.25 | 28529.25 | 28495.50 | 28495.50 | 6778 | 36 | 0 | 28417.13 | 28380.99 | 45.988 | 44.677 | 39.600 | 1.029 | 1.161 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7529 | 2026-11-13 08:46:52 | 28495.50 | 28495.50 | 28461.75 | 28461.75 | 2176 | -282 | 0 | 28417.98 | 28382.59 | 45.114 | 44.568 | 39.593 | 1.012 | 1.139 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7530 | 2026-11-13 08:49:32 | 28461.75 | 28461.75 | 28428.00 | 28428.00 | 3028 | -20 | 0 | 28418.42 | 28383.49 | 44.302 | 44.460 | 39.586 | 0.996 | 1.119 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7531 | 2026-11-13 09:29:56 | 28428.00 | 28428.00 | 28394.25 | 28394.25 | 18642 | -500 | 0 | 28416.95 | 28383.70 | 43.548 | 44.353 | 39.578 | 0.982 | 1.100 | 1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7532 | 2026-11-13 09:30:08 | 28391.00 | 28391.00 | 28357.25 | 28357.25 | 1877 | -317 | 0 | 28416.41 | 28383.18 | 43.081 | 44.279 | 39.575 | 0.973 | 1.089 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_C__C | 0 | 1 | -1 | -1 | L0S0
7533 | 2026-11-13 09:30:47 | 28357.25 | 28357.25 | 28323.50 | 28323.50 | 3333 | -433 | 0 | 28414.81 | 28381.99 | 42.414 | 44.174 | 39.568 | 0.960 | 1.072 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7534 | 2026-11-13 09:35:42 | 28323.50 | 28323.50 | 28289.75 | 28289.75 | 17380 | 216 | 0 | 28404.24 | 28380.17 | 41.795 | 44.070 | 39.561 | 0.948 | 1.056 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7535 | 2026-11-13 09:36:33 | 28289.75 | 28289.75 | 28256.00 | 28256.00 | 4153 | 29 | 0 | 28401.26 | 28377.71 | 41.221 | 43.967 | 39.553 | 0.938 | 1.042 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7536 | 2026-11-13 09:37:54 | 28256.00 | 28256.00 | 28222.25 | 28222.25 | 5080 | -378 | 0 | 28396.92 | 28374.63 | 40.687 | 43.864 | 39.546 | 0.928 | 1.029 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7537 | 2026-11-13 09:40:11 | 28256.00 | 28289.75 | 28256.00 | 28289.75 | 9011 | 105 | 0 | 28391.73 | 28372.95 | 42.602 | 44.101 | 39.581 | 0.966 | 1.076 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7538 | 2026-11-13 09:42:13 | 28256.00 | 28256.00 | 28222.25 | 28222.25 | 8146 | -434 | 0 | 28385.69 | 28369.97 | 44.381 | 44.335 | 39.616 | 1.001 | 1.120 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7539 | 2026-11-13 09:49:28 | 28222.25 | 28222.25 | 28188.50 | 28188.50 | 24150 | 270 | 0 | 28366.80 | 28366.37 | 43.621 | 44.229 | 39.609 | 0.986 | 1.101 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7540 | 2026-11-13 09:50:00 | 28188.50 | 28188.50 | 28154.75 | 28154.75 | 2163 | -247 | 0 | 28364.99 | 28362.18 | 42.916 | 44.124 | 39.601 | 0.973 | 1.084 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7541 | 2026-11-13 09:50:35 | 28154.75 | 28154.75 | 28121.00 | 28121.00 | 3001 | -89 | 0 | 28362.12 | 28357.41 | 42.262 | 44.020 | 39.594 | 0.960 | 1.067 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7542 | 2026-11-13 09:54:46 | 28154.75 | 28188.50 | 28154.75 | 28188.50 | 12999 | 433 | 0 | 28352.73 | 28354.06 | 44.064 | 44.255 | 39.629 | 0.996 | 1.112 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7543 | 2026-11-13 09:55:39 | 28154.75 | 28154.75 | 28121.00 | 28121.00 | 2804 | -148 | 0 | 28350.34 | 28349.45 | 45.738 | 44.488 | 39.664 | 1.028 | 1.153 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7544 | 2026-11-13 09:55:49 | 28121.00 | 28121.00 | 28087.25 | 28087.25 | 1239 | -225 | 0 | 28349.14 | 28344.25 | 44.882 | 44.380 | 39.656 | 1.011 | 1.132 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S1
7545 | 2026-11-13 10:00:07 | 28087.25 | 28087.25 | 28053.50 | 28053.50 | 13533 | 79 | 0 | 28335.06 | 28338.50 | 44.087 | 44.274 | 39.649 | 0.996 | 1.112 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | . | 0 | 0 | 0 | 0 | L0S0
7546 | 2026-11-13 10:02:22 | 28053.50 | 28053.50 | 28019.75 | 28019.75 | 8501 | -21 | 0 | 28325.89 | 28332.18 | 43.348 | 44.169 | 39.641 | 0.981 | 1.094 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_RTH__L | 0 | 1 | -1 | -1 | L0S1
7547 | 2026-11-13 10:03:06 | 28019.75 | 28019.75 | 27986.00 | 27986.00 | 3297 | -81 | 0 | 28322.09 | 28325.33 | 42.663 | 44.064 | 39.634 | 0.968 | 1.076 | -1 | 28652.25 | 28044.50 | 28652.25 | 28013.75 | 28387.75 | PD_FULL__L | 0 | 1 | -1 | -1 | L0S1
```


## SPEC (NMD03; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `renko_40`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s15_T60_cd5`: target 40 pt, stop 15 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 6 eligible NY AM signals listed (the date has 20 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-06 09:46:42 | 6946 | E | +1 | +1 | PASS c27373.75 ema100 27103.90 | PASS  | PASS vr1.127 | BLOCK dlt-128 | PASS state+1 | BLOCK | -
2026-11-06 09:50:23 | 6947 | E | -1 | -1 | BLOCK c27315.25 ema100 27108.08 | BLOCK  | PASS vr1.164 | PASS dlt-390 | BLOCK state+1 | BLOCK | -
2026-11-06 09:50:52 | 6948 | E | +1 | +1 | PASS c27373.75 ema100 27113.34 | BLOCK  | PASS vr1.199 | PASS dlt141 | PASS state+1 | BLOCK | -
2026-11-06 09:54:54 | 6950 | E | -1 | -1 | BLOCK c27344.50 ema100 27123.54 | BLOCK  | PASS vr1.207 | PASS dlt-220 | BLOCK state+1 | BLOCK | -
2026-11-06 10:00:51 | 6954 | E | +1 | +1 | PASS c27373.75 ema100 27139.45 | BLOCK  | PASS vr1.165 | PASS dlt452 | BLOCK state-1 | BLOCK | -
2026-11-06 10:01:47 | 6955 | E | -1 | -1 | BLOCK c27315.25 ema100 27142.93 | BLOCK  | PASS vr1.199 | PASS dlt-140 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 1 eligible NY AM signals listed (the date has 27 base signals in all sessions; the other 26 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-09 09:33:08 | 7153 | E | +1 | +1 | PASS c27434.00 ema100 27119.03 | PASS  | PASS vr1.125 | PASS dlt307 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 10 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr1000<=1.3 (value) | bar delta (value) | B_macd (value) | ALL | TAKEN
2026-11-10 09:59:12 | 7276 | E | +1 | +1 | PASS c28005.00 ema100 27781.40 | PASS  | PASS vr1.125 | PASS dlt270 | PASS state+1 | PASS | TAKEN
2026-11-10 10:16:00 | 7282 | E | -1 | -1 | BLOCK c27972.25 ema100 27809.06 | BLOCK  | PASS vr1.201 | PASS dlt-419 | BLOCK state+1 | BLOCK | -
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NMD03; EX-PACKS 2026-12-02; file session_proc/NYAM_TAPE_SIGNALS_20261106_10.csv, tape, in-sample)
- 2026-11-06: AGREE. Pack table has no TAKEN signal; tape has no entry.
- 2026-11-09: AGREE. Pack TAKEN signal bar closes 09:33:08, long; tape entry 09:33:09 LONG (bar close + 1 s).
- 2026-11-10: AGREE. Pack TAKEN signal bar closes 09:59:12, long; tape entry 09:59:13 LONG.
All three cell-days agree on entry time and side; the short B-state warm-up caveat above did not change any of these signals.


## PRIOR-DAY LINES IN FORCE, NY AM 20261106 / 09 / 10 (EX-LON2, 2026-12-02T14:23:08Z; tape line store, not exact)
WARNING: 20261106 signal tables in this pack used STALE/PARTIAL prior-day lines and are NOT VALID. Affected dates: 20261105 (partial label day, 360 min) and 20261106.
Store: /mnt/l2/l2vast/_bars/feat_d/nq1m.npz + lines/*.npy, built by code/th_grid/triggers_d/fd_levels.py. Label day = 18:00 ET start; prev_day = previous EXISTING label day. Label days 20261102, 03, 04 are ABSENT (holes); 20261105 has only 11:00-16:59 ET.
| date | PD_RTH H | PD_RTH L | PD_FULL H | PD_FULL L | PD_C | status |
| 20261106 store | 27358.00 | 26718.00 | 27358.00 | 26570.00 | 26746.25 | STALE (11-05 afternoon-only high) |
| 20261106 relay/true | 28228.25 | 26718.00 | 28465.00 | 26570.00 | ~26753 | correct |
| 20261109 store | 27425.00 | 26988.50 | 27425.00 | 26366.50 | 27074.50 | complete-day (11-06) |
| 20261110 store | 28129.25 | 27316.25 | 28129.25 | 26751.25 | 28004.75 | complete-day (11-09) |
The signals listed need a line between 27344.50 and 27359.10: the store PD_RTH/FULL H 27358.0 sits in that band, true 28228.25 does not. Cause of the NT8 mismatch = store holes, not the relay.
Builder: tord=(et-1080)%1440; rth=(tord>=930)&(tord<1320); PD_RTH H/L=prev_day(day_hl(rth)); PD_FULL=prev_day(day_hl(tord>=0)); PD_C=prev_day(close at tord==1319).
Exact numbers (months 2023-04..2026-10) are NOT affected (hole is 11-02..11-05). Tape P0 affected only on td 20261105/06. Label: tape. See session_proc/NYAM_PD_LINE_HOLE_IMPACT.csv.
