# EX_V108_NK2_NMU10_SPEC: the NK2 + NMU10 NY AM pair on v108 (build spec for the relay; EX-FIT, 22:39Z; research only, nothing live)

**Pair row (exact, history 38 months, set TL3_EXF_R750_NY_NMU10_NK2_TG):** v108 + NK2 x1 tr50k50 + NMU10 x1, both NOT counted by chop (a): +190k over v108, DD 23.25k (v108 23.75k), ww -16.21k, wd -22.24k, held-out 10 / 10, luck 30, WF 82 / 92 / 92, knock-out PASS / PASS, bootstrap 12m x1 p50 / p90 / p99 30.3 / 39.8 / 48.8k; ladder DD x2 / x3 / x5 47.5 / 72.0 / 119.5k; forward 11-16..12-02 (exact, TL3_FW2_R750_NY_NMU10_NK2_TG) +16,572, DD 14,856, worst day -11,915 against v108 +9,004 / 15,585 / -15,105. Forward is exactly additive: NK2 +2,637, NMU10 +4,931, pair +7,568.

## 1. The two cells, verbatim from their KO packs
- **NK2** (KO_PACK_NK2x1.md, EX-GATE; VERIFIED 702 / 702): NY AM early-open momentum-SQUEEZE on 4-minute time bars: row time_m_4, trigger trig_momentum_squeeze, variant hist_turn_native, params {"len": 30, "wd": 3}, NO filter, bracket e_t40_s120_T0_cd5 = target 40 / stop 120 points, entries 09:30:00-10:29:59 ET only, no L2, 1 lot, flat 12:00 ET, cooldown 5 bars; key tr50k50 (ls_mgr tr [0.5, 0.5], rr 1/3: arm at +20 points, then trail the stop 60 points behind the best price, target kept); event file HF_NK2 (SETS_NY_NK2_x1.parquet in the exact set), 702 events.
- **NMU10** (KO_PACK_NMU10x1.md, EX-GATE; VERIFIED 546 / 552, 6 differ Nov 9-13): cell NG99 = row vsess_30 (exact-split volume bars, EX-RM T-record), base LAD_bands_bollinger_walk_70204_both_WITH = trig_bands_bollinger variant walk {"n": 10, "k": 1.5, "N": 3} (WITH), variant (filters) B_supertrend & B_psar + vwap + vr800_1.3, cell e_t120_s60_T0_cd5 = target 120 / stop 60 points, entries 09:30-11:51 ET, no L2, 1 lot, flat 12:00 ET, cooldown 5 bars, NO key (plain LS manager, rr 2/3); corrected-scale bars required (old-scale rows reproduce only 402 / 552).
Both cells' bar builders, trigger code, every filter module and the extended 60-bar vectors are verbatim in the two KO packs (sections GENERIC V3 APPENDIX); this page does not repeat them.

## 2. Layer lists (exact set TL3_EXF_R750_NY_NMU10_NK2_TG = the v108 NY AM set TL3_EXF_R542_NFA_haltedNotCounting_gov_TG + NK2 as MF40 + NMU10 as MF60)
| list | contents | NK2 (MF40) | NMU10 (MF60) |
|---|---|---|---|
| sess_stop lots_tags (chop (a): halved after an opposite-side full stop; inert at 1 lot) | MF1 MF6 MF7 MF8 MF11 MF40 MF14 MF60 | YES | YES |
| c_gov gov_book (own history, skip after 2 same-side losses (loss_same_ge 2, noevid 1, sessions 0 1 3 4)) | MF1 MF6 MF7 MF8 MF11 MF40 MF14 MF60 | YES | YES |
| sess_stop count_tags (a full stop of the book halves OTHER books) | MF1 MF6 MF7 MF8 MF11 only | NO | NO |
| lay_hooks stack_caps tags | MF1 MF6 MF7 MF8 MF11 MF40 MF14 MF60 | YES | YES |
| sizer_hooks thr 0.30 lo 0.5 tags '*' | all | inert at 1 lot | inert at 1 lot |
- **One-line code:** MF40 and MF60 go in lots_tags and gov_book, never in count_tags (chop (a) mode opp, n 1, lo 0.5, max_halved 3 as v108).
- **Stack (session) loss stop:** 40,582.32 = 1,309.107 per lot x 31 lots (28 base + NFA 1 + NK2 1 + NMU10 1); v108 is 37,964.11 at 29 lots (NFA spec), the NK2 + NFA spec 39,273.2 at 30 lots. The stop day-halts every listed book and exits the open ones (DayHalt); in 38 months it never fired. Stream settings: fill through, hair 0.5, wait 10.
- **Differences to the packs' layer text:** KO_PACK_NK2x1 describes the older 'nc' form (NK2 outside the governor and the chop lists) and KO_PACK_NMU10x1 says 'outside the governor and the chop count / lots lists'; the exact set behind the numbers on this page has both books INSIDE the lots list and the governor and OUTSIDE the count list (EX-GATE's R590 / R750 'spec' sets). The forward results of the two forms are identical in the 13 days; use the form above, as the R750 rows were run.

