# Asia early cut (AS_cut3_h300s): what the relay should log live (EX-LON v1, spec, research only)

Purpose: compare the live input vectors with the pack's own scoring. Offline I rescore the logged inputs with the shipped models: if the odds equal the live odds, the inputs are the problem; if not, the pack code is.

## What to log
For every live Asia trade, every second from the fill to fill + 120 s, and for any trade where the cut fires, every second from the fill to fire + 60 s. One row per second:
1. trade id (book, entry time, side, lots at fill), wall clock of the second (UTC, ns), t = seconds since the fill (the fill second is t = 0 in the training tables; log both).
2. The 35 inputs in the pack order, each as the value FED to the models and a NaN flag (1 if the feed had no value and 0.0 was substituted; the manifest says missing value = 0.0, for both members): opT, pkT, gbT, opR, pkR, wR, age_s, T_over_R, side, bookc, et_min_cont, tosess_end, N1_pbR, N2_sec_best, N3_dstopR, N4_chg30R, N5_chg60R, N10_half_done, N11_lots_share, F1_es5, F2_es2, F3_rty5, F4_ym5, F5_j65, F6_esnq5, N6_d30, N7_d60, N8_pace30, N9_big30, N12_rng60R, chg10R, flow300, uw_s, closes_against, dist_to_low_s.
3. The member odds: trees and anchor, raw and after the isotonic calibration; the committee odds; the run-length counter (consecutive seconds above); the dial lines in force (LOW / MEDIUM / HIGH: both member vote lines and the committee line); whether the cut fired this second and at which dial.
4. The raw ingredients of the fragile inputs below (stop price used, fill price, lots, ES / RTY / YM / 6J last prices and their ages).

## Most fragile live (my view; I have not seen the live feed)
- N3_dstopR: distance from the current price to the stop in R. Needs the live stop value, the fill price and the risk in points (R). If the stop is the initial stop and R = risk0 points, fine; a different stop, a wrong lot scaling or a wrong sign changes it. A missing (0.0-filled) value raises the committee odds most of all (+0.066; the anchor member reads 0 as "at the stop").
- opR, pkR, wR, opT, pkT, gbT, T_over_R, N1_pbR, N2_sec_best: open result, peak, worst and give-back in R and in time, and the progress to the target. They depend on the fill price, the stop and target distances and the lots; check the first seconds against the actual fill.
- F1_es5, F2_es2, F3_rty5, F4_ym5, F5_j65, F6_esnq5: cross-market returns over 5 min / 2 min (ES, RTY, YM, 6J, ES against NQ). The only inputs ever missing in training (5 to 17 % of the first 30 s); a stale or missing other-market feed gives 0.0. Log the other markets' price and age.
- life_left is NOT in the pack (35 inputs only; it is a table column of the lab).
- N-group path inputs N4 / N5 / N6 / N7 / N8 / N9 / N12, chg10R, flow300: need 10 to 300 s of history; in training they are filled in the first seconds; live they may be NaN until the history exists: log the NaN flag per second.
- uw_s, et_min_cont, tosess_end, dist_to_low_s, closes_against, N10, N11: clock and desk-state inputs; check the session clock and lots.

## As-of timing
The training tables label a row t = whole seconds since the fill (t = 0 is the fill second), and use information up to the end of that second (a bin-end convention: a print at 12:00:00.4 belongs to the second labelled 12:00:01 in the 1-second tables). I could not verify the live calculator's labelling; the relay should log the clock time of the last print / quote included in each second so the lab can check it.

## Check done: entry times of the first-60-s fires with no 3-minute trail reading
Of the 794 Asia trades since 2026-07-01 with no 3-minute trail reading at the fill (44 % of all), only 17 % were entered within 30 minutes of the 18:00 ET open; 9 % at 30 to 60 minutes, 40 % at 60 to 180 minutes, 34 % later (known-trail trades: 13 % within 30 minutes). So the missing trail reading is NOT a reopen effect; it is the lab's trail warm-up (the trail needs a long gap-free mid history), and the earlier guess in ASIA_CUT_FAST_FIRES_EXLON_v1.md ("probably first entries after a reopen") is withdrawn.
