# BUILDER_CODE_ASIA_ENTRY_EXGATE_v1 part 02 (EX-GATE; the exact code that builds the 79 inputs of bundle_entry_AS_v1r; research only; the ENTRY TABLE row for a signal is built by entry_table.py from the per-second tables below)

## secmaster.py: builds the per-second NQ master arrays (buy_vol, sell_vol, trd_vol, swp_n_buy/sell, bid3/ask3, mid, ofi1, vol_ge5/20, n_prints, touch sizes) from the 1-second and tape tables
```python
import pandas as pd,numpy as np,glob,os,time
B='/mnt/l2/l2vast/tables/NQ/'; O='/mnt/l2/l2vast/_exgate_v157/secmaster/'; os.makedirs(O,exist_ok=True)
SEC0=1717113600; N=(1793836800-SEC0)+1   # 2024-05-31 .. 2026-11-06
names=['buy_vol','sell_vol','trd_vol','swp_n_buy','swp_n_sell','bid3','ask3','mid','ofi1','vol_ge5','vol_ge20','n_ge20','n_prints','last_off_ms','touch_b','touch_a']
A={n:np.zeros(N,np.float32) for n in names}; A['last_off_ms'][:]=-1
months=sorted(set(os.path.basename(f).split('.')[0].split('__')[0] for f in glob.glob(B+'1s/*.parquet')))
files1=[f for f in sorted(glob.glob(B+'1s/*.parquet')) if os.path.basename(f)[:7]>='2024-05']
filest=[f for f in sorted(glob.glob(B+'tape/*.parquet')) if os.path.basename(f)[:7]>='2024-05']
t0=time.time()
for f in files1:
    x=pd.read_parquet(f,columns=['ts','buy_vol','sell_vol','trd_vol','swp_n_buy','swp_n_sell','bsz1','bsz2','bsz3','asz1','asz2','asz3','mid','ofi1'])
    i=(x.ts.values//10**9-SEC0).astype(np.int64); ok=(i>=0)&(i<N); x=x[ok]; i=i[ok]
    A['buy_vol'][i]=x.buy_vol.values; A['sell_vol'][i]=x.sell_vol.values; A['trd_vol'][i]=x.trd_vol.values
    A['swp_n_buy'][i]=x.swp_n_buy.values; A['swp_n_sell'][i]=x.swp_n_sell.values
    A['bid3'][i]=(x.bsz1+x.bsz2+x.bsz3).values; A['ask3'][i]=(x.asz1+x.asz2+x.asz3).values
    A['touch_b'][i]=x.bsz1.values; A['touch_a'][i]=x.asz1.values
    A['mid'][i]=x.mid.values; A['ofi1'][i]=x.ofi1.values
    print('1s',os.path.basename(f),len(x),'%.0f s'%(time.time()-t0),flush=True)
for f in filest:
    x=pd.read_parquet(f,columns=['ts','sz','instr']); 
    i=(x.ts.values//10**9-SEC0).astype(np.int64); ok=(i>=0)&(i<N); x=x[ok]; i=i[ok]
    sz=x.sz.values.astype(np.float32); off=((x.ts.values%10**9)//10**6).astype(np.float32)
    A['n_prints']+=np.bincount(i,minlength=N).astype(np.float32)
    A['vol_ge5']+=np.bincount(i,weights=sz*(sz>=5),minlength=N).astype(np.float32)
    A['vol_ge20']+=np.bincount(i,weights=sz*(sz>=20),minlength=N).astype(np.float32)
    A['n_ge20']+=np.bincount(i,weights=(sz>=20).astype(np.float32),minlength=N).astype(np.float32)
    np.maximum.at(A['last_off_ms'],i,off)
    print('tape',os.path.basename(f),len(x),'%.0f s'%(time.time()-t0),flush=True)
for n in names: np.save(O+n+'.npy',A[n])
# sweeps list (all, sorted by ts_clear)
sw=pd.concat([pd.read_parquet(f,columns=['ts_clear','ts_done','side_pend','nlev','vol','t_refill_ns']) for f in sorted(glob.glob(B+'sweeps/*.parquet')) if os.path.basename(f)[:7]>='2024-05'])
sw=sw.sort_values('ts_clear'); sw['side']=np.where(sw.side_pend.values=='A',1,-1).astype(np.int8)   # side_pend A = asks cleared (buy sweep)
sw[['ts_clear','ts_done','side','nlev','vol','t_refill_ns']].to_parquet(O+'sweeps.parquet'); print('sweeps',len(sw),'done %.0f s'%(time.time()-t0))
open(O+'META.txt','w').write('SEC0=%d N=%d\n'%(SEC0,N))
```

