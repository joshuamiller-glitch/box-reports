# IRS_AM345_PACK (agent IRS_, relay order 2132Z): code-ready definition of the NY09 4/150 initial stop = 4.5 x ATR(14) of 3-minute NQ bars (research only)
**Label: CAUSAL (events +1 s, set IRX_Z10), EXACT ENGINE, 2 lots, alone, IN-SAMPLE (picked among 35 ATR rules on EARLIER 2023-04..2025-09, read on LATER 2025-10..2026-10). Set TL3_DX_NY_IRSVXZ10_am3_45_A, events ev/IRSV_IRX_Z10_atr_m3_4.5.parquet. VERDICT FIRST: it wins on NY09 4/150 (plateau 7 of 9 neighbours pass) but does NOT transfer to NY09 6/150 (see plateau table): treat as a single-cell result with a fat tail, a candidate only if the relay ships NY09 at 4/150.**
## 1. Definition (what the engine ran)
- Bars: NQ continuous front-month series, 1-second tape (/mnt/l2/l2vast/instr_1s NQ_SS/SH/SL/SC). 3-minute bars on the fixed UTC epoch grid: bar index = floor(epoch_s / 180), bar = [start, start + 180 s). Because ET differs from UTC by whole hours this is the same grid as 3-minute bars aligned to the ET clock (09:30, 09:33, ...; 18:00 ET boundary included); NOT session-restarted: the series is continuous 24 h, bars with no 1-second record do not exist, and a bar's true range uses the previous existing bar's close (so the first bar after the 17:00-18:00 break / weekend includes the gap). H / L = max high / min low of the 1-s records in the bin; C = close of the last 1-s record in the bin.
- True range TR_i = max(H_i - L_i, |H_i - C_(i-1)|, |L_i - C_(i-1)|).
- ATR: Wilder RMA(14): seed = simple mean of TR of the first 14 bars of the series (tape starts 2023-02-01 00:00 UTC), then ATR_i = (13 x ATR_(i-1) + TR_i) / 14 recursively over EVERY bar, no resets. The value used is ATR AFTER bar i. Warm-up: any history of at least about 100 bars (5 hours) before the signal gives the same value to 3 decimals (memory 14 bars); the live build needs a continuous 3-minute bar history of 2 trading days to be safe.
- Last closed bar at the signal: the signal timestamp is the +1 s causal event time ts (signal bar close second + 1 s). The bar used = the last bar whose END (start + 180 s) <= ts. Bars still forming are never used (example: signal 13:43:22 uses the bar starting 13:39:00; the 13:42:00 bar is still open).
- Stop distance (points) = clip(4.5 x ATR_i, 15, 600), rounded to the nearest 0.25 pt (np.round(x x 4) / 4). No further comparison with 150: it REPLACES the fixed 150 initial stop completely (can be wider or narrower than 150). Placed as the resting stop at fill price -/+ distance; FIXED for the trade (no trail, no re-evaluation); the target stays 4 pt, 2 lots, exit at the 12:00 ET bell as in the fixed set. If ATR is undefined the fixed 150 is used (never happened: 0 of 675 events).
- Stop distribution over the 675 NY09 events: median 106.25 pt, p5 44.6, p25 77.9, p75 147.1, p95 251.2, min 24.25, max 600 (1.5% of trades at the cap, 0% at the floor); share above 150 pt: 23.9% (above 200 pt: 8.1%); below 150: 76.1%. ATR(3 min) itself: median 23.6, p5 9.9, p95 55.8. By year the median stop is 75.8 (2023), 97.8 (2024), 120.5 (2025), 150.8 (2026): the stop widens with volatility, max 172 / 423 / 600 / 391.
## 2. Results vs the fixed 150 stop (same causal events, 4-pt target)
| window | fixed 150 net / worst week / weekly DD / stops per 100 | 4.5 x ATR3 net / worst week / weekly DD / stops per 100 |
|---|---|---|
| EARLIER | +15,086 / -6,452 / -9,152 / 1.1 | +20,211 / -5,167 / -6,792 / 2.1 |
| LATER | +19,867 / -5,765 / -5,765 / 0.6 | +22,362 / -3,269 / -3,269 / 0.6 |
| ALL | +34,953 / -6,452 / -9,152 / 0.9 | +42,573 / -5,167 / -6,792 / 1.4 |
Regime table (all months, per entry year; trades / net / full stops at a loss / worst trade): fixed 150: 2023 149 / +2,138 / 1 / -5,912; 2024 190 / +9,232 / 3 / -5,997; 2025 164 / +3,163 / 2 / -5,922; 2026 140 / +20,420 / 0 / -1,532. 4.5 x ATR3: 2023 149 / **-1,852** / 5 / -3,662; 2024 190 / +17,247 / 3 / -5,602; 2025 166 / +6,758 / 3 / -4,572; 2026 140 / +20,420 / 0 / -1,532 (same: stops far). So the stop helps in 2024-2025, costs 4.0k in the quiet 2023 (tight stops of 45-80 pt are hit by noise: 5 stops vs 1), and is identical in 2026. It does not remove the dependence on the volatility level in the quiet year.
## 3. Plateau grid (k x ATR basis; E = EARLIER, L = LATER; fixed 150 on NY09 4/150: E +15,086 / WW -6,452; L +19,867 / WW -5,765; fixed 6/150: E +36,617 / WW -6,272; L +25,589 / WW -5,685)
NY09 4/150 (IRX_Z10):
| ATR basis, k | E net / WW | L net / WW | passes E / L |
|---|---|---|---|
| 1-min 4.0 | 8,441 / -3,692 | 15,582 / -2,699 | no / no (net < 90%) |
| 1-min 4.5 | 12,456 / -4,277 | 14,702 / -2,809 | no / no |
| 1-min 5.0 | 18,751 / -4,737 | 20,002 / -3,449 | YES / YES |
| 3-min 4.0 | 12,106 / -6,026 | 22,747 / -2,884 | no / YES |
| **3-min 4.5** | **20,211 / -5,167** | **22,362 / -3,269** | **YES / YES (pick)** |
| 3-min 5.0 | 16,516 / -5,732 | 21,892 / -3,739 | YES / YES |
| 5-min 4.0 | 19,171 / -5,507 | 21,622 / -4,009 | YES / YES |
| 5-min 4.5 | 15,891 / -6,042 | 20,922 / -4,709 | YES / YES |
| 5-min 5.0 | 16,496 / -6,042 | 20,027 / -5,605 | YES / YES |
NY09 6/150 (IRZ_N9_6_150): **no cell passes both halves**
| ATR basis, k | E net / WW | L net / WW | passes E / L |
|---|---|---|---|
| 1-min 4.0 / 4.5 / 5.0 | 26.5k / -3.5k; 31.1k / -4.1k; 37.6k / -4.6k | 13.1k / -7.0k; 16.4k / -8.1k; 20.8k / -5.2k | no/no; no/no; YES / no (fs 3 vs 1.1 per 100, WW -5.2k vs -5.7k but net 81%) |
| 3-min 4.0 / 4.5 / 5.0 | 28.4k / -5.2k; 35.5k / -5.9k; 35.2k / -6.6k | 21.4k / -6.9k; 19.0k / -8.0k; 19.7k / -9.0k | no/no; YES / no (LATER net 74%, WW -8.0k vs -5.7k); no/no |
| 5-min 4.0 / 4.5 / 5.0 | 34.5k / -6.0k; 30.2k / -6.8k; 34.6k / -7.5k | 17.5k / -8.9k; 26.2k / -4.5k; 27.7k / -5.5k | YES / no; no / YES; no / YES |
Reading: on 4/150 the whole k 4-5 x (3-/5-min) region works, so it is not a single spike there; on 6/150 the same rules flip sign between EARLIER and LATER (the pick 3-min 4.5 loses 26% of LATER net and its LATER worst week is -8.0k vs -5.7k). The two cells share the same signals and differ only in the target, so a stop that only works with the 4-pt target is a weak candidate. Recommendation: ship fixed 150 stop tonight; keep 4.5 x ATR3 as a LEAD for NY09 4/150 only.
## 4. Five example trades (stop = entry -/+ distance; the ATR is that of the last closed 3-minute bar)
| signal UTC (ts) | side | last closed bar start | ATR(14) | stop pts | entry | stop price | variable stop exit / net | fixed 150 exit / net |
|---|---|---|---|---|---|---|---|---|
| 2023-10-04 13:39:22 | long | 13:36:00 | 16.777 | 75.50 | 14834.125 | 14758.625 | Stop / -3,017 | Target / +163 |
| 2024-12-10 14:58:06 | short | 14:54:00 | 16.335 | 73.50 | 21513.000 | 21586.500 | Stop / -2,862 | Target / +158 |
| 2023-08-04 13:37:32 | long | 13:33:00 | 20.590 | 92.75 | 15581.750 | 15489.000 | Stop / -3,662 | Stop / -5,912 |
| 2024-08-05 14:54:38 | long | 14:51:00 | 93.986 | 423.00 | 18068.000 | 17645.000 | Target / +158 | Stop / -5,942 |
| 2024-11-21 15:16:11 | long | 15:12:00 | 47.618 | 214.25 | 20714.875 | 20500.625 | Target / +163 | Stop / -5,972 |
(The 423 pt stop of example 4 is the tail: -$17k at 2 lots had it been hit; here the fixed stop would have been hit and the wide stop recovered.)
## 5. 200-bar vector
autopilot/IRS_AM345_BARS200.csv: 200 consecutive 3-minute bars (bar_start_utc, o, h, l, c, tr, atr14, stop_4p5atr) ending at the last closed bar (start 2026-09-21 13:39:00 UTC) before the signal 2026-09-21 13:43:22 UTC (long): ATR 20.291 -> stop 91.25 pt. TR and ATR are computed on the continuous series from 2023-02-01 (so the first rows of the vector are NOT seeded from the vector: they carry the true recursive ATR; to check a build, seed ATR at the first vector row with the printed value and recurse).
