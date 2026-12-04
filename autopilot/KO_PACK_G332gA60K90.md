# KO_PACK_G332gA60K90: G332 = NY PM fade-type levels_fvg5 false-break (native) on 5-point-and-figure bars (pnf_5, corrected scale), filters ema100 + lb20 + vr100_1.2 + B_supertrend, bracket e_t120_s60_T60_cd5 (target 120 / stop 60 points, 60-minute time exit), key gA60K90, no L2, 2 lots - build pack (EX-GATE 21:29Z; research only; exact engine)

## VERIFICATION (answer first)
VERIFIED: 1,206 of 1,206 stored (cleaned) G332 events reproduced exactly (stored-only 0; 886 of 886 before 2025-11, Nov 5-13 14 of 14) on the corrected-scale pnf_5 bars rebuilt from the tape; the rebuild also emits 3 events the cleaned file drops (tape-gap fills). Forward events 11-16..12-02: 18.

## FACTS, BRACKET, KEY, LAYERS
- Cell G332 (generated HF cell, events HF_G332 -> cleaned events HF_G332C: 3 of 1,209 base events were fills inside a tape gap and are dropped (FAKE FILL guard F4), 1,206 events 2023..2026-11-13); row pnf_5 = point-and-figure bars on the corrected scale; trigger trig_levels_fvg5 false_break_native; filters ema100, lb20, vr100_1.2, B_supertrend. No L2.
- Add set TL3_EXG_KG5_G332_gA60K90_TG / TL3_EXF_R710_NP_17_TG (EX-FIT, v108 NY PM + G332 as MF60 at 2 lots), forward set TL3_FW2_R710_NP_17_TG.
- Entry: market at signal-bar close + 1 s, 2 lots; target 120 points, stop 60 points; time exit 60 minutes; session end 16:00 ET flat; cooldown 5.
- KEY gA60K90 (ls_mgr peaklock gb [0.6, 0.9], rr 2.0): ARM when the best open profit reaches 0.6 x rr = 1.2 R = 72 points (60% of the 120-point target); then the resting stop keeps 90% of the PEAK profit and ratchets with each new peak; the TARGET (120 points) is KEPT. Nothing else.
- Layers: NY PM profit stop 22,400 = 1,120 x 20 lots (tags MF2 MF3 MF30 MF31 MF33 MF60); halt dl_hooks on those tags; sizer 0.40 / 0.5 (acts at 2 lots: may halve to 1); zone entries MF2 / MF3 only.
- The forward NY PM base here has no NP-BOND / NP-DOW events (YM / ZN data end 11-13 / 11-10).

