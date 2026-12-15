# LIVE_FORWARD_SCORER_SCRIPTS_WOPS_v2 (the v1b scorer and the v1b daily check, on one fenced .md page because the mirror carries only .md; the code is EX-GATE's and EX-NYPM's, unchanged; W-OPS did not run or review it)
Save each fenced block under the file name given, in ONE folder (live_forward_scorer_exgate_v1b.py imports daily_forward_check_exnypm_v1b); the sha256 of each saved file must equal the value given. Standard library only. Usage: LIVE_FORWARD_SCORER_EXGATE_v1.md and LIVE_FORWARD_SCORER_EXGATE_v1b.md. This page replaces LIVE_FORWARD_SCORER_SCRIPTS_WOPS_v1.md (which holds the older pair).

## 1. daily_forward_check_exnypm_v1b.py (EX-NYPM; sha256 of the .py file: 7219d33670f6c7ffd70bc3e25db9d7450216eea810a3b91ee5c970e5a042d804)
```python
#!/usr/bin/env python3
"""EX-NYPM reference implementation of DAILY_FORWARD_CHECK_EXNYPM_v1 (standard library only).
usage: daily_forward_check.py LOG.csv [--from 2026-12-10] [--to YYYY-MM-DD] [--session NYAM]
LOG.csv: one row per ENTRY (every entry the relay's strategy sent, flagged or not), columns:
 session,book,side,entry_ns,trading_day,fade(0/1),model_flag(0/1),rule_flag(0/1),outcome_full_stop(0/1),outcome_target(0/1) [,model_odds,dial]
outcome_* = the trade's BARE outcome (as if no cut / half / skip had been applied: exit at its original stop = full stop; exit at its target = target) or, if the live trade was not touched by a manager action, its live exit. Empty outcome = trade still open: excluded from every denominator (counted in 'open')."""
import csv,sys,math,collections,argparse
def wil(k,n,z=1.2816):
    if n==0: return float('nan')
    p=k/n; d=1+z*z/n; c=p+z*z/(2*n); r=z*math.sqrt(p*(1-p)/n+z*z/(4*n*n)); return (c-r)/d
def stats(rows,flagcol):
    N=len(rows); fl=[r for r in rows if r[flagcol]==1]; n=len(fl); fs_all=sum(r['outcome_full_stop'] for r in rows); tg_all=sum(r['outcome_target'] for r in rows)
    k=sum(r['outcome_full_stop'] for r in fl); t=sum(r['outcome_target'] for r in fl); base=fs_all/N if N else float('nan')
    return dict(entries=N,flagged=n,flags_per_100=100*n/N if N else float('nan'),flag_full_stops=k,right=k/n if n else float('nan'),wilson80_lower=wil(k,n),shrunk_k25=(k+25*base)/(n+25) if N else float('nan'),all_full_stops=fs_all,caught=k/fs_all if fs_all else float('nan'),all_targets=tg_all,target_flagged=t,target_share=t/tg_all if tg_all else float('nan'),base_full_stop_rate=base)
def load(path,lo,hi,session):
    rows=[]; openn=0
    for r in csv.DictReader(open(path)):
        if session and r['session']!=session: continue
        if r['trading_day']<lo or (hi and r['trading_day']>hi): continue
        if r['outcome_full_stop']=='' or r['outcome_target']=='': openn+=1; continue
        for c in ('fade','model_flag','rule_flag','outcome_full_stop','outcome_target'): r[c]=int(float(r[c]))
        if 'model_odds' not in r: pass
        rows.append(r)
    return rows,openn
def report(rows,openn,title):
    out=[f'## {title}  (closed entries {len(rows)}, still open {openn})','','| population | row | entries | flagged (per 100) | full-stop share of flagged (a) | Wilson 80% lower | shrunk k 25 | share of all full stops caught (b) | target trades flagged (c) | (c) share | base full-stop rate |','|---|---|---|---|---|---|---|---|---|---|---|']
    for pop,sel in (('non-fade books',[r for r in rows if r['fade']==0]),('fade books (reference)',[r for r in rows if r['fade']==1])):
        if not sel: continue
        a=stats(sel,'rule_flag'); m=stats(sel,'model_flag')
        for nm,s in (('3-minute RULE',a),('MODEL (the pack flag as logged)',m)):
            out.append(f"| {pop} | {nm} | {s['entries']} | {s['flagged']} ({s['flags_per_100']:.1f}) | {s['right']:.3f} | {s['wilson80_lower']:.3f} | {s['shrunk_k25']:.3f} | {s['caught']:.3f} | {s['target_flagged']} of {s['all_targets']} | {s['target_share']:.3f} | {s['base_full_stop_rate']:.3f} |")
        if sel and 'model_odds' in sel[0] and sel[0]['model_odds']!='':
            k=a['flagged']; top=sorted(sel,key=lambda r:-float(r['model_odds']))[:k]; mm=dict(top[0]) if top else {}
            for r in sel: r['_m']=0
            for r in top: r['_m']=1
            s=stats(sel,'_m'); out.append(f"| {pop} | MODEL at the RULE'S COUNT (top-{k} of the logged odds) | {s['entries']} | {s['flagged']} ({s['flags_per_100']:.1f}) | {s['right']:.3f} | {s['wilson80_lower']:.3f} | {s['shrunk_k25']:.3f} | {s['caught']:.3f} | {s['target_flagged']} of {s['all_targets']} | {s['target_share']:.3f} | {s['base_full_stop_rate']:.3f} |")
        out.append(f"| {pop} | VERDICT (a,b better and c not worse, model vs rule, AT THE RULE'S FLAG RATE only when flags per 100 are within 20% of each other) | | | {'better' if m['right']>a['right'] else 'not better'} | | | {'better' if m['caught']>a['caught'] else 'not better'} | | {'not worse' if m['target_share']<=a['target_share'] else 'WORSE'} | |")
    return '\n'.join(out)
if __name__=='__main__':
    ap=argparse.ArgumentParser(); ap.add_argument('log'); ap.add_argument('--from',dest='lo',default='2026-12-10'); ap.add_argument('--to',dest='hi',default=''); ap.add_argument('--session',default='')
    a=ap.parse_args(); rows,o=load(a.log,a.lo,a.hi,a.session); print(report(rows,o,f'forward check {a.lo} .. {a.hi or "today"} {a.session}'))
    by=collections.defaultdict(list)
    for r in rows: by[r['trading_day']].append(r)
    print('\n## per trading day (flags / entries; flagged full stops; flagged targets)\n\n| day | entries | model flags | model flagged full stops | model flagged targets | rule flags | rule flagged full stops | rule flagged targets |\n|---|---|---|---|---|---|---|---|')
    for d in sorted(by):
        x=by[d]; mf=[r for r in x if r['model_flag']]; rf=[r for r in x if r['rule_flag']]
        print(f"| {d} | {len(x)} | {len(mf)} | {sum(r['outcome_full_stop'] for r in mf)} | {sum(r['outcome_target'] for r in mf)} | {len(rf)} | {sum(r['outcome_full_stop'] for r in rf)} | {sum(r['outcome_target'] for r in rf)} |")
```

