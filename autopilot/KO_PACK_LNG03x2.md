# KO_PACK_LNG03x2: LNG03 = London tape-run FADE (row time_m_2 = 2-minute session-anchored time bars, trigger tape_run / runv_fade thr 15 contracts, filters ema100 + B_heikin, bracket e_t40_s30_T0_cd5 = target 40 / stop 30 points, session-end flat, no L2) at 2 lots; forms PLAIN and ext15tr50 - build pack (EX-GATE; research only; exact-engine set TL3_EXF_R460C_LO_LNG03_x2_TG (plain) / TL3_EXG_KG3_LNG03_ext15tr50_TG; in-sample 2023-09..2026-10; one regime, 13 forward days)

## FACTS
- Cell: HF cell LNG03 (event file /mnt/l2/l2vast/_major_f/ev/HF_LNG03.parquet, 830 events 2023-04-04..2026-11-13, 1 lot per signal; stop_pts 30, tgt_pts 40). Row `time_m_2`, base `LAD_tape_run_runv_fade_35511_both_WITH` (module trig_tape_run, variant `runv_fade`, params {"thr": 15}, mode both, WITH = trade as emitted), filter set `ema100+B_heikin`, cell `e_t40_s30_T0_cd5` (a family: target 40, stop 30, time exit 0 = none, cooldown 5 bars). Session: London only (sess code 1: 02:00 .. 08:30 ET).
- No L2: the trigger reads only the TAPE (print size / aggressor side) feature `t_run_vol`; ema100 reads closes; B_heikin reads bar OHLC. No book (mbp-10) input in the trigger or the filters. (The tape feature is built from the same mbp-10 day files as the stored feature store, but only the TRADE prints are used.)
- Exact-engine results on v102c (size-neutral, fills + targets): plain x2 income +1.0%, DD 26.6k (-1.2k), ww -19.9k, luck 25, held-out 10/9, WF 141.9; ext15tr50 x2 income +1.2%, DD 26.2k (-1.6k), ww -18.6k, luck 29 / 29 / 9 (v102c / v96 / v93), held-out 10/9, WF 144.3; knock-out clean both boundaries (own H0/H1/H2 plain 10.3k / 9.8k / 7.8k; ext 6.2k / 14.7k / 5.5k); positive in 23 of 37 months. Placebo / breadth screens (EX_V102_LNG03.md): LABELS, not gates (relay ruling 4 Dec).
- Forward 11-16..12-02: 15 signals / events (plain and ext use the same signals); forward add rows TL3_FW2_R490_LO_LNG03_<plain|ext15tr50|cut5r25>_x2_TG (results in MORNING.md). The earlier 'zero forward events' was a missing forward tape-feature table (feat_c past 11-13): rebuilt from the day files and verified bit-identical to the stored table on the 4,320 overlap rows.

## FORMS
- PLAIN: events with target 40 / stop 30, manager ls_mgr params {rr: 1.3333} = no gb / tr / cutat / lv / xi: the bracket alone (target 40, stop 30), time exit = session end 08:30 ET (exit_ts in the event file = session end; position flat at that time).
- ext15tr50 ("ext15" = target EXTENSION x1.5, not 15 minutes; "tr50" = trail armed at 50% of the extended R multiple): events carry target 60 pts (40 x 1.5) and stop 30 pts; manager params {rr: 2.0, tr: [0.5, 1.0]}. ls_mgr rule (th_ls/ls_mgr.py, verbatim below): once the best open profit has reached 0.5 x rr = 1.0 R (R = the 30-point stop = 30 pts; i.e. when price has gone 30 points in favour) the manager issues ONE action `trail` with k_R = 1.0: the stop then trails the best price by 1.0 R = 30 points (a stop that follows the high-water mark at a 30-point distance, checked on every print). Target stays at 60 points. The trail can only exit at or above breakeven after it is armed (best - 30 pts >= entry). Nothing else (no gb / cutat / lv / xi).
- Lots: events are 2 lots (x2) per signal; sizer_hooks thr 0.4 / lo 0.5 halves a trade to 1 lot when the sizer state is low (see the trade lists: 1 lot most trades, 2 lots when the sizer is not triggered).

## LAYERS IT RAN UNDER (exact London set TL3_EXG_KG3_LNG03_ext15tr50_TG = v102c London book + MF30; the same hooks for the plain set)
- Stack cap (lay_hooks stack_caps): tags MF5, MF7, MF9, MF11, MF13, MF14, MF30 (MF30 = this book), profit cap 0 (none), LOSS cap 24,685.7 $ = 21,600 x (14 + 2) / 14 (it was 21,600 for the 14 lots of the London books, +2 lots for MF30).
- Zone (lay_hooks zone {"MF2": dist 50, Half}): INERT in London (MF2 is not a London tag).
- DLC halt (dl_hooks): consec N = 3, pause 0, per-book, tags as above: after 3 consecutive full-stop losses of THIS book in the session the book takes no more entries that session.
- Sizer (sizer_hooks thr 0.4, lo 0.5, tags '*'): acts when lots > 1: x2 trades can be sized down to 1 lot. dx_sizeneutral / dx_sizeneutral_tgt: size-neutral fills and targets (TG sets).
- ec_hooks (rules MF1 flat d=90, MF3 nft): not London books (no effect on MF30). ev_profit MF1 takes / locks: MF1 only. fill 'through', hair 0.5, wait 10 (stream settings of MF30: entry market at signal-bar close + 1 s, first print at / after; adverse slip table).
- NOTE: the London set carries a UW range feed key rf (uw_range_forecast) but ls_mgr does not read the range forecast for MF30 in either form (rg key absent); no cross-instrument leaders (xi absent).

