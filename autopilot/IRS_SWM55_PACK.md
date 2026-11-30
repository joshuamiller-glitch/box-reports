# IRS_SWM55_PACK (agent IRS_, relay order 0053Z): code-ready definition of the structure stop swm5_5_05 for NY09 6/150 (research only)
**Label: CAUSAL (events +1 s, set IRZ_N9_6_150), EXACT ENGINE, 2 lots, alone, IN-SAMPLE (EARLIER 2023-04..2025-09 / LATER 2025-10..2026-10). Set TL3_DX_NY_IRSVIRZN96150_swm5_5_05_A (events ev/IRSV_IRZ_N9_6_150_swing_m5_5_0.5.parquet). VERDICT: passes both halves on NY09 6/150 and 4/150 and sits on a plateau (every 5-minute swing cell with buffer >= 0.5 passes on both books; 1-minute swings fail on 6/150). Worth coding for NY09; the cost is a wide, variable stop (median 139 pt, 44% of trades above 150 pt, cap 600).**
## 1. Definition (what the engine ran)
- Bars: NQ continuous series from the 1-second tape; 5-minute bars on the fixed UTC epoch grid (bar index = floor(epoch_s / 300), bar = [start, start + 300 s)); same grid as ET-aligned 5-minute bars (09:30, 09:35, ...). Continuous 24 h, bars without any 1-second record do not exist, no session reset. H / L = max high / min low of the 1-second records of the bin, C = last close, TR_i = max(H-L, |H - C_prev|, |L - C_prev|).
- Swing LOW at bar i: L_i <= min(L over bars i-5 .. i+5) (ties count; N = 5 bars on EACH side, 11 bars incl. i). Swing HIGH at bar i: H_i >= max(H over bars i-5 .. i+5). The swing is CONFIRMED when bar i+5 has closed (its end <= the signal timestamp).
- At the signal: j = last bar whose END (start + 300 s) <= ts, where ts is the causal event time (signal bar close second + 1 s); bars still forming are never used. The usable swing bars are i <= j - 5. A LONG uses the most recent confirmed swing LOW (its bar LOW), a SHORT the most recent confirmed swing HIGH (its bar HIGH). The level must be at least 15 pt beyond P (P = last 1-second close at or before ts - 1 s; long: level <= P - 15; short: level >= P + 15), otherwise the PREVIOUS confirmed swing is taken, and so on back at most 1,000 bars (about 83 hours). If none is found (1.2% of events) the fixed 150 stop is used.
- ATR in the buffer: Wilder RMA(14) of TR of the SAME 5-minute bars (seed = mean of the first 14 TR of the series, recursion over every bar, value after bar j, the last closed bar). 
- Stop distance (pt) = |P - level| + 0.5 x ATR5(j), clipped to [15, 600], rounded to the nearest 0.25. It REPLACES the fixed 150 stop completely (wider or narrower), is set as the resting stop at fill -/+ distance, FIXED for the trade (no trail, nothing re-evaluated); the 6 pt target, the 2 lots and the 12:00 ET bell exit are unchanged.
- Scale note: the tape is back-adjusted for contract rolls, so the printed P / swing levels are on the adjusted scale; only DISTANCES and the resulting stop price (entry -/+ distance) are meaningful. In live use take the swing from the live contract's own 5-minute bars.
## 2. Stop distribution (675 NY09 events): median 139.25 pt, p5 38.9, p25 87.8, p75 209.0, p95 388.5, min 22.5, max 600 (2.7% at the cap); share above 150 pt 43.6%, above 200 pt 26.7%; ATR5 median 27.2. Median stop by year: 2023 97 (max 326), 2024 128 (max 600), 2025 150 (max 600), 2026 208 (max 600): the stop widens with volatility.
## 3. Results vs the fixed 150 stop (same causal events, 6 pt target)
| window | fixed 150 net / worst week / weekly DD | swm5_5_05 net / worst week / weekly DD |
|---|---|---|
| EARLIER | +36,617 / -6,272 / -9,844 | +45,487 / -4,277 / -7,296 |
| LATER | +25,589 / -5,685 / -9,306 | +28,980 / -2,964 / -4,625 |
| ALL | +62,206 / -6,272 / -9,844 | +74,467 / -4,277 / -7,296 |
Full stops per 100: EARLIER 2.4 vs fixed 1.1, LATER 1.1 vs 1.1. Largest loss EARLIER -5,857, LATER -4,042 (fixed -5,997 / -6,002).
Regime table (all months, per entry year; trades / net / full stops at a loss / worst trade): fixed 150: 2023 146 / +8,690 / 1 / -5,912; 2024 185 / +16,078 / 3 / -5,997; 2025 162 / +5,898 / 3 / -6,002; 2026 140 / +31,540 / 0 / -1,532. swm5_5_05: 2023 146 / **+14,545** / 3 / -3,092; 2024 187 / +17,129 / 6 / -5,857; 2025 164 / +11,253 / 4 / -5,232; 2026 140 / +31,540 / 0 / -1,532. Unlike the ATR stop, the swing stop does NOT cost anything in the quiet 2023 year (it gains 5.9k there); 2026 is identical (the stop is far). On 4/150 (IRX_Z10): fixed 2023 +2,138, 2024 +9,232, 2025 +3,163, 2026 +20,420; swing 2023 +8,018, 2024 +10,362, 2025 +7,688, 2026 +20,420.
## 4. Plateau grid (swing bars x N x buffer; 1 = pass the 90%-net + improvement test on that half; fixed 6/150: E +36,617 WW -6,272, L +25,589 WW -5,685; fixed 4/150: E +15,086 WW -6,452, L +19,867 WW -5,765)
| book | bars | N | buffer 0.25 (E net/WW; L net/WW) | buffer 0.5 | buffer 0.75 |
|---|---|---|---|---|---|
| 6/150 | 5-min | 3 | 41.3k/-6.9k; 26.2k/-4.5k (E fail, L pass) | **47.5k/-4.5k; 25.4k/-4.8k (both)** | 45.0k/-4.7k; 29.2k/-2.6k (both) |
| 6/150 | 5-min | 5 | 40.0k/-6.9k; 28.1k/-2.7k (E fail) | **45.5k/-4.3k; 29.0k/-3.0k (both, pick)** | 43.8k/-4.5k; 28.5k/-3.3k (both) |
| 6/150 | 5-min | 8 | 35.1k/-6.9k; 28.1k/-2.7k (E fail) | 39.7k/-4.5k; 29.0k/-3.0k (both) | 40.7k/-4.9k; 28.5k/-3.3k (both) |
| 6/150 | 1-min | 3 / 5 / 8 | all E fail except N5 / 0.75 (36.4k/-6.1k) | fail | N5 0.75 passes E, fails L (L net 19.6k = 76%) |
| 4/150 | 5-min | 3 | 20.3k/-7.0k; 23.1k/-2.5k (E fail) | **26.1k/-4.7k; 22.9k/-2.8k (both)** | 23.5k/-4.9k; 22.8k/-2.8k (both) |
| 4/150 | 5-min | 5 | 15.6k/-7.0k; 21.5k/-2.9k (E fail) | **24.1k/-4.6k; 22.4k/-3.2k (both)** | 22.4k/-4.8k; 22.1k/-3.5k (both) |
| 4/150 | 5-min | 8 | 11.4k/-7.0k; 21.5k/-2.9k (E fail) | 19.2k/-4.6k; 22.4k/-3.2k (both) | 18.7k/-5.1k; 22.1k/-3.5k (both) |
| 4/150 | 1-min | 3 / 5 / 8 | all fail EARLIER (net 5-12k, below 90% of fixed 15.1k) | all fail EARLIER | only N5 / 0.75 passes both (15.6k/-5.3k; 21.0k/-4.7k) |
Reading: with 5-minute bars and buffer >= 0.5 ATR all 12 cells (N 3/5/8 x buffer 0.5/0.75 x 2 books) pass both halves; buffer 0.25 is too tight (EARLIER worst week -6.9k) and 1-minute swings fail on 6/150. N and buffer 0.5 vs 0.75 change little: robust. Pick used by the relay: N = 5, buffer 0.5.
## 5. Five example trades (long = swing LOW, short = swing HIGH; stop price = entry -/+ stop distance; swing level on the roll-adjusted tape scale)
| signal UTC (ts) | side | last closed 5-min bar start | swing bar start | swing level (adj.) | ATR5 | stop pts | entry | stop price | swing stop exit / net | fixed 150 exit / net |
|---|---|---|---|---|---|---|---|---|---|---|
| 2024-10-04 14:17:30 | long | 14:10 | 12:05 | 18334.25 | 40.48 | 89.50 | 20119.500 | 20030.000 | Stop / -3,502 | Target / +238 |
| 2024-04-24 13:56:50 | short | 13:50 | 12:30 | 16552.25 | 20.78 | 51.00 | 17712.875 | 17763.875 | Stop / -2,037 | Target / +233 |
| 2024-07-11 15:10:14 | long | 15:05 | 2024-07-09 17:25 | 19135.50 | 38.44 | 50.50 | 20647.125 | 20596.625 | Stop / -2,012 | Stop / -5,997 |
| 2023-08-04 13:37:32 | long | 13:30 | 12:35 | 14853.25 | 24.84 | 191.75 | 15581.750 | 15390.000 | UWTime / -462 | Stop / -5,912 |
| 2024-08-05 14:54:38 | long | 14:45 | 13:30 | 16029.00 | 115.32 | 600.00 (cap) | 18068.000 | 17468.000 | Target / +238 | Stop / -5,942 |
## 6. 200-bar vector
autopilot/IRS_SWM55_BARS200.csv: 200 consecutive 5-minute bars (bar_start_utc, o, h, l, c, tr, atr14, swing_low_here, swing_high_here = this bar is a swing low / high (known only N = 5 bars later), last_confirmed_swing_low / high = the level the rule would use at the close of that bar) ending at the last closed bar (start 2026-09-21 13:35 UTC) before the signal 2026-09-21 13:43:22 UTC (long): P 26594.0, last confirmed swing low 26490.0, ATR5 22.77 -> stop = 104.0 + 0.5 x 22.77 = 115.5 pt. ATR and TR are the continuous recursive values (seed ATR at the first vector row with the printed value to check a build).
## 7. AS07 15/150 swm1_8_025 (1-minute bars, N = 8, buffer 0.25 ATR1): my judgement = NOT worth coding tonight
Same definition with 1-minute bars (grid floor(epoch/60)), N = 8, buffer 0.25 x ATR(14) of 1-minute bars, floor 15, cap 600; stop median 43 pt (p5 17.6, p25 25.5, p75 82.8, p95 164), 5.7% above 150, 3.4% fall back to the fixed 150. Fixed 150 vs swm1_8_025 (causal Z19): LATER +31.1k / worst week -5,310 / DD -7,199 / FS 2.6 per 100 vs +33.5k / -3,392 / -4,993 / 17.6 per 100; EARLIER +19.7k / worst week -6,467 vs +21.7k / -5,697. The worst week and DD improve, but stops per 100 trades go from 2.6 to 17.6 (every sixth trade ends at a resting stop 20-80 pt away from a 15 pt target, 37 stops in 2026 alone vs 5): in the quiet years it loses (2023: -692 vs +1,295), and a 20-30 pt resting stop makes the result depend on the live stop-fill model (slippage per stop is the engine's; four of the five example trades are stops of 22-112 pt). Plateau: 27 of 29 qualifying structure rules pass, only for 1-minute swings N 5-8 (all 5-minute cells fail LATER). If the relay still wants it: 1-minute swing, N = 8, buffer 0.75 is the best of the plateau (ALL +66.3k vs +50.8k, weekly DD -7.9k vs -9.3k, 15 stops per 100). Vector: autopilot/IRS_SWM18_AS07_BARS200.csv (1-minute bars, 200 bars ending 2026-09-17 05:40 UTC; signal 05:41:52 long, last swing low 25609.75, ATR1 6.52, stop 54.5 pt).

## 8. CAP on the structure distance (relay 0105Z): stop = min(structure distance, cap); causal / exact engine / 2 lots / in-sample; sets TL3_DX_NY_IRSV<book>_swm5_5_05c<cap>_A
Worst-case loss per trade = cap x $20 x 2 lots (plus slippage and the $2.36 fee): cap 150 = $6,000, 200 = $8,000, 250 = $10,000, 300 = $12,000, uncapped (600) = $24,000, fixed 150 = $6,000. Cap binds on: 43.6% of trades at 150, 26.7% at 200, 16.1% at 250, 12.4% at 300.
NY09 6/150 (net / worst week / weekly DD / full stops per 100 / largest loss):
| rule | EARLIER | LATER | ALL net / DD |
|---|---|---|---|
| fixed 150 | +36,617 / -6,272 / -9,844 / 1.1 / -5,997 | +25,589 / -5,685 / -9,306 / 1.1 / -6,002 | +62,206 / -9,844 |
| structure, no cap | +45,487 / -4,277 / -7,296 / 2.4 / -5,857 | +28,980 / -2,964 / -4,625 / 1.1 / -4,042 | +74,467 / -7,296 |
| cap 150 | +33,857 / -5,705 / -9,439 / 2.8 / -5,942 | +27,020 / -4,567 / -6,585 / 1.7 / -6,002 | +60,877 / -9,439 |
| cap 200 | +45,487 / -4,277 / -7,296 / 2.4 / -5,857 | +25,025 / -6,562 / -8,580 / 1.7 / -7,997 | +70,512 / -8,110 |
| cap 250 | +45,487 / -4,277 / -7,296 / 2.4 / -5,857 | +23,050 / -8,537 / -10,555 / 1.7 / -9,972 | +68,537 / -10,085 |
| cap 300 | +45,487 / -4,277 / -7,296 / 2.4 / -5,857 | +28,980 / -2,964 / -4,625 / 1.1 / -4,042 | +74,467 / -7,296 (identical to no cap) |
NY09 4/150: fixed 150 E +15,086 / WW -6,452 / DD -9,152; L +19,867 / -5,765 / -5,765; no cap E +24,061 / -4,597 / -6,461, L +22,427 / -3,204 / -3,204 (ALL +46,488, DD -6,461); caps 200, 250 and 300 give exactly the same as no cap; cap 150: E +12,511 / -5,785 / -8,722 (loses the EARLIER benefit), L identical to no cap, ALL +34,938 (= fixed).
READING: the cap only matters in one place in this sample: 6/150 LATER, where the 200 and 250 caps get hit by a trade that the wide stop survived (LATER worst week -6.6k / -8.5k, WORSE than the fixed -5.7k, and the largest loss -8.0k / -10.0k). Cap 150 throws away most of the benefit (ALL +60.9k, about the fixed result, EARLIER worst week -5.7k). **Cap 300 keeps 100% of the benefit on both books (results identical to the uncapped rule: 12.4% of trades are capped, but in this sample no capped trade would have made a difference) and bounds the worst case at $12,000 per trade (half the uncapped $24,000, twice the fixed $6,000).** If the tail must stay at or below $8,000, cap 200 is exact on 4/150 and keeps +70.5k ALL / DD -8.1k on 6/150 (above the fixed +62.2k / -9.8k) but gives up the LATER worst-week gain on 6/150 (-6.6k vs fixed -5.7k): the benefit is then net and drawdown, not the late worst week. Recommended for coding: cap 300 (cap 200 as the conservative variant). All in-sample, one history, 42 months.

## 9. VECTORS INLINE (the mirror carries only .md)
### 9a. 200 five-minute bars (ET clock, last bar closes before the signal 2026-09-21 13:43:22 UTC = 09:43:22 ET long; P 26594.0, last confirmed swing low 26490.0, ATR5 22.77 -> stop 115.5 pt, cap 300 not binding)
```
bar_start_ET(MM-DD HH:MM) H L C TR ATR5 swingLow swingHigh lastConfSwingLow lastConfSwingHigh   [swingLow/High = this bar is a swing (known N=5 bars later); last confirmed = level the rule uses at the close of this bar; O omitted, price scale = roll-adjusted tape]
09-18 16:00 26220.50 26180.00 26214.75 40.50 21.715 0 0 26090.50 26120.00
09-18 16:05 26218.75 26207.00 26212.50 11.75 21.003 0 0 26090.50 26120.00
09-18 16:10 26261.00 26212.25 26237.75 48.75 22.985 0 1 26090.50 26120.00
09-18 16:15 26243.00 26232.75 26233.75 10.25 22.075 0 0 26090.50 26120.00
09-18 16:20 26240.75 26228.00 26232.50 12.75 21.409 0 0 26090.50 26120.00
09-18 16:25 26238.00 26231.75 26235.00 6.25 20.326 0 0 26090.50 26120.00
09-18 16:30 26241.75 26230.75 26234.00 11.00 19.660 0 0 26090.50 26120.00
09-18 16:35 26235.50 26224.25 26234.00 11.25 19.059 0 0 26090.50 26261.00
09-18 16:40 26243.50 26234.25 26242.50 9.50 18.377 0 0 26090.50 26261.00
09-18 16:45 26254.25 26241.25 26245.50 13.00 17.992 0 0 26090.50 26261.00
09-18 16:50 26249.50 26226.00 26227.00 23.50 18.386 0 0 26090.50 26261.00
09-18 16:55 26229.75 26217.75 26222.75 12.00 17.930 0 0 26090.50 26261.00
09-20 18:00 26212.25 26171.75 26192.75 51.00 20.292 1 0 26090.50 26261.00
09-20 18:05 26216.50 26193.25 26214.00 23.75 20.539 0 0 26090.50 26261.00
09-20 18:10 26272.25 26212.75 26264.25 59.50 23.322 0 0 26090.50 26261.00
09-20 18:15 26275.50 26247.00 26255.75 28.50 23.692 0 0 26090.50 26261.00
09-20 18:20 26264.75 26247.25 26249.50 17.50 23.250 0 0 26090.50 26261.00
09-20 18:25 26261.25 26248.50 26258.00 12.75 22.500 0 0 26171.75 26261.00
09-20 18:30 26270.50 26254.75 26268.00 15.75 22.017 0 0 26171.75 26261.00
09-20 18:35 26294.50 26268.00 26275.00 26.50 22.338 0 0 26171.75 26261.00
09-20 18:40 26291.00 26273.50 26275.25 17.50 21.992 0 0 26171.75 26261.00
09-20 18:45 26283.50 26263.75 26274.00 19.75 21.832 0 0 26171.75 26261.00
09-20 18:50 26277.00 26269.25 26274.25 7.75 20.826 0 0 26171.75 26261.00
09-20 18:55 26301.75 26274.75 26293.00 27.50 21.303 0 1 26171.75 26261.00
09-20 19:00 26297.00 26281.50 26284.25 15.50 20.888 0 0 26171.75 26261.00
09-20 19:05 26290.75 26282.50 26287.50 8.25 19.985 0 0 26171.75 26261.00
09-20 19:10 26291.00 26282.75 26287.50 8.25 19.147 0 0 26171.75 26261.00
09-20 19:15 26288.75 26281.50 26285.25 7.25 18.297 0 0 26171.75 26261.00
09-20 19:20 26286.25 26279.00 26286.00 7.25 17.508 0 0 26171.75 26301.75
09-20 19:25 26298.75 26284.75 26294.75 14.00 17.258 0 0 26171.75 26301.75
09-20 19:30 26299.50 26291.00 26294.75 8.50 16.632 0 0 26171.75 26301.75
09-20 19:35 26305.75 26293.75 26300.75 12.00 16.301 0 0 26171.75 26301.75
09-20 19:40 26308.00 26296.75 26303.75 11.25 15.941 0 0 26171.75 26301.75
09-20 19:45 26307.50 26294.50 26298.50 13.00 15.730 0 0 26171.75 26301.75
09-20 19:50 26298.50 26289.25 26292.50 9.25 15.268 0 0 26171.75 26301.75
09-20 19:55 26304.50 26291.50 26297.25 13.00 15.106 0 0 26171.75 26301.75
09-20 20:00 26322.75 26293.75 26316.25 29.00 16.098 0 0 26171.75 26301.75
09-20 20:05 26333.00 26308.00 26315.25 25.00 16.734 0 0 26171.75 26301.75
09-20 20:10 26315.50 26303.25 26311.00 12.25 16.414 0 0 26171.75 26301.75
09-20 20:15 26313.50 26285.75 26291.75 27.75 17.223 1 0 26171.75 26301.75
09-20 20:20 26337.00 26289.25 26333.75 47.75 19.404 0 0 26171.75 26301.75
09-20 20:25 26347.00 26328.75 26334.75 18.25 19.321 0 0 26171.75 26301.75
09-20 20:30 26358.25 26334.75 26354.75 23.50 19.620 0 0 26171.75 26301.75
09-20 20:35 26359.50 26350.25 26358.00 9.25 18.879 0 0 26171.75 26301.75
09-20 20:40 26358.25 26338.75 26342.50 19.50 18.924 0 0 26285.75 26301.75
09-20 20:45 26350.00 26338.50 26345.50 11.50 18.393 0 0 26285.75 26301.75
09-20 20:50 26355.00 26344.75 26346.50 10.25 17.812 0 0 26285.75 26301.75
09-20 20:55 26365.00 26344.00 26363.25 21.00 18.039 0 0 26285.75 26301.75
09-20 21:00 26374.25 26356.25 26372.50 18.00 18.037 0 0 26285.75 26301.75
09-20 21:05 26391.50 26369.75 26384.75 21.75 18.302 0 0 26285.75 26301.75
09-20 21:10 26398.25 26373.00 26383.00 25.25 18.798 0 1 26285.75 26301.75
09-20 21:15 26386.25 26374.50 26378.75 11.75 18.295 0 0 26285.75 26301.75
09-20 21:20 26383.25 26372.25 26379.00 11.00 17.774 0 0 26285.75 26301.75
09-20 21:25 26395.75 26378.50 26378.75 17.25 17.736 0 0 26285.75 26301.75
09-20 21:30 26388.50 26375.50 26386.50 13.00 17.398 0 0 26285.75 26301.75
09-20 21:35 26387.25 26376.00 26381.00 11.25 16.959 0 0 26285.75 26398.25
09-20 21:40 26387.75 26376.50 26381.50 11.25 16.551 0 0 26285.75 26398.25
09-20 21:45 26381.75 26356.25 26360.00 25.50 17.190 0 0 26285.75 26398.25
09-20 21:50 26367.00 26351.25 26360.50 15.75 17.087 0 0 26285.75 26398.25
09-20 21:55 26362.00 26337.25 26338.75 24.75 17.635 0 0 26285.75 26398.25
09-20 22:00 26352.50 26331.25 26346.75 21.25 17.893 1 0 26285.75 26398.25
09-20 22:05 26350.25 26338.25 26349.00 12.00 17.472 0 0 26285.75 26398.25
09-20 22:10 26352.50 26342.75 26347.50 9.75 16.920 0 0 26285.75 26398.25
09-20 22:15 26350.25 26339.75 26345.00 10.50 16.462 0 0 26285.75 26398.25
09-20 22:20 26350.25 26341.00 26348.25 9.25 15.947 0 0 26285.75 26398.25
09-20 22:25 26357.25 26347.50 26356.50 9.75 15.504 0 0 26331.25 26398.25
09-20 22:30 26355.75 26335.75 26341.00 20.75 15.879 1 0 26331.25 26398.25
09-20 22:35 26349.50 26340.75 26346.50 8.75 15.370 0 0 26331.25 26398.25
09-20 22:40 26355.75 26341.25 26350.50 14.50 15.307 0 0 26331.25 26398.25
09-20 22:45 26372.75 26347.50 26368.50 25.25 16.018 0 1 26331.25 26398.25
09-20 22:50 26370.25 26347.00 26353.25 23.25 16.534 0 0 26331.25 26398.25
09-20 22:55 26354.25 26343.75 26347.75 10.50 16.103 0 0 26335.75 26398.25
09-20 23:00 26368.50 26346.25 26366.75 22.25 16.542 0 0 26335.75 26398.25
09-20 23:05 26368.00 26360.00 26362.00 8.00 15.932 0 0 26335.75 26398.25
09-20 23:10 26367.25 26357.00 26361.25 10.25 15.526 0 0 26335.75 26372.75
09-20 23:15 26372.50 26359.75 26369.50 12.75 15.328 0 1 26335.75 26372.75
09-20 23:20 26372.25 26365.50 26366.75 6.75 14.715 0 0 26335.75 26372.75
09-20 23:25 26371.50 26360.00 26361.50 11.50 14.486 0 0 26335.75 26372.75
09-20 23:30 26362.50 26350.00 26359.00 12.50 14.344 1 0 26335.75 26372.75
09-20 23:35 26363.00 26351.50 26360.25 11.50 14.141 0 0 26335.75 26372.75
09-20 23:40 26362.75 26356.00 26361.75 6.75 13.613 0 0 26335.75 26372.50
09-20 23:45 26374.75 26361.75 26363.00 13.00 13.569 0 1 26335.75 26372.50
09-20 23:50 26368.25 26358.25 26365.00 10.00 13.314 0 0 26335.75 26372.50
09-20 23:55 26364.75 26353.75 26354.75 11.25 13.167 0 0 26350.00 26372.50
09-21 00:00 26363.50 26351.00 26352.50 12.50 13.119 0 0 26350.00 26372.50
09-21 00:05 26355.25 26338.75 26348.75 16.50 13.361 1 0 26350.00 26372.50
09-21 00:10 26352.25 26340.25 26349.75 12.00 13.263 0 0 26350.00 26374.75
09-21 00:15 26367.50 26349.75 26365.75 17.75 13.584 0 0 26350.00 26374.75
09-21 00:20 26368.50 26355.75 26361.75 12.75 13.524 0 1 26350.00 26374.75
09-21 00:25 26365.25 26360.50 26361.75 4.75 12.898 0 0 26350.00 26374.75
09-21 00:30 26362.25 26349.25 26354.25 13.00 12.905 0 0 26338.75 26374.75
09-21 00:35 26354.75 26348.25 26353.25 6.50 12.447 0 0 26338.75 26374.75
09-21 00:40 26360.25 26352.50 26356.25 7.75 12.112 0 0 26338.75 26374.75
09-21 00:45 26365.75 26355.25 26361.50 10.50 11.997 0 0 26338.75 26368.50
09-21 00:50 26364.25 26358.75 26359.25 5.50 11.533 0 0 26338.75 26368.50
09-21 00:55 26364.00 26356.75 26357.75 7.25 11.227 0 0 26338.75 26368.50
09-21 01:00 26358.50 26351.50 26351.75 7.00 10.925 0 0 26338.75 26368.50
09-21 01:05 26353.75 26347.75 26351.25 6.00 10.573 0 0 26338.75 26368.50
09-21 01:10 26353.75 26348.00 26349.50 5.75 10.229 0 0 26338.75 26368.50
09-21 01:15 26350.75 26343.00 26347.00 7.75 10.052 1 0 26338.75 26368.50
09-21 01:20 26357.00 26347.00 26355.75 10.00 10.048 0 0 26338.75 26368.50
09-21 01:25 26356.00 26346.50 26349.50 9.50 10.009 0 0 26338.75 26368.50
09-21 01:30 26362.25 26345.25 26357.00 17.00 10.508 0 0 26338.75 26368.50
09-21 01:35 26370.75 26351.25 26363.25 19.50 11.150 0 0 26338.75 26368.50
09-21 01:40 26379.50 26363.25 26366.25 16.25 11.515 0 0 26343.00 26368.50
09-21 01:45 26370.25 26351.75 26352.75 18.50 12.014 0 0 26343.00 26368.50
09-21 01:50 26365.00 26350.25 26359.00 14.75 12.209 0 0 26343.00 26368.50
09-21 01:55 26360.75 26355.00 26358.50 5.75 11.748 0 0 26343.00 26368.50
09-21 02:00 26376.25 26358.25 26375.75 18.00 12.194 0 0 26343.00 26368.50
09-21 02:05 26382.75 26371.50 26381.75 11.25 12.127 0 0 26343.00 26368.50
09-21 02:10 26389.25 26373.75 26381.00 15.50 12.368 0 0 26343.00 26368.50
09-21 02:15 26392.75 26376.00 26384.00 16.75 12.681 0 1 26343.00 26368.50
09-21 02:20 26386.25 26376.50 26379.25 9.75 12.471 0 0 26343.00 26368.50
09-21 02:25 26383.25 26370.50 26375.75 12.75 12.491 0 0 26343.00 26368.50
09-21 02:30 26388.00 26374.25 26388.00 13.75 12.581 0 0 26343.00 26368.50
09-21 02:35 26391.25 26382.75 26389.75 8.50 12.290 0 0 26343.00 26368.50
09-21 02:40 26391.50 26384.75 26388.75 6.75 11.894 0 0 26343.00 26392.75
09-21 02:45 26404.25 26388.50 26402.75 15.75 12.169 0 0 26343.00 26392.75
09-21 02:50 26403.75 26385.00 26392.50 18.75 12.639 0 0 26343.00 26392.75
09-21 02:55 26412.25 26392.00 26409.25 20.25 13.183 0 0 26343.00 26392.75
09-21 03:00 26429.75 26399.50 26427.75 30.25 14.402 0 1 26343.00 26392.75
09-21 03:05 26429.25 26416.00 26423.50 13.25 14.320 0 0 26343.00 26392.75
09-21 03:10 26424.50 26403.00 26420.75 21.50 14.833 0 0 26343.00 26392.75
09-21 03:15 26423.50 26413.75 26418.00 9.75 14.470 0 0 26343.00 26392.75
09-21 03:20 26419.75 26398.00 26403.25 21.75 14.990 0 0 26343.00 26392.75
09-21 03:25 26418.50 26393.75 26415.75 24.75 15.687 1 0 26343.00 26429.75
09-21 03:30 26423.00 26410.50 26414.75 12.50 15.459 0 0 26343.00 26429.75
09-21 03:35 26424.75 26412.75 26420.50 12.00 15.212 0 0 26343.00 26429.75
09-21 03:40 26419.50 26406.00 26412.50 14.50 15.161 0 0 26343.00 26429.75
09-21 03:45 26419.75 26407.75 26418.00 12.00 14.935 0 0 26343.00 26429.75
09-21 03:50 26445.75 26417.50 26445.50 28.25 15.886 0 0 26393.75 26429.75
09-21 03:55 26456.00 26445.00 26446.50 11.00 15.537 0 0 26393.75 26429.75
09-21 04:00 26481.75 26440.25 26470.00 41.50 17.392 0 0 26393.75 26429.75
09-21 04:05 26476.50 26452.50 26475.25 24.00 17.864 0 0 26393.75 26429.75
09-21 04:10 26482.75 26470.00 26472.25 12.75 17.499 0 0 26393.75 26429.75
09-21 04:15 26476.00 26463.50 26465.50 12.50 17.142 0 0 26393.75 26429.75
09-21 04:20 26480.00 26459.00 26477.25 21.00 17.417 0 0 26393.75 26429.75
09-21 04:25 26481.75 26466.00 26466.50 15.75 17.298 0 0 26393.75 26429.75
09-21 04:30 26498.75 26465.25 26491.25 33.50 18.455 0 0 26393.75 26429.75
09-21 04:35 26497.50 26487.00 26493.25 10.50 17.887 0 0 26393.75 26429.75
09-21 04:40 26505.25 26488.50 26502.00 16.75 17.806 0 0 26393.75 26429.75
09-21 04:45 26502.75 26489.75 26498.50 13.00 17.463 0 0 26393.75 26429.75
09-21 04:50 26504.25 26492.25 26495.50 12.00 17.073 0 0 26393.75 26429.75
09-21 04:55 26505.50 26492.50 26502.25 13.00 16.782 0 0 26393.75 26429.75
09-21 05:00 26505.25 26497.00 26498.75 8.25 16.172 0 0 26393.75 26429.75
09-21 05:05 26517.50 26496.25 26508.00 21.25 16.535 0 0 26393.75 26429.75
09-21 05:10 26513.00 26498.00 26508.75 15.00 16.425 0 0 26393.75 26429.75
09-21 05:15 26515.75 26500.75 26503.75 15.00 16.323 0 0 26393.75 26429.75
09-21 05:20 26517.25 26500.25 26515.00 17.00 16.372 0 0 26393.75 26429.75
09-21 05:25 26530.25 26510.50 26515.50 19.75 16.613 0 0 26393.75 26429.75
09-21 05:30 26518.50 26507.50 26516.75 11.00 16.212 0 0 26393.75 26429.75
09-21 05:35 26523.50 26515.75 26522.00 7.75 15.608 0 0 26393.75 26429.75
09-21 05:40 26527.75 26519.00 26525.50 8.75 15.118 0 0 26393.75 26429.75
09-21 05:45 26531.75 26521.00 26522.50 10.75 14.806 0 1 26393.75 26429.75
09-21 05:50 26527.50 26518.50 26522.00 9.00 14.391 0 0 26393.75 26429.75
09-21 05:55 26521.25 26500.75 26502.00 21.25 14.881 0 0 26393.75 26429.75
09-21 06:00 26515.25 26500.50 26513.75 14.75 14.872 1 0 26393.75 26429.75
09-21 06:05 26515.50 26505.75 26515.00 9.75 14.506 0 0 26393.75 26429.75
09-21 06:10 26514.50 26506.25 26514.25 8.75 14.095 0 0 26393.75 26531.75
09-21 06:15 26521.50 26510.00 26513.75 11.50 13.909 0 0 26393.75 26531.75
09-21 06:20 26515.00 26506.75 26507.75 8.25 13.505 0 0 26393.75 26531.75
09-21 06:25 26519.50 26507.00 26513.50 12.50 13.433 0 0 26500.50 26531.75
09-21 06:30 26528.75 26504.75 26527.25 24.00 14.188 1 0 26500.50 26531.75
09-21 06:35 26534.50 26514.25 26528.75 20.25 14.621 0 1 26500.50 26531.75
09-21 06:40 26527.25 26517.75 26520.00 11.00 14.363 0 0 26500.50 26531.75
09-21 06:45 26526.75 26515.25 26516.50 11.50 14.158 0 0 26500.50 26531.75
09-21 06:50 26523.50 26515.50 26522.50 8.00 13.718 0 0 26500.50 26531.75
09-21 06:55 26523.25 26507.00 26509.25 16.25 13.899 0 0 26504.75 26531.75
09-21 07:00 26519.50 26501.00 26503.75 18.50 14.228 0 0 26504.75 26534.50
09-21 07:05 26505.50 26490.50 26496.75 15.00 14.283 0 0 26504.75 26534.50
09-21 07:10 26506.00 26491.50 26500.25 14.50 14.298 0 0 26504.75 26534.50
09-21 07:15 26510.00 26500.00 26507.50 10.00 13.991 0 0 26504.75 26534.50
09-21 07:20 26506.50 26489.75 26491.25 17.75 14.260 0 0 26504.75 26534.50
09-21 07:25 26496.50 26483.75 26493.50 12.75 14.152 1 0 26504.75 26534.50
09-21 07:30 26509.75 26490.75 26502.00 19.00 14.498 0 0 26504.75 26534.50
09-21 07:35 26506.00 26488.50 26499.00 17.50 14.713 0 0 26504.75 26534.50
09-21 07:40 26508.75 26493.50 26508.50 15.25 14.751 0 0 26504.75 26534.50
09-21 07:45 26517.00 26500.75 26516.00 16.25 14.858 0 0 26504.75 26534.50
09-21 07:50 26525.50 26514.00 26522.25 11.50 14.618 0 0 26483.75 26534.50
09-21 07:55 26528.25 26511.50 26514.75 16.75 14.771 0 0 26483.75 26534.50
09-21 08:00 26536.50 26503.75 26535.50 32.75 16.055 0 0 26483.75 26534.50
09-21 08:05 26542.75 26528.50 26531.50 14.25 15.926 0 1 26483.75 26534.50
09-21 08:10 26533.50 26518.25 26520.00 15.25 15.878 0 0 26483.75 26534.50
09-21 08:15 26525.50 26511.00 26520.25 14.50 15.779 0 0 26483.75 26534.50
09-21 08:20 26523.25 26504.00 26504.75 19.25 16.027 0 0 26483.75 26534.50
09-21 08:25 26506.00 26493.00 26493.25 13.00 15.811 0 0 26483.75 26534.50
09-21 08:30 26504.25 26490.00 26497.25 14.25 15.699 1 0 26483.75 26542.75
09-21 08:35 26503.50 26490.25 26499.75 13.25 15.524 0 0 26483.75 26542.75
09-21 08:40 26524.75 26494.50 26522.00 30.25 16.576 0 0 26483.75 26542.75
09-21 08:45 26526.25 26501.00 26504.75 25.25 17.196 0 1 26483.75 26542.75
09-21 08:50 26511.25 26503.50 26505.00 7.75 16.521 0 0 26483.75 26542.75
09-21 08:55 26505.00 26492.00 26493.25 13.00 16.270 0 0 26490.00 26542.75
09-21 09:00 26504.25 26487.25 26501.00 17.00 16.322 0 0 26490.00 26542.75
09-21 09:05 26504.00 26492.00 26501.00 12.00 16.013 0 0 26490.00 26542.75
09-21 09:10 26506.00 26489.00 26490.75 17.00 16.084 0 0 26490.00 26526.25
09-21 09:15 26498.75 26490.00 26498.00 8.75 15.560 0 0 26490.00 26526.25
09-21 09:20 26498.50 26470.00 26470.75 28.50 16.484 1 0 26490.00 26526.25
09-21 09:25 26500.75 26470.75 26489.25 30.00 17.450 0 0 26490.00 26526.25
09-21 09:30 26527.75 26484.25 26519.75 43.50 19.310 0 0 26490.00 26526.25
09-21 09:35 26571.00 26503.25 26564.25 67.75 22.770 0 0 26490.00 26526.25
```
### 9b. The last 20 NY09 events with signal time before the end of the 1-second tape (2026-10-16 20:59 UTC) (swing N=5, 5-min, buffer 0.5 ATR; uncapped distance and cap 300)
```
ts_UTC side P(last 1-s close <= ts-1 s, roll-adjusted scale) lastClosed5minBarStart_UTC swingBarStart_UTC swingLevel ATR5 stop_uncapped stop_cap300  (no valid swing -> fixed 150)
2026-09-21 13:43:22 long 26594.00 09-21 13:35 09-21 12:30 26490.0 22.77 115.50 115.50
2026-09-21 13:45:06 long 26619.00 09-21 13:40 09-21 12:30 26490.0 24.29 141.25 141.25
2026-09-22 13:32:31 long 27128.00 09-22 13:25 09-22 12:55 27013.25 19.92 124.75 124.75
2026-09-23 14:11:12 short 26991.75 09-23 14:05 09-23 13:30 27280.75 34.19 306.00 300.00
2026-09-28 14:45:30 short 26678.25 09-28 14:40 09-28 13:30 27027.0 47.47 372.50 300.00
2026-10-01 14:01:43 short 26918.00 10-01 13:55 10-01 12:40 27146.25 51.90 254.25 254.25
2026-10-02 13:30:45 short 27373.00 10-02 13:25 10-01 06:10 27419.25 34.05 63.25 63.25
2026-10-07 13:39:12 short 27436.50 10-07 13:30 10-07 13:00 27541.5 25.11 117.50 117.50
2026-10-07 13:39:22 short 27420.75 10-07 13:30 10-07 13:00 27541.5 25.11 133.25 133.25
2026-10-08 14:25:04 long 27591.50 10-08 14:20 10-08 13:55 27424.0 34.30 184.75 184.75
2026-10-08 14:28:36 long 27614.75 10-08 14:20 10-08 13:55 27424.0 34.30 208.00 208.00
2026-10-08 14:53:47 short 27528.00 10-08 14:45 10-08 13:30 27543.25 33.67 32.00 32.00
2026-10-08 14:54:33 short 27517.25 10-08 14:45 10-08 13:30 27543.25 33.67 42.75 42.75
2026-10-12 13:32:48 short 27211.25 10-12 13:25 10-12 13:00 27355.25 20.81 154.50 154.50
2026-10-13 13:39:06 long 27004.00 10-13 13:30 10-13 12:00 26918.5 24.29 97.75 97.75
2026-10-13 14:54:15 short 26962.75 10-13 14:45 10-13 14:00 27082.5 36.89 138.25 138.25
2026-10-15 14:43:25 long 26187.75 10-15 14:35 10-15 13:55 25890.25 67.35 331.25 300.00
2026-10-16 15:07:02 short 25999.50 10-16 15:00 10-16 13:10 26353.5 58.02 383.00 300.00
2026-10-16 15:08:33 short 25987.50 10-16 15:00 10-16 13:10 26353.5 58.02 395.00 300.00
2026-10-16 15:10:28 short 25959.50 10-16 15:05 10-16 13:10 26353.5 61.13 424.50 300.00
```

## 10. Engine anchoring (answers to relay 0151Z item 2) and one data note
- **P** in my distance = the last traded price (1-second close of the NQ tape) at or before signal time ts - 1 s, where ts = the causal event time (signal bar close second + 1 s). The live equivalent is "last traded price before the signal time". Swings use bars closed before ts; the distance is computed ONCE at that moment.
- **Where the engine puts the stop.** In the replica (replica/sim.py arm(): arm_stop_px = rt(arm_px - side x stop_pts); place_bracket(): stop_px = arm_stop_px when it is set) the resting STOP is anchored at the REFERENCE price of the signal (arm_px), NOT at the actual fill: stop price = reference -/+ distance. The 6 pt TARGET is anchored at the actual fill (entry_px + side x target). Empirical check on the 13 stop exits of the swm5_5_05 set: the stop level (exit price +/- distance) lay 0.12 to 4.0 pt on the favourable side of the actual fill in all 13 (mean 1.6 pt; the market fill 1 s after the event slips against the trade), i.e. the stop was NOT placed at fill -/+ distance. The managers use risk0 = |fill - stop| (distance minus that slippage). The entry in the engine is a MARKET order at event time + 1 s (fill within about 1 s), not a stop-entry 1 pt beyond a reference that may trigger up to 60 s later.
- Caveat on WHICH reference: the code says arm_px = s.last1m_close unless the caller passes a signal price (sigpx); the 13 stop exits sit within 0-4 pt of the fill but about 16 pt (mean absolute) from the completed 1-minute close of the tape, so in these event-injected runs the reference behaves like the price at the signal second, not the 1-minute bar close. I did not trace which caller supplies sigpx; the relay should not rely on the 1-minute close.
- **For the live build:** the faithful port is stop price = (signal-moment reference price) -/+ distance with the distance fixed at the signal second + 1 s (do not recompute when the stop-entry fills later). If the live fill comes up to 60 s later, the stop then sits that move closer or farther from the actual fill than the backtest assumed (it is never re-anchored); the conservative alternative fill -/+ distance would make every stop wider by the adverse slippage (0-4 pt here) and was not tested. The relay should treat the stop-entry timing as untested by the engine.
- **Data note (tape end):** the 1-second NQ tape behind these stops ends 2026-10-16 20:59:59 UTC. Two NY09 events after that (2026-10-20 and 2026-10-28) got their stop distance from the last available bar (stale ATR and swing); both trades hit the TARGET in the fixed set and in the swing set (+238 and +233, 6/150), so no result moves, but their distances in the table are not valid and the inline event list above stops at the tape end. Other IRSV sets share this limit (Oct 17-31 2026 events only).
