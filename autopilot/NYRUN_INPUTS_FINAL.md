# NYRUN_INPUTS_FINAL (v2, option (a); the model does not act on NY-NODE / NY-OFI (WL05 owns them); EX-NYPM, 12 Dec 2026; research only): the 30 inputs of TEAM_NYPM_V1 + PRINTS, in the ORDER of the manifest "features", for bundle_wb_nyrun_v002 (targets NYAM_run_stop_entry and NYPM_run_stop_entry: the same 30 inputs in the same order)
RULES FOR ALL INPUTS: (1) D = the fill print's timestamp + t seconds, t = 5, 10, 15, ... (every 5 s from the fill print time; the bundle acts only when N10_half_done = 1); fill price = the fill print's price; price_now = the last print at or before D; best / worst = the extreme open profit over every print from the fill print through that last print (SMALL_FEATURE_BOOK_v4 rule). (2) Windows (D - w, D] contain the prints with timestamp greater than D - w and at most D. (3) Prints = the canonical NQ front-month trade prints; flow inputs need the aggressor side (+1 buy, -1 sell, 0 excluded). (4) MISSING INPUT: send 0 (the training fill) to EVERY member; never NaN (the ridge member has no NaN rule). (5) Parity: EX-NYPM's per-case values from the print tape match the batch builder to 1e-9 on 70 NY decisions (MODEL_TEAM_PARITY_EXNYPM.csv) and the same file lists N1-N12 and F1-F6.

