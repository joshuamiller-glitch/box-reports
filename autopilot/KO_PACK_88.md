# KO_PACK_88: NMU21 (NY AM, pnf_7, levels_sdx3_retest_44595, filters lb20+vr100_1.2+B_heikin, bracket e_t60_s120_T0_cd5, WITH) - NY AM add-on candidate next to NY-FIB (NMU read) (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NMU_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +39,817 / +19,763 / +20,921 / +32,456 / +9,810; Aug-Oct 2023 +8,880, Jan-Mar 2025 +26,599; max DD 19,535; worst week 8,739; 42 months +129,733; 833 trades; long share 0.42; all five periods positive True; corr with NY-FIB +0.176, with the stack +0.176. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out add-on next to NY-FIB 7 of 10 splits, income +15.8%, DD -0.7%, worst block +8.4% (better than the base; no flag).** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +22,859 on 164 trades; tape chain, not the exact engine).
**Direction label:** WITH trigger as emitted by the module (module side traded as emitted).
Family note (NMU read): NMC01 (pack 76) shares the trigger trend_ma_ema_cross_85646 and the pasl_10 row with NMU07 (different filter set and bracket); NMU18 and NMU07 share the pasl_10 row.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `pnf_7`, base `LAD_levels_sdx3_retest_44595_both_WITH`, filter set `lb20+vr100_1.2+B_heikin`, bracket `e_t60_s120_T0_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

## Bar row: pnf_7 (point-and-figure columns; scale-dependent)
```
# th_bars/kernels.py k_pnf (verbatim)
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
# th_bars/kernels.py _emit (verbatim)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
# th_bars/build_month.py call: save(f'pnf_{p}', k_pnf(ts,px,sz,side,iid,key,np.maximum(1,np.round(p*S['rng'])).astype(np.int64),cap)) with p = 7
```
Plain description: box B = max(1, round(7 x s_rng(td))) ticks per print (table below); one bar per COMPLETED column: a column continues while price makes new boxes in its direction (lvl moves in whole boxes), and ends (reversal) when price moves 3 boxes against the column extreme (p <= lvl - 3B up-column, p >= lvl + 3B down-column); the bar is emitted at the print that confirms the reversal (known_ts = that print's time, o = column start level st, c = column extreme lvl, high/low accordingly), the new column starts one box beyond the old extreme. Session or contract change restarts (d = 0, started = False); the unfinished column at the end of a session is not emitted (no part-1 stub). ENTRY is at the bar close: market order stamped t_close + 1 s.
| trading date | abs_rng (points, median of prior 20 table rows) | s_rng = abs_rng / 191.5 | box B = max(1, round(7 x s_rng)) ticks | in points |
|---|---|---|---|---|
| 20261106 | 561.000 | 2.929504 | 21 | 5.25 |
| 20261109 | 583.750 | 3.048303 | 21 | 5.25 |
| 20261110 | 625.375 | 3.265666 | 23 | 5.75 |
 Rule: s_rng(td) = median of the prior up to 20 rows of the corrected stats table `rng` (rows > 0, at least 5; else the median of the first 60 rows) / R0, R0 rng = 191.5 pt (autopilot/EX_SCALEFIX_stats_day_fixed.csv); one value per trading date, the same for every session of that date; np.round is half-to-even. Arithmetic only (no in-sample / held-out label).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=3 regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pnf_7, 536785 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:50 ET; base LAD_levels_sdx3_retest_44595_both_WITH; filter set lb20+vr100_1.2+B_heikin; mask 262224)
- last PASS signal bar of this run = 536504 (2026-11-13 10:22:03 ET); base signals in eligible NY AM bars 4150, pass 2198 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMU21: row pnf_7, trigger trig_levels_sdx3 / retest / {"d": "A", "M": 6, "tol": 0.5}, filter set lb20+vr100_1.2+B_heikin
#### Trigger: trig_levels_sdx3 variant retest {"d": "A", "M": 6, "tol": 0.5}; WITH (module side traded as emitted)
- trig_levels_sdx3.py is a shim to triggers_d/lv_sdx3.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['SDX3_A_F9_D_DS', 'SDX3_A_F9_S_DS']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD levels: supply/demand v2, zones on 3 bars, definitions ['A', 'B', 'E'] (see lv_sdx_base, fd_sd2)."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_sdx_base as SB
FAMILY='levels'; NAME='sdx3'; OWNER='W-GRIDD'; DATA_NEED='none (zones from own chart bars; limit/zone-bracket modes need the harness bracket mode; rej_flow needs bar delta)'
DEFAULTS=dict(variant='rej',d='A',F=0,tol=0.5)
GRID,signal_fn,state_fn=SB.make('3',['A', 'B', 'E'])
GRID_AXES=('d|n|M','F|tol')

"""lv_sdx_base.py (W-GRIDD) - SUPPLY/DEMAND v2 triggers on zones from fd_sd2.py (every definition a parameter; see that file for the definition keys and DEFS A,B,C,D,E,Aww,Abb,Ap50,Apen,Awick,Agap,Abrk).
Zone-bracket / limit contract (W-GRIDE): signal frame carries stop_pts, target_pts (distances from the entry price), limit_px (NaN = market), expiry_bars. Tick = 0.25. R = net pts / this signal's own stop distance.
Variants (params: d = zone definition, F = tests allowed 0 | 9(any), tgt = opp | r2):
  rej         market entry at the close of a reject bar (touch of proximal within tol x u from outside, close back outside); harness brackets
  rej_flow    rej + bar delta agrees; harness brackets
  rej_zone    rej with ZONE BRACKET: stop = distal beyond by 4 ticks (1 pt), target = opposing zone proximal (opp; row skipped if room < 2R) or 2R (r2)
  lim_prox    RESTING LIMIT at the proximal line, armed when a live zone of the definition is within 4 u of price (outside the zone), rests 4 bars, fills on a trade through by 1 tick; zone bracket as rej_zone
  lim_mid     same with the limit at the zone 50% line
  break       n closes beyond the distal line (zone failure) -> trade the break; harness brackets
  retest      broken through distal, retested from the other side and rejected within M bars; harness brackets
Sides: demand -> long, supply -> short. u = trailing median bar range (native) or 5 pt (plain, rej only)."""
import sys, os, numpy as np, pandas as pd
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import fd_common as FC
from th_swap import iface
U0=5.0; STOP_TICKS=4; REACH=4.0; EXPIRY=4
def nmx(tf,d,f,side,kind): return 'SDX%s_%s_F%s_%s_%s'%(tf,d,f,side,kind)
def make(tf,defs,grid_extra=None):
    def L(b,d,f,side,kind): return FC.line_at(b,nmx(tf,d,f,side,kind))
    def frame(b,lg,sh,extra=None,fired=None):
        both=lg&sh; lg=lg&~both; sh=sh&~both; idx=np.flatnonzero(lg|sh); side=np.where(lg[idx],1,-1); out=iface.out_frame(side,idx,b['t_close'])
        if extra is not None:
            for k,v in extra.items(): out[k]=np.asarray(v)[idx]
        ent=None
        if extra is not None and 'limit_px' in extra:
            lp=np.asarray(extra['limit_px'])[idx]; ent=np.where(np.isfinite(lp),lp,np.asarray(b['c'])[idx])
        fz=None
        if fired is not None: fz=np.asarray(fired)
        for k,v in FC.exit_columns(b,idx,side,entry=ent,fired=fz).items(): out[k]=v
        return out
    def _market(b,p,base,u):
        n=len(b['c']); f=str(p['F']); d=p['d']; Dpx,Spx=L(b,d,f,'D','PX'),L(b,d,f,'S','PX'); q=dict(tol=p.get('tol',0.0),conf='close')
        lg,_=FC.level_events(b,Dpx,u,'reject',q); _,sh=FC.level_events(b,Spx,u,'reject',q)
        if base=='rej_flow': lg&=b['dlt']>0; sh&=b['dlt']<0
        return lg,sh,Dpx,Spx
    def signal_fn(bars,p):
        b=iface.as_arrays(bars); var=p['variant']; nat=var.endswith('_native'); base=var.replace('_native','')
        u=FC.unit(b) if (nat or base not in('rej','rej_flow')) else np.full(len(b['c']),U0); n=len(b['c']); c=b['c']; d=p['d']; f=str(p.get('F',9))
        if base in('rej','rej_flow'):
            lg,sh,_,_=_market(b,p,base,u); return frame(b,lg,sh,fired=np.where(lg,L(b,d,f,'D','DS'),L(b,d,f,'S','DS')))
        if base=='rej_zone':
            lg,sh,Dpx,Spx=_market(b,dict(p,tol=0.5),'rej',u); Dds,Sds=L(b,d,f,'D','DS'),L(b,d,f,'S','DS'); out=[]
            stopL=c-(Dds-STOP_TICKS*0.25); stopS=(Sds+STOP_TICKS*0.25)-c
            stop=np.where(lg,stopL,stopS); tgtopp=np.where(lg,Spx-c,c-Dpx)
            tgt=tgtopp if p['tgt']=='opp' else 2*stop
            ok=np.isfinite(stop)&(stop>0)&np.isfinite(tgt)&(tgt>=2*stop-1e-9)
            return frame(b,lg&ok,sh&ok,dict(stop_pts=stop,target_pts=tgt,limit_px=np.full(n,np.nan),expiry_bars=np.ones(n,int)),fired=np.where(lg,Dds,Sds))
        if base in('lim_prox','lim_mid'):
            Dpx,Spx,Dds,Sds=L(b,d,f,'D','PX'),L(b,d,f,'S','PX'),L(b,d,f,'D','DS'),L(b,d,f,'S','DS'); pc=np.r_[np.nan,c[:-1]]
            if base=='lim_mid': Dl=(Dpx+Dds)/2; Sl=(Spx+Sds)/2
            else: Dl=Dpx; Sl=Spx
            Dl=np.round(Dl*4)/4; Sl=np.round(Sl*4)/4
            armD=np.isfinite(Dl)&(c-Dl>=0)&(c-Dl<=REACH*u); armS=np.isfinite(Sl)&(Sl-c>=0)&(Sl-c<=REACH*u)
            evD=armD&~(shift_b(armD)&(shift_f(Dl)==Dl)); evS=armS&~(shift_b(armS)&(shift_f(Sl)==Sl))
            stopL=Dl-(Dds-STOP_TICKS*0.25); stopS=(Sds+STOP_TICKS*0.25)-Sl
            lim=np.where(evD,Dl,Sl); stop=np.where(evD,stopL,stopS); tgtopp=np.where(evD,Spx-Dl,Dl*0+Sl-Dpx)
            tgt=tgtopp if p['tgt']=='opp' else 2*stop
            ok=np.isfinite(stop)&(stop>0)&np.isfinite(tgt)&(tgt>=2*stop-1e-9)
            return frame(b,evD&ok,evS&ok&~evD,dict(stop_pts=stop,target_pts=tgt,limit_px=lim,expiry_bars=np.full(n,EXPIRY,int)),fired=np.where(evD,Dds,Sds))
        if base=='break':
            Dds,Sds=L(b,d,f,'D','DS'),L(b,d,f,'S','DS'); q=dict(n=p['n'],k=0.0); _,sh=FC.level_events(b,Dds,u,'break',q); lg,_=FC.level_events(b,Sds,u,'break',q); return frame(b,lg,sh,fired=np.where(sh,Dds,Sds))
        Dds,Sds=L(b,d,'9','D','DS'),L(b,d,'9','S','DS'); q=dict(M=p['M'],tol=p['tol'],k=0.0); _,sh=FC.level_events(b,Dds,u,'retest',q); lg,_=FC.level_events(b,Sds,u,'retest',q); return frame(b,lg,sh,fired=np.where(sh,Dds,Sds))
    def state_fn(bars,p):
        s=signal_fn(bars,p); x=np.full(len(bars['c']) if isinstance(bars,dict) else len(bars),np.nan)
        if len(s): x[s.bar_idx.values]=s.side.values
        return pd.Series(x).ffill().fillna(0).values.astype(np.int8)
    g={}
    for nat in ('','_native'):
        g['rej'+nat]=[dict(d=d,F=f,tol=0.5) for d in defs for f in (0,9)]
    g['rej_flow']=[dict(d=d,F=f) for d in defs for f in (0,9)]
    for v in ('rej_zone','lim_prox','lim_mid'): g[v]=[dict(d=d,F=f,tgt=t) for d in defs for f in (0,9) for t in ('opp','r2')]
    g['break']=[dict(d=d,F=9,n=1) for d in defs]; g['retest']=[dict(d=d,M=6,tol=0.5) for d in defs]
    return g,signal_fn,state_fn
def shift_b(x): y=np.zeros_like(x); y[1:]=x[:-1]; return y
def shift_f(x): y=np.full(len(x),np.nan); y[1:]=x[:-1]; return y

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
# fd_sd2.py: the supply/demand zone builder that writes the SDX lines (verbatim, whole file)
"""fd_sd2.py (W-GRIDD) - SUPPLY/DEMAND zone builder v2: EVERY definition is a PARAMETER (order 00:06Z 11-18). The strict v1 (fd_sd.py, trig_levels_sd5/15/60) stays as one row.
Source bars: time bars 1/2/3/5/15/30/60 min aggregated from the 1-min chart bars, or any W-BAR row (rng_28, renko_28, vol_1100, ...) via th_swap.common.load_row (prices back-adjusted with the minute roll offset, bar known at t_close).
DEFINITION PARAMETERS (dict keys):
  Lmax   impulse leg length 1..5 bars (smallest leg that qualifies at bar j; leg = bars j-L+1..j)
  xatr   leg net move >= xatr x ATR14(before the base)  (0 = off)       kbase  leg net move >= kbase x base height (0 = off)
  prog   net progress / leg range >= prog (0.6..0.8)  [leg 'mostly in direction']          gapfvg  1 = require a gap/FVG inside the leg (3-bar fair-value gap)   brk  1 = require structure break (close beyond prior 8-bar extreme before the base)
  Bmax   base length 1..6 bars: consecutive bars right before the leg, each range <= base_atr x ATR      base_frac  total base height <= base_frac x leg net (0 = off)
  single 1 = single-candle base (last opposite-colour candle within 3 bars before the leg = order block)
  conv   0 body-to-wick (proximal = base body edge, distal = wick extreme), 1 wick-to-wick, 2 body-to-body      p50  1 = proximal at the zone 50% line
  tmode  test = 0 touch of proximal | 1 penetration >= 25% of zone height | 2 penetration >= 50%      dmode  dead = 0 close beyond distal | 1 wick beyond distal by `ticks` ticks     ticks
  age    life in days (also by completed-bar tests)  ; tests allowed is chosen at use time: F = 0 first touch only, 2 up to 2 tests, 9 any
CAUSAL: a zone is known at the END of its leg bar; tests / death use only COMPLETED later bars; the minute line at minute i uses the zone state at time ts[i] and the close of minute i-1.
Outputs: lines/SDX<tf>_<def>_F<0|2|9>_<D|S>_<PX|DS>.npy, quality lines/SDX<tf>_<def>_<D|S>_Q<TST|DEP|NB|ST|LOC|TYP>.npy; density table autopilot/SD_DENSITY.md (+ csv)."""
import numpy as np, numba as nb, pandas as pd, os, sys, json, time
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
FD='/mnt/l2/l2vast/_bars/feat_d/'; OUT=os.environ.get('FD_LINES_OUT',FD+'lines/'); os.makedirs(OUT,exist_ok=True)
def _asave(path,a):
    tmp=path+'.tmp.npy'; np.save(tmp,a); os.replace(tmp,path)
B=np.load(os.environ.get('FD_NQ1M',FD+'nq1m.npz')); ts=B['ts'].astype(np.int64); off=B['off'].astype(np.float64); n=len(ts); ld=B['ld']; et=B['et']
o1,h1,l1,c1=[B[k].astype(np.float64)+off for k in 'ohlc']
BASE=dict(Lmax=3,xatr=1.0,kbase=0.0,prog=0.6,gapfvg=0,brk=0,Bmax=6,base_atr=1.0,base_frac=0.0,single=0,conv=0,p50=0,tmode=0,dmode=0,ticks=2,age=3)
DEFS={'strict':dict(Lmax=1,xatr=1.5,prog=0.6,Bmax=3,base_atr=0.7),
      'A':dict(),                                                       # loose
      'B':dict(Lmax=3,xatr=1.5,prog=0.7,Bmax=4,base_atr=0.7),            # medium
      'C':dict(Lmax=2,xatr=2.0,prog=0.8,Bmax=3,base_atr=0.5),            # tight
      'D':dict(Lmax=3,xatr=0.0,kbase=3.0,prog=0.6,Bmax=4,base_atr=1.0),  # leg >= 3 x base height
      'E':dict(single=1,Lmax=3,xatr=1.0,prog=0.6),                       # order block (single opposite candle)
      'Aww':dict(conv=1),'Abb':dict(conv=2),'Ap50':dict(p50=1),'Apen':dict(tmode=2),'Awick':dict(dmode=1),'Agap':dict(gapfvg=1),'Abrk':dict(brk=1)}
for k in DEFS: DEFS[k]={**BASE,**DEFS[k]}
def sessions_of(sec):
    t=pd.to_datetime(sec,unit='s',utc=True).tz_convert('America/New_York'); m=(t.hour*60+t.minute).values; code=np.where(m>=1080,0,np.where(m>=960,5,np.where(m>=720,4,np.where(m>=570,3,np.where(m>=510,2,np.where(m>=120,1,0)))))); return code
def atr14(h,l,c):
    pc=np.r_[c[0],c[:-1]]; tr=np.maximum(h-l,np.maximum(np.abs(h-pc),np.abs(l-pc))); return pd.Series(tr).ewm(alpha=1/14,adjust=False).mean().values
@nb.njit(cache=True)
def find_zones2(ao,ah,al,ac,atr,end,Lmax,xatr,kbase,prog,gapfvg,brk,Bmax,base_atr,base_frac,single,conv,p50,tmode,dmode,ticks,agesec):
    m=len(ao); Z=np.zeros((m*2+8,16)); nz=0; last_end=np.full(2,-1)
    for j in range(12,m):
        for d in (1,-1):
            for L in range(1,Lmax+1):
                s=j-L+1
                if s<10: break
                a=atr[s-1]
                if a<=0: break
                if (ac[j]-ao[j])*d<=0: continue
                net=(ac[j]-ao[s])*d
                if net<=0: continue
                lg_hi=ah[s:j+1].max(); lg_lo=al[s:j+1].min()
                if net<prog*(lg_hi-lg_lo): continue
                if gapfvg==1:
                    ok=False
                    for q in range(s+2,j+1):
                        if d==1 and al[q]>ah[q-2]: ok=True
                        if d==-1 and ah[q]<al[q-2]: ok=True
                    if not ok: continue
                # base
                b0=-1; b1=s-1
                if single==1:
                    for q in range(s-1,max(s-4,0),-1):
                        if (ac[q]-ao[q])*d<0: b0=q; b1=q; break
                    if b0<0: continue
                else:
                    b=0
                    while b<Bmax and (s-1-b)>=1 and (ah[s-1-b]-al[s-1-b])<=base_atr*a: b+=1
                    if b==0: continue
                    b0=s-b
                bh=ah[b0:b1+1].max(); bl=al[b0:b1+1].min(); height=bh-bl
                if height<=0: continue
                okmove=False
                if xatr>0 and net>=xatr*a: okmove=True
                if kbase>0 and net>=kbase*height: okmove=True
                if xatr==0 and kbase==0: okmove=True
                if not okmove: continue
                if base_frac>0 and height>base_frac*net: continue
                if b0==last_end[0 if d==1 else 1]: continue
                bodyhi=-1e18; bodylo=1e18
                for q in range(b0,b1+1):
                    bodyhi=max(bodyhi,max(ao[q],ac[q])); bodylo=min(bodylo,min(ao[q],ac[q]))
                if d==1:
                    dist=bl if conv!=2 else bodylo; prox=bodyhi if conv==0 or conv==2 else bh
                    ext=ah[max(b0-8,0):b0].max() if b0>0 else ah[b0]; st=1 if ac[j]>ext else 0
                else:
                    dist=bh if conv!=2 else bodyhi; prox=bodylo if conv==0 or conv==2 else bl
                    ext=al[max(b0-8,0):b0].min() if b0>0 else al[b0]; st=1 if ac[j]<ext else 0
                if brk==1 and st==0: continue
                if p50==1: prox=(prox+dist)/2
                H=abs(prox-dist)
                if H<=0: continue
                lo60=al[max(b0-60,0):b0].min() if b0>0 else al[b0]; hi60=ah[max(b0-60,0):b0].max() if b0>0 else ah[b0]; loc=((prox+dist)/2-lo60)/max(hi60-lo60,1e-9)
                legin=1 if (b0>0 and ac[b0-1]>ao[b0-1]) else -1
                typ=(1 if legin==1 else 2) if d==1 else (3 if legin==1 else 4)
                death=1<<60; tt=np.full(4,1<<60); nt=0
                for k in range(j+1,m):
                    if end[k]-end[j]>agesec: break
                    if d==1:
                        if dmode==0 and ac[k]<dist: death=end[k]; break
                        if dmode==1 and al[k]<dist-ticks*0.25: death=end[k]; break
                        thr=prox if tmode==0 else (prox-(0.25 if tmode==1 else 0.5)*H)
                        if al[k]<=thr:
                            if nt<4: tt[nt]=end[k]
                            nt+=1
                    else:
                        if dmode==0 and ac[k]>dist: death=end[k]; break
                        if dmode==1 and ah[k]>dist+ticks*0.25: death=end[k]; break
                        thr=prox if tmode==0 else (prox+(0.25 if tmode==1 else 0.5)*H)
                        if ah[k]>=thr:
                            if nt<4: tt[nt]=end[k]
                            nt+=1
                Z[nz,0]=end[j]; Z[nz,1]=d; Z[nz,2]=prox; Z[nz,3]=dist; Z[nz,4]=net/a; Z[nz,5]=b1-b0+1; Z[nz,6]=st; Z[nz,7]=loc; Z[nz,8]=typ; Z[nz,9]=death
                for q in range(4): Z[nz,10+q]=tt[q]
                Z[nz,14]=nt; Z[nz,15]=b0; nz+=1; last_end[0 if d==1 else 1]=b0
                break
    return Z[:nz]
@nb.njit(cache=True)
def minute_lines2(ts,cm,Z,agesec):
    n=len(ts); nzn=len(Z); PX=np.full((3,2,n),np.nan); DS=np.full((3,2,n),np.nan); Q=np.full((6,2,n),np.nan); fl=np.array([0,2,99])
    act=np.zeros(nzn+1,np.int64); na=0; p=0
    for i in range(n):
        t=ts[i]
        while p<nzn and Z[p,0]<=t:
            act[na]=p; na+=1; p+=1
        w=0
        for q in range(na):
            z=act[q]
            if Z[z,9]>t and t-Z[z,0]<=agesec: act[w]=z; w+=1
        na=w
        if i==0: continue
        ref=cm[i-1]
        for s in range(2):
            bestd=np.full(3,1e18); bi=np.full(3,-1,np.int64)
            for q in range(na):
                z=act[q]
                if (s==0 and Z[z,1]!=1) or (s==1 and Z[z,1]!=-1): continue
                dd=(ref-Z[z,2]) if s==0 else (Z[z,2]-ref)
                if dd<0: continue
                tst=0
                for k in range(4):
                    if Z[z,10+k]<=t: tst+=1
                for cb in range(3):
                    if tst<=fl[cb] and dd<bestd[cb]: bestd[cb]=dd; bi[cb]=z
            for cb in range(3):
                z=bi[cb]
                if z>=0:
                    PX[cb,s,i]=Z[z,2]; DS[cb,s,i]=Z[z,3]
                    if cb==2:
                        tst=0
                        for k in range(4):
                            if Z[z,10+k]<=t: tst+=1
                        Q[0,s,i]=tst; Q[1,s,i]=Z[z,4]; Q[2,s,i]=Z[z,5]; Q[3,s,i]=Z[z,6]; Q[4,s,i]=Z[z,7]; Q[5,s,i]=Z[z,8]
    return PX,DS,Q
def agg_time(w):
    k=ts//(60*w); i0=np.r_[0,np.flatnonzero(np.diff(k))+1]; i1=np.r_[i0[1:],n]
    return o1[i0],np.maximum.reduceat(h1,i0),np.minimum.reduceat(l1,i0),c1[i1-1],(k[i0]+1)*60*w
def load_row_arrays(row):
    from th_swap import common as C
    b=C.load_row(row); end=(b.t_close.values//10**9).astype(np.int64); mi=np.clip(np.searchsorted(ts,end,'right')-1,0,n-1); of=off[mi]
    return b.o.values+of,b.h.values+of,b.l.values+of,b.c.values+of,end
def tf_source(tf):
    if tf.isdigit(): return agg_time(int(tf))
    return load_row_arrays({'rng28':'rng_28','renko28':'renko_28','vol1100':'vol_1100','rng14':'rng_14','vsess120':'vsess_120'}[tf])
def zones_for(tf,dn,src=None):
    ao,ah,al,ac,end=src if src is not None else tf_source(tf); atr=atr14(ah,al,ac); P=DEFS[dn]
    Z=find_zones2(ao,ah,al,ac,atr,end,P['Lmax'],P['xatr'],P['kbase'],P['prog'],P['gapfvg'],P['brk'],P['Bmax'],P['base_atr'],P['base_frac'],P['single'],P['conv'],P['p50'],P['tmode'],P['dmode'],P['ticks'],P['age']*86400)
    return Z[np.argsort(Z[:,0],kind='stable')]
SESN=['Asia','London','pre','NYAM','NYPM','close']
def density(Z,tf,dn):
    days=len(np.unique(ld))*0.69          # trading days with data (calendar days with a session ~ 5/7)
    ndays=len(np.unique(ld[(et>=570)&(et<960)])) or 1
    sc=sessions_of(Z[:,0].astype(np.int64)); ft=Z[:,10]<(1<<59); sf=sessions_of(np.where(ft,Z[:,10],0).astype(np.int64))
    r=dict(tf=tf,defn=dn,zones=len(Z),per_day=round(len(Z)/ndays,2))
    for code,nm in ((0,'Asia'),(1,'London'),(3,'NYAM'),(4,'NYPM')):
        r['zones_'+nm]=round(float((sc==code).sum())/ndays,2); r['firsttouch_'+nm]=round(float(((sf==code)&ft).sum())/ndays,2)
    r['firsttouch_day']=round(float(ft.sum())/ndays,2); return r
def main():
    which=sys.argv[1] if len(sys.argv)>1 else 'density'
    TFS=['1','2','3','5','15','30','60','rng28','renko28','vol1100']
    if which=='density':
        rows=[]
        for tf in TFS:
            try: src=tf_source(tf)
            except Exception as e: print('skip',tf,e); continue
            for dn in DEFS:
                Z=zones_for(tf,dn,src); rows.append(density(Z,tf,dn)); print(tf,dn,rows[-1]['zones'],rows[-1]['per_day'],flush=True)
        d=pd.DataFrame(rows); d.to_csv('autopilot/SD_DENSITY.csv',index=False)
        open('autopilot/SD_DENSITY.md','w').write('# SD_DENSITY: zones formed per trading day and first touches per day, by definition x entry bar (W-GRIDD, 2026-11-18, data end 2026-11-13)\n\nDefinitions: see fd_sd2.py DEFS (strict = v1 coded rule). zones_<session> = zones formed per trading day in that session; firsttouch_<session> = first touches (a completed bar reaches the proximal line) per trading day in that session. Target: ~2-6 fresh zones per session on the entry timeframe.\n\n'+d.to_markdown(index=False)+'\n')
    else:
        builds=[x.split(':') for x in sys.argv[2:]]       # tf:def
        for tf,dn in builds:
            t0=time.time(); Z=zones_for(tf,dn); P=DEFS[dn]
            PX,DS,Q=minute_lines2(ts,c1,Z,P['age']*86400)
            for fi,fk in enumerate(('0','2','9')):
                for s,sd in enumerate('DS'):
                    _asave(OUT+'SDX%s_%s_F%s_%s_PX.npy'%(tf,dn,fk,sd),(PX[fi,s]-off).astype(np.float32)); _asave(OUT+'SDX%s_%s_F%s_%s_DS.npy'%(tf,dn,fk,sd),(DS[fi,s]-off).astype(np.float32))
            for qi,qn in enumerate(['TST','DEP','NB','ST','LOC','TYP']):
                for s,sd in enumerate('DS'): _asave(OUT+'SDX%s_%s_%s_Q%s.npy'%(tf,dn,sd,qn),Q[qi,s].astype(np.float32))
            print(tf,dn,'zones',len(Z),'live F0 cover D/S',round(float(np.isfinite(PX[0,0]).mean()),3),round(float(np.isfinite(PX[0,1]).mean()),3),'%.0fs'%(time.time()-t0),flush=True)
if __name__=='__main__': main()

```
- Event `retest` on SUPPLY/DEMAND ZONE lines (lv_sdx_base.signal_fn, last branch, shown verbatim above): Dds = distal line of the live DEMAND zone, Sds = distal line of the live SUPPLY zone, both read per bar from the 1-minute line store SDX3_A_F9_{D|S}_DS (zones built by fd_sd2 on 3-minute chart bars of the continuous 1-minute series, any number of tests (F9), definition 'A' from fd_sd2.DEFS; each line value is known at the START of its minute and read for a bar at T0 = previous bar's t_close, stale limit 120 s). u = fd_common.unit(bars) = median(h - l) of the previous 100 bars of the ROW (floor 0.5, shift 1, NaN for the first ~20 bars; lv_sdx_base.signal_fn uses it for every variant except rej / rej_flow), k = 0, M = 6, tol = 0.5 x u. fd_common.level_events 'retest' (verbatim above): up = close > L, dn = close < L; ru = roll_any(edge(up), M), rd = roll_any(edge(dn), M); LONG = ru & (low <= L + tol*u) & (close > L) & (close >= open); SHORT = rd & (high >= L - tol*u) & (close < L) & (close <= open); each then edge() (first bar of a run). The module takes LONG from the SUPPLY distal line (a broken supply zone, retested from above) and SHORT from the DEMAND distal line (a broken demand zone retested from below), i.e. it trades WITH the zone break after the retest. A bar that is both is dropped, part = 1 bars never signal.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 4, 6, 18. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_heikin | SDX3_A_F9_D_DS | SDX3_A_F9_S_DS | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
536445 | 2026-11-13 09:58:49 | 28097.00 | 28109.00 | 28097.00 | 28109.00 | 115 | -29 | 0 | 28348.76 | 29.657 | 35.051 | 34.665 | 0.846 | 0.856 | 1 | 28055.50 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536446 | 2026-11-13 09:59:04 | 28103.00 | 28103.00 | 28073.00 | 28073.00 | 832 | -4 | 0 | 28347.94 | 30.110 | 35.061 | 34.667 | 0.859 | 0.869 | 1 | 28055.50 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536447 | 2026-11-13 09:59:12 | 28079.00 | 28091.00 | 28079.00 | 28091.00 | 418 | -12 | 0 | 28347.54 | 29.245 | 34.890 | 34.646 | 0.838 | 0.844 | 1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536448 | 2026-11-13 09:59:24 | 28085.00 | 28085.00 | 28067.00 | 28067.00 | 735 | -45 | 0 | 28346.79 | 28.870 | 34.781 | 34.633 | 0.830 | 0.834 | -1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S1
536449 | 2026-11-13 09:59:39 | 28073.00 | 28097.00 | 28073.00 | 28097.00 | 629 | 7 | 0 | 28346.19 | 28.951 | 34.733 | 34.627 | 0.834 | 0.836 | -1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536450 | 2026-11-13 09:59:52 | 28091.00 | 28091.00 | 28073.00 | 28073.00 | 404 | 56 | 0 | 28345.79 | 28.597 | 34.626 | 34.614 | 0.826 | 0.826 | -1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536451 | 2026-11-13 10:00:05 | 28079.00 | 28091.00 | 28079.00 | 28091.00 | 921 | -1 | 0 | 28344.91 | 27.840 | 34.460 | 34.593 | 0.808 | 0.805 | -1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536452 | 2026-11-13 10:00:32 | 28085.00 | 28085.00 | 28043.00 | 28043.00 | 2458 | -108 | 0 | 28342.34 | 29.280 | 34.595 | 34.610 | 0.846 | 0.846 | -1 | 28055.50 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S1
536453 | 2026-11-13 10:00:46 | 28049.00 | 28061.00 | 28049.00 | 28061.00 | 710 | -20 | 0 | 28341.60 | 28.474 | 34.429 | 34.589 | 0.827 | 0.823 | -1 | 28055.50 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536454 | 2026-11-13 10:00:56 | 28055.00 | 28055.00 | 28043.00 | 28043.00 | 579 | 79 | 0 | 28340.98 | 27.726 | 34.265 | 34.568 | 0.809 | 0.802 | -1 | 28055.50 | 28470.50 | SDX3_A_F9_D_DS | 0 | 1 | -1 | -1 | L0S0
536455 | 2026-11-13 10:01:16 | 28049.00 | 28091.00 | 28049.00 | 28091.00 | 1356 | 16 | 0 | 28339.69 | 29.174 | 34.402 | 34.585 | 0.848 | 0.844 | -1 | 28055.50 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536456 | 2026-11-13 10:01:37 | 28085.00 | 28085.00 | 28055.00 | 28055.00 | 1180 | -14 | 0 | 28338.52 | 29.662 | 34.418 | 34.587 | 0.862 | 0.858 | -1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536457 | 2026-11-13 10:01:57 | 28061.00 | 28073.00 | 28061.00 | 28073.00 | 870 | 54 | 0 | 28337.68 | 28.829 | 34.254 | 34.566 | 0.842 | 0.834 | 1 | 28032.00 | 28470.50 | . | 0 | 0 | 0 | 0 | L0S0
536458 | 2026-11-13 10:03:36 | 28067.00 | 28067.00 | 27965.00 | 27965.00 | 6913 | -367 | 0 | 28329.50 | 34.484 | 34.992 | 34.658 | 0.985 | 0.995 | 1 | 28032.00 | 28470.50 | SDX3_A_F9_D_DS | 0 | 1 | -1 | -1 | L0S0
536459 | 2026-11-13 10:03:45 | 27971.00 | 27983.00 | 27971.00 | 27983.00 | 313 | -29 | 0 | 28329.12 | 33.307 | 34.822 | 34.637 | 0.956 | 0.962 | 1 | 27968.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536460 | 2026-11-13 10:04:03 | 27977.00 | 27977.00 | 27959.00 | 27959.00 | 1020 | -36 | 0 | 28327.82 | 32.642 | 34.713 | 34.624 | 0.940 | 0.943 | -1 | 27968.25 | 28119.75 | SDX3_A_F9_D_DS | 0 | 1 | -1 | -1 | L0S1
536461 | 2026-11-13 10:04:19 | 27965.00 | 27983.00 | 27965.00 | 27983.00 | 1067 | 97 | 0 | 28326.53 | 32.025 | 34.606 | 34.610 | 0.925 | 0.925 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536462 | 2026-11-13 10:04:36 | 27977.00 | 27977.00 | 27965.00 | 27965.00 | 758 | 56 | 0 | 28325.59 | 31.023 | 34.440 | 34.590 | 0.901 | 0.897 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536463 | 2026-11-13 10:04:50 | 27971.00 | 27989.00 | 27971.00 | 27989.00 | 698 | 62 | 0 | 28324.76 | 30.521 | 34.336 | 34.576 | 0.889 | 0.883 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536464 | 2026-11-13 10:05:02 | 27983.00 | 27983.00 | 27965.00 | 27965.00 | 511 | -39 | 0 | 28324.14 | 30.055 | 34.232 | 34.563 | 0.878 | 0.870 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536465 | 2026-11-13 10:06:24 | 27971.00 | 28037.00 | 27971.00 | 28037.00 | 5754 | 404 | 0 | 28318.13 | 33.051 | 34.610 | 34.610 | 0.955 | 0.955 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536466 | 2026-11-13 10:06:41 | 28031.00 | 28031.00 | 27995.00 | 27995.00 | 1298 | 52 | 0 | 28316.78 | 33.691 | 34.684 | 34.619 | 0.971 | 0.973 | -1 | 27993.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536467 | 2026-11-13 10:07:24 | 28001.00 | 28031.00 | 28001.00 | 28031.00 | 3011 | 277 | 0 | 28313.81 | 33.856 | 34.697 | 34.621 | 0.976 | 0.978 | 1 | 27993.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536468 | 2026-11-13 10:08:15 | 28025.00 | 28025.00 | 27971.00 | 27971.00 | 2411 | -89 | 0 | 28311.23 | 35.723 | 34.950 | 34.653 | 1.022 | 1.031 | 1 | 27993.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536469 | 2026-11-13 10:08:28 | 27977.00 | 27989.00 | 27977.00 | 27989.00 | 522 | 4 | 0 | 28310.67 | 34.457 | 34.781 | 34.632 | 0.991 | 0.995 | 1 | 27961.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536470 | 2026-11-13 10:08:42 | 27983.00 | 27983.00 | 27965.00 | 27965.00 | 645 | 7 | 0 | 28309.95 | 33.710 | 34.673 | 34.618 | 0.972 | 0.974 | -1 | 27961.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536471 | 2026-11-13 10:08:52 | 27971.00 | 27989.00 | 27971.00 | 27989.00 | 343 | 17 | 0 | 28309.58 | 33.017 | 34.566 | 34.605 | 0.955 | 0.954 | -1 | 27961.25 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536472 | 2026-11-13 10:09:06 | 27983.00 | 27983.00 | 27953.00 | 27953.00 | 905 | -175 | 0 | 28308.55 | 33.230 | 34.581 | 34.607 | 0.961 | 0.960 | -1 | 27961.25 | 28119.75 | SDX3_A_F9_D_DS | 0 | 1 | -1 | -1 | L0S1
536473 | 2026-11-13 10:09:11 | 27959.00 | 27971.00 | 27959.00 | 27971.00 | 218 | -6 | 0 | 28308.31 | 32.142 | 34.415 | 34.586 | 0.934 | 0.929 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536474 | 2026-11-13 10:09:21 | 27965.00 | 27965.00 | 27953.00 | 27953.00 | 447 | 19 | 0 | 28307.79 | 31.132 | 34.251 | 34.565 | 0.909 | 0.901 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536475 | 2026-11-13 10:09:31 | 27959.00 | 27971.00 | 27959.00 | 27971.00 | 346 | 28 | 0 | 28307.41 | 30.194 | 34.088 | 34.545 | 0.886 | 0.874 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536476 | 2026-11-13 10:09:34 | 27965.00 | 27965.00 | 27947.00 | 27947.00 | 233 | -57 | 0 | 28307.14 | 29.751 | 33.987 | 34.532 | 0.875 | 0.862 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536477 | 2026-11-13 10:10:04 | 27953.00 | 27965.00 | 27953.00 | 27965.00 | 1368 | -58 | 0 | 28305.60 | 28.912 | 33.827 | 34.511 | 0.855 | 0.838 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536478 | 2026-11-13 10:10:20 | 27959.00 | 27959.00 | 27911.00 | 27911.00 | 1605 | -105 | 0 | 28303.64 | 30.704 | 34.029 | 34.535 | 0.902 | 0.889 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536479 | 2026-11-13 10:10:28 | 27917.00 | 27935.00 | 27917.00 | 27935.00 | 410 | -40 | 0 | 28303.14 | 30.225 | 33.929 | 34.522 | 0.891 | 0.876 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536480 | 2026-11-13 10:11:44 | 27929.00 | 27929.00 | 27863.00 | 27863.00 | 5434 | 52 | 0 | 28295.94 | 33.209 | 34.309 | 34.569 | 0.968 | 0.961 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536481 | 2026-11-13 10:11:48 | 27869.00 | 27881.00 | 27869.00 | 27881.00 | 231 | -27 | 0 | 28295.63 | 32.123 | 34.146 | 34.548 | 0.941 | 0.930 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536482 | 2026-11-13 10:12:20 | 27875.00 | 27875.00 | 27839.00 | 27839.00 | 2721 | 221 | 0 | 28291.83 | 32.828 | 34.225 | 34.558 | 0.959 | 0.950 | -1 | 27850.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536483 | 2026-11-13 10:12:42 | 27845.00 | 27887.00 | 27845.00 | 27887.00 | 1521 | 121 | 0 | 28289.84 | 33.912 | 34.363 | 34.574 | 0.987 | 0.981 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536484 | 2026-11-13 10:13:26 | 27881.00 | 27881.00 | 27833.00 | 27833.00 | 2280 | -38 | 0 | 28286.72 | 35.347 | 34.559 | 34.599 | 1.023 | 1.022 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536485 | 2026-11-13 10:13:35 | 27839.00 | 27863.00 | 27839.00 | 27863.00 | 499 | -5 | 0 | 28286.05 | 34.965 | 34.513 | 34.593 | 1.013 | 1.011 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536486 | 2026-11-13 10:13:55 | 27857.00 | 27857.00 | 27827.00 | 27827.00 | 998 | -22 | 0 | 28284.66 | 35.039 | 34.528 | 34.595 | 1.015 | 1.013 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536487 | 2026-11-13 10:14:13 | 27833.00 | 27857.00 | 27833.00 | 27857.00 | 970 | 94 | 0 | 28283.36 | 34.679 | 34.483 | 34.589 | 1.006 | 1.003 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536488 | 2026-11-13 10:15:04 | 27851.00 | 27851.00 | 27785.00 | 27785.00 | 3366 | -212 | 0 | 28278.47 | 37.345 | 34.858 | 34.636 | 1.071 | 1.078 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536489 | 2026-11-13 10:16:00 | 27791.00 | 27875.00 | 27791.00 | 27875.00 | 4278 | 258 | 0 | 28272.92 | 41.106 | 35.410 | 34.705 | 1.161 | 1.184 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536490 | 2026-11-13 10:16:11 | 27869.00 | 27869.00 | 27857.00 | 27857.00 | 617 | 61 | 0 | 28272.15 | 39.455 | 35.236 | 34.684 | 1.120 | 1.138 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536491 | 2026-11-13 10:16:15 | 27863.00 | 27875.00 | 27863.00 | 27875.00 | 310 | -18 | 0 | 28271.78 | 37.923 | 35.063 | 34.663 | 1.082 | 1.094 | 1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536492 | 2026-11-13 10:16:20 | 27869.00 | 27869.00 | 27857.00 | 27857.00 | 304 | 26 | 0 | 28271.40 | 36.500 | 34.893 | 34.642 | 1.046 | 1.054 | 1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536493 | 2026-11-13 10:16:31 | 27863.00 | 27887.00 | 27863.00 | 27887.00 | 817 | 29 | 0 | 28270.45 | 36.035 | 34.844 | 34.636 | 1.034 | 1.040 | 1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536494 | 2026-11-13 10:16:53 | 27881.00 | 27881.00 | 27851.00 | 27851.00 | 1168 | 24 | 0 | 28269.02 | 36.033 | 34.855 | 34.638 | 1.034 | 1.040 | 1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536495 | 2026-11-13 10:16:57 | 27857.00 | 27869.00 | 27857.00 | 27869.00 | 178 | -8 | 0 | 28268.81 | 34.745 | 34.687 | 34.617 | 1.002 | 1.004 | 1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536496 | 2026-11-13 10:17:26 | 27863.00 | 27863.00 | 27827.00 | 27827.00 | 1786 | -62 | 0 | 28266.53 | 35.263 | 34.760 | 34.627 | 1.014 | 1.018 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536497 | 2026-11-13 10:17:51 | 27833.00 | 27857.00 | 27833.00 | 27857.00 | 1425 | 117 | 0 | 28264.77 | 34.887 | 34.712 | 34.621 | 1.005 | 1.008 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536498 | 2026-11-13 10:18:12 | 27851.00 | 27851.00 | 27803.00 | 27803.00 | 1467 | -15 | 0 | 28262.85 | 36.252 | 34.905 | 34.645 | 1.039 | 1.046 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536499 | 2026-11-13 10:18:27 | 27809.00 | 27821.00 | 27809.00 | 27821.00 | 636 | -2 | 0 | 28262.02 | 34.949 | 34.736 | 34.624 | 1.006 | 1.009 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536500 | 2026-11-13 10:19:00 | 27815.00 | 27815.00 | 27797.00 | 27797.00 | 1199 | -13 | 0 | 28260.41 | 34.167 | 34.629 | 34.611 | 0.987 | 0.987 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536501 | 2026-11-13 10:19:36 | 27803.00 | 27833.00 | 27803.00 | 27833.00 | 1637 | 95 | 0 | 28258.33 | 34.298 | 34.642 | 34.613 | 0.990 | 0.991 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536502 | 2026-11-13 10:20:37 | 27827.00 | 27827.00 | 27755.00 | 27755.00 | 4185 | -247 | 0 | 28252.56 | 37.419 | 35.076 | 34.667 | 1.067 | 1.079 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S1
536503 | 2026-11-13 10:21:05 | 27761.00 | 27791.00 | 27761.00 | 27791.00 | 1259 | -17 | 0 | 28250.86 | 37.318 | 35.085 | 34.669 | 1.064 | 1.076 | -1 | 27775.75 | 28119.75 | . | 0 | 0 | 0 | 0 | L0S0
536504 | 2026-11-13 10:22:03 | 27785.00 | 27785.00 | 27731.00 | 27731.00 | 2678 | -148 | 0 | 28247.04 | 38.938 | 35.334 | 34.700 | 1.102 | 1.122 | -1 | 27775.75 | 28119.75 | SDX3_A_F9_D_DS | 0 | 1 | -1 | -1 | L0S1
```


## SPEC (NMU21; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pnf_7`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T0_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 3 eligible NY AM signals listed (the date has 7 base signals in all sessions; the other 4 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | break20 (value) | vr100<=1.2 (value) | B_heikin (value) | ALL | TAKEN
2026-11-06 09:37:58 | 533180 | E | +1 | +1 | PASS  | PASS vr0.991 | PASS state+1 | PASS | TAKEN
2026-11-06 09:39:27 | 533192 | E | +1 | +1 | BLOCK  | PASS vr0.933 | PASS state+1 | BLOCK | -
2026-11-06 09:39:58 | 533194 | E | +1 | +1 | PASS  | PASS vr0.924 | PASS state+1 | PASS | -
```
##### trading date 20261109: 2 eligible NY AM signals listed (the date has 10 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | break20 (value) | vr100<=1.2 (value) | B_heikin (value) | ALL | TAKEN
2026-11-09 09:32:26 | 534343 | E | +1 | +1 | PASS  | PASS vr1.028 | PASS state+1 | PASS | TAKEN
2026-11-09 09:34:10 | 534347 | E | +1 | +1 | PASS  | PASS vr1.094 | PASS state+1 | PASS | -
```
##### trading date 20261110: 7 eligible NY AM signals listed (the date has 24 base signals in all sessions; the other 17 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | break20 (value) | vr100<=1.2 (value) | B_heikin (value) | ALL | TAKEN
2026-11-10 09:57:33 | 534961 | E | +1 | +1 | PASS  | PASS vr1.054 | PASS state+1 | PASS | TAKEN
2026-11-10 09:59:40 | 534963 | E | +1 | +1 | PASS  | PASS vr1.068 | PASS state+1 | PASS | -
2026-11-10 10:00:20 | 534965 | E | +1 | +1 | PASS  | PASS vr1.039 | PASS state+1 | PASS | -
2026-11-10 10:01:13 | 534967 | E | +1 | +1 | PASS  | PASS vr1.055 | PASS state+1 | PASS | -
2026-11-10 10:02:01 | 534969 | E | +1 | +1 | PASS  | PASS vr1.018 | PASS state+1 | PASS | TAKEN
2026-11-10 10:05:46 | 534981 | E | +1 | +1 | BLOCK  | PASS vr0.934 | PASS state+1 | BLOCK | -
2026-11-10 10:08:12 | 534985 | E | +1 | +1 | BLOCK  | PASS vr0.970 | BLOCK state-1 | BLOCK | -
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NMU21 = NG233; EX-PACKS 2026-12-02; tape list = EX-LON2's u1_series.pkl, tape, in-sample)
- 20261106: AGREE. Tape entries [('09:37:59', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('09:37:58', 1)].
- 20261109: AGREE. Tape entries [('09:32:27', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('09:32:26', 1)].
- 20261110: AGREE. Tape entries [('09:57:34', 1), ('10:02:02', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('09:57:33', 1), ('10:02:01', 1)].
Overall: every TAKEN entry reproduces the tape list (entry within 3 s after bar close + 1 s).
