# SPEC LINES RECONCILED v3 (W-OPS, 13:53Z; NEW VERSION of SPEC_LINES_RECONCILED_v2.md: v10p = EX-LON's current pair files only: AL_PAIR_RULE_SPEC_v3c.md, PAIR_SPEC_TEST_VECTORS_v3.csv (65 rows; expected_anyword and expected_stoponly per row, differing only in V6 and V13), AL_PAIR_LENGTH_PARAGRAPH_v2d.md, AL_PAIR_ROLL_WEEK1_v2b.md. Previous versions stay as written.)
## 1. THE DIFFERENCES (my v10f text against AL_PAIR_RULE_SPEC_v3c.md item 9) AND WHICH TEXT IS KEPT
| letter (kept = EX-LON's) | KEPT TEXT | my retired text with the same idea |
|---|---|---|
| p1 | a cluster signal TAKEN while the count >= 3 and less than the pause length since the last strict stop (recomputed from the exit log) | my p1 (same) |
| p2 | a signal BLOCKED outside that condition (count < 3, or the pause already ended) | my p2 (before the 3rd stop) + my p3 (not expiring): both are inside his p2 |
| p3 | a blocked signal that REAPPEARS as a trade later (queued / delayed) | no equivalent (new) |
| p4 | the pause clock NOT RESTARTED by a later strict stop (the pause ends the pause length after the FIRST stop at count 3 instead of the last) | no equivalent (new); my p4 'restart losing the pause end' moves to f6 |
| p5 | the pause applied to a book outside the cluster, to an open trade, or outside the Asia session | my p5 (same, wider) |
| f1 | the count differs from the recount of strict full stops from the exit log | my f1 (same) |
| f2 | the half applied BEFORE the count reached 3 | my f3 |
| f3 | lots traded differ from round half up of half the lots after the sizers (minimum 1) | my f2 |
| f4 | the half applied to a non-cluster book (or London) | my f5 |
| f5 | the half applied twice | my f6 |
| f6 | the state (count, last stop time, hence the pause end) lost across a restart or reload | my f4 + my p4 |
Zero tolerance on p1-p5 and f1-f6, INCLUDING f3: for the six cluster books every older sizer is a plain half, so both orders give identical lots (EX-LON M4, vector V9). lots_after_sizers = the lots the order would have had with the half OFF.
## 2. ORDER (the relay chooses; for the six cluster books both orders give IDENTICAL lots: every older sizer is a plain half)
EX-GATE's TESTED ORDER for the pair rows: the pause removes the cluster signal (the entry never exists; it cannot change lots) -> plan -> dollar cap -> clip -> THE HALF (AC1P) -> choppy-market / chop / zone sizers. v159 AS CODED: plan -> cap -> clip -> older sizers -> the half (last). For the six cluster books every older sizer is a plain half, so the two orders give IDENTICAL lots (rhu of rhu(L/2)/2 is the same operation twice; EX-LON vector V9): THE ORDER QUESTION IS EMPTY for the cluster. The relay still names one order in the build note; code EX-GATE's order for the pair. NOTE: AL_PAIR_RULE_SPEC_v3c.md item 4(B) says 'LAST in the chain' and item 5(1) says EX-GATE's order: item 5(1) is the one that stands.
## 3. SAME SECOND AND THE PAUSE WINDOW (whole seconds)
A strict full stop COUNTS for a signal only if its exit second is STRICTLY EARLIER than the signal's second (exit_second < signal_second); a stop exiting inside the same second as the signal does NOT count for that signal. For counted stops the pause blocks while stop_exit_second < signal_second < stop_exit_second + pause length (the '<=' at the start of EX-GATE's wording and EX-LON's is never reached with equality because a same-second stop is not counted: no difference in effect); a signal exactly at stop_exit + pause length is ALLOWED. State is read at the signal second BEFORE that second's exits are processed.
## 4. THE ONE LIST OF LOG LINES (the field names of AL_PAIR_RULE_SPEC_v3c.md item 7, plus the fields EX-GATE / EX-NYPM / this page need; empty when not applicable)
1. SIZE LINE (every entry taken): ts_utc | book | side | contract_id | plan_lots | cap_lots | cap_bound | clip_book | range2 | clip_window_ok | clip_fired | lots_after_clip | older_sizer_factor | lots_after_sizers | lots_traded.
2. CLUSTER SIGNAL LINE (every cluster signal, taken or blocked): ts_utc | book | side | session (the session key) | n_fullstops_so_far | half_after3_would_apply | lots_after_sizers (the lots the order would have had BEFORE the half; filled on a blocked signal so the box can price it) | lots_traded (0 when blocked) | minutes_since_last_stop | last_stop_exit_utc | pause_active | pause_end_utc | blocked | reason (pause, or another reason: window, entry cap, guard, budget, in position).
3. COUNTED-FULL-STOP LINE (one per strict stop): ts_utc (the final exit second) | book | session | count_after_this_stop | exit_price (the LAST) | first_entry_price | R | pause_end_utc | signal_id (links to the signal line).
(The scores file and the manager action lines are unchanged: SHADOW_LOG_TABLE.md rows 4-6, 14.)
## 5. WHAT CHANGES IN THE FILES (new names)
SUNDAY_BUILD_LIST_FINAL_v10g.md, RELAY_HANDOVER_v10g.md, JOSH_ONE_PAGE_FINAL_v11g.md (letters only if named), FIRST_WEEK_READS_v9f.md (checks 14-15 use these letters), FIRST_NIGHT_CHECKLIST_v4.md (rows 5-7 and 12 use these line names). AL_PAIR_RULE_SPEC_v3c.md stands as written except item 4(B)'s 'LAST in the chain' (item 5 stands) and item 7, which this page extends with last_stop_exit_utc and reason.
