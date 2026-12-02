# EX_STOP: the full-stop study (EX-STOP, 2 Dec 2026; research only; every number labelled exact / tape and in-sample / held-out)

## 0. Which books have a stop of 100 points or more (final lineup, stop = events stop_pts, median)
| session set | book | tag | stop / target pts | lots (median) | note |
|---|---|---|---|---|---|
| NY AM TL3_EXF_NYX_fib_J1G | NY-FIB | MF1 | 120 (variable 72..120 by fib line, 82% at 120) / no target, give-back key + 120-min time stop | 3 or 6 | the big one |
| NY AM | KO_NMC01 | MF6 | 120 / 60 target, x2 lots, G=80/30 | 1 | Josh's 60/120 |
| London TL3_EXF_LAF_v4_F1 | KO_LNC08 | MF5 | 120 / 120 | 1 | |
| London | KO_LNA03 | MF11 | 120 / 120, x3 | 2 | stop almost never hit (2 of 773, exits by the 60-min UW time exit) |
| London | KO_LNB04 | MF13 | 120 / 60 | 1 | |
| NY PM TL3_DX_NP_SBK2_F2 | NP MF2 (S8U x2) | MF2 | 120 / no target | 3 | zero full stops: its loser exits are EarlyCut (129) and trail/time; named for completeness |
| NY PM | NP MF3 (F80_40 x2) | MF3 | 80 / no target | 6 | below the 100 line; 133 full stops; included as a reference book |
Asia v1 (TL3_EXF_M6_W18b) has no stop at or above 100 (60 / 30 / 60 / 30). The other London books (LNB09 60, LNB07 30, LNH07 60) and NY AM books (NMA04 60, NMA06 60, NMD03 15) are below 100.
FULL STOP = exit_name Stop with exit price within 6 pts of entry minus stop (the engine fills stops up to 5 pts better than the nominal level, because the stop is measured from the signal reference); everything else that exits 'Stop' is a trail / give-back lock exit in profit.

## 1. FACTS (exact engine trades, 37 months 2023-09..2026-10, in-sample; per-book numbers; second-level path from the tape)
### NYFIB  (stop 120 pts, 3537 trades, income +1054k net)
full stops: 469 of 3537 trades (13.3%), 469 of 968 losing trades (48%); full-stop net -4392k = 72% of gross losses -6063k (avg -9364$ per full stop vs avg other loser -3351$)
book max DD 109.4k (2024-03-02 -> 2024-06-27): trades in window net -109.4k, full stops in window 28 net -296.5k = 271% of the DD
10 worst days: sum -277.4k; full-stop net on those days -314.2k (113%); full stops present on 10 of 10
10 worst weeks: sum -337.3k; full-stop net on those weeks -584.8k (173%); worst week -48.7k (ending 2026-10-04) with full-stop net -71.0k
before the stop (full stops, pts, p10/p50/p90): best open profit reached [1.4, 13.2, 29.8] (share that never got +10: 39%, never +20: 70%, reached +30: 10%); minutes held [4.8, 20.4, 62.1]; open pts at 5 / 10 / 15 / 30 min [-78.4, -28.0, 3.5] / [-86.5, -43.2, -3.7] / [-92.9, -47.4, -8.9] / [-93.6, -57.9, -11.3] (n out by then 420 / 346 / 287 / 160); worst pts so far at 5 / 10 / 15 / 30 min [-92.7, -47.1, -15.2] / [-103.7, -63.5, -26.2] / [-109.8, -73.6, -32.4] / [-112.9, -88.9, -50.1]
share of full stops below -0.5R (= -60 pts) already at 5 / 10 / 15 / 30 min, of those still open then: 21% (of 420) / 30% (of 346) / 37% (of 287) / 48% (of 160)
control (other trades, n=600): open <= -0.5R at 5/10/15/30 min among those still open: 3% (of 417) / 7% (of 322) / 7% (of 265) / 12% (of 169)
time of day (ET hour, full stops vs all trades share): 09:47%/42%, 10:43%/36%, 11:8%/20%
side: full stops long 220 short 249; by year: {2023: 14, 2024: 102, 2025: 138, 2026: 215}
runs (consecutive trades of the book that are full stops): 408 runs, lengths {1: 354, 2: 48, 3: 5, 4: 1}; longest 4; full stops in a run of >=2: 115 of 469 (25%); days with >=2 full stops: 101, >=3: 36 (max 5 on one day); full-stop days 320 of 781 trading days
trade right after a full stop: mean net +317$ (n 469) vs book mean +298$

### NMC01  (stop 120 pts, 582 trades, income +198k net)
full stops: 67 of 582 trades (11.5%), 67 of 161 losing trades (42%); full-stop net -183k = 64% of gross losses -286k (avg -2729$ per full stop vs avg other loser -1093$)
book max DD 11.7k (2024-02-23 -> 2024-04-01): trades in window net -11.7k, full stops in window 2 net -7.0k = 60% of the DD
10 worst days: sum -44.9k; full-stop net on those days -37.8k (84%); full stops present on 8 of 10
10 worst weeks: sum -42.2k; full-stop net on those weeks -47.4k (112%); worst week -6.1k (ending 2024-06-30) with full-stop net -2.4k
before the stop (full stops, pts, p10/p50/p90): best open profit reached [1.2, 14.5, 40.4] (share that never got +10: 40%, never +20: 58%, reached +30: 28%); minutes held [7.7, 29.0, 87.3]; open pts at 5 / 10 / 15 / 30 min [-69.6, -31.2, 7.9] / [-84.5, -43.0, 10.0] / [-90.3, -42.8, 7.1] / [-95.0, -54.8, -7.6] (n out by then 63 / 57 / 50 / 33); worst pts so far at 5 / 10 / 15 / 30 min [-90.2, -41.8, -11.8] / [-104.4, -67.2, -22.4] / [-107.8, -73.1, -27.4] / [-114.2, -88.2, -50.0]
share of full stops below -0.5R (= -60 pts) already at 5 / 10 / 15 / 30 min, of those still open then: 22% (of 63) / 28% (of 57) / 32% (of 50) / 39% (of 33)
control (other trades, n=515): open <= -0.5R at 5/10/15/30 min among those still open: 3% (of 437) / 4% (of 370) / 5% (of 313) / 6% (of 216)
time of day (ET hour, full stops vs all trades share): 09:77%/66%, 10:22%/22%
side: full stops long 36 short 31; by year: {2023: 6, 2024: 19, 2025: 18, 2026: 24}
runs (consecutive trades of the book that are full stops): 60 runs, lengths {1: 54, 2: 5, 3: 1}; longest 3; full stops in a run of >=2: 13 of 67 (19%); days with >=2 full stops: 0, >=3: 0 (max 1 on one day); full-stop days 67 of 472 trading days
trade right after a full stop: mean net +681$ (n 67) vs book mean +340$

### LNC08  (stop 120 pts, 497 trades, income +83k net)
full stops: 46 of 497 trades (9.3%), 46 of 219 losing trades (21%); full-stop net -110k = 50% of gross losses -219k (avg -2387$ per full stop vs avg other loser -634$)
book max DD 13.8k (2023-10-25 -> 2024-02-06): trades in window net -13.8k, full stops in window 2 net -4.8k = 35% of the DD
10 worst days: sum -38.9k; full-stop net on those days -42.9k (110%); full stops present on 10 of 10
10 worst weeks: sum -34.5k; full-stop net on those weeks -28.7k (83%); worst week -4.7k (ending 2026-02-15) with full-stop net -4.8k
before the stop (full stops, pts, p10/p50/p90): best open profit reached [2.8, 16.0, 50.5] (share that never got +10: 22%, never +20: 59%, reached +30: 35%); minutes held [24.1, 114.1, 277.4]; open pts at 5 / 10 / 15 / 30 min [-29.8, -1.0, 15.1] / [-42.1, -3.5, 19.7] / [-43.6, -11.4, 13.9] / [-60.0, -14.5, 17.2] (n out by then 45 / 44 / 42 / 40); worst pts so far at 5 / 10 / 15 / 30 min [-45.9, -10.2, -2.2] / [-50.3, -15.6, -2.5] / [-56.1, -23.8, -3.5] / [-81.6, -32.0, -5.7]
share of full stops below -0.5R (= -60 pts) already at 5 / 10 / 15 / 30 min, of those still open then: 2% (of 45) / 5% (of 44) / 2% (of 42) / 10% (of 40)
control (other trades, n=451): open <= -0.5R at 5/10/15/30 min among those still open: 0% (of 442) / 0% (of 438) / 1% (of 426) / 1% (of 404)
time of day (ET hour, full stops vs all trades share): 02:41%/35%, 03:19%/20%, 04:13%/11%, 05:10%/8%, 06:6%/10%, 07:8%/8%
side: full stops long 32 short 14; by year: {2023: 1, 2024: 7, 2025: 13, 2026: 25}
runs (consecutive trades of the book that are full stops): 37 runs, lengths {1: 29, 2: 7, 3: 1}; longest 3; full stops in a run of >=2: 17 of 46 (37%); days with >=2 full stops: 5, >=3: 1 (max 5 on one day); full-stop days 38 of 444 trading days
trade right after a full stop: mean net +217$ (n 46) vs book mean +168$

### LNA03  (stop 120 pts, 773 trades, income +95k net)
full stops: 2 of 773 trades (0.3%), 2 of 373 losing trades (1%); full-stop net -9k = 3% of gross losses -368k (avg -4727$ per full stop vs avg other loser -966$)
book max DD 18.0k (2025-01-22 -> 2025-03-26): trades in window net -18.0k, full stops in window 0 net +0.0k = -0% of the DD
10 worst days: sum -46.0k; full-stop net on those days -4.8k (11%); full stops present on 1 of 10
10 worst weeks: sum -60.9k; full-stop net on those weeks -4.8k (8%); worst week -8.9k (ending 2025-03-16) with full-stop net +0.0k
runs (consecutive trades of the book that are full stops): 2 runs, lengths {1: 2}; longest 1; full stops in a run of >=2: 0 of 2 (0%); days with >=2 full stops: 0, >=3: 0 (max 1 on one day); full-stop days 2 of 377 trading days
trade right after a full stop: mean net -670$ (n 2) vs book mean +123$

### LNB04  (stop 120 pts, 598 trades, income +65k net)
full stops: 33 of 598 trades (5.5%), 33 of 258 losing trades (13%); full-stop net -79k = 35% of gross losses -228k (avg -2380$ per full stop vs avg other loser -662$)
book max DD 12.2k (2024-04-19 -> 2024-07-05): trades in window net -12.2k, full stops in window 1 net -2.4k = 19% of the DD
10 worst days: sum -29.0k; full-stop net on those days -28.7k (99%); full stops present on 10 of 10
10 worst weeks: sum -35.3k; full-stop net on those weeks -19.1k (54%); worst week -5.7k (ending 2025-03-09) with full-stop net -7.2k
before the stop (full stops, pts, p10/p50/p90): best open profit reached [0.9, 12.0, 28.5] (share that never got +10: 45%, never +20: 76%, reached +30: 6%); minutes held [45.7, 195.7, 344.9]; open pts at 5 / 10 / 15 / 30 min [-18.8, -5.8, 6.4] / [-23.4, -3.5, 12.1] / [-40.6, -5.0, 16.8] / [-62.9, -17.2, 7.4] (n out by then 33 / 32 / 32 / 32); worst pts so far at 5 / 10 / 15 / 30 min [-21.8, -9.2, -2.8] / [-31.8, -12.5, -2.8] / [-42.4, -13.6, -3.1] / [-71.9, -27.1, -4.8]
share of full stops below -0.5R (= -60 pts) already at 5 / 10 / 15 / 30 min, of those still open then: 3% (of 33) / 0% (of 32) / 0% (of 32) / 12% (of 32)
control (other trades, n=565): open <= -0.5R at 5/10/15/30 min among those still open: 0% (of 559) / 0% (of 550) / 0% (of 535) / 1% (of 494)
time of day (ET hour, full stops vs all trades share): 02:48%/35%, 03:15%/26%, 04:21%/10%, 05:6%/6%, 07:6%/9%, 08:3%/5%
side: full stops long 16 short 17; by year: {2023: 3, 2024: 6, 2025: 12, 2026: 12}
runs (consecutive trades of the book that are full stops): 30 runs, lengths {1: 28, 2: 1, 3: 1}; longest 3; full stops in a run of >=2: 5 of 33 (15%); days with >=2 full stops: 2, >=3: 0 (max 2 on one day); full-stop days 31 of 523 trading days
trade right after a full stop: mean net +34$ (n 33) vs book mean +109$

### NPMF2  (stop 120 pts, 757 trades, income +433k net)
full stops: 0 of 757 trades (0.0%), 0 of 295 losing trades (0%); full-stop net +0k = -0% of gross losses -1081k (avg +0$ per full stop vs avg other loser -3663$)
book max DD 65.5k (2026-05-22 -> 2026-07-06): trades in window net -65.5k, full stops in window 0 net +0.0k = -0% of the DD
10 worst days: sum -161.9k; full-stop net on those days +0.0k (-0%); full stops present on 0 of 10
10 worst weeks: sum -162.3k; full-stop net on those weeks +0.0k (-0%); worst week -25.8k (ending 2026-05-31) with full-stop net +0.0k
runs (consecutive trades of the book that are full stops): 0 runs, lengths {}; longest 0; full stops in a run of >=2: 0 of 0 (0%); days with >=2 full stops: 0, >=3: 0 (max 0 on one day); full-stop days 0 of 390 trading days
trade right after a full stop: mean net +nan$ (n 0) vs book mean +572$

### NPMF3  (stop 80 pts, 1115 trades, income +414k net)
full stops: 140 of 1115 trades (12.6%), 140 of 339 losing trades (41%); full-stop net -736k = 66% of gross losses -1122k (avg -5259$ per full stop vs avg other loser -1940$)
book max DD 23.1k (2025-04-17 -> 2025-04-25): trades in window net -23.1k, full stops in window 5 net -30.2k = 131% of the DD
10 worst days: sum -108.9k; full-stop net on those days -100.1k (92%); full stops present on 10 of 10
10 worst weeks: sum -110.5k; full-stop net on those weeks -135.2k (122%); worst week -20.1k (ending 2025-04-27) with full-stop net -27.2k
before the stop (full stops, pts, p10/p50/p90): best open profit reached [2.2, 12.2, 22.6] (share that never got +10: 42%, never +20: 79%, reached +30: 0%); minutes held [10.5, 49.7, 123.2]; open pts at 5 / 10 / 15 / 30 min [-39.8, -6.9, 9.5] / [-45.5, -14.3, 8.0] / [-44.8, -16.8, 6.6] / [-54.1, -26.2, 3.1] (n out by then 136 / 127 / 117 / 91); worst pts so far at 5 / 10 / 15 / 30 min [-52.7, -15.3, -4.4] / [-59.5, -23.3, -6.5] / [-61.7, -29.2, -7.5] / [-67.7, -36.8, -15.2]
share of full stops below -0.5R (= -40 pts) already at 5 / 10 / 15 / 30 min, of those still open then: 10% (of 136) / 15% (of 127) / 19% (of 117) / 24% (of 91)
control (other trades, n=600): open <= -0.5R at 5/10/15/30 min among those still open: 0% (of 504) / 1% (of 434) / 2% (of 376) / 5% (of 234)
time of day (ET hour, full stops vs all trades share): 12:45%/34%, 13:25%/25%, 14:22%/19%, 15:7%/19%
side: full stops long 76 short 64; by year: {2023: 10, 2024: 45, 2025: 43, 2026: 42}
runs (consecutive trades of the book that are full stops): 126 runs, lengths {1: 112, 2: 14}; longest 2; full stops in a run of >=2: 28 of 140 (20%); days with >=2 full stops: 10, >=3: 0 (max 2 on one day); full-stop days 130 of 675 trading days
trade right after a full stop: mean net +873$ (n 140) vs book mean +371$


## 2. THE IDEA GRID (a-k), per book. METHOD: trade-level REPLAY on the exact trade lists with 1-second tape paths (code/ex_stop/: lib.py, replay.py, grid.py, filt.py, feat.py, study.py); identity with every rule OFF = the engine's own result to the cent (income, every trade). Layers are frozen (no second-order effect of a changed trade on a later trade's lot size, stack cap, same-side governor or day halt); market exits fill at the second's close, stop-type exits at their level plus 0.5 pt; the live give-back lock stays as it ran (its arm distance is not re-scaled when a stop is tightened, so the tighter-stop rows are, if anything, flattering). All numbers per BOOK ALONE, 37 months, in-sample unless HELD-OUT; 'equal income' = lots x (base income / row income), linear. HELD-OUT = pick the setting with the lowest DD and income >= 85% of base on 3 of the 5 periods P0-P4, read on the other 2 (10 splits); 'FIXED' = the setting read unchanged on all 10 two-period windows; walk-forward better share = the fixed rule vs base on rolling 2-week periods from 2024-04 (bar 58%).
ENGINE HOOKS per idea: (a) tighter stop = events stop_pts (rebuild events) - no hook change; (b) cutat / spd = ir_mgr / ls_mgr keys cutat [N min, x R], spd [secs, R] (exact hook exists); (c) stuck [N, x R] (exists; my NFT rule is 'best < y points', replay only); (d) struct = ir_mgr key struct (exists; mine uses different swing definitions, replay only); (e) ATR stop: no hook (replay); (f) scale-out part [f_R, share] in ir_mgr (exists, for >= 2 lots); scale-in: NO hook (readd only after a part) - replay only; (g) tighten / peaklock / trail exist (G, TR, BE keys); steps below the arm distance: replay only; (h) entry filters: events filters (ir_build trend / vol) - features here are replay only; (i) flow / VWAP exits: feeds exist in dx_algo (flow1s, inst1s) but no manager - replay only; (j) dcap / cool / kmax / dlcap = dx_algo_ir entry keys (exists, exact rerun below); (k) stop-and-reverse: no hook (replay); a standing hedge book is EX-REGIME's.

### 2.NYFIB
#### NYFIB base (replay identity = exact): income +1054k, max DD 109.4k, worst week -48.7k, worst day -31.4k, full-size losers 471

