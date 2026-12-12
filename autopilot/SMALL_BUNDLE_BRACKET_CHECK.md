# SMALL BUNDLE BRACKET CHECK (W-OPS, 12 Dec 2026; research only): the constants the bundle_v005b_small inputs were TRAINED on against the relay's 25-book table
WHAT DRIFTS: the inputs that read a book constant are T_over_R (target / stop), R (f_entry only), opT / pkT / gbT (divided by T), opR / pkR / wR (divided by R), age (Asia / London: seconds / (pace M x 60)); NY: opT, pkT, gbT, opR, pkR, T_over_R. If the live strategy feeds a different stop, target or pace than the rows had, the same price path gives different inputs and the score drifts. TRAINING CONSTANTS: Asia / London = EX-LON's engine (DEC5 table); NY = EX-FIT / EX-NYPM path-book metadata (EXNYPM_nyfeatures.md). For the books with 'none (x ref)' in the relay's table the training rows used the REFERENCE distance x as the target T (the bare exit of the research was the stop or the target at x).
| relay table book | session | table stop / target | TRAINED on stop R / target T (pace M; word; sess) | status | what to feed |
|---|---|---|---|---|---|
| AS-RSI | Asia | 60 / 60 | 60 / 60 (M 48; FADE 0; sess 1) | OK | table values |
| AS-PNF | Asia | 45 / none (45 ref) | 45 / 45 (M 41; TREND 1; sess 1) | OK if T = 45 is fed as the reference; the live exit is a trailing exit (EX-LON inferred): the input T is still 45 | T = 45 |
| AS-FADE | Asia | 45 / 45 | 45 / 45 (M 43; MIXED 2; sess 1) | OK | table values |
| KO-RVWB | Asia | 60 / 60 (pace 41) | 60 / 60 (M 35; FADE 0) | PACE DRIFT: table 41 vs trained 35 (age x 0.85) | feed M = 35, or retrain with 41 |
| KO-FIB | Asia | 30 / 120 (pace 30) | 30 / 120 (M 35; TREND 1) | PACE DRIFT: table 30 vs trained 35 (age x 1.17) | feed M = 35 |
| KO-FADE | Asia | 60 / 120 | 60 / 120 (M 60; FADE 0) | OK | table values |
| KO-V3B16 | Asia | 60 / 60 (pace 60) | 60 / 60 (M 64; FADE 0) | small pace drift (60 vs 64: age x 1.07) | feed M = 64 |
| LO-CRUDE | London | 90 / 30 | 90 / 30 (M 31; FADE 0; sess 0) | OK | table values |
| LO-BOND | London | 120 / none (60 ref) | 120 / 60 (M 78; FADE 0) | OK: T = 60 is the reference; EX-LON saw live +60 Target and -120 stop: the live book HAS a 60 target, consistent with the training | T = 60 |
| kolnb09 | London | 60 / 40 | 60 / 40 (M 36; FADE 0) | OK | table values |
| LO-IMB | London | 45 / none (45 ref) | NOT TRAINED (no tape rows) | NO TRAINING ROWS: do not act on its scores (live +45 Target seen by EX-LON; the constants would be 45 / 45, M 20, word and the other inputs unknown) | do not score, or ask for rows |
| NY-OFI | NY AM | 60 / none (60 ref) | 60 / 60 | OK (ref) | T = 60 |
| NY-FIB | NY AM | 120 / 120 | 120 / 120 | OK | table values |
| NY-BOLL | NY AM | 120 / 60 | 120 / 60 | OK | table values |
| NY-NODE | NY AM | 90 / none (30 ref) | 90 / 30 | OK (ref) | T = 30 |
| NY-EMA | NY AM | 80 / 40 | 80 / 40 | OK | table values |
| konmc01 (NMC01) | NY AM | 120 / 60 | 120 / 60 | OK | table values |
| konma04 (NMA04) | NY AM | 60 / 40 | 60 / 40 | OK | table values |
| KO-NK2 (NK2) | NY AM | 120 / 40 | 120 / 40 | OK | table values |
| NY-RSI | NY AM | 60 / 60 | NOT TRAINED (no path book) | NO TRAINING ROWS | do not score |
| NP-DOW | NY PM | 80 / none (40 ref) | 40 / 40 | STOP DRIFT: table stop 80 vs trained 40: opR, pkR x 0.5 and T_over_R 1.0 (trained) against 0.5 (table); the trade's real risk is 80 points | feed R = 40, T = 40 only if the book's stop is 40; if the live stop is 80, RETRAIN the NP-DOW rows (or leave NP-DOW unscored) |
| NP-DELTA | NY PM | 60 / 60 | 60 / 60 | OK | table values |
| NP-BOND | NY PM | 120 / none (120 ref) | 60 / 60 | STOP AND TARGET DRIFT: table 120 / 120 ref vs trained 60 / 60: opT, pkT, gbT, opR, pkR x 0.5 on the same path | feed 60 / 60 or retrain; ask the relay which bracket the live book runs (EX-NYPM's open question 1) |
| KO-NPA04 (NPA04) | NY PM | 25 / 25 | 25 / 25 | OK | table values |
| NP-WICK | NY PM | 26.5 / 63 (per trade) | NOT TRAINED | NO TRAINING ROWS (per-trade bracket) | do not score |
THE CLOCK AND SESSION CODING: Asia / London sets: sess 1 = Asia, 0 = London; word 0 FADE / 1 TREND / 2 MIXED (MX16, ASPNF TREND; ASFADE MIXED; the rest FADE). NY sets: sess 1 = NY PM, 0 = NY AM; word 1 = TREND (NY-NODE, NY-FIB, NMC01, NY-BOLL, NK2), 0 = FADE (NY-EMA, NMA04, NY-OFI, NP-DELTA, NP-DOW, NP-BOND, NPA04); the two coding differ: a book is fed to ONE set only (an Asia / London book to the Asia / London set, an NY book to the NY set; the NY books of the relay's table that are 'NY AM' / 'NY PM' use the NY set).
ASKED OF THE RELAY (MORNING.md): (1) for the books with 'none (x ref)' (NY-OFI, NP-DOW, NP-BOND, AS-PNF, NY-NODE, LO-IMB, LO-BOND) which T the strategy will feed: the bundle wants T = the reference distance in the table; (2) NP-DOW: is the live stop 80 or 40? NP-BOND: 120 or 60? (3) the pace M the strategy uses for age: the trained values are KO-RVWB 35, KO-FIB 35, KO-V3B16 64 (the others equal the table). W-OPS RETRAINS ONLY IF THE CONSTANTS DIFFER MATERIALLY: NP-DOW and NP-BOND rows (stop 2 x), the three pace drifts (-15% to +17%) are small for the trees (the age input is one of 14) but should be fed as trained.
