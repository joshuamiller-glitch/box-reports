# KO_PACK_81: NME05 (NY AM, vsess_50, trend_libstack_ema_hold_18325, filters vr800_1.5+B_adx_di, bracket e_t120_s30_T60_cd5, WITH) - NY AM add-on candidate next to NY-FIB (held-out income gain at flat DD) (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NME_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +9,541 / +7,167 / +12,411 / +18,936 / +14,643; Aug-Oct 2023 +2,194, Jan-Mar 2025 +6,475; max DD 7,388; worst week 2,989; 42 months +75,092; 512 trades; long share 0.58; all five periods positive True; corr with NY-FIB +0.144, with the stack +0.158. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out 6/10, income +16.3%, DD -0.4%, worst block +5.1%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +19,503 on 68 trades; tape chain, not the exact engine).
**Direction label:** WITH trigger as emitted by the module (module side traded as emitted).
Family note: NME05 (trend libstack ema_hold) and NME07 (bands atrchan break) share the row vsess_50 but are different triggers; both are trend-style (WITH) entries, correlation with NY-FIB 0.14-0.15.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `vsess_50`, base `LAD_trend_libstack_ema_hold_18325_both_WITH`, filter set `vr800_1.5+B_adx_di`, bracket `e_t120_s30_T60_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

## Bar row: vsess_50 EXACT-SPLIT session-volume bars (EX-RM exact-split row; threshold = session-volume trailing median / 50)
A bar closes when the cumulative volume of the bar reaches the threshold; the crossing print is SPLIT at ceil(threshold) (the remainder opens the next bar), so every full bar holds exactly N_eff contracts; the last, unfinished bar of a session is a part-1 stub and never signals. Bars close at the crossing print: known_ts = the KNOWN time of that merged print (first record of the NEXT merged print; own last record for the last print of a session). ENTRY is at the BAR CLOSE: market order stamped t_close + 1 s.
#### Builder code and rule (EXACT-SPLIT, run-merged prints)
```
# code/ex_rm/split_build.py (verbatim): prints(), k_split(), the row table and build()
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
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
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
```
- Rule in words (all from the code above): (1) PRINT = D8 run merge: consecutive records with the same price AND the same aggressor side, no time condition, never across a session (sess_id) or contract change; size summed; the merged print's ts = FIRST record; its KNOWN time = the first record of the NEXT print (last print of a session = its own last record). (2) THRESHOLD per print = max(sess_vol(td, session code) / 50, 1.0) contracts, sess_vol = median of the previous 20 corrected stats_sess volumes of THAT session code (>= 5 positive, else nearest valid, bfill/ffill); N_eff = ceil(threshold - 1e-9) contracts remaining. (3) CROSSING PRINT IS SPLIT: need = ceil(thr - cum); if the print's remaining size >= need, take = need: the bar closes with `take` contracts of this print at THIS print's price (high/low/close include that price, delta += side x take, vol += take, n += 1), the REMAINDER (rem - take) opens the NEXT bar at the SAME price and side (o = h = l = p, delta = side x remainder carried into the next bar) and the loop repeats if the remainder alone crosses again; so every full bar holds exactly N_eff contracts. (4) Known time of a closing bar = the known time of the print that carried the closing contracts (xR: the first record of the next print; xT = raw T records: the record's own ts). (5) Resets: cum, open bar and bidx reset at every session or contract change; the unfinished last bar of the session is emitted with part = 1 (known at its last print, never a signal bar). (6) Scale: thresholds change only at the trading-date roll (18:00 ET), from the corrected tables.

### Threshold per NY AM trading date
| trading date | NY AM svol = median of the prior 20 NY AM session volumes (contracts) | threshold = max(svol / 50, 1.0) | N_eff = ceil(threshold) contracts |
|---|---|---|---|
| 20261106 | 263,297.5 | 5,265.95 | 5,266 |
| 20261109 | 276,060.0 | 5,521.20 | 5,522 |
| 20261110 | 283,590.5 | 5,671.81 | 5,672 |
svol = the trailing 20-session median of the NY AM (session code 3) volume from the stats table (here computed from the local trade store for Sep-Nov 2026; Aug rows use the same rule), main rule, no stats rows frozen. Arithmetic only (no in-sample / held-out label).


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 with V3_* env and BARS_DIR, SESS=3 regenerates this)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_50, 25897 bars, row first bar 2026-08-02 18:00:04 ET, last bar 2026-11-13 16:59:59 ET; base LAD_trend_libstack_ema_hold_18325_both_WITH; filter set vr800_1.5+B_adx_di; mask 132096)
- last PASS signal bar of this run = 25126 (2026-11-11 11:00:00 ET); base signals in eligible NY AM bars 207, pass 97 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NME05: row vsess_50, trigger trig_trend_libstack / ema_hold / {"len": 21, "hold": 5}, filter set vr800_1.5+B_adx_di
#### Trigger: trig_trend_libstack variant ema_hold {"len": 21, "hold": 5} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_trend_libstack.py and helpers (verbatim)
"""trig_trend_libstack.py - W-GRIDB. box stage-1 trend states as entries (flip into the state): EMA fan stacks, held EMA, MACD-wave agreement, trend colour bar, VWMA side. Implementation: triggers_b/ (registry.py, impl_lib.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('trend', 'libstack'))

```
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2026-08-02 18:00:04 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 10, 17. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_adx_di | module side | trade side | bits (word & mask == mask) L,S
25067 | 2026-11-11 08:37:40 | 28365.75 | 28367.25 | 28352.75 | 28358.75 | 609 | 3 | 0 | 28212.96 | 24.853 | 32.957 | 39.957 | 0.754 | 0.622 | 1 | 0 | 0 | L1S0
25068 | 2026-11-11 08:40:34 | 28359.00 | 28359.50 | 28348.50 | 28354.75 | 609 | 9 | 0 | 28213.51 | 23.864 | 32.737 | 39.921 | 0.729 | 0.598 | 1 | 0 | 0 | L1S0
25069 | 2026-11-11 08:42:02 | 28355.00 | 28372.00 | 28354.25 | 28366.25 | 609 | 39 | 0 | 28214.10 | 23.427 | 32.587 | 39.893 | 0.719 | 0.587 | 1 | 0 | 0 | L1S0
25070 | 2026-11-11 08:43:10 | 28366.50 | 28379.50 | 28361.25 | 28376.75 | 609 | -65 | 0 | 28214.72 | 23.057 | 32.444 | 39.866 | 0.711 | 0.578 | 1 | 0 | 0 | L1S0
25071 | 2026-11-11 08:45:37 | 28377.25 | 28378.50 | 28352.75 | 28357.50 | 609 | -113 | 0 | 28215.30 | 23.249 | 32.377 | 39.849 | 0.718 | 0.583 | 1 | 0 | 0 | L1S0
25072 | 2026-11-11 08:49:24 | 28357.75 | 28360.75 | 28352.00 | 28353.25 | 609 | -59 | 0 | 28215.84 | 22.214 | 32.141 | 39.810 | 0.691 | 0.558 | 1 | 0 | 0 | L1S0
25073 | 2026-11-11 08:51:29 | 28353.50 | 28362.25 | 28345.25 | 28360.00 | 609 | -21 | 0 | 28216.38 | 21.841 | 31.989 | 39.781 | 0.683 | 0.549 | 1 | 0 | 0 | L1S0
25074 | 2026-11-11 08:54:37 | 28360.00 | 28361.75 | 28348.25 | 28360.75 | 609 | 15 | 0 | 28216.92 | 21.246 | 31.805 | 39.748 | 0.668 | 0.535 | 1 | 0 | 0 | L1S0
25075 | 2026-11-11 08:56:00 | 28361.00 | 28368.50 | 28355.75 | 28366.75 | 609 | 99 | 0 | 28217.48 | 20.639 | 31.614 | 39.715 | 0.653 | 0.520 | 1 | 0 | 0 | L1S0
25076 | 2026-11-11 08:57:50 | 28367.00 | 28377.00 | 28362.75 | 28375.00 | 609 | 37 | 0 | 28218.07 | 20.182 | 31.440 | 39.683 | 0.642 | 0.509 | 1 | 0 | 0 | L1S0
25077 | 2026-11-11 09:00:16 | 28374.75 | 28379.25 | 28359.25 | 28360.50 | 609 | -117 | 0 | 28218.63 | 20.169 | 31.326 | 39.658 | 0.644 | 0.509 | 1 | 0 | 0 | L1S0
25078 | 2026-11-11 09:02:14 | 28360.50 | 28374.00 | 28357.25 | 28373.00 | 609 | 57 | 0 | 28219.20 | 19.925 | 31.180 | 39.629 | 0.639 | 0.503 | 1 | 0 | 0 | L1S0
25079 | 2026-11-11 09:04:14 | 28373.25 | 28376.75 | 28363.50 | 28367.00 | 609 | 31 | 0 | 28219.77 | 19.448 | 31.001 | 39.597 | 0.627 | 0.491 | 1 | 0 | 0 | L1S0
25080 | 2026-11-11 09:06:12 | 28366.00 | 28370.50 | 28351.50 | 28352.50 | 609 | -83 | 0 | 28220.29 | 19.416 | 30.881 | 39.571 | 0.629 | 0.491 | 1 | 0 | 0 | L1S0
25081 | 2026-11-11 09:08:56 | 28352.50 | 28375.50 | 28351.75 | 28363.75 | 609 | 37 | 0 | 28220.82 | 19.726 | 30.810 | 39.551 | 0.640 | 0.499 | 1 | 0 | 0 | L1S0
25082 | 2026-11-11 09:11:56 | 28363.50 | 28364.50 | 28343.00 | 28351.50 | 609 | -71 | 0 | 28221.32 | 19.853 | 30.716 | 39.528 | 0.646 | 0.502 | 1 | 0 | 0 | L1S0
25083 | 2026-11-11 09:15:27 | 28352.00 | 28363.00 | 28350.00 | 28354.50 | 609 | -17 | 0 | 28221.81 | 19.363 | 30.539 | 39.495 | 0.634 | 0.490 | 1 | 0 | 0 | L1S0
25084 | 2026-11-11 09:16:35 | 28354.50 | 28384.00 | 28354.00 | 28382.50 | 609 | 249 | 0 | 28222.38 | 20.123 | 30.534 | 39.483 | 0.659 | 0.510 | 1 | 0 | 0 | L1S0
25085 | 2026-11-11 09:19:10 | 28381.75 | 28385.00 | 28373.25 | 28376.75 | 609 | -11 | 0 | 28222.95 | 19.525 | 30.346 | 39.449 | 0.643 | 0.495 | 1 | 0 | 0 | L1S0
25086 | 2026-11-11 09:21:00 | 28377.00 | 28380.50 | 28370.50 | 28371.75 | 609 | -81 | 0 | 28223.51 | 18.844 | 30.143 | 39.412 | 0.625 | 0.478 | 1 | 0 | 0 | L1S0
25087 | 2026-11-11 09:22:58 | 28371.75 | 28382.00 | 28363.25 | 28369.50 | 609 | 13 | 0 | 28224.05 | 18.838 | 30.029 | 39.386 | 0.627 | 0.478 | 1 | 0 | 0 | L1S0
25088 | 2026-11-11 09:25:00 | 28368.50 | 28381.50 | 28364.25 | 28377.75 | 609 | 65 | 0 | 28224.60 | 18.724 | 29.901 | 39.358 | 0.626 | 0.476 | 1 | 0 | 0 | L1S0
25089 | 2026-11-11 09:27:00 | 28378.25 | 28382.50 | 28367.25 | 28369.00 | 609 | -49 | 0 | 28225.14 | 18.476 | 29.754 | 39.328 | 0.621 | 0.470 | 1 | 0 | 0 | L1S0
25090 | 2026-11-11 09:27:41 | 28369.00 | 28375.00 | 28362.50 | 28363.75 | 609 | -47 | 0 | 28225.65 | 18.049 | 29.582 | 39.295 | 0.610 | 0.459 | 1 | 0 | 0 | L1S0
25091 | 2026-11-11 09:28:12 | 28364.50 | 28372.50 | 28361.25 | 28368.00 | 609 | -3 | 0 | 28226.16 | 17.564 | 29.399 | 39.260 | 0.597 | 0.447 | 1 | 0 | 0 | L1S0
25092 | 2026-11-11 09:29:00 | 28368.25 | 28368.50 | 28353.50 | 28355.50 | 609 | -47 | 0 | 28226.64 | 17.381 | 29.255 | 39.229 | 0.594 | 0.443 | 1 | 0 | 0 | L1S0
25093 | 2026-11-11 09:29:41 | 28354.75 | 28360.50 | 28347.00 | 28349.00 | 609 | -87 | 0 | 28227.09 | 17.103 | 29.097 | 39.197 | 0.588 | 0.436 | 1 | 0 | 0 | L1S0
25094 | 2026-11-11 09:29:59 | 28349.00 | 28355.25 | 28346.50 | 28352.75 | 552 | -62 | 1 | 28227.49 | 16.507 | 28.894 | 39.159 | 0.571 | 0.422 | 1 | 0 | 0 | L1S0
25095 | 2026-11-11 09:30:47 | 28352.75 | 28381.50 | 28339.00 | 28374.25 | 5784 | 174 | 0 | 28232.00 | 18.363 | 29.030 | 39.163 | 0.633 | 0.469 | 1 | 0 | 0 | L1S0
25096 | 2026-11-11 09:32:20 | 28373.75 | 28383.75 | 28351.75 | 28353.25 | 5784 | 94 | 0 | 28236.16 | 19.337 | 29.059 | 39.154 | 0.665 | 0.494 | 1 | 0 | 0 | L1S0
25097 | 2026-11-11 09:33:37 | 28354.25 | 28426.00 | 28348.50 | 28402.00 | 5784 | 170 | 0 | 28240.96 | 23.492 | 29.544 | 39.202 | 0.795 | 0.599 | 1 | 0 | 0 | L1S0
25098 | 2026-11-11 09:35:03 | 28402.25 | 28418.75 | 28329.50 | 28332.50 | 5784 | -344 | 0 | 28244.52 | 28.189 | 30.141 | 39.265 | 0.935 | 0.718 | 1 | 0 | 0 | L1S0
25099 | 2026-11-11 09:36:30 | 28332.50 | 28339.25 | 28299.00 | 28318.00 | 5784 | -364 | 0 | 28246.67 | 29.050 | 30.242 | 39.266 | 0.961 | 0.740 | 1 | 0 | 0 | L1S0
25100 | 2026-11-11 09:38:16 | 28318.25 | 28347.00 | 28286.25 | 28347.00 | 5784 | 70 | 0 | 28248.93 | 31.315 | 30.547 | 39.293 | 1.025 | 0.797 | 1 | 0 | 0 | L1S0
25101 | 2026-11-11 09:40:09 | 28347.00 | 28376.00 | 28332.75 | 28352.25 | 5784 | 60 | 0 | 28251.80 | 32.167 | 30.674 | 39.298 | 1.049 | 0.819 | 1 | 0 | 0 | L1S0
25102 | 2026-11-11 09:42:01 | 28352.75 | 28362.00 | 28291.50 | 28305.25 | 5784 | -360 | 0 | 28253.61 | 34.905 | 31.072 | 39.337 | 1.123 | 0.887 | 1 | 0 | 0 | L1S0
25103 | 2026-11-11 09:44:06 | 28305.25 | 28325.00 | 28254.25 | 28264.50 | 5784 | -494 | 0 | 28254.33 | 37.466 | 31.469 | 39.376 | 1.191 | 0.951 | 1 | 0 | 0 | L1S0
25104 | 2026-11-11 09:45:47 | 28264.50 | 28294.75 | 28230.75 | 28251.50 | 5784 | -14 | 0 | 28254.45 | 39.361 | 31.794 | 39.407 | 1.238 | 0.999 | 1 | 0 | 0 | L1S0
25105 | 2026-11-11 09:47:35 | 28253.00 | 28277.00 | 28205.00 | 28211.25 | 5784 | -510 | 0 | 28253.87 | 41.692 | 32.196 | 39.448 | 1.295 | 1.057 | 1 | 0 | 0 | L1S0
25106 | 2026-11-11 09:50:09 | 28211.25 | 28256.75 | 28200.00 | 28200.00 | 5784 | 86 | 0 | 28253.03 | 42.768 | 32.442 | 39.469 | 1.318 | 1.084 | 1 | 0 | 0 | L1S0
25107 | 2026-11-11 09:52:05 | 28200.00 | 28286.50 | 28199.00 | 28256.25 | 5784 | 316 | 0 | 28252.89 | 45.963 | 32.993 | 39.529 | 1.393 | 1.163 | 1 | 0 | 0 | L1S0
25108 | 2026-11-11 09:54:31 | 28256.00 | 28278.00 | 28223.00 | 28248.25 | 5784 | -80 | 0 | 28252.82 | 46.608 | 33.213 | 39.549 | 1.403 | 1.179 | 1 | -1 | -1 | L1S0
25109 | 2026-11-11 09:57:07 | 28247.00 | 28304.75 | 28230.00 | 28288.25 | 5784 | 446 | 0 | 28253.30 | 48.619 | 33.628 | 39.593 | 1.446 | 1.228 | 1 | 0 | 0 | L1S0
25110 | 2026-11-11 10:00:30 | 28288.75 | 28305.75 | 28256.50 | 28276.75 | 5784 | -40 | 0 | 28253.88 | 48.664 | 33.784 | 39.605 | 1.440 | 1.229 | 1 | 0 | 0 | L1S0
25111 | 2026-11-11 10:03:37 | 28276.75 | 28325.00 | 28271.75 | 28290.25 | 5784 | 18 | 0 | 28254.78 | 48.991 | 33.979 | 39.622 | 1.442 | 1.236 | 1 | 0 | 0 | L1S0
25112 | 2026-11-11 10:07:18 | 28290.00 | 28331.00 | 28287.50 | 28315.50 | 5784 | 196 | 0 | 28255.97 | 48.599 | 34.074 | 39.627 | 1.426 | 1.226 | 1 | 0 | 0 | L1S0
25113 | 2026-11-11 10:10:06 | 28316.00 | 28348.00 | 28288.00 | 28296.25 | 5784 | -162 | 0 | 28257.10 | 49.413 | 34.333 | 39.652 | 1.439 | 1.246 | 1 | 0 | 0 | L1S0
25114 | 2026-11-11 10:13:14 | 28296.25 | 28315.00 | 28274.00 | 28288.00 | 5784 | -286 | 0 | 28257.81 | 48.812 | 34.400 | 39.654 | 1.419 | 1.231 | 1 | 0 | 0 | L1S0
25115 | 2026-11-11 10:16:47 | 28288.00 | 28313.75 | 28261.25 | 28309.00 | 5784 | -20 | 0 | 28258.54 | 49.076 | 34.581 | 39.670 | 1.419 | 1.237 | 1 | 0 | 0 | L1S0
25116 | 2026-11-11 10:21:11 | 28308.75 | 28323.75 | 28288.75 | 28310.50 | 5784 | -72 | 0 | 28259.50 | 48.070 | 34.585 | 39.664 | 1.390 | 1.212 | 1 | 0 | 0 | L1S0
25117 | 2026-11-11 10:26:04 | 28311.00 | 28320.50 | 28284.75 | 28319.00 | 5784 | 96 | 0 | 28260.42 | 47.190 | 34.597 | 39.659 | 1.364 | 1.190 | 1 | 0 | 0 | L1S0
25118 | 2026-11-11 10:29:18 | 28319.25 | 28388.50 | 28312.75 | 28376.25 | 5784 | 206 | 0 | 28262.27 | 49.230 | 35.008 | 39.704 | 1.406 | 1.240 | 1 | 0 | 0 | L1S0
25119 | 2026-11-11 10:33:15 | 28376.50 | 28377.75 | 28336.50 | 28340.25 | 5784 | -78 | 0 | 28263.91 | 48.660 | 35.071 | 39.706 | 1.387 | 1.226 | 1 | 0 | 0 | L1S0
25120 | 2026-11-11 10:37:02 | 28340.25 | 28411.00 | 28338.75 | 28389.25 | 5784 | 446 | 0 | 28265.99 | 50.345 | 35.443 | 39.747 | 1.420 | 1.267 | 1 | 0 | 0 | L1S0
25121 | 2026-11-11 10:41:49 | 28388.25 | 28408.75 | 28373.75 | 28407.75 | 5784 | -86 | 0 | 28268.31 | 49.249 | 35.438 | 39.741 | 1.390 | 1.239 | 1 | 0 | 0 | L1S0
25122 | 2026-11-11 10:45:05 | 28407.50 | 28444.25 | 28395.75 | 28434.75 | 5784 | 88 | 0 | 28271.03 | 49.196 | 35.569 | 39.752 | 1.383 | 1.238 | 1 | 0 | 0 | L1S0
25123 | 2026-11-11 10:49:01 | 28435.25 | 28457.00 | 28413.75 | 28446.50 | 5784 | -164 | 0 | 28273.91 | 48.771 | 35.646 | 39.756 | 1.368 | 1.227 | 1 | 0 | 0 | L1S0
25124 | 2026-11-11 10:52:03 | 28446.50 | 28514.25 | 28441.25 | 28513.25 | 5784 | 286 | 0 | 28277.53 | 50.502 | 36.019 | 39.798 | 1.402 | 1.269 | 1 | 0 | 0 | L1S0
25125 | 2026-11-11 10:55:56 | 28513.00 | 28537.25 | 28494.25 | 28536.75 | 5784 | -122 | 0 | 28281.58 | 49.966 | 36.089 | 39.802 | 1.385 | 1.255 | 1 | 0 | 0 | L1S0
25126 | 2026-11-11 11:00:00 | 28536.75 | 28550.25 | 28521.00 | 28549.00 | 5784 | -408 | 0 | 28285.79 | 48.486 | 36.021 | 39.789 | 1.346 | 1.219 | 1 | 1 | 1 | L1S0
```


## SPEC (NME05; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_50`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T60_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 3 eligible NY AM signals listed (the date has 15 base signals in all sessions; the other 12 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-06 09:47:54 | 24166 | E | +1 | +1 | PASS vr1.343 | BLOCK state-1 | BLOCK | -
2026-11-06 09:52:41 | 24169 | E | +1 | +1 | PASS vr1.357 | BLOCK state-1 | BLOCK | -
2026-11-06 10:38:25 | 24192 | E | -1 | -1 | BLOCK vr1.651 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 3 eligible NY AM signals listed (the date has 21 base signals in all sessions; the other 18 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 09:40:13 | 24496 | E | +1 | +1 | PASS vr0.844 | PASS state+1 | PASS | TAKEN
2026-11-09 10:25:02 | 24517 | E | +1 | +1 | PASS vr1.100 | PASS state+1 | PASS | TAKEN
2026-11-09 11:00:36 | 24527 | E | +1 | +1 | PASS vr1.033 | PASS state+1 | PASS | -
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 18 base signals in all sessions; the other 16 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-10 10:02:38 | 24848 | E | +1 | +1 | PASS vr1.404 | PASS state+1 | PASS | TAKEN
2026-11-10 11:00:14 | 24868 | E | -1 | -1 | BLOCK vr1.541 | PASS state-1 | BLOCK | -
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NME05; EX-PACKS 2026-12-02; file session_proc/NYAM_TAPE_SIGNALS_20261106_10.csv, tape, in-sample)
- 2026-11-06: AGREE. No TAKEN signal in the pack; no tape entry.
- 2026-11-09: AGREE on both entries and side. First: pack signal bar 09:40:13, tape entry 09:40:14 LONG. Second: pack signal bar 10:25:02 (entry 10:25:03), tape entry 10:25:05 LONG: the volume-bar close differs by 2 s (bar-phase of the exact-split row; local rows rebuilt Aug-Nov only), same bar and side.
- 2026-11-10: AGREE. Pack 10:02:38, tape entry 10:02:39 LONG.
