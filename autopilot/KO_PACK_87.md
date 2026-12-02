# KO_PACK_87: NMU07 (NY AM, pasl_10, trend_ma_ema_cross_85646, filters ema200+vr100_1.5+B_ma_kama, bracket e_t60_s120_T0_cd5, WITH) - NY AM add-on candidate next to NY-FIB (NMU read) (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NMU_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +18,807 / +18,379 / +33,278 / +19,455 / +14,736; Aug-Oct 2023 +7,554, Jan-Mar 2025 -522; max DD 12,601; worst week 7,004; 42 months +109,205; 689 trades; long share 0.55; all five periods positive True; corr with NY-FIB -0.023, with the stack +0.020. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out add-on next to NY-FIB 10 of 10 splits, income +19.1%, DD -2.6%, worst block -5.9%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +21,545 on 125 trades; tape chain, not the exact engine).
**Direction label:** WITH trigger as emitted by the module (module side traded as emitted).
Family note (NMU read): NMC01 (pack 76) shares the trigger trend_ma_ema_cross_85646 and the pasl_10 row with NMU07 (different filter set and bracket); NMU18 and NMU07 share the pasl_10 row.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `pasl_10`, base `LAD_trend_ma_ema_cross_85646_both_WITH`, filter set `ema200+vr100_1.5+B_ma_kama`, bracket `e_t60_s120_T0_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

## Bar row: pasl_10 (price-action swing legs; scale-dependent)
```
# th_bars/kernels.py k_pasl (verbatim)
@njit(cache=True)
def k_pasl(ts,px,sz,side,iid,key,thmin,kf,cap):
    """price-action swing legs: like directional-change legs, but the reversal needed to confirm a pivot is max(thmin, kf * length of the previous completed leg) ticks (a retrace of kf of the last leg = a pivot)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; ext=0; st=0; vol=0;n=0;dlt=0;t0=0; ehi=0; elo=0; te=0; last=0.0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]
        if not started:
            started=True; d=0; ehi=p; elo=p; st=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]; last=0.0
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        th=max(float(thmin[i]),kf*last)
        if d==0:
            if p>ehi: ehi=p
            if p<elo: elo=p
            if p-elo>=th: d=1; st=elo; ext=p; te=ts[i]
            elif ehi-p>=th: d=-1; st=ehi; ext=p; te=ts[i]
        elif d==1:
            if p>ext: ext=p; te=ts[i]
            elif ext-p>=th:
                _emit(out,nb,key[i],bidx,st,ext,st,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(ext-st); st=ext; d=-1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
        else:
            if p<ext: ext=p; te=ts[i]
            elif p-ext>=th:
                _emit(out,nb,key[i],bidx,st,st,ext,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                last=float(st-ext); st=ext; d=1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
    return out[:nb]
# th_bars/kernels.py _emit (verbatim)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
# th_bars/build_month.py call: save(f'pasl_{p}', k_pasl(ts,px,sz,side,iid,key,rs(p),0.5,cap)) with rs = lambda p: np.maximum(2,np.round(p*S['rng'])).astype(np.int64); p = 10
```
Plain description: prices in ticks. thmin = max(2, round(10 x s_rng(td))) ticks per print (table below), kf = 0.5. The reversal needed to confirm a pivot is th = max(thmin, 0.5 x length of the previous completed leg) ticks. A leg is emitted (one bar per completed swing leg: open = leg start, close = leg extreme, high/low accordingly) when price retraces th from the running extreme; known_ts = the retracing print's time (the bar is known when the reversal is confirmed, not at the extreme); the next leg starts at the old extreme. d = 0 start: direction set when price moves th off the running low/high. Session or contract change restarts the state (started = False, last = 0). ENTRY is at the closing of that confirmation print: market order stamped t_close + 1 s.
| trading date | abs_rng (points, median of prior 20 table rows) | s_rng = abs_rng / 191.5 | thmin = max(2, round(10 x s_rng)) ticks | in points |
|---|---|---|---|---|
| 20261106 | 561.000 | 2.929504 | 29 | 7.25 |
| 20261109 | 583.750 | 3.048303 | 30 | 7.50 |
| 20261110 | 625.375 | 3.265666 | 33 | 8.25 |
 Rule: s_rng(td) = median of the prior up to 20 rows of the corrected stats table `rng` (rows > 0, at least 5; else the median of the first 60 rows) / R0, R0 rng = 191.5 pt (autopilot/EX_SCALEFIX_stats_day_fixed.csv); one value per trading date, the same for every session of that date; np.round is half-to-even. Arithmetic only (no in-sample / held-out label).

## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=3 regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pasl_10, 471759 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:36:15 ET; base LAD_trend_ma_ema_cross_85646_both_WITH; filter set ema200+vr100_1.5+B_ma_kama; mask 1048708)
- last PASS signal bar of this run = 471538 (2026-11-13 11:04:00 ET); base signals in eligible NY AM bars 3443, pass 1787 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMU07: row pasl_10, trigger trig_trend_ma_ema / cross / {"len": 20, "width": 2, "hyst": 0.0}, filter set ema200+vr100_1.5+B_ma_kama
#### Trigger: trig_trend_ma_ema variant cross {"len": 20, "width": 2, "hyst": 0.0} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_trend_ma_ema.py and helpers (verbatim)
"""trend flips of EMA: price-vs-MA and fast/slow cross, with optional hysteresis band (vol units). W-GRIDA.
variants: price / cross (plain, ATR(14) unit) and price_native / cross_native (see trend_common docstring).
dict keys: len (=MA length / fast length), width (price*: hysteresis band in vol units; cross: slow/fast ratio; cross_native: hysteresis band in vol units, ratio fixed 3)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "ma_ema"
DEFAULTS = dict(variant="price", len=20, width=0.0)
GRID = {
 "price": [dict(len=n, width=w) for n in (10, 20, 50, 100) for w in (0.0, 0.25, 0.5)],
 "cross": [dict(len=n, width=r, hyst=0.0) for n in (5, 10, 20, 30) for r in (2, 3, 4)],
 "price_native": [dict(len=n, width=w) for n in (10, 20, 50, 100) for w in (0.25, 0.5, 1.0)],
 "cross_native": [dict(len=n, width=w, ratio=3) for n in (5, 10, 20, 30) for w in (0.25, 0.5, 1.0)],
}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); c = b["c"]
    if base == "price":
        m = tc.ma("ema", c, tc.leff(bars, b, params["len"], v)); w = float(params["width"])
        a = tc.vol(bars, b, v, 14) * w if w > 0 else 0.0
        return tc.hold(c > m + a, c < m - a)
    nf = tc.leff(bars, b, params["len"], v); r = params["ratio"] if v == "cross_native" else params["width"]
    f = tc.ma("ema", c, nf); s = tc.ma("ema", c, min(int(round(nf * r)), 300)); h = float(params["width"]) if v == "cross_native" else 0.0
    a = tc.vol(bars, b, v, 14) * h if h > 0 else 0.0
    return tc.hold(f > s + a, f < s - a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

```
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 2, 7, 20. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema200 | atr14 | atr100 | atr800 | vr100 | vr800 | state_ma_kama | module side | trade side | bits (word & mask == mask) L,S
471479 | 2026-11-13 10:43:32 | 27807.00 | 27807.00 | 27790.00 | 27790.00 | 42 | 22 | 0 | 28174.10 | 28100.90 | 27.150 | 38.813 | 33.564 | 0.699 | 0.809 | -1 | 0 | 0 | L0S1
471480 | 2026-11-13 10:43:46 | 27790.00 | 27812.75 | 27790.00 | 27812.75 | 332 | 8 | 0 | 28173.80 | 28098.04 | 26.835 | 38.653 | 33.551 | 0.694 | 0.800 | -1 | 0 | 0 | L0S1
471481 | 2026-11-13 10:43:55 | 27812.75 | 27812.75 | 27796.75 | 27796.75 | 209 | 29 | 0 | 28173.61 | 28095.04 | 26.061 | 38.426 | 33.529 | 0.678 | 0.777 | -1 | 0 | 0 | L0S1
471482 | 2026-11-13 10:43:56 | 27796.75 | 27815.00 | 27796.75 | 27815.00 | 119 | 41 | 0 | 28173.51 | 28092.25 | 25.503 | 38.225 | 33.510 | 0.667 | 0.761 | -1 | 0 | 0 | L0S1
471483 | 2026-11-13 10:44:12 | 27815.00 | 27815.00 | 27762.50 | 27762.50 | 950 | -222 | 0 | 28172.60 | 28088.97 | 27.432 | 38.367 | 33.533 | 0.715 | 0.818 | -1 | 0 | 0 | L0S1
471484 | 2026-11-13 10:46:04 | 27762.50 | 27825.00 | 27762.50 | 27825.00 | 4025 | 283 | 0 | 28169.02 | 28086.34 | 29.937 | 38.609 | 33.569 | 0.775 | 0.892 | -1 | 0 | 0 | L0S1
471485 | 2026-11-13 10:47:02 | 27825.00 | 27825.00 | 27765.75 | 27765.75 | 2351 | -85 | 0 | 28166.86 | 28083.15 | 32.030 | 38.815 | 33.602 | 0.825 | 0.953 | -1 | 0 | 0 | L0S1
471486 | 2026-11-13 10:48:05 | 27765.75 | 27820.50 | 27765.75 | 27820.50 | 2189 | -21 | 0 | 28164.96 | 28080.54 | 33.653 | 38.974 | 33.628 | 0.863 | 1.001 | -1 | 0 | 0 | L0S1
471487 | 2026-11-13 10:48:38 | 27820.50 | 27820.50 | 27773.50 | 27773.50 | 1071 | 37 | 0 | 28164.00 | 28077.48 | 34.607 | 39.055 | 33.645 | 0.886 | 1.029 | -1 | 0 | 0 | L0S1
471488 | 2026-11-13 10:51:03 | 27773.50 | 27841.75 | 27773.50 | 27841.75 | 5642 | 404 | 0 | 28159.43 | 28075.14 | 37.010 | 39.347 | 33.688 | 0.941 | 1.099 | -1 | 0 | 0 | L0S1
471489 | 2026-11-13 10:51:53 | 27841.75 | 27841.75 | 27815.00 | 27815.00 | 1902 | 12 | 0 | 28157.94 | 28072.55 | 36.277 | 39.221 | 33.679 | 0.925 | 1.077 | -1 | 0 | 0 | L0S1
471490 | 2026-11-13 10:52:05 | 27815.00 | 27869.25 | 27815.00 | 27869.25 | 943 | 227 | 0 | 28157.27 | 28070.53 | 37.561 | 39.371 | 33.705 | 0.954 | 1.114 | -1 | 0 | 0 | L0S1
471491 | 2026-11-13 10:52:18 | 27869.25 | 27869.25 | 27855.50 | 27855.50 | 559 | 207 | 0 | 28156.88 | 28068.39 | 35.860 | 39.115 | 33.680 | 0.917 | 1.065 | -1 | 0 | 0 | L0S1
471492 | 2026-11-13 10:52:19 | 27855.50 | 27883.50 | 27855.50 | 27883.50 | 96 | -16 | 0 | 28156.82 | 28066.55 | 35.298 | 39.004 | 33.673 | 0.905 | 1.048 | -1 | 0 | 0 | L0S1
471493 | 2026-11-13 10:52:53 | 27883.50 | 27883.50 | 27833.50 | 27833.50 | 1654 | -162 | 0 | 28155.64 | 28064.23 | 36.349 | 39.114 | 33.693 | 0.929 | 1.079 | -1 | 0 | 0 | L0S1
471494 | 2026-11-13 10:53:29 | 27833.50 | 27873.75 | 27833.50 | 27873.75 | 1556 | 14 | 0 | 28154.58 | 28062.33 | 36.627 | 39.125 | 33.702 | 0.936 | 1.087 | -1 | 1 | 1 | L0S1
471495 | 2026-11-13 10:53:43 | 27873.75 | 27873.75 | 27813.25 | 27813.25 | 766 | -54 | 0 | 28154.01 | 28059.86 | 38.332 | 39.339 | 33.735 | 0.974 | 1.136 | -1 | 0 | 0 | L0S1
471496 | 2026-11-13 10:54:07 | 27813.25 | 27841.75 | 27813.25 | 27841.75 | 1079 | -149 | 0 | 28153.21 | 28057.69 | 37.630 | 39.230 | 33.729 | 0.959 | 1.116 | -1 | 0 | 0 | L0S1
471497 | 2026-11-13 10:54:10 | 27841.75 | 27841.75 | 27806.00 | 27806.00 | 138 | 24 | 0 | 28153.11 | 28055.18 | 37.496 | 39.195 | 33.731 | 0.957 | 1.112 | -1 | 0 | 0 | L0S1
471498 | 2026-11-13 10:54:31 | 27806.00 | 27821.00 | 27806.00 | 27821.00 | 571 | -51 | 0 | 28152.66 | 28052.85 | 35.889 | 38.954 | 33.708 | 0.921 | 1.065 | -1 | 0 | 0 | L0S1
471499 | 2026-11-13 10:54:33 | 27821.00 | 27821.00 | 27798.25 | 27798.25 | 101 | -29 | 0 | 28152.58 | 28050.32 | 34.951 | 38.791 | 33.694 | 0.901 | 1.037 | -1 | -1 | -1 | L0S1
471500 | 2026-11-13 10:54:54 | 27798.25 | 27811.75 | 27798.25 | 27811.75 | 434 | 46 | 0 | 28152.24 | 28047.94 | 33.418 | 38.539 | 33.669 | 0.867 | 0.993 | -1 | 0 | 0 | L0S1
471501 | 2026-11-13 10:54:57 | 27811.75 | 27811.75 | 27792.00 | 27792.00 | 138 | -26 | 0 | 28152.13 | 28045.40 | 32.442 | 38.351 | 33.651 | 0.846 | 0.964 | -1 | 0 | 0 | L0S1
471502 | 2026-11-13 10:55:00 | 27792.00 | 27800.50 | 27792.00 | 27800.50 | 95 | -27 | 0 | 28152.05 | 28042.96 | 30.732 | 38.052 | 33.620 | 0.808 | 0.914 | -1 | 0 | 0 | L0S1
471503 | 2026-11-13 10:55:02 | 27800.50 | 27800.50 | 27787.75 | 27787.75 | 97 | 5 | 0 | 28151.97 | 28040.42 | 29.447 | 37.799 | 33.594 | 0.779 | 0.877 | -1 | 0 | 0 | L0S1
471504 | 2026-11-13 10:55:06 | 27787.75 | 27804.25 | 27787.75 | 27804.25 | 105 | 17 | 0 | 28151.89 | 28038.07 | 28.523 | 37.586 | 33.572 | 0.759 | 0.850 | -1 | 0 | 0 | L0S1
471505 | 2026-11-13 10:55:11 | 27804.25 | 27804.25 | 27795.50 | 27795.50 | 120 | 8 | 0 | 28151.79 | 28035.66 | 27.110 | 37.298 | 33.541 | 0.727 | 0.808 | -1 | 0 | 0 | L0S1
471506 | 2026-11-13 10:55:15 | 27795.50 | 27808.75 | 27795.50 | 27808.75 | 106 | 20 | 0 | 28151.70 | 28033.40 | 26.120 | 37.057 | 33.516 | 0.705 | 0.779 | -1 | 0 | 0 | L0S1
471507 | 2026-11-13 10:55:21 | 27808.75 | 27808.75 | 27786.75 | 27786.75 | 160 | -22 | 0 | 28151.57 | 28030.95 | 25.826 | 36.907 | 33.502 | 0.700 | 0.771 | -1 | 0 | 0 | L0S1
471508 | 2026-11-13 10:55:35 | 27786.75 | 27797.00 | 27786.75 | 27797.00 | 305 | -43 | 0 | 28151.32 | 28028.62 | 24.713 | 36.640 | 33.473 | 0.674 | 0.738 | -1 | 0 | 0 | L0S1
471509 | 2026-11-13 10:55:37 | 27797.00 | 27797.00 | 27783.25 | 27783.25 | 127 | 27 | 0 | 28151.22 | 28026.18 | 23.930 | 36.411 | 33.448 | 0.657 | 0.715 | -1 | 0 | 0 | L0S1
471510 | 2026-11-13 10:55:49 | 27783.25 | 27799.75 | 27783.25 | 27799.75 | 215 | 25 | 0 | 28151.04 | 28023.92 | 23.400 | 36.212 | 33.427 | 0.646 | 0.700 | -1 | 0 | 0 | L0S1
471511 | 2026-11-13 10:55:56 | 27799.75 | 27799.75 | 27773.75 | 27773.75 | 266 | -60 | 0 | 28150.82 | 28021.43 | 23.585 | 36.110 | 33.417 | 0.653 | 0.706 | -1 | 0 | 0 | L0S1
471512 | 2026-11-13 10:56:03 | 27773.75 | 27808.25 | 27773.75 | 27808.25 | 355 | 57 | 0 | 28150.53 | 28019.31 | 24.365 | 36.094 | 33.419 | 0.675 | 0.729 | -1 | 0 | 0 | L0S1
471513 | 2026-11-13 10:56:22 | 27808.25 | 27808.25 | 27794.50 | 27794.50 | 380 | 34 | 0 | 28150.23 | 28017.08 | 23.607 | 35.870 | 33.394 | 0.658 | 0.707 | -1 | 0 | 0 | L0S1
471514 | 2026-11-13 10:56:26 | 27794.50 | 27824.75 | 27794.50 | 27824.75 | 288 | 12 | 0 | 28150.01 | 28015.16 | 24.081 | 35.814 | 33.390 | 0.672 | 0.721 | -1 | 0 | 0 | L0S1
471515 | 2026-11-13 10:56:34 | 27824.75 | 27824.75 | 27815.25 | 27815.25 | 256 | 32 | 0 | 28149.81 | 28013.17 | 23.040 | 35.551 | 33.360 | 0.648 | 0.691 | -1 | 0 | 0 | L0S1
471516 | 2026-11-13 10:56:36 | 27815.25 | 27831.75 | 27815.25 | 27831.75 | 70 | -22 | 0 | 28149.76 | 28011.37 | 22.573 | 35.361 | 33.339 | 0.638 | 0.677 | -1 | 0 | 0 | L0S1
471517 | 2026-11-13 10:56:38 | 27831.75 | 27831.75 | 27823.25 | 27823.25 | 67 | 15 | 0 | 28149.71 | 28009.50 | 21.567 | 35.092 | 33.308 | 0.615 | 0.648 | -1 | 0 | 0 | L0S1
471518 | 2026-11-13 10:56:41 | 27823.25 | 27834.00 | 27823.25 | 27834.00 | 72 | 0 | 0 | 28149.66 | 28007.75 | 20.795 | 34.849 | 33.280 | 0.597 | 0.625 | -1 | 0 | 0 | L0S1
471519 | 2026-11-13 10:56:50 | 27834.00 | 27834.00 | 27811.25 | 27811.25 | 272 | -8 | 0 | 28149.46 | 28005.79 | 20.934 | 34.728 | 33.267 | 0.603 | 0.629 | -1 | 0 | 0 | L0S1
471520 | 2026-11-13 10:56:54 | 27811.25 | 27820.50 | 27811.25 | 27820.50 | 136 | -32 | 0 | 28149.35 | 28003.95 | 20.100 | 34.473 | 33.237 | 0.583 | 0.605 | -1 | 0 | 0 | L0S1
471521 | 2026-11-13 10:56:57 | 27820.50 | 27820.50 | 27808.50 | 27808.50 | 53 | 7 | 0 | 28149.31 | 28002.01 | 19.521 | 34.248 | 33.210 | 0.570 | 0.588 | -1 | 0 | 0 | L0S1
471522 | 2026-11-13 10:57:10 | 27808.50 | 27826.75 | 27808.50 | 27826.75 | 382 | -68 | 0 | 28149.03 | 28000.26 | 19.430 | 34.088 | 33.192 | 0.570 | 0.585 | -1 | 1 | 1 | L0S1
471523 | 2026-11-13 10:57:15 | 27826.75 | 27826.75 | 27816.25 | 27816.25 | 105 | 25 | 0 | 28148.95 | 27998.43 | 18.793 | 33.852 | 33.163 | 0.555 | 0.567 | -1 | 0 | 0 | L0S1
471524 | 2026-11-13 10:57:22 | 27816.25 | 27839.25 | 27816.25 | 27839.25 | 242 | 36 | 0 | 28148.77 | 27996.85 | 19.093 | 33.744 | 33.151 | 0.566 | 0.576 | -1 | 0 | 0 | L0S1
471525 | 2026-11-13 10:57:26 | 27839.25 | 27839.25 | 27821.50 | 27821.50 | 146 | 6 | 0 | 28148.67 | 27995.10 | 18.997 | 33.584 | 33.131 | 0.566 | 0.573 | -1 | 0 | 0 | L0S1
471526 | 2026-11-13 10:57:28 | 27821.50 | 27833.25 | 27821.50 | 27833.25 | 72 | -10 | 0 | 28148.62 | 27993.49 | 18.479 | 33.365 | 33.105 | 0.554 | 0.558 | -1 | 0 | 0 | L0S1
471527 | 2026-11-13 10:57:31 | 27833.25 | 27833.25 | 27810.75 | 27810.75 | 126 | -18 | 0 | 28148.52 | 27991.67 | 18.767 | 33.257 | 33.091 | 0.564 | 0.567 | -1 | 0 | 0 | L0S1
471528 | 2026-11-13 10:57:43 | 27810.75 | 27834.75 | 27810.75 | 27834.75 | 257 | 47 | 0 | 28148.33 | 27990.11 | 19.140 | 33.164 | 33.080 | 0.577 | 0.579 | -1 | 0 | 0 | L0S1
471529 | 2026-11-13 10:57:56 | 27834.75 | 27834.75 | 27807.25 | 27807.25 | 305 | 1 | 0 | 28148.10 | 27988.29 | 19.738 | 33.108 | 33.073 | 0.596 | 0.597 | -1 | 0 | 0 | L0S1
471530 | 2026-11-13 10:58:27 | 27807.25 | 27844.50 | 27807.25 | 27844.50 | 670 | 0 | 0 | 28147.62 | 27986.86 | 20.988 | 33.149 | 33.078 | 0.633 | 0.635 | -1 | 0 | 0 | L0S1
471531 | 2026-11-13 10:59:24 | 27844.50 | 27844.50 | 27820.00 | 27820.00 | 1032 | 2 | 0 | 28146.88 | 27985.20 | 21.239 | 33.063 | 33.068 | 0.642 | 0.642 | -1 | 0 | 0 | L0S1
471532 | 2026-11-13 10:59:29 | 27820.00 | 27839.25 | 27820.00 | 27839.25 | 114 | -2 | 0 | 28146.80 | 27983.75 | 21.097 | 32.924 | 33.050 | 0.641 | 0.638 | -1 | 0 | 0 | L0S1
471533 | 2026-11-13 10:59:38 | 27839.25 | 27839.25 | 27822.75 | 27822.75 | 161 | 5 | 0 | 28146.68 | 27982.15 | 20.769 | 32.760 | 33.030 | 0.634 | 0.629 | -1 | 0 | 0 | L0S1
471534 | 2026-11-13 10:59:55 | 27822.75 | 27838.75 | 27822.75 | 27838.75 | 247 | 15 | 0 | 28146.51 | 27980.72 | 20.428 | 32.593 | 33.008 | 0.627 | 0.619 | -1 | 0 | 0 | L0S1
471535 | 2026-11-13 11:00:14 | 27838.75 | 27838.75 | 27798.25 | 27798.25 | 750 | -86 | 0 | 28145.94 | 27978.91 | 21.862 | 32.672 | 33.018 | 0.669 | 0.662 | -1 | 0 | 0 | L0S1
471536 | 2026-11-13 11:01:02 | 27798.25 | 27833.75 | 27798.25 | 27833.75 | 1093 | 67 | 0 | 28145.15 | 27977.46 | 22.836 | 32.700 | 33.021 | 0.698 | 0.692 | -1 | 0 | 0 | L0S1
471537 | 2026-11-13 11:02:16 | 27833.75 | 27833.75 | 27767.75 | 27767.75 | 2572 | -84 | 0 | 28143.11 | 27975.37 | 25.919 | 33.033 | 33.062 | 0.785 | 0.784 | -1 | 0 | 0 | L0S1
471538 | 2026-11-13 11:04:00 | 27767.75 | 27800.25 | 27767.75 | 27800.25 | 2219 | -105 | 0 | 28141.36 | 27973.63 | 26.389 | 33.028 | 33.061 | 0.799 | 0.798 | -1 | -1 | -1 | L0S1
```


## SPEC (NMU07; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pasl_10`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T0_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 4 eligible NY AM signals listed (the date has 35 base signals in all sessions; the other 31 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr100<=1.5 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-06 09:35:14 | 468629 | E | -1 | -1 | PASS c27037.75 ema200 27112.39 | BLOCK vr1.558 | PASS state-1 | BLOCK | -
2026-11-06 09:42:53 | 468630 | E | +1 | +1 | PASS c27307.75 ema200 27114.34 | BLOCK vr1.831 | PASS state+1 | BLOCK | -
2026-11-06 10:03:58 | 468707 | E | -1 | -1 | BLOCK c27273.75 ema200 27231.95 | PASS vr0.946 | PASS state-1 | BLOCK | -
2026-11-06 11:30:30 | 468841 | E | +1 | +1 | PASS c27207.75 ema200 27202.98 | PASS vr1.123 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261109: 0 eligible NY AM signals listed (the date has 12 base signals in all sessions; the other 12 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr100<=1.5 (value) | B_ma_kama (value) | ALL | TAKEN
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 6 base signals in all sessions; the other 4 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr100<=1.5 (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-10 09:40:16 | 469879 | E | +1 | +1 | BLOCK c27830.75 ema200 27841.66 | PASS vr1.003 | PASS state+1 | BLOCK | -
2026-11-10 10:17:54 | 469974 | E | -1 | -1 | BLOCK c27960.25 ema200 27910.62 | PASS vr0.777 | PASS state-1 | BLOCK | -
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NMU07 = NG138; EX-PACKS 2026-12-02; tape list = EX-LON2's u1_series.pkl, tape, in-sample)
- 20261106: AGREE. Tape entries none; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) none.
- 20261109: AGREE. Tape entries none; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) none.
- 20261110: AGREE. Tape entries none; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) none.
Overall: every TAKEN entry reproduces the tape list (entry within 3 s after bar close + 1 s).
Note: NMU07 has NO TAKEN trade on these three dates (every eligible signal is blocked by a filter), so this check is a negative test only (the PASS/BLOCK values in the table carry the information); NMC01 (pack 76, same trigger) has trades on 11-06 and 11-10.


FLAG (EX-LON2, 2026-12-02T21:45:28Z): held-out worst block -5.9% = WORSE than the NY-FIB base (the only clean NMU passer with a worse worst block); DD -2.6% and income +19.1% are better. Exact, in-sample / held-out as labelled above.
