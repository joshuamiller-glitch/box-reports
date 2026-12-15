# EARLYCUT_ASIA_CHECK_EXGATE_v1 (EX-GATE independent check of EX-LON's Asia early-cut result, 1740Z; research only)
TOP LINE: CONFIRMED on the numbers and on the leak question, with three caveats (below). Right shares reproduce EXACTLY (agreement 1.000 on every fire); the stop-300 member beats the live cut3 set in both splits on my recomputation; no test trade is in training; every input is a known-at-the-second pack input. Not a pack yet: the lines were matched on the test scores (caveat 1).
Files used: EX-LON's fire-time files /mnt/l2/l2vast/_work_exlon/EARLYCUT_AS_cut3_{s1,s2}_{live_oof,A_fixed,H_stop300_fixed,H_stop300_halflife90d,state_only}.parquet (first fire per trade, K = 5, matched first-fire rate 0.158), his script early_cut.py. My helper: EXGATE_ROWFX_ASIA_v1 cut_right / cut_right_cost at his fire rows (as-of match within 30 s, exactly his rule), my V2b labels and V2 exit seconds for the full-stop trades. Tables: EC_CHECK_SPLITS_EXGATE_v1.csv, EC_CHECK_BOOKS_EXGATE_v1.csv.
## (1) cut_right with the exit counted (my helper), fires per 100 test trades, shrunk (k = 25, toward the fixed fit's right share, his convention)
| split (test from) | set | fires | per 100 | right (mine = his) | right with cost | median fire s | shrunk k = 25 |
|---|---|---|---|---|---|---|---|
| s1 (2026-07-01; trains < 2026-06-15) | live cut3 (oof) | 235 | 12.9 | 0.766 | 0.766 | 1,101 | 0.757 |
| s1 | stop-300 member (fixed fit) | 218 | 12.0 | 0.876 | 0.876 | 292 | 0.859 |
| s1 | stop-300 member, 90-day half-life | 221 | 12.2 | 0.869 | 0.869 | 323 | 0.852 |
| s1 | fixed fit on the cut label (A) | 241 | 13.3 | 0.697 | 0.689 | 1,087 | 0.697 |
| s2 (2026-11-01; trains < 2026-10-20) | live cut3 (oof) | 54 | 11.6 | 0.815 | 0.815 | 457 | 0.805 |
| s2 | stop-300 member (fixed fit) | 50 | 10.8 | 0.920 | 0.920 | 251 | 0.880 |
| s2 | stop-300 member, 60-day half-life | 49 | 10.5 | 0.918 | 0.918 | 196 | 0.878 |
| s2 | fixed fit on the cut label (A) | 55 | 11.8 | 0.800 | 0.800 | 408 | 0.800 |
Per 100 uses his test-trade counts (1,817 and 465). The s2 gap rests on 50 fires: a 95% band on 0.92 with 50 fires is about 0.81-0.97, and the live set's 0.815 on 54 fires is inside that band's lower reach; in s1 (218 and 235 fires) the difference 0.876 against 0.766 is well outside noise. The state-only baseline fired only 3 times in s2 (the rate search did not reach 0.158), so I shrink toward the fixed fit, as he does.
## (2) Full-stop trades fired BEFORE the stop by minute (my label: the bare trade ends at the full stop at -1 R; percent of those trades)
| split | set | by minute 1 | by 2 | by 5 | by 10 | fires that sit on full-stop trades |
|---|---|---|---|---|---|---|
| s1 (666 full-stop trades) | live cut3 | 0.5% | 1.4% | 3.5% | 8.3% | 54% |
| s1 | stop-300 | 3.3% | 6.9% | 13.8% | 18.9% | 83% |
| s2 (185 full-stop trades) | live cut3 | 0.0% | 0.5% | 7.0% | 11.9% | 63% |
| s2 | stop-300 | 3.2% | 4.9% | 13.0% | 18.4% | 88% |
His figures (9.1% against 2.3% by minute 5 in s1; 8.4% against 3.9% in s2) use his full-stop count (1,071 and 308 trades with exit word 'Stop'); mine use the -1 R full stop (666 and 185), so my shares by minute 5 are larger for both sets (13.8% against 3.5%, 13.0% against 7.0%) but the ordering and the ratio hold.
## (3) By book (fires; right share; fires per 100 trades of the book)
| book | s1 live / stop-300 | s2 live / stop-300 |
|---|---|---|
| KO-FIB | 75, 0.867, 24.6 / 103, 0.893, 33.8 | 15, 0.800 / 22, 0.955 |
| AS-FADE | 42, 0.619, 6.1 / 66, 0.818, 9.6 | 16, 0.875 / 19, 0.947 |
| AS-PNF | 39, 0.821, 16.0 / 25, 0.960, 10.3 | 5, 0.800 / 3, 0.667 |
| AS-RSI | 9, 0.556 / 6, 0.833 | 3, 1.000 / 3, 1.000 |
READ: the gain is carried by KO-FIB (a book that stops out 0.72 of the time) and AS-FADE; AS-PNF and AS-RSI have too few fires in s2 (3-5) to say anything; AS-PNF's s1 fires are fewer with stop-300 (25 against 39) at a higher right share.
## (4) Leak check
- Features: the 35 inputs of the Asia pack bundles (opT, pkT, gbT, opR, pkR, wR, age_s, T_over_R, side, bookc, et_min_cont, tosess_end, N1_pbR ... N12, F1-F6 cross-market): all per-second pack inputs, the same ones my scorer and EX-LON's verifier reproduce from the second's own data; nothing named or derived from the exit, the best excursion after the row or the label horizon. tosess_end is the clock to the session end (known). The stop-300 label (stop within 300 s after the row, from V2_FAMILY_LABELS) is used only as the training target. CONFIRMED.
- Overlap: training rows are nights before 2026-06-15 (s1) and before 2026-10-20 (s2); test rows are nights from 2026-07-01 and 2026-11-01. The Asia night label puts a whole trade on one night, so no trade is on both sides, and the labels of the last training rows (300 s ahead) cannot reach the test nights (gaps of 16 and 12 days). The live set is an out-of-fold file (folds by night, trained also on later nights), which if anything favours the LIVE set. CONFIRMED.
## Caveats
1. The cut lines are set on the TEST score distribution so that each set fires on the same 0.158 of test trades (no outcomes used, but a line chosen on test scores is not deployable: a pack needs a line from training scores, and the rate may not hold in the next month; November's full-stop base rate is 0.43, so the stop-300 member's 'stop within 300 s' share is higher than in training).
2. Counts differ from mine: his test trades 1,817 / 465 against my 1,877 / 438 (roll-day and night-label handling), his full-stop trades 1,071 / 308 against my 666 / 185 (his 'Stop' exit word is broader than the -1 R full stop).
3. s2 has 50 fires per set; the stop-300 member's advantage there is suggestive, not established; s1 is the firm number. Not measured: money, a live pack, the line from training scores.
