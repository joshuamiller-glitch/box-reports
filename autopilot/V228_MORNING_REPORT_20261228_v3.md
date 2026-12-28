# Morning report, 28 December 2026 (version 3, written 17:30Z; research only; points and contracts only; replay evidence, one history of about 3.5 years; nothing here is a live change)
Version 3 replaces version 2. Changes: the adaptive programme is reclassified (the owner's 15:24Z correction); the conclusions are separated six ways instead of four; new results since 12:50Z are included (book agreement, the 00A.2e reconciliation, D8BENCH v3 with the micro lane, matched income, the 506-day table, the E4 build and the sidecar tests, the auditor's reproductions).

## 1. The one recommendation
Make no live change. Keep v226 as it is. The E4 configurations (bare brackets plus the points scratch, the timed cut and the R-scratch key on LO-BOND) remain the research candidates for the three income configurations, to be judged forward in the shadow sidecar. Nothing adaptive is demonstrated; the discovery engine's power and action space are not yet adequate to say more, and the engine is being developed further (planted-advantage validation, graduated reductions, joint exit-plus-size). If sizing is chosen by a drawdown budget, add a safety margin of about 40 to 50 percent on the drawdown (a rule fitted to a closing-drawdown budget of 5,000 realised 7,275 in the test windows).
Adaptive programme classification (owner's words): INCONCLUSIVE — RESEARCH ENGINE POWER AND ACTION-SPACE LIMITATIONS. The earlier statement that it was "closed as evaluated" is withdrawn.

## 2. The six-way separation (each item with its evidence status)
**Demonstrated economic improvement:** none. (E4 has lower closing drawdown than bare at matched income on the full history; on the 506-day pool it is mixed on weekly 10th percentile and worst 20 days: not a demonstrated improvement on all measures.)
**Promising but unconfirmed:**
- Book agreement: the raw average result rises from 3.2 to 13.4 points per contract with 0 to 3+ agreeing books (E4); within-day coefficient +0.042 R per book with book and day effects only, +0.094 with portfolio-state controls (both reproduced by the auditor), +0.097 with tape controls (not independently reproduced); a boosted-tree test passes the registered rule in two sessions on E4 (Asia, NY PM) but is order-sensitive and below the minimum detectable effect (about 0.005 to 0.007 nats). Use for sizing: untested.
- E4 as a shape: smoother income than the production reconstruction at the same loss budget on the stress test.
**Adequately tested negative:** explicit market-state definitions and temporal-order controls for prediction (no lift at about 0.003 nats or more); gain-retention prediction (lifts -0.0096 to +0.0010); a linear agreement lift beyond the controls (P1 +0.0011, not above nulls); portfolio-state actions, correlation dampers and health monitors at the power tested.
**Insufficient detection power:** the discovery engine for improvements of 2 to 20 percent of the benchmark (no planted size in that range was recovered; only planted structures of about 235 to 336 percent of the test-window net were; false candidates 0 of 24, upper bound 14.2 percent); absorption and replenishment, failed auctions, structural rejection as single states (too few rows); latent-state and ordered-sequence models (pass in one session only); agreement during the trade.
**Incomplete implementation:** the benchmark lacks committees, the live checklist confirmation (about -26 percent of the production-manager net in an earlier ablation), the 12 deferred books, the relay's voter skip and gated-books rule (not implemented as worded), micro costs; value migration columns built but not in any registered model; mechanism-conditioned management descriptive only; the sidecar's NT8 side (blocked by VPS access); 24 planted validation sets and the 84 action-family sets (blocked by space).
**Untested:** value migration, mechanism-conditioned management as an action, state-conditioned retention, agreement used for sizing, the selective wide-spread wait forward, the costed micro lane.

## 3. The benchmark (D8BENCH_v2 / v2b, per-fill replay, entry one second later, 2023-04-03 to 2026-10-16; net / closing drawdown / intraday drawdown)
| Row | Net | Closing DD | Intraday DD |
|---|---|---|---|
| E4 at 50% (Balanced Income) | 134,807 | 5,125 | 6,868 |
| E4 capped at 3 (Balanced Growth) | 120,880 | 5,311 | 6,661 |
| E4 equal-risk 25% (Income Stability) | 76,505 | 4,008 | 5,030 |
| E4 at production lots | 229,868 | 8,627 | 12,498 |
| Bare at production lots | 230,531 | 10,881 | 14,788 |
| Production reconstruction at production lots (v2b) | 63,200 | 6,902 | 8,782 |
The entry convention effect (touch0 against touch1 of the same row, same engine): bare +1.7 to +4.9 percent, E4 +2.3 to +4.8 percent, production reconstruction +9.4 to +18.2 percent, by allocation. The constant-cost scenario (M v5) is 0.8 to 4.1 percent OPTIMISTIC against the per-fill replay. Status: 300 of 300 combined cells and 270 of 270 ladder cells reproduce from the daily series (auditor); the E4 build test passes (four reference rows exact); the intraday drawdown is engine-internal; the day rules are implemented as worded with the departures listed in the discrepancy file (v2 corrected).

## 4. Matched income (four families, both pools)
Of 16 target-by-family cells per pool, 4 can be bracketed and 12 cannot be matched: the production family tops out at 63,200 (59,204 on 506 days) while E4 and bare start near 76,500 (73,200): neither can be placed at the other's income, so "E4 beats production at matched income" cannot be tested on this ladder. Where bare brackets E4's income, E4 has lower closing drawdown (10 to 21 percent at the three interpolated incomes) and a better worst week at every bracketed income; the weekly 10th percentile and worst 20 days are mixed and the full-history advantage of E4 capped at 3 does not hold on the 506 days.

## 5. The 506 full-composition days beside the full history
Every row of the benchmark on both windows, monthly returns month by month, five worst weeks, concentration (top book, top three, top session, top month) and the auditor's reproduction are in the Priority 5 table. Reproduced by the auditor: net, closing drawdown, monthly cells, worst weeks, concentration shares; not reproduced: the last-print intraday drawdown on the 506-day pool (21 to 119 points). On the 506 days the monthly loss probability is lower for every row (E4 at 50%: 0.068 against 0.150), and the production reconstruction is less smooth than E4 in both pools.

## 6. Micro lane (gross, without micro costs)
In NQ-equivalent units (one NQ = ten MNQ) the lane alone is 100,568 contract-points gross with closing drawdown 4,674; added to E4 at production lots it gives 330,436 net and 7,893 closing drawdown (NQ alone 229,868 / 8,627). The costs, lane definitions and the 300 percent open-risk limit are unverified; an assumed round-trip cost of 0.1 to 1.0 point per MNQ lowers the lane net to 98,906 to 83,950. This is NOT a finding.

## 7. Section 00A.2e reconciled
CORRECTED. The identity (continuing value = sum over terminal outcomes of probability times result net of costs) holds exactly in all 192 session cells (reproduced by the auditor). The target probability is below the fixed-distance break-even in every cell, but that formula assumes every miss loses the full remaining stop; in bare and E4 only 37 to 43 percent of non-target outcomes are the full original stop and the actual loss is about 52 percent of the remaining downside, so continuing pays wherever the target probability exceeds the actual break-even (all bare and E4 cells but two). In production management continuing is negative or weighting-dependent near the target (90 to 95 percent of the target; the sign changes with trade, contract or book weighting).

## 8. Implementation deliverables
E4 specification (ON or OFF for every mechanism, three allocation rules in whole contracts): paged. Configurable E4 research build (selectable management and allocation, settings file, test, rollback): on the box, source not paged; test PASS (auditor re-ran it); the safeguard gate is in the runner and the engine entry scripts refuse to start with a day-rule flag off. Sidecar reference service, playback test, synthetic fixture test and latency note: on the box, status page paged; blocked by VPS access: the NT8 side. Shadow log schema v2 (day rules, selective-spread lead): paged. Frozen lead register (selective wide-spread entry): on the box.

## 9. Corrections made in this campaign
The Phase 4 strong-Asia excess is +89 (not +141); Phase 8 is descriptive only (grid density, chain multiplier, weight bug, tilt effect); the claim that three clauses were not implemented was about an earlier simulator; "joint bad days exceed independence" is withdrawn; the voter skip and gated-books rule were listed as implemented in the first v2 README and are not; the engine's action count is 12 (not 13); the entry-convention and Asia re-entry discrepancy sizes were corrected after audit; the book-agreement readings "no finding" and "explained by across-session comparisons" were withdrawn; the "adaptive programme closed" statement is withdrawn.

## 10. Validation gaps
16 of 21 chain books have no results before 2024-11-01 (only 506 of 906 days have 15 or more books). The relay still owes the live fill cost by size and session, the arrival-quote answer, the micro order costs, the checklist rates, the live timings and the sidecar details. Twenty-four planted validation sets are blocked by space. Several allocation families and every micro-lane figure are not independently reproduced. Everything is one history.

## 11. Decisions needed from the owner
(a) Whether the denied percent-scale detection-table script may be run (the permission classifier denied it twice; not worked around). (b) How source files (sidecar, E4 build) are to be delivered given the rule that no source goes into the public mirror. (c) The remaining storage steps in the storage plan for the RAM-disk builds. (d) Whether the large disk's file permissions should be tightened now that a second research user exists. (e) The login of the second research user's tool is the owner's to run.