## BAR CONVENTION ("epoch")
Row `time_m_2` is NOT the EPOCH clock grid of tm60: it is the SESSION-ANCHORED time bar of th_bars/build_month.py time_bars (verbatim below): bucket = 2 minutes counted from the FIRST TRADE of each session (not the whole clock minute), bar closes at the first print of the next bucket; EX-RM first-record scale unchanged for this row (the stored bars reproduce 555 of 558 stored events exactly before 2025-11 and 7 of 7 in Nov 5-13: the live chart rule for this row, as used by every other time_m_ row of the book).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; TAKEN = traded by the stacked run)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_2`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s30_T0_cd5`: target 40 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 6 eligible London signals listed (the date has 15 base signals in all sessions; the other 9 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | B_heikin (value) | ALL | TAKEN
2026-10-30 02:34:00 | 634271 | E | +1 | +1 | PASS c29024.75 ema100 28981.65 | PASS state+1 | PASS | TAKEN
2026-10-30 05:16:00 | 634352 | E | -1 | -1 | PASS c28948.50 ema100 28957.80 | PASS state-1 | PASS | TAKEN
2026-10-30 06:02:00 | 634375 | E | -1 | -1 | PASS c28860.75 ema100 28938.32 | PASS state-1 | PASS | TAKEN
2026-10-30 06:06:00 | 634377 | E | +1 | +1 | BLOCK c28872.75 ema100 28935.57 | BLOCK state-1 | BLOCK | -
2026-10-30 07:26:00 | 634417 | E | -1 | -1 | PASS c28840.00 ema100 28888.68 | PASS state-1 | PASS | TAKEN
2026-10-30 07:40:00 | 634424 | E | -1 | -1 | PASS c28813.50 ema100 28880.45 | PASS state-1 | PASS | -
```
##### trading date 20261106: 5 eligible London signals listed (the date has 12 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | B_heikin (value) | ALL | TAKEN
2026-11-06 02:08:00 | 635128 | E | -1 | -1 | PASS c26904.00 ema100 26966.88 | PASS state-1 | PASS | TAKEN
2026-11-06 02:14:00 | 635131 | E | -1 | -1 | PASS c26928.25 ema100 26964.04 | PASS state-1 | PASS | -
2026-11-06 05:04:00 | 635216 | E | -1 | -1 | BLOCK c27127.25 ema100 27070.95 | PASS state-1 | BLOCK | -
2026-11-06 07:38:00 | 635293 | E | +1 | +1 | PASS c27136.00 ema100 27124.65 | BLOCK state-1 | BLOCK | -
2026-11-06 08:26:00 | 635317 | E | +1 | +1 | PASS c27138.50 ema100 27122.20 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261109: 2 eligible London signals listed (the date has 8 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | B_heikin (value) | ALL | TAKEN
2026-11-09 02:46:00 | 635837 | E | -1 | -1 | PASS c26809.50 ema100 27080.20 | PASS state-1 | PASS | TAKEN
2026-11-09 07:54:00 | 635991 | E | -1 | -1 | BLOCK c27328.00 ema100 27187.96 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 4 eligible London signals listed (the date has 13 base signals in all sessions; the other 9 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | B_heikin (value) | ALL | TAKEN
2026-11-10 02:26:00 | 636517 | E | -1 | -1 | PASS c27959.25 ema100 27980.68 | BLOCK state+1 | BLOCK | -
2026-11-10 07:30:00 | 636669 | E | -1 | -1 | PASS c27914.25 ema100 27944.42 | PASS state-1 | PASS | TAKEN
2026-11-10 07:48:00 | 636678 | E | -1 | -1 | PASS c27886.00 ema100 27937.05 | PASS state-1 | PASS | -
2026-11-10 07:56:00 | 636682 | E | +1 | +1 | BLOCK c27885.50 ema100 27933.97 | BLOCK state-1 | BLOCK | -
```


### TRADE LIST PLAIN x2 (exact engine set TL3_EXF_R460C_LO_LNG03_x2_TG / TL3_FW2_R490_LO_LNG03_plain_x2_TG; London layers on; gross $ before the $4.84/lot fee)
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 02:34:02 | +1 | 1 | 29023.75 | 02:47:04 | 28993.00 | Stop | -615
2026-10-30 05:16:02 | -1 | 1 | 28948.00 | 05:22:31 | 28908.00 | Target | 800
2026-10-30 06:02:02 | -1 | 1 | 28863.00 | 07:04:33 | 28823.00 | Target | 800
2026-10-30 07:26:02 | -1 | 1 | 28838.75 | 07:41:42 | 28798.75 | Target | 800
2026-11-06 02:08:02 | -1 | 1 | 26906.00 | 02:18:05 | 26935.75 | Stop | -595
2026-11-06 08:26:02 | +1 | 1 | 27142.00 | 08:29:20 | 27182.00 | Target | 800
2026-11-09 02:46:02 | -1 | 2 | 26807.50 | 02:47:08 | 26767.50 | Target | 1600
2026-11-10 07:30:02 | -1 | 1 | 27908.00 | 08:15:34 | 27868.00 | Target | 800
```
### TRADE LIST EXT15TR50 x2 (exact engine set TL3_EXG_KG3_LNG03_ext15tr50_TG / TL3_FW2_R490_LO_LNG03_ext15tr50_x2_TG; London layers on; gross $ before the $4.84/lot fee)
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 02:34:02 | +1 | 1 | 29023.75 | 02:47:04 | 28993.00 | Stop | -615
2026-10-30 05:16:02 | -1 | 1 | 28948.00 | 05:32:25 | 28934.75 | Stop | 265
2026-10-30 06:02:02 | -1 | 1 | 28863.00 | 07:07:03 | 28843.50 | Stop | 390
2026-10-30 07:26:02 | -1 | 1 | 28838.75 | 07:43:44 | 28778.75 | Target | 1200
2026-11-06 02:08:02 | -1 | 1 | 26906.00 | 02:18:05 | 26935.75 | Stop | -595
2026-11-06 08:26:02 | +1 | 1 | 27142.00 | 08:30:01 | 27163.75 | UWTime | 435
2026-11-09 02:46:02 | -1 | 2 | 26807.50 | 02:47:51 | 26780.25 | Stop | 1090
2026-11-10 07:30:02 | -1 | 1 | 27908.00 | 07:36:36 | 27907.75 | Stop | 5
```

(trades: the exact engine's own, with its layers; fills = first print at / after the stamped time plus the measured adverse slip; the ALL-PASS signals marked '-' (e.g. 30 Oct 07:40, 6 Nov 02:14) were skipped because a position was open or the cooldown had not passed.)

## CODE (verbatim; research copy of the files under code/)
### th_ls/ls_mgr.py (the manager of both forms; verbatim, whole file)
```python
"""ls_mgr.py (W-SUNDAY-LS): LANDSCAPE exit manager for dx_algo (Josh 27 Nov 16:25Z: every trade starts with its own STOP and NO fixed target; the profit-side exit comes from the CURRENT landscape).
Manager of the existing hook th_dynexit/dx_algo (events tgt_pts = NaN -> no target; the book's own stop is the only resting order; live loss-side Trade Health, lots, layers, other books = live as run).
params (all thresholds fixed BEFORE scoring, autopilot/SUNDAY_LANDSCAPE.md):
  rr      book target / stop ratio (old fixed bracket T0/S0), arm points are fractions of the OLD target distance (a x rr in risk units)
  gb      [a, keep]: give-back cap = dx_algo 'peaklock' action: once best open profit >= a x old target distance the resting stop keeps `keep` of the peak (ratchet)
  tr      [a, k_R]: chandelier trail k_R x risk0 behind the best once best >= a x old target distance
  xi      dict(k, mode in all|tight|ext, arm, keep, leaders, extras): other instruments turn against a WINNING trade (moves since 5 min, in sigma, ES RTY YM +- extras: ZN ZB 6J 6E NKD CL GC): all = leave at market, tight = stop to keep `keep` of the peak, ext = like all but needs >= 1 extra instrument beyond kx sigma against
  rg      dict(f): range used: (today high - low so far incl. the trade) / the session forecast range (uw_range_forecast K_U, ln-range -> points at the entry price) >= f while the trade is in profit -> leave at market; no forecast for the day = rule off
  lv      dict(col, mode in take|part, runner): landscape level ahead (per-entry first level at or beyond m x old target distance: PD / SESS / OPEN / IB / VWAP / PIV / FIB / POC / round 100); take = resting limit target at the level (action release), part = sell half at the level then trail the runner k_R = runner
Every rule at most once per trade; the order inside a second: give-back cap, trail, level, range, cross-instrument."""
import sys, numpy as np, pandas as pd
NS = 10 ** 9
sys.path.insert(0, 'code/th_dync')
import algo_xi as AX
AX.COL.update({'6E': '6E_c', 'CL': 'CL_last', 'GC': 'GC_last'})
IDX = ['ES', 'RTY', 'YM']
class LS(AX.XI):
    _RF = {}; _LV = {}
    def __init__(s, tag, p):
        s.q = dict(rr=1.0, gb=None, tr=None, xi=None, rg=None, lv=None, sess='NY', dec_s=15, rf='/mnt/l2/l2vast/_dynexit/uw_range_forecast.parquet'); s.q.update(p or {})
        super().__init__(tag, dict(dec_s=s.q['dec_s'])); s.H = {}
    def _rng(s, ent_sec):
        f = s.q['rf']
        if f not in LS._RF: LS._RF[f] = pd.read_parquet(f).set_index('date')
        d = LS._RF[f]; et = pd.Timestamp(int(ent_sec), unit='s', tz='UTC').tz_convert('America/New_York')
        day = (et + pd.Timedelta(hours=6)).date() if s.q['sess'] == 'AS' else et.date()
        col = {'AS': 'AS_U', 'LO': 'LO_U', 'NY': 'NY_U', 'NP': 'NP_U'}[s.q['sess']]
        k = str(day)
        if k not in d.index: return np.nan
        v = d.at[k, col]
        return float(np.expm1(v)) if v == v else np.nan
    def _lvl(s, ent_sec, side, col):
        f = s.q['lvf']
        if f not in LS._LV:
            e = pd.read_parquet(f); LS._LV[f] = (e.ts.values.astype(np.int64), e.side.values.astype(np.int64), {c: e[c].values.astype(float) for c in e.columns if c not in ('ts', 'side')})
        et, es, cols = LS._LV[f]; j = int(np.searchsorted(et, ent_sec, side='right')) - 1
        while j >= 0 and ent_sec - et[j] <= 600:
            if es[j] == side: return float(cols[col][j])
            j -= 1
        return np.nan
    def decide(s, st, F):
        q = s.q; side = st['side']; sec = int(st['sec']); rk = st['risk0']; best = st['best_R']; oR = st['openR']; ent = sec - int(st['mins'] * 60); key = ent
        H = s.H.setdefault(key, dict(done=set()))
        if len(s.H) > 40:
            for k in sorted(s.H)[:-10]: del s.H[k]
        rr = q['rr']; D = H['done']
        if q.get('cutat') and 'cutat' not in D and st['mins'] >= q['cutat'][0]:
            D.add('cutat')      # loss side (row 4): ONE check N min after the fill: open R <= -x -> leave at market (same rule as dx_multi cutat)
            if oR <= -q['cutat'][1]: return dict(action='all', rule='cutat', reason='%.0f min in, open %.2f R' % (st['mins'], oR))
        if q.get('stuck') and 'stuck' not in D and st['mins'] >= q['stuck'][0]:
            D.add('stuck')      # loss side (row 4): N min in, best open profit < x R and under water now -> leave at market (same rule as dx_multi stuck)
            if best < q['stuck'][1] and oR < 0: return dict(action='all', rule='stuck', reason='%.0f min in, best %.2f R, open %.2f R' % (st['mins'], best, oR))
        if q['gb'] and 'gb' not in D: D.add('gb'); return dict(action='peaklock', arm_R=q['gb'][0] * rr, keep=q['gb'][1], rule='gb')
        if q['tr'] and 'tr' not in D and best >= q['tr'][0] * rr: D.add('tr'); return dict(action='trail', k_R=q['tr'][1], rule='tr')
        lv = q['lv']
        if lv and 'lv' not in D:
            D.add('lv'); d_ = s._lvl(ent, side, lv['col']); H['lvd'] = d_
            if d_ == d_ and d_ > 0.25:
                px_ = st['entry'] + side * d_
                if lv['mode'] == 'take': return dict(action='release', tgt_px=px_, rule='lv_take')
                if st['pos'] >= 2: return dict(action='part_at', px=px_, qty=max(1, st['pos'] // 2), rule='lv_part')
        if lv and lv['mode'] == 'part' and st['parted'] > 0 and 'lvtr' not in D: D.add('lvtr'); return dict(action='trail', k_R=lv['runner'], rule='lv_runner')
        rg = q['rg']
        if rg and 'rg' not in D:
            if 'rgR' not in H:
                r_ = s._rng(ent); H['rgR'] = r_ * st['entry'] if r_ == r_ else np.nan; H['sh'] = s._lvl(ent, side, 'SH'); H['sl'] = s._lvl(ent, side, 'SL'); H['pmax'] = H['pmin'] = st['px']
            H['pmax'] = max(H['pmax'], st['px']); H['pmin'] = min(H['pmin'], st['px'])
            if H['rgR'] == H['rgR'] and H['sh'] == H['sh'] and H['sl'] == H['sl'] and oR > 0:
                used = (max(H['sh'], H['pmax']) - min(H['sl'], H['pmin'])) / H['rgR']      # range used so far today (day high - low incl. this trade's prices) / the session's forecast range
                if used >= rg['f']: D.add('rg'); return dict(action='all', rule='rg_take', reason='range used %.2f >= %.2f of the forecast' % (used, rg['f']))
        xi = q['xi']
        if xi and 'xi' not in D and oR > 0 and best >= xi['arm'] * rr and sec - s.last.get(key, -10 ** 9) >= q['dec_s']:
            s.last[key] = sec; saveF = F.now
            try:
                mv = [s._move(F, n, side, sec - 300, sec, sec) for n in xi.get('leaders', IDX) if n in F.f]; mv = [v for v in mv if v == v]
                if len(mv) >= 2 and all(v <= -xi['k'] for v in mv):
                    ok = True
                    if xi['mode'] == 'ext':
                        ex = [n for n, sg in xi['extras'].items() if n in F.f and (lambda v: v == v and sg * v <= -1.0)(s._move(F, n, side, sec - 300, sec, sec))]
                        ok = bool(ex)
                    if ok:
                        D.add('xi')
                        if xi['mode'] == 'tight': return dict(action='tighten', to_R=max(xi['keep'] * best, 0.0), rule='xi_tight', reason='leaders %s sigma against' % [round(v, 1) for v in mv])
                        return dict(action='all', rule='xi_all', reason='leaders %s sigma against while %.2f R up' % ([round(v, 1) for v in mv], oR))
            finally: F.now = saveF
        return dict(action='hold')

```
### th_grid/triggers_c/defs.py: spec machinery + tape_run spec (verbatim lines 1-20 and 296-304)
```python
"""triggers_c/defs.py - specs of the W-GRIDC trigger modules (families 'book' = A order book, 'tape' = B tape/order flow). install(globals(), key) turns a spec into a harness module.
Conventions: raw x is SIGNED, + = bullish by the 'natural' reading stated per module; variant tokens: 'follow' = trade in the direction of the reading, 'fade' = opposite; '*_native' = lookbacks in CLOCK SECONDS
(converted with the median seconds-per-bar of the first 2000 bars; no signals before that). Every spec lists NEED = what D7 must have live to compute it as tested."""
import numpy as np
from triggers_c.core import *

SPECS = {}
def spec(key, family, need, mode, grid, axes, cols=None, doc=''):
    def deco(fn):
        SPECS[key] = dict(family=family, name=key.split('_', 1)[1], need=need, raw=fn, mode=mode, grid=grid, axes=axes, cols=cols, doc=doc or (fn.__doc__ or ''))
        return fn
    return deco
def install(globs, key):
    s = SPECS[key]; g = s['grid']
    if s['mode'] == 'MIX': s = dict(s, mode=_mode_for_mix)
    first = next(iter(g)); d = dict(g[first][0], variant=first)
    make(globs, s['family'], s['name'], s['need'], s['raw'], s['mode'], g, d, s['axes'], s['cols'], s['doc'])
def FN(variants, **axes): return G(variants, **axes)
Z3 = (1.0, 1.5, 2.0); L3 = (50, 100, 200); LN3 = (900, 1800, 3600)
def zgrid(base):
...
def _g_run():
    g = {}
    for fd in ('follow', 'fade'):
        g['run_' + fd] = [dict(thr=t) for t in (6, 10, 16, 25)]
        g['runv_' + fd] = [dict(thr=t) for t in (15, 30, 60, 100)]
    return g
@spec('tape_run', 'tape', 'tape with aggressor side per print', 'abs', _g_run(), ('thr',),
      doc='aggressor run length: signed count (run) / contracts (runv) of the consecutive same-aggressor prints at the end of the bar (bar-local)')
def _run(c): return F_(c, 't_run_end') if c.p['variant'].startswith('run_') else F_(c, 't_run_vol')
```
### th_grid/triggers_c/core.py (verbatim, whole file: feature loader, thr_signal, emit, make)
```python
"""triggers_c/core.py - W-GRIDC shared machinery: feature-store alignment + signal pipeline (EDGE events only, long and short).
TIMESTAMP RULE: book features at a bar close use only book records with ts_recv <= the bar's known_ts (featc.py); fills (harness) = first tape print after known_ts + 1 s.
No look-ahead in this file either: every rolling statistic at bar i uses bars <= i; the harness causality test passes by construction (checked in test_core.py).
D7 live need per trigger: NEED dict in each module: 'none' (bar columns only), 'L2' (10-level depth via the live feed), 'L1', 'MBO' (order-by-order), 'tape' (prints with aggressor side).
"""
import os, sys, glob, time
import numpy as np, pandas as pd
_C = os.path.dirname(os.path.dirname(os.path.dirname(os.path.realpath(__file__))))
if _C not in sys.path: sys.path.insert(0, _C)
from th_swap import iface
STORE = '/mnt/l2/l2vast/_bars/feat_c/'
_cache = {}; _colcache = {}
def _load_keys(row):
    """sorted key arrays of a row's store (sess_id*100000+bidx), known_ts, and the file/order bookkeeping; the store must be COMPLETE (marker written by mark_complete.py)"""
    if row in _cache: return _cache[row]
    if not os.path.exists(STORE + row + '/COMPLETE'): raise FileNotFoundError('feature store for row %s is missing or incomplete (no COMPLETE marker)' % row)
    fs = sorted(glob.glob(STORE + row + '/??????.parquet'))
    d = pd.concat([pd.read_parquet(f, columns=['sess_id', 'bidx', 'known_ts']) for f in fs], ignore_index=True)
    key = d['sess_id'].values.astype(np.int64) * 100000 + d['bidx'].values.astype(np.int64)
    o = np.argsort(key, kind='stable')
    if len(_cache) >= 3: _cache.pop(next(iter(_cache)))
    _cache[row] = (key[o], d['known_ts'].values[o], o, fs); return _cache[row]
def _col(row, c):
    k = (row, c)
    if k in _colcache: return _colcache[k]
    key_s, kt, o, fs = _load_keys(row)
    v = np.concatenate([pd.read_parquet(f, columns=[c])[c].to_numpy() for f in fs])[o]
    if len(_colcache) >= 48: _colcache.pop(next(iter(_colcache)))
    _colcache[k] = v; return v

class Feat(dict):
    """lazy column dict aligned positionally to the bars frame: F['b_imb5'] -> float64 array (NaN where the store has no matching row)"""
    def __init__(s, row, pos, ok): super().__init__(); s.row = row; s.pos = pos; s.ok = ok; dict.__setitem__(s, '_ok', ok)
    def __missing__(s, c):
        v = _col(s.row, c)[s.pos].astype(np.float64); v[~s.ok] = np.nan; dict.__setitem__(s, c, v); return v

def feats(bars, cols=None):
    """lazy feature dict aligned positionally to `bars`. Alignment key = (sess_id, bidx); bidx = bars['bidx'] if present else position within sess_id.
    Verified against known_ts: rows whose stored known_ts != bars t_close are NaN (never silently misaligned)."""
    row = bars.attrs.get('row')
    if row in ('time_5', 'renko_5') and not os.path.exists(STORE + row + '/COMPLETE'): return _synth(bars, cols)   # check_trigger.py synthetic bars only
    key_s, kt, o, fs = _load_keys(row)
    b = iface.as_arrays(bars); sid = np.asarray(b['sess_id'], np.int64)
    if 'bidx' in b: bidx = np.asarray(b['bidx'], np.int64)
    else:
        chg = np.r_[True, sid[1:] != sid[:-1]]; start = np.maximum.accumulate(np.where(chg, np.arange(len(sid)), 0)); bidx = np.arange(len(sid)) - start
    k = sid * 100000 + bidx; pos = np.minimum(np.searchsorted(key_s, k), len(key_s) - 1)
    ok = (key_s[pos] == k) & (kt[pos] == b['t_close'])
    return Feat(row, pos, ok)

_SC = dict(b_imb=1.0, b_micro=1.0, b_pslope=0.3, b_dwm=2.0, b_spr=3.0, b_dep=60.0, b_deprel=1.0, b_w=4.0, b_add=2500., b_canc=2200., b_lc=1700., b_q=1.0, b_bs0=8., b_as0=8., b_ofi=300., b_ice=1.5, b_sw=4., b_t=1., t_blk=30., t_msz=1.3, t_p1=.8, t_big=.03, t_run=8., f_stk=3., f_hi=3., f_lo=3., t_poc=.5, t_w=1.)
def _synth(bars, cols):
    """deterministic pseudo-features that depend ONLY on the bar's own t_close (so causality tests are meaningful); used only for check_trigger synthetic rows"""
    sys.path.insert(0, os.path.dirname(os.path.realpath(__file__))); import featc
    tc = np.asarray(bars['t_close'], np.int64); out = {}
    for j, c in enumerate(featc.FCOLS):
        sc = next((v for k, v in _SC.items() if c.startswith(k)), 1.0)
        u = (((tc // 1000 + 7919 * (j + 1)) * 2654435761) % 4294967296) / 4294967296.0
        v = (u - 0.5) * 2 * sc; out[c] = np.abs(v) if c.startswith(('b_dep', 'b_add', 'b_canc', 'b_lc', 'b_bs0', 'b_as0', 'b_w', 'f_', 't_msz', 't_p1', 't_big', 't_poc', 't_blk10_n', 't_blk25_n')) else v
    out['_ok'] = np.ones(len(tc), bool); return out

# ------------------------------------------------------------------ small causal helpers
def ema(x, n):
    x = np.asarray(x, np.float64)
    if n <= 1: return x.copy()
    y = pd.Series(x).ewm(span=n, adjust=False, ignore_na=True).mean().to_numpy().copy()
    y[~np.isfinite(x)] = np.nan; return y
def rstd(x, L): return pd.Series(x).rolling(int(L), min_periods=max(5, int(L) // 3)).std().to_numpy()
def rmean(x, L): return pd.Series(x).rolling(int(L), min_periods=max(5, int(L) // 3)).mean().to_numpy()
def rmed(x, L): return pd.Series(x).rolling(int(L), min_periods=max(5, int(L) // 3)).median().to_numpy()
def rsum(x, L): return pd.Series(x).rolling(int(L), min_periods=int(L)).sum().to_numpy()
def rmax(x, L): return pd.Series(x).rolling(int(L), min_periods=int(L)).max().to_numpy()
def rmin(x, L): return pd.Series(x).rolling(int(L), min_periods=int(L)).min().to_numpy()
def prev(x, k=1): y = np.full(len(x), np.nan); y[k:] = x[:-k] if k else x; return y
def edge(c):
    c = np.asarray(c, bool); p = np.r_[False, c[:-1]]; return c & ~p

def native_len(bars, sec, warm=2000):
    """clock seconds -> bars using the median seconds-per-bar of the FIRST `warm` bars (causal after warm-up; signals suppressed before bar `warm`). Returns (L, start)."""
    b = iface.as_arrays(bars); tc = b['t_close']; n = len(tc)
    spb = np.asarray(bars['spb'], float) if 'spb' in getattr(bars, 'columns', []) else np.r_[np.nan, np.diff(tc) / 1e9]
    m = min(n, warm); s = spb[:m]; s = s[np.isfinite(s) & (s > 1e-3)]; med = float(np.median(s)) if len(s) else 1.0
    fam = (getattr(bars, 'attrs', None) or {}).get('family', 'time')
    if fam == 'time': return max(1, int(round(sec / med))), 0
    return max(1, int(round(sec / med))), m

class Ctx:
    """per-call context: arrays + features + native settings"""
    def __init__(s, bars, p, need_feats=True, cols=None):
        s.b = iface.as_arrays(bars); s.bars = bars; s.p = p; s.n = len(s.b['c']); s.native = 'native' in p['variant']
        s.sign = -1.0 if 'fade' in p['variant'] else 1.0
        s.F = feats(bars, cols) if need_feats else {}
        s.start = 0
        s.attrs = getattr(bars, 'attrs', None) or {}
    def L(s, key):
        """lookback in bars: p[key] (plain variants) or p[key] read as CLOCK SECONDS and converted with the median seconds-per-bar of the first 2000 bars (variants named *_native)"""
        if s.native:
            n, st = native_len(s.bars, s.p[key]); s.start = max(s.start, st); return n
        return int(s.p[key])
    def v(s): return np.asarray(s.b['v'], float)
    def dlt(s): return np.asarray(s.b['dlt'], float)

def emit(ctx, long_, short_):
    """long_/short_ boolean arrays (level true) -> EDGE events -> iface frame; fade sign swaps; part==1 bars and warm-up dropped."""
    if ctx.sign < 0: long_, short_ = short_, long_
    L = edge(long_); S = edge(short_)
    if ctx.start: L[:ctx.start] = False; S[:ctx.start] = False
    if 'part' in ctx.bars.columns if hasattr(ctx.bars, 'columns') else False:
        pt = np.asarray(ctx.bars['part']) == 1; L &= ~pt; S &= ~pt
    iL = np.flatnonzero(L); iS = np.flatnonzero(S)
    idx = np.r_[iL, iS]; side = np.r_[np.ones(len(iL), np.int8), -np.ones(len(iS), np.int8)]
    o = np.argsort(idx, kind='stable'); idx = idx[o]; side = side[o]
    # a bar cannot be both long and short
    if len(idx) > 1:
        dup = np.r_[False, idx[1:] == idx[:-1]]; both = dup | np.r_[dup[1:], False]; idx = idx[~both]; side = side[~both]
    fr = iface.out_frame(side, idx, ctx.b['t_close'])
    if ctx.F is not None and hasattr(ctx.F, 'row') and len(idx):     # per-signal wall_px (exit-family contract): nearest own-book wall behind the entry (>= 3 x median level size), absolute points; bar close used as the touch proxy
        try:
            c = np.asarray(ctx.b['c'], float)[idx]; wB = ctx.F['b_wB_r'][idx]; wA = ctx.F['b_wA_r'][idx]; dB = ctx.F['b_wB_d'][idx]; dA = ctx.F['b_wA_d'][idx]
            with np.errstate(invalid='ignore'):
                fr['wall_px'] = np.where(side > 0, np.where(wB >= 3, c - 0.25 * dB, np.nan), np.where(wA >= 3, c + 0.25 * dA, np.nan))
        except Exception: pass
    return fr

def thr_signal(ctx, x, mode):
    """x = signed per-bar value (+ bullish). mode 'abs': threshold p['thr'] on the (EMA-smoothed) value; 'z': value / rolling std (p['L'] bars (clock seconds in *_native variants)) >= p['z'].
    smoothing: p['sm'] bars (seconds in *_native variants). Returns (long_, short_) level-true booleans BEFORE fade handling."""
    p = ctx.p
    sm = ctx.L('sm') if 'sm' in p else 1
    xs = ema(x, sm) if sm > 1 else x
    if mode == 'abs':
        thr = p['thr']; y = xs
    else:
        L = ctx.L('L'); sd = rstd(xs, L); y = xs / np.where(sd > 0, sd, np.nan); thr = p['z']
    with np.errstate(invalid='ignore'):
        return y >= thr, y <= -thr

def make(globs, family, name, need, raw, mode, grid, defaults, axes, cols=None, doc=''):
    """installs FAMILY NAME DEFAULTS GRID GRID_AXES NEED signal_fn into the calling module's globals. raw(ctx) -> x (signed) for mode abs/z; or mode 'bool' where raw(ctx) -> (long_, short_)."""
    def signal_fn(bars, params):
        ctx = Ctx(bars, params, need_feats=(cols != []), cols=cols)
        md = mode(ctx) if callable(mode) else mode
        if md == 'bool': l, s = raw(ctx)
        else: l, s = thr_signal(ctx, raw(ctx), md)
        return emit(ctx, np.asarray(l, bool), np.asarray(s, bool))
    globs.update(FAMILY=family, NAME=name, NEED=need, DEFAULTS=defaults, GRID=grid, GRID_AXES=axes, signal_fn=signal_fn, __doc__=doc)

def G(variants, **axes):
    """grid builder: variants = list of names; axes = param name -> list; Cartesian product in axis order (first axis slowest) -> {variant: [dict...]}"""
    import itertools
    keys = list(axes); out = {}
    for v in variants: out[v] = [dict(zip(keys, c)) for c in itertools.product(*[axes[k] for k in keys])]
    return out

```
### th_grid/triggers_c/featc.py tape kernel (verbatim: column list, F16 clip, the per-bar numba kernel that computes t_run_end / t_run_vol / t_run_max, pack_f16)
```python
             'b_swdn', 'b_swup', 'b_swmdn', 'b_swmup', 'b_swvdn', 'b_swvup', 'b_swrdn', 'b_swrup']
TAPE_COLS = ['t_blk10_dlt', 't_blk10_n', 't_blk25_dlt', 't_blk25_n', 't_msz', 't_p1', 't_big', 't_run_end', 't_run_vol', 't_run_max',
             'f_stkb3', 'f_stks3', 'f_stkb5', 'f_stks5', 'f_hi_bid', 'f_hi_ask', 'f_lo_bid', 'f_lo_ask', 't_poc', 't_wlo', 't_whi']
FCOLS = BOOK_COLS + TAPE_COLS
...
def _bar_kernel(gs, ge, ws_i, we_i, t0i, t1i, pt0, pt1, ppx, psz, pside, bpx, bsz, apx, asz, out_wall, out_tape):
    """gs/ge: grid record index at window start/end (-1 = none). ws_i/we_i: print index range (ws_i, we_i] for window extremes; t0i..t1i: print index range [t0i, t1i) of the bar's own prints."""
    n = gs.shape[0]
    for i in range(n):
        out_wall[i, :] = np.nan
        if gs[i] >= 0 and ge[i] >= 0:
            lo = 1 << 30; hi = -(1 << 30)
            for k in range(ws_i[i], we_i[i]):
                if ppx[k] < lo: lo = ppx[k]
                if ppx[k] > hi: hi = ppx[k]
            if we_i[i] <= ws_i[i]:
                lo = bpx[ge[i], 0]; hi = apx[ge[i], 0]
            nb_, pb_ = _wall_one(0, gs[i], ge[i], lo, hi, bpx, bsz, apx, asz); na_, pa_ = _wall_one(1, gs[i], ge[i], lo, hi, bpx, bsz, apx, asz)
            out_wall[i, 0] = nb_; out_wall[i, 1] = pb_; out_wall[i, 2] = na_; out_wall[i, 3] = pa_
            out_wall[i, 4] = lo; out_wall[i, 5] = hi
            # sweep = prints sharing one exchange timestamp and one aggressor side (one aggressive order walking the book); span in ticks
            cdn = 0.0; cup = 0.0; mdn = 0.0; mup = 0.0; vdn = 0.0; vup = 0.0
            k = ws_i[i]; e = we_i[i]
            while k < e:
                j = k; gmin = ppx[k]; gmax = ppx[k]; gv = 0.0
                while j < e and pt0[j] == pt0[k] and pside[j] == pside[k]:
                    if ppx[j] < gmin: gmin = ppx[j]
                    if ppx[j] > gmax: gmax = ppx[j]
                    gv += psz[j]; j += 1
                span = gmax - gmin
                if pside[k] == 65:
                    if span >= 3: cdn += 1
                    if span > mdn: mdn = span; vdn = gv
                elif pside[k] == 66:
                    if span >= 3: cup += 1
                    if span > mup: mup = span; vup = gv
                k = j
            out_wall[i, 6] = cdn; out_wall[i, 7] = cup; out_wall[i, 8] = mdn; out_wall[i, 9] = mup; out_wall[i, 10] = vdn; out_wall[i, 11] = vup
        # tape
        out_tape[i, :] = np.nan
        a = t0i[i]; b = t1i[i]
        if b <= a: continue
        n10 = 0.0; d10 = 0.0; n25 = 0.0; d25 = 0.0; tot = 0.0; ones = 0.0; big = 0.0
        run = 0; runv = 0.0; runmax = 0; lastside = 0; lo = 1 << 30; hi = -(1 << 30)
        for k in range(a, b):
            s = psz[k]; sd = pside[k]; sg = 1 if sd == 66 else (-1 if sd == 65 else 0)
            tot += s
            if s == 1: ones += 1
            if s >= 10:
                big += s; n10 += 1; d10 += sg * s
            if s >= 25:
                n25 += 1; d25 += sg * s
            if sg != 0:
                if sg == lastside: run += 1; runv += s
                else: run = 1; runv = s; lastside = sg
                if run > abs(runmax): runmax = run * sg
            if ppx[k] < lo: lo = ppx[k]
            if ppx[k] > hi: hi = ppx[k]
        cnt = b - a
        out_tape[i, 0] = d10; out_tape[i, 1] = n10; out_tape[i, 2] = d25; out_tape[i, 3] = n25
        out_tape[i, 4] = tot / cnt; out_tape[i, 5] = ones / cnt; out_tape[i, 6] = big / max(tot, 1.0)
        out_tape[i, 7] = run * lastside; out_tape[i, 8] = runv * lastside; out_tape[i, 9] = runmax
        # footprint (range <= 400 ticks)
        rng = hi - lo + 1
        if rng > 400 or rng < 1: continue
        bv = np.zeros(rng + 2); av = np.zeros(rng + 2)   # index = px-lo+1 ; bv = sell-aggressor volume (hits bid), av = buy-aggressor volume
        for k in range(a, b):
            sd = pside[k]; j = ppx[k] - lo + 1
            if sd == 66: av[j] += psz[k]
            elif sd == 65: bv[j] += psz[k]
            else:
                bv[j] += 0.5 * psz[k]; av[j] += 0.5 * psz[k]
        for ri in range(2):
            R = 3.0 if ri == 0 else 5.0
            sb = 0; ss = 0; cb_ = 0; cs_ = 0
            for j in range(1, rng + 1):
                # buy imbalance: ask vol here vs bid vol one tick below; sell imbalance: bid vol here vs ask vol one tick above
                if av[j] >= 1 and av[j] >= R * max(bv[j - 1], 0.0) and av[j] > 0 and (bv[j - 1] > 0 or av[j] >= 3): cb_ += 1
                else: cb_ = 0
                if bv[j] >= 1 and bv[j] >= R * max(av[j + 1], 0.0) and (av[j + 1] > 0 or bv[j] >= 3): cs_ += 1
                else: cs_ = 0
                if cb_ > sb: sb = cb_
                if cs_ > ss: ss = cs_
            out_tape[i, 10 + 2 * ri] = sb; out_tape[i, 11 + 2 * ri] = ss
        out_tape[i, 14] = bv[rng]; out_tape[i, 15] = av[rng]; out_tape[i, 16] = bv[1]; out_tape[i, 17] = av[1]
        pm = 0.0; pj = 1
        for j in range(1, rng + 1):
            v = av[j] + bv[j]
            if v > pm: pm = v; pj = j
        out_tape[i, 18] = (pj - 1) / max(rng - 1, 1)
        out_tape[i, 19] = lo; out_tape[i, 20] = hi

...
def pack_f16(R):
    out = {}
    for c in FCOLS:
        v = np.asarray(R[c], dtype=np.float64); out[c] = np.clip(v, -F16, F16).astype(np.float16)
    return out
```
`t_run_vol` of a bar = (signed) CONTRACTS of the run of consecutive same-aggressor prints AT THE END of the bar (bar-local), times the aggressor side of the last print: > 0 = a buy-aggressor run; runv_fade with thr 15: the trigger fires when |t_run_vol| >= 15 contracts (edge: the first bar where the condition becomes true), side = AGAINST the run (fade): after a >= 15-contract sell run the signal is BUY, after a buy run SELL; `abs` mode (core.thr_signal below / above verbatim). Features stored as float16, clip +-60000.

## GENERIC V3 APPENDIX (generated by code/hf/ko_pack2.py pack 300 for this cell: bar builder time_bars verbatim, trigger shim, every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_2, 639025 bars, row first bar 2023-04-02 18:02:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_tape_run_runv_fade_35511_both_WITH; filter set ema100+B_heikin; mask 262146)
- last PASS signal bar of this run = 638752 (2026-11-13 07:56:00 ET); base signals in eligible Asia bars 3083, pass 998 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNG03: row time_m_2, trigger trig_tape_run / runv_fade / {"thr": 15}, filter set ema100+B_heikin
#### BAR ROW time_m_2 (session-first-trade anchored buckets; th_bars/build_month.py time_bars, verbatim)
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
- time_m_2 = 2-minute buckets anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/period)), a bar exists only if it has a print, known at the bucket end, last truncated bucket of a session = part 1 (never a signal bar).
#### Trigger: trig_tape_run variant runv_fade {"thr": 15} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_tape_run.py and helpers (verbatim)
# W-GRIDC shim: implementation in triggers_c/defs.py (spec tape_run). Features: /mnt/l2/l2vast/_bars/feat_c/<row>/ (triggers_c/featc.py).
import os, sys
_H = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, _H); sys.path.insert(0, os.path.dirname(_H))
from triggers_c.defs import install
install(globals(), 'tape_run')

