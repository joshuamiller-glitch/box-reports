# EX-GATE: new candidates that trade AFTER the open-hour failure (order of 3 Dec 13:30Z, LEAD)

Labels: tape estimator (ko_sf / hf_core walk_batch) on 5-minute time bars (time_m_5), NY AM session, 1 lot, fee $4.84, corrected scale, five periods 2024-05-13..2026-11-13, in-sample; v84 base = exact size-neutral AS84 + LO + NY + NP (+3,925k, DD 38.2k, score 102.8). Tape series are a pre-screen; exact rows are the gate (tape overstated NPA04 / NFA earlier).

## Candidate families built (entries 09:35-12:00 ET)
- S1 / S2 / S3: reverse side of a v84 NY AM first-hour losing stop-out (exact v84 trades: 889 losing 'Stop' exits 09:30-11:00 ET on 511 days; books MF1/MF6/MF7/MF8/MF11), entered on the next 5-min bar close. S1 = every such stop-out, S2 = first of the day, S3 = second or later.
- FADE / FOLLOW thr = first bar closing 10:00-11:30 where |close - 09:30 open| >= thr (20/40/60/90 pts), side against (FADE) or with (FOLLOW) the move.
- FX_A_B = failed extension: new extreme >= A pts from the 09:30 open (30/60/90) then close >= B pts (15/30) back from it, entry toward the open.
72-bracket grid per family (DS 0), best bracket with >= 4 of 5 periods positive, then 30-shift luck series (decided rule) and correlation with v84.

## Tape results (1 lot): best bracket, plateau, correlation, luck on v84 'cell x k' (tape pre-screen)
| Variant | Bracket | brackets pos >= 4/5 of 72 | tape net | P0..P4 (k$) | corr v84 all / per period | net in the 20 v84 failure windows | best k: score / DD | luck of 30 (tape) | drift pct A / B / C |
|---|---|---|---|---|---|---|---|---|---|
| S1 (every stop-out) | e_t20_s60_T60 | 9 | +15.8k | 6 6 1 1 3 | -0.09 / -0.11 -0.14 -0.07 -0.04 -0.16 | +7.5k | x2: 110.1 / 35.9k | 27 | 95 / 93 / 94 |
| S2 (first stop-out of day) | e_t20_s60_T60 | 9 | +13.1k | 8 4 2 0 0 | -0.07 / -0.15 -0.10 -0.02 -0.07 -0.07 | +4.1k | x1: 107.6 / 36.6k | 30 | 97 / 97 / 94 |
| S3 (2nd or later) | e_t20_s120_T0 | 13 | +9.6k | 4 0 2 7 1 | -0.02 / -0.06 -0.01 -0.11 +0.03 -0.04 | +0.7k | x3: 110.4 / 35.8k | 29 | 90 / 90 / 86 |
| FX_A90_B30 | e_t60_s60_T0 | 36 | +8.8k | 1 1 1 4 0 | +0.02 | +2.4k | x6: 104.2 / 38.2k | 30 | not run |
| FOLLOW60 | e_t60_s120_T0 | 18 | +18.3k | 1 3 2 11 0 | +0.06 | -1.6k | x1: 106.6 / 37.0k | 26 | not run |
| FADE20/40/60/90, FOLLOW20/40/90, other FX | - | 0-21 | -0.5..+41k | mixed | +0.0..+0.2 | <= +4.6k | <= 104.4 | <= 29 | - |
FOLLOW20 (+41k, corr +0.20, window net -33k, score 82) is a drift book, not an offset.

Reading: only the stop-out reversals (S1, S2, S3) are negatively correlated with v84 in all five periods, earn in the failure windows, and add score at DD 35.8-36.6k with luck 27-30 (tape). They are small (+10k to +16k per lot over 2.5 years on tape) and sit on narrow plateaus (9-13 of 72 brackets). Drift percentile 90-97 (S3 below 95).

