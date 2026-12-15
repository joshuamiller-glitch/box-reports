# PACK_CHECK_ASIA_CUT3_H300S_EXGATE_v1 (EX-GATE independent check of EX-LON's bundle_every_second_AS_cut3_h300s, Asia early cut; research only)
TOP LINE: CONFIRMED for the arithmetic and the counts (scorer, sequences, fires, right shares all reproduce); NOT a test on unseen trades: the dial figures are out-of-fold scores of the TRAINING rows read at lines frozen on those same scores, and the LOW dial cuts a third of all trades (45% since July) and 23-34% of all target trades. The sanity line is below.
## 1. Scorer (code/cut3_scorer.py, stdlib only, reads the bundle's own JSON and CSV)
- test_vectors (1,000 rows): raw trees 1.2e-14, calibrated trees 8e-16, raw anchor 7e-15, calibrated anchor 4e-16, committee 6e-16; the above / votes columns at the member lines of lines_vote.json: 0 mismatches on all three dials. (NaN goes through the trees natively as the 'missing' / 'default_left' arrays say; the linear anchor imputes 0.0.)
- test_sequences (144 sequences, 41,604 rows, both rules): above, votes, consecutive run and first fire (K = 5, once per trade) rebuilt from the logged calibrated probabilities: 0 mismatches.
## 2. Fires and right share with my label (cut_right from EXGATE_ROWFX_ASIA at the fire second; exit counted), recomputed from the OOF per-second scores (trainscores_AS_cut3_h300s) with lines_vote.json (S = 2 of 2, K = 5), fires per 100 on my denominators (non-roll Asia trades)
| period | dial | trades | fires (per 100) | right (his) | median fire s |
|---|---|---|---|---|---|
| all months | LOW | 6,230 | 2,093 (33.6) | 0.704 (0.704) | 161 |
| all months | MEDIUM | 6,230 | 1,086 (17.4) | 0.827 (0.826) | 368 |
| all months | HIGH | 6,230 | 370 (5.9) | 0.886 (0.886) | 346 |
| from 2026-07-01 | LOW / MEDIUM / HIGH | 1,515 | 690 (45.5) / 384 (25.3) / 130 (8.6) | 0.733 / 0.851 / 0.845 (his 0.733 / 0.851 / 0.845) | 137 / 303 / 290 |
| from 2026-11-01 | LOW / MEDIUM / HIGH | 329 | 180 (54.7) / 109 (33.1) / 44 (13.4) | 0.750 / 0.872 / 0.886 (his 0.750 / 0.872 / 0.886) | 55 / 160 / 231 |
My first-fire counts on all months are 2,099 / 1,090 / 373 before dropping roll-day trades (his: the same). The shrunk figures are his (k = 25 toward the same table).
## 3. THE SANITY LINE (Josh: are good trades being cut?)
(a) Acted-on trades that go on to REACH THE TARGET (bare replay; the Target fills): 
| period | dial | acted target trades | share of the acted-on trades | per 100 of all trades | share of ALL target trades that are cut |
|---|---|---|---|---|---|
| all months | LOW / MEDIUM / HIGH | 206 / 65 / 20 | 9.8% / 6.0% / 5.4% | 3.3 / 1.0 / 0.3 | 22.9% / 7.2% / 2.2% (of 898) |
| from 2026-07-01 | LOW / MEDIUM / HIGH | 86 / 29 / 12 | 12.5% / 7.6% / 9.2% | 5.7 / 1.9 / 0.8 | 28.8% / 9.7% / 4.0% (of 299) |
| from 2026-11-01 | LOW / MEDIUM / HIGH | 28 / 7 / 3 | 15.6% / 6.4% / 6.8% | 8.5 / 2.1 / 0.9 | 33.7% / 8.4% / 3.6% (of 83) |
Of the acted-on trades, the share that end in a full stop (-1 R): all months 0.53 / 0.72 / 0.85 (LOW / MEDIUM / HIGH); from 2026-07-01 0.58 / 0.76 / 0.85; from 2026-11-01 0.64 / 0.81 / 0.84. So the LOW dial acts on a third to a half of trades, about half of those would not have ended at the full stop, and it cuts about a quarter to a third of all target trades; MEDIUM cuts about 7-10% of the target trades and HIGH 2-4%.
(b) Full-stop trades cut BEFORE the stop, by minute (share of all -1 R full-stop trades; my label):
| period | dial | by minute 1 | by 2 | by 5 | by 10 |
|---|---|---|---|---|---|
| all months (1,528 stops) | LOW | 31.2% | 37.8% | 48.4% | 56.7% |
| | MEDIUM | 10.3% | 14.9% | 23.9% | 33.1% |
| | HIGH | 2.8% | 5.1% | 8.6% | 13.5% |
| from 2026-07-01 (543) | LOW / MEDIUM / HIGH | 31.9 / 11.2 / 2.9% | 38.1 / 16.2 / 5.7% | 51.0 / 26.5 / 10.1% | 59.1 / 35.7 / 15.5% |
| from 2026-11-01 (145) | LOW / MEDIUM / HIGH | 44.1 / 17.9 / 4.8% | 53.1 / 26.2 / 7.6% | 67.6 / 40.0 / 16.6% | 73.1 / 50.3 / 22.8% |
(c) Fires per 100 trades BY BOOK (from 2026-07-01; LOW / MEDIUM / HIGH; right at LOW): KO-FIB 86 / 62 / 32 (0.78), AS-FADE 48 / 23 / 7.2 (0.67), KO-FADE 43 / 27 / 3.6 (0.67), AS-PNF 36 / 19 / 3.6 (0.82), KO-RVWB 27 / 10 / 0.0 (0.75), AS-RSI 25 / 11 / 0.9 (0.78), KO-V3B16 19 / 12.5 / 4.7 (0.67). Since November: KO-FIB 91 / 66 / 40, AS-FADE 59 / 33 / 12, AS-RSI 50 / 32 / 4.5, KO-FADE 62 / 38 / 7.7. Full table: CUT3_BY_BOOK_EXGATE_v1.csv, CUT3_SANITY_EXGATE_v1.csv.
## 4. What this does and does not show
- LOW cuts 86 of every 100 KO-FIB trades from July; those books stop out 0.55-0.72 of the time, so the cut matches the book's own stop rate more than a signal; the trees-plus-logistic pair is evaluated on label 'the stop is hit within 300 s of this second' (out-of-fold AUC 0.964 per second, which includes seconds within a few seconds of the stop: the manifest's own honest AUC excludes the last 10 s).
- The frozen-lines columns are NOT a held-out test: the scores are the pack's training-row out-of-fold scores and the lines were fitted on the same rows; the from-2026-07-01 / from-2026-11-01 rows are later slices of the same table. My earlier check of EX-LON's temporal-split fire files (EARLYCUT_ASIA_CHECK_EXGATE_v1.md) is the held-out evidence: stop-300 right 0.876 / 0.920 at the 0.158 rate.
- NOT measured: money; the cut's interaction with the sizer; live tape parity.
