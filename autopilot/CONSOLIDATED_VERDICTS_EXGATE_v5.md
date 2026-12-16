# CONSOLIDATED_VERDICTS_EXGATE_v5 (EX-GATE; one row per session and lever; v1 to v4 stay; research only, no profit table)
Read this first. Drawdown is the judging number (largest fall of cumulative R, exit order); the mean-R cost is in each cell. Every number below is copied from a page posted this month; nothing here is new data. 3M = last 3 months from 2026-09-16, 6M = from 2026-06-16, cells = change in largest drawdown in R [90% week-block bootstrap interval]. Negative = less drawdown. 'oof-only' = rows scored out-of-fold. IN-SAMPLE RISK = rows scored by the final models (the 'oof = 0' re-entries / walked events); I do not count them as evidence.
## NEW IN v5 (09:08Z): THE ASIA LONG-WINDOW TEST (DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1)
Base: EX-LON's live-like history, 27 months Asia 6,207 trades (+ Nov-Dec), London 2,931, out of fold by calendar month. By the rule (recent live-like base AND out-of-sample long window agree):
| session | lever | recent live-like (5 wk) | long window (27 months) | verdict |
|---|---|---|---|---|
| Asia | give-back alone dial 3 | -5.3 [-11.8,+0.6] / +1.19 | -6.8 [-21.7,-1.7] / +1.05 [+0.40,+1.70]; lower drawdown in 10 of 10 quarters (median -2.1 R), mean up in 9 of 10; without the 11-06..11-23 stretch -9.9 R; leave-one-book-out -4.1..-7.8; leave-one-month-out -5.2..-9.9; walk-forward dial choice 26.4 vs 33.2 R, -6.8 [-20.6,-0.4], mean +6.19 vs +5.56 | SUPPORTED (caveat d) |
| Asia | all packs dial 3 | -6.8 [-13.1,-0.7] / +1.44 | -8.9 [-22.7,-2.8] / +0.61; 9 of 10 quarters; without the stretch -9.4 | SUPPORTED (caveat d) |
| Asia | cut dial 1 (and 60-s guard) | -4.7 [-7.3,-0.1] / -0.42 | -4.5 [-3.0,+15.1] / -2.14 per 100; lower drawdown in 3 of 10 quarters; without the stretch +1.8 | NOT SUPPORTED (recent window only; costs mean R) |
| Asia | cut dial 3, take dial 3 | nothing | cut 3 +3.1 (raises); take -3.0 [-5.0,+3.5] / -0.41, 4 of 10 quarters | NOT SUPPORTED |
| London | all layers | nothing | cut 1 +0.0, cut 3 +13.1 [+0.8,+16.3], packs 3 -0.9 [-9.7,+0.3] over 2,931 trades | NOT SUPPORTED |
CAVEAT (d): the long-window rows are out of fold BY MONTH (models trained on the other four folds, including later months): out-of-sample for each row, not forward in time; and the shipped pack the relay runs was trained on the lab history, so every month 2024-07..2026-10 sits inside its own training period (cut-off from EX-LON's method pages, not verified by me). The only months it had not seen are the Nov-Dec 2026 rows (the 5-week live-like base, where give-back alone does not pass on its own (-5.3, interval includes zero) and packs dial 3 does), and the walk-forward tests the dial CHOICE forward (picked packs 3 in 11 months and give-back 3 in 14, never 'none'). So 'SUPPORTED' here means: recurrent over 2.5 years in out-of-fold terms and positive on the unseen 5 weeks, not a proven forward result of the shipped pack.
UPDATED 'IF THE RELAY ACTS TODAY' for Asia: the give-back dial 3 / packs dial 3 is the one Asia lever with recurrent long-window support (drawdown down in every quarter, mean R up); the relay can treat 'keep the shipped give-back / packs at their strongest dial' as least regret; the early cut dial 1 stays off (no recurrence, -2.1 R per 100). NY lines of v4 unchanged; London unchanged.

## NEW IN v4 (08:35Z): VERDICT RULE, NY LONG-WINDOW EVIDENCE, v6 LIVE-LIKE NY, WHAT TO DO TODAY
RULE (plain): SUPPORTED only if the recent live-like base AND the out-of-sample long window agree. Otherwise WATCH (recent window only). A lever with no long-window test is at best WATCH.
1. v6 LIVE-LIKE NY (DIAL_LIVELIKE_NY_V6_EXGATE_v1; coverage NY AM 71 of 115 = 61.7%, NY PM 13 of 45 = 28.9%): cut dial 3 NY AM -5.8 R [-9.7,-2.5] (mean -0.75 per 100; with the 30-s guard -4.2 [-7.0,-2.1]); NY PM -6.1 [-12.4,-2.5] (mean +2.07). Take, stop-to-entry, give-back, packs: nothing.
2. NY CUT DIAL 3, LONG WINDOW (EX-NYPM NY_CUT_WINDOW_WF_EXNYPM_v3: 23 test months 2025-02..2026-12, full out-of-fold event stream, one position, week-block bootstrap):
| session | recent live-like (v6, cut dial 3) | long window: no cut | long window: full dial 3 | walk-forward monthly pick | cost per 100 (full dial 3 vs no cut, long window) | live entries touched by cut dial 3 |
|---|---|---|---|---|---|---|
| NY AM | -5.8 [-9.7,-2.5] drawdown change | 22.9 R drawdown, +2.64 per 100 | 22.8 R, +2.19 (no lower drawdown) | 22.1 R, +2.39: change -0.8 [-3.1,+1.7], mean -0.25 [-0.41,-0.09] | -0.45 R per 100 | 19-20 of 47-52 reproduced (v5 / v4 base) |
| NY PM | -6.1 [-12.4,-2.5] | 14.4 R, +2.87 | 15.6 R, +2.26 (HIGHER drawdown) | 14.4 R, +2.76: change +0.0 [-4.7,+0.9], mean -0.10 | -0.61 R per 100 | 2 of 3 reproduced (v5 base; 13 reproduced on v6, touched share not recomputed) |
The long window DISAGREES with the recent window in both sessions: over 23 months the full cut dial 3 does not lower the drawdown (NY AM 22.8 against 22.9; NY PM 15.6 against 14.4) and costs mean R, and a monthly pick among cut windows does not beat no cut (the pick chose 'none' 12 of 23 months in NY AM and 18 of 23 in NY PM).
BY THE RULE: NY AM cut dial 3 = WATCH (recent window only); NY PM cut dial 3 = WATCH (recent window only). I do NOT see the long window agree, so NY PM cut dial 3 is no longer called SUPPORTED. The 'SUPPORTED' / 'moves toward SUPPORTED' wording for NY cut rows in the v2 / v3 blocks below and in the session tables is superseded by this line; cut dial 1 / 2 in NY have no long-window test (WATCH at best). Asia give-back / packs and everything else unchanged (WATCH / NOT SUPPORTED); 'committee vs table' stays SUPPORTED as a classifier (long walk-forward, not a trading lever).
3. WHAT TO DO IF THE RELAY WANTS TO ACT TODAY (least regret, per session; research reading, not an order):
- Asia: keep the shipped managed packs as they are; do not add an early cut (cut dial 1 -4.7 to -7.6 R on the 5-week bases, but it costs mean R on the K15 engine rows and rests on KO-FIB / AS-FADE in weeks 45-47). Give-back / packs dial 3 is the only lever with a repeated drawdown gain: leave it for a decision after a longer window; do not turn on entry-flag skip / halve or the KO-FIB book rule (they raise the drawdown).
- London: change nothing; no layer lowers the drawdown there.
- NY AM: keep the shipped packs; early cut dial 3 is a WATCH with a cost of about 0.5-0.8 R per 100 for a recent-window drawdown gain of 3-6 R; do not switch it on on this evidence. No take, stop-to-entry, give-back or flag changes.
- NY PM: keep the shipped packs; cut dial 3 is a WATCH with a cost of about 0.6-1.3 R per 100 and a long-window drawdown that is not lower; do not use give-back in NY PM (it raises the drawdown).
- Everywhere: no entry-flag skip / halve, no 3-minute-rule gate, no 15-minute fade gate on this evidence.

## NEW IN v3 (08:21Z): LIVE SIZE OF EACH LEVER, AND THE NEW BASES
A. LIVE TOUCH COLUMN: of the live entries in the fair window (from 2026-11-23 23:00) that each base reproduces (same book and side within 60 s), how many each lever would have CHANGED (its R differs from the no-layer R). Csv LIVE_TOUCH_LEVERS_EXGATE_v1.csv.
| base | live entries in window | in base (matched) | cut dial 1 | cut dial 3 | take dial 3 | stop-to-entry dial 3 | give-back dial 3 | packs dial 3 |
|---|---|---|---|---|---|---|---|---|
| Asia K15 engine v1 | 159 | 28 | 11 | 4 | 8 | 0 | 7 | 12 |
| Asia live-like OOF | 159 | 34 | 15 | 5 | 9 | 0 | 11 | 16 |
| Asia matched MXRE0 OOF | 159 | 45 | 18 | 5 | 11 | 0 | 16 | 23 |
| London K15 engine v1 | 73 | 23 | 0 | 7 | n/a | n/a | n/a | 10 |
| NY AM v4 OOF event | 116 | 52 | 4 | 20 | 12 | 0 | 7 | 18 |
| NY AM live-like v5 | 115 | 47 | 4 | 19 | 9 | 0 | 6 | 14 |
| NY PM v4 OOF event | 52 | 3 | 1 | 2 | 1 | 0 | 2 | 3 |
| NY PM live-like v5 | 45 | 3 | 1 | 2 | 1 | 0 | 2 | 3 |
Read: on the Asia matched base the cut dial 1 would have touched 18 of the 45 live entries it reproduces, give-back dial 3 16, packs dial 3 23, stop-to-entry 0; in NY AM the cut dial 3 touches 19-20 of 47-52, give-back 6-7, take 9-12; in NY PM everything touches 1-3 of 3 reproduced entries; London cut dial 3 7 of 23, cut dial 1 0. The layers are not rare in live terms: roughly a third to half of the reproduced live entries are touched by the cut dial 1 in Asia and by the cut dial 3 in NY AM.
B. ENTRY FLAG ON THE NEW BASES (ENTRY_FLAG_NEW_BASES_EXGATE_v1.md; skip / halve at 5 and 10 per 100 and the book rule, managed, drawdown first): NOT SUPPORTED stays. Skip / halve at 5 per 100 nothing on any base; the book rule 'gate NY-OFI + KO-FIB + NY-NODE' raises the Asia drawdown on all three Asia bases (+4.2 live-like, +2.3 matched, +0.4 K15); one difference from the K15 base: on the Asia MATCHED base the 10-per-100 flag lowers drawdown (skip -2.0 [-8.1,-0.5], halve -1.5 [-4.2,-0.4], mean R flat to up) but not on the live-like base (+0.9 / -0.1): a lead, WATCH. Live touch of the flags: 1 to 3 of the 25-28 reproduced live Asia entries, 1 of 24 in NY AM, 0 in NY PM.
C. LIVE-LIKE BASES: Asia live-like (DIAL_LIVELIKE_ASIA_EXGATE_v1; 34 of 159 live entries, 21.4%): the matched-base direction holds at about two thirds of the size; cut dial 1 -4.7 [-7.3,-0.1], give-back alone -5.3 [-11.8,+0.6] (no pass), packs dial 3 -6.8 [-13.1,-0.7] (pass); carried by AS-FADE in the 11-06..11-23 stretch; Asia give-back / packs stay WATCH. NY live-like v5 (DIAL_LIVELIKE_NY_EXGATE_v1; NY AM 40.9%, NY PM 6.7%): no v4_OOF verdict changes; NY PM cut dial 3 -3.8 [-5.3,-1.3] holds on the live-like base too; NY AM cut dial 3 -2.9 [-6.1,-0.3] with a mean cost: WATCH.
D. KO books on the event base: EX-LON's managed rows for the extended KO event streams have not arrived; judge_dials.py will run on them when they do.

## WHAT IS NEW IN v2 (against v1, 07:58Z)
1. ASIA matched base, ALL 666 rows out of fold (EX-LON MANAGED_REPLAY_ASIA_MXRE0_OOF_EXLON_v1; DIAL_MATCHED_BASE_ASIA_OOFALL_EXGATE_v1): rescoring the 343 re-entry rows out of fold did NOT remove the effect: cut dial 1 -7.6 R [-13.1,-1.9]; give-back alone dial 3 -8.8 [-17.8,-1.2], mean +1.5; packs dial 3 -9.1 [-18.7,-0.9], mean +1.7; take, stop-to-entry, cut dial 3 nothing. The 323 stored-OOF rows alone: only the guarded cut dial 1 (-2.3 [-6.7,-0.3]). ROBUSTNESS (DIAL_MATCHED_BASE_ASIA_ROBUST_EXGATE_v1): the gain sits in ONE drawdown stretch (11-06 to 11-23, weeks 45-47) and mainly two books: leaving KO-FIB out leaves cut dial 1 -3.2, give-back -1.3, packs -1.9; leaving week 47 out leaves give-back -2.0 and packs -5.0. So Asia give-back / packs stay WATCH: one 5-week base, one stretch, KO-FIB-driven; the K15-engine and event bases still do not show it.
2. NY out-of-fold v4 (EX-NYPM v4_OOF event base, NY AM 4,255 / NY PM 801 rows, all oof = 1; DIAL_EVENT_BASE_NY_V4OOF_EXGATE_v1): no v3 verdict changes. NY PM early cut dial 3 HOLDS ON EVERY BASE INCLUDING OUT-OF-FOLD: K15 engine, event v3, matched, and v4 OOF (3M -3.8 [-8.5,-2.0]; 6M -1.6 [-8.2,-1.2]); it costs about 0.8-1.3 R per 100 of mean R, and NY PM coverage is 2-7% of live entries. NY AM cut dial 3: v4 OOF -3.2 [-7.2,+0.7] (3M), -0.7 [-5.5,+2.6] (6M): WATCH; NY AM cut dial 3 + packs dial 1 passes in 3M on v4 OOF (-2.9 [-6.7,-0.5]) but not 6M (-1.6 [-5.5,+1.6]). Take, stop-to-entry, give-back, 30-s guard: nothing in NY on v4 OOF.
3. NY-OFI (relay / lead status, not measured by me): the lab cell for NY-OFI reproduces 0 of 5 live entries, so the +11.8 / +40.6 R rule gain quoted for NY-OFI is UNCONFIRMED; it does not appear in any row of this page as support. The NY AM '3-minute rule NY-OFI + NY-NODE' WATCH row therefore rests on NY-NODE only until the live NY-OFI signal is rebuilt.
4. REGISTRY STATUS (lead / relay, 07:58Z): for AS-DEPTH, LO-IMB and NY-OFI the registry cell is NOT the live signal (the live book's signal differs from the lab cell); see LIVE_ID_TO_LAB_MAP_EXGATE_v1. Any lab result on those three books (layers, rules, flags) does not describe the live book. In the 0725Z slot test (SLOT_TEST_ALL_BOOKS_EXGATE_v1) NY-OFI had no live entries inside the file window (its file ends 11-13).
5. UPDATED COVERAGE TABLE (share of live entries reproduced, fair window from 2026-11-23 23:00):
| base | Asia | London | NY AM | NY PM |
|---|---|---|---|---|
| K15 engine cells (TL3_V157K_*_K15_N) | 21% | 32% | 41% | 2% |
| event files (signals before cap) | 31% | 32% | 45% | 6% |
| engine copies with the named rules removed (matched bases; Asia mxre off, NY dcap off) | 28% | none | 43.5% | 6.7% |
| v4 OOF NY event base | - | - | 44.8% | 5.8% |

Verdict words: SUPPORTED = interval below zero on more than one base and in the recent windows; WATCH = a lead that holds on one base or one window only, or whose interval touches zero; NOT SUPPORTED = no drawdown gain, or the gain is only in-sample, or it costs more than it saves; UNTESTED = no number yet.

## Bases and what share of live entries each covers (fair window from 2026-11-23 23:00; MATCH_RATE_HARNESS_EXGATE_v5)
| base | what it is | Asia | London | NY AM | NY PM |
|---|---|---|---|---|---|
| K15 engine trades | EX-NYPM / EX-LON managed replay of engine trades with out-of-fold scores (NY: K15 trade with the fixed manager; Asia / London: EX-LON lots-model on the bare path) | 21.4% | 31.5% | 40.9% | 2.4% |
| event base | the engine trades plus every walked event since 06-16 (new events scored by final models: in-sample risk) | 30.6% | 31.5% | 44.8% | 5.8% |
| matched base | engine copy without the cap that blocks live-like entries (NY: dcap off; Asia: mxre off), Nov-Dec only, about 5 weeks, so 3M = 6M = all | 28.3% | none yet | 43.5% | 6.7% |
Matched-base windows are one 5-week block, so its 'PASS' flags are unreliable; use it as a consistency check. NY PM is covered by 2 to 7% of live entries on every base: its rows say little about the live book.

## ASIA
| lever | verdict | base judged on | 3M | 6M | oof-only | walk-forward | pages |
|---|---|---|---|---|---|---|---|
| early cut dial 1 | NOT SUPPORTED | K15 engine; event; matched | engine -2.2 [-6.6,+3.1], mean -1.7; event -0.3 [-7.6,+9.0] | engine -2.2 [-4.3,+10.0], mean -2.3; event -0.3 [-6.3,+14.8] | matched oof-only -2.5 [-9.0,+1.2] | none | JUDGE_DRAWDOWN_MANAGED_AL, DIAL_EVENT_BASE_ASIA_LONDON, DIAL_MATCHED_BASE_ASIA |
| early cut dial 2 | NOT SUPPORTED | K15 engine | -0.4 [-4.9,+0.9], mean -0.7 | -0.4 [-3.1,+7.1], mean -1.3 | not run | none | JUDGE_DRAWDOWN_MANAGED_AL |
| early cut dial 3 | NOT SUPPORTED | K15 engine; event; matched | +0.9 [-1.9,+2.3] (raises); event +1.0 | +0.9 [-1.4,+4.2]; event +1.0 | matched oof-only -1.4 [-2.8,+0.5] | none | same three pages |
| cut dial 1 + 60-s guard | WATCH | K15 engine; matched | engine -2.6 [-5.1,+2.6]; event -1.1 [-5.0,+6.2] | engine -2.6 [-3.2,+9.6] | matched oof-only -2.3 [-6.7,-0.3], mean +0.08 (the only oof-only pass row; 5 weeks) | none | DIAL_MATCHED_BASE_ASIA |
| take (dial 3) | NOT SUPPORTED | K15 engine; event; matched; retrain | engine -3.2 [-6.0,+0.9]; event -3.4 [-5.6,+1.4] | engine published -3.2 [-5.0,+2.4]; whole history +3.3 / +2.2 (raises) | matched oof-only -2.8 [-6.1,+0.4] | retrained take: no consistent drawdown change, mean +0.1..+0.8 vs published | JUDGE_TAKE_RETRAIN_ASIA, JUDGE_DRAWDOWN_MANAGED_AL |
| stop-to-entry (dial 3) | WATCH (small) | K15 engine; event; matched | event -1.3 [-1.7,+0.3], mean +0.2 | event -1.3 [-3.6,+0.5] | matched oof-only -0.9 [-2.5,+0.0], mean +0.5 | none; protect not retrained | DIAL_EVENT_BASE_ASIA_LONDON, DIAL_MATCHED_BASE_ASIA |
| give-back (dial 3 alone) | SUPPORTED (v5, caveat d; long window 27 months: 10 of 10 quarters) (v2 text follows: all-rows OOF matched -8.8 [-17.8,-1.2], mean +1.5; rests on KO-FIB and week 47) | K15 engine; event; matched; retrains | event -2.8 [-7.2,+8.3]; retrained (35 inputs / momentum) passes 3M and 6M on the engine base | event -2.8 [-17.7,+3.4], mean +0.5 | matched oof-only -1.8 [-5.8,+3.6] (matched all rows -10.6 [-20.7,-1.6]: mostly IN-SAMPLE RISK) | whole history: published -5.3 [-23.4,-3.1], retrained -7.3, momentum retrain -11.1; momentum over published: drawdown a point estimate, mean R +0.65 supported; gain depends on fold design (time folds yes, random-month marginal, pseudo-forward no) | JUDGE_GIVEBACK_RETRAIN_ASIA, REPLICA_GIVEBACK_MOMENTUM_ASIA v1/v2, DIAL_MATCHED_BASE_ASIA |
| all packs dial 3 (take + give-back + protect) | SUPPORTED (v5, caveat d; 9 of 10 quarters) (v2 text follows: all-rows OOF matched -9.1 [-18.7,-0.9], mean +1.7; rests on KO-FIB and weeks 45-47) | K15 engine; event; matched | engine -6.4 [-16.0,+2.6]; event -2.2 [-7.0,+12.6] | engine -6.4 [-19.0,+0.9]; event -2.2 [-17.4,+8.3] | matched oof-only -4.3 [-8.0,+1.3] (all rows -12.7 [-22.9,-1.7]: IN-SAMPLE RISK) | whole history -8.3 [-23.9,-3.2], mean +0.57 (passes) | JUDGE_DRAWDOWN_MANAGED_AL, DIAL_MATCHED_BASE_ASIA |
| 3-minute trail rule per book | WATCH (KO-FIB only) | exact engine with slot (EX-NYPM runs 2026-05..10) | KO-FIB gated 28.2 -> 24.4, interval touches zero | engine window 32.7 -> 26.6 R, mean +0.9; gating every book raises it | n/a (bare) | right share: rule 0.31 against table 0.59 and committee 0.61 over 23 months | JUDGE_DRAWDOWN_SLOT, JUDGE_DRAWDOWN_BARE, WALK_FORWARD_BOOTSTRAP / MODEL_VS_RULE_VS_TABLE v2 |
| fades 15-min trail gate (AS-FADE, KO-FADE) | NOT SUPPORTED | event; slot engine | event -0.2 [-3.7,-0.1] (neutral); engine rows -1.3 [-2.6,+0.9] | event +2.4 [-6.6,+8.1]; engine rows +1.5 [-3.1,+4.7]; mean down | engine rows above | trail data end 11-05 | FADES_EVENT_BASE_ASIA, FADES_SLOW_TRAIL v1/v2, JUDGE_DRAWDOWN_SLOT |
| entry flag skip / halve, 5 per 100 | NOT SUPPORTED | bare R; managed R | bare skip +2.1 [-3.8,+7.3], mean -1.6 | bare: raises | managed: skip +6.3, halve +2.0 on the managed Asia trade | none positive in R | JUDGE_DRAWDOWN_BARE, JUDGE_DRAWDOWN_MANAGED_AL, FLAG_ACTION_R |
| entry flag skip / halve, 10 per 100 | WATCH (bare R only) | bare R (no slot); managed R | bare skip -13.5 [-26.8,-4.7], halve -6.8 [-13.9,-2.5] | passes | managed: skip +1.8, halve +0.2 (no gain); in R the flagged entries carry positive summed R in 19 of 24 cells | walk-forward period 52.3 -> 38.8 skip, 45.5 halve (bare) | same pages, FLAG_CHEAPER_ACTIONS_R |
| committee vs table (flag quality, right share) | SUPPORTED as classifier (not a trading lever) | walk-forward, 23 test months | n/a | last six months: committee - table +0.023 [+0.005,+0.042] | n/a | committee - rule +0.30 [+0.25,+0.35]; - (book,side) table +0.02 [0.00,+0.04]; tight counts +0.08..+0.16 over 6 seeds | WALK_FORWARD_BOOTSTRAP, WALK_FORWARD_SEEDS2, WALK_FORWARD_R |

## LONDON
| lever | verdict | base | 3M | 6M | oof-only | walk-forward | pages |
|---|---|---|---|---|---|---|---|
| early cut dial 1 / 2 / 3 | NOT SUPPORTED | K15 engine (EX-LON); event pooled | dial 1 +0.1 [-0.1,+0.8] (inactive); dial 3 +0.9 [-0.4,+2.6], mean -1.4 | dial 1 +0.1; dial 3 +0.9 [-0.4,+4.6], mean -1.2 | event pooled: +0.4 / +1.7 (raises) | none | JUDGE_DRAWDOWN_MANAGED_AL, DIAL_EVENT_BASE_ASIA_LONDON |
| 60-s guard | NOT SUPPORTED | K15 engine | no change | no change | n/a | none | JUDGE_DRAWDOWN_MANAGED_AL |
| take, stop-to-entry, give-back alone | UNTESTED | none (London replay has no one-layer-alone columns; 28 events too few) | - | - | - | London give-back momentum replica done, see page | REPLICA_GIVEBACK_MOMENTUM_LONDON |
| all packs dial 1 / 2 / 3 | NOT SUPPORTED | K15 engine; event pooled | +1.7 / +0.6 / -0.6 [-3.8,+1.5] | +1.7 / +0.6 / -0.6 [-4.8,+2.6] | event pooled -1.5 [-4.5,+0.7] | none | same |
| 3-minute trail rule | NOT SUPPORTED | exact engine; bare | gating every book hurts mean (-2.9 per 100), no drawdown cut | bare walk-forward +1.7..+4.9 R drawdown | n/a | right share rule far below committee | JUDGE_DRAWDOWN_SLOT, JUDGE_DRAWDOWN_BARE |
| fades 15-min gate | UNTESTED | no London fade book measured | - | - | - | - | - |
| entry flag skip / halve, 5 and 10 per 100 | NOT SUPPORTED | bare; managed | -0.1 to -0.4 R drawdown, mean -0.1..-0.6 | same | n/a | none | JUDGE_DRAWDOWN_BARE, JUDGE_DRAWDOWN_MANAGED_AL |
| committee vs table | NOT SUPPORTED (level) | walk-forward | n/a | n/a | n/a | committee - table -0.02..+0.02 | WALK_FORWARD_SEEDS2 |

## NY AM
| lever | verdict | base | 3M | 6M | oof-only | walk-forward | pages |
|---|---|---|---|---|---|---|---|
| early cut dial 1 | NOT SUPPORTED | K15 engine; event v3; matched | -0.6 [-4.8,+0.4] | +1.3 [-3.8,+1.2] | matched oof=1 -1.6 [-2.6,+0.2] | whole history -0.8 [-3.0,+1.9] | JUDGE_DRAWDOWN_MANAGED_NY, DIAL_EVENT_BASE_NY_V3, DIAL_MATCHED_BASE_NY |
| early cut dial 2 | WATCH | K15 engine | -1.3 [-7.0,+0.5] | -1.6 [-6.7,-0.2], mean -0.6 | not run | whole history -1.1 [-5.6,+1.8] | JUDGE_DRAWDOWN_MANAGED_NY |
| early cut dial 3 | WATCH (recent window only; long window: full dial 3 22.8 vs 22.9 R, no lower drawdown, -0.45 R per 100) | K15 engine; event v3; matched | engine -2.8 [-7.5,-0.4], mean -0.74 (45% of the reference mean: fails the cost test); event v3 -4.0 [-7.6,+0.6] | engine -3.4 [-9.3,-1.4], mean -0.5; event v3 -0.7 [-6.0,+2.7] | matched oof=1 -2.3 [-4.4,-0.6]; matched all -2.6 [-5.7,+0.7]; event oof=0 3M -3.0 [-4.8,-0.3] (IN-SAMPLE RISK) | whole history -0.1 [-8.2,+0.2]; the gain is recent only | same three pages |
| cut dial 3 + 30-s guard | NOT SUPPORTED (no better than unguarded) | event v3; matched | -3.4 [-6.7,+1.0] | -0.5 [-4.7,+3.3] | matched oof=1 -1.4 [-3.4,-0.2] | none | DIAL_EVENT_BASE_NY_V3, DIAL_MATCHED_BASE_NY |
| take (dial 3) | NOT SUPPORTED | K15 engine; event; matched | +0.2 [-0.4,+1.6] | +0.2 [-0.5,+1.1] | matched +0.4 [-0.4,+0.7] | none | JUDGE_JOB3_NY, DIAL_MATCHED_BASE_NY |
| stop-to-entry | NOT SUPPORTED | event; matched | change under 0.2 R | same | matched +0.0 | none | DIAL_MATCHED_BASE_NY |
| give-back (dials 1-3) | NOT SUPPORTED | K15 engine; event; matched; retrains | -1.6 / -2.0 / -3.1, intervals reach above zero | flat to worse at dials 2-3 (+0.1 / +1.8) | matched oof=1 -1.0 [-3.5,-0.4], mean +2.45 (engine-trade subset only); matched all +0.1 [-2.2,+1.1] | whole history +0.0 / +2.4 / +6.5 (worse) | JUDGE_JOB3_NY, DIAL_MATCHED_BASE_NY |
| all packs dial 3 | NOT SUPPORTED | K15 engine | alone -2.7 [-8.3,+0.3]; with cut 3: -4.5 [-12.0,-0.8] (YES) | alone +1.2 [-7.0,+4.8]; with cut 3 -2.4 [-11.8,+0.8] | not run | whole history +2.9..+4.2 (worse) | JUDGE_DRAWDOWN_MANAGED_NY |
| 3-minute trail rule per book | WATCH (NY-OFI + NY-NODE, recent weeks) | exact engine with slot | 13.2 -> 9.8, mean +8.7 per 100 | engine window 21.2 -> 21.7 (no gain); gating every book 21.2 -> 32.4 | n/a | right share: committee - rule +0.3, - table level | JUDGE_DRAWDOWN_SLOT, JUDGE_DRAWDOWN_BARE |
| fades 15-min trail gate (NY-FIB / NODE / BOLL) | NOT SUPPORTED | event (06-16..11-05); slot engine | all rows +0.8 [-0.3,+10.3] | +0.1..+3.8; blocked entries are the better ones | engine rows +3.8 [+0.5,+10.1] (raises) | trail data end 11-05 | FADES_EVENT_BASE_NY, FADES_SLOW_TRAIL v1/v2 |
| entry flag skip / halve, 5 per 100 | NOT SUPPORTED | bare | no gain | no gain | n/a | none | JUDGE_DRAWDOWN_BARE |
| entry flag skip / halve, 10 per 100 | WATCH (bare R only) | bare R, no slot | no pass | no pass | n/a | walk-forward 31.9 -> 22.3 skip / 25.6 halve, mean unchanged; in R skipping is not positive (FLAG_ACTION_R) | JUDGE_DRAWDOWN_BARE, FLAG_ACTION_R |
| committee vs table | NOT SUPPORTED (level at the rule's count; bucket table 0.63-0.68 above committee 0.60-0.66 at tight counts) | walk-forward | n/a | n/a | n/a | committee - rule SUPPORTED | WALK_FORWARD_SEEDS2 |

## NY PM  (live coverage 2 to 7%: read with care)
| lever | verdict | base | 3M | 6M | oof-only | walk-forward | pages |
|---|---|---|---|---|---|---|---|
| early cut dial 1 | WATCH | K15 engine; event; matched | -0.9 [-2.1,-0.2], mean +0.2 | -0.3 [-2.0,+0.3] | matched oof=1 -0.0 [-0.6,+0.1]; matched all -1.9 [-2.1,-0.2] | whole history +1.2 [-3.4,+1.9] | JUDGE_DRAWDOWN_MANAGED_NY, DIAL_MATCHED_BASE_NY |
| early cut dial 2 | WATCH | K15 engine | -1.2 [-3.6,-0.3], mean -1.4 | -1.1 [-3.2,+0.2] | not run | whole history -2.4 [-5.9,+1.1] | JUDGE_DRAWDOWN_MANAGED_NY |
| early cut dial 3 | WATCH (recent window only; was 'SUPPORTED' in v2/v3: the 23-month walk-forward does not agree, see v4 block) - recent: every base incl. v4 OOF (3M -3.8 [-8.5,-2.0], 6M -1.6 [-8.2,-1.2]); costs mean R; 2-7% live coverage | K15 engine; event v3; matched | engine -2.0 [-5.0,-1.2]; event v3 -3.7 [-8.0,-1.7] | engine -1.7 [-5.0,-0.9], mean -1.3; event v3 -1.9 [-8.3,-1.2] | matched oof=1 -1.6 [-2.9,-1.0]; matched all -3.8 [-5.6,-1.2]; event oof=0 -3.1 [-6.9,-0.8] (IN-SAMPLE RISK) | whole history -0.6 [-8.1,+0.5] (not established over the long run) | same pages |
| cut dial 3 + 30-s guard | WATCH (no better than unguarded) | event v3; matched | -2.8 [-6.7,-0.8] | -1.3 [-7.2,-0.4] | matched oof=1 -1.0 [-1.9,-0.4] | none | DIAL_EVENT_BASE_NY_V3, DIAL_MATCHED_BASE_NY |
| take | NOT SUPPORTED | K15 engine; matched | +0.1 [-3.0,+3.0] | +0.9 [-2.1,+3.7] | matched -0.3 | none | JUDGE_JOB3_NY, DIAL_MATCHED_BASE_NY |
| stop-to-entry | NOT SUPPORTED | matched | +0.0 | +0.0 | matched -0.2 | none | DIAL_MATCHED_BASE_NY |
| give-back | NOT SUPPORTED (raises drawdown) | K15 engine; matched | +1.2 [-4.7,+1.7] (dial 3) | +3.3 [-3.1,+6.8] (dial 3) | matched oof=1 +1.6 [-0.7,+4.2] | whole history dials 2-3 +3.5 / +5.8; dial 1 -0.5 [-4.2,+1.9] | JUDGE_JOB3_NY, DIAL_MATCHED_BASE_NY |
| all packs dial 3 | NOT SUPPORTED | K15 engine | alone -0.8 [-4.5,+2.2] | alone +2.7 [-2.4,+5.3] | not run | whole history +2.4 [-6.8,+5.2] | JUDGE_DRAWDOWN_MANAGED_NY |
| 3-minute trail rule | NOT SUPPORTED | exact engine; bare | gating every book mean -6.4 per 100, no drawdown cut | bare walk-forward -8.4 R drawdown at -3.2 mean (a cost, not a free gain) | n/a | none | JUDGE_DRAWDOWN_SLOT, JUDGE_DRAWDOWN_BARE |
| fades 15-min gate | UNTESTED | no NY PM fade book measured | - | - | - | - | - |
| entry flag skip / halve, 5 and 10 per 100 | NOT SUPPORTED | bare | raises or leaves drawdown | same | n/a | none | JUDGE_DRAWDOWN_BARE |
| committee vs table | WATCH | walk-forward | n/a | n/a | n/a | committee beats the table by +0.10..+0.12 at tight counts, +0.02..+0.05 at the rule's count (6 seeds) | WALK_FORWARD_SEEDS2 |

## Five things the relay and Josh should take from this
1. (v4: now WATCH, recent window only; the 23-month walk-forward does not agree.) The NY PM early cut dial 3 held across the recent bases (drawdown down on K15, event, matched and v4 out-of-fold bases, interval below zero), at a cost of 1.3 R per 100 of mean R and on a book the live desk reproduces in only 2 to 7% of entries.
2. The NY AM early cut dial 3 lowers the drawdown on the K15 engine rows but not over the whole history and not on the wider 6-month event base: WATCH.
3. Asia: give-back, packs and the 60-s-guard cut dial 1 are leads. On the matched base their size is mostly from in-sample re-entry rows; on out-of-fold rows the intervals touch or include zero. The out-of-fold Asia matched base (666 rows) now exists: the effect survives (-7.6 / -8.8 / -9.1 R) but one stretch (weeks 45-47) and KO-FIB carry it (see new items 1 above).
4. London: nothing in the managed layers lowers drawdown; take / stop-to-entry / give-back alone are untested there.
5. Rules and flags: the 3-minute rule, the 15-minute fade gate and skip / halve on the entry flag lose or are flat in R on the exact engine and the managed base; only NY AM NY-OFI + NY-NODE (recent weeks) and Asia KO-FIB (engine window) are leads. The model classifies better than the rule and (on Asia, NY PM) slightly better than the tables, but that is a right-share result, not an R result.
Not measured anywhere on this page: live-versus-engine exit gap, the slot effect for the managed layers, windows after 11-05 for the trail rules (trail data end), a London matched base, books of the live Asia list that the engine does not trade (AS-PIV, AS-DEPTH, AS-NR7).
