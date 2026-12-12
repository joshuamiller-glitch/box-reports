# SATURDAY 18:00Z PACKAGE CHECKLIST (W-OPS, 12 Dec 2026, written 03:51Z; research only; status by file time on the lead box; one glance)
LEGEND: DONE = file written and current; OPEN = depends on someone's answer or run; OWES = who.
## 1. WHAT TO BUILD
- BUILD_ALL.md (whole-book order of operations, runner line, S3 struck, S2 do-not-build, clip, roll): DONE 03:49Z; WILL BE REFRESHED when R1_FINAL_TABLE.md on the settled recipe lands (W-OPS, running).
- R1_FINAL_TABLE.md (one page, settled recipe, three windows): OPEN (W-OPS: the settled-recipe table is running; the previous version carries the exact-engine and bracket notes).
- AL_BUILD_SPEC.md (EX-LON, 03:50Z): DONE; EX-LON to confirm S3 8k struck and the clip list (KO-FIB, KO-RVWB, AS-RSI, AS-FADE) and T1 list (LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE) are in it.
- NY_BUILD_SPEC.md (EX-NYPM, 03:48Z): DONE; EX-NYPM to say S2 not built (exact engine) and T2 optional.
- EXACT 25-BOOK ROWS (EX-GATE): OPEN, expected 04:30Z; OWES EX-GATE; W-OPS compares book by book when they land (event files at /mnt/l2/l2vast/_wops_scratch/events_for_exgate/ already delivered).
- ONE-PAGERS: JOSH_SUMMARY.md DONE 03:48Z (W-OPS; lines 9-13 added); NY_ONE_PAGE_FOR_JOSH.md DONE 03:48Z (EX-NYPM); AL_ONE_PAGE_FOR_JOSH.md DONE 03:50Z (EX-LON); LIVE_BIG_DAYS.md DONE 03:39Z; KO_FIB_PAGE.md / KO_FADE_PAGE.md DONE 03:19Z.
## 2. BUNDLE AND SIDECAR (install kit Saturday 21:00Z)
- bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d): DONE; 14 of 14 sets pass the reference evaluator. Any further change to a file re-hashes it: WHOEVER CHANGES A FILE POSTS THE NEW SHA LINE.
- SIDECAR_SAMPLE.md, RELAY_BUNDLE_SPEC.md (spec), SMALL_FEATURE_BOOK.md: DONE 03:35-03:37Z.
- PARITY CASES: SMALL_PARITY_CASES.md DONE 03:37Z; AL_SMALL_PARITY_CASES.md and NY_SMALL_PARITY_CASES.md DONE 03:01Z but NOT RE-CUT on the v005b NY calibration: EX-NYPM's _AB_relayR csv exists; OWES EX-NYPM: confirm the NY cases are for v005b; OWES EX-LON: his minutes_to_bell is not the bundle's tobell (flagged; parity file warns).
- SHADOW LOGS: SHADOW_LOG_SPEC.md DONE 03:29Z; NY_SHADOW_LOG_FIELDS.md DONE 03:42Z; whether the strategy can write them (relay question 14): OPEN.
- RETRAIN_PLAN.md DONE (01:57Z); ROLL_WEEK_PROCEDURE.md DONE (01:20Z; roll about 16-17 Dec); M1_SIDECAR_SPEC.md DONE (shadow only).
- OPEN CHECKLISTS: INSTALL_KIT_LIST.md and INSTALL_REHEARSAL_NOTES.md DONE 03:35Z (box side); SMALL_BUNDLE_BRACKET_CHECK.md questions OPEN (relay answers: T for none-books, NP-DOW 80 / NP-BOND 120 stops [bundle retrained on the relay table in v005b], pace M).
## 3. RELAY QUESTIONS (RELAY_QUESTIONS_ALL.md, 18 lines; none answered at 03:51Z)
- 1 clip definition (v157: bars or 120 s of prints?) OWES RELAY; blocks re-running the clip on live rows.
- 2 AS-PNF exit rule (take at +19..+40 after best >= 24); 3 LO-BOND bracket; 4 LO-IMB bracket; 12 T for 'none' books; the exit rules of NY-NODE / NY-OFI / NP-DOW / NP-BOND (EX-NYPM inferred a trailing stop at 0.65-0.75 x best): all OWE RELAY; until answered every level for those books is approximate in W-OPS's engine and inferred in EX-LON's / EX-NYPM's.
- 5 event files for LO-IMB, NP-WICK, NY-RSI (OWES EX-LON / EX-NYPM); 7 pace M; 8 hr / tobell live check; 9 day key (23:00Z, whole book); 14 shadow log writer; 15 and the new S3 question (own book / session / all books; window): OWES RELAY.
## 4. WHAT IS MISSING AND WHO OWES IT (the 18:00Z glance)
1. EX-GATE exact 25-book rows (04:30Z, then W-OPS compare).
2. W-OPS: settled-recipe R1_FINAL_TABLE.md and the BUILD_ALL.md refresh (running now); the bundle needs no further rebuild unless a relay answer changes a book constant (NP-DOW / NP-BOND already on the relay table).
3. EX-LON: AL_BUILD_SPEC.md consistent with the strike of S3 8k; AS-PNF take rule in the recipe; his V3 candidate marked superseded if the settled recipe wins.
4. EX-NYPM: NY cases for v005b; SIDECAR_NY_FINAL_SHEET.md now free of the old numbers (he said removed); T2 optional line.
5. RELAY answers to the questions above, above all clip definition and exit rules of the no-target books.
6. Josh decisions (JOSH_SUMMARY.md line 5): cap level, KO-FIB, T2 books, M1 live or shadow.

