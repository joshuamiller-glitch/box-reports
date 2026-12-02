# KO_PACK_60: LNB04 = LT161 (London, dlt_150, levels_fib5_reject_native_13953, filters vr1000_1.3+B_hma_turn, bracket e_t60_s120_T0_cd5) - London non-L2 candidate (EX-PACKS, 2026-12-02; research only)

**Tape (EX-LON2 gate sheet, tape 1 lot, $4.84, session 1, in-sample) and the exact numbers (line above) are both in-sample.** Gate sheet base P0..P4 +23,358 / +16,504 / +13,263 / +14,079 / +12,664; this page's own run on the locally rebuilt rows (2026-08..11 only, so only P0 is partial): see signal tables. Gate: status FAIL, tierA True, tierAB True, tierFULL1 True; trigger perturbations failed 0 of 0, bracket 1 of 3, bar 0 of 2. Correlations: London +0.017, MF1 +0.007, MF2 -0.042, MF3 +0.054; max |corr| with a live book 0.054. NO L2 input in this cell.
**EXACT ENGINE (LNB04 = TL3_HF_LNB04, 1 lot, book MF1, fee in, 42 months, in-sample; EX-LON2 London_ABCD_exact.csv):** P0..P4 +7,406 / +14,228 / +6,654 / +13,096 / +3,020; Aug-Oct 2023 +6,003, Jan-Mar 2025 +3,069; max DD 13,828; worst week 4,604; 42 months +52,047; 667 trades; long share 0.52; all five periods positive True.
**BOUNDARY-SENSITIVE:** the row is built by the exact-split delta rule; code the builder below bar for bar; the aggressor side must be the bid/ask classification on NT8 (99.96% agreement with the exchange flag on contracts, small bar-phase differences).

## Definitions
Cell: row `dlt_150`, base `LAD_levels_fib5_reject_native_13953_both_WITH`, filter set `vr1000_1.3+B_hma_turn`, bracket `e_t60_s120_T0_cd5`. Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET.

