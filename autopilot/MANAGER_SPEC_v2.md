# MANAGER_SPEC DRAFT 2 (W-OPS, 17:03Z box clock, 12 Dec 2026; supersedes MANAGER_SPEC.md draft 1; the relay codes from this; FINAL due 02:00Z 13 Dec; the stamp is read from date -u). ORDER: THE FLOOR, then (1) EXACT-CONFIRMED, (2) CHAIN-LEAD / EXACT PENDING, (3) DESCRIPTION ONLY, then WITHDRAWN, tables, models.
RULE: a piece is a coding point only if it is under (1). (2) is NOT to be coded; the exact rows land on the dates named. Research only; no model score is needed by any piece in (1): bundle_v008_manager_small is SKIPPED (a live model score would be needed only if a model piece survives; none does).

## 0. THE FLOOR (exact; first; unchanged): cap (lots), clip, Asia pair v160 (pause 60 s + half size after the strategy's 3rd counted stop; Stop-only count; default ON). Specs AL_BUILD_SPEC_v4.md, AL_PAIR_RULE_SPEC_v4.md, PAIR_SPEC_TEST_VECTORS_v4.csv, FAIL_LINE_RUNBOOK_v3.md. Everything below sits on top of it.

## 1. EXACT-CONFIRMED (exact engine; live cap cell Asia KC10: cap 10k + KO-FIB / AS-RSI clip + live keys / manager; fee 4.84 a lot; fill market +1 s +1 tick; 32 weeks = the 12 recent + 20 random; rows EXGATE_FQ_OVERLAY_ROWS_v1.csv / _v2.csv, EXGATE_FP_OVERLAY_ROWS_v1.csv)
| id | coding point (numbers only) | books | rows (income change vs the same cell without it) | worst day / largest loss / days below half | status |
|---|---|---|---|---|---|
| P1 KO-FIB HALF-CUT | at 60 s after the fill: if the best open profit so far < 0.10 x stop AND the open loss >= 0.25 x stop, sell HALF the lots now (whole lots, minimum 1, market). Once per trade. The remainder keeps the live exit. For the pair count: the cut half is NOT a strict stop; the remainder counts only by the usual strict test on the last exit price | KO-FIB ONLY (Asia). Not any other book | HC60: history +7.3k, 13 weeks +2.3k, 6 weeks +4.9k, 32 weeks +17.8k (18 weeks better, 3 worse, 11 same; 115 cuts over the whole run) | worst day -24,074 -> -22,954; largest loss -9,757 unchanged; days below half 14 -> 12; +50%-then-full-stop 0 | EXACT-CONFIRMED, SMALL; positive in all four windows |
| P1 NEIGHBOURS (same family, same trigger, one number changed; EXACT, all positive over 32 weeks) | HC45 (cut at 45 s), HC90 (cut at 90 s), HCd15 (down >= 0.15 stop), HCd35 (down >= 0.35 stop) | KO-FIB | 32 weeks +13.5k / +16.5k / +15.5k / +18.5k; history -9.0k (HC45, the one negative cell) / +10.4k / +14.7k / +14.1k; 6 weeks +7.5k / 0.0k / +2.0k / +3.3k | largest loss unchanged | The family is positive; HC60 is NOT a tuned optimum: HC60 / HCd35 both fine. USE HC60 (as run); do not re-tune |
| P2 KO-RVWB RUNNER AT 0.75 T (EX-GATE variant C) | after the engine's half at 0.5 T, close the whole runner at 0.75 x T (market, +1 s +1 tick) | KO-RVWB ONLY | history +39.2k, 13 weeks +27.4k, 6 weeks -6.3k, 32 weeks +34.8k (20 weeks better, 12 worse) | worst day 32 weeks -16,565 -> -17,655 (WORSE); largest loss -9,719 unchanged; days below half 29 -> 32 (WORSE); trades +79 (re-entry sooner) | EXACT on income, MIXED on risk (not free; 6 recent weeks negative). Code only if the relay accepts a worse worst day for +34.8k |
| P3 THREE SMALL 'HALF OF THE REST AT 0.75 T' (EX-GATE FP overlay: sell half of the remaining lots at 0.75 x T after the engine's half; whole lots) | at 0.75 x T sell half of the lots still open | KO-RVWB, KO-FADE, LO-CRUDE ONLY | 32 weeks KO-RVWB +10.0k (the 6 most recent weeks FLAT), KO-FADE +4.9k, LO-CRUDE +2.5k (small, mixed) | largest loss unchanged everywhere; no trade reached +50% before a full stop | EXACT-SMALL; 'leave as is' is equally defensible on LO-CRUDE |
LEAVE AS IS (first partial) ON EVERY OTHER BOOK: the engine already sells half at 0.5 T. The same P3 overlay is NOT confirmed on NY-NODE (-22.5k), NP-DELTA (-9.8k), AS-PNF (-16.2k), AS-FADE (-0.5k), LO-BOND (-4.2k): do not add it there.

## 2. CHAIN-LEAD, EXACT PENDING (do NOT code; the exact rows decide)
| id | piece | chain evidence (signs only; chain = 0.2-0.3 of exact) | exact cell / ETA |
|---|---|---|---|
| L1 BE0 (stop to entry right after the half) = 'the winner lock armed at 0.5 T with keep 0' | per-book table in section 4: positive on NY-NODE, NY-OFI, NP-DOW, NY-BOLL, kolnb09, AS-FADE, AS-PNF, NP-DELTA; negative on LO-BOND, KO-NK2, konmc01, NY-EMA, konma04; no change on the 7 books whose stop is at/above entry after the half. Runner baselines, tighten at the first row: income +119.1k (+1.9%), worst day better in every session, largest loss -1.1k vs -11.0k, days below half 0 vs 3 (autopilot/RUNNER_BE0_BY_BOOK_v3.md) | TL3_V157BE_<session>_{BE0, BE10, BE25} (348 runs): NY / NP BE0 about 18:30Z; Asia / London about 21:00Z. *** BE0 PER BOOK IS NOT PICKED AFTER THE FACT: the per-book choice = the leave-one-week-out choice and the session rule from the exact cells; they go into the final at 02:00Z *** |
| L2 take-now baselines | take the runner at the first row after the half: income -0.2%, no day below half, largest loss -0.4k vs -11.0k; Asia +73.6k, London +19.2k, NY AM +12.7k, NY PM -119.5k (chain) | not yet an exact cell |
| L3 book part when in profit (models) | London +4.8k to +10.4k a day and NY AM +3.1k to +8.1k, Asia negative, NY PM about 0 (canonical simulator, whole-trade mode; double-count risk: CHAIN-LEAD only) | runner-mode model runs when predictions land |
| L4 KO-FIB half-cut at 120 s (HC120, HC120U) | cells launched (58 runs) | EX-GATE rows |
| L5 per-book cut / tighten ideas from the profiles (NY-OFI cut + tighten; NY-FIB and NP-DOW cut only; NP-DELTA cut only, no partials; KO-NPA04 / NY-EMA partials + -0.25 R stop) | MANAGER_PROFILE_<book>.md; 1-36 live trades a book | no exact row |

## 3. DESCRIPTION ONLY (what the book does; no rule) : per-book paragraphs are supplied by EX-LON (Asia / London) and EX-NYPM (NY): MANAGER_PROFILE_<book>.md in autopilot/; the live-week behaviour of the 252 live trades is in PERFECT_MANAGER_5DAYS_v9.md. Every book not named in (1) or (2): LEAVE AS IS, evidence = no exact-confirmed change; live-week counts for context: LO-CRUDE (8 trades), NY-NODE (36), KO-NPA02 (10), konma04 (13), AS-FADE (13), NP-DOW (7), NP-DELTA (11), NY-FIB (17). Large live-week losers (konma06 -61.3k on 3 trades, kolna03 -37.1k on 3, KO-RVWB -22.0k on 6, KO-VW15 -20.4k on 2) are cap / clip questions (section 0), not manager pieces.

## 4. ENGINE STOP AFTER THE HALF, PER BOOK (EXGATE_ENGINE_LOCK_AFTER_HALF_v2.csv: the half at 0.5 T does NOT move the stop; locks arm at 0.33 T (stop to -0.5 R) and 0.67 T (break-even)) and what BE0 changes
| session | book | stop in pts right after the half (vs entry) | below entry? | BE0 change, 32 weeks chain (observed exit, capped16) | BE0 call |
|---|---|---|---|---|---|
| AS | AS-FADE | -22.5 | yes | +9184 | CHAIN-LEAD + |
| AS | AS-PNF | -22.5 | yes | +4709 | CHAIN-LEAD + |
| AS | AS-RSI | +20.1 | no | +0 | no change (stop already at/above entry) |
| AS | KO-FADE | +0.0 | no | +0 | no change (stop already at/above entry) |
| AS | KO-FIB | +51.0 | no | +0 | no change (stop already at/above entry) |
| AS | KO-RVWB | -30.0 | yes | +1323 | about 0 |
| AS | KO-V3B16 | +22.5 | no | +0 | no change (stop already at/above entry) |
| LO | LO-BOND | -30.0 | yes | -13915 | AGAINST (chain -) |
| LO | LO-CRUDE | +20.0 | no | -4116 | artefact (stop above entry) |
| LO | kolnb09 | -30.0 | yes | +15011 | CHAIN-LEAD + |
| NP | KO-NPA04 | +0.0 | no | -1530 | no change (stop already at/above entry) |
| NP | NP-BOND | +20.0 | no | +0 | no change (stop already at/above entry) |
| NP | NP-DELTA | -30.0 | yes | +13489 | CHAIN-LEAD + |
| NP | NP-DOW | -40.0 | yes | +30576 | CHAIN-LEAD + |
| NY | KO-NK2 | -40.0 | yes | -9825 | AGAINST (chain -) |
| NY | NY-BOLL | -60.0 | yes | +21341 | CHAIN-LEAD + |
| NY | NY-EMA | -40.0 | yes | -7683 | AGAINST (chain -) |
| NY | NY-FIB | +45.0 | no | +0 | no change (stop already at/above entry) |
| NY | NY-NODE | -45.0 | yes | +77869 | CHAIN-LEAD + |
| NY | NY-OFI | -30.0 | yes | +40474 | CHAIN-LEAD + |
| NY | konma04 | -30.0 | yes | -3608 | AGAINST (chain -) |
| NY | konmc01 | -60.0 | yes | -9778 | AGAINST (chain -) |
BE0 changes nothing on a book whose stop is already at or above entry. Chain column = my mechanical runner baseline (32 weeks, uncapped by the live caps, observed exit, fee 4.84 and a tick on the BE0 leg).

## 5. WITHDRAWN (do NOT code), with the exact counterpart side by side
| claim | chain level (first posted) | exact | verdict |
|---|---|---|---|
| KO-FIB half-cut HC60 | +79.9k (16 lots) | +17.8k | confirmed but about 0.22 of chain |
| KO-RVWB runner A (take everything at 0.5 T) | +67.4k | -20.8k | WITHDRAWN |
| KO-RVWB runner B (stop to entry) | +21.0k | -0.8k | WITHDRAWN |
| KO-RVWB fixed 0.75 T first partial | +155.7k | +10.0k (half of the rest overlay; 6 recent weeks flat) | shrunk to P3 |
| NY half at 1.0 T (NY-NODE +114.0k, NP-DELTA +169.7k) | double count | not possible (a level of 1.0 T cannot act) | WITHDRAWN |
| Asia fixed partials as first posted | double count with the engine's half at 0.5 T | rejected on 5 of 8 books | WITHDRAWN |
| models '+15.4k a day', '3 of 96 +50%-to-full-stop', old policy numbers, BE0 'Asia -44.4k / NP-DELTA -24.7k' | label artefact / duplicated column / simulator bug / my flag bug | - | WITHDRAWN |

## 6. STABILITY TAGS (autopilot/MANAGER_OVERLAP_TABLE_v1.md): STABLE / RECENT / WANDERING (ADAPTIVE not computed). EX-LON's leave-one-week-out choices are mechanically stable (not evidence of a stable effect); EX-NYPM's weekly NY rows (first-profit level, cut level, gain over live) WANDER on every book. Apply to the seven decisions: first partial = engine's half stays (STABLE choice); proof of life = STABLE choice [60 s, 0.25] on KO-FIB / AS-FADE / AS-RSI, [60, 0.5] AS-PNF, [120, 0.25] KO-RVWB, [300, 0.5] KO-FADE (LEAD, not coded); NY first-profit and cut levels WANDERING: leave as is.

## 7. THE SEVEN DECISIONS, STATUS (tag per cell)
| decision | KO-FIB | KO-RVWB | other Asia / London | NY books |
|---|---|---|---|---|
| 1 proof of life | EXACT P1 | PLAYBOOK | CHAIN-LEAD (STABLE choice, no exact) | CHAIN-LEAD (WANDERING) |
| 2 first profit | engine's half at 0.5 T stays | stays; P3 EXACT-SMALL | stays; P3 only KO-FADE, LO-CRUDE | stays; WITHDRAWN half at 1.0 T |
| 3 stop after first profit | engine lock; BE0 L1 not applicable (stop above entry) | L1 about 0 (chain) | L1 CHAIN-LEAD per book (section 4) | L1 CHAIN-LEAD per book (section 4) |
| 4 runner | n/a | EXACT P2 (mixed risk) | PLAYBOOK | PLAYBOOK |
| 5 turn-against exit | PLAYBOOK | WITHDRAWN (A) | exit_all NOT A RESULT | exit_all NOT A RESULT |
| 6 give-back floor | engine gb keep 0.85 (KO-FIB) | engine | engine | engine / near-target table PLAYBOOK |
| 7 never | default | | | |

## 8. READINGS AND LEVELS: unchanged from MANAGER_SPEC_SECTIONS_WOPS_v3.md (R1-R12; R13-R24 PLAYBOOK ONLY). Levels: NQ ticks = tick prints to 11 Dec 21:59Z; ES/YM/RTY/6J/CL/ZN/ZB = 1-MINUTE bars to 10 Dec 20:49Z; NYSE TICK / TICKQ / ADD / TRIN = 1-minute, learned only to 27 Nov 21:06Z. INTERNALS: none in Asia / London; NY: none live-tested. 'Feeds add nothing beyond NQ' is on 1-MINUTE bars; the 5-second test is running, not closed. MODELS: shadow scorers only; no piece above uses a model score; bundle_v008_manager_small SKIPPED.
