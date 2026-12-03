# KO_PACK_85_SUPP: LNG01 supplement to KO_PACK_85 (London, time_m_7, levels_fib5_reject_20990, filters B_hma_turn&B_ma_kama+vwap+ema200, bracket e_t60_s60_T0_cd5, INV): exit-key line, lots, layers and the extra dates (EX-NYPM, 2026-12-03; research only)

**Labels.** see KO_PACK_85.md for the exact labels (P0..P4 +7,805 / +9,583 / +4,395 / +3,189 / +2,895; 42 months +37,066). This supplement adds exit key line, lots, layers, bar counts and trade lists for 30 Oct, 2-5 Nov, 6, 9, 10 Nov. Part of the London R21 joint (LNG01 x2): +4,189k / DD 35.1k / score 119.5. TAPE chain numbers.
**DATA GAP (tape bar store on the research box; keep this note):** trading dates 20261102, 20261103, 20261104 have NO bars in the store and 20261105 holds only 720 bars (11:00-16:59 ET); the lists below are empty (or partial for 5 Nov) for those dates. The relay's own ticks for 30 Oct-4 Nov and 5-6 Nov cannot be reproduced here: the port is checkable trade for trade on 20261030, 20261106, 20261109 and 20261110 only; 2-4 Nov and the first half of 5 Nov need those ticks loaded into the tape store.

## BUILD SPEC
- Session: London 02:00-08:30 ET (sess_id % 10 == 1, part 0), flat at 08:30 ET.
- Signal bar: CLOSED time_m_7 bar of the row (see KO_PACK_85 for the bar definition); MARKET entry t_close + 1 s.
- Bracket: cell e_t60_s60_T0_cd5: target 60 pt, stop 60 pt, no time exit, cooldown cd5; ls_mgr rr 1.0.
- Filters (all must PASS): B_hma_turn & B_ma_kama states, vwap side, ema200 side (trade direction, INV cell).
- Lots: 2 (x2; tag MF15).
- Layers: London layers in the exact set TL3_EXF_R21_LO_joint_SN (as built): stack loss cap 14,400 over the 10 London books (6R; 21 lots, 686 per lot; scaled form = 14,400 x lots / 21); ER sizer thr 0.4 lo 0.5; DLC consec N = 3 (halt after 3 consecutive losing Stop exits) on all ten tags; zone MF2 dist 50 pt Half; per-stream day caps off; size-neutral fills; no profit key.
- No-entry windows: none.
- Exit keys: G keep = none, arm = none ("no profit key"; plain bracket, ls_mgr rr 1.0, sess LO).

