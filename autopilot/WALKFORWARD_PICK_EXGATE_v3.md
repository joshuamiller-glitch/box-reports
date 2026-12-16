# WALKFORWARD_PICK_EXGATE_v3 (adds the near-target rule picks for Asia and London to v2) (EX-GATE; relay order 2219Z item 7: the walk-forward of the pick itself; rule-based over delivered trade lists; no model; first block: NY AM)
Script /mnt/l2/l2vast/_exgate_box1/walkfwd/walkforward.py (serverC; the definitions are in its header and were fixed BEFORE any result was looked at; the lead accepted the 'loser' definition as written). Trade lists: runs_rf of EX-NYPM's engrun (R = gross / (stop x 20 x lots) with nt_tables.py's stops; entries on 2026-11-25 excluded; a trade belongs to its entry time). Files in relay_export: PICKWF_NYAM_<trend|filter>_<periods|summary|fixed_top8>_v1.csv.
RULE: every 14 days (decision dates from 2025-07-03 to 2026-11-19: 37 periods), over the ENTIRE set of gates run so far with all 30 months done: window W = the last 183 days; delta_W = the gate's total R minus the reference's in W; a gate is a LOSER if its total R against the reference is negative in ANY calendar half-year that ended before the window start (main definition; 2024H2 is the first earlier half-year, hence the first decision on 2025-07-03); SENSITIVITY: loser only if negative in the PREVIOUS half-year alone; pick = the non-loser with the largest delta_W (a pick can have a negative delta_W: 'no gate' is a reference row and never a pick); if every gate is a loser the chain holds no gate that period (FALLBACK, counted); the pick's trades with entry in the next 14 days are the chain; compared with no gate on the same periods and the live gate held fixed.
## NY AM, trend gates on 17 books (reference no gate = S1B-COMB_NY_LL5_EXNYPM; live gate = GA1, ST 70 x 1.5 3m; candidates GA1 to GA5)
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods (no gate held) |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 9,991 | +506.78 | 41.74 | -19.72 | 5 | 24 of 37 |
| CHAIN, sensitivity (previous half-year only) | 9,991 | +506.78 | 41.74 | -19.72 | 5 | 24 of 37 |
| NO GATE, same periods | 10,782 | +595.46 | 34.29 | -16.57 | | |
| LIVE gate (GA1) fixed, same periods | 8,255 | +457.70 | 74.36 | -25.38 | | |
Fixed in hindsight (for scale, not a pick): GA5 +501.31 / 45.05, GA2 +492.48 / 51.79, GA3 +480.57 / 47.41, GA4 +472.50 / 37.07, GA1 +457.70 / 74.36.
## NY AM, no-chase gates on the filter book set (no konma06, konmd03; reference no gate = C0; candidates C1 Hull 12 5m, F1 to F8, X1, X2; no ST 70 run exists on this book set so no live row)
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 9,522 | +400.09 | 35.98 | -16.47 | 3 | 24 of 37 |
| CHAIN, sensitivity (previous half-year only) | 9,163 | +396.96 | 35.98 | -16.47 | 4 | 14 of 37 |
| NO GATE (C0), same periods | 10,310 | +451.78 | 35.98 | -16.47 | | |
Fixed in hindsight (scale only): F1 +444.21 / 30.58, F2 +404.23 / 24.41, F8 +397.20 / 32.80, F6 +394.67 / 31.45, F7 +381.96 / 35.50.
READING (what is measured, not a recommendation): with this rule the chain is BELOW no gate on total R in both NY AM families (-88.7 R and -51.7 R over the 37 periods) and no better on drawdown; in 24 of 37 periods no gate passed the 'no loser in an earlier half-year' test (a gate that lost against no gate in any earlier half-year is excluded), so the chain held no gate then and followed the picks in the other 13 periods. The reference column has NO action in the periods the rule falls back. Every hindsight-fixed gate also earns less R than no gate in the trend family and in the no-chase family; some lower the drawdown (F2 24.4 and F1 30.6 against 36.0 for no gate in the no-chase family) at lower R. Not covered yet: NY PM (every gate run there has fewer than 30 months: not eligible), Asia and London (I need EX-LON's run catalogue), and the near-target rules (the NY AM G / L / W / K runs are at 7 of 30 months; the pick runs on them when they complete).

## Asia and London (EX-LON's runs; serverC _work_exlon/engrun/runs_rf; 29 months 2024-07..2026-12 without 2025-11; R = gross / (lots x 20 x stop) with EX-LON's stops; HALTED copies, see the caveat)
Reference rows: Asia no gate = S1B-COMB_ASIA_LLHIST_EXLON, live gate = ..._GAMAIN_ST70_3m_RR_EXLON; London lab copy no gate = S1B-COMB_LONDON_LLHIST_EXLON, live = ..._GLMAIN_ST70_3m_EXLON; London KO copy no gate = S1B-COMB_LONKO2_EXLON, live = S1B-COMB_LONDONKO_GLMAIN_ST70_3m_EXLON. Candidates = every gate run with all 29 months done (Asia 11: GAFLOW1, GAMAIN MACD 30m / ST10x2 30m / ST70 15m / ST70 3m / ZLEMA8 30m, GASLOW MACD 30m, GR2 ATRX30m / RSI7 30m / STOCH60m after ST70, GR2 ST70 plus L10 flow; London 4 per copy: Hull 16 5m, Squeeze 3m, ST70 3m, ZLEMA8 5m). Same rule and definitions as above.
| session | row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|---|
| ASIA | CHAIN main definition | 4,017 | +238.97 | 37.15 | -17.50 | 1 | 24 of 37 |
| ASIA | CHAIN sensitivity (previous half-year only) | 3,644 | +217.88 | 29.13 | -11.75 | 2 | 14 of 37 |
| ASIA | NO GATE same periods | 4,352 | +227.72 | 37.15 | -17.50 | | |
| ASIA | LIVE gate (ST70 3m) fixed | 3,194 | +189.13 | 29.13 | -11.75 | | |
| LONDON lab copy | CHAIN main definition | 1,826 | +43.19 | 9.44 | -3.47 | 0 | 37 of 37 |
| LONDON lab copy | CHAIN sensitivity | 1,488 | +32.04 | 9.44 | -3.59 | 3 | 23 of 37 |
| LONDON lab copy | NO GATE | 1,826 | +43.19 | 9.44 | -3.47 | | |
| LONDON lab copy | LIVE gate (ST70 3m) fixed | 1,142 | +15.01 | 6.41 | -4.04 | | |
| LONDON KO copy | CHAIN main and sensitivity | 2,190 | +217.89 | 15.67 | -7.56 | 0 | 37 of 37 |
| LONDON KO copy | NO GATE | 2,190 | +217.89 | 15.67 | -7.56 | | |
| LONDON KO copy | LIVE gate (ST70 3m) fixed | 1,027 | +14.89 | 12.96 | -4.21 | | |
Hindsight-fixed for scale: Asia: ST70 3m +189.13 / 29.13, ST70 15m +172.93 / 20.45, GASLOW MACD 30m +167.84 / 24.18, RSI7 30m after ST70 +167.50 / 25.80; London lab: Squeeze +33.55 / 9.36, Hull 16 +33.37 / 7.45, ZLEMA8 +16.30, ST70 +15.01; London KO: ZLEMA8 +37.57 / 11.48, Squeeze +21.81, ST70 +14.89, Hull 16 -1.01 (the KO copy no-gate total is +217.89: every gate run there earns far less R than no gate).
READING: in Asia the main-definition chain earns +11.25 R more than no gate with the same drawdown and worst week (it held no gate in 24 of 37 periods and the 15-minute Supertrend gate in 13); the sensitivity chain earns -9.84 R against no gate with a lower drawdown (29.13 against 37.15). In both London copies every gate was a loser against no gate in an earlier half-year throughout, so the main-definition chain is the no-gate row. NY AM: the chain earns less R than no gate (see above).
CAVEAT (EX-LON): the Asia and London results use the HALTED copies (a 3-consecutive-stops halt on KO-FIB, KO-FADE, KO-V3B16 in Asia and kolnb09 in the London lab copy; not in the bare KO copy); the no-halt (NH) reruns have 1 to 2 months done: the pick will be rerun on the NH sets when they have all months; halted and NH sets are never mixed inside one pick. Near-target rules: pick not run yet (EX-LON's near-target sets are complete in Asia: XG1 to XG5 and others; the pick runs on them next).
Files (relay_export): PICKWF_<ASIA|LONDONLAB|LONDONKO>_<periods|summary|fixed_top8>_v1.csv.

## Near-target rules: the same rule over the staged-lock and give-back sets (Asia and London lab copy, halted copies; 15 rule sets each: XG1..XG9 give-back, XK1 take, XL1..XL3 staged lock, XW1/XW2 winner lock; no gate row = the reference run, never a pick; every set has all 29 months)
| session | row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|---|
| ASIA | CHAIN main definition | 4,405 | +240.08 | 37.15 | -17.50 | 7 | 10 of 37 |
| ASIA | CHAIN sensitivity (previous half-year only) | 4,403 | +238.13 | 37.15 | -17.50 | 8 | 10 of 37 |
| ASIA | NO RULE (reference) same periods | 4,352 | +227.72 | 37.15 | -17.50 | | |
| LONDON lab | CHAIN main definition | 1,826 | +42.29 | 9.21 | -3.49 | 4 | 0 of 37 |
| LONDON lab | CHAIN sensitivity | 1,827 | +41.81 | 9.21 | -3.60 | 7 | 0 of 37 |
| LONDON lab | NO RULE (reference) same periods | 1,826 | +43.19 | 9.44 | -3.47 | | |
Hindsight-fixed for scale: Asia XL2 +248.02 / 36.93, XL3 +244.10 / 33.68, XG1 +238.10 / 34.70; London XG8 +43.45 / 9.12, XG7 +43.38 / 9.00, XK1 +43.00.
READING: in Asia the chain earns +12.4 R (main) and +10.4 R (sensitivity) more than no rule over the 37 periods at the same worst drawdown and worst week (each fixed-in-hindsight staged lock XL2 / XL3 earns more still, +20.3 and +16.4 R); in London the chain earns -0.9 R (main) against no rule with a marginally lower drawdown (9.21 against 9.44): the rule sets there are neutral. NY AM near-target sets (G, L, W, K) have 7 of 30 months so far: not run. Files (relay_export): PICKWF_NEARTARGET_<ASIA|LONDON>_<periods|summary|fixed_top8>_v1.csv.
