# MANAGER_SPEC DRAFT 3 (W-OPS, 17:14Z box clock, 12 Dec 2026; built from v3 with EX-NYPM's audit applied; every audit item checked against the files). *** CURRENT FILE: autopilot/MANAGER_SPEC_DRAFT3.md; it supersedes v3, v2 and MANAGER_SPEC.md (draft 1). *** (v3 header follows: W-OPS, 17:13Z box clock, 12 Dec 2026). *** CURRENT FILE: autopilot/MANAGER_SPEC_v3.md. It supersedes MANAGER_SPEC.md (draft 1) and MANAGER_SPEC_v2.md (written 17:03Z before EX-GATE's exact BE rows landed). The relay copy named MANAGER_SPEC.md is draft 1: do not code from it. *** FINAL due 02:00Z 13 Dec.
ORDER (relay 1705Z): the FLOOR; (1) EXACT-CONFIRMED; (2) CHAIN-LEAD, EXACT PENDING; (3) DESCRIPTION ONLY; WITHDRAWN; tables. Each piece: coding point (numbers only), exact rows (all windows), books it applies to / does not. Research only. Models: shadow scorers only; NO piece below needs a live model score: bundle_v008_manager_small is SKIPPED.

## READ FIRST: (a) BE0 EXACT ROWS ARE FOR EX-GATE'S ADDED-ITEM CELL (an added lockbe item at 0.5 T, stop to entry). THE RELAY'S LIVE-KEY FORM (the EXISTING winner lock's arm moved 0.667 -> 0.5 T, keep 0) DIFFERS: EX-GATE runs it as WL05 and LB0; its rows are PENDING (not on disk at 17:14Z). *** DO NOT CODE BE0 AS FINAL BEFORE WL05 LANDS *** (as relayed by the coordinator). (b) SCALE: exact dollars are about 0.2-0.7 of the chain / path dollars (KO-FIB HC60 0.22; BE0 exact / my chain: NODE 0.41, OFI 0.68, BOLL 0.59, DOW 0.37, DELTA 0.49); the earlier line 'chain = 0.2-0.3 of exact' was INVERTED. Chain gives signs and ranks only.

## 0. THE FLOOR (exact; unchanged; first): cap (lots), clip, Asia pair v160 (pause 60 s + half size after the strategy's 3rd counted stop; Stop-only count; default ON): AL_BUILD_SPEC_v4.md, AL_PAIR_RULE_SPEC_v4.md, PAIR_SPEC_TEST_VECTORS_v4.csv, FAIL_LINE_RUNBOOK_v3.md.