## Exact rows (queued class -4, 427 rows)
1-lot exact sets TL3_HF_OFS1, OFS2, OFS3, OFX90 (events from the tape trades of the picked bracket; for EX-FIT: these are the exact 1-lot sets) and exact joint rows on v84 NY: TL3_EXG_SO_OFS1_x1/x2, OFS2_x1/x2, OFS3_x2/x3, OFX90_x3 (SN1_NY + new stream MF30, NY stack loss cap x (22 + w)/22, dl_joint stack scaled). Caveat: events use v84's own stop times as given; the exact joint run will change a few of them. Results below after the rows finish.

## EXACT results (rows finished 3 Dec ~15:00Z; exact engine, size-neutral, 37 months, in-sample)
Whole book = AS84 + LO + NY' + NP; NY' = v84 NY set + the new stream (caps lots-scaled). Luck = decided rule on the exact whole-book delta series (27 of 30). Held-out = 10 splits. CSV session_proc/EX_OPEN_FAIL_exact.csv.
| Row | Score | Income | DD | Worst week | Luck | Held-out score / DD |
|---|---|---|---|---|---|---|
| v84 base | 102.8 | +3,925k | 38.2k | -24.1k | - | - |
| OFS1 x1 (reverse every first-hour stop-out) | 110.2 | +3,948k | 35.8k | -23.3k | 30 | 8 / 8 |
| OFS1 x2 | 112.0 | +3,957k | 35.3k | -23.2k | 30 | 8 / 8 |
| OFS2 x1 (first stop-out of day) | 107.8 | +3,944k | 36.6k | -23.6k | 28 | 8 / 8 |
| OFS2 x2 | 111.1 | +3,950k | 35.5k | -23.6k | 30 | 8 / 8 |
| OFS3 x2 / x3 (second or later) | 106.7 / 109.3 | +3,947k / +3,958k | 37.0k / 36.2k | -23.7k | 24 / 23 | 9 / 8 |
| OFX90 x3 (failed extension) | 103.3 | +3,946k | 38.2k | -24.1k | 8 | 10 / 10 |
Exact 1-lot sets (TL3_HF_OFS1/2/3, OFX90; 42 months each; 1-lot net over the 37-month window: OFS1 +14.2k, OFS2 +10.8k, OFS3 +3.8k, OFX90 +7.9k; OFS1 by period P0..P4 +1.6 / -0.0 / +6.5 / +4.3 / +6.2k).
Nested held-out (lots 0 / 1 / 2 picked inside 3 training periods, read on the 2 test periods) and equal-DD walk-forward (exact deltas, lots 0-2, 183-day pick, 14-day step; base same span 90.3 / DD 38.2k): OFS1 7 / 7 of 10, WF 99.4 / DD 35.1k; OFS2 7 / 7 of 10, WF 97.5 / DD 35.5k. Exact delta of the x2 rows by period P4..P0: OFS1 +12.2, +12.0, -1.7, +4.0, +9.7k; OFS2 +14.6, +7.8, -0.5, +2.4, +5.3k; last 26 weeks +12.1k / +6.9k, last 13 weeks +1.8k / +2.1k.

Verdict: OFS1 (x1 to x2) and OFS2 x2 are the first exact offset rows that pass the exact luck rule (30 of 30), cut whole-book DD (38.2k to 35.3-35.5k, i.e. below the 36k target), improve the worst week (-24.1k to -23.2k), keep income at +101% of v84 (+3,948k to +3,957k), and hold out 8 / 8 of 10 (nested 7 / 7). Weak points: the gain is small in dollars (+23k to +32k income, 6-7% score), the effect is thin in the last 13 weeks (+1.8k to +2.1k), P2 is slightly negative (-1.7k to -0.5k), plateau is narrow (9 of 72 brackets), and drift percentile is 95-97 (tape). OFS3 fails luck (23-24), OFX90 fails luck (8). The events are v84's own stop times as given; no re-timing in the joint run was applied beyond the engine's own blocking.

