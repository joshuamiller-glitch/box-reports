# KO_PACK_82: NME07 (NY AM, vsess_50, bands_atrchan_break_ema_92787, filters B_adx_di, bracket e_t120_s30_T60_cd5, WITH) - NY AM add-on candidate next to NY-FIB (held-out income gain at flat DD) (EX-PACKS, 2026-12-02; research only)

**Labels.** EXACT engine (EX-LON2 NYAM_NME_exact.csv; session 3 = NY AM 09:30-12:00 ET, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE): P0..P4 +9,459 / +15,501 / +14,847 / +16,777 / +22,819; Aug-Oct 2023 +6,613, Jan-Mar 2025 +7,629; max DD 14,491; worst week 3,554; 42 months +78,720; 753 trades; long share 0.49; all five periods positive True; corr with NY-FIB +0.146, with the stack +0.178. **Held-out add-on read to NY-FIB (ten splits, EX-LON2, not recomputed here): held-out 5/10, income +9.8%, DD +1.6% (FLAG: held-out DD worse), worst block -2.8%.** All dollar figures are 1-lot exact/tape in-sample; do not quote lineup dollars as real.
**TAPE (this page's run, in-sample):** rebuilt Aug-Nov 2026 rows only (partial P0 = +17,053 on 82 trades; tape chain, not the exact engine).
**Direction label:** WITH trigger as emitted by the module (module side traded as emitted).
Family note: NME05 (trend libstack ema_hold) and NME07 (bands atrchan break) share the row vsess_50 but are different triggers; both are trend-style (WITH) entries, correlation with NY-FIB 0.14-0.15.
**Entry timing:** the signal is read on a CLOSED bar (known_ts = bar close / confirming print); the entry is a market order stamped t_close + 1 s (first print at/after it plus slip); never inside the bar.

## Definitions
Cell: row `vsess_50`, base `LAD_bands_atrchan_break_ema_92787_both_WITH`, filter set `B_adx_di`, bracket `e_t120_s30_T60_cd5`. Session: NY AM = sess_id % 10 == 3 (09:30-12:00 ET), part 0 only; flat at 12:00 ET.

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
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row vsess_50, 25897 bars, row first bar 2026-08-02 18:00:04 ET, last bar 2026-11-13 16:59:59 ET; base LAD_bands_atrchan_break_ema_92787_both_WITH; filter set B_adx_di; mask 131072)
- last PASS signal bar of this run = 25444 (2026-11-12 11:06:19 ET); base signals in eligible NY AM bars 175, pass 131 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NME07: row vsess_50, trigger trig_bands_atrchan / break_ema / {"n": 40, "atr": 14, "k": 3.0}, filter set B_adx_di
#### Trigger: trig_bands_atrchan variant break_ema {"n": 40, "atr": 14, "k": 3.0} (WITH); module source verbatim:
```
# trig_bands_atrchan.py, bandlib_wgrida, ind helpers (verbatim)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'atrchan'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break_ema', n=20, atr=14, k=2.0)
# *_ema : close +/- k*ATR from EMA(n).  *_ext : chandelier-style lines from the prior-N extreme: upper = lowest low(n) + k*ATR, lower = highest high(n) - k*ATR
# (long when close crosses above the low-anchored line, short when it crosses below the high-anchored line; bars where both hold are dropped).
_pl = [dict(n=n, atr=14, k=k) for n in (10, 20, 40) for k in (1.5, 2.0, 3.0)]
_ex = [dict(n=n, atr=14, k=k) for n in (10, 20, 40) for k in (2.0, 3.0, 4.0)]
_nt = [dict(clk=c, k=k) for c in (5, 10, 20) for k in (1.0, 1.5, 2.0)]
GRID = {'break_ema': _pl, 'fade_ema': _pl, 'break_ext': _ex, 'fade_ext': _ex,
        'break_ema_native': _nt, 'fade_ema_native': _nt, 'break_ext_native': _nt, 'fade_ext_native': _nt}
GRID_AXES = ('n|clk', 'k')
def _bands(b, bars, p, kind, sub, native):
    c = b['c']
    if native:
        L = B.clk_to_len(p['clk'], B.spb_ref(b, bars)); u = B.native_unit(b, bars, L) * p['k']
    else:
        L = p['n']; u = p['k'] * ind.atr(b['h'], b['l'], c, p['atr'])
    if sub == 'ema':
        m = ind.ema(c, L); return m + u, m - u
    return ind.rmin(b['l'], L) + u, ind.rmax(b['h'], L) - u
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
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"n": 40, "atr": 14, "k": 3.0}; events from bandlib.events kind 'break' (N 2 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 17. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_adx_di | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
25385 | 2026-11-12 09:12:37 | 28084.50 | 28089.75 | 28075.00 | 28085.00 | 573 | 3 | 0 | 28198.75 | 25.873 | 33.843 | 38.111 | 0.764 | 0.679 | -1 | 28196.16 | 28040.92 | 1 | 0 | 0 | L0S1
25386 | 2026-11-12 09:13:34 | 28084.50 | 28086.00 | 28072.50 | 28082.00 | 573 | -7 | 0 | 28198.38 | 24.989 | 33.640 | 38.080 | 0.743 | 0.656 | -1 | 28191.73 | 28041.79 | 1 | 0 | 0 | L0S1
25387 | 2026-11-12 09:14:14 | 28081.75 | 28084.00 | 28059.50 | 28064.75 | 573 | -161 | 0 | 28197.97 | 24.954 | 33.549 | 38.063 | 0.744 | 0.656 | -1 | 28189.09 | 28039.36 | 1 | 0 | 0 | L0S1
25388 | 2026-11-12 09:15:00 | 28065.25 | 28083.25 | 28060.00 | 28082.50 | 573 | 9 | 0 | 28197.58 | 24.833 | 33.446 | 38.045 | 0.742 | 0.653 | -1 | 28187.17 | 28038.18 | 1 | 0 | 0 | L0S1
25389 | 2026-11-12 09:15:54 | 28081.50 | 28085.00 | 28066.25 | 28074.00 | 573 | -113 | 0 | 28197.19 | 24.398 | 33.299 | 38.021 | 0.733 | 0.642 | -1 | 28183.98 | 28037.59 | 1 | 0 | 0 | L0S1
25390 | 2026-11-12 09:16:41 | 28074.25 | 28088.50 | 28057.75 | 28081.50 | 573 | 69 | 0 | 28196.81 | 24.852 | 33.273 | 38.012 | 0.747 | 0.654 | -1 | 28183.92 | 28034.80 | 1 | 0 | 0 | L0S1
25391 | 2026-11-12 09:17:42 | 28081.25 | 28089.25 | 28068.75 | 28080.00 | 573 | -15 | 0 | 28196.44 | 24.541 | 33.145 | 37.990 | 0.740 | 0.646 | -1 | 28181.55 | 28034.30 | 1 | 0 | 0 | L0S1
25392 | 2026-11-12 09:18:41 | 28080.25 | 28080.50 | 28061.25 | 28066.00 | 573 | -57 | 0 | 28196.05 | 24.163 | 33.006 | 37.966 | 0.732 | 0.636 | -1 | 28178.37 | 28033.39 | 1 | 0 | 0 | L0S1
25393 | 2026-11-12 09:20:05 | 28067.50 | 28086.25 | 28064.50 | 28086.25 | 573 | -3 | 0 | 28195.68 | 23.991 | 32.894 | 37.946 | 0.729 | 0.632 | -1 | 28176.90 | 28032.95 | 1 | 0 | 0 | L0S1
25394 | 2026-11-12 09:21:11 | 28086.25 | 28093.75 | 28066.50 | 28070.75 | 573 | -45 | 0 | 28195.31 | 24.223 | 32.837 | 37.933 | 0.738 | 0.639 | -1 | 28175.93 | 28030.59 | 1 | 0 | 0 | L0S1
25395 | 2026-11-12 09:22:37 | 28071.50 | 28082.00 | 28066.00 | 28078.75 | 573 | -17 | 0 | 28194.94 | 23.636 | 32.669 | 37.905 | 0.724 | 0.624 | -1 | 28172.97 | 28031.15 | 1 | 0 | 0 | L0S1
25396 | 2026-11-12 09:23:48 | 28078.75 | 28079.25 | 28059.00 | 28063.50 | 573 | -3 | 0 | 28194.55 | 23.394 | 32.545 | 37.883 | 0.719 | 0.618 | -1 | 28170.36 | 28030.00 | 1 | 0 | 0 | L0S1
25397 | 2026-11-12 09:25:00 | 28064.00 | 28068.00 | 28055.50 | 28066.25 | 573 | 43 | 0 | 28194.15 | 22.616 | 32.344 | 37.851 | 0.699 | 0.597 | -1 | 28166.37 | 28030.68 | 1 | 0 | 0 | L0S1
25398 | 2026-11-12 09:25:29 | 28066.50 | 28079.50 | 28059.75 | 28070.00 | 573 | 59 | 0 | 28193.77 | 22.411 | 32.218 | 37.829 | 0.696 | 0.592 | -1 | 28164.37 | 28029.90 | 1 | 0 | 0 | L0S1
25399 | 2026-11-12 09:26:39 | 28070.75 | 28079.25 | 28063.00 | 28066.75 | 573 | 27 | 0 | 28193.39 | 21.971 | 32.059 | 37.802 | 0.685 | 0.581 | -1 | 28161.57 | 28029.74 | 1 | 0 | 0 | L0S1
25400 | 2026-11-12 09:27:40 | 28066.75 | 28068.50 | 28053.00 | 28060.75 | 573 | -73 | 0 | 28192.98 | 21.509 | 31.893 | 37.774 | 0.674 | 0.569 | -1 | 28158.48 | 28029.42 | 1 | 0 | 0 | L0S1
25401 | 2026-11-12 09:28:00 | 28060.75 | 28078.00 | 28054.50 | 28072.25 | 573 | 43 | 0 | 28192.60 | 21.651 | 31.809 | 37.756 | 0.681 | 0.573 | -1 | 28157.84 | 28027.94 | 1 | 0 | 0 | L0S1
25402 | 2026-11-12 09:28:34 | 28072.00 | 28088.00 | 28071.50 | 28083.75 | 573 | 45 | 0 | 28192.27 | 21.283 | 31.656 | 37.730 | 0.672 | 0.564 | -1 | 28156.30 | 28028.60 | 1 | 0 | 0 | L0S1
25403 | 2026-11-12 09:29:13 | 28082.50 | 28086.25 | 28065.50 | 28068.00 | 573 | -25 | 0 | 28191.91 | 21.245 | 31.547 | 37.708 | 0.673 | 0.563 | -1 | 28154.99 | 28027.52 | 1 | 0 | 0 | L0S1
25404 | 2026-11-12 09:29:42 | 28067.75 | 28068.75 | 28050.25 | 28056.25 | 573 | 27 | 0 | 28191.51 | 21.049 | 31.417 | 37.684 | 0.670 | 0.559 | -1 | 28152.69 | 28026.40 | 1 | 0 | 0 | L0S1
25405 | 2026-11-12 09:29:59 | 28056.25 | 28067.75 | 28054.50 | 28064.25 | 536 | -4 | 1 | 28191.14 | 20.492 | 31.235 | 37.654 | 0.656 | 0.544 | -1 | 28149.79 | 28026.84 | 1 | 0 | 0 | L0S1
25406 | 2026-11-12 09:31:06 | 28064.00 | 28124.25 | 28048.50 | 28057.25 | 5784 | 130 | 0 | 28187.78 | 24.439 | 31.680 | 37.701 | 0.771 | 0.648 | -1 | 28160.11 | 28013.48 | 1 | 0 | 0 | L0S1
25407 | 2026-11-12 09:32:04 | 28057.50 | 28143.00 | 28044.50 | 28127.50 | 5784 | 226 | 0 | 28185.41 | 29.729 | 32.348 | 37.777 | 0.919 | 0.787 | -1 | 28177.97 | 27999.59 | 1 | 0 | 0 | L0S1
25408 | 2026-11-12 09:33:35 | 28127.50 | 28156.75 | 28073.50 | 28146.75 | 5784 | 204 | 0 | 28183.76 | 33.552 | 32.857 | 37.834 | 1.021 | 0.887 | -1 | 28192.27 | 27990.95 | 1 | 0 | 0 | L0S1
25409 | 2026-11-12 09:35:00 | 28146.75 | 28211.00 | 28127.50 | 28198.25 | 5784 | 532 | 0 | 28183.62 | 37.120 | 33.364 | 37.891 | 1.113 | 0.980 | -1 | 28208.17 | 27985.45 | 1 | 0 | 0 | L0S1
25410 | 2026-11-12 09:36:20 | 28198.25 | 28267.50 | 28194.50 | 28267.50 | 5784 | 508 | 0 | 28185.19 | 39.683 | 33.760 | 37.935 | 1.175 | 1.046 | -1 | 28224.19 | 27986.09 | 1 | 1 | 1 | L0S1
25411 | 2026-11-12 09:37:16 | 28267.75 | 28331.00 | 28265.75 | 28310.75 | 5784 | 182 | 0 | 28188.20 | 41.509 | 34.075 | 37.969 | 1.218 | 1.093 | -1 | 28239.69 | 27990.64 | 1 | 0 | 0 | L0S1
25412 | 2026-11-12 09:38:15 | 28310.75 | 28340.50 | 28292.75 | 28337.75 | 5784 | -646 | 0 | 28191.58 | 41.955 | 34.212 | 37.982 | 1.226 | 1.105 | -1 | 28251.89 | 28000.16 | 1 | 0 | 0 | L0S1
25413 | 2026-11-12 09:39:40 | 28336.50 | 28354.50 | 28280.50 | 28347.75 | 5784 | -192 | 0 | 28194.90 | 44.244 | 34.610 | 38.027 | 1.278 | 1.163 | -1 | 28269.57 | 28004.11 | 1 | 0 | 0 | L0S1
25414 | 2026-11-12 09:41:12 | 28348.00 | 28382.50 | 28303.75 | 28338.75 | 5784 | 250 | 0 | 28198.39 | 46.708 | 35.051 | 38.078 | 1.333 | 1.227 | -1 | 28286.82 | 28006.57 | 1 | 0 | 0 | L0S1
25415 | 2026-11-12 09:43:12 | 28338.75 | 28391.00 | 28323.25 | 28354.75 | 5784 | -186 | 0 | 28202.06 | 48.211 | 35.378 | 38.115 | 1.363 | 1.265 | -1 | 28301.47 | 28012.21 | 1 | 0 | 0 | L0S1
25416 | 2026-11-12 09:45:12 | 28353.75 | 28366.25 | 28289.25 | 28305.25 | 5784 | -542 | 0 | 28204.75 | 50.268 | 35.794 | 38.163 | 1.404 | 1.317 | -1 | 28314.88 | 28013.28 | 1 | 0 | 0 | L0S1
25417 | 2026-11-12 09:47:05 | 28304.50 | 28374.00 | 28291.25 | 28344.00 | 5784 | 26 | 0 | 28207.67 | 52.588 | 36.264 | 38.219 | 1.450 | 1.376 | -1 | 28330.62 | 28015.09 | 1 | 1 | 1 | L0S1
25418 | 2026-11-12 09:49:39 | 28343.25 | 28363.25 | 28298.75 | 28300.00 | 5784 | -328 | 0 | 28210.13 | 53.439 | 36.546 | 38.252 | 1.462 | 1.397 | -1 | 28339.37 | 28018.74 | 1 | 0 | 0 | L0S1
25419 | 2026-11-12 09:51:18 | 28299.00 | 28345.00 | 28258.50 | 28338.50 | 5784 | -232 | 0 | 28212.34 | 55.800 | 37.046 | 38.312 | 1.506 | 1.456 | -1 | 28354.24 | 28019.43 | 1 | 0 | 0 | L0S1
25420 | 2026-11-12 09:53:25 | 28338.50 | 28388.00 | 28334.50 | 28387.50 | 5784 | 230 | 0 | 28215.62 | 55.636 | 37.210 | 38.331 | 1.495 | 1.451 | -1 | 28363.53 | 28029.72 | 1 | 1 | 1 | L0S1
25421 | 2026-11-12 09:55:27 | 28386.75 | 28398.50 | 28315.50 | 28323.50 | 5784 | -120 | 0 | 28218.28 | 57.590 | 37.668 | 38.387 | 1.529 | 1.500 | -1 | 28375.58 | 28030.04 | 1 | 0 | 0 | L0S1
25422 | 2026-11-12 09:57:48 | 28323.50 | 28347.25 | 28275.00 | 28302.75 | 5784 | 62 | 0 | 28220.08 | 58.638 | 38.014 | 38.429 | 1.543 | 1.526 | -1 | 28383.60 | 28031.78 | 1 | 0 | 0 | L0S1
25423 | 2026-11-12 10:00:30 | 28302.50 | 28374.25 | 28302.50 | 28350.75 | 5784 | 56 | 0 | 28222.48 | 59.574 | 38.351 | 38.471 | 1.553 | 1.549 | -1 | 28393.39 | 28035.94 | 1 | 0 | 0 | L0S1
25424 | 2026-11-12 10:02:31 | 28350.50 | 28360.00 | 28267.75 | 28279.25 | 5784 | -442 | 0 | 28224.01 | 61.908 | 38.890 | 38.538 | 1.592 | 1.606 | -1 | 28403.54 | 28032.09 | 1 | 0 | 0 | L0S1
25425 | 2026-11-12 10:04:41 | 28279.50 | 28303.75 | 28249.75 | 28275.75 | 5784 | -178 | 0 | 28225.00 | 61.343 | 39.041 | 38.557 | 1.571 | 1.591 | -1 | 28404.67 | 28036.61 | 1 | 0 | 0 | L0S1
25426 | 2026-11-12 10:06:59 | 28275.75 | 28306.75 | 28234.75 | 28241.75 | 5784 | -364 | 0 | 28225.67 | 62.105 | 39.371 | 38.599 | 1.577 | 1.609 | -1 | 28407.99 | 28035.36 | 1 | 0 | 0 | L0S1
25427 | 2026-11-12 10:09:37 | 28241.50 | 28265.25 | 28208.00 | 28227.75 | 5784 | -266 | 0 | 28225.81 | 61.758 | 39.550 | 38.623 | 1.562 | 1.599 | -1 | 28407.24 | 28036.70 | 1 | 0 | 0 | L0S1
25428 | 2026-11-12 10:12:02 | 28229.25 | 28272.00 | 28203.00 | 28253.50 | 5784 | 60 | 0 | 28226.12 | 62.275 | 39.844 | 38.661 | 1.563 | 1.611 | -1 | 28410.33 | 28036.68 | 1 | 0 | 0 | L0S1
25429 | 2026-11-12 10:15:30 | 28253.50 | 28280.25 | 28231.25 | 28280.25 | 5784 | 62 | 0 | 28226.78 | 61.327 | 39.936 | 38.674 | 1.536 | 1.586 | -1 | 28410.26 | 28042.29 | 1 | 0 | 0 | L0S1
25430 | 2026-11-12 10:18:14 | 28279.50 | 28331.75 | 28251.00 | 28284.50 | 5784 | -18 | 0 | 28227.85 | 62.714 | 40.344 | 38.726 | 1.554 | 1.619 | 1 | 28417.26 | 28040.97 | 1 | 0 | 0 | L1S0
25431 | 2026-11-12 10:22:08 | 28282.50 | 28327.25 | 28255.50 | 28312.00 | 5784 | -12 | 0 | 28229.05 | 63.360 | 40.658 | 38.767 | 1.558 | 1.634 | 1 | 28423.24 | 28043.08 | 1 | 0 | 0 | L1S0
25432 | 2026-11-12 10:26:07 | 28311.75 | 28349.75 | 28270.50 | 28312.75 | 5784 | 216 | 0 | 28230.41 | 64.495 | 41.044 | 38.818 | 1.571 | 1.661 | 1 | 28430.53 | 28043.56 | 1 | 0 | 0 | L1S0
25433 | 2026-11-12 10:30:02 | 28313.00 | 28325.00 | 28276.25 | 28310.00 | 5784 | 62 | 0 | 28231.61 | 63.370 | 41.121 | 38.830 | 1.541 | 1.632 | 1 | 28430.71 | 28050.49 | 1 | 0 | 0 | L1S0
25434 | 2026-11-12 10:32:50 | 28310.00 | 28312.25 | 28246.75 | 28260.00 | 5784 | -374 | 0 | 28232.28 | 63.522 | 41.365 | 38.864 | 1.536 | 1.634 | 1 | 28432.11 | 28050.98 | 1 | 0 | 0 | L1S0
25435 | 2026-11-12 10:36:12 | 28260.00 | 28307.75 | 28244.00 | 28286.00 | 5784 | 42 | 0 | 28233.03 | 63.538 | 41.589 | 38.895 | 1.528 | 1.634 | 1 | 28434.33 | 28053.10 | 1 | 0 | 0 | L1S0
25436 | 2026-11-12 10:39:42 | 28286.25 | 28337.00 | 28270.00 | 28323.25 | 5784 | 216 | 0 | 28234.23 | 63.786 | 41.843 | 38.930 | 1.524 | 1.638 | 1 | 28438.95 | 28056.24 | 1 | 0 | 0 | L1S0
25437 | 2026-11-12 10:43:52 | 28323.00 | 28376.00 | 28315.00 | 28368.75 | 5784 | 240 | 0 | 28236.06 | 63.587 | 42.034 | 38.958 | 1.513 | 1.632 | 1 | 28444.26 | 28062.74 | 1 | 0 | 0 | L1S0
25438 | 2026-11-12 10:48:03 | 28368.50 | 28379.75 | 28334.25 | 28351.00 | 5784 | 290 | 0 | 28237.86 | 62.295 | 42.069 | 38.966 | 1.481 | 1.599 | 1 | 28445.14 | 28071.38 | 1 | 0 | 0 | L1S0
25439 | 2026-11-12 10:51:58 | 28351.50 | 28411.75 | 28313.00 | 28410.00 | 5784 | 304 | 0 | 28239.96 | 64.899 | 42.636 | 39.040 | 1.522 | 1.662 | 1 | 28460.36 | 28070.97 | 1 | 0 | 0 | L1S0
25440 | 2026-11-12 10:54:57 | 28409.00 | 28452.50 | 28374.50 | 28450.00 | 5784 | 344 | 0 | 28242.69 | 65.835 | 42.989 | 39.089 | 1.531 | 1.684 | 1 | 28472.16 | 28077.15 | 1 | 0 | 0 | L1S0
25441 | 2026-11-12 10:57:46 | 28450.00 | 28489.25 | 28436.25 | 28485.75 | 5784 | 26 | 0 | 28245.99 | 64.918 | 43.090 | 39.107 | 1.507 | 1.660 | 1 | 28479.71 | 28090.20 | 1 | 1 | 1 | L1S0
25442 | 2026-11-12 11:00:18 | 28485.00 | 28542.00 | 28483.50 | 28527.00 | 5784 | 196 | 0 | 28249.86 | 64.459 | 43.244 | 39.131 | 1.491 | 1.647 | 1 | 28490.14 | 28103.38 | 1 | 0 | 0 | L1S0
25443 | 2026-11-12 11:02:52 | 28528.00 | 28540.00 | 28474.00 | 28480.00 | 5784 | -286 | 0 | 28253.36 | 64.569 | 43.471 | 39.164 | 1.485 | 1.649 | 1 | 28499.41 | 28111.99 | 1 | 0 | 0 | L1S0
25444 | 2026-11-12 11:06:19 | 28479.75 | 28516.75 | 28461.00 | 28516.25 | 5784 | 164 | 0 | 28256.75 | 63.939 | 43.594 | 39.185 | 1.467 | 1.632 | 1 | 28507.79 | 28124.15 | 1 | 1 | 1 | L1S0
```