## SPEC: entry / bracket block and EVERY eligible signal on trading dates 2026-10-30, 11-02..05, 11-06, 11-09, 11-10 (code/hf/ko_spec.py; tape chain, 1 lot, IN-SAMPLE)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104, 20261105, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 16 eligible London signals listed (the date has 53 base signals in all sessions; the other 37 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
2026-10-30 02:42:00 | 183851 | E | +1 | -1 | BLOCK c29019.50<vw28971.78 | PASS c29019.50 ema200 29268.31 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-10-30 02:56:00 | 183853 | E | -1 | +1 | PASS c28996.75>vw28972.22 | BLOCK c28996.75 ema200 29262.98 | PASS state+1 | PASS state+1 | BLOCK | -
2026-10-30 03:03:00 | 183854 | E | +1 | -1 | BLOCK c28995.75<vw28972.37 | PASS c28995.75 ema200 29260.32 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-10-30 03:10:00 | 183855 | E | -1 | +1 | PASS c28987.75>vw28972.54 | BLOCK c28987.75 ema200 29257.61 | PASS state+1 | PASS state+1 | BLOCK | -
2026-10-30 03:45:00 | 183860 | E | +1 | -1 | PASS c28969.00<vw28972.56 | PASS c28969.00 ema200 29243.68 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-10-30 03:59:00 | 183862 | E | +1 | -1 | PASS c28945.50<vw28971.68 | PASS c28945.50 ema200 29237.65 | PASS state-1 | PASS state-1 | PASS | -
2026-10-30 04:13:00 | 183864 | E | -1 | +1 | BLOCK c28904.00>vw28969.96 | BLOCK c28904.00 ema200 29231.18 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 04:34:00 | 183867 | E | +1 | -1 | PASS c28909.25<vw28967.99 | PASS c28909.25 ema200 29221.50 | PASS state-1 | PASS state-1 | PASS | -
2026-10-30 05:23:00 | 183874 | E | -1 | +1 | BLOCK c28910.75>vw28967.14 | BLOCK c28910.75 ema200 29203.44 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-10-30 05:30:00 | 183875 | E | +1 | -1 | PASS c28917.75<vw28966.62 | PASS c28917.75 ema200 29200.60 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-10-30 05:44:00 | 183877 | E | -1 | +1 | BLOCK c28924.00>vw28965.84 | BLOCK c28924.00 ema200 29195.13 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 06:40:00 | 183885 | E | -1 | +1 | BLOCK c28867.00>vw28958.66 | BLOCK c28867.00 ema200 29170.17 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 07:01:00 | 183888 | E | -1 | +1 | BLOCK c28840.00>vw28955.85 | BLOCK c28840.00 ema200 29160.57 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 07:22:00 | 183891 | E | -1 | +1 | BLOCK c28844.50>vw28952.41 | BLOCK c28844.50 ema200 29151.19 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 07:36:00 | 183893 | E | -1 | +1 | BLOCK c28823.50>vw28950.20 | BLOCK c28823.50 ema200 29144.77 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-10-30 08:11:00 | 183898 | E | -1 | +1 | BLOCK c28816.50>vw28939.69 | BLOCK c28816.50 ema200 29127.81 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261102: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
```
##### trading date 20261105: 0 eligible London signals listed (the date has 18 base signals in all sessions; the other 18 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
```
##### trading date 20261106: 17 eligible London signals listed (the date has 76 base signals in all sessions; the other 59 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-06 02:21:00 | 184101 | E | -1 | +1 | PASS c26905.00>vw26874.07 | BLOCK c26905.00 ema200 27471.94 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-06 02:35:00 | 184103 | E | -1 | +1 | BLOCK c26826.50>vw26873.31 | BLOCK c26826.50 ema200 27459.26 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-06 02:42:00 | 184104 | E | +1 | -1 | BLOCK c26938.75<vw26873.71 | PASS c26938.75 ema200 27454.08 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-06 03:17:00 | 184109 | E | +1 | -1 | BLOCK c27000.25<vw26880.12 | PASS c27000.25 ema200 27431.38 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-06 03:38:00 | 184112 | E | +1 | -1 | BLOCK c27008.50<vw26883.50 | PASS c27008.50 ema200 27418.73 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-06 04:06:00 | 184116 | E | +1 | -1 | BLOCK c27101.00<vw26891.40 | PASS c27101.00 ema200 27404.84 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-06 05:16:00 | 184126 | E | -1 | +1 | PASS c27089.00>vw26922.06 | BLOCK c27089.00 ema200 27381.47 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-06 05:30:00 | 184128 | E | +1 | -1 | BLOCK c27117.50<vw26924.56 | PASS c27117.50 ema200 27376.04 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-06 05:37:00 | 184129 | E | +1 | -1 | BLOCK c27113.00<vw26925.50 | PASS c27113.00 ema200 27373.42 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-06 06:05:00 | 184133 | E | -1 | +1 | PASS c27097.50>vw26930.11 | BLOCK c27097.50 ema200 27363.02 | BLOCK state-1 | PASS state+1 | BLOCK | -
2026-11-06 06:12:00 | 184134 | E | +1 | -1 | BLOCK c27105.25<vw26930.87 | PASS c27105.25 ema200 27360.46 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-06 06:19:00 | 184135 | E | -1 | +1 | PASS c27093.75>vw26931.34 | BLOCK c27093.75 ema200 27357.81 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-06 06:26:00 | 184136 | E | +1 | -1 | BLOCK c27141.50<vw26932.27 | PASS c27141.50 ema200 27355.65 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-06 07:22:00 | 184144 | E | +1 | -1 | BLOCK c27126.25<vw26947.80 | PASS c27126.25 ema200 27340.47 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-06 07:50:00 | 184148 | E | -1 | +1 | PASS c27109.50>vw26953.98 | BLOCK c27109.50 ema200 27332.70 | BLOCK state-1 | PASS state+1 | BLOCK | -
2026-11-06 07:57:00 | 184149 | E | -1 | +1 | PASS c27098.75>vw26955.02 | BLOCK c27098.75 ema200 27330.38 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-06 08:25:00 | 184153 | E | +1 | -1 | BLOCK c27145.00<vw26961.71 | PASS c27145.00 ema200 27321.83 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261109: 19 eligible London signals listed (the date has 69 base signals in all sessions; the other 50 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-09 02:07:00 | 184299 | E | -1 | +1 | BLOCK c27057.25>vw27104.58 | BLOCK c27057.25 ema200 27188.71 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-09 03:31:00 | 184311 | E | +1 | -1 | PASS c27012.50<vw27069.14 | PASS c27012.50 ema200 27160.44 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 04:48:00 | 184322 | E | +1 | -1 | BLOCK c27073.25<vw27069.74 | PASS c27073.25 ema200 27151.37 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 04:55:00 | 184323 | E | +1 | -1 | BLOCK c27137.50<vw27070.17 | PASS c27137.50 ema200 27151.23 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 05:02:00 | 184324 | E | -1 | +1 | PASS c27130.50>vw27070.54 | BLOCK c27130.50 ema200 27151.02 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-09 05:09:00 | 184325 | E | +1 | -1 | BLOCK c27140.25<vw27071.04 | PASS c27140.25 ema200 27150.91 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 05:16:00 | 184326 | E | +1 | -1 | BLOCK c27146.00<vw27071.50 | PASS c27146.00 ema200 27150.87 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 05:51:00 | 184331 | E | +1 | -1 | BLOCK c27149.25<vw27074.49 | PASS c27149.25 ema200 27151.40 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 06:12:00 | 184334 | E | +1 | -1 | BLOCK c27178.75<vw27076.21 | BLOCK c27178.75 ema200 27151.56 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 06:19:00 | 184335 | E | +1 | -1 | BLOCK c27240.25<vw27078.42 | BLOCK c27240.25 ema200 27152.44 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 06:33:00 | 184337 | E | +1 | -1 | BLOCK c27210.75<vw27080.78 | BLOCK c27210.75 ema200 27153.37 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 06:40:00 | 184338 | E | -1 | +1 | PASS c27201.25>vw27081.25 | PASS c27201.25 ema200 27153.85 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-09 06:54:00 | 184340 | E | +1 | -1 | BLOCK c27200.75<vw27082.40 | BLOCK c27200.75 ema200 27154.76 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 07:08:00 | 184342 | E | +1 | -1 | BLOCK c27221.75<vw27084.32 | BLOCK c27221.75 ema200 27155.90 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 07:15:00 | 184343 | E | -1 | +1 | PASS c27210.00>vw27085.58 | PASS c27210.00 ema200 27156.43 | PASS state+1 | PASS state+1 | PASS | -
2026-11-09 07:22:00 | 184344 | E | +1 | -1 | BLOCK c27217.00<vw27086.67 | BLOCK c27217.00 ema200 27157.04 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 07:29:00 | 184345 | E | +1 | -1 | BLOCK c27226.50<vw27087.46 | BLOCK c27226.50 ema200 27157.73 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 07:36:00 | 184346 | E | +1 | -1 | BLOCK c27253.75<vw27090.10 | BLOCK c27253.75 ema200 27158.68 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 08:18:00 | 184352 | E | -1 | +1 | PASS c27269.00>vw27110.07 | PASS c27269.00 ema200 27167.29 | PASS state+1 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 27 eligible London signals listed (the date has 84 base signals in all sessions; the other 57 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_hma_turn (value) | B_ma_kama (value) | ALL | TAKEN
2026-11-10 02:07:00 | 184499 | E | -1 | +1 | BLOCK c27964.00>vw27993.60 | PASS c27964.00 ema200 27777.06 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 02:35:00 | 184503 | E | -1 | +1 | BLOCK c27959.25>vw27991.76 | PASS c27959.25 ema200 27784.07 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 02:42:00 | 184504 | E | +1 | -1 | PASS c27979.75<vw27991.49 | BLOCK c27979.75 ema200 27786.01 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-10 02:49:00 | 184505 | E | +1 | -1 | BLOCK c28000.25<vw27991.54 | BLOCK c28000.25 ema200 27788.14 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-10 03:03:00 | 184507 | E | +1 | -1 | BLOCK c28026.00<vw27991.58 | BLOCK c28026.00 ema200 27792.30 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-10 03:10:00 | 184508 | E | -1 | +1 | PASS c28002.75>vw27991.91 | PASS c28002.75 ema200 27794.39 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-10 03:31:00 | 184511 | E | -1 | +1 | BLOCK c27974.75>vw27992.02 | PASS c27974.75 ema200 27799.94 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 03:45:00 | 184513 | E | +1 | -1 | BLOCK c27997.50<vw27992.03 | BLOCK c27997.50 ema200 27803.81 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-10 03:52:00 | 184514 | E | +1 | -1 | BLOCK c28008.50<vw27992.12 | BLOCK c28008.50 ema200 27805.85 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-10 05:23:00 | 184527 | E | +1 | -1 | PASS c27953.00<vw27987.48 | BLOCK c27953.00 ema200 27826.13 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-10 05:30:00 | 184528 | E | -1 | +1 | BLOCK c27938.00>vw27987.27 | PASS c27938.00 ema200 27827.24 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 05:37:00 | 184529 | E | -1 | +1 | BLOCK c27928.75>vw27986.84 | PASS c27928.75 ema200 27828.25 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 05:51:00 | 184531 | E | +1 | -1 | PASS c27917.00<vw27984.90 | BLOCK c27917.00 ema200 27829.89 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-10 06:05:00 | 184533 | E | -1 | +1 | BLOCK c27919.25>vw27983.82 | PASS c27919.25 ema200 27831.76 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 06:12:00 | 184534 | E | +1 | -1 | PASS c27941.00<vw27983.27 | BLOCK c27941.00 ema200 27832.85 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-10 06:19:00 | 184535 | E | +1 | -1 | PASS c27946.00<vw27983.04 | BLOCK c27946.00 ema200 27833.98 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-10 06:54:00 | 184540 | E | +1 | -1 | PASS c27937.00<vw27981.62 | BLOCK c27937.00 ema200 27839.29 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-10 07:01:00 | 184541 | E | -1 | +1 | BLOCK c27931.00>vw27981.11 | PASS c27931.00 ema200 27840.20 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:08:00 | 184542 | E | -1 | +1 | BLOCK c27919.50>vw27980.66 | PASS c27919.50 ema200 27840.99 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:15:00 | 184543 | E | -1 | +1 | BLOCK c27911.75>vw27980.17 | PASS c27911.75 ema200 27841.69 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:29:00 | 184545 | E | -1 | +1 | BLOCK c27919.75>vw27978.91 | PASS c27919.75 ema200 27843.30 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:36:00 | 184546 | E | -1 | +1 | BLOCK c27901.50>vw27977.67 | PASS c27901.50 ema200 27843.88 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:43:00 | 184547 | E | -1 | +1 | BLOCK c27901.50>vw27976.84 | PASS c27901.50 ema200 27844.46 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 07:57:00 | 184549 | E | -1 | +1 | BLOCK c27896.50>vw27975.10 | PASS c27896.50 ema200 27845.57 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 08:04:00 | 184550 | E | +1 | -1 | PASS c27912.50<vw27974.26 | BLOCK c27912.50 ema200 27846.23 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-10 08:11:00 | 184551 | E | -1 | +1 | BLOCK c27891.00>vw27973.25 | PASS c27891.00 ema200 27846.68 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-10 08:18:00 | 184552 | E | -1 | +1 | BLOCK c27855.50>vw27970.92 | PASS c27855.50 ema200 27846.77 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
```


## #### TRADE LIST and BAR COUNTS (code/hf/pack_trades_nypm.py; cell e_t60_s60_T0_cd5, row time_m_7; tape chain, 1 lot, IN-SAMPLE dates; entry / exit prices = first tape print at / after the engine fill time, points = engine gross points (entry to exit, trade direction), session 1)

| trading date | bars (all sessions) | bars in book session | base signals (all) | base signals in session | trades taken | note |
|---|---|---|---|---|---|---|
| 20261030 | 200 | 55 | 53 | 16 | 2 |  |
| 20261102 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261103 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261104 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261105 | 53 | 0 | 18 | 0 | 0 |  |
| 20261106 | 200 | 55 | 76 | 17 | 0 |  |
| 20261109 | 200 | 55 | 69 | 19 | 2 |  |
| 20261110 | 200 | 55 | 84 | 27 | 1 |  |

```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
20261030 | 2026-10-30 03:45:00 | -1 | 2026-10-30 03:45:01.295 | 28963.25 | 2026-10-30 04:08:03.756 | 28902.75 | +60.00 | 183860
20261030 | 2026-10-30 05:30:00 | -1 | 2026-10-30 05:30:01.776 | 28916.50 | 2026-10-30 06:01:09.614 | 28855.75 | +60.00 | 183875
20261109 | 2026-11-09 06:40:00 | +1 | 2026-11-09 06:40:03.254 | 27205.75 | 2026-11-09 07:39:39.449 | 27266.50 | +60.00 | 184338
20261109 | 2026-11-09 08:18:00 | +1 | 2026-11-09 08:18:01.897 | 27269.00 | 2026-11-09 08:29:59.869 | 27283.25 | +13.94 | 184352
20261110 | 2026-11-10 03:10:00 | +1 | 2026-11-10 03:10:01.439 | 28003.50 | 2026-11-10 04:00:13.412 | 27942.75 | -61.06 | 184508
```
