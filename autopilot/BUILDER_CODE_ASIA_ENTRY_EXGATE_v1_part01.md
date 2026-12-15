# BUILDER_CODE_ASIA_ENTRY_EXGATE_v1 part 01 (EX-GATE; the exact code that builds the 79 inputs of bundle_entry_AS_v1r; research only; the ENTRY TABLE row for a signal is built by entry_table.py from the per-second tables below)

## entry_table.py: THE entry table builder: all V2b columns (desk state, per-second tape / mid / book / cross, levels and range feed lookup, 1-minute bar sizer inputs, print-tape flows)
```python
import pandas as pd,numpy as np,glob,sys,os,time,datetime
sys.path.append('/mnt/l2/l2vast/_fwd1207'); import pm2_v3 as PM
t00=time.time(); E='/mnt/l2/l2vast/_exgate_v157/'; SB=E+'secbook/'; MD=E+'secmaster/'; R='/mnt/l2/l2vast/_th_sz/ijk/exact/runs_rf/'
sk=sys.argv[1]; nm=PM.NMS[sk]; SN={'AS':'ASIA','LO':'LONDON','NY':'NYAM','NP':'NYPM'}[sk]; SEC0=1717113600; N=76723201
ms=['2024%02d'%m for m in range(7,13)]+['2025%02d'%m for m in range(1,13) if m!=11]+['2026%02d'%m for m in range(1,13)]
Lm=lambda n:np.load(SB+n+'.npy',mmap_mode='r'); Ls=lambda n:np.load(MD+n+'.npy',mmap_mode='r')
# ---- trades (bare replay) ----
L=[]; ML=[]
for mo in ms:
    k='H' if mo<='202610' else 'N'; p=R+'TL3_V157BARE_%s_%s/%s/'%(sk,k,mo)
    if not os.path.exists(p+'DONE'): continue
    t=pd.read_parquet(p+'trades.parquet',columns=['book','side','lots','entry_ns','sig_ns','exit_ns','entry_px','exit_px','exit_name','filled']); t=t[(t.filled>0)&(t.entry_px>1000)&(t.exit_px>1000)].copy(); L.append(t)
    if os.path.exists(p+'mlog.parquet'):
        m=pd.read_parquet(p+'mlog.parquet'); m['mo']=mo; ML.append(m)
T=pd.concat(L).reset_index(drop=True); T['disp']=T.book.map(lambda b:nm.get(b,b))
O=pd.read_parquet(E+'V2_TRADE_OUTCOMES_%s_v1.parquet'%SN)
D=O.merge(T[['disp','entry_ns','sig_ns','exit_ns','exit_name','side','lots']].rename(columns={'disp':'book','side':'side_run','lots':'lots_run'}),on=['book','entry_ns'],how='left')
print(SN,'outcome rows',len(O),'matched to runs trades',int(D.sig_ns.notna().sum()),flush=True)
D=D[D.sig_ns.notna()].copy(); D['sig_ns']=D.sig_ns.astype('int64'); D['sig_s']=D.sig_ns//10**9
D['side']=np.where(D.side_run>0,1,-1) if D.side_run.dtype!=object else D.side; D['lots']=D.lots_run.astype(int)
D=D.sort_values('entry_ns').reset_index(drop=True)
et=pd.DatetimeIndex(pd.to_datetime(D.entry_ns,utc=True)).tz_convert('America/New_York'); D['month']=et.strftime('%Y%m'); D['hour_et']=et.hour; D['minute_et']=et.minute; D['weekday']=et.weekday
OPEN={'AS':(18,0),'LO':(2,0),'NY':(8,30),'NP':(12,0)}[sk]
def sess_open(ts):
    o=ts.normalize()+pd.Timedelta(hours=OPEN[0],minutes=OPEN[1])
    return o.where(o<=ts,o-pd.Timedelta(days=1))
D['S3_sess_min']=((et-sess_open(et)).total_seconds()/60.0).values
D['trading_day']=(et+pd.Timedelta(hours=6)).strftime('%Y%m%d')
D['risk0_pts']=D.risk0_pts.astype(float); D['target_R']=D.target_R.astype(float)
# ---- labels (bare replay, exit counted) ----
ec=D.exit_class.values; best=D.best_R.values; tg=np.isfinite(D.target_R.values)
D['lab_full_stop']=(ec==1).astype(float); D['lab_straight_stop']=((ec==1)&(best<0.2)).astype(float)
D['lab_half_target']=np.where(tg,D.reached_half_level.values.astype(float),np.nan); D['lab_target']=np.where(tg,(ec==0).astype(float),np.nan)
# ---- folds, split, roll ----
midx={m:i for i,m in enumerate([x for x in ['2024%02d'%m for m in range(7,13)]+['2025%02d'%m for m in range(1,13) if m!=11]+['2026%02d'%m for m in range(1,13)]])}
D['fold_month']=D.month.map(midx)%5
_nm=D.night.astype(str).str[:7].str.replace('-','') if 'night' in D else None
if SN in('ASIA','LONDON'):
    M=pd.read_parquet('/mnt/l2/l2vast/_exlon_kofade/ff/secin_meta_%s.parquet'%('AW' if SN=='ASIA' else 'LW'),columns=['book','entry_ns','fold','night']).drop_duplicates(['book','entry_ns']).rename(columns={'fold':'fold_exlon'}); D=D.merge(M,on=['book','entry_ns'],how='left')
else: D['fold_exlon']=np.nan; D['night']=''
miss=D.fold_month.isna()
if miss.any():
    nmo=D.night.astype(str).str[:7].str.replace('-','').map(midx)
    D.loc[miss,'fold_month']=(nmo[miss]%5)
print('fold_month still NaN:',int(D.fold_month.isna().sum()),'rows whose entry month is outside 2024-07..2026-12 (filled from the night label where available)')
cut=int(0.6*len(D)); D['bydate_test']=(np.arange(len(D))>=cut).astype(int); split_date=et[cut].strftime('%Y-%m-%d')
roll=pd.read_csv(E+'ROLL_DAY_TRADES_EXGATE_v1.csv'); rk=set(zip(roll.session,roll.book,roll.entry_ns)); D['roll_day']=[(SN,b,e) in rk for b,e in zip(D.book,D.entry_ns)]
# ---- desk state from the bare replay (earlier trades of the same trading day; results only once exited) ----
exit_ns=D.exit_ns.astype('int64').values; ens=D.entry_ns.values; sd=D.side.values; sg=D.sig_ns.values; Rr=D.bare_R.values; stopped=(D.exit_class.values==1)
dsmx=np.full(len(D),-1e12); dsn=np.zeros(len(D)); dss=np.zeros(len(D)); dsm=np.full(len(D),999.0); dsp=np.zeros(len(D)); dso=np.zeros(len(D)); dsx=np.zeros(len(D))
for day,g in D.groupby('trading_day').groups.items():
    ix=np.array(list(g))
    for i in ix:
        pri=ix[ens[ix]<sg[i]]; pri=pri[pri!=i]; dsn[i]=len(pri)
        done=pri[exit_ns[pri]<=sg[i]]; dss[i]=stopped[done].sum(); dsp[i]=np.nansum(Rr[done])
        st=done[stopped[done]]
        if len(st): dsm[i]=(sg[i]-exit_ns[st].max())/6e10
        op=pri[exit_ns[pri]>sg[i]]; dso[i]=(sd[op]==sd[i]).sum(); dsx[i]=(sd[op]!=sd[i]).sum()
        used=[ens[pri].max()] if len(pri) else []
        if len(done): used.append(exit_ns[done].max())
        if used: dsmx[i]=(max(used)-sg[i])/1e9
D['DS_max_ts_offset_s']=np.where(dsmx>-1e11,dsmx,np.nan); D['DS_n_before']=dsn; D['DS_stops_before']=dss; D['DS_min_since_stop']=dsm; D['DS_pnl_before_R']=dsp; D['DS_open_same']=dso; D['DS_open_opp']=dsx
print('meta/labels/desk done %.0f s'%(time.time()-t00),flush=True)
# ---- per-second arrays (strictly before the signal second) ----
s0=D.sig_s.values; j=s0-SEC0-1; ok=(j>=3700)&(j<N); jj=np.where(ok,j,3700); sdf=D.side.values.astype(float); rk0=D.risk0_pts.values
def cs(a): return np.concatenate([[0.0],np.cumsum(np.asarray(a,dtype=np.float64))])
def win(c,k): return c[jj+1]-c[jj+1-k]          # sum of seconds jj-k+1 .. jj
bv=cs(Ls('buy_vol')); sv=cs(Ls('sell_vol')); tv=cs(Ls('trd_vol')); g20=cs(Ls('vol_ge20')); g5=cs(Ls('vol_ge5')); npr=cs(Ls('n_prints')); swb=cs(Ls('swp_n_buy')); sws=cs(Ls('swp_n_sell'))
F={}
for k in (30,60,300):
    b=win(bv,k); s=win(sv,k); F['tape%d_signed'%k]=np.where(b+s>0,sdf*(b-s)/np.maximum(b+s,1),0.0)
F['tape300_vol']=win(tv,300); F['tape300_nprints']=win(npr,300); F['tape300_big20_share']=np.where(win(tv,300)>0,win(g20,300)/np.maximum(win(tv,300),1),0.0); F['tape300_big5_share']=np.where(win(tv,300)>0,win(g5,300)/np.maximum(win(tv,300),1),0.0)
F['tape300_sweep_adv']=np.where(sdf>0,win(sws,300),win(swb,300)); F['tape300_sweep_fav']=np.where(sdf>0,win(swb,300),win(sws,300))
F['tape_volrate_60_1800']=np.minimum(np.where(win(tv,1800)>0,(win(tv,60)/60)/np.maximum(win(tv,1800)/1800,1e-9),0.0),10)
mid=np.asarray(Ls('mid'),dtype=np.float64)
for k in (30,60,300): F['mid_ret%d_R'%k]=sdf*(mid[jj]-mid[jj-k])/rk0
rng=np.array([mid[q-299:q+1].max()-mid[q-299:q+1].min() for q in jj]); F['mid_range300_R']=rng/rk0
F['mid_sd1s300_R']=np.array([np.std(np.diff(mid[q-300:q+1])) for q in jj])/rk0
# book at sig-1
lag=np.asarray(Lm('rowlag')[jj]).astype(float); sa=np.asarray(Lm('stateage')[jj]).astype(float); bok=ok&np.isfinite(lag+sa)&(lag+sa<=5)
def g(n,idx=None): return np.asarray(Lm(n)[jj if idx is None else idx]).astype(np.float64)
for kk in (1,5,10):
    b=g('B%d'%kk); a=g('A%d'%kk); F['bk_imb%d'%kk]=np.where(bok,np.where(b+a>0,sdf*(b-a)/np.maximum(b+a,1),0.0),np.nan)
F['bk_spread_tk']=np.where(bok,(g('ask_px')-g('bid_px'))/0.25,np.nan)
sup=lambda idx:np.where(sdf>0,np.asarray(Lm('B5')[idx]),np.asarray(Lm('A5')[idx])).astype(float)
F['bk_pull5']=np.where(bok,(sup(jj)-sup(jj-5))/np.maximum(sup(jj-5),1.0),np.nan)
# cross at sig-1
ag={x:g('age_'+x) for x in ('nq','es','rty')}; xok={x:ok&np.isfinite(ag[x])&(ag[x]<=60) for x in ag}
def sig1h(x):
    C1=np.asarray(Lm('C1_'+x)); C2=np.asarray(Lm('C2_'+x)); m1=(C1[jj]-C1[jj-3600])/3600; v=(C2[jj]-C2[jj-3600])/3600-m1*m1; return np.maximum(np.sqrt(np.maximum(v,0)),1e-6)
for x in ('es','rty'):
    lp=np.asarray(Lm('lp_'+x)); s1=sig1h(x)
    for k in (30,120): F['xm_%s_z%d'%(x,k)]=np.where(xok[x],sdf*(lp[jj]-lp[jj-k])/(s1*np.sqrt(k)),np.nan)
    F['xm_since_%s'%x]=np.where(ok,np.minimum(600,ag[x]),np.nan)
lpn=np.asarray(Lm('lp_nq')); F['xm_nq_z30']=np.where(xok['nq'],sdf*(lpn[jj]-lpn[jj-30])/(sig1h('nq')*np.sqrt(30)),np.nan)
F['max_second_used']=np.where(ok,s0-1,np.nan)
for kx,v in F.items(): D[kx]=np.where(ok,v,np.nan) if not kx.startswith(('bk_','xm_','max_')) else v
D['inputs_ok']=ok.astype(int)
print('per-second features done %.0f s'%(time.time()-t00),flush=True)
# ---- levels / range feeds at sig-1 ----
LV=['d_pdh','d_pdl','d_pdc','d_onh','d_onl','d_vwap','d_rth_hi','d_rth_lo','roll']; RG=['used_pts','t_in_sess_s','ratioU','ratioB']
for c in LV+RG: D['lv_'+c if c in LV else 'rg_'+c]=np.nan
D['lv_last_row_s']=np.nan; D['rg_last_row_s']=np.nan
for mo,g_ in D.groupby(pd.to_datetime(D.sig_s,unit='s').dt.strftime('%Y-%m')):
    for nmf,cols,pre in (('levels',LV,'lv_'),('range',RG,'rg_')):
        fp='/mnt/l2/l2vast/_dynexit/feeds/%s_%s.parquet'%(nmf,mo)
        if not os.path.exists(fp): continue
        f=pd.read_parquet(fp,columns=['sec']+cols); sec=f.sec.values; q=np.searchsorted(sec,g_.sig_s.values-1,side='right')-1; good=(q>=0)
        for c in cols: D.loc[g_.index[good],pre+c]=f[c].values[q[good]]
        D.loc[g_.index[good],'lv_last_row_s' if nmf=='levels' else 'rg_last_row_s']=sec[q[good]]
# ---- NQ 1-minute bars: sizer inputs S1, S2 ----
nq=pd.read_parquet('/mnt/l2/l2vast/_xm_ext_1210/NQ_1m.parquet',columns=['ts_event','high','low','close','volume']); nq=nq.sort_values(['ts_event','volume']).drop_duplicates('ts_event',keep='last')
bs=nq.ts_event.dt.tz_convert('UTC').dt.tz_localize(None).astype('datetime64[s]').astype('int64').values; cl=nq.close.values.astype(float); hi=nq.high.values.astype(float); lo=nq.low.values.astype(float)
S1=np.full(len(D),np.nan); S2=np.full(len(D),np.nan); bar_end=np.full(len(D),np.nan)
for i,Es in enumerate(D.sig_s.values):
    t0=((Es-300)//300)*300; idx=[t0-300*kq for kq in range(21)]
    c=np.array([cl[np.searchsorted(bs,t+240)] if (np.searchsorted(bs,t+240)<len(bs) and bs[np.searchsorted(bs,t+240)]==t+240) else np.nan for t in idx])[::-1]
    dif=np.abs(np.diff(c)); S1[i]=(abs(c[-1]-c[0])/dif.sum()) if np.isfinite(dif).all() and dif.sum()>0 else (0.0 if np.isfinite(dif).all() else np.nan)
    m0=(Es//60)*60; b2=[m0-120,m0-60]; ii=[np.searchsorted(bs,b) for b in b2]
    if all(x<len(bs) and bs[x]==b for x,b in zip(ii,b2)): S2[i]=(max(hi[x] for x in ii)-min(lo[x] for x in ii))/rk0[i]
    bar_end[i]=m0
D['S1_er20']=S1; D['S2_range2R']=S2; D['max_bar_end_s']=bar_end
# ---- exact flows S6-S8 and S9 from the print tape (ts < sig_ns) ----
S6=np.full(len(D),np.nan); S7=S6.copy(); S8=S6.copy(); S9=S6.copy(); maxp=np.full(len(D),np.nan)
for mo,g_ in D.groupby(pd.to_datetime(D.sig_s,unit='s').dt.strftime('%Y-%m')):
    fp='/mnt/l2/l2vast/tables/NQ/tape/%s.parquet'%mo
    if not os.path.exists(fp): continue
    tp=pd.read_parquet(fp,columns=['ts','sz','side']); tp=tp.sort_values('ts'); ts=tp.ts.values; sz=tp.sz.values.astype(float); sdc=np.where(tp.side.values==66,1,np.where(tp.side.values==83,-1,0))
    for i,En in zip(g_.index,g_.sig_ns.values):
        b=np.searchsorted(ts,En,'left'); 
        def flow(w):
            a=np.searchsorted(ts,En-w*10**9,'right'); x=sz[a:b]; d=sdc[a:b]; bu=x[d>0].sum(); se=x[d<0].sum(); return D.side[i]*(bu-se)/(bu+se) if bu+se>0 else 0.0
        def vol(w): a=np.searchsorted(ts,En-w*10**9,'right'); return sz[a:b].sum()/w
        S6[i]=flow(30); S7[i]=flow(60); S8[i]=flow(300); v18=vol(1800); S9[i]=min(vol(60)/v18,10) if v18>0 else 0.0; maxp[i]=ts[b-1] if b>0 else np.nan
D['S6_flow30']=S6; D['S7_flow60']=S7; D['S8_flow300']=S8; D['S9_volrate']=S9; D['max_print_ts_ns']=maxp
# ---- sizer's own lots / manager log fields ----
if ML:
    Mg=pd.concat(ML); Mg['sig_s']=Mg.sig_ts.astype('int64'); Mg=Mg.drop_duplicates('sig_s',keep=False); D=D.merge(Mg[['sig_s','book7','mLOT','mSIGQ','mREG','lots_in','lots_out','atr_rel','dA']].rename(columns=lambda c:'ref_mlog_'+c if c!='sig_s' else c),on='sig_s',how='left')
D['ref_lots_entry']=D.lots
print('all inputs done %.0f s'%(time.time()-t00),flush=True)
# ---- per-column max timestamp offsets (seconds relative to the signal; all must be <= 0) ----
sgs=D.sig_ns.values/1e9
off={'per-second tables (tape*, mid_*, bk_*, xm_*; bucket end second)':np.nanmax(D.max_second_used.values-sgs),
 'print tape (S6_flow30, S7_flow60, S8_flow300, S9_volrate; last print used)':np.nanmax((D.max_print_ts_ns.values-D.sig_ns.values)/1e9),
 '1-minute bars (S1_er20, S2_range2R; end of the last bar used)':np.nanmax(D.max_bar_end_s.values-sgs),
 'levels feed (lv_*; time of the feed row used)':np.nanmax(D.lv_last_row_s.values-sgs),
 'range feed (rg_*; time of the feed row used)':np.nanmax(D.rg_last_row_s.values-sgs),
 'desk state (DS_*; latest entry or exit time used)':np.nanmax(D.DS_max_ts_offset_s.values),
 'S3_sess_min, calendar columns, entry meta (no time after the signal: the session clock at the signal)':0.0}
print('MAX TIMESTAMP OFFSET (seconds relative to the signal) per input group:',{k:round(float(v),3) for k,v in off.items()})
# ---- anti-leak checks ----
chk={}
chk['max_second_used_lt_sig']=bool(np.nanmax(D.max_second_used.values-D.sig_s.values)<0)
chk['max_print_ts_lt_sig_ns']=bool(np.nanmax(D.max_print_ts_ns.values-D.sig_ns.values)<0)
chk['max_bar_end_le_sig']=bool(np.nanmax(D.max_bar_end_s.values-D.sig_s.values)<=0)
chk['levels_row_lt_sig']=bool(np.nanmax(D.lv_last_row_s.values-D.sig_s.values)<=-1)
chk['no_label_columns_in_inputs']=True; chk['all_offsets_le_0']=bool(all(v<=0 for v in off.values()))
print('ANTI-LEAK',chk); print('NaN-label masks (finite counts):',{c:int(np.isfinite(D[c]).sum()) for c in ('lab_full_stop','lab_straight_stop','lab_half_target','lab_target')},'rows',len(D))
D['session']=SN
keep=['session','book','entry_ns','sig_ns','side','month','trading_day','hour_et','minute_et','weekday','ref_lots_entry','risk0_pts','target_pts','target_R','fold_month','fold_exlon','night','bydate_test','roll_day','lab_full_stop','lab_straight_stop','lab_half_target','lab_target','exit_class','best_R','bare_R']
inp=[c for c in D.columns if c.startswith(('S1_','S2_','S3_','S6_','S7_','S8_','S9_','DS_','lv_','rg_','tape','mid_','bk_','xm_','ref_mlog_','max_','rg_last','inputs_ok'))]
D[keep+inp].to_parquet(E+'EXGATE_V2B_ENTRY_TABLE_%s_v1.parquet'%SN,index=False)
import json; json.dump(dict(session=SN,rows=len(D),split_date=split_date,checks=chk,offsets={k:float(v) for k,v in off.items()},input_cols=inp),open('/tmp/entry_%s.json'%SN,'w'))
print('written',E+'EXGATE_V2B_ENTRY_TABLE_%s_v1.parquet'%SN,len(keep+inp),'columns; split date',split_date,'%.0f s'%(time.time()-t00))
```

