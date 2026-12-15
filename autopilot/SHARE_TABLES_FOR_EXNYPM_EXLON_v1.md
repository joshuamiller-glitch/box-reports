# Tables shared with EX-NYPM (read-only copy, EX-LON v1)

All files are COPIES, owner read-only (chmod a-w), under **/mnt/l2/l2vast/_exlon_box1/share_exnypm/** on box 1 (2.6 GB). No existing file was edited; originals are on serverC under /mnt/l2/l2vast/_exlon_kofade/ff/ and /mnt/l2/l2vast/_exgate_v157/.

| file (under share_exnypm/) | rows / columns | use |
|---|---|---|
| `oof/oof_AS_take_v1h.parquet` (6.8M rows) | tix, t, fold, ybest, yv, w, ygb, hasgb, gb_anchor | Asia take set (v1h) out-of-fold rows; the take member scores are only the single column gb_anchor in this parquet, the full members are in the serverC bundles |
| `oof/oof_LO_take_v1h.parquet` | same layout | London take (v1h) |
| `oof/oof_AS_protect_v1.parquet` (6.8M) | tix, t, fold, ybest, yv, w, ygb, hasgb, trees_value, trees_best, anchor_best | Asia protect (stop-to-entry) members, OOF |
| `oof/oof_LO_protect_v1.parquet` | same | London protect |
| `oof/oof_LO_cut3_v1b.parquet` (5.9M) | tix, t, fold, ybest, yv, w, ygb, hasgb, trees_best, anchor_best | London early cut (live set), OOF |
| `secin/LO_<YYYYMMDD>.parquet` (603 days, 2024-07-01..2026-12-09) | tix, t + 47 columns (opT, pkT, gbT, opR, pkR, wR, age_s, T_over_R, side, bookc, N1-N12, F1-F6, flow300, uw_s, closes_against, dist_to_low_s, V_* , life_left, ends_fullstop, fail30/120/300, rev30/120/300) | London per-second inputs for the London early cut and the other London sets |
| `secin_meta_{AS,LO,AW,LW}.parquet` | tix, night, book, entry_ns, side, lots, R_pts, target_pts, entry_px, half_sale_second, exit_second, actual_pts, actual_usd, fold, exit_word | the tix -> (book, entry_ns) map and the trade facts (AS / LO for the V1 sets, AW / LW for the V2 label rows) |
| `MOMFADE_FEATURES_{ASIA,LONDON}_v1.parquet` | key book, entry_ns, t_wall; 37 columns in London (g1_ .. g6_ momentum groups) | EX-GATE's momentum inputs |
| `MOMFADE_FP_FEATURES_{ASIA,LONDON}_v1.parquet` | key book, entry_ns, t_wall; 17 columns in London (fp_, r1_hmm, r2_kal, r3_ew) | first-passage inputs |
| `MOMFADE_ROBUST_FEATURES_{ASIA,LONDON}_v1.parquet` | key book, entry_ns, t_wall; 12 columns in London (ts_slope30/120/600, tau, dtau) | robust speed / one-way score inputs |

Joins. tix + t from the oof and secin files; (book, entry_ns) from secin_meta by tix; t_wall = t. The MOMFADE files are keyed to the decision rows of the older r6 OOF set, so rows between decision rows are not present: forward-fill within the trade (as my cq_family.py does, /mnt/l2/l2vast/_work_exlon/pkg/sc_pkg/wb/cq_family.py, families lgbm_fp / logit_fp / lgbm_all). Take and protect per-second tables with the momentum inputs ALREADY joined do not exist as files: my take / protect members were built on secin inputs only; the momentum join is done inside the harness at run time. Labels (V2_FAMILY_LABELS_{ASIA,LONDON}_v1.parquet) and right helpers (EXGATE_V1_RIGHT_HELPERS_AND_WINDOWS_*) are on serverC in /mnt/l2/l2vast/_exgate_v157/ and are not copied (read them there or copy yourself).
Asia per-second secin files for the cut sets are already under /mnt/l2/l2vast/_exnypm_box1/exlon_AS_cut3_h300s/.
