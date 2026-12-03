# KO_PACK_89: LNF09 = LT277 (London, time_m_2, tape_run_runv_fade_35511, filters B_supertrend&B_adx_di, bracket e_t60_s30_T0_cd5) - build pack with trade lists (EX-LON, 2026-12-03; research only)

**Labels.** EXACT engine (EX-LON2, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE; London_LNF_exact.csv): P0..P4 +8,769 / +10,290 / +4,847 / +7,290 / +3,342; Aug-Oct 2023 +3,433, Jan-Mar 2025 +2,238; max DD 7,256; worst week 2,994; 42 months +38,622; 668 trades; long share 0.49; all five periods positive True; corr with live London -0.037, CRUDE -0.082, IMB -0.011, BOND +0.106. Gate (London_LNF_sel.csv, GATE_SESS=1): literal status FAIL, tierA True, tierAB False, tierFULL1 False; gate-sheet base tape P0 / P3 / P4 +6,565 / +7,026 / +5,569.
**Lots in the London R21 joint: 3** (the largest of the three added books). The trade lists below are the TAPE chain on the EX-RM session-first-record bars, 1 lot; exact and tape differ by period, exact is the number to trust.
**Direction label:** WITH (trade side = module side). Trigger `tape_run` / `runv_fade` is a tape-run fade rule: the name says fade, the side is whatever the module emits (both sides appear in the trade list).
**Row type:** `time_m_2` = 2-minute bars anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/120 s)); on the EX-RM first-record bars merged prints are bucketed at the FIRST record's time (session key = first record). A bar exists only if it has a print; close time = bucket end; the last truncated bucket of a session = part 1 (never a signal bar). NO L2 filter input in this cell.

## Definitions
Cell: row `time_m_2`, base `LAD_tape_run_runv_fade_35511_both_WITH`, filter set `B_supertrend&B_adx_di`, bracket `e_t60_s30_T0_cd5` = target 60 pt, stop 30 pt (rr 2.0), market entry at t_close + 1 s, one position per book, cooldown 5 bars of the row, no time exit (T0). Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET, 1 lot in this page, fee $4.84 per lot per round trip.

**CORRECTION (EX-LON, 2352Z): the 'zone MF2 dist 50 Half' layer named below is INERT in the London set (zone is keyed by tag and MF2 is not a London tag): do not code it for London books.**

## BUILD KEYS (joint London set TL3_EXF_R21_LO_joint_SN, EX-FIT; exact engine, size-neutral, v84 base; MORNING.md 'BUILD KEYS of the joint London set')
Stream MF20 LNF09 x3 lots, rr 2.0 (= target / stop of the bracket), session LO (London), manager ls_mgr, **NO profit-side key on this stream: no 'G keep=..% arm=..%' give-back, no lock, no take** (the exit is the bracket itself: target 60 pt / stop 30 pt, no time exit; for comparison the G keys in the same set are LNC08 'G keep=67% arm=60%' and LNB09 'G keep=85% arm=90%'; this stream carries none). Range forecast: uw_range_forecast (as for all ten London tags).
Layers applied on the ten-tag London stack (MF5 LNC08 x2, MF7 LNB09 x2, MF9 LNB07 x3, MF11 LNA03 x4, MF13 LNB04 x2, MF14 LNH07 x1, MF6 LNC10 x1, MF15 LNG01 x2, MF20 LNF09 x3, MF21 LND07 x1): stack cap loss 14,400 over all ten tags (6R median rule), sizer thr 0.4 lo 0.5 on all, DLC consec N=3 on all ten tags, zone MF2 dist 50 Half, size-neutral fills on. (R22 joint, same layers: LNH02 x3 + LNF10 x1 + LND07 x1 + LNE09 x4; LND07 x1 is in both.)


## BAR COUNTS PER LONDON SESSION DAY (rows on the EX-RM session-first-record bars, _london/bars_tm; London = sess_id % 10 == 1; in brackets part 0 = signal bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| time_m_2 London bars | 195 (194) | 0 (store hole) | 195 (194) | 195 (194) | 195 (194) |

## TRADE LIST for the three windows (30 Oct-4 Nov, 5-6 Nov, 9-10 Nov 2026; tape chain, 1 lot, same code path as the exact-table tape numbers)
HOLE: our tick store has NO London bars on 2026-11-02, 11-03, 11-04 and 11-05 (0 London bars in every row; the 11-04 day file is absent and the 11-05 file starts at 11:00 ET): trades on those dates cannot be listed from our data; the relay's own ticks decide those four days, and the check on this data is 30 Oct, 6 Nov, 9 Nov and 10 Nov. Prices are the first print at / after the stamped time from the tick store; the fill adds the measured adverse slip (BAR_SLIPPAGE_TABLE, London x row family), which is inside 'gross pts'.

### TRADE LIST LNF09 (cell time_m_2 tape_run_runv_fade_35511_both_WITH B_supertrend&B_adx_di e_t60_s30_T0_cd5; bars /mnt/l2/l2vast/_london/bars_tm/time_m_2; tape chain 1 lot; London entries only; 727 trades in the whole history, 7 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-30 02:34:00 | +1 | 2026-10-30 02:34:01 | 29021.25 | 2026-10-30 02:47:15 | 28991.25 | -30.31 | -611 |
| 20261030 | 2026-10-30 06:02:00 | -1 | 2026-10-30 06:02:01 | 28863.00 | 2026-10-30 07:41:29 | 28802.75 | +60.00 | +1195 |
| 20261106 | 2026-11-06 02:08:00 | -1 | 2026-11-06 02:08:01 | 26907.75 | 2026-11-06 02:18:06 | 26938.00 | -30.56 | -616 |
| 20261106 | 2026-11-06 05:04:00 | -1 | 2026-11-06 05:04:01 | 27127.00 | 2026-11-06 05:25:06 | 27067.50 | +60.00 | +1195 |
| 20261109 | 2026-11-09 02:46:00 | -1 | 2026-11-09 02:46:01 | 26809.00 | 2026-11-09 02:49:17 | 26838.00 | -30.31 | -611 |
| 20261110 | 2026-11-10 02:26:00 | -1 | 2026-11-10 02:26:02 | 27959.25 | 2026-11-10 02:43:41 | 27989.00 | -30.31 | -611 |
| 20261110 | 2026-11-10 07:48:00 | -1 | 2026-11-10 07:48:02 | 27887.25 | 2026-11-10 07:50:17 | 27917.25 | -30.31 | -611 |

No trade on a date = no eligible signal taken (or no London bars: 2026-11-02..11-05 are a hole in the tick store, 0 London bars in every row).


NOTE: the generator text in the signal tables says "Asia book" / "Asia bars" in places; the tables ARE London (session code 1, sess_id % 10 == 1); only the wording is stale.