## SIGNAL TABLES (30 Oct, 6 / 9 / 10 Nov; code/hf/ko_spec.py; PASS / BLOCK per filter; entry windows as in the cell)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `pnf_5`, known at its `t_close` (known_ts). Eligible = NY PM (sess_id % 10 == 4) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY PM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T60_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (16:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 28 eligible NY PM signals listed (the date has 83 base signals in all sessions; the other 55 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-10-30 12:02:08 | 1000569 | E | -1 | -1 | PASS c28597.50 ema100 28703.99 | PASS  | PASS vr1.074 | PASS state-1 | PASS | TAKEN
2026-10-30 12:41:11 | 1000606 | E | +1 | +1 | BLOCK c28636.50 ema100 28649.43 | PASS  | PASS vr0.978 | PASS state+1 | BLOCK | -
2026-10-30 12:43:29 | 1000607 | E | -1 | -1 | PASS c28597.50 ema100 28648.40 | BLOCK  | PASS vr1.041 | BLOCK state+1 | BLOCK | -
2026-10-30 12:59:59 | 1000640 | E | +1 | +1 | BLOCK c28535.75 ema100 28590.91 | BLOCK  | PASS vr0.936 | BLOCK state-1 | BLOCK | -
2026-10-30 13:00:21 | 1000641 | E | -1 | -1 | PASS c28519.50 ema100 28589.49 | BLOCK  | PASS vr0.931 | PASS state-1 | BLOCK | -
2026-10-30 13:00:34 | 1000642 | E | +1 | +1 | BLOCK c28532.50 ema100 28588.36 | BLOCK  | PASS vr0.915 | BLOCK state-1 | BLOCK | -
2026-10-30 13:01:02 | 1000643 | E | -1 | -1 | PASS c28522.75 ema100 28587.07 | BLOCK  | PASS vr0.891 | PASS state-1 | BLOCK | -
2026-10-30 13:01:06 | 1000644 | E | +1 | +1 | BLOCK c28532.50 ema100 28585.98 | BLOCK  | PASS vr0.868 | BLOCK state-1 | BLOCK | -
2026-10-30 13:25:04 | 1000670 | E | +1 | +1 | BLOCK c28496.75 ema100 28544.01 | BLOCK  | PASS vr0.969 | BLOCK state-1 | BLOCK | -
2026-10-30 13:25:23 | 1000671 | E | -1 | -1 | PASS c28487.00 ema100 28542.88 | BLOCK  | PASS vr0.941 | PASS state-1 | BLOCK | -
2026-10-30 13:25:44 | 1000672 | E | +1 | +1 | BLOCK c28496.75 ema100 28541.97 | BLOCK  | PASS vr0.915 | BLOCK state-1 | BLOCK | -
2026-10-30 13:27:31 | 1000673 | E | -1 | -1 | PASS c28470.75 ema100 28540.56 | BLOCK  | PASS vr0.946 | PASS state-1 | BLOCK | -
2026-10-30 13:28:59 | 1000674 | E | +1 | +1 | BLOCK c28493.50 ema100 28539.62 | BLOCK  | PASS vr0.963 | BLOCK state-1 | BLOCK | -
2026-10-30 13:30:41 | 1000675 | E | -1 | -1 | PASS c28467.50 ema100 28538.20 | BLOCK  | PASS vr0.989 | PASS state-1 | BLOCK | -
2026-10-30 13:41:46 | 1000682 | E | +1 | +1 | BLOCK c28464.25 ema100 28526.96 | BLOCK  | PASS vr1.040 | BLOCK state-1 | BLOCK | -
2026-10-30 13:44:56 | 1000683 | E | -1 | -1 | PASS c28444.75 ema100 28525.33 | BLOCK  | PASS vr1.039 | PASS state-1 | BLOCK | -
2026-10-30 13:45:09 | 1000684 | E | +1 | +1 | BLOCK c28470.75 ema100 28524.25 | BLOCK  | PASS vr1.058 | BLOCK state-1 | BLOCK | -
2026-10-30 14:58:20 | 1000774 | E | +1 | +1 | BLOCK c28334.25 ema100 28336.54 | PASS  | PASS vr1.073 | PASS state+1 | BLOCK | -
2026-10-30 14:59:35 | 1000776 | E | +1 | +1 | PASS c28340.75 ema100 28336.14 | PASS  | PASS vr1.099 | PASS state+1 | PASS | TAKEN
2026-10-30 15:05:36 | 1000790 | E | +1 | +1 | PASS c28334.25 ema100 28328.60 | BLOCK  | PASS vr1.083 | PASS state+1 | BLOCK | -
2026-10-30 15:07:38 | 1000794 | E | +1 | +1 | PASS c28363.50 ema100 28328.31 | PASS  | PASS vr1.163 | PASS state+1 | PASS | -
2026-10-30 15:07:49 | 1000795 | E | -1 | -1 | BLOCK c28347.25 ema100 28328.69 | BLOCK  | PASS vr1.139 | BLOCK state+1 | BLOCK | -
2026-10-30 15:08:04 | 1000796 | E | +1 | +1 | PASS c28357.00 ema100 28329.25 | BLOCK  | PASS vr1.098 | PASS state+1 | BLOCK | -
2026-10-30 15:08:20 | 1000797 | E | -1 | -1 | BLOCK c28347.25 ema100 28329.61 | BLOCK  | PASS vr1.059 | BLOCK state+1 | BLOCK | -
2026-10-30 15:09:11 | 1000798 | E | +1 | +1 | PASS c28373.25 ema100 28330.47 | PASS  | PASS vr1.073 | PASS state+1 | PASS | -
2026-10-30 15:17:34 | 1000817 | E | -1 | -1 | BLOCK c28350.50 ema100 28345.05 | BLOCK  | PASS vr1.062 | BLOCK state+1 | BLOCK | -
2026-10-30 15:19:01 | 1000819 | E | -1 | -1 | PASS c28324.50 ema100 28344.94 | PASS  | PASS vr1.072 | PASS state-1 | PASS | -
2026-10-30 15:21:05 | 1000820 | E | +1 | +1 | PASS c28360.25 ema100 28345.24 | BLOCK  | PASS vr1.113 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261106: 22 eligible NY PM signals listed (the date has 76 base signals in all sessions; the other 54 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-06 12:02:50 | 1004878 | E | -1 | -1 | PASS c27207.00 ema100 27247.90 | PASS  | PASS vr1.000 | PASS state-1 | PASS | TAKEN
2026-11-06 12:03:32 | 1004880 | E | -1 | -1 | PASS c27207.00 ema100 27246.66 | BLOCK  | PASS vr0.979 | PASS state-1 | BLOCK | -
2026-11-06 12:04:40 | 1004882 | E | -1 | -1 | PASS c27177.00 ema100 27244.73 | PASS  | PASS vr1.003 | PASS state-1 | PASS | -
2026-11-06 12:05:22 | 1004884 | E | -1 | -1 | PASS c27169.50 ema100 27242.14 | PASS  | PASS vr0.963 | PASS state-1 | PASS | -
2026-11-06 12:05:35 | 1004886 | E | -1 | -1 | PASS c27169.50 ema100 27239.51 | BLOCK  | PASS vr0.908 | PASS state-1 | BLOCK | -
2026-11-06 12:06:38 | 1004887 | E | +1 | +1 | BLOCK c27229.50 ema100 27239.31 | BLOCK  | PASS vr1.017 | BLOCK state-1 | BLOCK | -
2026-11-06 12:08:26 | 1004890 | E | -1 | -1 | PASS c27203.25 ema100 27238.08 | BLOCK  | PASS vr0.987 | BLOCK state+1 | BLOCK | -
2026-11-06 12:09:36 | 1004892 | E | -1 | -1 | PASS c27188.25 ema100 27236.63 | BLOCK  | PASS vr0.970 | BLOCK state+1 | BLOCK | -
2026-11-06 12:46:06 | 1005007 | E | +1 | +1 | BLOCK c27117.00 ema100 27121.25 | PASS  | PASS vr1.024 | PASS state+1 | BLOCK | -
2026-11-06 12:46:20 | 1005008 | E | -1 | -1 | PASS c27102.00 ema100 27120.87 | BLOCK  | PASS vr1.003 | BLOCK state+1 | BLOCK | -
2026-11-06 12:46:27 | 1005009 | E | +1 | +1 | BLOCK c27113.25 ema100 27120.72 | BLOCK  | PASS vr0.972 | PASS state+1 | BLOCK | -
2026-11-06 12:46:35 | 1005010 | E | -1 | -1 | PASS c27098.25 ema100 27120.28 | BLOCK  | PASS vr0.955 | BLOCK state+1 | BLOCK | -
2026-11-06 12:46:45 | 1005011 | E | +1 | +1 | BLOCK c27109.50 ema100 27120.06 | BLOCK  | PASS vr0.928 | PASS state+1 | BLOCK | -
2026-11-06 12:59:24 | 1005039 | E | +1 | +1 | PASS c27124.50 ema100 27093.12 | PASS  | PASS vr1.048 | PASS state+1 | PASS | TAKEN
2026-11-06 13:01:26 | 1005040 | E | -1 | -1 | PASS c27042.00 ema100 27092.10 | BLOCK  | BLOCK vr1.201 | BLOCK state+1 | BLOCK | -
2026-11-06 13:15:00 | 1005073 | E | +1 | +1 | PASS c27109.50 ema100 27085.47 | PASS  | PASS vr0.918 | BLOCK state-1 | BLOCK | -
2026-11-06 13:29:30 | 1005099 | E | +1 | +1 | PASS c27113.25 ema100 27079.74 | PASS  | PASS vr1.037 | BLOCK state-1 | BLOCK | -
2026-11-06 13:30:00 | 1005101 | E | +1 | +1 | PASS c27113.25 ema100 27080.83 | BLOCK  | PASS vr0.972 | BLOCK state-1 | BLOCK | -
2026-11-06 13:32:05 | 1005105 | E | +1 | +1 | PASS c27143.25 ema100 27082.99 | PASS  | PASS vr1.008 | PASS state+1 | PASS | TAKEN
2026-11-06 13:33:20 | 1005109 | E | +1 | +1 | PASS c27169.50 ema100 27087.58 | PASS  | PASS vr1.031 | PASS state+1 | PASS | -
2026-11-06 13:33:51 | 1005110 | E | -1 | -1 | BLOCK c27150.75 ema100 27088.83 | BLOCK  | PASS vr1.018 | BLOCK state+1 | BLOCK | -
2026-11-06 13:35:15 | 1005111 | E | +1 | +1 | PASS c27199.50 ema100 27091.02 | PASS  | PASS vr1.087 | PASS state+1 | PASS | -
```
##### trading date 20261109: 19 eligible NY PM signals listed (the date has 86 base signals in all sessions; the other 67 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 14:47:18 | 1006856 | E | -1 | -1 | BLOCK c28009.50 ema100 27989.85 | PASS  | BLOCK vr1.231 | PASS state-1 | BLOCK | -
2026-11-09 14:51:16 | 1006861 | E | +1 | +1 | PASS c28043.25 ema100 27992.88 | BLOCK  | PASS vr1.143 | BLOCK state-1 | BLOCK | -
2026-11-09 14:54:38 | 1006862 | E | -1 | -1 | PASS c27979.50 ema100 27992.61 | PASS  | BLOCK vr1.238 | PASS state-1 | BLOCK | -
2026-11-09 14:55:42 | 1006865 | E | +1 | +1 | PASS c28054.50 ema100 27995.13 | BLOCK  | BLOCK vr1.252 | BLOCK state-1 | BLOCK | -
2026-11-09 14:57:14 | 1006866 | E | -1 | -1 | PASS c27994.50 ema100 27995.12 | BLOCK  | BLOCK vr1.325 | PASS state-1 | BLOCK | -
2026-11-09 15:01:28 | 1006871 | E | +1 | +1 | PASS c28035.75 ema100 27997.71 | BLOCK  | PASS vr1.184 | BLOCK state-1 | BLOCK | -
2026-11-09 15:08:27 | 1006879 | E | +1 | +1 | PASS c28043.25 ema100 28002.11 | BLOCK  | PASS vr0.954 | BLOCK state-1 | BLOCK | -
2026-11-09 15:10:29 | 1006880 | E | -1 | -1 | BLOCK c28028.25 ema100 28002.63 | BLOCK  | PASS vr0.936 | PASS state-1 | BLOCK | -
2026-11-09 15:11:16 | 1006881 | E | +1 | +1 | PASS c28039.50 ema100 28003.36 | BLOCK  | PASS vr0.908 | BLOCK state-1 | BLOCK | -
2026-11-09 15:11:48 | 1006882 | E | -1 | -1 | BLOCK c28028.25 ema100 28003.85 | BLOCK  | PASS vr0.883 | PASS state-1 | BLOCK | -
2026-11-09 15:20:34 | 1006892 | E | -1 | -1 | BLOCK c28073.25 ema100 28019.90 | BLOCK  | PASS vr0.901 | BLOCK state+1 | BLOCK | -
2026-11-09 15:43:10 | 1006910 | E | -1 | -1 | BLOCK c28069.50 ema100 28043.81 | PASS  | PASS vr0.869 | BLOCK state+1 | BLOCK | -
2026-11-09 15:44:22 | 1006911 | E | +1 | +1 | PASS c28080.75 ema100 28044.54 | BLOCK  | PASS vr0.848 | PASS state+1 | BLOCK | -
2026-11-09 15:45:08 | 1006912 | E | -1 | -1 | BLOCK c28065.75 ema100 28044.96 | PASS  | PASS vr0.839 | BLOCK state+1 | BLOCK | -
2026-11-09 15:47:21 | 1006913 | E | +1 | +1 | PASS c28107.00 ema100 28046.19 | BLOCK  | PASS vr0.905 | PASS state+1 | BLOCK | -
2026-11-09 15:50:00 | 1006916 | E | -1 | -1 | BLOCK c28062.00 ema100 28048.41 | PASS  | PASS vr0.951 | BLOCK state+1 | BLOCK | -
2026-11-09 15:54:08 | 1006924 | E | -1 | -1 | PASS c28039.50 ema100 28049.75 | PASS  | PASS vr0.883 | PASS state-1 | PASS | TAKEN
2026-11-09 15:54:24 | 1006926 | E | -1 | -1 | PASS c28039.50 ema100 28049.57 | BLOCK  | PASS vr0.841 | PASS state-1 | BLOCK | -
2026-11-09 15:55:00 | 1006928 | E | -1 | -1 | PASS c28024.50 ema100 28049.17 | PASS  | PASS vr0.870 | PASS state-1 | PASS | -
```
##### trading date 20261110: 28 eligible NY PM signals listed (the date has 98 base signals in all sessions; the other 70 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | break20 (value) | vr100<=1.2 (value) | B_supertrend (value) | ALL | TAKEN
2026-11-10 12:50:47 | 1008053 | E | +1 | +1 | BLOCK c27607.25 ema100 27634.79 | PASS  | PASS vr0.942 | PASS state+1 | BLOCK | -
2026-11-10 12:52:10 | 1008054 | E | -1 | -1 | PASS c27567.25 ema100 27633.45 | BLOCK  | PASS vr0.985 | BLOCK state+1 | BLOCK | -
2026-11-10 12:52:56 | 1008055 | E | +1 | +1 | BLOCK c27603.25 ema100 27632.85 | BLOCK  | PASS vr1.014 | PASS state+1 | BLOCK | -
2026-11-10 12:57:12 | 1008061 | E | +1 | +1 | PASS c27647.25 ema100 27630.99 | PASS  | PASS vr0.965 | PASS state+1 | PASS | TAKEN
2026-11-10 12:58:00 | 1008062 | E | -1 | -1 | BLOCK c27631.25 ema100 27630.99 | BLOCK  | PASS vr0.945 | BLOCK state+1 | BLOCK | -
2026-11-10 12:58:34 | 1008063 | E | +1 | +1 | PASS c27647.25 ema100 27631.32 | BLOCK  | PASS vr0.928 | PASS state+1 | BLOCK | -
2026-11-10 13:00:07 | 1008066 | E | -1 | -1 | PASS c27615.25 ema100 27631.38 | BLOCK  | PASS vr0.905 | BLOCK state+1 | BLOCK | -
2026-11-10 13:03:05 | 1008072 | E | -1 | -1 | PASS c27595.25 ema100 27630.06 | BLOCK  | PASS vr0.886 | BLOCK state+1 | BLOCK | -
2026-11-10 13:03:46 | 1008074 | E | -1 | -1 | PASS c27595.25 ema100 27628.93 | BLOCK  | PASS vr0.841 | BLOCK state+1 | BLOCK | -
2026-11-10 13:09:06 | 1008082 | E | -1 | -1 | PASS c27595.25 ema100 27627.63 | BLOCK  | PASS vr0.860 | BLOCK state+1 | BLOCK | -
2026-11-10 13:13:22 | 1008086 | E | -1 | -1 | PASS c27587.25 ema100 27626.12 | PASS  | PASS vr0.899 | BLOCK state+1 | BLOCK | -
2026-11-10 13:14:33 | 1008087 | E | +1 | +1 | BLOCK c27611.25 ema100 27625.82 | BLOCK  | PASS vr0.907 | PASS state+1 | BLOCK | -
2026-11-10 13:15:27 | 1008088 | E | -1 | -1 | PASS c27595.25 ema100 27625.22 | BLOCK  | PASS vr0.894 | BLOCK state+1 | BLOCK | -
2026-11-10 13:17:36 | 1008089 | E | +1 | +1 | PASS c27631.25 ema100 27625.34 | BLOCK  | PASS vr0.935 | PASS state+1 | BLOCK | -
2026-11-10 13:20:24 | 1008090 | E | -1 | -1 | PASS c27587.25 ema100 27624.58 | BLOCK  | PASS vr0.993 | BLOCK state+1 | BLOCK | -
2026-11-10 13:21:23 | 1008091 | E | +1 | +1 | BLOCK c27603.25 ema100 27624.16 | BLOCK  | PASS vr0.973 | PASS state+1 | BLOCK | -
2026-11-10 13:22:15 | 1008092 | E | -1 | -1 | PASS c27587.25 ema100 27623.43 | BLOCK  | PASS vr0.955 | BLOCK state+1 | BLOCK | -
2026-11-10 13:22:39 | 1008093 | E | +1 | +1 | BLOCK c27603.25 ema100 27623.03 | BLOCK  | PASS vr0.938 | PASS state+1 | BLOCK | -
2026-11-10 13:23:45 | 1008095 | E | +1 | +1 | BLOCK c27607.25 ema100 27622.10 | BLOCK  | PASS vr0.899 | PASS state+1 | BLOCK | -
2026-11-10 13:29:21 | 1008099 | E | +1 | +1 | PASS c27623.25 ema100 27620.29 | BLOCK  | PASS vr0.916 | PASS state+1 | BLOCK | -
2026-11-10 14:01:12 | 1008122 | E | -1 | -1 | BLOCK c27687.25 ema100 27638.24 | BLOCK  | PASS vr1.001 | BLOCK state+1 | BLOCK | -
2026-11-10 14:03:39 | 1008124 | E | -1 | -1 | BLOCK c27687.25 ema100 27640.48 | BLOCK  | PASS vr0.962 | BLOCK state+1 | BLOCK | -
2026-11-10 14:06:16 | 1008126 | E | -1 | -1 | BLOCK c27687.25 ema100 27642.70 | BLOCK  | PASS vr0.950 | BLOCK state+1 | BLOCK | -
2026-11-10 14:16:46 | 1008132 | E | -1 | -1 | BLOCK c27683.25 ema100 27651.06 | BLOCK  | PASS vr1.104 | BLOCK state+1 | BLOCK | -
2026-11-10 15:30:54 | 1008172 | E | -1 | -1 | BLOCK c27791.25 ema100 27706.11 | BLOCK  | PASS vr1.022 | BLOCK state+1 | BLOCK | -
2026-11-10 15:31:24 | 1008173 | E | +1 | +1 | PASS c27803.25 ema100 27708.03 | BLOCK  | PASS vr0.990 | PASS state+1 | BLOCK | -
2026-11-10 15:37:45 | 1008177 | E | +1 | +1 | PASS c27803.25 ema100 27714.67 | BLOCK  | PASS vr0.901 | PASS state+1 | BLOCK | -
2026-11-10 15:50:00 | 1008181 | E | +1 | +1 | PASS c27843.25 ema100 27721.28 | PASS  | PASS vr1.016 | PASS state+1 | PASS | TAKEN
```


## TRADE LISTS (exact engine, set TL3_EXF_R710_NP_17_TG (Oct) / TL3_FW2_R710_NP_17_TG (Nov+); gross $ before the $4.84 / lot fee)
### 30 Oct, 6 / 9 / 10 Nov
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-10-30 12:02:10 | -1 | 1 | 28604.50 | 12:47:04 | 28534.50 | Stop | 1400
2026-10-30 14:59:37 | +1 | 2 | 28331.75 | 15:25:31 | 28402.00 | Stop | 2810
2026-11-06 12:02:52 | -1 | 1 | 27219.75 | 12:36:34 | 27134.25 | Stop | 1710
2026-11-06 12:59:26 | +1 | 1 | 27110.50 | 13:00:43 | 27050.25 | Stop | -1205
2026-11-06 13:32:07 | +1 | 1 | 27131.50 | 13:57:27 | 27189.25 | Stop | 1155
2026-11-09 15:54:10 | -1 | 1 | 28050.50 | 16:00:01 | 28007.75 | UWTime | 855
2026-11-10 12:57:14 | +1 | 1 | 27638.50 | 13:55:22 | 27703.25 | Stop | 1295
2026-11-10 15:50:02 | +1 | 1 | 27838.75 | 16:00:01 | 27834.00 | UWTime | -95
```
### FORWARD 11-16..12-02: 18 trades, net -6067 after fees
```
entry ET | side | lots | entry px | exit ET | exit px | exit | gross $
2026-11-16 14:33:13 | -1 | 1 | 27321.00 | 14:55:27 | 27380.25 | Stop | -1185
2026-11-16 15:18:09 | -1 | 1 | 27255.50 | 15:50:00 | 27310.25 | Stop | -1095
2026-11-17 12:40:07 | -1 | 1 | 26982.50 | 13:26:30 | 27041.25 | Stop | -1175
2026-11-17 14:14:48 | +1 | 1 | 27038.50 | 14:24:42 | 26979.50 | Stop | -1180
2026-11-18 13:32:23 | +1 | 1 | 27247.25 | 14:03:43 | 27187.50 | Stop | -1195
2026-11-18 15:55:02 | +1 | 1 | 27196.25 | 16:00:01 | 27181.00 | UWTime | -305
2026-11-19 12:21:32 | +1 | 1 | 26874.75 | 12:22:44 | 26943.50 | Stop | 1375
2026-11-19 12:39:05 | -1 | 1 | 26981.25 | 12:44:51 | 26910.00 | Stop | 1425
2026-11-20 13:28:25 | -1 | 1 | 25562.25 | 13:34:41 | 25622.00 | Stop | -1195
2026-11-20 14:02:35 | -1 | 1 | 25614.00 | 14:09:28 | 25546.50 | Stop | 1350
2026-11-20 15:22:14 | +1 | 1 | 25328.00 | 15:23:12 | 25269.75 | Stop | -1165
2026-11-23 13:02:31 | +1 | 1 | 26844.50 | 13:38:53 | 26785.25 | Stop | -1185
2026-11-23 14:05:28 | +1 | 1 | 26861.25 | 14:10:13 | 26801.25 | Stop | -1200
2026-11-23 15:00:36 | +1 | 1 | 26828.75 | 15:05:00 | 26772.50 | Stop | -1125
2026-11-23 15:51:55 | -1 | 1 | 26809.50 | 16:00:01 | 26813.25 | UWTime | -75
2026-11-24 13:56:03 | -1 | 1 | 26264.25 | 14:16:14 | 26323.50 | Stop | -1185
2026-11-24 14:37:40 | -1 | 1 | 26249.75 | 14:56:07 | 26183.00 | Stop | 1335
2026-11-25 12:07:14 | +1 | 1 | 25432.50 | 12:09:02 | 25522.50 | Stop | 1800
```

## GENERIC V3 APPENDIX (code/hf/ko_pack2.py pack 300: bar builder, trigger and every filter module verbatim, hf_core / hf_stack filter lines, session end, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row pnf_5, 1024245 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-12-02 12:29:58 ET; base LAD_levels_fvg5_false_break_native_10586_both_WITH; filter set ema100+lb20+vr100_1.2+B_supertrend; mask 8274)
- last PASS signal bar of this run = 1011060 (2026-11-13 12:06:26 ET); base signals in eligible Asia bars 15663, pass 2988 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell G332: row pnf_5, trigger trig_levels_fvg5 / false_break_native / {"M": 3, "k": 0.5}, filter set ema100+lb20+vr100_1.2+B_supertrend
#### Trigger: trig_levels_fvg5 variant false_break_native {"M": 3, "k": 0.5}; WITH (module side traded as emitted)
- trig_levels_fvg5.py is a shim to triggers_d/lv_fvg5.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['FVG5_BULHI', 'FVG5_BULLO', 'FVG5_BEARHI', 'FVG5_BEARLO']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD family D level trigger: fvg5. Fair value gaps as LEVELS to return to (first touch) at 5 minutes. Differs from structure_fvg: that is the gap-formation event, this is the return trigger."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='fvg5'; OWNER='W-GRIDD'; DATA_NEED='none (3-bar fair-value gaps on 5-minute bars, fresh until touched)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['FVG5_BULHI','FVG5_BULLO','FVG5_BEARHI','FVG5_BEARLO']
signal_fn,state_fn=LB.make(LINES)

def make(line_names, extra=None, leg_lines=None):
    """line_names: list of line store names (raw-price minute arrays, see fd_levels / fd_zones / fd_profile) or callables f(b)->list of arrays."""
    def levels(b):
        out=[]
        for nm in line_names:
            if callable(nm): out+=nm(b)
            elif FC.have(nm): out.append(FC.line_at(b,nm))
        return out
    def _ev(bars,params):
        b=iface.as_arrays(bars)
        var=params['variant']; nat=var.endswith('_native'); base=var.replace('_native','')
        u=FC.unit(b) if nat else np.full(len(b['c']),U0)
        n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool); FIRED=np.full(n,np.nan)
        for L in levels(b):
            lg,sh=FC.level_events(b,L,u,base,params); m=(lg|sh)&np.isnan(FIRED); FIRED[m]=L[m]; LG|=lg; SH|=sh
        b['_fired']=FIRED
        if leg_lines:
            A=FC.line_at(b,leg_lines[0]); Bv=FC.line_at(b,leg_lines[1]); b['_leg']=np.abs(A-Bv)/leg_lines[2]
        return b,LG,SH
    def signal_fn(bars,params):
        b,LG,SH=_ev(bars,params); return FC.events_to_frame(b,LG,SH,fired=b.get('_fired'),leg=b.get('_leg'))
    def state_fn(bars,params):
        b,LG,SH=_ev(bars,params); s=np.zeros(len(LG),np.int8); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); 
        import pandas as pd
        x=pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values; return x.astype(np.int8)
    return signal_fn,state_fn
