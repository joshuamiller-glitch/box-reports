# KO_PACK_NK2x1: NK2 = NY AM early-open momentum-SQUEEZE cell on 4-minute time bars (row time_m_4, trigger trig_momentum_squeeze hist_turn_native {"len": 30, "wd": 3}, no filter, bracket e_t40_s120_T0_cd5 = target 40 / stop 120 points, entries 09:30-10:30 ET only, no L2) at 1 lot, key tr50k50 - build pack (EX-GATE 19:12Z; research only; exact engine; VERIFIED 702 of 702)

## VERIFICATION (answer first)
VERIFIED: the NK2 events rebuilt from the tape-chain reproduce 702 of 702 stored events (ts exact; in-window rebuilt 702, stored-only 0, rebuilt-only 0; every month 2023-04..2026-11). The 'corrected scale' rebuild does not apply to this cell: time_m_4 is a CLOCK bar (4-minute buckets) and uses no scale table; I rebuilt time_m_4 from the tape for 202603 and 202610 with the corrected stats directory and the bars are identical to the stored bars (7,612 bars each, every known_ts and close equal), so the stored events did not depend on the scale fix. Month table (stored / rebuilt / exact / stored-only / rebuilt-only), all stored-only = 0:
  month  stored  rebuilt  exact  stored_only  rebuilt_only
2023-04      14       14     14            0             0
2023-05      19       19     19            0             0
2023-06      17       17     17            0             0
2023-07      18       18     18            0             0
2023-08      19       19     19            0             0
2023-09      16       16     16            0             0
2023-10      18       18     18            0             0
2023-11      17       17     17            0             0
2023-12       9        9      9            0             0
2024-01      17       17     17            0             0
2024-02      18       18     18            0             0
2024-03      17       17     17            0             0
2024-04      15       15     15            0             0
2024-05      20       20     20            0             0
2024-06      18       18     18            0             0
2024-07      15       15     15            0             0
2024-08      18       18     18            0             0
2024-09      13       13     13            0             0
2024-10      17       17     17            0             0
2024-11      13       13     13            0             0
2024-12      15       15     15            0             0
2025-01      14       14     14            0             0
2025-02      11       11     11            0             0
2025-03      19       19     19            0             0
2025-04      19       19     19            0             0
2025-05      17       17     17            0             0
2025-06      16       16     16            0             0
2025-07      15       15     15            0             0
2025-08      14       14     14            0             0
2025-09      17       17     17            0             0
2025-10      21       21     21            0             0
2025-11      13       13     13            0             0
2025-12      16       16     16            0             0
2026-01      16       16     16            0             0
2026-02      16       16     16            0             0
2026-03      17       17     17            0             0
2026-04      16       16     16            0             0
2026-05      12       12     12            0             0
2026-06      23       23     23            0             0
2026-07      19       19     19            0             0
2026-08      12       12     12            0             0
2026-09      14       14     14            0             0
2026-10      19       19     19            0             0
2026-11       3        3      3            0             0

## FACTS
- Cell NK2 (set TL3_HF_NK2, event file HF_NK2.parquet 702 events 2023-04-03..2026-11-12, 1 lot, stop 120 / target 40), NY AM, entries 09:30:00-10:29:59 ET, no L2 (trigger reads bar OHLC / volume only).
- Exact set (EX-NYPM) TL3_EXN_FADE_NK2_tr50k50_nc_TG: NY AM v102c book + MF40 = NK2 with key tr50k50, NOT counted by chop (a), NOT halved, NOT governed. Forward 11-16..12-02: 12 trades; NK2 alone on the R450 NY forward base (-12,863, DD 24.9k): -10,226 (delta +2,637, DD 24.2k); the plain x1 form (no key) -8,176 (+4,687, DD 20.2k); NK2 + NFA together 3,368 net (DD 14.5k) in both the 'outside' and 'spec' layer forms. One regime, 13 days.
- Events: ts = signal-bar close + 1 s; same builder as the other HF cells (code/hf ko_eval chain); forward events 12.

