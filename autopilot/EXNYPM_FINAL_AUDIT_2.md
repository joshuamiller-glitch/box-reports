# EX-NYPM FINAL AUDIT 2 (12 Dec 2026): NY lines in the relay's final set that read STRONGER than NY_WHAT_SURVIVED.md. Owner (W-OPS) makes the new versions; I do not edit these files. Line numbers are of the files as they stand now.

SUNDAY_BUILD_LIST_FINAL_v5.md
- L28: 'on NY EX-NYPM's path run has the half stop ABOVE at plan lots (identical exits; the book harness differs)': PATH-ONLY and the 12-month support is WITHDRAWN (the path has fixed entries and cannot take the exact engine's 413 re-entries). Exact: history DD worse by 33.5k with the half stop on, recently better by 10.8k (13 weeks); on identical entries the half stop gains. Suggest: 'exact: below on history (re-entries), above recently; path evidence withdrawn'.
- L89 (NY-NODE per book): 'KEEP the live keys ... entries 09:30-10:00 ET, at most 5 a session' states the window as live; the public file shows 24 of 36 NY-NODE entries 7-11 Dec outside the window and 29 in one day: the live builds seem to lack it (relay question 23); the window is PATH-ONLY (the exact engine does not hold it). Add the caveat.
- L26 'the NY-NODE open-entry cap (no change)': tested with the window ON only; not re-tested with the window OFF. Add 'window ON only'.
- L21 / L77 / L109 (T2): 'exact: a worst-day tool with a drawdown cost; tape worst day -43.5k -> -34.9k': the tape number is an upper bound; the exact shows none at equal income. Suggest 'exact: none at equal income'.

JOSH_ONE_PAGE_FINAL_v8.md
- L10 (a) 'THE NY TIGHTENING ... worst-day edge +15.7k (path tape; the exact engine shows NONE), +22.7k with stop-to-entry; about no income cost; better or equal than the flat cap in 11 of 13 months (13 of 13 with stop-to-entry)': the caveat is in the line but the month counts read as support; this is in the WITHDRAWN column (upper bound, exact none). Suggest dropping the '11 of 13 / 13 of 13' clause or tagging it 'path only, not reproduced'.
- L10 (b) T2 on NY-OFI / NY-NODE: same: 'each tested, none needed' is right; keep 'exact: none at equal income'.
- L9 (Decision 2, per-book caps): 'A mixed dial WAS TESTED (EX-NYPM, per-book NY caps): IT ...' refers to the path null result; update with the exact per-book rows: only NY-OFI lower caps agree between path and exact (12/12), candidate 5k, shadow first; for every other NY book the path drawdown sign is not reproduced; NY-NODE at 15k is PREFERRED by the exact (DD -0.8k / -4.7k / -4.1k).

FIRST_WEEK_READS_v6.md
- L24 (check 13) 'NY-NODE enters only between 09:30 and 10:00 ET and at most 5 times a session ... (fail if either happens)': the live builds that traded 27 Nov-11 Dec did NOT do this (24 of 36 outside, 29 in one day). As written week 1 would fail on day 1 if the Sunday build is the old one. Suggest: 'NY-NODE window: report which version is live (relay question 23); expected NODE entries a week: window ON about 9-10, OFF about 20-23'.

FIRST_WEEK_PLAIN_v8.md
- L5 (NY AM about 62 a week, 10th-90th 44-87): exact history count; with the window OFF the NY AM weekly entries are higher (path median 74 vs 65, 10-90% 55-110 vs 42-87). Add a note.
- L15 (days below half): 'on EX-NYPM's NY tape 49 percent with the flat cap and 51 percent with no cap; 54 percent applies only with the OPTIONAL tightening plus stop-to-entry': correct as labelled; with the NODE window OFF the path gives 55 percent (12M) / 62 percent (13 weeks) with the flat cap: not stronger, but different.

CLAIMS_LEDGER_v2.md
- L53 (Part 3 item 2, asymmetric cap): 'Survives: Round 4 YES on the worst day ... STATUS: WORST DAY = OPEN (tape-supported, not exact)': superseded by the exact result (none at equal income; EX-GATE's R7 row at L3 of the same file already says not reproduced). Suggest STATUS: WITHDRAWN as a build item (kept as optional shadow flag).
- L10 'CORE+ ... drop-month 13 of 13': correct only with T2; the core alone is 11 of 13 months (my correction). Tag it.
- L65 (item 14, per-book caps 'CONFIRMED (null result, tape)'): the exact per-book rows say only NY-OFI agrees (12/12) and NY-NODE prefers 15k: status should read 'EXACT: NY-OFI lower caps candidate 5k (shadow); other books use the exact rows'.
- L56 (T2 on NY-OFI / NY-NODE): 'lowers the fall of those two books ... upper bound' fine; add 'exact none at equal income'.

SHADOW_LOG_SPEC_v2.md, RELAY_HANDOVER_v5.md: no NY claim stronger than NY_WHAT_SURVIVED. RELAY_HANDOVER_v5 item 1 'every live key / manager item stays' is fine; add the open question 23 on the NODE window next to it.

ALSO MISSING (not stronger, but the relay should know): the guard on NY PM (path, shadow), the fast cut on NY PM (path, shadow), only-unstopped after the 2nd stop (path, shadow flag NY_SHADOW_FLAG_ONLY_UNSTOPPED.md) are in NY_NEXT_CANDIDATES.md and NY_WHAT_SURVIVED.md but in none of the seven final files.
