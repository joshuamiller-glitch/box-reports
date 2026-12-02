# KO_PACK_69: LNH01 = LT14 (London, lbrk_3_40, manual_macd_zero_native_24075, filters vr800_1+B_ma_kama, bracket e_t40_s60_T0_cd5) - London non-L2 candidate, exact five-of-five (EX-PACKS, 2026-12-02; research only)

**Labels.** Every P&L number on this page is in-sample, 1 lot, $4.84 fee in. The exact engine line below is EXACT (EX-LON2); the gate statement 'literal PASS' on row lbrk_3_40 is as reported by EX-LON2, not recomputed here. This page's own run (st table below) is on the locally rebuilt rows 2026-08..11 only (so P0 only, partial; tape chain, not the exact engine): Local run: P0 net +7,155 on 39 trades (partial P0 = Aug-Nov 2026 rebuilt rows only, tape, in-sample).
**EXACT ENGINE (LNH01 = LT14, 1 lot, book MF1, fee in, 42 months, IN-SAMPLE; EX-LON2 London_LNH_exact.csv):** P0..P4 +10,580 / +8,091 / +9,219 / +3,123 / +11,796; Aug-Oct 2023 +1,490, Jan-Mar 2025 +2,038; max DD 4,102; worst week 3,565; 42 months +57,514; 460 trades; long share 0.60; all five periods positive True. Correlation of the daily P&L with live London +0.092, CRUDE +0.063, IMB +0.097, BOND +0.038. Stacked on live +1 lot: ALL +340,676, DD 102,785, worst week 33,456 (+2 lots ALL +398,189, DD 99,512). All in-sample (no held-out slice exists for this cell).
NO L2 input in this cell (filters: vr800_1+B_ma_kama). 
**CODE TRUTH ABOUT THE ROW (lbrk_3_40 is NOT scale-free):** the row is `lbrk_3_40` = THREE-line-break bars with base box B = max(2, round(40 x s_rng(td))) TICKS (`rs = lambda p: np.maximum(2, np.round(p * S['rng'])).astype(np.int64)` in th_bars/build_month.py, p = 40 in `save(f'lbrk_{NL}_{p}', k_lbrk(..., rs(p), NL, ...))`). So the box IS scale dependent: it changes every trading date with the trailing-20-day median daily range (table below). A fixed box would NOT reproduce the row. The relay must code s_rng per trading date exactly as in the scale rule below.