## BRACKET AND KEY tr50k50 (plain words)
- Entry: market at the signal-bar close + 1 s, 1 lot (sizer 0.30 inert at 1 lot). Target 40 points, stop 120 points fixed from the fill; session end 12:00 ET = flat. One position at a time, cooldown 5 bars.
- Key tr50k50 (ls_mgr tr [0.5, 0.5], rr 1/3 because target / stop = 40 / 120): ARM when the best open profit reaches 0.5 x rr = 0.1667 R = 20 points (half of the 40-point target); at that moment the manager issues ONE trail action with k_R = 0.5: the stop then trails the best price by 0.5 R = 60 points (ratchets up with every new best price, checked on every print). The TARGET (40 points) is KEPT. Nothing else (no cut, no give-back lock).
- NOTE: the trail distance (60 points) is much larger than the target distance (40 points): after arming at +20 points the stop sits at best - 60 = -40 points (still a loss) and ratchets toward the target; so the key only tightens the stop from 120 to 60 under water: it does not lock profit.

## LAYERS IT RAN UNDER (exact set TL3_EXN_FADE_NK2_tr50k50_nc_TG)
- The book is MF40: it is NOT in the governor gov_book (c_gov), NOT in the chop / session-stop lots_tags and count_tags ([MF1, MF6, MF7, MF8, MF11] only): not governed, not halved, not counted ('nc' = not counted).
- Sizer (sizer_hooks thr 0.30, lo 0.5, tags '*'): inert at 1 lot. Stack cap (lay_hooks) tags MF1 MF6 MF7 MF8 MF11 MF40, profit 0, loss 37,964.1. Stream settings fill 'through', hair 0.5, wait 10.
- EX-FIT's R590 'spec' variant (NK2 and NFA halved by chop and governed, not counted) and 'outside' (exempt from everything) give the same forward result in the 13 days.