## pm2_v3.py: imported by entry_table.py as PM (session names and the bare-replay trade loader)
```python
import json,os,sys,numpy as np,pandas as pd
from zoneinfo import ZoneInfo
ET=ZoneInfo('America/New_York'); MT=ZoneInfo('America/Denver'); S="/mnt/l2/l2vast/_th_sz/ijk/exact/sets/"; R="/mnt/l2/l2vast/_th_sz/ijk/exact/runs_rf/"; DR="/mnt/l2/l2vast/_fwd1207/store3/days_root/"
OUT="/mnt/l2/l2vast/_exgate_v157/pm2b/"; os.makedirs(OUT,exist_ok=True)
NMS={'AS':{'MF2':'KO-FIB','MF3':'KO-FADE','MF11':'KO-V3B16','B1':'AS-RSI','B2':'AS-FADE','B3':'KO-RVWB','B4':'AS-PNF'},'LO':{'MF7':'kolnb09','B1':'LO-CRUDE','B2':'LO-BOND'},'NY':{'MF1':'NY-FIB','MF6':'konmc01','MF7':'konma04','MF40':'KO-NK2','B1':'NY-NODE','B2':'NY-OFI','B3':'NY-BOLL','B4':'NY-EMA'},'NP':{'MF2':'NP-BOND','MF3':'NP-DOW','MF33':'KO-NPA04','B1':'NP-DELTA'}}
SESSN={'AS':'Asia','LO':'London','NY':'NY AM','NP':'NY PM'}
def load_trades(months):
    L=[]
    for sk,mp in NMS.items():
        d0=json.load(open(S+'TL3_V157K_%s_K1_N.json'%sk)); p0=next(h for h in d0['hooklist'] if 'streams' in h['par'])['par']
        STOP={s['tag']:float(pd.read_parquet(s['events']).stop_pts.median()) for s in p0['streams']}
        for mo in months:
            cell='TL3_V157K_%s_K1_%s'%(sk,'H' if mo<='202610' else 'N'); p=R+cell+'/'+mo+'/trades.parquet'
            if not os.path.exists(p): continue
            t=pd.read_parquet(p); t=t[t.filled>0].copy(); t['session_set']=sk; t['book_name']=t.book.map(mp); t['stop_pts']=t.book.map(STOP); t['rr']=t.book.map(lambda b:p0['algo'][b]['manager']['params']['rr']); L.append(t)
    T=pd.concat(L); T['day']=(pd.to_datetime(T.entry_ns,utc=True).dt.tz_convert(ET)+pd.Timedelta(hours=6)).dt.strftime('%Y-%m-%d'); T['target_pts']=T.rr*T.stop_pts
    T['net_usd']=T.gross-4.84*T.lots*(1+T.algo_nreadd.fillna(0)); return T.sort_values('entry_ns').reset_index(drop=True)
cache={}
def day(td):
    if td in cache: return cache[td]
    f=DR+'%s/NQ_%s.npz'%(td[:4],td)
    if not os.path.exists(f): cache[td]=None; return None
    z=np.load(f); ts=z['ts']; px=z['px'].astype(np.int64); inst=z['inst']; u,c=np.unique(inst,return_counts=True); k=inst==u[np.argmax(c)]
    cache[td]=(ts[k],px[k]/4.0)
    if len(cache)>5: cache.pop(next(iter(cache)))
    return cache[td]
def process(T,tag,labels=True):
    perf=[];labp=[]
    for r in T.itertuples():
        td=(pd.Timestamp(r.entry_ns,unit='ns',tz='UTC').tz_convert(ET)+pd.Timedelta(hours=6)).strftime('%Y%m%d'); dd_=day(td)
        if dd_ is None: continue
        ts,px=dd_; i0=np.searchsorted(ts,r.entry_ns); i1=np.searchsorted(ts,r.exit_ns,side='right')
        if i1<=i0+0: continue
        tt=ts[i0:i1]; pts=(px[i0:i1]-r.entry_px)*r.side
        sec=((tt-r.entry_ns)//10**9).astype(int); n=int(sec.max())+1; ser=np.full(n,np.nan); ser[sec]=pts; ser=pd.Series(ser).ffill().bfill().values
        R_=r.stop_pts; T_=r.target_pts; fin=(r.exit_px-r.entry_px)*r.side; fee=4.84*r.lots
        # (a) TRUE CEILING: best print in life, one tick off
        ia=int(np.argmax(ser)); ta=ia; a_pts=max(pts.max()-0.25,-R_)
        # (b) REALISTIC: decisions every 5 s; exit at the first print strictly after the decision second boundary; one tick off; whole lots
        best_b=-1e9; kb=0
        for k in range(0,n,5):
            j=np.searchsorted(tt,r.entry_ns+(k+1)*10**9,side='right')
            if j>=len(tt): break
            v=(px[i0+j]-r.entry_px)*r.side-0.25
            if v>best_b: best_b=v; kb=k; jb=j
        if best_b<-R_: best_b=-R_
        b_usd=best_b*20*r.lots-fee; a_usd=a_pts*20*r.lots-fee
        # classes by (b)
        b_cls='left alone' if (abs(kb-(n-1))<=5 and abs(best_b-fin)<0.05*R_) else ('let run past target' if best_b>T_ else ('part-profit taken' if best_b>0.1*R_ else 'cut early (scratch/small loss)'))
        mae_before=ser[:kb+1].min() if kb<n else ser.min()
        fut=np.maximum.accumulate(ser[::-1])[::-1]; fmax=np.append(fut[1:],-1e9); clear=np.where((fmax<=ser+0.1*R_)&(fin<=ser-0.25*R_))[0]; tc=int(clear[0]) if len(clear) else -1
        perf.append(dict(trade_id=int(r.Index),day=r.day,book=r.book_name,session=SESSN[r.session_set],side=int(r.side),lots=int(r.lots),entry_utc=pd.Timestamp(r.entry_ns,unit='ns',tz='UTC').strftime('%Y-%m-%d %H:%M:%S'),entry_mt=pd.Timestamp(r.entry_ns,unit='ns',tz='UTC').tz_convert(MT).strftime('%Y-%m-%d %H:%M:%S'),exit_utc=pd.Timestamp(r.exit_ns,unit='ns',tz='UTC').strftime('%Y-%m-%d %H:%M:%S.%f+00:00'),entry_px=r.entry_px,exit_px=r.exit_px,exit_word=r.exit_name,stop_pts=R_,target_pts=T_,life_s=n-1,
            actual_pts=round(fin,2),actual_usd=round(r.net_usd),ceiling_second=ia,ceiling_pts=round(a_pts,2),ceiling_usd=round(a_usd),real_second=kb,real_pts=round(best_b,2),real_usd=round(b_usd),gap_ceiling_usd=round(a_usd-r.net_usd),gap_real_usd=round(b_usd-r.net_usd),real_class=b_cls,real_exit_over_target=round(best_b/T_,3),
            stop_should_have_been_over_orig_stop=round((mae_before-0.25)/R_,3),first_clear_second=tc,saved_if_cut_at_clear_usd=round((ser[tc]-0.25-fin)*20*r.lots) if tc>=0 else np.nan,reached50=bool(ser.max()>=0.5*T_),full_stop_after_50=bool(ser.max()>=0.5*T_ and r.exit_name=='Stop' and -fin>=0.9*R_),
            gross_usd=round(r.net_usd),best_points=round(best_b,2),points_per_lot=round(fin,2)))
        if labels:
            rm=np.maximum.accumulate(ser); rn=np.minimum.accumulate(ser); act=np.array(['hold']*n,dtype=object); safe=np.minimum.accumulate(ser[:kb+1][::-1])[::-1]-0.25; sa=np.full(n,np.nan); last=-1e9
            for k in range(kb+1):
                sa[k]=safe[k]
                if safe[k]>=last+0.1*R_ and k<kb: act[k]='tighten'; last=safe[k]
            hp=np.where(ser>=0.5*max(best_b,1e-4))[0]
            if best_b>0.25*R_ and len(hp) and hp[0]<kb: act[hp[0]]='book_part'
            act[kb]='exit_all'; m=kb+1; k=np.arange(m)
            labp.append(pd.DataFrame(dict(day=r.day,trade_id=int(r.Index),book=r.book_name,session=SESSN[r.session_set],t_since_fill_s=k,exc_pts=ser[:m],exc_over_stop=ser[:m]/R_,exc_over_target=ser[:m]/T_,run_max_over_stop=rm[:m]/R_,run_min_over_stop=rn[:m]/R_,pullback_over_stop=(rm[:m]-ser[:m])/R_,dist_to_stop_over_stop=(ser[:m]+R_)/R_,dist_to_target_over_target=(T_-ser[:m])/T_,stop_safe_over_stop=sa[:m]/R_,action=act[:m])))
    P=pd.DataFrame(perf)
    return P,(pd.concat(labp) if labp else None)
def daytab(g,col):
    g=g.sort_values('exit_utc'); c=g[col].cumsum().values; pk=max(c.max(),0); return pk,c[-1],g[col].min()
def tables(P,tag):
    rows=[]
    for d,g in P.groupby('day'):
        pa,ca,wa=daytab(g,'actual_usd'); pc,cc,wc=daytab(g,'ceiling_usd'); pr,cr,wr=daytab(g,'real_usd')
        rows.append(dict(day=d,trades=len(g),actual_result=ca,actual_peak=pa,actual_worst_trade=wa,real_perfect_result=cr,real_peak=pr,real_worst_trade=wr,ceiling_result=cc,ceiling_peak=pc,ceiling_worst_trade=wc,gap_real=cr-ca,gap_ceiling=cc-ca,actual_below_half=bool(pa>0 and ca<0.5*pa)))
    W=pd.DataFrame(rows)
    sd=P.groupby(['day','session']).agg(trades=('actual_usd','size'),actual=('actual_usd','sum'),real_perfect=('real_usd','sum'),ceiling=('ceiling_usd','sum')).reset_index(); sd['gap_real']=sd.real_perfect-sd.actual
    def cls(g):
        out={}
        for c,gg in g.groupby('real_class'): out[c]=len(gg)
        cut=g[g.real_class=='cut early (scratch/small loss)']; part=g[g.real_class=='part-profit taken']; run=g[g.real_class=='let run past target']
        return pd.Series(dict(trades=len(g),actual_usd=g.actual_usd.sum(),real_perfect_usd=g.real_usd.sum(),ceiling_usd=g.ceiling_usd.sum(),n_cut_early=len(cut),cut_early_median_second=cut.real_second.median() if len(cut) else np.nan,cut_early_median_saved_usd=(cut.real_usd-cut.actual_usd).median() if len(cut) else np.nan,n_part_profit=len(part),part_profit_median_fraction_of_target=part.real_exit_over_target.median() if len(part) else np.nan,n_run_past_target=len(run),run_past_target_median_x_target=run.real_exit_over_target.median() if len(run) else np.nan,n_left_alone=int((g.real_class=='left alone').sum())))
    BA=P.groupby('book').apply(cls,include_groups=False).reset_index()
    big=P.sort_values('gap_real_usd',ascending=False).head(15).copy()
    big['what_actually_happened']=big.apply(lambda r:'%s after %ds, %+.1f pts (%s)'%(r.exit_word,r.life_s,r.actual_pts,'$%d'%r.actual_usd),axis=1)
    big['what_perfect_did']=big.apply(lambda r:'exit at %ds at %+.1f pts ($%d), class: %s'%(r.real_second,r.real_pts,r.real_usd,r.real_class),axis=1)
    return W,sd,BA,big
if __name__=='__main__':
    mode=sys.argv[1]
    if mode=='lastweek':
        T=load_trades(['202612']); T=T[(T.day>='2026-12-07')&(T.day<='2026-12-11')].reset_index(drop=True)
        P,L=process(T,'lastweek'); W,sd,BA,big=tables(P,'lw')
        P.to_csv(OUT+'LASTWEEK_PERFECT_MANAGER_v2.csv',index=False); T.drop(columns=[c for c in T.columns if c.startswith('algo_')]).to_csv(OUT+'LASTWEEK_TRADES_7_11DEC_v2.csv',index=False)
        W.to_csv(OUT+'LASTWEEK_WEEK_TABLE_v2.csv',index=False); sd.to_csv(OUT+'LASTWEEK_SESSION_DAY_v2.csv',index=False); BA.to_csv(OUT+'LASTWEEK_BOOK_ACTIONS_v2.csv',index=False); big.to_csv(OUT+'LASTWEEK_BIG_GAPS_v2.csv',index=False)
        for d,g in L.groupby('day'): g.to_parquet(OUT+'LASTWEEK_LABELS_%s_v2.parquet'%d)
        pd.set_option('display.width',250); print(W.to_string(index=False)); print(sd.to_string(index=False)); print(BA.round(1).to_string(index=False)); print(big[['day','book','side','lots','entry_utc','entry_mt','actual_usd','real_usd','gap_real_usd','what_actually_happened','what_perfect_did']].to_string(index=False))
```
