# ASIA_LONDON_N3_CORRECTION_EXLON_v1 (EX-LON, 13 Dec 2026)
Applies to every Asia and London in-trade set (ASIA_/LONDON_ tighten_post, take, tighten_pre, tighten_pre_025, cut_half; kit v161g bundles incl. al_v5 ASIA_take). Research artefact; nothing here changes the live strategy.

## What N3_dstopR is in the Asia / London training data
N3 = dist_to_stop_over_stop of the label row = 1 + exc_over_stop (engine excursion at the 5 s row over the ORIGINAL stop R). Identity checked on 100 percent of 7.03M Asia and 2.28M London rows (within 0.02). It does NOT follow a stop moved to entry / -0.5R / -0.25R / the 0.33 T lock / WL05 / the pair half; NYRUN_INPUTS_FINAL row 14 ("distance from the price to the stop order working at D") is the wrong description for these sets.

## Exact formula for the live sidecar
N3 = 1 + side x (P_D - P_fill) / R_original
- side = +1 long, -1 short; P_D = last print at or before D (the decision second), the same price opR uses; P_fill = the fill price (first print at the entry second; the engine entry price differs from it by 0 to 3 points, see parity CSV, and the residual below covers it); R_original = original stop distance in index POINTS from the table below.
- It equals 1 + opR, where opR = side x (P_D - P_fill) / R_original (open P/L of the runner in R).
- R in points is NOT changed by the clip or the lot cap (lots do not enter), nor by a moved stop, the half sale, the pair half or any lock.

## R_original table (points; from stop_pts in the label trade tables, constant per book over 2023-04..2026-12, nunique = 1 for every book)
| session | book | book code | R_original (points) | trades in the 3-year table |
|---|---|---|---|---|
| Asia | KO-FIB | 0 | 30 | 1,596 |
| Asia | KO-RVWB | 1 | 60 | 1,485 |
| Asia | AS-PNF | 2 | 45 | 1,220 |
| Asia | AS-RSI | 3 | 60 | 549 |
| Asia | KO-FADE | 4 | 60 | 548 |
| Asia | AS-FADE | 5 | 45 | 2,134 |
| Asia | KO-V3B16 | 6 | 60 | 579 |
| London | LO-CRUDE | 7 | 90 | 941 |
| London | LO-BOND | 8 | 120 | 1,544 |
| London | kolnb09 | 9 | 60 | 1,008 |
KO-NK2 and LO-IMB: no trades in the Asia / London step tables, so no R and no book code in any shipped set: apply the missing-R rule.
Missing-R rule: if R_original is missing or 0, send N3 = 1.0 (as for NY).

## Timing residual the relay should expect
Training N3 is read on the 5-second row from the engine excursion; the sidecar will read the last print at D. Versus 1 + opR from the tape (parity CSV, all rows): absolute difference median 0.0125 (Asia) / 0.0063 (London); within 0.02 on 63.3 percent / 87.1 percent of rows; within 0.05 on 89.0 / 98.6 percent; within 0.10 on 97.5 / 99.8 percent; p99 0.144 / 0.056; rare larger gaps (max 6.15 Asia, 0.66 London) are rows where the engine excursion and the print path differ (gap through the fill). Lines up with a price difference of about one to three ticks over R (R = 30 to 120 points). A test passing rule: abs difference <= 0.15 on 99 percent of rows; individual vectors may show up to 0.05 (see the 10 cases).

## Parity cases
ASIA_LONDON_N3_PARITY_EXLON_v1.csv (also at top level): 10 cases, one per book (7 Asia + 3 London), mixed states (after the half sale: lots_share 0.5 / 0.667; before it: 1.0). Columns: session, book, day, trade_id, side, R_original_pts, entry_px_engine, P_fill_first_print, seconds_since_fill, P_D_last_print, half_sold, lots_share, N3_formula, N3_trained, abs_diff. Observed abs_diff 0 to 0.05 (0.050 on two cases). Rows after the pair half or a lock are covered because N3 is excursion-based and the table has rows after the half sale at 0.5 / 0.667 lots share; the engine exposes no separate 'lock fired' flag in these tables.
