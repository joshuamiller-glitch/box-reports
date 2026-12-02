# KO_PACK_70: LNH02 = LT1254 (London, lbrk_3_40, manual_macd_sigcross_native_64413, filters vr1000_1.3+B_adx_di, bracket e_t40_s60_T0_cd5) - London non-L2 candidate, exact five-of-five (EX-PACKS, 2026-12-02; research only)

**Labels.** Every P&L number on this page is in-sample, 1 lot, $4.84 fee in. The exact engine line below is EXACT (EX-LON2); the gate statement 'literal PASS' on row lbrk_3_40 is as reported by EX-LON2, not recomputed here. This page's own run (st table below) is on the locally rebuilt rows 2026-08..11 only (so P0 only, partial; tape chain, not the exact engine): Local run: P0 net +9,063 on 100 trades (partial P0 = Aug-Nov 2026 rebuilt rows only, tape, in-sample).
**EXACT ENGINE (LNH02 = LT1254, 1 lot, book MF1, fee in, 42 months, IN-SAMPLE; EX-LON2 London_LNH_exact.csv):** P0..P4 +2,664 / +12,690 / +14,794 / +26,800 / +5,628; Aug-Oct 2023 +7,368, Jan-Mar 2025 +11,992; max DD 9,556; worst week 6,774; 42 months +76,500; 1064 trades; long share 0.53; all five periods positive True. Correlation of the daily P&L with live London +0.031, CRUDE +0.016, IMB +0.039, BOND +0.022. Stacked on live +1 lot: ALL +359,662, DD 88,309, worst week 35,810 (+2 lots ALL +436,163, DD 86,940). All in-sample (no held-out slice exists for this cell).
NO L2 input in this cell (filters: vr1000_1.3+B_adx_di). 
**CODE TRUTH ABOUT THE ROW (lbrk_3_40 is NOT scale-free):** the row is `lbrk_3_40` = THREE-line-break bars with base box B = max(2, round(40 x s_rng(td))) TICKS (`rs = lambda p: np.maximum(2, np.round(p * S['rng'])).astype(np.int64)` in th_bars/build_month.py, p = 40 in `save(f'lbrk_{NL}_{p}', k_lbrk(..., rs(p), NL, ...))`). So the box IS scale dependent: it changes every trading date with the trailing-20-day median daily range (table below). A fixed box would NOT reproduce the row. The relay must code s_rng per trading date exactly as in the scale rule below.

## Definitions
Cell: row `lbrk_3_40`, base `LAD_manual_macd_sigcross_native_64413_both_WITH`, filter set `vr1000_1.3+B_adx_di`, bracket `e_t40_s60_T0_cd5`. Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET.

