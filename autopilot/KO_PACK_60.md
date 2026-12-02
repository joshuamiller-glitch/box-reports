# KO_PACK_60: LNB04 = LT161 (London, dlt_150, levels_fib5_reject_native_13953, filters vr1000_1.3+B_hma_turn, bracket e_t60_s120_T0_cd5) - London non-L2 candidate (EX-PACKS, 2026-12-02; research only)

**Tape (EX-LON2 gate sheet, tape 1 lot, $4.84, session 1, in-sample) and the exact numbers (line above) are both in-sample.** Gate sheet base P0..P4 +23,358 / +16,504 / +13,263 / +14,079 / +12,664; this page's own run on the locally rebuilt rows (2026-08..11 only, so only P0 is partial): see signal tables. Gate: status FAIL, tierA True, tierAB True, tierFULL1 True; trigger perturbations failed 0 of 0, bracket 1 of 3, bar 0 of 2. Correlations: London +0.017, MF1 +0.007, MF2 -0.042, MF3 +0.054; max |corr| with a live book 0.054. NO L2 input in this cell.
**EXACT ENGINE (LNB04 = TL3_HF_LNB04, 1 lot, book MF1, fee in, 42 months, in-sample; EX-LON2 London_ABCD_exact.csv):** P0..P4 +7,406 / +14,228 / +6,654 / +13,096 / +3,020; Aug-Oct 2023 +6,003, Jan-Mar 2025 +3,069; max DD 13,828; worst week 4,604; 42 months +52,047; 667 trades; long share 0.52; all five periods positive True.
**BOUNDARY-SENSITIVE:** the row is built by the exact-split delta rule; code the builder below bar for bar; the aggressor side must be the bid/ask classification on NT8 (99.96% agreement with the exchange flag on contracts, small bar-phase differences).

## Definitions
Cell: row `dlt_150`, base `LAD_levels_fib5_reject_native_13953_both_WITH`, filter set `vr1000_1.3+B_hma_turn`, bracket `e_t60_s120_T0_cd5`. Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET.

## Bar row: dlt_150 EXACT-SPLIT delta bars (mode 1 of k_split): bar closes when |cumulative signed volume| = 150 x s_vol(td) contracts, N_eff = ceil(threshold); crossing print split; rule and code:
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

### Threshold actually in the tape / exact rows (CORRECTED 2026-12-02 after EX-LON2 tape check)
The exact and tape rows use s_vol = trailing median of the prior up to 20 daily volumes (at least 5) / r0 (median of the first 60 days) from the stored larger-UTC-piece stats table (EX-LON2: /_scalefix/fix2stats/stats_day.parquet, the NT8 and judging rule), NOT the EX_SCALEFIX_stats_day_fixed.csv piece rule used by this page's first version. Measured on EX-LON2's exact bar rows (data_london/dlt_150, full bars of the London session, |dlt| of every full bar): 
| trading date | N_eff (|dlt| of every full bar) | bars |
|---|---|---|
| 20261030 | 157 | 27 |
| 20261106 | 163 | 33 |
| 20261109 | 165 | 35 |
| 20261110 | 167 | 29 |
(Arithmetic on the copied data_london/stats_day_fix2.parquet gives 157 / 167 / 175 / 181, which only agrees on 10-30: use the measured N_eff above; the exact stats table behind it carries the stored hole days 2026-11-02..05, so it is lower.) Measured, no in-sample / held-out label.


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=1, regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row dlt_150, 332230 bars, row first bar 2023-04-02 18:00:26 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_fib5_reject_native_13953_both_WITH; filter set vr1000_1.3+B_hma_turn; mask 526336)
- last PASS signal bar of this run = 332006 (2026-11-13 05:18:01 ET); base signals in eligible Asia bars 7077, pass 2299 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNB04: row dlt_150, trigger trig_levels_fib5 / reject_native / {"tol": 0.0, "conf": "close"}, filter set vr1000_1.3+B_hma_turn
#### Trigger: trig_levels_fib5 variant reject_native {"tol": 0.0, "conf": "close"}; WITH (module side traded as emitted)
- trig_levels_fib5.py is a shim to triggers_d/lv_fib5.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['FIB5_R236', 'FIB5_R382', 'FIB5_R500', 'FIB5_R618', 'FIB5_R650', 'FIB5_R786', 'FIB5_E1272', 'FIB5_E1618', 'FIB5_E2000']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD levels: Fibonacci of the last confirmed 5-minute swing leg (see lv_fibleg)."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_fibleg as F
FAMILY='levels'; NAME='fib5'; OWNER='W-GRIDD'; DATA_NEED='none (swing legs from own chart bars, fractal pivots confirmed after 2 bars)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID,signal_fn,state_fn=F.build('5'); GRID_AXES=('n|M|tol','k|conf')

"""W-GRIDD levels: FIBONACCI of the last confirmed swing leg (zigzag of fractal pivots, size s in 5/15/60 minutes). Lines FIB<s>_R236..R786 (+R650 golden pocket 61.8-65) and extensions E1272 E1618 E2000 (see fd_levels2.py for the confirmation rule).
Variants: break / reject / retest / false_break as lv_base (reject = touch-and-reject FADE at a fib level, break = break-and-hold FOLLOW) plus
  pullback  = pullback-to-fib IN THE TREND DIRECTION: leg up -> long when a retracement level (R382 R500 R618 R650 R786) is touched from above and the bar closes back above it; leg down -> short mirrored (params tol, conf)."""
