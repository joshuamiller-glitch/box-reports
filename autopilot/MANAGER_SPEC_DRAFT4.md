# MANAGER_SPEC DRAFT 4 (W-OPS, 17:25Z box clock, 12 Dec 2026). *** CURRENT FILE: autopilot/MANAGER_SPEC_DRAFT4.md; supersedes DRAFT3, v3, v2 and the top-level MANAGER_SPEC.md. Changes vs draft 3: WL05 landed (P4 rewritten), NY-FIB reason, NULL control, model flags, HC KO-FIB only. *** (draft 3 header follows: W-OPS, 17:14Z box clock, 12 Dec 2026; built from v3 with EX-NYPM's audit applied; every audit item checked against the files). *** CURRENT FILE: autopilot/MANAGER_SPEC_DRAFT3.md; it supersedes v3, v2 and MANAGER_SPEC.md (draft 1). *** (v3 header follows: W-OPS, 17:13Z box clock, 12 Dec 2026). *** CURRENT FILE: autopilot/MANAGER_SPEC_v3.md. It supersedes MANAGER_SPEC.md (draft 1) and MANAGER_SPEC_v2.md (written 17:03Z before EX-GATE's exact BE rows landed). The relay copy named MANAGER_SPEC.md is draft 1: do not code from it. *** FINAL due 02:00Z 13 Dec.
ORDER (relay 1705Z): the FLOOR; (1) EXACT-CONFIRMED; (2) CHAIN-LEAD, EXACT PENDING; (3) DESCRIPTION ONLY; WITHDRAWN; tables. Each piece: coding point (numbers only), exact rows (all windows), books it applies to / does not. Research only. Models: shadow scorers only; NO piece below needs a live model score: bundle_v008_manager_small is SKIPPED.

## READ FIRST: (a) P4 BE0 / WINNER-LOCK KEY IS EXACT AND IN THE RELAY'S OWN FORM (WL05 landed 17:24Z; it equals LB0): ON for six books, OFF for the rest (section 1). The old line 'do not code before WL05 lands' is REMOVED. (b) SCALE: exact dollars are about 0.2-0.7 of the chain / path dollars (KO-FIB HC60 0.22; BE0 exact / my chain: NODE 0.41, OFI 0.68, BOLL 0.59, DOW 0.37, DELTA 0.49); chain gives signs and ranks only. (c) HALF-CUT IS KO-FIB ONLY: NY-FIB HC cells are negative over 32 weeks (HC60 -16.0k, HCd35 -1.1k, HC120 +3.2k). (d) MODEL FLAGS: the KO-FIB pre-half flag file (marks 87% of trades) is HARMFUL (-14.5k exact); NY phase-1 tighten flags are positive but BELOW the mechanical rule (NODE +9k vs +31k, OFI +19k vs +26k): no model flag is used.

## 0. THE FLOOR (exact; unchanged; first): cap (lots), clip, Asia pair v160 (pause 60 s + half size after the strategy's 3rd counted stop; Stop-only count; default ON): AL_BUILD_SPEC_v4.md, AL_PAIR_RULE_SPEC_v4.md, PAIR_SPEC_TEST_VECTORS_v4.csv, FAIL_LINE_RUNBOOK_v3.md.