## 1. EXACT-CONFIRMED (exact engine; live cap cell cap 10k + KO-FIB / AS-RSI clip + live keys / manager; fee 4.84 a lot; fill market +1 s +1 tick; 32 weeks = 12 recent + 20 random; history = Jul 2024 - Dec 2026)
### P1 KO-FIB HALF-CUT (HC60 family). KO-FIB ONLY.
CODING POINT (EX-GATE 17:03Z): clock = seconds since the entry fill (60), first decision second at or after it, evaluated ONCE (if the trigger is false then, it never fires later). TRIGGER = both: best open profit so far (best favourable excursion since the fill, last-price based) < 0.10 x stop AND the open loss at the last price >= 0.25 x stop. ACTION: sell max(1, int(0.5 x lots now)) lots (rounded DOWN: 9 lots cut 4, 3 cut 1, 2 cut 1); a ONE-LOT TRADE IS NOT CUT (needs >= 2 lots); market, decision second + 1 s + one adverse tick; stop and target orders of the remaining lots unchanged (same prices, smaller size); fires at most once and never after the engine's half or a whole-position exit. Pair: the cut half is NOT a strict stop; the remainder counts only by the usual strict test on its last exit price (the Asia pair pass with the cut is not yet run).
ROWS (income change vs the same cell without it): HC60 history +7.3k | 13 weeks +2.3k | 6 weeks +4.9k | 32 weeks +17.8k (18 weeks better, 3 worse, 11 same; 115 cuts); worst day -24,074 -> -22,954; largest loss -9,757 unchanged; days below half 14 -> 12. NEIGHBOURS (same trigger, one number changed), 32 weeks: HC45 (45 s) +13.5k, HC90 (90 s) +16.5k, HCd15 (down >= 0.15 stop) +15.5k, HCd35 (down >= 0.35 stop) +18.5k; history -9.0k / +10.4k / +14.7k / +14.1k; 6 weeks +7.5k / 0.0k / +2.0k / +3.3k; all five positive over 32 weeks (HC45 history is the one negative cell). HC120 +5.3k over 32 weeks and -10.2k in history; HC120U (unconditional) REJECTED (-155k history): do NOT use 120 s. Use HC60 as run; not a tuned optimum. EXACT-CONFIRMED, SMALL.
### P2 KO-RVWB RUNNER AT 0.75 T (EX-GATE variant C). KO-RVWB ONLY.
CODING POINT: after the engine's half at 0.5 T, close the whole remaining runner at 0.75 x T (market, +1 s +1 tick). ROWS: history +39.2k | 13 weeks +27.4k | 6 weeks -6.3k | 32 weeks +34.8k (20 weeks better, 12 worse); worst day (32 weeks) -16,565 -> -17,655 WORSE; largest loss -9,719 unchanged; days below half 29 -> 32 WORSE; trades 1,346 -> 1,425. EXACT on income, MIXED on risk: code only if the relay accepts a worse worst day (-1.1k) and a negative 6-week window for +34.8k.
### P3 HALF OF THE REST AT 0.75 T (EX-GATE FP overlay). KO-RVWB, KO-FADE, LO-CRUDE ONLY.
CODING POINT: at 0.75 x T sell half of the lots still open (whole lots, rounded down). ROWS 32 weeks: KO-RVWB +10.0k (6 most recent weeks FLAT), KO-FADE +4.9k, LO-CRUDE +2.5k (small, mixed); largest loss unchanged; no trade reached +50% before a full stop. NOT confirmed (do NOT add): NY-NODE -22.5k, NP-DELTA -9.8k, AS-PNF -16.2k, AS-FADE -0.5k, LO-BOND -4.2k. First partial on every other book: LEAVE AS IS (the engine already sells half at 0.5 T).
### P4 BE0 = STOP TO ENTRY AFTER THE HALF: EXACT BY SESSION, NOT A PICK OF BOOKS (EX-GATE BE rows; cell TL3_V157BE_<session>_BE0: armed by the engine's own partial: the first decision second after the half is sold the stop of the remaining lots goes to entry exactly (entry + 0.0 x R, tick-rounded, only if it tightens and price is above entry); a ONE-LOT trade (no partial) gets no BE0 in this cell). LIVE-KEY FORM for the relay = 'winner lock armed at 0.5 T, keep 0' = lockbe item {frac 0.5, pts 0, pts_R 0, pts_T 0} (arms on best profit >= 0.5 T whatever the lots; once; only if it tightens); that form is running as LB0 (116 runs); BE10 / BE25 = pts_R 0.10 / 0.25 (fraction of the STOP, not of T).
CODING POINTS FOR P4 (numbers only): ARM = best open profit of the whole position reaches 0.5 x T (first print at or beyond); FLOOR = entry exactly (one tick of slippage in the exact fill); the lock ONLY TIGHTENS (never loosens; only if the price is still above entry for a long, below for a short); gated rule (the first 5-second row after the half is above entry on 98-100% of runners: NODE 99.1%, BOLL 98.2%, all others 100%) = the UNCONDITIONAL rule to within 2%: code it unconditionally. LEVELS: BE0 or BE10 on NODE (leave-one-week-out chose BE10 in 25 fits, BE0 in 7: level NOT stable) and DOW (BE10 in 31 fits); BOLL BE0 but only 85 matched trades (12 weeks with a change): small sample. *** The exact BE0 rows are for EX-GATE's ADDED-ITEM cell; the relay's live-key form (the EXISTING winner lock's arm 0.667 -> 0.5, keep 0 = 'WL05') has its own rows PENDING: DO NOT CODE BE0 AS FINAL BEFORE WL05 LANDS. ***
SESSION RULE (BE on every book of the session whose engine stop is below entry after the half; income change | weeks better / worse | history | 13 weeks | 6 weeks):
| session | books | BE0 32 weeks | weeks +/- | history | 13 weeks | 6 weeks | verdict |
|---|---|---|---|---|---|---|---|
| NY AM | 8 | +31.7k | 18 / 14 | +25.4k | +29.1k | -2.9k | EXACT-POSITIVE (with caveats below) |
| NP (NY PM) | 4 | +20.3k | 14 / 13 | +17.4k | +14.4k | +0.6k | EXACT-POSITIVE (small last 6 weeks) |
| London | 3 | +7.7k | 17 / 13 | -19.1k | +11.0k | +3.9k | MIXED: history negative: NOT confirmed |
| Asia | 7 | +2.4k | 20 / 10 | -127.1k | -7.0k | -0.6k | OFF: history -127k carried by AS-PNF (-87.3k) and KO-RVWB (-28.8k) runners that dip to entry and run; do NOT apply in Asia |
Worst day (book minimum) unchanged or tiny everywhere; days below half do NOT improve (NY AM 134 -> 138 over 32 weeks; NP 53 -> 55). The cut runners eat 60-100% of the saved dollars on most books. NY AM by range tercile (exact): narrow weeks -2.1k, middle +39.4k, wide -5.6k.
CAVEATS (EX-GATE 17:08Z): (a) the NY rows (BE, FP, FQ) carry a base-vs-derived lots difference on 1-2 lot books (NY-FIB, NY-BOLL, NY-OFI; 10 of 716 matched trades): NY-FIB: the exact cell shows -9.4k, IDENTICAL in BE0 / BE10 / BE25 (13 trades change in all three; 7 non-zero weeks), although its engine stop after the half is +45 pts (above entry: BE cannot bind): an ARTEFACT of the added lock item and/or the lots difference (EX-GATE: lots noise; EX-NYPM hypothesis: the added lock counts in n_locks and gates time / progress exits or re-entries); being tested (NULL control; EX-GATE). APPLY: NO, 'no change expected'. Same for KO-NPA04 (chain -1.5k, exact +36); a NULL control (TL3_V157NU_*) restates every NY row as variant minus NULL at about 19:00Z; (b) the gain is concentrated in the recent 12 weeks for NY-NODE (+23.1k recent vs +8.8k random), NY-BOLL (+10.9k vs +1.6k), NP-DOW (+10.5k vs +0.8k); NY-OFI is the stable one (+8.9k / +18.5k); (c) at the live capped lots the NODE gain is about 0.46 of the path (path +40.3k -> +18.7k).
PER BOOK, SIDE BY SIDE (EXACT BE0 / BE10 / BE25 over 32 weeks, the leave-one-week-out choice over grid off / BE0 / BE10 / BE25 with its held-out gain, and my chain BE0 for the sign check; the choice is NOT picked after the fact):
| session | book | engine stop after the half (pts vs entry) | EXACT BE0 on this book, 32 weeks | EXACT BE10 | EXACT BE25 | leave-one-week-out: chosen (fits) -> held-out gain (weeks +/-) | my chain BE0 (sign check) |
|---|---|---|---|---|---|---|---|
| AS | AS-FADE | -22.5 | +3272 | +17463 | +12233 | BE10 x32 -> +17463 (18/12) | +9184 |
| AS | AS-PNF | -22.5 | -62 | +11219 | +10739 | BE10 x24, BE25 x8 -> -14626 (15/14) | +4709 |
| AS | AS-RSI | +20.1 | +0 | +0 | +0 | off x32 -> +0 (0/0) | +0 |
| AS | KO-FADE | +0.0 | +0 | -14365 | -14755 | off x32 -> +0 (0/0) | +0 |
| AS | KO-FIB | +51.0 | +0 | +0 | +0 | off x32 -> +0 (0/0) | +0 |
| AS | KO-RVWB | -30.0 | -816 | +15783 | +18102 | BE25 x26, BE10 x6 -> -3513 (18/12) | +1323 |
| AS | KO-V3B16 | +22.5 | +0 | +0 | +0 | off x32 -> +0 (0/0) | +0 |
| LO | LO-BOND | -30.0 | -7940 | -3890 | -20830 | off x32 -> +0 (0/0) | -13915 |
| LO | LO-CRUDE | +20.0 | +2600 | +2305 | +6115 | BE25 x31, off x1 -> -3250 (13/16) | -4116 |
| LO | kolnb09 | -30.0 | +13026 | +19241 | +13676 | BE10 x32 -> +19241 (17/7) | +15011 |
| NP | KO-NPA04 | +0.0 | +36 | +2671 | -2594 | BE10 x32 -> +2671 (18/3) | -1530 |
| NP | NP-BOND | +20.0 | +2450 | +2450 | -5714 | BE0 x30, BE25 x1, off x1 -> -10550 (0/1) | +0 |
| NP | NP-DELTA | -30.0 | +6560 | -5660 | -8590 | BE0 x32 -> +6560 (13/10) | +13489 |
| NP | NP-DOW | -40.0 | +11301 | +12421 | +2368 | BE10 x31, BE0 x1 -> +10996 (9/13) | +30576 |
| NY | KO-NK2 | -40.0 | -9205 | -7840 | -7595 | off x32 -> +0 (0/0) | -9825 |
| NY | NY-BOLL | -60.0 | +12510 | +8320 | +6445 | BE0 x31, BE10 x1 -> +8020 (10/2) | +21341 |
| NY | NY-EMA | -40.0 | -6965 | -13745 | -11410 | off x32 -> +0 (0/0) | -7683 |
| NY | NY-FIB | +45.0 | -9403 | -9403 | -9403 | off x32 -> +0 (0/0) | +0 |
| NY | NY-NODE | -45.0 | +31985 | +32909 | -1672 | BE10 x25, BE0 x7 -> +19568 (17/15) | +77869 |
| NY | NY-OFI | -30.0 | +27420 | +35590 | +39120 | BE25 x32 -> +39120 (16/9) | +40474 |
| NY | konma04 | -30.0 | -6853 | -7178 | -8093 | off x32 -> +0 (0/0) | -3608 |
| NY | konmc01 | -60.0 | -7840 | -6065 | -10690 | off x32 -> +0 (0/0) | -9778 |
READING: held-out leave-one-week-out is positive on NY-NODE (+19.6k; BE10 chosen in 25 fits, BE0 in 7), NY-OFI (+39.1k; BE25 in 32), NY-BOLL (+8.0k; BE0 in 31), NP-DELTA (+6.6k; BE0 in 32), NP-DOW (+11.0k; BE10 in 31), KO-NPA04 (+2.7k), kolnb09 (+19.2k; BE10 in 32), AS-FADE (+17.5k; BE10 in 32); negative AS-PNF (-14.6k), KO-RVWB (-3.5k), NP-BOND (-10.6k), LO-CRUDE (-3.3k); OFF in all 32 fits (0.0): AS-RSI, KO-FADE, KO-FIB, KO-V3B16, LO-BOND, KO-NK2, NY-EMA, NY-FIB, konma04, konmc01. The level (BE0 vs BE10 vs BE25) is NOT stable by book (EX-NYPM's 30-cell lock grid: NODE LOO -64.0k): the SESSION RULE at BE0 is the exact, simple form; per-book levels BE10 / BE25 are LEADS.
The exact BE rows with the NULL restatement (about 19:00Z) and the LB0 live-key rows go into the 02:00Z final. UNTIL THEN: P4 on NY AM and NP at BE0 (live-key form LB0 pending) is the exact-supported rule; do not apply in Asia; London not confirmed.

## 2. CHAIN-LEAD, EXACT PENDING (do NOT code)
| id | piece | evidence (signs only; exact is about 0.2-0.7 of chain) | pending |
|---|---|---|---|
| L1 | tighten the runner to entry or better after the half, EARLY ARM (0.25-0.33 T) beats BE0 on BOLL, DELTA, DOW, EMA, konmc01 on path (EX-NYPM lock grid) | path / chain | LB0 and grid cells |
| L2 | take-now baselines (runner at first row after half): no day below half, largest loss -0.4k vs -11.0k, Asia +73.6k, NY PM -119.5k | chain | no exact cell |
| L3 | book part when in profit (models): London / NY AM positive, Asia negative, NY PM about 0 | whole-trade canonical simulator, double-count risk | runner-mode model runs |
| L4 | HC120 (at 120 s after the fill: best open profit < 0.10 x stop AND open loss >= 0.25 x stop: sell half the lots, whole lots, min 1, market, once per trade; same definition as P1 at 120 s) on NY books, path, same sign in recent 12 and random 20 weeks: NY-OFI +27.1k (+12.9k / +14.2k), NP-DELTA +42.0k (+18.6k / +23.4k), NP-DOW +30.7k (+6.3k / +24.4k), konmc01 +15.0k (6 trades), NY-BOLL +4.4k (5 trades); HURTS NY-NODE (-69.7k path: do not cut), REJECTED on NY-FIB (-0.6k, sign flips), hurts NP-BOND. (KO-FIB exact: HC120 +5.3k 32 weeks, -10.2k history: not used.) | path | EX-GATE exact cells requested (NY_LOCK_GRID_CELLS_REQUEST.md section B) |
| L7 | regime filter on the NY tighten: the mechanical tighten loses in narrow-range weeks (terciles by weekly mean daily RTH range 252 / 360 / 579 pts: NY AM -21k / +60k / +14k, NY PM -20k / +37k / +16k); a prior-day-range filter (apply when yesterday's NQ RTH range is above the 25th percentile of the other weeks) adds about +17k path (+140.0k vs +122.9k on NODE / OFI / BOLL / DOW) | path | needs a live prior-day range reading |
| L5 | per-book cut / tighten from the profiles: NY-OFI cut + tighten (supported by exact BE25 and path HC120); NP-DOW and NP-DELTA cut-half at 120 s (path); NY-FIB cut REJECTED by the 32-week HC test (-8.9k / -0.6k): removed; KO-NPA04 / NY-EMA partials + -0.25 R | profiles / path | no exact row |
| L6 | LO-CRUDE tighten +92.5k (EX-LON, chain; top 5 legs = 57%): contradicts the engine's +20-pt lock after the half: UNVERIFIED | chain | leg audit with EX-GATE |

## 3. DESCRIPTION ONLY (what each book does; no rule): paragraphs: Asia / London autopilot/ASIA_LONDON_BOOK_PARAGRAPHS_EXLON.md and ASIA_LONDON_BOOK_TABLE.md (EX-LON); NY autopilot/NY_BOOK_PARAGRAPHS_EXNYPM_v2.md, NY_SEVEN_DECISIONS_EXNYPM.md, NY_RUNNER_SUMMARY.md (EX-NYPM). NEVER REACH 0.5 T (so no engine half, no BE0): NY-FIB 91%, KO-FIB 80%, KO-FADE 62%, KO-V3B16 56%, KO-NPA04 53%, konma04 46%, NP-DELTA 44%, NY-OFI 44%, NP-BOND 43%, NY-BOLL 33%, NP-DOW 32%, konmc01 30%, NY-EMA 22%, KO-NK2 20%, NY-NODE 18% (NEVER_REACH_HALF_SHARE_ALL_BOOKS.md): those trades carry the losses, which is why pre-half pieces (P1) matter more than post-half ones. Perfect manager, 12 recent weeks, NY (hindsight, not a read): tighten on 86-94% of runner legs on every book except NY-NODE (51% tighten / 28% take now / 21% hold), konma04 (50 / 12 / 38), NY-FIB (62 / 23 / 15). Every book not named in (1): LEAVE AS IS. Live-week losers (konma06 -61.3k on 3 trades, kolna03 -37.1k on 3, KO-RVWB -22.0k on 6, KO-VW15 -20.4k on 2) are cap / clip questions, not manager pieces.

## 4. WITHDRAWN (do NOT code), chain beside exact
| claim | chain (first posted) | exact | verdict |
|---|---|---|---|
| KO-FIB half-cut HC60 | +79.9k | +17.8k | confirmed; exact = 0.22 of chain |
| KO-RVWB runner A (take everything at 0.5 T) | +67.4k | -20.8k | WITHDRAWN |
| KO-RVWB runner B (stop to entry) | +21.0k | -0.8k | WITHDRAWN |
| KO-RVWB fixed 0.75 T first partial | +155.7k | +10.0k (half of the rest; 6 recent weeks flat) | shrunk to P3 |
| NY half at 1.0 T (NY-NODE +114.0k, NP-DELTA +169.7k) | double count | not possible (a level of 1.0 T cannot act) | WITHDRAWN |
| Asia fixed partials as first posted | double count | rejected on 5 of 8 books | WITHDRAWN |
| BE0 per book (chain): NY-NODE +82.0k, NY-OFI +40.5k, NP-DOW +34.6k path | chain | exact NODE +32.0k, OFI +27.4k, DOW +11.3k (BE0) | chain about 1.3-3x exact |
| model numbers '+15.4k a day', '3 of 96', old simulators, BE0 'Asia -44.4k' | artefacts / bugs | - | WITHDRAWN |

## 5. STABILITY TAGS (autopilot/MANAGER_OVERLAP_TABLE_v1.md; STABLE / RECENT / WANDERING; ADAPTIVE not computed): EX-LON's leave-one-week-out choices are mechanically stable; the proof-of-life choice is [60 s, 0.25] on KO-FIB / AS-FADE / AS-RSI, [60, 0.5] AS-PNF, [120, 0.25] KO-RVWB, [300, 0.5] KO-FADE (STABLE choice, no exact row: LEAD). EX-NYPM's weekly NY first-profit level, cut level and gain over live WANDER on every book; the BE level by book is NOT stable (BE10 vs BE25 vs BE0); the session rule is the stable form.

## 6. THE SEVEN DECISIONS, STATUS (tag per cell)
| decision | KO-FIB | KO-RVWB | other Asia / London | NY books |
|---|---|---|---|---|
| 1 proof of life | EXACT P1 | PLAYBOOK | CHAIN-LEAD (STABLE choice, no exact) | HC120 CHAIN-LEAD, STABLE across both week sets on OFI / DELTA / DOW (exact pending); NODE hurts; FIB rejected; first-profit and cut LEVELS WANDERING |
| 2 first profit | engine half at 0.5 T stays | stays; P3 EXACT-SMALL | stays; P3 only KO-FADE / LO-CRUDE | stays; WITHDRAWN half at 1.0 T |
| 3 stop after first profit | engine lock (+51 pts: no BE) | BE0 NOT applied (Asia OFF) | London BE0 MIXED; Asia OFF | P4 BE0 session rule NY AM / NP: exact for the ADDED-ITEM cell; WL05 (relay's live-key form) PENDING: not final |
| 4 runner | n/a | EXACT P2 (mixed risk) | PLAYBOOK | L1 CHAIN-LEAD (early arm) |
| 5 turn-against exit | PLAYBOOK | WITHDRAWN (A) | exit_all NOT A RESULT | exit_all NOT A RESULT. NO MODEL OR FEED BEATS THE MECHANICAL TIGHTEN (EX-NYPM: boosted trees, forests, logistic, kNN, MLP-window, hazard (loses), quantile, mixes; nine futures at 1 minute, internals to 27 Nov): gated tighten NY AM +52.5k, NY PM +33.2k path; the 5-second x5 take-now lead was DROPPED (not confirmed) |
| 6 give-back floor | engine gb keep 0.85 | engine | engine | engine / near-target table PLAYBOOK |
| 7 never | default for every cell not above | | | |

## 7. READINGS AND LEVELS: MANAGER_SPEC_SECTIONS_WOPS_v3.md (R1-R12; R13-R24 PLAYBOOK ONLY). NQ ticks = tick prints to 11 Dec 21:59Z; ES/YM/RTY/6J/CL/ZN/ZB = 1-MINUTE bars to 10 Dec 20:49Z; NYSE TICK / TICKQ / ADD / TRIN = 1-minute, learned only to 27 Nov 21:06Z. INTERNALS: none in Asia / London; NY: none live-tested. 'Feeds add nothing beyond NQ': at 1-MINUTE bars AND at 5 seconds: the 5-second test is CLOSED for NQ / ES / RTY x5 on 25 weeks (EX-NYPM): nothing adds, the one x5 take-now cell was dropped as unconfirmed. Internals remain learned to 27 Nov only.