## BAR BUILDER AND TRIGGER, FILTERS (code verbatim)
The 4-minute time bar builder (th_bars/build_month.py time_bars), the trig_momentum_squeeze module and every filter module are in the verbatim appendix below (generated by code/hf/ko_pack2.py pack 300 for this cell, bar row time_m_4: session-first-trade anchored 4-minute buckets, closes at the first print of the next bucket).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; the cell only trades entries 09:30:00-10:29:59 ET: rows after 10:30 ET are listed by the tool but are OUT OF WINDOW and not traded by NK2)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_4`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s120_T0_cd5`: target 40 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 2 eligible NY AM signals listed (the date has 18 base signals in all sessions; the other 16 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-10-30 09:54:00 | 318180 | E | +1 | +1 |  | PASS | TAKEN
2026-10-30 10:38:00 | 318191 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261106: 2 eligible NY AM signals listed (the date has 16 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-06 10:06:00 | 318619 | E | -1 | -1 |  | PASS | TAKEN
2026-11-06 11:26:00 | 318639 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261109: 1 eligible NY AM signals listed (the date has 18 base signals in all sessions; the other 17 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 11:06:00 | 318980 | E | -1 | -1 |  | PASS | TAKEN
```
##### trading date 20261110: 1 eligible NY AM signals listed (the date has 18 base signals in all sessions; the other 17 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-10 10:38:00 | 319319 | E | -1 | -1 |  | PASS | TAKEN
```


## TRADE LISTS (exact engine; gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 09:54:02 | +1 | 1 | 28793.75 | 09:59:22 | 28833.75 | Target | 800
2026-11-06 10:06:02 | -1 | 1 | 27257.50 | 10:06:47 | 27217.50 | Target | 800
```
### FORWARD 11-16..12-02: 12 trades, net 2637 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-17 09:42:02 | +1 | 1 | 27317.50 | 09:43:04 | 27293.50 | Stop | -480
2026-11-18 09:58:02 | +1 | 1 | 27191.75 | 09:58:34 | 27231.75 | Target | 800
2026-11-19 09:58:02 | -1 | 1 | 27683.50 | 10:01:31 | 27709.50 | Stop | -520
2026-11-20 09:34:02 | -1 | 1 | 26187.50 | 09:35:11 | 26218.75 | Stop | -625
2026-11-20 10:10:02 | -1 | 1 | 26316.00 | 10:11:11 | 26276.00 | Target | 800
2026-11-23 09:42:02 | -1 | 1 | 26606.75 | 09:42:51 | 26566.75 | Target | 800
2026-11-24 10:10:02 | -1 | 1 | 26324.75 | 10:10:17 | 26284.75 | Target | 800
2026-11-26 09:34:02 | +1 | 1 | 26308.50 | 12:00:01 | 26264.00 | UWTime | -890
2026-11-27 10:14:02 | +1 | 1 | 26368.50 | 10:16:40 | 26349.00 | Stop | -390
2026-11-30 10:10:02 | -1 | 1 | 26948.00 | 10:15:21 | 26908.00 | Target | 800
2026-12-01 10:14:02 | -1 | 1 | 27231.50 | 10:14:22 | 27191.50 | Target | 800
2026-12-02 09:50:02 | +1 | 1 | 27495.75 | 09:52:14 | 27535.75 | Target | 800
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_4, 320454 bars, row first bar 2023-04-02 18:04:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_momentum_squeeze_hist_turn_native_93678_both_WITH; filter set bare; mask 0)
- last PASS signal bar of this run = 320360 (2026-11-13 10:50:00 ET); base signals in eligible Asia bars 2017, pass 2017 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell NK2: row time_m_4, trigger trig_momentum_squeeze / hist_turn_native / {"len": 30, "wd": 3}, filter set bare
#### BAR ROW time_m_4 (session-first-trade anchored buckets; th_bars/build_month.py time_bars, verbatim)
```
# th_bars/build_month.py time_bars (verbatim)
def time_bars(ts,px,sz,side,iid,key,P):
    n=len(ts); newseg=np.r_[True,(key[1:]!=key[:-1])|(iid[1:]!=iid[:-1])]
    segid=np.cumsum(newseg)-1; first=ts[np.flatnonzero(newseg)]; st=first[segid]
    bk=(ts-st)//int(P*1e9)
    chg=np.r_[True,(segid[1:]!=segid[:-1])|(bk[1:]!=bk[:-1])]; s=np.flatnonzero(chg); e=np.r_[s[1:],n]-1
    o=px[s];c=px[e];h=np.maximum.reduceat(px,s);l=np.minimum.reduceat(px,s);vol=np.add.reduceat(sz.astype(np.int64),s);cnt=e-s+1
    dl=np.add.reduceat((side*sz).astype(np.int64),s)
    bidx=np.zeros(len(s),np.int64); sg=segid[s]
    ch2=np.r_[True,sg[1:]!=sg[:-1]]; idx=np.arange(len(s)); bidx=idx-np.maximum.accumulate(np.where(ch2,idx,0))
    endb=st[s]+(bk[s]+1)*int(P*1e9); lastinseg=np.r_[sg[1:]!=sg[:-1],True]
    part=(lastinseg&(ts[e]<endb-0)).astype(np.int64)  # last bucket of a session is truncated by the session end
    known=np.where(part==1,ts[e],endb)
    out=np.zeros((len(s),NC),np.int64)
    out[:,0]=key[s];out[:,1]=bidx;out[:,2]=o;out[:,3]=h;out[:,4]=l;out[:,5]=c;out[:,6]=vol;out[:,7]=cnt;out[:,8]=dl;out[:,9]=ts[s];out[:,10]=ts[e];out[:,11]=known;out[:,12]=iid[s];out[:,13]=part
    return out
```
- time_m_4 = 4-minute buckets anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/period)), a bar exists only if it has a print, known at the bucket end, last truncated bucket of a session = part 1 (never a signal bar).
#### Trigger: trig_momentum_squeeze variant hist_turn_native {"len": 30, "wd": 3} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_momentum_squeeze.py and helpers (verbatim)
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
"""TTM squeeze: ON when Bollinger(len,2) is inside Keltner(sma len +/- kc*ATR len). mom = linreg endpoint over len of (close - mean(donchian mid, sma)).
fire = first bar the squeeze releases, direction = sign(mom); fire_slope = same event, direction = slope of mom (mom[i] vs mom[i-1]); axes len x wd(kc mult 1.0/1.5/2.0).
hist_turn = momentum-histogram turn: mom turns up after wd consecutive falling bars while mom<0 (long) / turns down after wd rising bars while mom>0 (short); wd = 1/2/3 bars."""
NAME = 'squeeze'; DEFAULTS = dict(variant='fire', len=20, wd=1.5)
GRID = _grid({'fire': [dict(len=n, wd=v) for n in (14, 20, 30, 40) for v in (1.0, 1.5, 2.0)],
              'fire_slope': [dict(len=n, wd=v) for n in (14, 20, 30, 40) for v in (1.0, 1.5, 2.0)],
              'hist_turn': [dict(len=n, wd=v) for n in (14, 20, 30, 40) for v in (1, 2, 3)]})
GRID_AXES = ('len', 'wd')
def _lr(y, n):
    o = np.full(len(y), np.nan); ok = np.flatnonzero(~np.isnan(y))
    if len(ok) and len(y) - ok[0] >= n: o[ok[0]:] = ind.linreg(y[ok[0]:], n)[1]
    return o
def _runk(b, k):
    cs = np.cumsum(np.r_[0, b.astype(np.int64)]); o = np.zeros(len(b), bool)
    if len(b) >= k: o[k - 1:] = (cs[k:] - cs[:-k]) == k
    return o
def _core(P, p, base):
    h, l, c = P['h'], P['l'], P['c']; n = _Ln(P, p['len']); n = max(n, 3)
    hh, ll = ind.donchian(h, l, n); sm = ind.sma(c, n); mom = _lr(c - 0.5 * (0.5 * (hh + ll) + sm), n)
    pm = np.r_[np.nan, mom[:-1]]; st = np.sign(np.nan_to_num(mom)).astype(np.int8)
    if base == 'hist_turn':
        k = int(p['wd']); dm = mom - pm; fall = dm < 0; rise = dm > 0
        pf = np.r_[False, _runk(fall, k)[:-1]]; pr = np.r_[False, _runk(rise, k)[:-1]]
        return rise & pf & (mom < 0), fall & pr & (mom > 0), st
    _, ub, lb = ind.bollinger(c, n, 2.0); a = ind.atr(h, l, c, n); ku = sm + p['wd'] * a; kl = sm - p['wd'] * a
    on = (ub < ku) & (lb > kl); fire = np.r_[False, on[:-1]] & ~on
    if base == 'fire': return fire & (mom > 0), fire & (mom < 0), st
    return fire & (mom > pm), fire & (mom < pm), st

```
#### Filters of this cell (every B state module verbatim, with its defaults)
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:04:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): . vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | module side | trade side | bits (word & mask == mask) L,S
320301 | 2026-11-13 06:56:00 | 28420.75 | 28444.00 | 28416.75 | 28434.25 | 668 | 26 | 0 | 28408.00 | 21.647 | 26.724 | 34.211 | 0.810 | 0.633 | 0 | 0 | L1S1
320302 | 2026-11-13 07:00:00 | 28433.00 | 28450.25 | 28427.00 | 28445.75 | 870 | 22 | 0 | 28408.24 | 21.762 | 26.689 | 34.197 | 0.815 | 0.636 | 0 | 0 | L1S1
320303 | 2026-11-13 07:04:00 | 28444.75 | 28469.75 | 28443.50 | 28457.75 | 1177 | 63 | 0 | 28408.70 | 22.082 | 26.684 | 34.187 | 0.828 | 0.646 | 0 | 0 | L1S1
320304 | 2026-11-13 07:08:00 | 28458.75 | 28469.00 | 28449.50 | 28458.00 | 1158 | -140 | 0 | 28409.17 | 21.898 | 26.613 | 34.169 | 0.823 | 0.641 | 0 | 0 | L1S1
320305 | 2026-11-13 07:12:00 | 28458.00 | 28463.75 | 28432.25 | 28453.00 | 861 | -95 | 0 | 28409.45 | 22.584 | 26.661 | 34.165 | 0.847 | 0.661 | 0 | 0 | L1S1
320306 | 2026-11-13 07:16:00 | 28451.25 | 28459.50 | 28445.25 | 28448.00 | 407 | 85 | 0 | 28409.58 | 21.988 | 26.537 | 34.140 | 0.829 | 0.644 | 0 | 0 | L1S1
320307 | 2026-11-13 07:20:00 | 28448.00 | 28453.00 | 28432.00 | 28434.25 | 436 | -36 | 0 | 28409.69 | 21.918 | 26.482 | 34.124 | 0.828 | 0.642 | -1 | -1 | L1S1
320308 | 2026-11-13 07:24:00 | 28434.75 | 28439.50 | 28422.75 | 28429.75 | 312 | -52 | 0 | 28409.74 | 21.549 | 26.385 | 34.102 | 0.817 | 0.632 | 0 | 0 | L1S1
320309 | 2026-11-13 07:28:00 | 28429.50 | 28434.25 | 28415.00 | 28422.00 | 743 | -85 | 0 | 28409.82 | 21.385 | 26.313 | 34.084 | 0.813 | 0.627 | 0 | 0 | L1S1
320310 | 2026-11-13 07:32:00 | 28421.50 | 28426.50 | 28406.75 | 28408.25 | 401 | -57 | 0 | 28409.83 | 21.268 | 26.248 | 34.066 | 0.810 | 0.624 | 0 | 0 | L1S1
320311 | 2026-11-13 07:36:00 | 28408.75 | 28425.25 | 28404.75 | 28417.50 | 535 | 47 | 0 | 28409.86 | 21.213 | 26.190 | 34.049 | 0.810 | 0.623 | 0 | 0 | L1S1
320312 | 2026-11-13 07:40:00 | 28419.50 | 28422.25 | 28391.00 | 28392.25 | 657 | -105 | 0 | 28409.82 | 21.930 | 26.241 | 34.045 | 0.836 | 0.644 | 0 | 0 | L1S1
320313 | 2026-11-13 07:44:00 | 28391.75 | 28407.50 | 28384.25 | 28397.25 | 752 | 52 | 0 | 28409.74 | 22.024 | 26.211 | 34.032 | 0.840 | 0.647 | 0 | 0 | L1S1
320314 | 2026-11-13 07:48:00 | 28398.25 | 28403.25 | 28361.50 | 28364.25 | 731 | -131 | 0 | 28409.55 | 23.433 | 26.366 | 34.041 | 0.889 | 0.688 | 0 | 0 | L1S1
320315 | 2026-11-13 07:52:00 | 28365.25 | 28380.50 | 28356.75 | 28369.25 | 818 | 106 | 0 | 28409.30 | 23.456 | 26.340 | 34.029 | 0.890 | 0.689 | 0 | 0 | L1S1
320316 | 2026-11-13 07:56:00 | 28369.75 | 28372.00 | 28358.50 | 28366.00 | 475 | 19 | 0 | 28409.14 | 22.745 | 26.212 | 34.003 | 0.868 | 0.669 | 0 | 0 | L1S1
320317 | 2026-11-13 08:00:00 | 28366.75 | 28394.00 | 28366.25 | 28387.75 | 461 | 107 | 0 | 28409.05 | 23.120 | 26.230 | 33.995 | 0.881 | 0.680 | 0 | 0 | L1S1
320318 | 2026-11-13 08:04:00 | 28386.75 | 28406.75 | 28376.50 | 28405.00 | 762 | 8 | 0 | 28408.97 | 23.629 | 26.270 | 33.991 | 0.899 | 0.695 | 0 | 0 | L1S1
320319 | 2026-11-13 08:08:00 | 28405.00 | 28418.25 | 28398.50 | 28403.00 | 733 | -21 | 0 | 28408.96 | 23.352 | 26.205 | 33.973 | 0.891 | 0.687 | 0 | 0 | L1S1
320320 | 2026-11-13 08:12:00 | 28401.75 | 28418.25 | 28399.25 | 28405.00 | 400 | 22 | 0 | 28408.96 | 23.041 | 26.133 | 33.954 | 0.882 | 0.679 | 0 | 0 | L1S1
320321 | 2026-11-13 08:16:00 | 28407.50 | 28416.25 | 28401.50 | 28411.00 | 350 | 10 | 0 | 28408.96 | 22.449 | 26.019 | 33.930 | 0.863 | 0.662 | 0 | 0 | L1S1
320322 | 2026-11-13 08:20:00 | 28411.50 | 28411.50 | 28382.00 | 28384.25 | 992 | -104 | 0 | 28408.84 | 22.953 | 26.054 | 33.925 | 0.881 | 0.677 | 0 | 0 | L1S1
320323 | 2026-11-13 08:24:00 | 28384.25 | 28412.50 | 28383.75 | 28409.00 | 592 | 144 | 0 | 28408.81 | 23.367 | 26.080 | 33.918 | 0.896 | 0.689 | 1 | 1 | L1S1
320324 | 2026-11-13 08:28:00 | 28407.50 | 28444.75 | 28406.25 | 28444.00 | 1221 | -21 | 0 | 28409.01 | 24.448 | 26.205 | 33.924 | 0.933 | 0.721 | 0 | 0 | L1S1
320325 | 2026-11-13 08:29:58 | 28443.25 | 28446.00 | 28429.00 | 28429.50 | 558 | -100 | 1 | 28409.11 | 23.916 | 26.113 | 33.903 | 0.916 | 0.705 | 0 | 0 | L1S1
320326 | 2026-11-13 08:34:00 | 28428.00 | 28583.75 | 28380.00 | 28580.25 | 6059 | 773 | 0 | 28413.56 | 36.761 | 27.889 | 34.115 | 1.318 | 1.078 | 0 | 0 | L1S1
320327 | 2026-11-13 08:38:00 | 28580.00 | 28582.50 | 28503.75 | 28527.50 | 3248 | -162 | 0 | 28416.31 | 39.760 | 28.398 | 34.171 | 1.400 | 1.164 | 0 | 0 | L1S1
320328 | 2026-11-13 08:42:00 | 28527.75 | 28537.00 | 28496.00 | 28500.25 | 2006 | -30 | 0 | 28417.58 | 39.849 | 28.524 | 34.179 | 1.397 | 1.166 | 0 | 0 | L1S1
320329 | 2026-11-13 08:46:00 | 28501.00 | 28504.25 | 28477.25 | 28482.25 | 1645 | -87 | 0 | 28418.35 | 38.931 | 28.508 | 34.170 | 1.366 | 1.139 | 0 | 0 | L1S1
320330 | 2026-11-13 08:50:00 | 28483.75 | 28490.75 | 28423.25 | 28444.00 | 4242 | -162 | 0 | 28419.29 | 40.972 | 28.898 | 34.212 | 1.418 | 1.198 | -1 | -1 | L1S1
320331 | 2026-11-13 08:54:00 | 28443.00 | 28447.00 | 28407.25 | 28425.00 | 2302 | 40 | 0 | 28419.39 | 40.884 | 29.007 | 34.219 | 1.409 | 1.195 | 0 | 0 | L1S1
320332 | 2026-11-13 08:58:00 | 28423.75 | 28439.00 | 28404.00 | 28417.50 | 1565 | -87 | 0 | 28419.40 | 40.464 | 29.067 | 34.220 | 1.392 | 1.182 | 0 | 0 | L1S1
320333 | 2026-11-13 09:02:00 | 28418.25 | 28426.75 | 28410.75 | 28420.00 | 1274 | 2 | 0 | 28419.40 | 38.717 | 28.936 | 34.197 | 1.338 | 1.132 | 0 | 0 | L1S1
320334 | 2026-11-13 09:06:00 | 28421.00 | 28444.50 | 28416.50 | 28430.25 | 1497 | -29 | 0 | 28419.50 | 37.951 | 28.927 | 34.189 | 1.312 | 1.110 | 0 | 0 | L1S1
320335 | 2026-11-13 09:10:00 | 28429.75 | 28451.75 | 28424.50 | 28440.75 | 1429 | 25 | 0 | 28419.67 | 37.187 | 28.910 | 34.181 | 1.286 | 1.088 | 0 | 0 | L1S1
320336 | 2026-11-13 09:14:00 | 28440.00 | 28444.00 | 28420.25 | 28430.75 | 1071 | -161 | 0 | 28419.75 | 36.227 | 28.858 | 34.168 | 1.255 | 1.060 | 0 | 0 | L1S1
320337 | 2026-11-13 09:18:00 | 28431.00 | 28470.50 | 28429.25 | 28468.50 | 2127 | 163 | 0 | 28420.22 | 36.586 | 28.982 | 34.177 | 1.262 | 1.070 | 0 | 0 | L1S1
320338 | 2026-11-13 09:22:00 | 28468.75 | 28472.75 | 28445.50 | 28451.25 | 1570 | -76 | 0 | 28420.56 | 35.919 | 28.965 | 34.168 | 1.240 | 1.051 | 0 | 0 | L1S1
320339 | 2026-11-13 09:26:00 | 28450.75 | 28459.75 | 28430.75 | 28433.75 | 1956 | -178 | 0 | 28420.80 | 35.425 | 28.965 | 34.161 | 1.223 | 1.037 | -1 | -1 | L1S1
320340 | 2026-11-13 09:29:59 | 28433.25 | 28438.25 | 28389.50 | 28390.75 | 3648 | -258 | 1 | 28420.49 | 36.377 | 29.163 | 34.180 | 1.247 | 1.064 | 0 | 0 | L1S1
320341 | 2026-11-13 09:34:00 | 28391.00 | 28399.00 | 28293.50 | 28380.75 | 16966 | -152 | 0 | 28414.90 | 41.314 | 29.927 | 34.269 | 1.381 | 1.206 | 0 | 0 | L1S1
320342 | 2026-11-13 09:38:00 | 28380.25 | 28382.75 | 28217.00 | 28232.00 | 15302 | -742 | 0 | 28404.66 | 50.202 | 31.285 | 34.433 | 1.605 | 1.458 | 0 | 0 | L1S1
320343 | 2026-11-13 09:42:00 | 28230.75 | 28305.00 | 28202.75 | 28258.25 | 15602 | -146 | 0 | 28394.13 | 53.920 | 31.994 | 34.518 | 1.685 | 1.562 | 0 | 0 | L1S1
320344 | 2026-11-13 09:46:00 | 28259.00 | 28267.00 | 28190.25 | 28237.75 | 13330 | 16 | 0 | 28384.90 | 55.551 | 32.442 | 34.571 | 1.712 | 1.607 | 0 | 0 | L1S1
320345 | 2026-11-13 09:50:00 | 28238.00 | 28288.00 | 28155.00 | 28155.25 | 14075 | -161 | 0 | 28374.40 | 61.083 | 33.448 | 34.694 | 1.826 | 1.761 | 0 | 0 | L1S1
320346 | 2026-11-13 09:54:00 | 28155.25 | 28176.75 | 28110.25 | 28146.00 | 13809 | 189 | 0 | 28362.30 | 61.470 | 33.778 | 34.734 | 1.820 | 1.770 | 0 | 0 | L1S1
320347 | 2026-11-13 09:58:00 | 28148.75 | 28199.25 | 28067.50 | 28102.25 | 13030 | -36 | 0 | 28350.98 | 66.490 | 34.758 | 34.855 | 1.913 | 1.908 | 0 | 0 | L1S1
320348 | 2026-11-13 10:02:00 | 28103.25 | 28119.75 | 28038.25 | 28050.25 | 13673 | 21 | 0 | 28337.67 | 67.562 | 35.225 | 34.913 | 1.918 | 1.935 | 0 | 0 | L1S1
320349 | 2026-11-13 10:06:00 | 28050.25 | 28050.50 | 27958.00 | 28025.50 | 15371 | 151 | 0 | 28321.20 | 69.343 | 35.798 | 34.985 | 1.937 | 1.982 | 0 | 0 | L1S1
320350 | 2026-11-13 10:10:00 | 28026.25 | 28037.25 | 27946.75 | 27965.50 | 13060 | 76 | 0 | 28307.30 | 70.854 | 36.345 | 35.055 | 1.949 | 2.021 | 0 | 0 | L1S1
320351 | 2026-11-13 10:14:00 | 27965.50 | 27965.75 | 27824.25 | 27844.00 | 16114 | 102 | 0 | 28286.57 | 75.901 | 37.397 | 35.188 | 2.030 | 2.157 | 0 | 0 | L1S1
320352 | 2026-11-13 10:18:00 | 27843.25 | 27889.25 | 27783.25 | 27823.00 | 15487 | 271 | 0 | 28266.40 | 78.050 | 38.083 | 35.276 | 2.050 | 2.213 | 0 | 0 | L1S1
320353 | 2026-11-13 10:22:00 | 27823.25 | 27835.00 | 27730.00 | 27734.25 | 12300 | -330 | 0 | 28249.39 | 79.975 | 38.752 | 35.363 | 2.064 | 2.262 | 0 | 0 | L1S1
320354 | 2026-11-13 10:26:00 | 27734.75 | 27816.00 | 27734.75 | 27765.75 | 12473 | 717 | 0 | 28233.48 | 80.102 | 39.182 | 35.421 | 2.044 | 2.261 | 0 | 0 | L1S1
320355 | 2026-11-13 10:30:00 | 27767.50 | 27860.25 | 27719.75 | 27841.25 | 12548 | 430 | 0 | 28219.63 | 84.416 | 40.195 | 35.553 | 2.100 | 2.374 | 0 | 0 | L1S1
320356 | 2026-11-13 10:34:00 | 27841.50 | 27872.00 | 27797.25 | 27851.75 | 14025 | -3 | 0 | 28206.35 | 83.726 | 40.540 | 35.602 | 2.065 | 2.352 | 0 | 0 | L1S1
320357 | 2026-11-13 10:38:00 | 27852.25 | 27854.75 | 27725.50 | 27760.75 | 13236 | -384 | 0 | 28192.73 | 86.978 | 41.428 | 35.719 | 2.100 | 2.435 | 0 | 0 | L1S1
320358 | 2026-11-13 10:42:00 | 27760.00 | 27811.50 | 27738.25 | 27794.00 | 9753 | 299 | 0 | 28183.25 | 85.997 | 41.746 | 35.766 | 2.060 | 2.404 | 0 | 0 | L1S1
320359 | 2026-11-13 10:46:00 | 27796.50 | 27825.00 | 27758.75 | 27809.00 | 8737 | 357 | 0 | 28175.46 | 84.587 | 41.991 | 35.804 | 2.014 | 2.363 | 0 | 0 | L1S1
320360 | 2026-11-13 10:50:00 | 27808.50 | 27831.50 | 27765.75 | 27822.25 | 8673 | 37 | 0 | 28168.20 | 83.241 | 42.228 | 35.841 | 1.971 | 2.323 | 1 | 1 | L1S1
```