## 1. EXACT-CONFIRMED (exact engine; live cap cell cap 10k + KO-FIB / AS-RSI clip + live keys / manager; fee 4.84 a lot; fill market +1 s +1 tick; 32 weeks = 12 recent + 20 random; history = Jul 2024 - Dec 2026)
### P1 KO-FIB HALF-CUT (HC60 family). KO-FIB ONLY.
CODING POINT (EX-GATE 17:03Z): clock = seconds since the entry fill (60), first decision second at or after it, evaluated ONCE (if the trigger is false then, it never fires later). TRIGGER = both: best open profit so far (best favourable excursion since the fill, last-price based) < 0.10 x stop AND the open loss at the last price >= 0.25 x stop. ACTION: sell max(1, int(0.5 x lots now)) lots (rounded DOWN: 9 lots cut 4, 3 cut 1, 2 cut 1); a ONE-LOT TRADE IS NOT CUT (needs >= 2 lots); market, decision second + 1 s + one adverse tick; stop and target orders of the remaining lots unchanged (same prices, smaller size); fires at most once and never after the engine's half or a whole-position exit. Pair: the cut half is NOT a strict stop; the remainder counts only by the usual strict test on its last exit price (the Asia pair pass with the cut is not yet run).
ROWS (income change vs the same cell without it): HC60 history +7.3k | 13 weeks +2.3k | 6 weeks +4.9k | 32 weeks +17.8k (18 weeks better, 3 worse, 11 same; 115 cuts); worst day -24,074 -> -22,954; largest loss -9,757 unchanged; days below half 14 -> 12. NEIGHBOURS (same trigger, one number changed), 32 weeks: HC45 (45 s) +13.5k, HC90 (90 s) +16.5k, HCd15 (down >= 0.15 stop) +15.5k, HCd35 (down >= 0.35 stop) +18.5k; history -9.0k / +10.4k / +14.7k / +14.1k; 6 weeks +7.5k / 0.0k / +2.0k / +3.3k; all five positive over 32 weeks (HC45 history is the one negative cell). HC120 +5.3k over 32 weeks and -10.2k in history; HC120U (unconditional) REJECTED (-155k history): do NOT use 120 s. Use HC60 as run; not a tuned optimum. EXACT-CONFIRMED, SMALL.
### P2 KO-RVWB RUNNER AT 0.75 T (EX-GATE variant C). KO-RVWB ONLY.
CODING POINT: after the engine's half at 0.5 T, close the whole remaining runner at 0.75 x T (market, +1 s +1 tick). ROWS: history +39.2k | 13 weeks +27.4k | 6 weeks -6.3k | 32 weeks +34.8k (20 weeks better, 12 worse); worst day (32 weeks) -16,565 -> -17,655 WORSE; largest loss -9,719 unchanged; days below half 29 -> 32 WORSE; trades 1,346 -> 1,425. EXACT on income, MIXED on risk: code only if the relay accepts a worse worst day (-1.1k) and a negative 6-week window for +34.8k.
### P3 HALF OF THE REST AT 0.75 T (EX-GATE FP overlay). KO-RVWB, KO-FADE, LO-CRUDE ONLY.
CODING POINT: at 0.75 x T sell half of the lots still open (whole lots, rounded down). ROWS 32 weeks: KO-RVWB +10.0k (6 most recent weeks FLAT), KO-FADE +4.9k, LO-CRUDE +2.5k (small, mixed); largest loss unchanged; no trade reached +50% before a full stop. NOT confirmed (do NOT add): NY-NODE -22.5k, NP-DELTA -9.8k, AS-PNF -16.2k, AS-FADE -0.5k, LO-BOND -4.2k. First partial on every other book: LEAVE AS IS (the engine already sells half at 0.5 T).
### P4 WINNER-LOCK KEY, BE0: ON FOR SIX BOOKS, OFF FOR THE REST (EXACT, the relay's own form)
FORM (the relay's form = EX-GATE cell WL05): the EXISTING winner lock's arm moves 0.667 T -> 0.5 T with keep 0: when the best open profit of the whole position reaches 0.5 x T the stop goes to ENTRY exactly (entry + 0 x R + 0 x T, tick-rounded); the lock ONLY TIGHTENS (never loosens; only if price is still above entry for a long, below for a short); once; any lots (a one-lot trade is covered); the engine's half at 0.5 T is sold as before; everything else unchanged. WL05 = LB0 (the added-lockbe-item form) EXACTLY, except one LO-CRUDE history cell (-4.2k vs -2.4k); the partial-armed BE0 cell differs only on one-lot trades. The first 5-second row after the half is above entry on 98-100% of runners (NODE 99.1%, BOLL 98.2%, the rest 100%): the gated rule equals the unconditional one within 2%: code unconditionally.
SWITCH PER BOOK (the data answer to relay question 33): ON = NY-NODE, NY-OFI, NY-BOLL, NP-DOW, NP-DELTA, kolnb09. OFF = KO-NK2, NY-EMA, NY-FIB, konma04, konmc01, LO-BOND, KO-RVWB, AS-PNF, AS-FADE, LO-CRUDE (and the books whose engine stop after the half is already at or above entry: KO-FIB, KO-V3B16, AS-RSI, KO-FADE, NP-BOND, KO-NPA04: nothing to change).
SESSION TOTALS with the rule ON FOR EVERY BOOK (exact, 32 weeks | weeks +/- | history | 13 weeks | 6 weeks): NY AM +26.3k | 18/14 | +21.1k | +31.8k | -1.4k; NP +20.2k | 19/12 | +19.7k | +16.1k | +1.1k; London +9.0k | 17/15 | -20.1k | +13.0k | +4.8k; Asia +4.7k | 21/11 | -118.4k | -4.4k | +1.9k. With the six books ON and the rest OFF the session total is the sum of the ON rows below (NY AM NODE + OFI + BOLL = +68.7k; NP DOW + DELTA = +17.7k; London kolnb09 = +12.3k): Asia and the OFF books carry the negative history, so the OFF list removes it.
PER BOOK (exact, 32 weeks; BE0 = the older added-item cell):
| session | book | WL05 / LB0 exact 32 weeks | BE0 (added-item cell) exact | leave-one-week-out held-out (WL05) | call |
|---|---|---|---|---|---|
| AS | AS-FADE | -378 | +3272 | -16659 (0/9 weeks +/-) | OFF |
| AS | AS-PNF | +2743 | -62 | -12387 (15/10 weeks +/-) | OFF |
| AS | AS-RSI | +0 | +0 | +0 (0/0 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| AS | KO-FADE | +40 | +0 | -580 (7/10 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| AS | KO-FIB | +0 | +0 | +0 (0/0 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| AS | KO-RVWB | +2264 | -816 | -36102 (12/12 weeks +/-) | OFF |
| AS | KO-V3B16 | +0 | +0 | +0 (0/0 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| LO | LO-BOND | -7290 | -7940 | +0 (0/0 weeks +/-) | OFF |
| LO | LO-CRUDE | +3910 | +2600 | -2285 (17/12 weeks +/-) | OFF |
| LO | kolnb09 | +12336 | +13026 | +12336 (15/11 weeks +/-) | ON |
| NP | KO-NPA04 | +21 | +36 | -1230 (0/1 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| NP | NP-BOND | +2450 | +2450 | +0 (0/0 weeks +/-) | OFF (stop at/above entry: nothing to change) |
| NP | NP-DELTA | +6820 | +6560 | +6820 (18/13 weeks +/-) | ON |
| NP | NP-DOW | +10911 | +11301 | +10911 (17/10 weeks +/-) | ON |
| NY | KO-NK2 | -10115 | -9205 | +0 (0/0 weeks +/-) | OFF |
| NY | NY-BOLL | +12135 | +12510 | +12135 (10/7 weeks +/-) | ON |
| NY | NY-EMA | -6950 | -6965 | +0 (0/0 weeks +/-) | OFF |
| NY | NY-FIB | -9403 | -9403 | +0 (0/0 weeks +/-) | OFF |
| NY | NY-NODE | +30755 | +31985 | +30755 (18/14 weeks +/-) | ON |
| NY | NY-OFI | +25810 | +27420 | +25810 (19/8 weeks +/-) | ON |
| NY | konma04 | -7543 | -6853 | +0 (0/0 weeks +/-) | OFF |
| NY | konmc01 | -8380 | -7840 | +0 (0/0 weeks +/-) | OFF |
CAVEATS: (a) days below half do NOT improve (NY AM 195 -> 199 book-days, NP 73 -> 74); worst day (book minimum) unchanged; the cut runners eat 60-100% of the saved dollars on most books (NODE saved 46 / cut 70 trades in the BE0 split); (b) the gain is concentrated in the recent 12 weeks for NODE (+23.1k recent vs +8.8k random), BOLL (+10.9k vs +1.6k), DOW (+10.5k vs +0.8k); OFI is stable (+8.9k / +18.5k); (c) at the live capped lots the NODE gain is about 0.46 of the path; (d) NY-FIB (-9.4k, identical in BE0 / BE10 / BE25 / LB0): REASON = a cross-book day-level SIZING KNOCK-ON (lots doubled on some days, 2 -> 4 and 1 -> 2; same trades, same exit words), not the lock; the NULL control (base cell copied) is identical to base on every book, so the NY rows are NOT cell noise and the NULL restatement leaves every NY row unchanged (variant minus NULL = variant minus base); the n_locks hypothesis is REFUTED twice (no time / progress exit reads the lock count); (e) NY AM by range tercile: narrow -2.1k, middle +39.4k, wide -5.6k (BE0): a prior-day-range filter is path-level only (L7). LEVEL: BE0 (keep 0) is the relay's coded level; BE10 / BE25 are not stable by book (EX-NYPM's 30-cell lock grid: NODE leave-one-week-out -64.0k); OFI prefers BE25 (+39.1k held-out) but the key is not switched per book.
LIVE WEEK 7-9 Dec (engine tape days 7-9 Dec only), exact, delta vs the same cell: WL05 +2,944 (NY AM Tue +2,230, Wed +135; Asia +620 / -1,706 / +570; London 0 / +45 / +1,050); BE0 +2,519 over the same three days: three days, tiny: no weight.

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
| 3 stop after first profit | engine lock (+51 pts: no BE) | OFF (WL05 +2.3k all-32 but held-out -36.1k) | kolnb09 ON; LO-BOND, LO-CRUDE, AS-PNF, AS-FADE OFF | EXACT P4 WL05: ON NODE, OFI, BOLL, DOW, DELTA; OFF EMA, konmc01, konma04, KO-NK2, FIB |
| 4 runner | n/a | EXACT P2 (mixed risk) | PLAYBOOK | L1 CHAIN-LEAD (early arm) |
| 5 turn-against exit | PLAYBOOK | WITHDRAWN (A) | exit_all NOT A RESULT | exit_all NOT A RESULT. NO MODEL OR FEED BEATS THE MECHANICAL TIGHTEN (EX-NYPM: boosted trees, forests, logistic, kNN, MLP-window, hazard (loses), quantile, mixes; nine futures at 1 minute, internals to 27 Nov): gated tighten NY AM +52.5k, NY PM +33.2k path; the 5-second x5 take-now lead was DROPPED (not confirmed) |
| 6 give-back floor | engine gb keep 0.85 | engine | engine | engine / near-target table PLAYBOOK |
| 7 never | default for every cell not above | | | |

## 7. READINGS AND LEVELS: MANAGER_SPEC_SECTIONS_WOPS_v3.md (R1-R12; R13-R24 PLAYBOOK ONLY). NQ ticks = tick prints to 11 Dec 21:59Z; ES/YM/RTY/6J/CL/ZN/ZB = 1-MINUTE bars to 10 Dec 20:49Z; NYSE TICK / TICKQ / ADD / TRIN = 1-minute, learned only to 27 Nov 21:06Z. INTERNALS: none in Asia / London; NY: none live-tested. 'Feeds add nothing beyond NQ': at 1-MINUTE bars AND at 5 seconds: the 5-second test is CLOSED for NQ / ES / RTY x5 on 25 weeks (EX-NYPM): nothing adds, the one x5 take-now cell was dropped as unconfirmed. Internals remain learned to 27 Nov only.
