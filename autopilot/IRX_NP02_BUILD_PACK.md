# IRX_NP02_BUILD_PACK (IRX_, order 1612Z item 5, 29 Nov 2026; research only): NY PM tik_200 + Keltner break_native (clk 5, k 2.0), FADE, target 25 / stop 150, 2 lots

Labels: **EXACT-ENGINE** = class -2 rows TL3_DX_NP_IRX_NP02_A (2 lots, bare alone, 42 months, engine fee). **IN-SAMPLE** = through 2025-06, **FORWARD** = from 2025-07.

## ANSWER FIRST: NOT build-ready as stored. Read this before coding.
- **Results (EXACT-ENGINE):** 190 trades, net $50,967, weekly DD $8,872, 4 full stops; IN-SAMPLE to 2025-06 $27,910; FORWARD from 2025-07 86 trades $23,057, DD $5,907, 2 stops. Exit mix: 133 targets +$132.7k, **53 bell exits -$57.8k**, 4 stops -$23.9k (a 25 pt target pays about +$1,000; bell and stop losses are $400-4,000 each). Corr with NY09 -0.04, same-day stops 0.
- **Why not ready:** the stored events come from the wave's NATIVE band variant, which calibrates itself PER MONTH: for each calendar-month tape the length L = clip(round(5 x 60 / sref), 3, 600) with sref = the median seconds-per-bar of the FIRST 2,000 bars of THAT month's tape, and **no signal is allowed in the first 2,000 bars (about the first 2-3 trading days) of each month**; all indicators restart at each month start. L therefore changes every month (table in section 2, 9 to 24 bars). I reproduced the stored 225 events this way, 225 of 225. **Run as ONE continuous series (L fixed at 10 from the first 2,000 bars of the whole row) the rule gives 462 events of which only 112 coincide with the stored ones: a different book.** The continuous version was queued on the exact engine as IRX_NP04 (rows TL3_DX_NP_IRX_NP04_A); its result is NOT in this page (the rows were still behind other work in the queue at 16:46Z). Until it lands, the only tested NP02 is the month-restart one.
- **To code the tested version:** restart the row at the start of each calendar month (by trading date), collect 2,000 tick bars, set L from their median seconds-per-bar, take no signal before bar 2,000, then run section 2. Replicable but fragile (blank first days of every month, L jumps between months). **Recommendation: do not ship NP02 on this basis; ship NP01 first and wait for IRX_NP04.**

## 1. Bar rule (wave row `tik_200`; code `ir4/IR4T_run.py`, `irw/IRW_run.py tick_bars`)
Run-merged prints (consecutive same price, same side, same session merge; first timestamp kept); sessions Asia 18:00-02:00, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00 ET only (08:30-09:30 and 16:00-18:00 discarded); **a bar = 200 MERGED prints** (count of merged prints, not of trade records); the 200th merged print closes the bar and stays in it; counts restart at each session change; the unfinished bar at a session end is dropped. 21,000-44,000 bars a month, median 12-35 seconds per bar.

## 2. Trigger `bands_keltner` `break_native`, parameter set #2 (grid clk in (5,10,20,40) x k in (1.0,1.5,2.0), #2 = clk 5, k 2.0)
- L = clip(round(clk x 60 / sref), 3, 600); sref = median seconds between bar closes over the first 2,000 bars of the month tape (the first bar of each session carries the month's median). L by month (YY-MM: L): 2304:10, 2305:13, 2306:16, 2307:9, 2308:13, 2309:13, 2310:14, 2311:20, 2312:17, 2401:14, 2402:16, 2403:12, 2404:14, 2405:24, 2406:16, 2407:18, 2408:22, 2409:11, 2410:18, 2411:13, 2412:10, 2501:16, 2502:17, 2503:23, 2504:19, 2505:14, 2506:9, 2507:10, 2508:16, 2509:10, 2510:10, 2511:12, 2512:13, 2601:18, 2602:9, 2603:10, 2604:10, 2605:13, 2606:12, 2607:12, 2608:10, 2609:12, 2610:24.
- Channel: mid = EMA(L) of bar closes (alpha 2/(L+1), seeded with the first close); unit = (population standard deviation of the close-to-close differences over the last L bars) x sqrt(L); upper = mid + 2.0 x unit, lower = mid - 2.0 x unit (undefined for the first L bars).
- Break signal: a bar whose close is above the upper (below the lower) band when the previous bar's close was not (first outside close); no signal in the first 2,000 bars of the month tape. **The book trades the OPPOSITE: upper break -> SELL, lower break -> BUY (fade)**; only NY PM bars (12:00-16:00 ET); one position at a time.
- Entry: market at the signal second, fills 1.000 s later by walking the book (all 190 trades), target 25 pt, stop 150 pt, hold to the 16:00 bell (UWTime exit). Some trades enter seconds before the bell and exit at 16:00:00 (e.g. 15:59:57 signal, 15:59:58 entry, 16:00:00 exit).

## 3. Last 10 exact-engine trades (EXACT-ENGINE; the engine set ends 2026-10-30)

```
sig_ET,entry_ET,side,entry_px,exit_ET,exit_px,exit_name,net_fee
2026-06-18 15:59:57,2026-06-18 15:59:58,1.0,30705.0,2026-06-18 16:00:00,30703.25,UWTime,-72.36
2026-07-02 12:03:06,2026-07-02 12:03:07,1.0,29599.875,2026-07-02 12:03:23,29625.0,Target,1002.64
2026-07-31 15:59:53,2026-07-31 15:59:54,1.0,28395.5,2026-07-31 16:00:00,28396.625,UWTime,42.64
2026-08-13 12:03:09,2026-08-13 12:03:10,-1.0,30158.0,2026-08-13 16:00:00,30196.25,UWTime,-1532.36
2026-08-14 15:59:23,2026-08-14 15:59:24,-1.0,30134.25,2026-08-14 16:00:00,30144.25,UWTime,-402.36
2026-08-17 15:15:06,2026-08-17 15:15:07,1.0,30085.0,2026-08-17 15:25:50,30110.0,Target,997.64
2026-08-19 14:30:38,2026-08-19 14:30:39,-1.0,29557.375,2026-08-19 14:57:00,29532.5,Target,992.64
2026-09-15 12:23:23,2026-09-15 12:23:24,-1.0,29002.0,2026-09-15 13:02:26,28977.0,Target,997.64
2026-09-18 14:47:21,2026-09-18 14:47:22,-1.0,29819.5,2026-09-18 16:00:00,29917.375,UWTime,-3917.36
2026-09-21 15:37:54,2026-09-21 15:37:55,-1.0,30847.25,2026-09-21 15:49:09,30822.25,Target,997.64
```

## 4. What it needs from the feed
Prints with size and aggressor side (merge rule), ET clock segmentation, front outright, the tik_200 row through Asia / London / NY AM / NY PM; no L2. Seed vectors were not built: the month-restart design means a 200-bar seed from stored prints would be misleading.

## 5. Verification
Per-month re-implementation reproduces the 225 stored events (code/irx/IRX_np02_cont.py); continuous version 462 events, 112 common. Entry = signal + 1.000 s on 190 of 190 trades. L table: irx/np02_L_by_month.csv.