def decision_s(b):
    """T0 per bar in whole seconds (int64); -1 for bar 0 without t_open."""
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    pc=np.r_[-1,tc[:-1]]
    if 't_open' in b and b['t_open'] is not None:
        to=np.asarray(b['t_open'],dtype=np.int64)//10**9; t0=np.maximum(pc,to)
        t0=np.minimum(t0,tc)       # never later than the bar's own close
    else: t0=pc
    return t0
def line_index(b,maxstale=120):
    """minute-grid index i of the last minute START <= decision time T0 (the line entry at i uses minutes < i only), ok mask."""
    t0=decision_s(b); ts=nq_ts()
    i=np.searchsorted(ts,t0,'right')-1; ok=(i>=0)&(t0>=0)
    i=np.clip(i,0,len(ts)-1); ok&=(t0-ts[i])<=maxstale; return i,ok
def line_at(b,name,maxstale=120):
    """raw-price line value at each bar's decision time (NaN when unavailable)."""
    i,ok=line_index(b,maxstale); a=line(name)
    return np.where(ok,np.asarray(a)[i],np.nan).astype(np.float64)
def unit(b,n=100):
    """bar-native measuring stick: trailing (past-only) median bar range in points, floor 0.5 pt"""
    k=('U',n,len(b['h']),int(b['t_close'][0]),int(b['t_close'][-1]),float(np.sum(b['h'][:64]-b['l'][:64])))
    def f():
        import pandas as pd
        r=pd.Series(b['h']-b['l']); u=r.rolling(n,min_periods=20).median().shift(1).values
        return np.where(np.isfinite(u),np.maximum(u,0.5),np.nan)
    return _load(k,f)