## Bar row: dlt_150 EXACT-SPLIT delta bars (mode 1 of k_split): bar closes when |cumulative signed volume| = 150 x s_vol(td) contracts (s_vol = trailing-20 median corrected daily volume / R0 610,702, per trading date; N_eff = ceil(threshold)); crossing print split; rule and code:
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


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=1, regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row dlt_150, 25942 bars, row first bar 2026-08-02 18:00:02 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_fib5_reject_native_13953_both_WITH; filter set vr1000_1.3+B_hma_turn; mask 526336)
- last PASS signal bar of this run = 25728 (2026-11-13 07:10:16 ET); base signals in eligible Asia bars 574, pass 128 (same counts as the pack above if equal to the Counts line)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:02 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
25669 | 2026-11-12 16:11:50 | 28413.50 | 28456.00 | 28375.75 | 28433.75 | 5689 | 175 | 0 | 28338.90 | 34.823 | 37.740 | 40.164 | 0.923 | 0.867 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
25670 | 2026-11-12 16:16:20 | 28433.75 | 28447.50 | 28414.25 | 28414.25 | 1529 | -175 | 0 | 28339.08 | 34.711 | 37.695 | 40.155 | 0.921 | 0.864 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
25671 | 2026-11-12 16:35:23 | 28414.00 | 28447.50 | 28384.00 | 28446.50 | 3259 | 175 | 0 | 28339.49 | 36.767 | 37.953 | 40.185 | 0.969 | 0.915 | 1 | 28323.24 | 28336.38 | 28347.00 | 28357.62 | 28360.50 | 28372.74 | 28277.52 | 28246.38 | 28212.00 | . | 0 | 0 | 0 | 0 | L1S0
25672 | 2026-11-12 16:42:29 | 28446.50 | 28450.50 | 28414.50 | 28414.50 | 793 | -175 | 0 | 28339.58 | 36.712 | 37.934 | 40.179 | 0.968 | 0.914 | 1 | 28400.99 | 28411.50 | 28420.00 | 28428.50 | 28430.80 | 28440.59 | 28364.42 | 28339.50 | 28312.00 | . | 0 | 0 | 0 | 0 | L1S0
25673 | 2026-11-12 16:59:59 | 28414.50 | 28423.50 | 28395.75 | 28401.50 | 2262 | -6 | 1 | 28339.80 | 36.072 | 37.832 | 40.164 | 0.953 | 0.898 | 1 | 28400.99 | 28411.50 | 28420.00 | 28428.50 | 28430.80 | 28440.59 | 28364.42 | 28339.50 | 28312.00 | FIB5_R236 | 1 | 1 | 0 | 0 | L1S0
25674 | 2026-11-12 18:05:49 | 28399.25 | 28455.00 | 28393.50 | 28455.00 | 1078 | 172 | 0 | 28434.50 | 37.888 | 38.069 | 40.191 | 0.995 | 0.943 | 1 | 28434.81 | 28425.10 | 28417.25 | 28409.40 | 28407.28 | 28398.23 | 28468.59 | 28491.60 | 28517.00 | FIB5_R786 | 1 | 0 | 1 | 1 | L1S0
25675 | 2026-11-12 18:30:07 | 28455.75 | 28501.50 | 28454.00 | 28501.50 | 3230 | 172 | 0 | 28472.86 | 38.575 | 38.163 | 40.200 | 1.011 | 0.960 | 1 | 28434.81 | 28425.10 | 28417.25 | 28409.40 | 28407.28 | 28398.23 | 28468.59 | 28491.60 | 28517.00 | . | 0 | 0 | 0 | 0 | L1S0
25676 | 2026-11-12 18:35:33 | 28501.50 | 28521.75 | 28493.75 | 28521.75 | 1290 | 172 | 0 | 28481.98 | 37.820 | 38.061 | 40.184 | 0.994 | 0.941 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
25677 | 2026-11-12 18:37:22 | 28522.00 | 28539.75 | 28520.00 | 28538.75 | 674 | 172 | 0 | 28487.44 | 36.529 | 37.878 | 40.159 | 0.964 | 0.910 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
25678 | 2026-11-12 18:42:11 | 28538.75 | 28577.25 | 28534.00 | 28577.25 | 1704 | 172 | 0 | 28503.55 | 37.009 | 37.932 | 40.163 | 0.976 | 0.921 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
25679 | 2026-11-12 18:43:51 | 28577.75 | 28607.75 | 28557.00 | 28557.00 | 1560 | -172 | 0 | 28515.06 | 37.990 | 38.060 | 40.176 | 0.998 | 0.946 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | FIB5_E2000 | 0 | 1 | -1 | -1 | L1S0
25680 | 2026-11-12 18:50:10 | 28557.00 | 28573.00 | 28516.75 | 28516.75 | 1902 | -172 | 0 | 28518.46 | 39.295 | 38.242 | 40.196 | 1.028 | 0.978 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
25681 | 2026-11-12 18:53:35 | 28516.75 | 28528.25 | 28512.50 | 28526.00 | 690 | 172 | 0 | 28518.68 | 37.613 | 38.017 | 40.166 | 0.989 | 0.936 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | FIB5_E1272 | 1 | 0 | 1 | 1 | L1S0
25682 | 2026-11-12 19:01:01 | 28526.00 | 28575.75 | 28522.75 | 28575.75 | 1672 | 172 | 0 | 28523.45 | 38.712 | 38.167 | 40.182 | 1.014 | 0.963 | 1 | 28465.70 | 28451.90 | 28440.75 | 28429.60 | 28426.57 | 28413.72 | 28513.70 | 28546.40 | 28582.50 | . | 0 | 0 | 0 | 0 | L1S0
25683 | 2026-11-12 19:08:02 | 28576.00 | 28588.50 | 28554.25 | 28554.25 | 1916 | -172 | 0 | 28528.60 | 38.393 | 38.128 | 40.174 | 1.007 | 0.956 | 1 | 28557.19 | 28525.91 | 28500.62 | 28475.34 | 28468.49 | 28439.35 | 28666.03 | 28740.16 | 28822.00 | . | 0 | 0 | 0 | 0 | L1S0
25684 | 2026-11-12 19:21:55 | 28554.50 | 28593.00 | 28533.00 | 28533.00 | 2364 | -172 | 0 | 28531.79 | 39.937 | 38.346 | 40.199 | 1.041 | 0.993 | -1 | 28534.98 | 28548.88 | 28560.12 | 28571.37 | 28574.41 | 28587.37 | 28486.59 | 28453.63 | 28417.25 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
25685 | 2026-11-12 19:35:49 | 28533.00 | 28545.50 | 28490.00 | 28490.00 | 2334 | -172 | 0 | 28529.12 | 41.048 | 38.518 | 40.218 | 1.066 | 1.021 | -1 | 28534.98 | 28548.88 | 28560.12 | 28571.37 | 28574.41 | 28587.37 | 28486.59 | 28453.63 | 28417.25 | FIB5_R236 | 0 | 1 | -1 | -1 | L0S1
25686 | 2026-11-12 20:13:55 | 28490.00 | 28507.00 | 28446.25 | 28502.75 | 6686 | 172 | 0 | 28518.32 | 42.456 | 38.740 | 40.244 | 1.096 | 1.055 | -1 | 28574.00 | 28562.25 | 28552.75 | 28543.25 | 28540.68 | 28529.73 | 28614.90 | 28642.75 | 28673.50 | . | 0 | 0 | 0 | 0 | L0S1
25687 | 2026-11-12 20:20:47 | 28503.00 | 28556.75 | 28498.75 | 28556.75 | 1686 | 172 | 0 | 28519.44 | 43.566 | 38.933 | 40.266 | 1.119 | 1.082 | -1 | 28491.77 | 28484.36 | 28478.38 | 28472.39 | 28470.76 | 28463.86 | 28517.55 | 28535.11 | 28554.50 | . | 0 | 0 | 0 | 0 | L0S1
25688 | 2026-11-12 21:01:39 | 28556.75 | 28581.75 | 28529.25 | 28581.75 | 5622 | 172 | 0 | 28526.76 | 44.204 | 39.069 | 40.281 | 1.131 | 1.097 | 1 | 28459.82 | 28468.21 | 28475.00 | 28481.79 | 28483.62 | 28491.45 | 28430.61 | 28410.71 | 28388.75 | . | 0 | 0 | 0 | 0 | L1S0
25689 | 2026-11-12 21:08:13 | 28581.25 | 28582.25 | 28550.25 | 28550.50 | 918 | -172 | 0 | 28527.65 | 43.332 | 38.998 | 40.271 | 1.111 | 1.076 | 1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L1S0
25690 | 2026-11-12 21:14:43 | 28551.25 | 28567.75 | 28531.75 | 28531.75 | 1254 | -172 | 0 | 28528.20 | 42.809 | 38.968 | 40.266 | 1.099 | 1.063 | 1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L1S0
25691 | 2026-11-12 21:25:03 | 28531.50 | 28535.00 | 28496.50 | 28496.75 | 1646 | -172 | 0 | 28527.39 | 42.501 | 38.963 | 40.263 | 1.091 | 1.056 | -1 | 28542.32 | 28523.96 | 28509.12 | 28494.29 | 28490.26 | 28473.16 | 28606.20 | 28649.71 | 28697.75 | . | 0 | 0 | 0 | 0 | L0S1
25692 | 2026-11-12 21:28:00 | 28496.50 | 28511.00 | 28484.25 | 28511.00 | 702 | 172 | 0 | 28526.94 | 41.376 | 38.841 | 40.246 | 1.065 | 1.028 | -1 | 28550.15 | 28530.30 | 28514.25 | 28498.20 | 28493.85 | 28475.35 | 28619.24 | 28666.30 | 28718.25 | FIB5_R650 | 1 | 0 | 1 | 1 | L0S1
25693 | 2026-11-12 21:52:54 | 28511.00 | 28548.00 | 28470.00 | 28470.00 | 2950 | -172 | 0 | 28524.76 | 43.992 | 39.233 | 40.294 | 1.121 | 1.092 | -1 | 28550.15 | 28530.30 | 28514.25 | 28498.20 | 28493.85 | 28475.35 | 28619.24 | 28666.30 | 28718.25 | FIB5_R382 | 0 | 1 | -1 | -1 | L0S1
25694 | 2026-11-12 22:23:01 | 28470.00 | 28510.75 | 28421.75 | 28424.25 | 4092 | -172 | 0 | 28518.30 | 47.207 | 39.730 | 40.355 | 1.188 | 1.170 | -1 | 28532.96 | 28523.65 | 28516.12 | 28508.60 | 28506.56 | 28497.89 | 28565.34 | 28587.40 | 28611.75 | FIB5_R618 | 0 | 1 | -1 | -1 | L0S1
25695 | 2026-11-12 22:32:55 | 28423.75 | 28428.25 | 28400.00 | 28400.00 | 1374 | -172 | 0 | 28515.14 | 45.853 | 39.616 | 40.339 | 1.157 | 1.137 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25696 | 2026-11-12 22:57:56 | 28400.00 | 28418.00 | 28350.25 | 28360.00 | 4052 | -172 | 0 | 28504.18 | 47.417 | 39.897 | 40.374 | 1.188 | 1.174 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25697 | 2026-11-12 23:02:24 | 28360.50 | 28369.25 | 28317.50 | 28317.50 | 1056 | -172 | 0 | 28500.77 | 47.726 | 40.015 | 40.388 | 1.193 | 1.182 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25698 | 2026-11-12 23:04:28 | 28317.25 | 28364.50 | 28315.25 | 28364.50 | 686 | 172 | 0 | 28498.80 | 47.835 | 40.108 | 40.399 | 1.193 | 1.184 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25699 | 2026-11-12 23:08:45 | 28364.50 | 28373.00 | 28328.50 | 28331.00 | 924 | -172 | 0 | 28496.16 | 47.597 | 40.152 | 40.404 | 1.185 | 1.178 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25700 | 2026-11-12 23:15:45 | 28331.00 | 28360.25 | 28327.50 | 28360.25 | 786 | 172 | 0 | 28494.05 | 46.536 | 40.078 | 40.394 | 1.161 | 1.152 | -1 | 28498.95 | 28491.65 | 28485.75 | 28479.85 | 28478.25 | 28471.45 | 28524.35 | 28541.65 | 28560.75 | . | 0 | 0 | 0 | 0 | L0S1
25701 | 2026-11-13 00:22:19 | 28361.00 | 28399.50 | 28339.50 | 28340.00 | 7668 | -172 | 0 | 28477.57 | 47.498 | 40.277 | 40.419 | 1.179 | 1.175 | -1 | 28361.39 | 28389.93 | 28413.00 | 28436.07 | 28442.32 | 28468.91 | 28262.07 | 28194.43 | 28119.75 | FIB5_R236 | 0 | 1 | -1 | -1 | L0S1
25702 | 2026-11-13 00:27:34 | 28340.00 | 28347.75 | 28334.00 | 28334.00 | 862 | -172 | 0 | 28475.68 | 45.087 | 40.012 | 40.386 | 1.127 | 1.116 | -1 | 28360.92 | 28368.29 | 28374.25 | 28380.21 | 28381.82 | 28388.69 | 28335.26 | 28317.79 | 28298.50 | . | 0 | 0 | 0 | 0 | L0S1
25703 | 2026-11-13 00:32:30 | 28334.00 | 28342.00 | 28319.50 | 28320.00 | 862 | -172 | 0 | 28473.68 | 43.474 | 39.837 | 40.363 | 1.091 | 1.077 | -1 | 28375.17 | 28370.17 | 28366.12 | 28362.08 | 28360.99 | 28356.33 | 28392.57 | 28404.42 | 28417.50 | . | 0 | 0 | 0 | 0 | L0S1
25704 | 2026-11-13 00:47:58 | 28320.00 | 28344.00 | 28310.00 | 28310.00 | 2014 | -172 | 0 | 28469.05 | 42.797 | 39.778 | 40.355 | 1.076 | 1.061 | -1 | 28375.17 | 28370.17 | 28366.12 | 28362.08 | 28360.99 | 28356.33 | 28392.57 | 28404.42 | 28417.50 | . | 0 | 0 | 0 | 0 | L0S1
25705 | 2026-11-13 00:50:51 | 28310.00 | 28313.00 | 28300.00 | 28300.00 | 476 | -172 | 0 | 28467.88 | 40.669 | 39.510 | 40.321 | 1.029 | 1.009 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
25706 | 2026-11-13 00:54:48 | 28300.00 | 28306.00 | 28284.50 | 28284.50 | 906 | -172 | 0 | 28465.52 | 39.300 | 39.330 | 40.298 | 0.999 | 0.975 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
25707 | 2026-11-13 00:55:37 | 28284.50 | 28285.00 | 28269.00 | 28269.00 | 432 | -172 | 0 | 28464.30 | 37.636 | 39.097 | 40.267 | 0.963 | 0.935 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
25708 | 2026-11-13 01:03:29 | 28269.00 | 28294.75 | 28259.00 | 28264.25 | 2130 | -172 | 0 | 28458.49 | 37.501 | 39.064 | 40.262 | 0.960 | 0.931 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | FIB5_E1618 | 0 | 1 | -1 | -1 | L0S1
25709 | 2026-11-13 01:13:55 | 28264.00 | 28274.50 | 28257.25 | 28263.50 | 1892 | -172 | 0 | 28453.41 | 36.054 | 38.845 | 40.233 | 0.928 | 0.896 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
25710 | 2026-11-13 01:25:49 | 28263.50 | 28309.75 | 28262.50 | 28309.75 | 2448 | 172 | 0 | 28448.18 | 36.854 | 38.929 | 40.242 | 0.947 | 0.916 | -1 | 28330.34 | 28340.45 | 28348.62 | 28356.80 | 28359.01 | 28368.43 | 28295.16 | 28271.20 | 28244.75 | . | 0 | 0 | 0 | 0 | L0S1
25711 | 2026-11-13 01:44:22 | 28309.75 | 28323.75 | 28272.50 | 28272.50 | 3454 | -172 | 0 | 28441.15 | 37.882 | 39.053 | 40.255 | 0.970 | 0.941 | -1 | 28286.99 | 28305.38 | 28320.25 | 28335.12 | 28339.15 | 28356.29 | 28222.98 | 28179.38 | 28131.25 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
25712 | 2026-11-13 01:54:47 | 28272.50 | 28328.25 | 28271.00 | 28326.50 | 968 | 172 | 0 | 28439.53 | 39.266 | 39.235 | 40.277 | 1.001 | 0.975 | 1 | 28308.06 | 28298.35 | 28290.50 | 28282.65 | 28280.53 | 28271.48 | 28341.84 | 28364.85 | 28390.25 | FIB5_R786 | 1 | 0 | 1 | 1 | L1S0
25713 | 2026-11-13 01:59:59 | 28327.50 | 28352.50 | 28316.50 | 28348.75 | 843 | 129 | 1 | 28438.47 | 39.032 | 39.202 | 40.271 | 0.996 | 0.969 | 1 | 28308.06 | 28298.35 | 28290.50 | 28282.65 | 28280.53 | 28271.48 | 28341.84 | 28364.85 | 28390.25 | . | 0 | 0 | 0 | 0 | L1S0
25714 | 2026-11-13 02:10:39 | 28350.00 | 28370.00 | 28331.00 | 28370.00 | 1740 | 172 | 0 | 28436.73 | 39.030 | 39.200 | 40.270 | 0.996 | 0.969 | 1 | 28283.45 | 28291.15 | 28297.38 | 28303.60 | 28305.29 | 28312.46 | 28256.65 | 28238.40 | 28218.25 | . | 0 | 0 | 0 | 0 | L1S0
25715 | 2026-11-13 02:37:52 | 28370.00 | 28392.50 | 28325.50 | 28325.75 | 3970 | -172 | 0 | 28432.61 | 41.028 | 39.478 | 40.303 | 1.039 | 1.018 | 1 | 28283.45 | 28291.15 | 28297.38 | 28303.60 | 28305.29 | 28312.46 | 28256.65 | 28238.40 | 28218.25 | . | 0 | 0 | 0 | 0 | L1S0
25716 | 2026-11-13 02:40:10 | 28325.50 | 28326.75 | 28306.50 | 28319.50 | 700 | -172 | 0 | 28431.67 | 39.544 | 39.286 | 40.278 | 1.007 | 0.982 | 1 | 28363.83 | 28346.09 | 28331.75 | 28317.41 | 28313.53 | 28297.00 | 28425.55 | 28467.59 | 28514.00 | FIB5_R618 | 1 | 0 | 1 | 1 | L1S0
25717 | 2026-11-13 02:53:33 | 28319.75 | 28349.25 | 28315.50 | 28347.25 | 1158 | 172 | 0 | 28430.42 | 39.130 | 39.231 | 40.270 | 0.997 | 0.972 | 1 | 28363.83 | 28346.09 | 28331.75 | 28317.41 | 28313.53 | 28297.00 | 28425.55 | 28467.59 | 28514.00 | . | 0 | 0 | 0 | 0 | L1S0
25718 | 2026-11-13 03:24:33 | 28347.25 | 28365.75 | 28267.75 | 28267.75 | 4086 | -172 | 0 | 28424.62 | 43.335 | 39.818 | 40.342 | 1.088 | 1.074 | -1 | 28326.80 | 28339.35 | 28349.50 | 28359.65 | 28362.40 | 28374.10 | 28283.11 | 28253.35 | 28220.50 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
25719 | 2026-11-13 03:33:57 | 28267.75 | 28287.50 | 28253.00 | 28253.00 | 1602 | -172 | 0 | 28421.86 | 42.704 | 39.765 | 40.335 | 1.074 | 1.059 | -1 | 28316.66 | 28326.04 | 28333.62 | 28341.21 | 28343.26 | 28352.00 | 28284.02 | 28261.79 | 28237.25 | FIB5_E1272 | 0 | 1 | -1 | -1 | L0S1
25720 | 2026-11-13 04:13:24 | 28252.75 | 28324.50 | 28243.25 | 28318.25 | 6210 | 172 | 0 | 28413.94 | 45.457 | 40.180 | 40.386 | 1.131 | 1.126 | -1 | 28333.21 | 28327.15 | 28322.25 | 28317.35 | 28316.03 | 28310.38 | 28354.29 | 28368.65 | 28384.50 | FIB5_R500 | 0 | 1 | -1 | -1 | L0S1
25721 | 2026-11-13 04:16:18 | 28318.50 | 28352.75 | 28312.25 | 28352.75 | 512 | 172 | 0 | 28413.56 | 45.103 | 40.183 | 40.386 | 1.122 | 1.117 | -1 | 28255.94 | 28263.78 | 28270.12 | 28276.47 | 28278.19 | 28285.50 | 28228.63 | 28210.03 | 28189.50 | . | 0 | 0 | 0 | 0 | L0S1
25722 | 2026-11-13 04:30:26 | 28352.25 | 28354.50 | 28301.75 | 28321.50 | 1828 | -172 | 0 | 28411.98 | 45.649 | 40.309 | 40.401 | 1.132 | 1.130 | -1 | 28305.32 | 28293.46 | 28283.88 | 28274.29 | 28271.69 | 28260.64 | 28346.60 | 28374.71 | 28405.75 | FIB5_R236 | 1 | 0 | 1 | 1 | L0S1
25723 | 2026-11-13 04:45:02 | 28321.50 | 28360.00 | 28318.25 | 28351.50 | 2106 | 172 | 0 | 28410.59 | 45.371 | 40.323 | 40.403 | 1.125 | 1.123 | 1 | 28328.24 | 28312.00 | 28298.88 | 28285.75 | 28282.19 | 28267.06 | 28384.76 | 28423.25 | 28465.75 | . | 0 | 0 | 0 | 0 | L1S0
25724 | 2026-11-13 05:18:47 | 28351.75 | 28381.50 | 28312.75 | 28374.25 | 4940 | -172 | 0 | 28408.11 | 47.041 | 40.608 | 40.439 | 1.158 | 1.163 | 1 | 28328.24 | 28312.00 | 28298.88 | 28285.75 | 28282.19 | 28267.06 | 28384.76 | 28423.25 | 28465.75 | FIB5_R236 | 1 | 0 | 1 | 1 | L1S0
25725 | 2026-11-13 06:00:31 | 28374.00 | 28405.50 | 28334.75 | 28398.00 | 5208 | 172 | 0 | 28406.80 | 48.734 | 40.909 | 40.476 | 1.191 | 1.204 | 1 | 28323.90 | 28330.80 | 28336.38 | 28341.95 | 28343.46 | 28349.89 | 28299.90 | 28283.55 | 28265.50 | FIB5_R500 | 1 | 0 | 1 | 1 | L1S0
25726 | 2026-11-13 06:45:01 | 28396.75 | 28439.00 | 28374.25 | 28401.50 | 5430 | 172 | 0 | 28406.72 | 49.878 | 41.147 | 40.507 | 1.212 | 1.231 | 1 | 28345.78 | 28352.61 | 28358.12 | 28363.64 | 28365.14 | 28371.50 | 28322.03 | 28305.86 | 28288.00 | . | 0 | 0 | 0 | 0 | L1S0
25727 | 2026-11-13 06:50:36 | 28401.50 | 28438.50 | 28396.50 | 28420.25 | 1272 | 172 | 0 | 28406.84 | 49.316 | 41.156 | 40.509 | 1.198 | 1.217 | 1 | 28414.40 | 28399.18 | 28386.88 | 28374.57 | 28371.24 | 28357.06 | 28467.36 | 28503.43 | 28543.25 | FIB5_R382 | 1 | 0 | 1 | 1 | L1S0
25728 | 2026-11-13 07:10:16 | 28420.50 | 28469.75 | 28415.00 | 28440.00 | 4526 | -172 | 0 | 28408.10 | 49.704 | 41.292 | 40.527 | 1.204 | 1.226 | 1 | 28389.53 | 28398.98 | 28406.62 | 28414.27 | 28416.34 | 28425.14 | 28356.64 | 28334.23 | 28309.50 | FIB5_R650 | 1 | 0 | 1 | 1 | L1S0
```



## SPEC 1732Z (LNB04; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-10-30, 2026-11-06, 2026-11-09 and 2026-11-10 (London session of each trading date); rows are local rebuilds from 2026-08 (stored rows for tm420).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `dlt_150`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T0_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 8 eligible London signals listed (the date has 58 base signals in all sessions; the other 50 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-10-30 03:53:04 | 22587 | E | -1 | -1 | BLOCK vr1.340 | PASS state-1 | BLOCK | -
2026-10-30 04:19:24 | 22591 | E | -1 | -1 | PASS vr1.163 | PASS state-1 | PASS | TAKEN
2026-10-30 04:54:40 | 22592 | E | -1 | -1 | BLOCK vr1.338 | PASS state-1 | BLOCK | -
2026-10-30 05:26:54 | 22595 | E | +1 | +1 | BLOCK vr1.392 | PASS state+1 | BLOCK | -
2026-10-30 05:45:00 | 22596 | E | -1 | -1 | BLOCK vr1.394 | PASS state-1 | BLOCK | -
2026-10-30 07:37:01 | 22603 | E | -1 | -1 | BLOCK vr1.350 | PASS state-1 | BLOCK | -
2026-10-30 08:08:55 | 22608 | E | -1 | -1 | PASS vr1.250 | PASS state-1 | PASS | TAKEN
2026-10-30 08:24:35 | 22610 | E | -1 | -1 | PASS vr1.232 | PASS state-1 | PASS | -
```
##### trading date 20261106: 10 eligible London signals listed (the date has 82 base signals in all sessions; the other 72 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-06 02:31:09 | 24453 | E | -1 | -1 | BLOCK vr1.795 | PASS state-1 | BLOCK | -
2026-11-06 03:16:12 | 24456 | E | +1 | +1 | BLOCK vr1.915 | PASS state+1 | BLOCK | -
2026-11-06 03:41:53 | 24459 | E | +1 | +1 | BLOCK vr1.882 | PASS state+1 | BLOCK | -
2026-11-06 04:01:39 | 24461 | E | +1 | +1 | BLOCK vr1.770 | PASS state+1 | BLOCK | -
2026-11-06 07:23:17 | 24472 | E | +1 | +1 | BLOCK vr1.930 | BLOCK state-1 | BLOCK | -
2026-11-06 07:29:39 | 24474 | E | +1 | +1 | BLOCK vr1.831 | PASS state+1 | BLOCK | -
2026-11-06 07:50:01 | 24477 | E | -1 | -1 | BLOCK vr1.780 | PASS state-1 | BLOCK | -
2026-11-06 08:03:53 | 24478 | E | -1 | -1 | BLOCK vr1.729 | PASS state-1 | BLOCK | -
2026-11-06 08:23:50 | 24484 | E | +1 | +1 | BLOCK vr1.481 | PASS state+1 | BLOCK | -
2026-11-06 08:26:33 | 24485 | E | +1 | +1 | BLOCK vr1.438 | PASS state+1 | BLOCK | -
```
##### trading date 20261109: 8 eligible London signals listed (the date has 55 base signals in all sessions; the other 47 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-09 02:13:53 | 24722 | E | -1 | -1 | BLOCK vr1.619 | PASS state-1 | BLOCK | -
2026-11-09 03:30:08 | 24732 | E | +1 | +1 | BLOCK vr1.732 | PASS state+1 | BLOCK | -
2026-11-09 04:10:53 | 24734 | E | +1 | +1 | BLOCK vr1.776 | PASS state+1 | BLOCK | -
2026-11-09 05:23:22 | 24737 | E | +1 | +1 | BLOCK vr1.717 | PASS state+1 | BLOCK | -
2026-11-09 06:11:57 | 24738 | E | +1 | +1 | BLOCK vr1.715 | PASS state+1 | BLOCK | -
2026-11-09 07:27:09 | 24743 | E | +1 | +1 | BLOCK vr1.651 | PASS state+1 | BLOCK | -
2026-11-09 08:22:08 | 24754 | E | -1 | -1 | PASS vr1.299 | PASS state-1 | PASS | TAKEN
2026-11-09 08:24:32 | 24755 | E | -1 | -1 | PASS vr1.266 | PASS state-1 | PASS | -
```
##### trading date 20261110: 12 eligible London signals listed (the date has 57 base signals in all sessions; the other 45 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_hma_turn (value) | ALL | TAKEN
2026-11-10 03:17:49 | 25006 | E | +1 | +1 | PASS vr1.178 | BLOCK state-1 | BLOCK | -
2026-11-10 03:29:42 | 25007 | E | -1 | -1 | PASS vr1.151 | PASS state-1 | PASS | TAKEN
2026-11-10 03:39:18 | 25008 | E | -1 | -1 | PASS vr1.154 | PASS state-1 | PASS | -
2026-11-10 04:00:06 | 25009 | E | -1 | -1 | PASS vr1.196 | PASS state-1 | PASS | -
2026-11-10 05:43:18 | 25016 | E | -1 | -1 | BLOCK vr1.357 | PASS state-1 | BLOCK | -
2026-11-10 05:48:19 | 25017 | E | -1 | -1 | BLOCK vr1.322 | PASS state-1 | BLOCK | -
2026-11-10 05:54:03 | 25018 | E | -1 | -1 | PASS vr1.279 | PASS state-1 | PASS | TAKEN
2026-11-10 06:42:24 | 25020 | E | -1 | -1 | BLOCK vr1.317 | PASS state-1 | BLOCK | -
2026-11-10 06:57:13 | 25022 | E | +1 | +1 | PASS vr1.254 | BLOCK state-1 | BLOCK | -
2026-11-10 07:17:07 | 25023 | E | -1 | -1 | PASS vr1.233 | BLOCK state+1 | BLOCK | -
2026-11-10 07:23:52 | 25024 | E | +1 | +1 | PASS vr1.224 | PASS state+1 | PASS | -
2026-11-10 08:15:35 | 25027 | E | -1 | -1 | PASS vr1.271 | PASS state-1 | PASS | -
```



## FULL-HISTORY TAPE VERIFICATION (EX-LON2, 2026-12-02T17:53:33Z; tape chain on the whole-history rows, 1 lot, in-sample)
MISMATCH, NOT VALID until regenerated (EX-LON2, tape check): the SPEC tables for 20261109 and 20261110 in this pack do NOT match the full-history tape list of LT161. Tape (reference; exact numbers were built on it): 20261030 04:19:26 -1 (+60.0), 08:08:56 -1 (+13.9) [agree]; 20261106 none [agrees]; 20261109 08:07:58 -1 (+60.0) [pack lists 08:22:08]; 20261110 03:39:31 -1 (+60.0) and 06:59:56 +1 (-7.3) [pack lists 03:29:42 and 05:54:03]. The dlt_150 row on the local (Aug-Nov) rebuild differs from the whole-history row, so use the tape times above until the SPEC is regenerated on the whole-history dlt_150 row.