import sys, os, numpy as np
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import lv_base as LB, fd_common as FC
from th_swap import iface
import pandas as pd
RET=['R382','R500','R618','R650','R786']; ALL=['R236','R382','R500','R618','R650','R786','E1272','E1618','E2000']
def build(tag):
    base_sig,base_state=LB.make(['FIB%s_%s'%(tag,x) for x in ALL],leg_lines=('FIB%s_R236'%tag,'FIB%s_R500'%tag,0.264))
    grid=LB.make_grid()
    for nat in ('','_native'): grid['pullback'+nat]=[dict(tol=t,conf=c) for t in (0.0,0.5,1.0) for c in ('close','body')]
    def _pb(bars,p):
        b=iface.as_arrays(bars); nat=p['variant'].endswith('_native'); u=FC.unit(b) if nat else np.full(len(b['c']),LB.U0); n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool)
        d=FC.line_at(b,'FIB%s_DIR'%tag); FR=np.full(n,np.nan)
        for x in RET:
            L=FC.line_at(b,'FIB%s_%s'%(tag,x)); lg,sh=FC.level_events(b,L,u,'reject',dict(tol=p['tol'],conf=p['conf'])); m=((lg&(d>0))|(sh&(d<0)))&np.isnan(FR); FR[m]=L[m]; LG|=lg&(d>0); SH|=sh&(d<0)
        b['_fired']=FR; b['_leg']=np.abs(FC.line_at(b,'FIB%s_R236'%tag)-FC.line_at(b,'FIB%s_R500'%tag))/0.264
        return b,LG,SH
    def signal_fn(bars,p):
        if p['variant'].startswith('pullback'): b,LG,SH=_pb(bars,p); return FC.events_to_frame(b,LG,SH,fired=b['_fired'],leg=b['_leg'])
        return base_sig(bars,p)
    def state_fn(bars,p):
        if p['variant'].startswith('pullback'):
            b,LG,SH=_pb(bars,p); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); return pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values.astype(np.int8)
        return base_state(bars,p)
    return grid,signal_fn,state_fn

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
# fd_levels2.py: the FIB line builder (verbatim)
LN={}                                   # name -> adj-domain array
def put(name,arr): LN[name]=np.asarray(arr,np.float64)
def rawline(name): return np.load(SRCL+name+'.npy').astype(np.float64)+off      # stored raw -> adj
def to_min(avail,vals,age=None):
    j=np.searchsorted(avail,ts,'right')-1; out=np.full(n,np.nan); m=j>=0; out[m]=vals[j[m]]
    if age is not None: out[m&((ts-avail[np.clip(j,0,None)])>age)]=np.nan
    return out
def agg(w):
    k=ts//(60*w); i0=np.r_[0,np.flatnonzero(np.diff(k))+1]; i1=np.r_[i0[1:],n]
    return o[i0],np.maximum.reduceat(h,i0),np.minimum.reduceat(l,i0),c[i1-1],(k[i0]+1)*60*w
def atr14(ah,al,ac):
    pc=np.r_[ac[0],ac[:-1]]; tr=np.maximum(ah-al,np.maximum(np.abs(ah-pc),np.abs(al-pc))); return pd.Series(tr).ewm(alpha=1/14,adjust=False).mean().values
def pivots(ah,al,k):
    m=len(ah); from numpy.lib.stride_tricks import sliding_window_view as sw
    ph=np.zeros(m,bool); pl=np.zeros(m,bool)
    if m>2*k+1:
        wh=sw(ah,2*k+1); wl=sw(al,2*k+1); ch=ah[k:m-k]; cl=al[k:m-k]
        ph[k:m-k]=(ch>=wh.max(1))&((wh==ch[:,None]).sum(1)==1); pl[k:m-k]=(cl<=wl.min(1))&((wl==cl[:,None]).sum(1)==1)
    return np.flatnonzero(ph),np.flatnonzero(pl)
@nb.njit(cache=True)
def first_break(ac,start,price,up,maxlen):
    m=len(ac)
    for k in range(start,min(m,start+maxlen)):
        if up==1 and ac[k]>price: return k
        if up==0 and ac[k]<price: return k
    return -1
FIBR=[('R236',.236),('R382',.382),('R500',.5),('R618',.618),('R650',.65),('R786',.786)]; FIBE=[('E1272',1.272),('E1618',1.618),('E2000',2.0)]
SIZES=[(5,'5',3*288*5),(15,'15',10*96*15),(60,'60',30*24*60)]
for w,tag,agemin in SIZES:
    ao,ah,al,ac,end=agg(w); atr=atr14(ah,al,ac); k=2
    ih,il=pivots(ah,al,k); age=agemin*60
    ev=sorted([(end[min(j+k,len(end)-1)],j,1,ah[j]) for j in ih]+[(end[min(j+k,len(end)-1)],j,-1,al[j]) for j in il])
    av=np.array([e[0] for e in ev],np.int64)
    # --- zigzag state at each event
    seq=[]; st=[]
    for a_,j,t,p in ev:
        if not seq or seq[-1][0]!=t: seq.append((t,p,j,a_))
        elif (t==1 and p>=seq[-1][1]) or (t==-1 and p<=seq[-1][1]): seq[-1]=(t,p,j,a_)
        if len(seq)>=3: st.append((a_,seq[-3][1],seq[-2][1],seq[-1][1],seq[-1][0]))
        elif len(seq)==2: st.append((a_,np.nan,seq[-2][1],seq[-1][1],seq[-1][0]))
        else: st.append((a_,np.nan,np.nan,np.nan,0))
    S=np.array(st,float); sav=S[:,0].astype(np.int64); Ap,Bp,Cp,Ct=S[:,1],S[:,2],S[:,3],S[:,4]
    # leg = B -> C (start B, end C)
    dirn=np.sign(Cp-Bp); rng=Cp-Bp
    for nm_,r in FIBR: put('FIB%s_%s'%(tag,nm_),to_min(sav,Cp-r*rng,age))
    for nm_,e in FIBE: put('FIB%s_%s'%(tag,nm_),to_min(sav,Bp+e*rng,age))
    put('FIB%s_DIR'%tag,to_min(sav,dirn,age))
