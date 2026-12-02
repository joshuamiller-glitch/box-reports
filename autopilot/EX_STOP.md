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

