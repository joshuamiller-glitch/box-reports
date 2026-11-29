# IRX_NY09_T15_PACK (W-PLAN-AS, relay 1708Z, 29 Nov 2026; research only): NY09 with a 15 pt target / 150 pt stop

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**LABEL: EXACT ENGINE (2 lots, alone, run-merged IRR_NY09 bars, per-day R / D rule, hold to the bell, engine fee $2.36 per 2-lot trade; the tick tape's $4.84 per lot is $7.32 per trade more), IN-SAMPLE for the choice of cell (8 targets x 4 stops tried on one history), EARLIER = 2023-04..2025-09, FORWARD = 2025-10..2026-10. Set: `TL3_DX_NY_IRL_N9_15_150_A`.**

## Result first (pick on EARLIER only, read FORWARD)
Pick rule: best EARLIER net / weekly max DD among the targets 4-25 pt at the 150 pt stop (the 8 cells T = 4, 6, 8, 10, 12, 15, 20, 25): **T 15 wins (85.9k / 8.2k = 10.4; T 12 7.4, T 20 7.9, T 25 8.6, T 10 5.6, T 8 7.4, T 6 5.0, T 4 3.0).** FORWARD it reads: net +32,953 (4 pt: +11,997), weekly DD -8,650 (4 pt: -5,805), 162 trades, 6 full stops (4 pt: 2), 9 of 12 months positive (4 pt: 10 of 12): holds, with more stops.
| bracket 150 pt stop | window | trades | net $ | weekly max DD $ | worst week $ | worst day $ | full stops (per 100) | bell-exit losses (n / $) | largest loss $ | win % | weeks positive |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 4 pt (tonight) | ALL | 644 | 38,945 | -9,057 | -5,780 | -5,977 | 6 (0.93) | 19 / -22,630 | -6,012 | 96.1 | 90.1% |
| 4 pt | EARLIER | 469 | 26,948 | -9,057 | -5,780 | -5,977 | 4 | 17 / -19,580 | -6,012 | 95.5 | 89.4% |
| 4 pt | FORWARD | 175 | 11,997 | -5,805 | -5,805 | -5,835 | 2 | 2 / -3,050 | -5,992 | 97.7 | 92.0% |
| **15 pt** | ALL | 574 | **118,860** | **-12,106** | -6,522 | -5,992 | 15 (2.61) | 60 / -89,637 | -6,012 | 86.9 | 76.2% |
| **15 pt** | EARLIER | 412 | 85,908 | -8,237 | -6,522 | -5,977 | 9 | 52 / -69,578 | -6,012 | 85.2 | 74.8% |
| **15 pt** | FORWARD | 162 | 32,953 | -8,650 | -5,967 | -5,992 | 6 | 8 / -20,059 | -6,002 | 91.4 | 80.0% |
**In dollars (the question "more money at the same DD"):** over 42 months the 15 pt target earns 3.1x the 4 pt target (+79.9k) for a weekly DD 1.34x as large (-12.1k vs -9.1k; EARLIER it is smaller, -8.2k vs -9.1k; FORWARD it is 1.5x, -8.65k vs -5.8k). The worst week (-6.5k vs -5.8k) and worst day (-6.0k) are about the same because the full stop is the same 150 pt; what changes is how OFTEN it happens (15 vs 6 full stops, 2.6 vs 0.9 per 100 trades), the win rate (86.9% vs 96.1%) and the number of trades that run to the bell and lose (60 vs 19, -89.6k vs -22.6k in total, offset by +15 pt winners). Positive weeks fall from 90% to 76%. Median time to the target is about 2 minutes at 15 pt (4 pt: 5 s); the slowest tenth takes 22 minutes.
**Neighbours (150 pt stop, ALL months, net / weekly DD / full stops): T 10 83.0k / -10.8k / 13; T 12 96.2k / -9.4k / 14 (EARLIER 69.5k, FORWARD 26.7k); T 15 118.9k / -12.1k / 15; T 20 136.4k / -15.4k / 21; T 25 125.9k / -22.8k / 28 (FORWARD DD -22.8k).** Net rises to T 20; weekly DD and stops rise with T; income / DD peaks at T 12-15. So 15 is not a spike: T 12 and T 20 are within 30% in net and the DD stays at -9k to -15k up to T 20.
**Chance caveat (IR_BY_TARGET_SIZE, pool-level, quick-sim):** NY AM books above about T 10-12 are at chance level: real / shuffled pass count falls from 4.0x at T 4 to 1.4-2.1x at T 10-15 and below 1x at T 20-25. This cell is not drawn from a chance-level pool, it is the NY09 book re-bracketed (the same signals, 8 targets x 4 stops read once), but its 15 pt result is a bracket SEARCH on one 42-month history; the forward half (+33.0k) is not independent of the grid. The structural reason it can pay is that NY09's entries are followed by a bounce of 15 pt more often than the stop is hit; the price is 2.6 stops per 100 trades.

## Bar rule, thresholds, trigger, seed: IDENTICAL to NY09 (nothing changes except the bracket)
Full rules: `IR_NY09_BUILD_PACK.md` (R / D rule), `IR_NY09_SEED_TABLE.md` (25-session counts, R* / D*, trigger state), `IR_NY09_SEED_OTHER_SESSIONS.md` (London / pre / NY PM tables), `IRX_NY09_*` vectors in `IRR_NY09_BARS200.md`. In short: bars `med_dltor_B200` = composite bars (close at the first print with range >= R ticks OR |cum signed size| >= D contracts, the closing print stays; last unfinished bar dropped) with the median-price transform; R / D per (day, session) = the grid value whose trailing-20-session median bar count is closest in log to 200; trigger keltner break_native {clk 20 -> L = 20, k 2.0}: EMA(close, 20), unit = 2.0 x sqrt(20) x population std of the last 20 close differences, UP / LO = EMA +- unit, edge events, one continuous row over London / pre / NY AM / NY PM, signals only on NY AM bars, signals from the 2,000th bar on.
**Monday 30 Nov values:** NY AM R* / D* = 142 / 106; London 77 / 49; pre-market 41 / 30; NY PM 94 / 106. **Seed after the last bar of Fri 27 Nov (1/16-point units):** last NY AM bar 11:57:41 ET close 426168.0, EMA 426230.3230120935, UP 428397.3921849627, LO 424063.2538392243 (not outside); last bar of the row 12:29:54 ET close 426196.0, EMA 426044.4571490587, UP 427454.5450895787, LO 424634.3692085387, 1,423,558 bars. The only NY AM event on 27 Nov: 10:38:10 ET long (close 424914.0).
**Bracket and fill (engine):** MARKET entry at the signal second + 1.0 s (the book walked for 2 lots), target 15 pt (a print must trade through), resting stop 150 pt, hold to the 12:00 bell (UWTime exit). 15 pt needs a 15 pt move before 12:00: 60 of 574 trades end at the bell at a loss (average -1.5k).

## 10 trades as vectors (last 10 exact-engine trades through 2026-10; csv)
```csv
signal_et,entry_et,side,entry_px,exit_et,exit_px,exit,lots,net_fee
2026-10-08 10:53:46,2026-10-08 10:53:47,-1,31258.75,2026-10-08 10:54:43,31243.75,Target,2,597.6
2026-10-12 09:32:47,2026-10-12 09:32:48,-1,30944.375,2026-10-12 10:06:48,30929.5,Target,2,592.6
2026-10-13 09:39:05,2026-10-13 09:39:06,1,30737.875,2026-10-13 09:39:35,30753.0,Target,2,602.6
2026-10-13 10:54:14,2026-10-13 10:54:15,-1,30695.375,2026-10-13 11:25:27,30680.5,Target,2,592.6
2026-10-15 10:43:24,2026-10-15 10:43:25,1,29918.0,2026-10-15 10:47:02,29933.0,Target,2,597.6
2026-10-16 11:07:01,2026-10-16 11:07:02,-1,29736.25,2026-10-16 11:08:28,29721.25,Target,2,597.6
2026-10-16 11:08:32,2026-10-16 11:08:33,-1,29720.5,2026-10-16 11:09:49,29705.5,Target,2,597.6
2026-10-16 11:10:27,2026-10-16 11:10:28,-1,29687.75,2026-10-16 11:22:07,29672.75,Target,2,597.6
2026-10-20 10:30:26,2026-10-20 10:30:27,1,29895.875,2026-10-20 11:12:42,29756.625,Stop,2,-5572.4
2026-10-28 09:48:24,2026-10-28 09:48:25,-1,29801.625,2026-10-28 09:48:34,29786.75,Target,2,592.6
```
## Monthly series (exact, 15 pt / 150, $)
| month | trades | net | full stops |
|---|---|---|---|
| 2023-04 | 15 | +3075 | 0 |
| 2023-05 | 15 | +100 | 0 |
| 2023-06 | 14 | +3017 | 0 |
| 2023-07 | 10 | +721 | 0 |
| 2023-08 | 14 | +1497 | 1 |
| 2023-09 | 11 | +6584 | 0 |
| 2023-10 | 17 | +8050 | 0 |
| 2023-11 | 21 | +9375 | 0 |
| 2023-12 | 8 | +2356 | 0 |
| 2024-01 | 11 | -3061 | 1 |
| 2024-02 | 13 | +44 | 0 |
| 2024-03 | 8 | +2716 | 0 |
| 2024-04 | 14 | +987 | 1 |
| 2024-05 | 15 | +4130 | 0 |
| 2024-06 | 9 | +5379 | 0 |
| 2024-07 | 19 | -2045 | 2 |
| 2024-08 | 18 | +2903 | 1 |
| 2024-09 | 11 | +2049 | 0 |
| 2024-10 | 18 | +7873 | 0 |
| 2024-11 | 16 | +1727 | 1 |
| 2024-12 | 16 | +3542 | 0 |
| 2025-01 | 10 | +5971 | 0 |
| 2025-02 | 16 | -3773 | 1 |
| 2025-03 | 6 | +3581 | 0 |
| 2025-04 | 19 | +9610 | 0 |
| 2025-05 | 17 | +4305 | 0 |
| 2025-06 | 13 | +2699 | 0 |
| 2025-07 | 13 | +4164 | 0 |
| 2025-08 | 15 | -2995 | 1 |
| 2025-09 | 10 | +1326 | 0 |
| 2025-10 | 17 | -8650 | 2 |
| 2025-12 | 12 | +5102 | 0 |
| 2026-01 | 23 | +4361 | 0 |
| 2026-02 | 25 | +8366 | 1 |
| 2026-03 | 10 | -4364 | 1 |
| 2026-04 | 10 | +5971 | 0 |
| 2026-05 | 12 | +7172 | 0 |
| 2026-06 | 9 | +5374 | 0 |
| 2026-07 | 7 | +3278 | 0 |
| 2026-08 | 11 | -2106 | 1 |
| 2026-09 | 11 | +5664 | 0 |
| 2026-10 | 15 | +2785 | 1 |
Forward months: 12 trading months, 9 positive, 3 negative. Full-stop days: 2023-08-04, 2024-01-11, 2024-04-18, 2024-07-11, 2024-07-22, 2024-08-05, 2024-11-21, 2025-02-13, 2025-08-28, 2025-10-01, 2025-10-17, 2026-02-03, 2026-03-02, 2026-08-13, 2026-10-20 (the 4 pt book's 6 stop days are among them).

## What to run
Two panel numbers: target 15, stop 150 (everything else as NY09). Cost: full stops 6 -> 15 in 42 months (2 -> 6 forward), weekly DD -9.1k -> -12.1k (EARLIER -8.2k, FORWARD -8.7k), positive weeks 90% -> 76%, win rate 96% -> 87%. Gain: net 38.9k -> 118.9k (FORWARD 12.0k -> 33.0k). Safer fall-back if the relay wants fewer stops: T 12 (net 96.2k, DD -9.4k, 14 stops, FORWARD 26.7k / -9.4k).


## UPDATE (relay IRJ_TEN): the 120 pt stop variant, and WHICH STOP TO SHIP by the dollar numbers
**Ship 15 pt / 120 pt stop (`TL3_DX_NY_IRL_N9_15_120_A`), not 15 / 150.** Same signals, same bars / thresholds / trigger / seed; only the stop changes from 150 to 120.
| ALL 42 months, exact engine, engine fee | 15 / 150 | 15 / 120 | 4 / 150 (tonight) | 4 / 120 |
|---|---|---|---|---|
| net $ | 118,860 | **125,986** | 38,945 | 46,300 |
| weekly max DD $ | -12,106 | **-7,538** | -9,057 | -6,672 |
| worst week $ | -6,522 | **-5,332** | -5,780 | -4,550 |
| largest loss $ (one full stop) | -6,012 | **-4,807** | -6,012 | -4,802 |
| full stops | 15 | 21 | 6 | 7 |
| bell-exit losses (n / $) | 60 / -89.6k | 56 / -71.4k | 19 / -22.6k | 18 / -18.2k |
| EARLIER net / DD / stops | 85.9k / -8.2k / 9 | 96.8k / -7.0k / 10 | 26.9k / -9.1k / 4 | 31.5k / -6.7k / 5 |
| LATER net / DD / stops | 33.0k / -8.65k / 6 | 29.2k / -7.2k / 11 | 12.0k / -5.8k / 2 | 14.8k / -4.3k / 2 |
By dollars the 120 stop wins at the 15 pt target on net (+7.1k), weekly DD (-7.5k vs -12.1k), worst week and largest loss; it costs 6 more full stops over 42 months (each 1.2k smaller) and LATER net is 3.8k lower (29.2k vs 33.0k, 11 vs 6 stops). EARLIER-pick ranking: 15 / 120 13.9 vs 15 / 150 10.4. IRJ's figures (121.8k, DD -7.8k for 15 / 120; 41.6k, -6.8k for 4 / 120) are the same rows on the tick-tape fee basis ($7.32 per trade lower): consistent with these.

### Cell 15 / 120 (set `TL3_DX_NY_IRL_N9_15_120_A`) vs tonight 4 / 150
| | window | trades | net $ | weekly DD $ | worst week $ | worst day $ | full stops | bell-exit losses | largest loss $ | win % | weeks positive |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 15 / 120 | ALL | 576 | +125986 | -7538 | -5332 | -4807 | 21 | 56 / -71377 | -4807 | 86.6 | 75.0% |
| 15 / 120 | EARLIER | 413 | +96755 | -6977 | -5332 | -4787 | 10 | 51 / -65105 | -4802 | 85.2 | 74.8% |
| 15 / 120 | LATER | 163 | +29230 | -7202 | -4807 | -4807 | 11 | 5 / -6272 | -4807 | 90.2 | 76.0% |
| 4 / 150 (tonight) | ALL | 644 | +38945 | -9057 | -5780 | -5977 | 6 | 19 / -22630 | -6012 | 96.1 | 90.1% |
| 4 / 150 (tonight) | EARLIER | 469 | +26948 | -9057 | -5780 | -5977 | 4 | 17 / -19580 | -6012 | 95.5 | 89.4% |
| 4 / 150 (tonight) | LATER | 175 | +11997 | -5805 | -5805 | -5835 | 2 | 2 / -3050 | -5992 | 97.7 | 92.0% |

Median time to target 117 s (slowest tenth 1324 s). Forward months: 12, positive 8, negative 4 (all months positive 35 / negative 7). Full-stop days: 2023-08-04, 2024-01-11, 2024-04-18, 2024-07-11, 2024-07-22, 2024-08-05, 2024-11-21, 2025-02-13, 2025-06-04, 2025-08-28, 2025-10-01, 2025-10-17, 2025-10-31, 2026-01-09, 2026-02-03, 2026-03-02, 2026-03-30, 2026-06-10, 2026-07-02, 2026-08-13, 2026-10-20.

10 trades (last, csv):
```csv
signal_et,entry_et,side,entry_px,exit_et,exit_px,exit,lots,net_fee
2026-10-08 10:53:46,2026-10-08 10:53:47,-1,31258.75,2026-10-08 10:54:43,31243.75,Target,2,597.6
2026-10-12 09:32:47,2026-10-12 09:32:48,-1,30944.375,2026-10-12 10:06:48,30929.5,Target,2,592.6
2026-10-13 09:39:05,2026-10-13 09:39:06,1,30737.875,2026-10-13 09:39:35,30753.0,Target,2,602.6
2026-10-13 10:54:14,2026-10-13 10:54:15,-1,30695.375,2026-10-13 11:25:27,30680.5,Target,2,592.6
2026-10-15 10:43:24,2026-10-15 10:43:25,1,29918.0,2026-10-15 10:47:02,29933.0,Target,2,597.6
2026-10-16 11:07:01,2026-10-16 11:07:02,-1,29736.25,2026-10-16 11:08:28,29721.25,Target,2,597.6
2026-10-16 11:08:32,2026-10-16 11:08:33,-1,29720.5,2026-10-16 11:09:49,29705.5,Target,2,597.6
2026-10-16 11:10:27,2026-10-16 11:10:28,-1,29687.75,2026-10-16 11:22:07,29672.75,Target,2,597.6
2026-10-20 10:30:26,2026-10-20 10:30:27,1,29895.875,2026-10-20 11:12:21,29775.75,Stop,2,-4807.4
2026-10-28 09:48:24,2026-10-28 09:48:25,-1,29801.625,2026-10-28 09:48:34,29786.75,Target,2,592.6
```
Monthly series (exact, $):
| month | trades | net | full stops |
|---|---|---|---|
| 2023-04 | 15 | +3075 | 0 |
| 2023-05 | 15 | +100 | 0 |
| 2023-06 | 14 | +3017 | 0 |
| 2023-07 | 10 | +721 | 0 |
| 2023-08 | 14 | +2687 | 1 |
| 2023-09 | 11 | +6584 | 0 |
| 2023-10 | 17 | +8050 | 0 |
| 2023-11 | 21 | +9375 | 0 |
| 2023-12 | 8 | +2356 | 0 |
| 2024-01 | 12 | -1488 | 1 |
| 2024-02 | 13 | +44 | 0 |
| 2024-03 | 8 | +2716 | 0 |
| 2024-04 | 14 | +2152 | 1 |
| 2024-05 | 15 | +4130 | 0 |
| 2024-06 | 9 | +5379 | 0 |
| 2024-07 | 19 | +85 | 2 |
| 2024-08 | 18 | +4133 | 1 |
| 2024-09 | 11 | +2049 | 0 |
| 2024-10 | 18 | +7873 | 0 |
| 2024-11 | 16 | +2937 | 1 |
| 2024-12 | 16 | +3542 | 0 |
| 2025-01 | 10 | +5971 | 0 |
| 2025-02 | 16 | -2498 | 1 |
| 2025-03 | 6 | +3581 | 0 |
| 2025-04 | 19 | +9610 | 0 |
| 2025-05 | 17 | +4305 | 0 |
| 2025-06 | 13 | +2514 | 1 |
| 2025-07 | 13 | +4164 | 0 |
| 2025-08 | 15 | -1735 | 1 |
| 2025-09 | 10 | +1326 | 0 |
| 2025-10 | 18 | -5342 | 3 |
| 2025-12 | 12 | +5102 | 0 |
| 2026-01 | 23 | +5251 | 1 |
| 2026-02 | 25 | +9646 | 1 |
| 2026-03 | 10 | -4779 | 2 |
| 2026-04 | 10 | +5971 | 0 |
| 2026-05 | 12 | +7172 | 0 |
| 2026-06 | 9 | +14 | 1 |
| 2026-07 | 7 | -2067 | 1 |
| 2026-08 | 11 | -951 | 1 |
| 2026-09 | 11 | +5664 | 0 |
| 2026-10 | 15 | +3550 | 1 |
