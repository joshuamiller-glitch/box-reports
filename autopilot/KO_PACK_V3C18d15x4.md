# KO_PACK_V3C18d15x4: V3C18d15 (Asia, time_m_4 4-minute bars, ATR-channel breakout extension WITH, filters vwap+lb20+vr800_1.5+B_adx_di, bracket e_t120_s15_T0_cd5, 15-minute open delay, x4) - build pack (EX-LON for order 2015Z item 2; research only; CORRECTED live scale)

**Labels.** EXACT engine (1 lot, bare book, fee in, 42 months, IN-SAMPLE; Asia_GATE_V3C_exact.csv, cid V3T2N0232 = V3C18, no delay): P0..P4 +14,451 / +14,834 / +4,526 / +5,533 / +16,197; Aug-Oct 2023 -1,845, Jan-Mar 2025 +4,288; max DD 9,023; worst week 2,263; 42 months +53,138; 927 trades (the d15 event file has 956 events vs 1,012 without the delay); long share 0.537; all five periods positive True. ON v93 (EX-FIT R98 exact TG set TL3_EXF_R98_AS_V3C18d15_x4_TG, whole book): +4,010k (104.6% of v93) / DD 29.4k / ww -20.7k / score 136.5 vs 124.1; luck 29 of 30; held-out 8 / 8; WF(a) 63%; nested 8 / 7. GATE (EX-GATE, v93 gates): the only Asia add with a full plateau: rank 10 of 72 brackets (70% of best), 61 brackets positive in >= 4 periods, bracket neighbours 5 / 5 and 5 / 5, trigger neighbours 5 / 5 and 4 / 5, rows time_m_3 5 / 5 and time_m_5 2 / 5, drift 100 / 100 / 100. The trade list is the TAPE chain at 1 lot on the EX-RM first-record time_m_4 row; the exact engine and the tape differ by period.
**Class:** WITH, an ATR-channel breakout EXTENSION (the move beyond the channel continues) = TREND, not a fade.
**Row type:** `time_m_4` = 4-MINUTE = 240-SECOND bars anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts) / 240 s)); merged prints are bucketed at the FIRST record's time (EX-RM first-record bars); a bar exists only if it has a print; close time = bucket end; the last truncated bucket of a session = part 1 (never a signal bar). Builder code (time_bars) verbatim in the appendix below.

## BUILD SPEC
Cell: row `time_m_4`, base `LAD_bands_atrchan_break_ext_14266_both_WITH` = trig_bands_atrchan / break_ext / {"n": 20, "atr": 14, "k": 4.0} (ATR-channel breakout extension, WITH: 20-bar channel, ATR 14, k 4.0), filter set `vwap+lb20+vr800_1.5+B_adx_di` (VWAP side, 20-bar lookback state, volume-ratio filter vr800 at 1.5, ADX/DI state), bracket `e_t120_s15_T0_cd5` = target 120 pt, stop 15 pt (rr 8.0), no time exit (T0), market entry at t_close + 1 s, one position per book, cooldown 5 bars of the row (4-minute bars), session window Asia 18:00-02:00 ET (sess_id % 10 == 0, part 0, flat at 02:00 ET), **15-minute open delay (no entry 18:00-18:15 ET)**, 1 lot in this page's lists, fee $4.84 per lot per round trip.