def edge(m):
    m=np.asarray(m,bool).copy(); e=m.copy(); e[1:]&=~m[:-1]; e[0]=False; return e
def shift(x,k,fill=np.nan):
    """x[j-k] aligned to j"""
    y=np.full(len(x),fill,dtype=x.dtype if x.dtype!=bool else bool)
    if k==0: return x.copy()
    y[k:]=x[:-k]; return y
def level_events(b,L,u,variant,p):
    """L = float array (level at each bar's decision time, NaN none). Returns (long_mask,short_mask) of EVENT bars (edge)."""
    o,h,l,c=b['o'],b['h'],b['l'],b['c']; ok=np.isfinite(L)&np.isfinite(u); Ls=np.where(ok,L,0.0)
    pc=shift(c,1,np.nan)
    if variant=='break':
        k=p.get('k',0.0)*u; N=int(p.get('n',1))
        up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
        lu=up.copy(); ld=dn.copy()
        for m in range(1,N):
            lu&=shift(c,m,np.nan)>Ls+k; ld&=shift(c,m,np.nan)<Ls-k
        fu=shift(c,N,np.nan)<=Ls+k; fd=shift(c,N,np.nan)>=Ls-k   # fresh: the bar before the hold sequence was not beyond
        return edge(lu&fu&np.isfinite(shift(c,N,np.nan))),edge(ld&fd&np.isfinite(shift(c,N,np.nan)))
    tol=p.get('tol',0.0)*u
    if variant=='reject':
        body=p.get('conf','close')=='body'
        sh=(pc<Ls)&(h>=Ls-tol)&(c<Ls)&ok; lg=(pc>Ls)&(l<=Ls+tol)&(c>Ls)&ok
        if body: sh&=c<o; lg&=c>o
        return edge(lg),edge(sh)
    M=int(p.get('M',3)); k=p.get('k',0.0)*u
    up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
    if variant=='retest':
        ru=roll_any(edge(up),M); rd=roll_any(edge(dn),M)
        lg=ru&(l<=Ls+tol)&(c>Ls)&(c>=o)&ok; sh=rd&(h>=Ls-tol)&(c<Ls)&(c<=o)&ok
        return edge(lg),edge(sh)
    if variant=='false_break':
        ru=roll_any(up,M); rd=roll_any(dn,M)
        sh=ru&(c<Ls)&ok; lg=rd&(c>Ls)&ok          # failed upside break -> short ; failed downside break -> long
        return edge(lg),edge(sh)
    raise ValueError(variant)
