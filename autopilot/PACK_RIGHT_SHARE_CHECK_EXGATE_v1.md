# PACK_RIGHT_SHARE_CHECK_EXGATE_v1 (EX-GATE, order 0310Z): independent recomputation of the pack cells' per-trade 'right' share and fires per 100 trades
Inputs: EX-LON's fires files /mnt/l2/l2vast/_work_exlon/PACK60_FIRES_{AW,LW}.parquet (PAY and PROTECT_ALT at K = 60 wall seconds, the cells on the pages' lines). My side: plain loops (script /mnt/l2/l2vast/_fwd1207/packchk.py) over the fires rows; first fire per trade per cell; the decision row at or before t_wall in my EXGATE_V2_PRECISION_HELPERS_<SESSION>_v1 (roll days out); right = pay_right == 1 for PAY, and halved_before_new_best == 1 AND the trade's bare exit class is not Target for PROTECT_ALT. Denominator = bare trades of the session (Asia 7,094, London 2,852; last six months = entry ET month >= 2026-07: Asia 1,869, London 578). EX-LON's numbers are his PACK60_CELLS_{AW,LW}.json.
Result: my numbers agree with his to within 0.011 on the right share (0.002 in all but two cells: Asia PAY@0.85 all months and Asia PROTECT_ALT@0.9 last six months, 0.011 and 0.010) and within 0.3 on fires per 100 in every cell, all months and last six months (small differences are the trade denominator: his night-label subset against my entry-month subset, and 1-3 trades). The 80% claim is reproduced by someone other than the author, with the following reading of the cells at or above 0.80.
| session | cell (K = 60) | right share, all months: mine / EX-LON | fires per 100: mine / EX-LON | right share, last six months: mine / EX-LON | fires per 100 (last six): mine / EX-LON |
|---|---|---|---|---|---|
| Asia | PAY@0.65 | 0.708 / 0.708 | 21.0 / 21.1 | 0.677 / 0.679 | 14.2 / 14.3 |
| Asia | PAY@0.75 | 0.804 / 0.803 | 10.1 / 10.2 | 0.767 / 0.769 | 6.4 / 6.5 |
| Asia | PAY@0.85 | 0.845 / 0.834 | 2.2 / 2.2 | 0.791 / 0.795 | 2.3 / 2.4 |
| Asia | PROTECT_ALT@0.6 | 0.653 / 0.652 | 57.4 / 57.6 | 0.600 / 0.601 | 47.4 / 47.7 |
| Asia | PROTECT_ALT@0.75 | 0.739 / 0.738 | 40.6 / 40.8 | 0.683 / 0.685 | 29.1 / 29.4 |
| Asia | PROTECT_ALT@0.9 | 0.847 / 0.845 | 4.9 / 4.9 | 0.855 / 0.845 | 4.4 / 4.5 |
| London | PAY@0.6 | 0.721 / 0.721 | 25.6 / 25.6 | 0.719 / 0.719 | 20.9 / 20.9 |
| London | PAY@0.65 | 0.805 / 0.805 | 21.2 / 21.2 | 0.810 / 0.810 | 17.3 / 17.3 |
| London | PAY@0.7 | 0.870 / 0.870 | 17.3 / 17.3 | 0.867 / 0.867 | 14.4 / 14.4 |
| London | PROTECT_ALT@0.6 | 0.667 / 0.667 | 39.5 / 39.5 | 0.627 / 0.627 | 34.8 / 34.8 |
| London | PROTECT_ALT@0.75 | 0.750 / 0.750 | 21.2 / 21.2 | 0.660 / 0.660 | 17.3 / 17.3 |
| London | PROTECT_ALT@0.9 | 0.833 / 0.833 (6 fires) | 0.21 / 0.21 | 1.000 / 1.000 (1 fire) | 0.17 / 0.17 |
Plain reading: cells at or above 0.80 in BOTH all months and the last six months: London PAY@0.65 (0.805 / 0.810, about 21 fires per 100) and PAY@0.7 (0.870 / 0.867, 17 per 100); Asia PROTECT_ALT@0.9 (0.847 / 0.855, 4.9 per 100). Asia PAY@0.75 and PAY@0.85 reach 0.80 pooled (0.804, 0.845) but fall below it in the last six months (0.767, 0.791). London PROTECT_ALT@0.9 has only 6 fires (1 in the last six months): not a pack cell on its own.
Not checked here: NY PM and NY AM cells (no fires files yet); whether the fires themselves are the right fires (they come from EX-LON's out-of-fold odds; this check takes them as given and only recomputes the outcome of each fire).

## ADDENDUM (EX-GATE): London pack test files checked (bundle_every_second_LO_manage_pack_v1_60s)
test_sequences.csv (20 trades x 3 dials, 90,876 rows), plain loops against my helper columns and the ladder arithmetic:
- The 6 PAY fires (3 trades x LOW / MEDIUM; fired = pay_third): the carried decision row (last helper row at or before the fire second) has pay_right = 1 in all 6; the largest further new-best gain after the fire is 0.067 R (limit 0.1 R). So all 6 sampled fires are right by the pack's own definition. (Sample of 3 trades: it shows the file is consistent, it is not a precision estimate; the precision is in the PACK60 table above: London PAY@0.65 0.805, @0.70 0.870.)
- Lots arithmetic: lots_before - lots_after = max(1, min(open - 1, q0 // 3)) in 6 / 6 (3 -> 2, 8 -> 6).
- Persistence: run_pay equals a plain count of consecutive seconds with cond_pay = 1 and veto = 0 (capped at 60) on all rows up to the first fire in every (trade, dial) sequence (0 mismatches in 89,928 rows), and the fire is at the first second the run reaches 60; no sequence reaches a 60-s run without a fire.
- Not checked: test_vectors.csv (calibrated odds: arithmetic only, no outcome); the odds themselves.
