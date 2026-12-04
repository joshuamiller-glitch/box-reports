# KO_PACK_LNJ05x1: LNJ05 = LJ105 = London open-range FADE-INV (continuation after a failed poke) on 120-second clock bars (tm120, epoch grid), filters ema500 + vr800_1.5 + B_psar, bracket e_t60_s120_T0_cd5 (target 60 / stop 120 points, session-end flat), no L2, 1 lot - build pack (EX-GATE 21:29Z; research only; exact engine)

## VERIFICATION (answer first)
VERIFIED to the bar: 546 of 546 stored LNJ05 events matched (521 exact to the second; 25 differ by 1 to 8 seconds = the bar-close convention first print vs first record; stored-only 0 beyond that, rebuilt-only 0 beyond that; before 2025-11: 392 of 392 within 8 s, Nov 5-13 4 of 4 exact). Time bars carry no scale table, so no corrected-scale rebuild is involved. Forward events 11-16..12-02: 8.

## FACTS, BRACKET, KEY, LAYERS
- Cell LNJ05 = LJ105 (London_LNJ_cells.csv row tm120, base LAD_manual_lonopen_or_fade_45316_both_INV, variant ema500+vr800_1.5+B_psar, cell e_t60_s120_T0_cd5); events HF_LNJ05.parquet 546 events 2023-04..2026-11; trigger trig_manual_lonopen (self-contained, reads only bars); no L2.
- Exact add set TL3_EXF_R344_ADD_LO_LNJ05_x1_TG; v108 patch TL3_EXF_R710_LO_10_TG; forward TL3_FW2_R710_LO_10_TG (stream MF60, 1 lot, ls_mgr rr 0.5, NO key).
- Entry: market at the signal-bar close + 1 s, target 60 points, stop 120 points, flat at the London session end (08:30 ET), cooldown 5 bars.
- Layers (London exact set): stack cap loss 27,771.4 = 1,542.857 x 18 lots (tags MF5 MF7 MF9 MF11 MF13 MF14 MF30 MF60); DLC halt N 3 per book; sizer 0.40 / 0.5 inert at 1 lot; zone layer inert in London.
- Bar convention: tm120 = 120-second CLOCK bars on the UTC epoch grid (bucket = floor(ts / 120 s)), a bar closes at the first print of the next bucket (th_swap/tbars.py time_bars); 25 of the 546 events differ by 1-8 s from the stored file (stored bars use the EX-RM first-record close time).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm120`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s120_T0_cd5`: target 60 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema500 (value) | vr800<=1.5 (value) | B_psar (value) | ALL | TAKEN
2026-10-30 02:24:00 | 634264 | E | -1 | +1 | BLOCK c28972.25 ema500 29188.32 | PASS vr0.760 | PASS state+1 | BLOCK | -
2026-10-30 04:52:01 | 634338 | E | +1 | -1 | PASS c28957.00 ema500 29128.98 | PASS vr0.784 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261106: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema500 (value) | vr800<=1.5 (value) | B_psar (value) | ALL | TAKEN
2026-11-06 02:42:00 | 635143 | E | +1 | -1 | PASS c26938.75 ema500 27237.21 | PASS vr0.963 | BLOCK state+1 | BLOCK | -
2026-11-06 02:52:00 | 635148 | E | -1 | +1 | BLOCK c26974.50 ema500 27232.25 | PASS vr1.077 | PASS state+1 | BLOCK | -
```
##### trading date 20261109: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema500 (value) | vr800<=1.5 (value) | B_psar (value) | ALL | TAKEN
2026-11-09 03:32:00 | 635858 | E | +1 | -1 | PASS c27018.75 ema500 27118.61 | PASS vr1.014 | BLOCK state+1 | BLOCK | -
2026-11-09 03:46:00 | 635865 | E | -1 | +1 | BLOCK c27068.25 ema500 27116.77 | PASS vr0.990 | PASS state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema500 (value) | vr800<=1.5 (value) | B_psar (value) | ALL | TAKEN
2026-11-10 02:50:00 | 636527 | E | -1 | +1 | PASS c27982.00 ema500 27866.82 | PASS vr0.630 | PASS state+1 | PASS | TAKEN
2026-11-10 04:06:00 | 636565 | E | +1 | -1 | BLOCK c27943.75 ema500 27884.16 | PASS vr1.072 | PASS state-1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXF_R710_LO_10_TG (Oct) / TL3_FW2_R710_LO_10_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-10 02:50:02 | +1 | 1 | 27983.75 | 03:12:05 | 28043.75 | Target | 1200
```
### FORWARD 11-16..12-02: 8 trades, net -259 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-16 02:16:03 | -1 | 1 | 27741.50 | 07:04:24 | 27681.50 | Target | 1200
2026-11-17 03:14:02 | -1 | 1 | 27306.75 | 03:49:22 | 27246.75 | Target | 1200
2026-11-18 07:46:02 | -1 | 2 | 27223.00 | 08:30:01 | 27261.25 | UWTime | -1530
2026-11-20 02:24:04 | -1 | 1 | 26293.75 | 02:28:13 | 26233.75 | Target | 1200
2026-11-26 02:20:02 | +1 | 1 | 26239.75 | 03:48:56 | 26299.75 | Target | 1200
2026-11-27 03:30:02 | +1 | 1 | 26787.75 | 03:50:39 | 26847.75 | Target | 1200
2026-12-01 02:16:02 | -1 | 1 | 27087.75 | 05:03:15 | 27207.00 | Stop | -2385
2026-12-02 02:16:02 | -1 | 1 | 27248.25 | 06:49:19 | 27363.25 | Stop | -2300
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row tm120, 639023 bars, row first bar 2023-04-02 18:02:00 ET, last bar 2026-11-13 17:00:00 ET; base LAD_manual_lonopen_or_fade_45316_both_INV; filter set ema500+vr800_1.5+B_psar; mask 66568)
- last PASS signal bar of this run = 638594 (2026-11-13 02:44:00 ET); base signals in eligible Asia bars 1485, pass 584 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNJ05: row tm120, trigger trig_manual_lonopen / or_fade / {"orm": 15, "poke": 0.1}, filter set ema500+vr800_1.5+B_psar
#### BAR ROW tm120 (EPOCH-aligned time bars; th_swap/tbars.py time_bars + sess_of, mk_tbars.build, copied verbatim)
```
# th_swap/tbars.py sess_of, time_bars; th_swap/mk_tbars.py build (verbatim)
def sess_of(t_ns):
    """vectorised session id of instants (ns UTC): trading_date(ET+6h)*10 + code. 0 Asia 18-02, 1 London 02-08:30, 2 pre 08:30-09:30, 3 NY AM 09:30-12, 4 NY PM 12-16, 5 close 16-17 (17-18 ET = break -> code 5)."""
    t = pd.to_datetime(np.asarray(t_ns, dtype=np.int64), unit='ns', utc=True).tz_convert('America/New_York')
    mod = (t.hour * 60 + t.minute).to_numpy()
    sh = t + pd.Timedelta(hours=6)
    td = (sh.year * 10000 + sh.month * 100 + sh.day).to_numpy().astype(np.int64)
    code = np.where(mod >= 17 * 60, np.where(mod >= 18 * 60, 0, 5), np.where(mod < 2 * 60, 0, np.where(mod < 8 * 60 + 30, 1, np.where(mod < 9 * 60 + 30, 2, np.where(mod < 12 * 60, 3, np.where(mod < 16 * 60, 4, 5))))))
    return td * 10 + code
def time_bars(ts, px, sz, side, period_s, close_on='next_print'):
    P = int(period_s * NS)
    b = ts // P
    # break on contract roll is ignored for time bars (roll prints share the epoch bucket); engine does the same
    first = np.r_[True, b[1:] != b[:-1]]; idx = np.flatnonzero(first); end = np.r_[idx[1:], len(ts)]
    pxf = px.astype(np.float64) * 0.25
    o = pxf[idx]; c = pxf[end - 1]
    h = np.maximum.reduceat(pxf, idx); l = np.minimum.reduceat(pxf, idx)
    v = np.add.reduceat(sz.astype(np.float64), idx)
    dlt = np.add.reduceat((sz * side).astype(np.float64), idx)
    tc = (b[idx] + 1) * P
    if close_on == 'next_print':   # NT8 closes a bar on the first print of the NEXT bar (engine evidence: Asia sig_ts is 2-14 s after the boundary when prints are sparse)
        nxt = np.r_[ts[idx[1:]], tc[-1:]]
        tc = np.maximum(tc, nxt)
    return pd.DataFrame(dict(o=o, h=h, l=l, c=c, v=v, dlt=dlt, t_close=tc.astype(np.int64), n=(end - idx).astype(np.int64), sess_id=sess_of((b[idx] + 1) * P)))
def build(ym):
    if all(os.path.exists(C.TB + 'tm%d/' % P + ym + '.parquet') for P in PER): return
    a, b = C.month_range(ym, 1, 1); t = C.load_tape(a, b)
    if t is None: return
    lo = pd.Timestamp(ym + '01', tz='UTC').value; hi = (pd.Timestamp(ym + '01', tz='UTC') + pd.offsets.MonthBegin(1)).value
    for P in PER:
        d = C.TB + 'tm%d/' % P; os.makedirs(d, exist_ok=True)
        if os.path.exists(d + ym + '.parquet'): continue
        x = tbars.time_bars(t.ts.values, t.px.values, t.sz.values, t.side.values, P)
        x = x[(x.t_close > lo) & (x.t_close <= hi)].drop(columns=['n']).reset_index(drop=True)
        x.to_parquet(d + ym + '.parquet', compression='zstd')
    print(ym, 'tbars done', flush=True)
```
- tm120 = 120-SECOND buckets on the UTC epoch grid (bucket = floor(ts_ns / 120e9)); a bar exists only if it has >= 1 print; o = first, c = last, h/l = extreme prints, v = summed size, dlt = sum(size x aggressor side) (EXCHANGE flag; NT8 bid/ask classification agrees in sign ~94% of bars); contract rolls ignored; t_close = nominal end (b+1) x period, but if the next bar's FIRST print comes later, t_close = that print's timestamp (the bar closes on the first print of the next bucket); sess_id = trading date (ET + 6 h) x 10 + the session code of the NOMINAL END instant (0 Asia 18-02, 1 London 02-08:30 ET ...); all bars part = 0; the series is continuous across sessions and days for every indicator (EMA, ATR, MACD seeds run from the first bar of the row). The relay's NT8 build buckets merged prints at the first record's time on the same epoch grid; times in this page are ET.
#### Trigger: trig_manual_lonopen variant or_fade {"orm": 15, "poke": 0.1} (INVERSE). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_manual_lonopen.py and helpers (verbatim)
"""trig_manual_lonopen.py - EX-LONB (2026-12-02). London-session native triggers, one event per session and side, causal (a bar's signal uses bars 0..i only).
Session = sess_id % 10 == 1 (London 02:00-08:30 ET). Opening range OR = high/low of the first `orm` minutes of the London session (from the first bar's open time).
Variants:
  or_break   : close beyond OR high (long) / OR low (short) after the OR window ends = continuation out of the London opening range.
  or_fade    : price pokes beyond the OR by >= `poke` x OR width then a bar closes back inside the OR = fade of the failed break (side against the poke).
  asia_brk   : break of the Asia session H/L (last completed Asia sess, sess code 0) after the London OR window ends, continuation.
  asia_fade  : poke beyond Asia H/L by >= `poke` x Asia range then close back inside = fade into the Asia range.
  open_rev   : London first `orm` minutes net move (close of OR window - London open) vs the Asia session net move (Asia close - Asia open): opposite signs => reversal entry against the first-move at the OR close (side = sign of Asia move), same sign => continuation entry (open_cont).
  pd_brk / pd_fade : prior NY day (RTH sess codes 3+4, previous trading date) H/L break / failed-break fade, London session only.
Params: orm (minutes), poke (fraction), min_range (points floor, none = 0). Bars must carry t_close (ns) and sess_id; the OR window is measured on t_close - first London t_close of that sess_id.
"""
import os, sys
import numpy as np
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
from th_swap import iface
FAMILY = 'manual'; NAME = 'lonopen'
DEFAULTS = dict(variant='or_break', orm=30, poke=0.25)
GRID = {
    'or_break': [dict(orm=m) for m in (15, 30, 60)],
    'or_fade': [dict(orm=m, poke=p) for m in (15, 30, 60) for p in (0.1, 0.25)],
    'asia_brk': [dict(orm=m) for m in (15, 30)],
    'asia_fade': [dict(orm=m, poke=p) for m in (15, 30) for p in (0.1, 0.25)],
    'open_rev': [dict(orm=m) for m in (15, 30, 60)],
    'open_cont': [dict(orm=m) for m in (15, 30, 60)],
    'pd_brk': [dict(orm=m) for m in (15, 30)],
    'pd_fade': [dict(orm=m, poke=p) for m in (15, 30) for p in (0.1, 0.25)],
}
GRID_AXES = ('orm', 'poke')

