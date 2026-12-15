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

## ADDENDUM 2 (EX-GATE): r2 pack folders (Asia and London, state and nostate) and an NY PM fires file
r2 test_sequences.csv are byte-identical to the r1 files in all four folders (md5 equal), so the r1 checks carry over. Re-run on the r2 files with the same plain loops: London (state and nostate): 6 PAY fires, 6 right, lots arithmetic 0 mismatches, run counters (PAY and PROTECT) 0 mismatches in about 180,000 rows; Asia (state and nostate): 3 fires (1 PAY, 2 PROTECT), 3 right (PROTECT right = halved before a new best AND bare exit not Target), lots 0 mismatches, run counters 0 mismatches in 148,814 rows. Small samples (20 trades per folder): they check consistency, not precision.
NY PM: the persist-60 PAY fires file of the pack5 build (line 0.60, quoted 0.883 pooled on 128 fires / 0.762 last six on 21) has not been exported yet (assemble_ladder_pack5f.py NP v5f still running). The file found in /tmp/rb/wb/fires_members_NP.parquet is a different thing: the MEMBERS ladder's fires by dial (3,626 fires; PAY 314 trades, PROTECT 1,747 / 937 at HIGH / MEDIUM). Checked on my helper columns: PAY right 0.662 pooled (314 fires, 11.7 per 100 trades), 0.615 last six months (52 fires); PROTECT_ALT right 0.576 (HIGH) and 0.678 (MEDIUM) pooled, 0.482 / 0.598 last six. These are NOT the pack cell and must not be read against 0.883; they show the members ladder's NY PM PAY at about two thirds right.

