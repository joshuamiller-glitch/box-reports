# KO_PACK_V3B16x3: V3B16 (Asia, vsess_30 volume-session bars, VWAP-band break WITH, filters ema100+vr100_1.2+B_psar, bracket e_t60_s60_T0_cd5, x3) - build pack (EX-LON for order 2015Z item 2; research only; CORRECTED live scale, exact-split volume bars)

**Labels.** EXACT engine (1 lot, bare book, fee in, 42 months, IN-SAMPLE; Asia_GATE_V3C_exact.csv, cid V3N0250): P0..P4 +7,322 / +17,167 / +10,698 / +5,659 / +6,834; Aug-Oct 2023 +3,737, Jan-Mar 2025 +7,763; max DD 5,916; worst week 3,759; 42 months +54,162; 578 trades; long share 0.557; all five periods positive True; exact corr with the baseline mix +0.33. ON v93 (EX-FIT R98 exact TG set TL3_EXF_R98_AS_V3B16_x3_TG, whole book): +3,969k (about 103.6% of v93 +3,832k) / DD 29.7k / ww -18.7k / score 133.6 vs 124.1; luck 30 of 30; held-out 10 / 8 and 9 / 9 (EX-FIT, EX-GATE); WF(a) 60% all; Joint with V2_pnf_7_1 x3 (R105, cap 24,000): +4,091k / DD 27.8k / ww -17.5k. GATE: not run (EX-GATE: trigger parameters not recoverable from the registry name; they are recovered here from the cell file: bands_vwap_break_90887 = trig_bands_vwap / break {minbars 20, k 1.0}). The numbers on this page's trade list are the TAPE chain at 1 lot on the exact-split vsess_30 row (EX-RM), the exact engine and the tape differ by period.
**Class:** WITH (trade side = module side), a VWAP-band BREAK = trend / breakout, NOT a fade.
**Row type:** `vsess_30` = session-volume bars: N = Asia session volume scale / 30 contracts per bar (trailing 20-day median of the Asia session volume, floor 1; N differs per date, see the table); EXACT-SPLIT rule; new bar row, builder code below.

## BUILD SPEC
Cell: row `vsess_30` (exact-split), base `LAD_bands_vwap_break_90887_both_WITH` = trig_bands_vwap / break / {"minbars": 20, "k": 1.0} (VWAP-band break: close beyond the VWAP +- k x sigma band after at least 20 bars), filter set `ema100+vr100_1.2+B_psar` (EMA-100 side, volume ratio filter vr100 at 1.2, PSAR state), bracket `e_t60_s60_T0_cd5` = target 60 pt, stop 60 pt (rr 1.0), no time exit (T0), market entry at t_close + 1 s, one position per book, cooldown 5 bars of the row (counted in vsess_30 bars), session window Asia 18:00-02:00 ET (sess_id % 10 == 0, part 0, flat at 02:00 ET), 1 lot in this page's lists, fee $4.84 per lot per round trip.

## EXIT KEYS, MANAGER AND LAYERS (exact set TL3_EXF_R98_AS_V3B16_x3_TG, EX-FIT, size-neutral fills + size-neutral targets (TG), v93 Asia)
**Which manager the exact set used: the session's IR manager `ls_mgr` (th_ls) with the cell's rr only = the PLAIN BRACKET (stop and target are the bracket points, no cut, no give-back, no trail): stream MF10, rr 1.0 (= target / stop = 60 / 60), sess 'AS' (Asia), range forecast uw_range_forecast, one-new-extreme re-entry rule as the other Asia books (mxre one_new_extreme from 18:00).** NO 'G keep=..% arm=..%' key, no CUT, no TR on this stream in the exact set (label: the manager was copied from the V3C18_15 add; the joint with keys, e.g. TL3_EXF_R112_AS_V3B16_x3_*_TG with G30_75 / G50_67 / G50_75 / C15_50 / C30_50 / T60 / T120 variants, exists as sets from EX-FIT; no result is quoted here).
Lots 3 (events file /mnt/l2/l2vast/_layers/ev_lots/ASA_R98_V3B16_x3.parquet (600 events, 3 lots), lots column 3). **Asia 15-minute open delay: applies** (no entry between 18:00 and 18:15 ET); events removed by it: 0 of 600 (HF_V3B16 and HF_V3B16d15 both have 600 events: no V3B16 signal falls in 18:00-18:15 ET).
Same-set neighbours (Asia F2 v93, the other four streams, for the build): MX02 MF1 2 lots (rr 0.667, CUT at 30 pts x 0.5), MX16 MF2 6 lots (rr 4.0, G keep=85% arm=50% [gb 0.5 / 0.85], CUT at 15 pts x 0.5, 15-min delay), N0122 MF3 2 lots (rr 2.0, TR 0.5 / 1.0, CUT 15 / 0.5, 60-min delay), N0083 MF4 8 lots (rr 0.667, no key).
Layers on the Asia stack (tags MF1, MF2, MF3, MF4, MF10), every cap lots-scaled: stack cap loss **21,000** (= 18,000 x (18 + 3) / 18; the d1 Asia stack is 18 lots with 18,000; profit cap 0), sizer thr 0.4 / lo 0.5 on all tags, DLC consec N = 3 (pause 0) on the five tags, size-neutral fills (dx_sizeneutral) and size-neutral targets (dx_sizeneutral_tgt).


## BAR SIZE AND BAR COUNTS (Asia session, sess_id % 10 == 0; part 0 = signal bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| vsess_30 bar size (contracts per bar, N) | 2,197 (53 signal bars of 54) | no bars | 2,558 (51 of 52) | 2,598 (42 of 43) | 2,841 (22 of 23) |
| Asia session volume scale (trailing 20d median) | 65,888 | table row 11-05 used | 76,729 | 77,936 | 85,212 |

