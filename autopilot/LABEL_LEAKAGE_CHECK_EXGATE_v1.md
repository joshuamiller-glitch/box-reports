# LABEL_LEAKAGE_CHECK_EXGATE_v1 (23:24Z): is the label chain causal? (inputs strictly before the row; labels strictly after; decision-grid carry-forward at gaps)
METHOD: for each session 20 random trades (seeded, entries before 2026-10-25) and up to 25 random decision rows per trade (about 500 rows). For each row I recompute a set of inputs and labels INDEPENDENTLY with plain loops over the raw per-second arrays (tape / 1-second book master) and the bare replay's decision-row prices, using explicit second ranges, and compare with the stored values in the posted files. A leak (an input that sees the row's own second or later, or a label window that starts at or before the row) would show as a mismatch. Row clock T = entry second + t_wall.
BOUNDS (as built): INPUTS read seconds <= T - 1 (cumulative delta from the fill second to T - 1; size mix and prints per second over T-30..T-1 and T-120..T-1; last print at or before T - 1; last sweep that ended at or before T - 1; touch size at T - 1). The engine's own state in the decision row (price, open result, best, progress to target) is the state AT T: allowed input. LABELS read rows after the row (decision rows j > i; windows start at wall second w + 1 or clock T + 1): C1 T+1..T+30, C3 T+1..T+5 with the baseline size at T - 1, new best / reversal / stop / adverse-before-favourable windows on decision rows after the row.
## RESULTS (rows checked / mismatches)

### ASIA: 20 random trades, up to 25 random rows each
  family nb_300                                                  rows checked  500  mismatches 0
  odds y_new_best_300                                            rows checked  500  mismatches 0
  question a1                                                    rows checked  500  mismatches 0
  family rev_entry (green)                                       rows checked  290  mismatches 0
  family advfirst_025                                            rows checked  439  mismatches 0
  input ti_cumdelta_fill (seconds fill..T-1)                     rows checked  500  mismatches 0
  input ti_ge5_share_30 (seconds T-30..T-1)                      rows checked  500  mismatches 0
  input ti_pps_30                                                rows checked  500  mismatches 0
  input ti_since_last_print_ms (last print <= T-1)               rows checked  500  mismatches 0
  label c1_imb (seconds T+1..T+30)                               rows checked  485  mismatches 0
  label c3_minratio (seconds T+1..T+5, base at T-1)              rows checked  464  mismatches 0

### NYPM: 20 random trades, up to 25 random rows each
  family nb_300                                                  rows checked  500  mismatches 0
  odds y_new_best_300                                            rows checked  500  mismatches 0
  question a1                                                    rows checked  500  mismatches 0
  family advfirst_025                                            rows checked  457  mismatches 0
  input ti_cumdelta_fill (seconds fill..T-1)                     rows checked  500  mismatches 0
  input ti_ge5_share_30 (seconds T-30..T-1)                      rows checked  500  mismatches 0
  input ti_pps_30                                                rows checked  500  mismatches 0
  input ti_since_last_print_ms (last print <= T-1)               rows checked  500  mismatches 0
  label c1_imb (seconds T+1..T+30)                               rows checked  495  mismatches 0
  label c3_minratio (seconds T+1..T+5, base at T-1)              rows checked  498  mismatches 0
  family rev_entry (green)                                       rows checked  258  mismatches 0

### NYAM: 20 random trades, up to 25 random rows each
  family nb_300                                                  rows checked  500  mismatches 0
  odds y_new_best_300                                            rows checked  500  mismatches 0
  question a1                                                    rows checked  500  mismatches 0
  family rev_entry (green)                                       rows checked  263  mismatches 0
  family advfirst_025                                            rows checked  407  mismatches 0
  input ti_cumdelta_fill (seconds fill..T-1)                     rows checked  500  mismatches 0
  input ti_ge5_share_30 (seconds T-30..T-1)                      rows checked  500  mismatches 0
  input ti_pps_30                                                rows checked  500  mismatches 0
  input ti_since_last_print_ms (last print <= T-1)               rows checked  500  mismatches 0
  label c1_imb (seconds T+1..T+30)                               rows checked  486  mismatches 0
  label c3_minratio (seconds T+1..T+5, base at T-1)              rows checked  495  mismatches 0

### LONDON: 20 random trades, up to 25 random rows each
  family nb_300                                                  rows checked  500  mismatches 0
  odds y_new_best_300                                            rows checked  500  mismatches 0
  question a1                                                    rows checked  500  mismatches 0
  family advfirst_025                                            rows checked  344  mismatches 0
  input ti_cumdelta_fill (seconds fill..T-1)                     rows checked  500  mismatches 0
  input ti_ge5_share_30 (seconds T-30..T-1)                      rows checked  500  mismatches 0
  input ti_pps_30                                                rows checked  500  mismatches 0
  input ti_since_last_print_ms (last print <= T-1)               rows checked  500  mismatches 0
  label c1_imb (seconds T+1..T+30)                               rows checked  479  mismatches 0
  label c3_minratio (seconds T+1..T+5, base at T-1)              rows checked  476  mismatches 0
  family rev_entry (green)                                       rows checked  253  mismatches 0

EXAMPLES (input window vs label window for the same row, NY PM): the row at clock 1756918199 (wall second 2908): inputs use seconds 1756915291 (the fill) .. 1756918198, labels use windows from 1756918200; the row at 1756920386: inputs ..1756920385, labels from 1756920387; one second of separation each time (the second T itself is in neither).
## Findings
1. NO MISMATCH in any session in any checked quantity: the new-best, reversal, stalled, adverse-before-favourable labels, the tape inputs (cumulative delta since the fill, size mix, prints per second, time since the last print) and the C labels (C1 imbalance, C3 minimum ratio) match the independent loops exactly (within float tolerance).
2. DECISION-GRID CARRY-FORWARD at gaps: price series carried onto the 1-second wall grid use the LAST engine price at or before that second (never a later one): checked inside the a1 label (the price at w + 120 is taken from the last decision row at or before it) and in the hazard / C labels; the fill price of the V2 values uses the last row at or before decision second + 1 (dt_fill 0 or 1). Seconds inside a gap have no decision row: labels exist only at decision rows.
3. NOT a leak but IN-SAMPLE (a caution for anyone using these as inputs): (a) the session thresholds of C1 (75th percentile of 30 s imbalance) and C2 (percentile of volume at the best price) are pooled over the whole history; (b) m_hat (the state-bucket mean) in v_rest_absdev and the state buckets are means over the whole history; (c) the roll-day exclusion list was built from the full tape. These only define labels / weights, not inputs, but a model trained walk-forward should compute them on the training window only (EX-LON / EX-NYPM: tell me if you want them re-cut per fold).
4. Rows without a table (clock after 2026-11-05): tape inputs NaN and C labels -3, no value invented.
5. Not checked here (named): the bare replay itself (its stops and fills are the engine's); the hazard files' 1-second grid min/max filters (unit-tested on random walks inside the build against brute force, 0 mismatches); the odds labels' first passage beyond the new-best case (y_back, stop levels) and the question labels A2-A4, B1-B4: built with the same index arithmetic (searchsorted on rows strictly after i) and not re-derived here: I can extend the loop to them on request.
