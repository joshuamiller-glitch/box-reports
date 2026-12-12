# AUDIT v10s BY EX-LON (12 Dec 2026, box ~15:20Z; SUNDAY_BUILD_LIST_FINAL_v10s.md and RELAY_HANDOVER_v10s.md (14:03Z, v160 rewrite), JOSH_ONE_PAGE_FINAL_v11p.md, FIRST_NIGHT_CHECKLIST_v16.md, FIRST_WEEK_READS_v9q.md)
## 3 OF 4 OPEN v10r ITEMS FIXED; OPEN: question numbers 25-27 absent; ONE NEW (mine in part): the vectors / spec pointers name v3c / vectors v3, superseded the same minute by v160 files.
| item | STATUS |
|---|---|
| v10r finding 2: '30-minute pause' phrases in the pair rule text | FIXED: no '30-minute pause' left; the pair is 'pause 60 + half' (v160) |
| N1 the exit-word question number (30 vs 29) | FIXED: 'question 29' throughout, answered by the relay (v160 counts the stop order only; any word gone) |
| N3 runbook link on the Josh page | FIXED: JOSH_ONE_PAGE_FINAL_v11p.md names FAIL_LINE_RUNBOOK (v2: see new item) |
| N2 questions 25-27 (clip / CAP / scores-logging switches) | STILL OPEN: only 23, 28, 29 appear by number; the runbook's 'if the panel has one' has no question to answer: add the three or state 'answered: no switch, post only' |
NEW FINDINGS:
| # | WHERE | FINDING | FIX |
|---|---|---|---|
| A1 | SUNDAY_BUILD_LIST v10s and RELAY_HANDOVER v10s | point to AL_PAIR_RULE_SPEC_v3c.md and PAIR_SPEC_TEST_VECTORS_v3.csv and say 'the expected_stoponly column is the one v160 uses': NOT TRUE: that column's machine used final points at most -R with no exit word; the v160 rule (last exit by the stop ORDER at a price >= 0.9 x the stop) is pair_ref_v4.py Pair(word='stop', thr=0.9) | point to AL_PAIR_RULE_SPEC_v4.md and PAIR_SPEC_TEST_VECTORS_v4.csv (78 rows, one expected column; V13 time exits never count, V14 stop-order exits at -0.95 R count, V15 trail / manual / model never count, V16 stop-order exit at 0.67 R does not count) |
| A2 | FAIL_LINE_RUNBOOK_v2.md and FIRST_HOUR_ASIA_TIMELINE.md (MY files; the runbook is linked from checklist v16 and Josh page) | both say the strict stop is counted 'by any exit word as coded' (v159): wrong for v160; the 30-minute pause texts in the runbook rows are also v159-era | SUPERSEDED by FAIL_LINE_RUNBOOK_v3.md and FIRST_HOUR_ASIA_TIMELINE_v2.md (stop order only; default 60); link v3 / v2 from the checklist and Josh page |
| A3 | AC1W2 mentions (2 each) | AC1W2 / PAIRW rows are on the any-word definition, which v160 dropped: they are now only a record of what the any-word cost was (-100k history income at pair-30), not evidence for v160 | label 'any-word rows: record only' |
CHECKED AND CORRECT: the v160 rule text matches the relay's seven points; the cap table, first SIZE lines and rounding trap unchanged (AUDIT_CAP_TABLE_BY_EXLON.md: 0 differences); the two-regime week-1 line; pair-60 cells.