### Bar builder for vsess_30 (verbatim). LIVE RULE = EXACT SPLIT (EX-RM): a bar closes at exactly N = ceil(max(Asia session volume scale / 30, 1)) contracts, the crossing print is SPLIT, the remainder opens the next bar at the same price; T-record, run-merged and NT8 raw-tick builds give IDENTICAL bars. The older stored builder (k_cum, closing print stays in the bar) is shown for the scale table only.
```python
# th_bars/build_month.py scales() (verbatim)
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
# th_bars/build_month.py vsess call (verbatim): svol[...] = sess_vol[code][day]; save(f"vsess_{p}", k_cum(ts,px,sz,side,iid,key,sz.astype(float),np.maximum(svol/p,1.0),0,cap))   with p = 30
# th_bars/kernels.py k_cum (verbatim; OLD rule)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part

@njit(cache=True)
def k_cum(ts,px,sz,side,iid,key,metric,thr,mode,cap):
    """threshold bars: mode 0 cum(metric)>=thr ; mode 1 |cum(side*metric)|>=thr. The closing trade belongs to the closing bar (no split)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; opn=False; bidx=0
    o=h=l=c=0; vol=0; n=0; dlt=0; t0=0; cum=0.0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]):
            if opn:
                _emit(out,nb,key[i-1],bidx,o,h,l,c,vol,n,dlt,t0,ts[i-1],ts[i-1],iid[i-1],1); nb+=1
            opn=False; bidx=0
        if not opn:
            opn=True; o=px[i];h=px[i];l=px[i];vol=0;n=0;dlt=0;t0=ts[i];cum=0.0
        p=px[i]
        if p>h: h=p
        if p<l: l=p
        c=p; vol+=sz[i]; n+=1; dlt+=side[i]*sz[i]
        if mode==0: cum+=metric[i]
        else: cum+=side[i]*metric[i]
        if (mode==0 and cum>=thr[i]) or (mode==1 and abs(cum)>=thr[i]):
            _emit(out,nb,key[i],bidx,o,h,l,c,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1; opn=False
    if opn:
        _emit(out,nb,key[nn-1],bidx,o,h,l,c,vol,n,dlt,t0,ts[nn-1],ts[nn-1],iid[nn-1],1); nb+=1
    return out[:nb]

# ex_rm/split_build.py (verbatim; LIVE exact-split rule, row vsess: thr = max(svol / P, 1), N_eff = ceil(thr))
"""split_build.py (EX-RM 2026-12-01): EXACT-SPLIT clock bars. A bar closes at exactly N contracts (volume / session-volume), at |cum delta| = D (delta), or at the first CONTRACT whose cumulative dollar value reaches the threshold (dollar); a print crossing the threshold is SPLIT: the part up to the threshold stays in the closing bar, the remainder opens the next bar at the same price (repeat if a print spans several bars). Boundaries depend only on the cumulative contract stream, not on how records are grouped.
usage: split_build.py OUTROOT STATSDIR YYYYMM [YYYYMM ...]   writes OUTROOT/xT/<row>/<ym>.parquet (print = MBO T record, known = record ts) and OUTROOT/xR/<row>/<ym>.parquet (print = D8 run merge, same price+side, never across session/contract; known = first record of the NEXT print = causal _CANC stamp, last print of a session = its last record).
Rows: vol_500 vol_2600 vsess_30 vsess_50 dlt_100 dol_350. Scale from STATSDIR/stats_day.parquet + stats_sess.parquet (build_month.scales rule, unchanged). Threshold N_eff = ceil(thr) contracts (integer contracts, NT8 volume-bar value)."""
import sys, os, numpy as np, pandas as pd
CODE = 'code/'; sys.path.insert(0, CODE + 'th_bars')
from numba import njit
import build_month as BM
from common import *
from kernels import NC, _emit
OUT, STATS = sys.argv[1], sys.argv[2]; yms = sys.argv[3:]
JIT = float(os.environ.get('JIT', '1')); SEL = os.environ.get('ROWSEL', '').split(',') if os.environ.get('ROWSEL') else None; CONVS = os.environ.get('CONVS', 'T,R').split(',')
BM.BARS = STATS.rstrip('/') + '/'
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
ROWS = [('vol_500', 'vol', 500), ('vol_2600', 'vol', 2600), ('vsess_30', 'vsess', 30), ('vsess_50', 'vsess', 50), ('dlt_100', 'dlt', 100), ('dol_350', 'dol', 350)]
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
if __name__ == '__main__':
    from multiprocessing import Pool
    with Pool(min(8, len(yms))) as pl: pl.map(build, yms, chunksize=1)

```

## TRADE LIST, trading dates 2026-10-30, 11-06, 11-09, 11-10 (tape chain, 1 lot, same code path as the exact-table tape numbers; prices = first print at / after the stamped time; the fill adds the measured adverse slip, inside gross pts)
HOLE: our tick store has NO Asia bars for trading dates 2026-11-02, 11-03, 11-04 and 11-05 (0 bars in every row). Trading date D's Asia session runs 18:00 ET D-1 to 02:00 ET D; 2026-11-06 starts 2026-11-05 18:00 ET and is complete, 11-09 starts Sunday 11-08 18:00 ET, 11-10 starts 11-09 18:00 ET. Check dates on this data: 2026-10-30, 11-06, 11-09, 11-10.

