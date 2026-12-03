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