def _sessions(b):
    """list of (sess_id, start_idx, end_idx_exclusive) in bar order."""
    s = b['sess_id']; n = len(s); cut = np.flatnonzero(np.diff(s) != 0) + 1
    st = np.r_[0, cut]; en = np.r_[cut, n]
    return [(int(s[a]), int(a), int(e)) for a, e in zip(st, en)]

def signal_fn(bars, params):
    b = iface.as_arrays(bars); v = params['variant']; orm = int(params.get('orm', 30)); poke = float(params.get('poke', 0.25))
    h, l, c, o, t = b['h'], b['l'], b['c'], b['o'], b['t_close']
    ss = _sessions(b); side = []; idx = []
    lvl = {}   # trading_date*10+code -> (hi, lo, open, close) of completed sessions
    for sid, a, e in ss:
        lvl[sid] = (h[a:e].max(), l[a:e].min(), o[a], c[e - 1])
    for sid, a, e in ss:
        if sid % 10 != 1: continue
        td = sid // 10; t0 = t[a]; orend = t0 + orm * 60 * 10 ** 9
        k = a + int(np.searchsorted(t[a:e], orend, side='right'))   # first bar index after the OR window (bar closes > orend)
        if k <= a or k >= e: continue
        orh, orl = h[a:k].max(), l[a:k].min(); w = orh - orl
        if w <= 0: continue
        # reference levels
        asia = None
        for sid2, a2, e2 in reversed([x for x in ss if x[1] < a][-6:]):
            if sid2 % 10 == 0: asia = lvl[sid2]; break
        pd_ = None
        pdh = []; pdl = []
        for sid2, a2, e2 in [x for x in ss if x[1] < a][-14:]:
            if sid2 % 10 in (3, 4): pdh.append(lvl[sid2][0]); pdl.append(lvl[sid2][1])
        if pdh: pd_ = (max(pdh), min(pdl))
        seg = slice(k, e); cc = c[seg]; hh = h[seg]; ll = l[seg]
        def first(mask): 
            w_ = np.flatnonzero(mask); return k + int(w_[0]) if len(w_) else None
        if v == 'or_break':
            for sd, m in ((1, cc > orh), (-1, cc < orl)):
                j = first(m)
                if j is not None: side.append(sd); idx.append(j)
        elif v in ('or_fade', 'asia_fade', 'pd_fade'):
            if v == 'or_fade': H, L, R = orh, orl, w
            elif v == 'asia_fade' and asia: H, L = asia[0], asia[1]; R = H - L
            elif v == 'pd_fade' and pd_: H, L = pd_; R = H - L
            else: continue
            if R <= 0: continue
            # poke measured from the start of the London session (after OR window for or_fade), then close back inside
            for sd, pk, back in ((-1, np.maximum.accumulate(hh) >= H + poke * R, cc < H), (1, np.minimum.accumulate(ll) <= L - poke * R, cc > L)):
                m = pk & back
                # the close-back bar must come after the poke bar: accumulate guarantees poke happened at or before this bar; require this bar not itself beyond the level
                j = first(m)
                if j is not None: side.append(sd); idx.append(j)
        elif v in ('asia_brk', 'pd_brk'):
            ref = asia if v == 'asia_brk' else pd_
            if not ref: continue
            for sd, m in ((1, cc > ref[0]), (-1, cc < ref[1])):
                j = first(m)
                if j is not None: side.append(sd); idx.append(j)
        elif v in ('open_rev', 'open_cont'):
            if not asia: continue
            am = np.sign(asia[3] - asia[2]); lm = np.sign(c[k - 1] - o[a])
            if am == 0 or lm == 0: continue
            if v == 'open_rev' and am != lm: side.append(int(am)); idx.append(k)
            if v == 'open_cont' and am == lm: side.append(int(lm)); idx.append(k)
    if not idx: return iface.out_frame(np.zeros(0, dtype=np.int8), np.zeros(0, dtype=np.int64), t)
    o_ = np.argsort(idx, kind='stable')
    return iface.out_frame(np.asarray(side, dtype=np.int8)[o_], np.asarray(idx, dtype=np.int64)[o_], t)

