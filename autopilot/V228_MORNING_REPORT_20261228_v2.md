# Morning report, 28 December 2026 (version 2, written 12:50Z; research only; points and contracts only; replay evidence, one history of about 3.5 years; nothing here is a live change)

## 1. The one recommendation
Make no live change. Keep v226 as it is. Treat the E4 configurations (bare brackets plus the points scratch, the timed cut and the R-scratch key on LO-BOND) as the research candidates for the three income configurations, and judge them forward in the shadow sidecar, not on more replay. Build nothing adaptive from this campaign: no adaptive exit, retention rule, portfolio-state rule, health monitor, allocation rule or execution variant survived its tests. If sizing is chosen by a drawdown budget, add a safety margin of about 40 to 50 percent on the drawdown (a rule fitted to a closing-drawdown budget of 5,000 realised 7,275 in the test windows).

## 2. The benchmark (D8BENCH_v2 / v2b, per-fill replay, entry one second later, 2023-04-03 to 2026-10-16; net / closing drawdown / intraday drawdown)
| Row | Net | Closing DD | Intraday DD |
|---|---|---|---|
| E4 at 50% (Balanced Income) | 134,807 | 5,125 | 6,868 |
| E4 capped at 3 (Balanced Growth) | 120,880 | 5,311 | 6,661 |
| E4 equal-risk 25% (Income Stability) | 76,505 | 4,008 | 5,030 |
| E4 at production lots | 229,868 | 8,627 | 12,498 |
| Bare at production lots | 230,531 | 10,881 | 14,788 |
| Production reconstruction at production lots (v2b) | 63,200 | 6,902 | 8,782 |
The arrival-second entry (optimistic) adds 1.5 to 4.5 percent for bare and E4 and 19 percent for the production reconstruction. The earlier constant-cost scenario (M v5) is 0.8 to 4.1 percent OPTIMISTIC against this per-fill replay: use this table. Status: the rows are reconciled to the daily and book-day series by an independent reading (all cells checked reproduce); the intraday drawdown is engine-internal and only consistency-checked; the day rules are implemented as the relay worded them, with marks gross of fee and slip, and were not independently re-run; the benchmark lacks the committees, the checklist confirmation, the 12 deferred books and the micro lane.

## 3. Income stability (10,000-path block-bootstrap stress test; descriptive; paths are not independent evidence)
Probability of a losing synthetic month over 252 days, E4 at 50% / capped at 3 / equal-risk 25%: 0.150 / 0.151 / 0.162 on the full 906-day pool and 0.068 / 0.071 / 0.081 on the 506 days with 15 or more books active (the full 21-book portfolio: 2024-11 to 2026-10, one stretch that includes March 2026). The production reconstruction: 0.287 (0.222 on the 506 days). Closing-drawdown 95th percentile (full pool / 506 days): E4 at 50% 6,111 / 6,742; E4 capped at 3 5,759 / 6,466; E4 equal-risk 25% 4,503 / 5,054; production reconstruction 9,421 / 10,602. The full pool overstated the monthly loss frequency and understated the drawdown size of the full portfolio. UNCHANGED in both pools: E4 and bare at the same allocation are within 0.01 of each other (the difference is size, not the E4 layer); the production reconstruction and the uniformly reduced production rows are clearly less smooth; under expectancy -25 percent plus cost +25 percent the 5th-percentile 252-day net stays positive for E4 and bare and negative for the production reconstruction.

## 4. What the campaign tested and found (all WEAK)
- Adaptive exits, winner give-back rules, sequential, width and sizing policies: nothing beats E4 at matched income; the production-side retention-rule lead was a ladder artefact.
- Market-state recognition (five approaches): no finding; Asia shows real but mostly order-free information.
- The discovery engine: after repair it makes no false candidates in the 24 validation sets run (upper bound 14 percent) but recovers only large planted structures (about 30,000 to 55,000 points of planted opportunity; early-adverse structures from about 30,000); some structures of 18,000 points are not recoverable by any rule on its state columns. Every "not found" from it means "not found at this power".
- Portfolio phases: portfolio-state actions, correlation dampers, health monitors, allocation families and execution variants: none supported; the books are about 15 independent bets and not more correlated in losing periods; same-direction agreement marks better entries (trend days; no causal reading); a joint NQ and micro-lane allocation is not demonstrated (the lane earns about 0.6 gross points per micro contract against an NQ round-trip cost near 1.0 point; no micro cost model).
- Execution: the cost decomposition reproduces (execution cost 16.9% of gross: entry size extras 5.4, exit size extras 1.5, stop shortfall 5.7 (not reachable by rule), fee 5.1); nothing recoverable is demonstrated; a selective entry wait is a lead with no mechanism and cannot be confirmed forward.

## 5. Corrections made in this campaign (the auditor's and the analysts')
The Phase 4 strong-Asia excess is +89 on the same days (not +141) and includes zero for E4; Phase 8's first frontier had a denser fraction grid than registered, a chain-multiplier choice that moved the equal-risk comparison (+20.6% under the auditor's convention, not +14.7%) and a weight bug in the first fold, and its one exception (session multipliers at one budget) is a tilt effect (91% of random tilts beat uniform sizing there): Phase 8 is descriptive only; the claim that three benchmark clauses were not implemented was about an earlier simulator and is withdrawn; the stress-test figures on the full pool were mixed-composition (see section 3).

## 6. Validation gaps (what is not shown)
16 of the 21 chain books have no results before 2024-11-01, so only 506 of 906 days (56%) have 15 or more books active: fold-wise results in every phase are partly a composition effect. Twenty of the 48 validation sets (the nulls and placebos) and four recoverable sets were not run for lack of space: the repaired engine's false-candidate rate is 0 in 24 sets, not shown to be at most 10 percent. The relay still owes the live fill cost by size and session, the checklist rates, live timings, the arrival-quote answer (the question is paged), the micro order costs and the sidecar details. Several allocation families were not independently reproduced. Everything is one history.

## 7. Decisions needed from the owner
The space decision (the repack of the mirror repository; a decision on one of the large RAM-disk folders or a one-run reduction of the large disk's floor); confirmation or correction of the transition to the contingency programme (made at 10:03Z); whether to fund a more powerful discovery engine (a new build with partial actions and finer rows); and whether the E4 configurations are to be shadowed forward as in section 1.
