# RELAY INDEX (W-OPS, 12 Dec 2026; research only): every top-level file the relay should read, in order of importance
Times are the file modification times on the lead box (UTC). The relay cannot open folders or .csv / .json: Josh moves the bundle himself (/mnt/l2/l2vast/_bundles/bundle_v005_small is the install; v002-v004 are reference). Owner: W-OPS = the box analyst; EX-LON = Asia / London; EX-NYPM = NY.

## THREE READING ORDERS
(a) BUILD THE PLAIN RULES (cap, S3 smaller entry after a loss, T1 sell half, T2 stop to entry, the asymmetric cap): BUILD_ALL.md (first) -> AL_BUILD_SPEC.md -> NY_BUILD_SPEC.md -> SIZE_RULES_SPEC.md (section 9 and the CHECK block) -> R1_FINAL_TABLE.md -> R1_HARM_PAGE.md -> KO_FIB_PAGE.md -> R1_CAP_DIAL.md -> RELAY_FINAL_PACKAGE.md (block U8) -> EXLON_DESIGN_CANDIDATE_V3.md / SIDECAR_NY_FINAL_SHEET.md for the candidates.
(b) BUILD THE SIDECAR AND INSTALL: SIDECAR_SAMPLE.md (parse it) -> RELAY_BUNDLE_SPEC.md (section 0, 0.6, 14, 15) -> SMALL_FEATURE_BOOK.md -> SMALL_BUNDLE_BRACKET_CHECK.md (answer its questions) -> SMALL_PARITY_CASES.md + AL_SMALL_PARITY_CASES.md + NY_SMALL_PARITY_CASES.md (+ _AB) -> INSTALL_REHEARSAL_NOTES.md -> INSTALL_KIT_LIST.md -> SHADOW_LOG_SPEC.md + NY_SHADOW_LOG_FIELDS.md -> ROLL_WEEK_PROCEDURE.md -> RETRAIN_PLAN.md -> M1_SIDECAR_SPEC.md (only if M1 is to run).
(c) WHAT TO TELL JOSH: NY_ONE_PAGE_FOR_JOSH.md -> R1_CAP_DIAL.md (the dial) -> R1_HARM_PAGE.md (where it hurts) -> R1_FINAL_TABLE.md (one table) -> MODEL_STATUS.md -> THE HONEST ONE-LINER: the cap is the lever (every cap trades income for the worst day at about the bare book's own rate); the asymmetric day-state cap (12k, tightened to 6k after a -20k day) is the one piece above the cap-only frontier on the tape and in the bootstrap on the worst day only, and it costs the KO-FIB runners; the chain pieces are inside the noise; the live window (17 days, three days carry it) confirms none; no model band is proven (M1 is a KO-FIB bet: -521k / -68k / +76k / +157k by half-year).

## THE FILES (in order of importance)
| # | file | owner | what it is | one-line verdict | last written (UTC) |
|---|---|---|---|---|---|
| 0 | BUILD_ALL.md | W-OPS | THE WHOLE-BOOK DESIGN IN ONE FILE: order of operations, the day-state form, the runner line, S3 / T1 / T2, M1 shadow, the roll rule, and where W-OPS / EX-LON / EX-NYPM differ | Read first for 'what to build' | 12 Dec 03:23Z |
| 0b | R1_BY_MONTH.md | W-OPS | Equal-income delta by calendar month (13 months) for each headline piece + the plain fast-market clip in the whole-book engine on three windows | Month by month the pieces are lumpy, not decaying; the clip holds on tape and after selection | 12 Dec 03:29Z |
| 1 | R1_FINAL_TABLE.md | W-OPS | ONE PAGE: bare / cap / R1-core / T2 AM / R1-full / asymmetric cap alone / V3 + R1' on tape, after selection, live; equal-income deltas | The cap is the lever; the asymmetric day-state cap is above the frontier on the tape; R1-core on the line; live confirms nothing | 12 Dec 03:03Z |
| 2 | NY_ONE_PAGE_FOR_JOSH.md | EX-NYPM | NY in plain words for Josh | Read first for the NY side | 12 Dec 03:13Z |
| 3 | R1_CAP_DIAL.md | W-OPS | The dial: asymmetric cap base 8k to 21.6k (low leg half): objective columns first, income last, tape / after selection / live | Pick the level; 12k / 6k keeps the income of a flat 10k with a worst day -141k vs -207k | 12 Dec 03:13Z |
| 4 | R1_HARM_PAGE.md | W-OPS | Where each headline design does harm against the cap-only 10k book (days, books, sessions, hours, tightened entries) | The asymmetric cap hurts Asia and the KO-FIB runners (-135k); V3 + R1' and R1-core cost 0.6-1.0M on the best days | 12 Dec 03:11Z |
| 5 | KO_FIB_PAGE.md | EX-LON | The KO-FIB runner book page | Read with the harm page: KO-FIB is where the cap, S3 / S4, M1 and the tightening all bite | 12 Dec 03:12Z |
| 6 | AL_BUILD_SPEC.md | EX-LON | Asia / London manager as a build recipe: cap, smaller entry after a loss, sell half at a third against; one optional model band | The Asia / London rules to code | 12 Dec 03:09Z |
| 7 | NY_BUILD_SPEC.md | EX-NYPM | NY build recipe: the asymmetric cap, PM step-in, T2 on three books | The NY rules to code | 12 Dec 03:06Z |
| 8 | SIZE_RULES_SPEC.md | W-OPS | Exact definitions: cap, clip, day-state cap (section 9), loss rule, order of operations, what EX-GATE must add; W-OPS CHECK block at the end | Section 9 + the CHECK block are current; the day-state HALF size is optional / shadow | 12 Dec 02:18Z |
| 9 | M1_SIDECAR_SPEC.md | W-OPS | The exact 20-second d rule (0.4 / 0.5-spare / 0.3), act = no on missing, logging, fire counts and the runner price | Shadow: the KO-FIB gain is -521k / -68k / +76k / +157k by half-year | 12 Dec 03:02Z |
| 10 | SMALL_FEATURE_BOOK.md | W-OPS | Every input of bundle_v005_small in two lines (14 / 7 / 12 inputs), book constants, ablations, outside-list inputs | THE input definitions the strategy must reproduce | 12 Dec 02:52Z |
| 11 | SIDECAR_SAMPLE.md | W-OPS | The reader test as text: manifest, 2-tree LightGBM / XGBoost-strict / CatBoost / logistic files, calibration block, 5 test rows | Parse this first: real key names and nesting | 12 Dec 02:55Z |
| 12 | RELAY_BUNDLE_SPEC.md | W-OPS | Formats and evaluation rules (section 0 wins): strict / missing / base, isotonic, mean of four, tolerances 2e-5 / 1e-5 / 1e-3 / 3e-4, roll rule, check list | The arithmetic spec | 12 Dec 02:56Z |
| 13 | SMALL_PARITY_CASES.md | W-OPS | Input-by-input parity cases with raw ingredients and scores; EX-LON's cases re-scored | Rehearse with it; do NOT feed EX-LON's minutes_to_bell | 12 Dec 03:00Z |
| 14 | AL_SMALL_PARITY_CASES.md | EX-LON | EX-LON's Asia / London parity cases (200 in the csv) | Inputs agree; his minutes_to_bell is not the bundle's tobell | 12 Dec 03:01Z |
| 15 | NY_SMALL_PARITY_CASES.md | EX-NYPM | EX-NYPM's NY parity cases | NY inputs | 12 Dec 03:01Z |
| 16 | NY_SMALL_PARITY_CASES_AB.md | EX-NYPM | The A / B variant of the NY cases | NY inputs | 12 Dec 03:02Z |
| 17 | SMALL_BUNDLE_BRACKET_CHECK.md | W-OPS | Trained constants vs the relay's table: flags NP-DOW, NP-BOND, three paces, three untrained books | Answer its questions (T for none-books, NP-DOW / NP-BOND stops, pace M) | 12 Dec 02:57Z |
| 18 | INSTALL_REHEARSAL_NOTES.md | W-OPS | Box side of the install: what moves, what not to change, start-up check, refuse-to-score, failure log lines, rollback | Short; follow the 20-minute rehearsal | 12 Dec 03:00Z |
| 19 | INSTALL_KIT_LIST.md | W-OPS | The install kit for Josh: the folder, the byte count and SHA lines, the files to copy and the order, the checks after | The box-side checklist for the Saturday 21:00Z promise | MISSING |
| 20 | RELAY_FINAL_PACKAGE.md | W-OPS | What ships as plain rules, what is shadow, the evidence columns; block U8 wins | Ship the cap (and the asymmetric day-state cap); everything else optional / shadow | 12 Dec 02:21Z |
| 21 | MODEL_STATUS.md | W-OPS | One row per model target: AUC, best use, the bar result, status | No model band proven; M1 passes only the hold-out | 12 Dec 02:18Z |
| 22 | SHADOW_LOG_SPEC.md | W-OPS | Log format for model scores and plain-rule flags from Sunday | Needed for the week-2 decisions | 12 Dec 01:37Z |
| 23 | NY_SHADOW_LOG_FIELDS.md | EX-NYPM | NY shadow log fields | NY side of the log | 12 Dec 03:13Z |
| 24 | RETRAIN_PLAN.md | W-OPS | Weekly retrain, the pass gate, the schedule, how a bundle leaves the box | Current | 12 Dec 01:57Z |
| 25 | ROLL_WEEK_PROCEDURE.md | W-OPS | What the sidecar does at a contract roll (reset windows, suppress model bands); December roll due 16-17 Dec | Before Wednesday 16 Dec evening | 12 Dec 01:20Z |
| 26 | EXLON_DESIGN_CANDIDATE_V3.md | EX-LON | EX-LON's Asia / London candidate (day cap, sell half, Shannon, loss half) | Above the frontier on the Asia / London tape; Shannon adds +55k only | 12 Dec 02:18Z |
| 27 | SIDECAR_NY_FINAL_SHEET.md | EX-NYPM | EX-NYPM's NY recommendation (R1') | Above the frontier in his windows; inside the noise on the bootstrap except the worst day | 12 Dec 03:09Z |
| 28 | EXLON_SMALL_INPUT_DEFS.md | EX-LON | EX-LON's input definitions | Use SMALL_FEATURE_BOOK.md where they differ (minutes_to_bell) | 12 Dec 03:01Z |
| 29 | NY_SMALL_FEATURE_DEFS.md | EX-NYPM | EX-NYPM's NY input definitions | Agree with the bundle for the 12 NY inputs | 12 Dec 03:06Z |