## xb1.py: builds the secbook arrays (B1/B3/B5/B10, A1..A10 level sums, bid_px/ask_px, mid, micro, state age, row lag)
```python
import pandas as pd,numpy as np,glob,os,time
t0=time.time(); SEC0=1717113600; N=76723201; OUT='/mnt/l2/l2vast/_exgate_v157/secbook/'; os.makedirs(OUT,exist_ok=True)
files=[f for f in sorted(glob.glob('/mnt/l2/l2vast/tables/NQ/1s/*.parquet')) if os.path.basename(f)[:7]>='2024-06']
cols=['ts','age_ns','bid_px','ask_px','mid','micro','bspan_t','aspan_t','swp_n_buy','swp_n_sell','swp_lvl_max','sz_can_b1','sz_can_b23','sz_can_a1','sz_can_a23','sz_add_b1','sz_add_b23','sz_add_a1','sz_add_a23','ofi5']+['bsz%d'%i for i in range(1,11)]+['asz%d'%i for i in range(1,11)]
ST=['B1','B3','B5','B10','A1','A3','A5','A10','bid_px','ask_px','mid','micro','bspan','aspan','dwmc','stateage']   # carried
FL=['swp_n_buy','swp_n_sell','swp_lvl_max','canB','canA','addB','addA','ofi5']                                       # zero where no row
A={k:np.full(N,np.nan,np.float32) for k in ST}; F={k:np.zeros(N,np.float32) for k in FL}
rowsec=np.full(N,-1,np.int8)
for f in files:
    d=pd.read_parquet(f,columns=cols); i=(d.ts.values//10**9-SEC0).astype(np.int64); m=(i>=0)&(i<N); d=d[m]; i=i[m]
    b=[d['bsz%d'%k].values.astype(np.float32) for k in range(1,11)]; a=[d['asz%d'%k].values.astype(np.float32) for k in range(1,11)]
    cb=np.cumsum(b,axis=0); ca=np.cumsum(a,axis=0)
    for nm,k in (('1',0),('3',2),('5',4),('10',9)): A['B'+nm][i]=cb[k]; A['A'+nm][i]=ca[k]
    for k in ('bid_px','ask_px','mid','micro'): A[k][i]=d[k].values
    A['bspan'][i]=d.bspan_t.values; A['aspan'][i]=d.aspan_t.values
    pb1=d.bid_px.values; pa1=d.ask_px.values; mid=d.mid.values
    # contiguous-level depth-weighted mid (levels assumed one tick apart: APPROXIMATE, the table has no price per level)
    off=0.25*np.arange(10)[:,None]; B=np.array(b); Aa=np.array(a)
    num=((pb1[None,:]-off)*B).sum(0)+((pa1[None,:]+off)*Aa).sum(0); den=B.sum(0)+Aa.sum(0)
    A['dwmc'][i]=np.where(den>0,(num/np.maximum(den,1)-mid)/0.25,np.nan)
    A['stateage'][i]=np.clip(d.age_ns.values/1e9,0,1e4)
    F['swp_n_buy'][i]=d.swp_n_buy.values; F['swp_n_sell'][i]=d.swp_n_sell.values; F['swp_lvl_max'][i]=d.swp_lvl_max.values
    F['canB'][i]=d.sz_can_b1.values+d.sz_can_b23.values; F['canA'][i]=d.sz_can_a1.values+d.sz_can_a23.values
    F['addB'][i]=d.sz_add_b1.values+d.sz_add_b23.values; F['addA'][i]=d.sz_add_a1.values+d.sz_add_a23.values; F['ofi5'][i]=d.ofi5.values
    rowsec[i]=1
    print(os.path.basename(f),len(d),'%.0f s'%(time.time()-t0),flush=True)
has=rowsec==1; pos=np.maximum.accumulate(np.where(has,np.arange(N,dtype=np.int64),-1)); lag=(np.arange(N)-pos).astype(np.float32); lag[pos<0]=np.nan
for k in ST:
    v=A[k]; w=np.where(pos>=0,v[np.maximum(pos,0)],np.nan).astype(np.float32); np.save(OUT+k+'.npy',w); A[k]=None
np.save(OUT+'rowlag.npy',lag)
for k in FL: np.save(OUT+k+'.npy',F[k])
print('stage1 done %.0f s'%(time.time()-t0))
```