```
- Event `reject` (tol 0.0, conf close, u = median(h-l) previous 100 bars (bar-native), touch tolerance tol*u): SHORT when previous close < L, high >= L - tol*u, close < L (and close < open if conf = body); LONG when previous close > L, low <= L + tol*u, close > L (and close > open if body); edge; fade of the level.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:26 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (1,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 1 (London, 02:00-08:30 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
- Flat at the session end (London: 08:30 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 11, 19. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_hma_turn | FIB5_R236 | FIB5_R382 | FIB5_R500 | FIB5_R618 | FIB5_R650 | FIB5_R786 | FIB5_E1272 | FIB5_E1618 | FIB5_E2000 | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
331947 | 2026-11-12 16:11:50 | 28413.50 | 28456.00 | 28375.75 | 28432.75 | 5680 | 166 | 0 | 28338.63 | 33.488 | 36.546 | 37.207 | 0.916 | 0.900 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
331948 | 2026-11-12 16:16:20 | 28433.00 | 28447.50 | 28414.25 | 28414.25 | 1538 | -166 | 0 | 28338.82 | 33.471 | 36.513 | 37.202 | 0.917 | 0.900 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
331949 | 2026-11-12 16:34:58 | 28414.00 | 28447.50 | 28384.00 | 28445.00 | 3188 | 166 | 0 | 28339.21 | 35.616 | 36.783 | 37.235 | 0.968 | 0.957 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
331950 | 2026-11-12 16:42:29 | 28445.00 | 28450.50 | 28414.50 | 28414.50 | 864 | -166 | 0 | 28339.32 | 35.644 | 36.775 | 37.233 | 0.969 | 0.957 | 1 | 28419.66 | 28397.17 | 28379.00 | 28360.83 | 28355.90 | 28334.96 | 28497.89 | 28551.17 | 28610.00 | . | 0 | 0 | 0 | 0 | L1S0
331951 | 2026-11-12 16:59:59 | 28414.50 | 28423.50 | 28395.75 | 28401.50 | 2262 | -6 | 1 | 28339.53 | 35.080 | 36.684 | 37.221 | 0.956 | 0.942 | 1 | 28400.99 | 28411.50 | 28420.00 | 28428.50 | 28430.80 | 28440.59 | 28364.42 | 28339.50 | 28312.00 | FIB5_R236 | 1 | 1 | 0 | 0 | L1S0
331952 | 2026-11-12 18:05:49 | 28399.25 | 28454.00 | 28393.50 | 28454.00 | 1074 | 168 | 0 | 28433.83 | 36.896 | 36.923 | 37.250 | 0.999 | 0.990 | 1 | 28434.81 | 28425.10 | 28417.25 | 28409.40 | 28407.28 | 28398.23 | 28468.59 | 28491.60 | 28517.00 | FIB5_R786 | 1 | 0 | 1 | 1 | L1S0
331953 | 2026-11-12 18:30:07 | 28454.50 | 28500.00 | 28454.00 | 28500.00 | 3220 | 168 | 0 | 28471.95 | 37.546 | 37.013 | 37.261 | 1.014 | 1.008 | 1 | 28434.81 | 28425.10 | 28417.25 | 28409.40 | 28407.28 | 28398.23 | 28468.59 | 28491.60 | 28517.00 | . | 0 | 0 | 0 | 0 | L1S0
331954 | 2026-11-12 18:34:00 | 28500.00 | 28513.00 | 28493.75 | 28513.00 | 966 | 168 | 0 | 28478.31 | 36.239 | 36.836 | 37.239 | 0.984 | 0.973 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331955 | 2026-11-12 18:37:08 | 28513.00 | 28538.00 | 28509.50 | 28538.00 | 886 | 168 | 0 | 28485.55 | 35.686 | 36.752 | 37.228 | 0.971 | 0.959 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331956 | 2026-11-12 18:42:11 | 28538.25 | 28576.00 | 28534.00 | 28576.00 | 1810 | 168 | 0 | 28502.94 | 36.137 | 36.805 | 37.234 | 0.982 | 0.971 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331957 | 2026-11-12 18:42:13 | 28576.25 | 28600.00 | 28576.25 | 28600.00 | 296 | 168 | 0 | 28506.14 | 35.270 | 36.677 | 37.217 | 0.962 | 0.948 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331958 | 2026-11-12 18:43:27 | 28600.00 | 28607.75 | 28575.75 | 28576.50 | 982 | -168 | 0 | 28514.70 | 35.037 | 36.630 | 37.211 | 0.957 | 0.942 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331959 | 2026-11-12 18:43:51 | 28576.50 | 28576.50 | 28554.50 | 28554.50 | 322 | -168 | 0 | 28516.29 | 34.106 | 36.484 | 37.192 | 0.935 | 0.917 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331960 | 2026-11-12 18:45:22 | 28554.25 | 28573.00 | 28551.75 | 28568.00 | 574 | 168 | 0 | 28519.01 | 33.187 | 36.331 | 37.172 | 0.913 | 0.893 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
331961 | 2026-11-12 18:46:44 | 28567.25 | 28571.75 | 28543.00 | 28543.00 | 390 | -168 | 0 | 28520.25 | 32.870 | 36.256 | 37.161 | 0.907 | 0.885 | -1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L0S1
331962 | 2026-11-12 18:50:10 | 28542.75 | 28550.00 | 28515.75 | 28515.75 | 930 | -168 | 0 | 28520.81 | 32.969 | 36.236 | 37.158 | 0.910 | 0.887 | -1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | FIB5_E1618 | 0 | 1 | -1 | -1 | L0S1
331963 | 2026-11-12 18:53:35 | 28515.75 | 28528.25 | 28512.50 | 28525.00 | 662 | 168 | 0 | 28520.87 | 31.739 | 36.031 | 37.131 | 0.881 | 0.855 | -1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | FIB5_E1272 | 1 | 0 | 1 | 1 | L0S1
331964 | 2026-11-12 19:00:33 | 28525.00 | 28565.00 | 28522.75 | 28564.50 | 1518 | 168 | 0 | 28524.20 | 32.490 | 36.093 | 37.137 | 0.900 | 0.875 | -1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L0S1
331965 | 2026-11-12 19:08:04 | 28564.50 | 28588.50 | 28551.75 | 28554.75 | 2108 | -168 | 0 | 28529.67 | 32.794 | 36.099 | 37.137 | 0.908 | 0.883 | -1 | 28557.19 | 28525.91 | 28500.62 | 28475.34 | 28468.49 | 28439.35 | 28666.03 | 28740.16 | 28822.00 | . | 0 | 0 | 0 | 0 | L0S1
331966 | 2026-11-12 19:25:33 | 28556.00 | 28593.00 | 28528.75 | 28529.25 | 2766 | -168 | 0 | 28532.76 | 35.041 | 36.381 | 37.171 | 0.963 | 0.943 | -1 | 28534.98 | 28548.88 | 28560.12 | 28571.37 | 28574.41 | 28587.37 | 28486.59 | 28453.63 | 28417.25 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
331967 | 2026-11-12 19:35:49 | 28529.25 | 28530.50 | 28489.75 | 28491.00 | 1918 | -168 | 0 | 28530.03 | 35.449 | 36.425 | 37.175 | 0.973 | 0.954 | -1 | 28534.98 | 28548.88 | 28560.12 | 28571.37 | 28574.41 | 28587.37 | 28486.59 | 28453.63 | 28417.25 | . | 0 | 0 | 0 | 0 | L0S1
331968 | 2026-11-12 20:11:32 | 28491.00 | 28507.00 | 28446.25 | 28505.25 | 6138 | 168 | 0 | 28519.89 | 37.256 | 36.668 | 37.205 | 1.016 | 1.001 | -1 | 28574.00 | 28562.25 | 28552.75 | 28543.25 | 28540.68 | 28529.73 | 28614.90 | 28642.75 | 28673.50 | . | 0 | 0 | 0 | 0 | L0S1
331969 | 2026-11-12 20:20:23 | 28505.25 | 28550.75 | 28469.75 | 28550.75 | 2092 | 168 | 0 | 28520.18 | 40.381 | 37.111 | 37.259 | 1.088 | 1.084 | -1 | 28491.77 | 28484.36 | 28478.38 | 28472.39 | 28470.76 | 28463.86 | 28517.55 | 28535.11 | 28554.50 | FIB5_R236 | 1 | 0 | 1 | 1 | L0S1
331970 | 2026-11-12 21:01:34 | 28551.00 | 28579.00 | 28529.25 | 28578.75 | 5726 | 168 | 0 | 28527.20 | 41.050 | 37.238 | 37.275 | 1.102 | 1.101 | 1 | 28459.82 | 28468.21 | 28475.00 | 28481.79 | 28483.62 | 28491.45 | 28430.61 | 28410.71 | 28388.75 | . | 0 | 0 | 0 | 0 | L1S0
331971 | 2026-11-12 21:08:28 | 28578.00 | 28582.25 | 28548.25 | 28548.25 | 976 | -168 | 0 | 28528.09 | 40.546 | 37.205 | 37.271 | 1.090 | 1.088 | 1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L1S0
331972 | 2026-11-12 21:14:44 | 28548.25 | 28567.75 | 28530.50 | 28531.50 | 1238 | -168 | 0 | 28528.60 | 40.311 | 37.206 | 37.271 | 1.083 | 1.082 | 1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L1S0
331973 | 2026-11-12 21:25:08 | 28530.50 | 28535.00 | 28496.50 | 28498.00 | 1650 | -168 | 0 | 28527.79 | 40.181 | 37.219 | 37.272 | 1.080 | 1.078 | -1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L0S1
331974 | 2026-11-12 21:28:00 | 28499.00 | 28508.25 | 28484.25 | 28508.25 | 670 | 168 | 0 | 28527.32 | 39.026 | 37.086 | 37.256 | 1.052 | 1.048 | -1 | 28550.15 | 28530.30 | 28514.25 | 28498.20 | 28493.85 | 28475.35 | 28619.24 | 28666.30 | 28718.25 | FIB5_R650 | 1 | 0 | 1 | 1 | L0S1
331975 | 2026-11-12 21:52:54 | 28508.50 | 28548.00 | 28470.00 | 28470.00 | 2974 | -168 | 0 | 28525.10 | 41.809 | 37.496 | 37.307 | 1.115 | 1.121 | -1 | 28550.15 | 28530.30 | 28514.25 | 28498.20 | 28493.85 | 28475.35 | 28619.24 | 28666.30 | 28718.25 | FIB5_R382 | 0 | 1 | -1 | -1 | L0S1
331976 | 2026-11-12 22:23:01 | 28470.00 | 28510.75 | 28421.75 | 28422.75 | 4088 | -168 | 0 | 28518.57 | 45.180 | 38.011 | 37.371 | 1.189 | 1.209 | -1 | 28532.96 | 28523.65 | 28516.12 | 28508.60 | 28506.56 | 28497.89 | 28565.34 | 28587.40 | 28611.75 | FIB5_R618 | 0 | 1 | -1 | -1 | L0S1
331977 | 2026-11-12 22:32:55 | 28422.75 | 28428.25 | 28400.00 | 28400.00 | 1370 | -168 | 0 | 28515.42 | 43.971 | 37.913 | 37.360 | 1.160 | 1.177 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331978 | 2026-11-12 22:57:54 | 28400.00 | 28418.00 | 28350.25 | 28360.00 | 4046 | -168 | 0 | 28504.45 | 45.669 | 38.211 | 37.398 | 1.195 | 1.221 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331979 | 2026-11-12 23:02:19 | 28360.00 | 28369.25 | 28318.50 | 28318.50 | 1034 | -168 | 0 | 28501.11 | 46.032 | 38.337 | 37.415 | 1.201 | 1.230 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331980 | 2026-11-12 23:04:30 | 28319.25 | 28365.25 | 28315.25 | 28365.25 | 722 | 168 | 0 | 28499.04 | 46.316 | 38.453 | 37.430 | 1.204 | 1.237 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331981 | 2026-11-12 23:08:42 | 28366.75 | 28373.00 | 28330.50 | 28330.50 | 900 | -168 | 0 | 28496.47 | 46.043 | 38.494 | 37.437 | 1.196 | 1.230 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331982 | 2026-11-12 23:15:48 | 28330.00 | 28363.50 | 28327.50 | 28362.50 | 816 | 168 | 0 | 28494.31 | 45.326 | 38.469 | 37.435 | 1.178 | 1.211 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
331983 | 2026-11-13 00:22:19 | 28362.50 | 28399.50 | 28339.50 | 28340.50 | 7638 | -168 | 0 | 28477.87 | 46.374 | 38.684 | 37.463 | 1.199 | 1.238 | -1 | 28361.39 | 28389.93 | 28413.00 | 28436.07 | 28442.32 | 28468.91 | 28262.07 | 28194.43 | 28119.75 | FIB5_R382 | 0 | 1 | -1 | -1 | L0S1
331984 | 2026-11-13 00:27:34 | 28340.50 | 28347.75 | 28334.25 | 28335.50 | 866 | -168 | 0 | 28475.98 | 44.026 | 38.432 | 37.433 | 1.146 | 1.176 | -1 | 28360.92 | 28368.29 | 28374.25 | 28380.21 | 28381.82 | 28388.69 | 28335.26 | 28317.79 | 28298.50 | FIB5_E1272 | 1 | 0 | 1 | 1 | L0S1
331985 | 2026-11-13 00:31:45 | 28335.25 | 28342.00 | 28319.50 | 28327.75 | 802 | -168 | 0 | 28474.15 | 42.488 | 38.273 | 37.415 | 1.110 | 1.136 | -1 | 28375.17 | 28370.17 | 28366.12 | 28362.08 | 28360.99 | 28356.33 | 28392.57 | 28404.42 | 28417.50 | . | 0 | 0 | 0 | 0 | L0S1
331986 | 2026-11-13 00:47:58 | 28327.75 | 28344.00 | 28311.00 | 28312.25 | 2066 | -168 | 0 | 28469.42 | 41.811 | 38.220 | 37.409 | 1.094 | 1.118 | -1 | 28375.17 | 28370.17 | 28366.12 | 28362.08 | 28360.99 | 28356.33 | 28392.57 | 28404.42 | 28417.50 | . | 0 | 0 | 0 | 0 | L0S1
331987 | 2026-11-13 00:50:51 | 28311.50 | 28313.00 | 28300.00 | 28300.00 | 472 | -168 | 0 | 28468.25 | 39.753 | 37.968 | 37.378 | 1.047 | 1.064 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
331988 | 2026-11-13 00:54:27 | 28300.00 | 28306.00 | 28287.25 | 28287.25 | 824 | -168 | 0 | 28466.12 | 38.252 | 37.776 | 37.355 | 1.013 | 1.024 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
331989 | 2026-11-13 00:55:37 | 28287.50 | 28290.50 | 28272.00 | 28272.00 | 496 | -168 | 0 | 28464.75 | 36.842 | 37.583 | 37.332 | 0.980 | 0.987 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
331990 | 2026-11-13 01:03:29 | 28272.00 | 28294.75 | 28259.00 | 28267.50 | 2136 | -168 | 0 | 28458.93 | 36.764 | 37.565 | 37.330 | 0.979 | 0.985 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
331991 | 2026-11-13 01:11:22 | 28267.25 | 28274.25 | 28257.25 | 28261.00 | 1506 | -168 | 0 | 28454.84 | 35.352 | 37.359 | 37.304 | 0.946 | 0.948 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | FIB5_E1618 | 0 | 1 | -1 | -1 | L0S1
331992 | 2026-11-13 01:25:51 | 28260.75 | 28311.50 | 28259.25 | 28311.50 | 2942 | 168 | 0 | 28448.50 | 36.559 | 37.508 | 37.323 | 0.975 | 0.980 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
331993 | 2026-11-13 01:39:51 | 28311.75 | 28323.75 | 28278.00 | 28278.00 | 2680 | -168 | 0 | 28443.12 | 37.215 | 37.591 | 37.333 | 0.990 | 0.997 | -1 | 28286.99 | 28305.38 | 28320.25 | 28335.12 | 28339.15 | 28356.29 | 28222.98 | 28179.38 | 28131.25 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
331994 | 2026-11-13 01:54:50 | 28278.00 | 28329.25 | 28271.00 | 28328.50 | 1722 | 168 | 0 | 28440.21 | 38.718 | 37.797 | 37.360 | 1.024 | 1.036 | 1 | 28286.99 | 28305.38 | 28320.25 | 28335.12 | 28339.15 | 28356.29 | 28222.98 | 28179.38 | 28131.25 | . | 0 | 0 | 0 | 0 | L1S0
331995 | 2026-11-13 01:59:59 | 28327.00 | 28352.50 | 28316.50 | 28348.75 | 791 | 93 | 1 | 28439.21 | 38.524 | 37.779 | 37.358 | 1.020 | 1.031 | 1 | 28308.06 | 28298.35 | 28290.50 | 28282.65 | 28280.53 | 28271.48 | 28341.84 | 28364.85 | 28390.25 | . | 0 | 0 | 0 | 0 | L1S0
331996 | 2026-11-13 02:10:39 | 28350.00 | 28369.00 | 28331.00 | 28369.00 | 1736 | 168 | 0 | 28437.44 | 38.486 | 37.781 | 37.359 | 1.019 | 1.030 | 1 | 28283.45 | 28291.15 | 28297.38 | 28303.60 | 28305.29 | 28312.46 | 28256.65 | 28238.40 | 28218.25 | . | 0 | 0 | 0 | 0 | L1S0
331997 | 2026-11-13 02:37:52 | 28369.25 | 28392.50 | 28325.50 | 28325.75 | 3974 | -168 | 0 | 28433.28 | 40.523 | 38.074 | 37.396 | 1.064 | 1.084 | 1 | 28283.45 | 28291.15 | 28297.38 | 28303.60 | 28305.29 | 28312.46 | 28256.65 | 28238.40 | 28218.25 | . | 0 | 0 | 0 | 0 | L1S0
331998 | 2026-11-13 02:39:41 | 28325.50 | 28326.75 | 28306.50 | 28308.00 | 584 | -168 | 0 | 28432.47 | 39.075 | 37.895 | 37.374 | 1.031 | 1.046 | 1 | 28363.83 | 28346.09 | 28331.75 | 28317.41 | 28313.53 | 28297.00 | 28425.55 | 28467.59 | 28514.00 | . | 0 | 0 | 0 | 0 | L1S0
331999 | 2026-11-13 02:53:32 | 28314.75 | 28349.25 | 28312.75 | 28347.25 | 1274 | 168 | 0 | 28431.07 | 39.230 | 37.929 | 37.379 | 1.034 | 1.050 | 1 | 28363.83 | 28346.09 | 28331.75 | 28317.41 | 28313.53 | 28297.00 | 28425.55 | 28467.59 | 28514.00 | . | 0 | 0 | 0 | 0 | L1S0
332000 | 2026-11-13 03:24:33 | 28347.25 | 28365.75 | 28268.50 | 28268.50 | 4082 | -168 | 0 | 28425.26 | 43.375 | 38.522 | 37.454 | 1.126 | 1.158 | -1 | 28326.80 | 28339.35 | 28349.50 | 28359.65 | 28362.40 | 28374.10 | 28283.11 | 28253.35 | 28220.50 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
332001 | 2026-11-13 03:33:57 | 28268.25 | 28287.50 | 28253.00 | 28253.00 | 1598 | -168 | 0 | 28422.50 | 42.741 | 38.482 | 37.450 | 1.111 | 1.141 | -1 | 28316.66 | 28326.04 | 28333.62 | 28341.21 | 28343.26 | 28352.00 | 28284.02 | 28261.79 | 28237.25 | FIB5_E1272 | 0 | 1 | -1 | -1 | L0S1
332002 | 2026-11-13 04:13:26 | 28253.00 | 28324.50 | 28243.25 | 28318.75 | 6222 | 168 | 0 | 28414.54 | 45.491 | 38.910 | 37.505 | 1.169 | 1.213 | -1 | 28333.21 | 28327.15 | 28322.25 | 28317.35 | 28316.03 | 28310.38 | 28354.29 | 28368.65 | 28384.50 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
332003 | 2026-11-13 04:16:18 | 28318.75 | 28352.75 | 28312.25 | 28352.75 | 508 | 168 | 0 | 28414.16 | 45.135 | 38.925 | 37.509 | 1.160 | 1.203 | -1 | 28255.94 | 28263.78 | 28270.12 | 28276.47 | 28278.19 | 28285.50 | 28228.63 | 28210.03 | 28189.50 | . | 0 | 0 | 0 | 0 | L0S1
332004 | 2026-11-13 04:30:26 | 28352.25 | 28354.50 | 28301.75 | 28321.50 | 1824 | -168 | 0 | 28412.57 | 45.679 | 39.064 | 37.528 | 1.169 | 1.217 | 1 | 28305.32 | 28293.46 | 28283.88 | 28274.29 | 28271.69 | 28260.64 | 28346.60 | 28374.71 | 28405.75 | FIB5_R236 | 1 | 0 | 1 | 1 | L1S0
332005 | 2026-11-13 04:45:02 | 28321.50 | 28360.00 | 28318.25 | 28351.50 | 2110 | 168 | 0 | 28411.16 | 45.398 | 39.091 | 37.533 | 1.161 | 1.210 | 1 | 28328.24 | 28312.00 | 28298.88 | 28285.75 | 28282.19 | 28267.06 | 28384.76 | 28423.25 | 28465.75 | . | 0 | 0 | 0 | 0 | L1S0
332006 | 2026-11-13 05:18:01 | 28351.75 | 28381.50 | 28312.75 | 28371.50 | 4884 | -168 | 0 | 28408.65 | 47.066 | 39.387 | 37.572 | 1.195 | 1.253 | 1 | 28328.24 | 28312.00 | 28298.88 | 28285.75 | 28282.19 | 28267.06 | 28384.76 | 28423.25 | 28465.75 | FIB5_R236 | 1 | 0 | 1 | 1 | L1S0
```