## SPEC (NME07; EX-PACKS 2026-12-02): entry/bracket block and EVERY eligible NY AM signal on trading dates 2026-11-06, 2026-11-09, 2026-11-10
Tape chain, 1 lot, in-sample dates. Cross-reference: bar row = 'Bar row' section above; trigger / filters / 60-bar vector = code-level section; entry + bracket = block right below.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_50`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T60_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 1 eligible NY AM signals listed (the date has 6 base signals in all sessions; the other 5 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_adx_di (value) | ALL | TAKEN
2026-11-06 09:47:54 | 24166 | E | +1 | +1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261109: 2 eligible NY AM signals listed (the date has 12 base signals in all sessions; the other 10 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_adx_di (value) | ALL | TAKEN
2026-11-09 09:33:16 | 24491 | E | +1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-09 11:17:30 | 24533 | E | +1 | +1 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 1 eligible NY AM signals listed (the date has 7 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this NY AM book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_adx_di (value) | ALL | TAKEN
2026-11-10 09:58:20 | 24845 | E | +1 | +1 | PASS state+1 | PASS | TAKEN
```


## CHECK AGAINST THE FULL-HISTORY TAPE (NME07; EX-PACKS 2026-12-02; file session_proc/NYAM_TAPE_SIGNALS_20261106_10.csv, tape, in-sample)
- 2026-11-06: AGREE. No TAKEN signal in the pack (one eligible signal, blocked); no tape entry.
- 2026-11-09: PARTIAL DISAGREEMENT. First entry agrees: pack signal bar 09:33:16, tape entry 09:33:17 LONG. The pack ALSO shows a TAKEN signal at 11:17:30 (long) that the full-history tape does NOT have. The tape file is the reference; probable cause is the short warm-up of the local B_adx_di state (local rows Aug-Nov 2026 only), not verified.
- 2026-11-10: AGREE. Pack 09:58:20, tape entry 09:58:21 LONG.


## RESOLUTION OF THE 11-09 11:17:30 DISAGREEMENT (EX-LON2 2026-12-02T13:45Z)
On the full-history vsess_50 row (303,252 bars from 2023-04) the only NY AM base signal bar of 20261109 for this trigger is 09:33:16 (ALL filters pass, long); there is NO base signal bar at 11:17:30. The difference is in the BAR construction, not in the B_adx_di filter: the local rebuild's session-volume threshold (svol from the local trade store, trailing 20 NY AM sessions) differs from the stats-table svol behind the exact numbers, so a vsess_50 bar boundary falls elsewhere. The 11:17:30 TAKEN row is not an entry in the exact numbers; use the stats-table svol (EX-RM xs/vsess_50 row) for the threshold.