## 2. live_forward_scorer_exgate_v1b.py (EX-GATE; sha256 of the .py file: d71053d26f4284c79878e4f53125a53159b9ae2eb08b7ed1c6d1058d35551f07)
```python
#!/usr/bin/env python3
"""LIVE FORWARD SCORER (EX-GATE; standard library only; research only). One tool for the real forward test from 2026-12-10.
Reuses EX-NYPM's daily_forward_check_exnypm_v1b.py (same folder; Wilson 80% and shrunk k=25 are the same formulas) and adds the plain (book, side) STATE-TABLE flag.
usage: live_forward_scorer_exgate.py LOG.csv --lookup DIR [--version ALL|FROZEN] [--from YYYY-MM-DD] [--to YYYY-MM-DD] [--session ASIA|NY_AM|NY_PM]
LOG.csv is EITHER
 (A) the relay's ENTRY LOG (one row per entry, flagged or not): session,book,side(LONG/SHORT),entry_ns,trading_day,fade,rule_flag,model_flag,outcome_full_stop,outcome_target [,model_odds]  (see DAILY_FORWARD_CHECK_EXNYPM_v1.md; outcome = the BARE outcome), or
 (B) the PUBLIC LIVE TRADE LOG trades_NQ.csv (columns exit_utc,entry_utc,session,book,book_id,side,lots,entry_price,last_exit_price,exit,points_per_lot,...): only trades the book TOOK are there, so skipped / halved entries are missing and managed exits (Cut, Take, Bell...) have no bare outcome; here outcome_full_stop = 1 if exit == 'Stop' and the loss is at least 95% of the book's original stop (BOOK_STOP below), outcome_target = 1 if exit == 'Target', every other exit word is 'managed' and is EXCLUDED from the denominators and counted. rule_flag is NOT in the public log (the trail side at entry is not logged): without it the rule rows are not printed; log trail_side_3m / rule_flag to get them.
DIR = ENTRY_STATE_TABLE_PARITY_EXGATE_v1 (ASIA/NYAM/NYPM/lookup_ALL.csv, lookup_FROZEN.csv, manifest.json).
"""
import csv,sys,os,math,json,argparse,collections,datetime
sys.path.insert(0,os.path.dirname(os.path.abspath(__file__)))
try:
    import daily_forward_check_exnypm_v1b as DF
    wil=DF.wil
except Exception:
    def wil(k,n,z=1.2816):
        if n==0: return float('nan')
        p=k/n; d=1+z*z/n; c=p+z*z/(2*n); r=z*math.sqrt(p*(1-p)/n+z*z/(4*n*n)); return (c-r)/d
SESDIR={'ASIA':'ASIA','NY_AM':'NYAM','NY_PM':'NYPM'}
BOOK_STOP={'AS-FADE':45,'AS-PNF':45,'AS-RSI':60,'KO-FADE':60,'KO-FIB':30,'KO-RVWB':60,'KO-V3B16':60}   # original stop in points (Asia); NY books not listed: the exit word alone decides
def load_lookup(d,version):
    man=json.load(open(os.path.join(d,'manifest.json'))); L={}
    for ses,sub in SESDIR.items():
        p=os.path.join(d,sub,'lookup_%s.csv'%version)
        if not os.path.exists(p) or not man.get(sub,{}).get('acts'): continue
        X=man[sub]['X_all' if version=='ALL' else 'X_frozen']; N=man[sub]['N_min']; cells={}
        for r in csv.DictReader(open(p)): cells[(r['book'],'LONG' if float(r['side'])>0 else 'SHORT')]=(int(r['n']),float(r['share']))
        L[ses]=(X,N,cells)
    return L
def state_flag(L,ses,book,side):
    if ses not in L: return 0
    X,N,cells=L[ses]; c=cells.get((book,side)); return int(bool(c and c[0]>=N and c[1]>=X))
def tday(utc):   # trading day = ET date of entry + 6 h (input: 'YYYY-MM-DD HH:MM:SS' UTC)
    t=datetime.datetime.strptime(utc[:19],'%Y-%m-%d %H:%M:%S').replace(tzinfo=datetime.timezone.utc)
    try:
        from zoneinfo import ZoneInfo; et=t.astimezone(ZoneInfo('America/New_York'))
    except Exception: et=t-datetime.timedelta(hours=5)
    return (et+datetime.timedelta(hours=6)).strftime('%Y-%m-%d')
def read(path,L,lo,hi,session):
    rows=[]; managed=0; openn=0; rd=csv.DictReader(open(path)); public='exit' in rd.fieldnames and 'outcome_full_stop' not in rd.fieldnames
    for r in rd:
        if session and r['session']!=session: continue
        if public:
            day=tday(r['entry_utc'])
        else: day=r['trading_day']
        if day<lo or (hi and day>hi): continue
        o=dict(session=r['session'],book=r['book'],side=r['side'],day=day,rule_flag=None,model_flag=None)
        if public:
            ex=r['exit']; ppl=float(r['points_per_lot']); stop=BOOK_STOP.get(r['book'])
            if ex=='Stop' and (stop is None or -ppl>=0.95*stop): o['fs']=1; o['tg']=0
            elif ex=='Target': o['fs']=0; o['tg']=1
            else: managed+=1; continue
        else:
            if r.get('outcome_full_stop','')=='' or r.get('outcome_target','')=='': openn+=1; continue
            o['fs']=int(float(r['outcome_full_stop'])); o['tg']=int(float(r['outcome_target']))
            if r.get('rule_flag','')!='': o['rule_flag']=int(float(r['rule_flag']))
            if r.get('model_flag','')!='': o['model_flag']=int(float(r['model_flag']))
        o['state_flag']=state_flag(L,r['session'],r['book'],r['side']); rows.append(o)
    return rows,managed,openn,public
def figs(rows,key):
    N=len(rows); fl=[r for r in rows if r.get(key)==1]; n=len(fl); fs=sum(r['fs'] for r in rows); tg=sum(r['tg'] for r in rows); k=sum(r['fs'] for r in fl); t=sum(r['tg'] for r in fl); base=fs/N if N else float('nan')
    return dict(N=N,n=n,per100=100*n/N if N else float('nan'),k=k,right=k/n if n else float('nan'),lo=wil(k,n),shrunk=(k+25*base)/(n+25) if N else float('nan'),caught=k/fs if fs else float('nan'),t=t,tg=tg,fs=fs,un=(fs-k)/(N-n) if N-n>0 else float('nan'),base=base)
def line(nm,f): return '| %s | %d | %d (%.1f) | %s | %s | %s | %s | %d of %d | %s |'%(nm,f['N'],f['n'],f['per100'],('%.3f'%f['right']) if f['n'] else '-',('%.3f'%f['lo']) if f['n'] else '-',('%.3f'%f['shrunk']),('%.3f'%f['caught']) if f['fs'] else '-',f['t'],f['tg'],('%.3f'%f['un']) if f['N']-f['n']>0 else '-')
def verdict(f,days):
    # sample size for an 80% Wilson half-width of 0.10 at the observed right share, and the days that takes at the flag rate seen so far
    if f['n']==0 or days==0: return 'no flags yet: cannot say; waiting'
    p=min(max(f['right'],0.05),0.95); need=1.2816**2*p*(1-p)/0.10**2; perday=f['n']/days
    return 'flagged so far %d (%.2f per day over %d trading days); about %d flagged entries are needed for an 80%% half-width of 0.10 at right %.2f, so about %d more trading days%s'%(f['n'],perday,days,round(need),p,max(0,math.ceil((need-f['n'])/perday)),' (already enough flags; read the Wilson band)' if f['n']>=need else '')
def main():
    ap=argparse.ArgumentParser(); ap.add_argument('log'); ap.add_argument('--lookup',required=True); ap.add_argument('--version',default='ALL'); ap.add_argument('--from',dest='lo',default='2026-12-10'); ap.add_argument('--to',dest='hi',default=''); ap.add_argument('--session',default=''); a=ap.parse_args()
    L=load_lookup(a.lookup,a.version); rows,managed,openn,public=read(a.log,L,a.lo,a.hi,a.session)
    print('# LIVE FORWARD SCORER: %s, table version %s, window %s .. %s'%(os.path.basename(a.log),a.version,a.lo,a.hi or 'today'))
    print('closed entries %d; managed exits excluded (public log) %d; still open %d; rows are %s'%(len(rows),managed,openn,'PUBLIC LIVE LOG: only trades the book took; the outcome is the live exit word, not the bare outcome' if public else 'ENTRY LOG: bare outcomes'))
    for ses in ('ASIA','NY_AM','NY_PM'):
        S=[r for r in rows if r['session']==ses]
        if not S: continue
        days=sorted(set(r['day'] for r in S)); print('\n## %s: %d closed entries, %d trading days; base full-stop share %.3f'%(ses,len(S),len(days),sum(r['fs'] for r in S)/len(S)))
        print('| row | entries | flagged (per 100) | (a) full-stop share of flagged | Wilson 80% lower | shrunk k=25 | (b) caught | (c) target trades flagged | full-stop share of UNFLAGGED |\n|---|---|---|---|---|---|---|---|---|')
        f=figs(S,'state_flag'); print(line('state table (%s)'%a.version,f))
        if S[0]['rule_flag'] is not None: print(line('3-minute rule',figs(S,'rule_flag')))
        else: print('| 3-minute rule | not logged (needs rule_flag / trail_side_3m per entry) | | | | | | | |')
        if S[0]['model_flag'] is not None: print(line('model (as logged)',figs(S,'model_flag')))
        print('\nTIME TO A READABLE VERDICT (state table): '+verdict(f,len(days)))
        byw=collections.defaultdict(list); byd=collections.defaultdict(list)
        for r in S:
            d=datetime.date.fromisoformat(r['day']); byw[(d-datetime.timedelta(days=d.weekday())).isoformat()].append(r); byd[r['day']].append(r)
        print('\nper week (Monday): entries / flagged / flagged full stops / unflagged full stops')
        for w in sorted(byw): x=byw[w]; fl=[r for r in x if r['state_flag']]; print('- %s: %d / %d / %d / %d'%(w,len(x),len(fl),sum(r['fs'] for r in fl),sum(r['fs'] for r in x if not r['state_flag'])))
        print('\nper day: entries / flagged / flagged full stops / flagged targets')
        for d in sorted(byd): x=byd[d]; fl=[r for r in x if r['state_flag']]; print('- %s: %d / %d / %d / %d'%(d,len(x),len(fl),sum(r['fs'] for r in fl),sum(r['tg'] for r in fl)))
if __name__=='__main__': main()
```
