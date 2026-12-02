# KO_PACK_86: NMU18 (NY AM, pasl_10, structure_swing_bos_92491, filters vwap+ema100+lb20+vr100_1.2+dlt+B_supertrend, bracket e_t120_s60_T60_cd5, WITH) - NY AM add-on candidate next to NY-FIB (NMU read) (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NMU_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +30,532 / +32,917 / +17,399 / +20,361 / +5,374; Aug-Oct 2023 -11,758, Jan-Mar 2025 +14,257; max DD 32,338; worst week 9,529; 42 months +91,140; 969 trades; long share 0.53; all five periods positive True; corr with NY-FIB +0.122, with the stack +0.130. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out add-on next to NY-FIB 10 of 10 splits, income +22.8%, DD -2.0%, worst block -1.0%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +38,770 on 174 trades; tape chain, not the exact engine).
**Direction label:** WITH trigger as emitted by the module (module side traded as emitted).
Family note (NMU read): NMC01 (pack 76) shares the trigger trend_ma_ema_cross_85646 and the pasl_10 row with NMU07 (different filter set and bracket); NMU18 and NMU07 share the pasl_10 row.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `pasl_10`, base `LAD_structure_swing_bos_92491_both_WITH`, filter set `vwap+ema100+lb20+vr100_1.2+dlt+B_supertrend`, bracket `e_t120_s60_T60_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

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
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pasl_10, 471759 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:36:15 ET; base LAD_structure_swing_bos_92491_both_WITH; filter set vwap+ema100+lb20+vr100_1.2+dlt+B_supertrend; mask 12371)
- last PASS signal bar of this run = 471387 (2026-11-13 09:37:43 ET); base signals in eligible NY AM bars 6692, pass 2644 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NMU18: row pasl_10, trigger trig_structure_swing / bos / {"k": 2, "buf": 0.0}, filter set vwap+ema100+lb20+vr100_1.2+dlt+B_supertrend
#### Trigger: trig_structure_swing variant bos {"k": 2, "buf": 0.0} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_structure_swing.py and helpers (verbatim)
"""trig_structure_swing.py - W-GRIDB. fractal swing break: BOS = break with the structure, CHoCH = first break against it. Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('structure', 'swing'))

# registry fn (verbatim)
def swing_sig(d, variant, p):
    h, l, c = d['h'], d['l'], d['c']; bos, ch = _swing(h, l, c, atr(h, l, c, 14), int(p['k']), float(p['buf']))
    return bos if variant == 'bos' else ch

# impl_st.swing_sig (verbatim)
def swing_sig(d, variant, p):
    h, l, c = d['h'], d['l'], d['c']; bos, ch = _swing(h, l, c, atr(h, l, c, 14), int(p['k']), float(p['buf']))
    return bos if variant == 'bos' else ch

# impl_st._swing (verbatim)
@nb.njit(cache=True)
def _swing(h, l, c, a, k, buf):
    """pivot high at j: h[j] > all k bars to the left and >= all k bars to the right (confirmed at bar j+k). BOS = close beyond the last swing extreme in the direction of the current structure (structure = direction of the last break); CHoCH = first close beyond the opposite swing (structure flip)."""
    n = len(c); bos = np.zeros(n, np.int8); ch = np.zeros(n, np.int8); st = 0
    SH = np.nan; SL = np.nan; shb = True; slb = True
    for i in range(n):
        j = i - k
        if j >= k:
            ph = True; pl = True
            for m in range(j - k, j):
                if h[m] >= h[j]: ph = False
                if l[m] <= l[j]: pl = False
            for m in range(j + 1, j + k + 1):
                if h[m] > h[j]: ph = False
                if l[m] < l[j]: pl = False
            if ph: SH = h[j]; shb = False
            if pl: SL = l[j]; slb = False
        if (not shb) and (not np.isnan(SH)) and c[i] > SH + buf * a[i]:
            if st == 1: bos[i] = 1
            elif st == -1: ch[i] = 1
            st = 1; shb = True
        elif (not slb) and (not np.isnan(SL)) and c[i] < SL - buf * a[i]:
            if st == -1: bos[i] = -1
            elif st == 1: ch[i] = -1
            st = -1; slb = True
    return bos, ch

# impl_st.atr (verbatim)
@nb.njit(cache=True)
def atr(h, l, c, n):
    a = np.empty(len(c)); t = tr_(h, l, c)
    for i in range(len(c)): a[i] = t[i] if i == 0 else (a[i - 1] * (n - 1) + t[i]) / n
    return a

```
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_supertrend.py (verbatim)
"""Supertrend flip (close crosses trailing band). variants: plain (Wilder ATR len x mult) / native (price: brick*tempo unit, len=bricks; activity: stdev unit, len=clock minutes). W-GRIDA."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "supertrend"
DEFAULTS = dict(variant="plain", len=10, width=3.0)
GRID = {"plain": [dict(len=n, width=m) for n in (7, 10, 14, 20, 30) for m in (2.0, 3.0, 4.0)],
        "native": [dict(len=n, width=m) for n in (7, 10, 14, 20, 30) for m in (2.0, 3.0, 4.5)]}
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]
    a = tc.vol(bars, b, "st_native" if v == "native" else "plain", params["len"])
    _, d = ind.supertrend(b["h"], b["l"], b["c"], a, float(params["width"])); return d.astype(np.int8)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.supertrend (verbatim)
@nb.njit(cache=True)
def supertrend(h, l, c, a, mult):
    """returns (line, dir) dir +1 up-trend (line below price) / -1; a = ATR array. Flip when close crosses the line."""
    n = len(c); line = np.full(n, np.nan); d = np.zeros(n, np.int8); fu = np.nan; fl = np.nan; dr = 1
    for i in range(n):
        if np.isnan(a[i]): continue
        hl2 = (h[i] + l[i]) / 2; bu = hl2 + mult * a[i]; bl = hl2 - mult * a[i]
        if np.isnan(fu):
            fu = bu; fl = bl; dr = 1 if c[i] >= hl2 else -1
        else:
            fu = bu if (bu < fu or c[i - 1] > fu) else fu
            fl = bl if (bl > fl or c[i - 1] < fl) else fl
            if dr == 1 and c[i] < fl: dr = -1
            elif dr == -1 and c[i] > fu: dr = 1
        line[i] = fl if dr == 1 else fu; d[i] = dr
    return line, d
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 1, 4, 6, 12, 13. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | module side | trade side | bits (word & mask == mask) L,S
471328 | 2026-11-13 09:20:07 | 28420.25 | 28472.75 | 28420.25 | 28472.75 | 3284 | 162 | 0 | 28426.06 | 28426.23 | 41.411 | 36.328 | 32.593 | 1.140 | 1.271 | -1 | 0 | 0 | L0S0
471329 | 2026-11-13 09:30:00 | 28391.25 | 28391.25 | 28380.50 | 28380.50 | 324 | -40 | 0 | 28425.98 | 28425.32 | 45.043 | 36.887 | 32.668 | 1.221 | 1.379 | -1 | -1 | -1 | L0S0
471330 | 2026-11-13 09:30:00 | 28380.50 | 28394.25 | 28380.50 | 28394.25 | 101 | -13 | 0 | 28425.95 | 28424.70 | 42.808 | 36.656 | 32.644 | 1.168 | 1.311 | -1 | 0 | 0 | L0S0
471331 | 2026-11-13 09:30:01 | 28394.25 | 28394.25 | 28372.50 | 28372.50 | 428 | -132 | 0 | 28425.83 | 28423.67 | 41.303 | 36.507 | 32.631 | 1.131 | 1.266 | -1 | 0 | 0 | L0S1
471332 | 2026-11-13 09:30:02 | 28372.50 | 28394.75 | 28372.50 | 28394.75 | 179 | -5 | 0 | 28425.78 | 28423.10 | 39.942 | 36.364 | 32.618 | 1.098 | 1.225 | -1 | 0 | 0 | L0S0
471333 | 2026-11-13 09:30:03 | 28394.75 | 28394.75 | 28382.50 | 28382.50 | 124 | 12 | 0 | 28425.75 | 28422.29 | 37.964 | 36.123 | 32.592 | 1.051 | 1.165 | -1 | 0 | 0 | L0S0
471334 | 2026-11-13 09:30:04 | 28382.50 | 28399.00 | 28382.50 | 28399.00 | 121 | 15 | 0 | 28425.73 | 28421.83 | 36.431 | 35.927 | 32.572 | 1.014 | 1.118 | -1 | 0 | 0 | L0S0
471335 | 2026-11-13 09:30:10 | 28399.00 | 28399.00 | 28355.50 | 28355.50 | 743 | -159 | 0 | 28425.46 | 28420.52 | 36.936 | 36.002 | 32.586 | 1.026 | 1.134 | -1 | -1 | -1 | L0S1
471336 | 2026-11-13 09:30:17 | 28355.50 | 28368.75 | 28355.50 | 28368.75 | 762 | -122 | 0 | 28425.17 | 28419.49 | 35.244 | 35.775 | 32.561 | 0.985 | 1.082 | -1 | 0 | 0 | L0S0
471337 | 2026-11-13 09:30:22 | 28368.75 | 28368.75 | 28346.50 | 28346.50 | 296 | -10 | 0 | 28425.04 | 28418.05 | 34.316 | 35.640 | 32.549 | 0.963 | 1.054 | -1 | 0 | 0 | L0S1
471338 | 2026-11-13 09:30:27 | 28346.50 | 28360.25 | 28346.50 | 28360.25 | 224 | -22 | 0 | 28424.94 | 28416.90 | 32.847 | 35.421 | 32.525 | 0.927 | 1.010 | -1 | 0 | 0 | L0S0
471339 | 2026-11-13 09:30:28 | 28360.25 | 28360.25 | 28332.00 | 28332.00 | 241 | -103 | 0 | 28424.81 | 28415.22 | 32.519 | 35.349 | 32.520 | 0.920 | 1.000 | -1 | 0 | 0 | L0S1
471340 | 2026-11-13 09:30:29 | 28332.00 | 28343.00 | 28332.00 | 28343.00 | 163 | -65 | 0 | 28424.73 | 28413.79 | 30.982 | 35.106 | 32.493 | 0.883 | 0.953 | -1 | 0 | 0 | L0S0
471341 | 2026-11-13 09:30:30 | 28343.00 | 28343.00 | 28326.75 | 28326.75 | 88 | -4 | 0 | 28424.67 | 28412.07 | 29.929 | 34.917 | 32.473 | 0.857 | 0.922 | -1 | 0 | 0 | L0S1
471342 | 2026-11-13 09:30:33 | 28326.75 | 28349.50 | 28326.75 | 28349.50 | 341 | 13 | 0 | 28424.50 | 28410.83 | 29.417 | 34.795 | 32.460 | 0.845 | 0.906 | -1 | 0 | 0 | L0S0
471343 | 2026-11-13 09:30:40 | 28349.50 | 28349.50 | 28330.25 | 28330.25 | 508 | -6 | 0 | 28424.22 | 28409.23 | 28.690 | 34.640 | 32.444 | 0.828 | 0.884 | -1 | 0 | 0 | L0S0
471344 | 2026-11-13 09:30:42 | 28330.25 | 28343.50 | 28330.25 | 28343.50 | 158 | -34 | 0 | 28424.14 | 28407.93 | 27.588 | 34.426 | 32.420 | 0.801 | 0.851 | -1 | 0 | 0 | L0S0
471345 | 2026-11-13 09:30:43 | 28343.50 | 28343.50 | 28333.00 | 28333.00 | 118 | 20 | 0 | 28424.07 | 28406.45 | 26.367 | 34.187 | 32.392 | 0.771 | 0.814 | -1 | 0 | 0 | L0S0
471346 | 2026-11-13 09:30:47 | 28333.00 | 28341.50 | 28333.00 | 28341.50 | 168 | -42 | 0 | 28423.98 | 28405.16 | 25.091 | 33.930 | 32.363 | 0.739 | 0.775 | -1 | 0 | 0 | L0S0
471347 | 2026-11-13 09:31:02 | 28341.50 | 28341.50 | 28293.50 | 28293.50 | 1343 | -127 | 0 | 28423.04 | 28402.95 | 26.727 | 34.071 | 32.382 | 0.784 | 0.825 | -1 | -1 | -1 | L0S1
471348 | 2026-11-13 09:31:17 | 28293.50 | 28328.00 | 28293.50 | 28328.00 | 1583 | 159 | 0 | 28422.01 | 28401.47 | 27.282 | 34.075 | 32.385 | 0.801 | 0.842 | -1 | 0 | 0 | L0S0
471349 | 2026-11-13 09:31:20 | 28328.00 | 28328.00 | 28303.00 | 28303.00 | 207 | 49 | 0 | 28421.87 | 28399.52 | 27.119 | 33.984 | 32.376 | 0.798 | 0.838 | -1 | 0 | 0 | L0S0
471350 | 2026-11-13 09:31:32 | 28303.00 | 28362.50 | 28303.00 | 28362.50 | 1228 | 192 | 0 | 28421.28 | 28398.79 | 29.432 | 34.239 | 32.409 | 0.860 | 0.908 | -1 | 0 | 0 | L0S0
471351 | 2026-11-13 09:31:46 | 28362.50 | 28362.50 | 28337.25 | 28337.25 | 1011 | 73 | 0 | 28420.82 | 28397.57 | 29.134 | 34.149 | 32.401 | 0.853 | 0.899 | -1 | 0 | 0 | L0S0
471352 | 2026-11-13 09:31:53 | 28337.25 | 28378.00 | 28337.25 | 28378.00 | 457 | 15 | 0 | 28420.66 | 28397.18 | 29.963 | 34.215 | 32.411 | 0.876 | 0.924 | -1 | 0 | 0 | L0S0
471353 | 2026-11-13 09:32:23 | 28378.00 | 28378.00 | 28345.75 | 28345.75 | 1585 | -3 | 0 | 28420.06 | 28396.16 | 30.127 | 34.196 | 32.411 | 0.881 | 0.930 | -1 | 0 | 0 | L0S0
471354 | 2026-11-13 09:32:35 | 28345.75 | 28385.25 | 28345.75 | 28385.25 | 738 | 78 | 0 | 28419.85 | 28395.94 | 30.796 | 34.249 | 32.420 | 0.899 | 0.950 | -1 | 0 | 0 | L0S0
471355 | 2026-11-13 09:32:58 | 28385.25 | 28385.25 | 28356.25 | 28356.25 | 1198 | 76 | 0 | 28419.47 | 28395.16 | 30.668 | 34.196 | 32.415 | 0.897 | 0.946 | -1 | 0 | 0 | L0S0
471356 | 2026-11-13 09:33:01 | 28356.25 | 28376.00 | 28356.25 | 28376.00 | 117 | -17 | 0 | 28419.44 | 28394.78 | 29.888 | 34.052 | 32.400 | 0.878 | 0.922 | -1 | 0 | 0 | L0S0
471357 | 2026-11-13 09:33:02 | 28376.00 | 28376.00 | 28358.75 | 28358.75 | 80 | 6 | 0 | 28419.41 | 28394.07 | 28.985 | 33.884 | 32.381 | 0.855 | 0.895 | -1 | 0 | 0 | L0S0
471358 | 2026-11-13 09:33:07 | 28358.75 | 28374.50 | 28358.75 | 28374.50 | 183 | -1 | 0 | 28419.36 | 28393.68 | 28.040 | 33.702 | 32.360 | 0.832 | 0.867 | -1 | 0 | 0 | L0S0
471359 | 2026-11-13 09:33:09 | 28374.50 | 28374.50 | 28362.00 | 28362.00 | 95 | -1 | 0 | 28419.33 | 28393.05 | 26.930 | 33.490 | 32.335 | 0.804 | 0.833 | -1 | 0 | 0 | L0S0
471360 | 2026-11-13 09:33:10 | 28362.00 | 28372.25 | 28362.00 | 28372.25 | 21 | -7 | 0 | 28419.32 | 28392.64 | 25.738 | 33.258 | 32.307 | 0.774 | 0.797 | -1 | 0 | 0 | L0S0
471361 | 2026-11-13 09:33:11 | 28372.25 | 28372.25 | 28359.00 | 28359.00 | 55 | 7 | 0 | 28419.30 | 28391.97 | 24.846 | 33.058 | 32.284 | 0.752 | 0.770 | -1 | 0 | 0 | L0S0
471362 | 2026-11-13 09:33:20 | 28359.00 | 28372.75 | 28359.00 | 28372.75 | 331 | -11 | 0 | 28419.20 | 28391.59 | 24.054 | 32.865 | 32.260 | 0.732 | 0.746 | -1 | 0 | 0 | L0S0
471363 | 2026-11-13 09:33:22 | 28372.75 | 28372.75 | 28354.75 | 28354.75 | 126 | -6 | 0 | 28419.16 | 28390.86 | 23.621 | 32.716 | 32.243 | 0.722 | 0.733 | -1 | 0 | 0 | L0S0
471364 | 2026-11-13 09:33:30 | 28354.75 | 28381.25 | 28354.75 | 28381.25 | 392 | 42 | 0 | 28419.05 | 28390.67 | 23.827 | 32.654 | 32.235 | 0.730 | 0.739 | -1 | 0 | 0 | L0S0
471365 | 2026-11-13 09:33:33 | 28381.25 | 28381.25 | 28367.50 | 28367.50 | 126 | -8 | 0 | 28419.02 | 28390.21 | 23.107 | 32.465 | 32.212 | 0.712 | 0.717 | -1 | 0 | 0 | L0S0
471366 | 2026-11-13 09:33:34 | 28367.50 | 28380.75 | 28367.50 | 28380.75 | 48 | -10 | 0 | 28419.01 | 28390.03 | 22.403 | 32.273 | 32.189 | 0.694 | 0.696 | -1 | 0 | 0 | L0S0
471367 | 2026-11-13 09:33:50 | 28380.75 | 28380.75 | 28350.00 | 28350.00 | 590 | -10 | 0 | 28418.81 | 28389.23 | 22.999 | 32.258 | 32.187 | 0.713 | 0.715 | -1 | 0 | 0 | L0S0
471368 | 2026-11-13 09:34:03 | 28350.00 | 28382.75 | 28350.00 | 28382.75 | 527 | 27 | 0 | 28418.66 | 28389.11 | 23.696 | 32.263 | 32.187 | 0.734 | 0.736 | -1 | 0 | 0 | L0S0
471369 | 2026-11-13 09:35:01 | 28382.75 | 28382.75 | 28300.25 | 28300.25 | 2705 | -151 | 0 | 28417.26 | 28387.35 | 27.896 | 32.765 | 32.250 | 0.851 | 0.865 | -1 | 0 | 0 | L0S1
471370 | 2026-11-13 09:35:43 | 28300.25 | 28329.00 | 28300.25 | 28329.00 | 2792 | -226 | 0 | 28415.73 | 28386.19 | 27.957 | 32.725 | 32.246 | 0.854 | 0.867 | -1 | 0 | 0 | L0S0
471371 | 2026-11-13 09:35:44 | 28329.00 | 28329.00 | 28279.75 | 28279.75 | 216 | -22 | 0 | 28415.59 | 28384.08 | 29.478 | 32.890 | 32.267 | 0.896 | 0.914 | -1 | 0 | 0 | L0S1
471372 | 2026-11-13 09:35:52 | 28279.75 | 28294.50 | 28279.75 | 28294.50 | 581 | -161 | 0 | 28415.18 | 28382.31 | 28.426 | 32.709 | 32.245 | 0.869 | 0.882 | -1 | 0 | 0 | L0S0
471373 | 2026-11-13 09:35:53 | 28294.50 | 28294.50 | 28268.00 | 28268.00 | 114 | 42 | 0 | 28415.09 | 28380.05 | 28.288 | 32.647 | 32.238 | 0.867 | 0.877 | -1 | 0 | 0 | L0S0
471374 | 2026-11-13 09:36:09 | 28268.00 | 28304.50 | 28268.00 | 28304.50 | 1271 | 131 | 0 | 28414.23 | 28378.55 | 28.875 | 32.685 | 32.243 | 0.883 | 0.896 | -1 | 0 | 0 | L0S0
471375 | 2026-11-13 09:36:14 | 28304.50 | 28304.50 | 28283.25 | 28283.25 | 551 | 125 | 0 | 28413.85 | 28376.66 | 28.330 | 32.571 | 32.230 | 0.870 | 0.879 | -1 | 0 | 0 | L0S0
471376 | 2026-11-13 09:36:18 | 28283.25 | 28306.50 | 28283.25 | 28306.50 | 219 | -51 | 0 | 28413.71 | 28375.27 | 27.967 | 32.478 | 32.219 | 0.861 | 0.868 | -1 | 0 | 0 | L0S0
471377 | 2026-11-13 09:36:38 | 28306.50 | 28306.50 | 28250.00 | 28250.00 | 1578 | -66 | 0 | 28412.46 | 28372.79 | 30.006 | 32.718 | 32.249 | 0.917 | 0.930 | -1 | 0 | 0 | L0S1
471378 | 2026-11-13 09:36:55 | 28250.00 | 28269.25 | 28250.00 | 28269.25 | 1199 | -253 | 0 | 28411.49 | 28370.74 | 29.237 | 32.583 | 32.233 | 0.897 | 0.907 | -1 | 0 | 0 | L0S0
471379 | 2026-11-13 09:36:56 | 28269.25 | 28269.25 | 28240.00 | 28240.00 | 154 | -26 | 0 | 28411.35 | 28368.15 | 29.238 | 32.550 | 32.229 | 0.898 | 0.907 | -1 | 0 | 0 | L0S1
471380 | 2026-11-13 09:37:01 | 28240.00 | 28255.75 | 28240.00 | 28255.75 | 264 | 22 | 0 | 28411.12 | 28365.93 | 28.275 | 32.382 | 32.208 | 0.873 | 0.878 | -1 | 0 | 0 | L0S0
471381 | 2026-11-13 09:37:04 | 28255.75 | 28255.75 | 28237.25 | 28237.25 | 266 | 18 | 0 | 28410.88 | 28363.38 | 27.577 | 32.243 | 32.191 | 0.855 | 0.857 | -1 | 0 | 0 | L0S0
471382 | 2026-11-13 09:37:07 | 28237.25 | 28247.00 | 28237.25 | 28247.00 | 134 | -20 | 0 | 28410.76 | 28361.07 | 26.303 | 32.018 | 32.163 | 0.822 | 0.818 | -1 | 0 | 0 | L0S0
471383 | 2026-11-13 09:37:14 | 28247.00 | 28247.00 | 28237.25 | 28237.25 | 276 | 66 | 0 | 28410.51 | 28358.62 | 25.121 | 31.795 | 32.135 | 0.790 | 0.782 | -1 | 0 | 0 | L0S0
471384 | 2026-11-13 09:37:23 | 28237.25 | 28268.75 | 28237.25 | 28268.75 | 644 | 44 | 0 | 28409.98 | 28356.84 | 25.576 | 31.792 | 32.134 | 0.804 | 0.796 | -1 | 0 | 0 | L0S0
471385 | 2026-11-13 09:37:37 | 28268.75 | 28268.75 | 28241.25 | 28241.25 | 556 | 60 | 0 | 28409.50 | 28354.55 | 25.714 | 31.749 | 32.129 | 0.810 | 0.800 | -1 | 0 | 0 | L0S0
471386 | 2026-11-13 09:37:39 | 28241.25 | 28257.50 | 28241.25 | 28257.50 | 96 | -16 | 0 | 28409.42 | 28352.63 | 25.038 | 31.594 | 32.109 | 0.792 | 0.780 | -1 | 0 | 0 | L0S0
471387 | 2026-11-13 09:37:43 | 28257.50 | 28257.50 | 28233.00 | 28233.00 | 379 | -51 | 0 | 28409.08 | 28350.26 | 24.999 | 31.523 | 32.099 | 0.793 | 0.779 | -1 | -1 | -1 | L0S1
```


## SPEC (NMU18; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pasl_10`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T60_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 10 eligible NY AM signals listed (the date has 52 base signals in all sessions; the other 42 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema100 (value) | break20 (value) | vr100<=1.2 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-06 09:57:21 | 468667 | E | -1 | -1 | BLOCK c27279.25<vw27062.48 | BLOCK c27279.25 ema100 27244.35 | PASS  | PASS vr0.758 | PASS dlt-4 | BLOCK state+1 | BLOCK | -
2026-11-06 09:59:39 | 468686 | E | +1 | +1 | PASS c27348.75>vw27065.80 | PASS c27348.75 ema100 27268.49 | PASS  | PASS vr0.640 | PASS dlt46 | PASS state+1 | PASS | TAKEN
2026-11-06 10:00:00 | 468692 | E | +1 | +1 | PASS c27360.00>vw27066.11 | PASS c27360.00 ema100 27276.37 | PASS  | PASS vr0.604 | PASS dlt126 | PASS state+1 | PASS | -
2026-11-06 10:00:58 | 468700 | E | +1 | +1 | PASS c27382.50>vw27069.01 | PASS c27382.50 ema100 27287.69 | PASS  | PASS vr0.754 | PASS dlt130 | PASS state+1 | PASS | -
2026-11-06 10:04:39 | 468721 | E | -1 | -1 | BLOCK c27275.25<vw27075.74 | PASS c27275.25 ema100 27289.31 | BLOCK  | PASS vr0.630 | PASS dlt-25 | PASS state-1 | BLOCK | -
2026-11-06 10:31:46 | 468743 | E | -1 | -1 | PASS c27096.00<vw27100.06 | PASS c27096.00 ema100 27274.98 | PASS  | BLOCK vr1.728 | PASS dlt-716 | PASS state-1 | BLOCK | -
2026-11-06 11:01:40 | 468777 | E | -1 | -1 | BLOCK c27181.50<vw27110.02 | PASS c27181.50 ema100 27242.12 | BLOCK  | PASS vr0.764 | BLOCK dlt4 | PASS state-1 | BLOCK | -
2026-11-06 11:10:00 | 468805 | E | -1 | -1 | BLOCK c27168.50<vw27111.76 | PASS c27168.50 ema100 27218.65 | BLOCK  | PASS vr0.695 | PASS dlt-15 | PASS state-1 | BLOCK | -
2026-11-06 11:16:18 | 468829 | E | -1 | -1 | BLOCK c27149.25<vw27112.35 | PASS c27149.25 ema100 27195.65 | BLOCK  | PASS vr0.645 | BLOCK dlt2 | PASS state-1 | BLOCK | -
2026-11-06 11:22:23 | 468838 | E | +1 | +1 | PASS c27192.50>vw27112.81 | PASS c27192.50 ema100 27188.17 | PASS  | PASS vr0.875 | PASS dlt347 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261109: 6 eligible NY AM signals listed (the date has 21 base signals in all sessions; the other 15 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema100 (value) | break20 (value) | vr100<=1.2 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 09:30:08 | 469517 | E | +1 | +1 | PASS c27375.00>vw27121.51 | PASS c27375.00 ema100 27281.54 | PASS  | PASS vr0.781 | PASS dlt168 | PASS state+1 | PASS | TAKEN
2026-11-09 09:40:24 | 469551 | E | +1 | +1 | PASS c27592.25>vw27182.22 | PASS c27592.25 ema100 27391.71 | PASS  | PASS vr0.834 | PASS dlt252 | PASS state+1 | PASS | TAKEN
2026-11-09 09:41:43 | 469559 | E | +1 | +1 | PASS c27600.75>vw27189.48 | PASS c27600.75 ema100 27420.31 | PASS  | PASS vr0.775 | PASS dlt146 | PASS state+1 | PASS | -
2026-11-09 10:05:35 | 469589 | E | +1 | +1 | PASS c27769.00>vw27305.26 | PASS c27769.00 ema100 27557.88 | BLOCK  | PASS vr0.777 | BLOCK dlt-2 | PASS state+1 | BLOCK | -
2026-11-09 10:20:25 | 469605 | E | +1 | +1 | PASS c27848.50>vw27348.42 | PASS c27848.50 ema100 27615.93 | PASS  | PASS vr1.075 | PASS dlt47 | PASS state+1 | PASS | TAKEN
2026-11-09 10:30:58 | 469615 | E | +1 | +1 | PASS c27878.50>vw27373.26 | PASS c27878.50 ema100 27655.57 | PASS  | PASS vr1.105 | PASS dlt469 | PASS state+1 | PASS | -
```
##### trading date 20261110: 7 eligible NY AM signals listed (the date has 20 base signals in all sessions; the other 13 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema100 (value) | break20 (value) | vr100<=1.2 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-10 09:32:25 | 469852 | E | -1 | -1 | PASS c27637.25<vw27880.19 | PASS c27637.25 ema100 27860.43 | BLOCK  | BLOCK vr1.228 | PASS dlt-83 | PASS state-1 | BLOCK | -
2026-11-10 09:35:59 | 469869 | E | +1 | +1 | BLOCK c27801.00>vw27869.23 | BLOCK c27801.00 ema100 27825.27 | PASS  | PASS vr0.956 | PASS dlt338 | BLOCK state-1 | BLOCK | -
2026-11-10 09:40:16 | 469879 | E | +1 | +1 | BLOCK c27830.75>vw27863.36 | PASS c27830.75 ema100 27818.17 | PASS  | PASS vr1.003 | PASS dlt114 | PASS state+1 | BLOCK | -
2026-11-10 09:43:42 | 469893 | E | +1 | +1 | BLOCK c27844.25>vw27860.26 | PASS c27844.25 ema100 27811.35 | PASS  | PASS vr0.797 | PASS dlt152 | PASS state+1 | BLOCK | -
2026-11-10 10:01:37 | 469937 | E | +1 | +1 | PASS c28086.00>vw27865.93 | PASS c28086.00 ema100 27880.94 | PASS  | PASS vr0.749 | PASS dlt144 | PASS state+1 | PASS | TAKEN
2026-11-10 10:02:53 | 469947 | E | +1 | +1 | PASS c28055.50>vw27869.61 | PASS c28055.50 ema100 27911.73 | BLOCK  | PASS vr0.645 | PASS dlt5 | PASS state+1 | BLOCK | -
2026-11-10 10:18:50 | 469978 | E | -1 | -1 | BLOCK c27944.00<vw27887.41 | PASS c27944.00 ema100 27950.14 | PASS  | PASS vr0.729 | PASS dlt-50 | PASS state-1 | BLOCK | -
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NMU18 = NG199; EX-PACKS 2026-12-02; tape list = EX-LON2's u1_series.pkl, tape, in-sample)
- 20261106: AGREE. Tape entries [('09:59:40', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('09:59:39', 1)].
- 20261109: AGREE. Tape entries [('09:30:09', 1), ('09:40:25', 1), ('10:20:26', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('09:30:08', 1), ('09:40:24', 1), ('10:20:25', 1)].
- 20261110: AGREE. Tape entries [('10:01:38', 1)]; pack TAKEN signal-bar closes (entry = close + 1 s or first print after) [('10:01:37', 1)].
Overall: every TAKEN entry reproduces the tape list (entry within 3 s after bar close + 1 s).