### TRADE LIST V3B16 (cell vsess_30 bands_vwap_break_90887_both_WITH ema100+vr100_1.2+B_psar e_t60_s60_T0_cd5; bars /mnt/l2/l2vast/_london/bars_tm/vsess_30; tape chain 1 lot; Asia entries (sess code 0); 600 trades in the whole history, 2 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-29 21:06:38 | -1 | 2026-10-29 21:06:39 | 28884.50 | 2026-10-29 21:47:32 | 28824.00 | +60.00 | +1195 |
| 20261109 | 2026-11-08 23:22:58 | +1 | 2026-11-08 23:23:00 | 27209.00 | 2026-11-08 23:45:34 | 27262.50 | +60.00 | +1195 |

No trade on a date = no eligible signal taken, or no bars: the tick store has NO Asia bars for trading dates 2026-11-02 .. 11-05 (the 11-04 tape day file is absent and the 11-05 file starts at 11:00 ET). The trade list does not apply the 15-min open delay itself: a trade whose signal bar closes 18:00-18:15 ET must be dropped (none is in the list below unless marked).


## SIGNALS (every eligible base signal on 30 Oct and 6, 9, 10 Nov with PASS / BLOCK per filter; TAKEN = traded; signals closing 18:00-18:15 ET are marked NOT TRADED by the 15-minute open delay)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 2 eligible Asia signals listed (the date has 19 base signals in all sessions; the other 17 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_psar (value) | ALL | TAKEN
2026-10-29 21:06:38 | 181852 | E | -1 | -1 | PASS c28884.75 ema100 29183.20 | PASS vr1.196 | PASS state-1 | PASS | TAKEN
2026-10-29 21:39:15 | 181859 | E | -1 | -1 | PASS c28862.00 ema100 29143.04 | BLOCK vr1.253 | BLOCK state+1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 2 eligible Asia signals listed (the date has 18 base signals in all sessions; the other 16 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_psar (value) | ALL | TAKEN
2026-11-05 19:55:20 | 182314 | E | +1 | +1 | PASS c26872.75 ema100 26747.07 | BLOCK vr1.534 | PASS state+1 | BLOCK | -
2026-11-05 20:55:10 | 182322 | E | +1 | +1 | PASS c26995.25 ema100 26774.01 | BLOCK vr1.538 | PASS state+1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 2 eligible Asia signals listed (the date has 13 base signals in all sessions; the other 11 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_psar (value) | ALL | TAKEN
2026-11-08 20:45:03 | 182578 | E | +1 | +1 | PASS c27113.50 ema100 27088.57 | BLOCK vr1.352 | PASS state+1 | BLOCK | -
2026-11-08 23:22:58 | 182589 | E | +1 | +1 | PASS c27209.75 ema100 27117.01 | PASS vr1.116 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 0 eligible Asia signals listed (the date has 7 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr100<=1.2 (value) | B_psar (value) | ALL | TAKEN
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300, SESS=0; trigger module and every filter verbatim, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_30, 183591 bars, row first bar 2023-04-02 18:00:15 ET, last bar 2026-11-13 16:59:59 ET; base LAD_bands_vwap_break_90887_both_WITH; filter set ema100+vr100_1.2+B_psar; mask 65602)
- last PASS signal bar of this run = 183387 (2026-11-12 23:57:26 ET); base signals in eligible Asia bars 1462, pass 844 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3B16: row vsess_30, trigger trig_bands_vwap / break / {"minbars": 20, "k": 1.0}, filter set ema100+vr100_1.2+B_psar
#### Trigger: trig_bands_vwap variant break {"minbars": 20, "k": 1.0} (WITH); module source verbatim:
```
# trig_bands_vwap.py, bandlib_wgrida, ind helpers (verbatim)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'vwap'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break', minbars=10, k=2.0)
# session VWAP (reset at every sess_id change, ind.vwap_sess) +/- k * volume-weighted sd. minbars = bars since session start before signals are allowed (sigma warm-up).
# Native: warm-up in clock minutes (via median spb of first 2000 bars); on price-built bars sd floored at 1 brick.
_pl = [dict(minbars=m, k=k) for m in (5, 10, 20, 30) for k in (1.0, 1.5, 2.0)]
_wk = [dict(minbars=m, k=k, N=n) for m in (10, 20, 30) for k in (1.0, 1.5) for n in (2, 3)]
_nt = [dict(clk=c, k=k) for c in (3, 6, 12, 25) for k in (1.0, 1.5, 2.0)]
_nw = [dict(clk=c, k=k, N=n) for c in (6, 12, 25) for k in (1.0, 1.5) for n in (2, 3)]
GRID = {'break': _pl, 'fade': _pl, 'walk': _wk, 'break_native': _nt, 'fade_native': _nt, 'walk_native': _nw}
GRID_AXES = ('minbars|clk', 'k')
def _bands(b, bars, p, kind, sub, native):
    w, sd = ind.vwap_sess(b['h'], b['l'], b['c'], np.asarray(b['v'], float), b['sess_id'])
    sid = b['sess_id']; start = np.r_[True, sid[1:] != sid[:-1]]; g = np.cumsum(start); cnt = np.arange(len(sid)) - np.flatnonzero(start)[g - 1]
    if native:
        mb = max(B.clk_to_len(p['clk'], B.spb_ref(b, bars)) // 2, 3)
        if B.fam(bars) == 'price': sd = np.maximum(sd, float(bars.attrs.get('size', 1.0) or 1.0))
    else: mb = p['minbars']
    ok = cnt >= mb; return np.where(ok, w + p['k'] * sd, np.nan), np.where(ok, w - p['k'] * sd, np.nan)
signal_fn, state_fn = B.make(_bands)

def parse(variant):
    p = variant.split('_'); native = p[-1] == 'native'
    if native: p = p[:-1]
    return p[0], (p[1] if len(p) > 1 else ''), native
def fam(bars): return bars.attrs.get('family', 'time') if hasattr(bars, 'attrs') else 'time'
def spb_ref(b, bars):
    s = np.asarray(b['spb'], float) if 'spb' in b else np.r_[np.nan, np.diff(b['t_close']) / 1e9]
    s = s[:W_REF]; s = s[np.isfinite(s) & (s > 0)]
    return float(np.median(s)) if len(s) else 60.0
def clk_to_len(clk_min, sref): return int(np.clip(round(clk_min * 60.0 / sref), 3, 600))
def roll_sd_cumsum(x, n):
    x = np.asarray(x, float); o = np.full(len(x), np.nan)
    if len(x) < n: return o
    c1 = np.cumsum(np.insert(x, 0, 0.0)); c2 = np.cumsum(np.insert(x * x, 0, 0.0))
    m = (c1[n:] - c1[:-n]) / n; v = (c2[n:] - c2[:-n]) / n - m * m
    o[n - 1:] = np.sqrt(np.maximum(v, 0.0)); return o
def native_unit(b, bars, L):
    """volatility unit in POINTS for k=1 under the bar-native measuring stick.
    price family: brick size x pace factor (EMA(1/spb,L)/EMA(1/spb,4L) clipped .5..2; fast bricks = vol up). activity/time: stdev of close-to-close per bar x sqrt(L)."""
    c = b['c']
    if fam(bars) == 'price':
        size = bars.attrs.get('size', None)
        size = float(size) if size else float(np.median(b['h'] - b['l']) or 1.0)
        s = np.asarray(b['spb'], float) if 'spb' in b else np.r_[1.0, np.diff(b['t_close']) / 1e9]
        rate = 1.0 / np.maximum(np.nan_to_num(s, nan=60.0), 0.5)
        pace = np.clip(ind.ema(rate, L) / ind.ema(rate, 4 * L), 0.5, 2.0)
        return size * pace
    d = np.diff(c, prepend=c[0]); d[0] = 0.0
    return roll_sd_cumsum(d, L) * np.sqrt(L)
def warm(b, native):
    m = np.ones(len(b['c']), bool)
    if native: m[:W_REF] = False
    return m
def run_len(out):
    """consecutive-True run length ending at each bar"""
    i = np.arange(len(out)); lf = np.maximum.accumulate(np.where(~out, i, -1)); return np.where(out, i - lf, 0)
def events(kind, c, up, lo, n_walk=2):
    """edge events from a channel in force at each bar (up/lo arrays, NaN = not ready).
    break: close crosses outside (first outside close). fade: close re-enters after an outside close (short after upper, long after lower).
    walk: n_walk-th consecutive close outside (long above up, short below lo)."""
    ok = ~(np.isnan(up) | np.isnan(lo)); ok_prev = np.r_[False, ok[:-1]]
    ou = ok & (c > up); ol = ok & (c < lo)
    if kind == 'break':
        lg = ind.edge(ou); sh = ind.edge(ol)
    elif kind == 'fade':
        pu = np.r_[False, ou[:-1]]; pl = np.r_[False, ol[:-1]]
        sh = pu & ~ou; lg = pl & ~ol
    elif kind == 'walk':
        lg = (run_len(ou) == n_walk); sh = (run_len(ol) == n_walk)
    else: raise ValueError(kind)
    both = lg & sh; lg = lg & ~both; sh = sh & ~both
    return lg, sh
def make(bands_fn):
    """bands_fn(b, bars, params, kind, sub, native) -> (up, lo) arrays (levels in force at each bar; NaN when not ready). Returns (signal_fn, state_fn)."""
    def _ev(bars, params):
        b = iface.as_arrays(bars); kind, sub, native = parse(params['variant'])
        up, lo = bands_fn(b, bars, params, kind, sub, native)
        lg, sh = events(kind, b['c'], up, lo, params.get('N', 2))
        w = warm(b, native); return b, lg & w, sh & w
    def signal_fn(bars, params):
        b, lg, sh = _ev(bars, params); f = ind.to_frame(lg, sh, b['t_close'])
        return iface.out_frame(f['side'].values, f['bar_idx'].values, b['t_close'])
    def state_fn(bars, params):
        b, lg, sh = _ev(bars, params); return state_from(lg, sh)
    return signal_fn, state_fn
def vwap_sess(h, l, c, v, sess_id):
    """cumulative VWAP reset at every sess_id change (typical price); returns vwap and cumulative-volume-weighted std."""
    tp = (h + l + c) / 3.0; chg = np.r_[True, sess_id[1:] != sess_id[:-1]]; g = np.cumsum(chg)
    pv = tp * v; import pandas as pd
    s = pd.Series(pv).groupby(g).cumsum().to_numpy(); sv = pd.Series(v).groupby(g).cumsum().to_numpy(); s2 = pd.Series(tp * tp * v).groupby(g).cumsum().to_numpy()
    w = s / np.where(sv > 0, sv, np.nan); var = np.maximum(s2 / np.where(sv > 0, sv, np.nan) - w * w, 0); return w, np.sqrt(var)
def edge(cond):
    cond = np.asarray(cond, bool); return cond & ~np.r_[False, cond[:-1]]
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
@nb.njit(cache=True)
def ema(x, n):
    a = 2.0 / (n + 1.0); o = np.empty(len(x)); o[:] = np.nan; s = np.nan
    for i in range(len(x)):
        if np.isnan(x[i]): continue
        s = x[i] if np.isnan(s) else a * x[i] + (1 - a) * s
        o[i] = s
    return o
def sma(x, n):
    y, f = _seg(x); o = np.full(len(x), np.nan)
    if len(y) >= n:
        off = y[0]; c = np.cumsum(np.insert(y - off, 0, 0.0)); o[f + n - 1:] = (c[n:] - c[:-n]) / n + off
    return o
def _seg(x):
    """leading-NaN-safe: returns (valid array offset-removed, first index, offset); interior NaN forward filled."""
    x = np.asarray(x, float); ok = ~np.isnan(x); f = int(np.argmax(ok)) if ok.any() else len(x)
    y = x[f:].copy(); nn = np.isnan(y)
    if nn.any():
        idx = np.where(~nn, np.arange(len(y)), 0); np.maximum.accumulate(idx, out=idx); y = y[idx]
    return y, f
```
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"minbars": 20, "k": 1.0}; events from bandlib.events kind 'break' (N 2 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_psar.py (verbatim)
"""Parabolic SAR flip (price touches SAR). Scale-free in price units, so no native variant (bar-native = same). W-GRIDA. keys: step (=af step), max, af0."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "psar"
DEFAULTS = dict(variant="flip", af0=0.02, step=0.02, max=0.2)
GRID = {"flip": [dict(af0=0.02, step=s, max=m) for s in (0.01, 0.02, 0.03, 0.04) for m in (0.1, 0.2, 0.3)]
                + [dict(af0=a, step=0.02, max=0.2) for a in (0.01, 0.03)]}
GRID_AXES = ("step", "max")
def state_fn(bars, params):
    b = iface.as_arrays(bars); _, d = ind.psar(b["h"], b["l"], float(params["af0"]), float(params["step"]), float(params["max"])); return d.astype(np.int8)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.psar (verbatim)
@nb.njit(cache=True)
def psar(h, l, af0=0.02, afstep=0.02, afmax=0.2):
    """returns (sar, dir) dir +1 long / -1 short; flips when price touches SAR."""
    n = len(h); sar = np.full(n, np.nan); d = np.zeros(n, np.int8)
    if n < 2: return sar, d
    dr = 1; ep = h[0]; s = l[0]; af = af0; sar[0] = s; d[0] = 1
    for i in range(1, n):
        s = s + af * (ep - s)
        if dr == 1:
            s = min(s, l[i - 1], l[i - 2] if i > 1 else l[i - 1])
            if l[i] < s: dr = -1; s = ep; ep = l[i]; af = af0
            elif h[i] > ep: ep = h[i]; af = min(af + afstep, afmax)
        else:
            s = max(s, h[i - 1], h[i - 2] if i > 1 else h[i - 1])
            if h[i] > s: dr = 1; s = ep; ep = h[i]; af = af0
            elif l[i] < ep: ep = l[i]; af = min(af + afstep, afmax)
        sar[i] = s; d[i] = dr
    return sar, d
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)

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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:15 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (0,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 0 (Asia, 18:00-02:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
- Flat at the session end (Asia: 02:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 6, 16. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_psar | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
183328 | 2026-11-12 14:58:12 | 28382.50 | 28401.25 | 28365.75 | 28373.00 | 6999 | -395 | 0 | 28336.19 | 28332.26 | 63.623 | 52.893 | 46.652 | 1.203 | 1.364 | -1 | . | . | 1 | 0 | 0 | L0S0
183329 | 2026-11-12 15:08:44 | 28373.25 | 28384.25 | 28340.25 | 28361.00 | 6999 | -451 | 0 | 28336.48 | 28332.83 | 62.221 | 52.804 | 46.649 | 1.178 | 1.334 | -1 | . | . | 1 | 0 | 0 | L0S0
183330 | 2026-11-12 15:17:05 | 28361.25 | 28378.75 | 28322.25 | 28323.50 | 6999 | -603 | 0 | 28336.53 | 28332.64 | 61.813 | 52.841 | 46.661 | 1.170 | 1.325 | -1 | 28505.59 | 28390.22 | 1 | -1 | -1 | L0S1
183331 | 2026-11-12 15:25:04 | 28323.50 | 28392.00 | 28311.50 | 28365.00 | 6999 | -313 | 0 | 28336.74 | 28333.28 | 63.147 | 53.118 | 46.703 | 1.189 | 1.352 | -1 | 28503.25 | 28384.22 | 1 | 0 | 0 | L0S0
183332 | 2026-11-12 15:32:21 | 28365.00 | 28384.00 | 28302.00 | 28304.00 | 6999 | -729 | 0 | 28336.67 | 28332.70 | 64.494 | 53.407 | 46.748 | 1.208 | 1.380 | -1 | 28501.44 | 28376.14 | 1 | 0 | 0 | L0S0
183333 | 2026-11-12 15:41:23 | 28304.00 | 28367.00 | 28302.25 | 28350.00 | 6999 | 49 | 0 | 28336.71 | 28333.04 | 64.512 | 53.520 | 46.770 | 1.205 | 1.379 | -1 | 28499.11 | 28370.21 | 1 | 0 | 0 | L0S0
183334 | 2026-11-12 15:50:14 | 28349.75 | 28377.75 | 28334.75 | 28350.00 | 6999 | -401 | 0 | 28336.89 | 28333.38 | 62.976 | 53.415 | 46.765 | 1.179 | 1.347 | -1 | 28496.53 | 28366.36 | 1 | 0 | 0 | L0S0
183335 | 2026-11-12 15:55:45 | 28350.25 | 28374.25 | 28336.50 | 28346.50 | 6999 | -153 | 0 | 28337.05 | 28333.64 | 61.174 | 53.258 | 46.754 | 1.149 | 1.308 | -1 | 28494.01 | 28362.80 | 1 | 0 | 0 | L0S0
183336 | 2026-11-12 15:59:30 | 28346.00 | 28396.00 | 28344.50 | 28390.00 | 6999 | 159 | 0 | 28337.46 | 28334.76 | 60.483 | 53.241 | 46.760 | 1.136 | 1.293 | 1 | 28491.61 | 28361.38 | 1 | 0 | 0 | L1S0
183337 | 2026-11-12 15:59:59 | 28390.00 | 28391.50 | 28375.50 | 28387.75 | 6999 | -233 | 0 | 28337.94 | 28335.81 | 57.306 | 52.868 | 46.722 | 1.084 | 1.227 | 1 | 28489.41 | 28360.60 | 1 | 0 | 0 | L1S0
183338 | 2026-11-12 15:59:59 | 28388.00 | 28388.75 | 28387.75 | 28387.75 | 31 | 5 | 1 | 28337.94 | 28336.83 | 53.284 | 52.350 | 46.664 | 1.018 | 1.142 | 1 | 28489.40 | 28360.60 | 1 | 0 | 0 | L1S0
183339 | 2026-11-12 16:00:01 | 28387.50 | 28391.75 | 28384.00 | 28387.00 | 684 | -70 | 0 | 28337.99 | 28337.83 | 50.031 | 51.904 | 46.616 | 0.964 | 1.073 | 1 | . | . | 1 | 0 | 0 | L1S0
183340 | 2026-11-12 16:00:13 | 28387.00 | 28394.00 | 28379.00 | 28390.75 | 684 | -70 | 0 | 28338.04 | 28338.88 | 47.529 | 51.535 | 46.576 | 0.922 | 1.020 | 1 | . | . | 1 | 0 | 0 | L1S0
183341 | 2026-11-12 16:00:35 | 28391.00 | 28401.00 | 28389.25 | 28401.00 | 684 | 32 | 0 | 28338.10 | 28340.11 | 44.973 | 51.137 | 46.533 | 0.879 | 0.966 | 1 | . | . | 1 | 0 | 0 | L1S0
183342 | 2026-11-12 16:01:00 | 28400.50 | 28406.25 | 28388.00 | 28388.00 | 684 | -116 | 0 | 28338.15 | 28341.05 | 43.065 | 50.808 | 46.497 | 0.848 | 0.926 | 1 | . | . | 1 | 0 | 0 | L1S0
183343 | 2026-11-12 16:01:21 | 28388.00 | 28399.00 | 28375.25 | 28399.00 | 684 | 82 | 0 | 28338.21 | 28342.20 | 41.685 | 50.537 | 46.469 | 0.825 | 0.897 | 1 | . | . | 1 | 0 | 0 | L1S0
183344 | 2026-11-12 16:02:03 | 28399.25 | 28399.25 | 28382.25 | 28382.75 | 684 | -74 | 0 | 28338.26 | 28343.00 | 39.922 | 50.202 | 46.432 | 0.795 | 0.860 | 1 | . | . | 1 | 0 | 0 | L1S0
183345 | 2026-11-12 16:02:49 | 28382.75 | 28404.00 | 28380.50 | 28403.50 | 684 | 128 | 0 | 28338.31 | 28344.20 | 38.749 | 49.935 | 46.403 | 0.776 | 0.835 | 1 | . | . | 1 | 0 | 0 | L1S0
183346 | 2026-11-12 16:03:21 | 28403.00 | 28420.25 | 28400.50 | 28408.00 | 684 | 98 | 0 | 28338.38 | 28345.47 | 37.392 | 49.633 | 46.370 | 0.753 | 0.806 | 1 | . | . | 1 | 0 | 0 | L1S0
183347 | 2026-11-12 16:04:30 | 28407.75 | 28409.00 | 28389.75 | 28392.50 | 684 | -56 | 0 | 28338.44 | 28346.40 | 36.096 | 49.329 | 46.336 | 0.732 | 0.779 | 1 | . | . | 1 | 0 | 0 | L1S0
183348 | 2026-11-12 16:05:01 | 28392.25 | 28408.50 | 28375.75 | 28406.25 | 684 | 58 | 0 | 28338.50 | 28347.58 | 35.857 | 49.163 | 46.319 | 0.729 | 0.774 | 1 | . | . | 1 | 0 | 0 | L1S0
183349 | 2026-11-12 16:05:17 | 28406.25 | 28432.25 | 28402.50 | 28427.75 | 684 | -52 | 0 | 28338.58 | 28349.17 | 35.421 | 48.969 | 46.298 | 0.723 | 0.765 | 1 | . | . | 1 | 0 | 0 | L1S0
183350 | 2026-11-12 16:06:17 | 28428.75 | 28429.50 | 28414.00 | 28426.50 | 684 | 26 | 0 | 28338.66 | 28350.70 | 33.998 | 48.635 | 46.260 | 0.699 | 0.735 | 1 | . | . | 1 | 0 | 0 | L1S0
183351 | 2026-11-12 16:06:41 | 28426.50 | 28456.00 | 28422.50 | 28448.50 | 684 | 80 | 0 | 28338.76 | 28352.64 | 33.962 | 48.483 | 46.244 | 0.700 | 0.734 | 1 | . | . | 1 | 0 | 0 | L1S0
183352 | 2026-11-12 16:08:38 | 28448.50 | 28453.00 | 28426.75 | 28430.25 | 684 | -8 | 0 | 28338.86 | 28354.17 | 33.411 | 48.261 | 46.219 | 0.692 | 0.723 | 1 | . | . | 1 | 0 | 0 | L1S0
183353 | 2026-11-12 16:10:45 | 28431.00 | 28434.50 | 28420.75 | 28428.00 | 684 | 10 | 0 | 28338.95 | 28355.64 | 32.007 | 47.916 | 46.178 | 0.668 | 0.693 | 1 | . | . | 1 | 0 | 0 | L1S0
183354 | 2026-11-12 16:12:19 | 28428.00 | 28445.75 | 28420.50 | 28443.25 | 684 | 180 | 0 | 28339.04 | 28357.37 | 31.524 | 47.689 | 46.152 | 0.661 | 0.683 | 1 | . | . | 1 | 0 | 0 | L1S0
183355 | 2026-11-12 16:13:59 | 28443.25 | 28447.50 | 28424.25 | 28429.25 | 684 | -106 | 0 | 28339.13 | 28358.79 | 30.933 | 47.445 | 46.124 | 0.652 | 0.671 | 1 | . | . | 1 | 0 | 0 | L1S0
183356 | 2026-11-12 16:16:55 | 28429.00 | 28436.50 | 28408.75 | 28421.25 | 684 | -96 | 0 | 28339.21 | 28360.03 | 30.706 | 47.248 | 46.101 | 0.650 | 0.666 | -1 | . | . | 1 | 0 | 0 | L0S0
183357 | 2026-11-12 16:22:04 | 28420.75 | 28423.75 | 28388.00 | 28392.00 | 684 | -76 | 0 | 28339.27 | 28360.66 | 31.066 | 47.133 | 46.088 | 0.659 | 0.674 | -1 | . | . | 1 | 0 | 0 | L0S0
183358 | 2026-11-12 16:26:36 | 28392.00 | 28412.75 | 28384.00 | 28405.75 | 684 | 30 | 0 | 28339.33 | 28361.56 | 30.901 | 46.949 | 46.066 | 0.658 | 0.671 | -1 | . | . | 1 | 0 | 0 | L0S0
183359 | 2026-11-12 16:31:04 | 28405.75 | 28439.00 | 28402.75 | 28439.00 | 684 | 34 | 0 | 28339.42 | 28363.09 | 31.283 | 46.842 | 46.054 | 0.668 | 0.679 | -1 | 28428.63 | 28392.10 | 1 | 1 | 1 | L0S0
183360 | 2026-11-12 16:34:15 | 28439.00 | 28447.50 | 28427.50 | 28429.25 | 684 | 4 | 0 | 28339.51 | 28364.40 | 30.477 | 46.574 | 46.021 | 0.654 | 0.662 | 1 | 28430.02 | 28392.92 | 1 | 0 | 0 | L1S0
183361 | 2026-11-12 16:37:36 | 28429.00 | 28450.50 | 28424.50 | 28431.00 | 684 | 150 | 0 | 28339.61 | 28365.72 | 30.157 | 46.368 | 45.996 | 0.650 | 0.656 | 1 | 28431.30 | 28393.72 | 1 | 0 | 0 | L1S0
183362 | 2026-11-12 16:44:53 | 28432.75 | 28435.00 | 28414.50 | 28418.25 | 684 | -162 | 0 | 28339.69 | 28366.76 | 29.467 | 46.109 | 45.964 | 0.639 | 0.641 | 1 | 28431.43 | 28394.42 | 1 | 0 | 0 | L1S0
183363 | 2026-11-12 16:46:46 | 28418.25 | 28418.25 | 28395.75 | 28400.00 | 684 | -54 | 0 | 28339.75 | 28367.42 | 28.970 | 45.873 | 45.935 | 0.632 | 0.631 | 1 | 28430.80 | 28394.40 | 1 | 0 | 0 | L1S0
183364 | 2026-11-12 16:53:40 | 28400.00 | 28408.75 | 28395.75 | 28403.50 | 684 | 56 | 0 | 28339.81 | 28368.13 | 27.829 | 45.544 | 45.894 | 0.611 | 0.606 | 1 | 28430.16 | 28394.27 | 1 | 0 | 0 | L1S0
183365 | 2026-11-12 16:59:56 | 28403.50 | 28414.00 | 28399.75 | 28402.75 | 684 | -28 | 0 | 28339.87 | 28368.82 | 26.859 | 45.231 | 45.854 | 0.594 | 0.586 | 1 | 28429.62 | 28394.31 | 1 | 0 | 0 | L1S0
183366 | 2026-11-12 16:59:59 | 28403.00 | 28403.50 | 28400.50 | 28401.50 | 18 | -6 | 1 | 28339.87 | 28369.47 | 25.155 | 44.809 | 45.801 | 0.561 | 0.549 | 1 | 28429.61 | 28394.30 | 1 | 0 | 0 | L1S0
183367 | 2026-11-12 18:18:06 | 28399.25 | 28488.00 | 28393.50 | 28465.50 | 2841 | 191 | 0 | 28449.00 | 28371.37 | 30.108 | 45.306 | 45.862 | 0.665 | 0.656 | -1 | . | . | 1 | 0 | 0 | L0S0
183368 | 2026-11-12 18:35:40 | 28465.50 | 28525.00 | 28462.50 | 28524.50 | 2841 | 371 | 0 | 28476.50 | 28374.40 | 32.422 | 45.478 | 45.882 | 0.713 | 0.707 | 1 | . | . | 1 | 0 | 0 | L1S0
183369 | 2026-11-12 18:42:32 | 28524.75 | 28600.00 | 28520.00 | 28582.25 | 2841 | 359 | 0 | 28506.81 | 28378.51 | 35.820 | 45.823 | 45.925 | 0.782 | 0.780 | 1 | . | . | 1 | 0 | 0 | L1S0
183370 | 2026-11-12 18:49:49 | 28583.25 | 28607.75 | 28520.25 | 28520.25 | 2841 | -371 | 0 | 28517.46 | 28381.32 | 39.512 | 46.240 | 45.977 | 0.854 | 0.859 | 1 | . | . | 1 | 0 | 0 | L1S0
183371 | 2026-11-12 19:02:26 | 28520.00 | 28579.75 | 28512.50 | 28577.50 | 2841 | 285 | 0 | 28525.28 | 28385.21 | 41.493 | 46.450 | 46.004 | 0.893 | 0.902 | 1 | . | . | 1 | 0 | 0 | L1S0
183372 | 2026-11-12 19:16:59 | 28577.75 | 28593.00 | 28551.75 | 28571.00 | 2841 | -147 | 0 | 28533.06 | 28388.89 | 41.476 | 46.398 | 45.998 | 0.894 | 0.902 | 1 | . | . | 1 | 0 | 0 | L1S0
183373 | 2026-11-12 19:32:43 | 28570.75 | 28572.25 | 28508.00 | 28521.00 | 2841 | -167 | 0 | 28533.15 | 28391.50 | 43.102 | 46.577 | 46.020 | 0.925 | 0.937 | 1 | . | . | 1 | 0 | 0 | L1S0
183374 | 2026-11-12 19:49:15 | 28521.00 | 28524.00 | 28453.00 | 28484.75 | 2841 | -203 | 0 | 28527.42 | 28393.35 | 45.095 | 46.821 | 46.052 | 0.963 | 0.979 | 1 | . | . | 1 | 0 | 0 | L1S0
183375 | 2026-11-12 20:06:08 | 28485.00 | 28503.75 | 28446.25 | 28461.75 | 2841 | -69 | 0 | 28521.10 | 28394.70 | 45.981 | 46.928 | 46.066 | 0.980 | 0.998 | -1 | . | . | 1 | 0 | 0 | L0S0
183376 | 2026-11-12 20:19:29 | 28462.25 | 28540.00 | 28460.00 | 28538.50 | 2841 | 365 | 0 | 28520.28 | 28397.55 | 48.411 | 47.258 | 46.108 | 1.024 | 1.050 | -1 | . | . | 1 | 0 | 0 | L0S0
183377 | 2026-11-12 20:34:42 | 28538.00 | 28572.00 | 28529.25 | 28536.50 | 2841 | -75 | 0 | 28522.61 | 28400.30 | 48.007 | 47.213 | 46.104 | 1.017 | 1.041 | -1 | . | . | 1 | 0 | 0 | L0S0
183378 | 2026-11-12 21:00:23 | 28536.50 | 28573.25 | 28534.75 | 28569.50 | 2841 | 269 | 0 | 28525.65 | 28403.65 | 47.328 | 47.126 | 46.095 | 1.004 | 1.027 | -1 | . | . | 1 | 0 | 0 | L0S0
183379 | 2026-11-12 21:15:55 | 28569.00 | 28582.25 | 28511.50 | 28512.00 | 2841 | -379 | 0 | 28526.39 | 28405.80 | 49.001 | 47.362 | 46.126 | 1.035 | 1.062 | -1 | . | . | 1 | 0 | 0 | L0S0
183380 | 2026-11-12 21:32:56 | 28511.75 | 28548.00 | 28484.25 | 28538.00 | 2841 | 145 | 0 | 28526.18 | 28408.42 | 50.054 | 47.526 | 46.148 | 1.053 | 1.085 | -1 | . | . | 1 | 0 | 0 | L0S0
183381 | 2026-11-12 21:59:00 | 28538.25 | 28545.25 | 28460.75 | 28491.50 | 2841 | -183 | 0 | 28524.38 | 28410.06 | 52.515 | 47.896 | 46.196 | 1.096 | 1.137 | -1 | . | . | 1 | 0 | 0 | L0S0
183382 | 2026-11-12 22:20:26 | 28491.50 | 28510.75 | 28432.25 | 28454.25 | 2841 | -69 | 0 | 28520.71 | 28410.94 | 54.371 | 48.202 | 46.236 | 1.128 | 1.176 | -1 | . | . | 1 | 0 | 0 | L0S0
183383 | 2026-11-12 22:36:38 | 28454.25 | 28455.00 | 28388.50 | 28395.00 | 2841 | -359 | 0 | 28514.37 | 28410.62 | 55.237 | 48.385 | 46.261 | 1.142 | 1.194 | -1 | . | . | 1 | 0 | 0 | L0S1
183384 | 2026-11-12 22:56:00 | 28395.00 | 28418.00 | 28351.25 | 28351.50 | 2841 | -113 | 0 | 28506.55 | 28409.45 | 56.059 | 48.569 | 46.287 | 1.154 | 1.211 | -1 | . | . | 1 | 0 | 0 | L0S1
183385 | 2026-11-12 23:08:10 | 28351.50 | 28373.00 | 28315.25 | 28338.50 | 2841 | -151 | 0 | 28497.90 | 28408.04 | 56.180 | 48.660 | 46.301 | 1.155 | 1.213 | -1 | . | . | 1 | 0 | 0 | L0S1
183386 | 2026-11-12 23:31:08 | 28338.50 | 28381.75 | 28327.50 | 28367.25 | 2841 | 135 | 0 | 28490.95 | 28407.24 | 56.042 | 48.716 | 46.311 | 1.150 | 1.210 | -1 | . | . | 1 | 0 | 0 | L0S1
183387 | 2026-11-12 23:57:26 | 28367.50 | 28399.50 | 28349.50 | 28374.00 | 2841 | 119 | 0 | 28485.39 | 28406.58 | 55.611 | 48.729 | 46.316 | 1.141 | 1.201 | -1 | 28557.30 | 28413.48 | 1 | -1 | -1 | L0S1
```
