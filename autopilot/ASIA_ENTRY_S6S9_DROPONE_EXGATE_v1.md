# ASIA_ENTRY_S6S9_DROPONE_EXGATE_v1 (EX-GATE; does the S6-S9 defect matter for the Asia entry model? research only)
BOTTOM LINE: NO. S6-S9 add nothing measurable: removing them changes nothing, the corrected retrain does not beat v1r, and the shipped v1r scores nearly the same however S6-S8 are fed. bundle_entry_AS_v1r stands; NO bundle_entry_AS_v2. The relay can code 'as trained' tonight (recipe v2c), or feed true signed flow, 0.0 or NaN: all move the odds very little (correlation with the stored scoring 0.987 to 0.999).
THE DEFECT (measured): training code counted sellers as side flag 83; the tape codes sellers 65. So S6, S7, S8 = side (any buyer print in the window) or 0.0, in 99.2-100% of training entries (true signed flow: |S8| = 1 in 0.0% of entries). And after 2026-10-11 (232 Asia entries) the table build missed the tape __ext_* files, so stored S6-S9 = 0.0 on 100% of them.
## 1. Drop-one: v1r recipe (LightGBM 250x8 + logistic, mean, isotonic on out-of-fold, dial rule = loosest 0.1-grid line with shrunk right >= 0.70 and >= 5 flags per 100, else 5-per-100 line; dial 2 = the 5-per-100 line), 5,691 Asia entries, both fold types
AUC (all / last six months) of the mean of the two members:
| inputs | entry-month folds | temporal (train < 2026-03-30, test 2,094) |
|---|---|---|
| WITH S6-S9 as trained (v1r) | 0.8121 / 0.7579 | 0.7585 / 0.7549 |
| WITHOUT S6-S9 | 0.8121 / 0.7590 | 0.7568 / 0.7523 |
| CORRECTED S6-S9 (65 = seller, ext tape, true flow) | 0.8130 / 0.7600 | 0.7584 / 0.7544 |
Differences are 0.001-0.003 in AUC, inside the noise of a re-fit. Like-with-like vs the 3-minute rule, ALL books, last six months (1,446 entries; rule flags 184 = 12.7 per 100, right 0.304, catches 0.118, flags 0.136 of target trades): model at the rule's count: WITH right 0.750 / caught 0.291 / targets 0.109 (entry-month), WITHOUT 0.750 / 0.291 / 0.113, CORRECTED 0.750 / 0.291 / 0.109. Dial cells (entry-month, last six months; flags per 100 / right / KO-FIB share of the flagged): dial 1 WITH 9.3 / 0.785 / 0.95, WITHOUT 8.7 / 0.802 / 0.96, CORRECTED 9.6 / 0.791 / 0.95; dial 2 WITH 7.5 / 0.778 / 0.97, WITHOUT 8.2 / 0.797 / 0.98, CORRECTED 8.6 / 0.798 / 0.97. Temporal, last six months: dial 1 WITH 14.7 / 0.717, WITHOUT 14.0 / 0.724, CORRECTED 15.1 / 0.706 (dial lines are lower in the temporal fit); dial 2 WITH 7.5 / 0.798, WITHOUT 8.9 / 0.773, CORRECTED 7.5 / 0.787. Pooled and all cells: autopilot/ASIA_ENTRY_S6S9_DROPONE_EXGATE_v1_cells.csv (variant | fold type, scope, period, row, flags, per100, a_right, b_caught, c_target, ko_fib). The dial lines are re-derived per variant, so a difference of about 1 flag per 100 or 0.02 in right share between rows is a line-placement effect, not an input effect.
Non-fade books (61 entries last six months, 358 pooled): the model reaches neither dial (0 flags) in any variant and fold; at the rule's count it is at or above the rule in (a) and (b) with WITH / CORRECTED and ties with WITHOUT in the temporal fold; the sample is 14-48 flagged entries: no conclusion, same as before.
## 2. The shipped v1r members scored with S6-S8 fed differently (no retraining; all 5,691 entries; S9 as stored unless stated; dial 1 line 0.600 / dial 2 line 0.686 of the pack)
| fed | mean odds all / 6m / after 10-11 | flags per 100 d1 (6m) | right d1 (6m) | flags d2 (6m) | corr with stored |
|---|---|---|---|---|---|
| stored table values | 0.233 / 0.289 / 0.325 | 10.0 | 0.834 | 8.3 | 1.000 |
| S6-S8 = side | 0.233 / 0.289 / 0.326 | 10.1 | 0.836 | 8.5 | 0.999 |
| S6-S8 = side, S9 true | 0.233 / 0.289 / 0.325 | 10.1 | 0.836 | 8.4 | 0.999 |
| S6-S8 = 0.0 | 0.235 / 0.292 / 0.325 | 10.7 | 0.839 | 8.2 | 0.987 |
| S6-S8 = NaN | 0.235 / 0.292 / 0.325 | 10.7 | 0.839 | 8.2 | 0.987 |
| S6-S9 all NaN | 0.238 / 0.296 / 0.328 | 10.9 | 0.829 | 8.4 | 0.987 |
| TRUE signed flow S6-S8 + true S9 | 0.234 / 0.291 / 0.323 | 10.6 | 0.837 | 8.4 | 0.987 |
The odds distribution barely moves (mean 0.233-0.238; 95th percentile 0.77 in the last six months in every row). The late-October entries (232) flag 12.9-13.4 per 100 at dial 1 whichever way S6-S8 are fed. Right shares here are in-sample (the shipped members were fitted on these entries); only the change between rows is the information.
## 3. Corrected-builder retrain
Retrained with S6-S9 recomputed from the full tape (65 = seller, __ext_ files included, all 5,691 entries): it does not beat v1r on unseen entries (table in section 1: AUC +0.001 entry-month, 0.000 temporal; like-with-like cells within a line-placement difference). So NO bundle_entry_AS_v2 is posted. Not measured: whether other tape-derived inputs (tape30/60/300_signed, sweeps) use the right seller code: the parity cases reproduced them from the per-second table, so they follow the box's per-second arrays, not the 83 flag; I did not audit those arrays' seller definition against the tape here.
## What to tell the relay
Code S6-S8 as in recipe v2c ('as trained': side if any 66 print in the window else 0.0) or feed NaN; do NOT worry if true signed flow is used instead (measured above); S9 true from the tape; every choice leaves flags per 100 within 10.0-10.9 in the last six months.