## Bar row: lbrk_3_40 (THREE-LINE-BREAK bars from prints, box = max(2, round(40 x s_rng)) ticks; price-family scale row)
```
# th_bars/kernels.py k_lbrk (verbatim)
@njit(cache=True)
def k_lbrk(ts,px,sz,side,iid,key,box,NL,cap):
    """N-line break (NL=3: three-line break) on a base box of B ticks from prints. Up line when price >= last line close + B (in an up run) ; reversal when price breaks beyond the extreme of the last NL lines (close = breaking print level)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; vol=0;n=0;dlt=0;t0=0
    lo_=np.zeros(8,np.int64); hi_=np.zeros(8,np.int64); cnt=0; lc=0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]; B=box[i]
        if not started:
            started=True; d=0; lc=p; cnt=0; vol=0;n=0;dlt=0;t0=ts[i]
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        while True:
            em=False; no=0; nc=0; nd=0
            if d==0:
                if p>=lc+B: no=lc; nc=lc+B; nd=1; em=True
                elif p<=lc-B: no=lc; nc=lc-B; nd=-1; em=True
            else:
                m=cnt if cnt<NL else NL
                ex_hi=lc; ex_lo=lc
                for k in range(m):
                    j=(cnt-1-k)%8
                    if hi_[j]>ex_hi: ex_hi=hi_[j]
                    if lo_[j]<ex_lo: ex_lo=lo_[j]
                if d==1:
                    if p>=lc+B: no=lc; nc=lc+B; nd=1; em=True
                    elif p<ex_lo: no=lc; nc=ex_lo-1; nd=-1; em=True
                else:
                    if p<=lc-B: no=lc; nc=lc-B; nd=-1; em=True
                    elif p>ex_hi: no=lc; nc=ex_hi+1; nd=1; em=True
            if not em: break
            hh=no if no>nc else nc; ll=no if no<nc else nc
            _emit(out,nb,key[i],bidx,no,hh,ll,nc,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1
            j=cnt%8; hi_[j]=hh; lo_[j]=ll; cnt+=1; d=nd; lc=nc; vol=0;n=0;dlt=0;t0=ts[i]
            if nb>=cap-2: return out[:nb]
    return out[:nb]
# th_bars/kernels.py _emit (verbatim; the bar record layout)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
# th_bars/build_month.py: scales() (verbatim) and the lbrk call lines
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
        ix=np.searchsorted(ts,out[:,11],side='right'); ixc=np.minimum(ix,len(ts)-1)
    key=td*10+code; sc=scales(); ix=np.searchsorted(sc['td'],td); ix=np.minimum(ix,len(sc['td'])-1)
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
    R8=[10,14,20,28,40,56,80,112]
    rs=lambda p: np.maximum(2,np.round(p*S['rng'])).astype(np.int64)
    if want('lbrk'):
        for NL in (3,4,5):
            for p in (10,20,40): save(f'lbrk_{NL}_{p}',k_lbrk(ts,px,sz,side,iid,key,rs(p),NL,cap*2))
```
Plain description of the code above (verified by running it): prices are in ticks (0.25 pt). State per session instance (the key, contract id iid change restarts: `started = False`, bidx = 0, the first print sets the reference close lc = its price and direction d = 0). While d = 0: a print >= lc + B emits an up line (open lc, close lc + B), a print <= lc - B a down line. Once d != 0: in an up trend a print >= lc + B emits a continuation up line (open lc, close lc + B); a print BELOW the lowest low of the last NL = 3 lines (ex_lo, taken over the last min(cnt, 3) lines AND the last close lc) emits a REVERSAL down line with open lc and close = ex_lo - 1 (one tick below that extreme, so a reversal line is usually longer than B); mirror image for down trends (reversal when a print > ex_hi, close = ex_hi + 1). The loop is `while True` per print, so one print can emit several lines (all with the same known_ts = that print's timestamp, t0 of the next line = that timestamp). A line's volume, n, delta cover the prints since the previous line (the print that triggers the line belongs to the line it closes). known_ts = ts of the triggering print (no wait for the next record). Verified on the rebuilt Nov-2026 month: line lengths 117 ticks (11-06), 122 (11-09), 131 (11-10) as the table gives, reversals 352/334 ticks etc.

### Box size per London trading date (arithmetic from the corrected stats table autopilot/EX_SCALEFIX_stats_day_fixed.csv)
| trading date | abs_rng (points, median of prior 20 table rows) | s_rng = abs_rng / 191.5 | box = max(2, round(40 x s_rng)) ticks | box in points |
|---|---|---|---|---|
| 20261030 | 497.375 | 2.597258 | 104 | 26.00 |
| 20261106 | 561.000 | 2.929504 | 117 | 29.25 |
| 20261109 | 583.750 | 3.048303 | 122 | 30.50 |
| 20261110 | 625.375 | 3.265666 | 131 | 32.75 |
Rule: s_rng(td) = median of the prior up to 20 table rows of `rng` (rows > 0, at least 5; otherwise the median of the first 60 rows) / R0, R0 rng = 191.5 pt; np.round is round-half-to-even (no exact .5 in the four dates). The frozen-scale defect (stats rows missing 2025-11-07..2026-04-30) is corrected in the stored months by the scale fix; this page's rows 2026-08..11 are rebuilt with the corrected table. Arithmetic only (no in-sample / held-out label).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=1, regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row lbrk_3_40, 5438 bars, row first bar 2026-08-02 18:00:01 ET, last bar 2026-11-13 16:46:42 ET; base LAD_manual_macd_sigcross_native_64413_both_WITH; filter set vr1000_1.3+B_adx_di; mask 133120)
- last PASS signal bar of this run = 5387 (2026-11-13 07:00:00 ET); base signals in eligible London bars 469, pass 206 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNH02: row lbrk_3_40, trigger trig_manual_macd / sigcross_native / {"f": 5, "s": 13, "g": 4}, filter set vr1000_1.3+B_adx_di
#### Trigger: trig_manual_macd variant sigcross_native {"f": 5, "s": 13, "g": 4} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_manual_macd.py and helpers (verbatim)
"""trig_manual_macd.py - W-GRIDB. MACD signal-line cross / zero cross / histogram turn; native = clock-minute time-EMAs (state_fn only for the bar-count versions). Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('manual', 'macd'))

# registry fn (verbatim)
def macd_sig(d, variant, p):
    native = variant.endswith('_native'); v = variant.replace('_native', ''); m, sg, hi = macd_parts(d, p, native); n = len(m)
    warm = int(p['s'] + p['g']) if not native else 40
    if v == 'sigcross': s = edge(m > sg, m < sg)
    elif v == 'zero': s = edge(m > 0, m < 0)
    elif v == 'histturn':
        h1 = np.r_[np.nan, hi[:-1]]; h2 = np.r_[np.nan, np.nan, hi[:-2]]; s = np.zeros(n, np.int8)
        with np.errstate(invalid='ignore'):
            s[(hi < 0) & (hi > h1) & (h1 <= h2)] = 1; s[(hi > 0) & (hi < h1) & (h1 >= h2)] = -1
    else: raise ValueError(variant)
    s[:warm] = 0; return s

# impl_st.edge (verbatim)
def edge(cond_long, cond_short):
    """event = condition true now and false on the previous bar. Both true on one bar -> no signal."""
    n = len(cond_long); sig = np.zeros(n, np.int8)
    cl = cond_long & ~cond_short; cs = cond_short & ~cond_long
    pl = np.r_[False, cl[:-1]]; ps = np.r_[False, cs[:-1]]
    sig[cl & ~pl] = 1; sig[cs & ~ps] = -1
    return sig

```
- MACD as coded (impl_um.macd_parts / macd_sig above): variant sigcross_native: fast EMA, slow EMA and the signal EMA of the MACD line are TIME-BASED EMAs when native (alpha_i = 1 - exp(-dt_i / tau), dt_i = seconds between this bar's t_close and the previous bar's, tau = f x 60 = 300 s, s x 60 = 780 s, g x 60 = 240 s; f = 5, s = 13, g = 4 are CLOCK MINUTES); every EMA is seeded with the FIRST value of the row (ema_time: e[0] = x[0]) and runs continuously over the whole row (no reset at sessions or days). MACD line m = fast - slow; signal = ema_time(m, tau_g); hist = m - signal. SIGCROSS event (edge, core.edge): LONG when m > signal and not on the previous bar (first bar of a run; both conditions true or equal on a bar gives no event), SHORT when m < signal (first bar of a run); no signal on the first 40 bars of the row (warm); part = 1 bars never signal. The cell is WITH: the traded side is the event side (bullish event is BOUGHT).
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_adx_di.py (verbatim)
"""ADX/DI: di_cross = +DI/-DI cross taken only if ADX >= thr at the cross bar (state held until next qualifying cross); adx_cross = ADX crosses up through thr with the DI sign as direction (entry; state flat when ADX<thr).
Scale-free (ratios), so no native variant. W-GRIDA. keys: len (DI/ADX length), width (ADX threshold)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "adx_di"
DEFAULTS = dict(variant="di_cross", len=14, width=20)
_G = [dict(len=n, width=t) for n in (7, 10, 14, 20, 28) for t in (15, 20, 25)]
GRID = {"di_cross": [dict(p) for p in _G], "adx_cross": [dict(p) for p in _G]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); adx, pdi, mdi = ind.adx_di(b["h"], b["l"], b["c"], int(params["len"])); t = float(params["width"])
    if params["variant"] == "di_cross":
        return tc.hold(ind.cross_up(pdi, mdi) & (adx >= t), ind.cross_dn(pdi, mdi) & (adx >= t))
    st = np.where(adx >= t, np.sign(pdi - mdi), 0).astype(np.int8); st[np.isnan(adx) | np.isnan(pdi) | np.isnan(mdi)] = 0; return st
def signal_fn(bars, params):
    st = state_fn(bars, params); t = iface.as_arrays(bars)["t_close"]
    return tc.frame_flips(st, t) if params["variant"] == "di_cross" else tc.frame_entries(st, t)

# ind.adx_di (verbatim)
def adx_di(h, l, c, n):
    up = np.diff(h, prepend=h[0]); dn = -np.diff(l, prepend=l[0])
    pdm = np.where((up > dn) & (up > 0), up, 0.0); mdm = np.where((dn > up) & (dn > 0), dn, 0.0)
    a = atr(h, l, c, n); ps = rma(pdm, n); ms = rma(mdm, n)
    pdi = 100 * ps / a; mdi = 100 * ms / a; dx = 100 * np.abs(pdi - mdi) / np.where(pdi + mdi > 0, pdi + mdi, np.nan)
    adx = np.full(len(c), np.nan); v = np.where(np.isnan(dx), 0, dx); first = np.flatnonzero(~np.isnan(dx))
    if len(first) >= n: adx[first[0]:] = rma(dx[first[0]:], n)
    return adx, pdi, mdi
# ind.cross_dn (verbatim)
def cross_dn(a, b):
    p = np.r_[False, (a[:-1] >= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a < b)
# ind.cross_up (verbatim)
def cross_up(a, b):
    p = np.r_[False, (a[:-1] <= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a > b)
# trend_common.frame_entries (verbatim)
def frame_entries(st, t_close):
    """event = state becomes +1/-1 from any different state (incl. flat); no event on bar 0."""
    p = np.r_[st[0], st[:-1]]; return ind.to_frame((st == 1) & (p != 1), (st == -1) & (p != -1), t_close)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:01 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 11, 17. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_adx_di | ema_f | ema_s | macd | signal | hist | module side | trade side | bits (word & mask == mask) L,S
5328 | 2026-11-12 09:35:09 | 28195.25 | 28228.00 | 28195.25 | 28228.00 | 2586 | 290 | 0 | 28185.88 | 48.726 | 47.083 | 40.262 | 1.035 | 1.210 | 1 | 28128.065 | 28093.792 | 34.273 | 18.184 | 16.089 | 0 | 0 | L1S0
5329 | 2026-11-12 09:36:15 | 28228.00 | 28260.75 | 28228.00 | 28260.75 | 4484 | 226 | 0 | 28187.34 | 47.585 | 46.940 | 40.253 | 1.014 | 1.182 | 1 | 28154.393 | 28107.407 | 46.985 | 25.141 | 21.844 | 0 | 0 | L1S0
5330 | 2026-11-12 09:36:43 | 28260.75 | 28293.50 | 28260.75 | 28293.50 | 2386 | 178 | 0 | 28188.49 | 46.526 | 46.798 | 40.244 | 0.994 | 1.156 | 1 | 28166.600 | 28113.867 | 52.734 | 28.134 | 24.600 | 0 | 0 | L1S0
5331 | 2026-11-12 09:36:58 | 28293.50 | 28326.25 | 28293.50 | 28326.25 | 1628 | 92 | 0 | 28189.53 | 45.542 | 46.658 | 40.234 | 0.976 | 1.132 | 1 | 28174.462 | 28117.952 | 56.510 | 29.870 | 26.641 | 0 | 0 | L1S0
5332 | 2026-11-12 09:39:48 | 28326.25 | 28359.00 | 28326.25 | 28359.00 | 14215 | -751 | 0 | 28200.06 | 44.628 | 46.519 | 40.225 | 0.959 | 1.109 | 1 | 28254.437 | 28165.261 | 89.176 | 60.020 | 29.155 | 0 | 0 | L1S0
5333 | 2026-11-12 09:50:33 | 28359.00 | 28359.00 | 28260.50 | 28260.50 | 31658 | -1128 | 0 | 28212.09 | 48.476 | 47.038 | 40.298 | 1.031 | 1.203 | 1 | 28259.794 | 28218.850 | 40.944 | 42.242 | -1.297 | -1 | -1 | L1S0
5334 | 2026-11-12 09:51:27 | 28260.50 | 28359.25 | 28260.50 | 28359.25 | 3052 | 120 | 0 | 28213.49 | 52.067 | 47.555 | 40.371 | 1.095 | 1.290 | 1 | 28276.207 | 28228.259 | 47.948 | 43.394 | 4.555 | 1 | 1 | L0S0
5335 | 2026-11-12 09:53:25 | 28359.25 | 28392.00 | 28359.25 | 28392.00 | 5338 | 212 | 0 | 28217.02 | 50.687 | 47.407 | 40.361 | 1.069 | 1.256 | 1 | 28313.851 | 28251.239 | 62.612 | 50.855 | 11.756 | 0 | 0 | L1S0
5336 | 2026-11-12 10:03:01 | 28392.00 | 28392.00 | 28260.25 | 28260.25 | 24496 | -550 | 0 | 28224.68 | 56.477 | 48.251 | 40.475 | 1.170 | 1.395 | 1 | 28268.115 | 28255.943 | 12.172 | 15.685 | -3.513 | -1 | -1 | L0S0
5337 | 2026-11-12 10:07:16 | 28260.25 | 28260.25 | 28227.50 | 28227.50 | 10891 | -543 | 0 | 28225.20 | 54.783 | 48.096 | 40.466 | 1.139 | 1.354 | -1 | 28244.895 | 28248.027 | -3.133 | 3.387 | -6.520 | 0 | 0 | L0S0
5338 | 2026-11-12 10:51:44 | 28227.50 | 28392.25 | 28227.50 | 28392.25 | 73476 | 610 | 0 | 28247.91 | 62.637 | 49.262 | 40.621 | 1.272 | 1.542 | 1 | 28392.230 | 28387.535 | 4.695 | 4.695 | 0.000 | 1 | 1 | L0S0
5339 | 2026-11-12 10:53:50 | 28392.25 | 28425.00 | 28392.25 | 28425.00 | 4500 | 316 | 0 | 28249.95 | 60.503 | 49.097 | 40.611 | 1.232 | 1.490 | 1 | 28403.488 | 28393.135 | 10.353 | 7.010 | 3.344 | 0 | 0 | L0S0
5340 | 2026-11-12 10:55:28 | 28425.00 | 28457.75 | 28425.00 | 28457.75 | 3319 | 323 | 0 | 28251.71 | 58.520 | 48.934 | 40.601 | 1.196 | 1.441 | 1 | 28418.681 | 28400.804 | 17.877 | 10.669 | 7.208 | 0 | 0 | L0S0
5341 | 2026-11-12 10:57:47 | 28457.75 | 28490.50 | 28457.75 | 28490.50 | 4816 | 60 | 0 | 28254.63 | 56.679 | 48.772 | 40.592 | 1.162 | 1.396 | 1 | 28445.209 | 28415.379 | 29.830 | 19.062 | 10.768 | 0 | 0 | L0S0
5342 | 2026-11-12 10:58:53 | 28490.50 | 28523.25 | 28490.50 | 28523.25 | 2394 | 74 | 0 | 28256.26 | 54.970 | 48.612 | 40.582 | 1.131 | 1.355 | 1 | 28460.681 | 28424.168 | 36.514 | 23.274 | 13.239 | 0 | 0 | L0S0
5343 | 2026-11-12 11:06:58 | 28523.25 | 28556.00 | 28523.25 | 28556.00 | 16716 | 100 | 0 | 28268.50 | 53.383 | 48.453 | 40.572 | 1.102 | 1.316 | 1 | 28537.089 | 28485.231 | 51.858 | 48.073 | 3.785 | 0 | 0 | L0S0
5344 | 2026-11-12 11:09:21 | 28556.00 | 28588.75 | 28556.00 | 28588.75 | 4221 | 159 | 0 | 28271.78 | 51.909 | 48.296 | 40.562 | 1.075 | 1.280 | 1 | 28556.635 | 28502.528 | 54.106 | 50.776 | 3.330 | 0 | 0 | L0S0
5345 | 2026-11-12 11:11:36 | 28588.75 | 28621.50 | 28588.75 | 28621.50 | 4848 | 68 | 0 | 28275.85 | 50.541 | 48.141 | 40.553 | 1.050 | 1.246 | 1 | 28580.199 | 28521.491 | 58.708 | 54.197 | 4.511 | 0 | 0 | L1S0
5346 | 2026-11-12 11:32:22 | 28621.50 | 28621.50 | 28523.00 | 28523.00 | 33537 | -681 | 0 | 28297.33 | 53.966 | 48.644 | 40.625 | 1.109 | 1.328 | 1 | 28523.899 | 28522.694 | 1.205 | 1.500 | -0.295 | -1 | -1 | L0S0
5347 | 2026-11-12 11:41:13 | 28523.00 | 28523.00 | 28490.25 | 28490.25 | 10970 | -130 | 0 | 28302.32 | 52.451 | 48.485 | 40.615 | 1.082 | 1.291 | 1 | 28495.975 | 28506.667 | -10.692 | -9.360 | -1.332 | 0 | 0 | L0S0
5348 | 2026-11-12 11:45:13 | 28490.25 | 28490.25 | 28457.50 | 28457.50 | 5822 | -346 | 0 | 28304.45 | 51.044 | 48.328 | 40.605 | 1.056 | 1.257 | 1 | 28474.794 | 28493.649 | -18.856 | -15.361 | -3.495 | 0 | 0 | L1S0
5349 | 2026-11-12 12:02:53 | 28530.00 | 28530.00 | 28497.25 | 28497.25 | 2989 | -149 | 0 | 28305.78 | 52.576 | 48.570 | 40.645 | 1.082 | 1.294 | 1 | 28496.593 | 28496.325 | 0.269 | 0.080 | 0.189 | 1 | 1 | L0S0
5350 | 2026-11-12 12:03:34 | 28497.25 | 28530.25 | 28497.25 | 28530.25 | 725 | 7 | 0 | 28306.12 | 51.178 | 48.414 | 40.636 | 1.057 | 1.259 | 1 | 28500.874 | 28498.054 | 2.820 | 0.508 | 2.312 | 0 | 0 | L1S0
5351 | 2026-11-12 12:07:06 | 28530.25 | 28530.25 | 28497.00 | 28497.00 | 2880 | -50 | 0 | 28307.38 | 49.897 | 48.262 | 40.626 | 1.034 | 1.228 | 1 | 28498.912 | 28497.803 | 1.109 | 0.860 | 0.248 | 0 | 0 | L1S0
5352 | 2026-11-12 12:17:11 | 28497.00 | 28497.00 | 28464.25 | 28464.25 | 8007 | -307 | 0 | 28310.25 | 48.673 | 48.107 | 40.617 | 1.012 | 1.198 | 1 | 28468.852 | 28479.683 | -10.831 | -9.894 | -0.937 | -1 | -1 | L1S0
5353 | 2026-11-12 12:40:00 | 28464.25 | 28530.50 | 28464.25 | 28530.50 | 16994 | 24 | 0 | 28317.18 | 49.928 | 48.289 | 40.649 | 1.034 | 1.228 | 1 | 28529.856 | 28521.711 | 8.146 | 8.086 | 0.060 | 1 | 1 | L1S0
5354 | 2026-11-12 12:50:31 | 28530.50 | 28563.25 | 28530.50 | 28563.25 | 7110 | 252 | 0 | 28320.58 | 48.701 | 48.133 | 40.639 | 1.012 | 1.198 | 1 | 28559.171 | 28544.746 | 14.425 | 13.967 | 0.458 | 0 | 0 | L1S0
5355 | 2026-11-12 13:07:13 | 28563.25 | 28563.25 | 28464.00 | 28464.00 | 15204 | -566 | 0 | 28325.86 | 52.312 | 48.644 | 40.712 | 1.075 | 1.285 | 1 | 28467.368 | 28486.335 | -18.967 | -18.461 | -0.505 | -1 | -1 | L0S0
5356 | 2026-11-12 13:48:05 | 28464.00 | 28464.00 | 28431.25 | 28431.25 | 24540 | -142 | 0 | 28331.22 | 50.915 | 48.485 | 40.702 | 1.050 | 1.251 | 1 | 28431.260 | 28433.627 | -2.367 | -2.367 | 0.001 | 1 | 1 | L1S0
5357 | 2026-11-12 13:51:00 | 28431.25 | 28431.25 | 28398.50 | 28398.50 | 3992 | -32 | 0 | 28331.80 | 49.617 | 48.328 | 40.692 | 1.027 | 1.219 | -1 | 28416.772 | 28426.562 | -9.790 | -6.212 | -3.578 | -1 | -1 | L0S1
5358 | 2026-11-12 14:38:13 | 28398.50 | 28398.50 | 28365.75 | 28365.75 | 38346 | 252 | 0 | 28334.80 | 48.412 | 48.172 | 40.682 | 1.005 | 1.190 | -1 | 28365.754 | 28367.359 | -1.605 | -1.605 | 0.000 | 1 | 1 | L0S1
5359 | 2026-11-12 15:12:55 | 28365.75 | 28365.75 | 28333.00 | 28333.00 | 22932 | -1174 | 0 | 28335.15 | 47.294 | 48.018 | 40.672 | 0.985 | 1.163 | -1 | 28333.032 | 28335.380 | -2.348 | -2.348 | -0.000 | -1 | -1 | L0S1
5360 | 2026-11-12 16:02:57 | 28387.50 | 28420.25 | 28387.50 | 28420.25 | 5033 | 79 | 0 | 28335.77 | 50.148 | 48.410 | 40.730 | 1.036 | 1.231 | -1 | 28420.246 | 28418.441 | 1.805 | 1.805 | 0.000 | 1 | 1 | L0S1
5361 | 2026-11-12 16:04:38 | 28420.25 | 28420.25 | 28387.25 | 28387.25 | 1165 | -141 | 0 | 28335.89 | 48.923 | 48.256 | 40.721 | 1.014 | 1.201 | -1 | 28410.837 | 28414.663 | -3.826 | -0.125 | -3.701 | -1 | -1 | L0S1
5362 | 2026-11-12 16:05:10 | 28387.25 | 28420.50 | 28387.25 | 28420.50 | 1005 | 11 | 0 | 28336.01 | 47.803 | 48.106 | 40.711 | 0.994 | 1.174 | -1 | 28411.823 | 28414.900 | -3.077 | -0.496 | -2.581 | 0 | 0 | L0S1
5363 | 2026-11-12 16:06:37 | 28420.50 | 28453.25 | 28420.50 | 28453.25 | 1477 | 195 | 0 | 28336.27 | 46.728 | 47.953 | 40.701 | 0.974 | 1.148 | -1 | 28422.262 | 28418.952 | 3.310 | 0.662 | 2.648 | 1 | 1 | L0S1
5364 | 2026-11-12 16:22:08 | 28453.25 | 28453.25 | 28387.00 | 28387.00 | 4340 | -188 | 0 | 28336.79 | 48.122 | 48.136 | 40.733 | 1.000 | 1.181 | -1 | 28388.584 | 28396.688 | -8.104 | -7.922 | -0.181 | -1 | -1 | L0S1
5365 | 2026-11-12 18:01:12 | 28399.25 | 28433.00 | 28399.25 | 28433.00 | 276 | 66 | 0 | 28421.75 | 47.971 | 48.114 | 40.740 | 0.997 | 1.177 | -1 | 28433.000 | 28432.982 | 0.018 | 0.018 | 0.000 | 1 | 1 | L0S1
5366 | 2026-11-12 18:05:55 | 28433.00 | 28466.75 | 28433.00 | 28466.75 | 915 | 173 | 0 | 28447.68 | 46.955 | 47.971 | 40.731 | 0.979 | 1.153 | -1 | 28453.622 | 28443.265 | 10.356 | 7.180 | 3.176 | 0 | 0 | L0S1
5367 | 2026-11-12 18:30:07 | 28466.75 | 28500.50 | 28466.75 | 28500.50 | 3108 | 102 | 0 | 28477.73 | 46.012 | 47.828 | 40.723 | 0.962 | 1.130 | -1 | 28500.128 | 28491.593 | 8.535 | 8.532 | 0.003 | 0 | 0 | L0S1
5368 | 2026-11-12 18:37:08 | 28500.50 | 28534.25 | 28500.50 | 28534.25 | 1823 | 307 | 0 | 28491.21 | 45.136 | 47.688 | 40.714 | 0.946 | 1.109 | -1 | 28525.863 | 28509.385 | 16.479 | 15.103 | 1.375 | 0 | 0 | L0S1
5369 | 2026-11-12 18:41:55 | 28534.25 | 28568.00 | 28534.25 | 28568.00 | 1653 | 155 | 0 | 28505.15 | 44.323 | 47.548 | 40.705 | 0.932 | 1.089 | -1 | 28551.858 | 28527.473 | 24.385 | 21.587 | 2.797 | 0 | 0 | L0S1
5370 | 2026-11-12 18:43:05 | 28568.00 | 28601.75 | 28568.00 | 28601.75 | 1017 | 199 | 0 | 28515.02 | 43.568 | 47.410 | 40.696 | 0.919 | 1.071 | -1 | 28562.143 | 28533.784 | 28.359 | 23.285 | 5.074 | 0 | 0 | L0S1
5371 | 2026-11-12 19:35:38 | 28601.75 | 28601.75 | 28500.25 | 28500.25 | 11489 | -575 | 0 | 28525.82 | 47.706 | 47.951 | 40.772 | 0.995 | 1.170 | -1 | 28500.252 | 28500.838 | -0.587 | -0.587 | -0.000 | -1 | -1 | L0S1
5372 | 2026-11-12 19:42:24 | 28500.25 | 28500.25 | 28466.50 | 28466.50 | 1343 | -99 | 0 | 28522.83 | 46.709 | 47.809 | 40.764 | 0.977 | 1.146 | -1 | 28475.222 | 28486.906 | -11.684 | -9.639 | -2.045 | 0 | 0 | L0S1
5373 | 2026-11-12 22:18:56 | 28466.50 | 28466.50 | 28432.75 | 28432.75 | 23609 | -87 | 0 | 28481.69 | 45.783 | 47.669 | 40.755 | 0.960 | 1.123 | -1 | 28432.750 | 28432.750 | -0.000 | -0.000 | 0.000 | 0 | 0 | L0S1
5374 | 2026-11-12 22:32:55 | 28432.75 | 28432.75 | 28399.00 | 28399.00 | 2128 | -258 | 0 | 28478.48 | 44.924 | 47.529 | 40.746 | 0.945 | 1.103 | -1 | 28401.059 | 28410.511 | -9.452 | -9.165 | -0.287 | -1 | -1 | L0S1
5375 | 2026-11-12 22:52:15 | 28399.00 | 28399.00 | 28365.25 | 28365.25 | 3146 | -68 | 0 | 28472.13 | 44.125 | 47.392 | 40.737 | 0.931 | 1.083 | -1 | 28366.001 | 28375.486 | -9.485 | -9.483 | -0.003 | 0 | 0 | L0S1
5376 | 2026-11-12 23:00:51 | 28365.25 | 28365.25 | 28331.50 | 28331.50 | 1501 | -239 | 0 | 28468.39 | 43.384 | 47.255 | 40.729 | 0.918 | 1.065 | -1 | 28337.678 | 28354.199 | -16.521 | -15.701 | -0.820 | 0 | 0 | L0S1
5377 | 2026-11-13 00:51:25 | 28331.50 | 28331.50 | 28297.75 | 28297.75 | 14942 | -740 | 0 | 28432.82 | 42.696 | 47.120 | 40.720 | 0.906 | 1.049 | -1 | 28297.750 | 28297.761 | -0.011 | -0.011 | 0.000 | 1 | 1 | L0S1
5378 | 2026-11-13 00:56:21 | 28297.75 | 28297.75 | 28264.00 | 28264.00 | 1503 | -341 | 0 | 28429.36 | 42.057 | 46.986 | 40.711 | 0.895 | 1.033 | -1 | 28276.575 | 28287.095 | -10.520 | -7.461 | -3.059 | -1 | -1 | L0S1
5379 | 2026-11-13 02:15:44 | 28350.00 | 28383.75 | 28350.00 | 28383.75 | 2372 | 144 | 0 | 28427.45 | 47.607 | 47.714 | 40.810 | 0.998 | 1.167 | -1 | 28383.750 | 28383.534 | 0.215 | 0.215 | 0.000 | 1 | 1 | L0S1
5380 | 2026-11-13 02:22:02 | 28383.75 | 28383.75 | 28349.75 | 28349.75 | 899 | -113 | 0 | 28426.62 | 46.635 | 47.577 | 40.802 | 0.980 | 1.143 | -1 | 28359.385 | 28370.551 | -11.166 | -8.813 | -2.353 | -1 | -1 | L0S1
5381 | 2026-11-13 02:38:00 | 28349.75 | 28349.75 | 28316.00 | 28316.00 | 2546 | -90 | 0 | 28423.22 | 45.714 | 47.439 | 40.793 | 0.964 | 1.121 | -1 | 28317.781 | 28331.975 | -14.194 | -14.095 | -0.099 | 0 | 0 | L0S1
5382 | 2026-11-13 03:22:51 | 28316.00 | 28316.00 | 28282.25 | 28282.25 | 5345 | -43 | 0 | 28414.51 | 44.860 | 47.302 | 40.784 | 0.948 | 1.100 | -1 | 28282.255 | 28283.828 | -1.574 | -1.574 | 0.000 | 1 | 1 | L0S1
5383 | 2026-11-13 03:51:51 | 28282.25 | 28282.25 | 28248.50 | 28248.50 | 4553 | -315 | 0 | 28406.14 | 44.066 | 47.166 | 40.775 | 0.934 | 1.081 | -1 | 28248.602 | 28252.295 | -3.693 | -3.691 | -0.002 | -1 | -1 | L0S1
5384 | 2026-11-13 04:16:06 | 28248.50 | 28350.00 | 28248.50 | 28350.00 | 4149 | 369 | 0 | 28401.91 | 48.169 | 47.710 | 40.851 | 1.010 | 1.179 | -1 | 28349.205 | 28334.861 | 14.344 | 14.302 | 0.042 | 1 | 1 | L0S1
5385 | 2026-11-13 05:51:18 | 28350.00 | 28383.75 | 28350.00 | 28383.75 | 12757 | -103 | 0 | 28398.20 | 47.139 | 47.570 | 40.842 | 0.991 | 1.154 | -1 | 28383.750 | 28383.718 | 0.032 | 0.032 | -0.000 | -1 | -1 | L0S1
5386 | 2026-11-13 06:07:01 | 28383.75 | 28417.50 | 28383.75 | 28417.50 | 2121 | 195 | 0 | 28398.36 | 46.182 | 47.432 | 40.833 | 0.974 | 1.131 | -1 | 28416.043 | 28407.414 | 8.630 | 8.461 | 0.169 | 1 | 1 | L0S1
5387 | 2026-11-13 07:00:00 | 28417.50 | 28451.25 | 28417.50 | 28451.25 | 7714 | 326 | 0 | 28401.26 | 45.294 | 47.295 | 40.824 | 0.958 | 1.109 | -1 | 28451.249 | 28450.506 | 0.743 | 0.743 | -0.000 | -1 | -1 | L0S1
```


## SPEC (LNH02; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible London signal on trading dates 2026-10-30, 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates; the base-signal bars come from the locally rebuilt lbrk_3_40 rows (2026-08..11, corrected scales). Cross-reference: bar row builder = "Bar row" section above; trigger, filters, 60-bar vector = code-level section; entry + bracket = block right below. The 60-bar vector is 60 consecutive bars of the continuous row ending at the last PASS London signal (2026-11-11 02:57 ET for LNH01).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `lbrk_3_40`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s60_T0_cd5`: target 40 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 8 eligible London signals listed (the date has 39 base signals in all sessions; the other 31 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_adx_di (value) | ALL | TAKEN
2026-10-30 02:18:08 | 4218 | E | +1 | +1 | PASS vr1.202 | BLOCK state-1 | BLOCK | -
2026-10-30 02:47:39 | 4222 | E | -1 | -1 | PASS vr1.206 | PASS state-1 | PASS | TAKEN
2026-10-30 03:38:01 | 4223 | E | +1 | +1 | PASS vr1.176 | BLOCK state-1 | BLOCK | -
2026-10-30 03:49:53 | 4224 | E | -1 | -1 | PASS vr1.148 | PASS state-1 | PASS | -
2026-10-30 04:54:24 | 4226 | E | +1 | +1 | PASS vr1.209 | BLOCK state-1 | BLOCK | -
2026-10-30 05:33:04 | 4228 | E | -1 | -1 | BLOCK vr1.316 | PASS state-1 | BLOCK | -
2026-10-30 05:52:18 | 4229 | E | +1 | +1 | PASS vr1.278 | BLOCK state-1 | BLOCK | -
2026-10-30 07:42:31 | 4232 | E | -1 | -1 | PASS vr1.180 | PASS state-1 | PASS | TAKEN
```
##### trading date 20261106: 9 eligible London signals listed (the date has 39 base signals in all sessions; the other 30 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-06 02:04:57 | 4907 | E | -1 | -1 | BLOCK vr1.442 | PASS state-1 | BLOCK | -
2026-11-06 02:40:33 | 4912 | E | +1 | +1 | BLOCK vr1.356 | BLOCK state-1 | BLOCK | -
2026-11-06 03:21:52 | 4917 | E | -1 | -1 | PASS vr1.185 | PASS state-1 | PASS | TAKEN
2026-11-06 04:03:26 | 4919 | E | +1 | +1 | PASS vr1.132 | BLOCK state-1 | BLOCK | -
2026-11-06 04:30:03 | 4922 | E | -1 | -1 | PASS vr1.066 | PASS state-1 | PASS | -
2026-11-06 04:30:34 | 4923 | E | +1 | +1 | PASS vr1.047 | BLOCK state-1 | BLOCK | -
2026-11-06 04:50:52 | 4925 | E | -1 | -1 | PASS vr1.127 | PASS state-1 | PASS | TAKEN
2026-11-06 05:25:02 | 4928 | E | +1 | +1 | PASS vr1.062 | BLOCK state-1 | BLOCK | -
2026-11-06 08:12:20 | 4932 | E | -1 | -1 | BLOCK vr1.310 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 12 eligible London signals listed (the date has 43 base signals in all sessions; the other 31 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 02:08:41 | 5066 | E | +1 | +1 | PASS vr1.041 | BLOCK state-1 | BLOCK | -
2026-11-09 02:17:21 | 5069 | E | -1 | -1 | PASS vr0.997 | PASS state-1 | PASS | TAKEN
2026-11-09 03:05:04 | 5080 | E | +1 | +1 | PASS vr0.997 | BLOCK state-1 | BLOCK | -
2026-11-09 03:32:02 | 5084 | E | -1 | -1 | PASS vr0.951 | BLOCK state+1 | BLOCK | -
2026-11-09 03:38:24 | 5085 | E | +1 | +1 | PASS vr0.941 | PASS state+1 | PASS | TAKEN
2026-11-09 04:02:03 | 5087 | E | -1 | -1 | PASS vr0.924 | BLOCK state+1 | BLOCK | -
2026-11-09 05:23:32 | 5089 | E | +1 | +1 | PASS vr0.910 | PASS state+1 | PASS | -
2026-11-09 06:17:19 | 5090 | E | -1 | -1 | PASS vr0.903 | BLOCK state+1 | BLOCK | -
2026-11-09 06:17:27 | 5091 | E | +1 | +1 | PASS vr0.897 | PASS state+1 | PASS | -
2026-11-09 07:45:34 | 5092 | E | -1 | -1 | PASS vr0.892 | BLOCK state+1 | BLOCK | -
2026-11-09 07:47:29 | 5093 | E | +1 | +1 | PASS vr0.886 | PASS state+1 | PASS | TAKEN
2026-11-09 08:14:00 | 5096 | E | -1 | -1 | PASS vr0.989 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 5 eligible London signals listed (the date has 36 base signals in all sessions; the other 31 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr1000<=1.3 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-10 02:09:55 | 5160 | E | -1 | -1 | BLOCK vr1.540 | BLOCK state+1 | BLOCK | -
2026-11-10 02:43:26 | 5161 | E | +1 | +1 | BLOCK vr1.492 | PASS state+1 | BLOCK | -
2026-11-10 04:00:06 | 5163 | E | -1 | -1 | BLOCK vr1.468 | BLOCK state+1 | BLOCK | -
2026-11-10 04:47:07 | 5166 | E | +1 | +1 | BLOCK vr1.531 | PASS state+1 | BLOCK | -
2026-11-10 05:45:08 | 5167 | E | -1 | -1 | BLOCK vr1.666 | BLOCK state+1 | BLOCK | -
```