```
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_heikin.py (verbatim)
"""Heikin-Ashi colour: run = N consecutive same-colour HA candles (event on the Nth bar of a run), flip_after_run = first opposite-colour candle after a run of >= N; each + _native. W-GRIDA.
keys: len (=N candles), width (min HA body in vol units for a candle to set its colour; smaller bodies carry the previous colour)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "heikin"
DEFAULTS = dict(variant="run", len=3, width=0.0)
GRID = {"run": [dict(len=n, width=w) for n in (2, 3, 4, 5) for w in (0.0, 0.1, 0.25)],
        "flip_after_run": [dict(len=n, width=w) for n in (2, 3, 4, 6, 8) for w in (0.0, 0.1, 0.25)]}
GRID["run_native"] = [dict(p) for p in GRID["run"]]; GRID["flip_after_run_native"] = [dict(p) for p in GRID["flip_after_run"]]
GRID_AXES = ("len", "width")
def _ev(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; w = float(params["width"])
    thr = w * tc.vol(bars, b, v, 14) if w > 0 else np.zeros(len(b["c"]))
    col = tc.ha_colour(b["o"], b["h"], b["l"], b["c"], thr)
    return b, tc.run_events(col, int(params["len"]), v.startswith("flip"))
def state_fn(bars, params): return _ev(bars, params)[1][0]
def signal_fn(bars, params):
    b, (st, ev) = _ev(bars, params); return ind.to_frame(ev == 1, ev == -1, b["t_close"])

# ind.to_frame (verbatim)
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
# trend_common.ha_colour (verbatim)
@nb.njit(cache=True)
def ha_colour(o, h, l, c, thr):
    """Heikin-Ashi colour stream with hysteresis: colour = sign(hac-hao) if |body| >= thr[i] else carry previous (0 at start / NaN thr -> 0 carry)."""
    n = len(o); col = np.zeros(n, np.int8); ho = (o[0] + c[0]) / 2.0; pc_ = (o[0] + h[0] + l[0] + c[0]) / 4.0; cur = 0
    for i in range(n):
        hc = (o[i] + h[i] + l[i] + c[i]) / 4.0
        if i > 0: ho = (ho + pc_) / 2.0
        pc_ = hc; b = hc - ho
        if not np.isnan(thr[i]) and abs(b) >= thr[i] and b != 0.0: cur = 1 if b > 0 else -1
        col[i] = cur
    return col
# trend_common.run_events (verbatim)
@nb.njit(cache=True)
def run_events(col, N, after_run):
    """returns state array (+1/-1/0, held from last event) and event flags.
    after_run=False: event when colour has held N consecutive bars (run length == N), colour after a change.
    after_run=True : event on the first bar of a new colour when the previous run was >= N."""
    n = len(col); st = np.zeros(n, np.int8); ev = np.zeros(n, np.int8); r = 0; cur = 0
    for i in range(n):
        if i == 0 or col[i] == col[i - 1]: r += 1
        else:
            if after_run and col[i - 1] != 0 and r >= N and col[i] != 0: ev[i] = col[i]
            r = 1
        if (not after_run) and r == N and col[i] != 0: ev[i] = col[i]
        if ev[i] != 0: cur = ev[i]
        st[i] = cur
    return st, ev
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 18. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_heikin | module side | trade side | bits (word & mask == mask) L,S
638693 | 2026-11-13 05:58:00 | 28384.25 | 28405.50 | 28382.25 | 28398.25 | 465 | 75 | 0 | 28408.14 | 28342.56 | 14.225 | 17.424 | 22.696 | 0.816 | 0.627 | 1 | 0 | 0 | L1S0
638694 | 2026-11-13 06:00:00 | 28398.00 | 28401.50 | 28393.25 | 28396.00 | 193 | -7 | 0 | 28408.12 | 28343.62 | 13.798 | 17.332 | 22.678 | 0.796 | 0.608 | 1 | 0 | 0 | L1S0
638695 | 2026-11-13 06:02:00 | 28394.50 | 28405.50 | 28389.00 | 28399.25 | 331 | 41 | 0 | 28408.09 | 28344.72 | 13.991 | 17.324 | 22.670 | 0.808 | 0.617 | 1 | 0 | 0 | L1S0
638696 | 2026-11-13 06:04:00 | 28398.25 | 28401.00 | 28389.25 | 28397.00 | 192 | 2 | 0 | 28408.07 | 28345.76 | 13.831 | 17.268 | 22.657 | 0.801 | 0.610 | 1 | 0 | 0 | L1S0
638697 | 2026-11-13 06:06:00 | 28399.00 | 28402.50 | 28393.50 | 28398.25 | 135 | -17 | 0 | 28408.06 | 28346.80 | 13.486 | 17.185 | 22.640 | 0.785 | 0.596 | 1 | 0 | 0 | L1S0
638698 | 2026-11-13 06:08:00 | 28398.00 | 28439.00 | 28395.00 | 28428.00 | 696 | 158 | 0 | 28408.14 | 28348.40 | 15.665 | 17.453 | 22.666 | 0.898 | 0.691 | 1 | 0 | 0 | L1S0
638699 | 2026-11-13 06:10:00 | 28426.75 | 28429.75 | 28414.75 | 28418.75 | 328 | -22 | 0 | 28408.17 | 28349.80 | 15.618 | 17.429 | 22.657 | 0.896 | 0.689 | 1 | 0 | 0 | L1S0
638700 | 2026-11-13 06:12:00 | 28418.00 | 28421.25 | 28403.00 | 28408.25 | 370 | -24 | 0 | 28408.18 | 28350.95 | 15.806 | 17.437 | 22.651 | 0.906 | 0.698 | 1 | 0 | 0 | L1S0
638701 | 2026-11-13 06:14:00 | 28408.50 | 28414.75 | 28401.00 | 28402.50 | 288 | 30 | 0 | 28408.18 | 28351.98 | 15.659 | 17.400 | 22.640 | 0.900 | 0.692 | 1 | 0 | 0 | L1S0
638702 | 2026-11-13 06:16:00 | 28402.00 | 28418.25 | 28396.75 | 28415.50 | 245 | 3 | 0 | 28408.18 | 28353.23 | 16.076 | 17.441 | 22.639 | 0.922 | 0.710 | -1 | 0 | 0 | L0S0
638703 | 2026-11-13 06:18:00 | 28414.25 | 28422.00 | 28410.75 | 28418.75 | 180 | 4 | 0 | 28408.19 | 28354.53 | 15.732 | 17.379 | 22.624 | 0.905 | 0.695 | -1 | 0 | 0 | L0S0
638704 | 2026-11-13 06:20:00 | 28417.75 | 28420.50 | 28412.75 | 28418.25 | 111 | 15 | 0 | 28408.20 | 28355.79 | 15.161 | 17.283 | 22.606 | 0.877 | 0.671 | -1 | 0 | 0 | L0S0
638705 | 2026-11-13 06:22:00 | 28417.25 | 28420.25 | 28413.75 | 28418.75 | 107 | 3 | 0 | 28408.21 | 28357.04 | 14.543 | 17.175 | 22.586 | 0.847 | 0.644 | 1 | 0 | 0 | L1S0
638706 | 2026-11-13 06:24:00 | 28419.00 | 28422.00 | 28414.75 | 28417.00 | 120 | -22 | 0 | 28408.22 | 28358.23 | 14.022 | 17.076 | 22.567 | 0.821 | 0.621 | 1 | 0 | 0 | L1S0
638707 | 2026-11-13 06:26:00 | 28416.75 | 28419.50 | 28401.75 | 28406.25 | 252 | -42 | 0 | 28408.22 | 28359.18 | 14.288 | 17.083 | 22.561 | 0.836 | 0.633 | 1 | 0 | 0 | L1S0
638708 | 2026-11-13 06:28:00 | 28405.25 | 28408.00 | 28393.00 | 28395.00 | 249 | -29 | 0 | 28408.20 | 28359.89 | 14.339 | 17.062 | 22.551 | 0.840 | 0.636 | 1 | 0 | 0 | L1S0
638709 | 2026-11-13 06:30:00 | 28396.00 | 28402.50 | 28393.00 | 28400.75 | 179 | 27 | 0 | 28408.19 | 28360.70 | 13.993 | 16.986 | 22.535 | 0.824 | 0.621 | -1 | 0 | 0 | L0S0
638710 | 2026-11-13 06:32:00 | 28401.50 | 28406.75 | 28394.25 | 28400.00 | 237 | 57 | 0 | 28408.17 | 28361.47 | 13.887 | 16.941 | 22.522 | 0.820 | 0.617 | -1 | 0 | 0 | L0S0
638711 | 2026-11-13 06:34:00 | 28400.50 | 28402.50 | 28380.75 | 28383.00 | 302 | -44 | 0 | 28408.12 | 28361.90 | 14.448 | 16.989 | 22.521 | 0.850 | 0.642 | -1 | 0 | 0 | L0S0
638712 | 2026-11-13 06:36:00 | 28383.75 | 28385.25 | 28375.00 | 28378.00 | 417 | -23 | 0 | 28408.02 | 28362.22 | 14.148 | 16.922 | 22.506 | 0.836 | 0.629 | -1 | 0 | 0 | L0S0
638713 | 2026-11-13 06:38:00 | 28379.00 | 28383.00 | 28374.25 | 28375.50 | 161 | -17 | 0 | 28407.98 | 28362.48 | 13.763 | 16.840 | 22.489 | 0.817 | 0.612 | -1 | 0 | 0 | L0S0
638714 | 2026-11-13 06:40:00 | 28374.50 | 28389.00 | 28374.50 | 28387.00 | 168 | 50 | 0 | 28407.95 | 28362.97 | 13.816 | 16.817 | 22.479 | 0.822 | 0.615 | -1 | 0 | 0 | L0S0
638715 | 2026-11-13 06:42:00 | 28387.00 | 28392.25 | 28381.00 | 28389.50 | 212 | 16 | 0 | 28407.91 | 28363.49 | 13.632 | 16.761 | 22.465 | 0.813 | 0.607 | -1 | 0 | 0 | L0S0
638716 | 2026-11-13 06:44:00 | 28388.00 | 28396.50 | 28386.00 | 28395.25 | 182 | 30 | 0 | 28407.89 | 28364.12 | 13.409 | 16.699 | 22.450 | 0.803 | 0.597 | -1 | 0 | 0 | L0S0
638717 | 2026-11-13 06:46:00 | 28393.75 | 28402.25 | 28392.25 | 28401.75 | 228 | 70 | 0 | 28407.87 | 28364.87 | 13.165 | 16.632 | 22.434 | 0.792 | 0.587 | 1 | 0 | 0 | L1S0
638718 | 2026-11-13 06:48:00 | 28401.50 | 28417.00 | 28396.50 | 28416.25 | 328 | 50 | 0 | 28407.87 | 28365.88 | 13.689 | 16.670 | 22.432 | 0.821 | 0.610 | 1 | 0 | 0 | L1S0
638719 | 2026-11-13 06:50:00 | 28415.75 | 28438.50 | 28413.00 | 28435.25 | 584 | 70 | 0 | 28407.98 | 28367.26 | 14.533 | 16.759 | 22.436 | 0.867 | 0.648 | 1 | 0 | 0 | L1S0
638720 | 2026-11-13 06:52:00 | 28433.25 | 28433.25 | 28415.00 | 28419.00 | 397 | 7 | 0 | 28408.02 | 28368.28 | 14.941 | 16.793 | 22.433 | 0.890 | 0.666 | 1 | 0 | 0 | L1S0
638721 | 2026-11-13 06:54:00 | 28420.75 | 28434.25 | 28416.75 | 28431.50 | 251 | 11 | 0 | 28408.06 | 28369.53 | 15.124 | 16.801 | 22.427 | 0.900 | 0.674 | 1 | 0 | 0 | L1S0
638722 | 2026-11-13 06:56:00 | 28432.00 | 28444.00 | 28427.50 | 28434.25 | 417 | 15 | 0 | 28408.16 | 28370.82 | 15.222 | 16.798 | 22.419 | 0.906 | 0.679 | 1 | 0 | 0 | L1S0
638723 | 2026-11-13 06:58:00 | 28433.00 | 28437.75 | 28427.00 | 28435.75 | 302 | -36 | 0 | 28408.22 | 28372.10 | 14.903 | 16.737 | 22.405 | 0.890 | 0.665 | 1 | 0 | 0 | L1S0
638724 | 2026-11-13 07:00:00 | 28438.50 | 28450.25 | 28434.00 | 28445.75 | 568 | 58 | 0 | 28408.38 | 28373.56 | 14.999 | 16.732 | 22.397 | 0.896 | 0.670 | 1 | 0 | 0 | L1S0
638725 | 2026-11-13 07:02:00 | 28444.75 | 28462.00 | 28443.50 | 28456.25 | 699 | -15 | 0 | 28408.64 | 28375.20 | 15.249 | 16.750 | 22.392 | 0.910 | 0.681 | 1 | 0 | 0 | L1S0
638726 | 2026-11-13 07:04:00 | 28456.25 | 28469.75 | 28453.75 | 28457.75 | 478 | 78 | 0 | 28408.84 | 28376.83 | 15.303 | 16.742 | 22.384 | 0.914 | 0.684 | 1 | 0 | 0 | L1S0
638727 | 2026-11-13 07:06:00 | 28458.75 | 28465.00 | 28449.50 | 28463.00 | 525 | -97 | 0 | 28409.06 | 28378.54 | 15.317 | 16.730 | 22.376 | 0.916 | 0.685 | 1 | 0 | 0 | L1S0
638728 | 2026-11-13 07:08:00 | 28462.50 | 28469.00 | 28450.00 | 28458.00 | 633 | -43 | 0 | 28409.31 | 28380.11 | 15.580 | 16.753 | 22.371 | 0.930 | 0.696 | 1 | 0 | 0 | L1S0
638729 | 2026-11-13 07:10:00 | 28458.00 | 28463.75 | 28446.00 | 28450.00 | 414 | -44 | 0 | 28409.46 | 28381.50 | 15.735 | 16.763 | 22.366 | 0.939 | 0.704 | 1 | 0 | 0 | L1S0
638730 | 2026-11-13 07:12:00 | 28449.25 | 28453.75 | 28432.25 | 28453.00 | 447 | -51 | 0 | 28409.59 | 28382.91 | 16.147 | 16.810 | 22.364 | 0.961 | 0.722 | 1 | 0 | 0 | L1S0
638731 | 2026-11-13 07:14:00 | 28451.25 | 28459.50 | 28450.25 | 28457.25 | 204 | 90 | 0 | 28409.66 | 28384.38 | 15.654 | 16.734 | 22.348 | 0.935 | 0.700 | 1 | 0 | 0 | L1S0
638732 | 2026-11-13 07:16:00 | 28456.25 | 28457.00 | 28445.25 | 28448.00 | 203 | -5 | 0 | 28409.73 | 28385.64 | 15.393 | 16.687 | 22.335 | 0.922 | 0.689 | 1 | 0 | 0 | L1S0
638733 | 2026-11-13 07:18:00 | 28448.00 | 28453.00 | 28435.25 | 28437.25 | 217 | -37 | 0 | 28409.78 | 28386.67 | 15.561 | 16.698 | 22.329 | 0.932 | 0.697 | 1 | 0 | 0 | L1S0
638734 | 2026-11-13 07:20:00 | 28438.00 | 28443.75 | 28432.00 | 28434.25 | 219 | 1 | 0 | 28409.83 | 28387.61 | 15.289 | 16.648 | 22.316 | 0.918 | 0.685 | -1 | 0 | 0 | L0S0
638735 | 2026-11-13 07:22:00 | 28434.75 | 28439.50 | 28423.00 | 28424.25 | 219 | -67 | 0 | 28409.86 | 28388.33 | 15.376 | 16.647 | 22.309 | 0.924 | 0.689 | -1 | 0 | 0 | L0S0
638736 | 2026-11-13 07:24:00 | 28426.00 | 28430.25 | 28422.75 | 28429.75 | 93 | 15 | 0 | 28409.88 | 28389.15 | 14.813 | 16.555 | 22.290 | 0.895 | 0.665 | -1 | 0 | 0 | L0S0
638737 | 2026-11-13 07:26:00 | 28429.50 | 28434.25 | 28415.00 | 28420.00 | 469 | -79 | 0 | 28409.92 | 28389.76 | 15.130 | 16.582 | 22.287 | 0.912 | 0.679 | -1 | 0 | 0 | L0S0
638738 | 2026-11-13 07:28:00 | 28421.75 | 28433.75 | 28417.50 | 28422.00 | 274 | -6 | 0 | 28409.96 | 28390.40 | 15.210 | 16.579 | 22.279 | 0.917 | 0.683 | -1 | 0 | 0 | L0S0
638739 | 2026-11-13 07:30:00 | 28421.50 | 28426.50 | 28415.50 | 28418.25 | 171 | -5 | 0 | 28409.97 | 28390.95 | 14.909 | 16.523 | 22.265 | 0.902 | 0.670 | -1 | 0 | 0 | L0S0
638740 | 2026-11-13 07:32:00 | 28415.00 | 28418.75 | 28406.75 | 28408.25 | 230 | -52 | 0 | 28409.97 | 28391.30 | 14.701 | 16.478 | 22.252 | 0.892 | 0.661 | -1 | 0 | 0 | L0S0
638741 | 2026-11-13 07:34:00 | 28408.75 | 28418.25 | 28404.75 | 28412.50 | 276 | 48 | 0 | 28409.97 | 28391.72 | 14.616 | 16.448 | 22.241 | 0.889 | 0.657 | -1 | 0 | 0 | L0S0
638742 | 2026-11-13 07:36:00 | 28413.00 | 28425.25 | 28413.00 | 28417.50 | 259 | -1 | 0 | 28409.99 | 28392.23 | 14.482 | 16.411 | 22.229 | 0.882 | 0.652 | -1 | 0 | 0 | L0S0
638743 | 2026-11-13 07:38:00 | 28419.50 | 28422.25 | 28395.50 | 28397.25 | 413 | -85 | 0 | 28409.98 | 28392.33 | 15.359 | 16.514 | 22.235 | 0.930 | 0.691 | -1 | 0 | 0 | L0S0
638744 | 2026-11-13 07:40:00 | 28396.25 | 28401.25 | 28391.00 | 28392.25 | 244 | -20 | 0 | 28409.95 | 28392.33 | 14.994 | 16.452 | 22.220 | 0.911 | 0.675 | -1 | 0 | 0 | L0S1
638745 | 2026-11-13 07:42:00 | 28391.75 | 28394.00 | 28384.25 | 28391.75 | 359 | -1 | 0 | 28409.89 | 28392.31 | 14.619 | 16.385 | 22.204 | 0.892 | 0.658 | -1 | 0 | 0 | L0S1
638746 | 2026-11-13 07:44:00 | 28391.50 | 28407.50 | 28390.50 | 28397.25 | 393 | 53 | 0 | 28409.86 | 28392.41 | 14.789 | 16.391 | 22.198 | 0.902 | 0.666 | -1 | 0 | 0 | L0S0
638747 | 2026-11-13 07:46:00 | 28398.25 | 28403.25 | 28379.50 | 28380.00 | 253 | -51 | 0 | 28409.81 | 28392.17 | 15.429 | 16.465 | 22.200 | 0.937 | 0.695 | -1 | 0 | 0 | L0S1
638748 | 2026-11-13 07:48:00 | 28380.00 | 28381.75 | 28361.50 | 28364.25 | 478 | -80 | 0 | 28409.67 | 28391.61 | 15.774 | 16.502 | 22.197 | 0.956 | 0.711 | -1 | 0 | 0 | L0S1
638749 | 2026-11-13 07:50:00 | 28365.25 | 28369.25 | 28356.75 | 28360.00 | 455 | 5 | 0 | 28409.50 | 28390.99 | 15.540 | 16.462 | 22.185 | 0.944 | 0.700 | -1 | 0 | 0 | L0S1
638750 | 2026-11-13 07:52:00 | 28360.00 | 28380.50 | 28359.50 | 28369.25 | 363 | 101 | 0 | 28409.39 | 28390.56 | 15.930 | 16.508 | 22.184 | 0.965 | 0.718 | -1 | 0 | 0 | L0S1
638751 | 2026-11-13 07:54:00 | 28369.75 | 28372.00 | 28358.50 | 28363.00 | 244 | -50 | 0 | 28409.31 | 28390.01 | 15.756 | 16.478 | 22.173 | 0.956 | 0.711 | -1 | 0 | 0 | L0S1
638752 | 2026-11-13 07:56:00 | 28364.50 | 28370.75 | 28363.00 | 28366.00 | 231 | 69 | 0 | 28409.23 | 28389.54 | 15.184 | 16.390 | 22.155 | 0.926 | 0.685 | -1 | -1 | -1 | L0S1
```


## FORWARD ROWS 11-16..12-02 (exact engine, extended store, London forward base TL3_FW2_R450_LO_TG = 69 trades -1,950 net, DD 8.6k; one regime, 13 trading days)
15 LNG03 trades (15 events): PLAIN x2 net -1,112 (London 84 trades -3,062, DD 10.4k, worst day -6.9k); ext15tr50 x2 net +1,188 (London -762, DD 9.9k, worst day -6.9k). Sets TL3_FW2_R490_LO_LNG03_plain_x2_TG / _ext15tr50_x2_TG / _cut5r25_x2_TG (events: history + forward in /mnt/l2/l2vast/_fwd1116/store_1202/work/sfiles/LNG03_<form>_x2_ext1202.parquet). Forward feature table (tape-run) rebuilt for 11-16..12-02: /mnt/l2/l2vast/_fwd1116/feat_c/time_m_2/ (bit-identical to the stored table on 4,320 overlap rows).