## xin.py: builds the cross-market arrays (lp_es, lp_rty, lp_nq log prices, C1_ / C2_ running sums, age_*)
```python
import pandas as pd,numpy as np,glob,sys,os,time
sys.path.append('/mnt/l2/l2vast/_fwd1207'); import pm2_v3 as PM
t00=time.time()
R='/mnt/l2/l2vast/_th_sz/ijk/exact/runs_rf/'; SD='/mnt/l2/l2vast/_exgate_v157/state/'; E='/mnt/l2/l2vast/_exgate_v157/'; SB=E+'secbook/'
sk=sys.argv[1]; nm=PM.NMS[sk]; SN={'AS':'ASIA','LO':'LONDON','NY':'NYAM','NP':'NYPM'}[sk]
SEC0=1717113600; N=76723201
cols=['tag','ent','sec','side','z','px','openR','bestR','worstR','pos','q0','risk0','stop','sleft','ce','cd30','cd60','cd300','v30','v300','nsame','z2']
ms=['2024%02d'%m for m in range(7,13)]+['2025%02d'%m for m in range(1,13) if m!=11]+['2026%02d'%m for m in range(1,13)]
L=[]
for mo in ms:
    k='H' if mo<='202610' else 'N'; p=R+'TL3_V157BARE_%s_%s/%s/'%(sk,k,mo)
    if not os.path.exists(p+'DONE'): continue
    t=pd.read_parquet(p+'trades.parquet'); t=t[(t.filled>0)&(t.entry_px>1000)&(t.exit_px>1000)].copy(); L.append(t)
T=pd.concat(L).reset_index(drop=True); T['es']=T.entry_ns//10**9
TT=pd.read_parquet(E+'V2_LABELS_BARE_%s_TRADES.parquet'%SN)[['book','entry_ns','tgt_pts_event']]; TG=TT.set_index(['book','entry_ns']).tgt_pts_event
D=pd.concat([pd.read_csv(f,header=None,names=cols,usecols=[0,1,2,3,5,11]) for f in sorted(glob.glob(SD+'BARE%s_*.csv'%sk))]).drop_duplicates(['tag','ent','sec'])
G={k:g for k,g in D.groupby(['tag','ent'])}
BK=[];EN=[];TW=[];RW=[];TC=[];SDs=[];PN=[];RK=[];TGT=[]
for r in T.itertuples():
    g=None
    for dd in (0,-1,1,-2,2):
        g=G.get((r.book,r.es+dd))
        if g is not None: break
    if g is None: continue
    g=g.sort_values('sec'); px=g.px.values.astype(float); secs=g.sec.values; ent=int(g.ent.values[0]); sd=int(r.side); risk0=float(g.risk0.iloc[0]); ex=len(px)
    if ex<8: continue
    tw=(secs-ent).astype(np.int64)
    if int(tw[-1])<10: continue
    disp=nm.get(r.book,r.book); s=np.arange(0,ex-6); n=len(s)
    BK.append(np.full(n,disp,dtype=object)); EN.append(np.full(n,r.entry_ns)); TW.append(tw[s]); RW.append(s); TC.append(ent+tw[s]); SDs.append(np.full(n,sd,np.int8)); PN.append(sd*(px[s]-r.entry_px)); RK.append(np.full(n,risk0)); TGT.append(np.full(n,TG.get((disp,r.entry_ns),np.nan)))
cat=np.concatenate; bk=cat(BK); en=cat(EN); tw=cat(TW); rw=cat(RW).astype(np.int32); Tc=cat(TC).astype(np.int64); sd=cat(SDs).astype(np.float64); pnl=cat(PN); risk0=cat(RK); tgt=cat(TGT)
O=pd.read_parquet(E+'V2_ODDS_LABELS_%s_v2.parquet'%SN,columns=['book','entry_ns','t_wall','row'])
assert len(O)==len(bk) and (O.entry_ns.values==en).all() and (O.row.values==rw).all() and (O.t_wall.values==tw).all(), 'row set differs from the label rows'
print(SN,'rows',len(bk),'keys match the labels; %.0f s'%(time.time()-t00),flush=True)
j=Tc-1-SEC0; valid=(j>=3700)&(j<N); jj=np.where(valid,j,3700)       # clock - 1 second
Lm=lambda n:np.load(SB+n+'.npy',mmap_mode='r')
def g(n,idx=None): return np.asarray(Lm(n)[jj if idx is None else idx]).astype(np.float64)
nan=np.nan; out={}
# ---------------- BOOK ----------------
lag=g('rowlag'); sa=g('stateage'); since=np.minimum(600,lag+sa); ok=valid&np.isfinite(since)&(since<=5)
def M(x): return np.where(ok,x,nan).astype(np.float32)
B={k:g(k) for k in ('B1','B3','B5','B10','A1','A3','A5','A10')}
for k in (1,3,5,10):
    b=B['B%d'%k]; a=B['A%d'%k]; d=b+a; out['bk_imb%d'%k]=M(np.where(d>0,sd*(b-a)/np.maximum(d,1),0.0))
out['bk_spread_tk']=M((g('ask_px')-g('bid_px'))/0.25); out['bk_micro_tk']=M(sd*(g('micro')-g('mid'))/0.25); out['bk_dwm_contig_tk_APPROX']=M(sd*g('dwmc'))
sup=lambda idx:np.where(sd>0,np.asarray(Lm('B5')[idx]),np.asarray(Lm('A5')[idx])).astype(np.float64)
s0=sup(jj)
for k in (1,5,30):
    sk_=sup(jj-k); out['bk_pull%d'%k]=M((s0-sk_)/np.maximum(sk_,1.0))
def cs(n): return np.cumsum(np.asarray(Lm(n)).astype(np.float64))
for nme,(a_,b_) in {'can':('canB','canA'),'add':('addB','addA')}.items():
    cB=cs(a_); cA=cs(b_)
    for k in (5,30):
        sk_=sup(jj-k); v=np.where(sd>0,cB[jj]-cB[jj-k],cA[jj]-cA[jj-k]); out['bk_%s_need%d'%(nme,k)]=M(v/np.maximum(sk_,1.0))
    del cB,cA
cB=cs('swp_n_buy'); cA=cs('swp_n_sell')
for k in (1,5,30):
    adv=np.where(sd>0,cA[jj]-cA[jj-k],cB[jj]-cB[jj-k]); fav=np.where(sd>0,cB[jj]-cB[jj-k],cA[jj]-cA[jj-k]); out['bk_sweep_adv%d'%k]=M(adv); out['bk_sweep_fav%d'%k]=M(fav)
del cB,cA
out['bk_sweep_lvlmax']=M(g('swp_lvl_max')); out['bk_ofi5']=M(sd*g('ofi5'))
span_sup=np.where(sd>0,g('bspan'),g('aspan'))*0.25; span_opp=np.where(sd>0,g('aspan'),g('bspan'))*0.25
out['bk_cover_stop']=M(np.minimum(1.0,span_sup/np.maximum(pnl+risk0,0.25))); out['bk_cover_target']=M(np.where(np.isfinite(tgt),np.minimum(1.0,span_opp/np.maximum(tgt-pnl,0.25)),nan))
out['bk_span_sup_pts']=M(span_sup); out['bk_span_opp_pts']=M(span_opp); out['bk_since_book']=np.where(valid,since,nan).astype(np.float32); out['bk_ok']=ok.astype(np.int8)
# ---------------- CROSS, second data (ES, RTY, NQ) ----------------
def win(c,k): return np.asarray(Lm(c)[jj])-np.asarray(Lm(c)[jj-k])
sig={};age={};ret={}
for x in ('nq','es','rty'):
    C1=np.asarray(Lm('C1_'+x)); C2=np.asarray(Lm('C2_'+x)); m1=(C1[jj]-C1[jj-3600])/3600; v=(C2[jj]-C2[jj-3600])/3600-m1*m1; sig[x]=np.maximum(np.sqrt(np.maximum(v,0)),1e-6); del C1,C2
    age[x]=g('age_'+x); lp=np.asarray(Lm('lp_'+x))
    for k in (5,30,120,600): ret[(x,k)]=lp[jj]-lp[jj-k]
    del lp
xok={x:valid&np.isfinite(age[x])&(age[x]<=60) for x in age}
def MX(x,v): return np.where(xok[x],v,nan).astype(np.float32)
for x in ('es','rty','nq'):
    for k in (5,30,120,600): out['xm_%s_z%d'%(x,k)]=MX(x,sd*ret[(x,k)]/(sig[x]*np.sqrt(k)))
    out['xm_since_%s'%x]=np.where(valid,np.minimum(600,age[x]),nan).astype(np.float32)
Cne=np.asarray(Lm('Cne')); Cee=np.asarray(Lm('Cee')); beta=(Cne[jj]-Cne[jj-3600])/np.maximum(Cee[jj]-Cee[jj-3600],1e-12); beta=np.clip(beta,-3,3); del Cne,Cee
for k in (30,120): out['xm_nq_minus_es_z%d'%k]=np.where(xok['es']&xok['nq'],sd*(ret[('nq',k)]-beta*ret[('es',k)])/(sig['nq']*np.sqrt(k)),nan).astype(np.float32)
out['xm_beta_nq_es']=np.where(valid,beta,nan).astype(np.float32)
sg=lambda x:np.sign(ret[(x,30)])
den=xok['nq'].astype(float)+xok['es']+xok['rty']; num=np.where(xok['nq'],sg('nq'),0)+np.where(xok['es'],sg('es'),0)+np.where(xok['rty'],sg('rty'),0)
out['xm_agree30']=np.where(xok['es']&xok['nq'],sd*num/np.maximum(den,1),nan).astype(np.float32)
cbv=np.asarray(Lm('CBV')); csv=np.asarray(Lm('CSV')); bvv=cbv[jj]-cbv[jj-300]; svv=csv[jj]-csv[jj-300]; V=bvv+svv
out['xm_es_flow300']=np.where(xok['es'],sd*np.where(V>0,(bvv-svv)/np.maximum(V,1),0.0),nan).astype(np.float32); del cbv,csv
c1=np.asarray(Lm('CP1')); c2=np.asarray(Lm('CP2')); out['xm_lead_lag_es']=np.where(xok['es']&xok['nq'],np.sign((c1[jj]-c1[jj-30])-(c2[jj]-c2[jj-30])),nan).astype(np.float32); del c1,c2
out['xm_es_ok']=xok['es'].astype(np.int8); out['xm_rty_ok']=xok['rty'].astype(np.int8)
print('second-data inputs done %.0f s'%(time.time()-t00),flush=True)
# ---------------- CROSS, 1-minute bars ----------------
tcm=Tc-1
INSTR=['ES','NQ','RTY','YM','6J','ZN','ZB','CL','GC','6E','NKD']
Z={}
for X in INSTR:
    d=pd.read_parquet('/mnt/l2/l2vast/_xm_ext_1210/%s_1m.parquet'%X,columns=['ts_event','close','volume'])
    d['bs']=d.ts_event.dt.tz_convert('UTC').dt.tz_localize(None).astype('datetime64[s]').astype('int64')
    d=d.sort_values(['bs','volume'],ascending=[True,False]).drop_duplicates('bs'); bs=d.bs.values; c=d.close.values.astype(float); c=np.where(c>0,c,np.nan)
    lc=np.log(c); r1=np.zeros(len(c)); r1[1:]=np.diff(lc); gapok=np.r_[False,np.diff(bs)<=300]; r1=np.where(gapok&np.isfinite(r1)&(np.abs(r1)<0.01),r1,0.0)
    C1=np.cumsum(r1); C2=np.cumsum(r1*r1)
    m=np.searchsorted(bs,tcm-60,side='right')-1; mm=np.maximum(m,60); okm=(m>=60)
    sg_=np.sqrt(np.maximum((C2[mm]-C2[mm-60])/60-((C1[mm]-C1[mm-60])/60)**2,0)); sg_=np.maximum(sg_,1e-6)
    ag=np.where(okm,tcm-(bs[mm]+60),nan); out['xm_%s_age_min'%X]=np.minimum(ag,3600).astype(np.float32)
    for w in (1,5,15,60):
        tgt_t=bs[mm]-60*w; mw=np.maximum(np.searchsorted(bs,tgt_t,side='right')-1,0); dev=tgt_t-bs[mw]
        good=okm&(ag<=900)&(dev<=120)&np.isfinite(lc[mm])&np.isfinite(lc[mw])
        z=np.where(good,sd*(lc[mm]-lc[mw])/(sg_*np.sqrt(w)),nan).astype(np.float32); out['xm_%s_m%d'%(X,w)]=z; Z[(X,w)]=z
    print(X,'minute bars done %.0f s'%(time.time()-t00),flush=True)
RS={'ES':1,'YM':1,'RTY':1,'CL':1,'ZN':-1,'ZB':-1,'6J':-1}
def nm_(lst): 
    a=np.vstack(lst); n=np.isfinite(a).sum(0); s=np.where(np.isfinite(a),a,0).sum(0); return np.where(n>0,s/np.maximum(n,1),nan).astype(np.float32)
for w in (5,60):
    out['xm_grp_idx_%d'%w]=nm_([Z[(x,w)] for x in ('ES','YM','RTY')]); out['xm_grp_rate_%d'%w]=-nm_([Z[(x,w)] for x in ('ZN','ZB')]); out['xm_grp_fx_%d'%w]=-Z[('6J',w)]; out['xm_grp_oil_%d'%w]=Z[('CL',w)]
    out['xm_riskon_%d'%w]=nm_([np.sign(Z[(x,w)])*RS[x] for x in RS])
for w in (5,15,60): out['xm_nq_minus_idx_m%d'%w]=(Z[('NQ',w)]-nm_([Z[(x,w)] for x in ('ES','YM','RTY')])).astype(np.float32)
key=pd.DataFrame(dict(session=SN,book=bk,entry_ns=en,t_wall=tw,row=rw,clock_s=Tc))
bkc=[c for c in out if c.startswith('bk_')]; xmc=[c for c in out if c.startswith('xm_')]
pd.concat([key,pd.DataFrame({c:out[c] for c in bkc})],axis=1).to_parquet(E+'EXGATE_V2_BOOK_INPUTS_%s_v1.parquet'%SN)
pd.concat([key,pd.DataFrame({c:out[c] for c in xmc})],axis=1).to_parquet(E+'EXGATE_V2_CROSS_INPUTS_%s_v1.parquet'%SN)
print(SN,'written; book cols',len(bkc),'cross cols',len(xmc),'%.0f s'%(time.time()-t00))
cov={c:float(np.isfinite(out[c]).mean()) for c in bkc+xmc if out[c].dtype!=np.int8}
for c in ('bk_imb5','bk_pull5','bk_cover_stop','xm_es_z30','xm_rty_z30','xm_nq_minus_es_z30','xm_es_flow300','xm_agree30','xm_YM_m5','xm_ZB_m5','xm_riskon_5','xm_riskon_60'): print(c,'non-NaN share %.3f'%cov[c])
```

