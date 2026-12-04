# KO_PACK_NFAx1: NFA = NY AM early-open INVERSE momentum-vote cell on fixed-brick RENKO bars (row frenko_28, brick = round(28 x range scale) ticks, reversal brick/2, trigger trig_momentum_mvote v3of5 {"scale": 1.0, "thr": 0.25} INVERTED, filter B_hma_turn, bracket e_t120_s120_T0_cd5 = target 120 / stop 120 points, entries 09:30-10:30 ET only, no L2) at 1 lot, key gA50K90 - build pack (EX-GATE 18:22Z; research only; exact engine; VERIFIED: corrected-scale bars rebuilt, 1,056 of 1,056 stored events reproduced)

## VERIFICATION (answer first)
VERIFIED: rebuilt the corrected-scale renko bars (frenko_28, 2025-11..2026-10) from the tape on the box with the live brick rule and the corrected stats table (stats_day_fix2 937 days / stats_sess_fix2); the NFA events re-run on them reproduce 1,056 of 1,056 stored events (ts exact, every month 2023-04..2026-11, 0 stored events missing) in the 09:30:00-10:29:59 ET entry window; 9 extra rebuilt events all stamped 10:30:05-10:30:47 ET = just outside the window (the cell's window ends at 10:30:00). Month-by-month (stored / rebuilt / exact / stored-only / rebuilt-only):
  month  stored  rebuilt  exact  stored_only  rebuilt_only
2023-04      18       18     18            0             0
2023-05      20       20     20            0             0
2023-06      19       19     19            0             0
2023-07      19       19     19            0             0
2023-08      24       24     24            0             0
2023-09      22       22     22            0             0
2023-10      23       24     23            0             1
2023-11      16       16     16            0             0
2023-12      18       18     18            0             0
2024-01      22       23     22            0             1
2024-02      18       18     18            0             0
2024-03      19       20     19            0             1
2024-04      22       22     22            0             0
2024-05      17       17     17            0             0
2024-06      19       19     19            0             0
2024-07      27       27     27            0             0
2024-08      22       22     22            0             0
2024-09      23       23     23            0             0
2024-10      24       24     24            0             0
2024-11      21       21     21            0             0
2024-12      23       23     23            0             0
2025-01      23       24     23            0             1
2025-02      22       22     22            0             0
2025-03      30       31     30            0             1
2025-04      41       42     41            0             1
2025-05      22       22     22            0             0
2025-06      19       19     19            0             0
2025-07      19       20     19            0             1
2025-08      23       23     23            0             0
2025-09      25       25     25            0             0
2025-10      29       29     29            0             0
2025-11      29       29     29            0             0
2025-12      22       22     22            0             0
2026-01      30       30     30            0             0
2026-02      45       45     45            0             0
2026-03      27       27     27            0             0
2026-04      18       19     18            0             1
2026-05      33       33     33            0             0
2026-06      43       44     43            0             1
2026-07      31       31     31            0             0
2026-08      21       21     21            0             0
2026-09      23       23     23            0             0
2026-10      31       31     31            0             0
2026-11      14       14     14            0             0
Corrected scale: the scale table that sets the brick is the per-day median of the prior 20 trading-day ranges (build_month.scales); the corrected table stats_day_fix2 (937 days; the stored stats_day has 812 days) changes the brick size only from 2025-11 on: the 202501 / 202509 / 202510 rebuilt bars are identical to the stored ones (same bar count and every known_ts).

## FACTS
- Cell: HF cell NFA (set TL3_HF_NFA, event file HF_NFA.parquet 1,056 events 2023-04-04..2026-11-13 at 1 lot, stop 120 / target 120), session NY AM only (sess code 3), entries 09:30:00-10:29:59 ET, no L2 (trigger and filter read bar OHLC / delta only).
- Exact-engine results on v102c: x1 gA50K90 DD -1.8k, ww +2.0k, income +0.2%, luck 30 / 30 / 27 (v102c / v96 / v93), held-out 7/7, WF 145.4 (base 134.7); on v105 (EX-FIT R495 gates): held-out 7/6..8/8, nested ratio 1.005 (no OOS selection gain). Forward 11-16..12-02: 23 trades, NY forward base -12,863 -> +731 (delta +13,594), DD 24.9k -> 15.0k; one regime, 13 days.
- Events: ts = signal-bar close + 1 s; history and forward events come from the same builder (code/hf ko_eval chain).

## BRACKET AND KEY gA50K90 (plain words)
- Entry: market at the signal bar close + 1 s, 1 lot (sizer 0.30 is inert at 1 lot). Target 120 points and stop 120 points fixed from the fill; session end 12:00 ET = flat. One position at a time, cooldown 5 bars.
- Key gA50K90 (ls_mgr peaklock gb [0.5, 0.9], rr 1.0): ARM at 50% of the target distance = once the best open profit reaches 60 points the manager issues ONE peaklock action: the resting stop is raised to KEEP 90% of the PEAK profit and ratchets with each new peak (stop = entry + 0.9 x peak profit: it sits 10% of the peak under the best price). The TARGET (120 points) is KEPT: no extension, no release. Nothing else (no cut, no trail). Stop and target are two separate resting orders: with this key the locked stop sits (1 - 0.9) x profit under the best price: about 12 points = 48 ticks at the target fill, so the 24-tick double-fill pattern of NMA04 / LNB09 does not occur here.

## LAYERS IT RAN UNDER (exact NY set TL3_EXG_KG6_NFAx1_gA50K90_TG = v102c NY book + MF14)
- Sizer (sizer_hooks thr 0.30, lo 0.5, tags '*'): halves lots when the sizer state is low; INERT at 1 lot.
- Governor (c_gov): gov_book = [MF1, MF6, MF7, MF8, MF11] (NY-FIB, NMC01, NMA04, NMA06, NMD03); rule: 2 or more same-side losses with no evidence -> skip. NFA (MF14) is NOT in gov_book: NOT governed.
- Chop (a) / session stop (sess_stop mode 'opp', n 1, lo 0.5, max_halved 3): lots_tags and count_tags = [MF1, MF6, MF7, MF8, MF11]: NFA is NOT counted and NOT halved by it.
- Stack cap (lay_hooks): tags MF1 MF6 MF7 MF8 MF11 MF14 (NFA included), profit cap 0, LOSS cap 37,964.1 (= the NY base cap x (28 + 1) / 28 for the one extra lot) = session loss stop scaling with lots.
- ec_hooks rules none; ev_panel empty; no zone entry for MF14; stream settings fill 'through', hair 0.5, wait 10, cap [91,636, 27,491].
- NOTE: in the exact set NFA sits OUTSIDE the governor and the chop / session stop; if the live NY AM stack applies skip / halve to every NY book including NFA, the live behaviour differs from the research set.

## BRICK RULE (corrected scale; code verbatim)
Row frenko_28: brick B = max(2, round(28 x S_rng)) price ticks, S_rng = the scale for the trading date (build_month.scales); frenko = (trend brick B, reversal R = max(1, B // 2), open offset 0, wick 0): a brick closes ON the breaching print; in a trend a new brick forms when price moves B ticks beyond the last close; a reversal when price moves R = B/2 against the last close; the reversal brick opens at the last close.
### th_bars/build_month.py scales() and the frenko line (verbatim)
```python
def scales():
    d=pd.read_parquet(BARS+'stats_day.parquet').sort_values('td').reset_index(drop=True)
    s=pd.read_parquet(BARS+'stats_sess.parquet')
    out={'td':d.td.values}
    for c in ('vol','n','dol','rng','rv'):
        x=d[c].values.astype(float); r0=np.median(x[:60]); tr=np.full(len(x),r0)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        out['abs_'+c]=tr; out['s_'+c]=tr/r0
    sv={}
    for code in range(6):
        q=s[s.code==code].set_index('td').vol.reindex(d.td.values)
        x=q.values.astype(float); tr=np.full(len(x),np.nan)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        f=pd.Series(tr).bfill().ffill().values; sv[code]=f
    out['sess_vol']=sv
    return out
def month_trades(ym):
    import datetime as dt
    y,m=int(ym[:4]),int(ym[4:]); a=dt.date(y,m,1)-dt.timedelta(days=3); b=(dt.date(y+(m==12),m%12+1,1))+dt.timedelta(days=2)
...
    for nm,fn in (('renko',lambda B:(B+0,2*B,B,0)),('mrenko',lambda B:(B,B+np.maximum(1,B//2),np.maximum(1,B//2),0)),('urenko',lambda B:(B,B,0*B,0)),
                  ('frenko',lambda B:(B,np.maximum(1,B//2),0*B,0)),('wrenko',lambda B:(B,2*B,B,1))):
        if want(nm):
            for p in GRID[nm]:
                B=np.maximum(2,np.round(p*S['rng'])).astype(np.int64); b,R,O,w=fn(B)
                save(f'{nm}_{p}',k_renko(ts,px,sz,side,iid,key,b,R,O,w,cap*2))
```
### th_bars/kernels.py k_renko (verbatim)
```python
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
```
### th_bars/common.py sessionize (session codes, trading date = ET + 6 h; verbatim)
```python
    idx=pd.DatetimeIndex(ts.astype('datetime64[ns]')).tz_localize('UTC').tz_convert('America/New_York')
    m=(idx.hour*60+idx.minute).values.astype(np.int32)
    code=np.full(len(ts),0,np.int8)
    code[(m>=120)]=1; code[m>=510]=2; code[m>=570]=3; code[m>=720]=4; code[m>=960]=5; code[m>=1080]=0
    sh=(idx+pd.Timedelta(hours=6))
    td=(sh.year*10000+sh.month*100+sh.day).values.astype(np.int64)
    return td,code

```

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py on the rebuilt bars; PASS / BLOCK per filter. The cell only trades entries 09:30:00-10:29:59 ET: rows stamped later are listed by the tool but are OUT OF WINDOW and NOT traded by NFA; the 'TAKEN' flag on those rows is the tool's, not the cell's)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `frenko_28`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 19 eligible NY AM signals listed (the date has 49 base signals in all sessions; the other 30 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-10-30 09:38:17 | 773636 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-10-30 09:43:13 | 773653 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 09:45:43 | 773662 | E | -1 | +1 | PASS state+1 | PASS | -
2026-10-30 09:47:40 | 773670 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 09:50:27 | 773676 | E | -1 | +1 | PASS state+1 | PASS | -
2026-10-30 09:58:46 | 773696 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-10-30 10:03:55 | 773706 | E | +1 | -1 | PASS state-1 | PASS | -
2026-10-30 10:09:47 | 773717 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 10:32:11 | 773755 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-10-30 10:33:00 | 773760 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 10:38:58 | 773777 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-10-30 10:40:47 | 773783 | E | +1 | -1 | PASS state-1 | PASS | -
2026-10-30 10:45:05 | 773796 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-10-30 10:45:43 | 773801 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-10-30 10:48:44 | 773807 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-10-30 11:03:53 | 773831 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 11:04:57 | 773833 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 11:12:57 | 773843 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-10-30 11:37:28 | 773870 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261106: 46 eligible NY AM signals listed (the date has 160 base signals in all sessions; the other 114 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-06 09:30:49 | 776865 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:31:15 | 776870 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 09:32:29 | 776886 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-06 09:32:38 | 776890 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 09:33:33 | 776899 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:33:56 | 776902 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 09:34:26 | 776905 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 09:37:27 | 776930 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:37:36 | 776932 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:38:43 | 776951 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 09:39:18 | 776957 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:00:03 | 777069 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:00:41 | 777073 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-06 10:01:06 | 777077 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:01:23 | 777079 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:06:35 | 777098 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:08:12 | 777108 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:09:34 | 777112 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:11:40 | 777125 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:14:41 | 777141 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-06 10:20:22 | 777170 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:20:29 | 777172 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:20:33 | 777174 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:20:59 | 777176 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:21:58 | 777180 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:22:22 | 777183 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:25:04 | 777195 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:26:42 | 777208 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:27:52 | 777213 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 10:43:24 | 777259 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-06 10:50:09 | 777284 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:51:14 | 777286 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 10:51:36 | 777288 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 11:03:16 | 777319 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:09:59 | 777340 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:10:09 | 777343 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:12:11 | 777349 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:15:10 | 777357 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-06 11:16:36 | 777362 | E | -1 | +1 | PASS state+1 | PASS | -
2026-11-06 11:17:46 | 777366 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:23:34 | 777383 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 11:28:15 | 777397 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-06 11:38:45 | 777422 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 11:48:44 | 777442 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-06 11:53:26 | 777454 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 11:57:51 | 777457 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261109: 12 eligible NY AM signals listed (the date has 72 base signals in all sessions; the other 60 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-09 09:31:28 | 778695 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-09 09:31:51 | 778701 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-09 10:01:05 | 778804 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-09 10:01:41 | 778806 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-09 10:07:23 | 778820 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-09 10:09:18 | 778825 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 10:10:06 | 778827 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 10:40:36 | 778881 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 10:43:05 | 778887 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 10:45:29 | 778891 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 11:41:37 | 778950 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-09 11:48:30 | 778960 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 20 eligible NY AM signals listed (the date has 76 base signals in all sessions; the other 56 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-10 09:30:42 | 779535 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 09:31:49 | 779540 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 09:37:46 | 779573 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 09:40:26 | 779589 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 09:40:54 | 779593 | E | +1 | -1 | PASS state-1 | PASS | TAKEN
2026-11-10 09:41:25 | 779596 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-10 09:43:40 | 779607 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 09:45:49 | 779617 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-10 09:48:48 | 779627 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 09:51:36 | 779643 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 09:53:03 | 779649 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 10:38:00 | 779778 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 10:55:38 | 779826 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 10:59:15 | 779836 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-10 11:21:03 | 779876 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 11:26:39 | 779885 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 11:28:10 | 779889 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
2026-11-10 11:30:36 | 779893 | E | -1 | +1 | PASS state+1 | PASS | -
2026-11-10 11:34:22 | 779898 | E | -1 | +1 | PASS state+1 | PASS | -
2026-11-10 11:35:37 | 779901 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXG_KG6_NFAx1_gA50K90_TG (Oct) / TL3_FW2_R495_NY_NFA_gA50K90_x1_TG (Nov+), gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 09:38:19 | +1 | 1 | 28745.00 | 09:39:56 | 28801.25 | Stop | 1125
2026-11-06 09:32:31 | -1 | 1 | 27157.75 | 09:32:52 | 27095.75 | Stop | 1240
2026-11-06 10:00:43 | -1 | 1 | 27338.50 | 10:03:14 | 27272.00 | Stop | 1330
2026-11-06 10:14:43 | -1 | 1 | 27301.00 | 10:16:55 | 27244.75 | Stop | 1125
2026-11-09 09:31:30 | -1 | 1 | 27347.75 | 09:33:37 | 27467.25 | Stop | -2390
2026-11-09 10:01:07 | -1 | 1 | 27746.25 | 10:30:31 | 27864.50 | Stop | -2365
2026-11-10 09:40:56 | -1 | 1 | 27789.75 | 09:55:22 | 27908.00 | Stop | -2365
```
### FORWARD 11-16..12-02: 23 trades, net 13594 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-16 09:53:32 | +1 | 1 | 27614.25 | 10:00:05 | 27500.25 | Stop | -2280
2026-11-16 10:18:13 | +1 | 1 | 27425.75 | 10:46:01 | 27483.00 | Stop | 1145
2026-11-17 09:33:30 | +1 | 1 | 27290.00 | 09:42:28 | 27345.50 | Stop | 1110
2026-11-17 10:14:09 | +1 | 1 | 27179.00 | 10:32:35 | 27060.50 | Stop | -2370
2026-11-18 09:30:39 | +1 | 1 | 27237.25 | 09:30:57 | 27302.00 | Stop | 1295
2026-11-18 10:03:11 | -1 | 1 | 27236.50 | 10:05:44 | 27176.25 | Stop | 1205
2026-11-19 09:49:23 | -1 | 1 | 27780.50 | 09:53:56 | 27724.25 | Stop | 1125
2026-11-20 09:30:18 | -1 | 1 | 26272.00 | 09:30:53 | 26212.50 | Stop | 1190
2026-11-20 09:43:10 | +1 | 1 | 26171.00 | 09:45:37 | 26227.00 | Stop | 1120
2026-11-20 09:49:43 | -1 | 1 | 26280.00 | 09:50:05 | 26220.50 | Stop | 1190
2026-11-23 09:39:13 | +1 | 1 | 26674.00 | 09:40:02 | 26560.75 | Stop | -2265
2026-11-23 09:42:50 | +1 | 1 | 26576.00 | 09:43:54 | 26637.00 | Stop | 1220
2026-11-23 10:03:50 | -1 | 1 | 26792.50 | 10:06:14 | 26730.25 | Stop | 1245
2026-11-24 09:34:33 | +1 | 1 | 26259.25 | 09:34:45 | 26324.50 | Stop | 1305
2026-11-24 09:45:13 | -1 | 1 | 26365.75 | 09:51:09 | 26484.00 | Stop | -2365
2026-11-24 09:54:55 | -1 | 1 | 26399.00 | 10:06:07 | 26334.00 | Stop | 1300
2026-11-24 10:10:04 | +1 | 1 | 26316.75 | 10:14:34 | 26387.00 | Stop | 1405
2026-11-26 09:33:33 | -1 | 1 | 26305.00 | 09:48:36 | 26250.25 | Stop | 1095
2026-11-30 09:30:03 | +1 | 1 | 26939.75 | 09:30:39 | 27001.00 | Stop | 1225
2026-11-30 09:54:57 | -1 | 1 | 27045.00 | 09:57:52 | 26989.25 | Stop | 1115
2026-11-30 10:29:02 | +1 | 1 | 26963.75 | 10:37:36 | 27028.75 | Stop | 1300
2026-12-01 10:04:44 | -1 | 1 | 27279.50 | 10:14:14 | 27217.50 | Stop | 1240
2026-12-01 10:21:18 | +1 | 1 | 27201.50 | 10:26:57 | 27259.25 | Stop | 1155
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300 on the corrected bars: trigger trig_momentum_mvote and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row frenko_28, 792662 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-12-02 12:26:18 ET; base LAD_momentum_mvote_v3of5_65625_both_INV; filter set B_hma_turn; mask 524288)
- last PASS signal bar of this run = 792327 (2026-12-01 10:22:47 ET); base signals in eligible Asia bars 18101, pass 5861 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NFA: row frenko_28, trigger trig_momentum_mvote / v3of5 / {"scale": 1.0, "thr": 0.25}, filter set B_hma_turn
#### Trigger: trig_momentum_mvote variant v3of5 {"scale": 1.0, "thr": 0.25} (INVERSE). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_momentum_mvote.py and helpers (verbatim)
import numpy as np, numba as nb, sys, os
_H = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, _H); sys.path.insert(0, os.path.dirname(_H))
from th_swap import iface
import ind
# ---- shared bar-native preparation (identical text in every momentum module; module is self-contained)
# plain variant      : indicator on the raw bars, lengths in BARS.
# '<v>_native' on 'price' bars   : series q = cumsum( dclose/brick * w ), w = clip(ema200(spb)/spb, .25, 4) = speed-weighted brick count
#                                  (fast bricks count more, slow bricks less); h/l carried in the same units; brick = median |dclose| of first 2000 bars.
# '<v>_native' on 'activity' bars: q = cumsum(dclose/ema200-stdev of dclose) (unit-vol series); lengths are CLOCK MINUTES:
#                                  L_bars = round(len*60/median(spb of first 2000 bars)), clipped 2..5000.
# '<v>_native' on 'time' (or other) bars = the plain variant. Native price/activity use the first 2000 bars as warm-up (no signals there).
def _prep(bars, native):
    b = iface.as_arrays(bars); c = b['c']; h = b['h']; l = b['l']; n = len(c)
    attrs = getattr(bars, 'attrs', None) or {}; fam = attrs.get('family', 'time')
    P = dict(h=h, l=l, c=c, start=0, L=lambda x: int(round(x)))
    if not native or fam not in ('price', 'activity'): return P
    m = min(n, 2000)
    if 'spb' in b: spb = np.asarray(b['spb'], float)
    else: spb = np.r_[np.nan, np.diff(b['t_close']) / 1e9]
    ok = np.isfinite(spb) & (spb > 1e-3); med = float(np.median(spb[:m][ok[:m]])) if ok[:m].any() else 1.0
    spb = np.where(ok, spb, med)
    dc = np.r_[0.0, np.diff(c)]
    if fam == 'price':
        a = np.abs(dc[1:m]); a = a[a > 0]; size = float(np.median(a)) if len(a) else 1.0
        w = np.clip(ind.ema(spb, 200) / spb, 0.25, 4.0); k = w / size; Lf = lambda x: int(round(x))
    else:
        s0 = float(np.sqrt(np.mean(dc[1:m] ** 2))) if m > 2 else 1.0; s0 = s0 if s0 > 0 else 1.0
        sg = np.maximum(np.sqrt(ind.ema(dc * dc, 200)), 0.1 * s0); k = 1.0 / sg
        Lf = lambda x: int(min(max(round(x * 60.0 / med), 2), 5000))
    q = np.cumsum(dc * k)
    P.update(h=q + (h - c) * k, l=q - (c - l) * k, c=q, start=m, L=Lf); return P
def _Ln(P, n): return max(P['L'](n), 2)
def _xu(a, lv): p = np.r_[np.nan, a[:-1]]; return (p <= lv) & (a > lv)
def _xd(a, lv): p = np.r_[np.nan, a[:-1]]; return (p >= lv) & (a < lv)
def _ffill(L, S):
    ev = np.where(L, 1, np.where(S, -1, 0)).astype(np.int8); ix = np.where(ev != 0, np.arange(len(ev)), -1)
    ix = np.maximum.accumulate(ix); return np.where(ix >= 0, ev[np.maximum(ix, 0)], 0).astype(np.int8)
def _lvlstate(x, hi, lo): return np.where(x > hi, 1, np.where(x < lo, -1, 0)).astype(np.int8)
def _vsig(c, W):
    """sample std of the last W close diffs incl. current (cumsum form, as m7)."""
    d = np.r_[0.0, np.diff(c)]; cs = np.cumsum(d); cs2 = np.cumsum(d * d); o = np.full(len(c), np.nan)
    if len(c) > W + 1:
        s1 = cs[W:] - cs[:-W]; s2 = cs2[W:] - cs2[:-W]; mean = s1 / W
        o[W:] = np.sqrt(np.maximum(s2 - W * mean * mean, 0.0) / (W - 1))
    return o
def _go(bars, params):
    p = dict(DEFAULTS); p.update(params); var = p['variant']; nat = var.endswith('_native'); base = var[:-7] if nat else var
    P = _prep(bars, nat); Lg, Sg, st = _core(P, p, base); s = P['start']
    Lg = np.asarray(Lg, bool).copy(); Sg = np.asarray(Sg, bool).copy(); st = np.asarray(st, np.int8).copy()
    Lg[:s] = False; Sg[:s] = False; st[:s] = 0
    return Lg, Sg, st
def signal_fn(bars, params):
    Lg, Sg, _ = _go(bars, params); return ind.to_frame(Lg, Sg, iface.as_arrays(bars)['t_close'])
def state_fn(bars, params): return _go(bars, params)[2]
def _grid(base, native_too=True):
    g = {}
    for k, v in base.items():
        g[k] = v
        if native_too: g[k + '_native'] = [dict(x) for x in v]
    return g
FAMILY = 'momentum'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
"""Momentum vote (M7 generalised). For lookbacks b*scale (base 15,30,60,120,240 bars; on 'activity' native = clock minutes): z=(C[i]-C[i-L])/(sigma*sqrt(L)),
sigma = sample std of last max(L,120) close diffs; vote +1 z>=thr, -1 z<=-thr; event when net count first reaches +/-votes. Variants v4of5 (live), v3of5, v5of5. Axes scale x thr."""
NAME = 'mvote'; DEFAULTS = dict(variant='v4of5', scale=1.0, thr=0.5)
_S = (0.25, 0.5, 1.0, 2.0); _T = (0.25, 0.5, 1.0)
GRID = _grid({v: [dict(scale=s, thr=t) for s in _S for t in _T] for v in ('v4of5', 'v3of5', 'v5of5')})
GRID_AXES = ('scale', 'thr')
_BASE = (15, 30, 60, 120, 240); _WMIN = 120
@nb.njit(cache=True)
def _cnt(c, look, wmin, thr):
    n = len(c); out = np.zeros(n, np.int8); d = np.zeros(n); d[1:] = c[1:] - c[:-1]
    cs = np.cumsum(d); cs2 = np.cumsum(d * d)
    for i in range(n):
        k = 0
        for L in look:
            W = max(L, wmin)
            if i <= max(L, W): continue
            s1 = cs[i] - cs[i - W]; s2 = cs2[i] - cs2[i - W]; mean = s1 / W; ss = s2 - W * mean * mean
            if ss < 0: ss = 0.0
            sg = np.sqrt(ss / (W - 1))
            if sg <= 0: continue
            z = (c[i] - c[i - L]) / (sg * np.sqrt(L))
            if z >= thr: k += 1
            elif z <= -thr: k -= 1
        out[i] = k
    return out
def _core(P, p, base):
    votes = {'v4of5': 4, 'v3of5': 3, 'v5of5': 5}[base]
    look = np.asarray([max(P['L'](b * p['scale']), 2) for b in _BASE], np.int64)
    k = _cnt(np.ascontiguousarray(P['c']), look, _WMIN, float(p['thr'])); pk = np.r_[0, k[:-1]]
    return (k >= votes) & (pk < votes), (k <= -votes) & (pk > -votes), np.where(k >= votes, 1, np.where(k <= -votes, -1, 0)).astype(np.int8)

```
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 19. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_hma_turn | module side | trade side | bits (word & mask == mask) L,S
792268 | 2026-12-01 09:40:48 | 27185.75 | 27185.75 | 27170.00 | 27170.00 | 1699 | -11 | 0 | 27205.56 | 18.141 | 20.763 | 21.387 | 0.874 | 0.848 | 1 | 0 | 0 | L1S0
792269 | 2026-12-01 09:41:17 | 27170.00 | 27185.75 | 27170.00 | 27185.75 | 1321 | 33 | 0 | 27205.42 | 17.970 | 20.713 | 21.380 | 0.868 | 0.841 | 1 | 0 | 0 | L1S0
792270 | 2026-12-01 09:41:57 | 27185.75 | 27217.50 | 27185.75 | 27217.50 | 1994 | 146 | 0 | 27205.43 | 18.955 | 20.823 | 21.392 | 0.910 | 0.886 | 1 | 0 | 0 | L1S0
792271 | 2026-12-01 09:42:15 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 862 | 76 | 0 | 27205.44 | 18.726 | 20.772 | 21.385 | 0.901 | 0.876 | 1 | 0 | 0 | L1S0
792272 | 2026-12-01 09:43:41 | 27201.75 | 27217.50 | 27201.75 | 27217.50 | 3352 | -26 | 0 | 27205.53 | 18.513 | 20.722 | 21.378 | 0.893 | 0.866 | 1 | 0 | 0 | L1S0
792273 | 2026-12-01 09:44:52 | 27217.50 | 27249.25 | 27217.50 | 27249.25 | 2922 | 288 | 0 | 27205.92 | 19.459 | 20.832 | 21.391 | 0.934 | 0.910 | 1 | 0 | 0 | L1S0
792274 | 2026-12-01 09:46:17 | 27249.25 | 27281.00 | 27249.25 | 27281.00 | 4509 | 399 | 0 | 27207.07 | 20.337 | 20.942 | 21.404 | 0.971 | 0.950 | 1 | 1 | -1 | L1S0
792275 | 2026-12-01 09:46:21 | 27281.00 | 27281.00 | 27265.25 | 27265.25 | 820 | -288 | 0 | 27207.27 | 20.009 | 20.890 | 21.397 | 0.958 | 0.935 | 1 | 0 | 0 | L1S0
792276 | 2026-12-01 09:47:46 | 27265.25 | 27265.25 | 27233.50 | 27233.50 | 4462 | -390 | 0 | 27207.91 | 20.848 | 20.998 | 21.410 | 0.993 | 0.974 | 1 | 0 | 0 | L1S0
792277 | 2026-12-01 09:47:51 | 27233.50 | 27249.25 | 27233.50 | 27249.25 | 282 | 86 | 0 | 27207.95 | 20.484 | 20.946 | 21.403 | 0.978 | 0.957 | 1 | 0 | 0 | L1S0
792278 | 2026-12-01 09:48:10 | 27249.25 | 27281.00 | 27249.25 | 27281.00 | 791 | 147 | 0 | 27208.14 | 21.288 | 21.054 | 21.416 | 1.011 | 0.994 | 1 | 1 | -1 | L1S0
792279 | 2026-12-01 09:48:46 | 27281.00 | 27312.75 | 27281.00 | 27312.75 | 1923 | 219 | 0 | 27208.83 | 22.036 | 21.161 | 21.429 | 1.041 | 1.028 | 1 | 0 | 0 | L1S0
792280 | 2026-12-01 09:49:21 | 27312.75 | 27344.50 | 27312.75 | 27344.50 | 2125 | 155 | 0 | 27209.83 | 22.729 | 21.267 | 21.442 | 1.069 | 1.060 | 1 | 0 | 0 | L1S0
792281 | 2026-12-01 09:50:18 | 27344.50 | 27344.50 | 27328.75 | 27328.75 | 3193 | -129 | 0 | 27211.32 | 22.231 | 21.212 | 21.435 | 1.048 | 1.037 | 1 | 0 | 0 | L1S0
792282 | 2026-12-01 09:50:54 | 27328.75 | 27344.50 | 27328.75 | 27344.50 | 1721 | 5 | 0 | 27212.14 | 21.768 | 21.157 | 21.428 | 1.029 | 1.016 | 1 | 0 | 0 | L1S0
792283 | 2026-12-01 09:51:04 | 27344.50 | 27344.50 | 27328.75 | 27328.75 | 456 | -26 | 0 | 27212.34 | 21.338 | 21.103 | 21.421 | 1.011 | 0.996 | 1 | 0 | 0 | L1S0
792284 | 2026-12-01 09:51:20 | 27328.75 | 27344.50 | 27328.75 | 27344.50 | 520 | 22 | 0 | 27212.59 | 20.939 | 21.049 | 21.413 | 0.995 | 0.978 | 1 | 0 | 0 | L1S0
792285 | 2026-12-01 09:51:37 | 27344.50 | 27344.50 | 27328.75 | 27328.75 | 542 | -40 | 0 | 27212.83 | 20.568 | 20.996 | 21.406 | 0.980 | 0.961 | 1 | 0 | 0 | L1S0
792286 | 2026-12-01 09:54:32 | 27328.75 | 27344.50 | 27328.75 | 27344.50 | 5803 | 15 | 0 | 27215.49 | 20.224 | 20.944 | 21.399 | 0.966 | 0.945 | 1 | 0 | 0 | L1S0
792287 | 2026-12-01 09:55:55 | 27344.50 | 27376.25 | 27344.50 | 27376.25 | 3264 | 242 | 0 | 27217.24 | 21.047 | 21.052 | 21.412 | 1.000 | 0.983 | 1 | 0 | 0 | L1S0
792288 | 2026-12-01 09:56:29 | 27376.25 | 27408.00 | 27376.25 | 27408.00 | 2138 | 324 | 0 | 27218.61 | 21.812 | 21.159 | 21.425 | 1.031 | 1.018 | 1 | 0 | 0 | L1S0
792289 | 2026-12-01 09:57:21 | 27408.00 | 27408.00 | 27392.25 | 27392.25 | 2086 | 42 | 0 | 27219.92 | 21.379 | 21.105 | 21.418 | 1.013 | 0.998 | 1 | 0 | 0 | L1S0
792290 | 2026-12-01 09:57:56 | 27392.25 | 27408.00 | 27392.25 | 27408.00 | 962 | -2 | 0 | 27220.54 | 20.977 | 21.051 | 21.411 | 0.996 | 0.980 | 1 | 0 | 0 | L1S0
792291 | 2026-12-01 09:58:04 | 27408.00 | 27408.00 | 27392.25 | 27392.25 | 366 | -26 | 0 | 27220.77 | 20.604 | 20.998 | 21.404 | 0.981 | 0.963 | 1 | 0 | 0 | L1S0
792292 | 2026-12-01 09:58:08 | 27392.25 | 27408.00 | 27392.25 | 27408.00 | 179 | 27 | 0 | 27220.88 | 20.257 | 20.946 | 21.397 | 0.967 | 0.947 | 1 | 0 | 0 | L1S0
792293 | 2026-12-01 10:00:03 | 27408.00 | 27408.00 | 27392.25 | 27392.25 | 4847 | 201 | 0 | 27223.83 | 19.935 | 20.894 | 21.390 | 0.954 | 0.932 | 1 | 0 | 0 | L1S0
792294 | 2026-12-01 10:00:46 | 27392.25 | 27392.25 | 27360.50 | 27360.50 | 2934 | -204 | 0 | 27225.31 | 20.779 | 21.002 | 21.403 | 0.989 | 0.971 | -1 | 0 | 0 | L0S1
792295 | 2026-12-01 10:02:10 | 27360.50 | 27360.50 | 27328.75 | 27328.75 | 3968 | -380 | 0 | 27226.83 | 21.562 | 21.110 | 21.416 | 1.021 | 1.007 | -1 | 0 | 0 | L0S1
792296 | 2026-12-01 10:02:46 | 27328.75 | 27328.75 | 27297.00 | 27297.00 | 1911 | -255 | 0 | 27227.35 | 22.290 | 21.216 | 21.429 | 1.051 | 1.040 | -1 | 0 | 0 | L0S1
792297 | 2026-12-01 10:03:51 | 27297.00 | 27297.00 | 27265.25 | 27265.25 | 2805 | -135 | 0 | 27227.80 | 22.966 | 21.322 | 21.441 | 1.077 | 1.071 | -1 | 0 | 0 | L0S1
792298 | 2026-12-01 10:04:42 | 27265.25 | 27281.00 | 27265.25 | 27281.00 | 1632 | 44 | 0 | 27228.06 | 22.450 | 21.266 | 21.434 | 1.056 | 1.047 | -1 | 1 | -1 | L0S1
792299 | 2026-12-01 10:05:42 | 27281.00 | 27312.75 | 27281.00 | 27312.75 | 2351 | 159 | 0 | 27228.63 | 23.115 | 21.371 | 21.447 | 1.082 | 1.078 | -1 | 0 | 0 | L0S1
792300 | 2026-12-01 10:05:58 | 27312.75 | 27312.75 | 27297.00 | 27297.00 | 801 | -27 | 0 | 27228.82 | 22.589 | 21.315 | 21.440 | 1.060 | 1.054 | -1 | 0 | 0 | L0S1
792301 | 2026-12-01 10:07:21 | 27297.00 | 27312.75 | 27297.00 | 27312.75 | 4091 | 55 | 0 | 27229.86 | 22.100 | 21.259 | 21.433 | 1.040 | 1.031 | -1 | 0 | 0 | L0S1
792302 | 2026-12-01 10:08:27 | 27312.75 | 27312.75 | 27297.00 | 27297.00 | 2664 | 68 | 0 | 27230.47 | 21.647 | 21.204 | 21.426 | 1.021 | 1.010 | -1 | 0 | 0 | L0S1
792303 | 2026-12-01 10:08:46 | 27297.00 | 27312.75 | 27297.00 | 27312.75 | 725 | -87 | 0 | 27230.65 | 21.225 | 21.149 | 21.419 | 1.004 | 0.991 | 1 | 0 | 0 | L1S0
792304 | 2026-12-01 10:08:52 | 27312.75 | 27312.75 | 27297.00 | 27297.00 | 156 | -2 | 0 | 27230.69 | 20.834 | 21.095 | 21.412 | 0.988 | 0.973 | 1 | 0 | 0 | L1S0
792305 | 2026-12-01 10:09:23 | 27297.00 | 27297.00 | 27265.25 | 27265.25 | 1395 | -229 | 0 | 27230.89 | 21.614 | 21.202 | 21.425 | 1.019 | 1.009 | 1 | 0 | 0 | L1S0
792306 | 2026-12-01 10:09:36 | 27265.25 | 27281.00 | 27265.25 | 27281.00 | 442 | 6 | 0 | 27230.95 | 21.195 | 21.147 | 21.418 | 1.002 | 0.990 | -1 | 1 | -1 | L0S1
792307 | 2026-12-01 10:09:48 | 27281.00 | 27281.00 | 27265.25 | 27265.25 | 333 | 29 | 0 | 27230.99 | 20.806 | 21.093 | 21.410 | 0.986 | 0.972 | -1 | 0 | 0 | L0S1
792308 | 2026-12-01 10:09:56 | 27265.25 | 27281.00 | 27265.25 | 27281.00 | 261 | 23 | 0 | 27231.03 | 20.445 | 21.040 | 21.403 | 0.972 | 0.955 | -1 | 0 | 0 | L0S1
792309 | 2026-12-01 10:10:16 | 27281.00 | 27281.00 | 27265.25 | 27265.25 | 755 | -15 | 0 | 27231.12 | 20.110 | 20.987 | 21.396 | 0.958 | 0.940 | -1 | 0 | 0 | L0S1
792310 | 2026-12-01 10:10:42 | 27265.25 | 27281.00 | 27265.25 | 27281.00 | 972 | 54 | 0 | 27231.26 | 19.798 | 20.935 | 21.389 | 0.946 | 0.926 | -1 | 0 | 0 | L0S1
792311 | 2026-12-01 10:13:21 | 27281.00 | 27281.00 | 27265.25 | 27265.25 | 5345 | 53 | 0 | 27231.90 | 19.509 | 20.883 | 21.382 | 0.934 | 0.912 | -1 | 0 | 0 | L0S1
792312 | 2026-12-01 10:13:48 | 27265.25 | 27265.25 | 27233.50 | 27233.50 | 1400 | -150 | 0 | 27231.96 | 20.383 | 20.991 | 21.395 | 0.971 | 0.953 | -1 | 0 | 0 | L0S1
792313 | 2026-12-01 10:14:20 | 27233.50 | 27233.50 | 27201.75 | 27201.75 | 1748 | -248 | 0 | 27231.85 | 21.195 | 21.099 | 21.408 | 1.005 | 0.990 | -1 | 0 | 0 | L0S1
792314 | 2026-12-01 10:14:51 | 27201.75 | 27201.75 | 27170.00 | 27170.00 | 2155 | -137 | 0 | 27231.52 | 21.949 | 21.206 | 21.421 | 1.035 | 1.025 | -1 | 0 | 0 | L0S1
792315 | 2026-12-01 10:15:00 | 27170.00 | 27185.75 | 27170.00 | 27185.75 | 615 | 3 | 0 | 27231.42 | 21.506 | 21.151 | 21.414 | 1.017 | 1.004 | -1 | -1 | 1 | L0S1
792316 | 2026-12-01 10:15:11 | 27185.75 | 27185.75 | 27170.00 | 27170.00 | 619 | -81 | 0 | 27231.32 | 21.095 | 21.097 | 21.407 | 1.000 | 0.985 | -1 | 0 | 0 | L0S1
792317 | 2026-12-01 10:15:44 | 27170.00 | 27185.75 | 27170.00 | 27185.75 | 1803 | 53 | 0 | 27231.04 | 20.713 | 21.044 | 21.400 | 0.984 | 0.968 | -1 | 0 | 0 | L0S1
792318 | 2026-12-01 10:17:17 | 27185.75 | 27217.50 | 27185.75 | 27217.50 | 4445 | 361 | 0 | 27230.72 | 21.502 | 21.151 | 21.413 | 1.017 | 1.004 | -1 | 0 | 0 | L0S1
792319 | 2026-12-01 10:17:45 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 1336 | 28 | 0 | 27230.63 | 21.091 | 21.097 | 21.406 | 1.000 | 0.985 | 1 | -1 | 1 | L1S0
792320 | 2026-12-01 10:18:01 | 27201.75 | 27217.50 | 27201.75 | 27217.50 | 587 | 41 | 0 | 27230.60 | 20.709 | 21.043 | 21.399 | 0.984 | 0.968 | 1 | 0 | 0 | L1S0
792321 | 2026-12-01 10:20:34 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 6373 | 105 | 0 | 27230.16 | 20.355 | 20.990 | 21.392 | 0.970 | 0.952 | 1 | -1 | 1 | L1S0
792322 | 2026-12-01 10:20:56 | 27201.75 | 27217.50 | 27201.75 | 27217.50 | 1206 | -6 | 0 | 27230.10 | 20.026 | 20.938 | 21.385 | 0.956 | 0.936 | 1 | 0 | 0 | L1S0
792323 | 2026-12-01 10:21:16 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 698 | 2 | 0 | 27230.05 | 19.721 | 20.886 | 21.377 | 0.944 | 0.923 | 1 | -1 | 1 | L1S0
792324 | 2026-12-01 10:21:44 | 27201.75 | 27217.50 | 27201.75 | 27217.50 | 727 | -13 | 0 | 27230.01 | 19.437 | 20.835 | 21.370 | 0.933 | 0.910 | 1 | 0 | 0 | L1S0
792325 | 2026-12-01 10:22:12 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 1021 | -9 | 0 | 27229.95 | 19.174 | 20.784 | 21.363 | 0.923 | 0.898 | 1 | -1 | 1 | L1S0
792326 | 2026-12-01 10:22:25 | 27201.75 | 27217.50 | 27201.75 | 27217.50 | 421 | -61 | 0 | 27229.92 | 18.929 | 20.733 | 21.356 | 0.913 | 0.886 | 1 | 0 | 0 | L1S0
792327 | 2026-12-01 10:22:47 | 27217.50 | 27217.50 | 27201.75 | 27201.75 | 544 | -6 | 0 | 27229.89 | 18.702 | 20.684 | 21.349 | 0.904 | 0.876 | 1 | -1 | 1 | L1S0
```

