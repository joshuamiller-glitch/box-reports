# MANAGER_SPEC.md DRAFT 1 (W-OPS, 12 Dec 2026, 16:05Z; written once; changes go to MANAGER_SPEC_v2.md). FINAL due 02:00Z 13 Dec.
RULE OF THIS FILE: a rule is a SETTING only if it is EXACT-CONFIRMED (exact engine rows, EXGATE_FQ_OVERLAY_ROWS_v1.csv). Everything else is tagged CHAIN-LEAD (his chain simulator or the canonical policy simulator: signs and ranks only, chain dollars are about 0.2-0.3 of exact), PLAYBOOK (a described rule, no dollar test) or WITHDRAWN (do not code). Row-level model scores (AUC/F1/"+15.4k a day") are flattered and superseded. Models are SHADOW SCORERS ONLY (they change no order). Companion files: MODEL_TABLE_1600Z_CANONICAL.md, POLICY_SIM_CANONICAL.md, MANAGER_SPEC_SECTIONS_WOPS_v3.md (decisions, glossary, feeds, log lines), MANAGER_WEEKS_TABLE_v1.md (32 weeks).

## 1. THE FLOOR (exact; unchanged by anything below)
Cap (lots), clip, and the Asia pair v160 (relay-coded: pause 60 s + half size after the strategy's 3rd counted stop; Stop-only count; default ON): specs AL_BUILD_SPEC_v4.md, AL_PAIR_RULE_SPEC_v4.md, PAIR_SPEC_TEST_VECTORS_v4.csv. The manager pieces below sit on top of this floor; they are small next to it.

## 2. EXACT-CONFIRMED MANAGER PIECES (exact engine, 32 weeks, rows EXGATE_FQ_OVERLAY_ROWS_v1.csv; lots capped at 16, engine lock/partial rules in, fill = market +1 s +1 tick)
| piece | exact change vs base, 32 weeks | worst day | largest loss | days below half | windows / weeks | status |
|---|---|---|---|---|---|---|
| KO-FIB half-cut at 60 s (HC60: at 60 s after fill, if the trade is not yet in favour by the proof-of-life amount, close half the lots at the next print +1 tick; settings on the profile KO-FIB / EX-LON HC60 rows) | +17.75k (income 3.6k -> 21.4k); 13 weeks +2.3k; 6 weeks +4.9k; history (603 days) +7.3k | -24,074 -> -22,954 | -9,757 unchanged | 14 -> 12 | positive in all four windows; 18 weeks up, 3 down (of 32) | EXACT-CONFIRMED, SMALL. Settings = the HC60 variant exactly as run (do not re-tune) |
| KO-RVWB runner target at 0.75 T (variant RC: the runner leg targets 0.75 T instead of T; the engine's own half-sale at 0.5 T stays) | +34.75k over 32 weeks (income 128.8k -> 163.6k) | -16,565 -> -17,655 (WORSE) | -9,719 unchanged | 29 -> 32 (WORSE) | 20 weeks up, 12 down; 6 weeks -6.3k (WORSE); 13 weeks see rows | EXACT-CONFIRMED on income, MIXED on risk: worse in the last 6 weeks, on the worst day and on days below half. Code only if the relay accepts a worse worst day (-1.1k) for +34.8k |
Not confirmed on the same rows: KO-RVWB RA (-20.8k exact; chain said +67.4k) and RB (-0.8k exact): WITHDRAWN as a gain. (Exact queue of ~1,100 overlay runs is still running: 0.75 T on the other books, 0.6 / 0.9 T; DRAFT 2 takes any that confirm.)

## 3. CHAIN-LEADS (NOT confirmed; list so the relay knows what is NOT to be coded)
| lead | source | level | status |
|---|---|---|---|
| Book part of the position when in profit helps in London and NY AM | canonical policy simulator, week 7-11 Dec, 4 + 5 EX-LON models, 3 EX-NYPM models; London +4.8k to +10.4k a day, NY AM +3.1k to +8.1k (top 0.5% / 2% thresholds) | chain / path, 5 test days, signs only | CHAIN-LEAD |
| Same booking in Asia | the same simulator: -1.8k to -7.5k a day, every model and fit | chain | evidence AGAINST: leave Asia as is |
| Same booking in NY PM | 5 of 6 cells slightly negative (-1.8k to +1.4k) | chain | no gain: leave as is |
| exit_all (full exit on a model signal) | session pattern as above but week total flips with model / threshold; single days -26k to -37k on large lots | chain | NOT A RESULT: no full-exit rule |
| KO-FIB half-cut variants longer than 60 s / other books' proof-of-life cut | EX-LON fixed-rule weeks (STEP3_FIXED_RULES_WEEKS_v2.md; open checks: double counting with the engine's partials, fill on gaps, T for books with no kept target) | chain | CHAIN-LEAD |
| NY-OFI cut + tighten; NY-FIB and NP-DOW cut only; NP-DELTA cut only (no partials); KO-NPA04 / NY-EMA partials + -0.25 R stop | MANAGER_PROFILE_<book>.md (12-week / live-week tables; small n: 1-36 live trades per book) | chain / description | CHAIN-LEAD, no exact row |
WITHDRAWN (do NOT code): NY half at +1.0 T (NY-NODE +114.0k, NP-DELTA +169.7k: double counting, the engine already sells half at 0.5 T); KO-RVWB variant A (exact -20.8k); the Asia fixed partials as first posted (double counted with the engine's half at 0.5 T; re-checked in STEP3_FIXED_RULES_WEEKS_v2.md); "+15.4k a day" model gain (label artefact); "3 of 96 +50%-to-full-stop" (duplicated column; correct live-week figure 12 of 136, 4 of 108 in-table); every dollar number from the older three policy simulators.

## 4. PER BOOK: "LEAVE AS IS" unless a row in section 2 says otherwise
Evidence base for every book not named in section 2 = no exact-confirmed change; the profiles describe behaviour (MANAGER_PROFILE_<book>.md), not a tested rule. LEAVE AS IS, with the live-week count as context (trades / live result 7-11 Dec): LO-CRUDE (8 trades, +16.6k: 5 of 8 left alone by the perfect manager), NY-NODE (36, -1.4k), KO-NPA02 (10, -13.6k), konma04 (13, +7.7k), AS-FADE (13, -8.2k), NP-DOW (7, +18.2k), NP-DELTA (11, +28.7k), NY-FIB (17, +6.7k), AS-PNF, AS-RSI, KO-FADE, NY-BOLL, NY-EMA and all others. Large live-week losers (konma06 -61.3k on 3 trades, kolna03 -37.1k on 3, KO-RVWB -22.0k on 6, KO-VW15 -20.4k on 2) are cap / clip questions (section 1), not manager rules: n is 2-6. Books with a profile + chain-lead (section 3): NY-OFI, NY-FIB, NP-DOW, NP-DELTA, KO-NPA04, NY-EMA stay as is until an exact row exists. Settings for Sunday, where one is ever needed, come from the 180 current-mix trades, not the 252.

## 5. THE SEVEN DECISIONS, status per decision and book group (tag = EXACT / CHAIN-LEAD / PLAYBOOK / WITHDRAWN; stability tag STABLE / RECENT / ADAPTIVE = overlap table, NOT YET COMPUTED: EX-LON's per-week setting csvs landed at 16:00Z (EXLON_WEEKS_FIXED_SETTINGS_LONG.csv, EXLON_WEEKS_SETTINGS_LONG.csv); the first overlap table arrives with draft 2; until then every cell reads "stability: not yet tagged")
| decision | KO-FIB | KO-RVWB | other Asia / London books | NY books (NODE, FIB, DELTA, DOW, OFI, ...) |
|---|---|---|---|---|
| 1 proof of life (cut or tighten if not in favour by s1) | EXACT: HC60 half-cut (+17.8k, small) | PLAYBOOK | CHAIN-LEAD (EX-LON POL rows, open checks); leave as is | CHAIN-LEAD (profiles); leave as is |
| 2 first profit (book n1 at level L1) | engine's own half at 0.5 T stays | engine's own half at 0.5 T stays | WITHDRAWN: fixed partials as first posted | WITHDRAWN: half at +1.0 T; engine already half at 0.5 T |
| 3 stop after first profit (move to entry / -x R) | PLAYBOOK | PLAYBOOK | PLAYBOOK (engine "Stop" exits already positive on several books: likely redundant) | KO-NPA04 / NY-EMA -0.25 R stop: CHAIN-LEAD |
| 4 runner | n/a | EXACT (income) / MIXED (risk): RC target 0.75 T | PLAYBOOK | PLAYBOOK |
| 5 turn-against exit | PLAYBOOK | RA: WITHDRAWN | exit_all: NOT A RESULT | exit_all NY PM negative; NY AM mixed: NOT A RESULT |
| 6 give-back floor | PLAYBOOK | PLAYBOOK | PLAYBOOK | PLAYBOOK (near-target give-back table: T-NEAR-ZONE, not exact) |
| 7 never (do nothing; log) | default for every cell not above | | | |
Models (shadow scorers, M1 = 0): book-part signal in London and NY AM = CHAIN-LEAD, in Asia = against, NY PM = no gain; no model changes any order in v008.

## 6. READINGS GLOSSARY, WITH LEVEL (full definitions R1-R12: MANAGER_SPEC_SECTIONS_WOPS_v3.md section 3; R13-R24 are PLAYBOOK ONLY)
Level of each reading as live: NQ ticks (R1-R5: delta, delta ratio, move, pace, absorption) = tick prints, aggressor side and size, to 11 Dec 21:59Z; ES / YM / RTY / 6J / CL / ZN / ZB (R7-R9) = 1-MINUTE bars, last COMPLETED minute, to 10 Dec 20:49Z; NYSE TICK / TICKQ / ADD / TRIN (R10-R11) = 1-minute, US cash hours only, LEARNED ONLY TO 27 NOV 21:06Z. INTERNALS: NONE in Asia / London; NY: described on the 27 Nov history only, no live-week test (relay question 32 asks for the missing days). "Feeds add nothing beyond NQ's own move" was measured on 1-MINUTE BARS only; the 5-second / tick test is running and NOT closed. Sidecar score R12 = the last 30-s row at or before T.

## 7. SHADOW LOG (nothing changes an order): the first-night manager log lines of MANAGER_SPEC_SECTIONS_WOPS_v3.md (proposed) remain; bundle_v008_manager_small (not yet built; freeze line 02:00Z 13 Dec: post name, file count, bytes, SHA-256 of SHA256SUMS; every input gets a definition, a parity case and a test vector).