## SPEC 1732Z (LNB04; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates here are 10-30, 11-06, 11-09, 11-10; rebuilt on EX-LON2's exact dlt_150 rows (data_london) with full-history slow states.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `dlt_150`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T0_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 8 eligible London signals listed (the date has 58 base signals in all sessions; the other 50 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-10-30 03:53:04 | 329877 | E | -1 | -1 | BLOCK vr1.340 | PASS state-1 | BLOCK | -
2026-10-30 04:19:24 | 329881 | E | -1 | -1 | PASS vr1.163 | PASS state-1 | PASS | TAKEN
2026-10-30 04:54:40 | 329882 | E | -1 | -1 | BLOCK vr1.338 | PASS state-1 | BLOCK | -
2026-10-30 05:26:54 | 329885 | E | +1 | +1 | BLOCK vr1.392 | PASS state+1 | BLOCK | -
2026-10-30 05:45:00 | 329886 | E | -1 | -1 | BLOCK vr1.394 | PASS state-1 | BLOCK | -
2026-10-30 07:37:01 | 329893 | E | -1 | -1 | BLOCK vr1.350 | PASS state-1 | BLOCK | -
2026-10-30 08:08:55 | 329898 | E | -1 | -1 | PASS vr1.250 | PASS state-1 | PASS | TAKEN
2026-10-30 08:24:35 | 329900 | E | -1 | -1 | PASS vr1.232 | PASS state-1 | PASS | -
```
##### trading date 20261106: 11 eligible London signals listed (the date has 73 base signals in all sessions; the other 62 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-06 02:31:03 | 330548 | E | -1 | -1 | BLOCK vr1.955 | PASS state-1 | BLOCK | -
2026-11-06 02:46:11 | 330550 | E | +1 | +1 | BLOCK vr2.054 | BLOCK state-1 | BLOCK | -
2026-11-06 03:15:58 | 330551 | E | +1 | +1 | BLOCK vr2.106 | PASS state+1 | BLOCK | -
2026-11-06 03:41:51 | 330554 | E | +1 | +1 | BLOCK vr2.060 | PASS state+1 | BLOCK | -
2026-11-06 04:01:36 | 330556 | E | +1 | +1 | BLOCK vr1.934 | PASS state+1 | BLOCK | -
2026-11-06 04:57:16 | 330565 | E | +1 | +1 | BLOCK vr1.637 | BLOCK state-1 | BLOCK | -
2026-11-06 07:11:23 | 330571 | E | +1 | +1 | BLOCK vr1.782 | BLOCK state-1 | BLOCK | -
2026-11-06 07:50:08 | 330574 | E | -1 | -1 | BLOCK vr1.846 | PASS state-1 | BLOCK | -
2026-11-06 08:04:01 | 330575 | E | -1 | -1 | BLOCK vr1.800 | PASS state-1 | BLOCK | -
2026-11-06 08:14:28 | 330578 | E | -1 | -1 | BLOCK vr1.701 | PASS state-1 | BLOCK | -
2026-11-06 08:24:09 | 330579 | E | -1 | -1 | BLOCK vr1.737 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 10 eligible London signals listed (the date has 59 base signals in all sessions; the other 49 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-09 02:13:41 | 330848 | E | -1 | -1 | BLOCK vr1.521 | PASS state-1 | BLOCK | -
2026-11-09 03:30:16 | 330858 | E | +1 | +1 | BLOCK vr1.766 | PASS state+1 | BLOCK | -
2026-11-09 04:14:25 | 330860 | E | +1 | +1 | BLOCK vr1.825 | PASS state+1 | BLOCK | -
2026-11-09 05:18:51 | 330863 | E | +1 | +1 | BLOCK vr1.753 | PASS state+1 | BLOCK | -
2026-11-09 06:11:55 | 330864 | E | -1 | -1 | BLOCK vr1.758 | BLOCK state+1 | BLOCK | -
2026-11-09 06:17:42 | 330865 | E | +1 | +1 | BLOCK vr1.871 | PASS state+1 | BLOCK | -
2026-11-09 07:18:21 | 330868 | E | -1 | -1 | BLOCK vr1.801 | BLOCK state+1 | BLOCK | -
2026-11-09 07:30:44 | 330870 | E | +1 | +1 | BLOCK vr1.691 | PASS state+1 | BLOCK | -
2026-11-09 08:07:56 | 330881 | E | -1 | -1 | PASS vr1.289 | PASS state-1 | PASS | TAKEN
2026-11-09 08:26:12 | 330882 | E | +1 | +1 | BLOCK vr1.366 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261110: 11 eligible London signals listed (the date has 63 base signals in all sessions; the other 52 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-10 03:17:49 | 331162 | E | +1 | +1 | PASS vr1.240 | BLOCK state-1 | BLOCK | -
2026-11-10 03:39:18 | 331164 | E | -1 | -1 | PASS vr1.219 | PASS state-1 | PASS | TAKEN
2026-11-10 04:00:06 | 331165 | E | -1 | -1 | PASS vr1.264 | PASS state-1 | PASS | -
2026-11-10 04:54:00 | 331169 | E | +1 | +1 | BLOCK vr1.451 | PASS state+1 | BLOCK | -
2026-11-10 05:42:22 | 331172 | E | -1 | -1 | BLOCK vr1.439 | PASS state-1 | BLOCK | -
2026-11-10 05:45:47 | 331173 | E | -1 | -1 | BLOCK vr1.403 | PASS state-1 | BLOCK | -
2026-11-10 05:56:13 | 331174 | E | -1 | -1 | BLOCK vr1.366 | PASS state-1 | BLOCK | -
2026-11-10 06:05:22 | 331175 | E | -1 | -1 | BLOCK vr1.354 | PASS state-1 | BLOCK | -
2026-11-10 06:34:19 | 331177 | E | +1 | +1 | BLOCK vr1.342 | PASS state+1 | BLOCK | -
2026-11-10 06:59:55 | 331180 | E | +1 | +1 | PASS vr1.291 | PASS state+1 | PASS | TAKEN
2026-11-10 08:15:35 | 331185 | E | -1 | -1 | BLOCK vr1.321 | PASS state-1 | BLOCK | -
```


