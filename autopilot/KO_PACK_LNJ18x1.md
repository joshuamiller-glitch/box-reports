# KO_PACK_LNJ18x1: LNJ18 = LJ090 (London, tm60 60-second epoch bars, London-open range FADE-INV = continuation after a failed poke, filters K2of3[supertrend,macd,ma_ema]+vwap, bracket e_t60_s60_T60_cd5, no L2) - build pack (EX-LON; research only; CORRECTED live scale, first-record bars)

## CORRECTIONS AND CONFIRMATIONS (EX-LON, order 2352Z; these supersede the text below where they differ)
1. **ZONE: do NOT put the zone layer on this stream.** The London set's zone entry is {'MF2': {dist 50, act Half}}: the key is a TAG, and MF2 is not a London tag (London tags: MF5, MF7, MF9, MF11, MF13, MF14, MF30). The zone layer is therefore INERT in the London set (a template leftover from the Asia / NY sets): no London book and not LNJ18 is zoned. The 'zone Half 50' lines in the layer lists of this and the other London packs (KO_PACK_89 / 90 / 91 / 92) are wrong as an applied layer. London layers that DO apply to this stream (read from the exact set JSON TL3_EXF_R170_LO_LNJ18_x1_TG): stack cap loss 23,142.9 over tags MF5, MF7, MF9, MF11, MF13, MF14, MF30 (profit cap 0); sizer thr 0.4, lo 0.5 on all tags; DLC consec N = 3 (pause 0) on the same seven tags; BookLock bl [None, 0.5, None]; NTZ share 1.0; size-neutral fills and targets (TG). No day cap and no one-full-stop-a-day rule on MF30 (that 'ir dcap 1' is on MF5, MF11, MF13 only).
2. **EXIT: the 60-minute time exit is the main exit, not a rarity.** In the exact set the MF30 stream made 507 trades (of the 613 events; 106 events are not traded: one position per book, cooldown, DLC / stack-cap layers): exits UWTime (the 60-minute time exit) 400 = 79%, Target 60 = 12%, Stop 47 = 9%; hold time 60.0-60.3 min for the time exits (min 1 min for stops). The time exit comes from the event file: exit_ts = signal-bar close (ts) + 3,600 s exactly in all 613 events, i.e. 3,599 s after the fill; it is a market exit at that time at the current print, labelled 'UWTime' by the ls_mgr. Manager confirmed: plain ls_mgr bracket, rr 1.0 (target 60 / stop 60), no gb, no cut, no trail, no profit key.
3. **'EPOCH BARS' = 60-second CLOCK bars on the UTC epoch grid, anchored at the whole minute (:00 seconds; the ET offset is a whole number of hours so the bars are the ET clock minutes 02:00:00-02:00:59, ...).** Bucket = floor(timestamp / 60 s); a bar exists only if it has at least one print; **the bar CLOSES (t_close) at the FIRST PRINT OF THE NEXT BUCKET** (max of the bucket end and that print's time; th_swap/tbars.py time_bars, close_on='next_print'), so a signal bar is known at the bucket end if a print arrives at once, else a few seconds later (example in the trade list: signal bar close 2026-11-10 04:05:02, fill 04:05:04). Session of a bar = session of its bucket END time (th_swap/tbars.py sess_of((b + 1) * P), ET minute of the END): **London = the bars whose bucket ENDS 02:00:00 .. 08:29:00 ET inclusive** (first London bar = bucket 01:59:00-01:59:59, it ends at 02:00:00; last London bar = bucket 08:28:00-08:28:59, ends 08:29:00), 390 bars; the bar ending 08:30:00 ET (bucket 08:29:00-08:29:59) belongs to the pre-market session (code 2), NOT to London. CORRECTED 4 Dec after the relay's 6 of 6 match; the earlier sentence 'the bar ending 08:30:00 belongs to London' was wrong. EX-RM first-record variant used here: consecutive same-price same-side prints (never across a session change) are merged to one print stamped at the FIRST record's time before bucketing. 390 London bars on a normal day (6.5 h), all with prints on the 4 check days.
4. **NO L2 confirmed**: the filter set K2of3[supertrend,macd,ma_ema]+vwap has no L2_ token; the trigger (trig_manual_lonopen, 93 lines, reads only bars: sess_id, t_close, high / low / close) and the three B-state modules read only bar columns; the exact set carries no L2 input.
5. **Verbatim code in this page (checked present):** trig_manual_lonopen.py (whole file, line 127 onward), trig_trend_supertrend.py, trig_trend_macd.py, trig_trend_ma_ema.py (B states, line 226 onward), the vwap bit definition (bit 0, 'Required bits of the mask' line), the K-of-n counting code (hf_stack popcnt / gen / setb, line 438), the tbars time_bars builder (tm60 row, in the appendix), and the signal tables with PASS / BLOCK per filter and the K2of3 count. Identity (LJ090 = HF_LNJ18, 613 of 613) and parameters (orm 30, poke 0.1) confirmed again by the tape re-run.
6. Trade lists: 30 Oct 1 trade (-1,226 $, stop), 6 Nov 2 (-1,211 stop; +1,195 target), 9 Nov 2 (both +1,195 target), 10 Nov 1 (+1,195 target): tape chain, 1 lot; the exact engine's own trades on those days can differ (layers, DLC, sizer).
7. **CONFIRMATIONS AND ONE CORRECTION (4 Dec, answering the relay's 0130Z list; read from the exact set JSON and trades):** sizer thr 0.4 / lo 0.5 = confirmed, BUT it is INERT at 1 lot (sizer_hooks acts only when lots > 1): LNJ18 x1 is never resized; halt = DLC consec N = 3, pause 0 = per-book: after 3 consecutive FULL-STOP losses of THIS book (either side) in the session the book takes no more entries that session (confirmed as coded by the relay); stack stop = 23,142.86 (= 1,542.857 x 15 lots), loss side, over the seven tags, profit cap 0 = confirmed; no zone, no day cap = confirmed. **TIME EXIT: 3,599 s after the fill stamp is 2 s early.** The event file has exit_ts = signal-bar close + 3,600 s; the exact engine exits at exit_ts + 1 s (the same +1 s stamp rule as entries), i.e. signal close + 3,601 s; measured fill stamp to exit in the 400 exact time exits: median 3,601 s, quartiles 3,600 / 3,602 s, max 3,618 s (the fill stamp is 0-2 s after the signal close). Use: exit at fill stamp + 3,600 s (or signal close + 3,601 s); exits earlier than that (19 of the 400, min 239 s, all at exactly 08:30 ET) are session-end exits (the 60 minutes cross the session end). The earlier text '3,599 s after the fill' (CORRECTIONS 2) is superseded by this item.

## CELL IDENTITY (the order described a different cell): CONFIRMED AGAINST THE EVENT FILE
The exact set TL3_EXF_R170_LO_LNJ18_x1_TG runs the event file ADD_R170_LNJ18_x1.parquet, a 1-lot-scaled copy of /mnt/l2/l2vast/_major_f/ev/HF_LNJ18.parquet: 613 events, every one stop 60 pt / target 60 pt with a 3,600-second time exit (exit_ts = ts + 3,600 s), all stamped at 02:00-08:30 ET. I re-ran two candidate cells on the tape chain (ko_eval, same code path as the gate) on the EX-RM first-record bars and compared every event timestamp with the tape entries (+-1 s, or the signal-bar close):
* **LJ090** = row tm60, base LAD_manual_lonopen_or_fade_27084_both_INV, filter K2of3[supertrend,macd,ma_ema]+vwap, bracket e_t60_s60_T60_cd5: 613 tape trades; **613 of 613 events match a tape entry, 613 of 613 tape trades match an event: IDENTICAL.**
* **LJ018** (what the name suggested: row vsess_200, lonopen_or_break_372, vwap+ema500+lb20+vr100_1.5+dlt+B_heikin, bracket e_t60_s120_T0_cd5, 603 tape trades): **0 of 613 events match.** Its bracket (stop 120, no time exit) also differs from the event file's (stop 60, 60-minute time exit).
So **LNJ18 = LJ090, not LJ018.** The name pairing LNJ18 / LJ018 was a coincidence of numbers: the LNJ exact tranche took the 11 gate-tier cells as LNJ01..11 and the 9 ERR_BASE cells (K-of-n filters on time rows; LJ031, 069, 078, 080, 087, 088, 090, 101, 107) as LNJ12..20, so LNJ18 is the seventh of them, LJ090. LJ018 itself was never run exact (gate: FAIL, tape P0..P4 +22.3k / +22.6k / +14.3k / +8.4k / +3.3k).
**Direction label:** `or_fade` INV: a London-open-range FADE module whose side is FLIPPED, so the trade goes THROUGH the failed move (continuation), NOT a fade. This is not a trend book on a vsess_200 bar and it has no dlt filter; it needs no L2 (confirmed: no L2_ token in the filter set).

**Labels.** EXACT engine (EX-FIT, TG, size-neutral, v96 base): LNJ18 x1 added to the London set: whole book +4,375k (100.2% of v96 +4,368k) / DD 27.3k vs 28.5k / ww -17.4k / score 160.1; held-out 10 / 10 and 10 / 10; luck 29 of 30; WF(a) 57% all (EX_V96_EXACT.md, EX-GATE v96 final gates; with NPA10 x2 as the no-L2 option DD 27.1k, luck 30). The exact 1-lot book alone (MF1 of TL3_HF_LNJ18, 2023-09..2026-10, 2025-11 zeroed, my read): P0..P4 +3.9k / +5.0k / +8.1k / +1.9k / +0.9k, 42-month window +10.3k, max DD 13.5k, worst week -3.5k. THE TAPE (gate sheet, 1 lot, this page's lists) reads much higher: P0..P4 +10.9k / +7.7k / +7.0k / +0.9k / +2.9k: exact is the number to trust, and it is a SMALL book on its own (+10.3k over three years); its value is the diversification of the stack. Gate (LNJ gate, London_LNJ_GATE.csv): ERR_BASE (the gate base evaluation returns nothing for K-of-n filter sets on time rows): UNGATED; the 613 tape trades equal the events, the base is fine.

## BUILD SPEC
Cell: row `tm60` = EPOCH-aligned 60-SECOND time bars (bucket = floor(ts / 60 s), close on the first print of the next bucket) built on the EX-RM first-record merged-print stream (tmRa); London session 02:00-08:30 ET (sess_id % 10 == 1, part 0): 390 bars per day, bar size 60 s. Trigger `manual_lonopen` variant `or_fade` {orm 30 minutes, poke 0.1 (param tag 27084)} INV, module source verbatim below: opening range OR = high / low of the first `orm` minutes of the London session; a poke beyond the OR by >= `poke` x OR width followed by a bar that closes back inside the OR = failed break; the module emits the fade side and the INV cell flips it (trade THROUGH the poke direction); one event per session and side. Filter set `K2of3[supertrend,macd,ma_ema]+vwap` = at least 2 of the 3 states (supertrend, MACD, EMA-ma) agree with the (flipped) side AND the VWAP-side bit (modules verbatim below). Bracket `e_t60_s60_T60_cd5` = target 60 pt, stop 60 pt (rr 1.0), TIME EXIT 60 minutes (T60), market entry at t_close + 1 s, one position per book, cooldown 5 bars of the row (5 minutes). 1 lot in this page's lists, fee $4.84 per lot per round trip.
## EXIT KEYS, MANAGER AND LAYERS (exact set TL3_EXF_R170_LO_LNJ18_x1_TG, EX-FIT, size-neutral fills + targets (TG), v96 London)
**Manager the exact set used: the session's IR manager `ls_mgr` (th_ls) with rr = 1.0 only = the PLAIN LS BRACKET stream MF30** (sess 'LO', range forecast uw_range_forecast, mxre one_new_extreme from 18:00; no gb, no cut, no trail, no profit key: NO 'G keep=..% arm=..%' line); the 60-minute time exit is in the event file (exit_ts), not a manager key. Lots 1 (events ADD_R170_LNJ18_x1.parquet). Layers on the London stack (tags MF5, MF7, MF9, MF11, MF13, MF14, MF30 = 15 lots): stack cap loss 23,142.9 (= 21,600 x (14 + 1) / 14), sizer thr 0.4 / lo 0.5, DLC consec N = 3 (pause 0), BookLock [None, 0.5, None] (the zone entry MF2 in the set is inert: see CORRECTIONS 1), size-neutral fills and targets. The six London d1 books keep their keys: MF5 LNC08 x2 (rr 1.0, G keep=67% arm=60%, one full stop a day), MF7 LNB09 x2 (rr 0.667, G keep=85% arm=90%), MF9 LNB07 x3 (rr 2.0), MF11 LNA03 x4 (rr 1.0, one full stop a day), MF13 LNB04 x2 (rr 0.5, one full stop a day), MF14 LNH07 x1 (rr 1.0).
## BAR SIZE AND BAR COUNTS (London session, row tm60, EX-RM first-record bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| tm60 bar size | 60 s | no bars (store hole) | 60 s | 60 s | 60 s |
| London bars (signal bars) | 390 (390) | 0 | 390 (390) | 390 (390) | 390 (390) |

## TRADE LIST, 30 Oct and 6 / 9 / 10 Nov 2026 (tape chain, 1 lot; the 11-02..11-05 London session is a hole in our tick store (the 11-04 day file is absent and 11-05 starts at 11:00 ET), so those four days cannot be listed; prices = first print at / after the stamped time; the fill adds the measured adverse slip, inside gross pts)

### TRADE LIST LNJ18 (cell tm60 manual_lonopen_or_fade_27084_both_INV K2of3[supertrend,macd,ma_ema]+vwap e_t60_s60_T60_cd5; bars /mnt/l2/l2vast/_london/bars_tm/tm60; tape chain 1 lot; London entries only; 613 trades in the whole history, 6 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-30 02:33:00 | +1 | 2026-10-30 02:33:03 | 29019.75 | 2026-10-30 03:26:30 | 28959.00 | -61.06 | -1226 |
| 20261106 | 2026-11-06 02:32:00 | -1 | 2026-11-06 02:32:01 | 26841.00 | 2026-11-06 02:40:33 | 26901.00 | -60.31 | -1211 |
| 20261106 | 2026-11-06 02:52:00 | +1 | 2026-11-06 02:52:01 | 26977.75 | 2026-11-06 03:21:00 | 27038.25 | +60.00 | +1195 |
| 20261109 | 2026-11-09 02:31:00 | -1 | 2026-11-09 02:31:01 | 26968.25 | 2026-11-09 02:38:03 | 26907.25 | +60.00 | +1195 |
| 20261109 | 2026-11-09 03:46:00 | +1 | 2026-11-09 03:46:02 | 27067.25 | 2026-11-09 04:02:35 | 27128.25 | +60.00 | +1195 |
| 20261110 | 2026-11-10 04:05:02 | -1 | 2026-11-10 04:05:04 | 27945.75 | 2026-11-10 04:10:32 | 27885.00 | +60.00 | +1195 |

No trade on a date = no eligible signal taken, or no bars (2026-11-02..11-05: 0 London bars in every row).


## SIGNALS (every eligible base signal with PASS / BLOCK per filter; TAKEN = traded)
NOTE: the generator text says 'Asia book' / 'Asia bars' in places; the tables ARE London (session code 1); only the wording is stale.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm60`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T60_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | B_supertrend (value) | B_macd (value) | B_ma_ema (value) | K2of3 count | ALL | TAKEN
2026-10-30 02:33:00 | 1268125 | E | -1 | +1 | PASS c29016.75>vw28971.82 | PASS state+1 | PASS state+1 | PASS state+1 | 3 | PASS | TAKEN
2026-10-30 04:52:01 | 1268264 | E | +1 | -1 | PASS c28957.00<vw28967.78 | BLOCK state+1 | BLOCK state+1 | BLOCK state+1 | 0 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm60`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T60_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | B_supertrend (value) | B_macd (value) | B_ma_ema (value) | K2of3 count | ALL | TAKEN
2026-11-06 02:32:00 | 1269864 | E | +1 | -1 | PASS c26842.75<vw26869.71 | PASS state-1 | PASS state-1 | PASS state-1 | 3 | PASS | TAKEN
2026-11-06 02:52:00 | 1269884 | E | -1 | +1 | PASS c26974.50>vw26872.44 | PASS state+1 | PASS state+1 | PASS state+1 | 3 | PASS | TAKEN
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm60`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T60_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | B_supertrend (value) | B_macd (value) | B_ma_ema (value) | K2of3 count | ALL | TAKEN
2026-11-09 02:31:00 | 1271243 | E | +1 | -1 | PASS c26969.75<vw27097.58 | PASS state-1 | PASS state-1 | PASS state-1 | 3 | PASS | TAKEN
2026-11-09 03:46:00 | 1271318 | E | -1 | +1 | PASS c27068.25>vw27065.32 | PASS state+1 | PASS state+1 | PASS state+1 | 3 | PASS | TAKEN
```
##### trading date 20261110: 2 eligible London signals listed (the date has 2 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | B_supertrend (value) | B_macd (value) | B_ma_ema (value) | K2of3 count | ALL | TAKEN
2026-11-10 02:50:00 | 1272642 | E | -1 | +1 | BLOCK c27982.00>vw27991.23 | PASS state+1 | PASS state+1 | PASS state+1 | 3 | BLOCK | -
2026-11-10 04:05:02 | 1272717 | E | +1 | -1 | PASS c27946.50<vw27989.75 | PASS state-1 | PASS state-1 | PASS state-1 | 3 | PASS | TAKEN
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300 via code/london_packs/ko_pack2_lj.py, which only guards the make() registry lookup for self-contained manual_ triggers; SESS=1, BARS_DIR = the EX-RM first-record tm60 row; trigger module verbatim, every filter, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row tm60, 1277633 bars, row first bar 2023-04-02 18:01:00 ET, last bar 2026-11-13 17:00:00 ET; base LAD_manual_lonopen_or_fade_27084_both_INV; filter set K2of3[supertrend,macd,ma_ema]+vwap; mask 57345)
- last PASS signal bar of this run = 1276775 (2026-11-13 02:43:00 ET); base signals in eligible Asia bars 1388, pass 646 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNJ18: row tm60, trigger trig_manual_lonopen / or_fade / {"orm": 30, "poke": 0.1}, filter set K2of3[supertrend,macd,ma_ema]+vwap
#### BAR ROW tm60 (EPOCH-aligned time bars; th_swap/tbars.py time_bars + sess_of, mk_tbars.build, copied verbatim)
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
- tm60 = 60-SECOND buckets on the UTC epoch grid (bucket = floor(ts_ns / 60e9)); a bar exists only if it has >= 1 print; o = first, c = last, h/l = extreme prints, v = summed size, dlt = sum(size x aggressor side) (EXCHANGE flag; NT8 bid/ask classification agrees in sign ~94% of bars); contract rolls ignored; t_close = nominal end (b+1) x period, but if the next bar's FIRST print comes later, t_close = that print's timestamp (the bar closes on the first print of the next bucket); sess_id = trading date (ET + 6 h) x 10 + the session code of the NOMINAL END instant (0 Asia 18-02, 1 London 02-08:30 ET ...); all bars part = 0; the series is continuous across sessions and days for every indicator (EMA, ATR, MACD seeds run from the first bar of the row). The relay's NT8 build buckets merged prints at the first record's time on the same epoch grid; times in this page are ET.
#### Trigger: trig_manual_lonopen variant or_fade {"orm": 30, "poke": 0.1} (INVERSE). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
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
# trig_trend_macd.py (verbatim)
"""MACD flips: zero (line zero cross), signal (line/signal cross = histogram sign flip), hist_turn (histogram direction change); each + _native. W-GRIDA.
keys: len (=fast; slow=round(fast*26/12), signal=round(fast*9/12)), width (hysteresis / min-move in vol units: zero & signal: band on macd / hist; hist_turn: min hist change per bar)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "macd"
DEFAULTS = dict(variant="signal", len=12, width=0.0)
_L = (6, 8, 12, 19, 26)
GRID = {"zero": [dict(len=n, width=w) for n in _L for w in (0.0, 0.1, 0.25)],
        "signal": [dict(len=n, width=w) for n in _L for w in (0.0, 0.05, 0.15)],
        "hist_turn": [dict(len=n, width=w) for n in _L for w in (0.0, 0.01, 0.03)]}
GRID["zero_native"] = [dict(p) for p in GRID["zero"]]; GRID["signal_native"] = [dict(p) for p in GRID["signal"]]; GRID["hist_turn_native"] = [dict(p) for p in GRID["hist_turn"]]
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); f = tc.leff(bars, b, params["len"], v)
    sl = max(int(round(f * 26 / 12)), f + 1); sg = max(int(round(f * 9 / 12)), 2); m, s, hh = ind.macd(b["c"], f, sl, sg); w = float(params["width"])
    a = w * tc.vol(bars, b, v, 14) if w > 0 else 0.0
    if base == "zero": return tc.hold(m > a, m < -a)
    if base == "signal": return tc.hold(hh > a, hh < -a)
    d = np.diff(hh, prepend=np.nan); return tc.hold(d > a, d < -a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.macd (verbatim)
def macd(c, fast=12, slow=26, sig=9):
    m = ema(c, fast) - ema(c, slow); s = ema(m, sig); return m, s, m - s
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
# trig_trend_ma_ema.py (verbatim)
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

# trend_common.ma (verbatim)
def ma(kind, x, n):
    if kind == 'sma': return ind.sma(x, n)
    if kind == 'ema': return ind.ema(x, n)
    if kind == 'hma': return ind.hma(x, n)
    if kind == 't3': return ind.t3(x, n)
    if kind == 'kama': return ind.kama(x, n)
    raise ValueError(kind)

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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:01:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
```
# K-of-n counting: hf_stack.py popcnt, the gen() selection lines, setb and the B-state bits (verbatim)
def popcnt(x):
    x = x.astype(np.uint32); c = np.zeros(len(x), np.int64)
    for b in range(32): c += ((x >> np.uint32(b)) & np.uint32(1)).astype(np.int64)
    return c
        pc = {}
        for mn, M, G, k in MKX:
            sel = (word & np.uint32(M)) == np.uint32(M)
            if G:
                if G not in pc: pc[G] = popcnt(word & np.uint32(G))
                sel &= pc[G] >= k
            yield mn, bi0[sel], sd0[sel]
    BSD = {}
    WL = np.zeros(n, np.uint32); WS = np.zeros(n, np.uint32)
    def setb(bit, ml, ms):
        nonlocal WL, WS
        WL |= (ml.astype(np.uint32) << bit); WS |= (ms.astype(np.uint32) << bit)
    for i, nm in enumerate(BMODS):
        try:
            m = gjob.load_module(H.TG + f'/{nm}.py'); st = m.state_fn(b, dict(m.DEFAULTS)); setb(13 + i, st == 1, st == -1)
    BN = [m.replace('trig_trend_', '') for m in BMODS]; out = []
    base_sets = [('', 0), ('vwap', 1), ('vwap+ema200', 1 | 4), ('vwap+vr800_1.3', 1 | (1 << 9)), ('vwap+ema200+vr800_1.3+dlt', 1 | 4 | (1 << 9) | (1 << 12))]
    L2s = [('', 0)] + [('L2_' + n, 1 << b) for n, b in (('imb5', 21), ('micmid', 22), ('ofi5', 23), ('bigd', 24), ('swp', 25))]
    Bsets = []
    for i, j in itertools.combinations(range(8), 2): Bsets.append((f'B_{BN[i]}&B_{BN[j]}', (1 << (13 + i)) | (1 << (13 + j)), 0, 0, 2))
    for tri in ((0, 1, 2), (3, 4, 5), (5, 6, 7), (0, 3, 4), (1, 4, 6)):
        G = sum(1 << (13 + i) for i in tri); Bsets.append(('K2of3[' + ','.join(BN[i] for i in tri) + ']', 0, G, 2, 3))
    G5 = sum(1 << (13 + i) for i in range(5)); Bsets.append(('K3of5[' + ','.join(BN[:5]) + ']', 0, G5, 3, 5)); Bsets.append(('K3of5[' + ','.join(BN[3:]) + ']', 0, sum(1 << (13 + i) for i in range(3, 8)), 3, 5))
    G8 = sum(1 << (13 + i) for i in range(8)); Bsets.append(('K4of8', 0, G8, 4, 8)); Bsets.append(('K5of8', 0, G8, 5, 8))
```
- K-OF-N AGREEMENT RULE (hf_stack.gen, verbatim): `sel = (word & M) == M` with M = the required bits above (the listed 'required' bits only), then `pc = popcnt(word & G); sel &= pc >= k` with G = the bits of the B states ['supertrend', 'macd', 'ma_ema'] (bits [13, 14, 15]), k = 2. word = WL[bar] for a LONG signal and WS[bar] for a SHORT signal (the TRADE side of the signal, i.e. after the INV flip for an INVERSE cell: the filter bits are evaluated on the side that is traded). popcnt counts the 1-bits of (word & G) i.e. how many of those 3 B states AGREE with the signal side (B state = +1 for long bits / -1 for short bits, 0 = no vote); the signal passes when AT LEAST 2 agree. Value tables below show each B state and the count.
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 0. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | state_macd | state_ma_ema | module side | trade side | bits (word & mask == mask) L,S
1276716 | 2026-11-13 01:44:00 | 28284.25 | 28288.00 | 28280.50 | 28281.25 | 45 | -7 | 0 | 28444.25 | 12.918 | 12.480 | 16.003 | 1.035 | 0.807 | 1 | -1 | -1 | 0 | 0 | L0S1
1276717 | 2026-11-13 01:45:00 | 28279.00 | 28282.25 | 28271.00 | 28279.25 | 211 | -95 | 0 | 28443.80 | 12.799 | 12.467 | 15.997 | 1.027 | 0.800 | 1 | -1 | -1 | 0 | 0 | L0S1
1276718 | 2026-11-13 01:46:01 | 28278.25 | 28287.50 | 28278.25 | 28282.25 | 66 | 14 | 0 | 28443.67 | 12.546 | 12.435 | 15.989 | 1.009 | 0.785 | 1 | -1 | -1 | 0 | 0 | L0S1
1276719 | 2026-11-13 01:47:00 | 28282.00 | 28290.50 | 28282.00 | 28287.00 | 49 | -3 | 0 | 28443.57 | 12.257 | 12.396 | 15.979 | 0.989 | 0.767 | 1 | -1 | -1 | 0 | 0 | L0S1
1276720 | 2026-11-13 01:48:01 | 28287.00 | 28293.50 | 28278.75 | 28280.25 | 153 | -13 | 0 | 28443.26 | 12.435 | 12.419 | 15.978 | 1.001 | 0.778 | 1 | -1 | -1 | 0 | 0 | L0S1
1276721 | 2026-11-13 01:49:14 | 28279.75 | 28283.00 | 28279.50 | 28283.00 | 34 | 10 | 0 | 28443.19 | 11.796 | 12.330 | 15.962 | 0.957 | 0.739 | 1 | -1 | -1 | 0 | 0 | L0S1
1276722 | 2026-11-13 01:50:00 | 28284.25 | 28291.50 | 28284.25 | 28287.00 | 26 | 4 | 0 | 28443.14 | 11.561 | 12.292 | 15.953 | 0.941 | 0.725 | 1 | -1 | -1 | 0 | 0 | L0S1
1276723 | 2026-11-13 01:51:02 | 28286.00 | 28290.00 | 28283.50 | 28288.00 | 37 | -7 | 0 | 28443.06 | 11.200 | 12.234 | 15.941 | 0.915 | 0.703 | 1 | -1 | -1 | 0 | 0 | L0S1
1276724 | 2026-11-13 01:52:00 | 28284.50 | 28292.75 | 28283.25 | 28292.00 | 82 | 32 | 0 | 28442.90 | 11.078 | 12.207 | 15.933 | 0.908 | 0.695 | 1 | -1 | 1 | 0 | 0 | L0S0
1276725 | 2026-11-13 01:53:03 | 28292.25 | 28305.75 | 28292.25 | 28300.25 | 150 | 28 | 0 | 28442.63 | 11.269 | 12.222 | 15.930 | 0.922 | 0.707 | 1 | 1 | 1 | 0 | 0 | L0S0
1276726 | 2026-11-13 01:54:00 | 28299.00 | 28314.25 | 28297.75 | 28312.75 | 121 | 49 | 0 | 28442.42 | 11.643 | 12.265 | 15.931 | 0.949 | 0.731 | 1 | 1 | 1 | 0 | 0 | L0S0
1276727 | 2026-11-13 01:55:00 | 28312.25 | 28329.25 | 28311.75 | 28321.00 | 305 | 55 | 0 | 28441.95 | 12.061 | 12.317 | 15.933 | 0.979 | 0.757 | 1 | 1 | 1 | 0 | 0 | L0S0
1276728 | 2026-11-13 01:56:02 | 28321.25 | 28323.25 | 28316.50 | 28320.50 | 77 | 9 | 0 | 28441.83 | 11.682 | 12.262 | 15.921 | 0.953 | 0.734 | 1 | 1 | 1 | 0 | 0 | L0S0
1276729 | 2026-11-13 01:57:00 | 28320.75 | 28332.25 | 28320.75 | 28326.50 | 119 | 21 | 0 | 28441.66 | 11.687 | 12.256 | 15.916 | 0.954 | 0.734 | 1 | 1 | 1 | 0 | 0 | L0S0
1276730 | 2026-11-13 01:58:00 | 28326.25 | 28341.25 | 28323.75 | 28340.25 | 203 | 47 | 0 | 28441.39 | 12.102 | 12.309 | 15.918 | 0.983 | 0.760 | 1 | 1 | 1 | 0 | 0 | L0S0
1276731 | 2026-11-13 01:59:01 | 28340.50 | 28344.00 | 28336.75 | 28340.50 | 165 | 9 | 0 | 28441.18 | 11.755 | 12.258 | 15.907 | 0.959 | 0.739 | 1 | 1 | 1 | 0 | 0 | L0S0
1276732 | 2026-11-13 02:00:00 | 28342.00 | 28352.50 | 28340.25 | 28348.75 | 172 | 38 | 0 | 28440.98 | 11.791 | 12.258 | 15.903 | 0.962 | 0.741 | 1 | 1 | 1 | 0 | 0 | L0S0
1276733 | 2026-11-13 02:01:00 | 28350.00 | 28352.50 | 28331.00 | 28333.50 | 347 | -25 | 0 | 28440.53 | 12.484 | 12.351 | 15.910 | 1.011 | 0.785 | 1 | 1 | 1 | 0 | 0 | L0S0
1276734 | 2026-11-13 02:02:00 | 28331.25 | 28355.00 | 28331.00 | 28350.75 | 285 | 55 | 0 | 28440.20 | 13.307 | 12.467 | 15.920 | 1.067 | 0.836 | 1 | 1 | 1 | 0 | 0 | L0S0
1276735 | 2026-11-13 02:03:00 | 28351.25 | 28354.00 | 28344.25 | 28352.25 | 118 | -32 | 0 | 28440.07 | 13.053 | 12.440 | 15.912 | 1.049 | 0.820 | 1 | 1 | 1 | 0 | 0 | L0S0
1276736 | 2026-11-13 02:04:01 | 28352.00 | 28352.75 | 28338.25 | 28338.25 | 110 | -20 | 0 | 28439.93 | 13.156 | 12.461 | 15.910 | 1.056 | 0.827 | 1 | 1 | 1 | 0 | 0 | L0S0
1276737 | 2026-11-13 02:05:00 | 28338.00 | 28348.00 | 28338.00 | 28341.25 | 84 | 2 | 0 | 28439.83 | 12.931 | 12.436 | 15.903 | 1.040 | 0.813 | 1 | 1 | 1 | 0 | 0 | L0S0
1276738 | 2026-11-13 02:06:01 | 28342.25 | 28349.50 | 28338.00 | 28339.25 | 73 | 1 | 0 | 28439.74 | 12.828 | 12.427 | 15.897 | 1.032 | 0.807 | 1 | 1 | 1 | 0 | 0 | L0S0
1276739 | 2026-11-13 02:07:01 | 28339.75 | 28346.25 | 28336.25 | 28344.75 | 79 | 17 | 0 | 28439.65 | 12.626 | 12.402 | 15.890 | 1.018 | 0.795 | 1 | 1 | 1 | 0 | 0 | L0S0
1276740 | 2026-11-13 02:08:00 | 28344.50 | 28355.25 | 28344.50 | 28347.50 | 143 | 45 | 0 | 28439.49 | 12.492 | 12.386 | 15.884 | 1.009 | 0.786 | 1 | 1 | 1 | 0 | 0 | L0S0
1276741 | 2026-11-13 02:09:00 | 28347.25 | 28368.00 | 28345.25 | 28363.75 | 278 | 88 | 0 | 28439.21 | 13.225 | 12.489 | 15.892 | 1.059 | 0.832 | 1 | 1 | 1 | 0 | 0 | L0S0
1276742 | 2026-11-13 02:10:00 | 28363.25 | 28363.25 | 28354.25 | 28361.00 | 141 | 13 | 0 | 28439.08 | 12.959 | 12.460 | 15.884 | 1.040 | 0.816 | 1 | 1 | 1 | 0 | 0 | L0S0
1276743 | 2026-11-13 02:11:00 | 28361.75 | 28371.50 | 28360.50 | 28366.25 | 183 | 9 | 0 | 28438.91 | 12.819 | 12.445 | 15.878 | 1.030 | 0.807 | 1 | 1 | 1 | 0 | 0 | L0S0
1276744 | 2026-11-13 02:12:00 | 28365.50 | 28370.25 | 28357.50 | 28364.75 | 138 | -6 | 0 | 28438.79 | 12.814 | 12.448 | 15.874 | 1.029 | 0.807 | 1 | 1 | 1 | 0 | 0 | L0S0
1276745 | 2026-11-13 02:13:01 | 28364.50 | 28373.00 | 28362.75 | 28368.50 | 110 | -12 | 0 | 28438.69 | 12.631 | 12.426 | 15.867 | 1.016 | 0.796 | 1 | 1 | 1 | 0 | 0 | L0S0
1276746 | 2026-11-13 02:14:00 | 28370.00 | 28380.75 | 28367.50 | 28380.25 | 146 | 20 | 0 | 28438.58 | 12.675 | 12.434 | 15.864 | 1.019 | 0.799 | 1 | 1 | 1 | 0 | 0 | L0S0
1276747 | 2026-11-13 02:15:03 | 28379.50 | 28382.00 | 28377.25 | 28378.50 | 74 | -10 | 0 | 28438.53 | 12.109 | 12.357 | 15.850 | 0.980 | 0.764 | 1 | 1 | 1 | 0 | 0 | L0S0
1276748 | 2026-11-13 02:16:00 | 28382.00 | 28385.00 | 28374.00 | 28381.50 | 84 | 12 | 0 | 28438.47 | 12.030 | 12.344 | 15.844 | 0.975 | 0.759 | 1 | 1 | 1 | 0 | 0 | L0S0
1276749 | 2026-11-13 02:17:01 | 28382.25 | 28388.75 | 28379.00 | 28379.00 | 138 | -8 | 0 | 28438.37 | 11.867 | 12.318 | 15.836 | 0.963 | 0.749 | 1 | 1 | 1 | 0 | 0 | L0S0
1276750 | 2026-11-13 02:18:00 | 28378.00 | 28390.50 | 28376.50 | 28389.75 | 88 | 20 | 0 | 28438.32 | 12.019 | 12.335 | 15.834 | 0.974 | 0.759 | 1 | 1 | 1 | 0 | 0 | L0S0
1276751 | 2026-11-13 02:19:01 | 28390.50 | 28392.50 | 28363.00 | 28365.50 | 210 | -56 | 0 | 28438.15 | 13.268 | 12.506 | 15.851 | 1.061 | 0.837 | 1 | -1 | 1 | 0 | 0 | L0S0
1276752 | 2026-11-13 02:20:00 | 28365.00 | 28371.75 | 28359.00 | 28359.00 | 105 | -33 | 0 | 28438.06 | 13.231 | 12.509 | 15.847 | 1.058 | 0.835 | 1 | -1 | -1 | 0 | 0 | L0S1
1276753 | 2026-11-13 02:21:00 | 28359.00 | 28365.25 | 28358.00 | 28361.50 | 172 | -8 | 0 | 28437.90 | 12.804 | 12.456 | 15.837 | 1.028 | 0.808 | 1 | -1 | 1 | 0 | 0 | L0S0
1276754 | 2026-11-13 02:22:00 | 28360.25 | 28363.50 | 28353.50 | 28353.50 | 140 | -20 | 0 | 28437.76 | 12.604 | 12.432 | 15.829 | 1.014 | 0.796 | 1 | -1 | -1 | 0 | 0 | L0S1
1276755 | 2026-11-13 02:23:00 | 28352.50 | 28355.00 | 28343.50 | 28346.00 | 284 | 10 | 0 | 28437.46 | 12.525 | 12.422 | 15.824 | 1.008 | 0.792 | -1 | -1 | -1 | 0 | 0 | L0S1
1276756 | 2026-11-13 02:24:00 | 28346.00 | 28358.75 | 28342.00 | 28342.00 | 330 | 52 | 0 | 28437.10 | 12.826 | 12.466 | 15.825 | 1.029 | 0.811 | -1 | -1 | -1 | 0 | 0 | L0S1
1276757 | 2026-11-13 02:25:00 | 28342.25 | 28350.25 | 28339.75 | 28341.00 | 133 | 3 | 0 | 28436.95 | 12.660 | 12.446 | 15.818 | 1.017 | 0.800 | -1 | -1 | -1 | 0 | 0 | L0S1
1276758 | 2026-11-13 02:26:00 | 28340.25 | 28349.00 | 28340.25 | 28347.00 | 91 | -3 | 0 | 28436.85 | 12.381 | 12.409 | 15.809 | 0.998 | 0.783 | -1 | -1 | -1 | 0 | 0 | L0S1
1276759 | 2026-11-13 02:27:01 | 28346.75 | 28350.75 | 28340.00 | 28340.25 | 170 | -26 | 0 | 28436.67 | 12.265 | 12.392 | 15.803 | 0.990 | 0.776 | -1 | -1 | -1 | 0 | 0 | L0S1
1276760 | 2026-11-13 02:28:09 | 28340.75 | 28352.50 | 28337.25 | 28350.25 | 246 | 80 | 0 | 28436.40 | 12.478 | 12.421 | 15.802 | 1.005 | 0.790 | -1 | -1 | -1 | 0 | 0 | L0S1
1276761 | 2026-11-13 02:29:00 | 28350.25 | 28360.75 | 28348.75 | 28359.25 | 108 | 18 | 0 | 28436.30 | 12.444 | 12.417 | 15.798 | 1.002 | 0.788 | -1 | -1 | 1 | 0 | 0 | L0S1
1276762 | 2026-11-13 02:30:00 | 28357.75 | 28363.75 | 28352.25 | 28357.75 | 129 | 15 | 0 | 28436.18 | 12.376 | 12.408 | 15.792 | 0.997 | 0.784 | -1 | -1 | 1 | 0 | 0 | L0S1
1276763 | 2026-11-13 02:31:00 | 28356.50 | 28358.25 | 28347.00 | 28353.00 | 95 | 3 | 0 | 28436.09 | 12.296 | 12.396 | 15.787 | 0.992 | 0.779 | -1 | -1 | -1 | 0 | 0 | L0S1
1276764 | 2026-11-13 02:32:00 | 28353.25 | 28353.25 | 28337.50 | 28338.50 | 147 | -49 | 0 | 28435.93 | 12.543 | 12.430 | 15.787 | 1.009 | 0.795 | -1 | -1 | -1 | 0 | 0 | L0S1
1276765 | 2026-11-13 02:33:00 | 28339.50 | 28341.75 | 28334.25 | 28335.00 | 99 | -21 | 0 | 28435.81 | 12.182 | 12.380 | 15.776 | 0.984 | 0.772 | -1 | -1 | -1 | 0 | 0 | L0S1
1276766 | 2026-11-13 02:34:00 | 28334.25 | 28339.75 | 28327.25 | 28338.50 | 179 | -35 | 0 | 28435.60 | 12.205 | 12.381 | 15.772 | 0.986 | 0.774 | -1 | -1 | -1 | 0 | 0 | L0S1
1276767 | 2026-11-13 02:35:07 | 28338.25 | 28343.75 | 28336.50 | 28342.50 | 76 | 24 | 0 | 28435.52 | 11.851 | 12.330 | 15.762 | 0.961 | 0.752 | -1 | -1 | -1 | 0 | 0 | L0S1
1276768 | 2026-11-13 02:36:02 | 28344.50 | 28345.25 | 28332.00 | 28337.00 | 95 | -17 | 0 | 28435.41 | 11.951 | 12.339 | 15.758 | 0.969 | 0.758 | -1 | -1 | -1 | 0 | 0 | L0S1
1276769 | 2026-11-13 02:37:00 | 28338.75 | 28341.50 | 28328.25 | 28328.25 | 93 | -23 | 0 | 28435.29 | 12.044 | 12.348 | 15.755 | 0.975 | 0.764 | -1 | -1 | -1 | 0 | 0 | L0S1
1276770 | 2026-11-13 02:38:00 | 28327.75 | 28338.00 | 28316.25 | 28316.25 | 295 | -141 | 0 | 28434.91 | 12.737 | 12.442 | 15.763 | 1.024 | 0.808 | -1 | -1 | -1 | 0 | 0 | L0S1
1276771 | 2026-11-13 02:39:00 | 28315.50 | 28322.00 | 28306.50 | 28315.25 | 251 | -31 | 0 | 28434.56 | 12.934 | 12.473 | 15.762 | 1.037 | 0.821 | -1 | -1 | -1 | 0 | 0 | L0S1
1276772 | 2026-11-13 02:40:00 | 28316.00 | 28323.25 | 28307.00 | 28313.50 | 267 | -73 | 0 | 28434.19 | 13.171 | 12.511 | 15.763 | 1.053 | 0.836 | -1 | -1 | -1 | 0 | 0 | L0S1
1276773 | 2026-11-13 02:41:02 | 28314.50 | 28328.50 | 28314.50 | 28323.50 | 167 | 9 | 0 | 28433.97 | 13.302 | 12.536 | 15.762 | 1.061 | 0.844 | -1 | -1 | -1 | 0 | 0 | L0S1
1276774 | 2026-11-13 02:42:00 | 28324.00 | 28333.00 | 28324.00 | 28330.75 | 108 | 20 | 0 | 28433.84 | 13.030 | 12.505 | 15.754 | 1.042 | 0.827 | -1 | -1 | -1 | 0 | 0 | L0S1
1276775 | 2026-11-13 02:43:00 | 28332.50 | 28334.00 | 28330.00 | 28334.00 | 65 | -7 | 0 | 28433.76 | 12.385 | 12.420 | 15.740 | 0.997 | 0.787 | -1 | -1 | -1 | 1 | -1 | L0S1
```