## feeds_levels.py: levels feed (last, pdh, pdl, pdc, onh, onl, rth_hi, rth_lo, vwap and the d_ distances)
```python
"""W-DYNX8 (runs on server C): session-level feed levels_<YYYY-MM>.parquet in feeds/, from nq10_<YYYY-MM> (NQ 1-s, bin-end stamp, lag 0). Rows: every second with an NQ row (all ET hours: Asia, London, NY AM, NY PM), main + ext files, through the last stored day (2026-11-05).
Globex day = starts 18:00 ET. Columns (points; NQ front-month continuous per the 1-s tables, contract rolls within the month are not adjusted: distances are only valid inside one Globex day, the roll day is flagged roll=1):
 last, pdh pdl pdc (prior trading day RTH 09:30-16:00 ET high/low/close), onh onl (overnight = from 18:00 ET to 09:30 ET, developing until 09:30 then fixed), rth_hi rth_lo (from 09:30 ET, NaN before), vwap (Globex-day causal, second typical price x volume), and distances d_pdh d_pdl d_pdc d_onh d_onl d_vwap = last - level, d_rth_hi d_rth_lo. All causal: a level at sec s uses only seconds <= s."""
import glob,os,numpy as np,pandas as pd
R='/mnt/l2/l2vast/_dynexit/'; F=R+'feeds/'
months=sorted(set(os.path.basename(x)[3:10] for x in glob.glob(R+'tab10/NQ_20??-??*.parquet')))
def load(ym):
    d=pd.concat([pd.read_parquet(x,columns=['ts','bid_px','ask_px','last','hi','lo','vol']) for x in glob.glob(R+f'tab10/NQ_{ym}*.parquet')]); return d.drop_duplicates('ts').sort_values('ts')
prev=None
for ym in months:
    out=F+f'levels_{ym}.parquet'
    d=load(ym)
    if os.path.exists(out) and not os.environ.get('FORCE'): prev=d; continue
    base=pd.concat([prev.tail(300000),d]) if prev is not None else d
    t=pd.to_datetime(base.ts.values,unit='ns',utc=True).tz_convert('America/New_York')
    base=base.assign(last=base['last'].ffill())    # hi/lo stay NaN in seconds without trades (a stale-last fill created false extremes after weekends/gaps)
    g=(t+pd.Timedelta(hours=6)).normalize(); hm=t.hour*100+t.minute
    base['g']=g.values; base['hm']=hm.values; base['cal']=t.normalize().values
    rth=(hm>=930)&(hm<1600)
    day=base[rth].groupby('cal').agg(h=('hi','max'),l=('lo','min'),c=('last','last'))
    cal_sorted=day.index.values
    # prior RTH for each Globex day g: last cal date < RTH date of g (g's RTH is on calendar day = g)
    pr=day.shift(1).rename(columns={'h':'pdh','l':'pdl','c':'pdc'}); pr.index=pr.index
    base=base.merge(pr,left_on='g',right_index=True,how='left')
    base['vwap']=(base['last']*base.vol).groupby(base.g).cumsum()/base.vol.groupby(base.g).cumsum().replace(0,np.nan)
    # overnight: from 18:00 to 09:30 of the Globex day
    on=((hm>=1800)|(hm<930)); b=base.assign(onh_=base.hi.where(on),onl_=base.lo.where(on))
    base['onh']=b.groupby('g').onh_.cummax(); base['onl']=b.groupby('g').onl_.cummin(); base['onh']=base.groupby('g').onh.ffill(); base['onl']=base.groupby('g').onl.ffill()
    r=base.assign(rh=base.hi.where(rth),rl=base.lo.where(rth)); base['rth_hi']=r.groupby('g').rh.cummax(); base['rth_lo']=r.groupby('g').rl.cummin(); base['rth_hi']=base.groupby('g').rth_hi.ffill(); base['rth_lo']=base.groupby('g').rth_lo.ffill()
    o=base[base.ts>=d.ts.iloc[0]].copy()      # ALL hours: Asia, London, NY AM, NY PM
    for c in ('pdh','pdl','pdc','onh','onl','vwap','rth_hi','rth_lo'): o['d_'+c]=o['last']-o[c]
    o['roll']=(np.abs(o['last'].diff())>200).astype(int)
    o.insert(0,'sec',o.ts.values//10**9)
    o[['sec','last','pdh','pdl','pdc','onh','onl','rth_hi','rth_lo','vwap','d_pdh','d_pdl','d_pdc','d_onh','d_onl','d_vwap','d_rth_hi','d_rth_lo','roll']].astype('float32').assign(sec=o.sec.values).to_parquet(out,compression='zstd'); print('levels',ym,len(o),flush=True)
    prev=d
```