## SIGNALS (every eligible base signal with PASS/BLOCK per filter; TAKEN = traded; ALL PASS with - = skipped because a position was open or the cooldown had not passed)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_2`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s30_T0_cd5`: target 60 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 6 eligible London signals listed (the date has 15 base signals in all sessions; the other 9 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-10-30 02:34:00 | 634266 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-10-30 05:16:00 | 634347 | E | -1 | -1 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-10-30 06:02:00 | 634370 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-10-30 06:06:00 | 634372 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 07:26:00 | 634412 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | -
2026-10-30 07:40:00 | 634419 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | -
```
##### trading date 20261102: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261105, 20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_2`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s30_T0_cd5`: target 60 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261105: 0 eligible London signals listed (the date has 5 base signals in all sessions; the other 5 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
```
##### trading date 20261106: 5 eligible London signals listed (the date has 12 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-06 02:08:00 | 635123 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-06 02:14:00 | 635126 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | -
2026-11-06 05:04:00 | 635211 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-06 07:38:00 | 635288 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-06 08:26:00 | 635312 | E | +1 | +1 | PASS state+1 | BLOCK state-1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_2`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s30_T0_cd5`: target 60 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 2 eligible London signals listed (the date has 8 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 02:46:00 | 635832 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-09 07:54:00 | 635986 | E | -1 | -1 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 4 eligible London signals listed (the date has 13 base signals in all sessions; the other 9 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-10 02:26:00 | 636512 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-10 07:30:00 | 636664 | E | -1 | -1 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-10 07:48:00 | 636673 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-10 07:56:00 | 636677 | E | +1 | +1 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300, SESS=1, BARS_DIR = the EX-RM first-record row; verbatim module sources, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_2, 639020 bars, row first bar 2023-04-02 18:02:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_tape_run_runv_fade_35511_both_WITH; filter set B_supertrend&B_adx_di; mask 139264)
- last PASS signal bar of this run = 638747 (2026-11-13 07:56:00 ET); base signals in eligible Asia bars 3083, pass 917 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNF09: row time_m_2, trigger trig_tape_run / runv_fade / {"thr": 15}, filter set B_supertrend&B_adx_di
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 13, 17. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | state_adx_di | module side | trade side | bits (word & mask == mask) L,S
638688 | 2026-11-13 05:58:00 | 28384.25 | 28405.50 | 28382.25 | 28398.25 | 465 | 75 | 0 | 28408.14 | 14.225 | 17.424 | 22.696 | 0.816 | 0.627 | 1 | 1 | 0 | 0 | L1S0
638689 | 2026-11-13 06:00:00 | 28398.00 | 28401.50 | 28393.25 | 28396.00 | 193 | -7 | 0 | 28408.12 | 13.798 | 17.332 | 22.678 | 0.796 | 0.608 | 1 | 1 | 0 | 0 | L1S0
638690 | 2026-11-13 06:02:00 | 28394.50 | 28405.50 | 28389.00 | 28399.25 | 331 | 41 | 0 | 28408.09 | 13.991 | 17.324 | 22.670 | 0.808 | 0.617 | 1 | 1 | 0 | 0 | L1S0
638691 | 2026-11-13 06:04:00 | 28398.25 | 28401.00 | 28389.25 | 28397.00 | 192 | 2 | 0 | 28408.07 | 13.831 | 17.268 | 22.657 | 0.801 | 0.610 | 1 | 1 | 0 | 0 | L1S0
638692 | 2026-11-13 06:06:00 | 28399.00 | 28402.50 | 28393.50 | 28398.25 | 135 | -17 | 0 | 28408.06 | 13.486 | 17.185 | 22.640 | 0.785 | 0.596 | 1 | 1 | 0 | 0 | L1S0
638693 | 2026-11-13 06:08:00 | 28398.00 | 28439.00 | 28395.00 | 28428.00 | 696 | 158 | 0 | 28408.14 | 15.665 | 17.453 | 22.666 | 0.898 | 0.691 | 1 | 1 | 0 | 0 | L1S0
638694 | 2026-11-13 06:10:00 | 28426.75 | 28429.75 | 28414.75 | 28418.75 | 328 | -22 | 0 | 28408.17 | 15.618 | 17.429 | 22.657 | 0.896 | 0.689 | 1 | 1 | 0 | 0 | L1S0
638695 | 2026-11-13 06:12:00 | 28418.00 | 28421.25 | 28403.00 | 28408.25 | 370 | -24 | 0 | 28408.18 | 15.806 | 17.437 | 22.651 | 0.906 | 0.698 | 1 | 1 | 0 | 0 | L1S0
638696 | 2026-11-13 06:14:00 | 28408.50 | 28414.75 | 28401.00 | 28402.50 | 288 | 30 | 0 | 28408.18 | 15.659 | 17.400 | 22.640 | 0.900 | 0.692 | 1 | 1 | 0 | 0 | L1S0
638697 | 2026-11-13 06:16:00 | 28402.00 | 28418.25 | 28396.75 | 28415.50 | 245 | 3 | 0 | 28408.18 | 16.076 | 17.441 | 22.639 | 0.922 | 0.710 | 1 | 1 | 0 | 0 | L1S0
638698 | 2026-11-13 06:18:00 | 28414.25 | 28422.00 | 28410.75 | 28418.75 | 180 | 4 | 0 | 28408.19 | 15.732 | 17.379 | 22.624 | 0.905 | 0.695 | 1 | 1 | 0 | 0 | L1S0
638699 | 2026-11-13 06:20:00 | 28417.75 | 28420.50 | 28412.75 | 28418.25 | 111 | 15 | 0 | 28408.20 | 15.161 | 17.283 | 22.606 | 0.877 | 0.671 | 1 | 1 | 0 | 0 | L1S0
638700 | 2026-11-13 06:22:00 | 28417.25 | 28420.25 | 28413.75 | 28418.75 | 107 | 3 | 0 | 28408.21 | 14.543 | 17.175 | 22.586 | 0.847 | 0.644 | 1 | 1 | 0 | 0 | L1S0
638701 | 2026-11-13 06:24:00 | 28419.00 | 28422.00 | 28414.75 | 28417.00 | 120 | -22 | 0 | 28408.22 | 14.022 | 17.076 | 22.567 | 0.821 | 0.621 | 1 | 1 | 0 | 0 | L1S0
638702 | 2026-11-13 06:26:00 | 28416.75 | 28419.50 | 28401.75 | 28406.25 | 252 | -42 | 0 | 28408.22 | 14.288 | 17.083 | 22.561 | 0.836 | 0.633 | 1 | 1 | 0 | 0 | L1S0
638703 | 2026-11-13 06:28:00 | 28405.25 | 28408.00 | 28393.00 | 28395.00 | 249 | -29 | 0 | 28408.20 | 14.339 | 17.062 | 22.551 | 0.840 | 0.636 | 1 | 1 | 0 | 0 | L1S0
638704 | 2026-11-13 06:30:00 | 28396.00 | 28402.50 | 28393.00 | 28400.75 | 179 | 27 | 0 | 28408.19 | 13.993 | 16.986 | 22.535 | 0.824 | 0.621 | 1 | 1 | 0 | 0 | L1S0
638705 | 2026-11-13 06:32:00 | 28401.50 | 28406.75 | 28394.25 | 28400.00 | 237 | 57 | 0 | 28408.17 | 13.887 | 16.941 | 22.522 | 0.820 | 0.617 | 1 | 1 | 0 | 0 | L1S0
638706 | 2026-11-13 06:34:00 | 28400.50 | 28402.50 | 28380.75 | 28383.00 | 302 | -44 | 0 | 28408.12 | 14.448 | 16.989 | 22.521 | 0.850 | 0.642 | 1 | -1 | 0 | 0 | L0S0
638707 | 2026-11-13 06:36:00 | 28383.75 | 28385.25 | 28375.00 | 28378.00 | 417 | -23 | 0 | 28408.02 | 14.148 | 16.922 | 22.506 | 0.836 | 0.629 | 1 | -1 | 0 | 0 | L0S0
638708 | 2026-11-13 06:38:00 | 28379.00 | 28383.00 | 28374.25 | 28375.50 | 161 | -17 | 0 | 28407.98 | 13.763 | 16.840 | 22.489 | 0.817 | 0.612 | -1 | -1 | 0 | 0 | L0S1
638709 | 2026-11-13 06:40:00 | 28374.50 | 28389.00 | 28374.50 | 28387.00 | 168 | 50 | 0 | 28407.95 | 13.816 | 16.817 | 22.479 | 0.822 | 0.615 | -1 | -1 | 0 | 0 | L0S1
638710 | 2026-11-13 06:42:00 | 28387.00 | 28392.25 | 28381.00 | 28389.50 | 212 | 16 | 0 | 28407.91 | 13.632 | 16.761 | 22.465 | 0.813 | 0.607 | -1 | -1 | 0 | 0 | L0S1
638711 | 2026-11-13 06:44:00 | 28388.00 | 28396.50 | 28386.00 | 28395.25 | 182 | 30 | 0 | 28407.89 | 13.409 | 16.699 | 22.450 | 0.803 | 0.597 | -1 | 1 | 0 | 0 | L0S0
638712 | 2026-11-13 06:46:00 | 28393.75 | 28402.25 | 28392.25 | 28401.75 | 228 | 70 | 0 | 28407.87 | 13.165 | 16.632 | 22.434 | 0.792 | 0.587 | -1 | 1 | 0 | 0 | L0S0
638713 | 2026-11-13 06:48:00 | 28401.50 | 28417.00 | 28396.50 | 28416.25 | 328 | 50 | 0 | 28407.87 | 13.689 | 16.670 | 22.432 | 0.821 | 0.610 | -1 | 1 | 0 | 0 | L0S0
638714 | 2026-11-13 06:50:00 | 28415.75 | 28438.50 | 28413.00 | 28435.25 | 584 | 70 | 0 | 28407.98 | 14.533 | 16.759 | 22.436 | 0.867 | 0.648 | 1 | 1 | 0 | 0 | L1S0
638715 | 2026-11-13 06:52:00 | 28433.25 | 28433.25 | 28415.00 | 28419.00 | 397 | 7 | 0 | 28408.02 | 14.941 | 16.793 | 22.433 | 0.890 | 0.666 | 1 | 1 | 0 | 0 | L1S0
638716 | 2026-11-13 06:54:00 | 28420.75 | 28434.25 | 28416.75 | 28431.50 | 251 | 11 | 0 | 28408.06 | 15.124 | 16.801 | 22.427 | 0.900 | 0.674 | 1 | 1 | 0 | 0 | L1S0
638717 | 2026-11-13 06:56:00 | 28432.00 | 28444.00 | 28427.50 | 28434.25 | 417 | 15 | 0 | 28408.16 | 15.222 | 16.798 | 22.419 | 0.906 | 0.679 | 1 | 1 | 0 | 0 | L1S0
638718 | 2026-11-13 06:58:00 | 28433.00 | 28437.75 | 28427.00 | 28435.75 | 302 | -36 | 0 | 28408.22 | 14.903 | 16.737 | 22.405 | 0.890 | 0.665 | 1 | 1 | 0 | 0 | L1S0
638719 | 2026-11-13 07:00:00 | 28438.50 | 28450.25 | 28434.00 | 28445.75 | 568 | 58 | 0 | 28408.38 | 14.999 | 16.732 | 22.397 | 0.896 | 0.670 | 1 | 1 | 0 | 0 | L1S0
638720 | 2026-11-13 07:02:00 | 28444.75 | 28462.00 | 28443.50 | 28456.25 | 699 | -15 | 0 | 28408.64 | 15.249 | 16.750 | 22.392 | 0.910 | 0.681 | 1 | 1 | 0 | 0 | L1S0
638721 | 2026-11-13 07:04:00 | 28456.25 | 28469.75 | 28453.75 | 28457.75 | 478 | 78 | 0 | 28408.84 | 15.303 | 16.742 | 22.384 | 0.914 | 0.684 | 1 | 1 | 0 | 0 | L1S0
638722 | 2026-11-13 07:06:00 | 28458.75 | 28465.00 | 28449.50 | 28463.00 | 525 | -97 | 0 | 28409.06 | 15.317 | 16.730 | 22.376 | 0.916 | 0.685 | 1 | 1 | 0 | 0 | L1S0
638723 | 2026-11-13 07:08:00 | 28462.50 | 28469.00 | 28450.00 | 28458.00 | 634 | -44 | 0 | 28409.31 | 15.580 | 16.753 | 22.371 | 0.930 | 0.696 | 1 | 1 | 0 | 0 | L1S0
638724 | 2026-11-13 07:10:00 | 28457.75 | 28463.75 | 28446.00 | 28450.00 | 413 | -43 | 0 | 28409.46 | 15.735 | 16.763 | 22.366 | 0.939 | 0.704 | 1 | 1 | 0 | 0 | L1S0
638725 | 2026-11-13 07:12:00 | 28449.25 | 28453.75 | 28432.25 | 28453.00 | 447 | -51 | 0 | 28409.59 | 16.147 | 16.810 | 22.364 | 0.961 | 0.722 | 1 | 1 | 0 | 0 | L1S0
638726 | 2026-11-13 07:14:00 | 28451.25 | 28459.50 | 28450.25 | 28457.25 | 204 | 90 | 0 | 28409.66 | 15.654 | 16.734 | 22.348 | 0.935 | 0.700 | 1 | 1 | 0 | 0 | L1S0
638727 | 2026-11-13 07:16:00 | 28456.25 | 28457.00 | 28445.25 | 28448.00 | 203 | -5 | 0 | 28409.73 | 15.393 | 16.687 | 22.335 | 0.922 | 0.689 | 1 | 1 | 0 | 0 | L1S0
638728 | 2026-11-13 07:18:00 | 28448.00 | 28453.00 | 28435.25 | 28437.25 | 217 | -37 | 0 | 28409.78 | 15.561 | 16.698 | 22.329 | 0.932 | 0.697 | 1 | 1 | 0 | 0 | L1S0
638729 | 2026-11-13 07:20:00 | 28438.00 | 28443.75 | 28432.00 | 28434.25 | 219 | 1 | 0 | 28409.83 | 15.289 | 16.648 | 22.316 | 0.918 | 0.685 | 1 | 1 | 0 | 0 | L1S0
638730 | 2026-11-13 07:22:00 | 28434.75 | 28439.50 | 28423.00 | 28424.25 | 219 | -67 | 0 | 28409.86 | 15.376 | 16.647 | 22.309 | 0.924 | 0.689 | 1 | -1 | 0 | 0 | L0S0
638731 | 2026-11-13 07:24:00 | 28426.00 | 28430.25 | 28422.75 | 28429.75 | 93 | 15 | 0 | 28409.87 | 14.813 | 16.555 | 22.290 | 0.895 | 0.665 | 1 | -1 | 0 | 0 | L0S0
638732 | 2026-11-13 07:26:00 | 28429.50 | 28434.25 | 28415.00 | 28420.00 | 469 | -79 | 0 | 28409.92 | 15.130 | 16.582 | 22.287 | 0.912 | 0.679 | 1 | -1 | 0 | 0 | L0S0
638733 | 2026-11-13 07:28:00 | 28421.75 | 28433.75 | 28417.50 | 28422.00 | 274 | -6 | 0 | 28409.95 | 15.210 | 16.579 | 22.279 | 0.917 | 0.683 | 1 | -1 | 0 | 0 | L0S0
638734 | 2026-11-13 07:30:00 | 28421.50 | 28426.50 | 28415.50 | 28418.25 | 171 | -5 | 0 | 28409.97 | 14.909 | 16.523 | 22.265 | 0.902 | 0.670 | 1 | -1 | 0 | 0 | L0S0
638735 | 2026-11-13 07:32:00 | 28415.00 | 28418.75 | 28406.75 | 28408.25 | 230 | -52 | 0 | 28409.97 | 14.701 | 16.478 | 22.252 | 0.892 | 0.661 | -1 | -1 | 0 | 0 | L0S1
638736 | 2026-11-13 07:34:00 | 28408.75 | 28418.25 | 28404.75 | 28412.50 | 276 | 48 | 0 | 28409.97 | 14.616 | 16.448 | 22.241 | 0.889 | 0.657 | -1 | -1 | 0 | 0 | L0S1
638737 | 2026-11-13 07:36:00 | 28413.00 | 28425.25 | 28413.00 | 28417.50 | 259 | -1 | 0 | 28409.99 | 14.482 | 16.411 | 22.229 | 0.882 | 0.652 | -1 | -1 | 0 | 0 | L0S1
638738 | 2026-11-13 07:38:00 | 28419.50 | 28422.25 | 28395.50 | 28397.25 | 413 | -85 | 0 | 28409.98 | 15.359 | 16.514 | 22.235 | 0.930 | 0.691 | -1 | -1 | 0 | 0 | L0S1
638739 | 2026-11-13 07:40:00 | 28396.25 | 28401.25 | 28391.00 | 28392.25 | 244 | -20 | 0 | 28409.95 | 14.994 | 16.452 | 22.220 | 0.911 | 0.675 | -1 | -1 | 0 | 0 | L0S1
638740 | 2026-11-13 07:42:00 | 28391.75 | 28394.00 | 28384.25 | 28391.75 | 359 | -1 | 0 | 28409.89 | 14.619 | 16.385 | 22.204 | 0.892 | 0.658 | -1 | -1 | 0 | 0 | L0S1
638741 | 2026-11-13 07:44:00 | 28391.50 | 28407.50 | 28390.50 | 28397.25 | 393 | 53 | 0 | 28409.86 | 14.789 | 16.391 | 22.198 | 0.902 | 0.666 | -1 | -1 | 0 | 0 | L0S1
638742 | 2026-11-13 07:46:00 | 28398.25 | 28403.25 | 28379.50 | 28380.00 | 253 | -51 | 0 | 28409.81 | 15.429 | 16.465 | 22.200 | 0.937 | 0.695 | -1 | -1 | 0 | 0 | L0S1
638743 | 2026-11-13 07:48:00 | 28380.00 | 28381.75 | 28361.50 | 28364.25 | 478 | -80 | 0 | 28409.66 | 15.774 | 16.502 | 22.197 | 0.956 | 0.711 | -1 | -1 | 0 | 0 | L0S1
638744 | 2026-11-13 07:50:00 | 28365.25 | 28369.25 | 28356.75 | 28360.00 | 455 | 5 | 0 | 28409.50 | 15.540 | 16.462 | 22.185 | 0.944 | 0.700 | -1 | -1 | 0 | 0 | L0S1
638745 | 2026-11-13 07:52:00 | 28360.00 | 28380.50 | 28359.50 | 28369.25 | 363 | 101 | 0 | 28409.39 | 15.930 | 16.508 | 22.184 | 0.965 | 0.718 | -1 | -1 | 0 | 0 | L0S1
638746 | 2026-11-13 07:54:00 | 28369.75 | 28372.00 | 28358.50 | 28363.00 | 244 | -50 | 0 | 28409.31 | 15.756 | 16.478 | 22.173 | 0.956 | 0.711 | -1 | -1 | 0 | 0 | L0S1
638747 | 2026-11-13 07:56:00 | 28364.50 | 28370.75 | 28363.00 | 28366.00 | 231 | 69 | 0 | 28409.23 | 15.184 | 16.390 | 22.155 | 0.926 | 0.685 | -1 | -1 | -1 | -1 | L0S1
```

## BAR SIZE IN TICKS (order 0325Z item 2; EX-LON, 2026-12-03)
LNF09: `time_m_2` is a TIME row, so the bar size is 120 seconds on every date (not a tick or scale-dependent size: it does not change on 20261106, 20261109, 20261110). For orientation, the realised London bar range in ticks (0.25 pt) on the first-record bars: 20261106 median 111 / mean 121 (194 bars); 20261109 median 89 / mean 111 (194); 20261110 median 75 / mean 84 (194).

## TRIGGER CODE VERBATIM (order 0458Z item 1; EX-LON, 2026-12-03). The trigger section above held only the shim (th_grid/trig_tape_run.py -> triggers_c/defs.py spec tape_run); this is the real code.
### What it computes, in words (units, windows, resets)
* Cell trigger: module tape_run, variant runv_fade, param thr = 15, mode "abs", base tag LAD_tape_run_runv_fade_35511_both_WITH (WITH = the module's side is traded as emitted; the fade is inside the variant).
* Feature t_run_vol (feat_c, per bar of the row): the bar's OWN prints are scanned in time order (prints with ts_event from the bar's first print t0 to its last print t1, INCLUSIVE of t1: t0i = searchsorted(left), t1i = searchsorted(right) on the print ts). Each print has an aggressor side: 66 ('B') = buy aggressor = +1, 65 ('A') = sell aggressor = -1, anything else = 0 (a side-0 print adds to total volume but does NOT extend, break or reset a run). The RUN is the consecutive same-aggressor prints counted back from the LAST print of the bar: a print of the same sign extends it (run += 1, runv += size in CONTRACTS), a print of the opposite sign restarts it (run = 1, runv = its size). At the bar end: t_run_end = run x lastside (number of prints, signed), t_run_vol = runv x lastside (contracts, signed: + = the bar ended on a buy-aggressor run), t_run_max = the longest run in prints (signed).
* Window/reset: BAR-LOCAL. Nothing carries across bars or sessions (run = 0 at the first print of every bar). Bar = row time_m_2 bar (2-minute bucket anchored at the session's first trade); the prints are those the bar's own t0..t1 span.
* Source of the prints: /mnt/l2/l2vast/_hist_replica/days/<Y>/NQ_<trading date>.npz (raw mbp-10 history; p_* = every trade print with ts_event, px, sz, side); stored in /mnt/l2/l2vast/_bars/feat_c/<row>/<YYYYMM>.parquet as float16 clipped to +-60,000 (exact for integers up to 2,048; above that the value is rounded to a multiple of 2 or 4: irrelevant for the threshold 15).
* Alignment: a bar gets its feature only if the store row with the same (sess_id, bidx) has known_ts equal to the bar's t_close; otherwise NaN, which is treated as no signal (nan_to_num 0).
* Trigger: x = t_run_vol; mode abs, no smoothing (no sm in the grid): long level = x >= 15, short level = x <= -15. Variant "runv_fade" has sign -1: emit() SWAPS the sides, so the trade is AGAINST the run: a bar that ends on a buy-aggressor run of >= 15 contracts gives a SHORT signal; a sell-aggressor run of >= 15 contracts gives a LONG signal. EDGE events only: a signal fires on the FIRST bar of a level (the previous bar's level must be false); a bar that is both is dropped; part-1 (truncated last bucket) bars are dropped; there is no warm-up for the non-native variants. The signal bar is known at its t_close; entry = market at t_close + 1 s (see the SPEC above).
* Check against the lists above: every TAKEN or BLOCKed signal in the SIGNALS tables is a bar where the level flag below is set.

### triggers_c/defs.py: spec machinery and the tape_run spec (verbatim)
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
# ...

# ...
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
### triggers_c/core.py (verbatim, whole file: feature-store alignment, Ctx, edge, emit, thr_signal, make)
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
### triggers_c/featc.py: header, tape kernel and the print-window computation (verbatim excerpts)
```python
"""W-GRIDC feature extractor: per-bar order-book (A) and tape/footprint (B) features for ANY bar row of the registry.
Sources (all read-only): /mnt/l2/l2vast/_hist_replica/days/<Y>/NQ_<trading date>.npz  (raw mbp-10 history, 18:00-17:00 ET incl. Asia, 2023-02-01..2026-10-30):
   g_*  = 10-level book snapshots at every 100-ms-final record (ts_recv); g1_* = L1 on a 1-ms grid; p_* = every trade print (ts_event, ts_recv, px, sz, side); L_* = live-replica per-print L2 state (iceberg / sweep / cancel).
TIMESTAMP RULE (enforced): a bar's book feature uses ONLY grid records with ts_recv <= the bar's known_ts (searchsorted(g_ts, known_ts, 'right')-1); exchange event ts <= recv ts so this is conservative.
   Window features (adds, cancels, OFI, sweeps, ice) cover (prev bar known_ts, known_ts]; first bar of a session: (t0, known_ts].
   Tape features use the bar's own prints (ts_event in [t0, t1]), fills (harness) = first tape print after known_ts.
Store: /mnt/l2/l2vast/_bars/feat_c/<row>/<YYYYMM>.parquet, keyed (sess_id, bidx) + known_ts; features float16 (clipped).
"""
import os, sys, glob, time, json
import numpy as np, numba as nb, pandas as pd
HERE = os.path.dirname(os.path.realpath(__file__))
sys.path.insert(0, os.path.join(HERE, '..', '..', 'hist_pipe')); sys.path.insert(0, os.path.join(HERE, '..', '..', 'th_bars'))
HP = '/mnt/l2/l2vast/_hist_replica/days/'; BARS = '/mnt/l2/l2vast/_bars/'; OUT = BARS + 'feat_c/'

BOOK_COLS = ['b_imb1', 'b_imb3', 'b_imb5', 'b_imb10', 'b_imb5_s', 'b_micro', 'b_pslope', 'b_dwm_dev', 'b_dwm_d', 'b_spr', 'b_spr_s', 'b_dep', 'b_dep_s', 'b_deprel',
             'b_wB_r', 'b_wB_d', 'b_wB_new', 'b_wB_pull', 'b_wA_r', 'b_wA_d', 'b_wA_new', 'b_wA_pull',
             'b_addB', 'b_cancB', 'b_addA', 'b_cancA', 'b_lcb', 'b_lca', 'b_qB', 'b_qA', 'b_bs0', 'b_as0', 'b_ofi', 'b_iceB', 'b_iceA',
             'b_swdn', 'b_swup', 'b_swmdn', 'b_swmup', 'b_swvdn', 'b_swvup', 'b_swrdn', 'b_swrup']
TAPE_COLS = ['t_blk10_dlt', 't_blk10_n', 't_blk25_dlt', 't_blk25_n', 't_msz', 't_p1', 't_big', 't_run_end', 't_run_vol', 't_run_max',
             'f_stkb3', 'f_stks3', 'f_stkb5', 'f_stks5', 'f_hi_bid', 'f_hi_ask', 'f_lo_bid', 'f_lo_ask', 't_poc', 't_wlo', 't_whi']
FCOLS = BOOK_COLS + TAPE_COLS
F16 = 60000.0

# ------------------------------------------------------------------ day loading
def day_path(ymd): return HP + '%d/NQ_%d.npz' % (ymd // 10000, ymd)
def load_day(ymd):
# ... (book kernel omitted: not read by tape_run) ...
@nb.njit(cache=True)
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
# ... (footprint block omitted) ...

def _win(cum, idx_e, idx_s):
    """cum[idx_e]-cum[idx_s] with idx -1 -> 0 (cum aligned so cum[i] = total through record i)"""
    e = np.where(idx_e >= 0, cum[np.maximum(idx_e, 0)], 0); s = np.where(idx_s >= 0, cum[np.maximum(idx_s, 0)], 0); return e - s

def day_features(U, Fg, B, shift_ns=0):
    """U day dict, Fg = grid_feats(U), B = dict of numpy arrays for ONE bar row on this day (sess_id,bidx,t0,t1,known_ts) sorted by (sess_id,bidx).
    shift_ns: TEST ONLY - shifts the book clock forward (book records appear shift_ns later): used by the no-look-ahead test."""
    n = len(B['known_ts']); known = B['known_ts'].astype(np.int64); t0 = B['t0'].astype(np.int64); t1 = B['t1'].astype(np.int64); sess = B['sess_id']
    first = np.ones(n, bool); first[1:] = sess[1:] != sess[:-1]
    ws = np.where(first, t0 - 1, np.r_[known[:1], known[:-1]]); we = known
    gts = Fg['ts'] + shift_ns if shift_ns else Fg['ts']
    ge = np.searchsorted(gts, we, 'right') - 1; gs = np.searchsorted(gts, ws, 'right') - 1
    okg = ge >= 0
    lv = Fg['lv']
    gev = np.where(ge >= 0, lv[np.maximum(ge, 0)], -1); gsv = np.where(gs >= 0, lv[np.maximum(gs, 0)], -1)   # last VALID (uncrossed, both sides non-empty) record at or before
    pe = Fg['pe']; pr = Fg['pts_recv'] + shift_ns if shift_ns else Fg['pts_recv']
    ws_i = np.searchsorted(pe, ws, 'right'); we_i = np.searchsorted(pe, we, 'right')
    t0i = np.searchsorted(pe, t0, 'left'); t1i = np.searchsorted(pe, t1, 'right')
    out_wall = np.zeros((n, 12)); out_tape = np.zeros((n, 21))
    _bar_kernel(gsv.astype(np.int64), gev.astype(np.int64), ws_i.astype(np.int64), we_i.astype(np.int64), t0i.astype(np.int64), t1i.astype(np.int64), pe, pe, Fg['ppx'], Fg['psz'], Fg['pside'],
                Fg['bpx'], Fg['bsz'], Fg['apx'], Fg['asz'], out_wall, out_tape)
    def st(a, idx): return np.where(idx >= 0, a[np.maximum(idx, 0)], np.nan).astype(np.float64)
    R = {}
    R['b_imb1'] = st(Fg['imb1'], gev); R['b_imb3'] = st(Fg['imb3'], gev); R['b_imb5'] = st(Fg['imb5'], gev); R['b_imb10'] = st(Fg['imb10'], gev); R['b_imb5_s'] = st(Fg['imb5'], gsv)
    R['b_micro'] = st(Fg['micro'], gev); R['b_pslope'] = st(Fg['pslope'], gev); R['b_dwm_dev'] = st(Fg['dwm_dev'], gev); R['b_dwm_d'] = st(Fg['dwm'], gev) - st(Fg['dwm'], gsv)
    R['b_spr'] = st(Fg['spr'], gev); R['b_spr_s'] = st(Fg['spr'], gsv); R['b_dep'] = st(Fg['dep'], gev); R['b_dep_s'] = st(Fg['dep'], gsv); R['b_deprel'] = st(Fg['deprel'], gev)
    R['b_wB_r'] = st(Fg['wB_r'], gev); R['b_wB_d'] = st(Fg['wB_d'], gev); R['b_wA_r'] = st(Fg['wA_r'], gev); R['b_wA_d'] = st(Fg['wA_d'], gev)
    R['b_wB_new'] = out_wall[:, 0]; R['b_wB_pull'] = out_wall[:, 1]; R['b_wA_new'] = out_wall[:, 2]; R['b_wA_pull'] = out_wall[:, 3]
    R['b_addB'] = _win(Fg['cAddB'], ge, gs); R['b_cancB'] = _win(Fg['cCancB'], ge, gs); R['b_addA'] = _win(Fg['cAddA'], ge, gs); R['b_cancA'] = _win(Fg['cCancA'], ge, gs)
    ps_e = np.searchsorted(pr, we, 'right') - 1; ps_s = np.searchsorted(pr, ws, 'right') - 1
    R['b_lcb'] = _win(Fg['cLcb'], ps_e, ps_s); R['b_lca'] = _win(Fg['cLca'], ps_e, ps_s)
    bs0 = st(Fg['bsz'][:, 0], gev); bs1 = st(Fg['bsz'][:, 0], gsv); a0 = st(Fg['asz'][:, 0], gev); a1 = st(Fg['asz'][:, 0], gsv)
    bp0 = st(Fg['bpx'][:, 0], gev); bp1 = st(Fg['bpx'][:, 0], gsv); ap0 = st(Fg['apx'][:, 0], gev); ap1 = st(Fg['apx'][:, 0], gsv)
    R['b_qB'] = np.where(bp0 == bp1, (bs0 - bs1) / np.maximum(bs1, 1), np.nan)   # touch bid size change over the bar when the bid price is unchanged (queue depletion < 0), else NaN
    R['b_qA'] = np.where(ap0 == ap1, (a0 - a1) / np.maximum(a1, 1), np.nan)
    R['b_bs0'] = bs0; R['b_as0'] = a0                                              # touch sizes at close
    g1t = Fg['g1ts'] + shift_ns if shift_ns else Fg['g1ts']
    g1e = np.searchsorted(g1t, we, 'right') - 1; g1s = np.searchsorted(g1t, ws, 'right') - 1
    R['b_ofi'] = _win(Fg['cOFI'], g1e, g1s)
    R['b_iceB'] = _win(Fg['cIceB'], ps_e, ps_s); R['b_iceA'] = _win(Fg['cIceA'], ps_e, ps_s)
    R['b_swdn'] = out_wall[:, 6]; R['b_swup'] = out_wall[:, 7]; R['b_swmdn'] = out_wall[:, 8]; R['b_swmup'] = out_wall[:, 9]; R['b_swvdn'] = out_wall[:, 10]; R['b_swvup'] = out_wall[:, 11]
    R['b_swrdn'] = _win(Fg['cSwL'], ps_e, ps_s); R['b_swrup'] = _win(Fg['cSwH'], ps_e, ps_s)
    for j, c in enumerate(TAPE_COLS): R[c] = out_tape[:, j]
    for c in BOOK_COLS:
        R[c] = np.where(okg, R[c], np.nan)
    return R

def pack_f16(R):
    out = {}
    for c in FCOLS:
        v = np.asarray(R[c], dtype=np.float64); out[c] = np.clip(v, -F16, F16).astype(np.float16)
    return out
```
### FEATURE VALUES (t_run_end, t_run_vol) AND TRIGGER DECISIONS: the 60-bar vector and every London bar with |t_run_vol| >= 15 on 2026-11-06 / 11-09 / 11-10 (computed with the code above on the EX-RM first-record bars joined to the feat_c store; bars whose store row does not match show NO-FEATURE)
### 60-BAR VECTOR: the 60 bars of row time_m_2 ending at the last London LNF09 trigger signal bar, 2026-11-10 (bar index 636682); all bars are London unless the 60 reach back into the Asia session (the row is continuous)
| bar close ET | O | H | L | C | volume | t_run_end (signed prints) | t_run_vol (signed contracts) | level (x>=15 L, x<=-15 S, BEFORE the fade swap) | trigger edge after the fade swap (x>=15 -> SHORT, x<=-15 -> LONG) | feature row |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-10 05:58:00 | 27918.50 | 27936.50 | 27917.25 | 27930.25 | 310 | -3 | -3 |  |  | ok |
| 2026-11-10 06:00:00 | 27929.50 | 27949.00 | 27929.25 | 27947.25 | 202 | -1 | -1 |  |  | ok |
| 2026-11-10 06:02:00 | 27947.00 | 27953.00 | 27907.25 | 27909.00 | 527 | -2 | -3 |  |  | ok |
| 2026-11-10 06:04:00 | 27910.75 | 27929.00 | 27910.75 | 27920.00 | 124 | +1 | +1 |  |  | ok |
| 2026-11-10 06:06:00 | 27925.50 | 27926.25 | 27908.00 | 27911.25 | 225 | -1 | -2 |  |  | ok |
| 2026-11-10 06:08:00 | 27911.75 | 27930.75 | 27900.00 | 27913.25 | 352 | -2 | -2 |  |  | ok |
| 2026-11-10 06:10:00 | 27914.75 | 27931.25 | 27907.50 | 27931.25 | 300 | +4 | +4 |  |  | ok |
| 2026-11-10 06:12:00 | 27932.25 | 27943.25 | 27931.00 | 27941.00 | 141 | -7 | -8 |  |  | ok |
| 2026-11-10 06:14:00 | 27939.00 | 27953.00 | 27937.50 | 27951.50 | 252 | +1 | +1 |  |  | ok |
| 2026-11-10 06:16:00 | 27950.50 | 27958.25 | 27940.50 | 27956.75 | 218 | -2 | -2 |  |  | ok |
| 2026-11-10 06:18:00 | 27955.50 | 27960.00 | 27937.75 | 27940.00 | 125 | +2 | +5 |  |  | ok |
| 2026-11-10 06:20:00 | 27940.25 | 27950.50 | 27938.50 | 27947.00 | 63 | -4 | -4 |  |  | ok |
| 2026-11-10 06:22:00 | 27944.75 | 27957.25 | 27941.25 | 27953.25 | 143 | +5 | +6 |  |  | ok |
| 2026-11-10 06:24:00 | 27954.75 | 27961.25 | 27949.25 | 27952.25 | 109 | -2 | -2 |  |  | ok |
| 2026-11-10 06:26:00 | 27954.75 | 27966.25 | 27952.50 | 27964.00 | 131 | -2 | -3 |  |  | ok |
| 2026-11-10 06:28:00 | 27964.75 | 27964.75 | 27949.00 | 27953.75 | 108 | -3 | -4 |  |  | ok |
| 2026-11-10 06:30:00 | 27955.00 | 27963.25 | 27950.75 | 27959.50 | 176 | -1 | -1 |  |  | ok |
| 2026-11-10 06:32:00 | 27957.75 | 27959.00 | 27936.00 | 27936.00 | 153 | -2 | -3 |  |  | ok |
| 2026-11-10 06:34:00 | 27937.50 | 27952.75 | 27928.25 | 27952.75 | 240 | +1 | +1 |  |  | ok |
| 2026-11-10 06:36:00 | 27951.50 | 27974.75 | 27951.50 | 27963.00 | 350 | +1 | +1 |  |  | ok |
| 2026-11-10 06:38:00 | 27966.25 | 27967.00 | 27955.25 | 27959.50 | 170 | +3 | +4 |  |  | ok |
| 2026-11-10 06:40:00 | 27960.00 | 27960.00 | 27953.25 | 27958.00 | 75 | -2 | -2 |  |  | ok |
| 2026-11-10 06:42:00 | 27956.00 | 27956.00 | 27911.75 | 27915.75 | 619 | +1 | +1 |  |  | ok |
| 2026-11-10 06:44:00 | 27914.25 | 27927.25 | 27908.25 | 27917.50 | 251 | -2 | -3 |  |  | ok |
| 2026-11-10 06:46:00 | 27919.00 | 27927.50 | 27909.50 | 27924.00 | 254 | +2 | +2 |  |  | ok |
| 2026-11-10 06:48:00 | 27923.50 | 27929.00 | 27916.25 | 27926.75 | 178 | +3 | +4 |  |  | ok |
| 2026-11-10 06:50:00 | 27929.75 | 27949.00 | 27929.75 | 27939.25 | 249 | -1 | -1 |  |  | ok |
| 2026-11-10 06:52:00 | 27941.00 | 27945.25 | 27938.25 | 27941.75 | 145 | -5 | -5 |  |  | ok |
| 2026-11-10 06:54:00 | 27940.50 | 27943.00 | 27933.25 | 27937.00 | 78 | +3 | +3 |  |  | ok |
| 2026-11-10 06:56:00 | 27933.25 | 27940.00 | 27916.25 | 27921.25 | 350 | -3 | -4 |  |  | ok |
| 2026-11-10 06:58:00 | 27924.25 | 27935.50 | 27918.25 | 27930.50 | 196 | -8 | -8 |  |  | ok |
| 2026-11-10 07:00:00 | 27930.50 | 27943.50 | 27924.50 | 27940.00 | 155 | -2 | -2 |  |  | ok |
| 2026-11-10 07:02:00 | 27939.00 | 27940.50 | 27908.75 | 27912.00 | 475 | +6 | +7 |  |  | ok |
| 2026-11-10 07:04:00 | 27914.75 | 27940.50 | 27914.00 | 27936.00 | 199 | -2 | -2 |  |  | ok |
| 2026-11-10 07:06:00 | 27935.50 | 27935.50 | 27925.25 | 27934.00 | 193 | +2 | +2 |  |  | ok |
| 2026-11-10 07:08:00 | 27932.75 | 27935.00 | 27913.50 | 27919.50 | 263 | -2 | -2 |  |  | ok |
| 2026-11-10 07:10:00 | 27920.50 | 27931.00 | 27909.00 | 27921.50 | 248 | +5 | +5 |  |  | ok |
| 2026-11-10 07:12:00 | 27923.75 | 27924.25 | 27903.50 | 27914.50 | 234 | -1 | -1 |  |  | ok |
| 2026-11-10 07:14:00 | 27914.50 | 27916.75 | 27904.75 | 27905.75 | 258 | -3 | -3 |  |  | ok |
| 2026-11-10 07:16:00 | 27910.00 | 27930.00 | 27906.25 | 27930.00 | 228 | +5 | +11 |  |  | ok |
| 2026-11-10 07:18:00 | 27932.00 | 27935.00 | 27927.50 | 27935.00 | 373 | +6 | +6 |  |  | ok |
| 2026-11-10 07:20:00 | 27934.25 | 27935.00 | 27905.75 | 27917.00 | 454 | -1 | -2 |  |  | ok |
| 2026-11-10 07:22:00 | 27917.00 | 27931.75 | 27915.50 | 27926.25 | 250 | -1 | -1 |  |  | ok |
| 2026-11-10 07:24:00 | 27926.50 | 27953.50 | 27926.50 | 27952.00 | 361 | +2 | +2 |  |  | ok |
| 2026-11-10 07:26:00 | 27952.25 | 27952.75 | 27933.50 | 27945.25 | 321 | -1 | -1 |  |  | ok |
| 2026-11-10 07:28:00 | 27945.00 | 27952.25 | 27923.00 | 27931.50 | 316 | -2 | -2 |  |  | ok |
| 2026-11-10 07:30:00 | 27931.25 | 27932.00 | 27906.75 | 27914.25 | 277 | +12 | +18 | L | SHORT | ok |
| 2026-11-10 07:32:00 | 27911.00 | 27911.75 | 27890.25 | 27892.50 | 608 | +2 | +2 |  |  | ok |
| 2026-11-10 07:34:00 | 27891.75 | 27907.00 | 27877.75 | 27891.25 | 723 | -1 | -1 |  |  | ok |
| 2026-11-10 07:36:00 | 27892.00 | 27906.50 | 27889.50 | 27901.50 | 319 | -2 | -2 |  |  | ok |
| 2026-11-10 07:38:00 | 27902.75 | 27934.00 | 27898.00 | 27923.00 | 469 | -4 | -6 |  |  | ok |
| 2026-11-10 07:40:00 | 27924.00 | 27932.25 | 27913.50 | 27922.00 | 355 | +2 | +3 |  |  | ok |
| 2026-11-10 07:42:00 | 27921.50 | 27929.75 | 27905.50 | 27907.00 | 344 | -4 | -6 |  |  | ok |
| 2026-11-10 07:44:00 | 27907.75 | 27908.50 | 27884.75 | 27888.75 | 450 | +5 | +8 |  |  | ok |
| 2026-11-10 07:46:00 | 27889.00 | 27899.00 | 27881.00 | 27886.75 | 405 | -7 | -10 |  |  | ok |
| 2026-11-10 07:48:00 | 27889.75 | 27895.25 | 27875.25 | 27886.00 | 300 | +15 | +22 | L | SHORT | ok |
| 2026-11-10 07:50:00 | 27886.00 | 27908.25 | 27883.25 | 27904.50 | 293 | +1 | +1 |  |  | ok |
| 2026-11-10 07:52:00 | 27904.75 | 27920.25 | 27904.75 | 27913.25 | 382 | +2 | +3 |  |  | ok |
| 2026-11-10 07:54:00 | 27911.75 | 27911.75 | 27885.00 | 27885.50 | 362 | +6 | +10 |  |  | ok |
| 2026-11-10 07:56:00 | 27888.00 | 27888.25 | 27877.75 | 27885.50 | 328 | -14 | -19 | S | LONG | ok |

#### 20261106: London bars 195, with feature row 195, bars with |t_run_vol| >= 15: 5, trigger edges (signals, all London bars): 5
| bar close ET | O | H | L | C | volume | t_run_end (signed prints) | t_run_vol (signed contracts) | level (x>=15 L, x<=-15 S, BEFORE the fade swap) | trigger edge after the fade swap (x>=15 -> SHORT, x<=-15 -> LONG) | feature row |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-06 02:08:00 | 26939.25 | 26939.25 | 26890.75 | 26904.00 | 659 | +10 | +15 | L | SHORT | ok |
| 2026-11-06 02:14:00 | 26922.50 | 26928.25 | 26896.75 | 26928.25 | 248 | +18 | +29 | L | SHORT | ok |
| 2026-11-06 05:04:00 | 27136.75 | 27138.00 | 27111.25 | 27127.25 | 506 | +11 | +16 | L | SHORT | ok |
| 2026-11-06 07:38:00 | 27134.50 | 27174.25 | 27127.75 | 27136.00 | 660 | -11 | -18 | S | LONG | ok |
| 2026-11-06 08:26:00 | 27171.25 | 27173.00 | 27137.00 | 27138.50 | 440 | -12 | -20 | S | LONG | ok |

#### 20261109: London bars 195, with feature row 195, bars with |t_run_vol| >= 15: 3, trigger edges (signals, all London bars): 2
| bar close ET | O | H | L | C | volume | t_run_end (signed prints) | t_run_vol (signed contracts) | level (x>=15 L, x<=-15 S, BEFORE the fade swap) | trigger edge after the fade swap (x>=15 -> SHORT, x<=-15 -> LONG) | feature row |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-09 02:46:00 | 26886.00 | 26887.25 | 26802.25 | 26809.50 | 1198 | +18 | +20 | L | SHORT | ok |
| 2026-11-09 02:48:00 | 26811.00 | 26815.75 | 26751.25 | 26787.75 | 1790 | +16 | +16 | L |  | ok |
| 2026-11-09 07:54:00 | 27337.25 | 27341.25 | 27313.00 | 27328.00 | 1418 | +37 | +61 | L | SHORT | ok |

#### 20261110: London bars 195, with feature row 195, bars with |t_run_vol| >= 15: 4, trigger edges (signals, all London bars): 4
| bar close ET | O | H | L | C | volume | t_run_end (signed prints) | t_run_vol (signed contracts) | level (x>=15 L, x<=-15 S, BEFORE the fade swap) | trigger edge after the fade swap (x>=15 -> SHORT, x<=-15 -> LONG) | feature row |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-10 02:26:00 | 27955.75 | 27963.75 | 27955.75 | 27959.25 | 121 | +10 | +36 | L | SHORT | ok |
| 2026-11-10 07:30:00 | 27931.25 | 27932.00 | 27906.75 | 27914.25 | 277 | +12 | +18 | L | SHORT | ok |
| 2026-11-10 07:48:00 | 27889.75 | 27895.25 | 27875.25 | 27886.00 | 300 | +15 | +22 | L | SHORT | ok |
| 2026-11-10 07:56:00 | 27888.00 | 27888.25 | 27877.75 | 27885.50 | 328 | -14 | -19 | S | LONG | ok |

