# MANAGER SPEC: STEPS 4 AND 5 SKELETON (W-OPS, 14:14Z 12 Dec 2026; research only; relay 1415Z 'THE PERFECT MANAGER FOR LAST WEEK, THEN LEARN IT'; cells are filled as EX-GATE's perfect-manager labels (steps 1-2, LASTWEEK_* files) and EX-LON / EX-NYPM's learned rules (step 3) land; first results 18:00Z, final 02:00Z 13 Dec)
## A. WHAT IS HINDSIGHT (BOX; goes at the top of the week section of MANAGER_SPEC.md)
THE PERFECT MANAGER SEES THE FUTURE. Its result is a LABEL, not a result anyone can reach: it books each partial at the best print that was about to come and cuts each loser at the moment it could see the trade would fail. THE LEARNED SETTINGS ARE THE PART A MANAGER CAN DO: rules read off models that see only what was knowable at that second (NQ prints, ES / YM / 6J / CL / ZN / ZB / RTY, TICK / TICKQ / ADD / TRIN in cash hours, the sidecar scores, time since fill, distance to stop and target). Stated beside every learned setting: (a) the AGREEMENT RATE between the learned action and the perfect manager's action, second by second and per trade; (b) the COST OF DISAGREEMENT in dollars (what the perfect manager would have added minus what the learned action did) and where it concentrates (cut too late, partial too small, stop tightened too early). FIVE DAYS ARE A STARTING PLACE, NOT PROOF: every learned-settings number for 7-11 Dec is labelled FITTED ON THE SAME WEEK and is shown beside the LEAVE-ONE-DAY-OUT number (each day scored by settings fitted on the other four).
## B. STEP 4: THE SETTINGS TABLE (rows = books from the relay's 0235Z table, grouped by session; columns = the seven decisions; each cell = the number from the learned rule, the path-table pointer, and the INPUTS THAT CARRIED IT with their importance; cell format: 'rule | n trades | importance: reading A 41%, reading B 22% | MANAGER_PATH_TABLES_<BOOK>.csv')
| book | session | 1 PROOF OF LIFE (s, fraction of stop; if not: cut all / part / tighten to) | 2 FIRST PROFIT (fraction of target or stop; fraction of lots, min 1) | 3 STOP AFTER FIRST PROFIT (entry / structure N bars) | 4 RUNNER (trail; lift or remove the target: readings) | 5 TURN-AGAINST EXIT (combination: model AND flow AND internals; Asia / London: risk-tone) | 6 GIVEBACK FLOOR (X, floor F) | 7 NEVER | profile file |
|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | Asia | [EX-LON] | | | | | | no add to a loser; always a stop order; no widening | MANAGER_PROFILE_KO-FIB.md |
| KO-RVWB | Asia | | | | | | | same | MANAGER_PROFILE_KO-RVWB.md |
| AS-RSI | Asia | | | | | | | same | MANAGER_PROFILE_AS-RSI.md |
| AS-PNF | Asia | | | | | | | same | MANAGER_PROFILE_AS-PNF.md |
| AS-FADE | Asia | | | | | | | same | MANAGER_PROFILE_AS-FADE.md |
| KO-FADE | Asia | | | | | | | same | MANAGER_PROFILE_KO-FADE.md |
| KO-V3B16 | Asia | | | | | | | same | MANAGER_PROFILE_KO-V3B16.md |
| kolnb09 | London | | | | | | | same | MANAGER_PROFILE_kolnb09.md |
| LO-BOND | London | | | | | | | same | MANAGER_PROFILE_LO-BOND.md |
| LO-CRUDE | London | | | | | | | same | MANAGER_PROFILE_LO-CRUDE.md |
| LO-IMB | London | | | | | | | same | MANAGER_PROFILE_LO-IMB.md |
| NY-NODE | NY AM | [EX-NYPM] | | | | | | same | MANAGER_PROFILE_NY-NODE.md |
| NY-FIB, konmc01, NY-BOLL, KO-NK2, NY-EMA, konma04, NY-OFI | NY AM | | | | | | | same | one file per book |
| NP-DELTA, NP-DOW, NP-BOND, KO-NPA04 | NY PM | | | | | | | same | one file per book |
CELL RULES: every fraction of lots scales with the lots and books at least 1 lot (never zero, never more than open); every stop move is a TIGHTENING (never a widening) and leaves a stop order in force at every second; thresholds sit where the paths separate (the path table is beside the number); an input is named 'carried the decision' only if it is in the model's top importance for that action (permutation importance, held out by day). SIGN FLIPS on the four weeks before are flagged in the cell for a WIDER NUMBER; nothing is dropped for them.
## C. STEP 5: THE WEEK 7-11 DEC DAY BY DAY (trading day = exit time + 1 h, the 23:00Z key; the same function computes every column: code/manager_week_table.py on a per-trade result file)
THE ACTUAL COLUMN IS FILLED (live public file, 252 trades, v153 mix, no dollar cap; the four numbers per day): 
| day | trades | ACTUAL result | largest loss | day peak (closed sum) | ended below half of the peak | trades +50% of target -> full stop (of those that reached it) | PERFECT-MANAGER result | LEARNED settings, FITTED ON THE SAME WEEK | LEARNED, LEAVE-ONE-DAY-OUT |
|---|---|---|---|---|---|---|---|---|---|
| Mon 7 Dec | 28 | -58,185 | -24,540 | +43,260 | yes | 0 of 2 | [EX-GATE] | [EX-LON / EX-NYPM] | [ ] |
| Tue 8 Dec | 39 | +7,820 | -10,015 | +10,890 | no | 0 of 6 | | | |
| Wed 9 Dec | 35 | -27,000 | -24,395 | +11,710 | yes | 0 of 7 | | | |
| Thu 10 Dec | 80 | +19,820 | -20,240 | +48,525 | yes | 1 of 44 | | | |
| Fri 11 Dec | 70 | -19,945 | -16,305 | +34,485 | yes | 0 of 36 | | | |
| WEEK | 252 | -77,490 | worst day -58,185; largest loss -24,540 | | 4 of 5 days | 1 of 95 | | | |
(ACTUAL: the live file's best_points and points per lot; 'reached +50% of target' uses the book's reference T of the 0235Z table; a day 'ends below half the peak' when the day's closed-trade sum at its end is under half of its running maximum and that maximum is positive.) Companion rows for the PERFECT, LEARNED (fitted on the same week) and LEARNED (leave-one-day-out) columns: worst day; largest loss; days ending below half the day's peak; trades from +50% of target to a full stop; plus the agreement rate and the cost of disagreement.
## D. THE FOUR WEEKS BEFORE (description only, not a vote): the learned settings UNCHANGED on the four weeks before 7 Dec (the box has the live trades from 23 Nov: the weeks 23-27 Nov (partial), 30 Nov-4 Dec; the exact engine for the earlier weeks): same four numbers per week, settings that FLIP SIGN flagged for a wider number, nothing dropped.
## E. FOR THE AUTHORS OF THE COLUMNS: write each result as a per-trade csv (exit_utc, book, gross_usd, best_points, points_per_lot) and run code/manager_week_table.py so the four numbers are computed the same way for the actual, the perfect and the learned columns.