## EXIT KEYS, MANAGER AND LAYERS (exact set TL3_EXF_R98_AS_V3C18d15_x4_TG, EX-FIT, size-neutral fills + size-neutral targets (TG), v93 Asia)
**Which manager the exact set used: the session's IR manager `ls_mgr` (th_ls) with the cell's rr only = the PLAIN BRACKET (stop and target are the bracket points, no cut, no give-back, no trail): stream MF10, rr 8.0 (= target / stop = 120 / 15), sess 'AS' (Asia), range forecast uw_range_forecast, one-new-extreme re-entry rule as the other Asia books (mxre one_new_extreme from 18:00).** NO 'G keep=..% arm=..%' key, no CUT, no TR on this stream in the exact set (label: the manager was copied from the V3C18_15 add; the joint with keys, e.g. TL3_EXF_R112_AS_V3C18d15_x4_*_TG with G30_75 / G50_67 / G50_75 / C15_50 / C30_50 / T60 / T120 variants, exists as sets from EX-FIT; no result is quoted here).
Lots 4 (events file /mnt/l2/l2vast/_layers/ev_lots/ASA_R98_V3C18d15_x4.parquet (956 events, 4 lots), lots column 4). **Asia 15-minute open delay: applies** (no entry between 18:00 and 18:15 ET); events removed by it: 56 of 1,012 (HF_V3C18 has 1,012 events, HF_V3C18d15 956: the 15-min filter drops 56).
Same-set neighbours (Asia F2 v93, the other four streams, for the build): MX02 MF1 2 lots (rr 0.667, CUT at 30 pts x 0.5), MX16 MF2 6 lots (rr 4.0, G keep=85% arm=50% [gb 0.5 / 0.85], CUT at 15 pts x 0.5, 15-min delay), N0122 MF3 2 lots (rr 2.0, TR 0.5 / 1.0, CUT 15 / 0.5, 60-min delay), N0083 MF4 8 lots (rr 0.667, no key).
Layers on the Asia stack (tags MF1, MF2, MF3, MF4, MF10), every cap lots-scaled: stack cap loss **22,000** (= 18,000 x (18 + 4) / 18; the d1 Asia stack is 18 lots with 18,000; profit cap 0), sizer thr 0.4 / lo 0.5 on all tags, DLC consec N = 3 (pause 0) on the five tags, size-neutral fills (dx_sizeneutral) and size-neutral targets (dx_sizeneutral_tgt).


## BAR SIZE AND BAR COUNTS (Asia session, sess_id % 10 == 0; part 0 = signal bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| time_m_4 bar size | 240 s | no bars | 240 s | 240 s | 240 s |
| Asia bars (signal bars) | 120 (119) | 0 (store hole) | 120 (119) | 120 (119) | 120 (119) |


## TRADE LIST, trading dates 2026-10-30, 11-06, 11-09, 11-10 (tape chain, 1 lot, same code path as the exact-table tape numbers; prices = first print at / after the stamped time; the fill adds the measured adverse slip, inside gross pts)
HOLE: our tick store has NO Asia bars for trading dates 2026-11-02, 11-03, 11-04 and 11-05 (0 bars in every row). Trading date D's Asia session runs 18:00 ET D-1 to 02:00 ET D; 2026-11-06 starts 2026-11-05 18:00 ET and is complete, 11-09 starts Sunday 11-08 18:00 ET, 11-10 starts 11-09 18:00 ET. Check dates on this data: 2026-10-30, 11-06, 11-09, 11-10.

### TRADE LIST V3C18 (cell time_m_4 bands_atrchan_break_ext_14266_both_WITH vwap+lb20+vr800_1.5+B_adx_di e_t120_s15_T0_cd5; bars /mnt/l2/l2vast/_london/bars_tm/time_m_4; tape chain 1 lot; Asia entries (sess code 0); 1009 trades in the whole history, 5 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-29 18:32:00 | -1 | 2026-10-29 18:32:01 | 29095.25 | 2026-10-29 18:36:17 | 29109.00 | -15.37 | -312 |
| 20261030 | 2026-10-29 20:44:00 | -1 | 2026-10-29 20:44:01 | 28986.50 | 2026-10-29 20:44:12 | 29001.50 | -15.37 | -312 |
| 20261030 | 2026-10-30 00:20:00 | +1 | 2026-10-30 00:20:01 | 28977.75 | 2026-10-30 01:59:59 | 28979.75 | +1.63 | +28 |
| 20261109 | 2026-11-09 01:36:00 | -1 | 2026-11-09 01:36:01 | 27064.50 | 2026-11-09 01:38:36 | 27080.00 | -15.87 | -322 |
| 20261110 | 2026-11-09 19:52:00 | -1 | 2026-11-09 19:52:01 | 27992.50 | 2026-11-09 20:00:08 | 28007.25 | -15.37 | -312 |

No trade on a date = no eligible signal taken, or no bars: the tick store has NO Asia bars for trading dates 2026-11-02 .. 11-05 (the 11-04 tape day file is absent and the 11-05 file starts at 11:00 ET). The trade list does not apply the 15-min open delay itself: a trade whose signal bar closes 18:00-18:15 ET must be dropped (none is in the list below unless marked).