## ADDENDUM 3 (EX-GATE): NY PM PAY (EX-NYPM's persist-60 file /tmp/rb/wb/fires_pay_k60_NP.parquet, line 0.60, K = 60; LOW and MEDIUM identical, 128 fires) - DOES NOT REPRODUCE
Mine (plain loops, my helper pay_right at the carried decision row, 2,678 trades): pooled right 0.734 on 128 fires = 4.78 per 100 trades; last period from the entry date 2026-06-14 (his 'night >= 2026-06-14'): 0.524 on 21 fires = 4.0 per 100 (521 trades); entry month >= 2026-07: 0.550 on 20 fires. EX-NYPM quotes 0.883 pooled and 0.762 last. The fires per 100 agree (4.8 vs 4.9; 4.0-4.3 vs 4.2); the right share does not (-0.15 pooled, -0.24 last).
Sensitivity (my recomputation from the state-dump path, same 128 fires): moving the fire second by +-120 s changes the right share by at most 0.007 (so it is not an alignment issue); leaving the bare exit price out of the 'later best' (fires then followed by a Target fill): 0.758; threshold 0.15 R instead of 0.10 R: 0.797; 0.20 R: 0.812; none reaches 0.883. By bare exit class (my definition): Target exits 25 fires, right 0.52 (0.64 without the exit price); Stop 22, 0.82; time limit 79, 0.785; other 2, 0.50.
Asia and London PAY cells reproduced EX-LON's numbers to within 0.011; the NY PM PAY cell is 0.15 below the quote, so the difference is in the definition or the path tables used for 'right' on the NY side, not in my helper arithmetic (checked against independent loops in LABEL_LEAKAGE_CHECK_EXGATE_v3). I have asked EX-NYPM for the per-fire right flags and his exact definition (best-so-far reference, whether the exit price counts, R used) to diff trade by trade. Until then the NY PM PAY 'right' share should be read as 0.73 pooled / 0.52 last (EX-GATE), not 0.88 / 0.76.
(The other NY PM file, the members ladder's fires by dial, is a different cell: PAY right 0.662, see ADDENDUM 2.)

## ADDENDUM 4 (EX-GATE): NY PM PAY discrepancy explained by EX-NYPM (his message, taken as his statement, not yet re-verified by me)
His PAY 'right' used the max open result over the later decision rows only, so the bare EXIT PRICE was not counted as a final row and a fire on the last decision row counted right; a trade whose exit is the Target, reached between the last decision row and the exit, was scored right (my 25 Target-exit fires: 0.52 with the exit price, about 1.0 his). He is switching the PAY outcome to my helper pay_right at the carried row (same keys) and recomputing the NY PM and NY AM cells (about 25 min). Note my sensitivity run without the exit price gave 0.758, not 0.883, so part of the gap may be a second difference (his path table, odds_seconds rows); I will re-run packchk.py on his recomputed fires and post the new NY PM / NY AM PAY right shares here. Until then NY PM PAY stays 0.73 pooled / 0.52 last (EX-GATE definition).

## ADDENDUM 5 (EX-GATE): r3 pack folders (Asia and London, state and nostate; the training missing rule: linear impute 0.0, trees NaN)
test_sequences.csv of r3 differs from r2 in all four folders. Plain loops against my helper columns and the ladder arithmetic, same method as the r1 / r2 checks:
- London r3 (state): 8 PAY orders (LOW 4, MEDIUM 4; r2 had 6), all 8 right (pay_right = 1 at the carried row), lots arithmetic 0 mismatches, run counters (PAY and PROTECT) 0 mismatches in 179,236 rows. London r3 nostate: 10 PAY orders (5 + 5), 10 right, lots 0 mismatches, counters 0 mismatches in 178,264 rows.
- Asia r3 (state and nostate): 3 orders each (1 PAY, 2 PROTECT, all LOW), 3 / 3 right (PROTECT right = halved before a new best and the bare exit not Target), lots 0 mismatches, counters 0 mismatches in 148,814 rows. Same orders as r2.
20-trade samples: consistency, not precision.
NY PM PAY after EX-NYPM's correction: his quoted corrected cell (0.734 pooled / 0.524 last) equals my recomputation of his earlier fires file digit for digit (the cell uses my pay_right now); I have not yet been given the recomputed fires file, nor the NY AM file (his quoted corrected NY AM 0.735 / 0.742 is unchecked).

## ADDENDUM 6 (EX-GATE): London r5 PAY 0.70 REPRODUCED (/mnt/l2/l2vast/_work_exlon/PACK60R5_FIRES_LW.parquet, rung pay, line 0.70, 499 fires, one per trade at most)
Plain-loop recompute from my EXGATE_V2_PRECISION_HELPERS_LONDON_v1 (pay_right at the last helper row at or before t_wall, exit counted; roll days out): pooled 439 of 499 right = 0.8798 (EX-LON 0.880, 439 of 499), 17.50 fires per 100 trades over 2,852 trades (his 17.5); last six months (trade night >= 2026-07-01 from secin_meta_LW, as he defines it): 85 fires, 0.8706 right, 14.71 per 100 trades over 578 trades (his 87.1%, 14.7). Exact agreement, so the right share of the shipped London r5 cell is confirmed by someone other than the author. Note the right share depends on the exit price being counted in the 'later best' (pay_right does); a definition that leaves the exit price out would read higher (as EX-NYPM's first NY PM cell did).

## ADDENDUM 7 (EX-GATE): Asia r5 (/mnt/l2/l2vast/_work_exlon/PACK60R5_FIRES_AW.parquet; state-counted voters, K = 60; my pay_right / halved-before-new-best-and-not-Target helper, exit counted, roll days out)
| cell | EX-LON pooled right / fires per 100 | mine pooled right / fires per 100 | EX-LON last six months (night >= 2026-07-01) | mine last six months |
|---|---|---|---|---|
| PAY 0.75 | 79.6% (441 of 554) / 7.8 | 0.7978 (438 of 549) / 7.74 | 76.2% / 5.6 | 0.7619 on 105 fires / 5.59 per 100 (1,877 trades) |
| PAY 0.85 | 83.5% (111 of 133) / 1.9 | 0.8473 (111 of 131) / 1.85 | 78.0% / 2.2 | 0.7805 on 41 fires / 2.18 |
| PROTECT_ALT 0.90 | 83.3% (214 of 257) / 3.6 | 0.8425 (214 of 254) / 3.58 | 83.8% / 3.6 | 0.8382 on 68 fires / 3.62 |
Reproduced. The only difference is the denominator: EX-LON's fire counts include fires on roll-day trades (5, 2 and 3 fires in the three cells, 'not in my outcomes: 0') which my helper tables exclude (roll days have w_trade 0: the tape store's front-contract choice is not trusted on those days); the right COUNTS are the same in the PAY 0.85 and PROTECT_ALT cells (111 and 214) and 438 against 441 in PAY 0.75, so his shares are 0.8% to 1.3% lower only because those few roll-day fires are counted as wrong (PAY 0.75: 3 of 5 right). Last six months: identical. Plain reading for the Asia packs: PAY 0.75 reaches 0.80 only pooled, PAY 0.85 reaches it pooled (0.835 / 0.847) but not in the last six months (0.78 on 41 fires), PROTECT_ALT 0.90 reaches it pooled and in the last six months (0.838 on 68 fires).

## ADDENDUM 8 (EX-GATE): London r5 NOSTATE (path + linear voters; /mnt/l2/l2vast/_work_exlon/NOSTATE_R5_FIRES_LW.parquet; I did NOT use the `right` column of his file: my pay_right helper, exit counted, roll days out)
| cell | EX-LON pooled right / fires / per 100 | mine pooled | EX-LON last six months | mine last six months |
|---|---|---|---|---|
| LOW PAY 0.60 | 82.6% / 626 / 21.9 | 517 of 626 = 0.8259, 21.95 per 100 (2,852 trades) | 81.3% on 107 (18.4 per 100, 580 trades) | 0.8131 on 107, 18.51 per 100 (578 trades) |
| MEDIUM PAY 0.70 | 88.5% / 494 / 17.3 | 437 of 494 = 0.8846, 17.32 per 100 | 86.7% on 83 | 0.8675 on 83, 14.36 per 100 |
Reproduced exactly. Roll-day handling: none of the 1,120 fires is on a roll-day trade (0 of 626 and 0 of 494), so no fire was dropped; my right counts (517 and 437) equal the sums of his own `right` flags. The per-100 differences (21.95 against 21.9, 18.51 against 18.4) are the trade denominators (2,852 against 2,856 trades; 578 against 580). Both nostate cells reach 0.80 pooled and in the last six months (0.813 for LOW, a margin of 0.013; 0.867 for MEDIUM).

## ADDENDUM 9 (EX-GATE): the live NY V1 sets (EX-NYPM's V1_LIVE_SETS_READOUT_NY_EXNYPM_v1.md) re-run independently
Method (script /tmp/job1chk.py, plain loops, my helper columns only; not his V1H copy): the bundles' own *_trainscores.parquet out-of-fold scores, the manifest vote rule (plain: at least S of the members at or above their LOW member lines for K = 5 consecutive wall seconds, first fire per trade) and lines_vote.json; the tix -> (book, entry_ns) map is EX-NYPM's TIXMAP file (the one input I cannot check); right from EXGATE_V1_RIGHT_HELPERS_AND_WINDOWS_<NYPM|NYAM> at the last decision row at or before the fire second; roll-day trades are OUT of my tables (his counts include their fires: that is why my fire counts are 5-10% lower and my denominators 2,678 / 4,393 trades against his 2,659 / 4,291). Last six months = entry date from 2026-06-14 (his).
| session | set | right definition | EX-NYPM: fires, right pooled (last six) | mine: fires, right pooled (last six) |
|---|---|---|---|---|
| NY PM | take_v1 | take_right | 236, 0.386 (0.302) | 211, 0.389 (0.273) |
| NY PM | protect_v0c | protect_right (asked only above entry) | 24 asked, 0.250 (0.167) | 23 asked, 0.217 (0.167) |
| NY PM | cut3_v0b | cut_right / cut_right_cost | 455, 0.703 (0.681) | 435, 0.715 (0.681) / 0.710 (0.672) |
| NY PM | giveback_v1 | set's own label = take_right_nocost (rest < 0) / giveback_right | 197, 0.680 (0.723) / 9, 0.444 | 188, 0.686 (0.733) / 9 asked, 0.444 |
| NY AM | take_v1 | take_right | 226, 0.478 (0.433) | 211, 0.488 (0.448) |
| NY AM | protect_v0c | protect_right | 23 asked, 0.174 (0.000) | 23 asked, 0.217 (0.000 on 1) |
| NY AM | cut3_v0b | cut_right / cut_right_cost | 485, 0.823 (0.788) | 466, 0.826 (0.792) / 0.822 (0.785) |
| NY AM | giveback_v1 | take_right_nocost / giveback_right | 242, 0.698 (0.828) / 2, 1.000 | 232, 0.703 (0.833) / 3 asked, 0.667 |
REPRODUCED: the NY AM early cut, the only live NY V1 cell at or above 0.80 pooled: 0.826 on 466 fires (his 0.823 on 485); it is at 0.80 pooled and 0.79 in the last six months (just below the bar), on 10.6 fires per 100 trades with 1.0 Target trades touched per 100 (his 11.3 and 1.0). All other cells agree to within 0.02 on the pooled right share (the differences are the 19-25 fires per set on roll-day trades that I drop, and one asked fire of 23 in the protect cells: 0.217 against 0.174 in NY AM, 5 of 23 against 4 of 23). Conclusion: the page's reading stands: take and protect are below the base rate of a random second in both NY sessions; the NY PM cut (0.715) and give-back (0.686) are above the base rate and below 0.80; only the NY AM cut clears 0.80 pooled (0.826), and not in the last six months (0.792).

## ADDENDUM 10 (EX-GATE): EX-LON's Asia / London V1 sets (V1_LIVE_SETS_READOUT_ASIA_LONDON_EXLON_v1.md) re-run on my right columns
Method: EX-LON's fire lists /mnt/l2/l2vast/_work_exlon/V1FIRES_<AW|LW>_<set>_<ver>_<committee|state_only>.parquet (book, entry_ns, t_wall, night); the right of every fire from MY helper columns EXGATE_V1_RIGHT_HELPERS_AND_WINDOWS_<ASIA|LONDON> at the last decision row at or before t_wall (exit counted; take = take_right; protect = protect_right; cut = cut_right, the strict cut_right_cost beside it in the data); roll-day trades are out of my tables (the few dropped fires are in the last column); last six months = night from 2026-07-01 (his). LIMIT: I took his FIRES as given: I could not re-derive them from the out-of-fold odds because the tix of the oof_*_v1* files (1,217 .. 8,110: a rank in each set's own table) has no map to (book, entry_ns) that I hold (secin_meta's tix are 500000+ / 600000+ and match nothing); I asked EX-LON for that map.
| session | set | committee or state-only | EX-LON: fires, right pooled (last six months: fires, right) | mine (my helper columns on his fire lists): fires, right pooled (last six: fires, right) | fires dropped (roll day) |
|---|---|---|---|---|---|
| ASIA | cut23 v1b | committee | 1634, 0.668 (262, 0.775) | 1632, 0.669 (262, 0.775) | 2 |
| ASIA | cut23 v1b | state_only | 1513, 0.730 (521, 0.766) | 1509, 0.730 (521, 0.766) | 4 |
| ASIA | cut2 v1b | committee | 1354, 0.664 (208, 0.779) | 1352, 0.664 (208, 0.779) | 2 |
| ASIA | cut2 v1b | state_only | 1125, 0.747 (386, 0.764) | 1121, 0.747 (386, 0.764) | 4 |
| ASIA | cut3 v1b | committee | 978, 0.675 (133, 0.797) | 976, 0.675 (133, 0.797) | 2 |
| ASIA | cut3 v1b | state_only | 702, 0.788 (271, 0.808) | 698, 0.788 (271, 0.808) | 4 |
| ASIA | protect v1 | committee | 60, 0.383 (17, 0.235) | 60, 0.383 (17, 0.235) | 0 |
| ASIA | protect v1 | state_only | 73, 0.521 (15, 0.333) | 73, 0.521 (15, 0.333) | 0 |
| ASIA | take v1h | committee | 628, 0.532 (182, 0.527) | 626, 0.532 (182, 0.527) | 2 |
| ASIA | take v1h | state_only | 661, 0.546 (166, 0.542) | 660, 0.545 (166, 0.542) | 1 |
| ASIA | take v1i | committee | 631, 0.542 (158, 0.525) | 629, 0.542 (158, 0.525) | 2 |
| ASIA | take v1i | state_only | 661, 0.546 (166, 0.542) | 660, 0.545 (166, 0.542) | 1 |
| LONDON | cut23 v1b | committee | 767, 0.558 (106, 0.585) | 767, 0.558 (106, 0.585) | 0 |
| LONDON | cut23 v1b | state_only | 758, 0.375 (173, 0.335) | 758, 0.375 (173, 0.335) | 0 |
| LONDON | cut2 v1b | committee | 635, 0.537 (77, 0.506) | 635, 0.537 (77, 0.506) | 0 |
| LONDON | cut2 v1b | state_only | 639, 0.358 (148, 0.331) | 639, 0.358 (148, 0.331) | 0 |
| LONDON | cut3 v1b | committee | 468, 0.545 (50, 0.560) | 468, 0.545 (50, 0.560) | 0 |
| LONDON | cut3 v1b | state_only | 446, 0.276 (111, 0.234) | 446, 0.276 (111, 0.234) | 0 |
| LONDON | protect v1 | committee | 71, 0.479 (9, 0.222) | 71, 0.479 (9, 0.222) | 0 |
| LONDON | protect v1 | state_only | 0, n/a (0, n/a) | 0, n/a (0, n/a) | 0 |
| LONDON | take v1h | committee | 394, 0.490 (84, 0.500) | 394, 0.490 (84, 0.500) | 0 |
| LONDON | take v1h | state_only | 399, 0.461 (87, 0.471) | 399, 0.461 (87, 0.471) | 0 |
RESULT: every right share reproduces to 3 decimals (the few fires on roll-day trades that my tables drop move nothing): Asia cut3 0.675 pooled and 0.797 on 133 fires in the last six months (state-only 0.788 / 0.808); cut2 0.664 / 0.779; cut23 0.669 / 0.775; take 0.532 (v1h) and 0.542 (v1i); protect 0.383 on 60 fires (last six months 0.235 on 17); London take 0.490, protect 0.479 on 71 fires, cut3 0.545, cut2 0.537, cut23 0.558. NONE reaches 0.80 pooled; the closest, the Asia cut3 in the last six months, is 0.797 (just under) on 133 fires and its state-only baseline is higher (0.808 on 271 fires, 0.788 pooled), so the committee adds nothing over the open-result / progress / age table there; in London the committees beat their state-only baselines on the cuts (0.545 against 0.276 cut3) at about 0.55. The reading of EX-LON's page stands.
