# Morning report, 28 December 2026 (DRAFT v1, written 10:50Z; research only; points and contracts only; replay evidence; nothing here is a live change)

## 1. The one recommendation
Make no live change. Keep v226 as it is. Treat the E4 configurations (bare brackets plus the points scratch, the timed cut and the R-scratch key on LO-BOND) as the research candidates for the owner's three income configurations, and judge them forward in the shadow sidecar, not on more replay. Do not build any adaptive exit, retention rule, portfolio-state rule, health monitor or execution variant from this campaign: none survived its tests. If sizing is chosen by a drawdown budget, add a safety margin of about 40 to 50 percent on the drawdown, because training-window drawdown understated test-window drawdown (a rule fitted to a closing-drawdown budget of 5,000 realised 7,275).

## 2. The benchmark (D8BENCH_v2, per-fill replay, entry one second later, full window 2023-04-03 to 2026-10-16; net / closing drawdown / intraday drawdown)
| Row | Net | Closing DD | Intraday DD |
|---|---|---|---|
| E4 at 50% (Balanced Income) | 134,807 | 5,125 | 6,868 |
| E4 capped at 3 (Balanced Growth) | 120,880 | 5,311 | 6,661 |
| E4 equal-risk 25% (Income Stability) | 76,505 | 4,008 | 5,030 |
| E4 at production lots | 229,868 | 8,627 | 12,498 |
| Bare at production lots | 230,531 | 10,881 | 14,788 |
| Production reconstruction at production lots (v2b) | 63,200 | 6,902 | 8,782 |
The arrival-second entry (optimistic) adds 1.5 to 4.5 percent for bare and E4 and 19 percent for the production reconstruction. The earlier constant-cost scenario (M v5) is 0.8 to 4.1 percent OPTIMISTIC against this per-fill replay; use the table above. The rows are reconciled to the daily and book-day series by an independent reading; the intraday drawdown is engine-internal and only consistency-checked; the day rules are implemented as the relay worded them and not independently re-run.

## 3. What the campaign tested and found (all WEAK, one history of about 3.5 years)
- Adaptive exits, winner give-back rules, sequential policies, width and sizing policies: nothing beats E4 at matched income; the production-side retention-rule lead was a ladder artefact.
- Market-state recognition (five approaches): no finding; Asia shows real but mostly order-free information.
- The discovery engine: after repair it makes no false candidates in 24 validation sets but recovers only large planted structures (about 30,000 to 55,000 points of planted opportunity); every "not found" from it means "not found at this power".
- Portfolio phases: portfolio-state actions, correlation dampers, health monitors and execution variants are not supported; books are about 15 independent bets and are not more correlated in losing periods; an allocation search does not beat plain uniform sizing; a joint NQ and micro-lane allocation is not demonstrated (no micro cost model).
- Stress test (10,000 whole-day block-bootstrap paths): the probability of a losing month over 252 days is about 0.15 to 0.17 for E4 and bare at the same allocation (the production reconstruction 0.29); E4 and bare differ in size, not in the E4 layer.

## 4. Corrections made in this campaign (the auditor's)
The Phase 4 strong-Asia excess is +89 on the same days, not +141, and is within noise for E4; the allocation search used a denser fraction grid than registered and its equal-risk comparison is reading dependent (+14.7 to +26 percent); the earlier claim that three benchmark clauses were not implemented was about an earlier simulator and is withdrawn.

## 5. Validation gaps (what is not shown)
Twenty of the 48 validation sets (the nulls and placebos) and four recoverable sets were not run for lack of space; the false-candidate rate of the repaired discovery engine is 0 in 24 sets (upper bound 14 percent), not shown to be at most 10 percent. The benchmark lacks the committees, the checklist confirmation, the 12 deferred books and the micro lane. The relay still owes the live fill cost by size and session, the checklist rates, live timings, the arrival-quote question and the micro order costs. The allocation families other than the first were not independently reproduced.

## 6. Decisions needed from the owner
The space decision (the repack of the mirror repository; a decision on one of the large RAM-disk folders or a one-run reduction of the large disk's floor); confirmation of the transition to the contingency programme (made at 10:03Z); whether to fund a more powerful discovery engine (a new build with partial actions and finer rows).