## SIGNALS (every eligible base signal on 30 Oct and 6, 9, 10 Nov with PASS / BLOCK per filter; TAKEN = traded; signals closing 18:00-18:15 ET are marked NOT TRADED by the 15-minute open delay)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_4`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s15_T0_cd5`: target 120 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 4 eligible Asia signals listed (the date has 20 base signals in all sessions; the other 16 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-10-29 18:32:00 | 317949 | E | -1 | -1 | PASS c29098.00<vw29132.43 | PASS  | PASS vr1.428 | PASS state-1 | PASS | TAKEN
2026-10-29 20:44:00 | 317982 | E | -1 | -1 | PASS c28987.75<vw29085.72 | PASS  | PASS vr1.120 | PASS state-1 | PASS | TAKEN
2026-10-30 00:20:00 | 318036 | E | +1 | +1 | PASS c28975.50>vw28964.30 | PASS  | PASS vr0.817 | PASS state+1 | PASS | TAKEN
2026-10-30 01:08:00 | 318048 | E | +1 | +1 | PASS c29023.50>vw28967.86 | BLOCK  | PASS vr0.781 | PASS state+1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_4`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s15_T0_cd5`: target 120 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 6 eligible Asia signals listed (the date has 21 base signals in all sessions; the other 15 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-05 18:20:00 | 318382 | E | -1 | -1 | PASS c26391.75<vw26533.81 | PASS  | BLOCK vr2.212 | PASS state-1 | BLOCK | -
2026-11-05 19:08:00 | 318394 | E | +1 | +1 | PASS c26773.75>vw26573.84 | PASS  | BLOCK vr2.311 | PASS state+1 | BLOCK | -
2026-11-05 21:24:00 | 318428 | E | +1 | +1 | PASS c27113.00>vw26787.63 | PASS  | BLOCK vr1.700 | PASS state+1 | BLOCK | -
2026-11-05 21:40:00 | 318432 | E | +1 | +1 | PASS c27109.50>vw26805.57 | BLOCK  | BLOCK vr1.601 | PASS state+1 | BLOCK | -
2026-11-05 21:48:00 | 318434 | E | +1 | +1 | PASS c27112.75>vw26810.34 | BLOCK  | BLOCK vr1.543 | PASS state+1 | BLOCK | -
2026-11-05 23:04:00 | 318453 | E | -1 | -1 | BLOCK c26948.00<vw26845.22 | PASS  | PASS vr1.173 | PASS state-1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_4`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s15_T0_cd5`: target 120 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 7 eligible Asia signals listed (the date has 21 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-08 18:08:00 | 318725 | E | +1 | +1 | PASS c27111.50>vw26995.86 | BLOCK  | PASS vr1.324 | PASS state+1 | BLOCK | -  <-- 15-MIN OPEN DELAY (18:00-18:15 ET): NOT TRADED
2026-11-08 20:52:00 | 318766 | E | +1 | +1 | PASS c27145.25>vw27023.80 | BLOCK  | PASS vr1.367 | BLOCK state-1 | BLOCK | -
2026-11-08 21:08:00 | 318770 | E | +1 | +1 | PASS c27192.25>vw27032.58 | PASS  | PASS vr1.302 | BLOCK state-1 | BLOCK | -
2026-11-09 00:12:00 | 318816 | E | -1 | -1 | BLOCK c27137.50<vw27099.76 | PASS  | PASS vr0.724 | PASS state-1 | BLOCK | -
2026-11-09 00:48:00 | 318825 | E | -1 | -1 | BLOCK c27145.00<vw27102.80 | BLOCK  | PASS vr0.677 | PASS state-1 | BLOCK | -
2026-11-09 01:20:00 | 318833 | E | -1 | -1 | PASS c27088.50<vw27103.06 | BLOCK  | PASS vr0.719 | PASS state-1 | BLOCK | -
2026-11-09 01:36:00 | 318837 | E | -1 | -1 | PASS c27062.50<vw27102.76 | PASS  | PASS vr0.771 | PASS state-1 | PASS | TAKEN
```
##### trading date 20261110: 5 eligible Asia signals listed (the date has 21 base signals in all sessions; the other 16 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | break20 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 19:52:00 | 319097 | E | -1 | -1 | PASS c27991.00<vw28051.87 | PASS  | PASS vr0.594 | PASS state-1 | PASS | TAKEN
2026-11-09 20:12:00 | 319102 | E | -1 | -1 | PASS c27932.75<vw28031.17 | PASS  | PASS vr0.818 | BLOCK state+1 | BLOCK | -
2026-11-09 22:36:00 | 319138 | E | -1 | -1 | PASS c27941.25<vw28013.95 | PASS  | PASS vr0.535 | BLOCK state+1 | BLOCK | -
2026-11-09 23:56:00 | 319158 | E | +1 | +1 | BLOCK c27966.25>vw27990.86 | PASS  | PASS vr0.542 | PASS state+1 | BLOCK | -
2026-11-10 00:08:00 | 319161 | E | +1 | +1 | BLOCK c27962.75>vw27990.24 | BLOCK  | PASS vr0.547 | PASS state+1 | BLOCK | -
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300, SESS=0; trigger module and every filter verbatim, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_4, 320454 bars, row first bar 2023-04-02 18:04:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_bands_atrchan_break_ext_14266_both_WITH; filter set vwap+lb20+vr800_1.5+B_adx_di; mask 132113)
- last PASS signal bar of this run = 320210 (2026-11-13 00:52:00 ET); base signals in eligible Asia bars 5811, pass 1404 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell V3C18: row time_m_4, trigger trig_bands_atrchan / break_ext / {"n": 20, "atr": 14, "k": 4.0}, filter set vwap+lb20+vr800_1.5+B_adx_di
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
#### Trigger: trig_bands_atrchan variant break_ext {"n": 20, "atr": 14, "k": 4.0} (WITH); module source verbatim:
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
- Bands as coded in `_bands` above: up / lo from the module formula with parameters {"n": 20, "atr": 14, "k": 4.0}; events from bandlib.events kind 'break' (N 2 for walk): break = first close beyond the band (edge), walk = the N-th consecutive close beyond, fade = close back inside after an outside close; native warm-up / clock conversion via bandlib spb_ref on the row's first 2000 bars; part = 1 bars never signal.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:04:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (0,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 0 (Asia, 18:00-02:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
- Flat at the session end (Asia: 02:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0, 4, 10, 17. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_adx_di | up | lo | warm_ok | module side | trade side | bits (word & mask == mask) L,S
320151 | 2026-11-12 20:56:00 | 28567.25 | 28571.00 | 28561.25 | 28566.00 | 322 | -20 | 0 | 28522.80 | 28.086 | 36.205 | 36.210 | 0.776 | 0.776 | 1 | 28558.59 | 28460.91 | 1 | 0 | 0 | L0S0
320152 | 2026-11-12 21:00:00 | 28565.75 | 28572.75 | 28561.50 | 28570.75 | 241 | 5 | 0 | 28523.13 | 26.883 | 35.955 | 36.178 | 0.748 | 0.743 | 1 | 28553.78 | 28465.72 | 1 | 0 | 0 | L0S0
320153 | 2026-11-12 21:04:00 | 28570.00 | 28582.25 | 28559.50 | 28577.50 | 637 | 37 | 0 | 28524.04 | 26.588 | 35.823 | 36.162 | 0.742 | 0.735 | 1 | 28552.60 | 28475.90 | 1 | 0 | 0 | L1S0
320154 | 2026-11-12 21:08:00 | 28577.00 | 28578.50 | 28554.25 | 28560.25 | 603 | -125 | 0 | 28524.73 | 26.421 | 35.707 | 36.147 | 0.740 | 0.731 | 1 | 28551.93 | 28476.57 | 1 | 0 | 0 | L0S0
320155 | 2026-11-12 21:12:00 | 28559.25 | 28567.75 | 28542.25 | 28558.25 | 754 | -98 | 0 | 28525.39 | 26.355 | 35.605 | 36.133 | 0.740 | 0.729 | 1 | 28551.67 | 28476.83 | 1 | 0 | 0 | L0S0
320156 | 2026-11-12 21:16:00 | 28558.00 | 28563.75 | 28501.25 | 28512.50 | 1015 | -219 | 0 | 28525.40 | 28.937 | 35.874 | 36.166 | 0.807 | 0.800 | -1 | 28562.00 | 28466.50 | 1 | 0 | 0 | L0S0
320157 | 2026-11-12 21:20:00 | 28512.25 | 28523.50 | 28506.00 | 28521.00 | 568 | 98 | 0 | 28525.27 | 28.120 | 35.690 | 36.143 | 0.788 | 0.778 | -1 | 28558.73 | 28469.77 | 1 | 0 | 0 | L0S0
320158 | 2026-11-12 21:24:00 | 28521.50 | 28529.25 | 28505.00 | 28517.50 | 424 | -66 | 0 | 28525.18 | 27.844 | 35.576 | 36.128 | 0.783 | 0.771 | -1 | 28557.63 | 28470.87 | 1 | 0 | 0 | L0S0
320159 | 2026-11-12 21:28:00 | 28518.75 | 28518.75 | 28484.25 | 28507.25 | 783 | 13 | 0 | 28524.74 | 28.319 | 35.565 | 36.126 | 0.796 | 0.784 | -1 | 28583.03 | 28468.97 | 1 | 0 | 0 | L0S0
320160 | 2026-11-12 21:32:00 | 28507.50 | 28540.25 | 28507.50 | 28533.75 | 713 | 101 | 0 | 28524.79 | 28.654 | 35.540 | 36.122 | 0.806 | 0.793 | -1 | 28584.36 | 28467.64 | 1 | 0 | 0 | L0S0
320161 | 2026-11-12 21:36:00 | 28534.75 | 28548.00 | 28526.00 | 28533.50 | 510 | 12 | 0 | 28524.93 | 28.178 | 35.404 | 36.105 | 0.796 | 0.780 | -1 | 28596.96 | 28469.54 | 1 | 0 | 0 | L0S0
320162 | 2026-11-12 21:40:00 | 28534.00 | 28539.25 | 28525.00 | 28537.50 | 241 | -3 | 0 | 28524.98 | 27.183 | 35.193 | 36.077 | 0.772 | 0.753 | -1 | 28592.98 | 28473.52 | 1 | 0 | 0 | L0S0
320163 | 2026-11-12 21:44:00 | 28536.75 | 28538.25 | 28505.50 | 28507.00 | 523 | -89 | 0 | 28524.88 | 27.581 | 35.168 | 36.073 | 0.784 | 0.765 | -1 | 28594.57 | 28471.93 | 1 | 0 | 0 | L0S0
320164 | 2026-11-12 21:48:00 | 28506.75 | 28511.75 | 28490.50 | 28501.25 | 457 | 19 | 0 | 28524.62 | 27.129 | 35.029 | 36.055 | 0.774 | 0.752 | -1 | 28592.77 | 28473.73 | 1 | 0 | 0 | L0S0
320165 | 2026-11-12 21:52:00 | 28499.75 | 28508.25 | 28474.75 | 28476.00 | 436 | -118 | 0 | 28524.21 | 27.584 | 35.014 | 36.051 | 0.788 | 0.765 | -1 | 28585.09 | 28471.91 | 1 | 0 | 0 | L0S1
320166 | 2026-11-12 21:56:00 | 28476.50 | 28489.50 | 28460.75 | 28484.50 | 671 | 31 | 0 | 28523.49 | 27.667 | 34.951 | 36.042 | 0.792 | 0.768 | -1 | 28571.42 | 28471.58 | 1 | 0 | 0 | L0S0
320167 | 2026-11-12 22:00:00 | 28487.50 | 28498.25 | 28480.75 | 28483.75 | 328 | 0 | 0 | 28523.21 | 26.941 | 34.777 | 36.019 | 0.775 | 0.748 | -1 | 28568.51 | 28474.49 | 1 | 0 | 0 | L0S0
320168 | 2026-11-12 22:04:00 | 28485.25 | 28510.75 | 28484.75 | 28495.50 | 444 | 28 | 0 | 28522.94 | 26.945 | 34.699 | 36.008 | 0.777 | 0.748 | -1 | 28568.53 | 28474.47 | 1 | 0 | 0 | L0S0
320169 | 2026-11-12 22:08:00 | 28498.00 | 28503.50 | 28487.00 | 28489.00 | 302 | -2 | 0 | 28522.74 | 26.199 | 34.517 | 35.983 | 0.759 | 0.728 | -1 | 28565.55 | 28477.45 | 1 | 0 | 0 | L0S0
320170 | 2026-11-12 22:12:00 | 28490.25 | 28490.50 | 28452.00 | 28463.25 | 770 | -142 | 0 | 28521.79 | 27.078 | 34.557 | 35.987 | 0.784 | 0.752 | -1 | 28560.31 | 28473.94 | 1 | -1 | -1 | L0S0
320171 | 2026-11-12 22:16:00 | 28461.75 | 28467.50 | 28445.75 | 28447.50 | 572 | 6 | 0 | 28520.92 | 26.697 | 34.429 | 35.969 | 0.775 | 0.742 | -1 | 28552.54 | 28475.46 | 1 | 0 | 0 | L0S1
320172 | 2026-11-12 22:20:00 | 28448.50 | 28450.50 | 28432.25 | 28448.75 | 577 | 21 | 0 | 28519.94 | 26.094 | 34.267 | 35.947 | 0.761 | 0.726 | -1 | 28536.63 | 28477.87 | 1 | 0 | 0 | L0S0
320173 | 2026-11-12 22:24:00 | 28449.50 | 28455.25 | 28416.00 | 28421.25 | 749 | -143 | 0 | 28518.50 | 27.034 | 34.317 | 35.951 | 0.788 | 0.752 | -1 | 28524.13 | 28470.37 | 1 | 0 | 0 | L0S1
320174 | 2026-11-12 22:28:00 | 28422.75 | 28428.25 | 28409.00 | 28420.75 | 470 | -32 | 0 | 28517.50 | 26.478 | 34.166 | 35.930 | 0.775 | 0.737 | -1 | 28514.91 | 28461.84 | 1 | 0 | 0 | L0S0
320175 | 2026-11-12 22:32:00 | 28420.50 | 28423.25 | 28404.75 | 28414.50 | 467 | -19 | 0 | 28516.47 | 25.908 | 34.009 | 35.908 | 0.762 | 0.722 | -1 | 28508.38 | 28460.12 | 1 | 0 | 0 | L0S0
320176 | 2026-11-12 22:36:00 | 28414.25 | 28418.75 | 28388.50 | 28401.75 | 1129 | -115 | 0 | 28513.81 | 26.218 | 33.972 | 35.901 | 0.772 | 0.730 | -1 | 28493.37 | 28443.13 | 1 | 0 | 0 | L0S1
320177 | 2026-11-12 22:40:00 | 28401.00 | 28414.00 | 28388.25 | 28394.50 | 649 | 51 | 0 | 28512.29 | 26.184 | 33.890 | 35.888 | 0.773 | 0.730 | -1 | 28492.99 | 28443.26 | 1 | 0 | 0 | L0S0
320178 | 2026-11-12 22:44:00 | 28394.75 | 28412.75 | 28384.25 | 28402.50 | 536 | 68 | 0 | 28511.07 | 26.350 | 33.836 | 35.879 | 0.779 | 0.734 | -1 | 28489.65 | 28442.60 | 1 | 0 | 0 | L0S0
320179 | 2026-11-12 22:48:00 | 28401.75 | 28418.00 | 28400.75 | 28412.00 | 444 | 16 | 0 | 28510.17 | 25.700 | 33.670 | 35.856 | 0.763 | 0.717 | -1 | 28487.05 | 28445.20 | 1 | 0 | 0 | L0S0
320180 | 2026-11-12 22:52:00 | 28411.00 | 28415.25 | 28375.25 | 28376.25 | 575 | -193 | 0 | 28508.78 | 26.721 | 33.733 | 35.861 | 0.792 | 0.745 | -1 | 28482.14 | 28441.11 | 1 | 0 | 0 | L0S1
320181 | 2026-11-12 22:56:00 | 28375.75 | 28377.25 | 28352.25 | 28352.25 | 725 | -79 | 0 | 28506.68 | 26.598 | 33.646 | 35.847 | 0.791 | 0.742 | -1 | 28458.64 | 28432.86 | 1 | 0 | 0 | L0S1
320182 | 2026-11-12 23:00:00 | 28352.00 | 28369.25 | 28350.25 | 28356.00 | 537 | -41 | 0 | 28505.14 | 26.056 | 33.499 | 35.826 | 0.778 | 0.727 | -1 | 28454.47 | 28434.03 | 1 | 0 | 0 | L0S0
320183 | 2026-11-12 23:04:00 | 28354.00 | 28354.50 | 28315.25 | 28343.50 | 1253 | -105 | 0 | 28501.18 | 27.105 | 33.572 | 35.832 | 0.807 | 0.756 | -1 | 28423.67 | 28403.33 | 1 | 0 | 0 | L0S1
320184 | 2026-11-12 23:08:00 | 28344.25 | 28373.00 | 28339.00 | 28339.00 | 1026 | -4 | 0 | 28498.31 | 27.598 | 33.576 | 35.830 | 0.822 | 0.770 | -1 | 28425.64 | 28400.36 | 1 | 0 | 0 | L0S0
320185 | 2026-11-12 23:12:00 | 28340.25 | 28346.00 | 28327.50 | 28343.75 | 473 | 45 | 0 | 28496.93 | 26.948 | 33.425 | 35.809 | 0.806 | 0.753 | -1 | 28423.04 | 28402.96 | 1 | 0 | 0 | L0S0
320186 | 2026-11-12 23:16:00 | 28344.00 | 28365.75 | 28336.25 | 28363.25 | 501 | 91 | 0 | 28495.63 | 27.130 | 33.386 | 35.801 | 0.813 | 0.758 | -1 | 28423.77 | 28402.23 | 1 | 0 | 0 | L0S0
320187 | 2026-11-12 23:20:00 | 28362.00 | 28365.25 | 28339.50 | 28358.75 | 546 | -44 | 0 | 28494.24 | 27.032 | 33.310 | 35.788 | 0.812 | 0.755 | -1 | 28423.38 | 28402.62 | 1 | 0 | 0 | L0S0
320188 | 2026-11-12 23:24:00 | 28359.00 | 28379.00 | 28353.75 | 28356.00 | 630 | 26 | 0 | 28492.77 | 26.904 | 33.229 | 35.775 | 0.810 | 0.752 | -1 | 28422.87 | 28395.88 | 1 | 0 | 0 | L0S0
320189 | 2026-11-12 23:28:00 | 28356.50 | 28364.50 | 28349.50 | 28361.25 | 391 | -43 | 0 | 28491.84 | 26.054 | 33.047 | 35.749 | 0.788 | 0.729 | -1 | 28419.47 | 28386.28 | 1 | 0 | 0 | L0S0
320190 | 2026-11-12 23:32:00 | 28361.50 | 28381.75 | 28358.00 | 28367.00 | 444 | 16 | 0 | 28490.88 | 25.889 | 32.954 | 35.734 | 0.786 | 0.725 | -1 | 28418.81 | 28363.94 | 1 | 0 | 0 | L0S0
320191 | 2026-11-12 23:36:00 | 28365.50 | 28387.00 | 28363.00 | 28376.00 | 415 | 75 | 0 | 28490.04 | 25.754 | 32.864 | 35.719 | 0.784 | 0.721 | -1 | 28418.27 | 28352.23 | 1 | 0 | 0 | L0S0
320192 | 2026-11-12 23:40:00 | 28375.50 | 28386.00 | 28369.25 | 28372.50 | 340 | -36 | 0 | 28489.37 | 25.111 | 32.703 | 35.696 | 0.768 | 0.703 | -1 | 28415.70 | 28354.80 | 1 | 0 | 0 | L0S0
320193 | 2026-11-12 23:44:00 | 28372.25 | 28372.25 | 28349.50 | 28360.25 | 564 | -50 | 0 | 28488.12 | 24.961 | 32.606 | 35.680 | 0.766 | 0.700 | -1 | 28415.09 | 28328.41 | 1 | 0 | 0 | L0S0
320194 | 2026-11-12 23:48:00 | 28358.25 | 28381.75 | 28353.75 | 28366.50 | 427 | 45 | 0 | 28487.25 | 25.178 | 32.560 | 35.670 | 0.773 | 0.706 | -1 | 28415.96 | 28322.54 | 1 | 0 | 0 | L0S0
320195 | 2026-11-12 23:52:00 | 28368.00 | 28396.25 | 28367.75 | 28394.00 | 457 | 85 | 0 | 28486.46 | 25.504 | 32.532 | 35.663 | 0.784 | 0.715 | -1 | 28417.27 | 28316.73 | 1 | 0 | 0 | L0S0
320196 | 2026-11-12 23:56:00 | 28394.25 | 28399.50 | 28378.75 | 28390.75 | 390 | 18 | 0 | 28485.83 | 25.165 | 32.414 | 35.644 | 0.776 | 0.706 | -1 | 28415.91 | 28317.34 | 1 | 0 | 0 | L0S0
320197 | 2026-11-13 00:00:00 | 28389.50 | 28391.00 | 28355.50 | 28362.00 | 594 | 28 | 0 | 28484.68 | 25.903 | 32.445 | 35.644 | 0.798 | 0.727 | -1 | 28418.86 | 28314.39 | 1 | 0 | 0 | L0S0
320198 | 2026-11-13 00:04:00 | 28362.50 | 28362.50 | 28349.00 | 28357.25 | 611 | -79 | 0 | 28483.39 | 25.017 | 32.256 | 35.616 | 0.776 | 0.702 | -1 | 28415.32 | 28317.93 | 1 | 0 | 0 | L0S0
320199 | 2026-11-13 00:08:00 | 28357.75 | 28373.00 | 28352.75 | 28354.25 | 321 | 5 | 0 | 28482.74 | 24.676 | 32.136 | 35.597 | 0.768 | 0.693 | -1 | 28413.96 | 28316.54 | 1 | 0 | 0 | L0S0
320200 | 2026-11-13 00:12:00 | 28355.25 | 28383.25 | 28352.75 | 28373.25 | 362 | 52 | 0 | 28482.07 | 25.092 | 32.119 | 35.591 | 0.781 | 0.705 | -1 | 28415.62 | 28299.13 | 1 | 0 | 0 | L0S0
320201 | 2026-11-13 00:16:00 | 28375.75 | 28381.75 | 28365.00 | 28371.75 | 211 | -11 | 0 | 28481.70 | 24.497 | 31.965 | 35.567 | 0.766 | 0.689 | -1 | 28413.24 | 28301.51 | 1 | 0 | 0 | L0S0
320202 | 2026-11-13 00:20:00 | 28370.75 | 28371.00 | 28343.25 | 28352.25 | 554 | -132 | 0 | 28480.57 | 24.782 | 31.931 | 35.558 | 0.776 | 0.697 | -1 | 28414.38 | 28300.37 | 1 | 0 | 0 | L0S0
320203 | 2026-11-13 00:24:00 | 28352.50 | 28356.50 | 28335.50 | 28338.25 | 660 | -170 | 0 | 28479.13 | 24.512 | 31.821 | 35.540 | 0.770 | 0.690 | -1 | 28425.55 | 28301.45 | 1 | 0 | 0 | L0S0
320204 | 2026-11-13 00:28:00 | 28336.50 | 28347.75 | 28333.50 | 28337.25 | 576 | -154 | 0 | 28477.87 | 23.779 | 31.646 | 35.513 | 0.751 | 0.670 | -1 | 28422.62 | 28304.38 | 1 | 0 | 0 | L0S0
320205 | 2026-11-13 00:32:00 | 28336.25 | 28342.00 | 28319.50 | 28325.75 | 769 | -145 | 0 | 28476.08 | 23.688 | 31.554 | 35.497 | 0.751 | 0.667 | -1 | 28414.25 | 28304.75 | 1 | 0 | 0 | L0S1
320206 | 2026-11-13 00:36:00 | 28327.00 | 28328.00 | 28314.00 | 28326.75 | 557 | -65 | 0 | 28474.77 | 22.996 | 31.379 | 35.470 | 0.733 | 0.648 | -1 | 28405.98 | 28307.52 | 1 | 0 | 0 | L0S0
320207 | 2026-11-13 00:40:00 | 28326.00 | 28344.00 | 28314.50 | 28325.75 | 528 | -10 | 0 | 28473.58 | 23.460 | 31.360 | 35.463 | 0.748 | 0.662 | -1 | 28407.84 | 28305.66 | 1 | 0 | 0 | L0S0
320208 | 2026-11-13 00:44:00 | 28324.00 | 28340.25 | 28319.75 | 28329.50 | 521 | -11 | 0 | 28472.44 | 23.249 | 31.251 | 35.444 | 0.744 | 0.656 | -1 | 28407.00 | 28306.50 | 1 | 0 | 0 | L0S0
320209 | 2026-11-13 00:48:00 | 28330.75 | 28335.00 | 28309.75 | 28309.75 | 471 | -101 | 0 | 28471.34 | 23.392 | 31.191 | 35.431 | 0.750 | 0.660 | -1 | 28403.32 | 28305.93 | 1 | 0 | 0 | L0S1
320210 | 2026-11-13 00:52:00 | 28311.00 | 28313.00 | 28291.50 | 28293.75 | 874 | -272 | 0 | 28469.11 | 23.257 | 31.094 | 35.414 | 0.748 | 0.657 | -1 | 28384.53 | 28306.47 | 1 | -1 | -1 | L0S1
```