| index | name | exact one-line definition | missing: send |
|---|---|---|---|
| 0 | opT | Open profit now divided by T: s x (price_now - fill_price) / T, where price_now = the last print at or before D, fill_price = the fill print price of the strategy's own fill, s = +1 long / -1 short, points per lot, T = the book's reference target in points (table below) | 0 |
| 1 | pkT | Best open profit since the fill (maximum over every print from the fill print through the last print at or before D of s x (price - fill_price), floored at 0) divided by T | 0 |
| 2 | gbT | (best open profit - open profit now) / T, both as in opT / pkT; >= 0 | 0 |
| 3 | opR | Open profit now / R (R = the book's stop in points) | 0 |
| 4 | pkR | Best open profit (as in pkT) / R | 0 |
| 5 | wR | Worst open profit since the fill as a positive number: max(0, -min over prints of s x (price - fill_price)), divided by R | 0 |
| 6 | age_s | Seconds since the fill print: (D - fill print timestamp) in seconds; D = fill print timestamp + t, t = 5, 10, 15 ... | 0 |
| 7 | T_over_R | The book's T / R (book constant, table below) | 0 |
| 8 | side | +1 long, -1 short | 0 |
| 9 | bookc | Integer code of the book (target-specific table below) | 0 |
| 10 | et_min | ET minute of the day at D as TRAINED: the ET whole minute of the fill second (09:30 = 570, 12:00 = 720) + t / 60 (t = seconds since the fill print; so a fill at 14:31:50 ET-clock-minute 31 gives the minute of 14:31 + t / 60); the live sidecar must compute it the same way (ET minute of the fill second + age / 60), not from the clock seconds at D | 0 |
| 11 | tobell | Minutes from D to 16:00 ET: 960 - et_min | 0 |
| 12 | N1_pbR | Pullback from the best in stops: (best open profit - open profit now) / R, best floored at 0 (= gbT x T / R) | 0 |
| 13 | N2_sec_best | Seconds from D back to the FIRST print that attained the running best open profit (if the best is 0, the first print = the fill print, so the value is D - fill timestamp); unit seconds | 0 |
| 14 | N3_dstopR | (price_now - working stop price) x s / R: the distance from the price to the stop order actually working at D (engine state: initial stop, the 0.33 T lock, the 0.667 T / WL05 move, the later locks as they have fired by D); in stops; the training value is the label column dist_to_stop_over_stop | 0 (never missing: the sidecar reads the working order) |
| 15 | N4_chg30R | s x (price_now - the last print at or before D - 30 s) / R; if D - 30 s is before the fill print, the fill price is used | 0 |
| 16 | N5_chg60R | The same with D - 60 s | 0 |
| 17 | N10_half_done | 1 if the trade manager's half (the PARTIAL sale at 0.5 T) has been executed at or before D, else 0; a 1-lot trade has no half: stays 0 | 0 |
| 18 | N11_lots_share | Lots open at D / lots at the fill: 1 before the half; after the half (lots - floor(lots / 2)) / lots; 1 for a 1-lot trade | 1 (never missing) |
| 19 | F1_es5 | s x (close of the last CLOSED 1-minute ES bar / close 5 bars earlier - 1) x 100 (percent); the last closed bar = the bar whose START is at or before D - 60 s; a contract roll between the two bars gives 0 | 0 (a missing bar or missing 5-bars-earlier bar) |
| 20 | F2_es2 | The same, ES, 2 bars | 0 |
| 21 | F3_rty5 | The same, RTY, 5 bars | 0 |
| 22 | F4_ym5 | The same, YM, 5 bars | 0 |
| 23 | F5_j65 | The same, 6J, 5 bars | 0 |
| 24 | F6_esnq5 | s x (ES 5-bar change - NQ 5-bar change) in percent, each as in F1 (NQ front month, 1-minute bars) | 0 |
| 25 | N6_d30 | s x (buy contracts - sell contracts) / (buy + sell contracts) over the NQ prints in (D - 30 s, D] (aggressor side: tape side +1 = buy aggressor); 0 when the window is empty | 0 |
| 26 | N7_d60 | The same over (D - 60 s, D] | 0 |
| 27 | N8_pace30 | (number of prints in (D - 30 s, D] / 30) / (number in (D - 300 s, D] / 300); 0 if the denominator is 0; clipped at 10 | 0 |
| 28 | N9_big30 | Contracts in prints of 10 contracts or more in (D - 30 s, D] / total contracts in (D - 30 s, D]; 0 if none | 0 |
| 29 | N12_rng60R | (highest minus lowest print price in (D - 60 s, D]) / R; 0 if no print | 0 |

## WHICH OF N1-N12 / F1-F6 ARE IN: ALL of N1, N2, N3, N4, N5, N6, N7, N8, N9, N10, N11, N12 and ALL of F1, F2, F3, F4, F5, F6 (24 of the 24; W-OPS's numbering, MODEL_TEAM_INPUTS_AND_PARITY_WOPS.md; the trade-path inputs opT, pkT, gbT, opR, pkR, wR, age_s, T_over_R, side, bookc, et_min, tobell are the 12 base inputs; N3 is engine state, not computable from the tape).

## THE 12 SMALL NY INPUTS (SMALL_FEATURE_BOOK_v4, NY set, in their v4 order) AND WHERE THEY ARE: opT (index 0), pkT (1), gbT (2), opR (3), pkR (4), age (index 6, age_s in SECONDS), T_over_R (7), word (NOT in this bundle: replaced by bookc, which carries the book), sess (NOT needed: one bundle per session), side (8), hr = ET minute (index 10, et_min), tobell (11); plus wR (5) from the Asia / London set. The NY small set's f-type conventions (opT etc.) are computed on the fill-print rule here, not on the engine fill.

## BOOK CONSTANTS (R = stop, T = reference target in points; bookc code per target)
NYAM_run_stop_entry: KO-NK2 (code 0; R 120, T 40), NY-BOLL (1; R 120, T 60), NY-EMA (2; R 80, T 40), NY-FIB (3; R 120, T 120), NY-NODE (4; R 90, T 30), NY-OFI (5; R 60, T 60), konma04 (6; R 60, T 40), konmc01 (7; R 120, T 60).
NYPM_run_stop_entry: KO-NPA04 (0; R 25, T 25), NP-BOND (1; R 120, T 120), NP-DELTA (2; R 60, T 60), NP-DOW (3; R 80, T 40).
Session clock: NY AM 09:30-12:00 ET entries, NY PM 12:00-16:00 ET entries; tobell = minutes to 16:00 ET for both targets.
