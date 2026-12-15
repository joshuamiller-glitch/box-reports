# BUILDER_CODE_ASIA_ENTRY_EXGATE_v1 part 03 (EX-GATE; the exact code that builds the 79 inputs of bundle_entry_AS_v1r; research only; the ENTRY TABLE row for a signal is built by entry_table.py from the per-second tables below)

## trail_rule_ref_v2.py: Supertrend trail (bar_s parameter) and the minute-bar aggregator: the trail inputs at 1 / 3 / 5 / 15 minutes
```python
#!/usr/bin/env python3
"""TRAIL RULE reference v2 (bar size is a parameter; 1708Z: rule baseline = 3-minute bars). TRAIL RULE reference (EX-GATE, 15 Dec 2026). Standard library only. ONE stated setting: Supertrend ATR period 70, multiplier 1.5, 1-minute bars; plus a 200-bar simple average of closes.
See autopilot/TRAIL_RULE_RECIPE_EXGATE_v1.md for the recipe. Bars are built from per-second mid prices (O first, H max, L min, C last valid mid inside the UTC clock minute).
Everything is decided from COMPLETED bars: at second t only bars with minute start < floor(t/60)*60 exist."""
import math
ATR_N=70; MULT=1.5; SMA_N=200; RESET_GAP_S=3*3600
class Trail:
    def __init__(s,atr_n=ATR_N,mult=MULT,sma_n=SMA_N,bar_s=60):
        s.n=atr_n; s.m=mult; s.k=sma_n; s.bar_s=bar_s; s.reset()
    def reset(s):
        s.nb=0; s.prev_c=None; s.last_end=None; s.trs=[]; s.atr=None; s.fu=None; s.fl=None; s.trend=0; s.flip_end=None; s.closes=[]; s.csum=0.0; s.line=None; s.sma=None
    def update(s,minute_start,o,h,l,c):
        """feed one COMPLETED bar of s.bar_s seconds; minute_start = bar start in epoch seconds (UTC, multiple of bar_s)."""
        if s.last_end is not None and minute_start-s.last_end>=RESET_GAP_S: s.reset()   # weekend / holiday break: full restart, warm-up again
        end=minute_start+s.bar_s; s.last_end=end; s.nb+=1
        tr=(h-l) if s.prev_c is None else max(h-l,abs(h-s.prev_c),abs(l-s.prev_c)); s.prev_c_old=s.prev_c; s.prev_c=c
        # 200-bar simple average of closes (None until 200 bars)
        s.closes.append(c); s.csum+=c
        if len(s.closes)>s.k: s.csum-=s.closes.pop(0)
        s.sma=(s.csum/s.k) if len(s.closes)==s.k else None
        # Wilder ATR: seed = simple mean of the first n true ranges, then atr=(atr*(n-1)+tr)/n
        if s.atr is None:
            s.trs.append(tr)
            if len(s.trs)<s.n: s.line=None; return
            s.atr=sum(s.trs)/s.n; s.trs=None
            hl2=(h+l)/2.0; s.fu=hl2+s.m*s.atr; s.fl=hl2-s.m*s.atr; s.trend=1 if c>=hl2 else -1; s.flip_end=end   # first state: warm-up bar n
        else:
            s.atr=(s.atr*(s.n-1)+tr)/s.n; hl2=(h+l)/2.0; bu=hl2+s.m*s.atr; bl=hl2-s.m*s.atr
            pc=s.prev_c_old; fu=bu if (bu<s.fu or pc>s.fu) else s.fu; fl=bl if (bl>s.fl or pc<s.fl) else s.fl
            tp=s.trend
            if tp==-1 and c>fu: s.trend=1
            elif tp==1 and c<fl: s.trend=-1
            s.fu,s.fl=fu,fl
            if s.trend!=tp: s.flip_end=end
        s.line=s.fl if s.trend==1 else s.fu
    def read(s,t,mid,risk_pts):
        """readings at second t (epoch s) for price mid: None if warming up."""
        if s.line is None: return None
        d=s.trend*(mid-s.line)
        r=dict(trail_side=s.trend,trail_dist_pts=d,trail_dist_stops=d/risk_pts if risk_pts else float('nan'),secs_since_flip=t-s.flip_end,trail_line=s.line)
        if s.sma is not None: r.update(avg_side=1 if mid>=s.sma else -1,avg_dist_stops=(mid-s.sma)/risk_pts if risk_pts else float('nan'))
        return r
def rule_allows(side,trail_side):
    """NON-fade books: no long while the trail is down, no short while it is up. side +1 long / -1 short; trail_side +1 up / -1 down / 0 or None = warm-up (allowed)."""
    if not trail_side: return True
    return side==trail_side
def bars_from_mid(sec0,mid):
    """yield (minute_start,o,h,l,c) for every clock minute with at least one valid mid (mid>0 and finite); sec0 must be a multiple of 60."""
    n=len(mid); i=0
    while i<n:
        j=min(i+60-(i%60),n); o=h=l=c=None
        for q in range(i,j):
            v=mid[q]
            if v==v and v>0:
                if o is None: o=h=l=v
                else:
                    if v>h:h=v
                    if v<l:l=v
                c=v
        if o is not None: yield (sec0+i-(i%60) if False else sec0+(i//60)*60,float(o),float(h),float(l),float(c))
        i=j

def aggregate_minutes(bm,bo,bh,bl,bc,bar_s):
    """aggregate 1-minute bars (start seconds bm, multiples of 60) into bars of bar_s seconds on UTC multiples of bar_s: O first, H max, L min, C last of the minutes inside; a bar exists if at least one minute exists. Yields (start,o,h,l,c) in time order. A bar is only COMPLETE when the next minute bar is in a later bucket (or at the end of data), so callers must not use the newest yielded bar before its end time."""
    cur=None
    for i in range(len(bm)):
        b=(int(bm[i])//bar_s)*bar_s
        if cur is None or cur[0]!=b:
            if cur is not None: yield tuple(cur)
            cur=[b,float(bo[i]),float(bh[i]),float(bl[i]),float(bc[i])]
        else:
            if bh[i]>cur[2]: cur[2]=float(bh[i])
            if bl[i]<cur[3]: cur[3]=float(bl[i])
            cur[4]=float(bc[i])
    if cur is not None: yield tuple(cur)
```