## RESOLUTION OF THE 11-09 / 11-10 MISMATCH (EX-PACKS, 2026-12-02) - this page was regenerated on EX-LON2's exact dlt_150 bar rows (2026-08..11, data_london) with the stored history 2023-04..2026-07 before them
The first version used rows built with the fixed-piece volume scale (thresholds 175 / 181 on 11-09 / 11-10); the tape row uses N_eff 165 / 167. After the regeneration every TAKEN entry of the SPEC tables reproduces the tape list (entry = first print at or after bar close + 1 s): 20261030 bar closes 04:19:24 and 08:08:55 (tape entries 04:19:26, 08:08:56); 20261106 none (tape none); 20261109 bar closes 08:07:56 (tape entry 08:07:58); 20261110 bar closes 03:39:18 (tape entry 03:39:31: the first print after 03:39:19 in the trade store is 03:39:31.42, a quiet London minute) and 06:59:55 long (tape entry 06:59:56). Local tape of this regeneration (stored history + EX-LON2 rows from 2026-08; 1 lot, in-sample): P0..P4 +11,278 / +8,253 / +8,286 / +12,613 / -6,020 (P4 negative on tape; see the exact numbers in the header of this page).

The text of EX-LON2's earlier verification section (written when the page was still on the old rows):
## FULL-HISTORY TAPE VERIFICATION (EX-LON2, 2026-12-02T17:53:33Z; tape chain on the whole-history rows, 1 lot, in-sample)
MISMATCH, NOT VALID until regenerated (EX-LON2, tape check): the SPEC tables for 20261109 and 20261110 in this pack do NOT match the full-history tape list of LT161. Tape (reference; exact numbers were built on it): 20261030 04:19:26 -1 (+60.0), 08:08:56 -1 (+13.9) [agree]; 20261106 none [agrees]; 20261109 08:07:58 -1 (+60.0) [pack lists 08:22:08]; 20261110 03:39:31 -1 (+60.0) and 06:59:56 +1 (-7.3) [pack lists 03:29:42 and 05:54:03]. The dlt_150 row on the local (Aug-Nov) rebuild differs from the whole-history row, so use the tape times above until the SPEC is regenerated on the whole-history dlt_150 row.