## feeds_B.py: range feed (used_pts, t_in_sess_s, ratioU, ratioB with the daily range forecast)
```python
"""W-DYNX8 (server C) orders 1627Z: levels2_<YYYY-MM> (round numbers + prior-week levels) and range_<YYYY-MM> (session range used / forecast), per second, all hours, grid = levels_ seconds (NQ 1-s rows, lag 0, causal).
levels2: r50_up r50_dn r100_up r100_dn = points from last price to the next round number (multiples of 50 / 100) above / below (side-sign in the reader: ahead = up for a long, dn for a short), pwh pwl = prior calendar week's RTH high / low (09:30-16:00 ET, Mon-Fri, previous Globex week; NaN in the first week), d_pwh d_pwl = last - level.
range: sess (0 Asia 18:00-02:00, 1 London 02:00-08:30, 2 NY AM 08:30-12:00, 3 NY PM 12:00-17:00 ET), t_in_sess_s, used_pts (session high - low so far), p0 (price at session start), fcU_pts fcB_pts = expm1(forecast ln-range) x p0 x cal (UW forecast K_U / no-UW benchmark K_B from uw_range_forecast.parquet, strictly out-of-sample from 2025-03-19; cal = causal expanding median over earlier days of realised points / (expm1(K_y) x p0), 1.0 until 20 days: it puts the forecast on this table's high-low definition), ratioU ratioB = used / forecast. Forecast availability: the session's reading is made before the session starts (Asia/London prior close; NY AM 08:30; NY PM 10:00): usable from the session start; +180 s UW lag already inside the file. Rows before 2025-03-19 carry NaN forecasts (used_pts still given)."""
import glob,os,numpy as np,pandas as pd
R='/mnt/l2/l2vast/_dynexit/'; F=R+'feeds/'
FC=pd.read_parquet(R+'uw_range_forecast.parquet').set_index('date'); FC.index=pd.to_datetime(FC.index).date
months=sorted(os.path.basename(x)[7:14] for x in glob.glob(F+'levels_20??-??.parquet'))
# pass 1: daily RTH high/low per Globex date
dl=[]
for ym in months:
    L=pd.read_parquet(F+f'levels_{ym}.parquet',columns=['sec','rth_hi','rth_lo']); et=pd.to_datetime(L.sec.values,unit='s',utc=True).tz_convert('America/New_York')
    L['g']=(et+pd.Timedelta(hours=6)).date if False else (et+pd.Timedelta(hours=6)).normalize().tz_localize(None); dl.append(L.groupby('g').agg(h=('rth_hi','max'),l=('rth_lo','min')))
D=pd.concat(dl).groupby(level=0).agg(h=('h','max'),l=('l','min')); D=D[D.h.notna()]
D['wk']=D.index.to_period('W-SUN'); W=D.groupby('wk').agg(h=('h','max'),l=('l','min')); PW=W.shift(1)
# pass 2
SESS=lambda hm: np.where((hm>=1800)|(hm<200),0,np.where(hm<830,1,np.where(hm<1200,2,np.where(hm<1700,3,-1))))
real={0:[],1:[],2:[],3:[]}; cal={0:[],1:[],2:[],3:[]}
for ym in months:
    out=F+f'range_{ym}.parquet'; out2=F+f'levels2_{ym}.parquet'
    L=pd.read_parquet(F+f'levels_{ym}.parquet',columns=['sec','last']); N=pd.concat([pd.read_parquet(x,columns=['ts','hi','lo']) for x in glob.glob(R+f'tab10/NQ_{ym}*.parquet')]).drop_duplicates('ts').sort_values('ts')
    N['sec']=N.ts//10**9; N=N.drop_duplicates('sec').set_index('sec'); L=L.drop_duplicates('sec').set_index('sec'); N=N.reindex(L.index); sec=L.index.values
    et=pd.to_datetime(sec,unit='s',utc=True).tz_convert('America/New_York'); hm=(et.hour*100+et.minute).values; g=(et+pd.Timedelta(hours=6)).normalize().tz_localize(None)
    last=L['last'].values.astype(float)
    LIGHT=os.path.exists(out) and os.path.exists(out2) and not os.environ.get('FORCE')
    if LIGHT:
        s=SESS(hm); inst_end=pd.DataFrame({'g':g.date,'s':s,'hi':N.hi.values,'lo':N.lo.values,'last':last})[s>=0].groupby(['g','s']).agg(p0=('last','first'),h=('hi','max'),l=('lo','min'))
        for (d_,k),r in inst_end.iterrows():
            if d_ in FC.index:
                y=FC.loc[d_,['AS_y','LO_y','NY_y','NP_y'][k]]
                if np.isfinite(y) and r.h-r.l>0: real[k].append((d_,(r.h-r.l)/(np.expm1(y)*r.p0)))
        print('B light',ym,flush=True); continue
    # levels2
    o2=pd.DataFrame({'sec':sec}); 
    for k in (50,100): o2[f'r{k}_up']=np.ceil(last/k)*k-last; o2[f'r{k}_dn']=last-np.floor(last/k)*k
    wk=g.to_period('W-SUN'); pw=PW.reindex(wk); o2['pwh']=pw.h.values; o2['pwl']=pw.l.values; o2['d_pwh']=last-o2.pwh.values; o2['d_pwl']=last-o2.pwl.values
    o2.astype({c:'float32' for c in o2.columns if c!='sec'}).to_parquet(out2,compression='zstd')
    # range
    s=SESS(hm); gd=np.asarray((g-pd.Timestamp('1970-01-01')).days); inst=pd.Series(np.where(s>=0,gd*10+s,-1)); o=pd.DataFrame({'sec':sec,'sess':s})
    hi=N.hi.values; lo=N.lo.values; df=pd.DataFrame({'i':inst.values,'hi':hi,'lo':lo,'last':last})
    gr=df.groupby('i'); o['used_pts']=(gr.hi.cummax()-gr.lo.cummin()).values; o['p0']=gr['last'].transform('first').values; o['t_in_sess_s']=(df.groupby('i').cumcount().values).astype(float)
    o.loc[s<0,['used_pts','p0','t_in_sess_s']]=np.nan
    # calibration + forecasts per session instance (causal: use instances finished before this one: approximated by day: expanding median of earlier days)
    days=pd.Series(g.date); fU=np.full(len(o),np.nan); fB=np.full(len(o),np.nan)
    inst_end=df.assign(g=g.date,s=s)[s>=0].groupby(['g','s']).agg(p0=('last','first'),h=('hi','max'),l=('lo','min'))
    for (d_,k),r in inst_end.iterrows():
        if d_ in FC.index:
            y=FC.loc[d_,['AS_y','LO_y','NY_y','NP_y'][k]]
            if np.isfinite(y) and r.h-r.l>0: real[k].append((d_,(r.h-r.l)/(np.expm1(y)*r.p0)))
    for k,kn in enumerate(['AS','LO','NY','NP']):
        for d_ in sorted(set(g.date)):
            m=(g.date==d_)&(s==k)
            if not m.any() or d_ not in FC.index: continue
            prev=[v for dd,v in real[k] if dd<d_]; c=np.median(prev) if len(prev)>=20 else 1.0
            u=FC.loc[d_,f'{kn}_U']; b=FC.loc[d_,f'{kn}_B']; p0=o.p0.values[m]
            fU[m]=np.expm1(u)*p0*c if np.isfinite(u) else np.nan; fB[m]=np.expm1(b)*p0*c if np.isfinite(b) else np.nan
    o['fcU_pts']=fU; o['fcB_pts']=fB; o['ratioU']=o.used_pts/o.fcU_pts; o['ratioB']=o.used_pts/o.fcB_pts
    o.astype({c:'float32' for c in o.columns if c!='sec'}).to_parquet(out,compression='zstd'); print('B',ym,len(o),flush=True)
```