## trail_read2.py: how the trail inputs, avg_with, atr_rel, with_trail_m / dist_m / flip_m / agree_n were read at the signal second from the per-size trail state (needs the per-size state arrays built by trail_multi.py)
```python
import sys,numpy as np,pandas as pd
E='/mnt/l2/l2vast/_exgate_v157/'; SEC0=1717113600
mid=np.load(E+'secmaster/mid.npy',mmap_mode='r'); N=len(mid)
TR={m:np.load('/tmp/ny/trail_%dm.npz'%m) for m in (1,3,5,15)}
for SN in ('NYAM','NYPM','LONDON','ASIA'):
    D=pd.read_parquet(E+'EXGATE_V2B_ENTRY_TABLE_%s_v1.parquet'%SN,columns=['book','entry_ns','sig_ns','side','risk0_pts','roll_day'])
    t=(D.sig_ns.values//10**9).astype(np.int64); i=t-SEC0; ok=(i>=0)&(i<N); mi=np.where(ok,np.asarray(mid[np.clip(i,0,N-1)]),np.nan); ms=(t//60)*60
    ag=np.zeros(len(D)); nval=np.zeros(len(D))
    for m,Z in TR.items():
        bs=m*60; st=Z['start']; S=Z['S']; idx=np.searchsorted(st+bs,ms,side='right')-1; idx=np.clip(idx,0,len(st)-1)
        r=S[idx]; gapok=(ms-(st[idx]+bs))<=bs+900; v=ok&gapok&~np.isnan(r[:,0])
        D['tr%d_side'%m]=np.where(v,r[:,0],np.nan); D['tr%d_dist_stops'%m]=np.where(v,r[:,0]*(mi-r[:,1])/D.risk0_pts.values,np.nan); D['tr%d_secs_flip'%m]=np.where(v,t-r[:,2],np.nan)
        if m==3: D['avg3_dist_stops']=np.where(v,(mi-r[:,3])/D.risk0_pts.values,np.nan); D['avg3_side']=np.where(v&~np.isnan(r[:,3]),np.sign(mi-r[:,3]),np.nan); D['atr3_rel']=np.where(v,r[:,4]/D.risk0_pts.values,np.nan)
        ag+=np.where(v&(r[:,0]==D.side.values),1,0); nval+=v
    D['trail_agree_n']=ag; D['trail_nvalid']=nval; D['mid_sig']=mi
    D.to_parquet('/tmp/ny/TRAIL_READ2_%s.parquet'%SN); print(SN,len(D),'valid3',int(D.tr3_side.notna().sum()),'valid1',int(D.tr1_side.notna().sum()))
```

## trail_multi.py: builds the per-size trail states (1, 3, 5, 15 minute) from the minute bars of the per-second mid
```python
import sys,time,numpy as np,pandas as pd; sys.path.insert(0,'/tmp/ny')
import importlib.util
sp=importlib.util.spec_from_file_location('tr','/tmp/ny/trail_rule_ref_v2.py'); T=importlib.util.module_from_spec(sp); sp.loader.exec_module(T)
B=np.load('/tmp/ny/bars_nq.npz'); bm,bo,bh,bl,bc=B['m'],B['o'],B['h'],B['l'],B['c']
out={}
for mins in (1,3,5,15):
    bs=mins*60; t0=time.time(); bars=list(T.aggregate_minutes(bm,bo,bh,bl,bc,bs)); a=np.array(bars); tr=T.Trail(bar_s=bs); S=np.full((len(a),6),np.nan)
    for i in range(len(a)):
        tr.update(int(a[i,0]),a[i,1],a[i,2],a[i,3],a[i,4])
        if tr.line is not None: S[i]=[tr.trend,tr.line,tr.flip_end,tr.sma if tr.sma is not None else np.nan,tr.atr,1]
    np.savez('/tmp/ny/trail_%dm.npz'%mins,start=a[:,0],o=a[:,1],h=a[:,2],l=a[:,3],c=a[:,4],S=S); print(mins,'bars',len(a),round(time.time()-t0),flush=True)
```