## SUPERSEDED READINGS (do not use)
1. ANY CLAIM ABOUT THE DAY-STATE HALF SIZE BEFORE 02:19Z (12 Dec): "no income cost", "+6.66M", "33.0% of days below half", "5 of 6 half-years", "level in the unselected window": they used the exit date of the trade being sized (look-ahead); the causal numbers are 33.8% below half at an income cost of 0.49M (nothing with the cap), unselected window 36.4% -> 39.1%: OPTIONAL / SHADOW (RELAY_FINAL_PACKAGE.md U8, SIZE_RULES_SPEC.md W-OPS CHECK).
2. THE RATIO 1.01 of the day cap 12k / 6k (cost on the best days / saved on the worst): causal value 1.08-1.14; the bootstrap interval 0.76-1.53 does not establish a ratio below 1.
3. EX-LON V2: replaced by EXLON_DESIGN_CANDIDATE_V3.md (day cap, sell half at -R/3, Shannon 0.04 R, loss half 5k).
4. THE PER-SESSION NY TIGHTENING as the NY recommendation: the whole-book day state (one number) beats the per-session state on 22 books (+65k vs +15k on the worst day at equal income, R1_FINAL_TABLE.md); EX-NYPM's R1' keeps a per-session state on the NY books.
5. THE 02:49Z NY DAY-STATE AUC LINE (the NY b model 0.680 with December 0.583): damaged by the empty TICK / ADD; the small NY set (12 inputs, no internals) has hold-out AUC a 0.669 / b 0.748.
6. "M1 PASSES" BEFORE 02:56Z: the first M1 table used the 46-input d model and the 23-week hold-out only; on the small d, by half-year, the KO-FIB gain is -521k / -68k / +76k / +157k: M1 is shadow-only (M1_SIDECAR_SPEC.md).
7. ALL TABLES WITH THE 46-INPUT SETS FOR SHIPPING (bundle_v003, v004): replaced by bundle_v005_small (14 / 7 / 12 inputs); the 46-input sets are reference only.
8. THE FIRST R1 TABLE OF 02:25Z: the no-target NY books rode to the session end (NY-NODE -1,047-point trades); corrected at 02:43Z (no-target books exit at their reference distance).
9. SHANNON / FILL-VWAP AS A RUNNER EXIT: not validated beyond the 19 live days (T5 below the frontier; V3's Shannon adds +55k).
10. THE LIVE WINDOW AS EVIDENCE FOR ANY PIECE: 17 days, three days carry the set's live gain; every R1 design is below the live cap-only frontier.

11. THE FIRST KO-FIB READING OF THE ASYMMETRIC CAP: the tightening costs the KO-FIB runners -135k against cap-only 10k; exempting the runner books (target >= 2 x stop: KO-FIB, KO-FADE) from the TIGHTENING fixes that cost (KO-FIB +40k) but takes the frontier gain down from +65k / +83k / +91k to +31k / +11k / +15k on the tape and below the frontier after selection: the gain and the cost come from the same KO-FIB tightening (R4_runner_exempt.py, MORNING.md).

LAST WRITTEN 03:29Z 12 Dec: NY numbers corrected for EX-NYPM's 03:28Z bracket finding (relay-bracket R1': 50% | +24.7k | +82.1k on 12 months; 65% | +66.6k | +64.5k after selection; entry 27 SIDECAR_NY_FINAL_SHEET.md quotes the old ones until he updates it); W-OPS files unaffected (BT table 25 of 25 identical to the relay table).
