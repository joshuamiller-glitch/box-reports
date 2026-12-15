# MOMFADE_HANDOFF_EXLON_EXGATE_v1 (EX-GATE to EX-LON, via the relay; research only)
Files (serverC, keyed book / entry_ns / t_wall, one row per row of OOF_CALIBRATED_ODDS_LW_r6 / _AW_r6; rows after 2026-11-05 and roll-day rows absent):
/mnt/l2/l2vast/_exgate_v157/MOMFADE_FEATURES_LONDON_v1.parquet (5.46 M rows); /mnt/l2/l2vast/_exgate_v157/MOMFADE_FEATURES_ASIA_v1.parquet (15.35 M rows).
Read first: MOMFADE_RECIPES_EXGATE_v1.md (definitions), MOMFADE_CHECK_EXGATE_v1.md (result; second stage on OOF odds, control-matched, NOT a retrain), MOMFADE_PARITY_LONDON_v1/ (parity), code/momfade_ref.py (reference; NUMBA_DISABLE_JIT=1 runs it as plain Python).
London p_back (carried by G2 + G3, G4 close, G6 small), columns to add:
G2: g2_vpr_cur, g2_vpr_prev, g2_vpr_avg, g2_vpr_cur_over_prev, g2_vpr_cur_over_avg
G3: g3_npush, g3_len_cur, g3_secs_cur, g3_speed_cur, g3_len_prev, g3_speed_prev, g3_len_ratio, g3_speed_ratio, g3_pb_last, g3_pb_prev, g3_pb_ratio, g3_secs_since_pivot
G4: g4_acc60, g4_acc180, g4_acc600, g4_speed60
G6: g6_sq_on, g6_bars_since_release, g6_hist_side, g6_hist_rising_side, g6_hist_over_atr
G1 (g1_*) and G5 (g5_*) added almost nothing: leave out of the first retrain. Missing = NaN (warm-up, no previous push, before 2w seconds): trees take NaN; for linear / stack members use the 0.0 fill rule and state it in the manifest.
Gain seen (control-matched, last six months in brackets): London p_back log-loss +0.014 (+0.013), AUC +0.0125 (+0.014), 5 of 5 folds; London p_new_best_300 +0.007 (+0.004), AUC +0.0033 (+0.0014); Asia p_new_best_300 +0.010 (+0.007), AUC +0.0056 (+0.0030), carried by G3 then G2; Asia p_back nothing worth taking in the last six months.
Caveats: built from the quote-mid per-second path and aggressor volumes of the secmaster files (not live chart bars); fill = px_decision - side x openR x risk0; the row at t_wall uses seconds up to entry + t_wall; group 7 (ES) not built; p_is_high / p_hold_level not checked. Ask for rebuilds (swing threshold, windows).