## THRESHOLD RULE PINNED, dlt_150 (EX-LON2, 2026-12-02T18:06:17Z; tape)
The stored dlt_150 row was built with the OLDER stats table /mnt/l2/l2vast/_scalefix/fixstats (identical to fullstats for volume): rebuilt bar for bar, 202611 rows EQUAL; thr = ceil(150 x s_vol), s_vol = median(prior up to 20 stats_day rows, >=5, vol>0) / median(first 60 daily volumes = 610,702 contracts); that table has NO rows for 20261102-04 and a PARTIAL 20261105 (571,100 contracts, afternoon only), so the window for 11-06 / 11-09 / 11-10 held fewer / smaller days: 162.8 / 165.0 / 166.7 -> 163 / 165 / 167 contracts. With the complete table (fix2stats: 11-02 739,211, 11-03 642,948, 11-04 980,160, 11-05 1,241,173) the same rule gives 166.7 / 174.0 / 180.6 -> 167 / 175 / 181. A live NT8 chart that has all days computes the 167 / 175 / 181 version (plain trailing median of its own daily volumes, divided by 610,702 and times 150). On that complete-volume row the LNB04 entries are: 20261030 04:19:26 -1, 08:08:56 -1 (same); 20261106 none; 20261109 none; 20261110 03:29:44 -1 only. The exact numbers (months 2023-04..2026-10) are unaffected: the tables agree on every day before 20261102. The two versions converge once the 20-day window has left the hole (about 20261204).