## 3. Signal tables for 30 Oct, 6 / 9 / 10 Nov (per filter, PASS / BLOCK) and the forward trade lists, verbatim from the packs

### NK2 (KO_PACK_NK2x1.md)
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


### NMU10 (KO_PACK_NMU10x1.md)
## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 3 eligible NY AM signals listed (the date has 13 base signals in all sessions; the other 10 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-10-30 09:33:08 | 181965 | E | -1 | -1 | PASS c28723.25<vw28903.92 | PASS vr0.623 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-10-30 10:19:21 | 181982 | E | -1 | -1 | PASS c28689.75<vw28852.73 | PASS vr1.298 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-10-30 11:42:47 | 182001 | E | -1 | -1 | PASS c28630.75<vw28817.29 | BLOCK vr1.388 | PASS state-1 | PASS state-1 | BLOCK | -
```
##### trading date 20261106: 2 eligible NY AM signals listed (the date has 9 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-06 09:45:23 | 182426 | E | +1 | +1 | PASS c27308.00>vw27029.02 | BLOCK vr1.345 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-06 10:36:04 | 182442 | E | -1 | -1 | PASS c27086.00<vw27098.87 | BLOCK vr1.839 | PASS state-1 | PASS state-1 | BLOCK | -
```
##### trading date 20261109: 2 eligible NY AM signals listed (the date has 9 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-09 09:38:02 | 182625 | E | +1 | +1 | PASS c27548.00>vw27176.16 | PASS vr0.950 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-09 11:03:13 | 182645 | E | +1 | +1 | PASS c28010.75>vw27423.95 | PASS vr1.167 | PASS state+1 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 7 base signals in all sessions; the other 5 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | vr800<=1.3 (value) | B_supertrend (value) | B_psar (value) | ALL | TAKEN
2026-11-10 10:01:50 | 182838 | E | +1 | +1 | PASS c28076.50>vw27869.50 | PASS vr1.296 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-10 10:48:17 | 182848 | E | -1 | -1 | PASS c27776.75<vw27889.78 | BLOCK vr1.541 | PASS state-1 | PASS state-1 | BLOCK | -
```


## TRADE LISTS (exact engine, set TL3_EXF_R712_NY_11_TG (Oct) / TL3_FW2_R712_NY_11_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 09:33:10 | -1 | 1 | 28725.00 | 09:39:02 | 28783.50 | Stop | -1170
2026-11-09 09:35:25 | +1 | 1 | 27491.50 | 09:42:20 | 27611.50 | Target | 2400
2026-11-09 11:01:23 | +1 | 1 | 27987.50 | 11:06:03 | 27930.00 | Stop | -1150
```
### FORWARD 11-16..12-02: 9 trades, net 4931 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-17 10:17:04 | -1 | 1 | 27159.00 | 10:33:19 | 27039.00 | Target | 2400
2026-11-18 09:39:36 | -1 | 1 | 27113.00 | 09:45:10 | 26993.00 | Target | 2400
2026-11-20 09:36:18 | -1 | 1 | 26191.50 | 09:36:52 | 26249.75 | Stop | -1165
2026-11-20 09:59:48 | +1 | 1 | 26434.75 | 10:01:30 | 26375.25 | Stop | -1190
2026-11-25 09:36:37 | -1 | 1 | 25189.50 | 12:00:00 | 25183.50 | Stop | 120
2026-11-27 09:38:15 | -1 | 1 | 26349.75 | 09:47:02 | 26229.75 | Target | 2400
2026-11-27 10:46:49 | +1 | 1 | 26597.75 | 10:49:59 | 26537.50 | Stop | -1205
2026-12-01 09:52:27 | +1 | 1 | 27315.75 | 09:59:05 | 27435.75 | Target | 2400
2026-12-02 09:41:50 | -1 | 1 | 27323.25 | 09:46:17 | 27382.50 | Stop | -1185
```