U0=5.0
```
- Event `false_break` (M 3, k 0.5, u = median(h-l) of the previous 100 bars, floor 0.5, NaN first ~20 bars (bar-native)): up_j = close_j > L_j + k*u, dn_j = close_j < L_j - k*u (k*u = 0.5 u here); roll_any(m, M) = True at bar j if m was True at some bar j-M .. j-1; SHORT (failed upside break) = roll_any(up, M) & (close_j < L_j); LONG (failed downside break) = roll_any(dn, M) & (close_j > L_j); then edge() (first bar of a run). The trade is the FADE of the failed break (short after a failed up-break). The cell's side convention (WITH or INV) then applies: INV flips it again.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (4,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 4 (NY PM, 12:00-16:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
- Flat at the session end (NY PM: 16:00 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 1, 4, 6, 13. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema100 | atr14 | atr100 | atr800 | vr100 | vr800 | state_supertrend | FVG5_BULHI | FVG5_BULLO | FVG5_BEARHI | FVG5_BEARLO | fired | LONG | SHORT | module side | trade side | bits (word & mask == mask) L,S
1011001 | 2026-11-13 11:25:32 | 27770.50 | 27791.75 | 27770.50 | 27791.75 | 802 | 10 | 0 | 28114.18 | 27780.32 | 25.602 | 24.940 | 24.902 | 1.027 | 1.028 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L1S0
1011002 | 2026-11-13 11:25:52 | 27787.50 | 27787.50 | 27774.75 | 27774.75 | 335 | 1 | 0 | 28113.96 | 27780.21 | 24.988 | 24.860 | 24.892 | 1.005 | 1.004 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011003 | 2026-11-13 11:29:04 | 27779.00 | 27872.50 | 27779.00 | 27872.50 | 5177 | 353 | 0 | 28111.17 | 27782.04 | 30.185 | 25.589 | 24.983 | 1.180 | 1.208 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L1S0
1011004 | 2026-11-13 11:30:23 | 27868.25 | 27868.25 | 27813.00 | 27813.00 | 2691 | -211 | 0 | 28109.69 | 27782.65 | 32.279 | 25.928 | 25.026 | 1.245 | 1.290 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011005 | 2026-11-13 11:31:00 | 27817.25 | 27847.00 | 27817.25 | 27847.00 | 841 | -41 | 0 | 28109.24 | 27783.93 | 32.402 | 26.009 | 25.037 | 1.246 | 1.294 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011006 | 2026-11-13 11:31:11 | 27842.75 | 27842.75 | 27830.00 | 27830.00 | 253 | 11 | 0 | 28109.11 | 27784.84 | 31.302 | 25.919 | 25.027 | 1.208 | 1.251 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011007 | 2026-11-13 11:31:38 | 27834.25 | 27851.25 | 27834.25 | 27851.25 | 534 | 48 | 0 | 28108.83 | 27786.15 | 30.584 | 25.872 | 25.023 | 1.182 | 1.222 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011008 | 2026-11-13 11:31:48 | 27847.00 | 27847.00 | 27838.50 | 27838.50 | 253 | -9 | 0 | 28108.70 | 27787.19 | 29.310 | 25.741 | 25.007 | 1.139 | 1.172 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011009 | 2026-11-13 11:32:32 | 27842.75 | 27881.00 | 27842.75 | 27881.00 | 1307 | 259 | 0 | 28108.09 | 27789.05 | 30.252 | 25.909 | 25.029 | 1.168 | 1.209 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L1S0
1011010 | 2026-11-13 11:33:48 | 27876.75 | 27876.75 | 27851.25 | 27851.25 | 1590 | -36 | 0 | 28107.32 | 27790.28 | 30.216 | 25.947 | 25.035 | 1.165 | 1.207 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011011 | 2026-11-13 11:34:06 | 27855.50 | 27868.25 | 27855.50 | 27868.25 | 286 | 0 | 0 | 28107.18 | 27791.82 | 29.272 | 25.858 | 25.025 | 1.132 | 1.170 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011012 | 2026-11-13 11:35:00 | 27864.00 | 27864.00 | 27838.50 | 27838.50 | 1197 | -103 | 0 | 28106.58 | 27792.75 | 29.306 | 25.897 | 25.031 | 1.132 | 1.171 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011013 | 2026-11-13 11:35:20 | 27842.75 | 27876.75 | 27842.75 | 27876.75 | 637 | 21 | 0 | 28106.28 | 27794.41 | 29.945 | 26.020 | 25.047 | 1.151 | 1.196 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011014 | 2026-11-13 11:35:30 | 27872.50 | 27872.50 | 27864.00 | 27864.00 | 190 | 22 | 0 | 28106.19 | 27795.79 | 28.717 | 25.887 | 25.032 | 1.109 | 1.147 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011015 | 2026-11-13 11:36:02 | 27868.25 | 27876.75 | 27868.25 | 27876.75 | 726 | 8 | 0 | 28105.87 | 27797.39 | 27.577 | 25.756 | 25.017 | 1.071 | 1.102 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011016 | 2026-11-13 11:36:29 | 27872.50 | 27872.50 | 27834.25 | 27834.25 | 837 | -139 | 0 | 28105.45 | 27798.12 | 28.642 | 25.924 | 25.038 | 1.105 | 1.144 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011017 | 2026-11-13 11:36:50 | 27838.50 | 27855.50 | 27838.50 | 27855.50 | 432 | 28 | 0 | 28105.23 | 27799.26 | 28.114 | 25.877 | 25.034 | 1.086 | 1.123 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011018 | 2026-11-13 11:38:00 | 27851.25 | 27851.25 | 27796.00 | 27796.00 | 1956 | -164 | 0 | 28104.14 | 27799.19 | 30.356 | 26.213 | 25.077 | 1.158 | 1.211 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | FVG5_BULHI | 0 | 1 | -1 | -1 | L0S0
1011019 | 2026-11-13 11:39:00 | 27800.25 | 27817.25 | 27800.25 | 27817.25 | 1060 | 36 | 0 | 28103.55 | 27799.55 | 29.706 | 26.163 | 25.072 | 1.135 | 1.185 | 1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | FVG5_BULHI | 1 | 0 | 1 | 1 | L0S0
1011020 | 2026-11-13 11:40:08 | 27813.00 | 27813.00 | 27779.00 | 27779.00 | 1514 | -190 | 0 | 28102.64 | 27799.15 | 30.316 | 26.284 | 25.089 | 1.153 | 1.208 | -1 | 27813.00 | 27781.75 | 27946.75 | 27889.25 | FVG5_BULHI | 0 | 1 | -1 | -1 | L0S0
1011021 | 2026-11-13 11:40:51 | 27783.25 | 27817.25 | 27783.25 | 27817.25 | 892 | 128 | 0 | 28102.13 | 27799.50 | 30.883 | 26.404 | 25.105 | 1.170 | 1.230 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011022 | 2026-11-13 11:41:20 | 27813.00 | 27813.00 | 27804.50 | 27804.50 | 406 | 34 | 0 | 28101.91 | 27799.60 | 29.588 | 26.267 | 25.090 | 1.126 | 1.179 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011023 | 2026-11-13 11:42:02 | 27808.75 | 27830.00 | 27808.75 | 27830.00 | 800 | 70 | 0 | 28101.48 | 27800.20 | 29.296 | 26.260 | 25.090 | 1.116 | 1.168 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011024 | 2026-11-13 11:43:07 | 27825.75 | 27825.75 | 27800.25 | 27800.25 | 1224 | 46 | 0 | 28100.80 | 27800.21 | 29.328 | 26.295 | 25.096 | 1.115 | 1.169 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011025 | 2026-11-13 11:43:13 | 27804.50 | 27813.00 | 27804.50 | 27813.00 | 141 | -5 | 0 | 28100.72 | 27800.46 | 28.144 | 26.159 | 25.080 | 1.076 | 1.122 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011026 | 2026-11-13 11:44:25 | 27808.75 | 27808.75 | 27774.75 | 27774.75 | 1306 | -54 | 0 | 28099.94 | 27799.95 | 28.866 | 26.280 | 25.097 | 1.098 | 1.150 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S1
1011027 | 2026-11-13 11:45:23 | 27779.00 | 27804.50 | 27779.00 | 27804.50 | 875 | 81 | 0 | 28099.44 | 27800.04 | 28.929 | 26.315 | 25.103 | 1.099 | 1.152 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011028 | 2026-11-13 11:47:06 | 27800.25 | 27800.25 | 27774.75 | 27774.75 | 1494 | 30 | 0 | 28098.55 | 27799.54 | 28.988 | 26.349 | 25.109 | 1.100 | 1.154 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011029 | 2026-11-13 11:47:58 | 27779.00 | 27800.25 | 27779.00 | 27800.25 | 839 | 3 | 0 | 28098.07 | 27799.55 | 28.739 | 26.341 | 25.109 | 1.091 | 1.145 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011030 | 2026-11-13 11:48:39 | 27796.00 | 27796.00 | 27787.50 | 27787.50 | 462 | 40 | 0 | 28097.80 | 27799.31 | 27.596 | 26.205 | 25.094 | 1.053 | 1.100 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011031 | 2026-11-13 11:48:43 | 27791.75 | 27800.25 | 27791.75 | 27800.25 | 106 | -20 | 0 | 28097.74 | 27799.33 | 26.536 | 26.070 | 25.078 | 1.018 | 1.058 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011032 | 2026-11-13 11:49:19 | 27796.00 | 27796.00 | 27787.50 | 27787.50 | 368 | 2 | 0 | 28097.53 | 27799.10 | 25.551 | 25.937 | 25.063 | 0.985 | 1.019 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011033 | 2026-11-13 11:50:07 | 27791.75 | 27813.00 | 27791.75 | 27813.00 | 749 | 65 | 0 | 28097.12 | 27799.37 | 25.548 | 25.933 | 25.063 | 0.985 | 1.019 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011034 | 2026-11-13 11:50:32 | 27808.75 | 27808.75 | 27796.00 | 27796.00 | 372 | -32 | 0 | 28096.91 | 27799.31 | 24.937 | 25.843 | 25.053 | 0.965 | 0.995 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011035 | 2026-11-13 11:50:39 | 27800.25 | 27813.00 | 27800.25 | 27813.00 | 157 | 5 | 0 | 28096.82 | 27799.58 | 24.370 | 25.755 | 25.043 | 0.946 | 0.973 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011036 | 2026-11-13 11:51:31 | 27808.75 | 27808.75 | 27774.75 | 27774.75 | 993 | -103 | 0 | 28096.25 | 27799.09 | 25.362 | 25.880 | 25.060 | 0.980 | 1.012 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011037 | 2026-11-13 11:51:38 | 27779.00 | 27787.50 | 27779.00 | 27787.50 | 161 | -17 | 0 | 28096.15 | 27798.86 | 24.461 | 25.749 | 25.044 | 0.950 | 0.977 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011038 | 2026-11-13 11:52:50 | 27783.25 | 27783.25 | 27774.75 | 27774.75 | 869 | 1 | 0 | 28095.64 | 27798.38 | 23.624 | 25.619 | 25.029 | 0.922 | 0.944 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011039 | 2026-11-13 11:53:00 | 27779.00 | 27791.75 | 27779.00 | 27791.75 | 269 | -65 | 0 | 28095.48 | 27798.25 | 23.151 | 25.532 | 25.019 | 0.907 | 0.925 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011040 | 2026-11-13 11:53:07 | 27787.50 | 27787.50 | 27774.75 | 27774.75 | 83 | 15 | 0 | 28095.43 | 27797.78 | 22.712 | 25.447 | 25.009 | 0.893 | 0.908 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011041 | 2026-11-13 11:53:31 | 27779.00 | 27821.50 | 27779.00 | 27821.50 | 737 | 31 | 0 | 28095.04 | 27798.25 | 24.429 | 25.660 | 25.036 | 0.952 | 0.976 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011042 | 2026-11-13 11:53:44 | 27817.25 | 27817.25 | 27808.75 | 27808.75 | 323 | -13 | 0 | 28094.86 | 27798.46 | 23.595 | 25.531 | 25.021 | 0.924 | 0.943 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011043 | 2026-11-13 11:55:01 | 27813.00 | 27838.50 | 27813.00 | 27838.50 | 1509 | 185 | 0 | 28094.12 | 27799.25 | 24.034 | 25.573 | 25.027 | 0.940 | 0.960 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011044 | 2026-11-13 11:55:27 | 27834.25 | 27834.25 | 27800.25 | 27800.25 | 855 | -47 | 0 | 28093.67 | 27799.27 | 25.050 | 25.700 | 25.043 | 0.975 | 1.000 | -1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011045 | 2026-11-13 11:57:21 | 27804.50 | 27847.00 | 27804.50 | 27847.00 | 2058 | 72 | 0 | 28092.68 | 27800.22 | 26.600 | 25.910 | 25.070 | 1.027 | 1.061 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L1S0
1011046 | 2026-11-13 11:57:41 | 27842.75 | 27842.75 | 27825.75 | 27825.75 | 531 | -51 | 0 | 28092.42 | 27800.72 | 26.218 | 25.864 | 25.065 | 1.014 | 1.046 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011047 | 2026-11-13 11:57:49 | 27830.00 | 27838.50 | 27830.00 | 27838.50 | 165 | -49 | 0 | 28092.35 | 27801.47 | 25.256 | 25.733 | 25.050 | 0.981 | 1.008 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011048 | 2026-11-13 11:57:56 | 27834.25 | 27834.25 | 27825.75 | 27825.75 | 177 | 97 | 0 | 28092.26 | 27801.95 | 24.362 | 25.603 | 25.035 | 0.952 | 0.973 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011049 | 2026-11-13 11:58:38 | 27830.00 | 27847.00 | 27830.00 | 27847.00 | 560 | -24 | 0 | 28092.00 | 27802.84 | 24.140 | 25.559 | 25.030 | 0.944 | 0.964 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011050 | 2026-11-13 11:59:44 | 27842.75 | 27842.75 | 27821.50 | 27821.50 | 842 | -28 | 0 | 28091.59 | 27803.21 | 24.237 | 25.559 | 25.031 | 0.948 | 0.968 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011051 | 2026-11-13 12:00:37 | 27827.75 | 27827.75 | 27798.00 | 27798.00 | 1423 | -89 | 0 | 28090.85 | 27803.11 | 24.631 | 25.601 | 25.036 | 0.962 | 0.984 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011052 | 2026-11-13 12:00:53 | 27802.25 | 27823.50 | 27802.25 | 27823.50 | 520 | 32 | 0 | 28090.59 | 27803.51 | 24.693 | 25.600 | 25.037 | 0.965 | 0.986 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011053 | 2026-11-13 12:01:29 | 27819.25 | 27819.25 | 27806.50 | 27806.50 | 714 | 56 | 0 | 28090.22 | 27803.57 | 24.144 | 25.514 | 25.027 | 0.946 | 0.965 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011054 | 2026-11-13 12:02:28 | 27810.75 | 27840.50 | 27810.75 | 27840.50 | 1101 | 151 | 0 | 28089.70 | 27804.30 | 24.848 | 25.598 | 25.038 | 0.971 | 0.992 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011055 | 2026-11-13 12:02:42 | 27836.25 | 27836.25 | 27819.25 | 27819.25 | 281 | 23 | 0 | 28089.57 | 27804.60 | 24.591 | 25.555 | 25.033 | 0.962 | 0.982 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011056 | 2026-11-13 12:03:01 | 27823.50 | 27840.50 | 27823.50 | 27840.50 | 345 | 7 | 0 | 28089.41 | 27805.31 | 24.352 | 25.512 | 25.029 | 0.955 | 0.973 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011057 | 2026-11-13 12:03:12 | 27836.25 | 27836.25 | 27827.75 | 27827.75 | 179 | 73 | 0 | 28089.32 | 27805.76 | 23.523 | 25.384 | 25.013 | 0.927 | 0.940 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011058 | 2026-11-13 12:03:30 | 27832.00 | 27840.50 | 27832.00 | 27840.50 | 190 | 8 | 0 | 28089.23 | 27806.44 | 22.754 | 25.258 | 24.998 | 0.901 | 0.910 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011059 | 2026-11-13 12:04:33 | 27836.25 | 27836.25 | 27810.75 | 27810.75 | 919 | -33 | 0 | 28088.78 | 27806.53 | 23.253 | 25.303 | 25.004 | 0.919 | 0.930 | 1 | . | . | 27946.75 | 27889.25 | . | 0 | 0 | 0 | 0 | L0S0
1011060 | 2026-11-13 12:06:26 | 27815.00 | 27917.00 | 27815.00 | 27917.00 | 4009 | 645 | 0 | 28087.29 | 27808.72 | 29.182 | 26.112 | 25.106 | 1.118 | 1.162 | 1 | . | . | 27946.75 | 27889.25 | FVG5_BEARLO | 1 | 0 | 1 | 1 | L1S0
```