FREEZE RULE (W-OPS $N): from Saturday 18:00Z no file of bundle_v005b_small changes without a new SHA256SUMS line posted in MORNING.md with the reason, the 14-set evaluator result, and a rebuilt bundle named v005c; Sunday 11:00Z final = v005b unless a relay answer changes an input definition (nothing is expected to). See R1_WALKFORWARD.md.
## ADDED 04:22Z (W-OPS): FILES WRITTEN AFTER THE FIRST CHECKLIST (all DONE): R1_FINAL_TABLE.md (CORE block on top), R1_WALKFORWARD.md, BUILD_DELTA.md, JOSH_DECISIONS.md, JOSH_SUMMARY.md (rewritten after EX-LON's audit), LIVE_BIG_DAYS.md, LO_CRUDE_V142_WHOLEBOOK.md, WORST_DAYS_ANATOMY.md, CLAIMS_LEDGER.md (merged; its NY part is EX-NYPM's ledger as of 04:11Z: RE-MERGE when he refreshes NY_CLAIMS_LEDGER.md), CROSS_AUDIT_NY.md (W-OPS on EX-NYPM; his fixes done), EXLON_CROSS_AUDIT.md (EX-LON on W-OPS; fixes done), EXACT_COMPARE.py (script ready for EX-GATE's V157_OBJ_* result files). STILL OPEN: EX-GATE exact 25-book rows and the NY 232-cell re-run with Request 7 (OWES EX-GATE; W-OPS compares with EXACT_COMPARE.py within 5 minutes of landing); the relay's answers (live clip definition, no-target exit rules, LO-CRUDE v142 confirmation, S3 live reading, v157 contents); the clip-extension disagreement (see CLIP_DIFF in MORNING.md: a measurement-scope difference, not a definition difference).
## ADDED 04:52Z (W-OPS, 0440Z job): REAL_BOOK_REDUNDANCY.md, REAL_BOOK_CAP_DIAL.md, SUNDAY_BUILD_LIST.md DONE (build list wanted by Saturday 15:00Z: delivered); merge of EX-LON REAL BOOK (AL_REAL_BOOK.md) and EX-NYPM REAL BOOK (NY_REAL_BOOK.md) inside REAL_BOOK_REDUNDANCY.md; OPEN: EX-GATE's full real-book cells (v131 rules) and the relay's posting of what was coded.
