# *** DOLLARS ARE EXACT-ENGINE DOLLARS AT THE SUNDAY CAP-10k LOTS (KC10 IN ASIA); LAST WEEK'S LIVE P/L IS NOT COMPARABLE (NO CAP; RATIOS IN EXGATE_LOTS_EXACT_VS_LIVE_v1.csv). *** RELAY START HERE (W-OPS, 18:41Z box clock, 12 Dec 2026; ONE INDEX PAGE; copy in the top-level outputs/ folder; the drafts stay as they are; the pair pause is 60 MINUTES; research only: nothing here changes an order)
## THE PACKAGE IN ONE LINE EACH: cap (structural), pair (Asia risk evidence, regime-dependent income), WL05 NODE / OFI (small edge), everything else research or off.
## (a) CODING LIST (v161, as the relay stated at 1815Z; coding points in the spec and the kit): (1) WL05 = the winner lock to entry at 0.5 x T (arm 0.5 T, keep 0, floor = entry, print-based best, stop moved on the next one-second pass): ON for NY-NODE and NY-OFI ONLY (the relay's 1915Z order; BOLL, NP-DOW, NP-DELTA, kolnb09 OFF); OFF elsewhere; (2) KO-FIB half-cut HC60 exactly as coded (60 s after the fill, once; best < 0.10 x stop and open loss >= 0.25 x stop; half rounded down; not on a 1-lot trade; a small piece: positive in the selected 32 weeks and 2026H1, negative in the other half-years); (3) the live 5-second feed log; (4) the floor as v160 / v158: the dollar cap (one value for all sessions, default 10k per entry, level not chosen by Josh), the clip (KO-FIB range2 > 15, AS-RSI > 30), the Asia pair (60 MINUTES, strict: the stop-order word and the last exit price at least 0.9 x the original stop against the first entry; the LAST-leg price); sizer: ER(20) on the last closed 5-minute bar below the session threshold halves the lots (layered: Asia 0.40, London 0.30, NY AM 0.30, NY PM 0.40; the KO books incl. kolnb09 0.40 in Asia and London; LO-BOND / LO-CRUDE / LO-IMB 0.30; AS-FADE bare: no ER half, 3 lots every entry). ORDER (question 47 CLOSED, cap first): plan -> cap -> clip -> NY AM chop half -> ER half -> zone half -> Asia pair half; the half sold at 0.5 T = floor(lots x 0.5), min 1.
## DECISION FLAG (TAKEN BY THE RELAY at 1915Z: WL05 ON NODE and OFI only): firm NODE (+7.9k / 32 weeks) and OFI (+4.8k); marginal DELTA (+2.1k); not supported in the rest: BOLL (-1.6k), DOW (-2.3k), kolnb09 (history -13.3k): suggest ON for NODE and OFI (DELTA marginal), BOLL / DOW / kolnb09 off or shadow.
## (b) RESEARCH ONLY (do NOT code): the KO-RVWB runner at 0.75 T and the 0.75 T half-of-rest (unless Josh says yes); every model piece (none survives: look-ahead flag file withdrawn, causal gate no robust edge); HC120 on any book; the NODE pre-half cut (loses in every window); the step-in / half-entry; the day-loss limit; L2; sizer thresholds / margin; the pre-half cuts and the half-entry (EXACT ROWS LANDED 19:00Z, spec 0a25: no piece; the cap answers 'no huge stop-outs'), the sizer-margin cells E45 / E50 (leads, definition pending).
## (c) QUESTION STATUS (relay 1915Z): CLOSED / ANSWERED: 29, 32, 33, 34, 35 / 35b, 37, 38, 41, 42, 44, 46, 47, 48. OPEN (relay's read pending): 36, 39, 40, 43, 45, 49 (does any NY / NP book carry the NY AM opening / chop half?). 21-28, 30, 31: MOOT unless one still blocks a cell. EX-GATE / EX-LON REQUESTS: an exact re-run of AS-FADE with the bare 3 lots (the exact cells use 2 lots on about 82% of entries); the London threshold used by the exact London cells (live 0.30 on LO-CRUDE / LO-BOND); clip-vs-ER-half order of the KC10 cell. Research jobs: the per-session cap table and the pre-half cells for the big-lot books. The order-variant file is no longer needed.
## (RETIRED A-vs-B VERSION OF) FIRST LINE OF NIGHT 1: FIRST-HOUR CHECK (FIRST LINE OF NIGHT 1): CHECK THE FIRST KO-RVWB / AS-RSI LOW-SIZE LINE AND THE AS-FADE SIZE LINE. KO-RVWB or AS-RSI LOW entry (ER20 < 0.40): lots_traded 8 = ORDER A (relay), 4 = ORDER B (exact); AS-FADE with ER20 < 0.40: 2 lots expected, 3 lots = the ER half is not applied to AS-FADE (question 48).
## FIRST LINE OF NIGHT 1 (v40): FIRST LINE OF NIGHT 1 (v40, after the relay's 1915Z order): CHECK THAT LOW ENTRIES SHOW THE EXPECTED LOTS (cap first): KO-RVWB plan 18 -> cap 8 -> ER half 4 (SIZE line prints plan / cap / clip; the ER half prints its own 'CHOPPY-MARKET SIZER: efficiency ratio x < y -> lots a -> b' line right after); AS-RSI 4 (2 when clipped), AS-PNF 6, KO-FIB 8 (4 when clipped), KO-V3B16 4, LO-CRUDE 3, LO-BOND 2; AS-FADE is a BARE book: NO ER half, 3 lots on EVERY entry (a 3-lot AS-FADE entry at ER below 0.40 is CORRECT, not a defect); the pair half comes last (round half up, min 1).
## (d) THE FILES (one line each; all in autopilot/ unless marked; every file exists on disk at the time of writing):
- MANAGER_SPEC_DRAFT85.md: THE CURRENT MANAGER SPEC (W-OPS; read only this draft, older drafts are history): the two-minute read at the top, the floor, the exact pieces, the leads, the withdrawn list, the confidence tiers and the expectation card.
- INSTALL_KIT_TABLE_2100Z_wops_v51.md: the install kit table for 21:00Z (newest version; refreshed with every draft): per piece the coding point, exact rows, ON / OFF list, replay, and what is pending.
- FIRST_NIGHT_CHECKLIST_v41.md: the first-night checklist (also in the top-level outputs/ folder): the log lines in order with the exact fields and what a FAIL looks like; v24 adds the exit-word and London bands; v23 added the minute-60 template and the morning-after check.
- FAIL_LINE_RUNBOOK_v3.md: the fail rows 1-15: the action for each failing line (switch names, pause length 0 etc.).
- AL_BUILD_SPEC_v4.md: the Asia / London build spec (cap, clip, pair) and the roll procedure.
- AL_PAIR_RULE_SPEC_v4.md: the Asia pair rule: the six books, the count, the 60-MINUTE pause, the half, the order of the layers.
- PAIR_SPEC_TEST_VECTORS_v4.csv: the 78 test vectors of the pair rule (reference machine regenerates 78 of 78; an independent re-implementation 77 of 78).
- FIRST_WEEK_SCHEDULE_EXLON.md: the first-week schedule Sun 13 - Fri 18 Dec: session clocks in UTC and Mountain time, the Wed 16 Dec contract roll, the last Asia night Thu 17 Dec.
- FIRST_NIGHT_COMPARISON_SHEET_EXLON.md: per-book baselines for the first Asia night and London session (mark each line NORMAL / ABNORMAL) and the GATE-SKIP LINE.
- NYNP_FIRST_SESSION_COMPARISON_SHEET_EXNYPM.md: the NY AM / NY PM baselines (clocks, trades per day, HIGH shares, WL05 arm points and shares, the NODE window note).
- FIRST_NIGHT_COMPARISON_SHEET_EXLON_v2.md: the sheet with the Asia exit-word bands and the old-structure symptom (two such trades on one night or one book twice = old structure).
- LONDON_FIRST_SESSION_BANDS_EXLON.md: London first-session bands per book (entries, none-sessions, cap, HIGH share at 0.40 / 0.30, lots per entry).
- NY_FIRST_SESSION_POST_TEMPLATES_EXNYPM_v2.md: USE THIS ONE (v1 below used the relay-order LOW lots).
- NYNP_SIZING_ORDER_EFFECT_EXNYPM_v2.md: USE THIS (LOW by ER at entry; NY PM relay-order gain +93.4k is recent-only, worst days deepen: a risk decision).
- NYNP_SIZE_ORDER_SESSION1_CHECK_EXNYPM_v3.md: USE THIS (expected exact lots HIGH / LOW per NY / NP book; NODE 5 / 3; v1 superseded).
- NYNP_SIZE_ORDER_SESSION1_CHECK_EXNYPM.md (v1, SUPERSEDED): Monday NY AM first-hour check: LOW lots exact vs relay per book; HIGH-only session settles nothing.
- NYNP_SIZING_ORDER_EFFECT_EXNYPM.md (v1, SUPERSEDED): question 47 for the 12 NY / NP books: LOW lots in both orders, tape income and worst-day effect (a lead; QUESTION 47 IS THE ONE OPEN ITEM THAT CHANGES SUNDAY / MONDAY RISK).
- NY_FIRST_SESSION_POST_TEMPLATES_EXNYPM.md: NY AM / NY PM clocks (14:30Z open, 15:00Z NODE window close, minute-60 post 15:30Z = 08:30 MT), first-hour entries per book, HIGH / LOW lots and caps, paste template.
- NY_SESSION_BANDS_EXNYPM.md: NY AM / NY PM session percentiles at cap 10k lots, exact weekly bands, Monday classification (good / normal / bad / abnormal; not a rule verdict).
- FIRST_NIGHT_EXACT_BOOK_BANDS_EXLON_v2.md: exact-book entries per night per book, base and with the pair (use with-pair: about 14 a night), exact exit words (v1 below superseded).
- FIRST_NIGHT_EXACT_BOOK_BANDS_EXLON.md: the entry-count correction (tape and exact book about equal recently: 15-20 Asia entries a night; fewer than 8 or more than 30 is a check; per-book exact bands pending the base trade list).
- EXGATE_LOTS_EXACT_VS_LIVE_v1.csv: exact (K10 / K1) lots per book vs last week's live lots, with ratios.
- EXGATE_K1_uncapped_ladder_rows_v1.csv: the uncapped ladder rows per session (cap menu comparison).
- NYNP_BOOK_BY_BOOK_PAGE_EXNYPM.md: one row per NY / NP book (12 books): sizer threshold, lots, caps, WL05 tier, rest rate, log line.
- PATH_vs_EXACT_TRACK_RECORD_EXNYPM.md: where my path leads matched or missed the exact engine; rule: path for sign on large effects, never size.
- EXTRA_SIZING_LAYER_IDENTIFIED_EXLON.md: exact lots vs tape cap lots per book; the cap-first order; the clip explains the KO-FIB / AS-RSI extra halving.
- SIZING_ORDER_EFFECT_TAPE_EXLON.md: question 47 on the Asia + London tape: low-size lots A vs B, income, worst day, drawdown (cap first = the risk-reducing order every spec dollar assumes).
- ASIA_SIZE_ORDER_NIGHT1_CHECK_EXLON_v3.md: USE THIS (tell timing: KO-RVWB / AS-RSI median 38.5 min, 60% within the hour; any of four median 11.7 min, 84% within the hour; v1 / v2 superseded).
- ASIA_SIZE_ORDER_NIGHT1_CHECK_EXLON.md (v1): the night-1 tell for question 47 (expected lots A vs B per book; KO-RVWB / AS-RSI LOW 8 vs 4) and the AS-FADE tell.
- WL05_LOG_LINES_PROPOSAL_EXNYPM_v2.md: USE THIS (the relay's 'WINNER LOCK armed' line + the stop-change line).
- WL05_LOG_LINES_PROPOSAL_EXNYPM.md (v1, SUPERSEDED): research-only proposal for the LOCKARM / STOPMOVE lines and the working_stop column (question 42; the relay decides names).
- NODE_WORKED_TRADE_WL05_EXNYPM_v2.md: USE THIS (5 lots: half sells 2 holds 3).
- NODE_WORKED_TRADE_WL05_EXNYPM.md (v1, SUPERSEDED): a NODE trade step by step (half, WL05, later locks) and the lines each step should print (rows after +15 are the engine schedule, not confirmed live).
- NY_PACKAGE_ONE_PARAGRAPH_EXNYPM_v2.md: USE THIS (WL05 on NODE and OFI only).
- NY_PACKAGE_ONE_PARAGRAPH_EXNYPM.md (v1, SUPERSEDED): the NY package in one paragraph for Josh (cap and sizer carry NY; WL05 small and noisy).
- WL05_MONITOR_BANDS_EXNYPM_v2.md: USE THIS (NODE and OFI only).
- WL05_MONITOR_BANDS_EXNYPM.md (v1, SUPERSEDED): description-only bands for looking at turning WL05 off (no auto-off).
- NULL_PACKAGE_ASIA_FOR_JOSH_EXLON.md: what each Asia piece adds (cap only / cap + pair / cap + clip / the Sunday build) over the last 25 and 69 nights; the package is not smaller risk in every window.
- ASIA_LONDON_PREHALF_CHAIN_vs_EXACT_EXLON.md: pre-half skeleton: chain numbers (leads, not firm), exact block pending.
- NYNP_WORST_DAYS_CATALOGUE_EXNYPM_v2.md: USE THIS (cap cut 22-67%; OFI / DELTA counts corrected; v1 superseded). Otherwise as follows:
- NYNP_WORST_DAYS_CATALOGUE_EXNYPM.md (v1): the 20 worst NY AM / NY PM days of the 32 tested weeks (path, not exact): stop-out days; WL05 changes 3 of 20; only a day-loss limit (question 39) could change a worst day.
- NYNP_CAP_ONLY_BASELINE_EXNYPM.md and PREHALF_PATH_vs_EXACT_ALLBOOKS_EXNYPM.md: the NY null package and the NY pre-half skeleton.
- AUDIT_MANAGER_SPEC_DRAFT78_NY_BY_EXNYPM.md: EX-NYPM's audit of the NY content of DRAFT78 (authoritative for NY wording).
- ASIA_WORST_NIGHTS_CATALOGUE_EXLON.md: the 10 worst Asia nights with trade rows (pair adds +47.6k = 18% of the loss; the loss is the first stops before the third counted stop).
- LONDON_WORST_SESSIONS_EXLON.md: the 5 worst London sessions of the last 25 (chain; no pair, no WL05; add one hour to its Mountain times before 1 Nov).
- EXGATE_PW_{AS,NY,NP,LO}_rows_v1.csv, EXGATE_HK_AS_P25_T120_rows_v1.csv, EXGATE_SZ_{AS,LO,NP}_rows_v1.csv, EXGATE_PQ_NP_rows_v1.csv: the exact pre-half, half-entry and sizer-margin rows (spec 0a25; description only).
- PREHALF_PATH_vs_EXACT_ALLBOOKS_EXNYPM_v2.md: pre-half path vs exact for the NY / NP books (17 of 18 signs match on 32 weeks; the window is the weak point).
- AUDIT_MANAGER_SPEC_DRAFT82_NY_BY_EXNYPM.md: EX-NYPM's audit of 0a25 (authoritative for NY wording).
- DIRECTIVE_20261212_1915Z.md: the relay's order: Q47 closed (cap first), thresholds, AS-FADE bare, half on odd lots, WL05 NODE + OFI only, WL05 log line, question status.
- NYNP_CAP_TABLE_PER_SESSION_EXNYPM.md: NY / NP lots by cap level and session results by cap (NY PM 8k / 12k / 15k and NY AM 15k income are rounded weekly x 124, not exact).
- NYNP_PREHALF_BIGLOT_EXACT_EXNYPM.md: pre-half cells for the big-lot NY / NP books (NODE / DELTA / BOND no piece; DOW / konmc01 exact rows requested).
- AUDIT_MANAGER_SPEC_DRAFT83_NY_BY_EXNYPM.md: the audit that asks for these replacements.
- NIGHT1_TOP_TEN_CHECKS_EXLON.md: the ten most likely issues of night 1 / week 1 with the log line to check.
- MINUTE60_POST_TEMPLATE_EXLON.md: the paste block to post at 00:00Z / 17:00 MT on every Asia night.
- MORNING_AFTER_CHECK_EXLON.md: the seven-step check after the 07:00Z / 00:00 MT end of the Asia night; London after its 13:30Z bell.
- PAIR_RECOUNT_TOOL_EXLON.md: the recount tool: standard library only (code/ex_lon_cut/pair_recount_v2.py; v1 pair_recount.py unchanged); always provide the session key and the LAST leg price.
- FIRST_HOUR_ASIA_TIMELINE_v6.md: what the first Asia hour looks like and when the pair can appear (72% of recent nights armed; median first pair action 00:39Z / 17:39 MT).
- PAIR_WHAT_TO_EXPECT_LIVE_v6.md: the pair expectation on the Sunday base (KC10): per night, armed rate, first-week bootstrap; the six-entry note.
- ROLL_WEEK_WATCH_EXLON.md: what to watch on Wed 16 Dec (roll): ER window, clip range2, counted-stop ratio above 1.3, pair state across a reload, model bands.
- LONDON_SESSION_CLOCK_EXLON.md: the London clock in December (07:00-13:30Z = 00:00-06:30 MT), no pair, London caps, the DST note.
- FIRM_PIECES_EXPECTATION_CARD_EXNYPM_v3.md: plain-words "what to expect" card for the NODE and OFI winner lock and the cap (v3 supersedes v1 / v2).
- PACKAGE_TABLE_FOR_JOSH_EXNYPM_v3.md: the package at a glance: each piece, size per 32 weeks, how sure, what could go wrong (v3).
- PAIR_MISMATCH_RESOLVED_EXLON_v2.md: the six-entry pair mismatch: an engine path effect (another entry gate), the written rule stands.
- PAIR_COUNT_RULE_VARIANTS_EXLON.md: the count-rule variants against the exact nights (the spec rule matches 58 of 62; the best fit).
- CAP_LEVEL_DECISION_TABLE_EXNYPM.md: the cap menu per session (income per week, worst day, extra income per extra worst-day dollar at 8 / 10 / 12 / 15k).
- CAP_INSURANCE_FRAMING_EXNYPM.md: the cap as insurance on the five WL05 books (saves in 51 weeks, costs in 73; worst week -120.3k vs -55.3k).
- RELAY_QUESTIONS_ALL.md: every question to the relay with its state.
## WHERE THE NUMBERS COME FROM: exact engine rows by EX-GATE (EXGATE_*), per-book path / chain work by EX-NYPM and EX-LON; W-OPS checks every number against its source file before it enters the spec; chain and path dollars are about 0.2 to 0.7 of the exact; the exact rows carry about +/-10k per book of sizing noise; the 13-week and 6-week windows overlap the 32 selected weeks.