## Definitions
Cell: row `lbrk_3_40`, base `LAD_manual_macd_zero_native_24075_both_WITH`, filter set `vr800_1+B_ma_kama`, bracket `e_t40_s60_T0_cd5`. Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET.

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
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row lbrk_3_40, 5438 bars, row first bar 2026-08-02 18:00:01 ET, last bar 2026-11-13 16:46:42 ET; base LAD_manual_macd_zero_native_24075_both_WITH; filter set vr800_1+B_ma_kama; mask 1048832)
- last PASS signal bar of this run = 5250 (2026-11-11 02:57:58 ET); base signals in eligible London bars 295, pass 58 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNH01: row lbrk_3_40, trigger trig_manual_macd / zero_native / {"f": 2, "s": 5, "g": 2}, filter set vr800_1+B_ma_kama
#### Trigger: trig_manual_macd variant zero_native {"f": 2, "s": 5, "g": 2} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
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
- MACD as coded (impl_um.macd_parts / macd_sig above): variant zero_native: fast EMA, slow EMA and the signal EMA of the MACD line are TIME-BASED EMAs when native (alpha_i = 1 - exp(-dt_i / tau), dt_i = seconds between this bar's t_close and the previous bar's, tau = f x 60 = 120 s, s x 60 = 300 s, g x 60 = 120 s; f = 2, s = 5, g = 2 are CLOCK MINUTES); every EMA is seeded with the FIRST value of the row (ema_time: e[0] = x[0]) and runs continuously over the whole row (no reset at sessions or days). MACD line m = fast - slow; signal = ema_time(m, tau_g); hist = m - signal. ZERO event (edge, core.edge): LONG on the first bar of a run of m > 0, SHORT on the first bar of a run of m < 0 (signal line and hist are not used for the event); no signal on the first 40 bars of the row (warm); part = 1 bars never signal. The cell is WITH: the traded side is the event side (bullish event is BOUGHT).
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_ma_kama.py (verbatim)
"""trend flips of KAMA: price-vs-MA and fast/slow cross, with optional hysteresis band (vol units). W-GRIDA.
variants: price / cross (plain, ATR(14) unit) and price_native / cross_native (see trend_common docstring).
dict keys: len (=MA length / fast length), width (price*: hysteresis band in vol units; cross: slow/fast ratio; cross_native: hysteresis band in vol units, ratio fixed 3)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "ma_kama"
DEFAULTS = dict(variant="price", len=20, width=0.0)
GRID = {
 "price": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.0, 0.25, 0.5)],
 "cross": [dict(len=n, width=r, hyst=0.0) for n in (5, 10, 15, 25) for r in (2, 3, 4)],
 "price_native": [dict(len=n, width=w) for n in (10, 20, 30, 50) for w in (0.25, 0.5, 1.0)],
 "cross_native": [dict(len=n, width=w, ratio=3) for n in (5, 10, 15, 25) for w in (0.25, 0.5, 1.0)],
}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); c = b["c"]
    if base == "price":
        m = tc.ma("kama", c, tc.leff(bars, b, params["len"], v)); w = float(params["width"])
        a = tc.vol(bars, b, v, 14) * w if w > 0 else 0.0
        return tc.hold(c > m + a, c < m - a)
    nf = tc.leff(bars, b, params["len"], v); r = params["ratio"] if v == "cross_native" else params["width"]
    f = tc.ma("kama", c, nf); s = tc.ma("kama", c, min(int(round(nf * r)), 300)); h = float(params["width"]) if v == "cross_native" else 0.0
    a = tc.vol(bars, b, v, 14) * h if h > 0 else 0.0
    return tc.hold(f > s + a, f < s - a)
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 8, 20. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_ma_kama | ema_f | ema_s | macd | signal | hist | module side | trade side | bits (word & mask == mask) L,S
5191 | 2026-11-10 09:34:44 | 27743.00 | 27775.75 | 27743.00 | 27775.75 | 1634 | 94 | 0 | 27863.25 | 53.687 | 46.521 | 39.312 | 1.154 | 1.366 | -1 | 27786.457 | 27791.196 | -4.739 | -13.405 | 8.666 | 0 | 0 | L0S0
5192 | 2026-11-10 09:36:25 | 27775.75 | 27808.50 | 27775.75 | 27808.50 | 7250 | 56 | 0 | 27860.63 | 52.192 | 46.383 | 39.304 | 1.125 | 1.328 | -1 | 27829.044 | 27811.240 | 17.805 | 4.366 | 13.439 | 1 | 1 | L0S0
5193 | 2026-11-10 09:43:41 | 27808.50 | 27841.25 | 27808.50 | 27841.25 | 21950 | -594 | 0 | 27857.35 | 50.803 | 46.247 | 39.295 | 1.099 | 1.293 | 1 | 27892.279 | 27874.633 | 17.647 | 17.295 | 0.352 | 0 | 0 | L0S0
5194 | 2026-11-10 09:54:07 | 27841.25 | 27874.00 | 27841.25 | 27874.00 | 28018 | -408 | 0 | 27858.05 | 49.514 | 46.112 | 39.287 | 1.074 | 1.260 | 1 | 27926.564 | 27920.290 | 6.274 | 6.334 | -0.060 | 0 | 0 | L0S0
5195 | 2026-11-10 09:55:15 | 27874.00 | 27906.75 | 27874.00 | 27906.75 | 3846 | 40 | 0 | 27858.67 | 48.316 | 45.978 | 39.279 | 1.051 | 1.230 | 1 | 27940.780 | 27928.221 | 12.559 | 9.021 | 3.538 | 0 | 0 | L0S0
5196 | 2026-11-10 09:55:34 | 27906.75 | 27939.50 | 27906.75 | 27939.50 | 1541 | 235 | 0 | 27859.12 | 47.204 | 45.846 | 39.271 | 1.030 | 1.202 | 1 | 27948.398 | 27932.195 | 16.203 | 10.084 | 6.119 | 0 | 0 | L0S0
5197 | 2026-11-10 09:58:28 | 27939.50 | 27972.25 | 27939.50 | 27972.25 | 8467 | -167 | 0 | 27862.65 | 46.172 | 45.715 | 39.263 | 1.010 | 1.176 | 1 | 28006.956 | 27972.951 | 34.005 | 28.370 | 5.635 | 0 | 0 | L0S0
5198 | 2026-11-10 09:59:12 | 27972.25 | 28005.00 | 27972.25 | 28005.00 | 2742 | 270 | 0 | 27864.11 | 45.213 | 45.585 | 39.255 | 0.992 | 1.152 | 1 | 28022.612 | 27984.573 | 38.039 | 31.350 | 6.689 | 0 | 0 | L0S0
5199 | 2026-11-10 10:00:38 | 28005.00 | 28037.75 | 28005.00 | 28037.75 | 4884 | 224 | 0 | 27867.25 | 44.323 | 45.457 | 39.246 | 0.975 | 1.129 | 1 | 28057.430 | 28011.055 | 46.374 | 39.056 | 7.319 | 0 | 0 | L0S0
5200 | 2026-11-10 10:01:01 | 28037.75 | 28070.50 | 28037.75 | 28070.50 | 1945 | 377 | 0 | 27868.72 | 43.496 | 45.330 | 39.238 | 0.960 | 1.109 | 1 | 28068.910 | 28019.336 | 49.575 | 40.890 | 8.684 | 0 | 0 | L0S0
5201 | 2026-11-10 10:16:00 | 28070.50 | 28070.50 | 27972.00 | 27972.00 | 38051 | -851 | 0 | 27886.41 | 47.425 | 45.862 | 39.312 | 1.034 | 1.206 | 1 | 28024.775 | 28024.479 | 0.295 | 0.318 | -0.023 | 0 | 0 | L0S0
5202 | 2026-11-10 10:23:43 | 27972.00 | 27972.00 | 27939.25 | 27939.25 | 14534 | 72 | 0 | 27889.43 | 46.377 | 45.730 | 39.304 | 1.014 | 1.180 | 1 | 27992.692 | 27998.941 | -6.249 | -6.110 | -0.139 | -1 | -1 | L0S0
5203 | 2026-11-10 10:24:17 | 27939.25 | 27939.25 | 27906.50 | 27906.50 | 2352 | 230 | 0 | 27889.64 | 45.404 | 45.601 | 39.296 | 0.996 | 1.155 | 1 | 27984.494 | 27994.718 | -10.224 | -7.118 | -3.105 | 0 | 0 | L0S0
5204 | 2026-11-10 10:37:32 | 27906.50 | 27906.50 | 27873.75 | 27873.75 | 22893 | -931 | 0 | 27889.30 | 44.500 | 45.472 | 39.288 | 0.979 | 1.133 | -1 | 27926.577 | 27931.309 | -4.732 | -4.735 | 0.003 | 0 | 0 | L0S0
5205 | 2026-11-10 10:41:43 | 27873.75 | 27873.75 | 27841.00 | 27841.00 | 6879 | -313 | 0 | 27888.54 | 43.660 | 45.345 | 39.280 | 0.963 | 1.112 | -1 | 27897.821 | 27910.047 | -12.226 | -11.297 | -0.929 | 0 | 0 | L0S0
5206 | 2026-11-10 10:44:57 | 27841.00 | 27841.00 | 27808.25 | 27808.25 | 6158 | -328 | 0 | 27887.30 | 42.881 | 45.219 | 39.271 | 0.948 | 1.092 | -1 | 27868.271 | 27886.634 | -18.363 | -16.968 | -1.395 | 0 | 0 | L0S0
5207 | 2026-11-10 10:47:08 | 27808.25 | 27808.25 | 27775.50 | 27775.50 | 4689 | -79 | 0 | 27885.95 | 42.158 | 45.094 | 39.263 | 0.935 | 1.074 | -1 | 27841.683 | 27865.977 | -24.294 | -21.835 | -2.459 | 0 | 0 | L0S0
5208 | 2026-11-10 10:50:02 | 27775.50 | 27775.50 | 27742.75 | 27742.75 | 5220 | -298 | 0 | 27884.01 | 41.486 | 44.971 | 39.255 | 0.922 | 1.057 | -1 | 27806.418 | 27835.083 | -28.665 | -27.050 | -1.615 | 0 | 0 | L0S0
5209 | 2026-11-10 10:50:11 | 27742.75 | 27742.75 | 27710.00 | 27710.00 | 1333 | -223 | 0 | 27883.40 | 40.862 | 44.849 | 39.247 | 0.911 | 1.041 | -1 | 27802.956 | 27832.732 | -29.776 | -27.267 | -2.510 | 0 | 0 | L0S0
5210 | 2026-11-10 11:00:52 | 27710.00 | 27808.50 | 27710.00 | 27808.50 | 20662 | 1030 | 0 | 27877.50 | 44.979 | 45.385 | 39.321 | 0.991 | 1.144 | -1 | 27860.971 | 27857.884 | 3.087 | 2.942 | 0.145 | 1 | 1 | L0S0
5211 | 2026-11-10 11:08:26 | 27808.50 | 27841.25 | 27808.50 | 27841.25 | 10883 | -193 | 0 | 27876.18 | 44.105 | 45.259 | 39.313 | 0.975 | 1.122 | -1 | 27893.248 | 27886.044 | 7.204 | 7.107 | 0.097 | 0 | 0 | L0S0
5212 | 2026-11-10 11:39:22 | 27841.25 | 27841.25 | 27709.75 | 27709.75 | 37628 | -1506 | 0 | 27865.35 | 50.348 | 46.121 | 39.428 | 1.092 | 1.277 | -1 | 27762.500 | 27762.755 | -0.255 | -0.255 | -0.000 | -1 | -1 | L0S0
5213 | 2026-11-10 11:47:33 | 27709.75 | 27709.75 | 27677.00 | 27677.00 | 8134 | 16 | 0 | 27862.03 | 49.091 | 45.987 | 39.420 | 1.067 | 1.245 | -1 | 27730.298 | 27736.175 | -5.877 | -5.783 | -0.094 | 0 | 0 | L0S0
5214 | 2026-11-10 11:51:59 | 27677.00 | 27677.00 | 27644.25 | 27644.25 | 5368 | -118 | 0 | 27859.50 | 47.923 | 45.855 | 39.411 | 1.045 | 1.216 | -1 | 27700.633 | 27713.149 | -12.516 | -11.782 | -0.735 | 0 | 0 | L0S0
5215 | 2026-11-10 12:00:58 | 27631.25 | 27664.00 | 27631.25 | 27664.00 | 1561 | 151 | 0 | 27858.77 | 46.840 | 45.724 | 39.403 | 1.024 | 1.189 | -1 | 27716.569 | 27716.153 | 0.417 | 0.280 | 0.137 | 1 | 1 | L0S0
5216 | 2026-11-10 12:03:40 | 27664.00 | 27664.00 | 27631.00 | 27631.00 | 3186 | -44 | 0 | 27857.22 | 45.851 | 45.597 | 39.395 | 1.006 | 1.164 | -1 | 27692.202 | 27702.582 | -10.381 | -7.635 | -2.745 | -1 | -1 | L0S0
5217 | 2026-11-10 12:04:42 | 27631.00 | 27664.25 | 27631.00 | 27664.25 | 1107 | 87 | 0 | 27856.71 | 44.951 | 45.473 | 39.387 | 0.989 | 1.141 | -1 | 27702.131 | 27705.250 | -3.119 | -5.827 | 2.708 | 0 | 0 | L0S0
5218 | 2026-11-10 12:07:18 | 27664.25 | 27664.25 | 27630.75 | 27630.75 | 2326 | -54 | 0 | 27855.59 | 44.133 | 45.354 | 39.380 | 0.973 | 1.121 | -1 | 27688.553 | 27696.406 | -7.853 | -7.303 | -0.549 | 0 | 0 | L0S0
5219 | 2026-11-10 12:10:02 | 27630.75 | 27664.50 | 27630.75 | 27664.50 | 2367 | 171 | 0 | 27854.53 | 43.391 | 45.238 | 39.373 | 0.959 | 1.102 | -1 | 27709.938 | 27705.187 | 4.751 | 1.679 | 3.072 | 1 | 1 | L0S0
5220 | 2026-11-10 12:17:19 | 27664.50 | 27697.25 | 27664.50 | 27697.25 | 6873 | 123 | 0 | 27852.00 | 42.631 | 45.113 | 39.365 | 0.945 | 1.083 | -1 | 27748.947 | 27739.547 | 9.400 | 9.197 | 0.203 | 0 | 0 | L0S0
5221 | 2026-11-10 12:23:35 | 27697.25 | 27697.25 | 27630.50 | 27630.50 | 5405 | -255 | 0 | 27849.67 | 44.354 | 45.329 | 39.399 | 0.978 | 1.126 | -1 | 27686.125 | 27699.353 | -13.228 | -12.247 | -0.981 | -1 | -1 | L0S0
5222 | 2026-11-10 12:35:54 | 27630.50 | 27630.50 | 27597.75 | 27597.75 | 12220 | -74 | 0 | 27843.46 | 43.525 | 45.203 | 39.391 | 0.963 | 1.105 | -1 | 27650.575 | 27654.651 | -4.076 | -4.094 | 0.017 | 0 | 0 | L0S0
5223 | 2026-11-10 12:37:28 | 27597.75 | 27597.75 | 27565.00 | 27565.00 | 2740 | -214 | 0 | 27841.93 | 42.756 | 45.079 | 39.382 | 0.948 | 1.086 | -1 | 27632.740 | 27644.720 | -11.980 | -8.379 | -3.601 | 0 | 0 | L0S0
5224 | 2026-11-10 12:40:59 | 27565.00 | 27565.00 | 27532.25 | 27532.25 | 4682 | 118 | 0 | 27839.02 | 42.041 | 44.955 | 39.374 | 0.935 | 1.068 | -1 | 27593.245 | 27614.583 | -21.338 | -19.100 | -2.238 | 0 | 0 | L0S0
5225 | 2026-11-10 12:56:35 | 27532.25 | 27630.75 | 27532.25 | 27630.75 | 15455 | 703 | 0 | 27831.53 | 46.074 | 45.491 | 39.448 | 1.013 | 1.168 | -1 | 27683.463 | 27680.461 | 3.002 | 2.993 | 0.009 | 1 | 1 | L0S0
5226 | 2026-11-10 13:32:33 | 27630.75 | 27663.50 | 27630.75 | 27663.50 | 23723 | 433 | 0 | 27823.39 | 45.122 | 45.363 | 39.440 | 0.995 | 1.144 | -1 | 27716.250 | 27716.223 | 0.027 | 0.027 | -0.000 | 0 | 0 | L0S0
5227 | 2026-11-10 13:54:37 | 27663.50 | 27696.25 | 27663.50 | 27696.25 | 13256 | 316 | 0 | 27819.96 | 44.238 | 45.237 | 39.431 | 0.978 | 1.122 | -1 | 27748.999 | 27748.602 | 0.397 | 0.397 | 0.000 | 0 | 0 | L0S0
5228 | 2026-11-10 14:07:56 | 27696.25 | 27729.00 | 27696.25 | 27729.00 | 8999 | -141 | 0 | 27818.28 | 43.418 | 45.112 | 39.423 | 0.962 | 1.101 | 1 | 27781.708 | 27779.441 | 2.267 | 2.265 | 0.002 | 0 | 0 | L0S0
5229 | 2026-11-10 14:48:00 | 27729.00 | 27761.75 | 27729.00 | 27761.75 | 24150 | -166 | 0 | 27815.41 | 42.656 | 44.989 | 39.415 | 0.948 | 1.082 | 1 | 27814.500 | 27814.488 | 0.012 | 0.012 | -0.000 | 0 | 0 | L0S0
5230 | 2026-11-10 15:22:30 | 27761.75 | 27794.50 | 27761.75 | 27794.50 | 23399 | -449 | 0 | 27814.15 | 41.948 | 44.866 | 39.406 | 0.935 | 1.065 | 1 | 27847.250 | 27847.217 | 0.033 | 0.033 | 0.000 | 0 | 0 | L0S0
5231 | 2026-11-10 15:28:45 | 27794.50 | 27827.25 | 27794.50 | 27827.25 | 4741 | 159 | 0 | 27814.16 | 41.291 | 44.745 | 39.398 | 0.923 | 1.048 | 1 | 27878.563 | 27870.613 | 7.950 | 7.603 | 0.347 | 0 | 0 | L0S0
5232 | 2026-11-10 15:50:40 | 27827.25 | 27860.00 | 27827.25 | 27860.00 | 16330 | -394 | 0 | 27815.09 | 40.681 | 44.625 | 39.390 | 0.912 | 1.033 | 1 | 27912.749 | 27912.223 | 0.526 | 0.526 | -0.000 | 0 | 0 | L0S0
5233 | 2026-11-10 15:52:11 | 27860.00 | 27892.75 | 27860.00 | 27892.75 | 2198 | 116 | 0 | 27815.33 | 40.115 | 44.507 | 39.381 | 0.901 | 1.019 | 1 | 27930.122 | 27920.907 | 9.215 | 5.135 | 4.080 | 0 | 0 | L0S0
5234 | 2026-11-10 16:05:07 | 27836.25 | 27869.00 | 27836.25 | 27869.00 | 5501 | 295 | 0 | 27815.71 | 41.285 | 44.627 | 39.403 | 0.925 | 1.048 | 1 | 27921.763 | 27921.687 | 0.076 | 0.084 | -0.008 | 0 | 0 | L0S0
5235 | 2026-11-10 16:06:14 | 27869.00 | 27901.75 | 27869.00 | 27901.75 | 1358 | 186 | 0 | 27815.88 | 40.675 | 44.508 | 39.394 | 0.914 | 1.033 | 1 | 27935.743 | 27928.240 | 7.503 | 3.253 | 4.251 | 0 | 0 | L0S0
5236 | 2026-11-10 18:00:18 | 27899.50 | 27899.50 | 27866.75 | 27866.75 | 99 | -44 | 0 | 27877.67 | 40.270 | 44.413 | 39.389 | 0.907 | 1.022 | 1 | 27919.500 | 27919.500 | -0.000 | -0.000 | 0.000 | -1 | -1 | L0S0
5237 | 2026-11-10 18:13:41 | 27866.75 | 27899.75 | 27866.75 | 27899.75 | 1817 | 179 | 0 | 27888.18 | 39.751 | 44.299 | 39.381 | 0.897 | 1.009 | 1 | 27952.459 | 27950.227 | 2.232 | 2.229 | 0.003 | 1 | 1 | L0S0
5238 | 2026-11-10 18:16:37 | 27899.75 | 27932.50 | 27899.75 | 27932.50 | 679 | 63 | 0 | 27896.92 | 39.251 | 44.183 | 39.373 | 0.888 | 0.997 | 1 | 27977.736 | 27965.823 | 11.913 | 9.694 | 2.219 | 0 | 0 | L1S0
5239 | 2026-11-10 18:24:41 | 27932.50 | 27965.25 | 27932.50 | 27965.25 | 1309 | 71 | 0 | 27916.17 | 38.786 | 44.069 | 39.364 | 0.880 | 0.985 | 1 | 28017.284 | 28007.587 | 9.697 | 9.697 | 0.000 | 0 | 0 | L1S0
5240 | 2026-11-10 19:49:43 | 27965.25 | 27998.00 | 27965.25 | 27998.00 | 10287 | 497 | 0 | 27967.57 | 38.355 | 43.956 | 39.356 | 0.873 | 0.975 | 1 | 28050.750 | 28050.750 | 0.000 | 0.000 | 0.000 | 0 | 0 | L1S0
5241 | 2026-11-10 20:00:37 | 27998.00 | 28030.75 | 27998.00 | 28030.75 | 2171 | 393 | 0 | 27974.51 | 37.955 | 43.843 | 39.348 | 0.866 | 0.965 | 1 | 28083.360 | 28079.801 | 3.558 | 3.543 | 0.015 | 0 | 0 | L1S0
5242 | 2026-11-10 20:29:59 | 28030.75 | 28063.50 | 28030.75 | 28063.50 | 7540 | 372 | 0 | 27999.14 | 37.583 | 43.733 | 39.340 | 0.859 | 0.955 | 1 | 28116.250 | 28116.147 | 0.103 | 0.103 | -0.000 | 0 | 0 | L1S0
5243 | 2026-11-10 20:36:29 | 28063.50 | 28096.25 | 28063.50 | 28096.25 | 2759 | 277 | 0 | 28008.06 | 37.238 | 43.623 | 39.331 | 0.854 | 0.947 | 1 | 28147.736 | 28140.064 | 7.672 | 7.380 | 0.292 | 0 | 0 | L1S0
5244 | 2026-11-10 20:41:11 | 28096.25 | 28129.00 | 28096.25 | 28129.00 | 2206 | 330 | 0 | 28016.47 | 36.917 | 43.514 | 39.323 | 0.848 | 0.939 | 1 | 28178.489 | 28165.432 | 13.057 | 12.512 | 0.544 | 0 | 0 | L1S0
5245 | 2026-11-10 22:07:00 | 28129.00 | 28161.75 | 28129.00 | 28161.75 | 15204 | -166 | 0 | 28062.82 | 36.620 | 43.406 | 39.315 | 0.844 | 0.931 | 1 | 28214.500 | 28214.500 | 0.000 | 0.000 | 0.000 | 0 | 0 | L1S0
5246 | 2026-11-10 22:52:10 | 28161.75 | 28194.50 | 28161.75 | 28194.50 | 7240 | -78 | 0 | 28079.86 | 36.343 | 43.300 | 39.307 | 0.839 | 0.925 | 1 | 28247.250 | 28247.246 | 0.004 | 0.004 | 0.000 | 0 | 0 | L1S0
5247 | 2026-11-11 00:05:04 | 28194.50 | 28227.25 | 28194.50 | 28227.25 | 9579 | 173 | 0 | 28101.33 | 36.087 | 43.194 | 39.298 | 0.835 | 0.918 | 1 | 28280.000 | 28280.000 | 0.000 | 0.000 | -0.000 | 0 | 0 | L1S0
5248 | 2026-11-11 01:17:54 | 28227.25 | 28260.00 | 28227.25 | 28260.00 | 9522 | 336 | 0 | 28121.31 | 35.848 | 43.090 | 39.290 | 0.832 | 0.912 | 1 | 28312.750 | 28312.750 | 0.000 | 0.000 | 0.000 | 0 | 0 | L1S0
5249 | 2026-11-11 02:11:05 | 28237.25 | 28237.25 | 28204.50 | 28204.50 | 2005 | -227 | 0 | 28123.92 | 37.252 | 43.214 | 39.311 | 0.862 | 0.948 | 1 | 28257.250 | 28257.251 | -0.001 | -0.001 | -0.000 | -1 | -1 | L1S0
5250 | 2026-11-11 02:57:58 | 28204.50 | 28237.50 | 28204.50 | 28237.50 | 6088 | 260 | 0 | 28131.87 | 36.948 | 43.112 | 39.303 | 0.857 | 0.940 | 1 | 28290.250 | 28290.247 | 0.003 | 0.003 | 0.000 | 1 | 1 | L1S0
```


## SPEC (LNH01; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible London signal on trading dates 2026-10-30, 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates; the base-signal bars come from the locally rebuilt lbrk_3_40 rows (2026-08..11, corrected scales). Cross-reference: bar row builder = "Bar row" section above; trigger, filters, 60-bar vector = code-level section; entry + bracket = block right below. The 60-bar vector is 60 consecutive bars of the continuous row ending at the last PASS London signal (2026-11-11 02:57 ET for LNH01).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `lbrk_3_40`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s60_T0_cd5`: target 40 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 5 eligible London signals listed (the date has 23 base signals in all sessions; the other 18 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1 (value) | B_ma_kama (value) | ALL | TAKEN
2026-10-30 02:12:20 | 4217 | E | -1 | -1 | BLOCK vr1.219 | PASS state-1 | BLOCK | -
2026-10-30 02:18:08 | 4218 | E | +1 | +1 | BLOCK vr1.188 | BLOCK state-1 | BLOCK | -
2026-10-30 02:47:39 | 4222 | E | -1 | -1 | BLOCK vr1.192 | PASS state-1 | BLOCK | -
2026-10-30 04:54:24 | 4226 | E | +1 | +1 | BLOCK vr1.195 | BLOCK state-1 | BLOCK | -
2026-10-30 05:33:04 | 4228 | E | -1 | -1 | BLOCK vr1.301 | PASS state-1 | BLOCK | -
```
##### trading date 20261106: 6 eligible London signals listed (the date has 39 base signals in all sessions; the other 33 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-06 02:03:04 | 4906 | E | +1 | +1 | BLOCK vr1.458 | PASS state+1 | BLOCK | -
2026-11-06 02:04:57 | 4907 | E | -1 | -1 | BLOCK vr1.410 | PASS state-1 | BLOCK | -
2026-11-06 02:40:33 | 4912 | E | +1 | +1 | BLOCK vr1.326 | BLOCK state-1 | BLOCK | -
2026-11-06 04:50:52 | 4925 | E | -1 | -1 | BLOCK vr1.102 | BLOCK state+1 | BLOCK | -
2026-11-06 06:34:57 | 4929 | E | +1 | +1 | BLOCK vr1.131 | PASS state+1 | BLOCK | -
2026-11-06 08:12:20 | 4932 | E | -1 | -1 | BLOCK vr1.281 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 4 eligible London signals listed (the date has 27 base signals in all sessions; the other 23 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-09 02:10:44 | 5067 | E | +1 | +1 | BLOCK vr1.002 | BLOCK state-1 | BLOCK | -
2026-11-09 02:17:21 | 5069 | E | -1 | -1 | PASS vr0.975 | PASS state-1 | PASS | TAKEN
2026-11-09 03:05:04 | 5080 | E | +1 | +1 | PASS vr0.975 | PASS state+1 | PASS | TAKEN
2026-11-09 08:14:00 | 5096 | E | -1 | -1 | PASS vr0.968 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 5 eligible London signals listed (the date has 24 base signals in all sessions; the other 19 are London / NY / part-1 bars and are not traded by this London book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-10 02:09:55 | 5160 | E | -1 | -1 | BLOCK vr1.505 | PASS state-1 | BLOCK | -
2026-11-10 02:43:26 | 5161 | E | +1 | +1 | BLOCK vr1.459 | BLOCK state-1 | BLOCK | -
2026-11-10 04:00:06 | 5163 | E | -1 | -1 | BLOCK vr1.435 | PASS state-1 | BLOCK | -
2026-11-10 04:47:07 | 5166 | E | +1 | +1 | BLOCK vr1.496 | PASS state+1 | BLOCK | -
2026-11-10 05:45:08 | 5167 | E | -1 | -1 | BLOCK vr1.627 | PASS state-1 | BLOCK | -
```