## Build spec (draft; order 15:00Z item 5)
Trigger events (exact, from the v84 NY AM set TL3_EXS_SN1_NY): every LOSING 'Stop' exit between 09:30 and 11:00 ET of the five NY AM books MF1 NY-FIB (FIB_lots4), MF6 NMC01, MF7 NMA04, MF8 NMA06, MF11 NMD03 (889 events on 511 days over 37 months; 258 NY-FIB, 54 NMC01, 253 NMA04, 100 NMA06, 213 NMD03 up to 11:00 ET, tape count). Not triggered by Target, UWTime, tstop or BookLock exits, nor by winners.
Timing: the reversal signal is the first 5-minute bar close after the stop-out time; the entry is the first tape print one second after that bar close (events ts = bar close + 1 s); window 09:35-12:00 ET (bar-close filter 575-720 min).
Side: opposite of the stopped-out position (a stopped long -> short, a stopped short -> long). No trend / regime filter. Dedup: one signal per bar and side; one position at a time (cooldown 5 min after exit).
Bracket (own): target 20 pts, stop 60 pts, time exit 60 min after entry or session end (e_t20_s60_T60). Neighbouring plateau brackets (tape): e_t20_s60_T0 (+18.6k), e_t20_s30_T0 (+16.2k), e_t20_s30_T60 (+15.7k) all 5 of 5 periods positive; exact rows for these and for exit keys G75_30 / TR50_1 / TR75_1 / CUT15_50 are queued (TL3_EXG_SO2_*).
Variants: OFS1 = every stop-out (S1), OFS2 = first stop-out of the day only (S2). Size: 1-2 lots; caps lots-scaled (NY AM stack cap 28,800 x (22 + w) / 22, dl_joint stack Y scaled, stream cap [72,000, 21,600] as built).
Dependency on the trigger books (tape, bracket e_t20_s60_T60, 1 lot, net by period P0..P4, in-sample; CSV session_proc/EX_OPEN_FAIL_by_book.csv): all five books +19.1k (3.1 / 1.6 / 1.1 / 6.5 / 6.8k); NY-FIB alone +5.1k (0.3 / -2.0 / -1.8 / 2.0 / 6.6k, mixed); the four books WITHOUT NY-FIB +9.7k (0.6 / 2.2 / 1.3 / 3.6 / 2.1k, 5 of 5 periods positive); NMA06 alone +14.3k (4.3 / 2.3 / 0.8 / 3.9 / 3.0k, 5 of 5); NMC01 +4.5k; NMA04 -5.0k; NMD03 +5.1k. Reading: the reversal edge does not need NY-FIB; the stop-outs of NMA06 (and NMC01) carry most of it, and NMA04 stop-outs are not worth reversing (net negative). If NY-FIB is replaced or resized the trigger count drops by about 30% (258 of 878 stops) but the book keeps roughly half its tape net (+9.7k) with all five periods positive. If a trigger book is resized, stop exits happen at the same price and time (a stop does not depend on lots); only the entries that the stack caps / dl_joint / gov rules skip change, so the event list should be regenerated from the final NY AM row (events file from that row's trades.parquet, same filter); the reversal lots are independent of the stopped-out lots (fixed 1-2 lots, not proportional).
Open: NMA04 / NMD03 exclusion test (reverse only MF1 / MF6 / MF8 / MF11 stop-outs) as an exact row; first-hour window cut at 10:30 instead of 11:00.

## EXACT follow-ups (rows landed 3 Dec ~14:10Z; 703 rows; same method as above)
Base v84 unless stated: +3,925k / DD 38.2k / ww -24.1k / score 102.8; weights-down base (AS84_F2 + LO + NP + R50_NY_F2D16) +3,773k / 30.9k / -22.8k / 122.2. Luck = decided rule on the exact whole-book delta series (27 of 30); held-out 10 splits (score / DD). CSV session_proc/EX_OPEN_FAIL_exact2.csv; reader code/exit_refit/of2_read.py.
| Row (OFS = reversal after first-hour stop-outs, 2 lots) | Income | DD | Worst week | Score | Luck | Held-out | L26 / L13 |
|---|---|---|---|---|---|---|---|
| OFS1 x2 as built (e_t20_s60_T60) | +3,957k | 35.3k | -23.2k | 112.0 | 30 | 8 / 8 | n/a |
| OFS1 x2, bracket e_t20_s60_T0 | +3,959k | 35.1k | -23.2k | 112.9 | 30 | 8 / 8 | +872k / +392k |
| OFS1 x2, bracket e_t20_s30_T0 / s30_T60 | +3,937k / +3,936k | 39.2k | -25.9k | 100.5 | 6 | 7 / 4 | +873k / +390k |
| OFS1 x2 + key CUT15_50 | +3,953k | 35.3k | -24.4k | 111.9 | 30 | 8 / 8 | +873k / +393k |
| OFS1 x2 + key TR50_1 / TR75_1 | +3,943k / +3,946k | 35.3k | -23.2k | 111.6 / 111.7 | 30 | 8 / 8 | +872k / +392k |
| OFS1 x2 + key G75_30 | +3,906k | 37.0k | -23.9k | 105.5 | 30 | 8 / 8 | +861k / +390k |
| OFS2 x2 as built | +3,950k | 35.5k | -23.6k | 111.1 | 30 | 8 / 8 | n/a |
| OFS2 x2, bracket s60_T0 | +3,952k | 35.5k | -23.6k | 111.2 | 30 | 8 / 8 | +867k / +393k |
| OFS2 x2, bracket s30_T0 / s30_T60 | +3,922k / +3,921k | 39.5k | -25.9k | 99.4 | 7 | 1 / 1 | +863k / +387k |
| OFS2 x2 + keys CUT15_50 / TR50_1 / TR75_1 / G75_30 | +3,947k / +3,937k / +3,942k / +3,903k | 35.5k / 35.5k / 35.5k / 37.6k | -23.6k / -23.6k / -23.6k / -23.9k | 111.1 / 110.8 / 110.9 / 103.7 | 29 / 30 / 30 / 27 | 8 / 8 | +859..868k / ~+392k |
| STACKED on weights-down NY (R50_NY_F2D16): OFS1 x2 | +3,805k | 29.3k | -21.1k | 129.9 | 26 | 8 / 8 | +838k / +422k |
| STACKED on weights-down: OFS2 x2 | +3,798k | 29.7k | -20.8k | 127.9 | 25 | 8 / 8 | +833k / +422k |
Bracket and key reading: the narrow plateau is real. The 60-point-stop neighbour (s60_T0, time exit removed) holds on the exact engine (35.1k, luck 30), the 30-point-stop neighbours FAIL (DD 39.2-39.5k, luck 6-7), although they were positive in all 5 periods on the tape: stop width matters, target 20 holds. The managed-exit keys do not improve on plain: CUT15_50 and TR50_1 / TR75_1 give the same DD (35.3k) with 0.1-0.5% less income; G75_30 gives a worse DD (37.0k). Keep the plain bracket (T60 or T0, whichever the build prefers; T0 = no time exit, simpler).
Stacking: on the weights-down row the reversal book cuts DD from 30.9k to 29.3k (OFS1) / 29.7k (OFS2) and the worst week from -22.8k to -21.1k / -20.8k, income -0.8% / -0.2% vs weights-down (3,805k / 3,798k vs 3,773k means +0.9% / +0.7%, i.e. income UP slightly): the DD saving is 1.6k, smaller than the 2.9k it gave on v84, so it does NOT fully add up. Luck on that base is 26 / 25 (just under 27). Stacked row vs v84: income 97.0% / 96.8%, DD 29.3k (-23%), score 129.9.
Ladder x2 / x3 / x5 of the whole NY AM book including OFS1 x2 (every NY event lots x k half-up, stream caps x k, stack loss cap x k, dl_joint stack x k): x2 +5,603k / DD 60.8k / ww -42.0k; x3 +7,299k / 100.2k / -74.4k; x5 +10,642k / 178.1k / -137.5k; luck 1 and held-out 5 / 0 or 0 / 0 at x2 / x3: the whole-NY ladder is super-linear in DD (income 1.4x / 1.8x / 2.7x vs DD 1.7x / 2.8x / 5.0x of the v84 row) and the reversal book gives no protection at scale. OFS alone cannot be laddered this way; use OFS1 lots 1-2.