**a. tighter fixed stop (+RE = one re-entry on reclaim of the entry price within 45 min with the same stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| a:S100 | +814k | 101.4k | -53.9k | -25.1k | 18 | 607 | -23% / -7% / -5.3k | 131.2k (+20%) / -69.8k |
| a:S100+RE | +798k | 104.9k | -51.8k | -26.6k | 43 | 607 | -24% / -4% / -3.2k | 138.5k (+27%) / -68.5k |
| a:S90 | +635k | 116.9k | -58.0k | -25.0k | 9 | 723 | -40% / +7% / -9.3k | 194.1k (+77%) / -96.3k |
| a:S90+RE | +686k | 130.5k | -68.4k | -32.8k | 48 | 723 | -35% / +19% / -19.7k | 200.4k (+83%) / -105.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change +0.0%, mean income change +0.0%, mean worst-week change +0.0k; picks: ['BASE']. Best in-sample row of the family a:S100: walk-forward better share (fixed rule, 2-week periods, bar 58%) 61%.

**b. early loss cut by time and depth (CUT N min @ x of the stop) and speed (SPD M min @ y of the stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| b:CUT45@0.25 | +1022k | 88.4k | -53.2k | -31.4k | 392 | 280 | -3% / -19% / -4.5k | 91.1k (-17%) / -54.8k |
| b:CUT60@0.5 | +1092k | 99.8k | -48.7k | -31.4k | 435 | 97 | +4% / -9% / +0.0k | 96.3k (-12%) / -47.0k |
| b:CUT15@0.67 | +1037k | 97.2k | -48.5k | -31.4k | 419 | 73 | -2% / -11% / +0.1k | 98.9k (-10%) / -49.4k |
| b:CUT45@0.33 | +997k | 93.7k | -48.7k | -31.4k | 401 | 223 | -5% / -14% / +0.0k | 99.1k (-9%) / -51.5k |
| b:CUT5@0.67 | +1090k | 102.9k | -44.2k | -31.4k | 437 | 42 | +3% / -6% / +4.5k | 99.5k (-9%) / -42.7k |
| b:CUT60@0.25 | +1026k | 100.3k | -54.4k | -31.4k | 421 | 218 | -3% / -8% / -5.8k | 103.0k (-6%) / -55.9k |
| b:CUT60@0.67 | +1071k | 107.6k | -48.7k | -31.4k | 450 | 42 | +2% / -2% / +0.0k | 105.9k (-3%) / -47.9k |
| b:CUT45@0.67 | +1040k | 105.3k | -48.7k | -31.4k | 441 | 55 | -1% / -4% / +0.0k | 106.7k (-2%) / -49.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 1 of 10, mean DD change +17.2%, mean income change -16.0%, mean worst-week change -1.2k; picks: ['b:CUT10@0.25', 'b:CUT3@0.25', 'b:CUT45@0.25']. Best in-sample row of the family b:CUT45@0.25: walk-forward better share (fixed rule, 2-week periods, bar 58%) 54%.

**c. no-follow-through exit (NFT N min + y pts never reached; uw = only if under water)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| c:NFT45+30uw | +1019k | 92.9k | -53.2k | -31.4k | 390 | 429 | -3% / -15% / -4.5k | 96.1k (-12%) / -55.0k |
| c:NFT45+20uw | +1095k | 103.0k | -53.2k | -31.4k | 414 | 308 | +4% / -6% / -4.5k | 99.1k (-9%) / -51.2k |
| c:NFT45+20 | +1092k | 103.0k | -53.2k | -31.4k | 413 | 326 | +4% / -6% / -4.5k | 99.5k (-9%) / -51.3k |
| c:NFT60+20uw | +1095k | 103.7k | -54.4k | -31.4k | 438 | 211 | +4% / -5% / -5.8k | 99.8k (-9%) / -52.4k |
| c:NFT60+20 | +1090k | 103.7k | -54.4k | -31.4k | 438 | 226 | +3% / -5% / -5.8k | 100.3k (-8%) / -52.6k |
| c:NFT45+30 | +974k | 95.4k | -53.2k | -31.4k | 389 | 502 | -8% / -13% / -4.5k | 103.2k (-6%) / -57.5k |
| c:NFT60+30uw | +1012k | 101.0k | -54.4k | -31.4k | 425 | 299 | -4% / -8% / -5.8k | 105.3k (-4%) / -56.7k |
| c:NFT60+30 | +991k | 100.2k | -54.4k | -31.4k | 425 | 353 | -6% / -8% / -5.8k | 106.6k (-3%) / -57.9k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 2 of 10, mean DD change +11.4%, mean income change -10.5%, mean worst-week change +3.8k; picks: ['c:NFT15+10', 'c:NFT15+20uw', 'c:NFT15+30uw', 'c:NFT45+10']. Best in-sample row of the family c:NFT45+30uw: walk-forward better share (fixed rule, 2-week periods, bar 58%) 60%.

**d. structure stop (SW L = last L-minute swing + 5 pts, floor 30, cap = book stop; x1.25 = 25% beyond; close = 1-min close confirmation)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| d:SW60x1.25 | +906k | 91.5k | -48.8k | -31.4k | 350 | 312 | -14% / -16% / -0.2k | 106.5k (-3%) / -56.8k |
| d:SW60-close | +924k | 113.3k | -48.8k | -31.4k | 337 | 0 | -12% / +4% / -0.1k | 129.2k (+18%) / -55.6k |
| d:SW30x1.25 | +819k | 101.8k | -44.9k | -31.4k | 322 | 417 | -22% / -7% / +3.8k | 131.0k (+20%) / -57.8k |
| d:SW60 | +883k | 109.7k | -45.3k | -31.4k | 318 | 416 | -16% / +0% / +3.4k | 131.0k (+20%) / -54.1k |
| d:SW30 | +786k | 100.7k | -42.2k | -31.4k | 270 | 556 | -25% / -8% / +6.5k | 135.0k (+23%) / -56.5k |
| d:SW15-close | +794k | 102.9k | -51.9k | -31.4k | 227 | 0 | -25% / -6% / -3.2k | 136.7k (+25%) / -68.9k |
| d:SW30-close | +822k | 108.0k | -45.9k | -31.4k | 299 | 0 | -22% / -1% / +2.8k | 138.5k (+27%) / -58.8k |
| d:SW10-close | +643k | 91.7k | -51.1k | -31.4k | 175 | 0 | -39% / -16% / -2.5k | 150.3k (+37%) / -83.8k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 3 of 10, mean DD change +5.2%, mean income change -18.6%, mean worst-week change +2.7k; picks: ['BASE', 'd:SW15', 'd:SW60', 'd:SW60-close', 'd:SW60x1.25']. Best in-sample row of the family d:SW60x1.25: walk-forward better share (fixed rule, 2-week periods, bar 58%) 63%.

**e. volatility stop (k x 14-bar ATR of 1-min / 5-min bars, floor 20, cap stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| e:ATR1x6 | +1006k | 102.6k | -48.0k | -31.4k | 365 | 251 | -5% / -6% / +0.6k | 107.4k (-2%) / -50.3k |
| e:ATR5x5 | +1004k | 103.1k | -48.7k | -31.4k | 429 | 100 | -5% / -6% / +0.0k | 108.2k (-1%) / -51.1k |
| e:ATR5x4 | +1045k | 109.0k | -48.4k | -31.4k | 394 | 173 | -1% / -0% / +0.3k | 109.9k (+0%) / -48.8k |
| e:ATR1x10 | +1048k | 109.7k | -48.7k | -31.4k | 457 | 32 | -1% / +0% / +0.0k | 110.3k (+1%) / -49.0k |
| e:ATR1x8 | +989k | 107.4k | -49.6k | -31.4k | 423 | 103 | -6% / -2% / -1.0k | 114.4k (+5%) / -52.9k |
| e:ATR5x3 | +964k | 141.5k | -61.3k | -31.4k | 322 | 341 | -9% / +29% / -12.7k | 154.7k (+41%) / -67.1k |
| e:ATR1x4 | +696k | 112.2k | -57.6k | -31.4k | 198 | 672 | -34% / +3% / -8.9k | 170.1k (+55%) / -87.3k |
| e:ATR5x2 | +671k | 118.2k | -50.2k | -31.4k | 183 | 726 | -36% / +8% / -1.5k | 185.6k (+70%) / -78.8k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +9.4%, mean income change -6.1%, mean worst-week change -0.9k; picks: ['e:ATR1x10', 'e:ATR1x8', 'e:ATR5x4']. Best in-sample row of the family e:ATR1x6: walk-forward better share (fixed rule, 2-week periods, bar 58%) 48%.

**f. scale-in (SIN f0@+y: fraction f0 at entry, rest when +y pts reached) and scale-out (SOUT g@-L: fraction g sold at -L pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| f:SIN0.34@+20 | +705k | 58.4k | -30.9k | -32.0k | 152 | 0 | -33% / -47% / +17.7k | 87.3k (-20%) / -46.2k |
| f:SIN0.5@+20 | +790k | 70.8k | -32.6k | -31.2k | 150 | 0 | -25% / -35% / +16.0k | 94.5k (-14%) / -43.5k |
| f:SOUT0.33@-60 | +890k | 92.9k | -42.8k | -24.9k | 1 | 0 | -16% / -15% / +5.9k | 110.0k (+1%) / -50.7k |
| f:SIN0.5@+10 | +891k | 94.4k | -35.9k | -30.0k | 297 | 0 | -15% / -14% / +12.8k | 111.7k (+2%) / -42.4k |
| f:SOUT0.33@-40 | +854k | 91.2k | -37.7k | -28.0k | 0 | 0 | -19% / -17% / +11.0k | 112.6k (+3%) / -46.6k |
| f:SIN0.34@+10 | +839k | 90.5k | -39.6k | -30.4k | 299 | 0 | -20% / -17% / +9.1k | 113.7k (+4%) / -49.7k |
| f:SOUT0.5@-40 | +750k | 82.0k | -32.1k | -26.3k | 0 | 0 | -29% / -25% / +16.6k | 115.2k (+5%) / -45.1k |
| f:SOUT0.5@-60 | +805k | 89.0k | -39.8k | -23.1k | 0 | 0 | -24% / -19% / +8.9k | 116.5k (+6%) / -52.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change -16.6%, mean income change -21.3%, mean worst-week change +9.3k; picks: ['BASE', 'f:SIN0.34@+10', 'f:SIN0.5@+10', 'f:SIN0.5@+20', 'f:SOUT0.33@-40', 'f:SOUT0.33@-60', 'f:SOUT0.5@-40']. Best in-sample row of the family f:SIN0.34@+20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 82%.

**g. break-even / stop-tightening steps (BE+y>z: after +y pts the stop moves to entry+z pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| g:BE+40>0 | +1054k | 109.4k | -48.7k | -31.4k | 471 | 0 | +0% / +0% / +0.0k | 109.4k (+0%) / -48.7k |
| g:BE+40>10 | +1054k | 109.4k | -48.7k | -31.4k | 471 | 0 | +0% / +0% / +0.0k | 109.4k (+0%) / -48.7k |
| g:BE+50>20 | +1054k | 109.4k | -48.7k | -31.4k | 471 | 0 | +0% / +0% / +0.0k | 109.4k (+0%) / -48.7k |
| g:BE+60>20 | +1054k | 109.4k | -48.7k | -31.4k | 471 | 0 | +0% / +0% / +0.0k | 109.4k (+0%) / -48.7k |
| g:BE+60>30 | +1054k | 109.4k | -48.7k | -31.4k | 471 | 0 | +0% / +0% / +0.0k | 109.4k (+0%) / -48.7k |
| g:BE2 30>-60,50>0 | +925k | 101.2k | -48.5k | -33.0k | 424 | 0 | -12% / -7% / +0.1k | 115.3k (+5%) / -55.3k |
| g:BE+20>-60 | +779k | 95.9k | -48.5k | -33.0k | 328 | 0 | -26% / -12% / +0.1k | 129.9k (+19%) / -65.7k |
| g:BE2 20>-60,40>0 | +779k | 95.9k | -48.5k | -33.0k | 328 | 0 | -26% / -12% / +0.1k | 129.9k (+19%) / -65.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 4 of 10, mean DD change +7.4%, mean income change -11.5%, mean worst-week change -2.6k; picks: ['g:BE+40>0', 'g:BE2 30>-60,50>0']. Best in-sample row of the family g:BE+40>0: walk-forward better share (fixed rule, 2-week periods, bar 58%) 0%.

**h. entry filters on the full-stop trades (veto = skip, half = half size), thresholds from the whole sample (in-sample)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| h:pos<=0.2[veto] | +1141k | 89.4k | -50.6k | -32.2k | 437 | 177 | +8% / -18% / -1.9k | 82.5k (-25%) / -46.7k |
| h:dnfull>=1[veto] | +1030k | 84.6k | -48.5k | -22.0k | 320 | 1016 | -2% / -23% / +0.1k | 86.6k (-21%) / -49.7k |
| h:lo60<=21.8[veto] | +1187k | 101.6k | -50.6k | -31.4k | 440 | 177 | +13% / -7% / -1.9k | 90.2k (-18%) / -44.9k |
| h:lo2>=24.18[veto] | +951k | 82.8k | -33.0k | -28.8k | 264 | 1061 | -10% / -24% / +15.7k | 91.8k (-16%) / -36.5k |
| h:same30>=1[half] | +862k | 75.7k | -43.9k | -28.8k | 469 | 1732 | -18% / -31% / +4.8k | 92.6k (-15%) / -53.6k |
| h:pos<=0.2[half] | +1098k | 97.2k | -49.6k | -31.4k | 469 | 177 | +4% / -11% / -0.9k | 93.4k (-15%) / -47.6k |
| h:lo1>=7.88[veto] | +920k | 81.9k | -34.6k | -28.8k | 272 | 1061 | -13% / -25% / +14.1k | 93.9k (-14%) / -39.6k |
| h:dnfull>=1[half] | +1042k | 93.1k | -48.5k | -22.0k | 469 | 1016 | -1% / -15% / +0.1k | 94.2k (-14%) / -49.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change -7.9%, mean income change -22.1%, mean worst-week change +5.3k; picks: ['dayrng>=70%/veto', 'dntr>=70%/veto', 'lo2>=70%/veto', 'prevnet>=80%/half', 'to_ext>=70%/veto', 'to_ext>=80%/veto']. Best in-sample row of the family h:pos<=0.2[veto]: walk-forward better share (fixed rule, 2-week periods, bar 58%) 33%.

**i. landscape exit (FLW = adverse order-flow flag in n of the last W seconds while open loss >= x; VWAP-m = close m pts beyond the session VWAP against the trade while open loss >= x)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| i:FLWadv_speed_15/30>=15&-20 | +1105k | 101.6k | -48.7k | -31.4k | 459 | 0 | +5% / -7% / +0.0k | 96.9k (-11%) / -46.4k |
| i:FLWadv_speed_15/30>=15&-40 | +1100k | 101.6k | -48.7k | -31.4k | 459 | 0 | +4% / -7% / +0.0k | 97.4k (-11%) / -46.7k |
| i:FLWadv_delta_15/30>=15&-20 | +1051k | 102.6k | -48.7k | -31.4k | 466 | 0 | -0% / -6% / +0.0k | 102.8k (-6%) / -48.8k |
| i:FLWadv_book_15/30>=15&-20 | +1022k | 101.9k | -58.8k | -31.4k | 441 | 0 | -3% / -7% / -10.2k | 105.1k (-4%) / -60.7k |
| i:FLWadv_delta_15/30>=15&-40 | +1036k | 104.0k | -48.7k | -31.4k | 469 | 0 | -2% / -5% / +0.0k | 105.8k (-3%) / -49.5k |
| i:FLWadv_book_30/60>=30&-30 | +1068k | 109.4k | -48.5k | -31.4k | 467 | 0 | +1% / +0% / +0.1k | 108.0k (-1%) / -47.9k |
| i:FLWadv_book_30/60>=30&-60 | +1066k | 109.4k | -48.5k | -31.4k | 467 | 0 | +1% / +0% / +0.1k | 108.1k (-1%) / -48.0k |
| i:FLWadv_speed_30/60>=30&-30 | +1059k | 109.4k | -48.7k | -31.4k | 470 | 0 | +0% / +0% / +0.0k | 108.9k (-0%) / -48.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +4.6%, mean income change -5.1%, mean worst-week change +2.5k; picks: ['i:FLWadv_book_30/60>=30&-30', 'i:FLWadv_delta_30/60>=30&-30', 'i:FLWadv_wall_15/30>=15&-20', 'i:VWAP-5&-60']. Best in-sample row of the family i:FLWadv_speed_15/30>=15&-20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 13%.

**j. size / pause rules after a full stop; per-day cap on full stops**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| j:PAUSE120 | +1031k | 84.6k | -48.5k | -22.0k | 320 | 1012 | -2% / -23% / +0.1k | 86.5k (-21%) / -49.6k |
| j:DAYCAP1 | +1030k | 84.6k | -48.5k | -22.0k | 320 | 1016 | -2% / -23% / +0.1k | 86.6k (-21%) / -49.7k |
| j:DAYLOSS-3R | +1054k | 109.4k | -48.7k | -31.4k | 469 | 1 | -0% / +0% / +0.0k | 109.5k (+0%) / -48.7k |
| j:DAYLOSS-1.5R | +1072k | 113.1k | -53.7k | -28.3k | 450 | 146 | +2% / +3% / -5.1k | 111.2k (+2%) / -52.8k |
| j:HALF-next1 | +980k | 104.4k | -50.3k | -29.2k | 469 | 469 | -7% / -5% / -1.6k | 112.3k (+3%) / -54.1k |
| j:DAYCAP3 | +1019k | 109.4k | -48.7k | -30.7k | 457 | 89 | -3% / +0% / +0.0k | 113.1k (+3%) / -50.3k |
| j:HALF-next3 | +904k | 98.9k | -45.4k | -22.0k | 469 | 1220 | -14% / -10% / +3.2k | 115.4k (+5%) / -53.0k |
| j:PAUSE15 | +1027k | 113.3k | -57.5k | -28.8k | 379 | 545 | -3% / +4% / -8.9k | 116.3k (+6%) / -59.0k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 8 of 10, mean DD change -5.9%, mean income change -6.5%, mean worst-week change +1.2k; picks: ['j:HALF-next3', 'j:PAUSE120', 'j:PAUSE15']. Best in-sample row of the family j:PAUSE120: walk-forward better share (fixed rule, 2-week periods, bar 58%) 70%.

**k. stop-and-reverse hedge after a full stop (opposite side at the stop-out, stop s, target t, within M min, fraction x of the lots)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| k:REV s40 t30 60m x0.5 | +1052k | 101.7k | -54.6k | -32.6k | 469 | 469 | -0% / -7% / -5.9k | 101.9k (-7%) / -54.7k |
| k:REV s30 t30 60m x1 | +1058k | 104.0k | -56.3k | -33.3k | 469 | 469 | +0% / -5% / -7.6k | 103.5k (-5%) / -56.1k |
| k:REV s40 t30 60m x1 | +1049k | 104.1k | -60.5k | -35.7k | 469 | 469 | -0% / -5% / -11.8k | 104.6k (-4%) / -60.8k |
| k:REV s30 t30 60m x0.5 | +1056k | 106.7k | -52.5k | -31.7k | 469 | 469 | +0% / -2% / -3.8k | 106.5k (-3%) / -52.4k |
| k:REV s20 t30 30m x1 | +1026k | 103.7k | -52.1k | -32.9k | 469 | 469 | -3% / -5% / -3.4k | 106.5k (-3%) / -53.5k |
| k:REV s40 t30 30m x1 | +1030k | 104.4k | -60.5k | -35.7k | 469 | 469 | -2% / -5% / -11.8k | 106.8k (-2%) / -61.9k |
| k:REV s20 t30 60m x1 | +1025k | 104.6k | -52.1k | -32.9k | 469 | 469 | -3% / -4% / -3.4k | 107.5k (-2%) / -53.6k |
| k:REV s60 t80 60m x1 | +1185k | 121.4k | -59.7k | -41.8k | 469 | 469 | +12% / +11% / -11.0k | 108.0k (-1%) / -53.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 3 of 10, mean DD change +5.2%, mean income change -1.6%, mean worst-week change -4.0k; picks: ['k:REV s20 t30 30m x1', 'k:REV s30 t80 30m x1', 'k:REV s40 t60 30m x0.5']. Best in-sample row of the family k:REV s40 t30 60m x0.5: walk-forward better share (fixed rule, 2-week periods, bar 58%) 55%.

### 2.NMC01
#### NMC01 base (replay identity = exact): income +198k, max DD 11.7k, worst week -6.1k, worst day -4.8k, full-size losers 67

**a. tighter fixed stop (+RE = one re-entry on reclaim of the entry price within 45 min with the same stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| a:S90+RE | +157k | 10.4k | -5.7k | -5.9k | 10 | 123 | -21% / -11% / +0.4k | 13.1k (+12%) / -7.2k |
| a:S100+RE | +165k | 11.1k | -6.5k | -4.0k | 5 | 107 | -17% / -5% / -0.4k | 13.3k (+13%) / -7.8k |
| a:S100 | +156k | 10.5k | -6.0k | -4.0k | 0 | 107 | -21% / -10% / +0.1k | 13.3k (+14%) / -7.7k |
| a:S90 | +151k | 10.4k | -5.5k | -3.6k | 0 | 123 | -23% / -11% / +0.6k | 13.7k (+17%) / -7.2k |
| a:S80+RE | +142k | 10.3k | -4.9k | -6.4k | 12 | 152 | -28% / -12% / +1.2k | 14.4k (+23%) / -6.9k |
| a:S60+RE | +115k | 11.8k | -4.6k | -7.3k | 31 | 198 | -42% / +1% / +1.5k | 20.3k (+73%) / -7.8k |
| a:S80 | +119k | 16.3k | -6.9k | -8.1k | 0 | 152 | -40% / +40% / -0.8k | 27.1k (+131%) / -11.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -5.4%, mean income change -14.0%, mean worst-week change -0.2k; picks: ['BASE', 'a:S100+RE', 'a:S90', 'a:S90+RE']. Best in-sample row of the family a:S90+RE: walk-forward better share (fixed rule, 2-week periods, bar 58%) 42%.

**b. early loss cut by time and depth (CUT N min @ x of the stop) and speed (SPD M min @ y of the stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| b:CUT30@0.33 | +200k | 10.6k | -5.1k | -4.8k | 44 | 56 | +1% / -10% / +1.0k | 10.5k (-10%) / -5.0k |
| b:CUT30@0.5 | +198k | 10.6k | -5.1k | -4.8k | 54 | 25 | +0% / -10% / +1.0k | 10.6k (-10%) / -5.1k |
| b:CUT45@0.5 | +195k | 10.9k | -4.8k | -4.8k | 53 | 27 | -1% / -7% / +1.3k | 11.0k (-6%) / -4.8k |
| b:CUT60@0.67 | +191k | 10.6k | -6.1k | -4.8k | 64 | 8 | -4% / -9% / +0.0k | 11.0k (-6%) / -6.3k |
| b:CUT3@0.25 | +188k | 10.5k | -6.7k | -5.3k | 39 | 66 | -5% / -10% / -0.6k | 11.1k (-5%) / -7.1k |
| b:CUT3@0.33 | +200k | 11.6k | -6.1k | -4.8k | 47 | 39 | +1% / -1% / +0.0k | 11.5k (-2%) / -6.0k |
| b:CUT20@0.5 | +201k | 11.7k | -6.1k | -4.8k | 48 | 30 | +2% / +0% / +0.0k | 11.5k (-2%) / -6.0k |
| b:CUT10@0.67 | +201k | 11.7k | -6.1k | -4.8k | 58 | 11 | +1% / +0% / +0.0k | 11.5k (-1%) / -6.0k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -0.4%, mean income change -10.3%, mean worst-week change -0.1k; picks: ['b:CUT15@0.5', 'b:CUT20@0.25', 'b:CUT20@0.33', 'b:CUT3@0.25', 'b:CUT3@0.33', 'b:SPD5@0.33']. Best in-sample row of the family b:CUT30@0.33: walk-forward better share (fixed rule, 2-week periods, bar 58%) 28%.

**c. no-follow-through exit (NFT N min + y pts never reached; uw = only if under water)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| c:NFT15+5uw | +199k | 10.6k | -6.1k | -4.8k | 52 | 46 | +1% / -10% / +0.0k | 10.5k (-10%) / -6.1k |
| c:NFT15+5 | +196k | 10.6k | -6.1k | -4.8k | 52 | 48 | -1% / -10% / +0.0k | 10.7k (-9%) / -6.1k |
| c:NFT20+5 | +196k | 10.6k | -6.1k | -4.8k | 54 | 39 | -1% / -10% / +0.0k | 10.7k (-9%) / -6.2k |
| c:NFT20+5uw | +196k | 10.6k | -6.1k | -4.8k | 54 | 39 | -1% / -10% / +0.0k | 10.7k (-9%) / -6.2k |
| c:NFT30+5 | +194k | 10.6k | -6.1k | -4.8k | 59 | 28 | -2% / -10% / +0.0k | 10.8k (-8%) / -6.2k |
| c:NFT30+5uw | +194k | 10.6k | -6.1k | -4.8k | 59 | 28 | -2% / -10% / +0.0k | 10.8k (-8%) / -6.2k |
| c:NFT45+5 | +194k | 10.6k | -6.1k | -4.8k | 63 | 17 | -2% / -9% / +0.0k | 10.8k (-7%) / -6.2k |
| c:NFT45+5uw | +194k | 10.6k | -6.1k | -4.8k | 63 | 17 | -2% / -9% / +0.0k | 10.8k (-7%) / -6.2k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -13.6%, mean income change -19.6%, mean worst-week change +0.6k; picks: ['c:NFT10+5', 'c:NFT15+5', 'c:NFT20+20', 'c:NFT20+20uw', 'c:NFT20+30']. Best in-sample row of the family c:NFT15+5uw: walk-forward better share (fixed rule, 2-week periods, bar 58%) 15%.

**d. structure stop (SW L = last L-minute swing + 5 pts, floor 30, cap = book stop; x1.25 = 25% beyond; close = 1-min close confirmation)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| d:SW30-close | +122k | 10.3k | -3.9k | -4.8k | 15 | 0 | -38% / -12% / +2.2k | 16.6k (+42%) / -6.3k |
| d:SW30x1.25 | +120k | 10.6k | -3.9k | -4.8k | 18 | 165 | -39% / -10% / +2.2k | 17.4k (+48%) / -6.4k |
| d:SW60-close | +135k | 12.3k | -3.9k | -4.8k | 20 | 0 | -32% / +5% / +2.2k | 18.1k (+54%) / -5.7k |
| d:SW60x1.25 | +132k | 12.7k | -4.1k | -4.8k | 26 | 138 | -33% / +8% / +2.0k | 19.1k (+63%) / -6.1k |
| d:SW60 | +114k | 13.4k | -6.2k | -4.6k | 14 | 177 | -42% / +15% / -0.1k | 23.3k (+99%) / -10.8k |
| d:SW5-close | +110k | 15.1k | -4.3k | -5.5k | 8 | 0 | -44% / +29% / +1.8k | 27.2k (+133%) / -7.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change +0.0%, mean income change +0.0%, mean worst-week change +0.0k; picks: ['BASE']. Best in-sample row of the family d:SW30-close: walk-forward better share (fixed rule, 2-week periods, bar 58%) 39%.

**e. volatility stop (k x 14-bar ATR of 1-min / 5-min bars, floor 20, cap stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| e:ATR5x5 | +195k | 10.6k | -5.6k | -4.8k | 50 | 46 | -2% / -9% / +0.5k | 10.8k (-8%) / -5.7k |
| e:ATR1x8 | +186k | 11.0k | -5.1k | -4.8k | 48 | 53 | -6% / -6% / +1.0k | 11.8k (+0%) / -5.5k |
| e:ATR1x10 | +194k | 11.7k | -5.6k | -4.8k | 58 | 22 | -2% / +0% / +0.5k | 11.9k (+2%) / -5.7k |
| e:ATR5x4 | +165k | 10.6k | -5.3k | -4.8k | 36 | 82 | -17% / -9% / +0.8k | 12.7k (+9%) / -6.4k |
| e:ATR1x6 | +167k | 10.9k | -4.6k | -4.8k | 33 | 94 | -15% / -7% / +1.5k | 12.9k (+10%) / -5.4k |
| e:ATR5x3 | +138k | 9.5k | -4.8k | -4.8k | 23 | 137 | -30% / -19% / +1.3k | 13.6k (+17%) / -6.8k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -3.8%, mean income change -11.7%, mean worst-week change +0.8k; picks: ['e:ATR1x6', 'e:ATR1x8']. Best in-sample row of the family e:ATR5x5: walk-forward better share (fixed rule, 2-week periods, bar 58%) 21%.

**f. scale-in (SIN f0@+y: fraction f0 at entry, rest when +y pts reached) and scale-out (SOUT g@-L: fraction g sold at -L pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| f:SIN0.5@+40 | +120k | 7.1k | -4.0k | -2.8k | 9 | 0 | -39% / -39% / +2.1k | 11.8k (+0%) / -6.7k |
| f:SIN0.5@+10 | +180k | 10.8k | -6.4k | -5.0k | 42 | 0 | -9% / -8% / -0.3k | 11.9k (+1%) / -7.0k |
| f:SOUT0.33@-60 | +165k | 10.0k | -5.3k | -4.0k | 0 | 0 | -17% / -14% / +0.8k | 12.0k (+3%) / -6.3k |
| f:SIN0.34@+10 | +174k | 10.8k | -6.5k | -5.1k | 43 | 0 | -12% / -8% / -0.4k | 12.2k (+4%) / -7.4k |
| f:SOUT0.33@-80 | +172k | 10.6k | -5.7k | -4.5k | 0 | 0 | -13% / -9% / +0.4k | 12.2k (+4%) / -6.5k |
| f:SOUT0.5@-60 | +148k | 9.2k | -4.9k | -4.4k | 0 | 0 | -25% / -22% / +1.2k | 12.3k (+5%) / -6.5k |
| f:SOUT0.33@-40 | +160k | 10.2k | -4.9k | -3.8k | 0 | 0 | -19% / -13% / +1.2k | 12.6k (+7%) / -6.0k |
| f:SOUT0.5@-80 | +159k | 10.1k | -5.5k | -5.4k | 0 | 0 | -20% / -14% / +0.6k | 12.6k (+8%) / -6.8k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change -8.6%, mean income change -17.4%, mean worst-week change +0.5k; picks: ['f:SIN0.34@+10', 'f:SIN0.34@+20', 'f:SIN0.5@+10', 'f:SIN0.5@+20', 'f:SOUT0.33@-60', 'f:SOUT0.33@-80']. Best in-sample row of the family f:SIN0.5@+40: walk-forward better share (fixed rule, 2-week periods, bar 58%) 78%.

**g. break-even / stop-tightening steps (BE+y>z: after +y pts the stop moves to entry+z pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| g:BE+60>20 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| g:BE+60>30 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| g:BE2 30>-60,50>0 | +189k | 11.6k | -6.1k | -4.8k | 48 | 0 | -5% / -1% / +0.0k | 12.2k (+4%) / -6.4k |
| g:BE+50>20 | +195k | 12.2k | -6.1k | -4.8k | 67 | 0 | -1% / +4% / +0.0k | 12.4k (+6%) / -6.2k |
| g:BE+20>-60 | +155k | 11.3k | -6.4k | -7.6k | 39 | 0 | -22% / -4% / -0.3k | 14.4k (+23%) / -8.1k |
| g:BE3 20>-60,40>-20,60>10 | +149k | 11.3k | -6.4k | -7.6k | 39 | 0 | -24% / -4% / -0.3k | 14.9k (+27%) / -8.4k |
| g:BE+20>-30 | +127k | 10.1k | -5.2k | -6.4k | 39 | 0 | -36% / -14% / +0.9k | 15.7k (+34%) / -8.1k |
| g:BE+30>-30 | +166k | 13.7k | -6.1k | -4.8k | 48 | 0 | -16% / +17% / +0.0k | 16.3k (+39%) / -7.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change -0.7%, mean income change -9.7%, mean worst-week change +0.0k; picks: ['g:BE+30>-30', 'g:BE+40>10', 'g:BE+60>20', 'g:BE2 30>-60,50>0']. Best in-sample row of the family g:BE+60>20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 0%.

**h. entry filters on the full-stop trades (veto = skip, half = half size), thresholds from the whole sample (in-sample)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| h:dntr<=0[half] | +122k | 6.0k | -3.3k | -4.0k | 67 | 472 | -38% / -49% / +2.8k | 9.7k (-17%) / -5.4k |
| h:ret60>=44.75[half] | +159k | 8.1k | -6.1k | -4.8k | 67 | 176 | -20% / -31% / +0.0k | 10.1k (-14%) / -7.6k |
| h:ret15<=-6.95[veto] | +173k | 9.0k | -5.6k | -4.8k | 55 | 117 | -12% / -24% / +0.5k | 10.2k (-13%) / -6.4k |
| h:lo10<=16[half] | +193k | 10.0k | -6.1k | -4.8k | 67 | 31 | -2% / -15% / +0.0k | 10.2k (-12%) / -6.3k |
| h:lo10<=16[veto] | +188k | 9.7k | -6.1k | -4.8k | 65 | 31 | -5% / -17% / +0.0k | 10.2k (-12%) / -6.4k |
| h:lastfull<=0[half] | +122k | 6.4k | -4.9k | -4.8k | 67 | 515 | -38% / -45% / +1.2k | 10.4k (-11%) / -8.0k |
| h:dpnl>=0[half] | +110k | 5.9k | -3.0k | -2.4k | 67 | 565 | -44% / -50% / +3.0k | 10.5k (-10%) / -5.5k |
| h:dnfull<=0[half] | +110k | 5.9k | -3.0k | -2.4k | 67 | 566 | -45% / -50% / +3.0k | 10.5k (-10%) / -5.5k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change -20.2%, mean income change -18.5%, mean worst-week change +0.7k; picks: ['ES15<=20%/veto', 'RTY15<=20%/half', 'RTY15<=20%/veto', 'from_opp<=20%/veto', 'hh<=30%/half', 'rng30<=30%/veto', 'vwapd<=20%/half', 'vwapd<=5%/veto']. Best in-sample row of the family h:dntr<=0[half]: walk-forward better share (fixed rule, 2-week periods, bar 58%) 75%.

**i. landscape exit (FLW = adverse order-flow flag in n of the last W seconds while open loss >= x; VWAP-m = close m pts beyond the session VWAP against the trade while open loss >= x)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| i:FLWadv_speed_15/30>=15&-20 | +198k | 11.1k | -6.1k | -4.8k | 65 | 0 | +0% / -5% / +0.0k | 11.1k (-5%) / -6.1k |
| i:FLWadv_book_15/30>=15&-20 | +181k | 10.6k | -5.0k | -4.8k | 53 | 0 | -8% / -9% / +1.1k | 11.6k (-1%) / -5.5k |
| i:FLWadv_speed_15/30>=15&-40 | +198k | 11.6k | -6.1k | -4.8k | 65 | 0 | -0% / -1% / +0.0k | 11.6k (-1%) / -6.1k |
| i:FLWadv_delta_15/30>=15&-40 | +198k | 11.7k | -6.1k | -4.8k | 64 | 0 | +0% / +0% / +0.0k | 11.7k (-0%) / -6.1k |
| i:FLWadv_speed_30/60>=30&-60 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (-0%) / -6.1k |
| i:FLWadv_delta_30/60>=30&-30 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| i:FLWadv_delta_30/60>=30&-60 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| i:FLWadv_wall_30/60>=30&-30 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -13.9%, mean income change -13.1%, mean worst-week change +0.9k; picks: ['i:FLWadv_book_15/30>=15&-20', 'i:FLWadv_delta_15/30>=15&-20', 'i:VWAP-5&-20', 'i:VWAP-5&-60']. Best in-sample row of the family i:FLWadv_speed_15/30>=15&-20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 3%.

**j. size / pause rules after a full stop; per-day cap on full stops**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| j:DAYCAP2 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| j:DAYCAP3 | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| j:DAYLOSS-2R | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| j:DAYLOSS-3R | +198k | 11.7k | -6.1k | -4.8k | 67 | 0 | +0% / +0% / +0.0k | 11.7k (+0%) / -6.1k |
| j:DAYLOSS-1R | +196k | 11.7k | -6.1k | -4.8k | 67 | 3 | -1% / +0% / +0.0k | 11.8k (+1%) / -6.2k |
| j:DAYLOSS-1.5R | +195k | 11.7k | -6.1k | -4.8k | 67 | 1 | -1% / +0% / +0.0k | 11.9k (+1%) / -6.2k |
| j:SAMESIDE-skip30m | +192k | 11.7k | -6.1k | -4.8k | 67 | 4 | -3% / +0% / +0.0k | 12.1k (+3%) / -6.3k |
| j:SAMESIDE-skip60m | +192k | 11.7k | -6.1k | -4.8k | 67 | 4 | -3% / +0% / +0.0k | 12.1k (+3%) / -6.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change -12.3%, mean income change -13.0%, mean worst-week change +0.9k; picks: ['j:HALF-next1', 'j:HALF-next2']. Best in-sample row of the family j:DAYCAP2: walk-forward better share (fixed rule, 2-week periods, bar 58%) 0%.

**k. stop-and-reverse hedge after a full stop (opposite side at the stop-out, stop s, target t, within M min, fraction x of the lots)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| k:REV s40 t30 60m x1 | +198k | 10.1k | -6.2k | -6.5k | 67 | 67 | -0% / -14% / -0.1k | 10.1k (-14%) / -6.2k |
| k:REV s40 t40 30m x1 | +201k | 10.4k | -6.2k | -6.5k | 67 | 67 | +1% / -11% / -0.1k | 10.2k (-13%) / -6.2k |
| k:REV s40 t40 60m x1 | +200k | 10.7k | -6.2k | -6.5k | 67 | 67 | +1% / -9% / -0.1k | 10.6k (-10%) / -6.2k |
| k:REV s30 t40 30m x1 | +200k | 10.8k | -6.1k | -6.1k | 67 | 67 | +1% / -8% / +0.0k | 10.6k (-9%) / -6.0k |
| k:REV s40 t20 60m x1 | +199k | 10.7k | -6.2k | -6.5k | 67 | 67 | +0% / -9% / -0.1k | 10.6k (-9%) / -6.2k |
| k:REV s30 t40 60m x1 | +200k | 10.8k | -6.2k | -6.1k | 67 | 67 | +1% / -8% / -0.1k | 10.7k (-9%) / -6.1k |
| k:REV s40 t30 60m x0.5 | +198k | 10.8k | -5.8k | -5.6k | 67 | 67 | -0% / -7% / +0.3k | 10.8k (-7%) / -5.8k |
| k:REV s40 t30 30m x1 | +196k | 10.8k | -6.2k | -6.5k | 67 | 67 | -1% / -8% / -0.1k | 10.9k (-7%) / -6.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 3 of 10, mean DD change +0.8%, mean income change -2.7%, mean worst-week change -0.5k; picks: ['k:REV s20 t40 30m x1', 'k:REV s20 t80 30m x0.5', 'k:REV s30 t60 30m x0.5', 'k:REV s30 t80 30m x0.5', 'k:REV s40 t20 30m x1']. Best in-sample row of the family k:REV s40 t30 60m x1: walk-forward better share (fixed rule, 2-week periods, bar 58%) 37%.

### 2.LNC08
#### LNC08 base (replay identity = exact): income +83k, max DD 13.8k, worst week -4.7k, worst day -7.0k, full-size losers 46

**a. tighter fixed stop (+RE = one re-entry on reclaim of the entry price within 45 min with the same stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| a:S80+RE | +66k | 12.5k | -4.9k | -4.7k | 5 | 95 | -21% / -10% / -0.3k | 15.9k (+15%) / -6.3k |
| a:S100+RE | +72k | 13.7k | -5.7k | -5.1k | 1 | 67 | -14% / -1% / -1.1k | 16.0k (+16%) / -6.7k |
| a:S90+RE | +66k | 12.7k | -5.3k | -5.9k | 3 | 81 | -21% / -8% / -0.7k | 16.2k (+17%) / -6.8k |
| a:S100 | +67k | 13.7k | -5.7k | -5.1k | 1 | 67 | -20% / -1% / -1.1k | 17.1k (+24%) / -7.2k |
| a:S80 | +67k | 13.9k | -4.9k | -3.2k | 0 | 95 | -19% / +0% / -0.3k | 17.2k (+24%) / -6.1k |
| a:S90 | +62k | 15.5k | -5.3k | -4.1k | 0 | 81 | -25% / +12% / -0.7k | 20.8k (+50%) / -7.1k |
| a:S60+RE | +51k | 15.1k | -5.4k | -3.5k | 6 | 153 | -39% / +9% / -0.7k | 25.0k (+80%) / -8.9k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change +29.5%, mean income change -17.0%, mean worst-week change -0.6k; picks: ['BASE', 'a:S100+RE', 'a:S60+RE', 'a:S80', 'a:S80+RE']. Best in-sample row of the family a:S80+RE: walk-forward better share (fixed rule, 2-week periods, bar 58%) 27%.

**b. early loss cut by time and depth (CUT N min @ x of the stop) and speed (SPD M min @ y of the stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| b:CUT45@0.33 | +89k | 13.8k | -4.7k | -7.0k | 31 | 30 | +7% / +0% / +0.0k | 12.9k (-6%) / -4.4k |
| b:CUT60@0.67 | +85k | 13.8k | -4.7k | -7.0k | 43 | 3 | +2% / +0% / +0.0k | 13.6k (-2%) / -4.6k |
| b:SPD3@0.33 | +84k | 13.8k | -4.7k | -4.8k | 40 | 10 | +1% / +0% / +0.0k | 13.7k (-1%) / -4.6k |
| b:CUT45@0.5 | +84k | 13.8k | -4.7k | -7.0k | 40 | 11 | +0% / +0% / +0.0k | 13.8k (-0%) / -4.7k |
| b:CUT3@0.67 | +83k | 13.8k | -4.7k | -7.0k | 46 | 0 | +0% / +0% / +0.0k | 13.8k (+0%) / -4.7k |
| b:CUT5@0.33 | +83k | 13.8k | -4.7k | -4.8k | 42 | 6 | -0% / +0% / +0.0k | 13.9k (+0%) / -4.7k |
| b:CUT30@0.67 | +83k | 13.8k | -4.7k | -7.0k | 43 | 4 | -0% / +0% / +0.0k | 13.9k (+0%) / -4.7k |
| b:SPD5@0.33 | +83k | 13.8k | -4.7k | -4.8k | 40 | 12 | -0% / +0% / +0.0k | 13.9k (+0%) / -4.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +7.5%, mean income change -10.8%, mean worst-week change +0.0k; picks: ['b:CUT3@0.25', 'b:CUT3@0.67', 'b:CUT45@0.25', 'b:CUT60@0.25', 'b:SPD3@0.33', 'b:SPD5@0.33']. Best in-sample row of the family b:CUT45@0.33: walk-forward better share (fixed rule, 2-week periods, bar 58%) 21%.

**c. no-follow-through exit (NFT N min + y pts never reached; uw = only if under water)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| c:NFT60+20uw | +63k | 10.5k | -4.1k | -7.0k | 25 | 165 | -24% / -24% / +0.6k | 13.8k (-0%) / -5.3k |
| c:NFT60+30uw | +59k | 10.5k | -4.1k | -7.0k | 23 | 184 | -29% / -24% / +0.6k | 14.7k (+6%) / -5.7k |
| c:NFT60+5 | +69k | 12.4k | -4.7k | -7.0k | 39 | 59 | -17% / -10% / +0.0k | 15.1k (+9%) / -5.7k |
| c:NFT60+5uw | +69k | 13.5k | -4.7k | -7.0k | 39 | 56 | -18% / -3% / +0.0k | 16.3k (+18%) / -5.7k |
| c:NFT60+20 | +49k | 10.7k | -3.1k | -7.0k | 24 | 225 | -41% / -23% / +1.5k | 18.1k (+31%) / -5.3k |
| c:NFT60+10uw | +58k | 12.8k | -4.7k | -7.0k | 38 | 102 | -31% / -8% / +0.0k | 18.4k (+33%) / -6.7k |
| c:NFT45+5 | +63k | 14.4k | -4.7k | -7.0k | 39 | 73 | -24% / +4% / +0.0k | 19.0k (+38%) / -6.2k |
| c:NFT45+5uw | +62k | 14.5k | -4.7k | -7.0k | 39 | 67 | -26% / +5% / +0.0k | 19.5k (+41%) / -6.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change +1.9%, mean income change -14.0%, mean worst-week change +0.1k; picks: ['BASE', 'c:NFT45+5', 'c:NFT60+5', 'c:NFT60+5uw']. Best in-sample row of the family c:NFT60+20uw: walk-forward better share (fixed rule, 2-week periods, bar 58%) 48%.

**d. structure stop (SW L = last L-minute swing + 5 pts, floor 30, cap = book stop; x1.25 = 25% beyond; close = 1-min close confirmation)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| d:SW60x1.25 | +65k | 8.9k | -4.5k | -7.0k | 17 | 154 | -22% / -36% / +0.2k | 11.4k (-18%) / -5.8k |
| d:SW60-close | +55k | 9.5k | -4.3k | -7.0k | 15 | 0 | -34% / -32% / +0.4k | 14.3k (+3%) / -6.4k |
| d:SW60 | +48k | 9.5k | -4.2k | -7.0k | 13 | 182 | -43% / -31% / +0.5k | 16.6k (+20%) / -7.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 10 of 10, mean DD change +0.0%, mean income change +0.0%, mean worst-week change +0.0k; picks: ['BASE']. Best in-sample row of the family d:SW60x1.25: walk-forward better share (fixed rule, 2-week periods, bar 58%) 43%.

**e. volatility stop (k x 14-bar ATR of 1-min / 5-min bars, floor 20, cap stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| e:ATR5x5 | +78k | 9.2k | -4.4k | -7.0k | 21 | 113 | -7% / -33% / +0.3k | 9.9k (-29%) / -4.7k |
| e:ATR5x4 | +74k | 10.4k | -5.8k | -7.0k | 15 | 155 | -11% / -25% / -1.1k | 11.7k (-15%) / -6.5k |
| e:ATR1x10 | +69k | 11.2k | -5.9k | -7.0k | 20 | 138 | -17% / -19% / -1.3k | 13.6k (-2%) / -7.2k |
| e:ATR5x3 | +66k | 12.7k | -4.4k | -7.0k | 6 | 196 | -21% / -8% / +0.3k | 16.2k (+17%) / -5.5k |
| e:ATR1x8 | +66k | 13.9k | -5.3k | -7.0k | 8 | 178 | -20% / +0% / -0.6k | 17.5k (+26%) / -6.6k |
| e:ATR1x6 | +56k | 13.6k | -4.3k | -7.0k | 6 | 220 | -33% / -2% / +0.4k | 20.4k (+48%) / -6.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +20.5%, mean income change -25.4%, mean worst-week change -0.2k; picks: ['BASE', 'e:ATR1x8', 'e:ATR5x3', 'e:ATR5x4', 'e:ATR5x5']. Best in-sample row of the family e:ATR5x5: walk-forward better share (fixed rule, 2-week periods, bar 58%) 36%.

**f. scale-in (SIN f0@+y: fraction f0 at entry, rest when +y pts reached) and scale-out (SOUT g@-L: fraction g sold at -L pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| f:SIN0.34@+20 | +66k | 7.2k | -3.9k | -5.5k | 21 | 0 | -21% / -48% / +0.7k | 9.0k (-35%) / -5.0k |
| f:SIN0.5@+20 | +70k | 8.4k | -3.7k | -5.8k | 21 | 0 | -16% / -39% / +0.9k | 9.9k (-28%) / -4.4k |
| f:SIN0.5@+40 | +57k | 7.7k | -3.9k | -5.4k | 12 | 0 | -32% / -45% / +0.7k | 11.3k (-19%) / -5.8k |
| f:SIN0.5@+30 | +58k | 8.0k | -4.1k | -6.4k | 18 | 0 | -30% / -42% / +0.5k | 11.5k (-17%) / -5.9k |
| f:SIN0.34@+30 | +50k | 7.4k | -4.5k | -6.3k | 18 | 0 | -40% / -47% / +0.2k | 12.3k (-11%) / -7.4k |
| f:SOUT0.33@-80 | +78k | 13.3k | -4.2k | -5.7k | 0 | 0 | -6% / -4% / +0.5k | 14.2k (+2%) / -4.4k |
| f:SOUT0.5@-80 | +75k | 13.0k | -3.9k | -5.0k | 0 | 0 | -10% / -6% / +0.8k | 14.4k (+4%) / -4.3k |
| f:SIN0.34@+40 | +48k | 8.9k | -4.1k | -4.9k | 12 | 0 | -42% / -36% / +0.6k | 15.4k (+11%) / -7.0k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change -3.3%, mean income change -20.3%, mean worst-week change +0.4k; picks: ['f:SIN0.5@+10', 'f:SIN0.5@+20', 'f:SOUT0.33@-40', 'f:SOUT0.33@-60', 'f:SOUT0.33@-80', 'f:SOUT0.5@-80']. Best in-sample row of the family f:SIN0.34@+20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 49%.

**g. break-even / stop-tightening steps (BE+y>z: after +y pts the stop moves to entry+z pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| g:BE+30>-30 | +69k | 14.1k | -4.1k | -4.0k | 30 | 0 | -17% / +2% / +0.6k | 17.0k (+23%) / -4.9k |
| g:BE+60>20 | +73k | 15.5k | -5.1k | -7.0k | 44 | 0 | -13% / +12% / -0.5k | 17.7k (+28%) / -5.9k |
| g:BE+60>30 | +69k | 14.9k | -4.9k | -7.0k | 44 | 0 | -17% / +8% / -0.3k | 18.0k (+30%) / -6.0k |
| g:BE+40>10 | +62k | 13.9k | -4.6k | -4.8k | 35 | 0 | -25% / +0% / +0.1k | 18.5k (+34%) / -6.2k |
| g:BE+50>20 | +67k | 15.7k | -4.1k | -4.8k | 40 | 0 | -19% / +14% / +0.6k | 19.5k (+41%) / -5.0k |
| g:BE+20>-30 | +59k | 14.2k | -4.2k | -4.0k | 27 | 0 | -29% / +3% / +0.4k | 20.1k (+45%) / -6.0k |
| g:BE+40>0 | +64k | 15.4k | -4.8k | -4.8k | 35 | 0 | -23% / +11% / -0.1k | 20.1k (+45%) / -6.3k |
| g:BE+20>-60 | +62k | 17.3k | -4.8k | -4.0k | 27 | 0 | -26% / +25% / -0.2k | 23.3k (+68%) / -6.5k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 4 of 10, mean DD change +35.6%, mean income change -28.4%, mean worst-week change -0.2k; picks: ['BASE', 'g:BE+10>-60', 'g:BE+30>-30', 'g:BE+40>10', 'g:BE+50>20', 'g:BE+60>20', 'g:BE2 30>-60,50>0']. Best in-sample row of the family g:BE+30>-30: walk-forward better share (fixed rule, 2-week periods, bar 58%) 30%.

**h. entry filters on the full-stop trades (veto = skip, half = half size), thresholds from the whole sample (in-sample)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| h:to_ext<=20.2[veto] | +81k | 7.6k | -3.8k | -7.0k | 35 | 149 | -3% / -45% / +0.9k | 7.8k (-44%) / -3.9k |
| h:to_ext<=20.2[half] | +82k | 7.8k | -3.9k | -7.0k | 46 | 149 | -1% / -43% / +0.8k | 7.9k (-43%) / -4.0k |
| h:dayrng<=43.25[veto] | +95k | 9.0k | -4.7k | -7.0k | 43 | 26 | +13% / -35% / +0.0k | 8.0k (-42%) / -4.1k |
| h:pos>=0.87[veto] | +79k | 7.6k | -3.6k | -7.0k | 36 | 100 | -6% / -45% / +1.1k | 8.0k (-42%) / -3.8k |
| h:to_ext<=2.75[veto] | +86k | 9.0k | -3.8k | -7.0k | 40 | 51 | +3% / -35% / +0.9k | 8.7k (-37%) / -3.7k |
| h:to_ext<=0.5[veto] | +85k | 9.0k | -4.0k | -7.0k | 43 | 26 | +2% / -35% / +0.6k | 8.8k (-36%) / -3.9k |
| h:atr5<=8.03[veto] | +85k | 9.0k | -4.7k | -7.0k | 42 | 100 | +1% / -35% / +0.0k | 8.9k (-36%) / -4.6k |
| h:pos>=0.8[veto] | +67k | 7.3k | -3.6k | -6.1k | 32 | 149 | -19% / -47% / +1.1k | 9.0k (-35%) / -4.5k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change -22.7%, mean income change -17.6%, mean worst-week change +0.6k; picks: ['RTY15>=70%/half', 'lo30>=70%/veto', 'pos>=80%/veto', 'ret15>=70%/half', 'ret15>=70%/veto', 'ret15>=80%/veto', 'ret5>=80%/veto', 'rng30>=70%/veto', 'to_ext<=20%/veto']. Best in-sample row of the family h:to_ext<=20.2[veto]: walk-forward better share (fixed rule, 2-week periods, bar 58%) 48%.

**i. landscape exit (FLW = adverse order-flow flag in n of the last W seconds while open loss >= x; VWAP-m = close m pts beyond the session VWAP against the trade while open loss >= x)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| i:FLWadv_speed_15/30>=15&-40 | +91k | 12.7k | -4.7k | -7.0k | 36 | 0 | +9% / -8% / +0.0k | 11.6k (-16%) / -4.3k |
| i:FLWadv_speed_15/30>=15&-20 | +90k | 13.3k | -4.7k | -7.0k | 36 | 0 | +8% / -4% / +0.0k | 12.3k (-11%) / -4.3k |
| i:VWAP-5&-40 | +62k | 9.9k | -5.2k | -5.6k | 33 | 0 | -26% / -28% / -0.6k | 13.3k (-4%) / -7.1k |
| i:VWAP-15&-40 | +62k | 9.9k | -5.2k | -5.6k | 33 | 0 | -26% / -28% / -0.6k | 13.3k (-4%) / -7.1k |
| i:VWAP-30&-40 | +62k | 9.9k | -5.2k | -5.6k | 33 | 0 | -26% / -28% / -0.6k | 13.3k (-4%) / -7.1k |
| i:FLWadv_delta_15/30>=15&-20 | +85k | 13.8k | -4.7k | -5.0k | 45 | 0 | +2% / +0% / +0.0k | 13.5k (-2%) / -4.6k |
| i:FLWadv_delta_15/30>=15&-40 | +85k | 13.8k | -4.7k | -5.5k | 45 | 0 | +2% / +0% / +0.0k | 13.6k (-2%) / -4.6k |
| i:FLWadv_book_15/30>=15&-40 | +88k | 14.6k | -4.7k | -7.0k | 37 | 0 | +5% / +5% / +0.0k | 13.8k (-0%) / -4.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 9 of 10, mean DD change +4.8%, mean income change -10.3%, mean worst-week change -0.1k; picks: ['i:FLWadv_delta_15/30>=15&-20', 'i:FLWadv_wall_15/30>=15&-20', 'i:FLWflow_adv_30/60>=30&-60', 'i:VWAP-5&-40']. Best in-sample row of the family i:FLWadv_speed_15/30>=15&-40: walk-forward better share (fixed rule, 2-week periods, bar 58%) 12%.

**j. size / pause rules after a full stop; per-day cap on full stops**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| j:PAUSE60 | +93k | 13.8k | -5.4k | -4.0k | 39 | 15 | +11% / +0% / -0.8k | 12.4k (-10%) / -4.9k |
| j:PAUSE120 | +92k | 13.8k | -5.4k | -4.0k | 39 | 17 | +10% / +0% / -0.8k | 12.6k (-9%) / -4.9k |
| j:DAYCAP1 | +92k | 13.8k | -4.7k | -2.4k | 38 | 24 | +10% / +0% / -0.1k | 12.6k (-9%) / -4.3k |
| j:PAUSE30 | +92k | 13.8k | -4.7k | -4.8k | 41 | 11 | +10% / +0% / +0.0k | 12.6k (-9%) / -4.3k |
| j:SAMESIDE-skip60m | +89k | 13.8k | -4.7k | -4.8k | 43 | 6 | +6% / +0% / +0.0k | 13.0k (-6%) / -4.4k |
| j:SAMESIDE-skip120m | +89k | 13.8k | -4.7k | -4.8k | 43 | 6 | +6% / +0% / +0.0k | 13.0k (-6%) / -4.4k |
| j:DAYCAP3 | +88k | 13.8k | -4.7k | -4.8k | 44 | 2 | +6% / +0% / +0.0k | 13.1k (-5%) / -4.4k |
| j:PAUSE15 | +88k | 13.8k | -4.7k | -4.8k | 43 | 7 | +5% / +0% / +0.0k | 13.2k (-5%) / -4.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 8 of 10, mean DD change +1.4%, mean income change -3.9%, mean worst-week change -0.5k; picks: ['j:DAYCAP1', 'j:DAYCAP2', 'j:DAYLOSS-1R', 'j:HALF-next2', 'j:HALF-next3', 'j:PAUSE120', 'j:PAUSE60']. Best in-sample row of the family j:PAUSE60: walk-forward better share (fixed rule, 2-week periods, bar 58%) 10%.

**k. stop-and-reverse hedge after a full stop (opposite side at the stop-out, stop s, target t, within M min, fraction x of the lots)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| k:REV s30 t60 60m x1 | +90k | 13.5k | -4.1k | -6.4k | 46 | 46 | +8% / -2% / +0.6k | 12.5k (-10%) / -3.8k |
| k:REV s30 t60 30m x1 | +89k | 13.4k | -4.5k | -6.4k | 46 | 46 | +7% / -3% / +0.2k | 12.6k (-9%) / -4.2k |
| k:REV s60 t60 30m x1 | +88k | 13.4k | -5.6k | -8.2k | 46 | 46 | +6% / -3% / -1.0k | 12.7k (-9%) / -5.3k |
| k:REV s60 t80 60m x1 | +92k | 14.0k | -7.6k | -10.2k | 46 | 46 | +10% / +1% / -3.0k | 12.7k (-8%) / -6.9k |
| k:REV s30 t80 60m x1 | +89k | 13.5k | -4.6k | -7.8k | 46 | 46 | +6% / -2% / +0.0k | 12.7k (-8%) / -4.4k |
| k:REV s40 t60 30m x1 | +88k | 13.4k | -4.7k | -7.0k | 46 | 46 | +5% / -3% / -0.0k | 12.8k (-8%) / -4.5k |
| k:REV s30 t40 30m x1 | +86k | 13.3k | -4.5k | -7.2k | 46 | 46 | +3% / -4% / +0.2k | 12.9k (-7%) / -4.4k |
| k:REV s60 t60 60m x1 | +91k | 14.0k | -5.6k | -8.2k | 46 | 46 | +9% / +1% / -1.0k | 12.9k (-7%) / -5.2k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change +2.8%, mean income change -1.3%, mean worst-week change -0.0k; picks: ['k:REV s20 t20 30m x0.5', 'k:REV s20 t60 30m x1', 'k:REV s20 t60 60m x1', 'k:REV s20 t80 60m x1']. Best in-sample row of the family k:REV s30 t60 60m x1: walk-forward better share (fixed rule, 2-week periods, bar 58%) 19%.

### 2.LNB04
#### LNB04 base (replay identity = exact): income +65k, max DD 12.2k, worst week -5.7k, worst day -4.8k, full-size losers 33

**a. tighter fixed stop (+RE = one re-entry on reclaim of the entry price within 45 min with the same stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| a:S100+RE | +58k | 13.0k | -4.5k | -4.0k | 0 | 56 | -11% / +6% / +1.1k | 14.5k (+19%) / -5.1k |
| a:S90+RE | +59k | 13.2k | -5.8k | -3.6k | 1 | 68 | -10% / +8% / -0.2k | 14.7k (+20%) / -6.5k |
| a:S100 | +57k | 13.0k | -4.5k | -4.0k | 0 | 56 | -13% / +6% / +1.1k | 14.8k (+21%) / -5.2k |
| a:S90 | +58k | 13.2k | -4.3k | -3.6k | 0 | 68 | -12% / +8% / +1.3k | 14.9k (+22%) / -4.9k |
| a:S80+RE | +46k | 12.2k | -6.0k | -3.2k | 2 | 92 | -29% / +0% / -0.3k | 17.3k (+42%) / -8.4k |
| a:S80 | +46k | 12.2k | -6.0k | -3.2k | 0 | 92 | -30% / +0% / -0.3k | 17.5k (+43%) / -8.5k |
| a:S60 | +41k | 12.7k | -5.1k | -2.4k | 0 | 144 | -37% / +4% / +0.6k | 20.2k (+65%) / -8.1k |
| a:S60+RE | +40k | 12.7k | -5.1k | -2.4k | 6 | 144 | -39% / +4% / +0.6k | 20.9k (+71%) / -8.4k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +5.6%, mean income change -19.6%, mean worst-week change -0.4k; picks: ['BASE', 'a:S100', 'a:S100+RE', 'a:S90', 'a:S90+RE']. Best in-sample row of the family a:S100+RE: walk-forward better share (fixed rule, 2-week periods, bar 58%) 34%.

**b. early loss cut by time and depth (CUT N min @ x of the stop) and speed (SPD M min @ y of the stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| b:CUT3@0.33 | +67k | 12.2k | -5.7k | -4.8k | 32 | 2 | +3% / +0% / +0.0k | 11.8k (-3%) / -5.5k |
| b:SPD5@0.5 | +67k | 12.2k | -5.7k | -4.8k | 32 | 2 | +2% / +0% / +0.0k | 11.9k (-2%) / -5.5k |
| b:CUT5@0.5 | +66k | 12.2k | -5.7k | -4.8k | 32 | 2 | +2% / +0% / +0.0k | 12.0k (-2%) / -5.6k |
| b:SPD5@0.67 | +66k | 12.2k | -5.7k | -4.8k | 32 | 1 | +1% / +0% / +0.0k | 12.0k (-1%) / -5.6k |
| b:SPD10@0.67 | +66k | 12.2k | -5.7k | -4.8k | 32 | 2 | +1% / +0% / +0.0k | 12.1k (-1%) / -5.6k |
| b:CUT5@0.67 | +66k | 12.2k | -5.7k | -4.8k | 32 | 1 | +1% / +0% / +0.0k | 12.1k (-1%) / -5.6k |
| b:SPD10@0.5 | +66k | 12.2k | -5.7k | -4.8k | 32 | 3 | +1% / +0% / +0.0k | 12.1k (-1%) / -5.6k |
| b:CUT60@0.67 | +66k | 12.2k | -5.7k | -4.8k | 32 | 1 | +1% / +0% / +0.0k | 12.1k (-1%) / -5.6k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 8 of 10, mean DD change -1.7%, mean income change -12.5%, mean worst-week change +0.5k; picks: ['b:CUT20@0.25', 'b:CUT3@0.25', 'b:CUT60@0.25', 'b:CUT60@0.33', 'b:SPD3@0.33']. Best in-sample row of the family b:CUT3@0.33: walk-forward better share (fixed rule, 2-week periods, bar 58%) 3%.

**c. no-follow-through exit (NFT N min + y pts never reached; uw = only if under water)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| c:NFT45+5uw | +57k | 10.5k | -6.1k | -4.8k | 24 | 99 | -12% / -14% / -0.4k | 11.9k (-2%) / -6.9k |
| c:NFT45+5 | +57k | 10.5k | -6.1k | -4.8k | 24 | 105 | -12% / -14% / -0.4k | 11.9k (-2%) / -6.9k |
| c:NFT60+5 | +63k | 11.6k | -4.7k | -4.8k | 26 | 80 | -4% / -5% / +1.0k | 12.0k (-2%) / -4.9k |
| c:NFT60+5uw | +64k | 11.9k | -4.7k | -4.8k | 26 | 77 | -2% / -2% / +1.0k | 12.1k (-0%) / -4.8k |
| c:NFT30+5uw | +60k | 11.4k | -6.3k | -4.8k | 21 | 128 | -8% / -7% / -0.7k | 12.3k (+1%) / -6.8k |
| c:NFT30+5 | +59k | 11.4k | -6.3k | -4.8k | 21 | 136 | -9% / -7% / -0.7k | 12.6k (+3%) / -7.0k |
| c:NFT60+20 | +55k | 11.1k | -6.6k | -4.8k | 13 | 271 | -16% / -9% / -0.9k | 13.2k (+8%) / -7.9k |
| c:NFT20+5 | +54k | 11.1k | -6.2k | -4.8k | 19 | 176 | -17% / -9% / -0.6k | 13.5k (+11%) / -7.6k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change +1.1%, mean income change -31.2%, mean worst-week change +0.6k; picks: ['c:NFT10+5', 'c:NFT45+5', 'c:NFT60+30', 'c:NFT60+30uw', 'c:NFT60+5']. Best in-sample row of the family c:NFT45+5uw: walk-forward better share (fixed rule, 2-week periods, bar 58%) 30%.

**d. structure stop (SW L = last L-minute swing + 5 pts, floor 30, cap = book stop; x1.25 = 25% beyond; close = 1-min close confirmation)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| d:SW60x1.25 | +51k | 13.9k | -4.9k | -2.6k | 1 | 212 | -21% / +14% / +0.8k | 17.6k (+45%) / -6.2k |
| d:SW60 | +41k | 14.3k | -4.1k | -3.1k | 0 | 240 | -38% / +17% / +1.6k | 23.0k (+88%) / -6.6k |
| d:SW10-close | +42k | 15.2k | -4.8k | -2.8k | 0 | 0 | -35% / +25% / +0.9k | 23.4k (+92%) / -7.4k |
| d:SW10x1.25 | +38k | 13.9k | -5.1k | -2.7k | 0 | 271 | -41% / +14% / +0.6k | 23.5k (+93%) / -8.6k |
| d:SW15x1.25 | +38k | 14.0k | -5.7k | -3.1k | 0 | 262 | -42% / +15% / -0.1k | 24.3k (+99%) / -10.0k |
| d:SW15-close | +40k | 15.3k | -5.1k | -3.2k | 0 | 0 | -39% / +26% / +0.6k | 25.0k (+105%) / -8.3k |
| d:SW60-close | +39k | 15.9k | -4.2k | -3.2k | 0 | 0 | -40% / +30% / +1.4k | 26.4k (+116%) / -7.0k |
| d:SW5-close | +36k | 15.1k | -4.7k | -2.2k | 0 | 0 | -45% / +24% / +1.0k | 27.5k (+125%) / -8.5k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +9.1%, mean income change -28.0%, mean worst-week change -0.1k; picks: ['BASE', 'd:SW10-close', 'd:SW60', 'd:SW60x1.25']. Best in-sample row of the family d:SW60x1.25: walk-forward better share (fixed rule, 2-week periods, bar 58%) 58%.

**e. volatility stop (k x 14-bar ATR of 1-min / 5-min bars, floor 20, cap stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| e:ATR1x10 | +50k | 11.6k | -5.5k | -3.2k | 3 | 189 | -23% / -4% / +0.1k | 15.1k (+24%) / -7.2k |
| e:ATR5x3 | +49k | 12.5k | -4.0k | -2.1k | 1 | 275 | -25% / +3% / +1.7k | 16.8k (+38%) / -5.3k |
| e:ATR5x5 | +44k | 12.6k | -6.8k | -3.5k | 5 | 173 | -32% / +4% / -1.1k | 18.6k (+52%) / -9.9k |
| e:ATR5x4 | +40k | 11.9k | -5.6k | -2.8k | 2 | 223 | -39% / -2% / +0.1k | 19.7k (+61%) / -9.2k |
| e:ATR1x6 | +45k | 13.6k | -5.6k | -1.9k | 1 | 287 | -32% / +12% / +0.1k | 19.9k (+63%) / -8.1k |
| e:ATR1x8 | +42k | 13.5k | -5.4k | -2.6k | 1 | 243 | -35% / +11% / +0.3k | 20.9k (+71%) / -8.3k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +18.1%, mean income change -36.3%, mean worst-week change +0.3k; picks: ['BASE', 'e:ATR1x10', 'e:ATR1x6', 'e:ATR5x3', 'e:ATR5x5']. Best in-sample row of the family e:ATR1x10: walk-forward better share (fixed rule, 2-week periods, bar 58%) 54%.

**f. scale-in (SIN f0@+y: fraction f0 at entry, rest when +y pts reached) and scale-out (SOUT g@-L: fraction g sold at -L pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| f:SIN0.5@+10 | +56k | 9.3k | -4.8k | -5.0k | 20 | 0 | -14% / -24% / +0.9k | 10.8k (-11%) / -5.5k |
| f:SIN0.34@+30 | +43k | 7.2k | -3.9k | -2.8k | 5 | 0 | -34% / -41% / +1.7k | 10.9k (-11%) / -5.9k |
| f:SIN0.5@+30 | +49k | 8.4k | -3.7k | -2.7k | 4 | 0 | -25% / -31% / +1.9k | 11.3k (-7%) / -5.0k |
| f:SIN0.34@+20 | +50k | 8.7k | -3.4k | -3.4k | 10 | 0 | -24% / -28% / +2.3k | 11.5k (-6%) / -4.5k |
| f:SIN0.5@+20 | +53k | 9.6k | -3.5k | -3.8k | 10 | 0 | -18% / -22% / +2.2k | 11.7k (-4%) / -4.2k |
| f:SIN0.34@+10 | +53k | 10.2k | -4.9k | -5.0k | 20 | 0 | -18% / -17% / +0.8k | 12.4k (+2%) / -6.0k |
| f:SIN0.5@+40 | +44k | 8.8k | -2.7k | -2.7k | 2 | 0 | -33% / -28% / +3.0k | 13.2k (+8%) / -4.0k |
| f:SOUT0.33@-80 | +59k | 12.2k | -5.1k | -4.3k | 0 | 0 | -10% / +0% / +0.6k | 13.5k (+11%) / -5.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change -4.9%, mean income change -30.9%, mean worst-week change +0.1k; picks: ['BASE', 'f:SIN0.34@+30', 'f:SIN0.5@+10', 'f:SIN0.5@+30', 'f:SOUT0.33@-60', 'f:SOUT0.5@-40']. Best in-sample row of the family f:SIN0.5@+10: walk-forward better share (fixed rule, 2-week periods, bar 58%) 36%.

**g. break-even / stop-tightening steps (BE+y>z: after +y pts the stop moves to entry+z pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| g:BE+50>20 | +54k | 9.6k | -5.7k | -4.8k | 33 | 0 | -17% / -21% / +0.0k | 11.6k (-5%) / -6.8k |
| g:BE+60>20 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| g:BE+60>30 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| g:BE+40>0 | +54k | 10.9k | -5.7k | -4.8k | 32 | 0 | -17% / -11% / +0.0k | 13.2k (+8%) / -6.9k |
| g:BE2 30>-60,50>0 | +54k | 10.9k | -5.7k | -4.8k | 31 | 0 | -18% / -10% / +0.0k | 13.3k (+9%) / -6.9k |
| g:BE+30>-30 | +52k | 11.8k | -5.7k | -4.8k | 31 | 0 | -21% / -3% / +0.0k | 14.9k (+22%) / -7.2k |
| g:BE+40>10 | +44k | 10.9k | -5.7k | -4.8k | 32 | 0 | -32% / -11% / +0.0k | 15.9k (+31%) / -8.3k |
| g:BE+20>-60 | +48k | 12.6k | -5.7k | -4.8k | 25 | 0 | -26% / +4% / +0.0k | 17.0k (+39%) / -7.6k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +6.7%, mean income change -25.0%, mean worst-week change -0.1k; picks: ['g:BE+10>-60', 'g:BE+20>-30', 'g:BE+30>-30', 'g:BE+50>20', 'g:BE+60>20']. Best in-sample row of the family g:BE+50>20: walk-forward better share (fixed rule, 2-week periods, bar 58%) 13%.

**h. entry filters on the full-stop trades (veto = skip, half = half size), thresholds from the whole sample (in-sample)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| h:dayrng<=59.55[veto] | +81k | 9.1k | -5.7k | -4.8k | 28 | 120 | +24% / -25% / +0.0k | 7.3k (-40%) / -4.6k |
| h:dayrng<=76.28[veto] | +74k | 9.1k | -4.7k | -4.8k | 26 | 180 | +13% / -25% / +1.0k | 8.0k (-34%) / -4.1k |
| h:dayrng<=59.55[half] | +73k | 9.1k | -5.7k | -4.8k | 33 | 120 | +12% / -25% / +0.0k | 8.1k (-33%) / -5.1k |
| h:atr5<=6.89[veto] | +73k | 9.1k | -5.7k | -4.8k | 28 | 120 | +11% / -25% / +0.0k | 8.2k (-33%) / -5.1k |
| h:to_ext<=0.5[veto] | +71k | 9.1k | -5.7k | -4.8k | 32 | 68 | +10% / -25% / +0.0k | 8.3k (-32%) / -5.2k |
| h:from_opp<=33.75[veto] | +71k | 9.1k | -5.7k | -4.8k | 27 | 122 | +9% / -25% / +0.0k | 8.3k (-32%) / -5.2k |
| h:from_opp<=25.42[veto] | +71k | 9.1k | -5.7k | -4.8k | 30 | 60 | +8% / -25% / +0.0k | 8.4k (-31%) / -5.2k |
| h:to_ext<=0.25[veto] | +73k | 9.4k | -5.7k | -4.8k | 32 | 41 | +12% / -23% / +0.0k | 8.4k (-31%) / -5.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change -1.7%, mean income change -16.7%, mean worst-week change +0.7k; picks: ['dntr>=90%/veto', 'dow>=70%/half', 'pos>=70%/half', 'prevnet<=20%/veto', 'prevnet<=30%/half', 'ret60<=20%/veto', 'ret60<=30%/veto']. Best in-sample row of the family h:dayrng<=59.55[veto]: walk-forward better share (fixed rule, 2-week periods, bar 58%) 25%.

**i. landscape exit (FLW = adverse order-flow flag in n of the last W seconds while open loss >= x; VWAP-m = close m pts beyond the session VWAP against the trade while open loss >= x)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| i:FLWadv_absorb_30/60>=30&-60 | +64k | 11.9k | -4.9k | -4.0k | 14 | 0 | -2% / -3% / +0.8k | 12.1k (-1%) / -5.0k |
| i:FLWadv_speed_30/60>=30&-30 | +65k | 12.2k | -5.7k | -4.8k | 32 | 0 | +0% / +0% / +0.0k | 12.2k (-0%) / -5.7k |
| i:FLWadv_speed_30/60>=30&-60 | +65k | 12.2k | -5.7k | -4.8k | 32 | 0 | +0% / +0% / +0.0k | 12.2k (-0%) / -5.7k |
| i:FLWadv_delta_15/30>=15&-40 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| i:FLWadv_delta_30/60>=30&-30 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| i:FLWadv_delta_30/60>=30&-60 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| i:FLWadv_wall_30/60>=30&-30 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| i:FLWadv_wall_30/60>=30&-60 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +4.2%, mean income change -30.7%, mean worst-week change +0.5k; picks: ['i:FLWadv_absorb_30/60>=30&-30', 'i:FLWadv_absorb_30/60>=30&-60', 'i:FLWadv_delta_15/30>=15&-20', 'i:FLWflow_adv_15/30>=15&-20', 'i:VWAP-5&-40', 'i:VWAP-5&-60']. Best in-sample row of the family i:FLWadv_absorb_30/60>=30&-60: walk-forward better share (fixed rule, 2-week periods, bar 58%) 28%.

**j. size / pause rules after a full stop; per-day cap on full stops**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| j:DAYCAP1 | +68k | 12.2k | -4.3k | -2.4k | 31 | 6 | +4% / +0% / +1.3k | 11.8k (-3%) / -4.2k |
| j:DAYLOSS-1R | +67k | 12.2k | -4.7k | -4.8k | 32 | 2 | +3% / +0% / +1.0k | 11.8k (-3%) / -4.6k |
| j:PAUSE15 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| j:PAUSE30 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| j:SAMESIDE-skip30m | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| j:DAYCAP2 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| j:DAYCAP3 | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |
| j:DAYLOSS-1.5R | +65k | 12.2k | -5.7k | -4.8k | 33 | 0 | +0% / +0% / +0.0k | 12.2k (+0%) / -5.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 8 of 10, mean DD change -11.3%, mean income change -7.9%, mean worst-week change +0.8k; picks: ['j:DAYCAP1', 'j:HALF-next2', 'j:HALF-next3', 'j:PAUSE15']. Best in-sample row of the family j:DAYCAP1: walk-forward better share (fixed rule, 2-week periods, bar 58%) 4%.

**k. stop-and-reverse hedge after a full stop (opposite side at the stop-out, stop s, target t, within M min, fraction x of the lots)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| k:REV s40 t80 30m x1 | +70k | 12.7k | -5.9k | -5.6k | 33 | 33 | +7% / +4% / -0.3k | 11.8k (-3%) / -5.5k |
| k:REV s40 t80 30m x0.5 | +68k | 12.4k | -5.8k | -5.2k | 33 | 33 | +4% / +2% / -0.1k | 12.0k (-2%) / -5.6k |
| k:REV s30 t80 30m x1 | +69k | 12.7k | -6.3k | -5.4k | 33 | 33 | +5% / +4% / -0.6k | 12.0k (-1%) / -6.0k |
| k:REV s30 t80 60m x1 | +69k | 12.8k | -5.9k | -6.0k | 33 | 33 | +6% / +5% / -0.3k | 12.1k (-1%) / -5.6k |
| k:REV s30 t80 30m x0.5 | +67k | 12.4k | -6.0k | -5.1k | 33 | 33 | +3% / +2% / -0.3k | 12.1k (-1%) / -5.8k |
| k:REV s40 t60 30m x1 | +68k | 12.7k | -5.9k | -5.6k | 33 | 33 | +4% / +4% / -0.3k | 12.1k (-1%) / -5.7k |
| k:REV s30 t80 60m x0.5 | +67k | 12.5k | -5.5k | -5.4k | 33 | 33 | +3% / +3% / +0.2k | 12.1k (-0%) / -5.3k |
| k:REV s40 t60 30m x0.5 | +67k | 12.4k | -5.8k | -5.2k | 33 | 33 | +2% / +2% / -0.1k | 12.2k (-0%) / -5.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 1 of 10, mean DD change +12.1%, mean income change -4.9%, mean worst-week change -0.5k; picks: ['k:REV s20 t20 30m x0.5', 'k:REV s20 t60 30m x0.5', 'k:REV s40 t40 60m x1']. Best in-sample row of the family k:REV s40 t80 30m x1: walk-forward better share (fixed rule, 2-week periods, bar 58%) 15%.

### 2.NPMF3
#### NPMF3 base (replay identity = exact): income +414k, max DD 23.1k, worst week -20.1k, worst day -14.1k, full-size losers 144

**a. tighter fixed stop (+RE = one re-entry on reclaim of the entry price within 45 min with the same stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| a:S60+RE | +389k | 27.8k | -20.8k | -14.6k | 7 | 229 | -6% / +21% / -0.7k | 29.6k (+28%) / -22.1k |
| a:S66+RE | +368k | 29.3k | -23.6k | -16.0k | 6 | 204 | -11% / +27% / -3.5k | 33.0k (+43%) / -26.5k |
| a:S54+RE | +391k | 33.0k | -18.1k | -13.1k | 8 | 262 | -6% / +43% / +2.0k | 35.0k (+52%) / -19.1k |
| a:S60 | +369k | 33.1k | -15.1k | -10.9k | 1 | 229 | -11% / +43% / +4.9k | 37.2k (+61%) / -17.0k |
| a:S66 | +359k | 32.4k | -15.6k | -12.0k | 1 | 204 | -13% / +41% / +4.5k | 37.4k (+62%) / -17.9k |
| a:S54 | +358k | 34.8k | -13.3k | -9.9k | 0 | 262 | -13% / +51% / +6.7k | 40.2k (+74%) / -15.4k |
| a:S40+RE | +357k | 37.6k | -18.9k | -11.4k | 30 | 354 | -14% / +63% / +1.1k | 43.6k (+89%) / -22.0k |
| a:S40 | +318k | 40.5k | -16.9k | -9.0k | 0 | 354 | -23% / +75% / +3.2k | 52.8k (+129%) / -22.0k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 1 of 10, mean DD change +43.0%, mean income change -18.2%, mean worst-week change +0.4k; picks: ['BASE', 'a:S54+RE', 'a:S60', 'a:S60+RE', 'a:S66+RE']. Best in-sample row of the family a:S60+RE: walk-forward better share (fixed rule, 2-week periods, bar 58%) 64%.

**b. early loss cut by time and depth (CUT N min @ x of the stop) and speed (SPD M min @ y of the stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| b:CUT20@0.5 | +414k | 21.8k | -18.8k | -14.1k | 118 | 42 | -0% / -6% / +1.3k | 21.8k (-6%) / -18.8k |
| b:CUT45@0.5 | +438k | 23.1k | -20.1k | -13.7k | 118 | 39 | +6% / +0% / +0.0k | 21.8k (-5%) / -19.0k |
| b:CUT10@0.5 | +405k | 21.6k | -18.5k | -13.7k | 124 | 32 | -2% / -6% / +1.6k | 22.1k (-4%) / -18.9k |
| b:CUT45@0.33 | +431k | 23.1k | -20.1k | -13.7k | 100 | 88 | +4% / +0% / +0.0k | 22.2k (-4%) / -19.3k |
| b:SPD3@0.5 | +426k | 23.1k | -20.1k | -14.1k | 131 | 43 | +3% / +0% / +0.0k | 22.5k (-3%) / -19.5k |
| b:SPD5@0.67 | +422k | 23.1k | -20.1k | -14.1k | 125 | 35 | +2% / +0% / +0.0k | 22.6k (-2%) / -19.7k |
| b:CUT5@0.5 | +422k | 23.1k | -20.1k | -14.1k | 130 | 18 | +2% / +0% / +0.0k | 22.7k (-2%) / -19.7k |
| b:SPD10@0.67 | +420k | 23.1k | -20.1k | -14.1k | 109 | 61 | +2% / +0% / +0.0k | 22.7k (-2%) / -19.8k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +14.2%, mean income change -7.5%, mean worst-week change -0.5k; picks: ['b:CUT15@0.33', 'b:CUT20@0.5', 'b:CUT30@0.25', 'b:CUT30@0.5', 'b:CUT45@0.5', 'b:SPD10@0.5']. Best in-sample row of the family b:CUT20@0.5: walk-forward better share (fixed rule, 2-week periods, bar 58%) 31%.

**c. no-follow-through exit (NFT N min + y pts never reached; uw = only if under water)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| c:NFT45+10 | +429k | 22.6k | -14.5k | -14.1k | 115 | 103 | +4% / -2% / +5.5k | 21.8k (-5%) / -14.0k |
| c:NFT45+10uw | +419k | 22.6k | -14.5k | -14.1k | 117 | 95 | +1% / -2% / +5.5k | 22.4k (-3%) / -14.4k |
| c:NFT45+5 | +423k | 23.1k | -20.1k | -14.1k | 130 | 44 | +2% / +0% / +0.0k | 22.6k (-2%) / -19.6k |
| c:NFT60+10 | +425k | 23.2k | -14.5k | -14.1k | 122 | 72 | +3% / +0% / +5.5k | 22.6k (-2%) / -14.2k |
| c:NFT45+5uw | +421k | 23.1k | -20.1k | -14.1k | 130 | 43 | +2% / +0% / +0.0k | 22.7k (-2%) / -19.7k |
| c:NFT60+5uw | +423k | 23.4k | -20.1k | -14.1k | 134 | 28 | +2% / +1% / +0.0k | 22.9k (-1%) / -19.6k |
| c:NFT60+5 | +423k | 23.4k | -20.1k | -14.1k | 134 | 30 | +2% / +1% / +0.0k | 22.9k (-1%) / -19.6k |
| c:NFT60+10uw | +415k | 23.2k | -20.1k | -14.1k | 123 | 69 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.0k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 3 of 10, mean DD change +23.5%, mean income change -17.7%, mean worst-week change +0.8k; picks: ['c:NFT10+20', 'c:NFT15+20', 'c:NFT20+5uw', 'c:NFT30+10', 'c:NFT30+20uw', 'c:NFT30+5', 'c:NFT45+10', 'c:NFT45+5']. Best in-sample row of the family c:NFT45+10: walk-forward better share (fixed rule, 2-week periods, bar 58%) 45%.

**d. structure stop (SW L = last L-minute swing + 5 pts, floor 30, cap = book stop; x1.25 = 25% beyond; close = 1-min close confirmation)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| d:SW60-close | +322k | 28.9k | -17.2k | -14.1k | 34 | 0 | -22% / +25% / +2.9k | 37.2k (+61%) / -22.1k |
| d:SW15-close | +347k | 32.5k | -10.1k | -9.3k | 4 | 0 | -16% / +41% / +9.9k | 38.8k (+68%) / -12.1k |
| d:SW5-close | +351k | 36.7k | -10.1k | -9.3k | 1 | 0 | -15% / +59% / +9.9k | 43.3k (+88%) / -12.0k |
| d:SW10-close | +342k | 38.7k | -10.1k | -9.3k | 2 | 0 | -17% / +67% / +9.9k | 46.8k (+103%) / -12.3k |
| d:SW30x1.25 | +263k | 30.0k | -14.5k | -9.8k | 20 | 374 | -36% / +30% / +5.6k | 47.1k (+104%) / -22.8k |
| d:SW30-close | +324k | 37.3k | -12.8k | -9.5k | 19 | 0 | -22% / +62% / +7.2k | 47.7k (+107%) / -16.4k |
| d:SW60 | +280k | 32.5k | -17.1k | -14.1k | 29 | 338 | -32% / +41% / +2.9k | 48.1k (+108%) / -25.3k |
| d:SW2-close | +335k | 40.3k | -14.2k | -9.3k | 1 | 0 | -19% / +74% / +5.9k | 49.8k (+116%) / -17.5k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 5 of 10, mean DD change +37.7%, mean income change -27.6%, mean worst-week change +2.1k; picks: ['BASE', 'd:SW1-close', 'd:SW5-close', 'd:SW60-close']. Best in-sample row of the family d:SW60-close: walk-forward better share (fixed rule, 2-week periods, bar 58%) 58%.

**e. volatility stop (k x 14-bar ATR of 1-min / 5-min bars, floor 20, cap stop)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| e:ATR1x10 | +420k | 23.1k | -20.1k | -14.1k | 128 | 39 | +1% / +0% / +0.0k | 22.8k (-1%) / -19.8k |
| e:ATR5x5 | +417k | 23.1k | -20.1k | -14.1k | 134 | 18 | +1% / +0% / +0.0k | 22.9k (-1%) / -19.9k |
| e:ATR5x4 | +383k | 24.8k | -20.1k | -14.1k | 125 | 49 | -7% / +7% / +0.0k | 26.8k (+16%) / -21.7k |
| e:ATR1x6 | +390k | 26.4k | -18.4k | -13.7k | 69 | 167 | -6% / +14% / +1.7k | 28.0k (+21%) / -19.5k |
| e:ATR5x3 | +384k | 26.7k | -20.1k | -14.1k | 93 | 121 | -7% / +16% / +0.0k | 28.8k (+25%) / -21.6k |
| e:ATR1x8 | +387k | 28.0k | -20.1k | -14.1k | 106 | 90 | -7% / +21% / +0.0k | 30.0k (+30%) / -21.5k |
| e:ATR1x4 | +344k | 30.3k | -14.2k | -13.5k | 30 | 308 | -17% / +31% / +5.8k | 36.5k (+58%) / -17.1k |
| e:ATR5x2 | +374k | 40.9k | -17.1k | -13.7k | 46 | 245 | -10% / +77% / +3.0k | 45.2k (+96%) / -18.9k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 4 of 10, mean DD change +20.2%, mean income change -13.0%, mean worst-week change +0.2k; picks: ['e:ATR1x10', 'e:ATR1x6', 'e:ATR5x2', 'e:ATR5x4']. Best in-sample row of the family e:ATR1x10: walk-forward better share (fixed rule, 2-week periods, bar 58%) 18%.

**f. scale-in (SIN f0@+y: fraction f0 at entry, rest when +y pts reached) and scale-out (SOUT g@-L: fraction g sold at -L pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| f:SIN0.5@+30 | +252k | 11.3k | -8.9k | -7.1k | 0 | 0 | -39% / -51% / +11.2k | 18.5k (-20%) / -14.6k |
| f:SIN0.5@+40 | +239k | 11.6k | -9.2k | -7.1k | 0 | 0 | -42% / -50% / +10.8k | 20.1k (-13%) / -16.0k |
| f:SOUT0.33@-54 | +396k | 20.0k | -17.2k | -12.7k | 0 | 0 | -4% / -13% / +2.8k | 20.9k (-9%) / -18.0k |
| f:SOUT0.5@-54 | +386k | 21.3k | -15.8k | -12.0k | 0 | 0 | -7% / -8% / +4.3k | 22.8k (-1%) / -16.9k |
| f:SOUT0.33@-26 | +338k | 19.3k | -14.1k | -11.1k | 0 | 0 | -18% / -16% / +6.0k | 23.6k (+2%) / -17.3k |
| f:SOUT0.33@-40 | +382k | 22.2k | -15.7k | -11.9k | 0 | 0 | -8% / -4% / +4.4k | 24.1k (+4%) / -17.0k |
| f:SIN0.5@+10 | +353k | 24.1k | -17.3k | -12.4k | 86 | 0 | -15% / +5% / +2.8k | 28.3k (+23%) / -20.3k |
| f:SOUT0.5@-26 | +299k | 20.9k | -11.2k | -9.5k | 0 | 0 | -28% / -10% / +8.8k | 28.9k (+25%) / -15.6k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change -2.0%, mean income change -14.5%, mean worst-week change +2.1k; picks: ['f:SIN0.5@+10', 'f:SOUT0.33@-26', 'f:SOUT0.33@-40', 'f:SOUT0.33@-54']. Best in-sample row of the family f:SIN0.5@+30: walk-forward better share (fixed rule, 2-week periods, bar 58%) 97%.

**g. break-even / stop-tightening steps (BE+y>z: after +y pts the stop moves to entry+z pts)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| g:BE+30>-30 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+30>0 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+40>0 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+40>10 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+50>20 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+60>20 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE+60>30 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| g:BE2 30>-60,50>0 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +15.4%, mean income change -13.5%, mean worst-week change -0.2k; picks: ['g:BE+10>-60', 'g:BE+20>-60', 'g:BE+30>-30']. Best in-sample row of the family g:BE+30>-30: walk-forward better share (fixed rule, 2-week periods, bar 58%) 0%.

**h. entry filters on the full-stop trades (veto = skip, half = half size), thresholds from the whole sample (in-sample)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| h:hh>=14[half] | +361k | 18.5k | -15.1k | -14.1k | 140 | 441 | -13% / -20% / +4.9k | 21.2k (-8%) / -17.3k |
| h:rng30>=102.6[half] | +407k | 21.0k | -15.1k | -11.8k | 140 | 223 | -2% / -9% / +5.0k | 21.3k (-8%) / -15.3k |
| h:ret5<=-57.22[veto] | +421k | 21.7k | -12.3k | -14.1k | 132 | 56 | +2% / -6% / +7.7k | 21.3k (-8%) / -12.1k |
| h:ret5<=-57.22[half] | +417k | 21.6k | -15.2k | -14.1k | 140 | 56 | +1% / -6% / +4.8k | 21.5k (-7%) / -15.1k |
| h:ES15<=-14.05[half] | +395k | 20.6k | -19.1k | -14.1k | 140 | 221 | -5% / -11% / +0.9k | 21.6k (-6%) / -20.0k |
| h:ret30<=-52[half] | +392k | 20.6k | -19.1k | -14.1k | 140 | 224 | -5% / -11% / +0.9k | 21.8k (-6%) / -20.2k |
| h:dow<=0[half] | +394k | 20.8k | -16.0k | -14.1k | 140 | 199 | -5% / -10% / +4.0k | 21.9k (-5%) / -16.9k |
| h:RTY15>=24.72[half] | +409k | 21.6k | -18.5k | -13.7k | 140 | 56 | -1% / -6% / +1.6k | 21.9k (-5%) / -18.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 6 of 10, mean DD change -8.9%, mean income change -29.1%, mean worst-week change +2.5k; picks: ['RTY15<=30%/half', 'dntr>=70%/half', 'dow>=70%/veto', 'dpnl>=70%/veto', 'hh<=20%/half', 'rng30<=30%/half']. Best in-sample row of the family h:hh>=14[half]: walk-forward better share (fixed rule, 2-week periods, bar 58%) 72%.

**i. landscape exit (FLW = adverse order-flow flag in n of the last W seconds while open loss >= x; VWAP-m = close m pts beyond the session VWAP against the trade while open loss >= x)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| i:FLWflow_adv_30/60>=30&-30 | +407k | 21.2k | -17.3k | -10.2k | 43 | 0 | -2% / -8% / +2.8k | 21.5k (-7%) / -17.6k |
| i:FLWadv_speed_30/60>=30&-30 | +415k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.0k (-0%) / -20.0k |
| i:FLWadv_wall_15/30>=15&-40 | +415k | 23.1k | -20.1k | -14.1k | 142 | 0 | +0% / +0% / +0.0k | 23.1k (-0%) / -20.0k |
| i:FLWadv_delta_15/30>=15&-40 | +414k | 23.1k | -20.1k | -14.1k | 141 | 0 | +0% / +0% / +0.0k | 23.1k (-0%) / -20.0k |
| i:FLWadv_delta_30/60>=30&-30 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| i:FLWadv_delta_30/60>=30&-60 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| i:FLWadv_book_30/60>=30&-30 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| i:FLWadv_book_30/60>=30&-60 | +414k | 23.1k | -20.1k | -14.1k | 144 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 7 of 10, mean DD change +11.5%, mean income change -13.0%, mean worst-week change +0.7k; picks: ['i:FLWadv_book_15/30>=15&-20', 'i:FLWadv_delta_15/30>=15&-20', 'i:FLWflow_adv_15/30>=15&-40', 'i:FLWflow_adv_30/60>=30&-30', 'i:VWAP-5&-60']. Best in-sample row of the family i:FLWflow_adv_30/60>=30&-30: walk-forward better share (fixed rule, 2-week periods, bar 58%) 61%.

**j. size / pause rules after a full stop; per-day cap on full stops**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| j:DAYCAP3 | +414k | 23.1k | -20.1k | -14.1k | 140 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| j:DAYLOSS-3R | +414k | 23.1k | -20.1k | -14.1k | 140 | 0 | +0% / +0% / +0.0k | 23.1k (+0%) / -20.1k |
| j:DAYCAP2 | +407k | 23.1k | -20.1k | -14.1k | 140 | 3 | -2% / +0% / +0.0k | 23.5k (+2%) / -20.4k |
| j:DAYLOSS-2R | +406k | 23.1k | -20.1k | -14.1k | 140 | 5 | -2% / +0% / +0.0k | 23.5k (+2%) / -20.5k |
| j:PAUSE15 | +410k | 24.2k | -20.1k | -14.1k | 139 | 7 | -1% / +5% / +0.0k | 24.5k (+6%) / -20.3k |
| j:DAYLOSS-1.5R | +406k | 25.0k | -20.1k | -11.7k | 138 | 16 | -2% / +8% / +0.0k | 25.6k (+11%) / -20.5k |
| j:DAYLOSS-1R | +383k | 25.0k | -20.1k | -11.7k | 138 | 26 | -7% / +8% / +0.0k | 27.0k (+17%) / -21.7k |
| j:SAMESIDE-skip30m | +397k | 26.4k | -20.1k | -14.1k | 140 | 5 | -4% / +14% / +0.0k | 27.5k (+19%) / -20.9k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 4 of 10, mean DD change +9.8%, mean income change -13.0%, mean worst-week change +0.6k; picks: ['j:DAYCAP2', 'j:DAYCAP3', 'j:DAYLOSS-1R', 'j:HALF-next2', 'j:PAUSE30', 'j:PAUSE60', 'j:SAMESIDE-skip60m']. Best in-sample row of the family j:DAYCAP3: walk-forward better share (fixed rule, 2-week periods, bar 58%) 0%.

**k. stop-and-reverse hedge after a full stop (opposite side at the stop-out, stop s, target t, within M min, fraction x of the lots)**

| setting | income | max DD | worst week | worst day | full-size losers | changed trades | vs base: income / DD / worst week | DD and worst week at EQUAL income (lots x base/income, linear) |
|---|---|---|---|---|---|---|---|---|
| k:REV s30 t40 60m x0.5 | +412k | 23.2k | -19.0k | -16.9k | 140 | 140 | -0% / +1% / +1.1k | 23.3k (+1%) / -19.1k |
| k:REV s20 t20 60m x0.5 | +400k | 22.6k | -19.2k | -14.8k | 140 | 140 | -3% / -2% / +0.9k | 23.4k (+1%) / -19.9k |
| k:REV s20 t20 30m x0.5 | +396k | 22.6k | -19.2k | -14.8k | 140 | 140 | -4% / -2% / +0.9k | 23.7k (+3%) / -20.1k |
| k:REV s30 t30 60m x0.5 | +408k | 23.6k | -19.9k | -16.9k | 140 | 140 | -2% / +2% / +0.2k | 24.0k (+4%) / -20.2k |
| k:REV s30 t40 30m x0.5 | +408k | 24.0k | -18.0k | -16.9k | 140 | 140 | -2% / +4% / +2.0k | 24.4k (+6%) / -18.3k |
| k:REV s30 t20 30m x0.5 | +398k | 23.4k | -19.8k | -15.4k | 140 | 140 | -4% / +1% / +0.3k | 24.4k (+6%) / -20.6k |
| k:REV s30 t20 60m x0.5 | +401k | 23.8k | -19.8k | -15.4k | 140 | 140 | -3% / +3% / +0.3k | 24.5k (+6%) / -20.4k |
| k:REV s40 t20 60m x0.5 | +408k | 24.2k | -20.4k | -13.1k | 140 | 140 | -1% / +5% / -0.3k | 24.6k (+6%) / -20.7k |

HELD-OUT (pick on 3 of 5 periods = min DD with income >= 85% of base; read on the other 2; 10 splits): DD at or below base in 2 of 10, mean DD change +4.8%, mean income change -7.2%, mean worst-week change +0.1k; picks: ['k:REV s20 t20 30m x0.5', 'k:REV s20 t40 30m x0.5', 'k:REV s30 t30 60m x0.5', 'k:REV s30 t80 60m x0.5', 'k:REV s40 t40 60m x0.5', 'k:REV s60 t30 30m x0.5']. Best in-sample row of the family k:REV s30 t40 60m x0.5: walk-forward better share (fixed rule, 2-week periods, bar 58%) 40%.

## 3. SCOREBOARD per book: rows that keep income >= 80% and cut DD, with the per-period and walk-forward checks

**NYFIB** (base +1054k / DD 109.4k / worst week -48.7k / worst day -31.4k); rows with income >= 80% and DD <= 97% of base, best 8 non-filter rules and best 5 filter rules (filter thresholds fitted on the whole sample: treat as in-sample)

| setting | income | max DD | worst week | worst day | periods with DD <= base | periods with income >= 80% | walk-forward better share (bar 58%) |
|---|---|---|---|---|---|---|---|
| j:PAUSE120 | +1031k (-2%) | 84.6k (-23%) | -48.5k | -22.0k | 5/5 | 4/5 | 70% |
| j:DAYCAP1 | +1030k (-2%) | 84.6k (-23%) | -48.5k | -22.0k | 5/5 | 4/5 | 70% |
| b:CUT45@0.25 | +1022k (-3%) | 88.4k (-19%) | -53.2k | -31.4k | 3/5 | 5/5 | 54% |
| f:SOUT0.33@-40 | +854k (-19%) | 91.2k (-17%) | -37.7k | -28.0k | 5/5 | 2/5 | 96% |
| d:SW60x1.25 | +906k (-14%) | 91.5k (-16%) | -48.8k | -31.4k | 3/5 | 3/5 | 63% |
| f:SOUT0.33@-60 | +890k (-16%) | 92.9k (-15%) | -42.8k | -24.9k | 5/5 | 3/5 | 88% |
| c:NFT45+30uw | +1019k (-3%) | 92.9k (-15%) | -53.2k | -31.4k | 3/5 | 5/5 | 60% |
| b:CUT45@0.33 | +997k (-5%) | 93.7k (-14%) | -48.7k | -31.4k | 3/5 | 5/5 | 51% |
| h:same30>=1[half] | +862k (-18%) | 75.7k (-31%) | -43.9k | -28.8k | 5/5 | 2/5 | 79% |
| h:ret60>=133[veto] | +884k (-16%) | 80.8k (-26%) | -48.5k | -25.9k | 4/5 | 2/5 | 64% |
| h:ret60>=101.25[half] | +874k (-17%) | 80.9k (-26%) | -48.5k | -27.5k | 4/5 | 3/5 | 66% |
| h:lo1>=7.88[veto] | +920k (-13%) | 81.9k (-25%) | -34.6k | -28.8k | 3/5 | 4/5 | 64% |
| h:lo2>=24.18[veto] | +951k (-10%) | 82.8k (-24%) | -33.0k | -28.8k | 4/5 | 4/5 | 58% |

**NMC01** (base +198k / DD 11.7k / worst week -6.1k / worst day -4.8k); rows with income >= 80% and DD <= 97% of base, best 8 non-filter rules and best 5 filter rules (filter thresholds fitted on the whole sample: treat as in-sample)

| setting | income | max DD | worst week | worst day | periods with DD <= base | periods with income >= 80% | walk-forward better share (bar 58%) |
|---|---|---|---|---|---|---|---|
| b:SPD10@0.5 | +159k (-20%) | 9.6k (-18%) | -6.1k | -4.6k | 4/5 | 2/5 | 34% |
| f:SOUT0.33@-60 | +165k (-17%) | 10.0k (-14%) | -5.3k | -4.0k | 5/5 | 3/5 | 60% |
| k:REV s40 t30 60m x1 | +198k (-0%) | 10.1k (-14%) | -6.2k | -6.5k | 2/5 | 5/5 | 37% |
| f:SOUT0.5@-80 | +159k (-20%) | 10.1k (-14%) | -5.5k | -5.4k | 2/5 | 2/5 | 49% |
| c:NFT10+5 | +178k (-10%) | 10.2k (-13%) | -6.1k | -4.8k | 5/5 | 4/5 | 19% |
| c:NFT10+5uw | +178k (-10%) | 10.2k (-13%) | -6.1k | -4.8k | 5/5 | 4/5 | 19% |
| f:SOUT0.33@-40 | +160k (-19%) | 10.2k (-13%) | -4.9k | -3.8k | 5/5 | 4/5 | 72% |
| k:REV s40 t40 30m x1 | +201k (+1%) | 10.4k (-11%) | -6.2k | -6.5k | 2/5 | 4/5 | 30% |
| h:ret60>=44.75[half] | +159k (-20%) | 8.1k (-31%) | -6.1k | -4.8k | 4/5 | 2/5 | 37% |
| h:ret15<=-6.95[veto] | +173k (-12%) | 9.0k (-24%) | -5.6k | -4.8k | 4/5 | 4/5 | 25% |
| h:rng30<=54[veto] | +168k (-15%) | 9.4k (-20%) | -4.4k | -4.8k | 4/5 | 4/5 | 34% |
| h:lo2>=34.67[half] | +171k (-14%) | 9.7k (-17%) | -6.1k | -4.8k | 4/5 | 3/5 | 43% |
| h:lo10<=16[veto] | +188k (-5%) | 9.7k (-17%) | -6.1k | -4.8k | 3/5 | 4/5 | 6% |

**LNC08** (base +83k / DD 13.8k / worst week -4.7k / worst day -7.0k); rows with income >= 80% and DD <= 97% of base, best 8 non-filter rules and best 5 filter rules (filter thresholds fitted on the whole sample: treat as in-sample)

| setting | income | max DD | worst week | worst day | periods with DD <= base | periods with income >= 80% | walk-forward better share (bar 58%) |
|---|---|---|---|---|---|---|---|
| f:SIN0.5@+20 | +70k (-16%) | 8.4k (-39%) | -3.7k | -5.8k | 3/5 | 2/5 | 49% |
| e:ATR5x5 | +78k (-7%) | 9.2k (-33%) | -4.4k | -7.0k | 4/5 | 3/5 | 36% |
| e:ATR5x4 | +74k (-11%) | 10.4k (-25%) | -5.8k | -7.0k | 4/5 | 3/5 | 42% |
| e:ATR1x10 | +69k (-17%) | 11.2k (-19%) | -5.9k | -7.0k | 4/5 | 2/5 | 42% |
| i:FLWadv_absorb_30/60>=30&-60 | +70k (-16%) | 12.2k (-12%) | -4.7k | -5.8k | 2/5 | 3/5 | 16% |
| j:HALF-next2 | +74k (-11%) | 12.3k (-11%) | -4.0k | -5.9k | 4/5 | 5/5 | 24% |
| c:NFT60+5 | +69k (-17%) | 12.4k (-10%) | -4.7k | -7.0k | 4/5 | 2/5 | 22% |
| i:FLWadv_speed_15/30>=15&-40 | +91k (+9%) | 12.7k (-8%) | -4.7k | -7.0k | 4/5 | 5/5 | 12% |
| h:pos>=0.8[veto] | +67k (-19%) | 7.3k (-47%) | -3.6k | -6.1k | 3/5 | 2/5 | 51% |
| h:to_ext<=20.2[veto] | +81k (-3%) | 7.6k (-45%) | -3.8k | -7.0k | 5/5 | 2/5 | 48% |
| h:pos>=0.87[veto] | +79k (-6%) | 7.6k (-45%) | -3.6k | -7.0k | 5/5 | 3/5 | 42% |
| h:to_ext<=20.2[half] | +82k (-1%) | 7.8k (-43%) | -3.9k | -7.0k | 5/5 | 5/5 | 48% |
| h:hh>=5.05[veto] | +75k (-10%) | 8.8k (-37%) | -4.1k | -4.8k | 4/5 | 2/5 | 49% |

**LNB04** (base +65k / DD 12.2k / worst week -5.7k / worst day -4.8k); rows with income >= 80% and DD <= 97% of base, best 8 non-filter rules and best 5 filter rules (filter thresholds fitted on the whole sample: treat as in-sample)

| setting | income | max DD | worst week | worst day | periods with DD <= base | periods with income >= 80% | walk-forward better share (bar 58%) |
|---|---|---|---|---|---|---|---|
| f:SIN0.5@+10 | +56k (-14%) | 9.3k (-24%) | -4.8k | -5.0k | 4/5 | 2/5 | 36% |
| f:SIN0.5@+20 | +53k (-18%) | 9.6k (-22%) | -3.5k | -3.8k | 5/5 | 2/5 | 60% |
| g:BE+50>20 | +54k (-17%) | 9.6k (-21%) | -5.7k | -4.8k | 2/5 | 3/5 | 13% |
| f:SIN0.34@+10 | +53k (-18%) | 10.2k (-17%) | -4.9k | -5.0k | 3/5 | 2/5 | 34% |
| c:NFT45+5 | +57k (-12%) | 10.5k (-14%) | -6.1k | -4.8k | 3/5 | 3/5 | 31% |
| c:NFT45+5uw | +57k (-12%) | 10.5k (-14%) | -6.1k | -4.8k | 3/5 | 3/5 | 30% |
| g:BE+40>0 | +54k (-17%) | 10.9k (-11%) | -5.7k | -4.8k | 3/5 | 1/5 | 22% |
| g:BE2 30>-60,50>0 | +54k (-18%) | 10.9k (-10%) | -5.7k | -4.8k | 2/5 | 2/5 | 15% |
| h:dow>=3[veto] | +54k (-18%) | 8.0k (-35%) | -4.1k | -4.8k | 4/5 | 1/5 | 61% |
| h:lo30<=16.5[half] | +58k (-11%) | 8.1k (-34%) | -4.6k | -4.8k | 4/5 | 4/5 | 43% |
| h:prevnet<=-324.84[half] | +64k (-2%) | 8.9k (-27%) | -4.0k | -3.6k | 4/5 | 4/5 | 51% |
| h:lo60<=21.25[half] | +66k (+1%) | 8.9k (-27%) | -4.6k | -4.8k | 3/5 | 5/5 | 49% |
| h:hh<=2.49[half] | +62k (-5%) | 8.9k (-27%) | -5.1k | -3.6k | 3/5 | 4/5 | 37% |

**NPMF3** (base +414k / DD 23.1k / worst week -20.1k / worst day -14.1k); rows with income >= 80% and DD <= 97% of base, best 8 non-filter rules and best 5 filter rules (filter thresholds fitted on the whole sample: treat as in-sample)

| setting | income | max DD | worst week | worst day | periods with DD <= base | periods with income >= 80% | walk-forward better share (bar 58%) |
|---|---|---|---|---|---|---|---|
| f:SOUT0.33@-26 | +338k (-18%) | 19.3k (-16%) | -14.1k | -11.1k | 5/5 | 3/5 | 90% |
| f:SOUT0.33@-54 | +396k (-4%) | 20.0k (-13%) | -17.2k | -12.7k | 4/5 | 4/5 | 75% |
| i:FLWflow_adv_30/60>=30&-30 | +407k (-2%) | 21.2k (-8%) | -17.3k | -10.2k | 4/5 | 4/5 | 61% |
| f:SOUT0.5@-54 | +386k (-7%) | 21.3k (-8%) | -15.8k | -12.0k | 2/5 | 4/5 | 67% |
| b:CUT10@0.5 | +405k (-2%) | 21.6k (-6%) | -18.5k | -13.7k | 5/5 | 4/5 | 21% |
| b:CUT20@0.5 | +414k (-0%) | 21.8k (-6%) | -18.8k | -14.1k | 5/5 | 5/5 | 31% |
| f:SOUT0.33@-40 | +382k (-8%) | 22.2k (-4%) | -15.7k | -11.9k | 3/5 | 3/5 | 79% |
| b:CUT30@0.67 | +394k (-5%) | 22.3k (-3%) | -19.3k | -14.1k | 4/5 | 5/5 | 10% |
| h:hh>=14[half] | +361k (-13%) | 18.5k (-20%) | -15.1k | -14.1k | 4/5 | 3/5 | 72% |
| h:ret5<=-23.45[half] | +359k (-13%) | 19.6k (-15%) | -18.0k | -14.1k | 5/5 | 4/5 | 61% |
| h:rng30>=85.5[half] | +359k (-13%) | 19.6k (-15%) | -16.4k | -11.8k | 5/5 | 3/5 | 57% |
| h:dpnl>=89.15[half] | +379k (-9%) | 20.2k (-13%) | -15.3k | -14.1k | 5/5 | 4/5 | 63% |
| h:RTY15<=-11.17[half] | +365k (-12%) | 20.2k (-12%) | -16.7k | -14.1k | 4/5 | 3/5 | 52% |

## 4. FIXED-RULE read on the 10 two-period windows (the setting is not re-picked; DD/income/worst-week vs base on the 2 periods read)
```
NYFIB j:DAYCAP1 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 8/10, mean DD -13.6%, income -4.2%, ww +3.1k | by period DD: P0 84.6 vs 101.6 / P1 40.2 vs 69.6 / P2 66.4 vs 69.5 / P3 42.7 vs 50.5 / P4 61.5 vs 65.0
NYFIB f:SIN0.5@+10 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 8/10, mean DD -22.3%, income -12.4%, ww +13.4k | by period DD: P0 73.6 vs 101.6 / P1 49.5 vs 69.6 / P2 50.9 vs 69.5 / P3 55.2 vs 50.5 / P4 57.9 vs 65.0
NYFIB f:SIN0.5@+20 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -30.0%, income -24.1%, ww +15.8k | by period DD: P0 66.8 vs 101.6 / P1 41.9 vs 69.6 / P2 51.2 vs 69.5 / P3 47.0 vs 50.5 / P4 46.3 vs 65.0
NYFIB f:SOUT0.33@-40 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -17.7%, income -15.2%, ww +9.0k | by period DD: P0 86.9 vs 101.6 / P1 54.2 vs 69.6 / P2 52.7 vs 69.5 / P3 43.7 vs 50.5 / P4 56.4 vs 65.0
NYFIB f:SOUT0.33@-60 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 8/10, mean DD -10.2%, income -14.7%, ww +4.8k | by period DD: P0 92.5 vs 101.6 / P1 57.8 vs 69.6 / P2 56.5 vs 69.5 / P3 41.1 vs 50.5 / P4 64.9 vs 65.0
NYFIB b:CUT45@0.25 FIXED rule read on the 10 two-period windows: DD<=base 5/10, worst week >= base 5/10, mean DD -0.7%, income -4.5%, ww +0.4k | by period DD: P0 88.4 vs 101.6 / P1 80.0 vs 69.6 / P2 59.0 vs 69.5 / P3 50.5 vs 50.5 / P4 70.7 vs 65.0
NYFIB c:NFT45+30uw FIXED rule read on the 10 two-period windows: DD<=base 6/10, worst week >= base 3/10, mean DD -5.0%, income +2.0%, ww +2.1k | by period DD: P0 92.9 vs 101.6 / P1 73.1 vs 69.6 / P2 51.4 vs 69.5 / P3 50.5 vs 50.5 / P4 65.6 vs 65.0
NYFIB h:pos<=0.2[veto] FIXED rule read on the 10 two-period windows: DD<=base 6/10, worst week >= base 3/10, mean DD -7.7%, income +3.2%, ww +1.9k | by period DD: P0 79.1 vs 101.6 / P1 66.1 vs 69.6 / P2 75.0 vs 69.5 / P3 41.1 vs 50.5 / P4 44.5 vs 65.0
NYFIB J:DAYCAP1+CUT45 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 8/10, mean DD -21.5%, income -3.2%, ww +6.5k | by period DD: P0 75.3 vs 101.6 / P1 45.7 vs 69.6 / P2 57.2 vs 69.5 / P3 39.0 vs 50.5 / P4 58.4 vs 65.0
NYFIB J:DAYCAP1+SIN.5@10 FIXED rule read on the 10 two-period windows: DD<=base 7/10, worst week >= base 9/10, mean DD -15.3%, income -17.2%, ww +14.4k | by period DD: P0 77.2 vs 101.6 / P1 44.7 vs 69.6 / P2 56.4 vs 69.5 / P3 29.0 vs 50.5 / P4 71.7 vs 65.0
NMC01 f:SOUT0.33@-40 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -15.0%, income -18.1%, ww +1.2k | by period DD: P0 9.0 vs 10.6 / P1 7.2 vs 9.7 / P2 2.7 vs 3.6 / P3 5.9 vs 7.2 / P4 7.8 vs 7.9
NMC01 f:SOUT0.33@-60 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -15.0%, income -17.8%, ww +0.8k | by period DD: P0 8.3 vs 10.6 / P1 7.9 vs 9.7 / P2 3.2 vs 3.6 / P3 7.0 vs 7.2 / P4 7.7 vs 7.9
NMC01 b:CUT30@0.33 FIXED rule read on the 10 two-period windows: DD<=base 7/10, worst week >= base 10/10, mean DD -1.0%, income -5.0%, ww +0.7k | by period DD: P0 10.6 vs 10.6 / P1 6.5 vs 9.7 / P2 5.6 vs 3.6 / P3 7.2 vs 7.2 / P4 9.8 vs 7.9
LNC08 j:DAYCAP1 FIXED rule read on the 10 two-period windows: DD<=base 8/10, worst week >= base 6/10, mean DD -16.9%, income +7.6%, ww -0.2k | by period DD: P0 7.2 vs 5.5 / P1 6.3 vs 8.7 / P2 5.0 vs 5.0 / P3 3.7 vs 9.0 / P4 4.9 vs 5.5
LNC08 f:SIN0.5@+20 FIXED rule read on the 10 two-period windows: DD<=base 7/10, worst week >= base 8/10, mean DD -13.6%, income -19.2%, ww +0.6k | by period DD: P0 6.7 vs 5.5 / P1 6.7 vs 8.7 / P2 3.5 vs 5.0 / P3 6.4 vs 9.0 / P4 5.6 vs 5.5
LNC08 f:SOUT0.33@-80 FIXED rule read on the 10 two-period windows: DD<=base 8/10, worst week >= base 7/10, mean DD -2.8%, income -6.9%, ww +0.2k | by period DD: P0 6.5 vs 5.5 / P1 7.8 vs 8.7 / P2 4.9 vs 5.0 / P3 8.6 vs 9.0 / P4 5.1 vs 5.5
LNC08 e:ATR5x5 FIXED rule read on the 10 two-period windows: DD<=base 7/10, worst week >= base 6/10, mean DD +3.5%, income -11.6%, ww -0.0k | by period DD: P0 6.5 vs 5.5 / P1 7.8 vs 8.7 / P2 3.5 vs 5.0 / P3 9.0 vs 9.0 / P4 4.9 vs 5.5
LNB04 j:DAYCAP1 FIXED rule read on the 10 two-period windows: DD<=base 9/10, worst week >= base 10/10, mean DD -11.9%, income +3.8%, ww +1.5k | by period DD: P0 7.1 vs 9.1 / P1 6.0 vs 4.8 / P2 5.4 vs 5.4 / P3 7.3 vs 8.5 / P4 6.5 vs 6.5
LNB04 f:SIN0.5@+20 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 8/10, mean DD -22.9%, income -24.7%, ww +1.5k | by period DD: P0 7.1 vs 9.1 / P1 3.1 vs 4.8 / P2 4.1 vs 5.4 / P3 5.8 vs 8.5 / P4 5.5 vs 6.5
NPMF3 f:SOUT0.33@-54 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -10.2%, income -7.0%, ww +2.0k | by period DD: P0 16.1 vs 16.0 / P1 18.1 vs 20.4 / P2 18.6 vs 19.4 / P3 20.0 vs 23.1 / P4 17.8 vs 19.4
NPMF3 f:SOUT0.33@-26 FIXED rule read on the 10 two-period windows: DD<=base 10/10, worst week >= base 10/10, mean DD -17.8%, income -21.8%, ww +3.9k | by period DD: P0 13.7 vs 16.0 / P1 17.6 vs 20.4 / P2 16.3 vs 19.4 / P3 16.5 vs 23.1 / P4 17.7 vs 19.4
NPMF3 i:FLWflow_adv_30/60>=30&-30 FIXED rule read on the 10 two-period windows: DD<=base 7/10, worst week >= base 8/10, mean DD -8.1%, income -3.1%, ww +1.9k | by period DD: P0 12.4 vs 16.0 / P1 21.1 vs 20.4 / P2 18.1 vs 19.4 / P3 20.3 vs 23.1 / P4 12.9 vs 19.4
```

## 5. WHOLE-BOOK JOINT (summed exact daily series of the four session sets as built; the changed book(s) replaced by their replay series, all other books frozen; London = v4-F1 final, so the base is +3958k / 80.8k, not the v4 stand-in of EX_NYPM_WHOLEDAY_V4)
| whole book (4 sessions at build lots; frozen other books) | income | max DD | worst week | worst day | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|
| as built (London v4-F1, NY AM fib_J1G, Asia v1, NY PM live) | +3958k | 80.8k | -66.7k | -42.9k | +961k / 38.7k | +355k / 33.0k |
| NY-FIB day cap 1 | +3934k | 70.3k | -39.7k | -31.5k | +934k / 36.5k | +380k / 31.3k |
| NY-FIB day cap 1 + LNC08 day cap 1 + LNB04 day cap 1 | +3944k | 70.3k | -39.7k | -31.5k | +938k / 36.5k | +380k / 31.3k |
|   ... + NP MF3 scale-out 1/3 at -54 | +3926k | 68.9k | -38.4k | -31.2k | +931k / 38.0k | +376k / 31.3k |
|   ... + NMC01 scale-out 1/3 at -40 | +3888k | 68.3k | -38.2k | -31.2k | +923k / 37.5k | +373k / 30.4k |
| NY-FIB day cap 1 + cut 45 min @ -0.25R | +3952k | 70.3k | -39.7k | -34.6k | +938k / 36.5k | +381k / 26.3k |
| NY-FIB day cap 1 + scale-in half @ +10 | +3779k | 57.9k | -40.3k | -32.8k | +868k / 29.3k | +337k / 29.3k |
| NY-FIB scale-out 1/3 at -40 alone | +3757k | 79.8k | -63.0k | -37.5k | +902k / 36.0k | +336k / 32.2k |
| NY-FIB scale-in half @ +20 alone | +3694k | 52.7k | -42.8k | -38.8k | +839k / 52.7k | +352k / 31.4k |

## 1b. WHAT DISTINGUISHES THE FULL-STOP TRADES AT ENTRY (idea h screen; all entry-time features use data before the entry second; 20 features x 8 tail cut-offs per book; buckets with >= 60 trades; in-sample; features: retM = move in the trade direction over M minutes before entry, loL = distance from entry to the last L-minute extreme on the stop side, atr1 / atr5 = 14-bar ATR of 1 / 5-min bars, rngM = M-min range, dayrng / pos / to_ext / from_opp = day range, position in it, room to the day extreme, vwapd = distance from the session VWAP in the trade direction, ES15 / RTY15 = 15-min move of ES / RTY in the trade direction (bp), dpnl / dnfull / dntr = book P&L, full stops and trades earlier the same trading day, same30 = same-side entries of the book in the last 30 min)

**NYFIB**: base full-stop rate 13.3%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|

## 1b. WHAT DISTINGUISHES THE FULL-STOP TRADES AT ENTRY (idea h screen; all entry-time features use data before the entry second; 20 features x 8 tail cut-offs per book; buckets with >= 60 trades; in-sample; retM = move in the trade direction over M minutes before entry, loL = distance from entry to the last L-minute extreme on the stop side, atr1 / atr5 = 14-bar ATR of 1 / 5-min bars, rngM = M-min range, dayrng / pos / to_ext / from_opp = day range, position in it, room to the day extreme, vwapd = distance from the session VWAP in the trade direction, ES15 / RTY15 = 15-min move of ES / RTY in the trade direction (bp), dpnl / dnfull / dntr = book P&L, full stops and trades earlier the same trading day, same30 = same-side entries of the book in the last 30 min)

**NYFIB**: base full-stop rate 13.3%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|
| ret5 | >= 101.2 | 178 | 22.5% | x1.69 | -179$ vs +298$ |
| lo5 | >= 124.7 | 178 | 22.5% | x1.69 | -174$ vs +298$ |
| lo5 | >= 95.5 | 354 | 22.0% | x1.66 | -101$ vs +298$ |
| ret5 | >= 76.2 | 357 | 21.6% | x1.63 | -26$ vs +298$ |
| atr1 | >= 49.6 | 177 | 21.5% | x1.62 | -66$ vs +298$ |
| lo10 | >= 162.0 | 177 | 21.5% | x1.62 | +26$ vs +298$ |

**NMC01**: base full-stop rate 11.5%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|
| lo1 | >= 43.5 | 60 | 25.0% | x2.17 | -14$ vs +340$ |
| lo2 | >= 43.5 | 118 | 20.3% | x1.77 | +265$ vs +340$ |
| lo5 | >= 76.2 | 60 | 18.3% | x1.59 | +439$ vs +340$ |
| lo1 | >= 33.9 | 117 | 17.9% | x1.56 | +332$ vs +340$ |
| lo2 | >= 34.7 | 175 | 17.1% | x1.49 | +306$ vs +340$ |
| lo1 | >= 25.9 | 175 | 17.1% | x1.49 | +375$ vs +340$ |

**LNC08**: base full-stop rate 9.3%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|
| atr1 | >= 10.6 | 100 | 24.0% | x2.59 | +270$ vs +168$ |
| from_opp | >= 191.2 | 100 | 24.0% | x2.59 | +193$ vs +168$ |
| dayrng | >= 292.2 | 100 | 23.0% | x2.49 | +276$ vs +168$ |
| rng30 | >= 66.7 | 100 | 23.0% | x2.49 | +104$ vs +168$ |
| lo15 | >= 39.2 | 102 | 22.5% | x2.44 | +150$ vs +168$ |
| dayrng | >= 222.4 | 149 | 20.8% | x2.25 | +230$ vs +168$ |

**LNB04**: base full-stop rate 5.5%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|
| vwapd | <= -2937.3 | 60 | 13.3% | x2.40 | +70$ vs +106$ |
| lo30 | >= 49.8 | 60 | 11.7% | x2.11 | +199$ vs +109$ |
| to_ext | >= 140.8 | 60 | 11.7% | x2.11 | +132$ vs +109$ |
| ret30 | >= 34.1 | 60 | 10.0% | x1.81 | +253$ vs +109$ |
| pos | <= 0.2 | 60 | 10.0% | x1.81 | +13$ vs +109$ |
| rng30 | >= 56.7 | 60 | 10.0% | x1.81 | +304$ vs +109$ |

**NPMF3**: base full-stop rate 12.6%. Strongest buckets:

| feature | cut | trades | full-stop rate | lift | avg net per trade in bucket vs book |
|---|---|---|---|---|---|
| atr5 | >= 49.8 | 112 | 20.5% | x1.64 | +125$ vs +371$ |
| lo60 | >= 91.6 | 112 | 20.5% | x1.64 | +87$ vs +371$ |
| lo15 | >= 28.8 | 112 | 19.6% | x1.56 | -30$ vs +371$ |
| atr1 | >= 21.8 | 113 | 18.6% | x1.48 | +148$ vs +371$ |
| hh | <= 12.0 | 214 | 18.2% | x1.45 | +431$ vs +371$ |
| hh | <= 12.0 | 214 | 18.2% | x1.45 | +431$ vs +371$ |

READING: no entry-time feature isolates the full stops: the best bucket lifts the rate from about 13% to 22% (NY-FIB: chasing entries after a 5-min move in the trade direction of 76-100+ pts, or 5-min ATR / 1-min swing distance in the top 5-10%) and from 9% to 24% (LNC08: high volatility / wide day range); the veto rules built on these tails are in 2.h and mostly fail held-out / walk-forward.

## 6. EXACT-ENGINE RERUNS of the day cap / cool-down (existing hook dx_algo_ir: algo[tag]['ir'] = {dcap: N full stops per trading day, cool: minutes after a full stop}; sets TL3_EXS_NYX_X0..X6 and TL3_EXS_LAF_L1/L2 written by code/ex_stop/exact_build.py on the as-built sets; 37 months, in-sample; X0 = module swap only = IDENTITY, trade-for-trade the same gross to the cent)
Queue note: 259 rows (+74 for X5/X6) put in rows_c0000_top.txt (class -5, backup in my scratch before the append), reorder dry then live; all ran within about 20 minutes.
| exact engine, whole session set | income | max DD | worst week | worst day | L6M net / DD | L3M net / DD | vs session as built: income / DD / worst week |
|---|---|---|---|---|---|---|---|
| NY AM as built (TL3_EXF_NYX_fib_J1G) | +1684k | 69.9k | -48.0k | -33.8k | +479k / 69.9k | +91k / 69.9k | +0.0% / +0.0% / +0.0k |
| X0 identity (module swap, no keys) | +1684k | 69.9k | -48.0k | -33.8k | +479k / 69.9k | +91k / 69.9k | +0.0% / +0.0% / +0.0k |
| X1 NY-FIB dcap 1 | +1660k | 65.8k | -48.0k | -21.9k | +417k / 52.9k | +116k / 52.9k | -1.4% / -5.9% / +0.0k |
| X2 NY-FIB cool 120 min after a full stop | +1651k | 65.8k | -48.0k | -21.9k | +421k / 49.7k | +108k / 49.7k | -1.9% / -5.9% / +0.0k |
| X3 NY-FIB dcap 1 + cutat 45 min @ -0.25R | +1617k | 72.9k | -42.1k | -20.4k | +397k / 48.0k | +112k / 48.0k | -4.0% / +4.3% / +5.9k |
| X4 NY-FIB dcap 1 + NMC01 dcap 1 | (32 of 37 months done) | | | | | | |

| exact engine, whole session set | income | max DD | worst week | worst day | L6M net / DD | L3M net / DD | vs session as built: income / DD / worst week |
|---|---|---|---|---|---|---|---|
| London as built (TL3_EXF_LAF_v4_F1) | +414k | 24.9k | -11.6k | -9.8k | +99k / 16.6k | +54k / 15.7k | +0.0% / +0.0% / +0.0k |
| L1 LNC08 dcap 1 | +423k | 24.9k | -11.6k | -9.0k | +101k / 16.8k | +54k / 16.8k | +2.0% / +0.0% / +0.0k |
| L2 LNC08 dcap 1 + LNB04 dcap 1 | +425k | 24.9k | -11.6k | -9.0k | +103k / 16.8k | +54k / 16.8k | +2.6% / +0.0% / +0.0k |

| exact sessions summed (Asia and NY PM as built) | income | max DD | worst week | worst day | L6M net / DD | L3M net / DD | vs whole as built |
|---|---|---|---|---|---|---|---|
| WHOLE as built | +3958k | 80.8k | -66.7k | -42.9k | +961k / 38.7k | +355k / 33.0k | +0.0% / +0.0% / +0.0k |
| NY-FIB dcap 1 (X1) | +3934k | 70.3k | -39.7k | -31.5k | +898k / 38.6k | +379k / 32.9k | -0.6% / -13.0% / +27.0k |
| X1 + London L1 (LNC08 dcap 1) | +3942k | 70.3k | -39.7k | -31.5k | +900k / 38.6k | +379k / 32.9k | -0.4% / -13.0% / +27.0k |
| X1 + London L2 (LNC08 + LNB04 dcap 1) | +3945k | 70.3k | -39.7k | -31.5k | +902k / 38.6k | +379k / 32.9k | -0.3% / -13.0% / +27.0k |
| X2 NY-FIB cool 120 | +3926k | 68.6k | -41.8k | -31.5k | +903k / 33.8k | +372k / 32.9k | -0.8% / -15.1% / +24.8k |
| X3 dcap 1 + cutat 45/-0.25R | +3891k | 70.3k | -40.2k | -29.2k | +878k / 38.6k | +376k / 24.6k | -1.7% / -13.0% / +26.5k |

HELD-OUT / WALK-FORWARD of the exact rows (whole book = the four sessions summed, NY AM / London replaced by the exact set):
```
TL3_EXS_NYX_X1 WHOLE BOOK by period DD: P0 38.6 vs 38.7 (inc +841 vs +896 k) / P1 70.3 vs 80.8 (inc +733 vs +708 k) / P2 49.8 vs 46.2 (inc +534 vs +537 k) / P3 53.1 vs 35.4 (inc +836 vs +794 k) / P4 47.6 vs 43.8 (inc +494 vs +533 k)
   10 windows: DD<=base 4/10, worst week>=base 10/10, mean DD +4.6%, income -0.9%, ww +13.0k; walk-forward better share 60%
   NY AM session alone: DD<=base 10/10, mean DD -16.9%, income -2.0%, ww +3.1k
TL3_EXS_NYX_X2 WHOLE BOOK by period DD: P0 33.8 vs 38.7 (inc +846 vs +896 k) / P1 68.6 vs 80.8 (inc +730 vs +708 k) / P2 49.8 vs 46.2 (inc +534 vs +537 k) / P3 53.1 vs 35.4 (inc +820 vs +794 k) / P4 47.6 vs 43.8 (inc +501 vs +533 k)
   10 windows: DD<=base 4/10, worst week>=base 9/10, mean DD +3.7%, income -1.1%, ww +12.0k; walk-forward better share 60%
   NY AM session alone: DD<=base 10/10, mean DD -18.0%, income -2.4%, ww +1.5k
TL3_EXS_NYX_X3 WHOLE BOOK by period DD: P0 38.6 vs 38.7 (inc +812 vs +896 k) / P1 70.3 vs 80.8 (inc +721 vs +708 k) / P2 58.6 vs 46.2 (inc +527 vs +537 k) / P3 48.6 vs 35.4 (inc +794 vs +794 k) / P4 41.3 vs 43.8 (inc +514 vs +533 k)
   10 windows: DD<=base 5/10, worst week>=base 5/10, mean DD +5.9%, income -2.7%, ww +6.1k; walk-forward better share 49%
   NY AM session alone: DD<=base 8/10, mean DD -13.1%, income -5.8%, ww +1.0k
```
Replay candidates for NY-FIB read at WHOLE-BOOK level (replay series replacing NY-FIB in the whole book):
```
j:DAYCAP1              whole inc -1% DD 70.3k ww -39.7k | 10 windows DD<=base 4, ww>=base 10, mean DD +4.3% inc -1.1% | per-period DD P0:37/39 P1:70/81 P2:49/46 P3:53/35 P4:48/44 | WF 60%
f:SIN0.5@+10           whole inc -4% DD 61.5k ww -52.3k | 10 windows DD<=base 6, ww>=base 10, mean DD -5.6% inc -3.8% | per-period DD P0:40/39 P1:61/81 P2:54/46 P3:39/35 P4:40/44 | WF 52%
f:SIN0.5@+20           whole inc -7% DD 52.7k ww -42.8k | 10 windows DD<=base 5, ww>=base 9, mean DD -9.0% inc -7.2% | per-period DD P0:53/39 P1:49/81 P2:48/46 P3:35/35 P4:36/44 | WF 73%
f:SIN0.34@+20          whole inc -9% DD 58.2k ww -35.2k | 10 windows DD<=base 5, ww>=base 8, mean DD -5.8% inc -9.5% | per-period DD P0:58/39 P1:40/81 P2:50/46 P3:35/35 P4:36/44 | WF 72%
f:SOUT0.33@-40         whole inc -5% DD 79.8k ww -63.0k | 10 windows DD<=base 10, ww>=base 9, mean DD -5.4% inc -4.8% | per-period DD P0:36/39 P1:80/81 P2:45/46 P3:32/35 P4:36/44 | WF 78%
f:SOUT0.5@-40          whole inc -8% DD 82.6k ww -61.1k | 10 windows DD<=base 6, ww>=base 9, mean DD -5.4% inc -7.2% | per-period DD P0:35/39 P1:83/81 P2:45/46 P3:33/35 P4:31/44 | WF 78%
J:DAYCAP1+CUT45        whole inc -0% DD 70.3k ww -39.7k | 10 windows DD<=base 5, ww>=base 4, mean DD +3.2% inc -1.0% | per-period DD P0:37/39 P1:70/81 P2:54/46 P3:49/35 P4:41/44 | WF 57%
J:DAYCAP1+SIN.5@10     whole inc -5% DD 57.9k ww -40.3k | 10 windows DD<=base 4, ww>=base 7, mean DD -0.8% inc -5.0% | per-period DD P0:29/39 P1:58/81 P2:55/46 P3:39/35 P4:54/44 | WF 63%
b:CUT45@0.25           whole inc -1% DD 80.8k ww -66.7k | 10 windows DD<=base 5, ww>=base 5, mean DD +6.6% inc -1.5% | per-period DD P0:39/39 P1:81/81 P2:51/46 P3:48/35 P4:43/44 | WF 57%
h:pos<=0.2[veto]       whole inc +2% DD 85.7k ww -71.6k | 10 windows DD<=base 1, ww>=base 6, mean DD +4.4% inc +0.9% | per-period DD P0:39/39 P1:86/81 P2:48/46 P3:34/35 P4:46/44 | WF 34%
```

## 7. RECOMMENDATION PER BOOK (code-level definitions; all computable live from the book's own closed trades, no lookahead)
Definitions used by every rule: trading day = ET day rolling at 18:00 ET; FULL STOP of a trade = it exits through its resting stop at the ORIGINAL stop level (exit 'Stop' with loss >= 0.75 x that trade's stop distance, which is the engine's own definition in dx_algo_ir; my facts used loss within 6 pts of the stop, difference 8 of 469).

**NY-FIB (MF1, 120-pt stop): DAY CAP 1, i.e. after the first full stop of the trading day, NY-FIB takes no further entry that day (either side).** Live code: keep fs_today per trading day; on every NY-FIB exit with exit_reason == Stop and (entry - exit)*side >= 0.75 * stop_pts: fs_today += 1; at every NY-FIB signal: if fs_today >= 1 skip the signal. Reset at 18:00 ET. Engine key: algo['MF1']['ir'] = {'dcap': 1} on hook dx_algo_ir (set TL3_EXS_NYX_X1). Equivalent alternative with slightly better L6M and whole-book DD: cool = 120 minutes (no entry within 120 min after a full stop; set TL3_EXS_NYX_X2). Evidence (exact, 37 months, in-sample): NY AM session income -1.4% (+1660k vs +1684k), session DD 69.9k -> 65.8k, worst day -33.8k -> -21.9k; whole book +3934k (-0.6%) / DD 80.8k -> 70.3k / worst week -66.7k -> -39.7k / worst day -42.9k -> -31.5k. HELD-OUT: NY-FIB alone fixed rule DD at or below base in 10 of 10 two-period windows (mean -13.6%, income -4.2%, worst week >= base 8 of 10); NY AM session exact 10 of 10 (DD -16.9%, income -2.0%); whole-book worst week >= base 10 of 10 (+13.0k mean); whole-book max DD only 4 of 10 windows (the gain is the March 2026 episode; elsewhere neutral to worse); walk-forward better share 70% (NY-FIB alone) / 60% (whole book), bar 58%. WHY IT WORKS: 320 of 781 trading days have a NY-FIB full stop, 101 of them two or more (up to 6 in a day); the trades entered after the first full stop of a day net about zero, so removing 1016 of 3537 trades costs 24k of 1054k and removes the multi-full-stop days that make the worst days and weeks. NOT recommended on NY-FIB (all failed held-out or cost too much): tighter fixed stop 100/90/80/60 (income -23% to -52%), early cut by time and depth (exact X3: DD +4.3% worse), no-follow-through exit, structure / ATR stop, break-even steps, flow / VWAP landscape exit, entry filters, stop-and-reverse hedge. SECOND CHOICE if a bigger drawdown cut is wanted at a real income price: scale-in (enter half at the signal, the other half when the trade is +20 pts in favour): NY-FIB alone DD -35%, worst week +16k, income -25% (-14% DD at equal income); held-out 10 of 10 windows; whole book income -7%, DD 52.7k, worst week -42.8k. No engine hook for scale-in (the 'readd' action exists only after a part exit), so this is replay only until a hook is built.

**KO_NMC01 (MF6, stop 120 / target 60, 1-2 lots): nothing passes; keep as is.** At most one full stop per day, so a day cap is inert; tighter stops (S100 -21% income, DD -10%), time cuts, flow exits and entry filters fail walk-forward (6-45%) or held-out. Only a part exit (sell 1/3 at -40 pts) cuts DD 13% for -19% income (equal-income gain +7% worse); not recommended.

**KO_LNC08 (MF5, 120/120): day cap 1 (dx_algo_ir dcap = 1 on MF5), small and free.** Exact: London +2.0% income (+423k vs +414k), DD unchanged 24.9k, worst day -9.8k -> -9.0k; replay on the book alone +10% income, DD unchanged, fixed-rule held-out DD at or below base 8 of 10, income +7.6%. LNC08's full stops are slow (median 114 minutes held, only 2% beyond -0.5R after 5 minutes), so speed cuts do nothing; the structure / ATR / scale-in rows that cut its own DD 30-40% give up 7-16% income and fail walk-forward (36-49%).

**KO_LNB04 (MF13, 120/60): day cap 1 (dcap = 1 on MF13), small and free.** Exact London L2 (LNC08 + LNB04): +2.6% income, DD unchanged; replay book alone +4% income, held-out DD at or below base 9 of 10 (mean -11.9%), worst week >= base 10 of 10.

**KO_LNA03 (MF11, 120/120, x3 lots): nothing to do** (2 full stops in 773 trades: it leaves through its 60-minute time exit). **NY PM MF2 (120): nothing to do** (0 stops at 120; its EarlyCut exits at about -97 pts, 129 trades, are the effective stop). **Asia v1: no book with a stop >= 100.** NY PM MF3 (stop 80, reference only): scale-out of one third at -54 pts (ir_mgr part [0.67, 0.33]) income -4% (held-out -7%), DD -13%, worst week +2.8k, held-out 10 of 10 on DD and worst week, walk-forward 75%: worth an exact rerun by the NY PM owner; not run here (outside the 100-pt scope).

CONFIDENCE: replay rows are in-sample trade-level with frozen layers and market fills at the second close (stated in sec 2); the day cap itself is confirmed by the exact engine. The whole-book drawdown benefit is one episode (March 2026) plus a robust worst-week gain; do not quote it as a general 13% drawdown cut.

## 8. EXACT part-exit rows on NY-FIB (ir_mgr key part [0.33, 0.33] = at open <= -0.33 x stop sell one third of the lots at market, once; sets TL3_EXS_NYX_X5 = part alone, X6 = dcap 1 + part; exact, 37 months, in-sample)
```
| NY AM as built | +1684k | 69.9k | -48.0k | -33.8k | +479k / 69.9k | +91k / 69.9k | +0.0% / +0.0% / +0.0k |
| WHOLE as built | +3958k | 80.8k | -66.7k | -42.9k | +961k / 38.7k | +355k / 33.0k | +0.0% / +0.0% / +0.0k |
| X5 NY-FIB part 1/3 of lots at -0.33R (NY AM session) | +1524k | 65.8k | -42.0k | -31.2k | +444k / 59.3k | +74k / 59.3k | -9.5% / -5.8% / +5.9k |
| X5 NY-FIB part 1/3 of lots at -0.33R (whole book) | +3798k | 76.3k | -64.2k | -39.6k | +926k / 42.2k | +337k / 33.5k | -4.0% / -5.5% / +2.4k |
   whole: DD<=base 6/10, ww>=base 7/10, mean DD -1.6%, inc -4.0%; NY AM: DD<=base 9/10 mean DD -7.5% inc -8.8%; WF whole 67%
| X6 dcap 1 + part 1/3 at -0.33R (NY AM session) | +1553k | 55.4k | -42.0k | -20.5k | +396k / 38.3k | +103k / 38.3k | -7.8% / -20.8% / +5.9k |
| X6 dcap 1 + part 1/3 at -0.33R (whole book) | +3827k | 69.5k | -40.8k | -29.9k | +877k / 37.2k | +367k / 32.3k | -3.3% / -13.9% / +25.8k |
   whole: DD<=base 5/10, ww>=base 9/10, mean DD -2.9%, inc -3.4%; NY AM: DD<=base 10/10 mean DD -30.1% inc -7.5%; WF whole 64%
| X1 dcap 1 (NY AM session) | +1660k | 65.8k | -48.0k | -21.9k | +417k / 52.9k | +116k / 52.9k | -1.4% / -5.9% / +0.0k |
| X1 dcap 1 (whole book) | +3934k | 70.3k | -39.7k | -31.5k | +898k / 38.6k | +379k / 32.9k | -0.6% / -13.0% / +27.0k |
   whole: DD<=base 4/10, ww>=base 10/10, mean DD +4.6%, inc -0.9%; NY AM: DD<=base 10/10 mean DD -16.9% inc -2.0%; WF whole 60%
```
READING: X6 (day cap 1 + one third off at -0.33R) is the DEEPER exact option for NY-FIB: NY AM session DD 69.9k -> 55.4k (-20.8%), worst day -33.8k -> -20.5k, worst week -48.0k -> -42.0k, income -7.8%; whole book DD 69.5k (-13.9%), worst week -40.8k, income -3.3%; held-out: NY AM session DD at or below base in 10 of 10 windows (mean -30.1%, income -7.5%), whole-book worst week >= base 9 of 10, whole-book DD 5 of 10 (same March-2026 concentration), walk-forward whole 64%. At equal income the NY AM DD is about 60.1k vs 69.9k (-14%). The part alone (X5) costs 9.5% income for -5.8% DD: only worth it together with the day cap. Code: ir = {'part': [0.33, 0.33]} in the manager params of MF1 (plus algo['MF1']['ir'] = {'dcap': 1} on hook dx_algo_ir); needs >= 2 lots (NY-FIB trades 3 or 6 lots), the engine rounds the share.

## 9. IS THE DAY CAP PROVEN ON WHOLE-BOOK MAX DRAWDOWN? (EX-STOP, DIRECTIVE 1930Z part 2; exact X1 series for NY-FIB dcap 1 inside the whole book; episodes = every peak-to-trough drawdown of the as-built whole-book daily series with depth >= 15k, 52 of them; code/ex_stop/proof.py)
What would have to be true for PROVEN: (T1) the cap shortens the drawdown inside most independent episodes, and not only the one deepest one (sign test); (T2) the max-DD gain survives deleting the deepest episode (leave-one-episode-out); (T3) a null of the same number of removed NY-FIB trades at random, or the same per-day block counts moved to random days, rarely does as well (p <= 5%) on DD and worst week; (T4) DD at or below base in at least 8 of 10 two-period windows; (T5) same sign in every period P0..P4 separately.
```
EPISODES of the as-built whole book (peak -> trough, depth >= 15k) and what the exact NY-FIB day cap (X1) does inside each
| episode peak | trough | base depth | capped: worst point vs the same peak | capped P&L peak->trough vs base P&L | effect |
|---|---|---|---|---|---|
| 2023-04-26 | 2023-07-11 | 35.8k | 35.8k | -35.8k vs -35.8k | same |
| 2023-10-02 | 2023-10-03 | 18.1k | 20.2k | -20.2k vs -18.1k | worse |
| 2024-01-01 | 2024-01-04 | 22.3k | 27.5k | -27.5k vs -22.3k | worse |
| 2024-02-04 | 2024-02-07 | 22.5k | 24.1k | -24.1k vs -22.5k | worse |
| 2024-03-07 | 2024-03-12 | 20.1k | 1.6k | -0.2k vs -20.1k | better |
| 2024-03-17 | 2024-03-28 | 32.4k | 31.9k | -31.9k vs -32.4k | better |
| 2024-04-11 | 2024-04-16 | 31.7k | 26.5k | -26.5k vs -31.7k | better |
| 2024-05-01 | 2024-05-15 | 49.6k | 31.5k | -31.5k vs -49.6k | better |
| 2024-06-10 | 2024-06-27 | 43.8k | 37.6k | -37.6k vs -43.8k | better |
| 2024-07-17 | 2024-07-19 | 17.4k | 29.2k | -28.0k vs -17.4k | worse |
| 2024-08-01 | 2024-08-06 | 28.3k | 8.3k | -7.0k vs -28.3k | better |
| 2024-08-25 | 2024-09-05 | 40.5k | 47.6k | -47.6k vs -40.5k | worse |
| 2024-09-15 | 2024-09-24 | 35.1k | 18.9k | -14.6k vs -35.1k | better |
| 2024-10-16 | 2024-10-23 | 26.3k | 21.8k | -21.8k vs -26.3k | better |
| 2024-10-31 | 2024-11-04 | 15.8k | 20.8k | -20.8k vs -15.8k | worse |
| 2024-11-10 | 2024-11-25 | 18.0k | 22.8k | -22.8k vs -18.0k | worse |
| 2024-12-17 | 2024-12-19 | 23.4k | 18.8k | -18.8k vs -23.4k | better |
| 2024-12-22 | 2024-12-26 | 21.5k | 23.8k | -22.2k vs -21.5k | worse |
| 2025-01-01 | 2025-01-02 | 26.3k | 12.6k | -12.6k vs -26.3k | better |
| 2025-01-12 | 2025-01-14 | 23.2k | 12.9k | -12.9k vs -23.2k | better |
| 2025-01-16 | 2025-01-21 | 31.8k | 27.9k | -27.9k vs -31.8k | better |
| 2025-03-04 | 2025-03-06 | 26.9k | 12.5k | -12.5k vs -26.9k | better |
| 2025-03-13 | 2025-03-14 | 17.6k | 5.5k | -5.5k vs -17.6k | better |
| 2025-03-20 | 2025-03-25 | 35.4k | 33.1k | -33.1k vs -35.4k | better |
| 2025-04-07 | 2025-04-10 | 29.7k | 8.5k | -8.5k vs -29.7k | better |
| 2025-04-14 | 2025-04-15 | 29.8k | 15.4k | -15.4k vs -29.8k | better |
| 2025-05-14 | 2025-05-16 | 31.8k | 34.1k | -34.1k vs -31.8k | worse |
| 2025-05-29 | 2025-05-30 | 26.4k | 16.8k | -16.8k vs -26.4k | better |
| 2025-06-16 | 2025-06-19 | 25.9k | 27.6k | -27.6k vs -25.9k | worse |
| 2025-07-06 | 2025-07-07 | 19.9k | 19.9k | -19.9k vs -19.9k | same |
| 2025-07-10 | 2025-07-17 | 46.2k | 49.8k | -49.8k vs -46.2k | worse |
| 2025-08-10 | 2025-08-12 | 23.8k | 16.9k | -16.9k vs -23.8k | better |
| 2025-09-02 | 2025-09-04 | 27.2k | 14.5k | -14.5k vs -27.2k | better |
| 2025-09-24 | 2025-10-01 | 16.1k | 18.2k | -18.2k vs -16.1k | worse |
| 2025-10-23 | 2025-10-31 | 39.1k | 32.7k | -32.7k vs -39.1k | better |
| 2025-12-23 | 2025-12-29 | 19.0k | 18.5k | -18.5k vs -19.0k | better |
| 2026-01-13 | 2026-01-14 | 27.6k | 11.6k | -11.6k vs -27.6k | better |
| 2026-02-03 | 2026-02-05 | 32.8k | 4.6k | -4.6k vs -32.8k | better |
| 2026-02-17 | 2026-02-19 | 22.7k | 22.9k | -22.9k vs -22.7k | worse |
| 2026-03-08 | 2026-03-12 | 28.3k | 20.6k | -20.6k vs -28.3k | better |
| 2026-03-23 | 2026-03-30 | 80.8k | 51.7k | -44.3k vs -80.8k | better |
| 2026-04-20 | 2026-04-21 | 15.8k | 7.5k | -7.5k vs -15.8k | better |
| 2026-05-28 | 2026-06-01 | 24.0k | 10.5k | -10.5k vs -24.0k | better |
| 2026-06-09 | 2026-06-10 | 35.7k | 5.0k | -5.0k vs -35.7k | better |
| 2026-06-15 | 2026-06-18 | 18.4k | 7.0k | -1.4k vs -18.4k | better |
| 2026-06-23 | 2026-06-26 | 38.7k | 35.2k | -35.2k vs -38.7k | better |
| 2026-06-30 | 2026-07-01 | 24.6k | 16.5k | -16.5k vs -24.6k | better |
| 2026-08-12 | 2026-08-13 | 22.2k | 7.8k | -7.8k vs -22.2k | better |
| 2026-08-25 | 2026-08-28 | 25.9k | 12.3k | -12.2k vs -25.9k | better |
| 2026-09-06 | 2026-09-10 | 33.0k | 32.9k | -32.9k vs -33.0k | better |
| 2026-09-24 | 2026-09-30 | 19.9k | 6.9k | -6.9k vs -19.9k | better |
| 2026-10-25 | 2026-10-26 | 23.5k | 2.8k | -2.8k vs -23.5k | better |
episodes >= 15k: 52, cap better in 37, worse in 13
>=10k 71 better 44
>=20k 41 better 32
>=25k 29 better 24

LEAVE-ONE-EPISODE-OUT: whole-book max DD base vs capped after deleting the days of the episode (peak to recovery) from both series
  without 2026-03-23..2026-04-16 (base depth 80.8k): base DD 49.6k, capped DD 53.1k, income +3944k vs +3901k
  without 2024-05-01..2024-05-31 (base depth 49.6k): base DD 80.8k, capped DD 70.3k, income +3924k vs +3890k
  without 2025-07-10..2025-08-05 (base depth 46.2k): base DD 80.8k, capped DD 70.3k, income +3930k vs +3915k
  without 2024-06-10..2024-07-01 (base depth 43.8k): base DD 80.8k, capped DD 70.3k, income +3945k vs +3915k
  without 2024-08-25..2024-09-12 (base depth 40.5k): base DD 80.8k, capped DD 70.3k, income +3953k vs +3932k
  without 2025-10-23..2025-12-12 (base depth 39.1k): base DD 80.8k, capped DD 70.3k, income +3930k vs +3892k
  without Mar-Apr 2026: base DD 49.6k capped DD 53.1k

10 worst base weeks: base [-66.7, -34.7, -29.6, -28.7, -26.5, -20.0, -18.7, -18.3, -18.1, -15.9] | capped [-39.7, -28.3, -18.9, -28.7, -32.3, -21.7, -10.5, -18.2, -18.1, -2.3] | better in 5 of 10, worse in 2

NULLS (1000 draws each; capped actual: DD 70.3k, worst week -39.7k, income +3934k; blocked trades 1016)
  A same count of NY-FIB trades removed at random: DD median 78.4k, share of draws with DD <= capped 31.5%; worst week median -58.7k, share with worst week >= capped 6.8%; income median +3662k
  B the same per-day block counts moved to random other days: DD median 80.0k, share of draws with DD <= capped 21.6%; worst week median -63.3k, share with worst week >= capped 4.5%; income median +3874k
```
VERDICT: T1 PASS (episode depth better in 37 of 52 episodes >= 15k, worse in 13; >= 25k: 24 of 29; sign test p < 0.01). T2 FAIL: delete Mar-Apr 2026 and the whole-book max DD is 49.6k base vs 53.1k capped, i.e. the headline max-DD gain IS the March 2026 episode (80.8k -> 51.7k at the same peak); other deep episodes are mixed (2024-05 49.6k -> 31.5k better, 2025-07 46.2k -> 49.8k worse, 2024-08 40.5k -> 47.6k worse). T3 DD FAIL (random same-count removal reaches DD <= 70.3k in 31.5% of draws, day-shifted 21.6%), worst week borderline PASS (6.8% / 4.5%); the random nulls lose 7.5% / 2.1% of income (median), the cap 0.6%, so the cap is a much cheaper way to remove trades, not a proven DD lever. T4 FAIL (4 of 10). T5: per period DD P0 38.6 vs 38.7, P1 70.3 vs 80.8, P2 49.8 vs 46.2, P3 53.1 vs 35.4, P4 47.6 vs 43.8: better in 2 of 5. So: PROVEN for shorter episode drawdowns and for the worst week (10 of 10 windows, 5 of the 10 worst weeks better, 2 worse, worst base week -66.7k -> -39.7k); NOT proven for the single whole-book max DD number.

## 10. THE SAME DAY CAP (dx_algo_ir dcap 1) EXACT ON THE OTHER >= 100-PT-STOP BOOKS, WHOLE BOOK, alone and combined (exact, 37 months, in-sample; sets TL3_EXS_NYX_X1 / X4 / X7 and TL3_EXS_LAF_L1..L4; whole book = Asia v1 + London v4-F1 + NY AM fib_J1G + NY PM live, the capped session set replacing the as-built one)
| day cap 1 (exact sets) on | whole income | max DD | worst week | worst day | L6M | L3M | vs whole as built | windows DD<=base / ww>=base | WF |
|---|---|---|---|---|---|---|---|---|---|
| as built | +3958k | 80.8k | -66.7k | -42.9k | +961k / 38.7k | +355k / 33.0k | +0.0% / +0.0% / +0.0k | 10/10 / 10/10 | 0% |
| NY-FIB (NY AM set) | +3934k | 70.3k | -39.7k | -31.5k | +898k / 38.6k | +379k / 32.9k | -0.6% / -13.0% / +27.0k | 4/10 / 10/10 | 60% |
| NMC01 (NY AM set) | +3934k | 80.8k | -66.7k | -42.9k | +952k / 38.7k | +355k / 33.0k | -0.6% / +0.0% / +0.0k | 8/10 / 9/10 | 6% |
| NY-FIB+NMC01 (NY AM set) | +3911k | 70.3k | -39.7k | -31.5k | +890k / 38.6k | +379k / 32.9k | -1.2% / -13.0% / +27.0k | 4/10 / 10/10 | 58% |
| LNC08 (London set) | +3966k | 80.8k | -66.7k | -42.9k | +962k / 38.7k | +354k / 33.0k | +0.2% / +0.0% / +0.0k | 10/10 / 10/10 | 18% |
| LNC08+LNB04 (London set) | +3968k | 80.8k | -66.7k | -42.9k | +965k / 38.7k | +354k / 33.0k | +0.3% / +0.0% / +0.0k | 10/10 / 10/10 | 19% |
| LNA03 (London set) | +3958k | 80.8k | -66.7k | -42.9k | +961k / 38.7k | +355k / 33.0k | +0.0% / +0.0% / +0.0k | 10/10 / 10/10 | 4% |
| LNC08+LNB04+LNA03 (London set) | +3968k | 80.8k | -66.7k | -42.9k | +965k / 38.7k | +354k / 33.0k | +0.3% / +0.0% / +0.0k | 10/10 / 10/10 | 19% |
| ALL FIVE: NY-FIB+NMC01 + LNC08+LNB04+LNA03 | +3921k | 70.3k | -39.7k | -31.5k | +893k / 38.6k | +379k / 32.9k | -0.9% / -13.0% / +27.0k | 4/10 / 10/10 | 58% |
| NY-FIB alone + LNC08+LNB04 | +3945k | 70.3k | -39.7k | -31.5k | +902k / 38.6k | +379k / 32.9k | -0.3% / -13.0% / +27.0k | 4/10 / 10/10 | 60% |
READING: NMC01 cap alone costs 0.6% of whole income (-24k) and changes no drawdown: do not switch on. LNC08 / LNB04 caps are free (+0.2% / +0.3% income, whole DD and worst week unchanged to the dollar because London never sets the whole-book drawdown): optional. LNA03 cap: inert (2 full stops). Combined five-book cap = NY-FIB result minus NMC01's cost; best combined row is NY-FIB + LNC08 + LNB04 (+3945k, DD 70.3k, worst week -39.7k).

## 11. STOP-GAP STUDY on the v82 d1 row (DIRECTIVE 2045Z; EX-STOP; d1 = R2_AS + R2_LO_cap + R2_NY_cap + R2_NPd, exact trades 16,329, 37 months; SLIPPED = EX-SLIP curves of code/ex_fit/r7_cost.py: entry curve on every fill, stop-gap curve on every 'Stop' exit (hard and trail/lock alike), market-exit curve on every other non-Target exit, Target free; code/ex_stop/slip.py, slipsim.py, slipgrid.py, slipseq.py, slipscore.py, slipho.py)
IDENTITY: the slipped replay with every rule OFF reproduces d1 slipped exactly: income +3,198k / max DD 55.8k / worst week -33.0k / worst day -28.0k (unslipped +3,788k / 45.1k / -28.9k; total cost 590k = 15.6% of income). The order text says +3,223k: that is the d1-ran row with the NP-BOND halt, my number is the v82 set R2_NPd as listed in EX_NYPM_V82_D1_ROWS.
### 11.1 FACTS: where the 590k goes (exact trades x EX-SLIP curves)
* By exit type: trail / lock stops in profit (4,579 trades) cost 273k (46%, $59.5 per trade); hard stops (3,456) 250k (42%, $72 per trade); entries 89k; market exits (time, ExAlgo, EarlyCut) only about 19k at the exit; targets cost nothing at the exit. So 'Stop' exits are 88% of the exit cost and the trail / lock stop is the biggest single line, not the full stop.
* By session: Asia 156k (16.1% of its income), London 87k (16.8%), NY AM 247k (15.1%), NY PM 100k (15.1%). NY AM trail/lock stops alone 143k, NY AM hard stops 87k, Asia hard stops 90k, NY PM trail/lock 84k.
* Books paying most per dollar earned (cost / unslipped book income): NY AM MF7 (NMA04 x2, stop 60) 47%, London MF9 (LNB07, stop 30) 47%, Asia MF2 (MX16, stop 30) 23%, NY AM MF1 (NY-FIB) 21% (145k), London MF14 21%, NY PM MF3 (stop 80) 20%, Asia MF4 19%, London MF7 18%; cheapest: London MF13 2%, NY AM MF6 (NMC01) 3%, London MF5 (LNC08) 5%, NY PM MF2 7%, NY AM MF8 7%, Asia MF1 9%.
* By stop size: stops <= 20 pts $106 per trade (many lots), 21-40 pts 24.8% of income (the worst bucket: 3,467 trades, 162k), 71-100 pts 22.5%, 101-130 pts 11.7%; by lots: per trade cost grows from $22 (1-2 lots) to $156 (7-8 lots) because the stop curve is steep in size.
* By entry hour (ET): cost is 10-17% of income in the liquid hours (09:xx 12.5%, 10:xx 17%, 12:xx 10.6%, 19:xx 10.8%) and 25-75% in thin hours (03-04:xx 26%, 07-08:xx 26-74%, 11:xx 36%, 14:xx 33%, 18:xx 65%).
Full tables: code/ex_stop/slip.py output (by session, book, exit type, session x exit type, stop size, hour, lots).
### 11.2 IDEAS TESTED (replay on the exact trade lists + 1-s tape paths, SLIPPED scoring: a replaced exit is charged its new class; rules applied by session; whole-book = d1 with that session's books replaced; 90 rules x 4 sessions + all)
A market exit decided 1-20 pts BEFORE the stop level (market class instead of the stop class; fill at the worse of the trigger and the second's close). B limit take-profit (full or one third / half at 0.25-1.5 R, fills only if the tape trades through). C scratch limit (after an adverse move of d R a limit at -s R fills on the way back, free). D earlier exits that already exist as keys (CUT N min at -x R, no-follow-through, tighter stop at 0.83 / 0.67 x, part exit of 1/3 or 1/2 at -R). E fewer re-entries after a hard stop (day cap 1/2, cool-down 15-120 min, same-side skip 60 / 120 min, next trade half size). NOT TESTED (with the reason): trail / lock stops 'in quieter places' and market-on-approach for the LOCK stops: the replay has no per-second lock level path (a lock level moves with the peak), using the final level would look ahead, an honest test needs an exact rerun with new G / TR keys (EX-FIT's grid has the keys; their slipped re-score is EX-REGIME's job); stop PLACED BEYOND the level (wider stop): the path ends at the original exit and the later exit schedule of each book is unknown, would need rebuilt event files and exact reruns; a replay would be a guess.
RESULTS (whole book, slipped; base +3,198k / 55.8k / -33.0k; last 26 wks +718k / 37.3k / -20.2k; last 13 wks +318k / 37.3k / -20.2k):
* Leaving earlier does not pay for the gap: market exit 1 pt before the stop: income -1.0%, DD 54.1k (-1.7k), worst week -31.9k, walk-forward 81%, held-out DD <= base 8/10 and worst week 10/10 (the only broad, tiny gain; last 13 wks DD 35.9k vs 37.3k, worst week -18.6k vs -20.2k); 2 pts: -3.1% income; 3 / 5 / 8 / 12 / 20 pts: -6% / -12% / -16% / -18% / -23% of income and NY AM DD gets WORSE (+7 to +12k): the stop gap (4-9 ticks) is smaller than the winners cut by moving the exit even 3 pts inward. Stop-class vs market-class cost saving is real per trade (about $20 per lot) but is eaten by price.
* Limit exits (B, C): losers on all but a few rows: limit target 0.25 R on Asia -767k income; scratch-limit on Asia DD -14.8k but income -301k and recent DD +2.0k; none passes.
* Existing earlier-exit keys (D) on slipped numbers: best cheap rows are NY PM CUT45 min at -0.5 R (+24k income, DD 55.8k -> 52.4k, worst week +0.7k, held-out DD 10/10 but walk-forward 39% and recent windows unchanged), NY AM no-follow-through 45 min / +20 pts under water (income +14k, DD 50.3k, last 13 wks DD 30.6k vs 37.3k, held-out 7/10, walk-forward 54%), Asia CUT 5 min at -0.5 R (DD 50.5k, worst week WORSE -27.5k recent, walk-forward 61%). The bigger DD cuts cost income (NY PM CUT10 at -0.33 R: DD 45.1k but worst week -36.5k, held-out 7/10, walk-forward 39%).
* Fewer re-entries (E): London same-side skip 120 min after a hard stop: income +1k, DD 48.0k (-7.7k), worst week -30.8k, held-out DD 8/10 and worst week 8/10, walk-forward 55% (below the 58% bar), last 13 wks DD 36.0k vs 37.3k; Asia half size on the next trade -108k income for -12k DD; NY PM day cap / cool-down: DD -3.5k to -4.9k for -20k to -30k income, walk-forward 12-22%; day cap 2 inert.
* RE-PICK across the whole grid (pick one rule x one session on 3 of 5 periods, DD first with income >= 98% of base, read on 2; 10 splits): DD at or below base 3/10, worst week 6/10, mean DD +4.8%: nothing in this family generalises as a selected rule; only fixed rules chosen for a reason (above) show up positive.
JOINT of the best few (slipped, additive deltas, overlaps flagged): mstop1 + London same-side 120: +3,168k (-0.9%), DD 45.7k (-18%), worst week -29.9k, last 26 wks DD 35.4k, last 13 wks DD 34.5k, walk-forward 76%, held-out DD 7/10 / worst week 8/10, mean DD -7.6%. London same-side + NY AM NFT45/+20 + NY PM CUT45 at -0.5 R: +3,237k (+1.2%), DD 48.9k (-12%), worst week -32.4k, last 13 wks DD 29.3k, held-out DD only 5/10, walk-forward 69%. All four: +3,206k, DD 45.2k, worst week -31.9k, last 13 wks DD 27.8k / worst week -15.3k, held-out DD 5/10 (worst week 10/10), walk-forward 70%.
VERDICT: no way to pay materially less of the stop gap works on slipped numbers. The gap is what the market charges for being inside a fast move; the available cheaper exits give back more price than the gap saves. What is left is small and in-sample selected: (i) market exit 1 pt before the resting stop (all sessions): about -1% income for -1.7k DD and -1.1k worst week, the only rule with walk-forward 81% and worst week 10/10; (ii) London same-side skip 120 min after a hard stop (income-neutral, DD -7.7k, walk-forward 55%). Neither is proven (selection from ~350 rule x session rows; re-pick 3/10). The levers that matter more are outside this study: fewer / larger-gap-per-lot trades (cost per trade grows with lots: size is the dominant driver, see by-lots table) and the trail / lock stop (46% of cost), which needs exact reruns with new G / TR keys, not a replay.

## 12. NY PM NEW BOOKS vs the d1 whole book (DIRECTIVE 2142Z item d; EX-STOP; ENGINE numbers, no slippage; code/ex_stop/npadd.py, npgreedy.py, build_keys2.py)
Base = d1 (R2_AS + R2_LO_cap + R2_NY_cap + R2_NPd; NY PM live NP-BOND dcap 1 + NP-DOW), exact: +3788k / max DD 45.1k / worst week -28.9k / worst day -27.0k / last 26 wks +846k, DD 33.2k. Add-ons = the exact 1-lot bare series of the 28 exact NY PM cells (TL3_HF_NPA01..10, NPB01..10, NPC01..08; 19 positive in all five periods), added linearly at 1-3 lots (no NY PM layers on them: an upper bound on size effects; the ext / full layer variants are in EX-NYPM's np_grid runs).
### 12.1 What the remaining gate leads are (item 1)
Of the 74 FULL-1 + 36 PASS gate cells, 55 are non-L2 and non-xmarket; 28 of them have not been run exact (autopilot/NYPM_REMAINING_LEADS.csv, vname NPD01..28). Only 4 of the 28 have a trigger family that NPA/NPB/NPC did not use (stoch_cross_zone LT2420, ma_hma_price LT2223 / LT2172, profile_va_reject LT2505); 13 are confluence_u3a (the same trigger as NPA01/04 and NPB02), the rest manual_macd_zero, libosc_demarker, tape_div fade, adx_di cross, avwap fade. Exact runs of these need the NY PM tape store (_nypm: ladP bars, L2 ext reader) which is not on this box: EX-NYPM was asked to dump / build the NPD sets (message sent); the reads below are for the 28 already-exact cells.
### 12.2 Single add-ons to d1 (full table: scratch npadd1.txt; selection; 1-3 lots)
| NPA04 | 0.01 | 1 | +3828k (+40k) | 45.5k | -29.0k | -27.0k | +857k / 33.1k | 6/10 / 4/10 | -2.3% / +13k | 45.0k (-0.1%) |
| NPA04 | 0.01 | 2 | +3867k (+79k) | 45.9k | -29.0k | -27.0k | +865k / 33.1k | 6/10 / 3/10 | -4.2% / +27k | 45.0k (-0.2%) |
| NPA04 | 0.01 | 3 | +3907k (+119k) | 46.3k | -29.1k | -27.0k | +872k / 33.0k | 6/10 / 3/10 | -5.6% / +40k | 44.9k (-0.3%) |
| NPA09 | 0.04 | 1 | +3853k (+64k) | 43.9k | -27.4k | -25.8k | +863k / 33.1k | 8/10 / 6/10 | -3.4% / +27k | 43.2k (-4.3%) |
| NPA09 | 0.04 | 2 | +3917k (+128k) | 48.6k | -28.5k | -25.4k | +877k / 33.1k | 8/10 / 5/10 | -3.8% / +53k | 47.0k (+4.3%) |
| NPA09 | 0.04 | 3 | +3981k (+193k) | 58.1k | -29.7k | -25.5k | +890k / 33.1k | 4/10 / 3/10 | +0.6% / +80k | 55.3k (+22.7%) |
| NPA10 | -0.01 | 1 | +3836k (+47k) | 43.9k | -28.7k | -27.0k | +854k / 32.0k | 7/10 / 10/10 | -2.7% / +15k | 43.3k (-3.9%) |
| NPA10 | -0.01 | 2 | +3883k (+95k) | 42.7k | -28.6k | -27.0k | +858k / 30.8k | 6/10 / 10/10 | -2.7% / +29k | 41.7k (-7.6%) |
| NPA10 | -0.01 | 3 | +3930k (+142k) | 41.8k | -28.5k | -27.0k | +863k / 29.6k | 5/10 / 8/10 | -1.3% / +44k | 40.3k (-10.6%) |
| NPB01 | 0.06 | 1 | +3816k (+27k) | 45.0k | -28.6k | -27.4k | +854k / 33.2k | 10/10 / 8/10 | -1.0% / +12k | 44.7k (-0.8%) |
| NPB01 | 0.06 | 2 | +3843k (+54k) | 45.0k | -28.3k | -27.9k | +859k / 33.2k | 10/10 / 8/10 | -2.0% / +24k | 44.3k (-1.7%) |
| NPB01 | 0.06 | 3 | +3870k (+81k) | 44.9k | -28.0k | -28.4k | +863k / 33.2k | 10/10 / 8/10 | -2.8% / +36k | 44.0k (-2.5%) |
| NPB04 | 0.02 | 1 | +3935k (+147k) | 43.9k | -27.2k | -29.3k | +874k / 33.4k | 7/10 / 5/10 | -1.9% / +43k | 42.3k (-6.2%) |
| NPB04 | 0.02 | 2 | +4082k (+294k) | 43.5k | -27.4k | -31.7k | +898k / 37.4k | 6/10 / 5/10 | -0.7% / +86k | 40.3k (-10.5%) |
| NPB04 | 0.02 | 3 | +4229k (+441k) | 48.8k | -28.0k | -34.0k | +922k / 42.1k | 5/10 / 4/10 | +3.4% / +129k | 43.7k (-3.1%) |
| NPB05 | -0.02 | 1 | +3856k (+68k) | 43.9k | -27.9k | -27.0k | +863k / 35.6k | 7/10 / 8/10 | -0.8% / +23k | 43.1k (-4.3%) |
| NPB05 | -0.02 | 2 | +3924k (+136k) | 42.7k | -26.9k | -27.0k | +877k / 38.0k | 7/10 / 8/10 | -1.2% / +46k | 41.2k (-8.5%) |
| NPB05 | -0.02 | 3 | +3992k (+204k) | 44.2k | -25.9k | -27.0k | +890k / 40.4k | 6/10 / 8/10 | -0.0% / +69k | 42.0k (-6.9%) |
| NPC02 | -0.03 | 1 | +3831k (+42k) | 43.5k | -28.5k | -26.2k | +859k / 33.2k | 8/10 / 5/10 | -3.0% / +15k | 43.0k (-4.6%) |
| NPC02 | -0.03 | 2 | +3873k (+85k) | 41.9k | -30.8k | -25.4k | +868k / 33.1k | 8/10 / 4/10 | -5.4% / +30k | 41.0k (-9.1%) |
| NPC02 | -0.03 | 3 | +3916k (+127k) | 43.3k | -33.0k | -25.4k | +877k / 33.1k | 8/10 / 4/10 | -4.8% / +45k | 41.9k (-7.0%) |
| NPC06 | -0.00 | 1 | +3934k (+146k) | 41.8k | -29.3k | -25.4k | +879k / 34.4k | 7/10 / 3/10 | -2.5% / +44k | 40.3k (-10.7%) |
| NPC06 | -0.00 | 2 | +4080k (+292k) | 45.7k | -32.5k | -25.4k | +909k / 36.5k | 6/10 / 3/10 | +0.4% / +88k | 42.5k (-5.8%) |
| NPC06 | -0.00 | 3 | +4226k (+437k) | 51.0k | -35.6k | -25.4k | +939k / 40.0k | 1/10 / 3/10 | +6.7% / +132k | 45.7k (+1.3%) |
READING: the new NY PM books add income (+27k to +440k at 1-3 lots) and none of them lowers the d1 whole-book max DD in a way that holds on the 10 held-out windows. Best at equal income: NPC06 x1 (+146k, DD 41.8k = -7%; at equal income -10.7%; held-out DD <= base 7/10, worst week >= base 3/10, L26 DD +1.2k WORSE), NPC02 x2 (-9.1% at equal income, 8/10 DD but worst week 4/10), NPB05 x2 (-8.5%, 7/10 DD, 8/10 worst week; recent L6M DD +4.8k WORSE), NPB04 x2 (+294k, DD 43.5k, 6/10), NPA10 x2-3 (DD -10% at equal income, 5-6/10, worst week 10/10). NPB01 and NPA04 (the earlier trio members) hold 10/10 on DD held-out against the as-built NY PM but only -0.8% / -0.1% at equal income against d1 (the day cap on NP-BOND already removed what they hedged).
### 12.3 Packs of several (item 2, 5)
GREEDY lots (<= 3 per cell, <= 10 lots, DD first, income not below d1) picked on 3 of 5 periods and read on the other 2, 10 splits: DD at or below d1 in 6 of 10, worst week 6 of 10, mean DD +0.6%, mean income +89k per window. Pick frequency: NPC06 6, NPA04 4, NPA10 4, NPB04 3, NPB09 3. The full-sample greedy is one lot of NPC06: +3934k / DD 41.8k / worst week -29.3k / worst day -25.4k, L13 DD 34.4k vs 33.2k, L26 DD 34.4k vs 33.2k (worse), walk-forward 54% (bar 58%). RESULT: the new NY PM books ADD INCOME next to the live NY PM books (about +90k per held-out window, +146k in-sample for one lot of NPC06) but do NOT lower held-out whole-book drawdown against d1; nothing here is proven for max DD. The whole-book DD (45.1k, March 2026) is not a NY PM drawdown, which is why NY PM add-ons cannot fix it.
### 12.4 Give-back keys (item 3)
Key sets for NPC06, NPB04, NPB05, NPA10, NPC02 (12 settings each: REF, G 75/50, 85/50, 75/30, 67/50, TR50, G75-30+TR50, no-target G75/50 and TR50, cutat 15 / 30, stuck 30; exact 1-lot, 42 months; sets TL3_EXF_NPK_<cell>_*; 2,016 rows) queued in class -4 (backup of rows_c000_top first, reorder dry then live). Not read yet (see the LEAD NOTE below for the read).
### 12.5 Packs (item 4)
No clean passer yet: the 28 cells that ran exact are all in-sample selections from 600 gate leads of a population with no null excess (KNOCKOUT_NYPM sec 1), so no signal tables for 20261106/09/10 were produced; they should wait for a cell that holds on the d1 add-on read.

## 13. NY-FIB REPLACEMENT / SPLIT SCREEN on the d1 whole book (DIRECTIVE 2150Z item 2; EX-STOP; ENGINE numbers, no slippage; d1 = R2_AS + R2_LO_cap + R2_NY_cap + R2_NPd exact: +3788k (EX-NYPM quotes +3804k: window edge) / max DD 45.1k / worst week -28.9k / worst day -27.0k / last 13 and 26 weeks DD 33.2k)
Method: (replay) the NY-FIB trades of the uncapped NY AM set TL3_EXF_R2_NY with 1-s tape paths, rules replayed, the day cap re-applied on the realised full stops, whole = d1 minus NY-FIB(replayed, capped) plus the variant (identity: replayed capped NY-FIB 679k vs exact 693k, the gap is layer interplay, removed by differencing against the replayed row); (exact) sets TL3_EXS_R2NY_S0..S4 / P1..P4 on the d1 NY AM set (hook dx_algo_ir: dcap / cool; ir_mgr part / cutat; second half-lot stream MF12 with its own G / TR key; 37 months; 333 rows in rows_c0000_top.txt, backup first, reorder dry then live). Equal income = NY-FIB part scaled so the whole book income equals d1 (linear lots). Held-out = fixed rule on the 10 two-period windows; WF = fixed rule vs d1 on rolling 2-week periods (bar 58%).
### 13.1 REPLAY screen (all ideas, each one rule + the day cap)
| NY-FIB variant (whole book d1) | income | max DD | worst week | worst day | L13 / L26 DD | held-out DD<=base / ww>=base | mean DD / income | WF | at EQUAL income (NY-FIB part x f): DD / ww / wd, L13 / L26 DD |
|---|---|---|---|---|---|---|---|---|---|
| a:S100 same lots +cap1 | +3637k | 59.0k | -37.7k | -31.9k | 33.9k / 47.1k | 3/10 / 3/10 | +16.8% / -4.7% | 51%  x1.29: 69.1k / -41.6k / -36.3k, L13 36.8k L26 51.1k |
| a:S100 lots x1.20 (equal $ risk) +cap1 | +3743k | 65.6k | -40.4k | -34.9k | 35.9k / 49.5k | 3/10 / 3/10 | +26.7% / -1.6% | 36%  x1.07: 69.1k / -41.6k / -36.3k, L13 36.8k L26 51.1k |
| a:S100+RE same lots +cap1 | +3561k | 73.1k | -37.7k | -43.3k | 41.0k / 73.1k | 3/10 / 3/10 | +40.8% / -6.9% | 49%  x1.50: 76.8k / -44.5k / -43.3k, L13 51.4k L26 76.8k |
| a:S100+RE lots x1.20 (equal $ risk) +cap1 | +3651k | 74.6k | -40.4k | -43.3k | 45.1k / 74.6k | 1/10 / 3/10 | +50.4% / -4.3% | 36%  x1.25: 76.8k / -44.5k / -43.3k, L13 51.4k L26 76.8k |
| a:S90 same lots +cap1 | +3541k | 68.6k | -34.1k | -30.3k | 38.6k / 68.6k | 3/10 / 3/10 | +34.1% / -7.5% | 57%  x1.57: 75.2k / -39.8k / -38.2k, L13 47.0k L26 70.2k |
| a:S90 lots x1.33 (equal $ risk) +cap1 | +3684k | 69.5k | -37.4k | -34.9k | 43.5k / 69.5k | 1/10 / 1/10 | +46.9% / -3.4% | 36%  x1.18: 75.2k / -39.8k / -38.2k, L13 47.0k L26 70.2k |
| a:S90+RE same lots +cap1 | +3537k | 78.2k | -37.7k | -46.5k | 41.0k / 78.2k | 3/10 / 3/10 | +43.6% / -7.6% | 54%  x1.59: 85.6k / -45.7k / -48.3k, L13 53.2k L26 85.6k |
| a:S90+RE lots x1.33 (equal $ risk) +cap1 | +3679k | 82.4k | -42.2k | -47.5k | 47.9k / 82.4k | 2/10 / 3/10 | +59.5% / -3.5% | 34%  x1.19: 85.6k / -45.7k / -48.3k, L13 53.2k L26 85.6k |
| a:S80 same lots +cap1 | +3468k | 63.6k | -31.7k | -30.3k | 36.6k / 61.3k | 0/10 / 3/10 | +38.2% / -9.4% | 46%  x1.90: 103.4k / -45.3k / -39.6k, L13 47.9k L26 69.3k |
| a:S80 lots x1.50 (equal $ risk) +cap1 | +3647k | 82.7k | -37.8k | -34.8k | 42.9k / 60.3k | 0/10 / 2/10 | +61.1% / -4.1% | 33%  x1.26: 103.4k / -45.3k / -39.6k, L13 47.9k L26 69.3k |
| a:S80+RE same lots +cap1 | +3483k | 77.8k | -35.0k | -45.3k | 37.0k / 77.8k | 1/10 / 3/10 | +48.2% / -9.3% | 42%  x1.82: 87.6k / -43.8k / -46.8k, L13 50.7k L26 87.6k |
| a:S80+RE lots x1.50 (equal $ risk) +cap1 | +3670k | 83.8k | -40.3k | -46.2k | 45.4k / 83.8k | 0/10 / 2/10 | +68.0% / -3.9% | 30%  x1.21: 87.6k / -43.8k / -46.8k, L13 50.7k L26 87.6k |
| a:S60 same lots +cap1 | +3476k | 71.3k | -45.3k | -29.0k | 40.8k / 41.3k | 3/10 / 3/10 | +25.5% / -8.6% | 51%  x1.85: 102.0k / -63.2k / -42.1k, L13 65.2k L26 65.2k |
| a:S60 lots x2.00 (equal $ risk) +cap1 | +3843k | 107.5k | -66.4k | -45.5k | 71.0k / 71.0k | 0/10 / 1/10 | +91.7% / +2.7% | 25%  x0.93: 102.0k / -63.2k / -42.1k, L13 65.2k L26 65.2k |
| a:S60+RE same lots +cap1 | +3471k | 70.5k | -38.6k | -42.9k | 42.0k / 70.5k | 3/10 / 4/10 | +41.7% / -8.9% | 48%  x1.88: 85.0k / -51.2k / -42.4k, L13 73.5k L26 74.6k |
| a:S60+RE lots x2.00 (equal $ risk) +cap1 | +3832k | 89.0k | -53.0k | -42.3k | 78.7k / 78.7k | 0/10 / 2/10 | +85.1% / +2.1% | 25%  x0.94: 85.0k / -51.2k / -42.4k, L13 73.5k L26 74.6k |
| d:SIN0.5@+10 +cap1 | +3695k | 43.4k | -33.5k | -26.2k | 31.9k / 31.9k | 7/10 / 4/10 | -1.6% / -2.4% | 42%  x1.16: 45.8k / -35.0k / -27.5k, L13 33.1k L26 33.1k |
| d:SIN0.5@+20 +cap1 | +3657k | 43.3k | -28.3k | -27.0k | 32.6k / 38.3k | 8/10 / 5/10 | -2.3% / -3.5% | 57%  x1.24: 45.9k / -29.3k / -29.1k, L13 34.6k L26 34.6k |
| d:SIN0.34@+20 +cap1 | +3606k | 46.4k | -28.6k | -27.5k | 31.7k / 46.4k | 6/10 / 8/10 | +1.8% / -5.0% | 60%  x1.37: 43.3k / -30.3k / -30.9k, L13 34.5k L26 41.4k |
| d:SOUT0.33@-40 +cap1 | +3674k | 53.8k | -41.7k | -30.8k | 33.8k / 36.4k | 5/10 / 3/10 | +5.1% / -2.5% | 48%  x1.20: 58.1k / -45.2k / -33.8k, L13 35.8k L26 37.2k |
| d:SOUT0.5@-40 +cap1 | +3599k | 51.7k | -40.4k | -31.2k | 33.6k / 39.2k | 4/10 / 4/10 | +5.6% / -4.4% | 49%  x1.39: 57.8k / -46.7k / -37.8k, L13 37.2k L26 37.8k |
| d:SOUT0.33@-60 +cap1 | +3708k | 55.7k | -44.5k | -32.7k | 34.1k / 38.6k | 4/10 / 3/10 | +8.5% / -2.1% | 51%  x1.13: 59.3k / -47.2k / -34.9k, L13 35.4k L26 40.2k |
| d:SIN.5@10 + SOUT.33@-40 +cap1 | +3597k | 46.6k | -35.2k | -30.3k | 31.8k / 44.2k | 1/10 / 1/10 | +6.4% / -4.4% | 52%  x1.39: 52.2k / -39.5k / -38.8k, L13 34.9k L26 42.7k |
| d:cap1 + cut 45 min @ -0.25R | +3803k | 45.1k | -28.4k | -27.0k | 29.9k / 29.9k | 7/10 / 8/10 | +0.1% / +0.1% | 51%  x0.98: 45.0k / -28.3k / -26.8k, L13 29.7k L26 29.7k |
| d:cool120 (instead of cap) | +3789k | 42.6k | -28.9k | -27.0k | 33.2k / 33.2k | 10/10 / 10/10 | -2.2% / +0.0% | 10%  x1.00: 42.5k / -28.9k / -26.9k, L13 33.2k L26 33.2k |
| d:cap1 + cool30 | +3788k | 45.1k | -28.9k | -27.0k | 33.2k / 33.2k | 10/10 / 10/10 | +0.0% / -0.0% | 7%  x1.00: 45.1k / -28.9k / -27.0k, L13 33.2k L26 33.2k |
| b:veto prevnet>=2763.64 +cap1 | +3670k | 40.2k | -28.9k | -27.0k | 33.2k / 33.5k | 9/10 / 10/10 | -6.9% / -4.5% | 28%  x1.21: 41.8k / -29.9k / -28.0k, L13 35.1k L26 35.1k |
| b:veto lo2<=1.50 +cap1 | +3769k | 41.8k | -30.0k | -27.0k | 37.9k / 37.9k | 8/10 / 1/10 | -1.7% / -2.4% | 46%  x1.03: 42.1k / -30.2k / -27.1k, L13 38.3k L26 38.3k |
| b:veto lo1<=1.25 +cap1 | +3738k | 41.8k | -28.3k | -27.0k | 31.0k / 31.0k | 7/10 / 7/10 | -3.2% / -2.0% | 42%  x1.08: 42.6k / -28.7k / -27.3k, L13 31.5k L26 31.5k |
| b:veto lo2<=2.38 +cap1 | +3729k | 41.8k | -31.4k | -27.0k | 34.1k / 34.1k | 9/10 / 1/10 | -4.4% / -3.1% | 49%  x1.10: 42.7k / -31.8k / -27.4k, L13 35.1k L26 35.1k |
| b:veto ret5>=53.05 +cap1 | +3682k | 45.2k | -25.4k | -28.9k | 37.2k / 45.2k | 6/10 / 7/10 | +1.4% / -2.8% | 39%  x1.19: 42.9k / -27.0k / -26.7k, L13 39.6k L26 42.9k |
| b:veto lo2>=35.88 +cap1 | +3701k | 39.5k | -25.4k | -28.0k | 38.3k / 38.3k | 7/10 / 7/10 | -5.1% / -2.0% | 33%  x1.15: 43.0k / -27.9k / -29.4k, L13 40.4k L26 40.4k |
| b:veto pos>=0.94 +cap1 | +3712k | 41.8k | -28.4k | -27.0k | 33.2k / 33.2k | 9/10 / 5/10 | -5.5% / -2.8% | 27%  x1.13: 43.0k / -28.6k / -27.6k, L13 34.4k L26 34.4k |
| b:veto lo5<=3.06 +cap1 | +3710k | 41.8k | -28.9k | -27.0k | 34.3k / 34.3k | 7/10 / 5/10 | -1.9% / -2.4% | 25%  x1.13: 43.1k / -29.5k / -27.6k, L13 35.6k L26 35.6k |
| b:veto (prevnet>=2763.64 OR lo2<=1.50) +cap1 | +3652k | 39.4k | -30.0k | -27.0k | 37.9k / 37.9k | 8/10 / 1/10 | -7.8% / -6.5% | 46%  x1.25: 42.2k / -31.6k / -28.2k, L13 41.4k L26 41.4k |
| b:veto (prevnet>=2763.64 OR lo1<=1.25) +cap1 | +3653k | 40.6k | -28.3k | -27.0k | 31.0k / 33.5k | 6/10 / 7/10 | -9.4% / -5.7% | 48%  x1.25: 43.7k / -29.4k / -28.1k, L13 32.7k L26 34.6k |
| b:veto (prevnet>=2763.64 OR lo2<=2.38) +cap1 | +3616k | 39.4k | -31.4k | -27.0k | 34.1k / 34.6k | 9/10 / 1/10 | -10.8% / -7.2% | 51%  x1.34: 43.2k / -32.9k / -28.6k, L13 37.6k L26 37.6k |
| b:veto (prevnet>=2763.64 OR ret5>=53.05) +cap1 | +3616k | 52.6k | -25.4k | -34.1k | 37.2k / 52.6k | 6/10 / 8/10 | -0.6% / -5.9% | 45%  x1.34: 50.0k / -28.2k / -30.9k, L13 41.6k L26 50.0k |
| b:veto (prevnet>=2763.64 OR lo2>=35.88) +cap1 | +3616k | 39.6k | -25.4k | -28.0k | 38.3k / 39.6k | 7/10 / 8/10 | -8.6% / -5.6% | 37%  x1.34: 43.2k / -28.3k / -31.2k, L13 43.2k L26 43.2k |
| b:veto (prevnet>=2763.64 OR pos>=0.94) +cap1 | +3614k | 40.1k | -28.4k | -27.0k | 33.2k / 40.1k | 7/10 / 5/10 | -8.5% / -6.5% | 36%  x1.34: 40.3k / -28.9k / -28.6k, L13 36.3k L26 40.3k |
| b:veto (prevnet>=2763.64 OR lo5<=3.06) +cap1 | +3620k | 39.4k | -28.9k | -27.0k | 34.3k / 34.6k | 9/10 / 5/10 | -9.4% / -6.0% | 36%  x1.33: 43.7k / -30.5k / -28.5k, L13 37.6k L26 37.6k |
| b:veto (lo2<=1.50 OR lo1<=1.25) +cap1 | +3731k | 41.8k | -28.3k | -27.0k | 33.5k / 33.5k | 6/10 / 5/10 | -3.0% / -3.4% | 48%  x1.09: 42.7k / -28.7k / -27.4k, L13 34.3k L26 34.3k |
| b:veto (lo2<=1.50 OR lo2<=2.38) +cap1 | +3729k | 41.8k | -31.4k | -27.0k | 34.1k / 34.1k | 9/10 / 1/10 | -4.4% / -3.1% | 49%  x1.10: 42.7k / -31.8k / -27.4k, L13 35.1k L26 35.1k |
| b:veto (lo2<=1.50 OR ret5>=53.05) +cap1 | +3664k | 45.2k | -25.1k | -28.9k | 41.9k / 45.2k | 6/10 / 7/10 | -2.9% / -5.1% | 51%  x1.22: 45.9k / -27.4k / -26.9k, L13 45.9k L26 45.9k |
| b:veto (lo2<=1.50 OR lo2>=35.88) +cap1 | +3692k | 43.0k | -25.2k | -28.0k | 43.0k / 43.0k | 6/10 / 7/10 | -1.8% / -4.0% | 52%  x1.16: 46.1k / -28.3k / -29.5k, L13 46.1k L26 46.1k |
| b:veto (lo2<=1.50 OR pos>=0.94) +cap1 | +3680k | 41.8k | -29.3k | -27.0k | 37.9k / 37.9k | 8/10 / 3/10 | -3.9% / -5.0% | 45%  x1.19: 43.6k / -29.8k / -27.9k, L13 40.5k L26 40.5k |
| b:veto (lo2<=1.50 OR lo5<=3.06) +cap1 | +3698k | 41.8k | -30.0k | -27.0k | 37.9k / 37.9k | 8/10 / 1/10 | -1.3% / -4.1% | 42%  x1.15: 43.3k / -31.0k / -27.7k, L13 40.0k L26 40.0k |
| b:veto (lo1<=1.25 OR lo2<=2.38) +cap1 | +3678k | 41.8k | -31.4k | -27.0k | 29.7k / 30.6k | 7/10 / 6/10 | -4.9% / -4.4% | 49%  x1.19: 43.7k / -32.2k / -27.9k, L13 30.8k L26 32.5k |
| b:veto (lo1<=1.25 OR ret5>=53.05) +cap1 | +3649k | 45.2k | -25.1k | -28.9k | 34.9k / 45.2k | 6/10 / 7/10 | -2.0% / -4.4% | 52%  x1.26: 42.0k / -25.3k / -27.2k, L13 37.7k L26 42.0k |
| b:veto (lo1<=1.25 OR lo2>=35.88) +cap1 | +3663k | 40.5k | -24.6k | -28.0k | 36.1k / 36.1k | 7/10 / 7/10 | -5.9% / -3.7% | 48%  x1.23: 43.5k / -29.7k / -30.1k, L13 38.8k L26 38.8k |
| b:veto (lo1<=1.25 OR pos>=0.94) +cap1 | +3664k | 41.8k | -29.5k | -27.0k | 31.0k / 32.9k | 10/10 / 5/10 | -5.7% / -4.4% | 48%  x1.22: 44.0k / -30.0k / -28.0k, L13 32.5k L26 35.6k |
| b:veto (lo1<=1.25 OR lo5<=3.06) +cap1 | +3672k | 41.8k | -29.2k | -27.0k | 31.0k / 31.0k | 7/10 / 6/10 | -3.7% / -3.8% | 43%  x1.21: 43.8k / -29.7k / -27.9k, L13 32.4k L26 32.4k |
| b:veto (lo2<=2.38 OR ret5>=53.05) +cap1 | +3636k | 46.3k | -25.1k | -28.9k | 38.1k / 46.3k | 6/10 / 7/10 | -2.8% / -5.5% | 58%  x1.29: 42.2k / -25.4k / -27.4k, L13 42.2k L26 42.2k |
| b:veto (lo2<=2.38 OR lo2>=35.88) +cap1 | +3667k | 39.5k | -24.6k | -28.0k | 39.3k / 39.3k | 8/10 / 7/10 | -6.4% / -4.3% | 60%  x1.22: 42.5k / -29.5k / -30.0k, L13 42.5k L26 42.5k |
| b:veto (lo2<=2.38 OR pos>=0.94) +cap1 | +3652k | 41.8k | -32.8k | -27.0k | 34.1k / 34.1k | 9/10 / 3/10 | -6.9% / -5.5% | 48%  x1.25: 44.2k / -34.3k / -28.2k, L13 36.7k L26 37.4k |
| b:veto (lo2<=2.38 OR lo5<=3.06) +cap1 | +3690k | 41.8k | -31.4k | -27.0k | 34.1k / 34.1k | 9/10 / 1/10 | -4.4% / -4.0% | 51%  x1.17: 43.4k / -32.1k / -27.8k, L13 35.9k L26 35.9k |
| b:veto (ret5>=53.05 OR lo2>=35.88) +cap1 | +3623k | 52.2k | -25.4k | -35.9k | 38.3k / 52.2k | 5/10 / 7/10 | +5.7% / -4.4% | 37%  x1.32: 50.5k / -28.1k / -33.5k, L13 42.9k L26 50.5k |
| b:veto (ret5>=53.05 OR pos>=0.94) +cap1 | +3649k | 45.2k | -22.7k | -28.9k | 37.2k / 45.2k | 5/10 / 7/10 | -1.0% / -4.5% | 43%  x1.26: 44.3k / -22.4k / -27.2k, L13 40.6k L26 42.0k |
| b:veto (ret5>=53.05 OR lo5<=3.06) +cap1 | +3623k | 49.6k | -25.1k | -28.9k | 38.2k / 49.6k | 5/10 / 8/10 | +4.3% / -4.6% | 45%  x1.32: 46.2k / -25.4k / -27.6k, L13 42.8k L26 46.2k |
| b:veto (lo2>=35.88 OR pos>=0.94) +cap1 | +3699k | 44.7k | -24.6k | -28.0k | 38.3k / 38.3k | 6/10 / 7/10 | +0.4% / -2.7% | 39%  x1.15: 49.3k / -28.0k / -29.4k, L13 40.5k L26 40.5k |
| b:veto (lo2>=35.88 OR lo5<=3.06) +cap1 | +3660k | 40.5k | -22.9k | -28.0k | 39.4k / 39.4k | 6/10 / 7/10 | -3.3% / -3.2% | 43%  x1.23: 46.6k / -25.4k / -30.2k, L13 42.9k L26 42.9k |
| b:veto (pos>=0.94 OR lo5<=3.06) +cap1 | +3635k | 41.8k | -29.5k | -27.0k | 34.3k / 34.3k | 7/10 / 3/10 | -4.4% / -4.9% | 28%  x1.29: 44.8k / -30.3k / -28.4k, L13 37.2k L26 37.2k |
Top single entry vetoes by DD at equal income (in-sample, thresholds from the whole sample, ~250 tested): prevnet >= $2.8k (skip the entry after a big winner) 41.8k, lo2 <= 1.5 42.1k, lo1 <= 1.25 42.6k, ret5 >= 53 pts 42.9k, lo2 >= 36 pts 43.0k, pos >= 0.94 43.0k, lo5 <= 3 43.1k vs 45.1k; walk-forward 25-49%, held-out DD 6-9 of 10: no confirmation condition holds up (OR-pairs: no better).
### 13.2 EXACT rows (NY AM set replaced inside d1)
| NY-FIB variant (whole book d1) | income | max DD | worst week | worst day | L13 / L26 DD | held-out DD<=base / ww>=base | mean DD / income | WF | at EQUAL income (NY-FIB part x f): DD / ww / wd, L13 / L26 DD |
|---|---|---|---|---|---|---|---|---|---|
| d1 as built (exact) | +3788k | 45.1k | -28.9k | -27.0k | 33.2k / 33.2k | 10/10 / 10/10 | +0.0% / +0.0% | 0%  x1.00: 45.1k / -28.9k / -27.0k, L13 33.2k L26 33.2k |
| S0 split 2+2 half lots, both G 30/75 (identity of the split) | +3809k | 44.9k | -28.8k | -26.9k | 33.5k / 33.5k | 7/10 / 8/10 | -0.1% / +0.6% | 88%  x0.97: 44.8k / -28.7k / -26.8k, L13 33.2k L26 33.2k |
| S1 split: second half later arm G 50/75 | +3789k | 46.5k | -31.1k | -26.9k | 25.8k / 26.9k | 4/10 / 4/10 | -3.2% / +1.4% | 51%  x1.00: 46.5k / -31.1k / -26.9k, L13 25.8k L26 26.9k |
| S2 split: second half G 50/67 | +3639k | 39.4k | -33.6k | -26.9k | 30.4k / 30.4k | 8/10 / 1/10 | -10.6% / -3.1% | 60%  x1.28: 46.3k / -35.5k / -29.0k, L13 32.4k L26 32.4k |
| S3 split: second half trail TR 50/1.0 | +3732k | 58.7k | -33.7k | -26.9k | 32.1k / 33.0k | 4/10 / 3/10 | +11.2% / -1.9% | 52%  x1.09: 61.4k / -34.3k / -27.5k, L13 32.9k L26 33.5k |
| S4 split: second half tighter keep G 30/85 | +3814k | 45.6k | -28.0k | -26.9k | 33.7k / 33.7k | 5/10 / 7/10 | +0.1% / +0.2% | 81%  x0.96: 45.5k / -27.9k / -26.8k, L13 33.4k L26 33.4k |
| P1 cap + part exit 1/3 of lots at -0.33R | +3672k | 46.0k | -31.2k | -25.5k | 32.6k / 32.6k | 6/10 / 4/10 | -3.0% / -3.2% | 70%  x1.20: 47.0k / -32.1k / -26.8k, L13 34.6k L26 34.6k |
| P2 cap + cutat 45 min @ -0.25R | +3763k | 45.2k | -30.2k | -27.0k | 27.6k / 29.5k | 6/10 / 3/10 | +3.8% / -1.2% | 40%  x1.04: 45.9k / -30.5k / -27.1k, L13 27.8k L26 29.8k |
| P3 cool-down 120 min instead of the day cap | +3783k | 44.0k | -28.9k | -25.4k | 33.2k / 33.2k | 10/10 / 5/10 | -1.0% / -0.1% | 19%  x1.01: 44.0k / -28.9k / -25.4k, L13 33.3k L26 33.3k |
| P4 cap + part 1/3 at -0.33R + cutat 45/-0.25R | +3655k | 46.0k | -31.2k | -25.5k | 29.3k / 29.3k | 1/10 / 3/10 | +1.5% / -4.0% | 60%  x1.24: 47.2k / -32.2k / -26.3k, L13 30.8k L26 30.8k |
### 13.3 Replace NY-FIB lots by other NY AM cells (item e; exact 1-lot bare series of 65 NY AM cells positive in all five periods, linear lots <= 4 per cell, <= 12 lots, two-phase greedy: reach 97% of d1 income, then add only while DD falls with income <= 105%; picked on 3 of 5 periods and read on 2)
| NY-FIB weight | cells added (lots) | income | max DD | worst week | worst day | L13 / L26 DD | DD at equal income | held-out (3 of 5 pick, 2 read) DD<=base / ww>=base / mean DD / income | WF |
|---|---|---|---|---|---|---|---|---|---|
| 1.00 | NMA05 x1 | +3854k | 41.8k | -26.4k | -27.0k | 36.1k / 36.1k | 41.1k (-8.8%) | 6/10 / 3/10 / +0.9% / +3.0% | 51% |
| 0.50 | NME03 x1 NME08 x1 | +3847k | 42.3k | -29.8k | -27.5k | 33.8k / 42.3k | 41.6k (-7.7%) | 4/10 / 4/10 / +4.3% / -1.5% | 51% |
| 0.00 | NME03 x1 NMU04 x2 | +3741k | 57.5k | -36.5k | -43.5k | 40.3k / 57.5k | 58.2k (+29.2%) | 2/10 / 4/10 / +31.0% / -2.3% | 49% |
### 13.4 VERDICT (engine numbers; d1 +3788k / 45.1k / -28.9k)
Nothing replaces or splits NY-FIB with a held-out whole-book DD gain at equal income. (a) smaller stops with rescaled lots: worse (DD 59-107k). (b) confirmation vetoes: in-sample -5% to -7% DD at equal income, fail walk-forward. (c) split into two half-lot streams (exact): the identity split S0 reproduces d1 (+3809k / 44.9k); a later-arming second half (S1) leaves full-sample DD unchanged (46.5k) but cuts the RECENT drawdown: last 13 wks 25.8k and last 26 wks 26.9k vs 33.2k (-22% / -19%) at income -0.0%, held-out whole-sample 4 of 10; the looser keep G 50/67 (S2) gives DD 39.4k (-13%) at income -3.9% but worst week -33.6k (worse) and at equal income 46.3k (no gain), held-out DD 8 of 10 / worst week 1 of 10; the trail (S3) is worse (58.7k). (d) part exit with the cap on d1 (P1): DD 46.0k, worse; cap + cutat 45 min @ -0.25R (P2): DD 45.2k unchanged full-sample, recent windows L13 27.6k / L26 29.5k (-17% / -11%), held-out 6 of 10, WF 40%; both together (P4): worse. Cool-down 120 min instead of the day cap (P3): income -0.1%, DD 44.0k (-2.4%), worst day -25.4k vs -27.0k, held-out DD 10 of 10 (worst week 5 of 10), WF 19%: the only row with a clean DD held-out, but only 1.1k of drawdown. (e) replacing NY-FIB lots by other NY AM cells: held-out DD at or below d1 in 4-6 of 10 at weights 1.0 / 0.5 and 2 of 10 with no NY-FIB; full-sample greedy rows reach 41.8-42.3k at +0% income but do not hold out. RECENT-ONLY candidates (for the recents-first rule, not for the whole history): S1 (later arm G 50/75 on the second half) and P2 (cap + cutat 45 / -0.25R). The whole-book DD (45.1k, March 2026) is set by Asia / NY AM weeks together; NY-FIB's share cannot be removed by a different exit or entry on the same trigger without giving up as much income.

## 14. SCALING ROOT CAUSE: why whole-book DD grows faster than lots (DIRECTIVE 2210Z; EX-STOP; ENGINE numbers; code/ex_stop/lad.py, lad2.py, lad3.py, exact_build3.py, read_fix.py)
ANSWER FIRST: it is NOT a fixed-dollar layer. The engine charges market impact by SIZE: each order walks the book, so per-contract fill cost rises with lots per trade, total cost rises about with lots squared, and drawdown (a sum of losing trades, each worse per contract) grows faster than lots. Rescaling every dollar leftover changes nothing material (exact rows below). Only NY AM adds a second, smaller effect (path dependence of the NY-FIB chain). There is no layer to fix to restore linearity; the ladder's curvature is the engine's own price of size.
### 14.1 Per-session ladder as built (exact; income / (k x x1 income) and DD / (k x x1 DD))
| scale | session | set | months | trades | mean lots | income | max DD | DD ratio vs x1 | DD / (k x DD1) | income / (k x inc1) |
|---|---|---|---|---|---|---|---|---|---|---|
| x1 | ASIA | TL3_EXF_R2_AS | 42 | 4151 | 2.77 | +966k | 50.0k | 1.00 | 1.00 | 1.00 |
| x1 | LONDON | TL3_EXF_R2_LO_cap | 37 | 4854 | 1.54 | +516k | 30.8k | 1.00 | 1.00 | 1.00 |
| x1 | NYAM | TL3_EXF_R2_NY_cap | 37 | 5406 | 2.62 | +1643k | 41.2k | 1.00 | 1.00 | 1.00 |
| x1 | NYPM | TL3_EXF_R2_NPd | 37 | 1918 | 2.71 | +663k | 46.5k | 1.00 | 1.00 | 1.00 |
| x1.5 | ASIA | TL3_EXF_R5_AS15 | 42 | 4149 | 4.18 | +1397k | 75.5k | 1.51 | 1.01 | 0.96 |
| x1.5 | LONDON | TL3_EXF_R5_LO15 | 37 | 4883 | 2.43 | +791k | 51.5k | 1.67 | 1.12 | 1.02 |
| x1.5 | NYAM | TL3_EXF_R5_NY15 | 37 | 5424 | 3.86 | +2480k | 63.9k | 1.55 | 1.03 | 1.01 |
| x1.5 | NYPM | TL3_EXF_R5_NP15 | 37 | 1821 | 4.38 | +1060k | 70.3k | 1.51 | 1.01 | 1.07 |
| x2 | ASIA | TL3_EXF_R5_AS20 | 42 | 4149 | 5.21 | +1684k | 94.4k | 1.89 | 0.95 | 0.87 |
| x2 | LONDON | TL3_EXF_R5_LO20 | 37 | 4882 | 2.72 | +833k | 66.6k | 2.16 | 1.08 | 0.81 |
| x2 | NYAM | TL3_EXF_R5_NY20 | 37 | 5422 | 4.99 | +3170k | 84.4k | 2.05 | 1.02 | 0.96 |
| x2 | NYPM | TL3_EXF_R5_NP20 | 37 | 1738 | 5.42 | +1333k | 86.4k | 1.86 | 0.93 | 1.01 |
| x3 | ASIA | TL3_EXF_R9_AS3 | 42 | 4147 | 7.97 | +2330k | 146.6k | 2.93 | 0.98 | 0.80 |
| x3 | LONDON | TL3_EXF_R11_LO3 | 37 | 4853 | 4.27 | +1266k | 103.7k | 3.36 | 1.12 | 0.82 |
| x3 | NYAM | TL3_EXF_R11_NY3 | 37 | 5375 | 7.60 | +4292k | 127.6k | 3.10 | 1.03 | 0.87 |
| x3 | NYPM | TL3_EXF_R9_NP3 | 37 | 1854 | 8.05 | +1799k | 131.6k | 2.83 | 0.94 | 0.90 |
| x4 | ASIA | TL3_EXF_R9_AS4 | 42 | 4143 | 10.41 | +2812k | 211.0k | 4.22 | 1.06 | 0.73 |
| x4 | LONDON | TL3_EXF_R11_LO4 | 37 | 4850 | 5.45 | +1499k | 147.6k | 4.79 | 1.20 | 0.73 |
| x4 | NYAM | TL3_EXF_R11_NY4 | 37 | 5326 | 9.94 | +5393k | 200.7k | 4.87 | 1.22 | 0.82 |
| x4 | NYPM | TL3_EXF_R9_NP4 | 37 | 1825 | 10.68 | +2433k | 176.0k | 3.79 | 0.95 | 0.92 |
| x5 | ASIA | TL3_EXF_R9_AS5 | 42 | 4143 | 13.17 | +3148k | 274.9k | 5.50 | 1.10 | 0.65 |
| x5 | LONDON | TL3_EXF_R11_LO5 | 37 | 4849 | 6.99 | +1763k | 209.5k | 6.80 | 1.36 | 0.68 |
| x5 | NYAM | TL3_EXF_R11_NY5 | 37 | 5287 | 12.51 | +6356k | 256.7k | 6.23 | 1.25 | 0.77 |
| x5 | NYPM | TL3_EXF_R9_NP5 | 37 | 1813 | 13.44 | +2939k | 223.9k | 4.82 | 0.96 | 0.89 |
| x6 | ASIA | TL3_EXF_R9_AS6 | 42 | 4138 | 15.62 | +3401k | 377.2k | 7.55 | 1.26 | 0.59 |
| x6 | LONDON | TL3_EXF_R11_LO6 | 37 | 4849 | 8.18 | +1920k | 264.8k | 8.59 | 1.43 | 0.62 |
| x6 | NYAM | TL3_EXF_R11_NY6 | 37 | 5231 | 14.81 | +7055k | 362.3k | 8.79 | 1.47 | 0.72 |
| x6 | NYPM | TL3_EXF_R9_NP6 | 37 | 1753 | 15.97 | +3177k | 281.9k | 6.06 | 1.01 | 0.80 |
| x8 | ASIA | TL3_EXF_R9_AS8 | 42 | 4135 | 20.81 | +3838k | 557.9k | 11.17 | 1.40 | 0.50 |
| x8 | LONDON | TL3_EXF_R11_LO8 | 37 | 4847 | 10.90 | +2245k | 393.0k | 12.75 | 1.59 | 0.54 |
| x8 | NYAM | TL3_EXF_R11_NY8 | 37 | 5115 | 19.62 | +8245k | 503.4k | 12.21 | 1.53 | 0.63 |
| x8 | NYPM | TL3_EXF_R9_NP8 | 37 | 1643 | 21.53 | +4079k | 375.8k | 8.08 | 1.01 | 0.77 |
### 14.2 Decomposition (identity / linearity test; same trades, three steps) per session and scale
A = the x1 trade list with its x1 PRICES and the ACTUAL lots of the xk set (lot rounding, sizer rounding, mix); B = the matched trades with the xk set's ACTUAL FILLS (adds the engine's size impact); C = all trades of the xk set (adds the trade-set change: trades the layers or path dependence add or drop). Pure scaling would give DD = k x DD1 in the second column.
| session | scale | DD x1 | k x DD1 (pure linear) | A: x1 prices x actual lots (lot mix / rounding) | B: matched trades, actual fills (adds engine size impact) | C: all trades actual (adds trade-set change) | income: k x inc1 / A / B / C |
|---|---|---|---|---|---|---|---|
| ASIA | x2 | 50.0k | 99.9k | 93.5k (1.87x) | 94.4k (1.89x) | 94.4k (1.89x) | 1932k / 1816k / 1684k / 1684k |
| ASIA | x3 | 50.0k | 149.9k | 143.4k (2.87x) | 146.6k (2.93x) | 146.6k (2.93x) | 2898k / 2782k / 2335k / 2330k |
| ASIA | x4 | 50.0k | 199.8k | 187.0k (3.74x) | 203.8k (4.08x) | 211.0k (4.22x) | 3863k / 3623k / 2818k / 2812k |
| ASIA | x5 | 50.0k | 249.8k | 236.9k (4.74x) | 265.1k (5.31x) | 274.9k (5.50x) | 4829k / 4573k / 3147k / 3148k |
| LONDON | x2 | 30.8k | 61.6k | 64.0k (2.08x) | 66.6k (2.16x) | 66.6k (2.16x) | 1033k / 924k / 862k / 833k |
| LONDON | x3 | 30.8k | 92.4k | 94.8k (3.08x) | 103.7k (3.36x) | 103.7k (3.36x) | 1549k / 1442k / 1270k / 1266k |
| LONDON | x4 | 30.8k | 123.3k | 128.0k (4.15x) | 147.6k (4.79x) | 147.6k (4.79x) | 2066k / 1842k / 1505k / 1499k |
| LONDON | x5 | 30.8k | 154.1k | 154.0k (5.00x) | 209.5k (6.80x) | 209.5k (6.80x) | 2582k / 2362k / 1773k / 1763k |
| NYAM | x2 | 41.2k | 82.4k | 82.7k (2.01x) | 84.4k (2.05x) | 84.4k (2.05x) | 3286k / 3239k / 3104k / 3170k |
| NYAM | x3 | 41.2k | 123.7k | 114.7k (2.78x) | 127.6k (3.10x) | 127.6k (3.10x) | 4929k / 4905k / 4400k / 4292k |
| NYAM | x4 | 41.2k | 164.9k | 153.7k (3.73x) | 173.3k (4.20x) | 200.7k (4.87x) | 6572k / 6582k / 5579k / 5393k |
| NYAM | x5 | 41.2k | 206.1k | 185.0k (4.49x) | 222.3k (5.39x) | 256.7k (6.23x) | 8215k / 8175k / 6663k / 6356k |
| NYPM | x2 | 46.5k | 93.0k | 86.1k (1.85x) | 86.4k (1.86x) | 86.4k (1.86x) | 1326k / 1359k / 1333k / 1333k |
| NYPM | x3 | 46.5k | 139.5k | 129.6k (2.79x) | 131.6k (2.83x) | 131.6k (2.83x) | 1989k / 1916k / 1816k / 1799k |
| NYPM | x4 | 46.5k | 186.0k | 171.9k (3.70x) | 176.0k (3.79x) | 176.0k (3.79x) | 2652k / 2625k / 2456k / 2433k |
| NYPM | x5 | 46.5k | 232.5k | 221.2k (4.76x) | 223.9k (4.82x) | 223.9k (4.82x) | 3316k / 3214k / 2968k / 2939k |
Reading: A stays within about +-7% of linear (lot mix / rounding is not the cause; at x4 it is even slightly BELOW linear: 3.7x in three sessions, 4.15x in London). B is the main cause: matched trades lose per-contract result as size rises (x4: NY AM 5.40 -> 4.68 pts, Asia 4.24 -> 3.39, London 4.15 -> 3.62, NY PM 6.02 -> 5.63) and income falls to 0.74-0.95 of linear before any layer acts (A -> B). C only matters in NY AM (+27k at x4, +34k at x5) and Asia (+7k at x4, +10k at x5): 32 NY-FIB trades appear at x4 that x1 did not take (23 full stops, -186k) and 112 disappear; the listed examples are chain effects (the trade before exits at a different time or price at 16 lots, so the next entry moves; at x1 it sat out), not a cap.
### 14.3 The size impact itself (matched trades with the same exit reason; extra cost per contract of the x4 set vs the x1 set, entry + exit, points; $ = x $20)
| session | scale | lots bucket (xk lots) | trades | extra entry cost pts/contract | extra exit cost pts/contract | round trip pts/contract | $ per contract per round trip | exit type split: stop / market |
|---|---|---|---|---|---|---|---|---|
| NYAM | x4 | (0, 4] | 204 other | +0.05 | +0.00 | +0.05 | $1.0 |
| NYAM | x4 | (0, 4] | 1128 stop-exits | +0.07 | +0.05 | +0.12 | $2.3 |
| NYAM | x4 | (4, 8] | 557 other | +0.20 | -0.01 | +0.20 | $3.9 |
| NYAM | x4 | (4, 8] | 1368 stop-exits | +0.27 | +0.39 | +0.66 | $13.2 |
| NYAM | x4 | (8, 16] | 623 other | +0.30 | -0.05 | +0.25 | $4.9 |
| NYAM | x4 | (8, 16] | 994 stop-exits | +0.44 | +0.39 | +0.83 | $16.6 |
| NYAM | x4 | (16, 32] | 242 other | +0.56 | -0.37 | +0.19 | $3.7 |
| NYAM | x4 | (16, 32] | 139 stop-exits | +0.56 | +0.09 | +0.66 | $13.1 |
| ASIA | x4 | (4, 8] | 1535 other | +0.27 | +0.09 | +0.36 | $7.2 |
| ASIA | x4 | (4, 8] | 1157 stop-exits | +0.38 | +0.18 | +0.56 | $11.2 |
| ASIA | x4 | (8, 16] | 887 other | +0.55 | -0.14 | +0.41 | $8.1 |
| ASIA | x4 | (8, 16] | 385 stop-exits | +0.75 | +0.28 | +1.03 | $20.7 |
| ASIA | x4 | (16, 32] | 97 other | +0.96 | -0.78 | +0.18 | $3.5 |
| ASIA | x4 | (16, 32] | 30 stop-exits | +1.03 | +0.21 | +1.24 | $24.8 |
| LONDON | x4 | (0, 4] | 1836 other | +0.13 | +0.11 | +0.24 | $4.8 |
| LONDON | x4 | (0, 4] | 789 stop-exits | +0.18 | +0.00 | +0.18 | $3.7 |
| LONDON | x4 | (4, 8] | 1297 other | +0.25 | +0.26 | +0.51 | $10.1 |
| LONDON | x4 | (4, 8] | 572 stop-exits | +0.24 | +0.04 | +0.27 | $5.5 |
| LONDON | x4 | (8, 16] | 198 other | +0.43 | +0.48 | +0.91 | $18.2 |
| LONDON | x4 | (8, 16] | 109 stop-exits | +0.49 | -0.11 | +0.38 | $7.7 |
Extra cost per contract per round trip rises with the lots in the trade: about $1-3 at 1-4 lots, $4-13 at 5-8, $5-17 at 9-16, $13-25 at 17-32 (stop exits cost more than limit / time exits); entries lose 0.05 pts at <= 4 lots to 0.56-1.0 pts at 17-32 lots.
### 14.4 Dollar-denominated layer leftovers found in the sets, and what rescaling them does (exact reruns TL3_EXS_FIX_*: 407 rows in rows_c0000_top.txt, class -5, backup first, reorder dry then live)
* NY AM stack-stop loss cap: x1 28,800; the R11 builder used 28,800 x total lots / 18: x4 140,800 (4.89x), x8 281,600 (9.8x): not proportional. Set to 28,800 x k exactly (FIX_NY{2,3,4,5}A): income, DD, worst week identical to the as-built set to the dollar at x2 / x3 / x4 / x5 (NY AM x4: +5393k / DD 200.7k both): the cap never binds.
* NY AM per-stream caps [72000, 21600] (same dollars from x1 to x8; London streams carry 3e12 = inactive; Asia 3e12): set to x k (FIX_NY..B): NY AM income -0.0% to -0.9% (x4 +5343k vs +5393k, x5 +6310k vs +6356k), DD unchanged 200.7k / 256.7k: the stream cap binds on few days and is protective; rescaling it does not lower DD.
* NY PM stream caps [84000, 25200] and the stack halt Y 6000 (not rescaled in R5 / R9): x k variants (FIX_NP2/3/5): x2 +1369k / DD 85.5k (as built +1333k / 86.4k); x3 +1835k / 134.8k (+1799k / 131.6k); x5 +3173k / 244.2k (+2939k / 223.9k) (x3 and x5: 36 of 37 months complete); more income, equal or higher DD: not a fix. NY PM profit cap 11,200 -> 44,800 at x4 is already proportional; London 21,600 -> 86,400 and Asia 28,800 -> 115,200 are exactly proportional (builder recomputes R).
* Sizer (thr 0.3 NY AM / 0.4 others, x0.5 half-up, min 1): rounding keeps 1-lot books at 1 at x1 but halves them at x4, which makes the choppy-day exposure of small books relatively SMALLER at higher scale (acts against superlinearity). Counts (dcap 1, DLC N=3, c_gov skip after 2 same-side losses) do not scale and do not need to.
### 14.5 CORRECTED LADDER x2 / x3 / x4 / x5 (exact whole book; after rescaling all lot-dependent layers the numbers equal the as-built ladder because the layers are not what bends it; DD / (k x d1 DD) is the curvature; L13 / L26 = last 13 / 26 weeks DD; 'test-window DD <= k x d1' = DD at or below the straight line k x d1 in x of the 10 two-period windows)
| whole book (4 sessions, exact) | income | max DD | worst week | worst day | worst month | DD / (k x d1 DD) | income / DD | income / worst week | L13 / L26 DD | test-window DD <= k x d1 / ww | walk-forward vs k x d1 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| d1 x1 | +3788k | 45.1k | -28.9k | -27.0k | -14.0k | 1.00 | 84.0 | 131.2 | 33.2k / 33.2k | 10/10 / 10/10 | 0% |
| x2 AS BUILT ladder (R5/R9/R11 sets) | +7021k | 93.8k | -58.5k | -51.3k | -28.3k | 1.04 | 74.9 | 120.0 | 65.2k / 65.2k | 1/10 / 0/10 | 58% |
| x2 NY AM stack cap = 28.8k x 2 | +7021k | 93.8k | -58.5k | -51.3k | -28.3k | 1.04 | 74.9 | 120.0 | 65.2k / 65.2k | 1/10 / 0/10 | 58% |
| x2 NY AM stack cap = 28.8k x 2 + stream caps x 2 | +7021k | 93.8k | -58.5k | -51.3k | -28.3k | 1.04 | 74.9 | 120.0 | 65.2k / 65.2k | 1/10 / 0/10 | 58% |
| x3 AS BUILT ladder (R5/R9/R11 sets) | +9687k | 183.1k | -107.1k | -79.3k | -44.9k | 1.35 | 52.9 | 90.4 | 105.5k / 105.5k | 0/10 / 0/10 | 42% |
| x3 NY AM stack cap = 28.8k x 3 | +9687k | 183.1k | -107.1k | -79.3k | -44.9k | 1.35 | 52.9 | 90.4 | 105.5k / 105.5k | 0/10 / 0/10 | 42% |
| x3 NY AM stack cap = 28.8k x 3 + stream caps x 3 | +9703k | 183.1k | -107.1k | -79.3k | -44.9k | 1.35 | 53.0 | 90.6 | 105.5k / 105.5k | 0/10 / 0/10 | 42% |
| x4 AS BUILT ladder (R5/R9/R11 sets) | +12136k | 255.6k | -149.7k | -104.4k | -61.0k | 1.42 | 47.5 | 81.1 | 156.0k / 156.0k | 0/10 / 0/10 | 40% |
| x4 NY AM stack cap = 28.8k x 4 | +12136k | 255.6k | -149.7k | -104.4k | -61.0k | 1.42 | 47.5 | 81.1 | 156.0k / 156.0k | 0/10 / 0/10 | 40% |
| x4 NY AM stack cap = 28.8k x 4 + stream caps x 4 | +12087k | 255.6k | -149.7k | -104.4k | -61.0k | 1.42 | 47.3 | 80.7 | 156.0k / 168.8k | 0/10 / 0/10 | 39% |
| x5 AS BUILT ladder (R5/R9/R11 sets) | +14206k | 339.0k | -191.7k | -133.3k | -79.9k | 1.50 | 41.9 | 74.1 | 220.9k / 220.9k | 0/10 / 0/10 | 33% |
| x5 NY AM stack cap = 28.8k x 5 | +14206k | 339.0k | -191.7k | -133.3k | -79.9k | 1.50 | 41.9 | 74.1 | 220.9k / 220.9k | 0/10 / 0/10 | 33% |
| x5 NY AM stack cap = 28.8k x 5 + stream caps x 5 | +14160k | 339.0k | -191.7k | -133.3k | -79.9k | 1.50 | 41.8 | 73.9 | 220.9k / 234.4k | 0/10 / 0/10 | 33% |
Income per unit of DD falls from 84 at x1 to 75 (x2), 53 (x3), 47.5 (x4), 42 (x5); worst-week efficiency 131 -> 120 -> 90 -> 81 -> 74. At the x1 DD of 45.1k the book earns +3788k; scaling to x1.5 (EX-NYPM: DD 75.2k) already costs 67% more DD for 51% more income. So: more lots do NOT buy the same income per drawdown; the lever for Josh's goal (scale higher at the same DD) is fewer contracts per order, not a layer fix.
### 14.6 What follows (not run; stated so nothing is silently dropped)
(1) Order slicing: the cost is per ORDER size: sending the same lots as several smaller orders spaced in time (or more cells at fewer lots each, entering at different times) should cut the per-contract cost; the engine can test it with a split stream (S0 / S1 style, like sec 13) at x3-x5 with a delay between halves: a joint design for EX-FIT / EX-NYPM, 100-200 rows. (2) Per-session scale: London pays the steepest curve (x4 DD 4.8x, x5 6.8x), NY PM the flattest (3.8x at x4): size should go where the curve is flattest (NY PM, NY AM to x3), London near x1-x1.5 (EX-NYPM's mixes agree). (3) The path-dependence part in NY AM x4+ (C) is NY-FIB chain timing: the NY-FIB day cap (sec 6-9) is the only layer that already limits it.

## 15. FILL MODEL (code level), ORDER SLICING at scale, per-session size mixes (DIRECTIVE 2210Z follow-up; EX-STOP; ENGINE numbers)
### 15.1 What the engine does with a multi-lot order (code/replica/sim.py; reconciles EX-SLIP's 'no slippage' with sec 14)
walk(t, sign, qty) = average price of qty contracts against the 10-level L2 snapshot at or before t (CAUSAL: last record at or before t), +1 tick per further 10 contracts beyond the displayed 10 levels. MARKET ENTRY (submit_market, entry) and MARKET EXITS (UWTime, ExAlgo*, EarlyCut, StackCut ...): a 'mkt' event 1.0 s after the decision (LAT_FILL; exits 0.5 s after the exit request) fills at walk(): 1 lot = touch of the snapshot (0 ticks vs touch), 8 lots walks levels. NATIVE RESTING STOP: on the first print at or through the stop price, fill = walk(now, -side, pos_qty): the book at the trigger print for the whole position, not the stop level. TARGET: resting limit, fills at the target price at the first print at or through it (TARGET_MODE touch_priority), no impact. LIMIT ENTRY: limit + hair, no impact. Fee 4.84 per lot per round trip. EX-SLIP checked it on 17,023 trades (engine entry fills 0.30 / 0.30 / 0.96 / 0.83 ticks vs touch at 2 / 4 / 5 / 6 lots vs its own walk 0.26 / 0.67 / 1.03 / 0.85) and corrected its re-scores: only the stop lag (touch 0-0.1 s after the trigger vs the engine's exit) is extra; the 'extra on top of engine' walk columns double counted.
### 15.2 ORDER SLICING in the exact engine (new hook code/ex_stop/dx_slice.py, set builder exact_build4.py; sets TL3_EXS_SL<k>_<AS|LO|NY|NP>_<V>)
Every entry, market exit and resting-stop exit of >= 4 lots is sent as n child orders dt seconds apart (lots split evenly), same trade object (average entry price, bracket re-placed per fill, one trade booked when the last child fills), all layers as in the ladder sets (rescaled caps are not needed, sec 14.4). Variants: V1 2 children 5 s, V2 2 children 15 s, V3 3 children 10 s, V5 4 children 10 s, V6 3 children 20 s. Whole book = the four slice sets summed; reference = the unsliced ladder at the same scale. 'held-out' = DD / worst week of the sliced book vs the unsliced ladder in the 10 two-period windows; walk-forward = 2-week windows vs the unsliced ladder (bar 58%).
| scale / variant | income | max DD | worst week | worst day | DD / (k x d1 DD) | income / DD | L13 / L26 DD | vs unsliced ladder: DD | income | held-out (test-window DD <= unsliced / ww >=, mean DD / income) | walk-forward vs unsliced |
|---|---|---|---|---|---|---|---|---|---|---|---|
| x2 unsliced (ladder) | +7021k | 93.8k | -58.5k | -51.3k | 1.04 | 74.9 | 65.2k / 65.2k | - | - | - | - |
| x2 sliced V3 (3 children 10 s) | +6628k | 107.9k | -66.6k | -59.7k | 1.20 | 61.4 | 46.7k / 70.4k | +15.1% | -5.6% | 5/10 / 6/10, +2.7% / -6.9% | 49% |
| x3 unsliced (ladder) | +9687k | 183.1k | -107.1k | -79.3k | 1.35 | 52.9 | 105.5k / 105.5k | - | - | - | - |
| x3 sliced V1 (2 children 5 s) | +9943k | 194.4k | -115.5k | -77.5k | 1.44 | 51.2 | 93.5k / 93.5k | +6.1% | +2.6% | 4/10 / 3/10, -0.6% / +2.6% | 54% |
| x3 sliced V2 (2 children 15 s) | +9073k | 194.2k | -102.0k | -75.6k | 1.44 | 46.7 | 92.1k / 121.1k | +6.0% | -6.3% | 3/10 / 8/10, +0.3% / -7.6% | 57% |
| x3 sliced V3 (3 children 10 s) | +9401k | 179.0k | -104.9k | -92.1k | 1.32 | 52.5 | 71.9k / 113.8k | -2.2% | -3.0% | 9/10 / 8/10, -6.3% / -4.1% | 58% |
| x3 sliced V5 (4 children 10 s) | +8828k | 165.3k | -101.3k | -86.2k | 1.22 | 53.4 | 74.1k / 165.1k | -9.7% | -8.9% | 6/10 / 8/10, +4.3% / -9.6% | 58% |
| x3 sliced V6 (3 children 20 s) | +8971k | 224.8k | -96.8k | -92.2k | 1.66 | 39.9 | 72.6k / 224.8k | +22.7% | -7.4% | 6/10 / 7/10, +20.7% / -8.6% | 54% |
  per session DD (unsliced / V1 / V2 / V3), k=3: AS 146.6k / 142.3k / 143.9k / 140.6k / 138.5k / 139.4k; LO 103.7k / 100.4k / 96.9k / 98.4k / 106.7k / 108.0k; NY 127.6k / 145.0k / 155.0k / 143.6k / 153.3k / 146.8k; NP 131.6k / 141.1k / 130.1k / 131.8k / 131.2k / 128.0k
| x5 unsliced (ladder) | +14206k | 339.0k | -191.7k | -133.3k | 1.50 | 41.9 | 220.9k / 220.9k | - | - | - | - |
| x5 sliced V1 (2 children 5 s) | +15412k | 340.4k | -198.4k | -141.5k | 1.51 | 45.3 | 178.4k / 178.4k | +0.4% | +8.5% | 6/10 / 5/10, -3.6% / +8.8% | 67% |
| x5 sliced V2 (2 children 15 s) | +14047k | 343.3k | -179.1k | -138.1k | 1.52 | 40.9 | 172.3k / 228.7k | +1.3% | -1.1% | 3/10 / 9/10, -3.5% / -2.1% | 63% |
| x5 sliced V3 (3 children 10 s) | +14986k | 303.2k | -177.3k | -164.2k | 1.35 | 49.4 | 139.2k / 191.0k | -10.6% | +5.5% | 10/10 / 9/10, -14.4% / +4.3% | 70% |
| x5 sliced V5 (4 children 10 s) | +13930k | 288.9k | -164.1k | -154.0k | 1.28 | 48.2 | 141.1k / 274.6k | -14.8% | -1.9% | 6/10 / 9/10, -2.4% / -3.0% | 63% |
| x5 sliced V6 (3 children 20 s) | +14160k | 369.6k | -161.4k | -163.5k | 1.64 | 38.3 | 169.8k / 369.6k | +9.0% | -0.3% | 6/10 / 9/10, +7.5% / -1.6% | 60% |
  per session DD (unsliced / V1 / V2 / V3), k=5: AS 274.9k / 236.9k / 238.9k / 234.7k / 231.5k / 231.3k; LO 209.5k / 196.8k / 184.6k / 198.3k / 216.8k / 211.9k; NY 256.7k / 264.0k / 254.5k / 235.4k / 248.9k / 231.9k; NP 223.9k / 246.4k / 245.6k / 235.9k / 231.7k / 238.6k
Reading: slicing helps only at large size and only when the order is cut into several children: at x2 it hurts (3 children 10 s: DD +15%, income -5.6%); at x3 only 3-4 children help (V3 DD -2.2% / income -3.0%; V5 DD -9.7% / income -8.9%); at x5 3 children 10 s is the best balance (DD 303.2k vs 339.0k = -10.6%, income +5.5%, worst week -177.3k vs -191.7k, last 13 weeks DD 139.2k vs 220.9k, held-out DD 10 of 10 and worst week 9 of 10, mean DD -14.4%, walk-forward 70%), 4 children 10 s cuts DD 14.8% for income -1.9% (held-out 6 of 10, worst week -164.1k, walk-forward 63%); 2 children are neutral to worse; spacing 20 s is worse (stops and time exits wait too long). At x5 sliced V3 the curve is DD / (k x d1 DD) 1.35 (unsliced 1.50) and income per DD 49 (unsliced 42): slicing bends the curve but does not straighten it (x1 is 84, x2 75). Sessions: Asia gains at x3-x5 (-5% to -16% DD), London a little (-3% to -12%), NY AM loses at x3 (+13% to +21%) and gains at x5 only with 3-4 children, NY PM is flat to worse; so slicing is a size-5 tool for Asia / London / NY AM, not a general fix.
### 15.3 Per-session size mixes (existing ladder sets, whole-book engine numbers, 1296 combos of x1 / 1.5 / 2 / 3 / 4 / 5 per session; no new runs)
d1 {'net': 3788.4, 'dd': 45.1, 'ww': -28.9, 'wd': -27.0}
| rank | mix Asia / London / NY AM / NY PM | income | max DD | worst week | worst day | income / DD | L13 / L26 DD |
|---|---|---|---|---|---|---|---|
| 1 | x1 / x1.5 / x1 / x1 | +4063k (+7.2%) | 44.4k | -36.5k | -28.5k | 91 | 37.5k / 37.5k |
| 2 | x1 / x1 / x1 / x1 | +3788k (+0.0%) | 45.1k | -28.9k | -27.0k | 84 | 33.2k / 33.2k |
HELD-OUT (pick on 3 of 5 periods: max income at DD <= d1 DD on those 3; read on 2; 10 splits): test DD <= d1 DD in 3 of 10, mean DD +9.9%, income +5.3%, worst week better 3 of 10; picks ['x1/x1.5/x1/x1', 'x1/x1/x1/x1', 'x1/x1/x1/x1.5']
best at DD <= 1.25 x d1 (56.4k): x1/x1/x2/x1 income +5316k DD 56.1k (income per DD 95)
best at DD <= 1.50 x d1 (67.6k): x1/x2/x2/x1.5 income +6029k DD 64.7k (income per DD 93)
best at DD <= 2.00 x d1 (90.2k): x2/x3/x2/x2 income +7454k DD 89.5k (income per DD 83)
Reading: at DD no larger than d1's 45.1k the only mix that beats d1 is London x1.5 (+4063k, DD 44.4k, income per DD 91 vs 84) and its held-out pick fails (3 of 10); with a looser DD limit the mixes help: DD <= 1.25 x d1: NY AM x2, others x1: +5316k / 56.1k (income per DD 95); DD <= 1.5 x d1: London x2, NY AM x2, NY PM x1.5: +6029k / 64.7k (93); DD <= 2 x d1: x2 / x3 / x2 / x2: +7454k / 89.5k (83 vs uniform x2 75). So more size belongs on NY AM (to x2) and London (to x2-x3), NOT on NY PM or Asia beyond x1-x2, on this decomposition (NY PM has the flattest curve but its x1 DD is the largest, 46.5k).

## 16. SIZE-NEUTRAL FILLS (2311Z) AND THE DOLLAR-THRESHOLD AUDIT (2325Z) (EX-STOP; engine numbers)
### 16.1 The switch
Hook code/ex_stop/dx_sizeneutral.py (additive, default OFF = absent from the set JSON): overrides Replica.walk(t, sign, qty) with walk(t, sign, 1), so every market entry, market exit, resting-stop exit and StackCut fills at the price a 1-lot order gets at that moment (touch of the 10-level snapshot); P&L = per-lot result x lots; targets and limit entries are untouched; lot-dependent layers still see the real lots. In a builder: `sys.path.insert(0, 'code/ex_stop'); import sn; sn.add(d)` before `A.G.write`. Queue rows unchanged.
IDENTITY (month 202405, d1 ladder sets x1 vs x2 / x3 / x5, Asia, London, NY AM, NY PM, matched trade for trade by book / signal time / side): entry price difference max 0.00 pts, exit price difference max 0.00 pts, per-lot gross difference max 0.0 on every matched trade at all three scales. Residuals: lot totals are not exactly k x (builders round half-up per stream: Asia 1.90 / 2.90 / 4.80, London 1.78 / 2.78 / 4.56, NY AM 1.90 / 2.90 / 4.79, NY PM 1.94 / 2.94 / 4.87 of x1) and NY PM day halts / profit cap change its trade set (54 / 49 / 54 / 53 trades); the other sessions have identical trade sets.
### 16.2 SIZE-NEUTRAL LADDER (full history, exact, d1 sets + hook; sets TL3_EXS_SN{1,2,3,5}_{AS,LO,NY,NP})
SIZE-NEUTRAL LADDER (d1 sets + dx_sizeneutral hook; exact; engine numbers)
| scale | income | max DD | worst week | worst day | worst month | DD / (k x x1 DD) | income / (k x x1 income) | income / DD | L13 / L26 DD | test-window DD <= k x x1 / ww | walk-forward vs k x x1 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| x1 | +3923k | 43.4k | -28.4k | -26.8k | -13.3k | 1.00 | 1.00 | 90.5 | 33.0k / 33.0k | 10/10 / 10/10 | 0% |
| x2 | +7611k | 86.5k | -55.6k | -50.4k | -25.6k | 1.00 | 0.97 | 88.0 | 64.1k / 64.1k | 8/10 / 4/10 | 63% |
| x3 | +11286k | 134.3k | -84.0k | -77.2k | -39.9k | 1.03 | 0.96 | 84.0 | 97.2k / 97.2k | 4/10 / 4/10 | 60% |
| x5 | +18523k | 224.8k | -139.5k | -127.6k | -66.1k | 1.04 | 0.94 | 82.4 | 161.3k / 161.3k | 4/10 / 4/10 | 57% |
per session DD x1 / x2 / x3 / x5 and ratio to k x x1:
  AS 49.3k / 92.1k / 141.4k / 233.5k | ratios 1.00 / 0.93 / 0.96 / 0.95 | income +1007k / +1895k / +2847k / +4684k
  LO 30.3k / 63.4k / 93.3k / 158.8k | ratios 1.00 / 1.05 / 1.03 / 1.05 | income +533k / +916k / +1456k / +2380k
  NY 40.4k / 81.1k / 121.5k / 202.0k | ratios 1.00 / 1.00 / 1.00 / 1.00 | income +1707k / +3416k / +4988k / +8224k
  NP 42.3k / 86.0k / 129.4k / 221.0k | ratios 1.00 / 1.02 / 1.02 / 1.05 | income +676k / +1385k / +1994k / +3235k

Reading: with size-neutral fills the ladder is linear: whole-book DD / (k x x1 DD) = 1.00 / 1.03 / 1.04 at x2 / x3 / x5 (as-built engine ladder 1.04 / 1.35 / 1.50 at the same scales), income per DD 90.5 / 88.0 / 84.0 / 82.4 (as-built ladder 84 / 75 / 53 / 42), income / (k x x1 income) 0.97 / 0.96 / 0.94 (the residual is lot rounding and layer effects; the NY AM session is exactly linear in DD, 1.00 at every scale; London 1.03-1.05, NY PM 1.02-1.05, Asia 0.93-0.96). Held-out: test-window DD at or below k x x1 in 8 / 4 / 4 of 10 at x2 / x3 / x5 (DD sits 3-4% above the straight line at x3-x5), walk-forward 63% / 60% / 57%.
### 16.3 DOLLAR-THRESHOLD AUDIT of the d1 sets (answers 2325Z; read from the set JSONs and the layer code)
| session | constant | what it is in the code | scales with lots? | d1 value vs its live basis |
|---|---|---|---|---|
| NY AM | stack loss cap 28,800 | lay_hooks stack_caps loss: day loss halt on the SUM of the 5 books | NO (static dollars) | live NY AM set J1G: 28,800 at lots 6 / 2 / 2 / 4 / 4 = 18; d1 lots 4 / 4 / 1 / 5 / 8 = 22: LEFTOVER (proportional would be 35,200; 6 x median book R at d1 lots 6,000 = 36,000) |
| NY AM | stream day caps [72000, 21600] | per-book [profit, loss] day halt (SIM.DAYCAP) | NO (same pair copied on every stream) | live lots 6 / 2 / 2 / 4 / 4; d1 4 / 4 / 1 / 5 / 8: LEFTOVER |
| NY AM | sizer thr 0.3, x0.5 | ER sizer | no dollars (half-up min 1 lot) | - |
| NY AM | BookLock [2.0, 0.67, -12.0] | R = base lots x size mult x stop x $20 per book | YES (R-based) | - |
| NY AM | c_gov, dcap 1 | counts | n/a | - |
| NY PM | stack profit cap 11,200 | lay_hooks stack_caps profit on the SUM of the 2 books | NO (static) | live NY PM TL3_DX_NP_SBK2_F2: NP-BOND lots 3 / 6 + NP-DOW 6 / 3 (peak 12) with 11,200; d1 NP-BOND 2 / 4 + NP-DOW 6 / 3 (peak 10): LEFTOVER (proportional 9,333) |
| NY PM | stream day caps [84000, 25200] | per-book day halt | NO | same lots story |
| NY PM | dl stack Y 6000 | $ per LOT per book: thr = -Y x the triggering book's base lots | YES (already per lot; an extra x k double counts) | - |
| NY PM | dl book X 3, consec N, BookLock [3.0, 0.33, -12.0] | counts / R-based | YES / n/a | - |
| Asia | stack loss cap 28,800 | day loss halt on the SUM | NO (static; builders recompute 6R) | R per stream at d1 lots: 4,800 / 1,800 / 4,800 / 4,800, median 4,800, 6R = 28,800: consistent with the 6R rule (28,800 x total lots / 19 at d1) |
| Asia | stream caps 3e12 | off | - | - |
| London | stack loss cap 21,600 | day loss halt | NO (static; builders recompute 6R) | R 4,800 / 2,400 / 1,800 / 9,600 / 4,800 / 1,200, median 3,600, 6R = 21,600: consistent |
| London | stream caps 3e12, zone dist (points), dcap 1, DLC N 3 | off / points / counts | n/a | - |
RULE for builders (every dollar threshold = tested value x lots / tested lots): NY AM session loss stop = 6 x median over the ON books of (stop x $20 x lots in force) (= 28,800 at the live lots, 36,000 at d1 lots); Asia / London the same 6R rule already used by their builders; NY PM profit stop = tested 11,200 x lots in force / tested lots (12 at live): 9,333 at d1; stream day caps = tested pair x the stream's lots / the stream's tested lots.
### 16.4 EFFECT of the corrected thresholds on d1 (size-neutral; whole book vs SN x1 +3923k / DD 43.4k / worst week -28.4k / worst day -26.8k)
V85 dollar-threshold variants on d1 (size-neutral), whole book vs SN x1
  NYa NY AM stack loss cap 35,200 (28,800 x 22 / 18 live lots): income +3923k (+0k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  NYb NY AM stack loss cap off: income +3923k (+0k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  NYc NY AM stack 35,200 + stream day caps x stream lots / live lots: income +3923k (+0k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  NPa NY PM stack profit cap 9,333 (11,200 x 10 / 12): income +3942k (+19k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  NPb NY PM stack profit cap off: income +3951k (+28k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  NPc NY PM 9,333 + stream caps scaled: income +3942k (+19k) DD 43.4k ww -28.4k wd -26.8k | held-out DD<=SN1 10/10
  SN x1 baseline: income +3923k DD 43.4k ww -28.4k wd -26.8k
CONFIRMED: none of the leftovers is binding on d1: NY AM stack cap 35,200, OFF, or 35,200 + stream caps scaled to the d1 lots all give income +3923k, DD 43.4k, worst week -28.4k to the dollar; NY PM profit cap 9,333 (-2k) or OFF (+28k) or with scaled stream caps: DD and worst week unchanged. So v85's session dollar stops, written as k x R or x lots, do not change d1 and are free insurance at scale; a form 'k x median R' needs no further test at x2 / x3 / x5 because the cap does not bind at any scale (sec 14.4: x2-x5 identical with 28.8k x k and 4.89 x).
