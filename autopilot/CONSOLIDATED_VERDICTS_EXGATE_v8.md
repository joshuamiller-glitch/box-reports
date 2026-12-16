# CONSOLIDATED_VERDICTS_EXGATE_v8 (EX-GATE; v1-v7 stay; research only; clean rewrite, fixes items 1-4, 6, 7 and the rest of CONSOLIDATED_AUDIT_EXGATE_v1)

## HEADLINE (plain)
1. SUPPORTED, and it pays for itself: the Asia packs dial 3 (take + give-back + protect at dial 3) and, inside it, the give-back dial 3 (the give-back alone is SUPPORTED on the long window but its recent 5-week interval touches zero, so by the rule it is WATCH on that base): lower drawdown in 10 of 10 (give-back) and 9 of 10 (packs) quarters over 27 months, mean R UP (+1.05 and +0.61 per 100), intervals below zero under every resampling method. Caveat: out of fold by month and inside the shipped pack's training period; on the unseen Nov-Dec base packs dial 3 passes, give-back alone touches zero.
2. A drawdown reducer WITH A COST, WATCH for deployment: the early cut dial 3 in NY PM (-5.2 R over 30 months, interval below zero, 10 of 10 quarters) and NY AM (-10.7 R, interval method-dependent): it costs 1.4-1.6 R per 100 (28-39% of the mean) and is concentrated in one book per session (NY-OFI, KO-NPA02).
3. NOT SUPPORTED: Asia early cut dial 1 (costs 2.1 R per 100), all London layers, take, stop-to-entry, NY give-back / packs, the entry flag (skip / halve), the 3-minute rule gate, the 15-minute fade gate.
4. THE RELAY SHOULD DO TODAY: keep the shipped packs and the Asia give-back / packs at their strongest dial, leave every early cut off (NY cut dial 3 only if a smaller drawdown is worth 1.4-1.6 R per 100), change nothing in London, turn on no flag or rule gate.

## THE RULE (stated once)
SUPPORTED = the recent live-like base AND the out-of-sample long window both show a lower drawdown with the 90% interval below zero, the mean-R cost is under 25% of the mean (or mean R rises), and the interval does not cross zero under another resampling method. WATCH = one of these fails (state which). NOT SUPPORTED = no drawdown gain, the gain only in-sample or in one window, or the cost outweighs it. UNTESTED = no number. 'Recent live-like base' = the 5-week Nov-Dec matched / live-like copies; 'long window' = EX-LON's 27-month Asia and EX-NYPM's 30-month NY live-like histories (rows out of fold by calendar month, not forward in time). A lever that passes the drawdown test but fails the cost test is called 'drawdown reducer with a cost: WATCH for deployment'. Drawdown = largest fall of cumulative R in exit order; cells are the change against no layer (negative = less drawdown), [90% week-block bootstrap]; cost per 100 = change in mean R per 100 trades; share = cost / the no-layer mean.

