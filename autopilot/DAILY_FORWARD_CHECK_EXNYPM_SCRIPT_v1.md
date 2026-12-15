# DAILY_FORWARD_CHECK_EXNYPM_SCRIPT_v1 (the script code/daily_forward_check_exnypm.py of EX-NYPM, put on a page by W-OPS because the mirror carries only .md pages; the code is EX-NYPM's, unchanged; W-OPS did not run or review it; sha256 of the .py file: f1975813dd34a5d0b9b99f72522f44cb695e6c196563a31d3ee0e27b7bdd1f57)
Save the fenced block below as daily_forward_check_exnypm.py; the sha256 of the saved file must equal the value above. Standard library only. See DAILY_FORWARD_CHECK_EXNYPM_v1.md for how it is used.
```python
#!/usr/bin/env python3
"""EX-NYPM reference implementation of DAILY_FORWARD_CHECK_EXNYPM_v1 (standard library only).
usage: daily_forward_check.py LOG.csv [--from 2026-12-10] [--to YYYY-MM-DD] [--session NYAM]
LOG.csv: one row per ENTRY (every entry the relay's strategy sent, flagged or not), columns:
 session,book,entry_ns,trading_day,fade(0/1),model_flag(0/1),rule_flag(0/1),outcome_full_stop(0/1),outcome_target(0/1) [,model_odds,dial]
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
