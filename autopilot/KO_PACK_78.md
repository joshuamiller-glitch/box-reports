# KO_PACK_78: NMC10 (NY AM, renko_40, levels_prior_day_false_break_native_51317, filters B_hma_turn, bracket e_t120_s120_T0_cd5, INV) - NY AM add-on candidate for NY-FIB (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_ALL_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +20,750 / +24,801 / +16,527 / +9,070 / +10,108; Aug-Oct 2023 +20,363, Jan-Mar 2025 +8,761; max DD 17,133; worst week 6,430; 42 months +144,669; 527 trades; long share 0.50; all five periods positive True; corr with NY-FIB +0.072, with the stack +0.050. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out 8/10, income +16.2%, DD +2.5% (FLAG: held-out DD worse).** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +1,907 on 38 trades; tape chain, not the exact engine).
**Direction label:** INV = the module side is flipped = trade WITH the break that the module calls failed (long after the up-break, short after the down-break): these are trend-style entries, NOT fades. Do not call this cell a fade.
Family note (EX-LON2): these 7 NY AM cells are 6 distinct triggers; NMA06 / NMA07 / NMA09 share the regchan_break family (daily correlation 0.39-0.74); correlations among the 7 are 0.00-0.18 outside that family.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `renko_40`, base `LAD_levels_prior_day_false_break_native_51317_both_INV`, filter set `B_hma_turn`, bracket `e_t120_s120_T0_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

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
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row renko_40, 7607 bars, row first bar 2026-08-02 18:00:01 ET, last bar 2026-11-13 16:46:42 ET; base LAD_levels_prior_day_false_break_native_51317_both_INV; filter set B_hma_turn; mask 524288)
- last PASS signal bar of this run = 7475 (2026-11-12 11:49:13 ET); base signals in eligible NY AM bars 236, pass 80 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMC10: row renko_40, trigger trig_levels_prior_day / false_break_native / {"M": 2, "k": 0.5}, filter set B_hma_turn
#### Trigger: trig_levels_prior_day variant false_break_native {"M": 2, "k": 0.5}; the cell is INVERSE (module side flipped, filters / entry / bracket on the flipped side)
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
# trig_trend_hma_turn.py (verbatim)
"""HMA slope turn: HMA direction change, optional min-slope threshold (|HMA[i]-HMA[i-1]| >= width * vol unit). variants turn / turn_native. W-GRIDA. keys: len, width (slope threshold in vol units per bar)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "hma_turn"
DEFAULTS = dict(variant="turn", len=16, width=0.0)
GRID = {"turn": [dict(len=n, width=w) for n in (9, 16, 25, 40, 60) for w in (0.0, 0.03, 0.08)],
        "turn_native": [dict(len=n, width=w) for n in (9, 16, 25, 40, 60) for w in (0.0, 0.03, 0.08)]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; h = tc.ma("hma", b["c"], tc.leff(bars, b, params["len"], v))
    s = np.diff(h, prepend=np.nan); thr = float(params["width"]) * tc.vol(bars, b, v, 14) if params["width"] > 0 else 0.0
    return tc.hold(s > thr, s < -thr)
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 19. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_hma_turn | PD_RTH_H | PD_RTH_L | PD_FULL_H | PD_FULL_L | PD_C_C | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
7416 | 2026-11-12 08:00:34 | 28200.50 | 28200.50 | 28167.75 | 28167.75 | 5248 | -298 | 0 | 28236.49 | 44.347 | 43.524 | 38.755 | 1.019 | 1.144 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_RTH__L | 0 | 1 | -1 | 1 | L0S1
7417 | 2026-11-12 08:07:35 | 28200.50 | 28233.25 | 28200.50 | 28233.25 | 2386 | 274 | 0 | 28236.22 | 45.858 | 43.744 | 38.789 | 1.048 | 1.182 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_RTH__L | 1 | 0 | 1 | -1 | L0S1
7418 | 2026-11-12 08:07:40 | 28200.50 | 28200.50 | 28167.75 | 28167.75 | 292 | 6 | 0 | 28236.08 | 47.261 | 43.962 | 38.822 | 1.075 | 1.217 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_RTH__L | 0 | 1 | -1 | 1 | L0S1
7419 | 2026-11-12 08:08:22 | 28167.75 | 28167.75 | 28135.00 | 28135.00 | 1077 | -243 | 0 | 28235.31 | 46.225 | 43.850 | 38.815 | 1.054 | 1.191 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7420 | 2026-11-12 08:09:10 | 28135.00 | 28135.00 | 28102.25 | 28102.25 | 1498 | -410 | 0 | 28233.89 | 45.262 | 43.739 | 38.807 | 1.035 | 1.166 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7421 | 2026-11-12 08:09:45 | 28102.25 | 28102.25 | 28069.50 | 28069.50 | 877 | -281 | 0 | 28232.84 | 44.368 | 43.629 | 38.799 | 1.017 | 1.144 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7422 | 2026-11-12 08:11:40 | 28069.50 | 28069.50 | 28036.75 | 28036.75 | 2083 | -3 | 0 | 28229.90 | 43.539 | 43.520 | 38.792 | 1.000 | 1.122 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7423 | 2026-11-12 08:21:23 | 28069.50 | 28102.25 | 28069.50 | 28102.25 | 6638 | 494 | 0 | 28223.22 | 45.107 | 43.740 | 38.825 | 1.031 | 1.162 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7424 | 2026-11-12 08:32:21 | 28088.00 | 28120.75 | 28088.00 | 28120.75 | 1277 | 89 | 0 | 28222.18 | 44.225 | 43.630 | 38.818 | 1.014 | 1.139 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7425 | 2026-11-12 08:43:21 | 28120.75 | 28153.50 | 28120.75 | 28153.50 | 5916 | 534 | 0 | 28218.93 | 43.405 | 43.521 | 38.810 | 0.997 | 1.118 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7426 | 2026-11-12 08:48:15 | 28120.75 | 28120.75 | 28088.00 | 28088.00 | 3162 | -492 | 0 | 28216.36 | 44.983 | 43.741 | 38.843 | 1.028 | 1.158 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7427 | 2026-11-12 08:48:22 | 28088.00 | 28088.00 | 28055.25 | 28055.25 | 1310 | -260 | 0 | 28215.05 | 44.109 | 43.631 | 38.836 | 1.011 | 1.136 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7428 | 2026-11-12 08:48:26 | 28088.00 | 28120.75 | 28088.00 | 28120.75 | 682 | 224 | 0 | 28214.57 | 45.637 | 43.850 | 38.869 | 1.041 | 1.174 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7429 | 2026-11-12 08:48:54 | 28120.75 | 28153.50 | 28120.75 | 28153.50 | 1532 | 56 | 0 | 28213.84 | 44.717 | 43.739 | 38.862 | 1.022 | 1.151 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7430 | 2026-11-12 08:50:21 | 28120.75 | 28120.75 | 28088.00 | 28088.00 | 2830 | 32 | 0 | 28211.73 | 46.201 | 43.956 | 38.895 | 1.051 | 1.188 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7431 | 2026-11-12 08:57:09 | 28120.75 | 28153.50 | 28120.75 | 28153.50 | 6784 | 588 | 0 | 28208.82 | 47.580 | 44.172 | 38.928 | 1.077 | 1.222 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7432 | 2026-11-12 09:11:46 | 28120.75 | 28120.75 | 28088.00 | 28088.00 | 9122 | -122 | 0 | 28202.94 | 48.860 | 44.385 | 38.961 | 1.101 | 1.254 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7433 | 2026-11-12 09:27:29 | 28088.00 | 28088.00 | 28055.25 | 28055.25 | 8984 | -274 | 0 | 28196.08 | 47.709 | 44.269 | 38.954 | 1.078 | 1.225 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7434 | 2026-11-12 09:30:34 | 28064.00 | 28096.75 | 28064.00 | 28096.75 | 3320 | 94 | 0 | 28194.08 | 47.266 | 44.241 | 38.957 | 1.068 | 1.213 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7435 | 2026-11-12 09:31:39 | 28096.75 | 28129.50 | 28096.75 | 28129.50 | 5791 | 195 | 0 | 28191.76 | 46.229 | 44.126 | 38.949 | 1.048 | 1.187 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7436 | 2026-11-12 09:34:23 | 28129.50 | 28162.25 | 28129.50 | 28162.25 | 11215 | 457 | 0 | 28189.49 | 45.266 | 44.012 | 38.941 | 1.028 | 1.162 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7437 | 2026-11-12 09:34:37 | 28162.25 | 28195.00 | 28162.25 | 28195.00 | 1146 | 216 | 0 | 28189.46 | 44.372 | 43.900 | 38.933 | 1.011 | 1.140 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7438 | 2026-11-12 09:35:09 | 28195.00 | 28227.75 | 28195.00 | 28227.75 | 2586 | 290 | 0 | 28189.80 | 43.542 | 43.788 | 38.926 | 0.994 | 1.119 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_RTH__L | 1 | 0 | 1 | -1 | L1S0
7439 | 2026-11-12 09:36:15 | 28227.75 | 28260.50 | 28227.75 | 28260.50 | 4483 | 225 | 0 | 28191.09 | 42.771 | 43.678 | 38.918 | 0.979 | 1.099 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7440 | 2026-11-12 09:36:36 | 28260.50 | 28293.25 | 28260.50 | 28293.25 | 1998 | 176 | 0 | 28191.96 | 42.055 | 43.568 | 38.910 | 0.965 | 1.081 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7441 | 2026-11-12 09:36:58 | 28293.25 | 28326.00 | 28293.25 | 28326.00 | 2017 | 95 | 0 | 28193.13 | 41.391 | 43.460 | 38.903 | 0.952 | 1.064 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7442 | 2026-11-12 09:39:43 | 28326.00 | 28358.75 | 28326.00 | 28358.75 | 13962 | -730 | 0 | 28202.70 | 40.773 | 43.353 | 38.895 | 0.940 | 1.048 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7443 | 2026-11-12 09:45:07 | 28326.00 | 28326.00 | 28293.25 | 28293.25 | 16776 | -576 | 0 | 28209.72 | 42.540 | 43.575 | 38.928 | 0.976 | 1.093 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7444 | 2026-11-12 09:46:41 | 28326.00 | 28358.75 | 28326.00 | 28358.75 | 4749 | 107 | 0 | 28212.37 | 44.180 | 43.794 | 38.961 | 1.009 | 1.134 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7445 | 2026-11-12 09:49:41 | 28326.00 | 28326.00 | 28293.25 | 28293.25 | 7247 | -407 | 0 | 28214.98 | 45.702 | 44.011 | 38.995 | 1.038 | 1.172 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7446 | 2026-11-12 09:50:33 | 28293.25 | 28293.25 | 28260.50 | 28260.50 | 3140 | -272 | 0 | 28215.67 | 44.777 | 43.898 | 38.987 | 1.020 | 1.149 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7447 | 2026-11-12 09:50:57 | 28293.25 | 28326.00 | 28293.25 | 28326.00 | 1337 | 127 | 0 | 28216.18 | 46.257 | 44.114 | 39.020 | 1.049 | 1.185 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7448 | 2026-11-12 09:51:27 | 28326.00 | 28358.75 | 28326.00 | 28358.75 | 1714 | -8 | 0 | 28217.05 | 45.293 | 44.001 | 39.012 | 1.029 | 1.161 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7449 | 2026-11-12 09:53:25 | 28358.75 | 28391.50 | 28358.75 | 28391.50 | 5334 | 208 | 0 | 28220.33 | 44.397 | 43.888 | 39.004 | 1.012 | 1.138 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7450 | 2026-11-12 09:54:42 | 28358.75 | 28358.75 | 28326.00 | 28326.00 | 3556 | -172 | 0 | 28221.86 | 45.904 | 44.104 | 39.037 | 1.041 | 1.176 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7451 | 2026-11-12 09:57:09 | 28326.00 | 28326.00 | 28293.25 | 28293.25 | 6019 | -181 | 0 | 28223.66 | 44.965 | 43.991 | 39.030 | 1.022 | 1.152 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7452 | 2026-11-12 09:58:51 | 28326.00 | 28358.75 | 28326.00 | 28358.75 | 4549 | 329 | 0 | 28225.68 | 46.431 | 44.206 | 39.063 | 1.050 | 1.189 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7453 | 2026-11-12 10:01:52 | 28326.00 | 28326.00 | 28293.25 | 28293.25 | 6863 | -181 | 0 | 28227.55 | 47.793 | 44.419 | 39.096 | 1.076 | 1.222 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7454 | 2026-11-12 10:03:01 | 28293.25 | 28293.25 | 28260.50 | 28260.50 | 3512 | -338 | 0 | 28228.08 | 46.719 | 44.302 | 39.088 | 1.055 | 1.195 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7455 | 2026-11-12 10:07:16 | 28260.50 | 28260.50 | 28227.75 | 28227.75 | 10892 | -544 | 0 | 28228.47 | 45.721 | 44.187 | 39.080 | 1.035 | 1.170 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7456 | 2026-11-12 10:15:31 | 28260.50 | 28293.25 | 28260.50 | 28293.25 | 16795 | 7 | 0 | 28231.31 | 47.134 | 44.400 | 39.113 | 1.062 | 1.205 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7457 | 2026-11-12 10:16:26 | 28293.25 | 28326.00 | 28293.25 | 28326.00 | 2048 | 88 | 0 | 28231.84 | 46.106 | 44.283 | 39.105 | 1.041 | 1.179 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7458 | 2026-11-12 10:17:52 | 28293.25 | 28293.25 | 28260.50 | 28260.50 | 2766 | -204 | 0 | 28232.18 | 47.492 | 44.495 | 39.138 | 1.067 | 1.213 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7459 | 2026-11-12 10:21:58 | 28293.25 | 28326.00 | 28293.25 | 28326.00 | 6265 | 49 | 0 | 28233.76 | 48.778 | 44.705 | 39.171 | 1.091 | 1.245 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7460 | 2026-11-12 10:31:56 | 28293.25 | 28293.25 | 28260.50 | 28260.50 | 15874 | -78 | 0 | 28235.49 | 49.972 | 44.913 | 39.204 | 1.113 | 1.275 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7461 | 2026-11-12 10:39:06 | 28293.25 | 28326.00 | 28293.25 | 28326.00 | 12165 | 191 | 0 | 28238.20 | 51.082 | 45.119 | 39.237 | 1.132 | 1.302 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7462 | 2026-11-12 10:42:01 | 28326.00 | 28358.75 | 28326.00 | 28358.75 | 4299 | 169 | 0 | 28239.50 | 49.772 | 44.996 | 39.228 | 1.106 | 1.269 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7463 | 2026-11-12 10:51:44 | 28358.75 | 28391.50 | 28358.75 | 28391.50 | 13257 | 379 | 0 | 28244.49 | 48.556 | 44.873 | 39.220 | 1.082 | 1.238 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7464 | 2026-11-12 10:53:50 | 28391.50 | 28424.25 | 28391.50 | 28424.25 | 4497 | 327 | 0 | 28246.49 | 47.427 | 44.752 | 39.212 | 1.060 | 1.209 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7465 | 2026-11-12 10:55:28 | 28424.25 | 28457.00 | 28424.25 | 28457.00 | 3325 | 321 | 0 | 28248.23 | 46.379 | 44.632 | 39.204 | 1.039 | 1.183 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7466 | 2026-11-12 10:57:47 | 28457.00 | 28489.75 | 28457.00 | 28489.75 | 4808 | 54 | 0 | 28251.09 | 45.405 | 44.513 | 39.196 | 1.020 | 1.158 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_C__C | 1 | 0 | 1 | -1 | L1S0
7467 | 2026-11-12 10:58:52 | 28489.75 | 28522.50 | 28489.75 | 28522.50 | 2343 | 47 | 0 | 28252.65 | 44.501 | 44.395 | 39.188 | 1.002 | 1.136 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7468 | 2026-11-12 11:06:58 | 28522.50 | 28555.25 | 28522.50 | 28555.25 | 16777 | 131 | 0 | 28264.68 | 43.662 | 44.279 | 39.180 | 0.986 | 1.114 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7469 | 2026-11-12 11:09:21 | 28555.25 | 28588.00 | 28555.25 | 28588.00 | 4214 | 150 | 0 | 28267.89 | 42.883 | 44.164 | 39.172 | 0.971 | 1.095 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7470 | 2026-11-12 11:11:36 | 28588.00 | 28620.75 | 28588.00 | 28620.75 | 4851 | 77 | 0 | 28271.88 | 42.159 | 44.050 | 39.164 | 0.957 | 1.076 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7471 | 2026-11-12 11:26:10 | 28588.00 | 28588.00 | 28555.25 | 28555.25 | 23329 | -507 | 0 | 28287.51 | 43.826 | 44.264 | 39.197 | 0.990 | 1.118 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7472 | 2026-11-12 11:32:22 | 28555.25 | 28555.25 | 28522.50 | 28522.50 | 10219 | -177 | 0 | 28293.10 | 43.035 | 44.149 | 39.189 | 0.975 | 1.098 | 1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L1S0
7473 | 2026-11-12 11:41:13 | 28522.50 | 28522.50 | 28489.75 | 28489.75 | 10967 | -127 | 0 | 28298.05 | 42.300 | 44.035 | 39.181 | 0.961 | 1.080 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | . | 0 | 0 | 0 | 0 | L0S1
7474 | 2026-11-12 11:45:13 | 28489.75 | 28489.75 | 28457.00 | 28457.00 | 5836 | -360 | 0 | 28300.18 | 41.618 | 43.922 | 39.173 | 0.948 | 1.062 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_C__C | 0 | 1 | -1 | 1 | L0S1
7475 | 2026-11-12 11:49:13 | 28489.75 | 28522.50 | 28489.75 | 28522.50 | 5140 | 258 | 0 | 28302.48 | 43.324 | 44.138 | 39.206 | 0.982 | 1.105 | -1 | 28697.00 | 28199.00 | 28697.00 | 27847.75 | 28484.00 | PD_C__C | 1 | 0 | 1 | -1 | L0S1
```


## SPEC (NMC10; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `renko_40`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 6 eligible NY AM signals listed (the date has 20 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-06 09:46:42 | 6946 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:50:23 | 6947 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-06 09:50:52 | 6948 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:54:54 | 6950 | E | -1 | +1 | PASS state+1 | PASS | -
2026-11-06 10:00:51 | 6954 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:01:47 | 6955 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261109: 1 eligible NY AM signals listed (the date has 27 base signals in all sessions; the other 26 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-09 09:33:08 | 7153 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 10 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-10 09:59:12 | 7276 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 10:16:00 | 7282 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```