## COVERAGE TABLE (live entries reproduced / live entries in the window; fair window from 2026-11-23 23:00 to the end of each engine run; same book, same side, within 60 s, one-to-one)
| base (engine cell / copy named) | Asia | London | NY AM | NY PM | window ends |
|---|---|---|---|---|---|
| K15 cell TL3_V157K_<S>_K15_N | 34 / 159 = 21.4% | 23 / 73 = 31.5% | 47 / 115 = 40.9% | 1 / 42 = 2.4% | 12-09 / 12-02 / 12-09 / 12-08 |
| bare cell TL3_V157BARE_<S>_N | 32 / 159 = 20.1% | 23 / 73 = 31.5% | 28 / 115 = 24.3% | 1 / 42 = 2.4% | same |
| event files (signals before the cap, real/*_K15_*_N) | 56 / 183 = 30.6% | 23 / 73 = 31.5% | 52 / 116 = 44.8% | 3 / 52 = 5.8% | 12-09 / 12-02 / 12-09 / 12-08 |
| matched base (engine copy with the named rule removed: Asia mxre off, NY dcap off) | 45 / 159 = 28.3% | none built | 50 / 115 = 43.5% | 3 / 45 = 6.7% | 12-09 / - / 12-09 / 12-08 |
| live-like copy v5 (EX-NYPM) / LIVELIKE2 (EX-LON) | 34 / 159 = 21.4% | - | 47 / 115 = 40.9% | 3 / 45 = 6.7% | 12-09 |
| live-like copy v6 (v5 + missed books) | - | - | 71 / 115 = 61.7% | 13 / 45 = 28.9% | 12-09 |
| live-like history (27 / 30 months; the Nov-Dec rows carry the coverage) | 34 / 159 = 21.4% (the K15 cell reproduces the same 34 by coincidence of count; computed by two functions) | history ends before the live window | 71 / 115 = 61.7% | 25 / 45 = 55.6% (EX-NYPM: 22 / 42 = 52.4% to 12-08, 25 / 50 = 50.0% to 12-09) | 12-09 |
Base names: the Asia and London managed rows are EX-LON's replay on the bare path with a lots-model (no K15 fixed manager); the NY rows are EX-NYPM's K15 trade with the fixed manager. Months: Asia long base = 2024-07..2026-10 (27 months, no 2025-11) plus Nov-Dec 2026 rows.

## ASIA (long base: 6,207 trades; recent base: Asia live-like 5 weeks, 34 of 159 live entries)
| lever | verdict | recent live-like | long window | cost per 100 (share of the +5.21 mean) | live entries touched | concentration | walk-forward | interval sensitivity |
|---|---|---|---|---|---|---|---|---|
| give-back alone dial 3 | SUPPORTED on the long window; WATCH on the recent base (interval touches zero) | -5.3 [-11.8,+0.6] / +1.19 | -6.8 [-21.7,-1.7]; 10 of 10 quarters | +1.05 per 100 (mean UP, +20%) | 11 of 34 (live-like); 16 of 45 (matched) | leave-one-book-out -4.1..-7.8; no book carries it on the long base (on the 5-week matched base KO-FIB and AS-FADE in weeks 45-47) | picks packs 3 (11 months) or give-back 3 (14), never none: 26.4 vs 33.2 R, -6.8 [-20.6,-0.4] | below zero in 8 of 8 (upper -1.0..-2.9) |
| packs dial 3 (take + give-back + protect) | SUPPORTED | -6.8 [-13.1,-0.7] / +1.44 | -8.9 [-22.7,-2.8]; 9 of 10 quarters | +0.61 (mean UP, +12%) | 16 of 34; 23 of 45 | same | same walk-forward (fixed packs 3: 24.2 R) | below zero in 8 of 8 (upper -1.9..-3.5) |
| early cut dial 1 (and the 60-s guard) | NOT SUPPORTED | -4.7 [-7.3,-0.1] / -0.42 | -4.5 [-3.0,+15.1]; 3 of 10 quarters; without 11-06..11-23 +1.8 | -2.14 (-41%) | 15 of 34; 18 of 45 | KO-FIB, AS-FADE, one stretch | never selected | not run |
| early cut dial 3; take dial 3; stop-to-entry dial 3 | NOT SUPPORTED | nothing | cut 3 +3.1 (raises); take -3.0 [-5.0,+3.5], 4 of 10 quarters; stop-to-entry -0.4 | cut 3 -0.30; take -0.41 | cut 3 5 of 34; take 9 of 34; stop-to-entry 0 (column to be checked) | - | - | - |
| entry flag skip / halve 5 and 10 per 100; book rule (KO-FIB) | NOT SUPPORTED (10 per 100 lowers the drawdown on the matched base only: lead) | live-like +0.9 / -0.1 (10 per 100); rule +4.2 | K15 base raises drawdown (+5.1 / +1.8) | rule -1.4..-2.1 | 1-3 of 25-28 flag-scored live entries | - | - | - |
| 15-min fade gate (AS-FADE, KO-FADE) | NOT SUPPORTED | neutral | +2.4 [-6.6,+8.1] (event base) | mean down | - | - | - | - |

## LONDON (EX-LON history, 2,931 trades; no live window to compare)
| lever | verdict | recent | long window | cost per 100 (share of +1.80) | touched | concentration | walk-forward | sensitivity |
|---|---|---|---|---|---|---|---|---|
| all layers: cut dial 1 / cut dial 3 / packs dial 3 | NOT SUPPORTED | nothing | +0.0 / +13.1 [+0.8,+16.3] / -0.9 [-9.7,+0.3] | cut 3 -1.35 (-75%); packs +0.46 | cut 3 7 of 23 (K15 London) | - | - | - |
| take, stop-to-entry, give-back alone | UNTESTED (no columns) | - | - | - | - | - | - | - |

## NY AM (recent: live-like v6, NY AM 71 of 115 live entries; long: 30-month history, 15,728 trades)
| lever | verdict | recent | long window | cost per 100 (share of +5.09) | touched | concentration | walk-forward | sensitivity |
|---|---|---|---|---|---|---|---|---|
| early cut dial 3 | WATCH for deployment: drawdown reducer with a cost; whole-history interval crosses zero | -5.8 [-9.7,-2.5] / -0.75; history 6M -2.0 [-6.2,+0.5] | -10.7 [-13.0,+0.7]; 10 of 10 quarters (median -3.4) | -1.42 (-28%) (30-s guard version -10.8 / -1.22, -24%) | 19-20 of 47-52 (v5 / v4 base) | NY-OFI (without it -3.3; its live signal is not the lab cell); NY-BLOCK -7.6 | picks none 24 of 24 months | includes zero in 5 of 8 (week L=1, 2, days, per-day); below zero with 4-week blocks and month clusters |
| early cut dial 1; take; stop-to-entry; give-back; packs dial 3 | NOT SUPPORTED | nothing | cut 1 +0.0; give-back +3.6, packs +2.8 (raise) | -0.53 / -0.13 / -0.23 / -0.35 | cut 1 4; take 9-12; give-back 6-7 | - | - | - |
| 3-minute trail rule (NY-NODE only; NY-OFI unconfirmed: lab cell reproduces 0 of 5 live) | WATCH (recent weeks only) | 13.2 -> 9.8 (exact engine, 3M) | engine window no gain (21.2 -> 21.7) | mean +8.7 per 100 (3M) | - | NY-NODE | none | - |
| entry flag skip / halve; 15-min fade gate | NOT SUPPORTED | no gain | no gain / +0.8..+3.8 | - | 1 of 24 | - | - | - |

## NY PM (recent: live-like v6, 13 of 45; history v2: 25 of 45 = 55.6%; long: 30-month history, 5,232 trades)
| lever | verdict | recent | long window | cost per 100 (share of +4.18) | touched | concentration | walk-forward | sensitivity |
|---|---|---|---|---|---|---|---|---|
| early cut dial 3 | SUPPORTED as a drawdown reducer, fails the cost test: WATCH for deployment | -6.1 [-12.4,-2.5] / +2.07 (v6); history 3M -4.0 [-15.2,-3.0], 6M -5.3 [-16.3,-2.7] | -5.2 [-12.0,-1.6]; 10 of 10 quarters (median -2.5) | -1.64 (-39%) | 2 of 3 (v5 base; not recomputed on the history base) | KO-NPA02 (without it -1.9); NP-DOW not a carrier (-5.0) | picks none 23 of 24 months | below zero in 7 of 8; crosses zero with 1-month clusters (+1.0) |
| early cut dial 1; take; stop-to-entry; give-back; packs dial 3 | NOT SUPPORTED | nothing that holds | cut 1 -0.9 [-6.6,+2.0]; give-back -1.7 [-7.6,+2.5]; packs -1.0; take +2.2 | -0.70 / -0.29 / -0.11 / -0.31 | 1-3 of 3 | - | - | - |
| 3-minute rule; entry flag; fades | NOT SUPPORTED | - | raises or leaves drawdown | gate every book -6.4 per 100 | 0 | - | - | - |

## CLASSIFIER (not a trading lever)
Committee vs rule vs table (walk-forward, 23 months): the 2-member committee beats the 3-minute rule everywhere (+0.30 right share in Asia) and the (book, side) table in Asia (+0.02..+0.03) and NY PM (+0.10..+0.12 at tight counts); level in NY AM and London. SUPPORTED as a classifier; in R the flagged entries are not worse than the rest (FLAG_ACTION_R: skip / halve not positive).

## CAVEATS (once)
Rows are out of fold by calendar month (models trained on the other four folds, which include later months): not a forward test. The shipped pack / committee was trained on the lab history, so months 2024-07..2026-10 sit inside its training period; only the Nov-Dec 2026 rows were unseen. NY scores come from a reduced committee (corr. of walked base R with the engine's R 0.87-0.89). The Asia windows (3M, 6M, whole) share the same 33.2 R reference drawdown (the 11-06..11-23 stretch): recurrence is shown by the quarters, not by the windows. The no-layer drawdown of each long base sits in one stretch, so bootstrap intervals are one-sided around the point estimate. Dollar translation: LEVERS_IN_LIVE_DOLLARS_EXGATE_v1 ($20 per NQ point assumed). Not measured: live-vs-engine exit gap, the shipped pack's exact training cut-off, a forward re-fit.
Pages behind this one: DIAL_LIVELIKE_HISTORY_ASIA_LONDON_EXGATE_v1, DIAL_LIVELIKE_HISTORY_NY_EXGATE_v2, DIAL_LIVELIKE_NY_V6_EXGATE_v1, DIAL_LIVELIKE_ASIA_EXGATE_v1, DIAL_MATCHED_BASE_ASIA_OOFALL / ROBUST_EXGATE_v1, ENTRY_FLAG_NEW_BASES_EXGATE_v1, INTERVAL_SENSITIVITY_EXGATE_v1, LEVERS_IN_LIVE_DOLLARS_EXGATE_v1, MATCH_RATE_HARNESS_EXGATE_v5, JUDGE_DRAWDOWN_MANAGED_NY / AL, JUDGE_DRAWDOWN_SLOT, FADES_EVENT_BASE_NY / ASIA, WALK_FORWARD_BOOTSTRAP / SEEDS2, FLAG_ACTION_R, NY_CUT_WINDOW_WF_EXNYPM_v3 (a 23-month EX-NYPM event-stream test on which the full cut dial 3 does not lower the drawdown (NY AM 22.8 vs 22.9, NY PM 15.6 vs 14.4): a different base (accepted-row event stream, walked rows corr. 0.90) from the live-like history; the live-like history is closer to the live book but concentrated in NY-OFI / KO-NPA02). History of verdicts: NY PM cut dial 3 SUPPORTED (v2) -> WATCH recent only (v4) -> drawdown reducer with a cost (v6); Asia give-back / packs WATCH (v2) -> SUPPORTED (v5).