```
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:02:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 3, 10, 16. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema500 | atr14 | atr100 | atr800 | vr100 | vr800 | state_psar | module side | trade side | bits (word & mask == mask) L,S
638535 | 2026-11-13 00:46:00 | 28330.75 | 28335.00 | 28321.50 | 28325.75 | 122 | -26 | 0 | 28472.43 | 28403.03 | 15.886 | 19.375 | 23.851 | 0.820 | 0.666 | 1 | 0 | 0 | L0S0
638536 | 2026-11-13 00:48:01 | 28326.00 | 28333.50 | 28309.75 | 28309.75 | 349 | -75 | 0 | 28471.62 | 28402.66 | 16.448 | 19.419 | 23.851 | 0.847 | 0.690 | -1 | 0 | 0 | L0S1
638537 | 2026-11-13 00:50:00 | 28311.00 | 28313.00 | 28304.00 | 28311.00 | 288 | -62 | 0 | 28470.91 | 28402.29 | 15.916 | 19.315 | 23.833 | 0.824 | 0.668 | -1 | 0 | 0 | L0S1
638538 | 2026-11-13 00:52:00 | 28310.00 | 28310.00 | 28291.50 | 28293.75 | 586 | -210 | 0 | 28469.41 | 28401.86 | 16.172 | 19.317 | 23.827 | 0.837 | 0.679 | -1 | 0 | 0 | L0S1
638539 | 2026-11-13 00:54:00 | 28293.50 | 28299.50 | 28287.75 | 28289.25 | 331 | -41 | 0 | 28468.54 | 28401.41 | 15.856 | 19.241 | 23.812 | 0.824 | 0.666 | -1 | 0 | 0 | L0S1
638540 | 2026-11-13 00:56:00 | 28289.00 | 28292.75 | 28265.00 | 28265.50 | 832 | -198 | 0 | 28466.17 | 28400.87 | 16.705 | 19.326 | 23.817 | 0.864 | 0.701 | -1 | 0 | 0 | L0S1
638541 | 2026-11-13 00:58:00 | 28266.25 | 28294.75 | 28264.00 | 28291.75 | 579 | 67 | 0 | 28464.64 | 28400.43 | 17.709 | 19.440 | 23.826 | 0.911 | 0.743 | -1 | 0 | 0 | L0S1
638542 | 2026-11-13 01:00:00 | 28291.25 | 28293.75 | 28277.75 | 28289.50 | 352 | -40 | 0 | 28463.73 | 28399.99 | 17.586 | 19.406 | 23.816 | 0.906 | 0.738 | -1 | 0 | 0 | L0S1
638543 | 2026-11-13 01:02:00 | 28289.25 | 28289.25 | 28259.00 | 28264.75 | 659 | -97 | 0 | 28461.92 | 28399.45 | 18.509 | 19.517 | 23.824 | 0.948 | 0.777 | -1 | 0 | 0 | L0S1
638544 | 2026-11-13 01:04:00 | 28264.00 | 28272.00 | 28261.50 | 28263.00 | 389 | -103 | 0 | 28460.83 | 28398.90 | 17.937 | 19.427 | 23.808 | 0.923 | 0.753 | -1 | 0 | 0 | L0S1
638545 | 2026-11-13 01:06:00 | 28263.00 | 28274.25 | 28260.00 | 28262.00 | 440 | 36 | 0 | 28459.61 | 28398.36 | 17.673 | 19.375 | 23.796 | 0.912 | 0.743 | -1 | 0 | 0 | L0S1
638546 | 2026-11-13 01:08:00 | 28262.75 | 28268.25 | 28257.50 | 28265.50 | 323 | -39 | 0 | 28458.72 | 28397.83 | 17.179 | 19.289 | 23.779 | 0.891 | 0.722 | -1 | 0 | 0 | L0S1
638547 | 2026-11-13 01:10:00 | 28265.75 | 28271.25 | 28257.25 | 28263.50 | 316 | -56 | 0 | 28457.86 | 28397.29 | 16.952 | 19.236 | 23.767 | 0.881 | 0.713 | -1 | 0 | 0 | L0S1
638548 | 2026-11-13 01:12:00 | 28263.25 | 28271.00 | 28259.25 | 28267.50 | 474 | -84 | 0 | 28456.59 | 28396.77 | 16.580 | 19.161 | 23.752 | 0.865 | 0.698 | -1 | 0 | 0 | L0S1
638549 | 2026-11-13 01:14:00 | 28268.25 | 28274.50 | 28263.50 | 28267.00 | 275 | -29 | 0 | 28455.88 | 28396.25 | 16.182 | 19.079 | 23.736 | 0.848 | 0.682 | -1 | 0 | 0 | L0S1
638550 | 2026-11-13 01:16:00 | 28265.75 | 28270.00 | 28262.50 | 28268.00 | 285 | -35 | 0 | 28455.13 | 28395.74 | 15.562 | 18.963 | 23.716 | 0.821 | 0.656 | -1 | 0 | 0 | L0S1
638551 | 2026-11-13 01:18:01 | 28268.75 | 28277.75 | 28268.00 | 28274.25 | 356 | 6 | 0 | 28454.24 | 28395.26 | 15.146 | 18.871 | 23.698 | 0.803 | 0.639 | 1 | 0 | 0 | L0S0
638552 | 2026-11-13 01:20:00 | 28273.75 | 28305.00 | 28272.75 | 28303.00 | 618 | 166 | 0 | 28452.89 | 28394.89 | 16.368 | 19.005 | 23.709 | 0.861 | 0.690 | 1 | 0 | 0 | L0S0
638553 | 2026-11-13 01:22:01 | 28303.00 | 28309.25 | 28293.75 | 28301.00 | 507 | -9 | 0 | 28451.85 | 28394.51 | 16.306 | 18.970 | 23.699 | 0.860 | 0.688 | 1 | 0 | 0 | L0S0
638554 | 2026-11-13 01:24:00 | 28300.25 | 28305.50 | 28284.00 | 28290.50 | 441 | -47 | 0 | 28450.91 | 28394.10 | 16.677 | 18.995 | 23.696 | 0.878 | 0.704 | 1 | 0 | 0 | L0S0
638555 | 2026-11-13 01:26:00 | 28290.50 | 28323.75 | 28282.25 | 28317.50 | 565 | 227 | 0 | 28449.83 | 28393.79 | 18.450 | 19.220 | 23.718 | 0.960 | 0.778 | 1 | 0 | 0 | L0S0
638556 | 2026-11-13 01:28:00 | 28314.75 | 28315.75 | 28303.25 | 28309.75 | 389 | -41 | 0 | 28449.10 | 28393.46 | 18.150 | 19.171 | 23.706 | 0.947 | 0.766 | 1 | 0 | 0 | L0S0
638557 | 2026-11-13 01:30:00 | 28308.75 | 28312.00 | 28297.50 | 28307.00 | 283 | -21 | 0 | 28448.57 | 28393.11 | 17.889 | 19.124 | 23.695 | 0.935 | 0.755 | 1 | 0 | 0 | L0S0
638558 | 2026-11-13 01:32:00 | 28306.00 | 28314.25 | 28298.00 | 28312.50 | 270 | -20 | 0 | 28448.07 | 28392.79 | 17.772 | 19.095 | 23.686 | 0.931 | 0.750 | 1 | 0 | 0 | L0S0
638559 | 2026-11-13 01:34:01 | 28313.25 | 28320.00 | 28300.00 | 28305.50 | 331 | -9 | 0 | 28447.46 | 28392.44 | 17.931 | 19.104 | 23.681 | 0.939 | 0.757 | 1 | 0 | 0 | L0S0
638560 | 2026-11-13 01:36:00 | 28304.50 | 28318.25 | 28298.00 | 28317.00 | 549 | 53 | 0 | 28446.48 | 28392.14 | 18.097 | 19.116 | 23.677 | 0.947 | 0.764 | 1 | 0 | 0 | L0S0
638561 | 2026-11-13 01:38:00 | 28316.50 | 28316.50 | 28293.25 | 28295.00 | 219 | -69 | 0 | 28446.07 | 28391.75 | 18.501 | 19.162 | 23.677 | 0.965 | 0.781 | 1 | 0 | 0 | L0S0
638562 | 2026-11-13 01:40:00 | 28295.25 | 28306.75 | 28276.25 | 28284.50 | 522 | -178 | 0 | 28445.01 | 28391.32 | 19.358 | 19.275 | 23.685 | 1.004 | 0.817 | -1 | 0 | 0 | L0S1
638563 | 2026-11-13 01:42:00 | 28284.25 | 28291.75 | 28278.75 | 28285.50 | 264 | 96 | 0 | 28444.47 | 28390.90 | 18.904 | 19.213 | 23.672 | 0.984 | 0.799 | -1 | 0 | 0 | L0S1
638564 | 2026-11-13 01:44:00 | 28285.50 | 28288.00 | 28279.50 | 28281.25 | 130 | -18 | 0 | 28444.20 | 28390.46 | 18.161 | 19.106 | 23.653 | 0.951 | 0.768 | -1 | 0 | 0 | L0S1
638565 | 2026-11-13 01:46:01 | 28279.00 | 28287.50 | 28271.00 | 28282.25 | 277 | -81 | 0 | 28443.62 | 28390.03 | 18.042 | 19.080 | 23.644 | 0.946 | 0.763 | -1 | 0 | 0 | L0S1
638566 | 2026-11-13 01:48:01 | 28282.00 | 28293.50 | 28278.75 | 28280.25 | 202 | -16 | 0 | 28443.21 | 28389.59 | 17.807 | 19.036 | 23.633 | 0.935 | 0.753 | -1 | 0 | 0 | L0S1
638567 | 2026-11-13 01:50:00 | 28279.75 | 28291.50 | 28279.50 | 28287.00 | 60 | 14 | 0 | 28443.09 | 28389.18 | 17.392 | 18.966 | 23.618 | 0.917 | 0.736 | -1 | 0 | 0 | L0S1
638568 | 2026-11-13 01:52:00 | 28286.00 | 28292.75 | 28283.25 | 28292.00 | 118 | 24 | 0 | 28442.86 | 28388.80 | 16.828 | 18.871 | 23.601 | 0.892 | 0.713 | -1 | 0 | 0 | L0S1
638569 | 2026-11-13 01:54:00 | 28292.00 | 28314.25 | 28292.00 | 28312.75 | 272 | 78 | 0 | 28442.39 | 28388.49 | 17.216 | 18.905 | 23.599 | 0.911 | 0.730 | 1 | 0 | 0 | L0S0
638570 | 2026-11-13 01:56:01 | 28312.25 | 28329.25 | 28311.75 | 28320.50 | 381 | 63 | 0 | 28441.80 | 28388.22 | 17.236 | 18.891 | 23.592 | 0.912 | 0.731 | 1 | 0 | 0 | L0S0
638571 | 2026-11-13 01:58:00 | 28320.50 | 28341.25 | 28320.50 | 28340.25 | 323 | 69 | 0 | 28441.36 | 28388.03 | 17.487 | 18.910 | 23.588 | 0.925 | 0.741 | 1 | 0 | 0 | L0S0
638572 | 2026-11-13 02:00:00 | 28340.50 | 28352.50 | 28336.75 | 28348.75 | 337 | 47 | 0 | 28440.96 | 28387.87 | 17.363 | 18.878 | 23.578 | 0.920 | 0.736 | 1 | 0 | 0 | L0S0
638573 | 2026-11-13 02:02:00 | 28350.00 | 28355.00 | 28331.00 | 28350.75 | 632 | 30 | 0 | 28440.21 | 28387.73 | 17.837 | 18.929 | 23.579 | 0.942 | 0.756 | 1 | 0 | 0 | L0S0
638574 | 2026-11-13 02:04:01 | 28351.25 | 28354.00 | 28338.25 | 28338.25 | 228 | -52 | 0 | 28439.93 | 28387.53 | 17.688 | 18.897 | 23.569 | 0.936 | 0.750 | 1 | 0 | 0 | L0S0
638575 | 2026-11-13 02:06:01 | 28338.00 | 28349.50 | 28338.00 | 28339.25 | 157 | 3 | 0 | 28439.75 | 28387.34 | 17.246 | 18.823 | 23.554 | 0.916 | 0.732 | 1 | 0 | 0 | L0S0
638576 | 2026-11-13 02:08:00 | 28339.75 | 28355.25 | 28336.25 | 28347.50 | 222 | 62 | 0 | 28439.49 | 28387.18 | 17.371 | 18.825 | 23.548 | 0.923 | 0.738 | 1 | 0 | 0 | L0S0
638577 | 2026-11-13 02:10:00 | 28347.25 | 28368.00 | 28345.25 | 28361.00 | 419 | 101 | 0 | 28439.07 | 28387.07 | 17.755 | 18.864 | 23.547 | 0.941 | 0.754 | 1 | 0 | 0 | L0S0
638578 | 2026-11-13 02:12:00 | 28361.75 | 28371.50 | 28357.50 | 28364.75 | 320 | 4 | 0 | 28438.78 | 28386.98 | 17.487 | 18.816 | 23.535 | 0.929 | 0.743 | 1 | 0 | 0 | L0S0
638579 | 2026-11-13 02:14:00 | 28364.75 | 28380.75 | 28362.75 | 28380.25 | 257 | 7 | 0 | 28438.58 | 28386.96 | 17.524 | 18.808 | 23.528 | 0.932 | 0.745 | 1 | 0 | 0 | L0S0
638580 | 2026-11-13 02:16:00 | 28379.50 | 28385.00 | 28374.00 | 28381.50 | 158 | 2 | 0 | 28438.47 | 28386.93 | 17.058 | 18.730 | 23.513 | 0.911 | 0.725 | 1 | 0 | 0 | L0S0
638581 | 2026-11-13 02:18:00 | 28382.25 | 28390.50 | 28376.50 | 28389.75 | 226 | 12 | 0 | 28438.32 | 28386.95 | 16.839 | 18.682 | 23.501 | 0.901 | 0.717 | 1 | 0 | 0 | L1S0
638582 | 2026-11-13 02:20:00 | 28390.50 | 28392.50 | 28359.00 | 28359.00 | 315 | -89 | 0 | 28438.06 | 28386.83 | 18.029 | 18.830 | 23.513 | 0.957 | 0.767 | 1 | -1 | 1 | L0S0
638583 | 2026-11-13 02:22:00 | 28359.00 | 28365.25 | 28353.50 | 28353.50 | 312 | -28 | 0 | 28437.76 | 28386.70 | 17.581 | 18.760 | 23.499 | 0.937 | 0.748 | -1 | 0 | 0 | L0S1
638584 | 2026-11-13 02:24:00 | 28352.50 | 28358.75 | 28342.00 | 28342.00 | 614 | 62 | 0 | 28437.10 | 28386.52 | 17.522 | 18.740 | 23.490 | 0.935 | 0.746 | -1 | 0 | 0 | L0S1
638585 | 2026-11-13 02:26:00 | 28342.25 | 28350.25 | 28339.75 | 28347.00 | 223 | 1 | 0 | 28436.85 | 28386.36 | 17.020 | 18.657 | 23.474 | 0.912 | 0.725 | -1 | 0 | 0 | L0S1
638586 | 2026-11-13 02:28:09 | 28347.00 | 28352.50 | 28337.25 | 28350.25 | 417 | 53 | 0 | 28436.41 | 28386.22 | 16.894 | 18.623 | 23.464 | 0.907 | 0.720 | -1 | 0 | 0 | L0S1
638587 | 2026-11-13 02:30:00 | 28350.25 | 28363.75 | 28348.75 | 28357.75 | 237 | 33 | 0 | 28436.18 | 28386.11 | 16.758 | 18.587 | 23.453 | 0.902 | 0.715 | -1 | 0 | 0 | L0S1
638588 | 2026-11-13 02:32:00 | 28356.50 | 28358.25 | 28337.50 | 28338.50 | 242 | -46 | 0 | 28435.92 | 28385.92 | 17.043 | 18.608 | 23.450 | 0.916 | 0.727 | -1 | 0 | 0 | L0S1
638589 | 2026-11-13 02:34:00 | 28339.50 | 28341.75 | 28327.25 | 28338.50 | 278 | -56 | 0 | 28435.60 | 28385.73 | 16.862 | 18.567 | 23.438 | 0.908 | 0.719 | -1 | 0 | 0 | L0S1
638590 | 2026-11-13 02:36:02 | 28338.25 | 28345.25 | 28332.00 | 28337.00 | 171 | 7 | 0 | 28435.40 | 28385.53 | 16.604 | 18.514 | 23.426 | 0.897 | 0.709 | -1 | 0 | 0 | L0S1
638591 | 2026-11-13 02:38:00 | 28338.75 | 28341.50 | 28316.25 | 28316.25 | 388 | -164 | 0 | 28434.90 | 28385.26 | 17.221 | 18.582 | 23.428 | 0.927 | 0.735 | -1 | 0 | 0 | L0S1
638592 | 2026-11-13 02:40:00 | 28315.50 | 28323.25 | 28306.50 | 28313.50 | 518 | -104 | 0 | 28434.17 | 28384.97 | 17.188 | 18.563 | 23.420 | 0.926 | 0.734 | -1 | 0 | 0 | L0S1
638593 | 2026-11-13 02:42:00 | 28314.50 | 28333.00 | 28314.50 | 28330.75 | 275 | 29 | 0 | 28433.83 | 28384.75 | 17.353 | 18.573 | 23.415 | 0.934 | 0.741 | -1 | 0 | 0 | L0S1
638594 | 2026-11-13 02:44:00 | 28332.50 | 28336.75 | 28330.00 | 28334.50 | 189 | 1 | 0 | 28433.61 | 28384.55 | 16.596 | 18.454 | 23.394 | 0.899 | 0.709 | -1 | 1 | -1 | L0S1
```

