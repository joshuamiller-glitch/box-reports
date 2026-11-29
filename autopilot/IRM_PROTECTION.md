# IRM_PROTECTION (top block, final as of 03:40Z Sun 29 Nov)

**PLAIN SUMMARY FOR JOSH.** These inverted-R books take a small profit (4-6 pt) about 88-98% of the time and the money is lost in the few trades that go wrong, which sit in the 60-minute or end-of-session exits (the 150 pt stop itself is hit in under 1 trade per 100). What works: very little, and what does is small. Holding to the session bell instead of cutting at 60 minutes is better on seven of the ten books (NY09, NY01, NY10, NY05, AS04, AS02, NP06; it ties on NP03) and worse on NY06 and NY07; on NY09 an entry gate that skips trades against a day that has already moved the other way lifts income per unit of drawdown from 11.7 to 21.5 (in-sample: it helped fold B and hurt fold A, so treat it as a lead); on NP06 a trailing-stop version cuts drawdown by 71% for 14% less income (also only a lead, checked on record-level data only). What does NOT work: cutting early, in every form I tried (stops of 3-45 pt, selling half the position at -3 to -8 pt, scratch rules, speed cuts, time pulls when the target is slow, trailing stops, screens from ES/RTY/YM, order-book imbalance). The reason is that the winners need room: in NY09, for example, 44% of trades go 5 pt or more against the entry before they reach the 4 pt target, so any early cut takes out winners as often as it takes out losers, and the winners it takes out are worth more than the losses it saves. A first report claimed a 2-5x gain from a half-position cut at -5 pt; that was a bug in my simulator (it forgot the loss on trades that later hit target) and is retracted below. The long stacks of keys I found in-sample did not hold up on the later period (fold B) on 9 of 10 books.

**WHAT IS VALIDATED, AND HOW.** Validation = the IRM replay run side by side with the IR2 tick-tape scorer (IR2_events.run_events, the same scorer that produced the ranking) on the same signals, 150 ms delay, 1 lot, 42 months; trade count, net $ and max DD must agree to the cent. All 22 runs cross-checked agree to the cent and 11 of the 12 rows below are marked YES (file irm/IRM_xcheck.csv, code/irm/IRM_xcheck.py): for each ranked book both exits (60 min and bell), and NY09 with the trend 0.5 gate on both exits (the gate is applied to the signal list by IRM, the trades are then run by the IR2 scorer). The scorer shares the entry / exit fill code with IRM, so this validates the replay and the bookkeeping (counts, net, DD, the bell and 60-minute handling), not an independent exchange model. NOT validated that way: the NP06 lead (the IR2 scorer has no step / kmax / trail), every other key row in the file, and all out-of-sample numbers (they use the IRM replay only). The exact definitions of every key are in autopilot/IRM_KEY_DEFINITIONS.md.

**THE SINGLE BEST SURVIVING ITEM PER RANKED BOOK** (1 lot, tick tape, order delay 150 ms, income after slippage and commission; NY06 and NY07 keep the 60-minute exit, the others the bell; NP03 is a tie on income/DD, the bell row has the higher income):

| book | final item (hold rule) | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | checked to the cent against the IR2 scorer (count, net, DD) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | hold to the session bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 0.17 | -3,005 | -2,930 | YES |
| IR_NY01 | hold to the session bell | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 0.21 | -3,005 | -4,145 | YES |
| IR_NY06 | 60-minute exit | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 0.34 | -3,005 | -2,930 | YES |
| IR_NY10 | hold to the session bell | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 0.85 | -3,020 | -3,005 | YES |
| IR_NY05 | hold to the session bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 0.51 | -3,005 | -3,005 | YES |
| IR_AS04 | hold to the session bell | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 0.65 | -3,005 | -4,250 | YES |
| IR_AS02 | hold to the session bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0.00 | -2,020 | -2,020 | YES |
| IR_NP03 | hold to the session bell | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 0.23 | -3,005 | -2,779 | YES |
| IR_NP06 | hold to the session bell | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 0.36 | -3,005 | -2,930 | YES |
| IR_NY07 | 60-minute exit | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 0.18 | -3,005 | -3,005 | YES |
| IR_NY09 | hold to the bell + trend0.5 entry gate | 578 | 36,152 | 1,685 | 21.5 | 18,523 | 17,630 | 4,735 | 0.00 | -1,685 | -1,685 | YES |
| IR_NP06 | LEAD: bell + step(25% of target -> stop to entry-10 pt) + kmax 2 + trail 50% instead of target | 1134 | 21,731 | 1,453 | 15.0 | 11,323 | 10,409 | 4,179 | 0.00 | -715 | -645 | NO (IRM replay only; the IR2 scorer has no step / kmax / trail) |

Reading: for nine books the final item is only the exit rule (the books' own bare rows with the hold-time choice); the only additions are NY09 trend 0.5 (lead, in-sample) and NP06 (lead, not validated against the scorer). Fold A / fold B / L6M are all positive in every row. Everything below this block is the working record: the RETRACTION first, then the first report (its half-lot-cut parts void), ADDENDA A (withdrawn) and B (void), and ADDENDUM C (corrected results).

---

# RETRACTION (IRM, 02:33Z Sun 29 Nov): EVERY RESULT THAT USES THE HALF-LOT CUT (part5pt / `part`) IN THIS FILE IS WRONG - DO NOT CODE FROM IT
Found while checking why 44% of trades touch -5 pt at tick level but the half-lot cut fired on only 13 of 605 NY09 trades: a bug in code/irm/IRM_core.py credited a trade that exits at TARGET after a half-lot cut with the full-lot target profit and dropped the half-lot cut loss (only the target-exit branch; stop, time, bell and managed exits were correct). Fixed at 02:48Z. Corrected NY09 hold-to-bell (1 lot equivalent): bare 35,102 / DD 3,005 = 11.7; with the half-lot cut at -3 / -5 / -10 / -20 / -49.5 pt: 15,029 / 9.4, 16,254 / 9.9, 17,164 / 9.9, 18,742 / 9.0, 24,829 / 12.3 (not the 39,044 / 25.1 reported). NY05 24,061 / 4.0 -> 6,503 / 1.7; NY06 18,311 / 3.9 -> 3,136 / 1.1; AS02 14,388 / 4.6 -> 3,958 / 2.1. The half-lot cut HURTS income / DD at every small threshold: most winners dip 5 pt first. INVALID: ADDENDUM B in full (B0-B8, the hand-off table B1, the out-of-sample, run-merged, pricing and delay tables for part5pt), every stack row containing part5pt / part* (first report: all "best stack" rows except those without part; summary table), ADDENDUM A is separately withdrawn. NOT affected (no part key): the hold-time tables, stop-size tables, pull rules, every other single key's row, the fold-A pick WITHOUT the half-lot cut (it already failed out-of-sample), the in-sample "does not help" lists. A full re-run is in progress; its results will replace this file's conclusions in ADDENDUM C. The relay must not take part5pt or any stack containing it into a Sunday spec.

# IRM_PROTECTION: full-stop protection of the ranked inverted-R books on the tick tape (W-IRM; orders 2150Z, 2318Z, 2321Z; research only)

Basis: tick tape 2023-04..2026-10 (43 months), each book at its manifest target / 150 pt stop and the entry order that won on the tick tape (stop-market +1 pt etc.), 150 ms order delay on entry, protective orders and managed market exits, 1 lot, commission $4.84 per round trip, slippage in every fill. Manager clock = once per second after the fill (as the engine manager), resting stop/target checked on every print. Bare row reproduces the IR2 ranking table to the dollar (NY09 32,752 / DD 3,005). Code: code/irm/IRM_core.py (+ IRM_cfg / IRM_run / IRM_greedy / IRM_final / IRM_steps). Data: irm/IRM_singles.csv (every key alone, every book), irm/IRM_stops.csv, irm/IRM_vec_<book>_bell.csv (trade-by-trade vector of the delivered stack).
Judge: income after slippage and commission / max DD first; fold A (2023-04..2025-03) and fold B (2025-04..2026-10) and last 6 months all positive; date-shift luck (20 shifts of +-1..10 days, same management, minimum possible p = 0.048). "Stop-outs" = exits at the resting stop at its original level; "losing non-target exits" = every loser that did not leave at target (stop, time, bell, managed).
**SUPERSEDED IN PART BY ADDENDUM B (end of file): out-of-sample, run-merged and priced results; ADDENDUM A (1-lot stacks) is withdrawn; IR_AS02 and IR_AS04 stack numbers in their sections are the pre-correction ones.**
READ FIRST (honest limits): these books win 88-98% of trades at a 4-6 pt target, so each has only 14-110 losing exits in 42 months. Keys are picked among ~230 variants on those few losers: the pick is in-sample. The checks are (a) fold A-only pick tested on fold B, (b) the date-shift luck run on the picked stack, (c) the lift being the same sign on both folds. A pick is a LEAD, not proof. The hold-to-bell exit is a first-class baseline beside 60 min (coordinator note 00:00Z): the bell row is shown for every book.
Event books carry no own bar type, so "time-to-target in bars" is not defined for them; bar-book survivors follow in a later pass. The in-time rules use minutes (and fixed 2/5/10/15/30 min references).
Key mapping used below: part = relay key `part` (half the lots at market; needs >= 2 lots, live books run 2); cutat = relay key `cutat`; trend = entry-side trend gate (relay 1911Z "still to add"); tstop/TSP = time exit; others as IR_MANAGEMENT_KEYS.


## SUMMARY TABLE (1 lot, tick tape, 150 ms; income after slippage and commission / max DD; both folds and L6M positive in every row shown)

| book | bare 60 min: income / DD = ratio | bare bell: income / DD = ratio | best single key: ratio | best stack (hold-to-bell base): income / DD = ratio, A / B / L6M | stop-outs per 100 bare -> stack | largest loss bare -> stack | worst day bare -> stack | luck p | same stack from the 60-min base (ratio) |
|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | 32,752 / 3,005 = 10.9 | 35,102 / 3,005 = 11.7 | part5pt 24.2 | part5pt+trend0.5+cut15m_75pt = 38,722 / 845 = 45.8, 20,885 / 17,837 / 4,735 | 0.2 -> 0.0 | -3,005 -> -845 | -2,930 -> -845 | 0.05 | part5pt+trend0.5+tx90m+cut15m_75pt 45.8 |
| IR_NY01 | 17,692 / 4,145 = 4.3 | 19,397 / 4,145 = 4.7 | part5pt 11.4 | part5pt+scr60_b2+chand3 = 21,877 / 855 = 25.6, 10,982 / 10,895 / 4,817 | 0.2 -> 0.0 | -3,005 -> -855 | -4,145 -> -855 | 0.05 | part5pt+scr60_b2+chand3 25.6 |
| IR_NY06 | 21,691 / 4,307 = 5.0 | 18,311 / 4,712 = 3.9 | part5pt 21.6 | part5pt+tstep10m_25 = 37,647 / 1,407 = 26.8, 19,058 / 18,589 / 5,567 | 0.3 -> 0.0 | -3,005 -> -1,225 | -2,930 -> -1,117 | 0.05 | part5pt+tstep10m_25 26.8 |
| IR_NY10 | 28,843 / 7,072 = 4.1 | 31,608 / 7,072 = 4.5 | part5pt 17.4 | part5pt+tstep5m_25+stop120 = 45,689 / 1,389 = 32.9, 23,308 / 22,381 / 9,968 | 0.8 -> 0.3 | -3,020 -> -1,335 | -3,005 -> -1,335 | 0.05 | part5pt+tstep5m_25+stop120 32.9 |
| IR_NY05 | 22,576 / 5,960 = 3.8 | 24,061 / 5,965 = 4.0 | part5pt 21.0 | part5pt+tstep10m_25 = 55,660 / 1,917 = 29.0, 27,042 / 28,618 / 12,335 | 0.4 -> 0.0 | -3,005 -> -1,497 | -3,005 -> -1,382 | 0.05 | part5pt+tstep10m_25 29.0 |
| IR_AS04 | 5,885 / 5,523 = 1.1 | 10,889 / 6,431 = 1.7 | part5pt 8.0 | part5pt+cut5m_20pt+imb10s_0.3 = 19,046 / 835 = 22.8, 5,126 / 13,920 / 5,778 | 0.2 -> 0.0 | -3,005 -> -835 | -2,930 -> -760 | 0.05 | part5pt+cut5m_20pt+trend0.5 21.7 |
| IR_AS02 | 7,793 / 1,921 = 4.1 | 14,388 / 3,138 = 4.6 | part5pt 13.6 | sup0.4_3s+part5pt = 16,868 / 636 = 26.5, 5,409 / 11,459 / 4,375 | 0.0 -> 0.0 | -1,160 -> -585 | -1,160 -> -585 | 0.05 | part5pt+tx90m+xs2_uw15 17.3 |
| IR_NP03 | 13,974 / 3,299 = 4.2 | 15,939 / 3,801 = 4.2 | part5pt 13.0 | part5pt+spd25pt_60s+step_f75_g10pt+pull_mkt_fix30m = 17,574 / 671 = 26.2, 10,912 / 6,663 / 3,303 | 0.2 -> 0.0 | -3,005 -> -552 | -2,779 -> -637 | 0.05 | part5pt+xs1_uw5+vol2 24.0 |
| IR_NP06 | 21,209 / 4,443 = 4.8 | 25,382 / 4,998 = 5.1 | part5pt 20.8 | part5pt+pull_scratch_fix15m+kmax2 = 39,726 / 1,460 = 27.2, 20,811 / 18,916 / 5,712 | 0.1 -> 0.0 | -3,005 -> -1,202 | -2,930 -> -1,127 | 0.05 | part5pt+pull_scratch_fix15m+kmax2 27.2 |
| IR_NY07 | 20,079 / 3,628 = 5.5 | 19,979 / 4,934 = 4.0 | part5pt 17.2 | part5pt+cut5m_10pt+recov30pt_b7.5 = 21,587 / 977 = 22.1, 6,690 / 14,897 / 7,511 | 0.2 -> 0.0 | -3,005 -> -895 | -3,005 -> -820 | 0.05 | part5pt+vol2 19.3 |

Reading it: (1) the one key that matters everywhere is the half-lot cut at -5 pt (part5pt, relay key `part` at -0.033 R): in these books a winner almost never goes 5 pt against the entry (they fill at the 4 pt target within seconds), while a loser that has gone 5 pt against rarely comes back, so half the position leaves at about -$30 instead of -$600 to -$3,000; income/DD rises 2-5x alone (NY09 10.9 -> 24.2, NY05 3.8 -> 21.0, NP06 4.8 -> 20.8) and the largest loss halves. It needs >= 2 lots (live = 2); a 1-lot alternative is in ADDENDUM A below. (2) Full stops: 0-1 per 100 bare, 0 after the stacks; the large losses are time exits and bell exits at a loss, not the 150 pt stop. (3) Hold time: the bell exit beats 60 min on NY09, NY01, NY10, NY05, AS04, AS02, NP03, NP06 and loses on NY06 and NY07 (bell 3.9 vs 5.0, 4.0 vs 5.5) as a bare row; inside a stack with tstep / cut / chandelier the time exit stops mattering (identical stacks from either base for NY09, NY01, NY06, NY10, NY05, NP06). (4) Pull rules from the winners' own time-to-target (p75/p90/p95, market / scratch / only-if-under-water) cost income on every book alone because the slow winners are worth more than the losers released; the only pull that survives in a stack is fixed 15-30 min on NP03/NP06. (5) Tight stops (3-45 pt) kill every book: the winners need room, stop 120 pt is the only stop change that holds (NY09, NY10 in stack). (6) Date-shift luck: every stack beats all 20 shifted placements (p 0.048 = the minimum); this does not discriminate between keys, only says the entry edge is real after management. (7) IN-SAMPLE: stacks are greedy picks among ~230 variants on 14-110 losers per book; each step table shows the lift per key so the trader can stop at part5pt (the robust piece) or at the step where fold B stops improving; the fold-A-only pick tested on fold B is part5pt on every book except NP03 (xs 1.0 sigma, fold B $2,158 on a $8,983 bare fold B; so NP03 needs the stack more than the single).

## IR_NY09 DELIVERY (winner, hold-to-bell base) 

**Management stack (exact):**
1. Entry unchanged: stop-market 1 pt beyond the signal print in the trade direction, cancel after 60 s; target 4 pt, resting stop 150 pt.
2. Exit rule: NO 60-minute time exit; leave at the session bell (12:00 ET) if still open (relay TSP = none / tstop off). Bell vs 60 min: +$2,350, same max DD (60 min: 32,752 -> bell 35,102).
3. PART (relay key `part`, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5.0 pt (20 ticks) sell half the lots at market (needs >= 2 lots; live = 2 -> sell 1), the remainder keeps stop / target.
4. TREND (entry side, new key): no entry when the signed move since the session open, in the trade direction, is <= -0.5 x F, where F = median full-session range (high-low) of the previous 20 sessions of the same session code (needs >= 5 sessions). I.e. no trade against a day that has already moved 0.5 typical sessions the other way. 27 of 605 signals blocked.
5. CUTAT (relay key `cutat`, 15 min, 0.5 R): once, at the first second after 15 min in the trade: open P&L <= -75 pt -> market exit.

**What each step adds (exact, cumulative, hold-to-bell base):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |
| + part5pt | 605 | 39,044 | 1,557 | 25.1 | 21,863 | 17,182 | 4,735 | 1 (0.2) | 2.1 | -1,557 | -1,482 |
| + trend0.5 | 578 | 38,647 | 905 | 42.7 | 20,810 | 17,837 | 4,735 | 0 (0.0) | 2.1 | -905 | -905 |
| + cut15m_75pt | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |

**Result:** income 38,722 / max DD 845 = 45.8 (bare 60 min 10.9; bare bell 11.7); fold A 20,885, fold B 17,837, L6M 4,735 (unchanged: no losers in it to cut); stop-outs 0 per 100; largest loss -845; worst day -845; date-shift luck p 0.05 (real 38,722 vs shifted median 9,793, max 18,064).
**Best single key:** part5pt alone: 37,664 / DD 1,557 = 24.2 (fold A-only pick = the same key, B 17,132 positive). Hold time alone: bell +2,350 over 60 min, no DD change; any shorter exit (5-45 min) lowers income/DD (5 min 4.8, 15 min 6.5, 30 min 7.7, 45 min 10.4).
**What does NOT help this book:** the pull rules from winners' time-to-target (p75 -> income 2.7k, p90 12.4k, p95 as scratch 26.3k, all below bare 32.8k: the late winners are worth more than the losers they release; the table shows the pulled trades lose $ in the pull and would have netted about zero left alone); tight stops 3-45 pt (winners need room: stop 60 pt 19.7k, stop 120 pt 30.9k / DD 2.4k = 12.8 is the only stop change that holds both folds); step-in ladders, trails, bar/swing/chandelier (income falls by 14-60%); ES/RTY/YM screens exit (xs 2.0 sigma: 21.1k / 3.5k); L2 imbalance flip / support thinning (no change: 11.0 / 10.4); cool / kmax / dcap (nothing to act on: one full stop in 42 months).
**Cost of the stack:** the trend gate gives up 27 signals: income 39,044 -> 38,647 (-$397) for max DD 1,557 -> 905; the 15-minute cut adds +$75 and DD -60; the half-lot cut at -5 pt adds +$3,942 and halves DD (it never fires on a winner in this book).


### NY09 detail tables

## IR_NY09 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| hold to bell (no time exit) | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 608 | 11,562 | 2,400 | 4.8 | 7,331 | 4,232 | 215 | 0 (0.0) | 10.7 | -2,315 | -2,315 |
| tx10m | 608 | 14,207 | 3,705 | 3.8 | 6,476 | 7,732 | 2,830 | 0 (0.0) | 7.9 | -1,910 | -1,835 |
| tx15m | 608 | 19,897 | 3,050 | 6.5 | 7,506 | 12,392 | 4,515 | 1 (0.2) | 6.2 | -3,005 | -2,930 |
| tx30m | 607 | 23,112 | 3,005 | 7.7 | 8,985 | 14,127 | 4,470 | 1 (0.2) | 4.9 | -3,005 | -2,930 |
| tx45m | 606 | 31,182 | 3,005 | 10.4 | 15,835 | 15,347 | 4,735 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| tx60m (bare) | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| tx90m | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |
| bell (none) | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 608 | 2,667 | 3,595 | 0.7 | 2,496 | 172 | 280 | 0 (0.0) | 24.0 | -1,285 | -1,285 | 167 | -30,418 | -334 |
| pull_mkt_p90 | 608 | 12,372 | 3,573 | 3.5 | 7,391 | 4,982 | 870 | 0 (0.0) | 12.0 | -2,095 | -2,095 | 82 | -26,672 | -6,292 |
| pull_mkt_p95 | 607 | 21,682 | 2,505 | 8.7 | 10,720 | 10,962 | 3,705 | 0 (0.0) | 8.4 | -2,505 | -2,430 | 57 | -16,946 | -5,876 |
| pull_mkt_fix2m | 608 | 5,882 | 3,307 | 1.8 | 3,681 | 2,202 | 1,635 | 0 (0.0) | 17.1 | -1,475 | -1,475 | 109 | -31,563 | -4,618 |
| pull_mkt_fix5m | 608 | 11,662 | 2,450 | 4.8 | 7,331 | 4,332 | 175 | 0 (0.0) | 10.9 | -2,335 | -2,335 | 67 | -28,734 | -7,570 |
| pull_mkt_fix10m | 608 | 14,322 | 3,690 | 3.9 | 6,451 | 7,872 | 2,895 | 0 (0.0) | 7.9 | -1,910 | -1,835 | 47 | -27,352 | -8,848 |
| pull_mkt_fix15m | 608 | 19,992 | 3,050 | 6.6 | 7,591 | 12,402 | 4,525 | 1 (0.2) | 6.4 | -3,005 | -2,930 | 35 | -19,504 | -6,670 |
| pull_mkt_fix30m | 607 | 23,147 | 3,005 | 7.7 | 8,950 | 14,197 | 4,485 | 1 (0.2) | 4.9 | -3,005 | -2,930 | 23 | -13,881 | -4,201 |
| pull_scratch_p75 | 608 | 3,547 | 3,316 | 1.1 | 3,231 | 317 | 30 | 0 (0.0) | 15.3 | -1,365 | -1,365 | 113 | -29,277 | -2,292 |
| pull_scratch_p90 | 608 | 12,077 | 3,643 | 3.3 | 8,521 | 3,557 | 170 | 0 (0.0) | 8.4 | -2,235 | -2,235 | 60 | -26,860 | -5,176 |
| pull_scratch_p95 | 607 | 26,322 | 2,515 | 10.5 | 12,430 | 13,892 | 4,495 | 0 (0.0) | 5.1 | -2,515 | -2,440 | 36 | -11,529 | -4,205 |
| pull_scratch_fix2m | 608 | 8,522 | 3,141 | 2.7 | 4,556 | 3,967 | 1,020 | 0 (0.0) | 10.5 | -1,575 | -1,575 | 68 | -28,684 | -5,949 |
| pull_scratch_fix5m | 608 | 13,767 | 2,713 | 5.1 | 7,786 | 5,982 | 2,665 | 0 (0.0) | 7.1 | -1,490 | -1,415 | 43 | -26,368 | -8,393 |
| pull_scratch_fix10m | 608 | 20,227 | 4,168 | 4.9 | 7,091 | 13,137 | 4,495 | 0 (0.0) | 4.4 | -2,010 | -1,935 | 26 | -21,346 | -9,191 |
| pull_scratch_fix15m | 608 | 26,742 | 3,005 | 8.9 | 11,486 | 15,257 | 4,655 | 1 (0.2) | 3.5 | -3,005 | -2,930 | 16 | -12,282 | -7,158 |
| pull_scratch_fix30m | 606 | 30,457 | 3,005 | 10.1 | 15,110 | 15,347 | 4,655 | 1 (0.2) | 2.1 | -3,005 | -2,930 | 5 | -5,814 | -4,244 |
| pull_uw_p75 | 608 | 2,772 | 3,615 | 0.8 | 2,561 | 212 | 280 | 0 (0.0) | 24.5 | -1,285 | -1,285 | 151 | -31,516 | -1,536 |
| pull_uw_p90 | 608 | 12,622 | 3,573 | 3.5 | 7,641 | 4,982 | 870 | 0 (0.0) | 12.5 | -2,095 | -2,095 | 74 | -27,023 | -6,894 |
| pull_uw_p95 | 607 | 21,867 | 2,505 | 8.7 | 10,905 | 10,962 | 3,705 | 0 (0.0) | 8.9 | -2,505 | -2,430 | 50 | -17,287 | -6,402 |
| pull_uw_fix2m | 608 | 5,782 | 3,307 | 1.7 | 3,481 | 2,302 | 1,680 | 0 (0.0) | 17.1 | -1,475 | -1,475 | 103 | -32,029 | -4,984 |
| pull_uw_fix5m | 608 | 11,887 | 2,370 | 5.0 | 7,556 | 4,332 | 175 | 0 (0.0) | 10.7 | -2,335 | -2,335 | 63 | -28,810 | -7,870 |
| pull_uw_fix10m | 608 | 14,467 | 3,690 | 3.9 | 6,526 | 7,942 | 2,895 | 0 (0.0) | 7.9 | -1,910 | -1,835 | 45 | -27,358 | -8,998 |
| pull_uw_fix15m | 608 | 19,242 | 3,895 | 4.9 | 6,841 | 12,402 | 4,525 | 1 (0.2) | 6.2 | -3,005 | -2,930 | 34 | -20,330 | -6,745 |
| pull_uw_fix30m | 607 | 23,147 | 3,005 | 7.7 | 8,950 | 14,197 | 4,485 | 1 (0.2) | 4.9 | -3,005 | -2,930 | 23 | -13,881 | -4,201 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 611 | -5,092 | 5,937 | -0.9 | -1,519 | -3,573 | -510 | 358 (58.6) | 58.6 | -235 | -488 |
| stop5 | 611 | -3,572 | 5,019 | -0.7 | -1,319 | -2,253 | 180 | 272 (44.5) | 44.5 | -235 | -438 |
| stop7.5 | 609 | -2,218 | 3,939 | -0.6 | -1,604 | -613 | 570 | 207 (34.0) | 34.0 | -235 | -320 |
| stop10 | 609 | -233 | 2,337 | -0.1 | 506 | -738 | 515 | 163 (26.8) | 26.9 | -235 | -415 |
| stop12.5 | 608 | 1,162 | 2,917 | 0.4 | 2,446 | -1,283 | 770 | 134 (22.0) | 22.2 | -275 | -510 |
| stop15 | 608 | 987 | 3,413 | 0.3 | 2,526 | -1,538 | 545 | 116 (19.1) | 19.6 | -335 | -610 |
| stop20 | 608 | 2,817 | 3,508 | 0.8 | 4,576 | -1,758 | 400 | 88 (14.5) | 15.0 | -470 | -810 |
| stop30 | 608 | 4,262 | 4,811 | 0.9 | 6,656 | -2,393 | -725 | 60 (9.9) | 10.4 | -655 | -640 |
| stop45 | 608 | 11,982 | 3,493 | 3.4 | 8,201 | 3,782 | 1,795 | 32 (5.3) | 6.4 | -915 | -910 |
| stop60 | 607 | 19,682 | 2,457 | 8.0 | 11,435 | 8,247 | 3,445 | 17 (2.8) | 4.3 | -1,215 | -1,215 |
| stop90 | 606 | 30,222 | 3,309 | 9.1 | 15,485 | 14,737 | 2,845 | 5 (0.8) | 2.5 | -1,815 | -1,815 |
| stop120 | 605 | 30,872 | 2,405 | 12.8 | 17,325 | 13,547 | 2,255 | 2 (0.3) | 2.5 | -2,405 | -2,405 |
| stop150 (bare) | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 | 608 | 12,927 | 3,000 | 4.3 | 7,191 | 5,737 | 700 | 0 (0.0) | 10.0 | -1,720 | -1,720 |
| cancel15s | 565 | 33,285 | 1,884 | 17.7 | 15,981 | 17,304 | 4,510 | 0 (0.0) | 2.1 | -1,685 | -1,685 |
| chand4 | 608 | 28,192 | 2,118 | 13.3 | 13,926 | 14,267 | 4,735 | 0 (0.0) | 3.3 | -1,560 | -1,485 |
| cool5m | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| cut15m_75pt | 605 | 32,902 | 3,005 | 10.9 | 17,475 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| dcap1 | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| imb10s_0.3 | 606 | 32,967 | 3,005 | 11.0 | 17,625 | 15,342 | 4,735 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| kmax2 | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| part5pt | 605 | 37,664 | 1,557 | 24.2 | 20,533 | 17,132 | 4,735 | 1 (0.2) | 2.5 | -1,557 | -1,482 |
| pull_scratch_p95 | 607 | 26,322 | 2,515 | 10.5 | 12,430 | 13,892 | 4,495 | 0 (0.0) | 5.1 | -2,515 | -2,440 |
| recov30pt_b7.5 | 605 | 32,007 | 1,884 | 17.0 | 14,430 | 17,577 | 4,735 | 0 (0.0) | 2.8 | -1,685 | -1,685 |
| scr60_b0 | 605 | 32,522 | 3,005 | 10.8 | 17,180 | 15,342 | 4,735 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| spd37.5pt_30s | 605 | 26,447 | 2,495 | 10.6 | 15,940 | 10,507 | 2,165 | 0 (0.0) | 3.3 | -2,495 | -2,495 |
| step_f50_g20pt | 606 | 20,992 | 1,659 | 12.7 | 11,120 | 9,872 | 2,320 | 0 (0.0) | 7.8 | -1,555 | -1,555 |
| struct0pt | 608 | 25,727 | 2,223 | 11.6 | 11,451 | 14,277 | 4,735 | 0 (0.0) | 3.8 | -1,700 | -1,625 |
| stuck30m_best2 | 606 | 27,802 | 3,005 | 9.3 | 13,610 | 14,192 | 4,735 | 1 (0.2) | 3.8 | -3,005 | -2,930 |
| sup0.3_3s | 605 | 31,302 | 3,005 | 10.4 | 16,985 | 14,317 | 4,735 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| swing1pt | 608 | 13,652 | 2,763 | 4.9 | 7,761 | 5,892 | 2,460 | 0 (0.0) | 8.6 | -1,505 | -1,430 |
| tinst50 | 596 | 33,350 | 3,005 | 11.1 | 17,739 | 15,612 | 4,720 | 1 (0.2) | 2.5 | -3,005 | -2,900 |
| trend0.5 | 578 | 33,802 | 1,884 | 17.9 | 16,273 | 17,530 | 4,735 | 0 (0.0) | 2.2 | -1,685 | -1,685 |
| ts30m | 605 | 32,472 | 3,005 | 10.8 | 16,740 | 15,732 | 4,705 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| tstep10m_25 | 607 | 25,347 | 2,255 | 11.2 | 10,115 | 15,232 | 4,735 | 0 (0.0) | 3.6 | -2,255 | -2,180 |
| vol2 | 501 | 24,935 | 3,005 | 8.3 | 15,221 | 9,715 | 3,307 | 1 (0.2) | 2.8 | -3,005 | -3,005 |
| xs2_uw15 | 605 | 21,087 | 3,480 | 6.1 | 14,625 | 6,462 | 1,960 | 1 (0.2) | 5.0 | -3,005 | -2,930 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 608 | 27,427 | 2,033 | 13.5 | 12,666 | 14,762 | 4,735 | 0 (0.0) | 3.6 | -1,372 | -1,320 |
| relay_L2 | 608 | 17,600 | 2,240 | 7.9 | 13,403 | 4,197 | 1,440 | 0 (0.0) | 7.1 | -1,350 | -1,320 |
| relay_L3 | 608 | 16,242 | 2,108 | 7.7 | 11,626 | 4,617 | 1,875 | 0 (0.0) | 7.7 | -1,320 | -1,320 |
| relay_T1 | 607 | 9,432 | 2,425 | 3.9 | 2,015 | 7,417 | 1,525 | 0 (0.0) | 29.5 | -1,505 | -1,515 |
| relay_T2 | 608 | 4,107 | 3,880 | 1.1 | 1,821 | 2,287 | 1,525 | 0 (0.0) | 31.9 | -1,345 | -1,270 |
| relay_LT | 596 | 7,250 | 2,831 | 2.6 | 1,415 | 5,836 | 1,380 | 0 (0.0) | 29.7 | -1,320 | -1,320 |
| relay_scr | 606 | 28,892 | 3,005 | 9.6 | 16,055 | 12,837 | 4,380 | 1 (0.2) | 4.3 | -3,005 | -2,930 |
| relay_spd | 605 | 23,782 | 2,420 | 9.8 | 13,835 | 9,947 | 3,885 | 0 (0.0) | 4.1 | -1,685 | -1,685 |
| relay_struct | 608 | 25,667 | 2,298 | 11.2 | 11,481 | 14,187 | 4,735 | 0 (0.0) | 3.6 | -1,735 | -1,660 |
| relay_part | 605 | 34,304 | 2,025 | 16.9 | 17,898 | 16,407 | 4,735 | 1 (0.2) | 2.3 | -2,025 | -1,950 |
| relay_xs | 605 | 19,292 | 3,695 | 5.2 | 15,425 | 3,867 | 1,375 | 0 (0.0) | 6.4 | -2,805 | -2,730 |
| relay_ts | 605 | 32,472 | 3,005 | 10.8 | 16,740 | 15,732 | 4,705 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| relay_cutat | 605 | 32,902 | 3,005 | 10.9 | 17,475 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| relay_stuck | 607 | 23,147 | 3,005 | 7.7 | 8,950 | 14,197 | 4,485 | 1 (0.2) | 4.9 | -3,005 | -2,930 |
| relay_recov | 605 | 31,492 | 3,005 | 10.5 | 16,065 | 15,427 | 4,735 | 1 (0.2) | 2.5 | -3,005 | -2,930 |
| relay_tstep | 607 | 25,347 | 2,255 | 11.2 | 10,115 | 15,232 | 4,735 | 0 (0.0) | 3.6 | -2,255 | -2,180 |
| relay_imb | 606 | 32,967 | 3,005 | 11.0 | 17,625 | 15,342 | 4,735 | 1 (0.2) | 2.6 | -3,005 | -2,930 |
| relay_sup2 | 606 | 30,027 | 3,005 | 10.0 | 16,515 | 13,512 | 4,735 | 1 (0.2) | 3.0 | -3,005 | -2,930 |
| relay_cool | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| relay_kmax | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| relay_dcap | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 0.2 | -3,005 | -2,930 | 0.05 (32,752 / -4,911 / 14,332) |
| bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 0.2 | -3,005 | -2,930 | 0.05 (35,102 / -3,683 / 16,457) |
| best_single:part5pt | 605 | 37,664 | 1,557 | 24.2 | 20,533 | 17,132 | 4,735 | 0.2 | -1,557 | -1,482 | 0.05 (37,664 / 10,330 / 21,112) |
| stack_b60:part5pt+trend0.5+tx90m+cut15m_75pt | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0.0 | -845 | -845 | 0.05 (38,722 / 9,477 / 16,324) |
| stack_bell:part5pt+trend0.5+cut15m_75pt | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0.0 | -845 | -845 | 0.05 (38,722 / 9,793 / 18,064) |
| foldApick:part5pt | 605 | 37,664 | 1,557 | 24.2 | 20,533 | 17,132 | 4,735 | 0.2 | -1,557 | -1,482 | 0.05 (37,664 / 10,330 / 21,112) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 10.9 -> part5pt 24.2 -> trend0.5 39.6 -> tx90m 42.7 -> cut15m_75pt 45.8

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 11.7 -> part5pt 25.1 -> trend0.5 42.7 -> cut15m_75pt 45.8


---

## IR_NY01 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 4.3 ($17,692 / DD $4,145) vs bell 4.7 ($19,397 / DD $4,145); best time exit alone by income/DD = tx90m (4.7). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 3.7 (income $11,247, DD $3,080) does not beat the bare 60-min row (4.3) and the bell row (4.7).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $24,832, DD $2,182, income/DD 11.4, largest loss $-1,557, worst day $-2,182; fold-A-only pick = part5pt (fold B $11,483).
**Best stack:** part5pt+scr60_b2+chand3 -> income $21,877, max DD $855, income/DD 25.6, fold A $10,982, fold B $10,895, L6M $4,817, stop-outs 0.0 per 100, largest loss $-855, worst day $-855, date-shift luck p 0.05 (real 21,877 vs shifted median 7,763 / max 12,683).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, IMB, KMAX, PULL, RECOV, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. scr60_b2: SCRR (relay key scr): once the worst open P&L has been <= -60 pt, leave at market the first second the open P&L is back to >= -2 pt
3. chand3: CHAND (relay key chand on 1-minute clock bars; event books have no own bars): once the best open profit > 0 the resting stop trails to best price - 3 x ATR, ATR = mean 1-minute high-low range of the 30 minutes ending 2 s before the signal (fixed per trade); tightens only; if price is already beyond it leave at market

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 1 (0.2) | 4.4 | -3,005 | -4,145 |
| + part5pt | 482 | 25,787 | 2,182 | 11.8 | 14,089 | 11,698 | 3,455 | 1 (0.2) | 4.4 | -1,557 | -2,182 |
| + scr60_b2 | 482 | 25,980 | 1,159 | 22.4 | 13,669 | 12,310 | 4,717 | 0 (0.0) | 6.0 | -875 | -800 |
| + chand3 | 482 | 21,877 | 855 | 25.6 | 10,982 | 10,895 | 4,817 | 0 (0.0) | 7.1 | -855 | -855 |


Vector: irm/IRM_vec_IR_NY01_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY01 detail tables

## IR_NY01 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| hold to bell (no time exit) | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 1 (0.2) | 4.4 | -3,005 | -4,145 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 482 | 2,717 | 4,146 | 0.7 | 1,522 | 1,195 | 1,902 | 0 (0.0) | 14.9 | -1,850 | -1,850 |
| tx10m | 482 | 8,332 | 4,228 | 2.0 | 4,977 | 3,355 | 1,717 | 0 (0.0) | 10.0 | -1,845 | -2,240 |
| tx15m | 482 | 8,152 | 4,810 | 1.7 | 5,567 | 2,585 | 1,312 | 0 (0.0) | 8.1 | -2,115 | -2,895 |
| tx30m | 482 | 12,902 | 3,747 | 3.4 | 7,057 | 5,845 | 1,812 | 1 (0.2) | 5.8 | -3,005 | -3,695 |
| tx45m | 482 | 12,227 | 4,247 | 2.9 | 6,567 | 5,660 | 1,492 | 1 (0.2) | 5.4 | -3,005 | -4,145 |
| tx60m (bare) | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| tx90m | 482 | 19,397 | 4,145 | 4.7 | 11,667 | 7,730 | 1,492 | 1 (0.2) | 4.4 | -3,005 | -4,145 |
| bell (none) | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 1 (0.2) | 4.4 | -3,005 | -4,145 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 482 | -2,018 | 5,803 | -0.3 | -1,443 | -575 | 1,487 | 0 (0.0) | 26.3 | -1,390 | -1,390 | 143 | -27,337 | -7,627 |
| pull_mkt_p90 | 482 | 6,962 | 3,935 | 1.8 | 4,037 | 2,925 | 2,962 | 0 (0.0) | 17.2 | -1,535 | -1,535 | 85 | -20,471 | -9,741 |
| pull_mkt_p95 | 482 | 10,227 | 4,105 | 2.5 | 5,462 | 4,765 | 2,647 | 0 (0.0) | 13.7 | -1,365 | -1,615 | 70 | -18,334 | -10,869 |
| pull_mkt_fix2m | 482 | -3,603 | 7,694 | -0.5 | -2,203 | -1,400 | 1,352 | 0 (0.0) | 24.5 | -1,685 | -1,685 | 123 | -30,425 | -9,130 |
| pull_mkt_fix5m | 482 | 2,757 | 4,106 | 0.7 | 1,497 | 1,260 | 1,927 | 0 (0.0) | 14.5 | -1,890 | -1,890 | 65 | -26,180 | -11,245 |
| pull_mkt_fix10m | 482 | 8,267 | 4,253 | 1.9 | 4,932 | 3,335 | 1,752 | 0 (0.0) | 10.0 | -1,830 | -2,250 | 43 | -22,323 | -12,898 |
| pull_mkt_fix15m | 482 | 8,147 | 4,805 | 1.7 | 5,507 | 2,640 | 1,347 | 0 (0.0) | 8.1 | -2,100 | -2,880 | 34 | -23,120 | -13,575 |
| pull_mkt_fix30m | 482 | 12,912 | 3,717 | 3.5 | 7,077 | 5,835 | 1,832 | 1 (0.2) | 5.8 | -3,005 | -3,675 | 19 | -14,012 | -9,232 |
| pull_scratch_p75 | 482 | 1,352 | 3,580 | 0.4 | 1,612 | -260 | 1,657 | 0 (0.0) | 14.7 | -1,420 | -1,420 | 84 | -23,087 | -10,282 |
| pull_scratch_p90 | 482 | 6,627 | 4,473 | 1.5 | 4,622 | 2,005 | 947 | 0 (0.0) | 11.2 | -2,015 | -2,015 | 55 | -20,661 | -10,891 |
| pull_scratch_p95 | 482 | 11,247 | 3,080 | 3.7 | 5,747 | 5,500 | 387 | 0 (0.0) | 8.5 | -2,115 | -3,080 | 43 | -17,183 | -11,148 |
| pull_scratch_fix2m | 482 | 752 | 4,050 | 0.2 | 1,357 | -605 | 987 | 0 (0.0) | 12.9 | -1,725 | -1,725 | 66 | -25,199 | -12,334 |
| pull_scratch_fix5m | 482 | 8,512 | 4,058 | 2.1 | 4,647 | 3,865 | 2,552 | 0 (0.0) | 8.9 | -1,885 | -1,885 | 38 | -20,294 | -10,194 |
| pull_scratch_fix10m | 482 | 7,537 | 4,163 | 1.8 | 4,892 | 2,645 | 387 | 0 (0.0) | 7.3 | -2,115 | -3,080 | 30 | -22,990 | -13,230 |
| pull_scratch_fix15m | 482 | 10,552 | 3,185 | 3.3 | 4,617 | 5,935 | 282 | 0 (0.0) | 5.4 | -2,160 | -3,185 | 20 | -19,597 | -12,852 |
| pull_scratch_fix30m | 482 | 12,917 | 4,195 | 3.1 | 6,282 | 6,635 | 1,362 | 1 (0.2) | 5.0 | -3,005 | -4,195 | 9 | -9,809 | -5,354 |
| pull_uw_p75 | 482 | -2,448 | 5,723 | -0.4 | -1,658 | -790 | 1,257 | 0 (0.0) | 28.0 | -1,390 | -1,390 | 136 | -28,293 | -8,153 |
| pull_uw_p90 | 482 | 6,897 | 3,935 | 1.8 | 3,972 | 2,925 | 2,962 | 0 (0.0) | 18.3 | -1,535 | -1,535 | 83 | -20,687 | -9,892 |
| pull_uw_p95 | 482 | 10,182 | 4,105 | 2.5 | 5,417 | 4,765 | 2,647 | 0 (0.0) | 14.7 | -1,365 | -1,615 | 67 | -18,604 | -11,094 |
| pull_uw_fix2m | 482 | -3,578 | 7,649 | -0.5 | -2,178 | -1,400 | 1,352 | 0 (0.0) | 24.7 | -1,685 | -1,685 | 118 | -30,776 | -9,506 |
| pull_uw_fix5m | 482 | 2,832 | 4,106 | 0.7 | 1,572 | 1,260 | 1,927 | 0 (0.0) | 14.5 | -1,890 | -1,890 | 64 | -26,180 | -11,320 |
| pull_uw_fix10m | 482 | 8,297 | 4,253 | 2.0 | 4,962 | 3,335 | 1,752 | 0 (0.0) | 10.0 | -1,830 | -2,250 | 42 | -22,368 | -12,973 |
| pull_uw_fix15m | 482 | 8,212 | 4,805 | 1.7 | 5,572 | 2,640 | 1,347 | 0 (0.0) | 8.1 | -2,100 | -2,880 | 33 | -23,130 | -13,650 |
| pull_uw_fix30m | 482 | 12,912 | 3,717 | 3.5 | 7,077 | 5,835 | 1,832 | 1 (0.2) | 5.8 | -3,005 | -3,675 | 19 | -14,012 | -9,232 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 482 | -5,368 | 6,361 | -0.8 | -3,183 | -2,185 | 82 | 291 (60.4) | 60.4 | -200 | -200 |
| stop5 | 482 | -5,328 | 6,465 | -0.8 | -3,783 | -1,545 | 62 | 228 (47.3) | 47.3 | -200 | -235 |
| stop7.5 | 482 | -4,503 | 6,329 | -0.7 | -3,638 | -865 | 462 | 176 (36.5) | 36.5 | -200 | -320 |
| stop10 | 482 | -3,448 | 5,359 | -0.6 | -2,343 | -1,105 | -123 | 140 (29.0) | 29.5 | -220 | -415 |
| stop12.5 | 482 | -3,548 | 6,409 | -0.6 | -2,923 | -625 | 467 | 119 (24.7) | 25.1 | -275 | -520 |
| stop15 | 482 | -4,113 | 7,997 | -0.5 | -2,913 | -1,200 | 837 | 105 (21.8) | 22.2 | -330 | -615 |
| stop20 | 482 | -3,863 | 7,653 | -0.5 | -1,488 | -2,375 | 952 | 81 (16.8) | 17.6 | -425 | -815 |
| stop30 | 482 | 1,272 | 5,179 | 0.2 | 1,697 | -425 | 1,702 | 49 (10.2) | 11.4 | -610 | -1,210 |
| stop45 | 482 | 7,107 | 4,431 | 1.6 | 3,302 | 3,805 | 2,842 | 25 (5.2) | 7.5 | -910 | -1,815 |
| stop60 | 482 | 8,767 | 4,647 | 1.9 | 5,327 | 3,440 | 2,007 | 16 (3.3) | 6.2 | -1,210 | -2,345 |
| stop90 | 482 | 10,607 | 3,867 | 2.7 | 7,607 | 3,000 | 807 | 7 (1.5) | 5.4 | -1,810 | -2,950 |
| stop120 | 482 | 16,332 | 3,940 | 4.1 | 8,887 | 7,445 | 2,092 | 3 (0.6) | 4.6 | -2,405 | -3,545 |
| stop150 (bare) | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 | 482 | 2,292 | 3,400 | 0.7 | 2,032 | 260 | 977 | 0 (0.0) | 14.3 | -1,740 | -1,740 |
| cancel30s | 462 | 16,539 | 4,145 | 4.0 | 9,100 | 7,439 | 1,117 | 1 (0.2) | 4.5 | -3,005 | -4,145 |
| chand3 | 482 | 12,997 | 2,835 | 4.6 | 6,202 | 6,795 | 2,802 | 0 (0.0) | 6.0 | -1,895 | -2,835 |
| cool60m | 481 | 18,832 | 3,325 | 5.7 | 9,502 | 9,330 | 2,632 | 1 (0.2) | 4.4 | -3,005 | -3,005 |
| cut15m_75pt | 482 | 17,892 | 3,325 | 5.4 | 9,502 | 8,390 | 2,397 | 0 (0.0) | 4.6 | -2,100 | -3,240 |
| dcap1 | 481 | 18,832 | 3,325 | 5.7 | 9,502 | 9,330 | 2,632 | 1 (0.2) | 4.4 | -3,005 | -3,005 |
| imb5s_0.4 | 482 | 17,032 | 3,630 | 4.7 | 8,207 | 8,825 | 2,007 | 1 (0.2) | 5.2 | -3,005 | -3,630 |
| kmax1 | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| part5pt | 482 | 24,832 | 2,182 | 11.4 | 13,349 | 11,483 | 3,455 | 1 (0.2) | 4.6 | -1,557 | -2,182 |
| pull_scratch_p95 | 482 | 11,247 | 3,080 | 3.7 | 5,747 | 5,500 | 387 | 0 (0.0) | 8.5 | -2,115 | -3,080 |
| recov45pt_b2 | 482 | 18,307 | 4,014 | 4.6 | 8,512 | 9,795 | 3,097 | 0 (0.0) | 4.8 | -1,790 | -2,540 |
| scr60_b2 | 482 | 19,912 | 3,325 | 6.0 | 9,247 | 10,665 | 4,342 | 0 (0.0) | 5.6 | -1,790 | -1,715 |
| spd37.5pt_30s | 482 | 18,312 | 3,325 | 5.5 | 9,502 | 8,810 | 2,112 | 0 (0.0) | 4.8 | -1,790 | -2,070 |
| step_f75_g0pt | 482 | 16,257 | 1,900 | 8.6 | 7,222 | 9,035 | 4,357 | 0 (0.0) | 27.4 | -1,790 | -1,715 |
| struct1pt X | 482 | -1,248 | 3,885 | -0.3 | -1,118 | -130 | -168 | 0 (0.0) | 20.1 | -1,835 | -2,420 |
| stuck30m_best37.5 | 482 | 12,912 | 3,717 | 3.5 | 7,077 | 5,835 | 1,832 | 1 (0.2) | 5.8 | -3,005 | -3,675 |
| sup0.3_3s | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| swing2pt | 482 | 5,472 | 4,083 | 1.3 | 2,907 | 2,565 | 1,182 | 0 (0.0) | 10.6 | -1,760 | -2,070 |
| tinst50 | 482 | 20,092 | 4,145 | 4.8 | 11,157 | 8,935 | 1,822 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| trend1 | 481 | 17,617 | 4,145 | 4.3 | 9,502 | 8,115 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| ts30m | 482 | 17,497 | 4,145 | 4.2 | 9,457 | 8,040 | 1,422 | 1 (0.2) | 4.8 | -3,005 | -4,145 |
| tstep15m_50 | 482 | 12,467 | 3,242 | 3.8 | 7,552 | 4,915 | 1,287 | 0 (0.0) | 5.8 | -2,100 | -2,770 |
| vol2 X | 404 | 11,990 | 4,145 | 2.9 | 7,783 | 4,207 | -913 | 1 (0.2) | 5.2 | -3,005 | -4,145 |
| xs1.5_uw15 | 482 | 12,882 | 3,164 | 4.1 | 7,657 | 5,225 | 2,542 | 0 (0.0) | 8.1 | -1,245 | -2,385 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 482 | -560 | 3,885 | -0.1 | -1,118 | 558 | 470 | 0 (0.0) | 20.1 | -1,440 | -2,177 |
| relay_L2 | 482 | -2,838 | 4,847 | -0.6 | -2,193 | -645 | 592 | 0 (0.0) | 21.8 | -1,440 | -2,055 |
| relay_L3 | 482 | -2,110 | 4,802 | -0.4 | -2,193 | 83 | 1,275 | 0 (0.0) | 21.8 | -1,132 | -2,062 |
| relay_T1 | 482 | 7,737 | 3,747 | 2.1 | 5,097 | 2,640 | 1,837 | 0 (0.0) | 28.4 | -1,695 | -1,695 |
| relay_T2 | 482 | 4,597 | 3,872 | 1.2 | 2,567 | 2,030 | 1,352 | 0 (0.0) | 31.3 | -1,740 | -1,740 |
| relay_LT | 482 | -1,773 | 4,702 | -0.4 | -2,323 | 550 | 1,617 | 0 (0.0) | 36.9 | -1,440 | -1,440 |
| relay_scr | 482 | 17,572 | 3,325 | 5.3 | 8,467 | 9,105 | 3,847 | 0 (0.0) | 6.2 | -1,790 | -1,715 |
| relay_spd | 482 | 12,162 | 4,009 | 3.0 | 7,882 | 4,280 | 2,412 | 0 (0.0) | 5.6 | -1,800 | -2,400 |
| relay_struct | 482 | -1,248 | 3,885 | -0.3 | -1,118 | -130 | -168 | 0 (0.0) | 20.1 | -1,835 | -2,420 |
| relay_part | 482 | 18,640 | 3,115 | 6.0 | 9,389 | 9,250 | 2,522 | 1 (0.2) | 4.6 | -2,005 | -3,115 |
| relay_xs | 482 | 12,882 | 3,164 | 4.1 | 7,657 | 5,225 | 2,542 | 0 (0.0) | 8.1 | -1,245 | -2,385 |
| relay_ts | 482 | 17,497 | 4,145 | 4.2 | 9,457 | 8,040 | 1,422 | 1 (0.2) | 4.8 | -3,005 | -4,145 |
| relay_cutat | 482 | 17,892 | 3,325 | 5.4 | 9,502 | 8,390 | 2,397 | 0 (0.0) | 4.6 | -2,100 | -3,240 |
| relay_stuck | 482 | 12,912 | 3,717 | 3.5 | 7,077 | 5,835 | 1,832 | 1 (0.2) | 5.8 | -3,005 | -3,675 |
| relay_recov | 482 | 17,227 | 4,014 | 4.3 | 7,432 | 9,795 | 3,097 | 0 (0.0) | 5.0 | -1,790 | -2,540 |
| relay_tstep | 482 | 10,877 | 4,052 | 2.7 | 6,457 | 4,420 | 847 | 0 (0.0) | 5.6 | -2,265 | -3,020 |
| relay_imb | 482 | 19,037 | 4,145 | 4.6 | 10,847 | 8,190 | 1,492 | 1 (0.2) | 4.8 | -3,005 | -4,145 |
| relay_sup2 | 482 | 17,602 | 4,145 | 4.2 | 9,412 | 8,190 | 1,492 | 1 (0.2) | 4.8 | -3,005 | -4,145 |
| relay_cool | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| relay_kmax | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 1 (0.2) | 4.6 | -3,005 | -4,145 |
| relay_dcap | 481 | 18,832 | 3,325 | 5.7 | 9,502 | 9,330 | 2,632 | 1 (0.2) | 4.4 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 482 | 17,692 | 4,145 | 4.3 | 9,502 | 8,190 | 1,492 | 0.2 | -3,005 | -4,145 | 0.05 (17,692 / -500 / 8,051) |
| bell | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 0.2 | -3,005 | -4,145 | 0.05 (19,397 / -2,727 / 8,936) |
| best_single:part5pt | 482 | 24,832 | 2,182 | 11.4 | 13,349 | 11,483 | 3,455 | 0.2 | -1,557 | -2,182 | 0.05 (24,832 / 8,170 / 14,786) |
| stack_b60:part5pt+scr60_b2+chand3 | 482 | 21,877 | 855 | 25.6 | 10,982 | 10,895 | 4,817 | 0.0 | -855 | -855 | 0.05 (21,877 / 8,145 / 13,106) |
| stack_bell:part5pt+scr60_b2+chand3 | 482 | 21,877 | 855 | 25.6 | 10,982 | 10,895 | 4,817 | 0.0 | -855 | -855 | 0.05 (21,877 / 7,763 / 12,683) |
| foldApick:part5pt | 482 | 24,832 | 2,182 | 11.4 | 13,349 | 11,483 | 3,455 | 0.2 | -1,557 | -2,182 | 0.05 (24,832 / 8,170 / 14,786) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 4.3 -> part5pt 11.4 -> scr60_b2 20.2 -> chand3 25.6

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.7 -> part5pt 11.8 -> scr60_b2 22.4 -> chand3 25.6


---

## IR_NY06 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 5.0 ($21,691 / DD $4,307) vs bell 3.9 ($18,311 / DD $4,712); best time exit alone by income/DD = tx45m (5.4). Pull rules from the book's own winners' time-to-target: best row pull_mkt_fix30m = 5.0 (income $20,262, DD $4,037) does not beat the bare 60-min row (5.0) and the bell row (3.9).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $39,261, DD $1,815, income/DD 21.6, largest loss $-1,600, worst day $-1,492; fold-A-only pick = part5pt (fold B $18,184).
**Best stack:** part5pt+tstep10m_25 -> income $37,647, max DD $1,407, income/DD 26.8, fold A $19,058, fold B $18,589, L6M $5,567, stop-outs 0.0 per 100, largest loss $-1,225, worst day $-1,117, date-shift luck p 0.05 (real 37,647 vs shifted median 12,133 / max 22,547).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, SWING, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. tstep10m_25: TSTEP (relay key tstep): every 10 minutes the resting stop moves 25% of its ORIGINAL distance toward entry (to entry once the distance is used up); tightens only

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |
| + part5pt | 882 | 37,591 | 2,017 | 18.6 | 20,150 | 17,442 | 4,647 | 5 (0.6) | 5.2 | -1,655 | -1,655 |
| + tstep10m_25 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0 (0.0) | 6.1 | -1,225 | -1,117 |


Vector: irm/IRM_vec_IR_NY06_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY06 detail tables

## IR_NY06 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| hold to bell (no time exit) | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 893 | 1,498 | 4,297 | 0.3 | -1,484 | 2,982 | -433 | 0 (0.0) | 14.8 | -1,675 | -2,885 |
| tx10m | 890 | 7,117 | 4,698 | 1.5 | 276 | 6,842 | 1,982 | 0 (0.0) | 10.8 | -2,035 | -1,885 |
| tx15m | 887 | 12,562 | 5,569 | 2.3 | 1,165 | 11,397 | 3,582 | 0 (0.0) | 8.8 | -2,675 | -2,299 |
| tx30m | 885 | 20,272 | 4,107 | 4.9 | 9,765 | 10,507 | 4,257 | 1 (0.1) | 6.7 | -3,005 | -2,779 |
| tx45m | 885 | 21,872 | 4,047 | 5.4 | 8,395 | 13,477 | 4,672 | 2 (0.2) | 5.5 | -3,005 | -2,779 |
| tx60m (bare) | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| tx90m | 882 | 18,951 | 4,712 | 4.0 | 8,870 | 10,082 | 2,802 | 4 (0.5) | 5.2 | -3,005 | -3,005 |
| bell (none) | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 897 | -4,451 | 5,494 | -0.8 | -2,968 | -1,483 | -2,323 | 0 (0.0) | 24.4 | -1,085 | -1,850 | 246 | -53,096 | -26,577 |
| pull_mkt_p90 | 893 | 2,673 | 4,322 | 0.6 | -1,289 | 3,962 | -1,213 | 0 (0.0) | 14.3 | -2,315 | -2,315 | 136 | -51,078 | -31,609 |
| pull_mkt_p95 | 889 | 11,402 | 5,543 | 2.1 | 61 | 11,342 | 3,897 | 0 (0.0) | 10.8 | -2,850 | -2,474 | 96 | -41,910 | -31,395 |
| pull_mkt_fix2m | 894 | -4,262 | 7,185 | -0.6 | -2,949 | -1,313 | -2,053 | 0 (0.0) | 19.8 | -1,805 | -2,015 | 182 | -56,626 | -30,222 |
| pull_mkt_fix5m | 893 | 1,953 | 4,107 | 0.5 | -1,239 | 3,192 | -408 | 0 (0.0) | 14.8 | -1,695 | -2,905 | 129 | -53,724 | -33,535 |
| pull_mkt_fix10m | 890 | 6,947 | 4,803 | 1.4 | 131 | 6,817 | 2,002 | 0 (0.0) | 10.8 | -2,060 | -1,885 | 84 | -47,552 | -32,432 |
| pull_mkt_fix15m | 887 | 12,417 | 5,634 | 2.2 | 995 | 11,422 | 3,572 | 0 (0.0) | 8.9 | -2,735 | -2,359 | 63 | -42,210 | -32,710 |
| pull_mkt_fix30m | 885 | 20,262 | 4,037 | 5.0 | 9,725 | 10,537 | 4,237 | 1 (0.1) | 6.7 | -3,005 | -2,779 | 33 | -27,535 | -26,030 |
| pull_scratch_p75 | 897 | -6,866 | 8,001 | -0.9 | -4,168 | -2,698 | -2,623 | 0 (0.0) | 17.6 | -1,280 | -2,085 | 182 | -55,201 | -25,262 |
| pull_scratch_p90 | 893 | 7,898 | 4,877 | 1.6 | 271 | 7,627 | 1,477 | 0 (0.0) | 10.4 | -1,990 | -1,860 | 94 | -44,585 | -32,520 |
| pull_scratch_p95 | 888 | 13,012 | 5,856 | 2.2 | 4,035 | 8,977 | 1,937 | 0 (0.0) | 7.9 | -2,965 | -2,589 | 63 | -36,990 | -30,155 |
| pull_scratch_fix2m | 894 | -4,262 | 7,439 | -0.6 | -3,804 | -458 | -2,353 | 0 (0.0) | 13.4 | -1,850 | -2,550 | 123 | -56,020 | -32,096 |
| pull_scratch_fix5m | 893 | 3,968 | 5,922 | 0.7 | -1,719 | 5,687 | 1,507 | 0 (0.0) | 9.5 | -1,860 | -3,550 | 79 | -50,607 | -34,053 |
| pull_scratch_fix10m | 890 | 12,022 | 4,324 | 2.8 | 4,011 | 8,012 | 1,857 | 0 (0.0) | 7.2 | -2,240 | -2,240 | 49 | -41,322 | -33,637 |
| pull_scratch_fix15m | 886 | 13,922 | 5,706 | 2.4 | 5,055 | 8,867 | 1,927 | 0 (0.0) | 6.1 | -2,925 | -2,549 | 33 | -37,305 | -31,185 |
| pull_scratch_fix30m | 885 | 19,472 | 4,187 | 4.7 | 10,150 | 9,322 | 3,602 | 1 (0.1) | 5.6 | -3,005 | -2,779 | 16 | -22,562 | -20,987 |
| pull_uw_p75 | 897 | -4,126 | 5,049 | -0.8 | -2,643 | -1,483 | -2,348 | 0 (0.0) | 25.0 | -1,085 | -1,850 | 226 | -54,274 | -28,005 |
| pull_uw_p90 | 893 | 2,778 | 4,322 | 0.6 | -1,229 | 4,007 | -1,168 | 0 (0.0) | 14.8 | -2,315 | -2,315 | 128 | -51,575 | -32,135 |
| pull_uw_p95 | 889 | 11,217 | 5,543 | 2.0 | 11 | 11,207 | 3,897 | 0 (0.0) | 11.5 | -2,850 | -2,474 | 90 | -42,361 | -31,586 |
| pull_uw_fix2m | 894 | -4,457 | 7,260 | -0.6 | -3,144 | -1,313 | -2,053 | 0 (0.0) | 20.1 | -1,805 | -2,015 | 178 | -57,122 | -30,522 |
| pull_uw_fix5m | 893 | 2,048 | 4,082 | 0.5 | -1,214 | 3,262 | -408 | 0 (0.0) | 14.8 | -1,695 | -2,905 | 127 | -53,780 | -33,685 |
| pull_uw_fix10m | 890 | 6,837 | 4,803 | 1.4 | 206 | 6,632 | 2,002 | 0 (0.0) | 10.9 | -2,060 | -1,885 | 83 | -47,737 | -32,507 |
| pull_uw_fix15m | 887 | 12,417 | 5,634 | 2.2 | 995 | 11,422 | 3,572 | 0 (0.0) | 8.9 | -2,735 | -2,359 | 62 | -42,285 | -32,785 |
| pull_uw_fix30m | 885 | 20,262 | 4,037 | 5.0 | 9,725 | 10,537 | 4,237 | 1 (0.1) | 6.7 | -3,005 | -2,779 | 33 | -27,535 | -26,030 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 909 | -11,755 | 11,853 | -1.0 | -7,107 | -4,647 | -633 | 563 (61.9) | 61.9 | -260 | -420 |
| stop5 | 903 | -11,916 | 12,066 | -1.0 | -6,868 | -5,047 | -1,368 | 438 (48.5) | 48.5 | -260 | -460 |
| stop7.5 | 899 | -12,296 | 12,583 | -1.0 | -6,254 | -6,043 | -1,728 | 343 (38.2) | 38.3 | -260 | -580 |
| stop10 | 897 | -12,576 | 13,431 | -0.9 | -5,594 | -6,983 | -1,208 | 282 (31.4) | 31.8 | -260 | -679 |
| stop12.5 | 896 | -9,962 | 10,896 | -0.9 | -5,459 | -4,503 | -508 | 231 (25.8) | 26.2 | -285 | -614 |
| stop15 | 895 | -7,567 | 8,782 | -0.9 | -3,404 | -4,163 | -503 | 193 (21.6) | 22.2 | -340 | -640 |
| stop20 | 895 | -5,947 | 7,534 | -0.8 | -1,484 | -4,463 | -663 | 149 (16.6) | 17.4 | -425 | -820 |
| stop30 | 895 | -3,352 | 7,379 | -0.5 | -324 | -3,028 | -668 | 99 (11.1) | 12.6 | -665 | -1,230 |
| stop45 | 895 | 2,508 | 5,407 | 0.5 | 1,611 | 897 | -2,478 | 56 (6.3) | 8.9 | -915 | -1,815 |
| stop60 | 892 | 7,713 | 6,053 | 1.3 | -1,284 | 8,997 | 872 | 36 (4.0) | 7.3 | -1,220 | -2,420 |
| stop90 | 888 | 20,982 | 5,872 | 3.6 | 7,850 | 13,132 | 4,127 | 10 (1.1) | 5.6 | -1,810 | -3,610 |
| stop120 | 887 | 16,122 | 8,943 | 1.8 | 4,180 | 11,942 | 3,527 | 9 (1.0) | 5.6 | -2,405 | -4,810 |
| stop150 (bare) | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 894 | 403 | 5,983 | 0.1 | -594 | 997 | -2,753 | 0 (0.0) | 13.5 | -1,650 | -2,800 |
| cancel3s | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| chand4 | 891 | 18,173 | 6,213 | 2.9 | 6,046 | 12,127 | 4,152 | 0 (0.0) | 6.1 | -2,390 | -3,995 |
| cool5m | 883 | 21,616 | 4,382 | 4.9 | 10,265 | 11,351 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| cut30m_30pt | 884 | 21,151 | 4,037 | 5.2 | 9,025 | 12,127 | 4,637 | 1 (0.1) | 5.8 | -3,005 | -2,779 |
| dcap1 | 881 | 21,466 | 4,533 | 4.7 | 10,265 | 11,201 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -3,005 |
| imb10s_0.3 | 885 | 19,092 | 4,307 | 4.4 | 7,760 | 11,332 | 3,502 | 3 (0.3) | 6.1 | -3,005 | -2,930 |
| kmax2 | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| part5pt | 884 | 39,261 | 1,815 | 21.6 | 21,077 | 18,184 | 5,054 | 3 (0.3) | 5.3 | -1,600 | -1,492 |
| pull_mkt_fix30m | 885 | 20,262 | 4,037 | 5.0 | 9,725 | 10,537 | 4,237 | 1 (0.1) | 6.7 | -3,005 | -2,779 |
| recov30pt_b2 | 885 | 21,137 | 4,161 | 5.1 | 8,300 | 12,837 | 3,502 | 2 (0.2) | 5.6 | -3,005 | -2,930 |
| scr30_b0 | 884 | 21,881 | 3,453 | 6.3 | 8,600 | 13,282 | 3,262 | 2 (0.2) | 7.1 | -3,005 | -2,930 |
| spd37.5pt_30s | 885 | 19,117 | 4,303 | 4.4 | 7,885 | 11,232 | 2,917 | 2 (0.2) | 6.0 | -3,005 | -2,930 |
| step_f75_g20pt | 886 | 20,652 | 3,167 | 6.5 | 9,810 | 10,842 | 2,047 | 1 (0.1) | 7.7 | -3,005 | -2,930 |
| struct1pt | 892 | 17,943 | 3,168 | 5.7 | 6,336 | 11,607 | 4,117 | 0 (0.0) | 6.4 | -2,215 | -2,140 |
| stuck15m_best2 | 884 | 20,256 | 3,184 | 6.4 | 8,085 | 12,172 | 3,572 | 2 (0.2) | 6.9 | -3,005 | -2,779 |
| sup0.3_3s | 885 | 21,047 | 4,307 | 4.9 | 9,620 | 11,427 | 3,502 | 3 (0.3) | 5.5 | -3,005 | -2,930 |
| swing2pt X | 889 | 7,317 | 4,282 | 1.7 | 1,101 | 6,217 | -453 | 0 (0.0) | 10.9 | -2,025 | -1,890 |
| tinst25 | 877 | 21,290 | 4,218 | 5.0 | 10,349 | 10,941 | 3,271 | 3 (0.3) | 6.0 | -3,005 | -2,950 |
| trend1 | 862 | 20,038 | 4,307 | 4.7 | 9,438 | 10,600 | 3,502 | 3 (0.3) | 5.5 | -3,005 | -2,930 |
| ts30m | 884 | 21,071 | 4,307 | 4.9 | 9,955 | 11,117 | 3,407 | 3 (0.3) | 5.7 | -3,005 | -2,930 |
| tstep10m_25 | 888 | 19,537 | 4,035 | 4.8 | 6,925 | 12,612 | 4,527 | 0 (0.0) | 6.1 | -2,255 | -2,180 |
| vol2 | 749 | 11,545 | 5,660 | 2.0 | 6,732 | 4,813 | 1,247 | 3 (0.4) | 6.3 | -3,005 | -2,930 |
| xs1_uw15 | 891 | 9,343 | 3,116 | 3.0 | 4,891 | 4,452 | 882 | 0 (0.0) | 12.2 | -1,590 | -1,355 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 892 | 21,013 | 3,122 | 6.7 | 8,158 | 12,854 | 4,152 | 0 (0.0) | 6.4 | -1,640 | -1,565 |
| relay_L2 | 890 | 6,852 | 4,727 | 1.4 | 4,133 | 2,719 | 142 | 0 (0.0) | 10.9 | -1,640 | -1,565 |
| relay_L3 | 890 | 4,430 | 4,746 | 0.9 | 1,328 | 3,102 | 272 | 0 (0.0) | 11.5 | -1,215 | -1,705 |
| relay_T1 | 898 | 9,704 | 3,940 | 2.5 | 937 | 8,767 | 1,097 | 0 (0.0) | 27.7 | -1,580 | -1,725 |
| relay_T2 | 899 | -1,381 | 6,368 | -0.2 | -4,113 | 2,732 | -2,578 | 0 (0.0) | 30.7 | -2,005 | -1,870 |
| relay_LT | 873 | 7,420 | 4,377 | 1.7 | -365 | 7,785 | 1,041 | 0 (0.0) | 28.4 | -1,515 | -1,515 |
| relay_scr | 886 | 18,117 | 3,471 | 5.2 | 6,430 | 11,687 | 2,382 | 3 (0.3) | 7.1 | -3,005 | -2,930 |
| relay_spd | 885 | 11,412 | 5,748 | 2.0 | 2,255 | 9,157 | 1,087 | 2 (0.2) | 7.1 | -3,005 | -2,930 |
| relay_struct | 892 | 17,943 | 3,168 | 5.7 | 6,336 | 11,607 | 4,117 | 0 (0.0) | 6.4 | -2,215 | -2,140 |
| relay_part | 884 | 26,259 | 2,939 | 8.9 | 12,745 | 13,514 | 3,782 | 3 (0.3) | 5.3 | -2,027 | -1,932 |
| relay_xs | 890 | 10,347 | 5,740 | 1.8 | 7,476 | 2,872 | 582 | 0 (0.0) | 10.3 | -2,295 | -2,220 |
| relay_ts | 884 | 21,071 | 4,307 | 4.9 | 9,955 | 11,117 | 3,407 | 3 (0.3) | 5.7 | -3,005 | -2,930 |
| relay_cutat | 885 | 19,932 | 4,864 | 4.1 | 9,450 | 10,482 | 1,787 | 0 (0.0) | 5.5 | -2,735 | -2,430 |
| relay_stuck | 885 | 20,262 | 4,037 | 5.0 | 9,725 | 10,537 | 4,237 | 1 (0.1) | 6.7 | -3,005 | -2,779 |
| relay_recov | 885 | 19,027 | 4,307 | 4.4 | 7,600 | 11,427 | 3,502 | 3 (0.3) | 5.5 | -3,005 | -2,930 |
| relay_tstep | 888 | 19,537 | 4,035 | 4.8 | 6,925 | 12,612 | 4,527 | 0 (0.0) | 6.1 | -2,255 | -2,180 |
| relay_imb | 885 | 19,092 | 4,307 | 4.4 | 7,760 | 11,332 | 3,502 | 3 (0.3) | 6.1 | -3,005 | -2,930 |
| relay_sup2 | 885 | 16,462 | 4,307 | 3.8 | 6,220 | 10,242 | 3,662 | 3 (0.3) | 6.4 | -3,005 | -2,930 |
| relay_cool | 883 | 21,616 | 4,382 | 4.9 | 10,265 | 11,351 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| relay_kmax | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| relay_dcap | 881 | 21,466 | 4,533 | 4.7 | 10,265 | 11,201 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 0.3 | -3,005 | -2,930 | 0.05 (21,691 / -5,354 / 5,813) |
| bell | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 0.6 | -3,005 | -3,005 | 0.05 (18,311 / -6,589 / 5,028) |
| best_single:part5pt | 884 | 39,261 | 1,815 | 21.6 | 21,077 | 18,184 | 5,054 | 0.3 | -1,600 | -1,492 | 0.05 (39,261 / 12,544 / 22,220) |
| stack_b60:part5pt+tstep10m_25 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0.0 | -1,225 | -1,117 | 0.05 (37,647 / 12,133 / 22,547) |
| stack_bell:part5pt+tstep10m_25 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0.0 | -1,225 | -1,117 | 0.05 (37,647 / 12,133 / 22,547) |
| foldApick:part5pt | 884 | 39,261 | 1,815 | 21.6 | 21,077 | 18,184 | 5,054 | 0.3 | -1,600 | -1,492 | 0.05 (39,261 / 12,544 / 22,220) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 5.0 -> part5pt 21.6 -> tstep10m_25 26.8

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 3.9 -> part5pt 18.6 -> tstep10m_25 26.8


---

## IR_NY10 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 4.1 ($28,843 / DD $7,072) vs bell 4.5 ($31,608 / DD $7,072); best time exit alone by income/DD = tx15m (4.9). Pull rules from the book's own winners' time-to-target: best row pull_uw_fix15m = 4.9 (income $27,129, DD $5,562) beats the bare 60-min row (4.1) and the bell row (4.5).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $48,778, DD $2,809, income/DD 17.4, largest loss $-1,635, worst day $-1,635; fold-A-only pick = part5pt (fold B $22,588).
**Best stack:** part5pt+tstep5m_25+stop120 -> income $45,689, max DD $1,389, income/DD 32.9, fold A $23,308, fold B $22,381, L6M $9,968, stop-outs 0.3 per 100, largest loss $-1,335, worst day $-1,335, date-shift luck p 0.05 (real 45,689 vs shifted median 17,545 / max 35,646).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, DCAP, KMAX, PULL, SPD, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, VOL.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. tstep5m_25: TSTEP (relay key tstep): every 5 minutes the resting stop moves 25% of its ORIGINAL distance toward entry (to entry once the distance is used up); tightens only
3. stop120: STOP: resting stop at 120 pt (was 150)

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 6 (0.8) | 6.2 | -3,020 | -3,005 |
| + part5pt | 706 | 50,828 | 2,809 | 18.1 | 28,405 | 22,423 | 9,268 | 6 (0.8) | 6.7 | -1,635 | -1,635 |
| + tstep5m_25 | 711 | 47,274 | 1,736 | 27.2 | 23,968 | 23,306 | 10,236 | 1 (0.1) | 9.1 | -1,635 | -1,635 |
| + stop120 | 712 | 45,689 | 1,389 | 32.9 | 23,308 | 22,381 | 9,968 | 2 (0.3) | 9.6 | -1,335 | -1,335 |


Vector: irm/IRM_vec_IR_NY10_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY10 detail tables

## IR_NY10 (T 6 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| hold to bell (no time exit) | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 6 (0.8) | 6.2 | -3,020 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 712 | 4,069 | 6,009 | 0.7 | 2,043 | 2,026 | 123 | 1 (0.1) | 20.9 | -3,005 | -3,005 |
| tx10m | 711 | 16,889 | 6,522 | 2.6 | 9,048 | 7,841 | 6,193 | 3 (0.4) | 13.2 | -3,005 | -3,005 |
| tx15m | 711 | 27,044 | 5,547 | 4.9 | 13,688 | 13,356 | 7,758 | 3 (0.4) | 10.3 | -3,005 | -3,005 |
| tx30m | 707 | 28,928 | 7,072 | 4.1 | 13,688 | 15,240 | 8,428 | 4 (0.6) | 7.9 | -3,020 | -3,005 |
| tx45m | 707 | 26,718 | 7,072 | 3.8 | 13,748 | 12,970 | 6,308 | 6 (0.8) | 7.2 | -3,020 | -3,005 |
| tx60m (bare) | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| tx90m | 707 | 27,528 | 7,072 | 3.9 | 15,893 | 11,635 | 6,308 | 6 (0.8) | 6.4 | -3,020 | -3,005 |
| bell (none) | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 6 (0.8) | 6.2 | -3,020 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 712 | -3,676 | 7,472 | -0.5 | 1,388 | -5,064 | -92 | 1 (0.1) | 24.7 | -3,005 | -3,005 | 196 | -59,139 | -26,504 |
| pull_mkt_p90 | 711 | 17,419 | 6,257 | 2.8 | 12,033 | 5,386 | 3,743 | 2 (0.3) | 16.3 | -3,005 | -3,005 | 125 | -41,470 | -30,046 |
| pull_mkt_p95 | 711 | 24,639 | 5,467 | 4.5 | 13,308 | 11,331 | 7,528 | 3 (0.4) | 12.5 | -3,005 | -3,005 | 94 | -34,085 | -29,765 |
| pull_mkt_fix2m | 713 | -3,781 | 8,040 | -0.5 | -2,957 | -824 | 1,663 | 1 (0.1) | 30.6 | -3,005 | -3,005 | 243 | -54,601 | -21,862 |
| pull_mkt_fix5m | 712 | 4,404 | 6,114 | 0.7 | 2,243 | 2,161 | 163 | 1 (0.1) | 20.9 | -3,005 | -3,005 | 156 | -55,665 | -31,111 |
| pull_mkt_fix10m | 711 | 16,854 | 6,507 | 2.6 | 8,993 | 7,861 | 6,168 | 3 (0.4) | 13.2 | -3,005 | -3,005 | 91 | -42,830 | -30,726 |
| pull_mkt_fix15m | 711 | 27,019 | 5,562 | 4.9 | 13,768 | 13,251 | 7,758 | 3 (0.4) | 10.3 | -3,005 | -3,005 | 63 | -35,165 | -33,225 |
| pull_mkt_fix30m | 707 | 28,913 | 7,072 | 4.1 | 13,603 | 15,310 | 8,573 | 4 (0.6) | 7.9 | -3,020 | -3,005 | 38 | -27,874 | -27,944 |
| pull_scratch_p75 | 712 | 2,644 | 8,056 | 0.3 | 7,153 | -4,509 | -2,492 | 1 (0.1) | 14.5 | -3,005 | -3,005 | 122 | -52,060 | -30,696 |
| pull_scratch_p90 | 710 | 24,559 | 5,957 | 4.1 | 13,813 | 10,745 | 7,828 | 2 (0.3) | 9.2 | -3,005 | -3,005 | 72 | -33,133 | -29,719 |
| pull_scratch_p95 | 709 | 27,278 | 5,717 | 4.8 | 13,258 | 14,020 | 7,973 | 3 (0.4) | 8.3 | -3,005 | -3,005 | 59 | -28,276 | -24,726 |
| pull_scratch_fix2m | 713 | -1,251 | 7,311 | -0.2 | 1,288 | -2,539 | 358 | 1 (0.1) | 17.7 | -3,005 | -3,005 | 149 | -51,526 | -24,071 |
| pull_scratch_fix5m | 710 | 15,969 | 6,152 | 2.6 | 8,573 | 7,395 | 7,313 | 1 (0.1) | 11.4 | -3,005 | -3,005 | 86 | -42,951 | -32,022 |
| pull_scratch_fix10m | 710 | 26,659 | 5,957 | 4.5 | 13,008 | 13,650 | 8,038 | 3 (0.4) | 7.6 | -3,005 | -3,005 | 48 | -31,572 | -29,013 |
| pull_scratch_fix15m | 709 | 28,148 | 5,787 | 4.9 | 14,273 | 13,875 | 7,898 | 3 (0.4) | 7.2 | -3,005 | -3,005 | 35 | -30,884 | -28,440 |
| pull_scratch_fix30m | 707 | 23,873 | 7,072 | 3.4 | 13,118 | 10,755 | 5,498 | 4 (0.6) | 7.1 | -3,020 | -3,005 | 22 | -27,291 | -22,986 |
| pull_uw_p75 | 712 | -3,841 | 7,437 | -0.5 | 1,188 | -5,029 | -92 | 1 (0.1) | 26.7 | -3,005 | -3,005 | 185 | -60,570 | -27,771 |
| pull_uw_p90 | 711 | 17,679 | 6,257 | 2.8 | 12,228 | 5,451 | 3,728 | 2 (0.3) | 17.7 | -3,005 | -3,005 | 117 | -42,131 | -30,967 |
| pull_uw_p95 | 711 | 24,744 | 5,467 | 4.5 | 13,328 | 11,416 | 7,528 | 3 (0.4) | 14.1 | -3,005 | -3,005 | 88 | -34,671 | -30,456 |
| pull_uw_fix2m | 713 | -5,156 | 8,565 | -0.6 | -3,567 | -1,589 | 1,208 | 1 (0.1) | 32.4 | -3,005 | -3,005 | 230 | -57,473 | -23,359 |
| pull_uw_fix5m | 712 | 4,854 | 6,329 | 0.8 | 2,268 | 2,586 | 273 | 1 (0.1) | 21.1 | -3,005 | -3,005 | 145 | -56,407 | -32,302 |
| pull_uw_fix10m | 711 | 16,809 | 6,507 | 2.6 | 8,948 | 7,861 | 6,168 | 3 (0.4) | 13.5 | -3,005 | -3,005 | 85 | -43,371 | -31,222 |
| pull_uw_fix15m | 711 | 27,129 | 5,562 | 4.9 | 13,878 | 13,251 | 7,758 | 3 (0.4) | 10.3 | -3,005 | -3,005 | 61 | -35,225 | -33,396 |
| pull_uw_fix30m | 707 | 28,498 | 7,072 | 4.0 | 13,188 | 15,310 | 8,573 | 4 (0.6) | 7.9 | -3,020 | -3,005 | 37 | -27,869 | -27,524 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 713 | -8,336 | 8,703 | -1.0 | -3,252 | -5,084 | -1,887 | 496 (69.6) | 69.6 | -105 | -294 |
| stop5 | 713 | -11,051 | 11,244 | -1.0 | -5,227 | -5,824 | -2,742 | 419 (58.8) | 58.9 | -150 | -434 |
| stop7.5 | 713 | -12,386 | 12,882 | -1.0 | -6,257 | -6,129 | -3,462 | 345 (48.4) | 48.9 | -185 | -619 |
| stop10 | 713 | -14,951 | 15,347 | -1.0 | -6,322 | -8,629 | -4,492 | 299 (41.9) | 42.6 | -230 | -839 |
| stop12.5 | 713 | -9,716 | 10,382 | -0.9 | -2,547 | -7,169 | -3,217 | 244 (34.2) | 34.9 | -315 | -1,034 |
| stop15 | 713 | -12,066 | 12,682 | -1.0 | -3,297 | -8,769 | -4,082 | 220 (30.9) | 31.7 | -340 | -1,244 |
| stop20 | 713 | -12,361 | 12,877 | -1.0 | -6,532 | -5,829 | -3,467 | 178 (25.0) | 25.9 | -435 | -1,639 |
| stop30 | 713 | -5,726 | 7,899 | -0.7 | -1,512 | -4,214 | -1,197 | 118 (16.5) | 17.8 | -620 | -1,719 |
| stop45 | 713 | 10,609 | 4,641 | 2.3 | 5,013 | 5,596 | 1,998 | 63 (8.8) | 11.1 | -920 | -1,810 |
| stop60 | 710 | 15,944 | 4,411 | 3.6 | 7,548 | 8,396 | 3,988 | 42 (5.9) | 9.0 | -1,215 | -2,295 |
| stop90 | 709 | 26,853 | 5,387 | 5.0 | 12,843 | 14,011 | 8,933 | 15 (2.1) | 7.6 | -1,815 | -1,815 |
| stop120 | 709 | 32,378 | 5,257 | 6.2 | 16,218 | 16,161 | 7,733 | 7 (1.0) | 7.1 | -2,410 | -2,405 |
| stop150 (bare) | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 712 | 2,289 | 8,367 | 0.3 | 4,603 | -2,314 | -92 | 1 (0.1) | 20.2 | -3,005 | -3,005 |
| cancel15s | 643 | 27,153 | 4,762 | 5.7 | 12,897 | 14,256 | 5,506 | 5 (0.8) | 7.0 | -3,005 | -3,005 |
| chand3 | 710 | 20,244 | 5,867 | 3.5 | 9,228 | 11,016 | 5,153 | 3 (0.4) | 9.4 | -3,020 | -3,005 |
| cool5m | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| cut15m_30pt | 709 | 29,643 | 5,562 | 5.3 | 14,768 | 14,876 | 8,108 | 3 (0.4) | 7.5 | -3,005 | -3,005 |
| dcap1 | 706 | 28,728 | 7,072 | 4.1 | 15,923 | 12,805 | 6,193 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| imb10s_0.2 | 708 | 30,128 | 5,262 | 5.7 | 15,793 | 14,335 | 6,308 | 4 (0.6) | 10.0 | -3,020 | -3,005 |
| kmax2 | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| part5pt | 707 | 48,778 | 2,809 | 17.4 | 26,190 | 22,588 | 9,268 | 6 (0.8) | 7.5 | -1,635 | -1,635 |
| pull_uw_fix15m | 711 | 27,129 | 5,562 | 4.9 | 13,878 | 13,251 | 7,758 | 3 (0.4) | 10.3 | -3,005 | -3,005 |
| recov45pt_b7.5 | 707 | 30,048 | 5,522 | 5.4 | 15,108 | 14,940 | 6,843 | 4 (0.6) | 7.1 | -3,020 | -3,005 |
| scr60_b15 | 708 | 31,683 | 4,923 | 6.4 | 16,278 | 15,406 | 7,628 | 4 (0.6) | 8.8 | -3,020 | -3,005 |
| spd37.5pt_30s | 708 | 19,983 | 5,791 | 3.5 | 13,403 | 6,581 | 4,643 | 2 (0.3) | 9.0 | -3,020 | -3,005 |
| step_f75_g75pt | 707 | 30,463 | 5,572 | 5.5 | 16,163 | 14,300 | 7,808 | 4 (0.6) | 7.2 | -3,020 | -3,005 |
| struct2pt | 713 | 7,054 | 6,766 | 1.0 | 3,143 | 3,911 | 4,413 | 1 (0.1) | 18.0 | -3,005 | -3,005 |
| stuck15m_best2 | 709 | 25,563 | 5,562 | 4.6 | 12,903 | 12,660 | 5,878 | 5 (0.7) | 8.0 | -3,005 | -3,005 |
| sup0.3_3s | 707 | 29,403 | 7,072 | 4.2 | 16,483 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| swing2pt | 712 | 16,794 | 6,532 | 2.6 | 12,313 | 4,481 | 3,233 | 1 (0.1) | 14.7 | -3,005 | -3,005 |
| tinst50 | 706 | 31,118 | 6,982 | 4.5 | 17,788 | 13,330 | 6,168 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| trend1 | 702 | 28,267 | 7,072 | 4.0 | 15,577 | 12,690 | 6,308 | 6 (0.9) | 7.1 | -3,020 | -3,005 |
| ts15m | 707 | 31,118 | 7,072 | 4.4 | 15,408 | 15,710 | 9,228 | 5 (0.7) | 7.9 | -3,020 | -3,005 |
| tstep5m_25 | 711 | 28,129 | 4,807 | 5.9 | 13,693 | 14,436 | 8,128 | 1 (0.1) | 8.7 | -3,005 | -3,005 |
| vol2 | 573 | 19,652 | 5,794 | 3.4 | 10,510 | 9,141 | 4,591 | 4 (0.7) | 8.4 | -3,020 | -3,020 |
| xs2_uw15 | 709 | 27,883 | 3,400 | 8.2 | 14,693 | 13,191 | 6,543 | 1 (0.1) | 9.9 | -3,005 | -2,775 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 713 | 8,344 | 5,444 | 1.5 | 3,841 | 4,503 | 4,513 | 1 (0.1) | 18.7 | -2,012 | -2,012 |
| relay_L2 | 710 | 6,349 | 4,131 | 1.5 | 996 | 5,353 | 4,058 | 0 (0.0) | 21.3 | -1,152 | -1,200 |
| relay_L3 | 710 | -521 | 4,131 | -0.1 | 146 | -667 | 271 | 0 (0.0) | 22.4 | -1,065 | -1,200 |
| relay_T1 | 712 | 5,254 | 5,606 | 0.9 | 4,158 | 1,096 | -27 | 1 (0.1) | 33.3 | -3,005 | -3,075 |
| relay_T2 | 713 | 3,214 | 4,078 | 0.8 | 5,108 | -1,894 | 223 | 0 (0.0) | 36.5 | -1,975 | -2,045 |
| relay_LT | 706 | 1,590 | 6,002 | 0.3 | 2,910 | -1,320 | 2,788 | 0 (0.0) | 38.2 | -1,265 | -1,265 |
| relay_scr | 708 | 31,683 | 4,923 | 6.4 | 16,278 | 15,406 | 7,628 | 4 (0.6) | 8.8 | -3,020 | -3,005 |
| relay_spd | 710 | 12,754 | 5,161 | 2.5 | 10,053 | 2,701 | 2,613 | 0 (0.0) | 10.3 | -2,440 | -2,440 |
| relay_struct | 713 | 6,929 | 6,666 | 1.0 | 3,978 | 2,951 | 4,218 | 1 (0.1) | 18.7 | -3,005 | -3,005 |
| relay_part | 707 | 33,201 | 4,069 | 8.2 | 16,003 | 17,198 | 7,958 | 6 (0.8) | 7.1 | -2,020 | -2,015 |
| relay_xs | 710 | 18,614 | 3,472 | 5.4 | 9,373 | 9,241 | 6,243 | 0 (0.0) | 12.7 | -2,405 | -2,220 |
| relay_ts | 707 | 28,583 | 7,072 | 4.0 | 15,778 | 12,805 | 6,308 | 6 (0.8) | 7.6 | -3,020 | -3,005 |
| relay_cutat | 707 | 29,098 | 7,072 | 4.1 | 16,178 | 12,920 | 6,308 | 5 (0.7) | 7.1 | -3,020 | -3,005 |
| relay_stuck | 707 | 28,498 | 7,072 | 4.0 | 13,188 | 15,310 | 8,573 | 4 (0.6) | 7.9 | -3,020 | -3,005 |
| relay_recov | 707 | 30,048 | 5,522 | 5.4 | 15,108 | 14,940 | 6,843 | 4 (0.6) | 7.1 | -3,020 | -3,005 |
| relay_tstep | 708 | 26,288 | 6,307 | 4.2 | 12,263 | 14,025 | 6,633 | 3 (0.4) | 7.3 | -3,005 | -3,005 |
| relay_imb | 707 | 26,583 | 7,072 | 3.8 | 14,228 | 12,355 | 6,308 | 6 (0.8) | 7.8 | -3,020 | -3,005 |
| relay_sup2 | 707 | 28,483 | 7,072 | 4.0 | 16,518 | 11,965 | 6,308 | 6 (0.8) | 7.5 | -3,020 | -3,005 |
| relay_cool | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| relay_kmax | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 6 (0.8) | 7.1 | -3,020 | -3,005 |
| relay_dcap | 706 | 28,728 | 7,072 | 4.1 | 15,923 | 12,805 | 6,193 | 6 (0.8) | 7.1 | -3,020 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 707 | 28,843 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 0.8 | -3,020 | -3,005 | 0.05 (28,843 / -10,090 / 13,322) |
| bell | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 0.8 | -3,020 | -3,005 | 0.05 (31,608 / -7,946 / 13,362) |
| best_single:part5pt | 707 | 48,778 | 2,809 | 17.4 | 26,190 | 22,588 | 9,268 | 0.8 | -1,635 | -1,635 | 0.05 (48,778 / 18,244 / 39,152) |
| stack_b60:part5pt+tstep5m_25+stop120 | 712 | 45,689 | 1,389 | 32.9 | 23,308 | 22,381 | 9,968 | 0.3 | -1,335 | -1,335 | 0.05 (45,689 / 17,545 / 35,646) |
| stack_bell:part5pt+tstep5m_25+stop120 | 712 | 45,689 | 1,389 | 32.9 | 23,308 | 22,381 | 9,968 | 0.3 | -1,335 | -1,335 | 0.05 (45,689 / 17,545 / 35,646) |
| foldApick:part5pt | 707 | 48,778 | 2,809 | 17.4 | 26,190 | 22,588 | 9,268 | 0.8 | -1,635 | -1,635 | 0.05 (48,778 / 18,244 / 39,152) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 4.1 -> part5pt 17.4 -> tstep5m_25 27.2 -> stop120 32.9

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.5 -> part5pt 18.1 -> tstep5m_25 27.2 -> stop120 32.9


---

## IR_NY05 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 3.8 ($22,576 / DD $5,960) vs bell 4.0 ($24,061 / DD $5,965); best time exit alone by income/DD = tx90m (4.0). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix30m = 6.0 (income $27,272, DD $4,530) beats the bare 60-min row (3.8) and the bell row (4.0).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $53,818, DD $2,562, income/DD 21.0, largest loss $-1,872, worst day $-1,757; fold-A-only pick = part5pt (fold B $29,095).
**Best stack:** part5pt+tstep10m_25 -> income $55,660, max DD $1,917, income/DD 29.0, fold A $27,042, fold B $28,618, L6M $12,335, stop-outs 0.0 per 100, largest loss $-1,497, worst day $-1,382, date-shift luck p 0.05 (real 55,660 vs shifted median 20,735 / max 41,436).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, DCAP, IMB, KMAX, RECOV, SCR, SPD, STEP, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. tstep10m_25: TSTEP (relay key tstep): every 10 minutes the resting stop moves 25% of its ORIGINAL distance toward entry (to entry once the distance is used up); tightens only

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |
| + part5pt | 975 | 54,791 | 2,562 | 21.4 | 26,574 | 28,217 | 12,653 | 5 (0.5) | 11.1 | -1,872 | -1,757 |
| + tstep10m_25 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0 (0.0) | 11.9 | -1,497 | -1,382 |


Vector: irm/IRM_vec_IR_NY05_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY05 detail tables

## IR_NY05 (T 6 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| hold to bell (no time exit) | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 1023 | -4,456 | 7,421 | -0.6 | -3,140 | -1,316 | -4,499 | 0 (0.0) | 24.8 | -1,790 | -2,269 |
| tx10m | 1011 | 8,637 | 7,374 | 1.2 | 58 | 8,579 | 4,016 | 0 (0.0) | 18.4 | -1,960 | -1,794 |
| tx15m | 999 | 14,580 | 5,083 | 2.9 | 976 | 13,604 | 8,076 | 1 (0.1) | 16.3 | -3,005 | -2,890 |
| tx30m | 985 | 22,643 | 5,920 | 3.8 | 2,650 | 19,993 | 10,435 | 2 (0.2) | 12.6 | -3,005 | -3,005 |
| tx45m | 976 | 20,581 | 6,870 | 3.0 | 3,779 | 16,802 | 10,805 | 4 (0.4) | 11.1 | -3,005 | -3,005 |
| tx60m (bare) | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| tx90m | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |
| bell (none) | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 1023 | -4,721 | 8,931 | -0.5 | -3,280 | -1,441 | -2,809 | 0 (0.0) | 27.1 | -1,730 | -1,749 | 285 | -85,109 | -53,170 |
| pull_mkt_p90 | 1001 | 8,390 | 6,042 | 1.4 | -1,063 | 9,454 | 5,321 | 0 (0.0) | 18.9 | -2,390 | -2,275 | 165 | -71,884 | -55,244 |
| pull_mkt_p95 | 994 | 18,554 | 6,020 | 3.1 | 2,041 | 16,513 | 9,446 | 1 (0.1) | 15.8 | -3,005 | -2,890 | 118 | -54,431 | -48,646 |
| pull_mkt_fix2m | 1024 | -5,806 | 8,002 | -0.7 | -5,585 | -221 | -2,654 | 0 (0.0) | 34.0 | -1,410 | -1,689 | 393 | -75,427 | -43,785 |
| pull_mkt_fix5m | 1023 | -4,316 | 7,398 | -0.6 | -3,075 | -1,241 | -4,579 | 0 (0.0) | 25.0 | -1,775 | -2,249 | 261 | -85,638 | -54,219 |
| pull_mkt_fix10m | 1011 | 8,837 | 7,219 | 1.2 | 278 | 8,559 | 3,951 | 0 (0.0) | 18.3 | -1,960 | -1,839 | 164 | -73,944 | -56,599 |
| pull_mkt_fix15m | 999 | 14,440 | 5,182 | 2.8 | 936 | 13,504 | 8,116 | 1 (0.1) | 16.3 | -3,005 | -2,890 | 126 | -66,070 | -55,595 |
| pull_mkt_fix30m | 985 | 22,523 | 5,920 | 3.8 | 2,550 | 19,973 | 10,495 | 2 (0.2) | 12.6 | -3,005 | -3,005 | 59 | -45,961 | -45,066 |
| pull_scratch_p75 | 1016 | 1,583 | 8,095 | 0.2 | 414 | 1,169 | 511 | 0 (0.0) | 17.4 | -1,960 | -1,845 | 179 | -75,671 | -53,627 |
| pull_scratch_p90 | 993 | 15,364 | 5,252 | 2.9 | 2,536 | 12,828 | 7,756 | 0 (0.0) | 13.6 | -2,470 | -2,355 | 104 | -60,713 | -52,074 |
| pull_scratch_p95 | 988 | 21,418 | 5,968 | 3.6 | 4,630 | 16,788 | 10,201 | 1 (0.1) | 12.6 | -3,005 | -2,890 | 79 | -47,107 | -45,908 |
| pull_scratch_fix2m | 1022 | -4,626 | 8,406 | -0.6 | -3,680 | -946 | -2,384 | 0 (0.0) | 21.6 | -1,775 | -1,660 | 260 | -71,543 | -49,780 |
| pull_scratch_fix5m | 1015 | 622 | 7,591 | 0.1 | 959 | -336 | -1,679 | 0 (0.0) | 15.8 | -1,970 | -1,845 | 161 | -78,639 | -55,615 |
| pull_scratch_fix10m | 1006 | 16,241 | 3,658 | 4.4 | 4,697 | 11,543 | 7,736 | 0 (0.0) | 12.5 | -2,225 | -2,110 | 98 | -62,769 | -54,049 |
| pull_scratch_fix15m | 992 | 19,929 | 4,807 | 4.1 | 3,150 | 16,778 | 10,131 | 1 (0.1) | 11.9 | -3,005 | -2,890 | 71 | -55,744 | -50,949 |
| pull_scratch_fix30m | 983 | 27,272 | 4,530 | 6.0 | 6,269 | 21,003 | 10,875 | 2 (0.2) | 10.4 | -3,005 | -3,005 | 27 | -32,726 | -36,531 |
| pull_uw_p75 | 1022 | -5,961 | 9,721 | -0.6 | -4,615 | -1,346 | -2,809 | 0 (0.0) | 28.1 | -1,730 | -1,749 | 270 | -87,852 | -54,788 |
| pull_uw_p90 | 1001 | 8,355 | 6,042 | 1.4 | -1,298 | 9,654 | 5,321 | 0 (0.0) | 19.8 | -2,390 | -2,275 | 161 | -72,379 | -55,705 |
| pull_uw_p95 | 994 | 17,504 | 6,020 | 2.9 | 866 | 16,638 | 9,446 | 1 (0.1) | 16.8 | -3,005 | -2,890 | 116 | -55,711 | -48,877 |
| pull_uw_fix2m | 1024 | -7,301 | 9,667 | -0.8 | -6,875 | -426 | -2,484 | 0 (0.0) | 35.2 | -1,410 | -1,689 | 350 | -81,509 | -47,796 |
| pull_uw_fix5m | 1023 | -4,276 | 7,748 | -0.6 | -3,335 | -941 | -4,579 | 0 (0.0) | 25.4 | -1,775 | -2,249 | 239 | -87,912 | -56,418 |
| pull_uw_fix10m | 1008 | 8,456 | 7,219 | 1.2 | 13 | 8,444 | 4,156 | 0 (0.0) | 18.5 | -1,960 | -1,839 | 151 | -75,476 | -58,096 |
| pull_uw_fix15m | 999 | 14,350 | 5,182 | 2.8 | 761 | 13,589 | 8,116 | 1 (0.1) | 16.2 | -3,005 | -2,890 | 122 | -66,620 | -56,056 |
| pull_uw_fix30m | 985 | 22,623 | 5,820 | 3.9 | 2,650 | 19,973 | 10,495 | 2 (0.2) | 12.6 | -3,005 | -3,005 | 58 | -45,976 | -45,181 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 1024 | -7,301 | 7,745 | -0.9 | -4,270 | -3,031 | -1,904 | 686 (67.0) | 67.2 | -95 | -354 |
| stop5 | 1024 | -5,881 | 7,566 | -0.8 | -2,525 | -3,356 | -1,639 | 553 (54.0) | 54.5 | -140 | -429 |
| stop7.5 | 1024 | -9,046 | 10,639 | -0.9 | -4,770 | -4,276 | -1,704 | 460 (44.9) | 45.7 | -185 | -634 |
| stop10 | 1024 | -8,916 | 11,550 | -0.8 | -4,015 | -4,901 | -2,814 | 387 (37.8) | 38.8 | -225 | -829 |
| stop12.5 | 1023 | -8,436 | 11,640 | -0.7 | -4,205 | -4,231 | -3,514 | 330 (32.3) | 33.7 | -275 | -1,019 |
| stop15 | 1019 | -12,407 | 15,761 | -0.8 | -4,791 | -7,616 | -5,599 | 297 (29.1) | 31.0 | -320 | -1,224 |
| stop20 | 1016 | -7,972 | 12,426 | -0.6 | -3,761 | -4,211 | -3,399 | 225 (22.1) | 24.8 | -425 | -1,274 |
| stop30 | 1005 | -4,089 | 8,817 | -0.5 | 257 | -4,346 | -5,764 | 148 (14.7) | 19.0 | -630 | -1,699 |
| stop45 | 996 | 3,524 | 6,744 | 0.5 | 2,981 | 544 | -1,884 | 85 (8.5) | 14.6 | -915 | -1,594 |
| stop60 | 993 | 6,844 | 8,152 | 0.8 | 5,990 | 853 | 516 | 56 (5.6) | 12.9 | -1,215 | -2,194 |
| stop90 | 982 | 23,007 | 5,614 | 4.1 | 7,029 | 15,978 | 7,396 | 20 (2.0) | 10.9 | -1,810 | -1,810 |
| stop120 | 977 | 24,791 | 5,939 | 4.2 | 6,524 | 18,268 | 10,120 | 7 (0.7) | 10.7 | -2,405 | -2,405 |
| stop150 (bare) | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 1021 | -3,002 | 9,116 | -0.3 | -5,015 | 2,014 | -414 | 0 (0.0) | 24.3 | -1,785 | -1,670 |
| cancel3s | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| chand4 | 990 | 18,723 | 8,246 | 2.3 | 2,080 | 16,643 | 9,366 | 0 (0.0) | 12.2 | -2,780 | -2,780 |
| cool5m | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| cut30m_30pt | 983 | 25,977 | 5,024 | 5.2 | 5,454 | 20,523 | 10,230 | 2 (0.2) | 11.2 | -3,005 | -3,005 |
| dcap1 | 974 | 22,461 | 5,960 | 3.8 | 3,914 | 18,547 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| imb10s_0.2 | 987 | 20,098 | 5,740 | 3.5 | 1,800 | 18,298 | 10,806 | 4 (0.4) | 15.0 | -3,005 | -3,005 |
| kmax2 | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| part5pt | 975 | 53,818 | 2,562 | 21.0 | 24,724 | 29,095 | 13,508 | 4 (0.4) | 11.3 | -1,872 | -1,757 |
| pull_scratch_fix30m | 983 | 27,272 | 4,530 | 6.0 | 6,269 | 21,003 | 10,875 | 2 (0.2) | 10.4 | -3,005 | -3,005 |
| recov45pt_b7.5 | 977 | 21,781 | 5,939 | 3.7 | 3,914 | 17,868 | 10,115 | 3 (0.3) | 11.1 | -3,005 | -3,005 |
| scr60_b0 | 978 | 22,056 | 6,282 | 3.5 | 3,564 | 18,493 | 11,601 | 4 (0.4) | 11.1 | -3,005 | -3,005 |
| spd37.5pt_30s | 976 | 21,521 | 5,960 | 3.6 | 5,189 | 16,332 | 8,900 | 2 (0.2) | 11.4 | -3,005 | -3,005 |
| step_relay | 996 | 9,189 | 5,145 | 1.8 | 1,306 | 7,884 | 4,336 | 1 (0.1) | 33.0 | -3,005 | -2,890 |
| struct0pt X | 1005 | -1,434 | 7,936 | -0.2 | -3,623 | 2,189 | -2,319 | 1 (0.1) | 19.0 | -3,005 | -3,005 |
| stuck30m_best37.5 | 985 | 22,623 | 5,820 | 3.9 | 2,650 | 19,973 | 10,495 | 2 (0.2) | 12.6 | -3,005 | -3,005 |
| sup0.3_3s | 976 | 21,866 | 5,960 | 3.7 | 3,914 | 17,953 | 11,065 | 4 (0.4) | 11.0 | -3,005 | -3,005 |
| swing2pt X | 1011 | 5,287 | 7,245 | 0.7 | -302 | 5,589 | 2,821 | 0 (0.0) | 19.0 | -1,960 | -1,730 |
| tinst50 | 972 | 25,866 | 5,945 | 4.4 | 6,068 | 19,797 | 12,335 | 4 (0.4) | 10.7 | -3,005 | -3,005 |
| trend0.5 | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| ts30m | 976 | 22,211 | 6,447 | 3.4 | 3,884 | 18,327 | 11,130 | 4 (0.4) | 11.5 | -3,005 | -3,005 |
| tstep10m_25 | 985 | 26,743 | 5,395 | 5.0 | 8,700 | 18,043 | 9,120 | 0 (0.0) | 11.5 | -2,255 | -2,255 |
| vol2 | 807 | 18,339 | 6,285 | 2.9 | 8,612 | 9,727 | 6,720 | 2 (0.2) | 11.9 | -3,005 | -3,005 |
| xs2_uw5 | 979 | 18,737 | 6,832 | 2.7 | 4,674 | 14,063 | 7,696 | 2 (0.2) | 11.6 | -3,005 | -3,005 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 1005 | 1,181 | 6,261 | 0.2 | -1,675 | 2,856 | -1,847 | 1 (0.1) | 18.4 | -2,077 | -2,342 |
| relay_L2 | 999 | 2,575 | 5,832 | 0.4 | -688 | 3,263 | -3,452 | 0 (0.0) | 19.0 | -1,520 | -2,332 |
| relay_L3 | 998 | 2,572 | 5,297 | 0.5 | -153 | 2,725 | -2,877 | 0 (0.0) | 19.2 | -1,267 | -2,167 |
| relay_T1 | 1001 | 9,015 | 4,473 | 2.0 | 4,741 | 4,274 | 1,991 | 0 (0.0) | 33.3 | -2,255 | -2,264 |
| relay_T2 | 1015 | 4,267 | 4,067 | 1.0 | 1,714 | 2,554 | -559 | 0 (0.0) | 37.0 | -1,785 | -1,670 |
| relay_LT | 980 | 2,147 | 4,310 | 0.5 | -794 | 2,940 | -868 | 0 (0.0) | 36.7 | -1,235 | -2,167 |
| relay_scr | 982 | 16,202 | 8,172 | 2.0 | 2,684 | 13,518 | 8,781 | 4 (0.4) | 12.8 | -3,005 | -3,005 |
| relay_spd | 979 | 16,162 | 5,939 | 2.7 | 4,219 | 11,943 | 5,356 | 0 (0.0) | 12.2 | -2,725 | -2,725 |
| relay_struct | 1005 | -1,989 | 8,211 | -0.2 | -3,083 | 1,094 | -2,714 | 1 (0.1) | 18.4 | -3,005 | -3,005 |
| relay_part | 975 | 29,363 | 5,547 | 5.3 | 9,049 | 20,315 | 10,858 | 4 (0.4) | 10.9 | -2,087 | -2,077 |
| relay_xs | 987 | 14,118 | 7,566 | 1.9 | 2,290 | 11,828 | 4,611 | 2 (0.2) | 13.1 | -3,005 | -3,005 |
| relay_ts | 976 | 22,211 | 6,447 | 3.4 | 3,884 | 18,327 | 11,130 | 4 (0.4) | 11.5 | -3,005 | -3,005 |
| relay_cutat | 975 | 23,111 | 5,960 | 3.9 | 4,764 | 18,347 | 10,915 | 3 (0.3) | 10.8 | -3,005 | -3,005 |
| relay_stuck | 985 | 22,623 | 5,820 | 3.9 | 2,650 | 19,973 | 10,495 | 2 (0.2) | 12.6 | -3,005 | -3,005 |
| relay_recov | 977 | 21,781 | 5,939 | 3.7 | 3,914 | 17,868 | 10,115 | 3 (0.3) | 11.1 | -3,005 | -3,005 |
| relay_tstep | 985 | 26,743 | 5,395 | 5.0 | 8,700 | 18,043 | 9,120 | 0 (0.0) | 11.5 | -2,255 | -2,255 |
| relay_imb | 977 | 20,671 | 7,664 | 2.7 | 1,819 | 18,852 | 11,230 | 4 (0.4) | 11.5 | -3,005 | -3,005 |
| relay_sup2 | 978 | 18,951 | 6,469 | 2.9 | 1,764 | 17,188 | 10,475 | 4 (0.4) | 11.9 | -3,005 | -3,005 |
| relay_cool | 974 | 22,461 | 5,960 | 3.8 | 3,914 | 18,547 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| relay_kmax | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| relay_dcap | 974 | 22,461 | 5,960 | 3.8 | 3,914 | 18,547 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 0.4 | -3,005 | -3,005 | 0.05 (22,576 / -8,699 / 15,914) |
| bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 0.5 | -3,005 | -3,005 | 0.05 (24,061 / -8,973 / 14,219) |
| best_single:part5pt | 975 | 53,818 | 2,562 | 21.0 | 24,724 | 29,095 | 13,508 | 0.4 | -1,872 | -1,757 | 0.05 (53,818 / 19,709 / 41,989) |
| stack_b60:part5pt+tstep10m_25 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0.0 | -1,497 | -1,382 | 0.05 (55,660 / 20,735 / 41,436) |
| stack_bell:part5pt+tstep10m_25 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0.0 | -1,497 | -1,382 | 0.05 (55,660 / 20,735 / 41,436) |
| foldApick:part5pt | 975 | 53,818 | 2,562 | 21.0 | 24,724 | 29,095 | 13,508 | 0.4 | -1,872 | -1,757 | 0.05 (53,818 / 19,709 / 41,989) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 3.8 -> part5pt 21.0 -> tstep10m_25 29.0

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.0 -> part5pt 21.4 -> tstep10m_25 29.0


---

## IR_AS04 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.1 ($5,885 / DD $5,523) vs bell 1.7 ($10,889 / DD $6,431); best time exit alone by income/DD = tx15m (1.9). Pull rules from the book's own winners' time-to-target: best row pull_mkt_fix2m = 2.4 (income $3,541, DD $1,483) beats the bare 60-min row (1.1) and the bell row (1.7).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $16,063, DD $1,996, income/DD 8.0, largest loss $-1,630, worst day $-1,555; fold-A-only pick = part5pt (fold B $12,527).
**Best stack:** part5pt+cut5m_20pt+imb10s_0.3 -> income $19,046, max DD $835, income/DD 22.8, fold A $5,126, fold B $13,920, L6M $5,778, stop-outs 0.0 per 100, largest loss $-835, worst day $-760, date-shift luck p 0.05 (real 19,046 vs shifted median 3,157 / max 10,066).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, DCAP, IMB, KMAX, SCR, SPD, STEP, STRUCT, SUP, TINST, TREND, TS, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. cut5m_20pt: CUTAT (relay key cutat): one check at the first second after 5 min in the trade: open P&L <= -20 pt -> market exit
3. imb10s_0.3: IMB (relay key imb, L2-only): under water and the 10-level imbalance has been against the trade by >= 0.30 in each of the last 10 seconds -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 3 (0.6) | 5.4 | -3,005 | -4,250 |
| + part5pt | 464 | 20,444 | 2,651 | 7.7 | 6,458 | 13,987 | 5,918 | 3 (0.6) | 5.4 | -1,630 | -2,240 |
| + cut5m_20pt | 467 | 20,300 | 1,436 | 14.1 | 5,720 | 14,580 | 6,041 | 0 (0.0) | 7.5 | -835 | -782 |
| + imb10s_0.3 | 472 | 19,046 | 835 | 22.8 | 5,126 | 13,920 | 5,778 | 0 (0.0) | 12.1 | -835 | -760 |


Vector: irm/IRM_vec_IR_AS04_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_AS04 detail tables

## IR_AS04 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 1 (0.2) | 9.8 | -3,005 | -2,930 |
| hold to bell (no time exit) | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 3 (0.6) | 5.4 | -3,005 | -4,250 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 473 | 2,771 | 1,664 | 1.7 | -392 | 3,162 | 1,286 | 0 (0.0) | 25.6 | -1,375 | -1,300 |
| tx10m | 473 | 186 | 3,441 | 0.1 | -407 | 592 | -1,429 | 0 (0.0) | 20.7 | -2,095 | -2,424 |
| tx15m | 473 | 4,991 | 2,662 | 1.9 | 473 | 4,517 | -574 | 0 (0.0) | 17.3 | -1,750 | -2,384 |
| tx30m | 472 | 4,626 | 4,726 | 1.0 | 1,153 | 3,472 | -144 | 1 (0.2) | 13.8 | -3,005 | -2,930 |
| tx45m | 472 | 5,241 | 4,971 | 1.1 | 658 | 4,582 | 541 | 1 (0.2) | 11.7 | -3,005 | -2,930 |
| tx60m (bare) | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 1 (0.2) | 9.8 | -3,005 | -2,930 |
| tx90m | 468 | 8,355 | 4,526 | 1.8 | 1,933 | 6,422 | 1,151 | 1 (0.2) | 9.0 | -3,005 | -2,930 |
| bell (none) | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 3 (0.6) | 5.4 | -3,005 | -4,250 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 473 | 3,106 | 2,619 | 1.2 | -1,487 | 4,592 | 2,286 | 0 (0.0) | 26.2 | -1,760 | -1,685 | 142 | -21,642 | -18,713 |
| pull_mkt_p90 | 472 | 4,666 | 3,252 | 1.4 | -702 | 5,367 | -314 | 0 (0.0) | 18.2 | -2,110 | -2,749 | 96 | -22,095 | -20,800 |
| pull_mkt_p95 | 472 | 4,166 | 4,446 | 0.9 | -87 | 4,252 | 421 | 1 (0.2) | 17.4 | -3,005 | -2,930 | 88 | -20,116 | -18,321 |
| pull_mkt_fix2m | 473 | 3,541 | 1,483 | 2.4 | 208 | 3,332 | 1,046 | 0 (0.0) | 29.6 | -880 | -805 | 192 | -17,449 | -14,955 |
| pull_mkt_fix5m | 473 | 2,781 | 1,704 | 1.6 | -357 | 3,137 | 1,251 | 0 (0.0) | 25.6 | -1,415 | -1,340 | 142 | -21,967 | -18,713 |
| pull_mkt_fix10m | 473 | 231 | 3,446 | 0.1 | -347 | 577 | -1,439 | 0 (0.0) | 20.7 | -2,095 | -2,434 | 110 | -26,462 | -20,658 |
| pull_mkt_fix15m | 473 | 4,991 | 2,662 | 1.9 | 473 | 4,517 | -574 | 0 (0.0) | 17.3 | -1,750 | -2,384 | 87 | -23,431 | -22,386 |
| pull_mkt_fix30m | 472 | 4,566 | 4,751 | 1.0 | 1,143 | 3,422 | -154 | 1 (0.2) | 13.8 | -3,005 | -2,930 | 63 | -21,595 | -20,200 |
| pull_scratch_p75 | 473 | 3,836 | 1,995 | 1.9 | -247 | 4,082 | 2,021 | 0 (0.0) | 17.8 | -1,995 | -1,920 | 95 | -19,295 | -18,515 |
| pull_scratch_p90 | 472 | 3,491 | 4,686 | 0.7 | 118 | 3,372 | 66 | 0 (0.0) | 13.8 | -2,485 | -3,229 | 67 | -21,354 | -18,439 |
| pull_scratch_p95 | 471 | 5,585 | 4,071 | 1.4 | 733 | 4,852 | 1,296 | 1 (0.2) | 12.7 | -3,005 | -2,930 | 54 | -14,481 | -14,427 |
| pull_scratch_fix2m | 473 | 4,346 | 1,823 | 2.4 | 948 | 3,397 | 1,116 | 0 (0.0) | 19.0 | -1,425 | -1,350 | 141 | -16,397 | -15,133 |
| pull_scratch_fix5m | 473 | 3,721 | 1,995 | 1.9 | 18 | 3,702 | 2,201 | 0 (0.0) | 15.4 | -1,995 | -1,920 | 94 | -20,795 | -17,930 |
| pull_scratch_fix10m | 473 | 2,691 | 4,106 | 0.7 | 498 | 2,192 | -79 | 0 (0.0) | 12.1 | -2,485 | -2,764 | 66 | -22,854 | -20,104 |
| pull_scratch_fix15m | 473 | 2,336 | 4,702 | 0.5 | 848 | 1,487 | -779 | 0 (0.0) | 11.6 | -2,485 | -3,229 | 55 | -24,581 | -20,551 |
| pull_scratch_fix30m | 471 | 6,845 | 4,141 | 1.7 | 2,218 | 4,627 | 1,141 | 1 (0.2) | 8.9 | -3,005 | -2,930 | 26 | -15,226 | -15,856 |
| pull_uw_p75 | 473 | 2,661 | 2,854 | 0.9 | -1,627 | 4,287 | 2,381 | 0 (0.0) | 28.1 | -1,760 | -1,685 | 134 | -22,689 | -19,314 |
| pull_uw_p90 | 472 | 4,246 | 3,192 | 1.3 | -932 | 5,177 | -314 | 0 (0.0) | 20.1 | -2,110 | -2,749 | 92 | -22,815 | -21,101 |
| pull_uw_p95 | 472 | 3,936 | 4,446 | 0.9 | -317 | 4,252 | 421 | 1 (0.2) | 19.1 | -3,005 | -2,930 | 86 | -20,496 | -18,472 |
| pull_uw_fix2m | 473 | 3,396 | 1,756 | 1.9 | 598 | 2,797 | 1,226 | 0 (0.0) | 33.6 | -880 | -805 | 159 | -20,075 | -17,435 |
| pull_uw_fix5m | 473 | 2,911 | 1,862 | 1.6 | -352 | 3,262 | 1,376 | 0 (0.0) | 26.2 | -1,415 | -1,340 | 123 | -23,265 | -20,141 |
| pull_uw_fix10m | 473 | 381 | 3,446 | 0.1 | -402 | 782 | -1,439 | 0 (0.0) | 20.9 | -2,095 | -2,434 | 97 | -27,289 | -21,635 |
| pull_uw_fix15m | 473 | 5,106 | 2,582 | 2.0 | 518 | 4,587 | -574 | 0 (0.0) | 17.3 | -1,750 | -2,384 | 80 | -23,842 | -22,913 |
| pull_uw_fix30m | 472 | 4,436 | 4,751 | 0.9 | 1,013 | 3,422 | -154 | 1 (0.2) | 14.0 | -3,005 | -2,930 | 61 | -21,680 | -20,156 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 473 | -4,584 | 4,755 | -1.0 | -977 | -3,608 | -1,059 | 266 (56.2) | 56.4 | -550 | -685 |
| stop5 | 473 | -1,839 | 3,076 | -0.6 | -647 | -1,193 | 46 | 195 (41.2) | 41.4 | -550 | -580 |
| stop7.5 | 473 | -3,329 | 4,771 | -0.7 | -1,592 | -1,738 | -324 | 161 (34.0) | 34.5 | -550 | -630 |
| stop10 | 473 | -3,949 | 6,061 | -0.7 | -2,467 | -1,483 | 221 | 134 (28.3) | 29.4 | -550 | -949 |
| stop12.5 | 473 | -4,849 | 6,001 | -0.8 | -2,922 | -1,928 | -324 | 117 (24.7) | 25.8 | -550 | -1,099 |
| stop15 | 472 | -2,894 | 5,351 | -0.5 | -3,062 | 167 | 576 | 93 (19.7) | 21.8 | -550 | -1,259 |
| stop20 | 471 | -1,195 | 5,294 | -0.2 | -2,427 | 1,232 | 1,046 | 65 (13.8) | 17.8 | -550 | -1,179 |
| stop30 | 471 | -605 | 5,319 | -0.1 | -2,462 | 1,857 | -464 | 41 (8.7) | 14.2 | -785 | -1,749 |
| stop45 | 469 | 3,985 | 2,946 | 1.4 | 178 | 3,807 | 1,011 | 19 (4.1) | 11.5 | -1,045 | -1,684 |
| stop60 | 469 | 3,000 | 3,705 | 0.8 | -52 | 3,052 | -84 | 14 (3.0) | 10.9 | -1,285 | -2,259 |
| stop90 | 469 | 4,795 | 4,918 | 1.0 | 1,308 | 3,487 | -914 | 5 (1.1) | 10.0 | -1,825 | -3,459 |
| stop120 | 469 | 4,830 | 6,183 | 0.8 | 1,308 | 3,522 | -2,174 | 3 (0.6) | 9.8 | -2,410 | -4,119 |
| stop150 (bare) | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 1 (0.2) | 9.8 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar2 | 473 | 3,611 | 1,993 | 1.8 | 588 | 3,022 | 1,496 | 0 (0.0) | 29.2 | -1,410 | -1,335 |
| cancel5s | 299 | 6,338 | 3,260 | 1.9 | 962 | 5,376 | 659 | 1 (0.3) | 6.7 | -3,005 | -3,005 |
| chand2 X | 473 | 3,001 | 4,908 | 0.6 | 918 | 2,082 | -469 | 1 (0.2) | 22.6 | -3,005 | -2,930 |
| cool5m X | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 1 (0.2) | 9.8 | -3,005 | -2,930 |
| cut5m_20pt | 469 | 8,950 | 2,443 | 3.7 | 1,183 | 7,767 | 2,456 | 0 (0.0) | 11.1 | -1,530 | -1,455 |
| dcap1 X | 468 | 5,810 | 5,598 | 1.0 | 1,308 | 4,502 | -524 | 1 (0.2) | 9.8 | -3,005 | -3,005 |
| imb10s_0.3 | 472 | 7,116 | 4,423 | 1.6 | 1,263 | 5,852 | 566 | 1 (0.2) | 12.7 | -3,005 | -2,930 |
| kmax1 | 459 | 6,563 | 4,448 | 1.5 | 1,363 | 5,201 | 250 | 1 (0.2) | 9.6 | -3,005 | -2,930 |
| part5pt | 469 | 16,063 | 1,996 | 8.0 | 3,535 | 12,527 | 3,816 | 1 (0.2) | 10.0 | -1,630 | -1,555 |
| pull_mkt_fix2m | 473 | 3,541 | 1,483 | 2.4 | 208 | 3,332 | 1,046 | 0 (0.0) | 29.6 | -880 | -805 |
| recov20pt_b7.5 | 469 | 8,350 | 3,716 | 2.2 | 1,308 | 7,042 | 1,966 | 1 (0.2) | 10.2 | -3,005 | -2,930 |
| scr60_b15 X | 469 | 6,020 | 5,523 | 1.1 | 1,043 | 4,977 | -889 | 1 (0.2) | 10.7 | -3,005 | -2,930 |
| spd15pt_60s X | 469 | 3,670 | 3,756 | 1.0 | -1,572 | 5,242 | 2,001 | 0 (0.0) | 14.5 | -1,185 | -1,354 |
| step_f75_g37.5pt | 469 | 6,840 | 5,373 | 1.3 | 1,308 | 5,532 | 101 | 1 (0.2) | 10.0 | -3,005 | -2,930 |
| struct0pt X | 473 | 56 | 3,464 | 0.0 | -497 | 552 | -1,034 | 1 (0.2) | 26.2 | -3,005 | -2,930 |
| stuck15m_best2 | 471 | 6,825 | 2,477 | 2.8 | 1,008 | 5,817 | 926 | 0 (0.0) | 13.6 | -1,440 | -1,784 |
| sup0.3_3s X | 469 | 5,280 | 3,469 | 1.5 | -177 | 5,457 | -554 | 0 (0.0) | 15.6 | -2,010 | -3,359 |
| swing2pt X | 473 | 5,236 | 2,195 | 2.4 | -167 | 5,402 | 2,551 | 0 (0.0) | 20.1 | -2,030 | -1,955 |
| tinst50 | 469 | 8,635 | 4,853 | 1.8 | 2,608 | 6,027 | 551 | 1 (0.2) | 11.5 | -3,005 | -2,970 |
| trend0.5 | 447 | 8,752 | 5,196 | 1.7 | 1,797 | 6,955 | 780 | 1 (0.2) | 9.2 | -3,005 | -2,930 |
| ts5m | 470 | 6,445 | 4,923 | 1.3 | 2,603 | 3,842 | 101 | 1 (0.2) | 18.9 | -3,005 | -2,930 |
| tstep10m_50 | 472 | 6,346 | 3,146 | 2.0 | 208 | 6,137 | 951 | 0 (0.0) | 15.5 | -2,095 | -2,314 |
| vol1.5 X | 214 | 1,854 | 3,534 | 0.5 | -42 | 1,896 | 1,397 | 1 (0.5) | 14.0 | -3,005 | -3,005 |
| xs1_uw5 | 472 | 3,636 | 2,312 | 1.6 | 1,353 | 2,282 | 1,751 | 0 (0.0) | 18.9 | -1,765 | -1,690 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 473 | 128 | 3,227 | 0.0 | -492 | 620 | -1,339 | 1 (0.2) | 25.2 | -2,067 | -1,992 |
| relay_L2 | 468 | -1,943 | 3,289 | -0.6 | -517 | -1,426 | -225 | 1 (0.2) | 26.3 | -2,067 | -2,067 |
| relay_L3 | 469 | -3,795 | 5,532 | -0.7 | -1,867 | -1,928 | -225 | 0 (0.0) | 27.3 | -1,325 | -1,325 |
| relay_T1 | 472 | 3,726 | 3,182 | 1.2 | -567 | 4,292 | -864 | 0 (0.0) | 32.6 | -1,815 | -1,740 |
| relay_T2 | 473 | 1,076 | 2,571 | 0.4 | -1,157 | 2,232 | 1,326 | 0 (0.0) | 36.8 | -2,010 | -1,935 |
| relay_LT | 468 | -1,493 | 2,422 | -0.6 | -1,302 | -191 | -1,160 | 0 (0.0) | 39.3 | -1,472 | -1,397 |
| relay_scr | 469 | 6,020 | 5,523 | 1.1 | 1,043 | 4,977 | -889 | 1 (0.2) | 10.7 | -3,005 | -2,930 |
| relay_spd | 469 | 2,730 | 4,037 | 0.7 | -92 | 2,822 | -914 | 0 (0.0) | 10.9 | -2,010 | -3,254 |
| relay_struct | 473 | -909 | 3,939 | -0.2 | -492 | -418 | -1,439 | 1 (0.2) | 25.2 | -3,005 | -2,930 |
| relay_part | 469 | 8,525 | 3,855 | 2.2 | 1,308 | 7,217 | 933 | 1 (0.2) | 9.8 | -2,067 | -2,349 |
| relay_xs | 469 | 3,510 | 5,105 | 0.7 | 2,113 | 1,397 | -44 | 1 (0.2) | 12.4 | -3,005 | -2,930 |
| relay_ts | 469 | 6,525 | 5,523 | 1.2 | 2,493 | 4,032 | -814 | 1 (0.2) | 11.5 | -3,005 | -2,930 |
| relay_cutat | 469 | 5,285 | 6,123 | 0.9 | 1,308 | 3,977 | -1,124 | 1 (0.2) | 9.8 | -3,005 | -3,464 |
| relay_stuck | 472 | 4,436 | 4,751 | 0.9 | 1,013 | 3,422 | -154 | 1 (0.2) | 14.0 | -3,005 | -2,930 |
| relay_recov | 469 | 6,630 | 5,121 | 1.3 | 1,308 | 5,322 | 66 | 1 (0.2) | 9.8 | -3,005 | -2,930 |
| relay_tstep | 472 | 5,656 | 3,966 | 1.4 | 743 | 4,912 | -774 | 0 (0.0) | 12.9 | -2,255 | -2,949 |
| relay_imb | 472 | 7,116 | 4,423 | 1.6 | 1,263 | 5,852 | 566 | 1 (0.2) | 12.7 | -3,005 | -2,930 |
| relay_sup2 | 469 | 1,320 | 3,951 | 0.3 | -1,817 | 3,137 | -1,054 | 0 (0.0) | 19.2 | -1,945 | -3,149 |
| relay_cool | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 1 (0.2) | 9.8 | -3,005 | -2,930 |
| relay_kmax | 468 | 5,810 | 5,598 | 1.0 | 1,308 | 4,502 | -599 | 1 (0.2) | 9.8 | -3,005 | -2,940 |
| relay_dcap | 468 | 5,810 | 5,598 | 1.0 | 1,308 | 4,502 | -524 | 1 (0.2) | 9.8 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 469 | 5,885 | 5,523 | 1.1 | 1,308 | 4,577 | -524 | 0.2 | -3,005 | -2,930 | 0.05 (5,885 / -1,312 / 4,249) |
| bell | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 0.6 | -3,005 | -4,250 | 0.05 (10,889 / -3,323 / 6,897) |
| best_single:part5pt | 469 | 16,063 | 1,996 | 8.0 | 3,535 | 12,527 | 3,816 | 0.2 | -1,630 | -1,555 | 0.05 (16,063 / 4,851 / 9,385) |
| stack_b60:part5pt+cut5m_20pt+trend0.5 | 447 | 18,097 | 835 | 21.7 | 3,557 | 14,540 | 5,705 | 0.0 | -835 | -760 | 0.05 (18,097 / 4,749 / 8,090) |
| stack_bell:part5pt+cut5m_20pt+imb10s_0.3 | 472 | 19,046 | 835 | 22.8 | 5,126 | 13,920 | 5,778 | 0.0 | -835 | -760 | 0.05 (19,046 / 3,157 / 10,066) |
| foldApick:part5pt | 469 | 16,063 | 1,996 | 8.0 | 3,535 | 12,527 | 3,816 | 0.2 | -1,630 | -1,555 | 0.05 (16,063 / 4,851 / 9,385) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 -1000000000.0 -> part5pt 8.0 -> cut5m_20pt 20.4 -> trend0.5 21.7

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 1.7 -> part5pt 7.7 -> cut5m_20pt 14.1 -> imb10s_0.3 22.8


---

## IR_AS02 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 4.1 ($7,793 / DD $1,921) vs bell 4.6 ($14,388 / DD $3,138); best time exit alone by income/DD = tx90m (5.7). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 3.7 (income $7,363, DD $2,009) does not beat the bare 60-min row (4.1) and the bell row (4.6).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $12,426, DD $916, income/DD 13.6, largest loss $-637, worst day $-637; fold-A-only pick = part5pt (fold B $9,679).
**Best stack:** sup0.4_3s+part5pt -> income $16,868, max DD $636, income/DD 26.5, fold A $5,409, fold B $11,459, L6M $4,375, stop-outs 0.0 per 100, largest loss $-585, worst day $-585, date-shift luck p 0.05 (real 16,868 vs shifted median 2,554 / max 8,773).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STEP, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. sup0.4_3s: SUP (relay key sup2, L2-only): under water and the resting size at the first 3 own-side levels (bs3 / as3 of the per-second L2 feed) has stayed below 40% of its mean over the 3 s before the fill (entry value >= 6) for 3 consecutive seconds -> market exit
2. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |
| + sup0.4_3s | 333 | 14,598 | 1,109 | 13.2 | 4,131 | 10,467 | 3,733 | 0 (0.0) | 9.6 | -1,050 | -1,050 |
| + part5pt | 333 | 16,868 | 636 | 26.5 | 5,409 | 11,459 | 4,375 | 0 (0.0) | 9.6 | -585 | -585 |


Vector: irm/IRM_vec_IR_AS02_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_AS02 detail tables

## IR_AS02 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| hold to bell (no time exit) | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 333 | -1,027 | 2,886 | -0.4 | -699 | -328 | 8 | 0 (0.0) | 33.0 | -820 | -955 |
| tx10m | 333 | -1,847 | 3,466 | -0.5 | -559 | -1,288 | -242 | 0 (0.0) | 26.7 | -1,220 | -1,220 |
| tx15m | 333 | 1,533 | 2,281 | 0.7 | -499 | 2,032 | 1,113 | 0 (0.0) | 21.9 | -1,390 | -1,390 |
| tx30m | 333 | 5,168 | 2,019 | 2.6 | 141 | 5,027 | 2,243 | 0 (0.0) | 16.8 | -1,235 | -1,235 |
| tx45m | 333 | 5,458 | 2,756 | 2.0 | -459 | 5,917 | 3,258 | 0 (0.0) | 14.7 | -1,470 | -1,470 |
| tx60m (bare) | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| tx90m | 333 | 9,973 | 1,764 | 5.7 | 2,511 | 7,462 | 3,443 | 0 (0.0) | 9.6 | -1,380 | -1,380 |
| bell (none) | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 333 | 743 | 2,746 | 0.3 | -124 | 867 | 523 | 0 (0.0) | 29.4 | -1,125 | -1,125 | 110 | -15,722 | -8,672 |
| pull_mkt_p90 | 333 | 4,198 | 2,596 | 1.6 | 216 | 3,982 | 1,273 | 0 (0.0) | 22.2 | -1,400 | -1,400 | 82 | -14,372 | -10,777 |
| pull_mkt_p95 | 333 | 5,393 | 2,223 | 2.4 | 331 | 5,062 | 2,458 | 0 (0.0) | 21.0 | -1,180 | -1,180 | 74 | -12,403 | -10,003 |
| pull_mkt_fix2m | 333 | -6,372 | 6,372 | -1.0 | -2,184 | -4,188 | -2,292 | 0 (0.0) | 45.0 | -920 | -920 | 186 | -17,420 | -3,255 |
| pull_mkt_fix5m | 333 | -1,037 | 2,876 | -0.4 | -699 | -338 | 18 | 0 (0.0) | 33.0 | -820 | -955 | 130 | -16,129 | -7,299 |
| pull_mkt_fix10m | 333 | -1,922 | 3,506 | -0.5 | -564 | -1,358 | -282 | 0 (0.0) | 26.7 | -1,260 | -1,260 | 99 | -19,344 | -9,629 |
| pull_mkt_fix15m | 333 | 1,498 | 2,296 | 0.7 | -499 | 1,997 | 1,098 | 0 (0.0) | 21.9 | -1,390 | -1,390 | 84 | -16,937 | -10,642 |
| pull_mkt_fix30m | 333 | 5,168 | 2,019 | 2.6 | 141 | 5,027 | 2,243 | 0 (0.0) | 16.8 | -1,235 | -1,235 | 55 | -13,891 | -11,266 |
| pull_scratch_p75 | 333 | -257 | 3,575 | -0.1 | -334 | 77 | -377 | 0 (0.0) | 20.7 | -1,315 | -1,315 | 79 | -16,527 | -9,467 |
| pull_scratch_p90 | 333 | 3,693 | 3,832 | 1.0 | -319 | 4,012 | 2,598 | 0 (0.0) | 18.0 | -1,640 | -1,640 | 60 | -12,605 | -8,510 |
| pull_scratch_p95 | 333 | 7,363 | 2,009 | 3.7 | 801 | 6,562 | 3,573 | 0 (0.0) | 17.7 | -985 | -985 | 48 | -6,297 | -5,712 |
| pull_scratch_fix2m | 333 | -7,007 | 7,007 | -1.0 | -2,539 | -4,468 | -1,302 | 0 (0.0) | 30.9 | -1,315 | -1,315 | 139 | -17,828 | -5,073 |
| pull_scratch_fix5m | 333 | -282 | 3,447 | -0.1 | -504 | 222 | -267 | 0 (0.0) | 19.5 | -1,315 | -1,315 | 84 | -15,117 | -8,647 |
| pull_scratch_fix10m | 333 | -1,722 | 3,820 | -0.5 | -1,164 | -558 | 538 | 0 (0.0) | 17.7 | -1,315 | -1,315 | 67 | -18,809 | -11,059 |
| pull_scratch_fix15m | 333 | 3,643 | 2,516 | 1.4 | -539 | 4,182 | 2,153 | 0 (0.0) | 14.1 | -1,315 | -1,315 | 53 | -13,577 | -10,832 |
| pull_scratch_fix30m | 333 | 4,008 | 4,061 | 1.0 | -1,134 | 5,142 | 3,573 | 0 (0.0) | 12.9 | -1,640 | -1,640 | 35 | -13,139 | -9,929 |
| pull_uw_p75 | 333 | 1,153 | 2,676 | 0.4 | 326 | 827 | 663 | 0 (0.0) | 29.4 | -1,125 | -1,125 | 97 | -16,289 | -9,649 |
| pull_uw_p90 | 333 | 4,733 | 2,596 | 1.8 | 501 | 4,232 | 1,273 | 0 (0.0) | 22.2 | -1,400 | -1,400 | 73 | -14,513 | -11,453 |
| pull_uw_p95 | 333 | 5,733 | 2,223 | 2.6 | 616 | 5,117 | 2,458 | 0 (0.0) | 21.0 | -1,180 | -1,180 | 68 | -12,514 | -10,454 |
| pull_uw_fix2m | 333 | -6,467 | 6,467 | -1.0 | -1,889 | -4,578 | -2,217 | 0 (0.0) | 48.3 | -920 | -920 | 163 | -19,244 | -4,984 |
| pull_uw_fix5m | 333 | -1,652 | 2,876 | -0.6 | -829 | -823 | 28 | 0 (0.0) | 34.8 | -820 | -955 | 115 | -17,872 | -8,427 |
| pull_uw_fix10m | 333 | -2,052 | 3,506 | -0.6 | -574 | -1,478 | -282 | 0 (0.0) | 27.6 | -1,260 | -1,260 | 91 | -20,075 | -10,230 |
| pull_uw_fix15m | 333 | 1,733 | 2,296 | 0.8 | -249 | 1,982 | 1,098 | 0 (0.0) | 22.2 | -1,390 | -1,390 | 72 | -17,603 | -11,543 |
| pull_uw_fix30m | 333 | 5,488 | 2,019 | 2.7 | 351 | 5,137 | 2,243 | 0 (0.0) | 16.5 | -1,235 | -1,235 | 50 | -13,947 | -11,642 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 333 | -5,072 | 5,197 | -1.0 | -1,084 | -3,988 | -1,337 | 208 (62.5) | 62.5 | -150 | -155 |
| stop5 | 333 | -5,997 | 6,013 | -1.0 | -1,869 | -4,128 | -2,227 | 168 (50.5) | 50.8 | -165 | -305 |
| stop7.5 | 333 | -5,997 | 5,997 | -1.0 | -1,924 | -4,073 | -2,747 | 131 (39.3) | 40.5 | -185 | -320 |
| stop10 | 333 | -4,862 | 5,388 | -0.9 | -919 | -3,943 | -2,617 | 102 (30.6) | 32.7 | -240 | -450 |
| stop12.5 | 333 | -6,062 | 6,588 | -0.9 | -959 | -5,103 | -3,082 | 90 (27.0) | 29.4 | -280 | -530 |
| stop15 | 333 | -6,152 | 7,032 | -0.9 | -884 | -5,268 | -4,067 | 75 (22.5) | 26.4 | -370 | -655 |
| stop20 | 333 | -3,427 | 4,829 | -0.7 | 221 | -3,648 | -1,787 | 53 (15.9) | 20.4 | -440 | -810 |
| stop30 | 333 | 3,053 | 3,799 | 0.8 | 491 | 2,562 | 1,853 | 20 (6.0) | 14.4 | -620 | -620 |
| stop45 | 333 | 548 | 3,941 | 0.1 | 481 | 67 | 43 | 15 (4.5) | 13.5 | -920 | -920 |
| stop60 | 333 | 4,218 | 3,402 | 1.2 | -9 | 4,227 | 2,728 | 6 (1.8) | 12.3 | -1,215 | -1,215 |
| stop90 | 333 | 4,778 | 4,127 | 1.2 | -604 | 5,382 | 3,313 | 2 (0.6) | 12.3 | -1,810 | -1,810 |
| stop120 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| stop150 (bare) | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 333 | -2,312 | 3,182 | -0.7 | -939 | -1,373 | 213 | 0 (0.0) | 33.6 | -945 | -945 |
| cancel30s | 323 | 7,237 | 1,921 | 3.8 | 270 | 6,966 | 3,162 | 0 (0.0) | 12.1 | -1,160 | -1,160 |
| chand4 | 333 | 3,573 | 3,187 | 1.1 | 436 | 3,137 | 2,103 | 0 (0.0) | 15.3 | -1,415 | -1,415 |
| cool5m | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| cut15m_75pt | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| dcap1 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| imb10s_0.3 | 333 | 5,688 | 2,291 | 2.5 | 601 | 5,087 | 2,568 | 0 (0.0) | 14.7 | -1,170 | -1,170 |
| kmax1 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| part5pt | 333 | 12,426 | 916 | 13.6 | 2,746 | 9,679 | 4,230 | 0 (0.0) | 12.6 | -637 | -637 |
| pull_scratch_p95 | 333 | 7,363 | 2,009 | 3.7 | 801 | 6,562 | 3,573 | 0 (0.0) | 17.7 | -985 | -985 |
| recov20pt_b2 | 333 | 8,033 | 1,716 | 4.7 | 731 | 7,302 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| scr60_b15 | 333 | 8,143 | 1,921 | 4.2 | 526 | 7,617 | 3,313 | 0 (0.0) | 12.3 | -1,160 | -1,160 |
| spd37.5pt_30s | 333 | 7,393 | 1,921 | 3.8 | 526 | 6,867 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| step_f75_g75pt | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| struct2pt X | 333 | 303 | 2,835 | 0.1 | 586 | -283 | 428 | 0 (0.0) | 25.8 | -1,375 | -1,375 |
| stuck30m_best2 | 333 | 6,968 | 1,647 | 4.2 | 996 | 5,972 | 2,418 | 0 (0.0) | 14.4 | -1,055 | -1,055 |
| sup0.4_3s | 333 | 7,318 | 1,466 | 5.0 | 641 | 6,677 | 3,438 | 0 (0.0) | 15.3 | -1,005 | -1,005 |
| swing1pt X | 333 | -1,792 | 3,040 | -0.6 | -879 | -913 | -2 | 0 (0.0) | 28.5 | -995 | -995 |
| tinst25 | 333 | 8,883 | 1,856 | 4.8 | 561 | 8,322 | 3,853 | 0 (0.0) | 12.6 | -1,160 | -1,160 |
| trend0.25 | 316 | 7,506 | 1,921 | 3.9 | 301 | 7,205 | 3,292 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| ts30m | 333 | 6,848 | 2,001 | 3.4 | 146 | 6,702 | 3,113 | 0 (0.0) | 15.9 | -1,160 | -1,160 |
| tstep15m_25 X | 333 | 6,133 | 2,521 | 2.4 | -74 | 6,207 | 3,163 | 0 (0.0) | 12.0 | -1,510 | -1,510 |
| vol2 X | 204 | 1,423 | 2,752 | 0.5 | -439 | 1,862 | 607 | 0 (0.0) | 17.2 | -1,160 | -1,160 |
| xs2_uw15 | 333 | 6,863 | 1,727 | 4.0 | 1,746 | 5,117 | 2,163 | 0 (0.0) | 13.8 | -915 | -840 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 333 | -434 | 2,625 | -0.2 | -44 | -391 | 343 | 0 (0.0) | 28.5 | -1,192 | -1,192 |
| relay_L2 | 333 | -2,982 | 3,684 | -0.8 | 181 | -3,163 | -1,562 | 0 (0.0) | 30.9 | -780 | -780 |
| relay_L3 | 333 | -3,082 | 3,789 | -0.8 | 186 | -3,268 | -1,667 | 0 (0.0) | 31.2 | -780 | -780 |
| relay_T1 | 333 | 728 | 3,401 | 0.2 | -1,444 | 2,172 | 1,243 | 0 (0.0) | 33.3 | -1,055 | -1,055 |
| relay_T2 | 333 | -1,997 | 3,759 | -0.5 | -1,529 | -468 | 363 | 0 (0.0) | 40.5 | -995 | -995 |
| relay_LT | 333 | -2,534 | 3,381 | -0.7 | -1,189 | -1,346 | 308 | 0 (0.0) | 42.3 | -1,192 | -1,192 |
| relay_scr | 333 | 8,143 | 1,921 | 4.2 | 526 | 7,617 | 3,313 | 0 (0.0) | 12.3 | -1,160 | -1,160 |
| relay_spd | 333 | 6,508 | 2,456 | 2.7 | 526 | 5,982 | 3,313 | 0 (0.0) | 12.3 | -1,160 | -1,160 |
| relay_struct | 333 | -617 | 2,808 | -0.2 | -44 | -573 | 343 | 0 (0.0) | 28.5 | -1,375 | -1,375 |
| relay_part | 333 | 6,361 | 2,046 | 3.1 | 401 | 5,959 | 2,458 | 0 (0.0) | 12.0 | -1,090 | -1,090 |
| relay_xs | 333 | 2,553 | 2,548 | 1.0 | 1,626 | 927 | 28 | 0 (0.0) | 16.8 | -780 | -780 |
| relay_ts | 333 | 6,848 | 2,001 | 3.4 | 146 | 6,702 | 3,113 | 0 (0.0) | 15.9 | -1,160 | -1,160 |
| relay_cutat | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| relay_stuck | 333 | 5,488 | 2,019 | 2.7 | 351 | 5,137 | 2,243 | 0 (0.0) | 16.5 | -1,235 | -1,235 |
| relay_recov | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| relay_tstep | 333 | 4,353 | 2,600 | 1.7 | -559 | 4,912 | 2,473 | 0 (0.0) | 15.3 | -1,505 | -1,505 |
| relay_imb | 333 | 5,688 | 2,291 | 2.5 | 601 | 5,087 | 2,568 | 0 (0.0) | 14.7 | -1,170 | -1,170 |
| relay_sup2 | 333 | 7,318 | 1,466 | 5.0 | 641 | 6,677 | 3,438 | 0 (0.0) | 15.3 | -1,005 | -1,005 |
| relay_cool | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| relay_kmax | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| relay_dcap | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0.0 | -1,160 | -1,160 | 0.05 (7,793 / -3,117 / 2,876) |
| bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0.0 | -2,020 | -2,020 | 0.05 (14,388 / -3,702 / 6,891) |
| best_single:part5pt | 333 | 12,426 | 916 | 13.6 | 2,746 | 9,679 | 4,230 | 0.0 | -637 | -637 | 0.05 (12,426 / 2,808 / 6,258) |
| stack_b60:part5pt+tx90m+xs2_uw15 | 333 | 13,393 | 776 | 17.3 | 5,089 | 8,304 | 3,448 | 0.0 | -532 | -457 | 0.05 (13,393 / 3,152 / 7,563) |
| stack_bell:sup0.4_3s+part5pt | 333 | 16,868 | 636 | 26.5 | 5,409 | 11,459 | 4,375 | 0.0 | -585 | -585 | 0.05 (16,868 / 2,554 / 8,773) |
| foldApick:part5pt | 333 | 12,426 | 916 | 13.6 | 2,746 | 9,679 | 4,230 | 0.0 | -637 | -637 | 0.05 (12,426 / 2,808 / 6,258) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 4.1 -> part5pt 13.6 -> tx90m 16.3 -> xs2_uw15 17.3

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.6 -> sup0.4_3s 13.2 -> part5pt 26.5


---

## IR_NP03 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 4.2 ($13,974 / DD $3,299) vs bell 4.2 ($15,939 / DD $3,801); best time exit alone by income/DD = tx30m (5.7). Pull rules from the book's own winners' time-to-target: best row pull_mkt_fix30m = 5.6 (income $13,224, DD $2,345) beats the bare 60-min row (4.2) and the bell row (4.2).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $21,172, DD $1,626, income/DD 13.0, largest loss $-1,555, worst day $-1,329; fold-A-only pick = xs1_uw5 (fold B $2,158).
**Best stack:** part5pt+spd25pt_60s+step_f75_g10pt+pull_mkt_fix30m -> income $17,574, max DD $671, income/DD 26.2, fold A $10,912, fold B $6,663, L6M $3,303, stop-outs 0.0 per 100, largest loss $-552, worst day $-637, date-shift luck p 0.05 (real 17,574 vs shifted median 3,489 / max 8,893).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** CHAND, COOL, DCAP, KMAX, SPD, STRUCT, SUP, SWING, TREND, VOL.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. spd25pt_60s: SPD (relay key spd): open P&L < 0 and price 60 s ago is >= 25 pt against relative to now -> market exit
3. step_f75_g10pt: STEP (relay key step): best open profit >= 75% of the target -> resting stop to entry - 10 pt
4. pull_mkt_fix30m: PULL (time-to-target, fixed 30 min of the book's past winners, expanding window, no look-ahead): if the target has not filled by then: exit at market

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 1 (0.2) | 3.2 | -3,005 | -2,779 |
| + part5pt | 434 | 22,899 | 1,555 | 14.7 | 12,089 | 10,810 | 4,400 | 1 (0.2) | 3.2 | -1,555 | -1,329 |
| + spd25pt_60s | 434 | 18,714 | 905 | 20.7 | 11,969 | 6,745 | 3,333 | 0 (0.0) | 6.0 | -785 | -785 |
| + step_f75_g10pt | 434 | 18,912 | 785 | 24.1 | 12,524 | 6,388 | 3,303 | 0 (0.0) | 9.4 | -785 | -785 |
| + pull_mkt_fix30m | 434 | 17,574 | 671 | 26.2 | 10,912 | 6,663 | 3,303 | 0 (0.0) | 11.3 | -552 | -637 |


Vector: irm/IRM_vec_IR_NP03_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NP03 detail tables

## IR_NP03 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| hold to bell (no time exit) | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 1 (0.2) | 3.2 | -3,005 | -2,779 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 434 | 10,314 | 1,872 | 5.5 | 5,127 | 5,188 | 3,330 | 0 (0.0) | 15.4 | -1,755 | -1,680 |
| tx10m | 434 | 10,989 | 2,849 | 3.9 | 6,347 | 4,643 | 2,630 | 0 (0.0) | 11.5 | -1,270 | -1,235 |
| tx15m | 434 | 8,444 | 3,214 | 2.6 | 3,942 | 4,503 | 3,025 | 0 (0.0) | 10.1 | -1,590 | -1,364 |
| tx30m | 434 | 13,214 | 2,325 | 5.7 | 6,287 | 6,928 | 4,165 | 0 (0.0) | 6.7 | -1,710 | -1,710 |
| tx45m | 434 | 14,259 | 3,540 | 4.0 | 5,632 | 8,628 | 4,165 | 1 (0.2) | 5.3 | -3,005 | -2,779 |
| tx60m (bare) | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| tx90m | 434 | 12,364 | 5,171 | 2.4 | 3,417 | 8,948 | 4,165 | 1 (0.2) | 4.4 | -3,005 | -2,779 |
| bell (none) | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 1 (0.2) | 3.2 | -3,005 | -2,779 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 434 | 6,284 | 1,964 | 3.2 | 2,472 | 3,813 | 2,755 | 0 (0.0) | 25.8 | -695 | -1,055 | 130 | -16,564 | -8,874 |
| pull_mkt_p90 | 434 | 10,029 | 2,486 | 4.0 | 5,407 | 4,623 | 3,000 | 0 (0.0) | 14.1 | -1,765 | -1,690 | 75 | -16,953 | -13,008 |
| pull_mkt_p95 | 434 | 10,004 | 2,048 | 4.9 | 5,722 | 4,283 | 3,180 | 0 (0.0) | 13.4 | -1,675 | -1,675 | 67 | -16,954 | -12,984 |
| pull_mkt_fix2m | 434 | 7,149 | 2,298 | 3.1 | 3,752 | 3,398 | 2,845 | 0 (0.0) | 24.7 | -770 | -770 | 119 | -16,526 | -9,701 |
| pull_mkt_fix5m | 434 | 10,284 | 1,890 | 5.4 | 5,072 | 5,213 | 3,400 | 0 (0.0) | 15.2 | -1,765 | -1,690 | 70 | -17,074 | -13,384 |
| pull_mkt_fix10m | 434 | 11,039 | 2,879 | 3.8 | 6,352 | 4,688 | 2,675 | 0 (0.0) | 11.5 | -1,280 | -1,235 | 50 | -17,822 | -14,887 |
| pull_mkt_fix15m | 434 | 8,399 | 3,249 | 2.6 | 3,877 | 4,523 | 3,010 | 0 (0.0) | 9.9 | -1,650 | -1,424 | 41 | -18,628 | -13,053 |
| pull_mkt_fix30m | 434 | 13,224 | 2,345 | 5.6 | 6,317 | 6,908 | 4,165 | 0 (0.0) | 6.7 | -1,710 | -1,710 | 25 | -14,221 | -13,471 |
| pull_scratch_p75 | 434 | 8,389 | 1,757 | 4.8 | 3,642 | 4,748 | 2,825 | 0 (0.0) | 15.2 | -815 | -740 | 82 | -14,227 | -10,047 |
| pull_scratch_p90 | 434 | 9,764 | 2,626 | 3.7 | 5,342 | 4,423 | 2,675 | 0 (0.0) | 10.4 | -1,960 | -1,885 | 56 | -15,776 | -12,226 |
| pull_scratch_p95 | 434 | 8,974 | 2,903 | 3.1 | 3,622 | 5,353 | 3,325 | 0 (0.0) | 8.8 | -1,960 | -1,920 | 42 | -15,913 | -11,098 |
| pull_scratch_fix2m | 434 | 9,109 | 1,670 | 5.5 | 4,487 | 4,623 | 2,760 | 0 (0.0) | 13.8 | -815 | -965 | 72 | -14,338 | -11,358 |
| pull_scratch_fix5m | 434 | 10,699 | 1,900 | 5.6 | 5,707 | 4,993 | 2,715 | 0 (0.0) | 8.1 | -1,785 | -1,710 | 38 | -16,504 | -9,054 |
| pull_scratch_fix10m | 434 | 10,034 | 2,974 | 3.4 | 6,032 | 4,003 | 2,225 | 0 (0.0) | 7.1 | -1,960 | -1,885 | 30 | -18,185 | -15,345 |
| pull_scratch_fix15m | 434 | 9,029 | 2,767 | 3.3 | 3,997 | 5,033 | 3,195 | 0 (0.0) | 6.5 | -1,960 | -1,885 | 25 | -17,116 | -12,671 |
| pull_scratch_fix30m | 434 | 13,614 | 3,390 | 4.0 | 4,787 | 8,828 | 4,165 | 0 (0.0) | 4.8 | -2,090 | -2,090 | 13 | -12,048 | -11,243 |
| pull_uw_p75 | 434 | 6,444 | 1,869 | 3.4 | 2,377 | 4,068 | 2,895 | 0 (0.0) | 27.0 | -695 | -1,055 | 119 | -17,231 | -9,701 |
| pull_uw_p90 | 434 | 9,534 | 2,428 | 3.9 | 4,962 | 4,573 | 2,890 | 0 (0.0) | 15.9 | -1,765 | -1,690 | 70 | -17,824 | -13,384 |
| pull_uw_p95 | 434 | 10,169 | 2,048 | 5.0 | 5,887 | 4,283 | 3,180 | 0 (0.0) | 14.5 | -1,675 | -1,675 | 63 | -17,090 | -13,285 |
| pull_uw_fix2m | 434 | 7,489 | 2,269 | 3.3 | 3,852 | 3,638 | 2,915 | 0 (0.0) | 24.7 | -770 | -770 | 107 | -17,088 | -10,603 |
| pull_uw_fix5m | 434 | 10,229 | 1,890 | 5.4 | 5,132 | 5,098 | 3,370 | 0 (0.0) | 15.7 | -1,765 | -1,690 | 69 | -17,204 | -13,459 |
| pull_uw_fix10m | 434 | 10,674 | 3,244 | 3.3 | 5,987 | 4,688 | 2,675 | 0 (0.0) | 11.5 | -1,280 | -1,235 | 50 | -18,187 | -14,887 |
| pull_uw_fix15m | 434 | 8,399 | 3,249 | 2.6 | 3,802 | 4,598 | 3,010 | 0 (0.0) | 9.9 | -1,650 | -1,424 | 40 | -18,704 | -13,129 |
| pull_uw_fix30m | 434 | 12,704 | 2,345 | 5.4 | 5,797 | 6,908 | 4,165 | 0 (0.0) | 6.9 | -1,710 | -1,710 | 24 | -14,236 | -12,966 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 434 | -456 | 1,253 | -0.4 | -338 | -117 | 350 | 233 (53.7) | 53.7 | -140 | -210 |
| stop5 | 434 | 2,029 | 1,433 | 1.4 | 552 | 1,478 | 1,555 | 169 (38.9) | 38.9 | -140 | -320 |
| stop7.5 | 434 | 3,544 | 1,723 | 2.1 | 1,967 | 1,578 | 1,795 | 126 (29.0) | 29.0 | -180 | -465 |
| stop10 | 434 | 4,194 | 1,944 | 2.2 | 2,877 | 1,318 | 2,255 | 101 (23.3) | 23.3 | -230 | -615 |
| stop12.5 | 434 | 3,809 | 3,069 | 1.2 | 1,867 | 1,943 | 2,480 | 87 (20.0) | 20.0 | -300 | -765 |
| stop15 | 434 | 2,179 | 3,696 | 0.6 | 692 | 1,488 | 2,515 | 80 (18.4) | 18.4 | -315 | -915 |
| stop20 | 434 | 3,794 | 2,846 | 1.3 | 2,887 | 908 | 1,920 | 60 (13.8) | 13.8 | -415 | -1,215 |
| stop30 | 434 | 7,469 | 2,795 | 2.7 | 4,752 | 2,718 | 1,405 | 35 (8.1) | 8.8 | -610 | -1,135 |
| stop45 | 434 | 6,039 | 2,642 | 2.3 | 3,892 | 2,148 | 890 | 22 (5.1) | 7.1 | -905 | -905 |
| stop60 | 434 | 9,404 | 3,054 | 3.1 | 4,477 | 4,928 | 2,870 | 10 (2.3) | 6.2 | -1,220 | -1,205 |
| stop90 | 434 | 10,429 | 3,514 | 3.0 | 5,977 | 4,453 | 2,275 | 5 (1.2) | 5.5 | -1,815 | -1,805 |
| stop120 | 434 | 11,274 | 4,114 | 2.7 | 4,777 | 6,498 | 4,165 | 3 (0.7) | 5.3 | -2,410 | -2,405 |
| stop150 (bare) | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 | 434 | 11,764 | 1,395 | 8.4 | 6,427 | 5,338 | 3,185 | 0 (0.0) | 13.8 | -830 | -755 |
| cancel15s | 362 | 14,598 | 3,093 | 4.7 | 5,728 | 8,870 | 4,434 | 0 (0.0) | 4.7 | -1,590 | -1,590 |
| chand2 | 434 | 8,069 | 2,089 | 3.9 | 6,092 | 1,978 | 955 | 0 (0.0) | 13.1 | -1,670 | -1,595 |
| cool5m | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| cut15m_75pt | 434 | 15,329 | 3,299 | 4.6 | 6,347 | 8,983 | 4,165 | 0 (0.0) | 5.1 | -1,650 | -1,590 |
| dcap1 | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| imb10s_0.3 | 434 | 14,909 | 3,005 | 5.0 | 5,927 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| kmax2 | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| part5pt | 434 | 21,172 | 1,626 | 13.0 | 10,672 | 10,500 | 4,400 | 1 (0.2) | 5.1 | -1,555 | -1,329 |
| pull_mkt_fix30m | 434 | 13,224 | 2,345 | 5.6 | 6,317 | 6,908 | 4,165 | 0 (0.0) | 6.7 | -1,710 | -1,710 |
| recov10pt_b2 | 434 | 13,159 | 2,738 | 4.8 | 6,517 | 6,643 | 3,710 | 0 (0.0) | 8.3 | -1,590 | -1,590 |
| scr10_b0 | 434 | 16,169 | 2,084 | 7.8 | 9,022 | 7,148 | 3,830 | 0 (0.0) | 11.8 | -1,590 | -1,590 |
| spd25pt_60s | 434 | 9,789 | 2,284 | 4.3 | 6,642 | 3,148 | 2,670 | 0 (0.0) | 7.1 | -1,460 | -1,460 |
| step_f75_g10pt | 434 | 15,974 | 3,128 | 5.1 | 7,597 | 8,378 | 3,605 | 0 (0.0) | 8.8 | -1,590 | -1,590 |
| struct2pt | 434 | 4,649 | 2,502 | 1.9 | 1,487 | 3,163 | 2,630 | 0 (0.0) | 28.8 | -755 | -680 |
| stuck30m_best37.5 | 434 | 12,704 | 2,345 | 5.4 | 5,797 | 6,908 | 4,165 | 0 (0.0) | 6.9 | -1,710 | -1,710 |
| sup0.3_3s | 434 | 13,964 | 3,299 | 4.2 | 4,982 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| swing1pt | 434 | 7,774 | 2,119 | 3.7 | 4,812 | 2,963 | 2,415 | 0 (0.0) | 12.9 | -1,090 | -940 |
| tinst25 | 434 | 15,614 | 3,214 | 4.9 | 5,707 | 9,908 | 4,620 | 1 (0.2) | 5.1 | -3,005 | -2,789 |
| trend1 | 402 | 11,569 | 3,450 | 3.4 | 3,940 | 7,630 | 3,564 | 1 (0.2) | 5.5 | -3,005 | -2,779 |
| ts5m | 434 | 18,544 | 2,084 | 8.9 | 10,012 | 8,533 | 4,030 | 0 (0.0) | 8.3 | -1,590 | -1,590 |
| tstep15m_50 | 434 | 12,459 | 2,140 | 5.8 | 6,447 | 6,013 | 4,165 | 0 (0.0) | 6.9 | -1,650 | -1,505 |
| vol2 | 350 | 7,661 | 3,450 | 2.2 | 2,812 | 4,849 | 2,587 | 1 (0.3) | 6.3 | -3,005 | -2,779 |
| xs1_uw5 | 434 | 10,149 | 1,845 | 5.5 | 7,992 | 2,158 | 2,030 | 0 (0.0) | 12.4 | -980 | -980 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 434 | 4,094 | 2,327 | 1.8 | 642 | 3,453 | 2,780 | 0 (0.0) | 30.9 | -705 | -630 |
| relay_L2 | 425 | 4,748 | 2,067 | 2.3 | 1,276 | 3,472 | 2,780 | 0 (0.0) | 30.8 | -705 | -630 |
| relay_L3 | 425 | 4,748 | 2,067 | 2.3 | 1,276 | 3,472 | 2,780 | 0 (0.0) | 30.8 | -705 | -630 |
| relay_T1 | 434 | 10,884 | 2,758 | 3.9 | 7,667 | 3,218 | 1,010 | 0 (0.0) | 27.2 | -1,510 | -1,520 |
| relay_T2 | 434 | 6,249 | 2,173 | 2.9 | 5,192 | 1,058 | 785 | 0 (0.0) | 31.1 | -1,510 | -1,435 |
| relay_LT | 420 | 4,962 | 1,407 | 3.5 | 2,155 | 2,807 | 2,625 | 0 (0.0) | 39.8 | -655 | -660 |
| relay_scr | 434 | 12,649 | 3,299 | 3.8 | 4,367 | 8,283 | 4,165 | 1 (0.2) | 6.0 | -3,005 | -2,779 |
| relay_spd | 434 | 10,339 | 3,299 | 3.1 | 7,062 | 3,278 | 3,060 | 0 (0.0) | 6.0 | -1,790 | -1,790 |
| relay_struct | 434 | 4,094 | 2,327 | 1.8 | 642 | 3,453 | 2,780 | 0 (0.0) | 30.9 | -705 | -630 |
| relay_part | 434 | 15,014 | 3,067 | 4.9 | 5,927 | 9,088 | 4,165 | 1 (0.2) | 5.1 | -2,027 | -1,802 |
| relay_xs | 434 | 9,614 | 2,331 | 4.1 | 4,912 | 4,703 | 4,090 | 0 (0.0) | 8.1 | -1,440 | -1,440 |
| relay_ts | 434 | 14,889 | 3,128 | 4.8 | 6,022 | 8,868 | 4,165 | 1 (0.2) | 5.3 | -3,005 | -2,779 |
| relay_cutat | 434 | 15,329 | 3,299 | 4.6 | 6,347 | 8,983 | 4,165 | 0 (0.0) | 5.1 | -1,650 | -1,590 |
| relay_stuck | 434 | 12,704 | 2,345 | 5.4 | 5,797 | 6,908 | 4,165 | 0 (0.0) | 6.9 | -1,710 | -1,710 |
| relay_recov | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| relay_tstep | 434 | 12,399 | 2,801 | 4.4 | 6,522 | 5,878 | 4,165 | 0 (0.0) | 6.0 | -1,510 | -1,505 |
| relay_imb | 434 | 14,909 | 3,005 | 5.0 | 5,927 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| relay_sup2 | 434 | 13,024 | 3,699 | 3.5 | 4,612 | 8,413 | 4,165 | 1 (0.2) | 5.3 | -3,005 | -2,779 |
| relay_cool | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| relay_kmax | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |
| relay_dcap | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 1 (0.2) | 5.1 | -3,005 | -2,779 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 434 | 13,974 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 0.2 | -3,005 | -2,779 | 0.05 (13,974 / -4,726 / 7,003) |
| bell | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 0.2 | -3,005 | -2,779 | 0.05 (15,939 / -5,617 / 5,479) |
| best_single:part5pt | 434 | 21,172 | 1,626 | 13.0 | 10,672 | 10,500 | 4,400 | 0.2 | -1,555 | -1,329 | 0.05 (21,172 / 6,116 / 12,904) |
| stack_b60:part5pt+xs1_uw5+vol2 | 350 | 12,888 | 536 | 24.0 | 8,507 | 4,381 | 2,077 | 0.0 | -457 | -535 | 0.05 (12,888 / 4,000 / 8,408) |
| stack_bell:part5pt+spd25pt_60s+step_f75_g10pt+pull_mkt_fix30m | 434 | 17,574 | 671 | 26.2 | 10,912 | 6,663 | 3,303 | 0.0 | -552 | -637 | 0.05 (17,574 / 3,489 / 8,893) |
| foldApick:xs1_uw5 | 434 | 10,149 | 1,845 | 5.5 | 7,992 | 2,158 | 2,030 | 0.0 | -980 | -980 | 0.05 (10,149 / -1,567 / 3,056) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 4.2 -> part5pt 13.0 -> xs1_uw5 21.6 -> vol2 24.0

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.2 -> part5pt 14.7 -> spd25pt_60s 20.7 -> step_f75_g10pt 24.1 -> pull_mkt_fix30m 26.2


---

## IR_NP06 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 4.8 ($21,209 / DD $4,443) vs bell 5.1 ($25,382 / DD $4,998); best time exit alone by income/DD = tx_none (5.1). Pull rules from the book's own winners' time-to-target: best row pull_mkt_fix30m = 3.3 (income $15,263, DD $4,613) does not beat the bare 60-min row (4.8) and the bell row (5.1).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $44,587, DD $2,143, income/DD 20.8, largest loss $-1,550, worst day $-1,475; fold-A-only pick = part5pt (fold B $23,058).
**Best stack:** part5pt+pull_scratch_fix15m+kmax2 -> income $39,726, max DD $1,460, income/DD 27.2, fold A $20,811, fold B $18,916, L6M $5,712, stop-outs 0.0 per 100, largest loss $-1,202, worst day $-1,127, date-shift luck p 0.05 (real 39,726 vs shifted median 16,998 / max 24,460).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. pull_scratch_fix15m: PULL (time-to-target, fixed 15 min of the book's past winners, expanding window, no look-ahead): if the target has not filled by then: target to entry and stop to the worst excursion + 1 tick
3. kmax2: KMAX (relay key kmax): no entry after 2 managed losses in the session day

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 4 (0.4) | 6.2 | -3,005 | -2,930 |
| + part5pt | 1104 | 47,587 | 2,431 | 19.6 | 22,737 | 24,849 | 7,454 | 4 (0.4) | 6.2 | -1,565 | -1,490 |
| + pull_scratch_fix15m | 1155 | 38,807 | 1,525 | 25.4 | 19,892 | 18,916 | 5,712 | 0 (0.0) | 8.9 | -1,202 | -1,334 |
| + kmax2 | 1150 | 39,726 | 1,460 | 27.2 | 20,811 | 18,916 | 5,712 | 0 (0.0) | 8.6 | -1,202 | -1,127 |


Vector: irm/IRM_vec_IR_NP06_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NP06 detail tables

## IR_NP06 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| hold to bell (no time exit) | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 4 (0.4) | 6.2 | -3,005 | -2,930 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 1220 | -7,255 | 10,611 | -0.7 | -6,614 | -641 | 2,100 | 0 (0.0) | 20.9 | -1,890 | -2,438 |
| tx10m | 1175 | 7,948 | 5,111 | 1.6 | 627 | 7,321 | 4,445 | 0 (0.0) | 14.8 | -1,800 | -2,513 |
| tx15m | 1163 | 10,826 | 3,840 | 2.8 | 1,360 | 9,466 | 3,545 | 0 (0.0) | 11.9 | -2,235 | -2,474 |
| tx30m | 1141 | 15,293 | 4,643 | 3.3 | 2,073 | 13,219 | 6,049 | 0 (0.0) | 9.6 | -2,540 | -2,499 |
| tx45m | 1132 | 15,661 | 4,265 | 3.7 | 2,792 | 12,869 | 5,184 | 1 (0.1) | 8.4 | -3,005 | -2,930 |
| tx60m (bare) | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| tx90m | 1114 | 21,263 | 4,788 | 4.4 | 6,080 | 15,183 | 5,194 | 3 (0.3) | 6.8 | -3,005 | -2,930 |
| bell (none) | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 4 (0.4) | 6.2 | -3,005 | -2,930 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 1264 | -6,458 | 8,007 | -0.8 | -5,289 | -1,169 | 971 | 0 (0.0) | 27.8 | -1,515 | -1,383 | 377 | -69,525 | -36,259 |
| pull_mkt_p90 | 1184 | 6,544 | 5,321 | 1.2 | -372 | 6,917 | 4,405 | 0 (0.0) | 17.2 | -1,925 | -2,418 | 190 | -59,040 | -41,658 |
| pull_mkt_p95 | 1169 | 10,727 | 3,858 | 2.8 | 302 | 10,426 | 3,225 | 0 (0.0) | 14.4 | -1,895 | -2,084 | 147 | -54,581 | -41,983 |
| pull_mkt_fix2m | 1281 | -4,245 | 6,581 | -0.6 | -3,937 | -308 | 951 | 0 (0.0) | 29.0 | -1,675 | -1,048 | 418 | -66,893 | -34,985 |
| pull_mkt_fix5m | 1220 | -7,485 | 10,841 | -0.7 | -6,684 | -801 | 2,085 | 0 (0.0) | 21.0 | -1,890 | -2,453 | 249 | -74,455 | -40,604 |
| pull_mkt_fix10m | 1175 | 7,798 | 5,206 | 1.5 | 592 | 7,206 | 4,440 | 0 (0.0) | 14.7 | -1,800 | -2,553 | 153 | -59,891 | -43,687 |
| pull_mkt_fix15m | 1163 | 10,761 | 3,800 | 2.8 | 1,220 | 9,541 | 3,560 | 0 (0.0) | 11.9 | -2,285 | -2,474 | 108 | -57,098 | -44,308 |
| pull_mkt_fix30m | 1141 | 15,263 | 4,613 | 3.3 | 2,068 | 13,194 | 6,044 | 0 (0.0) | 9.6 | -2,515 | -2,499 | 74 | -49,248 | -42,268 |
| pull_scratch_p75 | 1239 | -2,377 | 5,731 | -0.4 | -3,692 | 1,315 | 2,600 | 0 (0.0) | 18.3 | -1,350 | -1,433 | 244 | -62,941 | -37,416 |
| pull_scratch_p90 | 1174 | 6,133 | 3,625 | 1.7 | -853 | 6,986 | 3,075 | 0 (0.0) | 12.1 | -2,020 | -2,484 | 124 | -57,105 | -42,037 |
| pull_scratch_p95 | 1162 | 11,936 | 3,828 | 3.1 | 761 | 11,175 | 4,715 | 0 (0.0) | 10.4 | -2,310 | -2,235 | 98 | -51,604 | -43,226 |
| pull_scratch_fix2m | 1255 | -1,179 | 4,494 | -0.3 | -2,360 | 1,180 | 1,985 | 0 (0.0) | 17.8 | -1,280 | -1,114 | 263 | -61,963 | -38,999 |
| pull_scratch_fix5m | 1195 | -2,964 | 7,616 | -0.4 | -5,116 | 2,152 | 2,780 | 0 (0.0) | 13.6 | -2,020 | -2,519 | 150 | -66,636 | -43,138 |
| pull_scratch_fix10m | 1167 | 6,617 | 3,625 | 1.8 | 86 | 6,531 | 3,030 | 0 (0.0) | 10.3 | -2,020 | -2,484 | 94 | -58,590 | -43,291 |
| pull_scratch_fix15m | 1155 | 13,735 | 4,161 | 3.3 | 4,724 | 9,011 | 3,580 | 0 (0.0) | 8.7 | -2,310 | -2,304 | 68 | -51,779 | -43,910 |
| pull_scratch_fix30m | 1136 | 15,897 | 5,253 | 3.0 | 3,043 | 12,854 | 5,474 | 0 (0.0) | 7.7 | -2,725 | -2,650 | 44 | -44,958 | -39,323 |
| pull_uw_p75 | 1259 | -6,644 | 8,428 | -0.8 | -5,929 | -715 | 1,255 | 0 (0.0) | 28.4 | -1,515 | -1,383 | 349 | -71,439 | -37,838 |
| pull_uw_p90 | 1183 | 6,719 | 5,316 | 1.3 | -212 | 6,931 | 4,405 | 0 (0.0) | 17.3 | -1,925 | -2,418 | 181 | -59,466 | -42,184 |
| pull_uw_p95 | 1169 | 10,552 | 3,793 | 2.8 | 127 | 10,426 | 3,225 | 0 (0.0) | 14.6 | -1,895 | -2,084 | 142 | -55,132 | -42,359 |
| pull_uw_fix2m | 1276 | -4,666 | 7,527 | -0.6 | -4,587 | -79 | 1,330 | 0 (0.0) | 29.8 | -1,675 | -1,035 | 373 | -70,320 | -37,540 |
| pull_uw_fix5m | 1220 | -6,815 | 10,171 | -0.7 | -6,064 | -751 | 2,085 | 0 (0.0) | 20.8 | -1,890 | -2,453 | 235 | -74,837 | -41,431 |
| pull_uw_fix10m | 1174 | 8,068 | 5,206 | 1.5 | 742 | 7,326 | 4,470 | 0 (0.0) | 14.7 | -1,800 | -2,553 | 146 | -60,072 | -44,063 |
| pull_uw_fix15m | 1163 | 10,441 | 3,800 | 2.7 | 900 | 9,541 | 3,560 | 0 (0.0) | 12.0 | -2,285 | -2,474 | 107 | -57,493 | -44,383 |
| pull_uw_fix30m | 1141 | 15,263 | 4,613 | 3.3 | 2,068 | 13,194 | 6,044 | 0 (0.0) | 9.6 | -2,515 | -2,499 | 74 | -49,248 | -42,268 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 1405 | -13,410 | 13,871 | -1.0 | -7,599 | -5,811 | -2,323 | 834 (59.4) | 59.4 | -255 | -584 |
| stop5 | 1373 | -8,955 | 9,712 | -0.9 | -5,083 | -3,873 | -1,608 | 614 (44.7) | 44.8 | -255 | -797 |
| stop7.5 | 1307 | -3,511 | 4,756 | -0.7 | -1,640 | -1,871 | -593 | 435 (33.3) | 33.7 | -255 | -1,142 |
| stop10 | 1267 | -2,277 | 4,078 | -0.6 | -1,610 | -667 | 96 | 341 (26.9) | 27.5 | -255 | -897 |
| stop12.5 | 1243 | -3,316 | 5,977 | -0.6 | -3,087 | -229 | 261 | 286 (23.0) | 23.7 | -280 | -949 |
| stop15 | 1212 | -1,826 | 6,122 | -0.3 | -3,010 | 1,184 | 1,276 | 238 (19.6) | 20.5 | -330 | -1,144 |
| stop20 | 1183 | -2,401 | 5,367 | -0.4 | -2,058 | -343 | 625 | 181 (15.3) | 16.7 | -425 | -1,544 |
| stop30 | 1162 | -3,969 | 9,385 | -0.4 | -6,305 | 2,336 | 2,690 | 122 (10.5) | 12.8 | -650 | -1,739 |
| stop45 | 1137 | 1,497 | 6,448 | 0.2 | -1,528 | 3,025 | 3,675 | 67 (5.9) | 10.0 | -920 | -1,654 |
| stop60 | 1134 | 1,476 | 6,400 | 0.2 | -778 | 2,255 | 2,170 | 44 (3.9) | 9.1 | -1,220 | -2,034 |
| stop90 | 1126 | 7,765 | 6,614 | 1.2 | 582 | 7,184 | 3,304 | 19 (1.7) | 8.1 | -1,815 | -3,234 |
| stop120 | 1121 | 19,404 | 4,657 | 4.2 | 3,541 | 15,863 | 5,924 | 2 (0.2) | 7.6 | -2,405 | -2,330 |
| stop150 (bare) | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar2 X | 1250 | 280 | 3,880 | 0.1 | -1,485 | 1,765 | 1,670 | 0 (0.0) | 24.3 | -1,295 | -1,069 |
| cancel30s | 1067 | 22,986 | 4,569 | 5.0 | 3,421 | 19,565 | 5,624 | 1 (0.1) | 7.4 | -3,005 | -2,930 |
| chand2 X | 1190 | 9,060 | 4,236 | 2.1 | -481 | 9,541 | 5,345 | 0 (0.0) | 16.8 | -1,065 | -1,099 |
| cool5m | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| cut30m_30pt | 1126 | 17,920 | 4,089 | 4.4 | 3,797 | 14,124 | 6,439 | 0 (0.0) | 8.0 | -2,515 | -2,499 |
| dcap1 | 1119 | 21,134 | 4,443 | 4.8 | 5,271 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -3,005 |
| imb10s_0.3 | 1120 | 22,149 | 4,146 | 5.3 | 5,786 | 16,363 | 5,924 | 1 (0.1) | 8.1 | -3,005 | -2,930 |
| kmax2 | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| part5pt | 1120 | 44,587 | 2,143 | 20.8 | 21,529 | 23,058 | 7,097 | 1 (0.1) | 7.5 | -1,550 | -1,475 |
| pull_mkt_fix30m | 1141 | 15,263 | 4,613 | 3.3 | 2,068 | 13,194 | 6,044 | 0 (0.0) | 9.6 | -2,515 | -2,499 |
| recov30pt_b7.5 | 1121 | 19,759 | 3,764 | 5.2 | 3,996 | 15,763 | 5,924 | 1 (0.1) | 7.8 | -3,005 | -2,930 |
| scr60_b0 | 1124 | 20,500 | 4,443 | 4.6 | 5,141 | 15,358 | 5,669 | 1 (0.1) | 8.1 | -3,005 | -2,930 |
| spd37.5pt_30s | 1123 | 15,860 | 4,443 | 3.6 | 4,016 | 11,843 | 5,924 | 0 (0.0) | 8.0 | -2,270 | -2,195 |
| step_f25_g0pt | 1321 | 11,526 | 1,228 | 9.4 | 2,263 | 9,264 | 2,246 | 0 (0.0) | 69.0 | -1,180 | -1,105 |
| struct4pt X | 1198 | -5,853 | 12,178 | -0.5 | -8,221 | 2,368 | 2,915 | 0 (0.0) | 19.0 | -1,600 | -1,525 |
| stuck30m_best2 | 1127 | 18,635 | 4,490 | 4.2 | 4,342 | 14,293 | 5,529 | 1 (0.1) | 8.2 | -3,005 | -2,930 |
| sup0.3_3s | 1121 | 19,614 | 4,480 | 4.4 | 3,751 | 15,863 | 5,924 | 1 (0.1) | 7.6 | -3,005 | -2,930 |
| swing2pt X | 1179 | 2,169 | 5,105 | 0.4 | -933 | 3,102 | 2,245 | 0 (0.0) | 14.9 | -1,685 | -1,719 |
| tinst50 | 1114 | 24,303 | 4,498 | 5.4 | 7,186 | 17,117 | 6,174 | 1 (0.1) | 7.7 | -3,005 | -2,960 |
| trend1 | 1059 | 19,524 | 4,767 | 4.1 | 6,067 | 13,458 | 5,248 | 1 (0.1) | 7.7 | -3,005 | -2,930 |
| ts30m | 1129 | 22,151 | 4,443 | 5.0 | 6,412 | 15,738 | 5,834 | 1 (0.1) | 8.1 | -3,005 | -2,930 |
| tstep10m_25 | 1135 | 15,887 | 4,263 | 3.7 | 3,198 | 12,689 | 3,869 | 0 (0.0) | 8.8 | -2,255 | -2,180 |
| vol2 | 905 | 13,485 | 4,516 | 3.0 | 6,154 | 7,331 | 2,467 | 0 (0.0) | 8.6 | -2,270 | -2,195 |
| xs1_uw5 | 1197 | 8,167 | 2,859 | 2.9 | 4,013 | 4,153 | 2,550 | 0 (0.0) | 17.8 | -1,670 | -1,595 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 1230 | -8,063 | 13,811 | -0.6 | -10,282 | 2,219 | 2,315 | 0 (0.0) | 22.8 | -1,272 | -2,077 |
| relay_L2 | 1120 | -3,746 | 8,848 | -0.4 | -5,839 | 2,094 | 2,334 | 0 (0.0) | 22.3 | -1,145 | -1,165 |
| relay_L3 | 1121 | -4,631 | 9,358 | -0.5 | -5,769 | 1,138 | 2,334 | 0 (0.0) | 22.4 | -1,145 | -1,324 |
| relay_T1 | 1188 | 7,190 | 5,133 | 1.4 | 257 | 6,933 | 3,890 | 0 (0.0) | 32.0 | -1,730 | -2,124 |
| relay_T2 | 1222 | -539 | 5,977 | -0.1 | -1,659 | 1,120 | 1,371 | 0 (0.0) | 35.2 | -1,595 | -1,654 |
| relay_LT | 996 | -2,188 | 8,072 | -0.3 | -4,488 | 2,299 | 2,099 | 0 (0.0) | 39.0 | -1,067 | -1,130 |
| relay_scr | 1134 | 17,081 | 4,443 | 3.8 | 4,752 | 12,330 | 5,060 | 1 (0.1) | 9.1 | -3,005 | -2,930 |
| relay_spd | 1126 | 10,870 | 4,789 | 2.3 | 2,886 | 7,984 | 5,924 | 0 (0.0) | 8.4 | -2,270 | -2,195 |
| relay_struct | 1230 | -8,783 | 14,531 | -0.6 | -10,777 | 1,994 | 2,315 | 0 (0.0) | 22.8 | -1,475 | -2,187 |
| relay_part | 1120 | 24,022 | 3,836 | 6.3 | 6,179 | 17,843 | 6,107 | 1 (0.1) | 7.5 | -1,997 | -1,922 |
| relay_xs | 1149 | 11,809 | 5,821 | 2.0 | 4,134 | 7,675 | 5,590 | 0 (0.0) | 11.2 | -1,825 | -1,750 |
| relay_ts | 1129 | 22,151 | 4,443 | 5.0 | 6,412 | 15,738 | 5,834 | 1 (0.1) | 8.1 | -3,005 | -2,930 |
| relay_cutat | 1122 | 18,075 | 5,479 | 3.3 | 3,926 | 14,148 | 5,924 | 0 (0.0) | 7.7 | -2,285 | -3,524 |
| relay_stuck | 1141 | 15,263 | 4,613 | 3.3 | 2,068 | 13,194 | 6,044 | 0 (0.0) | 9.6 | -2,515 | -2,499 |
| relay_recov | 1120 | 20,094 | 4,443 | 4.5 | 4,231 | 15,863 | 5,924 | 1 (0.1) | 7.6 | -3,005 | -2,930 |
| relay_tstep | 1135 | 15,887 | 4,263 | 3.7 | 3,198 | 12,689 | 3,869 | 0 (0.0) | 8.8 | -2,255 | -2,180 |
| relay_imb | 1120 | 22,149 | 4,146 | 5.3 | 5,786 | 16,363 | 5,924 | 1 (0.1) | 8.1 | -3,005 | -2,930 |
| relay_sup2 | 1122 | 19,490 | 4,520 | 4.3 | 4,116 | 15,373 | 5,835 | 1 (0.1) | 7.9 | -3,005 | -2,930 |
| relay_cool | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| relay_kmax | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -2,930 |
| relay_dcap | 1119 | 21,134 | 4,443 | 4.8 | 5,271 | 15,863 | 5,924 | 1 (0.1) | 7.5 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 1120 | 21,209 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 0.1 | -3,005 | -2,930 | 0.05 (21,209 / -3,551 / 8,390) |
| bell | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 0.4 | -3,005 | -2,930 | 0.05 (25,382 / -6,318 / 10,922) |
| best_single:part5pt | 1120 | 44,587 | 2,143 | 20.8 | 21,529 | 23,058 | 7,097 | 0.1 | -1,550 | -1,475 | 0.05 (44,587 / 18,682 / 30,844) |
| stack_b60:part5pt+pull_scratch_fix15m+kmax2 | 1150 | 39,726 | 1,460 | 27.2 | 20,811 | 18,916 | 5,712 | 0.0 | -1,202 | -1,127 | 0.05 (39,726 / 16,899 / 23,685) |
| stack_bell:part5pt+pull_scratch_fix15m+kmax2 | 1150 | 39,726 | 1,460 | 27.2 | 20,811 | 18,916 | 5,712 | 0.0 | -1,202 | -1,127 | 0.05 (39,726 / 16,998 / 24,460) |
| foldApick:part5pt | 1120 | 44,587 | 2,143 | 20.8 | 21,529 | 23,058 | 7,097 | 0.1 | -1,550 | -1,475 | 0.05 (44,587 / 18,682 / 30,844) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 4.8 -> part5pt 20.8 -> pull_scratch_fix15m 25.4 -> kmax2 27.2

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 5.1 -> part5pt 19.6 -> pull_scratch_fix15m 25.4 -> kmax2 27.2


---

## IR_NY07 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 5.5 ($20,079 / DD $3,628) vs bell 4.0 ($19,979 / DD $4,934); best time exit alone by income/DD = tx30m (5.6). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix30m = 5.7 (income $17,009, DD $3,005) beats the bare 60-min row (5.5) and the bell row (4.0).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $28,251, DD $1,642, income/DD 17.2, largest loss $-1,642, worst day $-1,642; fold-A-only pick = part5pt (fold B $19,497).
**Best stack:** part5pt+cut5m_10pt+recov30pt_b7.5 -> income $21,587, max DD $977, income/DD 22.1, fold A $6,690, fold B $14,897, L6M $7,511, stop-outs 0.0 per 100, largest loss $-895, worst day $-820, date-shift luck p 0.05 (real 21,587 vs shifted median 6,663 / max 15,630).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, SPD, STRUCT, SWING, TSTEP, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. cut5m_10pt: CUTAT (relay key cutat): one check at the first second after 5 min in the trade: open P&L <= -10 pt -> market exit
3. recov30pt_b7.5: RECOV (relay key recov): after an adverse excursion >= 30 pt that recovers to within 7.5 pt of entry, stop to 1 tick beyond that excursion's extreme

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 3 (0.5) | 4.5 | -3,005 | -3,005 |
| + part5pt | 555 | 28,366 | 1,865 | 15.2 | 8,869 | 19,497 | 9,406 | 3 (0.5) | 4.5 | -1,642 | -1,642 |
| + cut5m_10pt | 559 | 21,369 | 1,127 | 19.0 | 6,690 | 14,679 | 6,726 | 0 (0.0) | 9.1 | -1,127 | -1,052 |
| + recov30pt_b7.5 | 560 | 21,587 | 977 | 22.1 | 6,690 | 14,897 | 7,511 | 0 (0.0) | 9.3 | -895 | -820 |


Vector: irm/IRM_vec_IR_NY07_bell.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY07 detail tables

## IR_NY07 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| hold to bell (no time exit) | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 3 (0.5) | 4.5 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 560 | 9,120 | 3,263 | 2.8 | -510 | 9,629 | 4,004 | 0 (0.0) | 11.1 | -2,035 | -1,960 |
| tx10m | 559 | 8,169 | 3,589 | 2.3 | 2,125 | 6,044 | 3,149 | 0 (0.0) | 8.9 | -2,130 | -2,055 |
| tx15m | 558 | 6,809 | 5,940 | 1.1 | -2,405 | 9,214 | 5,034 | 0 (0.0) | 8.1 | -2,635 | -2,635 |
| tx30m | 558 | 16,729 | 3,005 | 5.6 | 4,565 | 12,164 | 6,684 | 1 (0.2) | 5.9 | -3,005 | -3,005 |
| tx45m | 557 | 19,074 | 3,603 | 5.3 | 1,920 | 17,154 | 8,044 | 1 (0.2) | 5.0 | -3,005 | -3,005 |
| tx60m (bare) | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| tx90m | 555 | 20,624 | 4,289 | 4.8 | 3,079 | 17,544 | 8,044 | 2 (0.4) | 4.5 | -3,005 | -3,005 |
| bell (none) | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 3 (0.5) | 4.5 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 565 | -5,340 | 5,544 | -1.0 | -3,755 | -1,585 | -3,906 | 0 (0.0) | 22.7 | -1,940 | -1,940 | 142 | -36,627 | -10,683 |
| pull_mkt_p90 | 560 | 8,620 | 2,939 | 2.9 | -225 | 8,845 | 3,999 | 0 (0.0) | 13.0 | -1,805 | -1,660 | 79 | -25,722 | -13,962 |
| pull_mkt_p95 | 559 | 3,494 | 4,294 | 0.8 | -1,070 | 4,564 | 2,119 | 0 (0.0) | 10.9 | -2,610 | -2,610 | 66 | -31,494 | -14,684 |
| pull_mkt_fix2m | 564 | 280 | 5,157 | 0.1 | -4,255 | 4,535 | 929 | 0 (0.0) | 17.6 | -1,650 | -1,575 | 99 | -33,724 | -13,474 |
| pull_mkt_fix5m | 560 | 8,980 | 3,343 | 2.7 | -610 | 9,589 | 3,879 | 0 (0.0) | 11.1 | -2,090 | -2,015 | 55 | -26,636 | -15,311 |
| pull_mkt_fix10m | 559 | 8,299 | 3,584 | 2.3 | 2,200 | 6,099 | 3,234 | 0 (0.0) | 8.9 | -2,145 | -2,070 | 40 | -28,369 | -16,364 |
| pull_mkt_fix15m | 558 | 6,619 | 6,010 | 1.1 | -2,495 | 9,114 | 4,939 | 0 (0.0) | 8.1 | -2,670 | -2,670 | 34 | -30,170 | -16,560 |
| pull_mkt_fix30m | 558 | 16,694 | 3,005 | 5.6 | 4,525 | 12,169 | 6,684 | 1 (0.2) | 5.9 | -3,005 | -3,005 | 17 | -15,602 | -12,067 |
| pull_scratch_p75 | 564 | 365 | 5,168 | 0.1 | -1,720 | 2,085 | -2,431 | 0 (0.0) | 13.1 | -2,180 | -2,180 | 84 | -30,357 | -13,527 |
| pull_scratch_p90 | 559 | 4,404 | 4,530 | 1.0 | 1,400 | 3,004 | 539 | 0 (0.0) | 9.3 | -2,360 | -2,360 | 56 | -29,751 | -12,981 |
| pull_scratch_p95 | 559 | 8,509 | 4,305 | 2.0 | -2,195 | 10,704 | 5,324 | 0 (0.0) | 8.6 | -2,840 | -2,840 | 48 | -25,137 | -14,542 |
| pull_scratch_fix2m | 562 | 3,095 | 3,433 | 0.9 | -1,875 | 4,970 | 1,909 | 0 (0.0) | 10.5 | -2,180 | -2,180 | 58 | -30,351 | -12,716 |
| pull_scratch_fix5m | 559 | 4,264 | 4,685 | 0.9 | 435 | 3,829 | 1,284 | 0 (0.0) | 7.9 | -2,360 | -2,360 | 37 | -31,269 | -15,754 |
| pull_scratch_fix10m | 559 | 11,804 | 2,859 | 4.1 | 2,515 | 9,289 | 5,324 | 0 (0.0) | 6.1 | -2,840 | -2,840 | 20 | -23,507 | -14,412 |
| pull_scratch_fix15m | 558 | 8,364 | 6,115 | 1.4 | -2,175 | 10,539 | 3,584 | 0 (0.0) | 6.1 | -2,925 | -2,925 | 17 | -24,997 | -14,012 |
| pull_scratch_fix30m | 558 | 17,009 | 3,005 | 5.7 | 2,310 | 14,699 | 7,964 | 1 (0.2) | 5.2 | -3,005 | -3,005 | 7 | -10,274 | -7,374 |
| pull_uw_p75 | 565 | -5,205 | 5,580 | -0.9 | -3,675 | -1,530 | -3,876 | 0 (0.0) | 23.5 | -1,940 | -1,940 | 133 | -37,169 | -11,284 |
| pull_uw_p90 | 560 | 8,660 | 2,939 | 2.9 | -185 | 8,845 | 3,999 | 0 (0.0) | 13.9 | -1,805 | -1,660 | 74 | -26,058 | -14,338 |
| pull_uw_p95 | 559 | 3,534 | 4,294 | 0.8 | -1,030 | 4,564 | 2,119 | 0 (0.0) | 11.8 | -2,610 | -2,610 | 61 | -31,830 | -15,060 |
| pull_uw_fix2m | 564 | -70 | 5,557 | -0.0 | -4,655 | 4,585 | 929 | 0 (0.0) | 17.7 | -1,650 | -1,575 | 94 | -34,450 | -13,775 |
| pull_uw_fix5m | 560 | 8,585 | 3,803 | 2.3 | -1,070 | 9,654 | 3,879 | 0 (0.0) | 11.2 | -2,090 | -2,015 | 53 | -27,182 | -15,462 |
| pull_uw_fix10m | 559 | 8,299 | 3,584 | 2.3 | 2,200 | 6,099 | 3,234 | 0 (0.0) | 8.9 | -2,145 | -2,070 | 40 | -28,369 | -16,364 |
| pull_uw_fix15m | 558 | 6,619 | 6,010 | 1.1 | -2,495 | 9,114 | 4,939 | 0 (0.0) | 8.1 | -2,670 | -2,670 | 34 | -30,170 | -16,560 |
| pull_uw_fix30m | 558 | 16,694 | 3,005 | 5.6 | 4,525 | 12,169 | 6,684 | 1 (0.2) | 5.9 | -3,005 | -3,005 | 17 | -15,602 | -12,067 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 566 | -3,349 | 3,382 | -1.0 | -2,155 | -1,195 | -601 | 322 (56.9) | 56.9 | -95 | -294 |
| stop5 | 566 | -3,234 | 3,906 | -0.8 | -2,650 | -585 | -281 | 251 (44.3) | 44.5 | -135 | -320 |
| stop7.5 | 566 | -3,849 | 4,794 | -0.8 | -3,670 | -180 | -131 | 198 (35.0) | 35.7 | -180 | -465 |
| stop10 | 566 | -4,654 | 5,466 | -0.9 | -4,270 | -385 | -306 | 166 (29.3) | 30.0 | -225 | -615 |
| stop12.5 | 566 | -3,354 | 5,679 | -0.6 | -4,535 | 1,180 | 629 | 136 (24.0) | 25.1 | -270 | -765 |
| stop15 | 566 | -1,704 | 5,659 | -0.3 | -4,615 | 2,910 | 1,704 | 113 (20.0) | 21.2 | -330 | -915 |
| stop20 | 566 | -2,004 | 5,689 | -0.4 | -4,605 | 2,600 | 679 | 89 (15.7) | 17.5 | -420 | -1,215 |
| stop30 | 566 | 1,246 | 4,321 | 0.3 | -1,765 | 3,010 | 1,704 | 58 (10.2) | 12.0 | -635 | -1,815 |
| stop45 | 565 | 1,225 | 5,085 | 0.2 | -1,875 | 3,100 | 464 | 38 (6.7) | 9.2 | -915 | -1,810 |
| stop60 | 562 | 4,770 | 3,902 | 1.2 | 1,860 | 2,910 | 944 | 25 (4.4) | 7.5 | -1,210 | -1,210 |
| stop90 | 559 | 6,909 | 4,688 | 1.5 | 1,265 | 5,645 | 3,674 | 14 (2.5) | 6.3 | -1,815 | -1,805 |
| stop120 | 556 | 10,604 | 5,565 | 1.9 | -90 | 10,694 | 6,164 | 7 (1.3) | 5.6 | -2,410 | -2,410 |
| stop150 (bare) | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 562 | 3,935 | 3,821 | 1.0 | -1,925 | 5,860 | 1,519 | 0 (0.0) | 11.2 | -2,195 | -2,195 |
| cancel30s | 534 | 18,545 | 3,929 | 4.7 | 1,557 | 16,988 | 7,818 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| chand3 X | 562 | 9,900 | 4,545 | 2.2 | -2,285 | 12,185 | 5,669 | 1 (0.2) | 6.8 | -3,005 | -3,005 |
| cool5m | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| cut30m_30pt | 556 | 16,149 | 3,005 | 5.4 | 3,485 | 12,664 | 6,684 | 1 (0.2) | 5.4 | -3,005 | -3,005 |
| dcap1 | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| imb5s_0.4 | 557 | 21,079 | 3,005 | 7.0 | 3,835 | 17,244 | 8,044 | 1 (0.2) | 5.4 | -3,005 | -3,005 |
| kmax2 | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| part5pt | 556 | 28,251 | 1,642 | 17.2 | 8,755 | 19,497 | 9,406 | 1 (0.2) | 4.9 | -1,642 | -1,642 |
| pull_scratch_fix30m | 558 | 17,009 | 3,005 | 5.7 | 2,310 | 14,699 | 7,964 | 1 (0.2) | 5.2 | -3,005 | -3,005 |
| recov30pt_b7.5 | 557 | 16,664 | 2,969 | 5.6 | 3,495 | 13,170 | 6,119 | 0 (0.0) | 5.9 | -2,420 | -2,420 |
| scr20_b0 | 558 | 21,409 | 3,005 | 7.1 | 5,665 | 15,744 | 7,124 | 1 (0.2) | 7.9 | -3,005 | -3,005 |
| spd37.5pt_30s | 558 | 9,829 | 3,628 | 2.7 | 3,220 | 6,610 | 3,304 | 0 (0.0) | 6.8 | -2,255 | -2,255 |
| step_f75_g75pt | 557 | 16,994 | 3,123 | 5.4 | 2,610 | 14,384 | 6,464 | 1 (0.2) | 5.2 | -3,005 | -3,005 |
| struct0pt | 561 | 13,735 | 3,491 | 3.9 | 180 | 13,555 | 6,804 | 0 (0.0) | 7.0 | -1,655 | -1,505 |
| stuck30m_best2 | 557 | 19,204 | 3,005 | 6.4 | 4,130 | 15,074 | 8,044 | 1 (0.2) | 5.0 | -3,005 | -3,005 |
| sup0.4_3s | 557 | 19,609 | 3,005 | 6.5 | 3,245 | 16,364 | 6,864 | 1 (0.2) | 5.7 | -3,005 | -3,005 |
| swing1pt X | 560 | 750 | 5,120 | 0.1 | -1,615 | 2,365 | 169 | 0 (0.0) | 10.0 | -2,330 | -2,255 |
| tinst50 | 556 | 23,074 | 3,473 | 6.6 | 3,300 | 19,774 | 9,234 | 1 (0.2) | 5.2 | -3,005 | -3,005 |
| trend1 | 530 | 18,125 | 3,704 | 4.9 | 1,708 | 16,417 | 7,893 | 1 (0.2) | 5.1 | -3,005 | -3,005 |
| ts5m | 558 | 20,744 | 3,005 | 6.9 | 3,890 | 16,854 | 7,729 | 1 (0.2) | 7.5 | -3,005 | -3,005 |
| tstep15m_50 | 558 | 10,074 | 3,949 | 2.6 | 1,060 | 9,014 | 3,799 | 0 (0.0) | 6.5 | -2,670 | -2,670 |
| vol2 | 461 | 18,344 | 2,979 | 6.2 | 3,657 | 14,687 | 7,441 | 0 (0.0) | 5.4 | -2,420 | -2,420 |
| xs2_uw5 | 561 | 11,660 | 3,383 | 3.4 | 2,120 | 9,540 | 3,524 | 0 (0.0) | 7.5 | -2,420 | -2,420 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 561 | 15,007 | 3,314 | 4.5 | 1,012 | 13,995 | 7,241 | 0 (0.0) | 7.0 | -1,360 | -1,252 |
| relay_L2 | 564 | 6,100 | 4,396 | 1.4 | -1,632 | 7,733 | 2,609 | 0 (0.0) | 10.5 | -1,252 | -1,467 |
| relay_L3 | 564 | 1,840 | 4,587 | 0.4 | -2,035 | 3,875 | 1,491 | 0 (0.0) | 11.5 | -1,315 | -1,490 |
| relay_T1 | 560 | 1,795 | 3,847 | 0.5 | -665 | 2,459 | 1,604 | 0 (0.0) | 35.2 | -2,360 | -2,360 |
| relay_T2 | 561 | -4,095 | 6,479 | -0.6 | -1,600 | -2,495 | -3,376 | 0 (0.0) | 36.5 | -2,330 | -2,255 |
| relay_LT | 549 | 2,895 | 3,069 | 0.9 | -355 | 3,250 | 1,710 | 0 (0.0) | 35.3 | -1,360 | -1,270 |
| relay_scr | 557 | 18,084 | 3,628 | 5.0 | 2,375 | 15,709 | 8,349 | 0 (0.0) | 7.5 | -2,420 | -2,420 |
| relay_spd | 560 | 7,195 | 4,398 | 1.6 | 2,685 | 4,510 | 1,219 | 0 (0.0) | 7.7 | -2,255 | -2,255 |
| relay_struct | 561 | 13,555 | 3,561 | 3.8 | 75 | 13,480 | 6,804 | 0 (0.0) | 7.0 | -1,655 | -1,505 |
| relay_part | 556 | 22,459 | 2,624 | 8.6 | 3,917 | 18,542 | 9,041 | 1 (0.2) | 4.9 | -2,007 | -2,007 |
| relay_xs | 564 | 6,405 | 6,289 | 1.0 | -2,050 | 8,455 | 2,539 | 0 (0.0) | 9.4 | -2,420 | -2,420 |
| relay_ts | 556 | 19,604 | 3,628 | 5.4 | 2,395 | 17,209 | 7,959 | 1 (0.2) | 5.4 | -3,005 | -3,005 |
| relay_cutat | 556 | 13,334 | 4,815 | 2.8 | 660 | 12,674 | 5,384 | 0 (0.0) | 5.6 | -2,670 | -2,670 |
| relay_stuck | 558 | 16,694 | 3,005 | 5.6 | 4,525 | 12,169 | 6,684 | 1 (0.2) | 5.9 | -3,005 | -3,005 |
| relay_recov | 556 | 17,819 | 3,628 | 4.9 | 2,535 | 15,284 | 6,789 | 0 (0.0) | 5.2 | -2,420 | -2,420 |
| relay_tstep | 558 | 10,629 | 4,635 | 2.3 | 330 | 10,299 | 4,874 | 0 (0.0) | 5.9 | -2,260 | -2,255 |
| relay_imb | 556 | 19,454 | 3,628 | 5.4 | 1,910 | 17,544 | 8,044 | 1 (0.2) | 5.2 | -3,005 | -3,005 |
| relay_sup2 | 557 | 19,609 | 3,005 | 6.5 | 3,245 | 16,364 | 6,864 | 1 (0.2) | 5.7 | -3,005 | -3,005 |
| relay_cool | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| relay_kmax | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |
| relay_dcap | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 1 (0.2) | 4.9 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 556 | 20,079 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 0.2 | -3,005 | -3,005 | 0.05 (20,079 / -7,411 / 13,595) |
| bell | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 0.5 | -3,005 | -3,005 | 0.05 (19,979 / -7,033 / 12,900) |
| best_single:part5pt | 556 | 28,251 | 1,642 | 17.2 | 8,755 | 19,497 | 9,406 | 0.2 | -1,642 | -1,642 | 0.05 (28,251 / 7,010 / 21,405) |
| stack_b60:part5pt+vol2 | 461 | 24,091 | 1,250 | 19.3 | 8,814 | 15,277 | 7,441 | 0.0 | -1,250 | -1,250 | 0.05 (24,091 / 7,052 / 19,435) |
| stack_bell:part5pt+cut5m_10pt+recov30pt_b7.5 | 560 | 21,587 | 977 | 22.1 | 6,690 | 14,897 | 7,511 | 0.0 | -895 | -820 | 0.05 (21,587 / 6,663 / 15,630) |
| foldApick:part5pt | 556 | 28,251 | 1,642 | 17.2 | 8,755 | 19,497 | 9,406 | 0.2 | -1,642 | -1,642 | 0.05 (28,251 / 7,010 / 21,405) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 5.5 -> part5pt 17.2 -> vol2 19.3

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.0 -> part5pt 15.2 -> cut5m_10pt 19.0 -> recov30pt_b7.5 22.1


---

## ADDENDUM A: 1-LOT STACKS (no half-lot cut; for a book run at 1 lot, hold-to-bell base, greedy over every key except PART)

Same method, same tape, same rule (income/DD first, folds A, B, L6M positive); only difference: the partial cut is excluded because it needs >= 2 lots. Stacks below are the best the other keys can do alone.

### IR_NY09 1-lot stack: trend0.5+cut15m_75pt (luck p 0.05, real $36,302 vs shifted median $-1,786 / max $11,584)

1. trend0.5: TREND (entry side): no entry when the signed move since the session open, in the trade direction, is <= -0.5 x F (F = median high-low range of the previous 20 sessions of the same session code, >= 5 needed): no trade against a day that already moved the other way
2. cut15m_75pt: CUTAT (relay key cutat): one check at the first second after 15 min in the trade: open P&L <= -75 pt -> market exit

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |
| + trend0.5 | 578 | 36,152 | 1,685 | 21.5 | 18,523 | 17,630 | 4,735 | 0 (0.0) | 1.9 | -1,685 | -1,685 |
| + cut15m_75pt | 578 | 36,302 | 1,580 | 23.0 | 18,673 | 17,630 | 4,735 | 0 (0.0) | 1.9 | -1,580 | -1,580 |


### IR_NY01 1-lot stack: step_f75_g0pt+tinst50+imb10s_0.3 (luck p 0.05, real $19,977 vs shifted median $-1,710 / max $5,836)

1. step_f75_g0pt: STEP (relay key step): best open profit >= 75% of the target -> resting stop to entry - 0 pt
2. tinst50: TRAIL instead of fixed target: once the target distance is reached trail 50% of the target behind the best
3. imb10s_0.3: IMB (relay key imb, L2-only): under water and the 10-level imbalance has been against the trade by >= 0.30 in each of the last 10 seconds -> market exit

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 1 (0.2) | 4.4 | -3,005 | -4,145 |
| + step_f75_g0pt | 482 | 17,572 | 1,735 | 10.1 | 8,107 | 9,465 | 4,357 | 0 (0.0) | 27.4 | -1,625 | -1,550 |
| + tinst50 | 482 | 19,042 | 1,685 | 11.3 | 8,927 | 10,115 | 4,632 | 0 (0.0) | 27.4 | -1,625 | -1,525 |
| + imb10s_0.3 | 482 | 19,977 | 1,685 | 11.9 | 9,862 | 10,115 | 4,632 | 0 (0.0) | 27.4 | -1,625 | -1,525 |


### IR_NY06 1-lot stack: struct1pt (luck p 0.05, real $17,993 vs shifted median $-4,439 / max $3,525)

1. struct1pt: STRUCT (relay key struct, buffer 1 pt): price beyond the extreme of the 5 one-minute bars closed >= 2 s before the signal -> market exit

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |
| + struct1pt | 892 | 17,993 | 3,168 | 5.7 | 6,386 | 11,607 | 4,117 | 0 (0.0) | 6.3 | -2,215 | -2,140 |


### IR_NY10 1-lot stack: xs2_uw15+stop120+tinst50+tstep5m_25+stuck15m_best2 (luck p 0.05, real $28,064 vs shifted median $-4,332 / max $14,588)

1. xs2_uw15: XS (relay key xs): open <= -15 pt and >= 2 of ES/RTY/YM each moved >= 2 sigma against since entry -> market exit
2. stop120: STOP: resting stop at 120 pt (was 150)
3. tinst50: TRAIL instead of fixed target: once the target distance is reached trail 50% of the target behind the best
4. tstep5m_25: TSTEP (relay key tstep): every 5 minutes the resting stop moves 25% of its ORIGINAL distance toward entry (to entry once the distance is used up); tightens only
5. stuck15m_best2: STUCK: after 15 min, best open profit < 2 pt and open < 0 -> market exit

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 6 (0.8) | 6.2 | -3,020 | -3,005 |
| + xs2_uw15 | 709 | 30,083 | 3,400 | 8.8 | 16,748 | 13,336 | 6,543 | 1 (0.1) | 9.0 | -3,005 | -2,775 |
| + stop120 | 709 | 29,548 | 2,805 | 10.5 | 15,618 | 13,931 | 7,138 | 2 (0.3) | 9.0 | -2,410 | -2,405 |
| + tinst50 | 708 | 32,173 | 2,805 | 11.5 | 17,368 | 14,806 | 7,203 | 2 (0.3) | 9.0 | -2,410 | -2,405 |
| + tstep5m_25 | 711 | 27,024 | 2,205 | 12.3 | 14,363 | 12,661 | 6,948 | 0 (0.0) | 11.7 | -1,810 | -1,600 |
| + stuck15m_best2 | 711 | 28,064 | 2,205 | 12.7 | 15,433 | 12,631 | 6,948 | 0 (0.0) | 11.8 | -1,810 | -1,600 |


### IR_NY05 1-lot stack: pull_scratch_fix30m+tinst50+cut15m_75pt (luck p 0.05, real $31,822 vs shifted median $-7,356 / max $16,800)

1. pull_scratch_fix30m: PULL (time-to-target, fixed 30 min of the book's past winners, expanding window, no look-ahead): if the target has not filled by then: target to entry and stop to the worst excursion + 1 tick
2. tinst50: TRAIL instead of fixed target: once the target distance is reached trail 50% of the target behind the best
3. cut15m_75pt: CUTAT (relay key cutat): one check at the first second after 15 min in the trade: open P&L <= -75 pt -> market exit

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |
| + pull_scratch_fix30m | 983 | 27,157 | 4,600 | 5.9 | 6,194 | 20,963 | 10,875 | 2 (0.2) | 10.4 | -3,005 | -3,005 |
| + tinst50 | 980 | 30,102 | 4,570 | 6.6 | 7,899 | 22,203 | 12,005 | 2 (0.2) | 12.2 | -3,005 | -3,005 |
| + cut15m_75pt | 980 | 31,822 | 4,570 | 7.0 | 8,749 | 23,073 | 12,875 | 1 (0.1) | 12.2 | -3,005 | -2,945 |


### IR_AS04 1-lot stack: cut5m_20pt+imb10s_0.3+tinst50+ts5m+trend1 (luck p 0.05, real $14,823 vs shifted median $-3,396 / max $4,595)

1. cut5m_20pt: CUTAT (relay key cutat): one check at the first second after 5 min in the trade: open P&L <= -20 pt -> market exit
2. imb10s_0.3: IMB (relay key imb, L2-only): under water and the 10-level imbalance has been against the trade by >= 0.30 in each of the last 10 seconds -> market exit
3. tinst50: TRAIL instead of fixed target: once the target distance is reached trail 50% of the target behind the best
4. ts5m: TS (relay key ts): at 5 min: in profit/flat -> stop to entry; under water -> leave at market when back at entry
5. trend1: TREND (entry side): no entry when the signed move since the session open, in the trade direction, is <= -1 x F (F = median high-low range of the previous 20 sessions of the same session code, >= 5 needed): no trade against a day that already moved the other way

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 3 (0.6) | 5.4 | -3,005 | -4,250 |
| + cut5m_20pt | 467 | 12,290 | 2,779 | 4.4 | 3,418 | 8,872 | 3,946 | 0 (0.0) | 7.5 | -1,465 | -1,465 |
| + imb10s_0.3 | 472 | 13,081 | 1,707 | 7.7 | 3,938 | 9,142 | 3,976 | 0 (0.0) | 12.1 | -1,415 | -1,340 |
| + tinst50 | 472 | 16,066 | 1,747 | 9.2 | 5,348 | 10,717 | 5,046 | 0 (0.0) | 13.8 | -1,415 | -1,380 |
| + ts5m | 473 | 14,391 | 1,482 | 9.7 | 4,278 | 10,112 | 5,256 | 0 (0.0) | 22.4 | -1,415 | -1,380 |
| + trend1 | 459 | 14,823 | 1,482 | 10.0 | 4,303 | 10,521 | 5,200 | 0 (0.0) | 22.0 | -1,415 | -1,380 |


### IR_AS02 1-lot stack: sup0.4_3s+tinst25 (luck p 0.05, real $16,058 vs shifted median $-3,022 / max $6,496)

1. sup0.4_3s: SUP (relay key sup2, L2-only): under water and the resting size at the first 3 own-side levels (bs3 / as3 of the per-second L2 feed) has stayed below 40% of its mean over the 3 s before the fill (entry value >= 6) for 3 consecutive seconds -> market exit
2. tinst25: TRAIL instead of fixed target: once the target distance is reached trail 25% of the target behind the best

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |
| + sup0.4_3s | 333 | 14,598 | 1,109 | 13.2 | 4,131 | 10,467 | 3,733 | 0 (0.0) | 9.6 | -1,050 | -1,050 |
| + tinst25 | 333 | 16,058 | 1,079 | 14.9 | 4,346 | 11,712 | 4,308 | 0 (0.0) | 10.2 | -1,050 | -1,050 |


**NOTE NP03: bar3 (stop behind last 3 one-minute bars) halves DD but costs 26% of income (15,939 -> 11,764); the 2-lot stack with part is better (17,574 / 671).**

### IR_NP03 1-lot stack: bar3+tinst25+ts5m (luck p 0.05, real $13,634 vs shifted median $-1,885 / max $2,755)

1. bar3: BAR trail: stop behind the lowest low (highest high) of the last 3 completed 1-minute bars + 1 pt
2. tinst25: TRAIL instead of fixed target: once the target distance is reached trail 25% of the target behind the best
3. ts5m: TS (relay key ts): at 5 min: in profit/flat -> stop to entry; under water -> leave at market when back at entry

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 1 (0.2) | 3.2 | -3,005 | -2,779 |
| + bar3 | 434 | 11,764 | 1,395 | 8.4 | 6,427 | 5,338 | 3,185 | 0 (0.0) | 13.8 | -830 | -755 |
| + tinst25 | 434 | 13,084 | 1,395 | 9.4 | 7,077 | 6,008 | 3,630 | 0 (0.0) | 13.8 | -830 | -745 |
| + ts5m | 434 | 13,634 | 1,395 | 9.8 | 7,387 | 6,248 | 3,730 | 0 (0.0) | 13.8 | -830 | -745 |


**CAUTION NP06: the ratio rises 5.1 -> 35.9 only because the stack throws away 56% of the trades and 70% of the income (25,382 -> 7,707); if income is wanted, take step 1 only (step_f25_g0pt: 13,081 / DD 1,136 = 11.5, 1,319 trades, but 69 losing non-target exits per 100 = many scratch-to-entry trades) or run NP06 at 2 lots with the half-lot cut (main section: 39,726 / 1,460).**

### IR_NP06 1-lot stack: step_f25_g0pt+kmax1+ts10m+runner25 (luck p 0.05, real $7,707 vs shifted median $-1,552 / max $4,677)

1. step_f25_g0pt: STEP (relay key step): best open profit >= 25% of the target -> resting stop to entry - 0 pt
2. kmax1: KMAX (relay key kmax): no entry after 1 managed losses in the session day
3. ts10m: TS (relay key ts): at 10 min: in profit/flat -> stop to entry; under water -> leave at market when back at entry
4. runner25: TRAIL instead of fixed target: once the target distance is reached trail 25% of the target behind the best

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 4 (0.4) | 6.2 | -3,005 | -2,930 |
| + step_f25_g0pt | 1319 | 13,081 | 1,136 | 11.5 | 3,817 | 9,264 | 2,246 | 0 (0.0) | 69.0 | -1,030 | -1,035 |
| + kmax1 | 479 | 7,062 | 238 | 29.7 | 4,236 | 2,826 | 748 | 0 (0.0) | 67.8 | -215 | -140 |
| + ts10m | 485 | 7,398 | 215 | 34.4 | 4,522 | 2,876 | 738 | 0 (0.0) | 66.4 | -215 | -140 |
| + runner25 | 484 | 7,707 | 215 | 35.9 | 4,584 | 3,123 | 835 | 0 (0.0) | 66.3 | -215 | -150 |


### IR_NY07 1-lot stack: scr20_b0+tinst50 (luck p 0.05, real $24,049 vs shifted median $-7,070 / max $16,946)

1. scr20_b0: SCRR (relay key scr): once the worst open P&L has been <= -20 pt, leave at market the first second the open P&L is back to >= -0 pt
2. tinst50: TRAIL instead of fixed target: once the target distance is reached trail 50% of the target behind the best

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 3 (0.5) | 4.5 | -3,005 | -3,005 |
| + scr20_b0 | 558 | 21,514 | 3,005 | 7.2 | 5,770 | 15,744 | 7,124 | 2 (0.4) | 7.7 | -3,005 | -3,005 |
| + tinst50 | 558 | 24,049 | 3,005 | 8.0 | 6,275 | 17,774 | 8,399 | 2 (0.4) | 8.1 | -3,005 | -3,005 |


**General caution for ADDENDUM A:** without the half-lot cut the keys that cut DD do it by exiting many trades near entry (scratch / trail / step-in: 'losing non-target exits per 100' rises from 2-6 to 10-27, each a small loss) and give up income; the 1-lot ratios (6-15) are far below the 2-lot ones (22-46). The cleanest 1-lot gains: NY09 trend gate + cutat (36,302 / 1,580 = 23.0, income kept), AS02 sup2 + trail-instead-of-target (16,058 / 1,079), NY06 struct 1 pt alone (17,993 / 3,168).

---

## TIME-TO-TARGET REFERENCE (measured by W-IR2, ir2/IR2T_section1.md; the survival curves by time and by open P&L for every book are section 2 of that file, same trades)

| book (entry order) | trades | win | full stops per 100 | winners time-to-target p50 / p75 / p90 / p95 (s) | income after slippage and commission $ | slippage $ | speed |
|---|---|---|---|---|---|---|---|
| IR_NY07 (stpmkt) | 556 | 95% | 0.18 | 13 / 52 / 194 / 506 | 20,079 | 2,070 | 68% of wins <= 30 s |
| IR_NY06 (mkt) [LIVE] | 884 | 94% | 0.34 | 13 / 61 / 302 / 738 | 21,691 | 2,570 | 65% of wins <= 30 s |
| IR_NY09 (stpmkt) | 605 | 98% | 0.17 | 12 / 55 / 236 / 639 | 32,752 | 2,785 | 65% of wins <= 30 s |
| IR_NY10 (stpmkt) | 707 | 93% | 0.85 | 39 / 172 / 452 / 728 | 28,843 | 2,225 | 44% of wins <= 30 s |
| IR_NP03 (stpmkt) | 434 | 95% | 0.23 | 28 / 109 / 353 / 926 | 13,974 | 3,085 | 51% of wins <= 30 s |
| IR_NP06 (stpmkt) | 1,120 | 92% | 0.09 | 32 / 130 / 497 / 882 | 21,209 | 3,780 | 49% of wins <= 30 s |
| IR_AS02 (lim0) [LIVE] | 333 | 87% | 0.00 | 112 / 396 / 1222 / 1945 | 7,793 | 55 | 28% of wins <= 30 s |
| IR_NY05 (mkt) | 975 | 88% | 0.41 | 52 / 179 / 617 / 1075 | 22,576 | 2,770 | 37% of wins <= 30 s |
| IR_NY01 (stpmkt) [LIVE] | 482 | 95% | 0.21 | 20 / 92 / 354 / 682 | 17,692 | 1,560 | 57% of wins <= 30 s |

Missing here: IR_AS04. Reading: the median winner fills in 12-110 s but p90 is 4-20 minutes and p95 10-32 minutes, so a pull at the winners' own p75/p90/p95 cuts winners that were still on their way; this is why every pull row in the book sections lowers income (the rows show what the pulled trades would have made left alone).
IR_AS04 (not in the IR2T table, computed by IRM from the same 150 ms trades): 469 trades, win 90%, winners time-to-target p50 / p75 / p90 / p95 = 45 / 213 / 824 / 1556 s, 42% of wins <= 30 s.


---

# OTHER TICK-TAPE SURVIVORS (same pipeline, same rule; manifest books that pass the 150 ms gates; duplicate event files NY02-04, AS05, NP04, LO10 are the same trades as NY01, AS04, NP03 and are not repeated)
**Reading the table for these books:** IR_AS03 (bare fails folds: fold B -2,520, L6M -3,954) and IR_NP05 (stack luck p 0.19: NOT beaten) must not be coded; IR_LO07 bare fold A is negative (-5,248) so its stack passes all folds only because of the half-lot cut and a 60 pt stop. Stacks are greedy in-sample picks as above.


---

## IR_AS07 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.0 ($5,438 / DD $5,416) vs bell 0.8 ($5,085 / DD $6,537); best time exit alone by income/DD = tx45m (1.3). Pull rules from the book's own winners' time-to-target: best row pull_uw_p95 = 2.0 (income $6,105, DD $3,056) beats the bare 60-min row (1.0) and the bell row (0.8).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $13,661, DD $2,494, income/DD 5.5, largest loss $-1,237, worst day $-1,237; fold-A-only pick = part5pt (fold B $8,319).
**Best stack:** part5pt+pull_uw_p95+step_f75_g20pt+cut30m_30pt -> income $12,946, max DD $769, income/DD 16.8, fold A $3,058, fold B $9,888, L6M $5,472, stop-outs 0.0 per 100, largest loss $-750, worst day $-750, date-shift luck p 0.05 (real 12,946 vs shifted median 3,505 / max 6,113).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** STRUCT, SUP, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. pull_uw_p95: PULL (time-to-target, p95 of the book's past winners, expanding window, no look-ahead): if the target has not filled by then: exit at market only if under water, else one more window
3. step_f75_g20pt: STEP (relay key step): best open profit >= 75% of the target -> resting stop to entry - 20 pt
4. cut30m_30pt: CUTAT (relay key cutat): one check at the first second after 30 min in the trade: open P&L <= -30 pt -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 438 | 5,085 | 6,537 | 0.8 | 2,697 | 2,388 | 6,154 | 2 (0.5) | 8.0 | -3,005 | -3,005 |
| + part5pt | 438 | 15,258 | 3,172 | 4.8 | 5,937 | 9,320 | 7,272 | 2 (0.5) | 8.4 | -1,755 | -1,755 |
| + pull_uw_p95 | 471 | 12,993 | 1,163 | 11.2 | 3,423 | 9,570 | 5,690 | 0 (0.0) | 21.7 | -932 | -857 |
| + step_f75_g20pt | 473 | 12,996 | 825 | 15.7 | 3,213 | 9,783 | 5,445 | 0 (0.0) | 22.6 | -815 | -815 |
| + cut30m_30pt | 473 | 12,946 | 769 | 16.8 | 3,058 | 9,888 | 5,472 | 0 (0.0) | 22.6 | -750 | -750 |


Vector: irm/IRM_vec_IR_AS07_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_AS07 detail tables

## IR_AS07 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| hold to bell (no time exit) | 438 | 5,085 | 6,537 | 0.8 | 2,697 | 2,388 | 6,154 | 2 (0.5) | 8.0 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 476 | -874 | 4,630 | -0.2 | -1,075 | 201 | 2,920 | 0 (0.0) | 34.2 | -1,110 | -1,110 |
| tx10m | 476 | 1,791 | 3,756 | 0.5 | 605 | 1,186 | 3,315 | 0 (0.0) | 29.0 | -1,720 | -1,720 |
| tx15m | 476 | -214 | 4,386 | -0.0 | -320 | 106 | 2,660 | 0 (0.0) | 25.6 | -1,900 | -1,900 |
| tx30m | 473 | 3,696 | 3,176 | 1.2 | 1,260 | 2,436 | 3,000 | 0 (0.0) | 17.5 | -1,440 | -1,280 |
| tx45m | 465 | 5,059 | 4,006 | 1.3 | 2,444 | 2,615 | 3,320 | 0 (0.0) | 15.3 | -1,935 | -1,935 |
| tx60m (bare) | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| tx90m | 454 | 6,228 | 6,595 | 0.9 | 3,999 | 2,229 | 5,624 | 1 (0.2) | 11.2 | -3,005 | -3,005 |
| bell (none) | 438 | 5,085 | 6,537 | 0.8 | 2,697 | 2,388 | 6,154 | 2 (0.5) | 8.0 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 476 | 276 | 4,931 | 0.1 | -125 | 401 | 3,490 | 0 (0.0) | 27.9 | -1,820 | -1,820 | 147 | -24,121 | -18,208 |
| pull_mkt_p90 | 472 | 4,451 | 3,334 | 1.3 | 1,520 | 2,930 | 3,975 | 0 (0.0) | 22.5 | -1,420 | -1,205 | 113 | -21,852 | -20,113 |
| pull_mkt_p95 | 471 | 6,100 | 3,056 | 2.0 | 2,195 | 3,905 | 3,845 | 0 (0.0) | 20.2 | -1,700 | -1,625 | 99 | -20,259 | -20,245 |
| pull_mkt_fix2m | 476 | -3,189 | 6,025 | -0.5 | -1,890 | -1,299 | 2,095 | 0 (0.0) | 38.0 | -1,710 | -1,710 | 253 | -19,825 | -10,596 |
| pull_mkt_fix5m | 476 | -799 | 4,540 | -0.2 | -1,065 | 266 | 2,905 | 0 (0.0) | 34.2 | -1,110 | -1,110 | 200 | -21,418 | -14,505 |
| pull_mkt_fix10m | 476 | 1,846 | 3,756 | 0.5 | 605 | 1,241 | 3,370 | 0 (0.0) | 29.0 | -1,720 | -1,720 | 150 | -22,391 | -17,972 |
| pull_mkt_fix15m | 476 | -224 | 4,386 | -0.1 | -320 | 96 | 2,650 | 0 (0.0) | 25.6 | -1,870 | -1,870 | 134 | -25,599 | -19,110 |
| pull_mkt_fix30m | 473 | 3,681 | 3,176 | 1.2 | 1,245 | 2,436 | 3,015 | 0 (0.0) | 17.5 | -1,440 | -1,280 | 89 | -23,821 | -21,237 |
| pull_scratch_p75 | 474 | 691 | 5,657 | 0.1 | 1,715 | -1,024 | 3,080 | 0 (0.0) | 19.2 | -2,065 | -2,065 | 98 | -22,544 | -18,275 |
| pull_scratch_p90 | 468 | 5,660 | 4,410 | 1.3 | 3,185 | 2,475 | 3,360 | 0 (0.0) | 16.5 | -1,665 | -1,590 | 67 | -13,619 | -14,230 |
| pull_scratch_p95 | 465 | 5,054 | 4,601 | 1.1 | 3,245 | 1,809 | 3,170 | 0 (0.0) | 16.8 | -1,825 | -1,825 | 65 | -14,740 | -14,175 |
| pull_scratch_fix2m | 476 | -889 | 3,775 | -0.2 | -950 | 61 | 2,145 | 0 (0.0) | 25.0 | -2,065 | -2,065 | 187 | -16,820 | -7,991 |
| pull_scratch_fix5m | 476 | 1,021 | 3,880 | 0.3 | -220 | 1,241 | 3,995 | 0 (0.0) | 20.4 | -2,065 | -2,065 | 130 | -18,874 | -15,715 |
| pull_scratch_fix10m | 476 | 786 | 4,561 | 0.2 | 765 | 21 | 2,855 | 0 (0.0) | 18.3 | -2,065 | -2,065 | 98 | -22,874 | -18,430 |
| pull_scratch_fix15m | 474 | 1,101 | 3,852 | 0.3 | 140 | 960 | 3,220 | 0 (0.0) | 16.0 | -1,060 | -1,025 | 82 | -21,167 | -17,173 |
| pull_scratch_fix30m | 466 | 4,710 | 4,366 | 1.1 | 2,255 | 2,455 | 3,210 | 0 (0.0) | 12.2 | -1,665 | -1,590 | 46 | -16,678 | -15,263 |
| pull_uw_p75 | 476 | 541 | 4,646 | 0.1 | -145 | 686 | 3,490 | 0 (0.0) | 29.0 | -1,820 | -1,820 | 140 | -24,383 | -18,734 |
| pull_uw_p90 | 472 | 3,981 | 3,334 | 1.2 | 1,425 | 2,555 | 3,975 | 0 (0.0) | 23.7 | -1,420 | -1,205 | 109 | -22,168 | -19,958 |
| pull_uw_p95 | 471 | 6,105 | 3,056 | 2.0 | 2,065 | 4,040 | 3,845 | 0 (0.0) | 21.2 | -1,700 | -1,625 | 96 | -20,480 | -20,470 |
| pull_uw_fix2m | 476 | -3,014 | 5,955 | -0.5 | -2,095 | -919 | 2,115 | 0 (0.0) | 43.7 | -1,710 | -1,710 | 210 | -22,881 | -13,828 |
| pull_uw_fix5m | 476 | -1,119 | 4,575 | -0.2 | -1,035 | -84 | 2,555 | 0 (0.0) | 36.3 | -1,110 | -1,110 | 174 | -23,692 | -16,384 |
| pull_uw_fix10m | 476 | 2,086 | 3,756 | 0.6 | 845 | 1,241 | 3,370 | 0 (0.0) | 29.2 | -1,720 | -1,720 | 137 | -23,128 | -18,949 |
| pull_uw_fix15m | 476 | -119 | 4,166 | -0.0 | -435 | 316 | 2,650 | 0 (0.0) | 25.8 | -1,870 | -1,870 | 121 | -26,471 | -20,087 |
| pull_uw_fix30m | 473 | 3,776 | 3,176 | 1.2 | 1,735 | 2,041 | 3,015 | 0 (0.0) | 17.8 | -1,440 | -1,280 | 78 | -23,988 | -21,498 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 476 | -5,554 | 5,737 | -1.0 | -1,830 | -3,724 | -885 | 277 (58.2) | 58.4 | -695 | -695 |
| stop5 | 476 | -4,744 | 5,437 | -0.9 | -2,000 | -2,744 | -105 | 214 (45.0) | 45.4 | -695 | -695 |
| stop7.5 | 476 | -3,639 | 4,551 | -0.8 | -505 | -3,134 | -740 | 161 (33.8) | 35.3 | -695 | -695 |
| stop10 | 475 | -4,799 | 6,281 | -0.8 | -1,130 | -3,669 | -145 | 134 (28.2) | 30.9 | -695 | -695 |
| stop12.5 | 475 | -4,259 | 6,351 | -0.7 | -885 | -3,374 | 1,135 | 110 (23.2) | 26.5 | -695 | -794 |
| stop15 | 474 | -2,074 | 4,907 | -0.4 | 275 | -2,349 | 1,525 | 88 (18.6) | 23.0 | -695 | -894 |
| stop20 | 473 | -164 | 4,301 | -0.0 | 1,255 | -1,419 | 1,905 | 61 (12.9) | 18.6 | -835 | -835 |
| stop30 | 470 | -1,010 | 6,006 | -0.2 | 1,950 | -2,960 | 2,070 | 40 (8.5) | 16.0 | -835 | -1,135 |
| stop45 | 463 | 2,724 | 4,188 | 0.7 | 3,409 | -685 | 2,350 | 15 (3.2) | 14.3 | -1,080 | -1,574 |
| stop60 | 461 | 4,884 | 4,110 | 1.2 | 3,409 | 1,474 | 3,425 | 7 (1.5) | 13.7 | -1,220 | -1,220 |
| stop90 | 459 | 3,163 | 5,790 | 0.5 | 3,409 | -246 | 3,974 | 4 (0.9) | 13.7 | -1,815 | -1,810 |
| stop120 | 457 | 2,863 | 5,594 | 0.5 | 3,409 | -546 | 3,974 | 2 (0.4) | 13.8 | -2,405 | -2,405 |
| stop150 (bare) | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 476 | 1,866 | 2,057 | 0.9 | -720 | 2,586 | 2,775 | 0 (0.0) | 34.0 | -1,570 | -1,570 |
| cancel3s | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| chand4 | 472 | 5,791 | 1,838 | 3.2 | 2,485 | 3,305 | 2,624 | 0 (0.0) | 17.8 | -1,050 | -1,050 |
| cool5m | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| cut30m_30pt | 461 | 5,864 | 4,326 | 1.4 | 3,229 | 2,634 | 3,480 | 0 (0.0) | 13.4 | -1,440 | -1,280 |
| dcap1 | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| imb5s_0.4 | 464 | 5,589 | 3,129 | 1.8 | 2,709 | 2,880 | 3,465 | 0 (0.0) | 15.1 | -1,960 | -1,960 |
| kmax3 | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| part5pt | 457 | 13,661 | 2,494 | 5.5 | 5,342 | 8,319 | 5,717 | 0 (0.0) | 14.0 | -1,237 | -1,237 |
| pull_uw_p95 | 471 | 6,105 | 3,056 | 2.0 | 2,065 | 4,040 | 3,845 | 0 (0.0) | 21.2 | -1,700 | -1,625 |
| recov10pt_b2 | 459 | 5,343 | 4,167 | 1.3 | 3,114 | 2,229 | 2,994 | 0 (0.0) | 15.0 | -2,310 | -2,310 |
| scr60_b0 | 457 | 5,418 | 5,416 | 1.0 | 3,409 | 2,009 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| spd25pt_60s | 459 | 4,128 | 4,346 | 0.9 | 3,409 | 719 | 3,224 | 0 (0.0) | 14.2 | -1,520 | -1,584 |
| step_f25_g5pt | 473 | 4,381 | 1,557 | 2.8 | 1,275 | 3,105 | 1,979 | 0 (0.0) | 32.8 | -1,025 | -1,025 |
| struct4pt X | 473 | 931 | 4,802 | 0.2 | 2,485 | -1,554 | 1,495 | 0 (0.0) | 22.0 | -1,025 | -1,189 |
| stuck30m_best2 | 467 | 5,810 | 4,581 | 1.3 | 3,015 | 2,795 | 4,075 | 0 (0.0) | 15.0 | -2,310 | -2,310 |
| sup0.4_3s X | 461 | 469 | 7,787 | 0.1 | 3,695 | -3,226 | 3,584 | 0 (0.0) | 24.1 | -2,310 | -2,310 |
| swing1pt X | 476 | 2,761 | 2,572 | 1.1 | -470 | 3,231 | 4,025 | 0 (0.0) | 29.2 | -1,570 | -1,570 |
| tinst50 | 457 | 7,148 | 5,196 | 1.4 | 4,364 | 2,784 | 3,684 | 0 (0.0) | 15.3 | -2,310 | -2,310 |
| trend1 | 452 | 6,067 | 5,416 | 1.1 | 4,264 | 1,803 | 3,824 | 0 (0.0) | 13.3 | -2,310 | -2,310 |
| ts30m | 457 | 5,348 | 5,540 | 1.0 | 3,409 | 1,939 | 3,919 | 0 (0.0) | 16.0 | -2,310 | -2,310 |
| tstep15m_25 | 463 | 5,889 | 4,336 | 1.4 | 3,464 | 2,425 | 3,365 | 0 (0.0) | 13.4 | -1,505 | -1,430 |
| vol1.5 X | 219 | 1,380 | 1,382 | 1.0 | 1,435 | -54 | 329 | 0 (0.0) | 19.6 | -1,025 | -1,025 |
| xs2_uw15 X | 460 | 1,834 | 6,838 | 0.3 | 3,125 | -1,291 | 3,904 | 0 (0.0) | 14.8 | -2,185 | -2,185 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 473 | -2,324 | 4,697 | -0.5 | 435 | -2,759 | 240 | 0 (0.0) | 29.0 | -1,115 | -1,214 |
| relay_L2 | 462 | -2,146 | 4,944 | -0.4 | 459 | -2,606 | 869 | 0 (0.0) | 29.0 | -1,115 | -1,145 |
| relay_L3 | 461 | -3,666 | 6,449 | -0.6 | 445 | -4,111 | 869 | 0 (0.0) | 29.7 | -925 | -1,145 |
| relay_T1 | 472 | 2,946 | 2,833 | 1.0 | -155 | 3,101 | 2,420 | 0 (0.0) | 33.9 | -2,255 | -2,255 |
| relay_T2 | 476 | 831 | 2,925 | 0.3 | -960 | 1,791 | 2,855 | 0 (0.0) | 41.8 | -1,570 | -1,570 |
| relay_LT | 454 | -5,202 | 6,061 | -0.9 | -576 | -4,626 | -216 | 0 (0.0) | 43.4 | -1,730 | -1,730 |
| relay_scr | 457 | 5,093 | 5,416 | 0.9 | 3,409 | 1,684 | 3,974 | 0 (0.0) | 13.8 | -2,310 | -2,310 |
| relay_spd | 457 | 3,133 | 5,469 | 0.6 | 3,409 | -276 | 3,974 | 0 (0.0) | 14.0 | -2,310 | -2,310 |
| relay_struct | 473 | -2,234 | 4,607 | -0.5 | 435 | -2,669 | 240 | 0 (0.0) | 29.0 | -1,025 | -1,214 |
| relay_part | 457 | 5,871 | 4,573 | 1.3 | 3,409 | 2,461 | 3,584 | 0 (0.0) | 13.6 | -1,662 | -1,662 |
| relay_xs | 466 | 260 | 7,130 | 0.0 | 2,940 | -2,680 | 2,829 | 0 (0.0) | 16.1 | -1,395 | -1,299 |
| relay_ts | 457 | 5,348 | 5,540 | 1.0 | 3,409 | 1,939 | 3,919 | 0 (0.0) | 16.0 | -2,310 | -2,310 |
| relay_cutat | 457 | 4,593 | 6,240 | 0.7 | 3,409 | 1,184 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| relay_stuck | 473 | 3,776 | 3,176 | 1.2 | 1,735 | 2,041 | 3,015 | 0 (0.0) | 17.8 | -1,440 | -1,280 |
| relay_recov | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| relay_tstep | 470 | 3,815 | 4,234 | 0.9 | 1,590 | 2,225 | 3,180 | 0 (0.0) | 15.7 | -2,255 | -2,255 |
| relay_imb | 461 | 5,814 | 3,274 | 1.8 | 3,659 | 2,154 | 3,699 | 0 (0.0) | 15.8 | -1,380 | -1,380 |
| relay_sup2 | 461 | 469 | 7,787 | 0.1 | 3,695 | -3,226 | 3,584 | 0 (0.0) | 24.1 | -2,310 | -2,310 |
| relay_cool | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| relay_kmax | 455 | 5,288 | 5,470 | 1.0 | 3,334 | 1,954 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |
| relay_dcap | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0 (0.0) | 13.6 | -2,310 | -2,310 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 457 | 5,438 | 5,416 | 1.0 | 3,409 | 2,029 | 3,974 | 0.0 | -2,310 | -2,310 | 0.05 (5,438 / -3,083 / 3,865) |
| bell | 438 | 5,085 | 6,537 | 0.8 | 2,697 | 2,388 | 6,154 | 0.5 | -3,005 | -3,005 | 0.05 (5,085 / -6,490 / 3,687) |
| best_single:part5pt | 457 | 13,661 | 2,494 | 5.5 | 5,342 | 8,319 | 5,717 | 0.0 | -1,237 | -1,237 | 0.05 (13,661 / 4,433 / 8,393) |
| stack_b60:part5pt+step_f75_g20pt+tx90m | 459 | 15,138 | 854 | 17.7 | 5,634 | 9,504 | 5,637 | 0.0 | -767 | -767 | 0.05 (15,138 / 5,121 / 7,916) |
| stack_bell:part5pt+pull_uw_p95+step_f75_g20pt+cut30m_30pt | 473 | 12,946 | 769 | 16.8 | 3,058 | 9,888 | 5,472 | 0.0 | -750 | -750 | 0.05 (12,946 / 3,505 / 6,113) |
| foldApick:part5pt | 457 | 13,661 | 2,494 | 5.5 | 5,342 | 8,319 | 5,717 | 0.0 | -1,237 | -1,237 | 0.05 (13,661 / 4,433 / 8,393) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 1.0 -> part5pt 5.5 -> step_f75_g20pt 13.8 -> tx90m 17.7

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 0.8 -> part5pt 4.8 -> pull_uw_p95 11.2 -> step_f75_g20pt 15.7 -> cut30m_30pt 16.8


---

## IR_AS08 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 2.1 ($6,413 / DD $3,005) vs bell 0.8 ($5,133 / DD $6,686); best time exit alone by income/DD = tx60m (2.1). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p90 = 1.6 (income $4,918, DD $3,005) does not beat the bare 60-min row (2.1) and the bell row (0.8).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $9,990, DD $1,965, income/DD 5.1, largest loss $-1,965, worst day $-1,890; fold-A-only pick = pull_scratch_p90 (fold B $2,025).
**Best stack:** part5pt+ts30m+spd37.5pt_30s+sup0.5_5s -> income $8,801, max DD $925, income/DD 9.5, fold A $2,163, fold B $6,638, L6M $4,199, stop-outs 0.0 per 100, largest loss $-925, worst day $-850, date-shift luck p 0.05 (real 8,801 vs shifted median 2,774 / max 5,221).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, STRUCT, STUCK, SWING.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. ts30m: TS (relay key ts): at 30 min: in profit/flat -> stop to entry; under water -> leave at market when back at entry
3. spd37.5pt_30s: SPD (relay key spd): open P&L < 0 and price 30 s ago is >= 37.5 pt against relative to now -> market exit
4. sup0.5_5s: SUP (relay key sup2, L2-only): under water and the resting size at the first 3 own-side levels (bs3 / as3 of the per-second L2 feed) has stayed below 50% of its mean over the 3 s before the fill (entry value >= 6) for 5 consecutive seconds -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 266 | 5,133 | 6,686 | 0.8 | -753 | 5,885 | 5,036 | 2 (0.8) | 6.8 | -4,170 | -4,095 |
| + part5pt | 266 | 10,433 | 3,476 | 3.0 | 2,507 | 7,925 | 5,036 | 2 (0.8) | 6.8 | -2,142 | -2,067 |
| + ts30m | 266 | 9,523 | 1,965 | 4.8 | 2,995 | 6,528 | 4,761 | 1 (0.4) | 15.4 | -1,965 | -1,890 |
| + spd37.5pt_30s | 267 | 9,593 | 1,517 | 6.3 | 2,450 | 7,143 | 4,761 | 0 (0.0) | 15.7 | -925 | -912 |
| + sup0.5_5s | 270 | 8,801 | 925 | 9.5 | 2,163 | 6,638 | 4,199 | 0 (0.0) | 20.0 | -925 | -850 |


Vector: irm/IRM_vec_IR_AS08_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_AS08 detail tables

## IR_AS08 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| hold to bell (no time exit) | 266 | 5,133 | 6,686 | 0.8 | -753 | 5,885 | 5,036 | 2 (0.8) | 6.8 | -4,170 | -4,095 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 269 | -1,162 | 4,732 | -0.2 | 632 | -1,794 | 1,911 | 1 (0.4) | 27.1 | -3,005 | -2,930 |
| tx10m | 269 | -1,092 | 5,886 | -0.2 | 1,552 | -2,644 | 1,951 | 1 (0.4) | 23.4 | -3,005 | -2,930 |
| tx15m | 269 | 843 | 4,688 | 0.2 | 1,862 | -1,019 | 2,686 | 1 (0.4) | 18.6 | -3,005 | -2,930 |
| tx30m | 268 | 2,578 | 3,541 | 0.7 | 1,947 | 630 | 3,191 | 1 (0.4) | 15.7 | -3,005 | -2,930 |
| tx45m | 268 | 3,378 | 3,232 | 1.0 | 1,562 | 1,815 | 3,566 | 1 (0.4) | 13.4 | -3,005 | -2,930 |
| tx60m (bare) | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| tx90m | 266 | 1,533 | 6,036 | 0.3 | -1,193 | 2,725 | 3,331 | 2 (0.8) | 9.4 | -4,170 | -4,095 |
| bell (none) | 266 | 5,133 | 6,686 | 0.8 | -753 | 5,885 | 5,036 | 2 (0.8) | 6.8 | -4,170 | -4,095 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 269 | -272 | 5,581 | -0.0 | 2,537 | -2,809 | 1,396 | 1 (0.4) | 24.9 | -3,005 | -2,930 | 84 | -10,947 | -4,187 |
| pull_mkt_p90 | 269 | 2,438 | 4,443 | 0.5 | 2,772 | -334 | 3,131 | 1 (0.4) | 20.1 | -3,005 | -2,930 | 67 | -8,864 | -4,814 |
| pull_mkt_p95 | 268 | 3,248 | 3,677 | 0.9 | 2,467 | 780 | 3,156 | 1 (0.4) | 19.4 | -3,005 | -2,930 | 62 | -8,355 | -5,190 |
| pull_mkt_fix2m | 269 | -3,542 | 4,602 | -0.8 | 37 | -3,579 | 226 | 1 (0.4) | 39.0 | -3,005 | -2,930 | 141 | -10,082 | -52 |
| pull_mkt_fix5m | 269 | -1,197 | 4,732 | -0.3 | 632 | -1,829 | 1,911 | 1 (0.4) | 27.1 | -3,005 | -2,930 | 101 | -10,594 | -2,909 |
| pull_mkt_fix10m | 269 | -1,112 | 5,886 | -0.2 | 1,532 | -2,644 | 1,951 | 1 (0.4) | 23.8 | -3,005 | -2,930 | 74 | -12,538 | -4,938 |
| pull_mkt_fix15m | 269 | 838 | 4,688 | 0.2 | 1,857 | -1,019 | 2,686 | 1 (0.4) | 18.6 | -3,005 | -2,930 | 55 | -11,226 | -5,576 |
| pull_mkt_fix30m | 268 | 2,578 | 3,541 | 0.7 | 1,947 | 630 | 3,191 | 1 (0.4) | 15.7 | -3,005 | -2,930 | 38 | -10,489 | -6,654 |
| pull_scratch_p75 | 269 | 2,398 | 4,006 | 0.6 | 2,617 | -219 | 2,156 | 1 (0.4) | 17.5 | -3,005 | -2,930 | 62 | -7,670 | -3,385 |
| pull_scratch_p90 | 268 | 4,918 | 3,005 | 1.6 | 2,892 | 2,025 | 2,916 | 1 (0.4) | 14.6 | -3,005 | -2,930 | 48 | -4,172 | -1,677 |
| pull_scratch_p95 | 268 | 4,433 | 3,005 | 1.5 | 2,637 | 1,795 | 2,676 | 1 (0.4) | 14.9 | -3,005 | -2,930 | 43 | -4,123 | -1,168 |
| pull_scratch_fix2m | 269 | -3,182 | 4,637 | -0.7 | 182 | -3,364 | 271 | 1 (0.4) | 24.2 | -3,005 | -2,930 | 101 | -9,529 | -1,459 |
| pull_scratch_fix5m | 269 | -1,572 | 5,248 | -0.3 | 722 | -2,294 | 2,051 | 1 (0.4) | 17.5 | -3,005 | -2,930 | 74 | -10,578 | -4,318 |
| pull_scratch_fix10m | 269 | 943 | 4,006 | 0.2 | 1,207 | -264 | 2,111 | 1 (0.4) | 14.9 | -3,005 | -2,930 | 44 | -9,548 | -5,463 |
| pull_scratch_fix15m | 269 | 2,958 | 3,005 | 1.0 | 2,077 | 881 | 2,886 | 1 (0.4) | 12.6 | -3,005 | -2,930 | 34 | -8,305 | -4,685 |
| pull_scratch_fix30m | 268 | 3,098 | 3,005 | 1.0 | 1,617 | 1,480 | 2,676 | 1 (0.4) | 12.3 | -3,005 | -2,930 | 22 | -7,501 | -4,311 |
| pull_uw_p75 | 269 | -167 | 5,571 | -0.0 | 2,632 | -2,799 | 1,396 | 1 (0.4) | 28.3 | -3,005 | -2,930 | 76 | -11,443 | -4,788 |
| pull_uw_p90 | 269 | 2,688 | 4,368 | 0.6 | 2,947 | -259 | 3,131 | 1 (0.4) | 22.7 | -3,005 | -2,930 | 58 | -9,166 | -5,366 |
| pull_uw_p95 | 268 | 3,353 | 3,677 | 0.9 | 2,572 | 780 | 3,156 | 1 (0.4) | 22.0 | -3,005 | -2,930 | 57 | -8,626 | -5,566 |
| pull_uw_fix2m | 269 | -3,652 | 4,452 | -0.8 | -288 | -3,364 | 336 | 1 (0.4) | 43.9 | -3,005 | -2,930 | 116 | -11,921 | -1,781 |
| pull_uw_fix5m | 269 | -1,102 | 4,732 | -0.2 | 522 | -1,624 | 1,976 | 1 (0.4) | 30.5 | -3,005 | -2,930 | 80 | -12,077 | -4,487 |
| pull_uw_fix10m | 269 | -932 | 5,851 | -0.2 | 1,677 | -2,609 | 1,951 | 1 (0.4) | 24.2 | -3,005 | -2,930 | 65 | -13,035 | -5,615 |
| pull_uw_fix15m | 269 | 963 | 4,688 | 0.2 | 1,982 | -1,019 | 2,686 | 1 (0.4) | 19.0 | -3,005 | -2,930 | 47 | -11,702 | -6,177 |
| pull_uw_fix30m | 268 | 2,733 | 3,541 | 0.8 | 1,952 | 780 | 3,191 | 1 (0.4) | 14.9 | -3,005 | -2,930 | 34 | -10,480 | -6,800 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 272 | -3,821 | 3,938 | -1.0 | -1,512 | -2,309 | -649 | 160 (58.8) | 59.2 | -430 | -770 |
| stop5 | 272 | -4,841 | 4,852 | -1.0 | -1,657 | -3,184 | -1,084 | 133 (48.9) | 49.3 | -430 | -770 |
| stop7.5 | 272 | -3,911 | 3,911 | -1.0 | -477 | -3,434 | -844 | 101 (37.1) | 37.5 | -430 | -770 |
| stop10 | 272 | -2,621 | 2,621 | -1.0 | -477 | -2,144 | -449 | 77 (28.3) | 30.1 | -430 | -770 |
| stop12.5 | 272 | -761 | 2,619 | -0.3 | 1,093 | -1,854 | -829 | 58 (21.3) | 24.6 | -430 | -779 |
| stop15 | 272 | 1,274 | 1,979 | 0.6 | 1,138 | 136 | -564 | 45 (16.5) | 20.2 | -430 | -919 |
| stop20 | 272 | 3,934 | 1,455 | 2.7 | 2,028 | 1,906 | 851 | 28 (10.3) | 15.4 | -495 | -804 |
| stop30 | 272 | 3,739 | 1,967 | 1.9 | 1,718 | 2,021 | 2,451 | 16 (5.9) | 13.6 | -895 | -1,465 |
| stop45 | 271 | 4,608 | 2,047 | 2.3 | 2,128 | 2,481 | 3,221 | 8 (3.0) | 12.2 | -1,055 | -1,865 |
| stop60 | 270 | 3,693 | 2,517 | 1.5 | 1,888 | 1,806 | 2,781 | 6 (2.2) | 11.9 | -1,295 | -1,215 |
| stop90 | 268 | 3,838 | 2,792 | 1.4 | 3,182 | 655 | 2,176 | 3 (1.1) | 11.6 | -1,810 | -1,810 |
| stop120 | 268 | 7,003 | 2,415 | 2.9 | 3,182 | 3,820 | 4,061 | 1 (0.4) | 10.8 | -2,415 | -2,340 |
| stop150 (bare) | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 269 | -2,942 | 5,653 | -0.5 | -558 | -2,384 | 2,161 | 1 (0.4) | 32.0 | -3,005 | -2,930 |
| cancel30s | 248 | 5,605 | 3,005 | 1.9 | 2,750 | 2,855 | 3,986 | 1 (0.4) | 10.5 | -3,005 | -2,930 |
| chand4 | 268 | 3,258 | 4,198 | 0.8 | 1,807 | 1,450 | 2,821 | 1 (0.4) | 15.3 | -3,005 | -2,930 |
| cool5m | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| cut15m_75pt | 268 | 4,498 | 4,017 | 1.1 | 3,182 | 1,315 | 4,061 | 1 (0.4) | 11.2 | -3,005 | -2,930 |
| dcap1 | 267 | 6,338 | 3,019 | 2.1 | 3,182 | 3,155 | 4,061 | 1 (0.4) | 10.9 | -3,005 | -3,005 |
| imb10s_0.3 | 269 | 6,638 | 3,005 | 2.2 | 2,947 | 3,691 | 4,101 | 1 (0.4) | 11.9 | -3,005 | -2,930 |
| kmax2 | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| part5pt | 268 | 9,990 | 1,965 | 5.1 | 3,937 | 6,053 | 4,526 | 1 (0.4) | 11.2 | -1,965 | -1,890 |
| pull_scratch_p90 | 268 | 4,918 | 3,005 | 1.6 | 2,892 | 2,025 | 2,916 | 1 (0.4) | 14.6 | -3,005 | -2,930 |
| recov20pt_b2 | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| scr20_b0 | 268 | 6,433 | 3,005 | 2.1 | 3,422 | 3,010 | 3,716 | 1 (0.4) | 11.2 | -3,005 | -2,930 |
| spd37.5pt_60s | 269 | 6,753 | 2,104 | 3.2 | 2,313 | 4,440 | 4,061 | 0 (0.0) | 11.5 | -1,400 | -1,400 |
| step_f75_g75pt | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| struct4pt X | 269 | -1,957 | 4,471 | -0.4 | 52 | -2,009 | 1,716 | 1 (0.4) | 39.4 | -3,005 | -2,930 |
| stuck30m_best2 | 268 | 2,998 | 3,753 | 0.8 | 2,522 | 475 | 3,191 | 1 (0.4) | 13.4 | -3,005 | -2,930 |
| sup0.5_5s | 269 | 6,568 | 3,005 | 2.2 | 2,327 | 4,241 | 4,086 | 1 (0.4) | 17.1 | -3,005 | -2,930 |
| swing1pt X | 269 | -1,142 | 5,623 | -0.2 | 602 | -1,744 | 2,821 | 1 (0.4) | 26.4 | -3,005 | -2,930 |
| tinst50 | 268 | 7,908 | 3,005 | 2.6 | 3,367 | 4,540 | 4,696 | 1 (0.4) | 11.2 | -3,005 | -2,930 |
| trend0.25 | 258 | 6,931 | 3,019 | 2.3 | 3,522 | 3,409 | 3,836 | 1 (0.4) | 10.5 | -3,005 | -3,005 |
| ts15m | 268 | 6,013 | 3,005 | 2.0 | 2,882 | 3,130 | 3,991 | 1 (0.4) | 17.5 | -3,005 | -2,930 |
| tstep15m_25 | 268 | 3,368 | 3,687 | 0.9 | 3,067 | 300 | 2,621 | 1 (0.4) | 11.6 | -3,005 | -2,930 |
| vol2 | 165 | 3,891 | 1,377 | 2.8 | 1,824 | 2,067 | 1,130 | 0 (0.0) | 15.2 | -1,050 | -900 |
| xs1_uw15 | 269 | 4,658 | 1,472 | 3.2 | 2,897 | 1,761 | 1,211 | 0 (0.0) | 15.2 | -1,050 | -900 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 269 | -2,564 | 3,674 | -0.7 | -688 | -1,877 | 376 | 1 (0.4) | 48.3 | -2,747 | -2,672 |
| relay_L2 | 262 | -1,986 | 3,209 | -0.6 | -553 | -1,432 | 376 | 1 (0.4) | 48.9 | -2,747 | -2,747 |
| relay_L3 | 264 | -958 | 1,641 | -0.6 | -1,423 | 465 | 376 | 0 (0.0) | 48.9 | -925 | -850 |
| relay_T1 | 269 | -1,042 | 4,342 | -0.2 | 1,177 | -2,219 | 836 | 1 (0.4) | 33.5 | -3,005 | -2,930 |
| relay_T2 | 269 | -1,042 | 4,802 | -0.2 | 877 | -1,919 | 1,606 | 1 (0.4) | 39.4 | -3,005 | -2,930 |
| relay_LT | 261 | -2,756 | 3,664 | -0.8 | -1,123 | -1,633 | 436 | 1 (0.4) | 53.3 | -2,747 | -2,747 |
| relay_scr | 268 | 5,458 | 3,005 | 1.8 | 2,907 | 2,550 | 3,696 | 1 (0.4) | 11.9 | -3,005 | -2,930 |
| relay_spd | 269 | 6,753 | 2,104 | 3.2 | 2,313 | 4,440 | 4,061 | 0 (0.0) | 11.5 | -1,400 | -1,400 |
| relay_struct | 269 | -3,042 | 4,151 | -0.7 | -688 | -2,354 | 376 | 1 (0.4) | 48.3 | -3,005 | -2,930 |
| relay_part | 268 | 6,570 | 2,747 | 2.4 | 3,182 | 3,388 | 4,084 | 1 (0.4) | 10.8 | -2,747 | -2,672 |
| relay_xs | 269 | 5,078 | 3,066 | 1.7 | 3,417 | 1,661 | 2,746 | 1 (0.4) | 13.0 | -3,005 | -2,930 |
| relay_ts | 268 | 5,983 | 3,005 | 2.0 | 2,807 | 3,175 | 4,051 | 1 (0.4) | 13.4 | -3,005 | -2,930 |
| relay_cutat | 268 | 4,498 | 4,017 | 1.1 | 3,182 | 1,315 | 4,061 | 1 (0.4) | 11.2 | -3,005 | -2,930 |
| relay_stuck | 268 | 2,733 | 3,541 | 0.8 | 1,952 | 780 | 3,191 | 1 (0.4) | 14.9 | -3,005 | -2,930 |
| relay_recov | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| relay_tstep | 269 | 1,858 | 4,069 | 0.5 | 1,822 | 36 | 2,881 | 1 (0.4) | 14.1 | -3,005 | -2,930 |
| relay_imb | 269 | 6,638 | 3,005 | 2.2 | 2,947 | 3,691 | 4,101 | 1 (0.4) | 11.9 | -3,005 | -2,930 |
| relay_sup2 | 268 | 5,073 | 3,005 | 1.7 | 1,827 | 3,245 | 4,276 | 1 (0.4) | 15.7 | -3,005 | -2,930 |
| relay_cool | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| relay_kmax | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 1 (0.4) | 10.8 | -3,005 | -2,930 |
| relay_dcap | 267 | 6,338 | 3,019 | 2.1 | 3,182 | 3,155 | 4,061 | 1 (0.4) | 10.9 | -3,005 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 268 | 6,413 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 0.4 | -3,005 | -2,930 | 0.05 (6,413 / -1,228 / 2,515) |
| bell | 266 | 5,133 | 6,686 | 0.8 | -753 | 5,885 | 5,036 | 0.8 | -4,170 | -4,095 | 0.05 (5,133 / -224 / 4,499) |
| best_single:part5pt | 268 | 9,990 | 1,965 | 5.1 | 3,937 | 6,053 | 4,526 | 0.4 | -1,965 | -1,890 | 0.05 (9,990 / 2,937 / 5,562) |
| stack_b60:part5pt+spd37.5pt_30s+trend0.25 | 259 | 9,881 | 942 | 10.5 | 3,545 | 6,337 | 4,301 | 0.0 | -925 | -925 | 0.05 (9,881 / 2,218 / 4,348) |
| stack_bell:part5pt+ts30m+spd37.5pt_30s+sup0.5_5s | 270 | 8,801 | 925 | 9.5 | 2,163 | 6,638 | 4,199 | 0.0 | -925 | -850 | 0.05 (8,801 / 2,774 / 5,221) |
| foldApick:pull_scratch_p90 | 268 | 4,918 | 3,005 | 1.6 | 2,892 | 2,025 | 2,916 | 0.4 | -3,005 | -2,930 | 0.05 (4,918 / -812 / 3,702) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 2.1 -> part5pt 5.1 -> spd37.5pt_30s 9.1 -> trend0.25 10.5

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell -1000000000.0 -> part5pt 3.0 -> ts30m 4.8 -> spd37.5pt_30s 6.3 -> sup0.5_5s 9.5


---

## IR_AS03 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD -0.1 ($-720 / DD $7,561) vs bell -0.0 ($-345 / DD $7,994); best time exit alone by income/DD = tx90m (0.2). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix30m = -0.2 (income $-1,775, DD $7,601) does not beat the bare 60-min row (-0.1) and the bell row (-0.0).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $6,970, DD $2,835, income/DD 2.5, largest loss $-1,750, worst day $-1,750; fold-A-only pick = part5pt (fold B $2,980).
**Best stack:** part5pt+cut15m_75pt+tx90m -> income $8,683, max DD $1,750, income/DD 5.0, fold A $4,703, fold B $3,980, L6M $813, stop-outs 0.4 per 100, largest loss $-1,750, worst day $-1,750, date-shift luck p 0.05 (real 8,683 vs shifted median 2,276 / max 8,151).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, DCAP, IMB, KMAX, PULL, SCR, STRUCT, STUCK, SUP, SWING, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. cut15m_75pt: CUTAT (relay key cutat): one check at the first second after 15 min in the trade: open P&L <= -75 pt -> market exit
3. tx90m: TIME EXIT 90 min

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 284 | -345 | 7,994 | -0.0 | 2,260 | -2,605 | -2,474 | 2 (0.7) | 7.4 | -3,030 | -3,030 |
| + part5pt | 284 | 8,173 | 2,587 | 3.2 | 4,943 | 3,230 | 568 | 2 (0.7) | 7.4 | -1,750 | -1,750 |
| + cut15m_75pt | 284 | 8,770 | 1,990 | 4.4 | 4,943 | 3,828 | 1,166 | 1 (0.4) | 7.4 | -1,750 | -1,750 |
| + tx90m | 284 | 8,683 | 1,750 | 5.0 | 4,703 | 3,980 | 813 | 1 (0.4) | 9.9 | -1,750 | -1,750 |


Vector: irm/IRM_vec_IR_AS03_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_AS03 detail tables

## IR_AS03 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| hold to bell (no time exit) | 284 | -345 | 7,994 | -0.0 | 2,260 | -2,605 | -2,474 | 2 (0.7) | 7.4 | -3,030 | -3,030 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 284 | -4,895 | 8,206 | -0.6 | -215 | -4,680 | -2,809 | 1 (0.4) | 25.0 | -3,030 | -3,030 |
| tx10m | 284 | -4,050 | 8,524 | -0.5 | 715 | -4,765 | -3,659 | 1 (0.4) | 19.4 | -3,030 | -3,030 |
| tx15m | 284 | -3,795 | 8,578 | -0.4 | 465 | -4,260 | -3,979 | 1 (0.4) | 18.7 | -3,030 | -3,030 |
| tx30m | 284 | -3,540 | 8,371 | -0.4 | 940 | -4,480 | -4,134 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| tx45m | 284 | -1,435 | 8,181 | -0.2 | 1,520 | -2,955 | -2,819 | 1 (0.4) | 13.4 | -3,030 | -3,030 |
| tx60m (bare) | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| tx90m | 284 | 1,200 | 6,309 | 0.2 | 2,730 | -1,530 | -2,829 | 1 (0.4) | 9.9 | -3,030 | -3,030 |
| bell (none) | 284 | -345 | 7,994 | -0.0 | 2,260 | -2,605 | -2,474 | 2 (0.7) | 7.4 | -3,030 | -3,030 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 284 | -5,455 | 8,146 | -0.7 | -1,120 | -4,335 | -2,624 | 1 (0.4) | 26.4 | -3,030 | -3,030 | 85 | -16,111 | -11,376 |
| pull_mkt_p90 | 284 | -5,835 | 8,803 | -0.7 | -380 | -5,455 | -4,309 | 1 (0.4) | 22.2 | -3,030 | -3,030 | 69 | -17,654 | -12,539 |
| pull_mkt_p95 | 284 | -3,865 | 8,461 | -0.5 | 25 | -3,890 | -3,724 | 1 (0.4) | 21.8 | -3,030 | -3,030 | 67 | -15,834 | -12,689 |
| pull_mkt_fix2m | 284 | -5,665 | 7,161 | -0.8 | -755 | -4,910 | -3,809 | 1 (0.4) | 35.6 | -3,030 | -3,030 | 140 | -13,318 | -8,373 |
| pull_mkt_fix5m | 284 | -5,000 | 8,276 | -0.6 | -250 | -4,750 | -2,809 | 1 (0.4) | 25.0 | -3,030 | -3,030 | 96 | -15,705 | -11,425 |
| pull_mkt_fix10m | 284 | -4,040 | 8,514 | -0.5 | 715 | -4,755 | -3,659 | 1 (0.4) | 19.4 | -3,030 | -3,030 | 65 | -16,200 | -12,880 |
| pull_mkt_fix15m | 284 | -3,830 | 8,578 | -0.4 | 460 | -4,290 | -3,979 | 1 (0.4) | 18.7 | -3,030 | -3,030 | 58 | -16,516 | -13,406 |
| pull_mkt_fix30m | 284 | -3,520 | 8,351 | -0.4 | 940 | -4,460 | -4,139 | 1 (0.4) | 15.5 | -3,030 | -3,030 | 44 | -17,218 | -14,418 |
| pull_scratch_p75 | 284 | -6,180 | 9,326 | -0.7 | -650 | -5,530 | -3,889 | 1 (0.4) | 19.0 | -3,030 | -3,030 | 63 | -15,735 | -11,190 |
| pull_scratch_p90 | 284 | -5,730 | 9,058 | -0.6 | -425 | -5,305 | -5,174 | 1 (0.4) | 16.9 | -3,030 | -3,030 | 50 | -15,287 | -11,247 |
| pull_scratch_p95 | 284 | -2,430 | 7,336 | -0.3 | -60 | -2,370 | -3,754 | 1 (0.4) | 15.1 | -3,030 | -3,030 | 39 | -9,879 | -9,089 |
| pull_scratch_fix2m | 284 | -6,835 | 8,476 | -0.8 | -1,810 | -5,025 | -3,554 | 1 (0.4) | 22.2 | -3,030 | -3,030 | 102 | -14,304 | -8,589 |
| pull_scratch_fix5m | 284 | -4,000 | 8,536 | -0.5 | 750 | -4,750 | -3,789 | 1 (0.4) | 15.8 | -3,030 | -3,030 | 69 | -14,574 | -13,139 |
| pull_scratch_fix10m | 284 | -4,520 | 9,201 | -0.5 | 1,150 | -5,670 | -3,814 | 1 (0.4) | 14.1 | -3,030 | -3,030 | 49 | -15,607 | -12,967 |
| pull_scratch_fix15m | 284 | -3,735 | 8,523 | -0.4 | 885 | -4,620 | -4,639 | 1 (0.4) | 12.7 | -3,030 | -3,030 | 40 | -15,339 | -12,324 |
| pull_scratch_fix30m | 284 | -1,775 | 7,601 | -0.2 | 1,015 | -2,790 | -4,019 | 1 (0.4) | 10.9 | -3,030 | -3,030 | 22 | -12,136 | -11,971 |
| pull_uw_p75 | 284 | -5,295 | 8,144 | -0.7 | -970 | -4,325 | -2,624 | 1 (0.4) | 28.9 | -3,030 | -3,030 | 78 | -16,438 | -11,863 |
| pull_uw_p90 | 284 | -5,775 | 8,803 | -0.7 | -320 | -5,455 | -4,309 | 1 (0.4) | 24.3 | -3,030 | -3,030 | 65 | -17,895 | -12,840 |
| pull_uw_p95 | 284 | -3,825 | 8,461 | -0.5 | 65 | -3,890 | -3,724 | 1 (0.4) | 23.9 | -3,030 | -3,030 | 64 | -16,020 | -12,915 |
| pull_uw_fix2m | 284 | -5,005 | 7,156 | -0.7 | -460 | -4,545 | -3,814 | 1 (0.4) | 38.4 | -3,030 | -3,030 | 108 | -15,063 | -10,778 |
| pull_uw_fix5m | 284 | -4,145 | 8,316 | -0.5 | 520 | -4,665 | -2,809 | 1 (0.4) | 26.4 | -3,030 | -3,030 | 73 | -16,578 | -13,153 |
| pull_uw_fix10m | 284 | -3,650 | 8,514 | -0.4 | 1,050 | -4,700 | -3,659 | 1 (0.4) | 20.4 | -3,030 | -3,030 | 54 | -16,636 | -13,706 |
| pull_uw_fix15m | 284 | -3,515 | 8,578 | -0.4 | 775 | -4,290 | -3,979 | 1 (0.4) | 19.0 | -3,030 | -3,030 | 50 | -16,762 | -13,967 |
| pull_uw_fix30m | 284 | -3,415 | 8,351 | -0.4 | 1,045 | -4,460 | -4,139 | 1 (0.4) | 15.5 | -3,030 | -3,030 | 41 | -17,338 | -14,643 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 284 | -1,670 | 3,196 | -0.5 | 75 | -1,745 | -99 | 147 (51.8) | 51.8 | -520 | -520 |
| stop5 | 284 | -1,955 | 3,886 | -0.5 | 100 | -2,055 | -159 | 118 (41.5) | 41.9 | -520 | -520 |
| stop7.5 | 284 | -2,415 | 4,928 | -0.5 | 305 | -2,720 | -184 | 96 (33.8) | 34.2 | -520 | -520 |
| stop10 | 284 | -3,185 | 5,778 | -0.6 | -200 | -2,985 | -119 | 82 (28.9) | 29.6 | -520 | -520 |
| stop12.5 | 284 | -3,655 | 6,578 | -0.6 | -545 | -3,110 | -49 | 71 (25.0) | 25.7 | -520 | -600 |
| stop15 | 284 | -3,915 | 6,658 | -0.6 | -805 | -3,110 | -569 | 63 (22.2) | 23.2 | -520 | -680 |
| stop20 | 284 | -3,520 | 6,162 | -0.6 | -1,080 | -2,440 | -14 | 47 (16.5) | 19.4 | -520 | -885 |
| stop30 | 284 | -3,595 | 7,248 | -0.5 | 780 | -4,375 | -509 | 32 (11.3) | 15.1 | -635 | -1,220 |
| stop45 | 284 | -2,585 | 6,255 | -0.4 | 790 | -3,375 | -299 | 15 (5.3) | 12.7 | -930 | -930 |
| stop60 | 284 | -1,995 | 7,124 | -0.3 | 185 | -2,180 | 236 | 8 (2.8) | 12.0 | -1,225 | -1,225 |
| stop90 | 284 | -4,040 | 10,784 | -0.4 | 1,800 | -5,840 | -1,589 | 6 (2.1) | 11.6 | -1,850 | -1,850 |
| stop120 | 284 | -2,465 | 9,209 | -0.3 | 1,800 | -4,265 | -3,174 | 3 (1.1) | 10.9 | -2,450 | -2,450 |
| stop150 (bare) | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 284 | -4,405 | 7,596 | -0.6 | -120 | -4,285 | -3,404 | 1 (0.4) | 26.4 | -3,030 | -3,030 |
| cancel3s X | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| chand4 X | 284 | -2,625 | 7,711 | -0.3 | 1,235 | -3,860 | -3,129 | 1 (0.4) | 14.1 | -3,030 | -3,030 |
| cool5m X | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| cut15m_75pt X | 284 | 35 | 6,806 | 0.0 | 1,800 | -1,765 | -3,199 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| dcap1 X | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| imb5s_0.4 X | 284 | -2,575 | 8,031 | -0.3 | 1,815 | -4,390 | -3,304 | 1 (0.4) | 13.7 | -3,030 | -3,030 |
| kmax1 X | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| part5pt X | 284 | 6,970 | 2,835 | 2.5 | 3,990 | 2,980 | -254 | 1 (0.4) | 10.9 | -1,750 | -1,750 |
| pull_scratch_fix30m X | 284 | -1,775 | 7,601 | -0.2 | 1,015 | -2,790 | -4,019 | 1 (0.4) | 10.9 | -3,030 | -3,030 |
| recov20pt_b2 X | 284 | -325 | 7,561 | -0.0 | 1,800 | -2,125 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| scr60_b0 X | 284 | -965 | 7,714 | -0.1 | 1,805 | -2,770 | -3,954 | 1 (0.4) | 11.6 | -3,030 | -3,030 |
| spd25pt_60s X | 284 | -60 | 5,407 | -0.0 | 1,340 | -1,400 | 516 | 0 (0.0) | 13.0 | -1,615 | -2,215 |
| step_f75_g5pt X | 284 | 1,340 | 5,161 | 0.3 | 1,985 | -645 | -2,229 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| struct4pt X | 284 | -8,650 | 11,113 | -0.8 | 510 | -9,160 | -6,314 | 1 (0.4) | 29.9 | -3,030 | -3,030 |
| stuck30m_best2 X | 284 | -3,095 | 8,219 | -0.4 | 920 | -4,015 | -5,089 | 1 (0.4) | 12.7 | -3,030 | -3,030 |
| sup0.4_3s X | 284 | -2,390 | 8,529 | -0.3 | 1,770 | -4,160 | -4,289 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| swing1pt X | 284 | -4,250 | 7,956 | -0.5 | 160 | -4,410 | -3,824 | 1 (0.4) | 21.8 | -3,030 | -3,030 |
| tinst25 X | 284 | 145 | 7,436 | 0.0 | 2,055 | -1,910 | -3,484 | 1 (0.4) | 13.0 | -3,030 | -3,030 |
| trend1 X | 241 | -2,716 | 8,087 | -0.3 | 427 | -3,143 | -4,480 | 1 (0.4) | 11.2 | -3,030 | -3,030 |
| ts10m X | 284 | -455 | 7,826 | -0.1 | 1,455 | -1,910 | -4,269 | 1 (0.4) | 19.7 | -3,030 | -3,030 |
| tstep15m_25 X | 284 | -1,730 | 8,331 | -0.2 | 1,830 | -3,560 | -2,539 | 1 (0.4) | 11.3 | -3,030 | -3,030 |
| vol2 X | 177 | -582 | 6,085 | -0.1 | 2,572 | -3,153 | -5,021 | 1 (0.6) | 11.9 | -3,030 | -3,030 |
| xs2_uw5 X | 284 | -2,570 | 7,111 | -0.4 | 1,140 | -3,710 | -4,274 | 1 (0.4) | 13.4 | -3,030 | -3,030 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 284 | -7,747 | 9,755 | -0.8 | -15 | -7,732 | -4,594 | 1 (0.4) | 36.3 | -2,212 | -2,212 |
| relay_L2 | 284 | -6,910 | 8,327 | -0.8 | 75 | -6,985 | -4,377 | 1 (0.4) | 37.3 | -2,212 | -2,212 |
| relay_L3 | 284 | -6,700 | 8,037 | -0.8 | -155 | -6,545 | -2,059 | 0 (0.0) | 38.7 | -1,025 | -1,070 |
| relay_T1 | 284 | -4,335 | 7,696 | -0.6 | 285 | -4,620 | -3,224 | 1 (0.4) | 33.5 | -3,030 | -3,030 |
| relay_T2 | 284 | -5,835 | 7,936 | -0.7 | 85 | -5,920 | -4,004 | 1 (0.4) | 38.4 | -3,030 | -3,030 |
| relay_LT | 284 | -9,225 | 10,212 | -0.9 | -365 | -8,860 | -3,277 | 1 (0.4) | 48.6 | -2,212 | -2,212 |
| relay_scr | 284 | -2,510 | 8,864 | -0.3 | 1,410 | -3,920 | -3,954 | 1 (0.4) | 12.0 | -3,030 | -3,030 |
| relay_spd | 284 | -595 | 5,622 | -0.1 | 960 | -1,555 | -79 | 0 (0.0) | 12.0 | -2,240 | -2,165 |
| relay_struct | 284 | -9,350 | 11,358 | -0.8 | -15 | -9,335 | -6,184 | 1 (0.4) | 36.3 | -3,030 | -3,030 |
| relay_part | 284 | 813 | 5,644 | 0.1 | 1,730 | -917 | -2,009 | 1 (0.4) | 10.6 | -2,212 | -2,212 |
| relay_xs | 284 | -2,450 | 5,807 | -0.4 | 1,825 | -4,275 | -3,429 | 1 (0.4) | 14.8 | -3,030 | -3,030 |
| relay_ts | 284 | -1,630 | 7,656 | -0.2 | 1,315 | -2,945 | -4,099 | 1 (0.4) | 13.7 | -3,030 | -3,030 |
| relay_cutat | 284 | 35 | 6,806 | 0.0 | 1,800 | -1,765 | -3,199 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| relay_stuck | 284 | -3,415 | 8,351 | -0.4 | 1,045 | -4,460 | -4,139 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| relay_recov | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| relay_tstep | 284 | -2,465 | 9,071 | -0.3 | 1,365 | -3,830 | -3,954 | 1 (0.4) | 14.4 | -3,030 | -3,030 |
| relay_imb | 284 | -6,335 | 10,065 | -0.6 | 165 | -6,500 | -4,354 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| relay_sup2 | 284 | -2,390 | 8,529 | -0.3 | 1,770 | -4,160 | -4,289 | 1 (0.4) | 15.5 | -3,030 | -3,030 |
| relay_cool | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| relay_kmax | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |
| relay_dcap | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 1 (0.4) | 10.6 | -3,030 | -3,030 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 0.4 | -3,030 | -3,030 | 0.33 (-720 / -2,916 / 6,718) |
| bell | 284 | -345 | 7,994 | -0.0 | 2,260 | -2,605 | -2,474 | 0.7 | -3,030 | -3,030 | 0.29 (-345 / -2,340 / 6,132) |
| stack_b60: | 284 | -720 | 7,561 | -0.1 | 1,800 | -2,520 | -3,954 | 0.4 | -3,030 | -3,030 | 0.33 (-720 / -2,916 / 6,718) |
| stack_bell:part5pt+cut15m_75pt+tx90m | 284 | 8,683 | 1,750 | 5.0 | 4,703 | 3,980 | 813 | 0.4 | -1,750 | -1,750 | 0.05 (8,683 / 2,276 / 8,151) |
| foldApick:part5pt | 284 | 6,970 | 2,835 | 2.5 | 3,990 | 2,980 | -254 | 0.4 | -1,750 | -1,750 | 0.10 (6,970 / 2,148 / 10,143) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 -1000000000.0

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell -1000000000.0 -> part5pt 3.2 -> cut15m_75pt 4.4 -> tx90m 5.0


---

## IR_LO07 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.8 ($19,317 / DD $10,653) vs bell 2.4 ($20,116 / DD $8,336); best time exit alone by income/DD = tx_none (2.4). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 2.1 (income $20,031, DD $9,436) does not beat the bare 60-min row (1.8) and the bell row (2.4).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $60,839, DD $2,095, income/DD 29.0, largest loss $-1,545, worst day $-1,350; fold-A-only pick = part5pt (fold B $43,952).
**Best stack:** part5pt+stop60+imb5s_0.4 -> income $57,287, max DD $1,549, income/DD 37.0, fold A $17,825, fold B $39,462, L6M $14,008, stop-outs 2.4 per 100, largest loss $-692, worst day $-961, date-shift luck p 0.05 (real 57,287 vs shifted median 21,771 / max 32,073).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STEP, STRUCT, STUCK, SUP, SWING, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. stop60: STOP: resting stop at 60 pt (was 150)
3. imb5s_0.4: IMB (relay key imb, L2-only): under water and the 10-level imbalance has been against the trade by >= 0.40 in each of the last 5 seconds -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 1915 | 20,116 | 8,336 | 2.4 | -4,129 | 24,245 | 9,701 | 8 (0.4) | 10.0 | -3,010 | -3,539 |
| + part5pt | 1915 | 64,534 | 2,913 | 22.2 | 19,941 | 44,592 | 16,231 | 8 (0.4) | 10.2 | -1,577 | -1,787 |
| + stop60 | 1984 | 62,545 | 1,850 | 33.8 | 21,870 | 40,675 | 14,930 | 60 (3.0) | 11.2 | -692 | -961 |
| + imb5s_0.4 | 1997 | 57,287 | 1,549 | 37.0 | 17,825 | 39,462 | 14,008 | 47 (2.4) | 13.4 | -692 | -961 |


Vector: irm/IRM_vec_IR_LO07_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_LO07 detail tables

## IR_LO07 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 2011 | 19,317 | 10,653 | 1.8 | -5,248 | 24,564 | 9,718 | 1 (0.0) | 13.2 | -3,005 | -2,779 |
| hold to bell (no time exit) | 1915 | 20,116 | 8,336 | 2.4 | -4,129 | 24,245 | 9,701 | 8 (0.4) | 10.0 | -3,010 | -3,539 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 2171 | -8,568 | 11,376 | -0.8 | -8,095 | -473 | -2,276 | 0 (0.0) | 29.5 | -1,800 | -1,993 |
| tx10m | 2126 | -5,005 | 13,494 | -0.4 | -7,939 | 2,934 | 1,368 | 0 (0.0) | 22.9 | -1,905 | -1,643 |
| tx15m | 2096 | -3,335 | 12,898 | -0.3 | -8,337 | 5,003 | 1,078 | 0 (0.0) | 19.8 | -2,430 | -2,355 |
| tx30m | 2054 | 11,874 | 12,546 | 0.9 | -6,682 | 18,556 | 7,643 | 0 (0.0) | 16.2 | -2,175 | -2,100 |
| tx45m | 2027 | 12,189 | 12,218 | 1.0 | -6,590 | 18,780 | 8,588 | 1 (0.0) | 14.4 | -3,005 | -2,779 |
| tx60m (bare) | 2011 | 19,317 | 10,653 | 1.8 | -5,248 | 24,564 | 9,718 | 1 (0.0) | 13.2 | -3,005 | -2,779 |
| tx90m | 1978 | 15,141 | 14,510 | 1.0 | -10,561 | 25,703 | 9,007 | 3 (0.2) | 12.2 | -3,010 | -3,005 |
| bell (none) | 1915 | 20,116 | 8,336 | 2.4 | -4,129 | 24,245 | 9,701 | 8 (0.4) | 10.0 | -3,010 | -3,539 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 2159 | -8,145 | 13,023 | -0.6 | -8,087 | -58 | -2,366 | 0 (0.0) | 28.4 | -1,415 | -1,679 | 622 | -112,715 | -78,733 |
| pull_mkt_p90 | 2095 | -1,760 | 12,284 | -0.1 | -7,873 | 6,113 | 2,288 | 0 (0.0) | 20.6 | -2,435 | -2,360 | 353 | -105,374 | -79,703 |
| pull_mkt_p95 | 2059 | 10,519 | 11,816 | 0.9 | -7,286 | 17,806 | 8,048 | 0 (0.0) | 16.9 | -2,515 | -2,214 | 250 | -90,430 | -78,747 |
| pull_mkt_fix2m | 2236 | -13,712 | 15,321 | -0.9 | -7,474 | -6,238 | -3,680 | 0 (0.0) | 38.7 | -1,165 | -1,509 | 1044 | -98,918 | -57,841 |
| pull_mkt_fix5m | 2171 | -8,428 | 11,281 | -0.7 | -8,080 | -348 | -2,226 | 0 (0.0) | 29.6 | -1,790 | -1,983 | 676 | -113,472 | -78,435 |
| pull_mkt_fix10m | 2126 | -5,220 | 13,734 | -0.4 | -7,949 | 2,729 | 1,408 | 0 (0.0) | 22.9 | -2,155 | -1,898 | 434 | -112,996 | -83,190 |
| pull_mkt_fix15m | 2096 | -3,250 | 12,783 | -0.3 | -8,252 | 5,003 | 1,078 | 0 (0.0) | 19.8 | -2,430 | -2,355 | 322 | -108,233 | -80,897 |
| pull_mkt_fix30m | 2054 | 11,929 | 12,556 | 1.0 | -6,687 | 18,616 | 7,698 | 0 (0.0) | 16.2 | -2,175 | -2,100 | 210 | -89,606 | -79,332 |
| pull_scratch_p75 | 2144 | -6,452 | 12,623 | -0.5 | -7,833 | 1,381 | 799 | 0 (0.0) | 19.6 | -1,830 | -1,839 | 408 | -106,360 | -78,365 |
| pull_scratch_p90 | 2075 | 772 | 15,577 | 0.0 | -10,980 | 11,752 | 6,378 | 0 (0.0) | 15.4 | -2,565 | -2,565 | 219 | -92,525 | -71,562 |
| pull_scratch_p95 | 2037 | 20,031 | 9,436 | 2.1 | -3,239 | 23,270 | 8,598 | 0 (0.0) | 13.6 | -2,565 | -2,565 | 143 | -59,677 | -57,763 |
| pull_scratch_fix2m | 2228 | -12,624 | 13,923 | -0.9 | -8,529 | -4,094 | -2,465 | 0 (0.0) | 25.7 | -1,230 | -1,794 | 737 | -94,562 | -55,435 |
| pull_scratch_fix5m | 2153 | -5,661 | 12,771 | -0.4 | -8,276 | 2,616 | 1,003 | 0 (0.0) | 19.7 | -1,825 | -1,905 | 440 | -105,055 | -78,760 |
| pull_scratch_fix10m | 2108 | -1,163 | 15,375 | -0.1 | -9,832 | 8,669 | 4,513 | 0 (0.0) | 17.0 | -2,215 | -1,915 | 283 | -100,060 | -79,482 |
| pull_scratch_fix15m | 2074 | 3,212 | 16,266 | 0.2 | -11,215 | 14,427 | 6,268 | 0 (0.0) | 14.4 | -2,565 | -2,565 | 191 | -92,964 | -74,766 |
| pull_scratch_fix30m | 2032 | 18,420 | 11,316 | 1.6 | -4,925 | 23,345 | 8,913 | 0 (0.0) | 12.8 | -2,835 | -2,609 | 104 | -61,743 | -58,299 |
| pull_uw_p75 | 2158 | -7,145 | 12,641 | -0.6 | -7,362 | 217 | -1,891 | 0 (0.0) | 28.9 | -1,415 | -1,679 | 567 | -115,494 | -82,286 |
| pull_uw_p90 | 2095 | -1,315 | 11,944 | -0.1 | -7,408 | 6,093 | 2,288 | 0 (0.0) | 20.9 | -2,435 | -2,360 | 338 | -106,056 | -80,755 |
| pull_uw_p95 | 2058 | 9,889 | 12,701 | 0.8 | -7,986 | 17,876 | 8,048 | 0 (0.0) | 17.4 | -2,515 | -2,214 | 239 | -91,237 | -78,963 |
| pull_uw_fix2m | 2233 | -14,533 | 15,769 | -0.9 | -7,739 | -6,794 | -4,490 | 0 (0.0) | 40.8 | -1,165 | -1,509 | 883 | -111,184 | -68,218 |
| pull_uw_fix5m | 2166 | -8,788 | 11,931 | -0.7 | -8,211 | -578 | -2,206 | 0 (0.0) | 30.2 | -1,790 | -1,983 | 603 | -118,209 | -82,686 |
| pull_uw_fix10m | 2124 | -4,575 | 13,350 | -0.3 | -7,479 | 2,904 | 1,468 | 0 (0.0) | 22.9 | -2,155 | -1,884 | 398 | -115,066 | -85,686 |
| pull_uw_fix15m | 2096 | -2,635 | 12,448 | -0.2 | -7,782 | 5,148 | 1,078 | 0 (0.0) | 19.8 | -2,430 | -2,355 | 307 | -108,746 | -81,874 |
| pull_uw_fix30m | 2054 | 12,234 | 12,381 | 1.0 | -6,517 | 18,751 | 7,698 | 0 (0.0) | 16.1 | -2,175 | -2,100 | 201 | -89,723 | -79,679 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 2246 | -13,021 | 13,181 | -1.0 | -8,108 | -4,912 | -3,360 | 1257 (56.0) | 56.5 | -225 | -599 |
| stop5 | 2236 | -11,752 | 11,956 | -1.0 | -5,110 | -6,642 | -4,015 | 963 (43.1) | 44.3 | -225 | -764 |
| stop7.5 | 2216 | -14,300 | 14,835 | -1.0 | -6,467 | -7,833 | -5,855 | 747 (33.7) | 36.0 | -230 | -949 |
| stop10 | 2203 | -17,233 | 17,705 | -1.0 | -8,959 | -8,274 | -5,385 | 617 (28.0) | 30.7 | -245 | -958 |
| stop12.5 | 2185 | -15,285 | 16,511 | -0.9 | -8,416 | -6,870 | -4,840 | 508 (23.2) | 26.5 | -315 | -1,149 |
| stop15 | 2171 | -17,548 | 18,695 | -0.9 | -11,587 | -5,960 | -3,970 | 431 (19.9) | 24.1 | -390 | -1,074 |
| stop20 | 2137 | -19,538 | 20,608 | -0.9 | -11,780 | -7,758 | -3,931 | 326 (15.3) | 20.7 | -440 | -1,319 |
| stop30 | 2089 | -13,931 | 18,022 | -0.8 | -12,470 | -1,461 | -4,156 | 189 (9.0) | 16.7 | -645 | -1,639 |
| stop45 | 2047 | 4,468 | 13,476 | 0.3 | -8,474 | 12,942 | 6,233 | 83 (4.1) | 14.1 | -925 | -1,735 |
| stop60 | 2028 | 13,304 | 10,308 | 1.3 | -5,591 | 18,896 | 8,108 | 43 (2.1) | 13.4 | -1,210 | -2,034 |
| stop90 | 2020 | 17,363 | 11,219 | 1.5 | -5,092 | 22,455 | 10,733 | 17 (0.8) | 13.1 | -1,810 | -2,344 |
| stop120 | 2013 | 16,572 | 11,123 | 1.5 | -5,798 | 22,370 | 10,318 | 6 (0.3) | 13.2 | -2,410 | -2,405 |
| stop150 (bare) | 2011 | 19,317 | 10,653 | 1.8 | -5,248 | 24,564 | 9,718 | 1 (0.0) | 13.2 | -3,005 | -2,779 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 2192 | -9,719 | 12,433 | -0.8 | -8,848 | -871 | -1,741 | 0 (0.0) | 29.8 | -1,250 | -1,653 |
| cancel10s X | 1423 | 17,648 | 5,960 | 3.0 | -3,128 | 20,776 | 5,684 | 1 (0.1) | 12.5 | -3,005 | -2,930 |
| chand4 X | 2105 | 5,292 | 11,681 | 0.5 | -1,061 | 6,353 | 6,403 | 0 (0.0) | 17.1 | -2,355 | -2,794 |
| cool5m X | 2010 | 19,242 | 10,653 | 1.8 | -5,248 | 24,489 | 9,643 | 1 (0.0) | 13.2 | -3,005 | -2,855 |
| cut15m_75pt X | 2016 | 20,638 | 10,769 | 1.9 | -5,057 | 25,694 | 10,848 | 0 (0.0) | 13.1 | -2,430 | -2,359 |
| dcap1 X | 2010 | 19,242 | 10,653 | 1.8 | -5,248 | 24,489 | 9,643 | 1 (0.0) | 13.2 | -3,005 | -2,855 |
| imb5s_0.4 X | 2021 | 16,088 | 11,313 | 1.4 | -7,696 | 23,785 | 8,553 | 1 (0.0) | 14.7 | -3,005 | -2,779 |
| kmax2 X | 2009 | 19,426 | 10,653 | 1.8 | -5,248 | 24,674 | 9,718 | 1 (0.0) | 13.1 | -3,005 | -2,779 |
| part5pt | 2011 | 60,839 | 2,095 | 29.0 | 16,887 | 43,952 | 16,158 | 1 (0.0) | 13.3 | -1,545 | -1,350 |
| pull_scratch_p95 X | 2037 | 20,031 | 9,436 | 2.1 | -3,239 | 23,270 | 8,598 | 0 (0.0) | 13.6 | -2,565 | -2,565 |
| recov45pt_b2 X | 2011 | 19,317 | 10,653 | 1.8 | -5,248 | 24,564 | 9,718 | 1 (0.0) | 13.2 | -3,005 | -2,779 |
| scr60_b15 X | 2014 | 18,622 | 8,967 | 2.1 | -3,977 | 22,599 | 9,363 | 1 (0.0) | 13.5 | -3,005 | -2,779 |
| spd37.5pt_60s X | 2015 | 16,867 | 10,273 | 1.6 | -4,868 | 21,735 | 7,768 | 0 (0.0) | 13.3 | -2,325 | -2,359 |
| step_f75_g75pt X | 2012 | 20,232 | 10,000 | 2.0 | -3,993 | 24,224 | 9,378 | 1 (0.0) | 13.2 | -3,005 | -2,779 |
| struct4pt X | 2169 | 172 | 9,392 | 0.0 | -7,911 | 8,083 | 664 | 0 (0.0) | 25.4 | -1,400 | -1,263 |
| stuck30m_best2 X | 2037 | 19,091 | 10,963 | 1.7 | -6,824 | 25,915 | 8,978 | 0 (0.0) | 14.4 | -2,565 | -2,565 |
| sup0.3_3s X | 2015 | 20,037 | 10,737 | 1.9 | -4,827 | 24,865 | 9,718 | 1 (0.0) | 13.5 | -3,005 | -2,779 |
| swing1pt X | 2141 | -11,162 | 15,717 | -0.7 | -9,968 | -1,195 | -847 | 0 (0.0) | 24.7 | -1,855 | -1,935 |
| tinst50 X | 1996 | 30,454 | 9,085 | 3.4 | -15 | 30,469 | 11,308 | 1 (0.1) | 13.5 | -3,005 | -2,819 |
| trend0.25 X | 1505 | 18,546 | 5,755 | 3.2 | -1,697 | 20,243 | 6,249 | 1 (0.1) | 13.3 | -3,005 | -2,779 |
| ts15m X | 2021 | 20,703 | 8,257 | 2.5 | -2,411 | 23,115 | 8,818 | 1 (0.0) | 16.2 | -3,005 | -2,779 |
| tstep15m_25 X | 2017 | 13,423 | 13,434 | 1.0 | -8,962 | 22,385 | 9,883 | 0 (0.0) | 13.2 | -2,430 | -2,355 |
| vol2 X | 1524 | 564 | 12,486 | 0.0 | -8,506 | 9,070 | 4,907 | 0 (0.0) | 15.7 | -2,565 | -2,565 |
| xs2_uw15 X | 2074 | 9,932 | 9,365 | 1.1 | -5,231 | 15,163 | 3,123 | 0 (0.0) | 15.8 | -1,680 | -2,019 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 2181 | -3,294 | 8,472 | -0.4 | -7,014 | 3,721 | -84 | 0 (0.0) | 30.4 | -1,227 | -1,156 |
| relay_L2 | 1934 | -2,503 | 6,387 | -0.4 | -5,677 | 3,174 | -1,135 | 0 (0.0) | 30.7 | -1,032 | -790 |
| relay_L3 | 1931 | -1,974 | 5,916 | -0.3 | -5,033 | 3,059 | -1,100 | 0 (0.0) | 30.9 | -1,032 | -790 |
| relay_T1 | 2105 | 757 | 10,016 | 0.1 | -4,678 | 5,435 | 1,454 | 0 (0.0) | 34.2 | -1,840 | -1,715 |
| relay_T2 | 2170 | -8,958 | 13,955 | -0.6 | -6,345 | -2,612 | -1,636 | 0 (0.0) | 38.8 | -1,550 | -1,524 |
| relay_LT | 1750 | 885 | 6,135 | 0.1 | -4,237 | 5,122 | -2,218 | 0 (0.0) | 43.0 | -1,175 | -1,180 |
| relay_scr | 2014 | 18,622 | 8,967 | 2.1 | -3,977 | 22,599 | 9,363 | 1 (0.0) | 13.5 | -3,005 | -2,779 |
| relay_spd | 2015 | 16,867 | 10,273 | 1.6 | -4,868 | 21,735 | 7,768 | 0 (0.0) | 13.3 | -2,325 | -2,359 |
| relay_struct | 2181 | -3,666 | 8,472 | -0.4 | -7,014 | 3,348 | -456 | 0 (0.0) | 30.4 | -1,425 | -1,354 |
| relay_part | 2011 | 19,884 | 10,989 | 1.8 | -5,263 | 25,147 | 9,405 | 1 (0.0) | 13.2 | -2,000 | -1,949 |
| relay_xs | 2091 | 2,700 | 8,723 | 0.3 | -5,410 | 8,109 | 529 | 0 (0.0) | 17.8 | -1,710 | -1,619 |
| relay_ts | 2015 | 20,932 | 9,292 | 2.3 | -3,012 | 23,944 | 9,643 | 1 (0.0) | 14.6 | -3,005 | -2,779 |
| relay_cutat | 2016 | 20,638 | 10,769 | 1.9 | -5,057 | 25,694 | 10,848 | 0 (0.0) | 13.1 | -2,430 | -2,359 |
| relay_stuck | 2054 | 12,234 | 12,381 | 1.0 | -6,517 | 18,751 | 7,698 | 0 (0.0) | 16.1 | -2,175 | -2,100 |
| relay_recov | 2013 | 18,557 | 11,133 | 1.7 | -5,728 | 24,285 | 9,718 | 1 (0.0) | 13.2 | -3,005 | -2,779 |
| relay_tstep | 2042 | 10,867 | 13,729 | 0.8 | -8,689 | 19,556 | 8,178 | 0 (0.0) | 15.2 | -2,255 | -2,180 |
| relay_imb | 2029 | 17,155 | 12,687 | 1.4 | -7,745 | 24,900 | 9,298 | 1 (0.0) | 15.2 | -3,005 | -2,779 |
| relay_sup2 | 2023 | 16,684 | 12,447 | 1.3 | -7,732 | 24,415 | 8,433 | 1 (0.0) | 14.6 | -3,005 | -2,779 |
| relay_cool | 2010 | 19,242 | 10,653 | 1.8 | -5,248 | 24,489 | 9,643 | 1 (0.0) | 13.2 | -3,005 | -2,855 |
| relay_kmax | 2009 | 19,426 | 10,653 | 1.8 | -5,248 | 24,674 | 9,718 | 1 (0.0) | 13.1 | -3,005 | -2,779 |
| relay_dcap | 2010 | 19,242 | 10,653 | 1.8 | -5,248 | 24,489 | 9,643 | 1 (0.0) | 13.2 | -3,005 | -2,855 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 2011 | 19,317 | 10,653 | 1.8 | -5,248 | 24,564 | 9,718 | 0.0 | -3,005 | -2,779 | 0.05 (19,317 / -7,729 / 4,698) |
| bell | 1915 | 20,116 | 8,336 | 2.4 | -4,129 | 24,245 | 9,701 | 0.4 | -3,010 | -3,539 | 0.05 (20,116 / -8,146 / 11,969) |
| best_single:part5pt | 2011 | 60,839 | 2,095 | 29.0 | 16,887 | 43,952 | 16,158 | 0.0 | -1,545 | -1,350 | 0.05 (60,839 / 21,900 / 34,556) |
| stack_b60:part5pt+pull_scratch_fix30m+tx45m+recov20pt_b2 | 2043 | 55,692 | 1,643 | 33.9 | 15,474 | 40,218 | 15,370 | 0.0 | -1,235 | -1,235 | 0.05 (55,692 / 19,406 / 33,642) |
| stack_bell:part5pt+stop60+imb5s_0.4 | 1997 | 57,287 | 1,549 | 37.0 | 17,825 | 39,462 | 14,008 | 2.4 | -692 | -961 | 0.05 (57,287 / 21,771 / 32,073) |
| foldApick:part5pt | 2011 | 60,839 | 2,095 | 29.0 | 16,887 | 43,952 | 16,158 | 0.0 | -1,545 | -1,350 | 0.05 (60,839 / 21,900 / 34,556) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 -1000000000.0 -> part5pt 29.0 -> pull_scratch_fix30m 30.7 -> tx45m 32.6 -> recov20pt_b2 33.9

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell -1000000000.0 -> part5pt 22.2 -> stop60 33.8 -> imb5s_0.4 37.0


---

## IR_LO02 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 3.2 ($13,569 / DD $4,177) vs bell 3.7 ($15,223 / DD $4,120); best time exit alone by income/DD = tx_none (3.7). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 1.2 (income $8,105, DD $6,828) does not beat the bare 60-min row (3.2) and the bell row (3.7).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $28,119, DD $1,755, income/DD 16.0, largest loss $-1,582, worst day $-1,507; fold-A-only pick = part5pt (fold B $18,644).
**Best stack:** part5pt+stop120+recov30pt_b2 -> income $31,725, max DD $1,385, income/DD 22.9, fold A $13,291, fold B $18,434, L6M $7,622, stop-outs 0.5 per 100, largest loss $-1,282, worst day $-1,255, date-shift luck p 0.05 (real 31,725 vs shifted median 10,702 / max 19,184).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STRUCT, STUCK, SUP, SWING, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. stop120: STOP: resting stop at 120 pt (was 150)
3. recov30pt_b2: RECOV (relay key recov): after an adverse excursion >= 30 pt that recovers to within 2 pt of entry, stop to 1 tick beyond that excursion's extreme

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 766 | 15,223 | 4,120 | 3.7 | 6,116 | 9,106 | 6,127 | 3 (0.4) | 7.2 | -3,015 | -2,940 |
| + part5pt | 766 | 30,978 | 1,582 | 19.6 | 12,831 | 18,146 | 8,654 | 3 (0.4) | 7.3 | -1,582 | -1,507 |
| + stop120 | 766 | 30,538 | 1,385 | 22.0 | 12,831 | 17,706 | 7,622 | 4 (0.5) | 7.4 | -1,282 | -1,255 |
| + recov30pt_b2 | 766 | 31,725 | 1,385 | 22.9 | 13,291 | 18,434 | 7,622 | 4 (0.5) | 7.4 | -1,282 | -1,255 |


Vector: irm/IRM_vec_IR_LO02_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_LO02 detail tables

## IR_LO02 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| hold to bell (no time exit) | 766 | 15,223 | 4,120 | 3.7 | 6,116 | 9,106 | 6,127 | 3 (0.4) | 7.2 | -3,015 | -2,940 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 790 | -764 | 4,822 | -0.2 | -671 | -92 | 2,572 | 0 (0.0) | 28.0 | -1,050 | -1,174 |
| tx10m | 785 | -644 | 7,063 | -0.1 | -1,662 | 1,017 | 2,892 | 0 (0.0) | 21.7 | -1,850 | -1,700 |
| tx15m | 783 | 4,610 | 5,594 | 0.8 | -1,757 | 6,367 | 6,302 | 0 (0.0) | 18.3 | -1,625 | -1,475 |
| tx30m | 778 | 3,799 | 6,872 | 0.6 | -1,913 | 5,712 | 6,967 | 0 (0.0) | 14.1 | -2,400 | -2,325 |
| tx45m | 776 | 9,879 | 5,085 | 1.9 | 767 | 9,112 | 7,477 | 1 (0.1) | 12.0 | -3,005 | -2,930 |
| tx60m (bare) | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| tx90m | 770 | 13,018 | 3,717 | 3.5 | 3,877 | 9,141 | 4,247 | 2 (0.3) | 8.7 | -3,005 | -2,930 |
| bell (none) | 766 | 15,223 | 4,120 | 3.7 | 6,116 | 9,106 | 6,127 | 3 (0.4) | 7.2 | -3,015 | -2,940 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 788 | -1,244 | 5,321 | -0.2 | -721 | -522 | 2,102 | 0 (0.0) | 26.8 | -1,315 | -1,390 | 243 | -41,086 | -25,672 |
| pull_mkt_p90 | 784 | 4,030 | 5,864 | 0.7 | -2,747 | 6,777 | 6,632 | 0 (0.0) | 19.5 | -1,770 | -1,544 | 162 | -39,744 | -29,830 |
| pull_mkt_p95 | 782 | 5,155 | 5,759 | 0.9 | -707 | 5,862 | 6,482 | 1 (0.1) | 16.1 | -3,005 | -2,930 | 124 | -32,060 | -23,421 |
| pull_mkt_fix2m | 794 | 202 | 3,563 | 0.1 | 104 | 98 | 2,157 | 0 (0.0) | 33.9 | -980 | -1,745 | 343 | -33,165 | -19,047 |
| pull_mkt_fix5m | 790 | -809 | 4,837 | -0.2 | -721 | -87 | 2,562 | 0 (0.0) | 28.0 | -1,050 | -1,179 | 245 | -40,671 | -25,466 |
| pull_mkt_fix10m | 785 | -404 | 6,913 | -0.1 | -1,602 | 1,197 | 2,922 | 0 (0.0) | 21.7 | -1,850 | -1,700 | 178 | -44,247 | -29,672 |
| pull_mkt_fix15m | 783 | 4,480 | 5,624 | 0.8 | -1,812 | 6,292 | 6,247 | 0 (0.0) | 18.3 | -1,625 | -1,475 | 144 | -40,732 | -31,117 |
| pull_mkt_fix30m | 778 | 3,669 | 7,002 | 0.5 | -1,933 | 5,602 | 6,967 | 0 (0.0) | 14.1 | -2,440 | -2,365 | 86 | -37,951 | -27,901 |
| pull_scratch_p75 | 787 | -2,764 | 8,238 | -0.3 | -1,871 | -893 | 2,757 | 0 (0.0) | 17.4 | -1,400 | -1,849 | 166 | -41,953 | -26,234 |
| pull_scratch_p90 | 783 | 4,755 | 6,638 | 0.7 | -62 | 4,817 | 6,367 | 0 (0.0) | 13.4 | -2,425 | -2,199 | 107 | -35,533 | -27,218 |
| pull_scratch_p95 | 781 | 8,105 | 6,828 | 1.2 | -187 | 8,292 | 7,332 | 1 (0.1) | 11.5 | -3,005 | -2,930 | 77 | -24,243 | -18,308 |
| pull_scratch_fix2m | 793 | -4,033 | 6,862 | -0.6 | -911 | -3,122 | 1,547 | 0 (0.0) | 22.8 | -1,325 | -2,055 | 251 | -36,610 | -17,446 |
| pull_scratch_fix5m | 788 | -794 | 6,701 | -0.1 | 469 | -1,263 | 3,022 | 0 (0.0) | 17.5 | -1,380 | -1,549 | 161 | -39,909 | -24,970 |
| pull_scratch_fix10m | 784 | -1,915 | 8,806 | -0.2 | -3,267 | 1,352 | 3,687 | 0 (0.0) | 14.0 | -2,085 | -1,935 | 112 | -42,517 | -26,567 |
| pull_scratch_fix15m | 782 | 2,745 | 7,913 | 0.3 | -1,467 | 4,212 | 6,417 | 0 (0.0) | 12.5 | -1,830 | -1,680 | 93 | -39,185 | -28,995 |
| pull_scratch_fix30m | 777 | 5,284 | 7,647 | 0.7 | -1,923 | 7,207 | 7,412 | 0 (0.0) | 10.4 | -2,995 | -2,920 | 45 | -31,633 | -22,598 |
| pull_uw_p75 | 788 | -1,934 | 5,868 | -0.3 | -1,511 | -422 | 2,052 | 0 (0.0) | 28.6 | -1,315 | -1,390 | 220 | -43,410 | -27,306 |
| pull_uw_p90 | 784 | 4,790 | 5,454 | 0.9 | -2,257 | 7,047 | 6,737 | 0 (0.0) | 19.9 | -1,770 | -1,544 | 145 | -40,262 | -31,107 |
| pull_uw_p95 | 782 | 5,150 | 5,724 | 0.9 | -712 | 5,862 | 6,482 | 1 (0.1) | 17.4 | -3,005 | -2,930 | 115 | -32,742 | -24,097 |
| pull_uw_fix2m | 794 | -803 | 4,849 | -0.2 | -156 | -647 | 2,432 | 0 (0.0) | 37.0 | -980 | -1,745 | 295 | -37,718 | -22,369 |
| pull_uw_fix5m | 790 | -1,434 | 5,527 | -0.3 | -1,111 | -322 | 2,442 | 0 (0.0) | 29.0 | -1,050 | -1,179 | 223 | -42,774 | -26,945 |
| pull_uw_fix10m | 785 | -999 | 7,793 | -0.1 | -2,347 | 1,347 | 3,022 | 0 (0.0) | 22.0 | -1,850 | -1,700 | 164 | -45,894 | -30,724 |
| pull_uw_fix15m | 783 | 5,215 | 5,340 | 1.0 | -1,512 | 6,727 | 6,337 | 0 (0.0) | 17.8 | -1,625 | -1,475 | 127 | -41,275 | -32,395 |
| pull_uw_fix30m | 778 | 3,519 | 7,152 | 0.5 | -2,083 | 5,602 | 6,967 | 0 (0.0) | 14.0 | -2,440 | -2,365 | 83 | -37,947 | -27,747 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 804 | -5,126 | 5,821 | -0.9 | -2,780 | -2,346 | -577 | 455 (56.6) | 56.6 | -220 | -259 |
| stop5 | 803 | -6,522 | 8,073 | -0.8 | -2,831 | -3,691 | -807 | 362 (45.1) | 45.3 | -220 | -384 |
| stop7.5 | 798 | -10,362 | 12,985 | -0.8 | -3,471 | -6,891 | -1,438 | 298 (37.3) | 38.0 | -220 | -639 |
| stop10 | 797 | -10,087 | 13,030 | -0.8 | -3,126 | -6,961 | -843 | 243 (30.5) | 31.4 | -255 | -645 |
| stop12.5 | 795 | -8,078 | 11,461 | -0.7 | -3,316 | -4,761 | -98 | 199 (25.0) | 26.2 | -290 | -780 |
| stop15 | 793 | -8,403 | 11,912 | -0.7 | -4,637 | -3,767 | 992 | 172 (21.7) | 23.1 | -345 | -925 |
| stop20 | 792 | -7,153 | 10,284 | -0.7 | -4,242 | -2,912 | 917 | 130 (16.4) | 18.6 | -430 | -944 |
| stop30 | 785 | -1,944 | 7,957 | -0.2 | -2,547 | 603 | 2,792 | 71 (9.0) | 14.4 | -615 | -1,210 |
| stop45 | 781 | 2,300 | 6,839 | 0.3 | -1,343 | 3,643 | 4,902 | 35 (4.5) | 12.0 | -910 | -1,740 |
| stop60 | 777 | 5,629 | 4,912 | 1.1 | -808 | 6,437 | 5,967 | 19 (2.4) | 10.9 | -1,240 | -2,259 |
| stop90 | 776 | 11,164 | 3,550 | 3.1 | 2,302 | 8,862 | 4,677 | 5 (0.6) | 10.3 | -1,815 | -1,805 |
| stop120 | 775 | 13,234 | 3,577 | 3.7 | 2,302 | 10,932 | 6,727 | 2 (0.3) | 10.3 | -2,420 | -2,330 |
| stop150 (bare) | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar1 X | 803 | -1,802 | 4,608 | -0.4 | -1,816 | 14 | 1,368 | 0 (0.0) | 45.6 | -760 | -1,170 |
| cancel3s | 408 | 12,965 | 2,649 | 4.9 | 5,001 | 7,964 | 5,023 | 0 (0.0) | 7.4 | -1,655 | -1,655 |
| chand2 X | 794 | 172 | 3,922 | 0.0 | -1,631 | 1,803 | 2,017 | 0 (0.0) | 26.2 | -1,485 | -1,259 |
| cool5m | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| cut15m_75pt | 776 | 15,024 | 3,550 | 4.2 | 2,302 | 12,722 | 6,727 | 0 (0.0) | 10.3 | -1,655 | -1,505 |
| dcap1 | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| imb5s_0.4 | 781 | 10,485 | 5,494 | 1.9 | 87 | 10,398 | 7,107 | 0 (0.0) | 13.8 | -2,470 | -2,395 |
| kmax1 | 753 | 14,160 | 4,328 | 3.3 | 3,420 | 10,741 | 6,652 | 1 (0.1) | 9.7 | -3,005 | -2,930 |
| part5pt | 775 | 28,119 | 1,755 | 16.0 | 9,475 | 18,644 | 8,789 | 1 (0.1) | 10.5 | -1,582 | -1,507 |
| pull_scratch_p95 X | 781 | 8,105 | 6,828 | 1.2 | -187 | 8,292 | 7,332 | 1 (0.1) | 11.5 | -3,005 | -2,930 |
| recov45pt_b2 | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| scr60_b0 | 775 | 13,944 | 4,177 | 3.3 | 2,132 | 11,812 | 7,467 | 1 (0.1) | 10.6 | -3,005 | -2,930 |
| spd37.5pt_30s | 777 | 14,294 | 3,550 | 4.0 | 2,302 | 11,992 | 5,877 | 0 (0.0) | 10.3 | -2,385 | -2,159 |
| step_f25_g75pt | 776 | 15,314 | 3,550 | 4.3 | 2,302 | 13,012 | 6,727 | 0 (0.0) | 10.3 | -1,520 | -1,505 |
| struct2pt X | 803 | -5,772 | 7,789 | -0.7 | -2,195 | -3,576 | 217 | 0 (0.0) | 47.8 | -875 | -875 |
| stuck30m_best2 | 776 | 8,544 | 4,847 | 1.8 | 1,012 | 7,532 | 6,412 | 1 (0.1) | 11.6 | -3,005 | -2,930 |
| sup0.3_3s X | 777 | 6,794 | 5,947 | 1.1 | -398 | 7,192 | 4,927 | 1 (0.1) | 18.0 | -3,005 | -2,930 |
| swing2pt X | 788 | -2,799 | 8,695 | -0.3 | -766 | -2,033 | 2,357 | 0 (0.0) | 21.6 | -1,415 | -1,885 |
| tinst25 | 774 | 16,644 | 3,887 | 4.3 | 2,497 | 14,147 | 7,957 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| trend0.25 | 337 | 6,854 | 2,454 | 2.8 | 1,845 | 5,009 | 1,857 | 0 (0.0) | 10.4 | -1,580 | -1,580 |
| ts30m | 776 | 14,219 | 4,177 | 3.4 | 2,077 | 12,142 | 8,147 | 1 (0.1) | 12.1 | -3,005 | -2,930 |
| tstep15m_25 | 776 | 11,179 | 4,367 | 2.6 | 2,282 | 8,897 | 6,032 | 0 (0.0) | 10.4 | -2,255 | -2,180 |
| vol2 | 573 | 7,807 | 3,625 | 2.2 | 101 | 7,706 | 3,556 | 0 (0.0) | 12.2 | -1,655 | -1,505 |
| xs1.5_uw15 X | 786 | 8,131 | 4,901 | 1.7 | -927 | 9,058 | 5,432 | 0 (0.0) | 13.9 | -1,070 | -1,475 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 804 | -6,061 | 7,438 | -0.8 | -2,320 | -3,741 | -287 | 0 (0.0) | 50.0 | -855 | -855 |
| relay_L2 | 758 | -5,594 | 6,970 | -0.8 | -2,163 | -3,431 | 181 | 0 (0.0) | 49.7 | -800 | -800 |
| relay_L3 | 758 | -5,594 | 6,970 | -0.8 | -2,163 | -3,431 | 181 | 0 (0.0) | 49.7 | -800 | -800 |
| relay_T1 | 786 | -5,899 | 13,796 | -0.4 | -5,747 | -152 | 4,782 | 0 (0.0) | 36.4 | -1,505 | -1,505 |
| relay_T2 | 791 | -5,603 | 10,561 | -0.5 | -2,911 | -2,692 | 2,987 | 0 (0.0) | 40.6 | -1,105 | -1,435 |
| relay_LT | 749 | -5,410 | 6,039 | -0.9 | -1,829 | -3,581 | 56 | 0 (0.0) | 57.8 | -705 | -705 |
| relay_scr | 775 | 12,059 | 4,177 | 2.9 | 1,592 | 10,467 | 7,157 | 1 (0.1) | 11.0 | -3,005 | -2,930 |
| relay_spd | 777 | 11,939 | 4,057 | 2.9 | 1,117 | 10,822 | 5,832 | 0 (0.0) | 10.6 | -2,070 | -1,844 |
| relay_struct | 804 | -6,061 | 7,438 | -0.8 | -2,320 | -3,741 | -287 | 0 (0.0) | 50.0 | -855 | -855 |
| relay_part | 775 | 13,909 | 3,556 | 3.9 | 1,970 | 11,939 | 6,644 | 1 (0.1) | 10.3 | -2,015 | -1,940 |
| relay_xs | 786 | 8,131 | 4,901 | 1.7 | -927 | 9,058 | 5,432 | 0 (0.0) | 13.9 | -1,070 | -1,475 |
| relay_ts | 776 | 14,219 | 4,177 | 3.4 | 2,077 | 12,142 | 8,147 | 1 (0.1) | 12.1 | -3,005 | -2,930 |
| relay_cutat | 776 | 15,024 | 3,550 | 4.2 | 2,302 | 12,722 | 6,727 | 0 (0.0) | 10.3 | -1,655 | -1,505 |
| relay_stuck | 778 | 3,519 | 7,152 | 0.5 | -2,083 | 5,602 | 6,967 | 0 (0.0) | 14.0 | -2,440 | -2,365 |
| relay_recov | 775 | 11,154 | 4,742 | 2.4 | 2,302 | 8,852 | 6,727 | 1 (0.1) | 10.6 | -3,005 | -2,930 |
| relay_tstep | 778 | 5,529 | 5,606 | 1.0 | -1,383 | 6,912 | 6,832 | 0 (0.0) | 12.3 | -2,255 | -2,029 |
| relay_imb | 784 | 9,175 | 5,772 | 1.6 | -147 | 9,323 | 7,147 | 1 (0.1) | 14.7 | -3,005 | -2,930 |
| relay_sup2 | 778 | 4,799 | 6,032 | 0.8 | -522 | 5,322 | 3,442 | 1 (0.1) | 21.2 | -3,005 | -2,930 |
| relay_cool | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| relay_kmax | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |
| relay_dcap | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 1 (0.1) | 10.3 | -3,005 | -2,930 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 775 | 13,569 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 0.1 | -3,005 | -2,930 | 0.05 (13,569 / -4,157 / 7,937) |
| bell | 766 | 15,223 | 4,120 | 3.7 | 6,116 | 9,106 | 6,127 | 0.4 | -3,015 | -2,940 | 0.05 (15,223 / -4,456 / 7,277) |
| best_single:part5pt | 775 | 28,119 | 1,755 | 16.0 | 9,475 | 18,644 | 8,789 | 0.1 | -1,582 | -1,507 | 0.05 (28,119 / 8,889 / 16,317) |
| stack_b60:part5pt+step_f25_g75pt+kmax1+cut15m_30pt | 753 | 27,410 | 1,162 | 23.6 | 9,382 | 18,028 | 8,822 | 0.0 | -840 | -765 | 0.05 (27,410 / 7,961 / 15,861) |
| stack_bell:part5pt+stop120+recov30pt_b2 | 766 | 31,725 | 1,385 | 22.9 | 13,291 | 18,434 | 7,622 | 0.5 | -1,282 | -1,255 | 0.05 (31,725 / 10,702 / 19,184) |
| foldApick:part5pt | 775 | 28,119 | 1,755 | 16.0 | 9,475 | 18,644 | 8,789 | 0.1 | -1,582 | -1,507 | 0.05 (28,119 / 8,889 / 16,317) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 3.2 -> part5pt 16.0 -> step_f25_g75pt 21.0 -> kmax1 22.8 -> cut15m_30pt 23.6

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 3.7 -> part5pt 19.6 -> stop120 22.0 -> recov30pt_b2 22.9


---

## IR_LO05 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 2.8 ($13,245 / DD $4,732) vs bell 3.2 ($20,715 / DD $6,388); best time exit alone by income/DD = tx90m (3.8). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 3.1 (income $12,145, DD $3,887) does not beat the bare 60-min row (2.8) and the bell row (3.2).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $31,978, DD $2,220, income/DD 14.4, largest loss $-967, worst day $-890; fold-A-only pick = part5pt (fold B $18,702).
**Best stack:** part5pt+recov10pt_b2+tx90m -> income $30,573, max DD $1,430, income/DD 21.4, fold A $13,974, fold B $16,599, L6M $6,391, stop-outs 0.0 per 100, largest loss $-997, worst day $-997, date-shift luck p 0.05 (real 30,573 vs shifted median 10,222 / max 17,881).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STEP, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. recov10pt_b2: RECOV (relay key recov): after an adverse excursion >= 10 pt that recovers to within 2 pt of entry, stop to 1 tick beyond that excursion's extreme
3. tx90m: TIME EXIT 90 min

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 625 | 20,715 | 6,388 | 3.2 | 9,071 | 11,644 | 9,306 | 3 (0.5) | 8.8 | -3,005 | -3,005 |
| + part5pt | 625 | 39,590 | 3,145 | 12.6 | 19,058 | 20,532 | 10,126 | 3 (0.5) | 9.1 | -1,560 | -1,560 |
| + recov10pt_b2 | 625 | 34,082 | 1,896 | 18.0 | 16,418 | 17,664 | 6,889 | 1 (0.2) | 14.9 | -1,552 | -1,552 |
| + tx90m | 628 | 30,573 | 1,430 | 21.4 | 13,974 | 16,599 | 6,391 | 0 (0.0) | 17.0 | -997 | -997 |


Vector: irm/IRM_vec_IR_LO05_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_LO05 detail tables

## IR_LO05 (T 6 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| hold to bell (no time exit) | 625 | 20,715 | 6,388 | 3.2 | 9,071 | 11,644 | 9,306 | 3 (0.5) | 8.8 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 628 | -4,345 | 6,783 | -0.6 | -2,464 | -1,881 | -109 | 0 (0.0) | 36.9 | -1,240 | -1,225 |
| tx10m | 628 | -2,020 | 7,086 | -0.3 | -2,354 | 334 | 2,221 | 0 (0.0) | 29.5 | -1,640 | -1,525 |
| tx15m | 628 | -2,070 | 8,290 | -0.2 | -929 | -1,141 | 2,836 | 0 (0.0) | 23.7 | -1,780 | -1,665 |
| tx30m | 628 | 5,355 | 6,209 | 0.9 | 426 | 4,929 | 3,906 | 0 (0.0) | 18.8 | -2,005 | -2,005 |
| tx45m | 628 | 13,390 | 5,044 | 2.7 | 3,696 | 9,694 | 5,136 | 0 (0.0) | 15.4 | -1,505 | -1,390 |
| tx60m (bare) | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| tx90m | 628 | 17,665 | 4,618 | 3.8 | 6,976 | 10,689 | 8,471 | 0 (0.0) | 11.6 | -2,245 | -2,130 |
| bell (none) | 625 | 20,715 | 6,388 | 3.2 | 9,071 | 11,644 | 9,306 | 3 (0.5) | 8.8 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 628 | -835 | 6,852 | -0.1 | -1,569 | 734 | 2,421 | 0 (0.0) | 27.7 | -1,505 | -1,390 | 202 | -48,963 | -34,883 |
| pull_mkt_p90 | 628 | 3,265 | 6,979 | 0.5 | -119 | 3,384 | 4,856 | 0 (0.0) | 21.5 | -1,555 | -1,555 | 150 | -47,806 | -37,826 |
| pull_mkt_p95 | 628 | 6,775 | 5,474 | 1.2 | 1,356 | 5,419 | 3,346 | 0 (0.0) | 19.7 | -1,960 | -1,960 | 136 | -45,583 | -39,113 |
| pull_mkt_fix2m | 628 | -8,970 | 10,459 | -0.9 | -2,449 | -6,521 | -1,239 | 0 (0.0) | 43.6 | -915 | -1,130 | 402 | -34,936 | -12,721 |
| pull_mkt_fix5m | 628 | -4,455 | 6,913 | -0.6 | -2,469 | -1,986 | -84 | 0 (0.0) | 36.9 | -1,285 | -1,230 | 285 | -43,324 | -25,624 |
| pull_mkt_fix10m | 628 | -2,045 | 7,111 | -0.3 | -2,389 | 344 | 2,226 | 0 (0.0) | 29.5 | -1,645 | -1,530 | 223 | -47,754 | -32,464 |
| pull_mkt_fix15m | 628 | -2,100 | 8,335 | -0.3 | -914 | -1,186 | 2,861 | 0 (0.0) | 23.7 | -1,780 | -1,665 | 182 | -52,531 | -37,186 |
| pull_mkt_fix30m | 628 | 5,335 | 6,219 | 0.9 | 361 | 4,974 | 3,906 | 0 (0.0) | 18.8 | -2,005 | -2,005 | 118 | -49,421 | -41,511 |
| pull_scratch_p75 | 628 | 715 | 7,252 | 0.1 | -309 | 1,024 | 2,831 | 0 (0.0) | 17.5 | -1,655 | -1,545 | 133 | -44,579 | -32,609 |
| pull_scratch_p90 | 628 | 4,460 | 7,281 | 0.6 | -1,109 | 5,569 | 3,841 | 0 (0.0) | 15.6 | -1,655 | -1,620 | 98 | -41,324 | -33,339 |
| pull_scratch_p95 | 628 | 12,145 | 3,887 | 3.1 | 3,351 | 8,794 | 5,156 | 0 (0.0) | 15.1 | -1,720 | -1,665 | 78 | -26,783 | -25,698 |
| pull_scratch_fix2m | 628 | -1,795 | 4,294 | -0.4 | 221 | -2,016 | 1,251 | 0 (0.0) | 25.5 | -1,150 | -1,155 | 285 | -27,194 | -15,854 |
| pull_scratch_fix5m | 628 | -2,535 | 6,307 | -0.4 | -2,489 | -46 | 1,471 | 0 (0.0) | 23.6 | -1,440 | -1,440 | 199 | -40,353 | -27,838 |
| pull_scratch_fix10m | 628 | 4,045 | 6,626 | 0.6 | -339 | 4,384 | 3,171 | 0 (0.0) | 16.4 | -1,570 | -1,545 | 138 | -39,733 | -34,488 |
| pull_scratch_fix15m | 628 | 1,535 | 7,155 | 0.2 | -129 | 1,664 | 3,656 | 0 (0.0) | 15.3 | -1,655 | -1,560 | 123 | -44,255 | -31,300 |
| pull_scratch_fix30m | 628 | 5,450 | 6,884 | 0.8 | 1,311 | 4,139 | 2,911 | 0 (0.0) | 13.1 | -2,140 | -2,140 | 60 | -40,100 | -34,155 |
| pull_uw_p75 | 628 | -1,035 | 6,955 | -0.1 | -1,504 | 469 | 2,421 | 0 (0.0) | 30.3 | -1,505 | -1,390 | 189 | -50,660 | -36,380 |
| pull_uw_p90 | 628 | 2,450 | 6,824 | 0.4 | -239 | 2,689 | 4,856 | 0 (0.0) | 23.6 | -1,555 | -1,555 | 143 | -49,427 | -38,632 |
| pull_uw_p95 | 628 | 6,470 | 5,549 | 1.2 | 1,031 | 5,439 | 3,346 | 0 (0.0) | 21.8 | -1,960 | -1,960 | 128 | -46,245 | -39,470 |
| pull_uw_fix2m | 628 | -8,785 | 10,239 | -0.9 | -3,484 | -5,301 | -1,159 | 0 (0.0) | 51.1 | -915 | -1,130 | 324 | -43,583 | -21,553 |
| pull_uw_fix5m | 628 | -4,685 | 7,689 | -0.6 | -2,764 | -1,921 | -84 | 0 (0.0) | 38.9 | -1,285 | -1,230 | 244 | -48,276 | -30,346 |
| pull_uw_fix10m | 628 | -1,590 | 6,911 | -0.2 | -1,889 | 299 | 2,246 | 0 (0.0) | 30.6 | -1,645 | -1,530 | 190 | -51,100 | -36,265 |
| pull_uw_fix15m | 628 | -1,755 | 8,120 | -0.2 | -294 | -1,461 | 2,556 | 0 (0.0) | 24.8 | -1,780 | -1,665 | 154 | -55,410 | -40,410 |
| pull_uw_fix30m | 628 | 5,470 | 6,169 | 0.9 | 496 | 4,974 | 3,906 | 0 (0.0) | 18.9 | -2,005 | -2,005 | 112 | -49,687 | -41,912 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 628 | -7,220 | 7,523 | -1.0 | -2,534 | -4,686 | -1,659 | 434 (69.1) | 69.1 | -115 | -210 |
| stop5 | 628 | -8,340 | 8,947 | -0.9 | -4,094 | -4,246 | -1,974 | 362 (57.6) | 57.6 | -155 | -315 |
| stop7.5 | 628 | -10,020 | 12,400 | -0.8 | -4,124 | -5,896 | -1,134 | 301 (47.9) | 48.1 | -220 | -340 |
| stop10 | 628 | -8,390 | 11,990 | -0.7 | -3,974 | -4,416 | -1,554 | 248 (39.5) | 40.0 | -270 | -420 |
| stop12.5 | 628 | -9,460 | 13,230 | -0.7 | -3,004 | -6,456 | -1,779 | 217 (34.6) | 35.2 | -285 | -540 |
| stop15 | 628 | -9,195 | 13,575 | -0.7 | -2,644 | -6,551 | -1,854 | 189 (30.1) | 31.1 | -350 | -655 |
| stop20 | 628 | -12,195 | 16,170 | -0.8 | -2,704 | -9,491 | -1,389 | 155 (24.7) | 26.6 | -425 | -815 |
| stop30 | 628 | -5,510 | 11,748 | -0.5 | -1,109 | -4,401 | 1,216 | 93 (14.8) | 19.7 | -630 | -1,255 |
| stop45 | 628 | -3,170 | 9,870 | -0.3 | -369 | -2,801 | 2,506 | 53 (8.4) | 16.6 | -925 | -1,815 |
| stop60 | 628 | 2,050 | 7,171 | 0.3 | -379 | 2,429 | 4,376 | 29 (4.6) | 14.6 | -1,225 | -1,325 |
| stop90 | 628 | 7,425 | 5,889 | 1.3 | 1,836 | 5,589 | 3,911 | 8 (1.3) | 14.0 | -1,815 | -1,805 |
| stop120 | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| stop150 (bare) | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar2 X | 628 | -4,205 | 6,445 | -0.7 | -1,504 | -2,701 | 1,536 | 0 (0.0) | 44.7 | -985 | -955 |
| cancel5s | 346 | 12,595 | 3,204 | 3.9 | 1,834 | 10,762 | 5,202 | 0 (0.0) | 10.4 | -1,665 | -1,665 |
| chand4 X | 628 | -3,145 | 9,381 | -0.3 | 921 | -4,066 | 2,081 | 0 (0.0) | 22.8 | -1,475 | -1,905 |
| cool5m | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| cut15m_75pt | 628 | 12,730 | 4,732 | 2.7 | 3,151 | 9,579 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| dcap1 | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| imb10s_0.3 | 628 | 13,560 | 4,473 | 3.0 | 4,761 | 8,799 | 5,711 | 0 (0.0) | 18.0 | -1,845 | -1,730 |
| kmax2 | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| part5pt | 628 | 31,978 | 2,220 | 14.4 | 13,276 | 18,702 | 7,769 | 0 (0.0) | 14.5 | -967 | -890 |
| pull_scratch_p95 | 628 | 12,145 | 3,887 | 3.1 | 3,351 | 8,794 | 5,156 | 0 (0.0) | 15.1 | -1,720 | -1,665 |
| recov45pt_b2 | 628 | 11,910 | 5,598 | 2.1 | 1,816 | 10,094 | 5,526 | 0 (0.0) | 14.0 | -1,845 | -1,730 |
| scr60_b0 | 628 | 12,745 | 4,732 | 2.7 | 3,026 | 9,719 | 5,406 | 0 (0.0) | 14.2 | -1,845 | -1,730 |
| spd37.5pt_30s | 628 | 8,645 | 4,732 | 1.8 | 3,151 | 5,494 | 4,636 | 0 (0.0) | 14.5 | -1,845 | -1,910 |
| step_f75_g75pt | 628 | 13,055 | 4,732 | 2.8 | 3,311 | 9,744 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| struct4pt X | 628 | -8,935 | 10,390 | -0.9 | -4,844 | -4,091 | -754 | 0 (0.0) | 54.1 | -490 | -575 |
| stuck30m_best2 | 628 | 8,800 | 5,294 | 1.7 | 3,116 | 5,684 | 4,996 | 0 (0.0) | 15.8 | -2,005 | -2,005 |
| sup0.3_3s | 628 | 14,275 | 4,732 | 3.0 | 3,296 | 10,979 | 5,526 | 0 (0.0) | 15.6 | -1,845 | -1,730 |
| swing2pt X | 628 | 290 | 6,141 | 0.0 | -1,264 | 1,554 | 2,401 | 0 (0.0) | 30.3 | -1,475 | -1,475 |
| tinst25 | 628 | 14,950 | 4,707 | 3.2 | 4,096 | 10,854 | 5,791 | 0 (0.0) | 14.0 | -1,845 | -1,760 |
| trend0.25 | 274 | 6,484 | 2,529 | 2.6 | 1,292 | 5,191 | 4,117 | 0 (0.0) | 15.0 | -1,375 | -1,375 |
| ts30m | 628 | 12,915 | 4,043 | 3.2 | 3,861 | 9,054 | 5,441 | 0 (0.0) | 16.6 | -1,845 | -1,730 |
| tstep15m_25 | 628 | 11,340 | 4,504 | 2.5 | 3,646 | 7,694 | 4,056 | 0 (0.0) | 13.9 | -2,005 | -2,005 |
| vol2 X | 477 | 4,886 | 7,486 | 0.7 | -140 | 5,026 | 4,329 | 0 (0.0) | 16.4 | -1,665 | -1,665 |
| xs2_uw15 X | 628 | -715 | 7,601 | -0.1 | 3,191 | -3,906 | -204 | 0 (0.0) | 18.8 | -1,845 | -1,760 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 628 | -6,635 | 7,062 | -0.9 | -3,734 | -2,901 | -914 | 0 (0.0) | 61.1 | -405 | -475 |
| relay_L2 | 623 | -6,165 | 6,592 | -0.9 | -3,544 | -2,621 | -699 | 0 (0.0) | 61.2 | -405 | -400 |
| relay_L3 | 623 | -6,290 | 6,717 | -0.9 | -3,544 | -2,746 | -699 | 0 (0.0) | 61.3 | -405 | -400 |
| relay_T1 | 628 | -3,825 | 10,825 | -0.4 | -2,484 | -1,341 | 3,276 | 0 (0.0) | 35.5 | -1,550 | -1,555 |
| relay_T2 | 628 | -5,080 | 8,924 | -0.6 | -2,474 | -2,606 | 461 | 0 (0.0) | 43.5 | -1,455 | -1,455 |
| relay_LT | 623 | -7,590 | 8,002 | -0.9 | -3,319 | -4,271 | -954 | 0 (0.0) | 66.1 | -405 | -400 |
| relay_scr | 628 | 12,560 | 4,732 | 2.7 | 2,876 | 9,684 | 5,326 | 0 (0.0) | 14.6 | -1,845 | -1,730 |
| relay_spd | 628 | 5,795 | 6,693 | 0.9 | 721 | 5,074 | 4,811 | 0 (0.0) | 14.8 | -1,845 | -2,165 |
| relay_struct | 628 | -6,635 | 7,062 | -0.9 | -3,734 | -2,901 | -914 | 0 (0.0) | 61.1 | -405 | -475 |
| relay_part | 628 | 11,875 | 4,906 | 2.4 | 2,579 | 9,297 | 5,904 | 0 (0.0) | 13.9 | -1,415 | -1,377 |
| relay_xs | 628 | -1,910 | 8,057 | -0.2 | 2,576 | -4,486 | -279 | 0 (0.0) | 21.2 | -1,845 | -1,730 |
| relay_ts | 628 | 12,915 | 4,043 | 3.2 | 3,861 | 9,054 | 5,441 | 0 (0.0) | 16.6 | -1,845 | -1,730 |
| relay_cutat | 628 | 12,730 | 4,732 | 2.7 | 3,151 | 9,579 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| relay_stuck | 628 | 5,470 | 6,169 | 0.9 | 496 | 4,974 | 3,906 | 0 (0.0) | 18.9 | -2,005 | -2,005 |
| relay_recov | 628 | 11,910 | 5,598 | 2.1 | 1,816 | 10,094 | 5,526 | 0 (0.0) | 14.0 | -1,845 | -1,730 |
| relay_tstep | 628 | 7,300 | 6,394 | 1.1 | 2,136 | 5,164 | 4,021 | 0 (0.0) | 17.2 | -1,550 | -1,505 |
| relay_imb | 628 | 13,560 | 4,473 | 3.0 | 4,761 | 8,799 | 5,711 | 0 (0.0) | 18.0 | -1,845 | -1,730 |
| relay_sup2 | 628 | 13,210 | 4,732 | 2.8 | 4,161 | 9,049 | 4,711 | 0 (0.0) | 18.2 | -1,845 | -1,730 |
| relay_cool | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| relay_kmax | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |
| relay_dcap | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0 (0.0) | 13.9 | -1,845 | -1,730 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 628 | 13,245 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 0.0 | -1,845 | -1,730 | 0.05 (13,245 / -3,542 / 9,731) |
| bell | 625 | 20,715 | 6,388 | 3.2 | 9,071 | 11,644 | 9,306 | 0.5 | -3,005 | -3,005 | 0.05 (20,715 / -3,324 / 11,358) |
| best_single:part5pt | 628 | 31,978 | 2,220 | 14.4 | 13,276 | 18,702 | 7,769 | 0.0 | -967 | -890 | 0.05 (31,978 / 10,421 / 24,938) |
| stack_b60:part5pt+tx45m | 628 | 30,465 | 1,852 | 16.4 | 12,781 | 17,684 | 7,574 | 0.0 | -857 | -742 | 0.05 (30,465 / 8,994 / 20,506) |
| stack_bell:part5pt+recov10pt_b2+tx90m | 628 | 30,573 | 1,430 | 21.4 | 13,974 | 16,599 | 6,391 | 0.0 | -997 | -997 | 0.05 (30,573 / 10,222 / 17,881) |
| foldApick:part5pt | 628 | 31,978 | 2,220 | 14.4 | 13,276 | 18,702 | 7,769 | 0.0 | -967 | -890 | 0.05 (31,978 / 10,421 / 24,938) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 2.8 -> part5pt 14.4 -> tx45m 16.4

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 3.2 -> part5pt 12.6 -> recov10pt_b2 18.0 -> tx90m 21.4


---

## IR_LO08 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.3 ($9,233 / DD $6,941) vs bell 1.9 ($13,697 / DD $7,250); best time exit alone by income/DD = tx_none (1.9). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix30m = 1.3 (income $8,413, DD $6,729) does not beat the bare 60-min row (1.3) and the bell row (1.9).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $29,915, DD $2,852, income/DD 10.5, largest loss $-1,582, worst day $-1,432; fold-A-only pick = part5pt (fold B $16,126).
**Best stack:** part5pt+xs2_uw5+stop120 -> income $29,740, max DD $1,518, income/DD 19.6, fold A $14,249, fold B $15,491, L6M $5,302, stop-outs 0.2 per 100, largest loss $-1,282, worst day $-1,207, date-shift luck p 0.05 (real 29,740 vs shifted median 10,317 / max 17,853).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, STEP, STRUCT, STUCK, SUP, SWING, TINST, TREND, TS, TSTEP, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. xs2_uw5: XS (relay key xs): open <= -5 pt and >= 2 of ES/RTY/YM each moved >= 2 sigma against since entry -> market exit
3. stop120: STOP: resting stop at 120 pt (was 150)

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 888 | 13,697 | 7,250 | 1.9 | 5,618 | 8,079 | 7,667 | 5 (0.6) | 6.3 | -3,030 | -3,015 |
| + part5pt | 888 | 34,942 | 2,852 | 12.3 | 16,276 | 18,666 | 8,757 | 5 (0.6) | 6.4 | -1,600 | -1,600 |
| + xs2_uw5 | 892 | 29,368 | 1,579 | 18.6 | 13,876 | 15,491 | 5,302 | 1 (0.1) | 11.3 | -1,560 | -1,485 |
| + stop120 | 892 | 29,740 | 1,518 | 19.6 | 14,249 | 15,491 | 5,302 | 2 (0.2) | 11.3 | -1,282 | -1,207 |


Vector: irm/IRM_vec_IR_LO08_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_LO08 detail tables

## IR_LO08 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| hold to bell (no time exit) | 888 | 13,697 | 7,250 | 1.9 | 5,618 | 8,079 | 7,667 | 5 (0.6) | 6.3 | -3,030 | -3,015 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 892 | -2,932 | 6,492 | -0.5 | -1,456 | -1,476 | 1,282 | 1 (0.1) | 29.0 | -3,030 | -2,880 |
| tx10m | 892 | 2,703 | 7,109 | 0.4 | -1,451 | 4,154 | 3,172 | 1 (0.1) | 22.3 | -3,030 | -2,880 |
| tx15m | 892 | 98 | 7,358 | 0.0 | -931 | 1,029 | 2,797 | 1 (0.1) | 18.7 | -3,030 | -2,880 |
| tx30m | 892 | 7,553 | 6,269 | 1.2 | 3,889 | 3,664 | 3,632 | 1 (0.1) | 12.7 | -3,030 | -2,880 |
| tx45m | 892 | 6,863 | 6,461 | 1.1 | 5,209 | 1,654 | 2,562 | 2 (0.2) | 11.0 | -3,030 | -2,880 |
| tx60m (bare) | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| tx90m | 891 | 10,803 | 6,831 | 1.6 | 3,429 | 7,374 | 4,017 | 2 (0.2) | 8.2 | -3,030 | -2,880 |
| bell (none) | 888 | 13,697 | 7,250 | 1.9 | 5,618 | 8,079 | 7,667 | 5 (0.6) | 6.3 | -3,030 | -3,015 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 892 | -3,407 | 8,451 | -0.4 | -3,796 | 389 | 1,207 | 1 (0.1) | 26.1 | -3,030 | -2,880 | 252 | -46,820 | -34,180 |
| pull_mkt_p90 | 892 | 2,678 | 6,490 | 0.4 | -376 | 3,054 | 4,262 | 1 (0.1) | 17.8 | -3,030 | -2,880 | 163 | -44,674 | -38,119 |
| pull_mkt_p95 | 892 | 4,193 | 6,870 | 0.6 | 1,399 | 2,794 | 3,592 | 2 (0.2) | 14.9 | -3,030 | -2,880 | 126 | -42,720 | -37,680 |
| pull_mkt_fix2m | 892 | -7,717 | 8,892 | -0.9 | -3,226 | -4,491 | -478 | 1 (0.1) | 38.8 | -3,030 | -2,880 | 431 | -38,836 | -21,886 |
| pull_mkt_fix5m | 892 | -2,992 | 6,537 | -0.5 | -1,466 | -1,526 | 1,277 | 1 (0.1) | 29.1 | -3,030 | -2,880 | 295 | -43,688 | -31,463 |
| pull_mkt_fix10m | 892 | 2,573 | 7,159 | 0.4 | -1,496 | 4,069 | 3,082 | 1 (0.1) | 22.3 | -3,030 | -2,880 | 210 | -43,371 | -36,711 |
| pull_mkt_fix15m | 892 | 83 | 7,363 | 0.0 | -936 | 1,019 | 2,772 | 1 (0.1) | 18.7 | -3,030 | -2,880 | 168 | -48,093 | -38,943 |
| pull_mkt_fix30m | 892 | 7,488 | 6,304 | 1.2 | 3,864 | 3,624 | 3,632 | 1 (0.1) | 12.7 | -3,030 | -2,880 | 102 | -43,924 | -42,179 |
| pull_scratch_p75 | 892 | -312 | 6,315 | -0.0 | -2,101 | 1,789 | 1,782 | 1 (0.1) | 16.3 | -3,030 | -2,880 | 162 | -42,194 | -33,114 |
| pull_scratch_p90 | 892 | 6,818 | 6,453 | 1.1 | 2,669 | 4,149 | 4,537 | 1 (0.1) | 11.5 | -3,030 | -2,880 | 99 | -35,534 | -34,564 |
| pull_scratch_p95 | 892 | 6,153 | 6,769 | 0.9 | 3,224 | 2,929 | 2,247 | 2 (0.2) | 11.1 | -3,030 | -2,880 | 78 | -33,863 | -31,428 |
| pull_scratch_fix2m | 892 | -6,632 | 9,087 | -0.7 | -3,631 | -3,001 | 1,372 | 1 (0.1) | 24.8 | -3,030 | -2,880 | 305 | -37,141 | -24,331 |
| pull_scratch_fix5m | 892 | -1,277 | 6,088 | -0.2 | -1,171 | -106 | 1,337 | 1 (0.1) | 18.3 | -3,030 | -2,880 | 197 | -41,228 | -30,233 |
| pull_scratch_fix10m | 892 | 4,113 | 6,273 | 0.7 | -471 | 4,584 | 3,947 | 1 (0.1) | 13.2 | -3,030 | -2,880 | 127 | -40,255 | -37,165 |
| pull_scratch_fix15m | 892 | 5,028 | 6,098 | 0.8 | 1,949 | 3,079 | 4,667 | 1 (0.1) | 10.7 | -3,030 | -2,880 | 91 | -39,795 | -37,485 |
| pull_scratch_fix30m | 892 | 8,413 | 6,729 | 1.3 | 5,539 | 2,874 | 2,232 | 1 (0.1) | 9.0 | -3,030 | -2,880 | 58 | -37,181 | -36,371 |
| pull_uw_p75 | 892 | -2,847 | 8,280 | -0.3 | -3,566 | 719 | 1,207 | 1 (0.1) | 26.8 | -3,030 | -2,880 | 231 | -47,838 | -35,758 |
| pull_uw_p90 | 892 | 2,993 | 6,155 | 0.5 | -276 | 3,269 | 4,262 | 1 (0.1) | 18.4 | -3,030 | -2,880 | 150 | -45,336 | -39,096 |
| pull_uw_p95 | 892 | 4,283 | 6,870 | 0.6 | 1,489 | 2,794 | 3,592 | 2 (0.2) | 15.5 | -3,030 | -2,880 | 122 | -42,930 | -37,980 |
| pull_uw_fix2m | 892 | -8,032 | 9,332 | -0.9 | -3,271 | -4,761 | -333 | 1 (0.1) | 41.5 | -3,030 | -2,880 | 365 | -43,907 | -26,642 |
| pull_uw_fix5m | 892 | -3,182 | 6,622 | -0.5 | -1,176 | -2,006 | 1,472 | 1 (0.1) | 29.6 | -3,030 | -2,880 | 256 | -46,809 | -34,394 |
| pull_uw_fix10m | 892 | 1,903 | 7,534 | 0.3 | -2,036 | 3,939 | 3,082 | 1 (0.1) | 22.8 | -3,030 | -2,880 | 192 | -45,394 | -38,064 |
| pull_uw_fix15m | 892 | -32 | 7,054 | -0.0 | -1,091 | 1,059 | 2,772 | 1 (0.1) | 18.8 | -3,030 | -2,880 | 155 | -49,115 | -39,850 |
| pull_uw_fix30m | 892 | 7,623 | 6,304 | 1.2 | 3,904 | 3,719 | 3,727 | 1 (0.1) | 12.7 | -3,030 | -2,880 | 93 | -44,050 | -42,440 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 892 | -7,887 | 8,224 | -1.0 | -4,786 | -3,101 | -1,458 | 523 (58.6) | 58.9 | -105 | -264 |
| stop5 | 892 | -6,307 | 7,318 | -0.9 | -3,841 | -2,466 | -238 | 401 (45.0) | 45.3 | -175 | -390 |
| stop7.5 | 892 | -6,562 | 7,813 | -0.8 | -4,611 | -1,951 | -1,198 | 315 (35.3) | 35.9 | -190 | -465 |
| stop10 | 892 | -7,247 | 8,849 | -0.8 | -3,036 | -4,211 | -1,963 | 261 (29.3) | 29.9 | -240 | -615 |
| stop12.5 | 892 | -7,087 | 8,852 | -0.8 | -2,411 | -4,676 | -1,468 | 220 (24.7) | 25.6 | -295 | -520 |
| stop15 | 892 | -6,822 | 8,652 | -0.8 | -2,791 | -4,031 | -1,798 | 188 (21.1) | 22.4 | -330 | -634 |
| stop20 | 892 | -2,217 | 5,280 | -0.4 | -1,461 | -756 | -1,513 | 136 (15.2) | 17.3 | -420 | -819 |
| stop30 | 892 | 1,473 | 5,509 | 0.3 | 1,729 | -256 | -408 | 82 (9.2) | 13.1 | -630 | -1,229 |
| stop45 | 892 | 1,653 | 6,462 | 0.3 | 1,804 | -151 | 1,387 | 48 (5.4) | 11.0 | -925 | -1,824 |
| stop60 | 892 | 3,168 | 5,849 | 0.5 | 3,894 | -726 | 1,937 | 27 (3.0) | 10.2 | -1,240 | -1,574 |
| stop90 | 892 | 10,383 | 4,061 | 2.6 | 4,174 | 6,209 | 1,937 | 6 (0.7) | 9.5 | -1,825 | -1,825 |
| stop120 | 892 | 10,313 | 5,861 | 1.8 | 3,564 | 6,749 | 3,717 | 3 (0.3) | 9.5 | -2,415 | -2,340 |
| stop150 (bare) | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 892 | -6,847 | 10,132 | -0.7 | -4,431 | -2,416 | 1,007 | 1 (0.1) | 30.7 | -3,030 | -2,880 |
| cancel30s | 793 | 8,002 | 7,241 | 1.1 | 5,181 | 2,821 | 2,740 | 2 (0.3) | 9.3 | -3,030 | -2,880 |
| chand4 X | 892 | 78 | 7,583 | 0.0 | -146 | 224 | 387 | 1 (0.1) | 15.2 | -3,030 | -2,880 |
| cool5m | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| cut15m_75pt | 892 | 10,613 | 5,561 | 1.9 | 3,709 | 6,904 | 3,717 | 1 (0.1) | 9.5 | -3,030 | -2,880 |
| dcap1 | 890 | 9,082 | 7,091 | 1.3 | 3,709 | 5,373 | 3,717 | 2 (0.2) | 9.6 | -3,030 | -3,030 |
| imb5s_0.4 | 892 | 9,498 | 5,996 | 1.6 | 3,559 | 5,939 | 4,342 | 1 (0.1) | 12.4 | -3,030 | -2,880 |
| kmax2 | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| part5pt | 892 | 29,915 | 2,852 | 10.5 | 13,789 | 16,126 | 6,412 | 2 (0.2) | 9.8 | -1,582 | -1,432 |
| pull_scratch_fix30m | 892 | 8,413 | 6,729 | 1.3 | 5,539 | 2,874 | 2,232 | 1 (0.1) | 9.0 | -3,030 | -2,880 |
| recov45pt_b2 | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| scr60_b0 | 892 | 8,848 | 7,006 | 1.3 | 3,709 | 5,139 | 3,602 | 2 (0.2) | 9.8 | -3,030 | -2,880 |
| spd37.5pt_30s | 892 | 12,148 | 3,246 | 3.7 | 3,709 | 8,439 | 2,897 | 0 (0.0) | 9.8 | -2,270 | -2,195 |
| step_f50_g75pt | 892 | 9,548 | 5,456 | 1.8 | 2,789 | 6,759 | 3,362 | 1 (0.1) | 9.5 | -3,030 | -2,880 |
| struct4pt X | 892 | -6,902 | 8,688 | -0.8 | -6,526 | -376 | -473 | 0 (0.0) | 42.5 | -630 | -555 |
| stuck30m_best37.5 | 892 | 7,623 | 6,304 | 1.2 | 3,904 | 3,719 | 3,727 | 1 (0.1) | 12.7 | -3,030 | -2,880 |
| sup0.5_5s | 892 | 10,028 | 6,905 | 1.5 | 3,309 | 6,719 | 4,882 | 2 (0.2) | 12.8 | -3,030 | -2,880 |
| swing2pt X | 892 | -612 | 6,793 | -0.1 | -601 | -11 | 2,707 | 1 (0.1) | 21.7 | -3,030 | -2,880 |
| tinst25 | 892 | 12,963 | 6,779 | 1.9 | 4,579 | 8,384 | 4,262 | 2 (0.2) | 9.8 | -3,030 | -2,895 |
| trend0.5 | 751 | 7,620 | 5,212 | 1.5 | 578 | 7,042 | 3,284 | 1 (0.1) | 10.1 | -3,030 | -2,955 |
| ts30m | 892 | 9,083 | 7,006 | 1.3 | 4,239 | 4,844 | 3,622 | 2 (0.2) | 12.3 | -3,030 | -2,880 |
| tstep10m_25 | 892 | 8,863 | 4,740 | 1.9 | 4,049 | 4,814 | 3,607 | 1 (0.1) | 11.4 | -3,030 | -2,880 |
| vol2 | 682 | 9,434 | 3,123 | 3.0 | 3,826 | 5,609 | 2,351 | 0 (0.0) | 11.0 | -1,855 | -1,855 |
| xs2_uw5 | 892 | 5,113 | 3,381 | 1.5 | 2,494 | 2,619 | 307 | 0 (0.0) | 13.6 | -2,270 | -2,195 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 892 | -9,092 | 9,945 | -0.9 | -7,726 | -1,366 | -1,013 | 0 (0.0) | 52.6 | -460 | -435 |
| relay_L2 | 870 | -8,596 | 10,148 | -0.8 | -7,573 | -1,023 | -263 | 0 (0.0) | 52.6 | -430 | -435 |
| relay_L3 | 870 | -8,461 | 10,013 | -0.8 | -7,438 | -1,023 | -263 | 0 (0.0) | 52.6 | -430 | -435 |
| relay_T1 | 892 | -117 | 6,638 | -0.0 | 1,129 | -1,246 | 807 | 1 (0.1) | 32.8 | -3,030 | -2,880 |
| relay_T2 | 892 | -4,822 | 8,250 | -0.6 | -1,291 | -3,531 | 332 | 1 (0.1) | 39.9 | -3,030 | -2,880 |
| relay_LT | 866 | -8,911 | 9,972 | -0.9 | -7,524 | -1,388 | -718 | 0 (0.0) | 59.6 | -460 | -475 |
| relay_scr | 892 | 9,023 | 7,571 | 1.2 | 3,709 | 5,314 | 4,247 | 2 (0.2) | 10.2 | -3,030 | -2,880 |
| relay_spd | 892 | 8,343 | 3,246 | 2.6 | 3,709 | 4,634 | 3,152 | 0 (0.0) | 10.2 | -2,270 | -2,195 |
| relay_struct | 892 | -9,092 | 9,945 | -0.9 | -7,726 | -1,366 | -1,013 | 0 (0.0) | 52.6 | -460 | -435 |
| relay_part | 892 | 10,775 | 4,418 | 2.4 | 3,646 | 7,129 | 3,667 | 2 (0.2) | 9.5 | -2,032 | -1,882 |
| relay_xs | 892 | 1,848 | 4,224 | 0.4 | 2,449 | -601 | -1,088 | 0 (0.0) | 14.2 | -1,660 | -1,585 |
| relay_ts | 892 | 9,083 | 7,006 | 1.3 | 4,239 | 4,844 | 3,622 | 2 (0.2) | 12.3 | -3,030 | -2,880 |
| relay_cutat | 892 | 10,613 | 5,561 | 1.9 | 3,709 | 6,904 | 3,717 | 1 (0.1) | 9.5 | -3,030 | -2,880 |
| relay_stuck | 892 | 7,623 | 6,304 | 1.2 | 3,904 | 3,719 | 3,727 | 1 (0.1) | 12.7 | -3,030 | -2,880 |
| relay_recov | 892 | 8,218 | 6,941 | 1.2 | 3,709 | 4,509 | 2,702 | 2 (0.2) | 9.6 | -3,030 | -2,880 |
| relay_tstep | 892 | 8,863 | 4,740 | 1.9 | 4,049 | 4,814 | 3,607 | 1 (0.1) | 11.4 | -3,030 | -2,880 |
| relay_imb | 892 | 8,673 | 6,386 | 1.4 | 2,679 | 5,994 | 3,867 | 2 (0.2) | 12.6 | -3,030 | -2,880 |
| relay_sup2 | 892 | 7,438 | 6,941 | 1.1 | 1,689 | 5,749 | 3,527 | 2 (0.2) | 12.4 | -3,030 | -2,880 |
| relay_cool | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| relay_kmax | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 2 (0.2) | 9.5 | -3,030 | -2,880 |
| relay_dcap | 890 | 9,082 | 7,091 | 1.3 | 3,709 | 5,373 | 3,717 | 2 (0.2) | 9.6 | -3,030 | -3,030 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 892 | 9,233 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 0.2 | -3,030 | -2,880 | 0.05 (9,233 / -5,502 / 4,136) |
| bell | 888 | 13,697 | 7,250 | 1.9 | 5,618 | 8,079 | 7,667 | 0.6 | -3,030 | -3,015 | 0.05 (13,697 / -3,560 / 5,740) |
| best_single:part5pt | 892 | 29,915 | 2,852 | 10.5 | 13,789 | 16,126 | 6,412 | 0.2 | -1,582 | -1,432 | 0.05 (29,915 / 9,385 / 20,989) |
| stack_b60:part5pt+xs2_uw15 | 892 | 25,243 | 1,354 | 18.6 | 11,434 | 13,809 | 4,272 | 0.0 | -1,210 | -1,135 | 0.05 (25,243 / 7,991 / 19,427) |
| stack_bell:part5pt+xs2_uw5+stop120 | 892 | 29,740 | 1,518 | 19.6 | 14,249 | 15,491 | 5,302 | 0.2 | -1,282 | -1,207 | 0.05 (29,740 / 10,317 / 17,853) |
| foldApick:part5pt | 892 | 29,915 | 2,852 | 10.5 | 13,789 | 16,126 | 6,412 | 0.2 | -1,582 | -1,432 | 0.05 (29,915 / 9,385 / 20,989) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 1.3 -> part5pt 10.5 -> xs2_uw15 18.6

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 1.9 -> part5pt 12.3 -> xs2_uw5 18.6 -> stop120 19.6


---

## IR_LO04 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.0 ($5,997 / DD $5,809) vs bell 2.1 ($13,007 / DD $6,187); best time exit alone by income/DD = tx_none (2.1). Pull rules from the book's own winners' time-to-target: best row pull_mkt_fix10m = 1.0 (income $4,638, DD $4,518) does not beat the bare 60-min row (1.0) and the bell row (2.1).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $16,462, DD $2,163, income/DD 7.6, largest loss $-1,572, worst day $-1,497; fold-A-only pick = part5pt (fold B $10,068).
**Best stack:** part5pt+recov30pt_b7.5+sup0.3_3s -> income $23,777, max DD $1,271, income/DD 18.7, fold A $8,951, fold B $14,826, L6M $7,741, stop-outs 0.0 per 100, largest loss $-1,205, worst day $-1,205, date-shift luck p 0.05 (real 23,777 vs shifted median 6,042 / max 11,923).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, COOL, CUT, DCAP, IMB, KMAX, PULL, SPD, STEP, STRUCT, STUCK, SWING, TINST, TREND, TS, TSTEP, VOL.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. recov30pt_b7.5: RECOV (relay key recov): after an adverse excursion >= 30 pt that recovers to within 7.5 pt of entry, stop to 1 tick beyond that excursion's extreme
3. sup0.3_3s: SUP (relay key sup2, L2-only): under water and the resting size at the first 3 own-side levels (bs3 / as3 of the per-second L2 feed) has stayed below 30% of its mean over the 3 s before the fill (entry value >= 6) for 3 consecutive seconds -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 449 | 13,007 | 6,187 | 2.1 | 4,336 | 8,671 | 7,741 | 1 (0.2) | 3.8 | -3,010 | -2,935 |
| + part5pt | 449 | 21,659 | 2,495 | 8.7 | 8,576 | 13,083 | 7,741 | 1 (0.2) | 3.8 | -1,572 | -1,497 |
| + recov30pt_b7.5 | 451 | 23,165 | 1,280 | 18.1 | 8,576 | 14,589 | 7,741 | 0 (0.0) | 3.8 | -1,280 | -1,280 |
| + sup0.3_3s | 453 | 23,777 | 1,271 | 18.7 | 8,951 | 14,826 | 7,741 | 0 (0.0) | 3.8 | -1,205 | -1,205 |


Vector: irm/IRM_vec_IR_LO04_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_LO04 detail tables

## IR_LO04 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| hold to bell (no time exit) | 449 | 13,007 | 6,187 | 2.1 | 4,336 | 8,671 | 7,741 | 1 (0.2) | 3.8 | -3,010 | -2,935 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 456 | 3,688 | 4,153 | 0.9 | 1,057 | 2,631 | 3,336 | 0 (0.0) | 23.7 | -2,740 | -2,665 |
| tx10m | 455 | 4,688 | 4,518 | 1.0 | 1,107 | 3,581 | 3,226 | 0 (0.0) | 18.5 | -2,365 | -2,290 |
| tx15m | 454 | 3,633 | 5,324 | 0.7 | -74 | 3,706 | 3,256 | 1 (0.2) | 15.4 | -3,010 | -2,935 |
| tx30m | 454 | 1,803 | 8,118 | 0.2 | -154 | 1,956 | 3,201 | 1 (0.2) | 11.7 | -3,010 | -2,935 |
| tx45m | 453 | 5,502 | 6,753 | 0.8 | 3,046 | 2,456 | 3,751 | 1 (0.2) | 9.3 | -3,010 | -2,935 |
| tx60m (bare) | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| tx90m | 451 | 9,067 | 6,833 | 1.3 | 2,076 | 6,991 | 6,151 | 1 (0.2) | 6.0 | -3,010 | -2,935 |
| bell (none) | 449 | 13,007 | 6,187 | 2.1 | 4,336 | 8,671 | 7,741 | 1 (0.2) | 3.8 | -3,010 | -2,935 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 456 | 2,418 | 3,563 | 0.7 | -223 | 2,641 | 2,941 | 0 (0.0) | 24.6 | -2,235 | -2,160 | 139 | -21,408 | -17,603 |
| pull_mkt_p90 | 454 | 1,168 | 6,843 | 0.2 | -1,174 | 2,341 | 2,966 | 1 (0.2) | 17.6 | -3,010 | -2,935 | 87 | -22,071 | -17,091 |
| pull_mkt_p95 | 454 | 1,003 | 8,413 | 0.1 | -569 | 1,571 | 3,486 | 1 (0.2) | 14.8 | -3,010 | -2,935 | 73 | -23,288 | -18,143 |
| pull_mkt_fix2m | 458 | 1,883 | 3,759 | 0.5 | 1,537 | 346 | 1,746 | 0 (0.0) | 31.7 | -2,145 | -1,995 | 197 | -17,733 | -13,319 |
| pull_mkt_fix5m | 456 | 3,588 | 4,268 | 0.8 | 1,097 | 2,491 | 3,331 | 0 (0.0) | 23.7 | -2,825 | -2,750 | 128 | -21,065 | -18,430 |
| pull_mkt_fix10m | 455 | 4,638 | 4,518 | 1.0 | 1,057 | 3,581 | 3,226 | 0 (0.0) | 18.5 | -2,365 | -2,290 | 94 | -22,495 | -20,910 |
| pull_mkt_fix15m | 454 | 3,663 | 5,299 | 0.7 | -69 | 3,731 | 3,256 | 1 (0.2) | 15.4 | -3,010 | -2,935 | 73 | -21,253 | -18,768 |
| pull_mkt_fix30m | 454 | 1,823 | 8,123 | 0.2 | -149 | 1,971 | 3,191 | 1 (0.2) | 11.7 | -3,010 | -2,935 | 53 | -23,972 | -19,647 |
| pull_scratch_p75 | 456 | -367 | 5,728 | -0.1 | -1,393 | 1,026 | 2,576 | 0 (0.0) | 17.1 | -2,975 | -2,900 | 103 | -24,019 | -17,819 |
| pull_scratch_p90 | 454 | 3,743 | 6,293 | 0.6 | 61 | 3,681 | 3,661 | 1 (0.2) | 12.1 | -3,010 | -2,935 | 54 | -13,096 | -11,711 |
| pull_scratch_p95 | 454 | 2,223 | 7,219 | 0.3 | 531 | 1,691 | 2,891 | 1 (0.2) | 11.2 | -3,010 | -2,935 | 46 | -13,193 | -9,983 |
| pull_scratch_fix2m | 458 | 3,273 | 4,314 | 0.8 | 1,792 | 1,481 | 3,086 | 0 (0.0) | 18.6 | -2,170 | -2,020 | 135 | -16,043 | -14,223 |
| pull_scratch_fix5m | 456 | 3,638 | 4,871 | 0.7 | 2,367 | 1,271 | 2,606 | 0 (0.0) | 14.5 | -2,895 | -2,820 | 86 | -20,811 | -19,181 |
| pull_scratch_fix10m | 455 | 2,938 | 5,433 | 0.5 | 282 | 2,656 | 2,906 | 0 (0.0) | 11.9 | -2,975 | -2,900 | 61 | -23,560 | -19,605 |
| pull_scratch_fix15m | 454 | 4,923 | 5,968 | 0.8 | 156 | 4,766 | 3,721 | 1 (0.2) | 10.4 | -3,010 | -2,935 | 44 | -15,628 | -13,298 |
| pull_scratch_fix30m | 454 | 2,128 | 8,378 | 0.3 | 1,391 | 736 | 3,011 | 1 (0.2) | 7.9 | -3,010 | -2,935 | 27 | -16,456 | -12,806 |
| pull_uw_p75 | 456 | 2,288 | 3,568 | 0.6 | -463 | 2,751 | 2,981 | 0 (0.0) | 27.4 | -2,235 | -2,160 | 127 | -22,440 | -18,505 |
| pull_uw_p90 | 454 | 1,018 | 6,993 | 0.1 | -1,324 | 2,341 | 2,966 | 1 (0.2) | 19.2 | -3,010 | -2,935 | 85 | -22,371 | -17,241 |
| pull_uw_p95 | 454 | 793 | 8,413 | 0.1 | -779 | 1,571 | 3,486 | 1 (0.2) | 16.3 | -3,010 | -2,935 | 72 | -23,573 | -18,218 |
| pull_uw_fix2m | 458 | 1,923 | 3,749 | 0.5 | 1,192 | 731 | 2,036 | 0 (0.0) | 34.7 | -2,145 | -1,995 | 162 | -20,324 | -15,949 |
| pull_uw_fix5m | 456 | 3,413 | 4,378 | 0.8 | 937 | 2,476 | 3,331 | 0 (0.0) | 25.2 | -2,825 | -2,750 | 115 | -22,217 | -19,407 |
| pull_uw_fix10m | 455 | 4,278 | 4,463 | 1.0 | 577 | 3,701 | 3,236 | 0 (0.0) | 19.1 | -2,365 | -2,290 | 88 | -23,306 | -21,361 |
| pull_uw_fix15m | 454 | 3,558 | 5,639 | 0.6 | 166 | 3,391 | 3,256 | 1 (0.2) | 15.2 | -3,010 | -2,935 | 68 | -21,734 | -19,144 |
| pull_uw_fix30m | 454 | 1,973 | 8,123 | 0.2 | 1 | 1,971 | 3,191 | 1 (0.2) | 11.7 | -3,010 | -2,935 | 50 | -24,047 | -19,872 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 458 | -182 | 1,290 | -0.1 | 172 | -354 | -359 | 242 (52.8) | 52.8 | -130 | -225 |
| stop5 | 458 | 1,858 | 1,274 | 1.5 | 1,902 | -44 | 606 | 179 (39.1) | 39.1 | -130 | -325 |
| stop7.5 | 458 | 1,738 | 1,466 | 1.2 | 1,332 | 406 | 766 | 141 (30.8) | 30.8 | -180 | -505 |
| stop10 | 458 | 2,528 | 1,596 | 1.6 | 1,122 | 1,406 | 386 | 113 (24.7) | 24.7 | -225 | -410 |
| stop12.5 | 458 | 868 | 2,161 | 0.4 | -313 | 1,181 | 436 | 101 (22.1) | 22.1 | -275 | -515 |
| stop15 | 458 | 48 | 2,835 | 0.0 | -728 | 776 | 491 | 90 (19.7) | 19.7 | -330 | -610 |
| stop20 | 458 | -97 | 3,928 | -0.0 | 592 | -689 | 516 | 69 (15.1) | 15.9 | -420 | -820 |
| stop30 | 458 | 2,373 | 6,196 | 0.4 | -1,243 | 3,616 | 2,286 | 40 (8.7) | 11.4 | -615 | -1,210 |
| stop45 | 455 | 3,673 | 4,934 | 0.7 | 177 | 3,496 | 1,846 | 20 (4.4) | 9.5 | -915 | -1,810 |
| stop60 | 455 | 5,723 | 4,436 | 1.3 | 2,272 | 3,451 | 2,621 | 13 (2.9) | 8.1 | -1,210 | -1,205 |
| stop90 | 453 | 7,937 | 4,394 | 1.8 | 2,276 | 5,661 | 4,701 | 5 (1.1) | 7.5 | -1,815 | -1,810 |
| stop120 | 453 | 5,587 | 6,219 | 0.9 | 1,621 | 3,966 | 4,226 | 3 (0.7) | 7.5 | -2,430 | -2,410 |
| stop150 (bare) | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 | 458 | 3,288 | 4,367 | 0.8 | 1,477 | 1,811 | 3,696 | 0 (0.0) | 24.9 | -2,385 | -2,235 |
| cancel3s | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| chand3 | 457 | 5,813 | 2,243 | 2.6 | 772 | 5,041 | 2,886 | 0 (0.0) | 17.3 | -1,135 | -985 |
| cool5m | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| cut5m_20pt | 453 | 7,882 | 5,771 | 1.4 | 2,912 | 4,971 | 5,421 | 0 (0.0) | 8.4 | -2,825 | -2,750 |
| dcap1 | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| imb10s_0.2 | 455 | 5,833 | 6,398 | 0.9 | 2,002 | 3,831 | 4,741 | 1 (0.2) | 16.3 | -3,010 | -2,935 |
| kmax2 | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| part5pt | 452 | 16,462 | 2,163 | 7.6 | 6,394 | 10,068 | 5,761 | 1 (0.2) | 7.7 | -1,572 | -1,497 |
| pull_mkt_fix10m | 455 | 4,638 | 4,518 | 1.0 | 1,057 | 3,581 | 3,226 | 0 (0.0) | 18.5 | -2,365 | -2,290 |
| recov30pt_b7.5 | 453 | 8,342 | 3,464 | 2.4 | 1,771 | 6,571 | 4,226 | 0 (0.0) | 7.5 | -2,280 | -2,260 |
| scr20_b0 | 455 | 8,288 | 3,222 | 2.6 | 776 | 7,511 | 3,411 | 0 (0.0) | 11.4 | -2,280 | -2,260 |
| spd37.5pt_30s | 453 | 7,282 | 3,629 | 2.0 | 1,641 | 5,641 | 3,331 | 0 (0.0) | 7.7 | -2,390 | -2,390 |
| step_f25_g75pt | 453 | 7,932 | 4,229 | 1.9 | 2,126 | 5,806 | 4,226 | 0 (0.0) | 7.5 | -2,280 | -2,260 |
| struct4pt | 458 | 2,758 | 1,883 | 1.5 | 342 | 2,416 | 2,046 | 0 (0.0) | 34.7 | -435 | -425 |
| stuck15m_best2 | 454 | 7,253 | 4,663 | 1.6 | 906 | 6,346 | 4,906 | 1 (0.2) | 10.8 | -3,010 | -2,935 |
| sup0.5_5s | 454 | 11,868 | 5,116 | 2.3 | 4,451 | 7,416 | 6,011 | 1 (0.2) | 8.8 | -3,010 | -2,935 |
| swing2pt | 457 | 2,958 | 5,043 | 0.6 | 277 | 2,681 | 3,421 | 0 (0.0) | 18.2 | -2,430 | -2,280 |
| tinst50 | 452 | 9,542 | 5,011 | 1.9 | 4,576 | 4,966 | 4,041 | 1 (0.2) | 7.7 | -3,010 | -2,945 |
| trend0.5 | 295 | 3,887 | 2,363 | 1.6 | 1,589 | 2,298 | 1,671 | 0 (0.0) | 9.5 | -2,280 | -2,205 |
| ts10m | 454 | 6,818 | 5,084 | 1.3 | 1,316 | 5,501 | 3,596 | 1 (0.2) | 13.2 | -3,010 | -2,935 |
| tstep5m_50 | 455 | 3,848 | 4,903 | 0.8 | 667 | 3,181 | 3,156 | 0 (0.0) | 19.8 | -2,825 | -2,750 |
| vol2 X | 346 | 1,115 | 4,827 | 0.2 | -559 | 1,674 | 1,446 | 0 (0.0) | 9.5 | -2,280 | -2,260 |
| xs2_uw5 | 455 | 9,188 | 2,779 | 3.3 | 2,742 | 6,446 | 4,671 | 0 (0.0) | 12.5 | -1,075 | -1,075 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 458 | 933 | 1,218 | 0.8 | 737 | 196 | -179 | 0 (0.0) | 43.0 | -430 | -430 |
| relay_L2 | 453 | 1,027 | 1,293 | 0.8 | 782 | 246 | -254 | 0 (0.0) | 42.8 | -430 | -430 |
| relay_L3 | 453 | 285 | 1,293 | 0.2 | 114 | 171 | -254 | 0 (0.0) | 43.3 | -512 | -512 |
| relay_T1 | 455 | 613 | 6,912 | 0.1 | 456 | 156 | 1,421 | 0 (0.0) | 35.2 | -2,255 | -2,255 |
| relay_T2 | 457 | 1,803 | 3,999 | 0.5 | 227 | 1,576 | 1,976 | 0 (0.0) | 39.4 | -1,125 | -1,125 |
| relay_LT | 452 | -483 | 1,733 | -0.3 | 532 | -1,014 | -884 | 0 (0.0) | 52.0 | -430 | -430 |
| relay_scr | 452 | 4,977 | 5,809 | 0.9 | 1,411 | 3,566 | 3,566 | 1 (0.2) | 8.2 | -3,010 | -2,935 |
| relay_spd | 453 | 6,787 | 4,124 | 1.6 | 1,146 | 5,641 | 3,331 | 0 (0.0) | 7.9 | -2,280 | -2,205 |
| relay_struct | 458 | 933 | 1,218 | 0.8 | 737 | 196 | -179 | 0 (0.0) | 43.0 | -430 | -430 |
| relay_part | 452 | 8,520 | 4,461 | 1.9 | 2,749 | 5,771 | 4,871 | 1 (0.2) | 7.5 | -2,057 | -1,982 |
| relay_xs | 456 | 5,683 | 3,321 | 1.7 | 1,477 | 4,206 | 2,881 | 0 (0.0) | 13.8 | -1,075 | -1,075 |
| relay_ts | 452 | 5,102 | 5,864 | 0.9 | 1,141 | 3,961 | 4,081 | 1 (0.2) | 11.1 | -3,010 | -2,935 |
| relay_cutat | 452 | 5,972 | 5,834 | 1.0 | 1,746 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| relay_stuck | 454 | 1,973 | 8,123 | 0.2 | 1 | 1,971 | 3,191 | 1 (0.2) | 11.7 | -3,010 | -2,935 |
| relay_recov | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| relay_tstep | 454 | 4,363 | 6,313 | 0.7 | 971 | 3,391 | 3,816 | 0 (0.0) | 9.9 | -2,365 | -2,290 |
| relay_imb | 452 | 4,817 | 6,164 | 0.8 | 1,341 | 3,476 | 4,711 | 1 (0.2) | 9.5 | -3,010 | -2,935 |
| relay_sup2 | 454 | 9,718 | 5,578 | 1.7 | 3,396 | 6,321 | 5,296 | 1 (0.2) | 8.4 | -3,010 | -2,935 |
| relay_cool | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| relay_kmax | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |
| relay_dcap | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 1 (0.2) | 7.5 | -3,010 | -2,935 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 452 | 5,997 | 5,809 | 1.0 | 1,771 | 4,226 | 4,226 | 0.2 | -3,010 | -2,935 | 0.05 (5,997 / -3,313 / 1,891) |
| bell | 449 | 13,007 | 6,187 | 2.1 | 4,336 | 8,671 | 7,741 | 0.2 | -3,010 | -2,935 | 0.05 (13,007 / -3,561 / 2,408) |
| best_single:part5pt | 452 | 16,462 | 2,163 | 7.6 | 6,394 | 10,068 | 5,761 | 0.2 | -1,572 | -1,497 | 0.05 (16,462 / 5,062 / 8,359) |
| stack_b60:part5pt+recov30pt_b2+tx_none | 450 | 22,869 | 1,284 | 17.8 | 8,576 | 14,293 | 7,741 | 0.0 | -1,280 | -1,280 | 0.05 (22,869 / 6,311 / 11,303) |
| stack_bell:part5pt+recov30pt_b7.5+sup0.3_3s | 453 | 23,777 | 1,271 | 18.7 | 8,951 | 14,826 | 7,741 | 0.0 | -1,205 | -1,205 | 0.05 (23,777 / 6,042 / 11,923) |
| foldApick:part5pt | 452 | 16,462 | 2,163 | 7.6 | 6,394 | 10,068 | 5,761 | 0.2 | -1,572 | -1,497 | 0.05 (16,462 / 5,062 / 8,359) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 1.0 -> part5pt 7.6 -> recov30pt_b2 12.4 -> tx_none 17.8

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 2.1 -> part5pt 8.7 -> recov30pt_b7.5 18.1 -> sup0.3_3s 18.7


---

## IR_NY08 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 1.5 ($22,055 / DD $15,033) vs bell 1.8 ($24,985 / DD $14,235); best time exit alone by income/DD = tx15m (2.1). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix15m = 2.3 (income $25,866, DD $11,013) beats the bare 60-min row (1.5) and the bell row (1.8).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $43,505, DD $4,247, income/DD 10.2, largest loss $-1,572, worst day $-1,572; fold-A-only pick = part5pt (fold B $23,417).
**Best stack:** part5pt+chand4+trend0.5+step_f75_g75pt+cut30m_30pt -> income $43,495, max DD $1,570, income/DD 27.7, fold A $20,750, fold B $22,745, L6M $8,493, stop-outs 0.0 per 100, largest loss $-1,080, worst day $-1,007, date-shift luck p 0.05 (real 43,495 vs shifted median 10,549 / max 20,822).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, COOL, DCAP, IMB, KMAX, RECOV, SPD, STEP, SUP, SWING, TINST, TS, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. chand4: CHAND (relay key chand on 1-minute clock bars; event books have no own bars): once the best open profit > 0 the resting stop trails to best price - 4 x ATR, ATR = mean 1-minute high-low range of the 30 minutes ending 2 s before the signal (fixed per trade); tightens only; if price is already beyond it leave at market
3. trend0.5: TREND (entry side): no entry when the signed move since the session open, in the trade direction, is <= -0.5 x F (F = median high-low range of the previous 20 sessions of the same session code, >= 5 needed): no trade against a day that already moved the other way
4. step_f75_g75pt: STEP (relay key step): best open profit >= 75% of the target -> resting stop to entry - 75 pt
5. cut30m_30pt: CUTAT (relay key cutat): one check at the first second after 30 min in the trade: open P&L <= -30 pt -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 967 | 24,985 | 14,235 | 1.8 | 7,625 | 17,359 | 8,719 | 6 (0.6) | 3.8 | -3,010 | -3,005 |
| + part5pt | 967 | 45,060 | 4,449 | 10.1 | 21,180 | 23,879 | 8,719 | 6 (0.6) | 4.0 | -1,572 | -1,572 |
| + chand4 | 973 | 42,546 | 2,302 | 18.5 | 19,611 | 22,935 | 8,719 | 1 (0.1) | 5.0 | -1,570 | -1,495 |
| + trend0.5 | 921 | 41,785 | 1,853 | 22.6 | 20,253 | 21,532 | 8,493 | 1 (0.1) | 4.9 | -1,570 | -1,495 |
| + step_f75_g75pt | 921 | 42,067 | 1,752 | 24.0 | 20,535 | 21,532 | 8,493 | 1 (0.1) | 4.9 | -1,570 | -1,495 |
| + cut30m_30pt | 921 | 43,495 | 1,570 | 27.7 | 20,750 | 22,745 | 8,493 | 0 (0.0) | 5.0 | -1,080 | -1,007 |


Vector: irm/IRM_vec_IR_NY08_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NY08 detail tables

## IR_NY08 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| hold to bell (no time exit) | 967 | 24,985 | 14,235 | 1.8 | 7,625 | 17,359 | 8,719 | 6 (0.6) | 3.8 | -3,010 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 974 | 6,156 | 8,101 | 0.8 | 3,086 | 3,070 | -316 | 0 (0.0) | 12.1 | -2,315 | -2,315 |
| tx10m | 973 | 12,861 | 8,502 | 1.5 | 6,071 | 6,790 | 4,519 | 1 (0.1) | 8.3 | -3,005 | -2,855 |
| tx15m | 973 | 21,906 | 10,192 | 2.1 | 7,991 | 13,915 | 7,209 | 2 (0.2) | 6.8 | -3,005 | -2,855 |
| tx30m | 970 | 19,970 | 11,838 | 1.7 | 3,731 | 16,239 | 8,454 | 2 (0.2) | 5.5 | -3,005 | -2,855 |
| tx45m | 969 | 22,035 | 15,548 | 1.4 | 3,661 | 18,374 | 8,719 | 3 (0.3) | 4.3 | -3,010 | -2,855 |
| tx60m (bare) | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| tx90m | 967 | 22,105 | 14,695 | 1.5 | 6,330 | 15,774 | 8,719 | 6 (0.6) | 3.9 | -3,010 | -3,005 |
| bell (none) | 967 | 24,985 | 14,235 | 1.8 | 7,625 | 17,359 | 8,719 | 6 (0.6) | 3.8 | -3,010 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 974 | 4,311 | 3,229 | 1.3 | 3,061 | 1,250 | -911 | 0 (0.0) | 22.6 | -1,225 | -1,360 | 244 | -50,496 | -32,301 |
| pull_mkt_p90 | 974 | 6,766 | 7,461 | 0.9 | 4,846 | 1,920 | -906 | 0 (0.0) | 12.9 | -2,480 | -2,480 | 137 | -55,938 | -40,198 |
| pull_mkt_p95 | 973 | 9,721 | 9,737 | 1.0 | 3,401 | 6,320 | 3,999 | 1 (0.1) | 10.4 | -3,005 | -2,855 | 107 | -51,498 | -38,713 |
| pull_mkt_fix2m | 974 | 6,476 | 4,818 | 1.3 | 3,361 | 3,115 | 1,034 | 0 (0.0) | 18.6 | -1,475 | -1,475 | 188 | -52,540 | -36,510 |
| pull_mkt_fix5m | 974 | 5,561 | 8,226 | 0.7 | 2,871 | 2,690 | -466 | 0 (0.0) | 12.2 | -2,335 | -2,335 | 121 | -58,406 | -41,461 |
| pull_mkt_fix10m | 973 | 12,766 | 8,457 | 1.5 | 6,036 | 6,730 | 4,539 | 1 (0.1) | 8.3 | -3,005 | -2,855 | 77 | -50,708 | -40,968 |
| pull_mkt_fix15m | 973 | 21,756 | 10,187 | 2.1 | 7,911 | 13,845 | 7,229 | 2 (0.2) | 6.8 | -3,005 | -2,855 | 60 | -39,635 | -38,885 |
| pull_mkt_fix30m | 970 | 20,035 | 11,873 | 1.7 | 3,761 | 16,274 | 8,454 | 2 (0.2) | 5.5 | -3,005 | -2,855 | 44 | -39,883 | -37,638 |
| pull_scratch_p75 | 974 | 3,191 | 4,523 | 0.7 | 2,226 | 965 | -1,106 | 0 (0.0) | 15.1 | -1,550 | -1,410 | 168 | -51,248 | -34,918 |
| pull_scratch_p90 | 974 | 6,541 | 8,192 | 0.8 | 6,311 | 230 | -2,066 | 0 (0.0) | 8.8 | -2,615 | -2,615 | 94 | -55,530 | -41,400 |
| pull_scratch_p95 | 973 | 17,991 | 12,837 | 1.4 | 3,401 | 14,590 | 8,159 | 1 (0.1) | 6.4 | -3,005 | -2,855 | 66 | -42,649 | -40,424 |
| pull_scratch_fix2m | 974 | 7,806 | 5,455 | 1.4 | 4,101 | 3,705 | -546 | 0 (0.0) | 11.3 | -1,575 | -1,575 | 117 | -50,866 | -39,431 |
| pull_scratch_fix5m | 974 | 9,761 | 7,687 | 1.3 | 6,046 | 3,715 | 1,874 | 0 (0.0) | 7.8 | -2,115 | -1,889 | 77 | -53,848 | -42,223 |
| pull_scratch_fix10m | 973 | 21,516 | 11,817 | 1.8 | 6,816 | 14,700 | 8,239 | 1 (0.1) | 5.0 | -3,005 | -2,855 | 44 | -41,598 | -41,888 |
| pull_scratch_fix15m | 973 | 25,866 | 11,013 | 2.3 | 8,156 | 17,710 | 8,559 | 2 (0.2) | 4.3 | -3,005 | -2,855 | 32 | -33,540 | -37,680 |
| pull_scratch_fix30m | 969 | 21,980 | 14,833 | 1.5 | 5,326 | 16,654 | 8,639 | 2 (0.2) | 4.0 | -3,005 | -2,855 | 20 | -29,062 | -29,722 |
| pull_uw_p75 | 974 | 4,991 | 3,273 | 1.5 | 3,536 | 1,455 | -741 | 0 (0.0) | 22.8 | -1,225 | -1,360 | 225 | -51,244 | -33,729 |
| pull_uw_p90 | 974 | 6,766 | 7,696 | 0.9 | 4,846 | 1,920 | -906 | 0 (0.0) | 13.2 | -2,480 | -2,480 | 129 | -56,539 | -40,800 |
| pull_uw_p95 | 973 | 9,921 | 9,737 | 1.0 | 3,601 | 6,320 | 3,999 | 1 (0.1) | 10.6 | -3,005 | -2,855 | 100 | -51,824 | -39,239 |
| pull_uw_fix2m | 974 | 5,986 | 4,868 | 1.2 | 2,876 | 3,110 | 1,079 | 0 (0.0) | 18.7 | -1,475 | -1,475 | 181 | -53,471 | -36,951 |
| pull_uw_fix5m | 974 | 5,456 | 8,366 | 0.7 | 2,766 | 2,690 | -466 | 0 (0.0) | 12.2 | -2,335 | -2,335 | 118 | -58,676 | -41,626 |
| pull_uw_fix10m | 973 | 12,766 | 8,457 | 1.5 | 6,036 | 6,730 | 4,539 | 1 (0.1) | 8.3 | -3,005 | -2,855 | 77 | -50,708 | -40,968 |
| pull_uw_fix15m | 972 | 20,836 | 11,107 | 1.9 | 6,991 | 13,845 | 7,229 | 2 (0.2) | 6.8 | -3,005 | -2,855 | 60 | -40,480 | -38,885 |
| pull_uw_fix30m | 970 | 20,035 | 11,873 | 1.7 | 3,761 | 16,274 | 8,454 | 2 (0.2) | 5.5 | -3,005 | -2,855 | 44 | -39,883 | -37,638 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 976 | -8,269 | 8,627 | -1.0 | -3,173 | -5,095 | -601 | 571 (58.5) | 58.5 | -240 | -380 |
| stop5 | 975 | -9,719 | 11,111 | -0.9 | -2,494 | -7,225 | -951 | 455 (46.7) | 46.7 | -240 | -459 |
| stop7.5 | 975 | -9,034 | 10,684 | -0.8 | -1,679 | -7,355 | -1,701 | 355 (36.4) | 36.4 | -240 | -629 |
| stop10 | 975 | -4,784 | 7,685 | -0.6 | -224 | -4,560 | -1,976 | 277 (28.4) | 28.5 | -250 | -669 |
| stop12.5 | 975 | 41 | 3,918 | 0.0 | 1,116 | -1,075 | -886 | 220 (22.6) | 22.8 | -285 | -770 |
| stop15 | 974 | 496 | 5,245 | 0.1 | 911 | -415 | -466 | 189 (19.4) | 19.7 | -360 | -915 |
| stop20 | 974 | 5,281 | 4,256 | 1.2 | 7,121 | -1,840 | 49 | 139 (14.3) | 14.7 | -470 | -1,215 |
| stop30 | 974 | 3,071 | 6,451 | 0.5 | 6,771 | -3,700 | -1,521 | 101 (10.4) | 10.9 | -655 | -1,215 |
| stop45 | 973 | 1,636 | 10,023 | 0.2 | 96 | 1,540 | 2,819 | 69 (7.1) | 8.1 | -915 | -1,735 |
| stop60 | 973 | 4,636 | 13,573 | 0.3 | 1,731 | 2,905 | 3,564 | 47 (4.8) | 6.5 | -1,225 | -2,335 |
| stop90 | 972 | 18,831 | 11,228 | 1.7 | 9,096 | 9,735 | 3,059 | 21 (2.2) | 4.4 | -1,815 | -1,815 |
| stop120 | 970 | 16,340 | 14,013 | 1.2 | 4,511 | 11,829 | 3,754 | 14 (1.4) | 4.1 | -2,410 | -2,405 |
| stop150 (bare) | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 974 | 6,771 | 6,199 | 1.1 | 4,151 | 2,620 | -651 | 0 (0.0) | 11.8 | -1,720 | -1,720 |
| cancel10s | 866 | 23,094 | 14,526 | 1.6 | 5,458 | 17,635 | 8,192 | 3 (0.3) | 3.5 | -3,010 | -3,005 |
| chand4 | 973 | 21,541 | 10,380 | 2.1 | 5,526 | 16,015 | 8,719 | 0 (0.0) | 4.8 | -2,770 | -2,695 |
| cool5m | 965 | 21,904 | 15,109 | 1.4 | 5,545 | 16,359 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| cut30m_30pt | 969 | 22,820 | 11,433 | 2.0 | 5,456 | 17,364 | 8,719 | 2 (0.2) | 4.2 | -3,005 | -2,855 |
| dcap1 | 965 | 21,904 | 15,109 | 1.4 | 5,545 | 16,359 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| imb10s_0.3 | 969 | 21,615 | 15,638 | 1.4 | 5,276 | 16,339 | 8,719 | 4 (0.4) | 4.5 | -3,010 | -3,005 |
| kmax2 | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| part5pt | 967 | 43,505 | 4,247 | 10.2 | 20,088 | 23,417 | 8,719 | 4 (0.4) | 4.1 | -1,572 | -1,572 |
| pull_scratch_fix15m | 973 | 25,866 | 11,013 | 2.3 | 8,156 | 17,710 | 8,559 | 2 (0.2) | 4.3 | -3,005 | -2,855 |
| recov10pt_b7.5 | 974 | 10,911 | 7,770 | 1.4 | 176 | 10,735 | 4,039 | 2 (0.2) | 14.5 | -3,010 | -3,005 |
| scr20_b15 | 972 | 13,486 | 6,509 | 2.1 | 8,876 | 4,609 | 2,414 | 1 (0.1) | 14.6 | -3,005 | -3,005 |
| spd15pt_60s X | 973 | 2,851 | 5,547 | 0.5 | 5,171 | -2,320 | -56 | 0 (0.0) | 16.3 | -990 | -1,455 |
| step_f75_g75pt | 968 | 24,780 | 13,458 | 1.8 | 7,196 | 17,584 | 8,719 | 3 (0.3) | 3.9 | -3,010 | -3,005 |
| struct1pt | 973 | 18,991 | 8,000 | 2.4 | 7,451 | 11,540 | 7,994 | 0 (0.0) | 5.4 | -2,170 | -2,405 |
| stuck15m_best2 | 969 | 28,190 | 9,588 | 2.9 | 14,176 | 14,014 | 7,459 | 2 (0.2) | 4.9 | -3,005 | -2,855 |
| sup0.3_3s | 969 | 20,690 | 16,093 | 1.3 | 4,536 | 16,154 | 8,589 | 4 (0.4) | 4.6 | -3,010 | -3,005 |
| swing1pt | 974 | 9,551 | 7,016 | 1.4 | 6,821 | 2,730 | 1,274 | 0 (0.0) | 9.7 | -2,130 | -1,904 |
| tinst50 | 958 | 23,313 | 14,758 | 1.6 | 6,309 | 17,004 | 9,144 | 4 (0.4) | 4.5 | -3,010 | -3,005 |
| trend0.5 | 916 | 27,967 | 10,172 | 2.7 | 10,707 | 17,259 | 8,493 | 3 (0.3) | 3.7 | -3,010 | -3,005 |
| ts15m | 969 | 22,535 | 14,653 | 1.5 | 5,781 | 16,754 | 8,689 | 4 (0.4) | 4.6 | -3,010 | -3,005 |
| tstep15m_50 | 972 | 22,456 | 10,253 | 2.2 | 6,956 | 15,500 | 8,454 | 2 (0.2) | 5.6 | -3,005 | -2,855 |
| vol2 | 783 | 11,305 | 12,329 | 0.9 | 4,567 | 6,739 | 5,111 | 3 (0.4) | 4.7 | -3,010 | -3,005 |
| xs1_uw15 | 973 | 8,406 | 6,947 | 1.2 | 3,351 | 5,055 | 1,969 | 0 (0.0) | 10.9 | -1,910 | -2,020 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 973 | 23,753 | 6,532 | 3.6 | 9,949 | 13,805 | 7,994 | 0 (0.0) | 5.4 | -1,600 | -1,930 |
| relay_L2 | 972 | 9,831 | 7,970 | 1.2 | 2,783 | 7,047 | 3,159 | 0 (0.0) | 9.2 | -1,600 | -1,360 |
| relay_L3 | 972 | 3,393 | 9,330 | 0.4 | 1,681 | 1,712 | 1,609 | 0 (0.0) | 10.1 | -1,435 | -1,722 |
| relay_T1 | 974 | 6,481 | 7,888 | 0.8 | -1,489 | 7,970 | 2,499 | 0 (0.0) | 28.4 | -1,755 | -1,755 |
| relay_T2 | 975 | -434 | 7,501 | -0.1 | -234 | -200 | 79 | 0 (0.0) | 30.8 | -1,600 | -1,600 |
| relay_LT | 942 | 2,718 | 6,782 | 0.4 | 478 | 2,240 | 1,541 | 0 (0.0) | 29.0 | -1,450 | -1,550 |
| relay_scr | 968 | 16,115 | 17,178 | 0.9 | 1,741 | 14,374 | 7,269 | 4 (0.4) | 6.5 | -3,010 | -3,005 |
| relay_spd | 969 | 7,430 | 16,253 | 0.5 | 1,636 | 5,794 | 4,169 | 1 (0.1) | 6.1 | -3,005 | -3,005 |
| relay_struct | 973 | 18,991 | 8,000 | 2.4 | 7,451 | 11,540 | 7,994 | 0 (0.0) | 5.4 | -2,170 | -2,405 |
| relay_part | 967 | 31,117 | 9,696 | 3.2 | 11,805 | 19,312 | 8,719 | 4 (0.4) | 3.9 | -2,025 | -1,997 |
| relay_xs | 971 | 7,695 | 12,493 | 0.6 | -954 | 8,650 | 3,819 | 2 (0.2) | 8.4 | -3,010 | -2,855 |
| relay_ts | 968 | 21,510 | 15,158 | 1.4 | 5,336 | 16,174 | 8,684 | 4 (0.4) | 4.0 | -3,010 | -3,005 |
| relay_cutat | 967 | 22,205 | 14,883 | 1.5 | 5,770 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| relay_stuck | 970 | 20,035 | 11,873 | 1.7 | 3,761 | 16,274 | 8,454 | 2 (0.2) | 5.5 | -3,005 | -2,855 |
| relay_recov | 968 | 21,070 | 16,478 | 1.3 | 4,176 | 16,894 | 8,719 | 4 (0.4) | 4.1 | -3,010 | -3,005 |
| relay_tstep | 972 | 21,751 | 11,418 | 1.9 | 5,131 | 16,620 | 8,719 | 1 (0.1) | 4.9 | -3,005 | -2,855 |
| relay_imb | 969 | 21,615 | 15,638 | 1.4 | 5,276 | 16,339 | 8,719 | 4 (0.4) | 4.5 | -3,010 | -3,005 |
| relay_sup2 | 969 | 19,545 | 17,268 | 1.1 | 3,296 | 16,249 | 8,589 | 4 (0.4) | 4.7 | -3,010 | -3,005 |
| relay_cool | 965 | 21,904 | 15,109 | 1.4 | 5,545 | 16,359 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| relay_kmax | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |
| relay_dcap | 965 | 21,904 | 15,109 | 1.4 | 5,545 | 16,359 | 8,719 | 4 (0.4) | 3.9 | -3,010 | -3,005 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 967 | 22,055 | 15,033 | 1.5 | 5,620 | 16,434 | 8,719 | 0.4 | -3,010 | -3,005 | 0.05 (22,055 / -8,329 / 8,463) |
| bell | 967 | 24,985 | 14,235 | 1.8 | 7,625 | 17,359 | 8,719 | 0.6 | -3,010 | -3,005 | 0.05 (24,985 / -7,735 / 7,906) |
| best_single:part5pt | 967 | 43,505 | 4,247 | 10.2 | 20,088 | 23,417 | 8,719 | 0.4 | -1,572 | -1,572 | 0.05 (43,505 / 11,872 / 27,203) |
| stack_b60:part5pt+chand4+trend0.5+step_f75_g75pt+cut30m_30pt | 921 | 43,495 | 1,570 | 27.7 | 20,750 | 22,745 | 8,493 | 0.0 | -1,080 | -1,007 | 0.05 (43,495 / 10,409 / 20,757) |
| stack_bell:part5pt+chand4+trend0.5+step_f75_g75pt+cut30m_30pt | 921 | 43,495 | 1,570 | 27.7 | 20,750 | 22,745 | 8,493 | 0.0 | -1,080 | -1,007 | 0.05 (43,495 / 10,549 / 20,822) |
| foldApick:part5pt | 967 | 43,505 | 4,247 | 10.2 | 20,088 | 23,417 | 8,719 | 0.4 | -1,572 | -1,572 | 0.05 (43,505 / 11,872 / 27,203) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 1.5 -> part5pt 10.2 -> chand4 18.5 -> trend0.5 22.6 -> step_f75_g75pt 24.1 -> cut30m_30pt 27.7

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 1.8 -> part5pt 10.1 -> chand4 18.5 -> trend0.5 22.6 -> step_f75_g75pt 24.0 -> cut30m_30pt 27.7


---

## IR_NP01 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 2.2 ($17,692 / DD $8,018) vs bell 2.7 ($21,627 / DD $8,139); best time exit alone by income/DD = tx_none (2.7). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix15m = 2.5 (income $15,918, DD $6,298) does not beat the bare 60-min row (2.2) and the bell row (2.7).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $27,507, DD $2,679, income/DD 10.3, largest loss $-1,030, worst day $-1,022; fold-A-only pick = part5pt (fold B $17,716).
**Best stack:** cancel5s+part5pt+stuck30m_best2 -> income $24,917, max DD $667, income/DD 37.3, fold A $12,143, fold B $12,774, L6M $5,413, stop-outs 0.0 per 100, largest loss $-667, worst day $-595, date-shift luck p 0.05 (real 24,917 vs shifted median 5,110 / max 13,557).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, COOL, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STEP, STRUCT, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. cancel5s: CANCEL: an unfilled entry order is cancelled after 5 s (base 60 s)
2. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
3. stuck30m_best2: STUCK: after 30 min, best open profit < 2 pt and open < 0 -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 389 | 21,627 | 8,139 | 2.7 | 3,703 | 17,924 | 6,910 | 1 (0.3) | 5.4 | -3,005 | -3,005 |
| + cancel5s | 280 | 24,595 | 1,955 | 12.6 | 11,513 | 13,082 | 5,413 | 0 (0.0) | 3.9 | -1,955 | -1,840 |
| + part5pt | 280 | 27,200 | 1,030 | 26.4 | 13,476 | 13,724 | 5,413 | 0 (0.0) | 3.9 | -1,030 | -915 |
| + stuck30m_best2 | 280 | 24,917 | 667 | 37.3 | 12,143 | 12,774 | 5,413 | 0 (0.0) | 5.7 | -667 | -595 |


Vector: irm/IRM_vec_IR_NP01_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NP01 detail tables

## IR_NP01 (T 6 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| hold to bell (no time exit) | 389 | 21,627 | 8,139 | 2.7 | 3,703 | 17,924 | 6,910 | 1 (0.3) | 5.4 | -3,005 | -3,005 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 403 | 3,434 | 4,233 | 0.8 | 150 | 3,285 | 2,300 | 0 (0.0) | 26.3 | -1,695 | -1,580 |
| tx10m | 399 | 10,824 | 5,253 | 2.1 | 1,584 | 9,240 | 4,945 | 0 (0.0) | 18.5 | -1,460 | -1,460 |
| tx15m | 398 | 10,124 | 6,683 | 1.5 | 14 | 10,110 | 5,150 | 0 (0.0) | 16.1 | -1,560 | -1,694 |
| tx30m | 392 | 14,593 | 5,914 | 2.5 | 1,404 | 13,189 | 6,175 | 0 (0.0) | 11.2 | -1,630 | -1,630 |
| tx45m | 390 | 16,692 | 6,579 | 2.5 | 1,008 | 15,684 | 6,470 | 0 (0.0) | 9.7 | -2,245 | -2,245 |
| tx60m (bare) | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| tx90m | 389 | 18,057 | 10,144 | 1.8 | 1,628 | 16,429 | 6,910 | 0 (0.0) | 6.7 | -2,495 | -2,495 |
| bell (none) | 389 | 21,627 | 8,139 | 2.7 | 3,703 | 17,924 | 6,910 | 1 (0.3) | 5.4 | -3,005 | -3,005 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 413 | 1,541 | 3,828 | 0.4 | -1,394 | 2,935 | 1,630 | 0 (0.0) | 34.1 | -1,650 | -1,535 | 155 | -26,865 | -10,023 |
| pull_mkt_p90 | 408 | 7,160 | 6,588 | 1.1 | -1,794 | 8,955 | 4,785 | 0 (0.0) | 23.5 | -2,030 | -2,030 | 96 | -25,340 | -14,232 |
| pull_mkt_p95 | 403 | 11,889 | 6,038 | 2.0 | 505 | 11,384 | 5,490 | 0 (0.0) | 20.3 | -2,060 | -2,060 | 81 | -21,762 | -15,844 |
| pull_mkt_fix2m | 411 | 516 | 4,429 | 0.1 | -1,305 | 1,821 | 550 | 0 (0.0) | 36.5 | -1,105 | -1,010 | 176 | -25,242 | -7,144 |
| pull_mkt_fix5m | 403 | 3,464 | 4,248 | 0.8 | 160 | 3,305 | 2,385 | 0 (0.0) | 26.3 | -1,690 | -1,575 | 112 | -28,742 | -13,823 |
| pull_mkt_fix10m | 399 | 10,764 | 5,188 | 2.1 | 1,614 | 9,150 | 4,925 | 0 (0.0) | 18.5 | -1,450 | -1,450 | 73 | -23,733 | -16,229 |
| pull_mkt_fix15m | 398 | 10,179 | 6,713 | 1.5 | 14 | 10,165 | 5,175 | 0 (0.0) | 16.1 | -1,585 | -1,654 | 60 | -25,315 | -17,226 |
| pull_mkt_fix30m | 392 | 14,538 | 5,939 | 2.4 | 1,359 | 13,179 | 6,175 | 0 (0.0) | 11.2 | -1,630 | -1,630 | 37 | -22,914 | -19,644 |
| pull_scratch_p75 | 412 | 3,516 | 4,362 | 0.8 | -1,104 | 4,620 | 2,450 | 0 (0.0) | 22.6 | -1,840 | -1,725 | 105 | -24,653 | -14,095 |
| pull_scratch_p90 | 406 | 11,795 | 6,938 | 1.7 | -984 | 12,779 | 5,765 | 0 (0.0) | 14.5 | -2,055 | -2,055 | 58 | -20,411 | -15,677 |
| pull_scratch_p95 | 402 | 11,919 | 8,288 | 1.4 | -2,255 | 14,174 | 5,735 | 0 (0.0) | 13.7 | -2,110 | -2,110 | 52 | -20,662 | -16,923 |
| pull_scratch_fix2m | 409 | 935 | 4,647 | 0.2 | -665 | 1,600 | 950 | 0 (0.0) | 23.2 | -1,150 | -1,064 | 121 | -24,446 | -10,392 |
| pull_scratch_fix5m | 401 | 3,649 | 6,307 | 0.6 | -616 | 4,265 | 2,725 | 0 (0.0) | 16.7 | -1,840 | -1,725 | 73 | -28,378 | -16,684 |
| pull_scratch_fix10m | 399 | 12,099 | 6,583 | 1.8 | 869 | 11,230 | 6,545 | 0 (0.0) | 12.0 | -1,890 | -1,775 | 47 | -22,272 | -16,853 |
| pull_scratch_fix15m | 396 | 15,918 | 6,298 | 2.5 | 3,304 | 12,614 | 5,725 | 0 (0.0) | 8.8 | -1,890 | -1,775 | 31 | -19,325 | -18,030 |
| pull_scratch_fix30m | 392 | 14,768 | 7,219 | 2.0 | -196 | 14,964 | 6,790 | 0 (0.0) | 7.9 | -2,110 | -2,110 | 23 | -21,801 | -19,406 |
| pull_uw_p75 | 410 | 2,571 | 3,143 | 0.8 | -224 | 2,795 | 1,540 | 0 (0.0) | 33.9 | -1,650 | -1,535 | 137 | -27,563 | -11,750 |
| pull_uw_p90 | 407 | 7,560 | 6,553 | 1.2 | -1,395 | 8,955 | 4,785 | 0 (0.0) | 23.8 | -2,030 | -2,030 | 90 | -25,516 | -14,808 |
| pull_uw_p95 | 403 | 12,249 | 6,038 | 2.0 | 865 | 11,384 | 5,490 | 0 (0.0) | 20.8 | -2,060 | -2,060 | 77 | -21,863 | -16,189 |
| pull_uw_fix2m | 411 | 1,146 | 4,219 | 0.3 | -1,035 | 2,181 | 620 | 0 (0.0) | 37.7 | -1,105 | -1,010 | 152 | -27,376 | -9,908 |
| pull_uw_fix5m | 403 | 3,819 | 4,373 | 0.9 | 250 | 3,570 | 2,480 | 0 (0.0) | 26.8 | -1,690 | -1,575 | 104 | -29,308 | -14,744 |
| pull_uw_fix10m | 398 | 10,709 | 4,988 | 2.1 | 1,559 | 9,150 | 4,925 | 0 (0.0) | 18.8 | -1,450 | -1,450 | 68 | -24,249 | -16,690 |
| pull_uw_fix15m | 397 | 10,029 | 6,713 | 1.5 | -216 | 10,245 | 5,185 | 0 (0.0) | 16.1 | -1,585 | -1,654 | 56 | -25,811 | -17,687 |
| pull_uw_fix30m | 392 | 14,613 | 5,864 | 2.5 | 1,434 | 13,179 | 6,175 | 0 (0.0) | 11.2 | -1,630 | -1,630 | 36 | -22,954 | -19,759 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 430 | -6,856 | 7,189 | -1.0 | -2,398 | -4,458 | -939 | 307 (71.4) | 71.9 | -150 | -524 |
| stop5 | 424 | -6,087 | 7,187 | -0.8 | -1,964 | -4,123 | -1,449 | 246 (58.0) | 58.5 | -150 | -734 |
| stop7.5 | 416 | -3,473 | 5,264 | -0.7 | -1,939 | -1,534 | -334 | 188 (45.2) | 45.7 | -185 | -929 |
| stop10 | 411 | -3,424 | 5,217 | -0.7 | -1,820 | -1,604 | 60 | 157 (38.2) | 38.7 | -270 | -1,229 |
| stop12.5 | 407 | -2,475 | 4,168 | -0.6 | -2,210 | -265 | -250 | 132 (32.4) | 32.9 | -300 | -1,274 |
| stop15 | 404 | -1,300 | 3,007 | -0.4 | -716 | -585 | 55 | 112 (27.7) | 28.5 | -325 | -809 |
| stop20 | 400 | 559 | 3,563 | 0.2 | 979 | -420 | -730 | 86 (21.5) | 22.2 | -425 | -1,109 |
| stop30 | 397 | 3,064 | 6,868 | 0.4 | -1,436 | 4,500 | 2,705 | 55 (13.9) | 15.9 | -615 | -1,709 |
| stop45 | 391 | 5,233 | 7,053 | 0.7 | -1,937 | 7,169 | 2,820 | 34 (8.7) | 11.8 | -915 | -1,700 |
| stop60 | 390 | 4,932 | 11,263 | 0.4 | -5,857 | 10,789 | 5,590 | 22 (5.6) | 10.3 | -1,210 | -2,295 |
| stop90 | 390 | 15,282 | 8,508 | 1.8 | 513 | 14,769 | 4,990 | 5 (1.3) | 8.2 | -1,805 | -1,805 |
| stop120 | 390 | 16,717 | 8,993 | 1.9 | 28 | 16,689 | 6,910 | 1 (0.3) | 7.9 | -2,405 | -2,405 |
| stop150 (bare) | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 | 401 | 2,484 | 4,213 | 0.6 | 249 | 2,235 | 1,585 | 0 (0.0) | 26.4 | -1,505 | -1,390 |
| cancel3s | 249 | 17,050 | 2,001 | 8.5 | 5,825 | 11,225 | 5,067 | 0 (0.0) | 5.6 | -1,955 | -1,840 |
| chand4 X | 391 | 8,493 | 8,328 | 1.0 | -3,191 | 11,684 | 5,135 | 0 (0.0) | 11.5 | -1,955 | -1,840 |
| cool5m | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| cut5m_10pt | 397 | 9,249 | 2,983 | 3.1 | 3,884 | 5,365 | 3,055 | 0 (0.0) | 16.1 | -1,690 | -1,575 |
| dcap1 | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| imb10s_0.3 | 390 | 17,567 | 8,174 | 2.1 | 548 | 17,019 | 6,910 | 0 (0.0) | 8.7 | -1,955 | -1,935 |
| kmax1 | 386 | 18,407 | 7,073 | 2.6 | 1,833 | 16,574 | 6,910 | 0 (0.0) | 7.8 | -1,955 | -1,935 |
| part5pt | 390 | 27,507 | 2,679 | 10.3 | 9,791 | 17,716 | 6,910 | 0 (0.0) | 8.5 | -1,030 | -1,022 |
| pull_scratch_fix15m | 396 | 15,918 | 6,298 | 2.5 | 3,304 | 12,614 | 5,725 | 0 (0.0) | 8.8 | -1,890 | -1,775 |
| recov45pt_b2 X | 390 | 16,622 | 8,448 | 2.0 | -67 | 16,689 | 6,910 | 0 (0.0) | 8.2 | -1,955 | -1,935 |
| scr60_b15 | 390 | 16,592 | 6,368 | 2.6 | 1,513 | 15,079 | 6,475 | 0 (0.0) | 10.3 | -1,935 | -1,935 |
| spd37.5pt_30s | 390 | 16,812 | 8,018 | 2.1 | 1,003 | 15,809 | 6,030 | 0 (0.0) | 8.2 | -1,955 | -1,935 |
| step_f75_g75pt | 390 | 17,267 | 8,264 | 2.1 | 578 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| struct4pt | 401 | 4,559 | 2,188 | 2.1 | 1,469 | 3,090 | 1,165 | 0 (0.0) | 24.7 | -1,660 | -1,545 |
| stuck30m_best2 | 391 | 19,303 | 5,728 | 3.4 | 3,954 | 15,349 | 6,910 | 0 (0.0) | 8.4 | -1,935 | -1,935 |
| sup0.5_5s | 391 | 17,923 | 7,788 | 2.3 | 1,234 | 16,689 | 6,910 | 0 (0.0) | 8.2 | -1,955 | -1,935 |
| swing1pt X | 400 | 4,559 | 4,678 | 1.0 | -551 | 5,110 | 2,435 | 0 (0.0) | 22.2 | -1,855 | -1,740 |
| runner25 | 385 | 17,724 | 8,170 | 2.2 | 1,006 | 16,718 | 6,587 | 0 (0.0) | 7.8 | -1,955 | -1,935 |
| trend1 X | 369 | 15,274 | 8,300 | 1.8 | -263 | 15,537 | 6,449 | 0 (0.0) | 8.4 | -1,955 | -1,935 |
| ts10m | 397 | 17,934 | 6,908 | 2.6 | 2,224 | 15,709 | 6,620 | 0 (0.0) | 11.8 | -1,955 | -1,935 |
| tstep15m_25 | 390 | 17,707 | 7,189 | 2.5 | 1,473 | 16,234 | 6,910 | 0 (0.0) | 8.2 | -1,630 | -1,630 |
| vol2 X | 302 | 10,113 | 6,575 | 1.5 | -151 | 10,264 | 4,722 | 0 (0.0) | 9.6 | -1,935 | -1,935 |
| xs1_uw5 | 401 | 5,939 | 3,013 | 2.0 | 2,674 | 3,265 | 2,830 | 0 (0.0) | 23.7 | -1,415 | -1,300 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 404 | 2,480 | 2,501 | 1.0 | 1,079 | 1,400 | 350 | 0 (0.0) | 29.5 | -1,255 | -1,159 |
| relay_L2 | 392 | 1,098 | 3,317 | 0.3 | -387 | 1,485 | 930 | 0 (0.0) | 30.9 | -770 | -1,159 |
| relay_L3 | 392 | 1,538 | 2,877 | 0.5 | 53 | 1,485 | 930 | 0 (0.0) | 30.6 | -770 | -1,159 |
| relay_T1 | 402 | 5,889 | 8,187 | 0.7 | -876 | 6,765 | 3,710 | 0 (0.0) | 33.3 | -1,755 | -1,755 |
| relay_T2 | 408 | 620 | 5,725 | 0.1 | -2,155 | 2,775 | 3,070 | 0 (0.0) | 38.5 | -1,505 | -1,395 |
| relay_LT | 388 | 2,982 | 1,951 | 1.5 | 2,733 | 249 | -100 | 0 (0.0) | 44.8 | -770 | -770 |
| relay_scr | 390 | 16,592 | 6,368 | 2.6 | 1,513 | 15,079 | 6,475 | 0 (0.0) | 10.3 | -1,935 | -1,935 |
| relay_spd | 390 | 15,632 | 7,458 | 2.1 | 1,563 | 14,069 | 5,255 | 0 (0.0) | 8.7 | -1,935 | -1,935 |
| relay_struct | 404 | 2,185 | 2,586 | 0.8 | 994 | 1,190 | 140 | 0 (0.0) | 29.5 | -1,465 | -1,350 |
| relay_part | 390 | 17,772 | 7,775 | 2.3 | 1,398 | 16,374 | 6,910 | 0 (0.0) | 8.2 | -1,555 | -1,695 |
| relay_xs | 395 | 9,743 | 5,369 | 1.8 | -126 | 9,869 | 4,355 | 0 (0.0) | 14.2 | -1,415 | -1,394 |
| relay_ts | 392 | 17,728 | 7,243 | 2.4 | 1,269 | 16,459 | 6,815 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| relay_cutat | 390 | 17,537 | 8,173 | 2.1 | 848 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| relay_stuck | 392 | 14,613 | 5,864 | 2.5 | 1,434 | 13,179 | 6,175 | 0 (0.0) | 11.2 | -1,630 | -1,630 |
| relay_recov | 390 | 15,652 | 9,418 | 1.7 | -1,037 | 16,689 | 6,910 | 0 (0.0) | 8.5 | -1,935 | -1,935 |
| relay_tstep | 392 | 14,948 | 7,243 | 2.1 | 629 | 14,319 | 6,330 | 0 (0.0) | 10.2 | -1,755 | -1,755 |
| relay_imb | 390 | 17,567 | 8,174 | 2.1 | 548 | 17,019 | 6,910 | 0 (0.0) | 8.7 | -1,955 | -1,935 |
| relay_sup2 | 391 | 17,383 | 7,773 | 2.2 | 1,249 | 16,134 | 6,570 | 0 (0.0) | 8.4 | -1,955 | -1,935 |
| relay_cool | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| relay_kmax | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |
| relay_dcap | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0 (0.0) | 7.9 | -1,955 | -1,935 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 390 | 17,692 | 8,018 | 2.2 | 1,003 | 16,689 | 6,910 | 0.0 | -1,955 | -1,935 | 0.05 (17,692 / -2,462 / 8,963) |
| bell | 389 | 21,627 | 8,139 | 2.7 | 3,703 | 17,924 | 6,910 | 0.3 | -3,005 | -3,005 | 0.05 (21,627 / -2,362 / 12,743) |
| best_single:part5pt | 390 | 27,507 | 2,679 | 10.3 | 9,791 | 17,716 | 6,910 | 0.0 | -1,030 | -1,022 | 0.05 (27,507 / 8,660 / 16,643) |
| stack_b60:part5pt+cancel10s+stuck30m_best2 | 333 | 26,486 | 667 | 39.7 | 12,276 | 14,210 | 5,236 | 0.0 | -667 | -617 | 0.05 (26,486 / 5,667 / 13,803) |
| stack_bell:cancel5s+part5pt+stuck30m_best2 | 280 | 24,917 | 667 | 37.3 | 12,143 | 12,774 | 5,413 | 0.0 | -667 | -595 | 0.05 (24,917 / 5,110 / 13,557) |
| foldApick:part5pt | 390 | 27,507 | 2,679 | 10.3 | 9,791 | 17,716 | 6,910 | 0.0 | -1,030 | -1,022 | 0.05 (27,507 / 8,660 / 16,643) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 2.2 -> part5pt 10.3 -> cancel10s 24.8 -> stuck30m_best2 39.7

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 2.7 -> cancel5s 12.6 -> part5pt 26.4 -> stuck30m_best2 37.3


---

## IR_NP02 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 3.5 ($15,932 / DD $4,545) vs bell 4.0 ($20,127 / DD $5,015); best time exit alone by income/DD = tx_none (4.0). Pull rules from the book's own winners' time-to-target: best row pull_scratch_p95 = 3.2 (income $12,158, DD $3,844) does not beat the bare 60-min row (3.5) and the bell row (4.0).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $27,112, DD $1,590, income/DD 17.1, largest loss $-1,590, worst day $-1,515; fold-A-only pick = part5pt (fold B $12,262).
**Best stack:** part5pt+stuck15m_best2 -> income $26,715, max DD $1,344, income/DD 19.9, fold A $15,205, fold B $11,510, L6M $3,947, stop-outs 0.0 per 100, largest loss $-1,232, worst day $-1,232, date-shift luck p 0.05 (real 26,715 vs shifted median 8,539 / max 21,437).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CANCEL, CHAND, COOL, CUT, DCAP, IMB, KMAX, PULL, RECOV, SCR, SPD, STEP, STRUCT, SUP, SWING, TINST, TREND, TS, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. stuck15m_best2: STUCK: after 15 min, best open profit < 2 pt and open < 0 -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 605 | 20,127 | 5,015 | 4.0 | 12,760 | 7,367 | 4,352 | 1 (0.2) | 4.5 | -3,005 | -2,930 |
| + part5pt | 605 | 29,964 | 1,791 | 16.7 | 17,285 | 12,680 | 4,897 | 1 (0.2) | 4.6 | -1,590 | -1,515 |
| + stuck15m_best2 | 610 | 26,715 | 1,344 | 19.9 | 15,205 | 11,510 | 3,947 | 0 (0.0) | 7.2 | -1,232 | -1,232 |


Vector: irm/IRM_vec_IR_NP02_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NP02 detail tables

## IR_NP02 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| hold to bell (no time exit) | 605 | 20,127 | 5,015 | 4.0 | 12,760 | 7,367 | 4,352 | 1 (0.2) | 4.5 | -3,005 | -2,930 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 628 | -955 | 5,860 | -0.2 | -1,683 | 728 | 627 | 0 (0.0) | 19.4 | -1,390 | -2,379 |
| tx10m | 627 | 4,605 | 4,369 | 1.1 | 517 | 4,088 | 1,212 | 0 (0.0) | 13.7 | -1,850 | -1,624 |
| tx15m | 624 | 6,020 | 4,141 | 1.5 | 2,177 | 3,843 | 1,687 | 0 (0.0) | 11.4 | -1,730 | -1,504 |
| tx30m | 612 | 10,998 | 4,258 | 2.6 | 4,781 | 6,217 | 3,642 | 1 (0.2) | 8.2 | -3,005 | -2,930 |
| tx45m | 609 | 14,202 | 4,385 | 3.2 | 7,195 | 7,007 | 4,352 | 1 (0.2) | 6.2 | -3,005 | -2,930 |
| tx60m (bare) | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| tx90m | 605 | 16,042 | 4,390 | 3.7 | 8,395 | 7,647 | 4,352 | 1 (0.2) | 5.1 | -3,005 | -2,930 |
| bell (none) | 605 | 20,127 | 5,015 | 4.0 | 12,760 | 7,367 | 4,352 | 1 (0.2) | 4.5 | -3,005 | -2,930 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 630 | 421 | 3,956 | 0.1 | 403 | 18 | 1,147 | 0 (0.0) | 25.4 | -1,470 | -2,289 | 178 | -31,632 | -14,992 |
| pull_mkt_p90 | 626 | 2,120 | 5,311 | 0.4 | -648 | 2,768 | 1,007 | 0 (0.0) | 17.3 | -1,985 | -1,759 | 112 | -33,657 | -18,943 |
| pull_mkt_p95 | 618 | 4,179 | 4,963 | 0.8 | -704 | 4,883 | 1,152 | 0 (0.0) | 12.8 | -2,250 | -2,175 | 79 | -29,982 | -17,778 |
| pull_mkt_fix2m | 630 | -2,309 | 5,184 | -0.4 | -197 | -2,112 | 252 | 0 (0.0) | 27.5 | -1,190 | -2,114 | 195 | -33,309 | -14,090 |
| pull_mkt_fix5m | 628 | -1,060 | 5,880 | -0.2 | -1,643 | 583 | 512 | 0 (0.0) | 19.4 | -1,380 | -2,459 | 120 | -36,416 | -18,221 |
| pull_mkt_fix10m | 627 | 4,570 | 4,434 | 1.0 | 482 | 4,088 | 1,257 | 0 (0.0) | 13.7 | -1,845 | -1,619 | 78 | -31,338 | -18,773 |
| pull_mkt_fix15m | 624 | 5,995 | 4,142 | 1.4 | 2,152 | 3,843 | 1,712 | 0 (0.0) | 11.4 | -1,705 | -1,479 | 59 | -31,116 | -20,201 |
| pull_mkt_fix30m | 612 | 10,948 | 4,283 | 2.6 | 4,746 | 6,202 | 3,697 | 1 (0.2) | 8.2 | -3,005 | -2,930 | 34 | -21,615 | -16,405 |
| pull_scratch_p75 | 628 | -1,705 | 6,278 | -0.3 | -568 | -1,137 | 932 | 0 (0.0) | 17.2 | -1,655 | -2,504 | 122 | -32,640 | -16,196 |
| pull_scratch_p90 | 623 | 5,495 | 4,491 | 1.2 | 1,542 | 3,953 | 1,852 | 0 (0.0) | 10.9 | -1,875 | -1,649 | 69 | -29,084 | -18,384 |
| pull_scratch_p95 | 614 | 12,158 | 3,844 | 3.2 | 5,661 | 6,497 | 4,112 | 0 (0.0) | 8.6 | -2,575 | -2,500 | 47 | -18,827 | -16,993 |
| pull_scratch_fix2m | 630 | -394 | 4,128 | -0.1 | -497 | 103 | 1,667 | 0 (0.0) | 17.6 | -1,285 | -2,024 | 131 | -30,339 | -14,015 |
| pull_scratch_fix5m | 627 | -1,700 | 6,735 | -0.3 | -1,668 | -32 | 47 | 0 (0.0) | 12.6 | -1,690 | -3,924 | 76 | -36,593 | -19,708 |
| pull_scratch_fix10m | 623 | 7,660 | 3,544 | 2.2 | 3,577 | 4,083 | 1,717 | 0 (0.0) | 8.2 | -1,655 | -1,514 | 42 | -27,008 | -16,353 |
| pull_scratch_fix15m | 619 | 7,839 | 4,411 | 1.8 | 3,316 | 4,523 | 1,922 | 0 (0.0) | 7.6 | -1,975 | -1,749 | 33 | -27,625 | -19,615 |
| pull_scratch_fix30m | 609 | 13,247 | 4,529 | 2.9 | 7,375 | 5,872 | 4,192 | 1 (0.2) | 5.9 | -3,005 | -2,930 | 15 | -16,153 | -14,008 |
| pull_uw_p75 | 630 | 366 | 4,085 | 0.1 | 158 | 208 | 1,147 | 0 (0.0) | 25.9 | -1,470 | -2,289 | 158 | -33,190 | -16,421 |
| pull_uw_p90 | 626 | 2,480 | 5,311 | 0.5 | -288 | 2,768 | 1,007 | 0 (0.0) | 17.4 | -1,985 | -1,759 | 102 | -34,049 | -19,619 |
| pull_uw_p95 | 618 | 4,614 | 4,963 | 0.9 | -269 | 4,883 | 1,152 | 0 (0.0) | 13.1 | -2,250 | -2,175 | 70 | -30,224 | -18,379 |
| pull_uw_fix2m | 630 | -2,204 | 5,259 | -0.4 | -82 | -2,122 | 317 | 0 (0.0) | 28.1 | -1,190 | -2,114 | 172 | -34,867 | -15,679 |
| pull_uw_fix5m | 628 | -820 | 5,785 | -0.1 | -1,448 | 628 | 512 | 0 (0.0) | 19.4 | -1,380 | -2,459 | 113 | -36,702 | -18,747 |
| pull_uw_fix10m | 627 | 4,560 | 4,434 | 1.0 | 427 | 4,133 | 1,302 | 0 (0.0) | 13.9 | -1,845 | -1,619 | 75 | -31,573 | -18,998 |
| pull_uw_fix15m | 624 | 5,995 | 4,142 | 1.4 | 2,152 | 3,843 | 1,712 | 0 (0.0) | 11.4 | -1,705 | -1,479 | 59 | -31,116 | -20,201 |
| pull_uw_fix30m | 612 | 10,948 | 4,283 | 2.6 | 4,746 | 6,202 | 3,697 | 1 (0.2) | 8.2 | -3,005 | -2,930 | 34 | -21,615 | -16,405 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 632 | -3,694 | 4,111 | -0.9 | -2,112 | -1,582 | -872 | 360 (57.0) | 57.0 | -175 | -284 |
| stop5 | 632 | -4,254 | 4,600 | -0.9 | -2,552 | -1,702 | -977 | 285 (45.1) | 45.1 | -175 | -369 |
| stop7.5 | 632 | -4,019 | 4,604 | -0.9 | -3,232 | -787 | -862 | 222 (35.1) | 35.1 | -200 | -549 |
| stop10 | 632 | -1,004 | 3,337 | -0.3 | -1,167 | 163 | 18 | 170 (26.9) | 27.4 | -225 | -764 |
| stop12.5 | 632 | 1,046 | 3,295 | 0.3 | -902 | 1,948 | 1,283 | 137 (21.7) | 22.5 | -270 | -954 |
| stop15 | 631 | 61 | 3,557 | 0.0 | -1,387 | 1,448 | 1,333 | 120 (19.0) | 20.1 | -325 | -1,159 |
| stop20 | 628 | 1,160 | 4,472 | 0.3 | -653 | 1,813 | 163 | 92 (14.6) | 15.9 | -415 | -1,159 |
| stop30 | 622 | 2,825 | 4,422 | 0.6 | 1,026 | 1,798 | 583 | 61 (9.8) | 11.3 | -620 | -1,669 |
| stop45 | 616 | -616 | 6,297 | -0.1 | -339 | -277 | 2,337 | 43 (7.0) | 9.1 | -935 | -2,569 |
| stop60 | 614 | 2,418 | 5,941 | 0.4 | 2,246 | 173 | 2,702 | 25 (4.1) | 7.8 | -1,220 | -3,489 |
| stop90 | 610 | 9,343 | 3,764 | 2.5 | 4,500 | 4,842 | 1,517 | 11 (1.8) | 6.2 | -1,805 | -1,805 |
| stop120 | 609 | 13,167 | 3,995 | 3.3 | 6,750 | 6,417 | 4,352 | 4 (0.7) | 5.9 | -2,410 | -2,405 |
| stop150 (bare) | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 629 | 466 | 4,275 | 0.1 | -97 | 563 | 1,122 | 0 (0.0) | 18.9 | -1,065 | -2,664 |
| cancel3s | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| chand4 | 617 | 6,679 | 4,451 | 1.5 | 586 | 6,093 | 1,997 | 1 (0.2) | 8.4 | -3,005 | -2,930 |
| cool5m | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| cut30m_30pt | 609 | 14,922 | 3,470 | 4.3 | 7,300 | 7,622 | 4,562 | 1 (0.2) | 6.1 | -3,005 | -2,930 |
| dcap1 | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| imb10s_0.3 | 610 | 14,873 | 3,935 | 3.8 | 7,565 | 7,307 | 4,352 | 1 (0.2) | 6.6 | -3,005 | -2,930 |
| kmax2 | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| part5pt | 609 | 27,112 | 1,590 | 17.1 | 14,850 | 12,262 | 4,897 | 1 (0.2) | 6.1 | -1,590 | -1,515 |
| pull_scratch_p95 | 614 | 12,158 | 3,844 | 3.2 | 5,661 | 6,497 | 4,112 | 0 (0.0) | 8.6 | -2,575 | -2,500 |
| recov45pt_b2 | 609 | 14,817 | 4,545 | 3.3 | 9,235 | 5,582 | 4,352 | 1 (0.2) | 5.9 | -3,005 | -2,930 |
| scr60_b0 | 609 | 15,412 | 4,545 | 3.4 | 9,045 | 6,367 | 4,352 | 1 (0.2) | 6.2 | -3,005 | -2,930 |
| spd37.5pt_30s | 609 | 14,192 | 3,470 | 4.1 | 7,370 | 6,822 | 3,537 | 0 (0.0) | 6.1 | -2,355 | -2,355 |
| step_f75_g10pt | 619 | 13,474 | 3,114 | 4.3 | 5,851 | 7,623 | 3,787 | 1 (0.2) | 10.8 | -3,005 | -2,930 |
| struct0pt X | 626 | 1,905 | 6,355 | 0.3 | -1,193 | 3,098 | 2,912 | 0 (0.0) | 12.6 | -1,595 | -3,704 |
| stuck15m_best2 | 612 | 12,778 | 2,752 | 4.6 | 7,931 | 4,847 | 2,642 | 0 (0.0) | 7.8 | -2,355 | -2,355 |
| sup0.4_3s | 609 | 14,937 | 4,794 | 3.1 | 9,005 | 5,932 | 4,272 | 1 (0.2) | 6.4 | -3,005 | -2,930 |
| swing2pt X | 628 | 2,250 | 4,075 | 0.6 | -1,073 | 3,323 | 652 | 0 (0.0) | 14.0 | -1,805 | -1,710 |
| tinst25 | 609 | 16,582 | 4,225 | 3.9 | 9,470 | 7,112 | 4,597 | 1 (0.2) | 6.1 | -3,005 | -2,950 |
| trend1 | 604 | 15,747 | 4,620 | 3.4 | 9,010 | 6,737 | 4,352 | 1 (0.2) | 5.6 | -3,005 | -2,930 |
| ts10m | 615 | 17,198 | 4,640 | 3.7 | 10,301 | 6,897 | 4,242 | 1 (0.2) | 8.1 | -3,005 | -2,930 |
| tstep15m_25 | 609 | 12,102 | 3,914 | 3.1 | 5,665 | 6,437 | 2,772 | 0 (0.0) | 6.1 | -2,260 | -2,185 |
| vol1.5 | 403 | 11,144 | 3,494 | 3.2 | 6,123 | 5,022 | 3,157 | 0 (0.0) | 6.2 | -2,355 | -2,355 |
| xs1.5_uw5 | 621 | 3,299 | 5,462 | 0.6 | 2,331 | 968 | 1,652 | 0 (0.0) | 11.8 | -2,295 | -2,220 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 626 | 2,623 | 5,648 | 0.5 | -568 | 3,191 | 2,697 | 0 (0.0) | 11.8 | -1,330 | -3,327 |
| relay_L2 | 619 | 2,954 | 3,801 | 0.8 | -23 | 2,977 | 2,222 | 0 (0.0) | 13.9 | -1,140 | -1,550 |
| relay_L3 | 619 | 2,854 | 3,811 | 0.7 | -118 | 2,972 | 2,222 | 0 (0.0) | 14.1 | -1,140 | -1,560 |
| relay_T1 | 622 | 6,385 | 2,609 | 2.4 | 1,597 | 4,788 | 42 | 0 (0.0) | 29.1 | -1,555 | -1,505 |
| relay_T2 | 630 | 3,371 | 2,435 | 1.4 | 1,168 | 2,203 | -98 | 0 (0.0) | 32.7 | -1,670 | -2,279 |
| relay_LT | 609 | 4,592 | 3,055 | 1.5 | 1,581 | 3,011 | 1,502 | 0 (0.0) | 31.5 | -1,235 | -2,245 |
| relay_scr | 611 | 13,463 | 4,564 | 2.9 | 7,435 | 6,028 | 4,592 | 1 (0.2) | 7.9 | -3,005 | -2,930 |
| relay_spd | 610 | 11,363 | 4,897 | 2.3 | 5,980 | 5,382 | 2,957 | 0 (0.0) | 6.7 | -2,355 | -2,355 |
| relay_struct | 626 | 1,530 | 6,665 | 0.2 | -1,153 | 2,683 | 2,697 | 0 (0.0) | 11.8 | -1,595 | -3,759 |
| relay_part | 609 | 16,280 | 2,662 | 6.1 | 7,225 | 9,055 | 4,242 | 1 (0.2) | 5.9 | -2,007 | -1,932 |
| relay_xs | 621 | 3,089 | 5,587 | 0.6 | 2,586 | 503 | 1,982 | 0 (0.0) | 11.1 | -2,295 | -2,220 |
| relay_ts | 609 | 15,627 | 4,545 | 3.4 | 9,105 | 6,522 | 4,352 | 1 (0.2) | 6.7 | -3,005 | -2,930 |
| relay_cutat | 610 | 15,878 | 4,545 | 3.5 | 9,235 | 6,642 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| relay_stuck | 612 | 10,948 | 4,283 | 2.6 | 4,746 | 6,202 | 3,697 | 1 (0.2) | 8.2 | -3,005 | -2,930 |
| relay_recov | 609 | 14,817 | 4,545 | 3.3 | 9,235 | 5,582 | 4,352 | 1 (0.2) | 5.9 | -3,005 | -2,930 |
| relay_tstep | 612 | 7,653 | 6,448 | 1.2 | 916 | 6,737 | 2,122 | 0 (0.0) | 7.2 | -2,255 | -2,105 |
| relay_imb | 610 | 14,873 | 3,935 | 3.8 | 7,565 | 7,307 | 4,352 | 1 (0.2) | 6.6 | -3,005 | -2,930 |
| relay_sup2 | 609 | 14,937 | 4,794 | 3.1 | 9,005 | 5,932 | 4,272 | 1 (0.2) | 6.4 | -3,005 | -2,930 |
| relay_cool | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| relay_kmax | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |
| relay_dcap | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 1 (0.2) | 5.7 | -3,005 | -2,930 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 609 | 15,932 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 0.2 | -3,005 | -2,930 | 0.05 (15,932 / -6,533 / 14,617) |
| bell | 605 | 20,127 | 5,015 | 4.0 | 12,760 | 7,367 | 4,352 | 0.2 | -3,005 | -2,930 | 0.05 (20,127 / -7,327 / 11,216) |
| best_single:part5pt | 609 | 27,112 | 1,590 | 17.1 | 14,850 | 12,262 | 4,897 | 0.2 | -1,590 | -1,515 | 0.05 (27,112 / 8,337 / 22,217) |
| stack_b60:part5pt+stuck15m_best2+tx_none | 610 | 26,715 | 1,344 | 19.9 | 15,205 | 11,510 | 3,947 | 0.0 | -1,232 | -1,232 | 0.05 (26,715 / 8,539 / 21,437) |
| stack_bell:part5pt+stuck15m_best2 | 610 | 26,715 | 1,344 | 19.9 | 15,205 | 11,510 | 3,947 | 0.0 | -1,232 | -1,232 | 0.05 (26,715 / 8,539 / 21,437) |
| foldApick:part5pt | 609 | 27,112 | 1,590 | 17.1 | 14,850 | 12,262 | 4,897 | 0.2 | -1,590 | -1,515 | 0.05 (27,112 / 8,337 / 22,217) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 3.5 -> part5pt 17.1 -> stuck15m_best2 18.6 -> tx_none 19.9

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell 4.0 -> part5pt 16.7 -> stuck15m_best2 19.9


---

## IR_NP05 DELIVERY (winner by the rule: hold-to-bell base, greedy stack; in-sample pick, see READ FIRST)

**Hold time answer:** 60 min exit income/DD 0.7 ($5,415 / DD $8,128) vs bell 0.6 ($5,578 / DD $9,466); best time exit alone by income/DD = tx60m (0.7). Pull rules from the book's own winners' time-to-target: best row pull_scratch_fix30m = 1.3 (income $8,610, DD $6,420) beats the bare 60-min row (0.7) and the bell row (0.6).
**Best single key (all three of fold A, fold B, L6M positive):** part5pt: income $25,790, DD $2,155, income/DD 12.0, largest loss $-1,565, worst day $-1,565; fold-A-only pick = part5pt (fold B $11,276).
**Best stack:** part5pt+pull_scratch_fix30m+imb10s_0.2+trend0.25+cut30m_30pt -> income $10,740, max DD $764, income/DD 14.1, fold A $6,503, fold B $4,237, L6M $1,525, stop-outs 0.0 per 100, largest loss $-602, worst day $-667, date-shift luck p 0.19 (real 10,740 vs shifted median 8,012 / max 13,779).
**Key families that do NOT lift income/DD by 10 percent over the bare bell row on this book:** BARN, CHAND, DCAP, SCR, SPD, STEP, STRUCT, STUCK, SWING, TREND, TSTEP, VOL, XS.

**Management stack (exact, order of evaluation inside the second as IR_MANAGEMENT_KEYS; stop 150 pt and the target stay unless a key says otherwise; entry order as scored):**
0. HOLD TIME: hold to the session bell, no 60-minute exit
1. part5pt: PART (relay key part, value -5 pt = -0.033 R at the 150 pt stop): when open P&L <= -5 pt (20 ticks) sell 50% of the lots at market (needs >= 2 lots; the live books run 2 -> sell 1); the rest keeps stop and target
2. pull_scratch_fix30m: PULL (time-to-target, fixed 30 min of the book's past winners, expanding window, no look-ahead): if the target has not filled by then: target to entry and stop to the worst excursion + 1 tick
3. imb10s_0.2: IMB (relay key imb, L2-only): under water and the 10-level imbalance has been against the trade by >= 0.20 in each of the last 10 seconds -> market exit
4. trend0.25: TREND (entry side): no entry when the signed move since the session open, in the trade direction, is <= -0.25 x F (F = median high-low range of the previous 20 sessions of the same session code, >= 5 needed): no trade against a day that already moved the other way
5. cut30m_30pt: CUTAT (relay key cutat): one check at the first second after 30 min in the trade: open P&L <= -30 pt -> market exit

**What each step adds (exact cumulative re-run):**

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bell | 800 | 5,578 | 9,466 | 0.6 | 6,793 | -1,215 | 1,746 | 4 (0.5) | 7.6 | -3,010 | -3,010 |
| + part5pt | 800 | 26,998 | 3,752 | 7.2 | 17,578 | 9,420 | 4,214 | 4 (0.5) | 7.6 | -1,622 | -1,622 |
| + pull_scratch_fix30m | 812 | 27,352 | 2,320 | 11.8 | 15,689 | 11,663 | 4,356 | 1 (0.1) | 8.3 | -1,585 | -1,510 |
| + imb10s_0.2 | 812 | 26,762 | 2,084 | 12.8 | 15,522 | 11,241 | 3,411 | 1 (0.1) | 11.8 | -1,585 | -1,510 |
| + trend0.25 | 313 | 10,858 | 797 | 13.6 | 6,611 | 4,247 | 1,525 | 0 (0.0) | 14.1 | -602 | -602 |
| + cut30m_30pt | 313 | 10,740 | 764 | 14.1 | 6,503 | 4,237 | 1,525 | 0 (0.0) | 14.1 | -602 | -667 |


Vector: irm/IRM_vec_IR_NP05_ex.csv (every trade of the delivered stack: entry/exit ns timestamps, net ticks and $, exit type ty 1 target / 2 stop / 3 time / 4 bell / 6 tightened stop / 7 managed, reason code, side, MAE, MFE).

### IR_NP05 detail tables

## IR_NP05 (T 4 / S 150 pt; entry order as scored; 150 ms; 1 lot; 2023-04..2026-10; fee $4.84 RT, slippage in every fill)

### 1. Bare rows: 60-minute exit (as ranked) vs hold to the session bell

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 min exit (bare) | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| hold to bell (no time exit) | 800 | 5,578 | 9,466 | 0.6 | 6,793 | -1,215 | 1,746 | 4 (0.5) | 7.6 | -3,010 | -3,010 |

### 2. Hold time (time exit alone; every other key off)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tx5m | 812 | -9,700 | 13,380 | -0.7 | -2,701 | -6,999 | -2,289 | 0 (0.0) | 22.5 | -2,315 | -2,240 |
| tx10m | 812 | -3,520 | 9,540 | -0.4 | 974 | -4,494 | -899 | 1 (0.1) | 16.1 | -3,005 | -2,930 |
| tx15m | 812 | -1,050 | 7,457 | -0.1 | 919 | -1,969 | 86 | 1 (0.1) | 13.8 | -3,005 | -2,930 |
| tx30m | 812 | 2,615 | 7,895 | 0.3 | 1,809 | 806 | 316 | 1 (0.1) | 11.2 | -3,005 | -2,930 |
| tx45m | 812 | 3,035 | 7,886 | 0.4 | 1,994 | 1,041 | 511 | 3 (0.4) | 10.1 | -3,010 | -3,010 |
| tx60m (bare) | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| tx90m | 807 | 3,559 | 9,929 | 0.4 | 1,784 | 1,776 | 1,611 | 4 (0.5) | 8.4 | -3,010 | -3,010 |
| bell (none) | 800 | 5,578 | 9,466 | 0.6 | 6,793 | -1,215 | 1,746 | 4 (0.5) | 7.6 | -3,010 | -3,010 |

**Pull rule from the book's own winners' time-to-target (expanding window, only winners already closed, >= 30 winners; no look-ahead).** Event books have no own bar type: the "in bars" form is not defined for them (bar-book survivors are a later pass); fixed-minute references shown. Gave-up = what the pulled trades would have made left alone (bare row, same entries).

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ | pulled n | managed $ of pulled | left alone $ of pulled |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| pull_mkt_p75 | 812 | -5,945 | 11,431 | -0.5 | -3,016 | -2,929 | 171 | 0 (0.0) | 27.5 | -1,060 | -950 | 225 | -45,064 | -33,704 |
| pull_mkt_p90 | 812 | -5,615 | 10,302 | -0.5 | -451 | -5,164 | -1,349 | 1 (0.1) | 19.3 | -3,005 | -2,930 | 141 | -45,052 | -34,022 |
| pull_mkt_p95 | 812 | -1,390 | 6,648 | -0.2 | 1,694 | -3,084 | -189 | 1 (0.1) | 15.8 | -3,005 | -2,930 | 107 | -39,993 | -33,188 |
| pull_mkt_fix2m | 812 | -6,815 | 11,959 | -0.6 | -4,401 | -2,414 | 1,011 | 0 (0.0) | 31.4 | -1,085 | -1,125 | 256 | -44,389 | -32,159 |
| pull_mkt_fix5m | 812 | -9,660 | 13,335 | -0.7 | -2,666 | -6,994 | -2,354 | 0 (0.0) | 22.7 | -2,320 | -2,245 | 167 | -50,688 | -35,613 |
| pull_mkt_fix10m | 812 | -3,300 | 9,330 | -0.4 | 1,094 | -4,394 | -874 | 1 (0.1) | 16.0 | -3,005 | -2,930 | 103 | -43,679 | -34,964 |
| pull_mkt_fix15m | 812 | -970 | 7,397 | -0.1 | 894 | -1,864 | 121 | 1 (0.1) | 13.8 | -3,005 | -2,930 | 79 | -41,692 | -35,307 |
| pull_mkt_fix30m | 812 | 2,755 | 7,720 | 0.4 | 1,979 | 776 | 321 | 1 (0.1) | 11.2 | -3,005 | -2,930 | 53 | -37,572 | -34,912 |
| pull_scratch_p75 | 812 | -8,700 | 13,246 | -0.7 | -5,041 | -3,659 | -389 | 0 (0.0) | 19.2 | -1,520 | -1,445 | 156 | -46,860 | -34,415 |
| pull_scratch_p90 | 812 | -670 | 7,055 | -0.1 | 2,774 | -3,444 | -1,159 | 1 (0.1) | 13.2 | -3,005 | -2,930 | 86 | -37,566 | -33,791 |
| pull_scratch_p95 | 812 | 1,580 | 6,706 | 0.2 | 2,579 | -999 | 1,566 | 1 (0.1) | 11.7 | -3,005 | -2,930 | 67 | -33,434 | -29,594 |
| pull_scratch_fix2m | 812 | -11,415 | 15,859 | -0.7 | -6,186 | -5,229 | -714 | 0 (0.0) | 21.7 | -1,520 | -1,525 | 176 | -47,977 | -33,212 |
| pull_scratch_fix5m | 812 | -10,720 | 13,644 | -0.8 | -4,551 | -6,169 | -3,039 | 0 (0.0) | 15.6 | -2,360 | -2,285 | 107 | -50,193 | -33,838 |
| pull_scratch_fix10m | 812 | 1,500 | 6,092 | 0.2 | 3,314 | -1,814 | 281 | 1 (0.1) | 11.3 | -3,005 | -2,930 | 61 | -36,380 | -34,710 |
| pull_scratch_fix15m | 812 | 1,695 | 7,756 | 0.2 | 2,224 | -529 | 1,646 | 1 (0.1) | 10.5 | -3,005 | -2,930 | 44 | -34,883 | -32,578 |
| pull_scratch_fix30m | 812 | 8,610 | 6,420 | 1.3 | 3,724 | 4,886 | 2,091 | 1 (0.1) | 9.2 | -3,005 | -2,930 | 19 | -21,652 | -23,752 |
| pull_uw_p75 | 812 | -6,555 | 11,541 | -0.6 | -2,986 | -3,569 | 206 | 0 (0.0) | 28.2 | -1,060 | -950 | 210 | -46,801 | -34,831 |
| pull_uw_p90 | 812 | -5,330 | 10,192 | -0.5 | -346 | -4,984 | -1,349 | 1 (0.1) | 19.6 | -3,005 | -2,930 | 133 | -45,369 | -34,624 |
| pull_uw_p95 | 812 | -1,355 | 6,633 | -0.2 | 1,714 | -3,069 | -189 | 1 (0.1) | 16.1 | -3,005 | -2,930 | 101 | -40,409 | -33,639 |
| pull_uw_fix2m | 812 | -6,770 | 11,994 | -0.6 | -4,211 | -2,559 | 1,141 | 0 (0.0) | 31.9 | -1,085 | -1,125 | 238 | -45,697 | -33,512 |
| pull_uw_fix5m | 812 | -10,280 | 13,772 | -0.7 | -3,331 | -6,949 | -2,354 | 0 (0.0) | 22.9 | -2,320 | -2,245 | 158 | -51,985 | -36,290 |
| pull_uw_fix10m | 812 | -3,080 | 9,165 | -0.3 | 1,169 | -4,249 | -874 | 1 (0.1) | 16.0 | -3,005 | -2,930 | 97 | -43,909 | -35,414 |
| pull_uw_fix15m | 812 | -925 | 7,352 | -0.1 | 894 | -1,819 | 121 | 1 (0.1) | 13.8 | -3,005 | -2,930 | 78 | -41,723 | -35,383 |
| pull_uw_fix30m | 812 | 2,755 | 7,720 | 0.4 | 1,979 | 776 | 321 | 1 (0.1) | 11.2 | -3,005 | -2,930 | 53 | -37,572 | -34,912 |

### 3. Stop size (stop alone; tight stops shown for completeness, the winners need room)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop3 | 812 | -5,780 | 5,959 | -1.0 | -2,436 | -3,344 | -984 | 469 (57.8) | 58.0 | -160 | -225 |
| stop5 | 812 | -4,575 | 4,647 | -1.0 | -1,821 | -2,754 | -654 | 358 (44.1) | 44.8 | -160 | -235 |
| stop7.5 | 812 | -6,240 | 7,019 | -0.9 | -1,336 | -4,904 | -1,289 | 285 (35.1) | 36.3 | -180 | -335 |
| stop10 | 812 | -7,375 | 8,709 | -0.8 | -1,956 | -5,419 | -1,489 | 236 (29.1) | 30.8 | -225 | -425 |
| stop12.5 | 812 | -9,235 | 10,409 | -0.9 | -2,981 | -6,254 | -1,394 | 205 (25.2) | 27.2 | -280 | -530 |
| stop15 | 812 | -6,995 | 8,709 | -0.8 | -2,226 | -4,769 | -829 | 169 (20.8) | 23.3 | -315 | -615 |
| stop20 | 812 | -10,450 | 13,205 | -0.8 | -3,271 | -7,179 | -1,584 | 141 (17.4) | 19.8 | -430 | -835 |
| stop30 | 812 | -9,650 | 15,639 | -0.6 | -3,186 | -6,464 | -1,384 | 93 (11.5) | 15.1 | -630 | -1,225 |
| stop45 | 812 | 230 | 8,203 | 0.0 | -106 | 336 | 896 | 49 (6.0) | 11.1 | -920 | -1,825 |
| stop60 | 812 | -4,395 | 12,544 | -0.4 | -2,301 | -2,094 | 1,326 | 37 (4.6) | 10.6 | -1,210 | -2,415 |
| stop90 | 812 | 2,170 | 8,760 | 0.2 | 2,209 | -39 | 3,041 | 12 (1.5) | 9.6 | -1,815 | -1,885 |
| stop120 | 812 | 5,110 | 7,693 | 0.7 | 2,744 | 2,366 | 2,451 | 5 (0.6) | 9.2 | -2,410 | -2,485 |
| stop150 (bare) | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |

### 4. Every other key alone: best variant per family by income/DD (rows with a negative fold A, fold B or L6M are marked X and cannot be picked)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bar3 X | 812 | -9,440 | 14,105 | -0.7 | -5,056 | -4,384 | -719 | 0 (0.0) | 22.9 | -1,310 | -1,295 |
| cancel3s | 463 | 8,514 | 3,180 | 2.7 | 5,311 | 3,203 | 1,231 | 1 (0.2) | 8.2 | -3,005 | -2,930 |
| chand4 X | 812 | -525 | 10,218 | -0.1 | 1,849 | -2,374 | 1,031 | 2 (0.2) | 11.5 | -3,005 | -2,930 |
| cool5m | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| cut15m_30pt | 812 | 5,735 | 5,998 | 1.0 | 4,359 | 1,376 | 1,561 | 1 (0.1) | 10.1 | -3,005 | -2,930 |
| dcap1 | 810 | 5,265 | 8,128 | 0.6 | 2,309 | 2,955 | 1,776 | 3 (0.4) | 9.3 | -3,010 | -3,010 |
| imb10s_0.2 | 812 | 9,560 | 5,398 | 1.8 | 7,839 | 1,721 | 361 | 2 (0.2) | 12.7 | -3,005 | -2,930 |
| kmax2 | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| part5pt | 812 | 25,790 | 2,155 | 12.0 | 14,514 | 11,276 | 4,169 | 3 (0.4) | 9.4 | -1,565 | -1,565 |
| pull_scratch_fix30m | 812 | 8,610 | 6,420 | 1.3 | 3,724 | 4,886 | 2,091 | 1 (0.1) | 9.2 | -3,005 | -2,930 |
| recov45pt_b2 | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| scr60_b15 | 812 | 4,855 | 7,883 | 0.6 | 1,829 | 3,026 | 1,116 | 3 (0.4) | 10.6 | -3,010 | -3,300 |
| spd37.5pt_60s | 812 | 3,520 | 8,536 | 0.4 | 1,709 | 1,811 | 3,176 | 1 (0.1) | 9.9 | -3,010 | -3,010 |
| step_f75_g75pt X | 812 | 2,260 | 7,973 | 0.3 | 2,464 | -204 | 1,711 | 1 (0.1) | 9.6 | -3,005 | -2,930 |
| struct4pt X | 812 | -5,735 | 7,586 | -0.8 | 1,084 | -6,819 | -3,234 | 0 (0.0) | 30.7 | -2,590 | -2,570 |
| stuck30m_best37.5 | 812 | 2,755 | 7,720 | 0.4 | 1,979 | 776 | 321 | 1 (0.1) | 11.2 | -3,005 | -2,930 |
| sup0.3_3s | 812 | 5,315 | 8,128 | 0.7 | 2,309 | 3,006 | 1,851 | 3 (0.4) | 9.4 | -3,010 | -3,010 |
| swing2pt X | 812 | -8,535 | 13,187 | -0.6 | -2,756 | -5,779 | -1,629 | 0 (0.0) | 17.1 | -2,930 | -2,855 |
| tinst25 | 812 | 6,545 | 7,808 | 0.8 | 3,504 | 3,041 | 1,836 | 3 (0.4) | 9.9 | -3,010 | -3,010 |
| trend0.5 | 506 | 3,681 | 6,245 | 0.6 | 233 | 3,447 | 1,699 | 1 (0.2) | 9.7 | -3,010 | -3,010 |
| ts30m | 812 | 6,470 | 6,938 | 0.9 | 3,484 | 2,986 | 1,621 | 3 (0.4) | 10.1 | -3,010 | -3,010 |
| tstep15m_25 | 812 | 4,450 | 7,987 | 0.6 | 2,829 | 1,621 | 1,646 | 1 (0.1) | 9.4 | -3,005 | -2,930 |
| vol2 X | 674 | 1,408 | 9,342 | 0.2 | -820 | 2,228 | 3,462 | 2 (0.3) | 10.2 | -3,010 | -3,010 |
| xs2_uw15 X | 812 | 150 | 7,236 | 0.0 | 1,479 | -1,329 | -1,344 | 0 (0.0) | 12.1 | -2,815 | -2,740 |

Relay keys at the relay's exact values (R = 150 pt):

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| relay_L1 | 812 | -7,340 | 7,829 | -0.9 | -641 | -6,699 | -2,299 | 0 (0.0) | 35.7 | -1,715 | -1,695 |
| relay_L2 | 811 | -6,013 | 7,381 | -0.8 | -1,211 | -4,802 | -816 | 0 (0.0) | 36.1 | -1,565 | -1,415 |
| relay_L3 | 811 | -5,125 | 6,686 | -0.8 | -1,211 | -3,915 | -624 | 0 (0.0) | 36.1 | -1,100 | -1,025 |
| relay_T1 | 812 | -9,525 | 16,563 | -0.6 | -6,186 | -3,339 | 2,161 | 0 (0.0) | 36.8 | -2,260 | -2,340 |
| relay_T2 | 812 | -10,970 | 15,793 | -0.7 | -6,691 | -4,279 | 1,471 | 0 (0.0) | 40.5 | -2,260 | -2,340 |
| relay_LT | 807 | -4,596 | 5,214 | -0.9 | -1,411 | -3,185 | -949 | 0 (0.0) | 49.3 | -1,100 | -1,025 |
| relay_scr | 812 | 4,855 | 7,883 | 0.6 | 1,829 | 3,026 | 1,116 | 3 (0.4) | 10.6 | -3,010 | -3,300 |
| relay_spd | 812 | 3,520 | 8,536 | 0.4 | 1,709 | 1,811 | 3,176 | 1 (0.1) | 9.9 | -3,010 | -3,010 |
| relay_struct | 812 | -8,690 | 9,179 | -0.9 | -641 | -8,049 | -2,989 | 0 (0.0) | 35.7 | -2,405 | -2,385 |
| relay_part | 812 | 9,337 | 5,887 | 1.6 | 4,284 | 5,053 | 3,044 | 3 (0.4) | 9.2 | -2,035 | -2,005 |
| relay_xs | 812 | -1,950 | 7,216 | -0.3 | -926 | -1,024 | -244 | 0 (0.0) | 14.7 | -2,135 | -2,150 |
| relay_ts | 812 | 6,470 | 6,938 | 0.9 | 3,484 | 2,986 | 1,621 | 3 (0.4) | 10.1 | -3,010 | -3,010 |
| relay_cutat | 812 | 4,360 | 8,128 | 0.5 | 2,309 | 2,051 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| relay_stuck | 812 | 2,755 | 7,720 | 0.4 | 1,979 | 776 | 321 | 1 (0.1) | 11.2 | -3,005 | -2,930 |
| relay_recov | 812 | 4,325 | 8,128 | 0.5 | 2,309 | 2,016 | 1,851 | 3 (0.4) | 9.4 | -3,010 | -3,010 |
| relay_tstep | 812 | 980 | 7,834 | 0.1 | 3,069 | -2,089 | 141 | 1 (0.1) | 10.2 | -3,005 | -2,930 |
| relay_imb | 812 | 6,695 | 6,305 | 1.1 | 4,404 | 2,291 | 1,161 | 3 (0.4) | 9.6 | -3,010 | -3,010 |
| relay_sup2 | 812 | 4,305 | 8,213 | 0.5 | 1,299 | 3,006 | 1,851 | 3 (0.4) | 9.7 | -3,010 | -3,010 |
| relay_cool | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| relay_kmax | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 3 (0.4) | 9.2 | -3,010 | -3,010 |
| relay_dcap | 810 | 5,265 | 8,128 | 0.6 | 2,309 | 2,955 | 1,776 | 3 (0.4) | 9.3 | -3,010 | -3,010 |

### 5. Finalists (exact re-run), date-shift luck test (20 shifts +-1..10 days, same management) and the fold-A-only pick

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs per 100 | largest loss $ | worst day $ | luck p (real / shifted median / max $) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 812 | 5,415 | 8,128 | 0.7 | 2,309 | 3,106 | 1,851 | 0.4 | -3,010 | -3,010 | 0.05 (5,415 / -4,332 / 4,317) |
| bell | 800 | 5,578 | 9,466 | 0.6 | 6,793 | -1,215 | 1,746 | 0.5 | -3,010 | -3,010 | 0.10 (5,578 / -4,277 / 6,772) |
| best_single:part5pt | 812 | 25,790 | 2,155 | 12.0 | 14,514 | 11,276 | 4,169 | 0.4 | -1,565 | -1,565 | 0.05 (25,790 / 12,362 / 19,692) |
| stack_b60:part5pt+pull_scratch_fix30m+imb10s_0.2 | 812 | 25,775 | 1,796 | 14.3 | 14,759 | 11,016 | 3,224 | 0.1 | -1,585 | -1,510 | 0.05 (25,775 / 9,769 / 17,969) |
| stack_bell:part5pt+pull_scratch_fix30m+imb10s_0.2+trend0.25+cut30m_30pt | 313 | 10,740 | 764 | 14.1 | 6,503 | 4,237 | 1,525 | 0.0 | -602 | -667 | 0.19 (10,740 / 8,012 / 13,779) |
| foldApick:part5pt | 812 | 25,790 | 2,155 | 12.0 | 14,514 | 11,276 | 4,169 | 0.4 | -1,565 | -1,565 | 0.05 (25,790 / 12,362 / 19,692) |

Greedy stack from b60, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): b60 0.7 -> part5pt 12.0 -> pull_scratch_fix30m 13.5 -> imb10s_0.2 14.3

Greedy stack from bell, step by step (income/DD after each key; a key is added only if it lifts income/DD by >= 3% with fold A, fold B and L6M all positive): bell -1000000000.0 -> part5pt 7.2 -> pull_scratch_fix30m 11.8 -> imb10s_0.2 12.8 -> trend0.25 13.6 -> cut30m_30pt 14.1



---

# ADDENDUM B (01:45Z-02:30Z Sun 29 Nov): OUT-OF-SAMPLE, WALK-FORWARD, RUN-MERGED, PRICED EXITS, EXACT DEFINITIONS (answers the LEAD ack: items 1-4)

Definitions and per-second vectors of every delivered key: autopilot/IRM_KEY_DEFINITIONS.md (+ autopilot/IRM_VECTORS.md). Code: code/irm/IRM_oos.py, IRM_wf.py, IRM_affected.py, IRM_rm.py, IRM_rm2.py, IRM_mxd.py, IRM_vec.py. Data: irm/IRM_oos_part.pkl, IRM_oos_nopart.pkl, IRM_affected.md, IRM_rm.md.

## B0. ANSWER FIRST

1. **The half-lot cut at -5 pt (part5pt, 2 lots) is out-of-sample robust; almost nothing else is.** Stack search run on fold A only (2023-04..2025-03; candidates, greedy steps and the half-year stability check all inside fold A), then read on fold B (2025-04..2026-10) and L6M never seen by the search. Every one of the ten ranked books stays far above its bare rows on fold B with part5pt alone: income/DD on B bare 60 min 0.8-5.8 -> part5pt 5.3-25.5 (NY09 5.1 -> 11.0, NY01 2.0 -> 5.4, NY06 2.7 -> 8.6, NY10 1.8 -> 8.0, NY05 3.1 -> 13.8, AS04 0.8 -> 5.3, AS02 4.5 -> 25.5, NP03 5.6 -> 11.9, NP06 4.2 -> 15.1, NY07 5.8 -> 11.9) and on L6M similarly (table B2).
2. **Extra keys on top of part5pt (the fold-A greedy) help out-of-sample on 5 of 10 books and hurt on the others:** better than part5pt alone on fold B and L6M: NY01 (+chand3 +trend0.25 +imb: B 6.8 vs 5.4, L6M 2.6 vs 1.6), NY06 (+tx30m: B 10.0 vs 8.6, L6M 6.7 vs 2.5), NY05 (+tstep10m_25: B 18.0 vs 13.8, L6M 10.6 vs 8.2), NP06 (+step_f25_g10pt +kmax2: B 18.7 vs 15.1, L6M 13.2 vs 12.7), NY10 (+xs2_uw5: B 11.7 vs 8.0, L6M 5.0 vs 5.8: mixed). WORSE: NY09 (+recov10pt_b2: B 9.5 vs 11.0), NY07 (+stuck +spd: B 10.1 vs 11.9), AS04 (search did not pick part5pt at all: B 0.9), AS02 (B 5.9 vs 25.5), NP03 (stack collapses to 57 trades in B: 3.5 vs 11.9). So the long in-sample stacks of the first report (ratios 22-46) are NOT the thing to code; the in-sample ratios overstate the gain by a factor of 2-4.
3. **Without the half-lot cut (1 lot) nothing survives out-of-sample.** The fold-A pick without PART has fold-B ratios of 0.6-4.2 on nine of ten books, mostly below the bare rows (table B3). ADDENDUM A (1-lot stacks) is WITHDRAWN: do not code a 1-lot protection stack from this work; at 1 lot the only supported rule is the exit choice (bell vs 60 min per book) with the 150 pt stop.
4. **Walk-forward (trailing 12 months -> next quarter, single keys + bare + bell; 11 test quarters 2024-04..2026-10): the pick procedure itself is unstable** (table B4). With PART allowed it chooses part5pt in 7-11 of 11 quarters on NY06, NY05, NP06, NY10, NY01, but on NY09 it never picks it (picks step-in or scratch keys on a 12-month window that holds 1-2 losers) and ends at 6.3 vs the fixed part5pt 18.5. Without PART the walk-forward picks give ratios 0.6-6.6, below bare 60 min on 8 of 10 books. Reading: choose by rule (part5pt, fixed), do not re-pick keys by trailing results.
5. **Price of the half-lot exit (table B6, B7):** extra adverse fill of 8 ticks (2 pt) on the half-lot exit costs 1-3% of the gain, 16 ticks (4 pt, a gap through the book) 2-9% (NY09 25.1 -> 24.1; NY05 21.4 -> 19.2; run-merged NY06 10.6 -> 9.4). A 0.5 / 1 / 2 s manager-exit latency changes the ratio by less than 1 point (NY09 25.1 -> 24.9 / 24.9 / 25.0). 85-95% of the 2-5x gain survives every priced case. The gain is NOT from the fills: it is from the persistent adverse moves (the 13-104 trades per book that are still -5 pt against at a one-second sample go on to lose 40-150 pt).
6. **Run-merged basis (IRR_NY09, IRC_NY05, IRC_NY06, IRC_AS02, tick tape, same entry orders): part5pt holds on all four; the record-level add-on stacks do not all transfer.** income/DD run-merged: bare 60 min / bell -> part5pt (bell): NY09 11.8 / 11.8 -> 25.1; NY05 1.9 / 2.2 -> 15.9; NY06 1.6 / 1.9 -> 10.6; AS02 0.8 / 3.1 -> 8.4. Add-on stacks on run-merged: NY05 +tstep10m_25 28.7 (holds), NY09 fold-A stack (+recov10pt_b2) 20.7 (below part5pt alone 25.1), NY06 +tx30m 8.3 (below part5pt alone 10.6; the in-sample stack with tstep gives 6.6), AS02 fold-A stack 4.1 (below 8.4). On the run-merged basis deliver part5pt alone except NY05.
7. **Keys that rest on a handful of trades (table B5):** the part5pt gain is 13 trades on NY09 (top 3 trades = 75% of +$3,942), 20 on NY01, 44 on NY06 (22%), 46 on NY10, 104 on NY05 (14%), 66 on NP06 (20%), 23 on AS04, 27 on AS02, 14 on NP03, 23 on NY07. Every later key in the in-sample stacks moves 0-49 trades, and 11 of the 18 later keys REDUCE income (cost $145-$8,779) in exchange for a lower drawdown; the ones that add income are small (+$56 to +$919) and rest on 1-5 trades (top-3 share above 100%). This is the evidence for B0 item 2.
8. **Corrections to the first report (new SBK xs reading, L2 lag 2 s, checked against ir_mgr.py):** (a) IR_AS02 stack: sup0.4_3s + part5pt was 16,868 / DD 636 = 26.5; with the engine's L2 lag it is 15,413 / 1,104 = 14.0 and sup2 now costs income (-$2,295); deliver part5pt alone (17,853 / 1,363 = 13.1, bell). (b) IR_AS04 stack: imb10s_0.3 step was 19,046 / 835 = 22.8, now 18,011 / 835 = 21.6; part5pt alone 20,444 / 2,651 = 7.7. (c) xs: evaluation gate now "first under-water second, then >= 15 s after the last evaluation", ES / RTY / YM read at lag 1 s; the xs singles were re-run (no book picks xs on fold A except NY10 xs2_uw5 and NY07 in nopart). All other numbers of the first report are unchanged (they do not use xs / L2 keys).

## B1. HAND-OFF TO W-PLAN-AS (per-book management for INVR_SUNDAY_SPEC; 2 lots; hold-to-bell unless stated; every row has the fold-B and L6M numbers in B2)

Core table: part5pt alone, 60-min exit vs hold to bell (income after slippage and commission / max DD = ratio, full 42 months, 1 lot equivalent):

| book | bare 60 min (inc / DD = ratio) | part5pt + 60-min exit | part5pt + hold to bell | worst day / largest loss with part5pt + bell | stop-outs per 100 bare -> part5pt |
|---|---|---|---|---|---|
| IR_NY09 | 32,752 / 3,005 = 10.9 | 37,664 / 1,557 = 24.2 (A 20,533, B 17,132, L6M 4,735) | 39,044 / 1,557 = 25.1 (A 21,863, B 17,182, L6M 4,735) | -1,482 / -1,557 | 0.2 -> 0.2 |
| IR_NY01 | 17,692 / 4,145 = 4.3 | 24,832 / 2,182 = 11.4 (A 13,349, B 11,483, L6M 3,455) | 25,787 / 2,182 = 11.8 (A 14,089, B 11,698, L6M 3,455) | -2,182 / -1,557 | 0.2 -> 0.2 |
| IR_NY06 | 21,691 / 4,307 = 5.0 | 39,261 / 1,815 = 21.6 (A 21,077, B 18,184, L6M 5,054) | 37,591 / 2,017 = 18.6 (A 20,150, B 17,442, L6M 4,647) | -1,655 / -1,655 | 0.3 -> 0.6 |
| IR_NY10 | 28,843 / 7,072 = 4.1 | 48,778 / 2,809 = 17.4 (A 26,190, B 22,588, L6M 9,268) | 50,828 / 2,809 = 18.1 (A 28,405, B 22,423, L6M 9,268) | -1,635 / -1,635 | 0.8 -> 0.8 |
| IR_NY05 | 22,576 / 5,960 = 3.8 | 53,818 / 2,562 = 21.0 (A 24,724, B 29,095, L6M 13,508) | 54,791 / 2,562 = 21.4 (A 26,574, B 28,217, L6M 12,653) | -1,757 / -1,872 | 0.4 -> 0.5 |
| IR_AS04 | 5,885 / 5,523 = 1.1 | 16,063 / 1,996 = 8.0 (A 3,535, B 12,527, L6M 3,816) | 20,444 / 2,651 = 7.7 (A 6,458, B 13,987, L6M 5,918) | -2,240 / -1,630 | 0.2 -> 0.6 |
| IR_AS02 | 7,793 / 1,921 = 4.1 | 12,426 / 916 = 13.6 (A 2,746, B 9,679, L6M 4,230) | 17,853 / 1,363 = 13.1 (A 4,789, B 13,064, L6M 5,203) | -1,070 / -1,070 | 0.0 -> 0.0 |
| IR_NP03 | 13,974 / 3,299 = 4.2 | 21,172 / 1,626 = 13.0 (A 10,672, B 10,500, L6M 4,400) | 22,899 / 1,555 = 14.7 (A 12,089, B 10,810, L6M 4,400) | -1,329 / -1,555 | 0.2 -> 0.2 |
| IR_NP06 | 21,209 / 4,443 = 4.8 | 44,587 / 2,143 = 20.8 (A 21,529, B 23,058, L6M 7,097) | 47,587 / 2,431 = 19.6 (A 22,737, B 24,849, L6M 7,454) | -1,490 / -1,565 | 0.1 -> 0.4 |
| IR_NY07 | 20,079 / 3,628 = 5.5 | 28,251 / 1,642 = 17.2 (A 8,755, B 19,497, L6M 9,406) | 28,366 / 1,865 = 15.2 (A 8,869, B 19,497, L6M 9,406) | -1,642 / -1,642 | 0.2 -> 0.5 |

| book | CODE (key form) | optional add-on, validated out-of-sample on fold B + L6M | do NOT add |
|---|---|---|---|
| IR_NY09 | part [-0.033 R, half lots], hold to bell | none validated. In-sample LEAD only: trend 0.5 + cutat [15, 0.5] (45.8 in-sample; fold-A pick chose recov10pt_b2, worse than part alone on B) | pulls, trails, tight stops |
| IR_NY01 | part [-0.033 R, half], hold to bell | chand 3.0 (1-min bars) + trend 0.25 + imb [10 s, 0.30] (B 6.8 vs 5.4). NOT buildable on run-merged (IRC_NY01 fails both folds, IR_RECORD_VS_RUNMERGED) | scr60_b2 (in-sample only) |
| IR_NY06 | part [-0.033 R, half], hold to bell (run-merged 10.6) | record level: + 30-min time exit (B 10.0 vs 8.6); on run-merged it does NOT transfer (8.3 vs 10.6) | tstep (in-sample 26.8, does not transfer to run-merged: 6.6) |
| IR_NY10 | part [-0.033 R, half], hold to bell | + xs 2.0 sigma, uw 5 pt (B 11.7 vs 8.0, L6M 5.0 vs 5.8: mixed). Record-level data only (IRR_NY10 fails run-merged) | stop120 / tstep5m (in-sample only) |
| IR_NY05 | part [-0.033 R, half], hold to bell | + tstep [10 min, 25%] (B 18.0 vs 13.8, L6M 10.6 vs 8.2; run-merged 28.7 vs 15.9) | none |
| IR_AS04 | part [-0.033 R, half], hold to bell (fold B 5.3 vs bare 0.8, L6M 2.6 vs -0.2) | none validated | cut5m_20pt + imb (in-sample only). AS04 run-merged fails (IR_RECORD_VS_RUNMERGED): not buildable on a trades feed |
| IR_AS02 | part [-0.033 R, half], hold to bell (B 25.5 vs bell 15.8, L6M 13.6 vs 7.3; run-merged 8.4) | none | sup2 (costs income under the engine lag), xs, imb |
| IR_NP03 | part [-0.033 R, half], hold to bell (B 11.9 vs 5.8) | none (the fold-A stack collapses to 57 trades in B) | spd, step, vol, cancel |
| IR_NP06 | part [-0.033 R, half], 60-min or bell (19.6-20.8) | + step [25% of the target -> stop to entry - 10 pt] + kmax 2 (B 18.7 vs 15.1; L6M 13.2 vs 12.7). Record-level only (IRR_NP06 fails run-merged) | pull_scratch_fix15m (in-sample only) |
| IR_NY07 (ref) | part [-0.033 R, half], 60-min exit (bell is worse here: 15.2 vs 17.2) | none | stuck / spd |

Honest status of every row: part5pt = out-of-sample confirmed on fold B and L6M (and on run-merged for NY09, NY05, NY06, AS02); add-ons = fold-A pick checked on fold B / L6M (LEAD, not proof, 5 books); in-sample-only keys are listed in the first report, not here. Full stops per 100: 0.0-0.8 bare, 0.0-0.6 with part5pt: the 150 pt stop is not what hurts these books; the large losses are 60-min / bell exits at a loss, which part5pt halves.

## B2. Fold-A-only pick, read on fold B and L6M (WITH the half-lot cut allowed, 2 lots)
**Fold-A-only pick WITH the half-lot cut allowed (2 lots). Search ran on entries 2023-04..2025-03 only (candidates, greedy steps, 3% rule, and the half-year stability check all inside fold A); fold B 2025-04..2026-10 and L6M were never seen. Income $ / max DD $ = ratio, 1 lot equivalent.**

| book | keys picked on fold A only | window | bare 60 min | bare bell | part5pt alone (hold to bell) | fold-A stack |
|---|---|---|---|---|---|---|
| IR_NY09 | part5pt+recov10pt_b2 | A | 17,325 / 1,884 = 9.2 | 19,575 / 1,685 = 11.6 | 21,863 / 905 = 24.2 | 20,048 / 667 = 30.0 |
| IR_NY09 |  | B | 15,427 / 3,005 = 5.1 | 15,527 / 3,005 = 5.2 | 17,182 / 1,557 = 11.0 | 14,782 / 1,557 = 9.5 |
| IR_NY09 |  | L6M | 4,735 / 0 = no DD | 4,735 / 0 = no DD | 4,735 / 0 = no DD | 3,935 / 205 = 19.2 |
| IR_NY01 | part5pt+chand3+trend0.25+imb10s_0.3 | A | 9,502 / 3,325 = 2.9 | 10,777 / 2,950 = 3.7 | 14,089 / 1,159 = 12.2 | 11,109 / 687 = 16.2 |
| IR_NY01 |  | B | 8,190 / 4,145 = 2.0 | 8,620 / 4,145 = 2.1 | 11,698 / 2,182 = 5.4 | 10,402 / 1,527 = 6.8 |
| IR_NY01 |  | L6M | 1,492 / 4,145 = 0.4 | 1,492 / 4,145 = 0.4 | 3,455 / 2,182 = 1.6 | 4,035 / 1,527 = 2.6 |
| IR_NY06 | part5pt+tx30m | A | 10,265 / 3,167 = 3.2 | 8,370 / 3,605 = 2.3 | 20,150 / 1,567 = 12.9 | 20,180 / 1,280 = 15.8 |
| IR_NY06 |  | B | 11,427 / 4,307 = 2.7 | 9,942 / 4,712 = 2.1 | 17,442 / 2,017 = 8.6 | 17,227 / 1,715 = 10.0 |
| IR_NY06 |  | L6M | 3,502 / 2,813 = 1.2 | 2,687 / 3,628 = 0.7 | 4,647 / 1,826 = 2.5 | 5,307 / 790 = 6.7 |
| IR_NY10 | part5pt+xs2_uw5 | A | 15,923 / 4,592 = 3.5 | 19,018 / 5,273 = 3.6 | 28,405 / 2,516 = 11.3 | 26,478 / 1,155 = 22.9 |
| IR_NY10 |  | B | 12,920 / 7,072 = 1.8 | 12,590 / 7,072 = 1.8 | 22,423 / 2,809 = 8.0 | 23,088 / 1,967 = 11.7 |
| IR_NY10 |  | L6M | 6,308 / 3,005 = 2.1 | 6,308 / 3,005 = 2.1 | 9,268 / 1,600 = 5.8 | 9,933 / 1,967 = 5.0 |
| IR_NY05 | part5pt+tstep10m_25 | A | 3,914 / 5,939 = 0.7 | 7,154 / 5,269 = 1.4 | 26,574 / 2,562 = 10.4 | 27,042 / 1,917 = 14.1 |
| IR_NY05 |  | B | 18,662 / 5,960 = 3.1 | 16,907 / 5,965 = 2.8 | 28,217 / 2,047 = 13.8 | 28,618 / 1,586 = 18.0 |
| IR_NY05 |  | L6M | 11,230 / 1,295 = 8.7 | 9,520 / 3,005 = 3.2 | 12,653 / 1,535 = 8.2 | 12,335 / 1,165 = 10.6 |
| IR_AS04 | step_f50_g0pt+trend0.5+tinst25 | A | 1,308 / 1,816 = 0.7 | 4,518 / 2,329 = 1.9 | 6,458 / 1,217 = 5.3 | 4,867 / 249 = 19.5 |
| IR_AS04 |  | B | 4,577 / 5,523 = 0.8 | 6,372 / 6,431 = 1.0 | 13,987 / 2,651 = 5.3 | 4,754 / 5,415 = 0.9 |
| IR_AS04 |  | L6M | -524 / 3,417 = -0.2 | 3,045 / 4,325 = 0.7 | 5,918 / 2,315 = 2.6 | 615 / 3,034 = 0.2 |
| IR_AS02 | imb5s_0.4+part5pt+xs1.5_uw15 | A | 526 / 1,921 = 0.3 | 2,096 / 3,138 = 0.7 | 4,789 / 1,363 = 3.5 | 5,536 / 506 = 10.9 |
| IR_AS02 |  | B | 7,267 / 1,599 = 4.5 | 12,292 / 779 = 15.8 | 13,064 / 512 = 25.5 | 5,872 / 997 = 5.9 |
| IR_AS02 |  | L6M | 3,313 / 1,599 = 2.1 | 4,843 / 665 = 7.3 | 5,203 / 382 = 13.6 | 2,060 / 997 = 2.1 |
| IR_NP03 | part5pt+spd25pt_60s+step_f50_g0pt+vol1.5+cancel5s | A | 4,992 / 3,299 = 1.5 | 6,537 / 3,801 = 1.7 | 12,089 / 1,555 = 7.8 | 3,579 / 97 = 36.9 |
| IR_NP03 |  | B | 8,983 / 1,610 = 5.6 | 9,403 / 1,610 = 5.8 | 10,810 / 905 = 11.9 | 1,189 / 337 = 3.5 |
| IR_NP03 |  | L6M | 4,165 / 570 = 7.3 | 4,165 / 570 = 7.3 | 4,400 / 335 = 13.1 | 849 / 94 = 9.0 |
| IR_NP06 | part5pt+step_f25_g10pt+kmax2 | A | 5,346 / 4,443 = 1.2 | 6,050 / 4,998 = 1.2 | 22,737 / 2,431 = 9.4 | 16,553 / 813 = 20.4 |
| IR_NP06 |  | B | 15,863 / 3,764 = 4.2 | 19,332 / 3,324 = 5.8 | 24,849 / 1,649 = 15.1 | 12,352 / 662 = 18.7 |
| IR_NP06 |  | L6M | 5,924 / 1,300 = 4.6 | 6,639 / 1,065 = 6.2 | 7,454 / 587 = 12.7 | 4,424 / 335 = 13.2 |
| IR_NY07 | part5pt+stuck30m_best37.5+spd37.5pt_30s | A | 2,535 / 3,628 = 0.7 | 2,434 / 4,934 = 0.5 | 8,869 / 1,865 = 4.8 | 9,800 / 849 = 11.5 |
| IR_NY07 |  | B | 17,544 / 3,005 = 5.8 | 17,544 / 3,005 = 5.8 | 19,497 / 1,642 = 11.9 | 12,397 / 1,227 = 10.1 |
| IR_NY07 |  | L6M | 8,044 / 3,005 = 2.7 | 8,044 / 3,005 = 2.7 | 9,406 / 1,642 = 5.7 | 6,144 / 1,085 = 5.7 |



## B3. Fold-A-only pick WITHOUT the half-lot cut (1 lot) - nothing survives
**Fold-A-only pick WITHOUT the half-lot cut (1 lot). Same procedure.**

| book | keys picked on fold A only | window | bare 60 min | bare bell | - | fold-A stack |
|---|---|---|---|---|---|---|
| IR_NY09 | scr10_b0 | A | 17,325 / 1,884 = 9.2 | 19,575 / 1,685 = 11.6 | - | 18,201 / 1,000 = 18.2 |
| IR_NY09 |  | B | 15,427 / 3,005 = 5.1 | 15,527 / 3,005 = 5.2 | - | 12,737 / 3,010 = 4.2 |
| IR_NY09 |  | L6M | 4,735 / 0 = no DD | 4,735 / 0 = no DD | - | 3,895 / 70 = 55.8 |
| IR_NY01 | cancel5s+xs1.5_uw5+imb10s_0.3+vol2+tinst50 | A | 9,502 / 3,325 = 2.9 | 10,777 / 2,950 = 3.7 | - | 8,557 / 630 = 13.6 |
| IR_NY01 |  | B | 8,190 / 4,145 = 2.0 | 8,620 / 4,145 = 2.1 | - | 1,576 / 2,500 = 0.6 |
| IR_NY01 |  | L6M | 1,492 / 4,145 = 0.4 | 1,492 / 4,145 = 0.4 | - | -545 / 2,500 = -0.2 |
| IR_NY06 | tx30m+tinst50 | A | 10,265 / 3,167 = 3.2 | 8,370 / 3,605 = 2.3 | - | 10,603 / 2,531 = 4.2 |
| IR_NY06 |  | B | 11,427 / 4,307 = 2.7 | 9,942 / 4,712 = 2.1 | - | 9,630 / 4,224 = 2.3 |
| IR_NY06 |  | L6M | 3,502 / 2,813 = 1.2 | 2,687 / 3,628 = 0.7 | - | 4,031 / 1,487 = 2.7 |
| IR_NY10 | xs1.5_uw5+step_f75_g75pt+tinst50 | A | 15,923 / 4,592 = 3.5 | 19,018 / 5,273 = 3.6 | - | 16,413 / 1,969 = 8.3 |
| IR_NY10 |  | B | 12,920 / 7,072 = 1.8 | 12,590 / 7,072 = 1.8 | - | 7,041 / 3,560 = 2.0 |
| IR_NY10 |  | L6M | 6,308 / 3,005 = 2.1 | 6,308 / 3,005 = 2.1 | - | 5,948 / 3,560 = 1.7 |
| IR_NY05 | vol2+tinst50+tstep10m_25+stop120+recov30pt_b7.5 | A | 3,914 / 5,939 = 0.7 | 7,154 / 5,269 = 1.4 | - | 14,853 / 3,932 = 3.8 |
| IR_NY05 |  | B | 18,662 / 5,960 = 3.1 | 16,907 / 5,965 = 2.8 | - | 5,803 / 4,794 = 1.2 |
| IR_NY05 |  | L6M | 11,230 / 1,295 = 8.7 | 9,520 / 3,005 = 3.2 | - | 2,751 / 1,805 = 1.5 |
| IR_AS04 | step_f50_g0pt+trend0.5+tinst25 | A | 1,308 / 1,816 = 0.7 | 4,518 / 2,329 = 1.9 | - | 4,867 / 249 = 19.5 |
| IR_AS04 |  | B | 4,577 / 5,523 = 0.8 | 6,372 / 6,431 = 1.0 | - | 4,754 / 5,415 = 0.9 |
| IR_AS04 |  | L6M | -524 / 3,417 = -0.2 | 3,045 / 4,325 = 0.7 | - | 615 / 3,034 = 0.2 |
| IR_AS02 | imb5s_0.4+xs1.5_uw15 | A | 526 / 1,921 = 0.3 | 2,096 / 3,138 = 0.7 | - | 4,291 / 884 = 4.9 |
| IR_AS02 |  | B | 7,267 / 1,599 = 4.5 | 12,292 / 779 = 15.8 | - | 2,777 / 2,027 = 1.4 |
| IR_AS02 |  | L6M | 3,313 / 1,599 = 2.1 | 4,843 / 665 = 7.3 | - | 593 / 2,027 = 0.3 |
| IR_NP03 | chand1+kmax1+tinst25+sup0.5_5s | A | 4,992 / 3,299 = 1.5 | 6,537 / 3,801 = 1.7 | - | 4,921 / 628 = 7.8 |
| IR_NP03 |  | B | 8,983 / 1,610 = 5.6 | 9,403 / 1,610 = 5.8 | - | 2,910 / 1,794 = 1.6 |
| IR_NP03 |  | L6M | 4,165 / 570 = 7.3 | 4,165 / 570 = 7.3 | - | 1,970 / 830 = 2.4 |
| IR_NP06 | step_f25_g10pt+kmax2+tinst50 | A | 5,346 / 4,443 = 1.2 | 6,050 / 4,998 = 1.2 | - | 11,323 / 1,453 = 7.8 |
| IR_NP06 |  | B | 15,863 / 3,764 = 4.2 | 19,332 / 3,324 = 5.8 | - | 10,409 / 1,026 = 10.1 |
| IR_NP06 |  | L6M | 5,924 / 1,300 = 4.6 | 6,639 / 1,065 = 6.2 | - | 4,179 / 504 = 8.3 |
| IR_NY07 | stuck30m_best2+vol1.25+xs2_uw15+tinst50 | A | 2,535 / 3,628 = 0.7 | 2,434 / 4,934 = 0.5 | - | 6,589 / 1,305 = 5.1 |
| IR_NY07 |  | B | 17,544 / 3,005 = 5.8 | 17,544 / 3,005 = 5.8 | - | 4,596 / 1,773 = 2.6 |
| IR_NY07 |  | L6M | 8,044 / 3,005 = 2.7 | 8,044 / 3,005 = 2.7 | - | 3,181 / 0 = no DD |

## B4. Walk-forward, trailing 12 months -> next quarter (key picked by income/DD on the trailing 12 months among every single key + bare + bell; stacks not walk-forwarded)

**Walk-forward, trailing 12 months -> next quarter, singles + bare + bell, with the half-lot cut allowed (2 lots).** Test span 2024-04..2026-10 (11 quarters). Income / max DD (ratio):

| book | walk-forward pick | fixed part5pt | bare 60 min | bare bell | picks by quarter |
|---|---|---|---|---|---|
| IR_AS02 | 9,291 / 1,581 = 5.9 | 10,973 / 794 = 13.8 | 6,843 / 1,921 = 3.6 | 12,553 / 3,138 = 4.0 | struct2pt struct2pt cut5m_10pt cut5m_10pt part5pt part5pt part5pt tx_none tx_none part5pt vol1.25 |
| IR_AS04 | 9,178 / 2,329 = 3.9 | 14,883 / 1,996 = 7.5 | 5,351 / 5,523 = 1.0 | 8,955 / 6,431 = 1.4 | pull_scratch_fix2m ts5m tx_none ts5m part5pt part5pt recov10pt_b2 part5pt part5pt spd10pt_30s spd10pt_30s |
| IR_NP03 | 10,324 / 1,562 = 6.6 | 17,130 / 1,555 = 11.0 | 13,588 / 3,005 = 4.5 | 14,203 / 3,005 = 4.7 | part5pt chand1 step_f50_g0pt step_f50_g0pt step_f50_g0pt step_f50_g0pt bar2 part5pt part5pt step_f75_g0pt cancel3s |
| IR_NP06 | 27,093 / 1,830 = 14.8 | 34,477 / 1,830 = 18.8 | 18,075 / 3,764 = 4.8 | 23,798 / 4,968 = 4.8 | part5pt part5pt part5pt part5pt part5pt part5pt part5pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f50_g0pt |
| IR_NY01 | 16,509 / 2,182 = 7.6 | 18,132 / 2,182 = 8.3 | 12,597 / 4,145 = 3.0 | 13,402 / 4,145 = 3.2 | imb10s_0.3 part5pt part5pt part5pt part5pt step_f25_g0pt part5pt part5pt part5pt part5pt step_f75_g0pt |
| IR_NY05 | 34,189 / 4,619 = 7.4 | 40,431 / 2,562 = 15.8 | 18,688 / 5,960 = 3.1 | 19,048 / 5,965 = 3.2 | part5pt part5pt step_f25_g0pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt |
| IR_NY06 | 30,873 / 1,815 = 17.0 | 30,873 / 1,815 = 17.0 | 18,908 / 4,307 = 4.4 | 15,683 / 4,712 = 3.3 | part5pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt part5pt |
| IR_NY07 | 13,654 / 2,553 = 5.3 | 23,843 / 1,642 = 14.5 | 17,103 / 3,005 = 5.7 | 17,568 / 3,259 = 5.4 | scr10_b0 scr10_b0 part5pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt part5pt scr60_b15 scr60_b15 |
| IR_NY09 | 18,815 / 3,005 = 6.3 | 28,858 / 1,557 = 18.5 | 26,365 / 3,005 = 8.8 | 28,175 / 3,005 = 9.4 | step_f25_g0pt step_f25_g0pt scr10_b0 scr10_b0 tx90m tx90m tx90m tx90m step_f50_g0pt step_f50_g0pt cancel3s |
| IR_NY10 | 28,893 / 2,809 = 10.3 | 39,550 / 2,809 = 14.1 | 26,250 / 7,072 = 3.7 | 25,790 / 7,072 = 3.6 | part5pt xs1.5_uw15 part5pt part5pt step_f50_g0pt step_f25_g0pt part5pt part5pt part5pt part5pt vol1.25 |

**Walk-forward, trailing 12 months -> next quarter, singles + bare + bell, without PART (1 lot).** Test span 2024-04..2026-10 (11 quarters). Income / max DD (ratio):

| book | walk-forward pick | fixed part5pt | bare 60 min | bare bell | picks by quarter |
|---|---|---|---|---|---|
| IR_AS02 | 6,531 / 2,851 = 2.3 | 10,973 / 794 = 13.8 | 6,843 / 1,921 = 3.6 | 12,553 / 3,138 = 4.0 | struct2pt struct2pt cut5m_10pt cut5m_10pt cut5m_10pt tx90m tx90m tx_none tx_none tx_none vol1.25 |
| IR_AS04 | 2,791 / 4,766 = 0.6 | 14,883 / 1,996 = 7.5 | 5,351 / 5,523 = 1.0 | 8,955 / 6,431 = 1.4 | pull_scratch_fix2m ts5m tx_none ts5m step_f50_g5pt scr10_b2 recov10pt_b2 scr10_b2 cut15m_30pt spd10pt_30s spd10pt_30s |
| IR_NP03 | 8,357 / 1,562 = 5.4 | 17,130 / 1,555 = 11.0 | 13,588 / 3,005 = 4.5 | 14,203 / 3,005 = 4.7 | xs1_uw5 chand1 step_f50_g0pt step_f50_g0pt step_f50_g0pt step_f50_g0pt bar2 step_f50_g0pt step_f50_g10pt step_f75_g0pt cancel3s |
| IR_NP06 | 11,889 / 2,298 = 5.2 | 34,477 / 1,830 = 18.8 | 18,075 / 3,764 = 4.8 | 23,798 / 4,968 = 4.8 | xs1.5_uw15 xs1.5_uw15 xs1.5_uw15 step_f25_g10pt step_f25_g10pt step_f25_g10pt step_f25_g10pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f50_g0pt |
| IR_NY01 | 10,808 / 4,145 = 2.6 | 18,132 / 2,182 = 8.3 | 12,597 / 4,145 = 3.0 | 13,402 / 4,145 = 3.2 | imb10s_0.3 tx90m cancel3s cancel5s cancel5s step_f25_g0pt tx_none tx_none tx_none ts15m step_f75_g0pt |
| IR_NY05 | 5,452 / 8,233 = 0.7 | 40,431 / 2,562 = 15.8 | 18,688 / 5,960 = 3.1 | 19,048 / 5,965 = 3.2 | ts10m ts5m step_f25_g0pt tstep10m_25 tstep10m_25 tstep10m_25 vol1.5 scr30_b15 step_f50_g0pt step_f50_g0pt tstep15m_50 |
| IR_NY06 | 8,923 / 5,728 = 1.6 | 30,873 / 1,815 = 17.0 | 18,908 / 4,307 = 4.4 | 15,683 / 4,712 = 3.3 | trend0.25 chand4 chand4 stop90 pull_scratch_fix30m step_f75_g20pt step_f75_g0pt step_f75_g0pt tstep10m_50 pull_mkt_p90 xs1.5_uw15 |
| IR_NY07 | 8,314 / 3,005 = 2.8 | 23,843 / 1,642 = 14.5 | 17,103 / 3,005 = 5.7 | 17,568 / 3,259 = 5.4 | scr10_b0 scr10_b0 scr20_b0 step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt scr60_b15 scr60_b15 |
| IR_NY09 | 18,815 / 3,005 = 6.3 | 28,858 / 1,557 = 18.5 | 26,365 / 3,005 = 8.8 | 28,175 / 3,005 = 9.4 | step_f25_g0pt step_f25_g0pt scr10_b0 scr10_b0 tx90m tx90m tx90m tx90m step_f50_g0pt step_f50_g0pt cancel3s |
| IR_NY10 | 11,862 / 7,072 = 1.7 | 39,550 / 2,809 = 14.1 | 26,250 / 7,072 = 3.7 | 25,790 / 7,072 = 3.6 | xs1.5_uw15 xs1.5_uw15 recov20pt_b2 step_f50_g0pt step_f50_g0pt step_f25_g0pt tinst50 tx45m xs2_uw5 vol1.25 vol1.25 |

## B5. How many trades each key touches (in-sample stacks, step by step)
"changed" = trades present in both steps whose net differs by > 0.5 tick; "removed/added" = entries blocked or newly taken (entry-side keys, busy-time shifts); delta = change of income $; top-3 share = the three largest single-trade improvements as a share of the positive delta (high = the gain rests on a handful of trades); trades hit with a loss reduction >= $500 counted separately.

| book | key (step) | changed | removed | added | delta income $ | top-3 share of delta | trades improved >= $500 | trades worsened >= $500 | worsened $ total |
|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | part5pt (1) | 13 | 0 | 0 | 3,942 | 75% | 3 | 0 | 0 |
| IR_NY09 | trend0.5 (2) | 0 | 27 | 0 | -397 | n/a | 0 | 0 | 0 |
| IR_NY09 | cut15m_75pt (3) | 1 | 0 | 0 | 75 | 100% | 0 | 0 | 0 |
| IR_NY01 | part5pt (1) | 20 | 0 | 0 | 6,390 | 43% | 5 | 0 | 0 |
| IR_NY01 | scr60_b2 (2) | 9 | 0 | 0 | 192 | 769% | 1 | 0 | 0 |
| IR_NY01 | chand3 (3) | 22 | 0 | 0 | -4,102 | n/a | 0 | 3 | -1,985 |
| IR_NY06 | part5pt (1) | 44 | 0 | 0 | 19,280 | 22% | 14 | 0 | 0 |
| IR_NY06 | tstep10m_25 (2) | 28 | 0 | 6 | 56 | 3659% | 4 | 6 | -4,360 |
| IR_NY10 | part5pt (1) | 46 | 0 | 0 | 19,220 | 23% | 16 | 0 | 0 |
| IR_NY10 | tstep5m_25 (2) | 49 | 0 | 5 | -3,554 | n/a | 4 | 9 | -5,852 |
| IR_NY10 | stop120 (3) | 31 | 0 | 1 | -1,585 | n/a | 0 | 3 | -2,630 |
| IR_NY05 | part5pt (1) | 104 | 0 | 0 | 30,730 | 14% | 20 | 0 | 0 |
| IR_NY05 | tstep10m_25 (2) | 45 | 0 | 10 | 869 | 289% | 7 | 9 | -5,320 |
| IR_AS04 | part5pt (1) | 23 | 0 | 0 | 9,555 | 45% | 8 | 0 | 0 |
| IR_AS04 | cut5m_20pt (2) | 14 | 0 | 3 | -145 | n/a | 3 | 1 | -508 |
| IR_AS04 | imb10s_0.3 (3) | 34 | 0 | 5 | -2,289 | n/a | 2 | 0 | 0 |
| IR_AS02 | sup0.4_3s (1) | 23 | 0 | 0 | -2,295 | n/a | 1 | 2 | -1,290 |
| IR_AS02 | part5pt (2) | 27 | 0 | 0 | 3,320 | 53% | 1 | 0 | 0 |
| IR_NP03 | part5pt (1) | 14 | 0 | 0 | 6,960 | 47% | 7 | 0 | 0 |
| IR_NP03 | spd25pt_60s (2) | 15 | 0 | 0 | -4,185 | n/a | 2 | 5 | -3,065 |
| IR_NP03 | step_f75_g10pt (3) | 27 | 0 | 0 | 197 | 857% | 3 | 0 | 0 |
| IR_NP03 | pull_mkt_fix30m (4) | 12 | 0 | 0 | -1,338 | n/a | 1 | 0 | 0 |
| IR_NP06 | part5pt (1) | 66 | 0 | 0 | 22,205 | 20% | 13 | 0 | 0 |
| IR_NP06 | pull_scratch_fix15m (2) | 100 | 0 | 51 | -8,779 | n/a | 6 | 12 | -8,768 |
| IR_NP06 | kmax2 (3) | 0 | 5 | 0 | 919 | 0% | 0 | 0 | 0 |
| IR_NY07 | part5pt (1) | 23 | 0 | 0 | 8,388 | 51% | 6 | 0 | 0 |
| IR_NY07 | cut5m_10pt (2) | 37 | 0 | 4 | -6,997 | n/a | 5 | 7 | -5,788 |
| IR_NY07 | recov30pt_b7.5 (3) | 3 | 0 | 1 | 218 | 326% | 1 | 1 | -508 |

## B6. Run-merged basis, and the priced half-lot exit (extra adverse ticks on the half-lot market exit; stack = the in-sample hold-to-bell stack of the record book)

### IR_NY09 (record level, for comparison)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |
| part5pt_slip0 | 605 | 39,044 | 1,557 | 25.1 | 21,863 | 17,182 | 4,735 | 1 (0.2) | 2.1 | -1,557 | -1,482 |
| part5pt_slip1 | 605 | 39,012 | 1,560 | 25.0 | 21,840 | 17,172 | 4,735 | 1 (0.2) | 2.1 | -1,560 | -1,485 |
| part5pt_slip2 | 605 | 38,979 | 1,562 | 24.9 | 21,818 | 17,162 | 4,735 | 1 (0.2) | 2.1 | -1,562 | -1,487 |
| part5pt_slip4 | 605 | 38,914 | 1,567 | 24.8 | 21,773 | 17,142 | 4,735 | 1 (0.2) | 2.1 | -1,567 | -1,492 |
| part5pt_slip8 | 605 | 38,784 | 1,577 | 24.6 | 21,683 | 17,102 | 4,735 | 1 (0.2) | 2.1 | -1,577 | -1,502 |
| part5pt_slip16 | 605 | 38,524 | 1,597 | 24.1 | 21,503 | 17,022 | 4,735 | 1 (0.2) | 2.1 | -1,597 | -1,522 |
| stack_slip0 | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |
| stack_slip1 | 578 | 38,692 | 847 | 45.7 | 20,863 | 17,830 | 4,735 | 0 (0.0) | 2.1 | -847 | -847 |
| stack_slip2 | 578 | 38,662 | 850 | 45.5 | 20,840 | 17,822 | 4,735 | 0 (0.0) | 2.1 | -850 | -850 |
| stack_slip4 | 578 | 38,602 | 855 | 45.2 | 20,795 | 17,807 | 4,735 | 0 (0.0) | 2.1 | -855 | -855 |
| stack_slip8 | 578 | 38,482 | 865 | 44.5 | 20,705 | 17,777 | 4,735 | 0 (0.0) | 2.1 | -865 | -865 |
| stack_slip16 | 578 | 38,242 | 885 | 43.2 | 20,525 | 17,717 | 4,735 | 0 (0.0) | 2.1 | -885 | -885 |

### IRR_NY09 (run-merged)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 611 | 35,398 | 3,005 | 11.8 | 16,994 | 18,403 | 4,961 | 1 (0.2) | 2.0 | -3,005 | -3,005 |
| bell | 611 | 35,563 | 3,005 | 11.8 | 17,159 | 18,403 | 4,961 | 1 (0.2) | 2.0 | -3,005 | -3,005 |
| part5pt_slip0 | 611 | 39,490 | 1,575 | 25.1 | 20,389 | 19,101 | 4,961 | 1 (0.2) | 2.1 | -1,575 | -1,575 |
| part5pt_slip1 | 611 | 39,458 | 1,577 | 25.0 | 20,364 | 19,093 | 4,961 | 1 (0.2) | 2.1 | -1,577 | -1,577 |
| part5pt_slip2 | 611 | 39,425 | 1,580 | 25.0 | 20,339 | 19,086 | 4,961 | 1 (0.2) | 2.1 | -1,580 | -1,580 |
| part5pt_slip4 | 611 | 39,360 | 1,585 | 24.8 | 20,289 | 19,071 | 4,961 | 1 (0.2) | 2.1 | -1,585 | -1,585 |
| part5pt_slip8 | 611 | 39,230 | 1,595 | 24.6 | 20,189 | 19,041 | 4,961 | 1 (0.2) | 2.1 | -1,595 | -1,595 |
| part5pt_slip16 | 611 | 38,970 | 1,615 | 24.1 | 19,989 | 18,981 | 4,961 | 1 (0.2) | 2.1 | -1,615 | -1,615 |
| stack_slip0 | 587 | 37,686 | 1,575 | 23.9 | 19,487 | 18,199 | 4,961 | 1 (0.2) | 2.2 | -1,575 | -1,575 |
| stack_slip1 | 587 | 37,654 | 1,577 | 23.9 | 19,462 | 18,191 | 4,961 | 1 (0.2) | 2.2 | -1,577 | -1,577 |
| stack_slip2 | 587 | 37,621 | 1,580 | 23.8 | 19,437 | 18,184 | 4,961 | 1 (0.2) | 2.2 | -1,580 | -1,580 |
| stack_slip4 | 587 | 37,556 | 1,585 | 23.7 | 19,387 | 18,169 | 4,961 | 1 (0.2) | 2.2 | -1,585 | -1,585 |
| stack_slip8 | 587 | 37,426 | 1,595 | 23.5 | 19,287 | 18,139 | 4,961 | 1 (0.2) | 2.2 | -1,595 | -1,595 |
| stack_slip16 | 587 | 37,166 | 1,615 | 23.0 | 19,087 | 18,079 | 4,961 | 1 (0.2) | 2.2 | -1,615 | -1,615 |

### IR_NY05 (record level, for comparison)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |
| part5pt_slip0 | 975 | 54,791 | 2,562 | 21.4 | 26,574 | 28,217 | 12,653 | 5 (0.5) | 11.1 | -1,872 | -1,757 |
| part5pt_slip1 | 975 | 54,531 | 2,567 | 21.2 | 26,404 | 28,127 | 12,628 | 5 (0.5) | 11.1 | -1,875 | -1,760 |
| part5pt_slip2 | 975 | 54,271 | 2,572 | 21.1 | 26,234 | 28,037 | 12,603 | 5 (0.5) | 11.1 | -1,877 | -1,762 |
| part5pt_slip4 | 975 | 53,751 | 2,582 | 20.8 | 25,894 | 27,857 | 12,553 | 5 (0.5) | 11.1 | -1,882 | -1,767 |
| part5pt_slip8 | 975 | 52,711 | 2,602 | 20.3 | 25,214 | 27,497 | 12,453 | 5 (0.5) | 11.1 | -1,892 | -1,777 |
| part5pt_slip16 | 975 | 50,631 | 2,642 | 19.2 | 23,854 | 26,777 | 12,253 | 5 (0.5) | 11.1 | -1,912 | -1,797 |
| stack_slip0 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0 (0.0) | 11.9 | -1,497 | -1,382 |
| stack_slip1 | 985 | 55,380 | 1,935 | 28.6 | 26,860 | 28,520 | 12,308 | 0 (0.0) | 11.9 | -1,500 | -1,385 |
| stack_slip2 | 985 | 55,100 | 1,952 | 28.2 | 26,677 | 28,423 | 12,280 | 0 (0.0) | 11.9 | -1,502 | -1,387 |
| stack_slip4 | 985 | 54,540 | 1,987 | 27.4 | 26,312 | 28,228 | 12,225 | 0 (0.0) | 11.9 | -1,507 | -1,392 |
| stack_slip8 | 985 | 53,420 | 2,057 | 26.0 | 25,582 | 27,838 | 12,115 | 0 (0.0) | 11.9 | -1,517 | -1,402 |
| stack_slip16 | 985 | 51,180 | 2,197 | 23.3 | 24,122 | 27,058 | 11,895 | 0 (0.0) | 11.9 | -1,537 | -1,422 |

### IRC_NY05 (run-merged)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 978 | 17,726 | 9,346 | 1.9 | 628 | 17,098 | 10,681 | 4 (0.4) | 10.7 | -3,010 | -3,005 |
| bell | 978 | 17,676 | 8,010 | 2.2 | 2,418 | 15,258 | 8,891 | 5 (0.5) | 10.5 | -3,010 | -3,010 |
| part5pt_slip0 | 978 | 51,644 | 3,251 | 15.9 | 24,196 | 27,448 | 12,396 | 5 (0.5) | 11.1 | -1,857 | -1,742 |
| part5pt_slip1 | 978 | 51,381 | 3,258 | 15.8 | 24,026 | 27,356 | 12,371 | 5 (0.5) | 11.1 | -1,860 | -1,745 |
| part5pt_slip2 | 978 | 51,119 | 3,266 | 15.7 | 23,856 | 27,263 | 12,346 | 5 (0.5) | 11.1 | -1,862 | -1,747 |
| part5pt_slip4 | 978 | 50,594 | 3,281 | 15.4 | 23,516 | 27,078 | 12,296 | 5 (0.5) | 11.1 | -1,867 | -1,752 |
| part5pt_slip8 | 978 | 49,544 | 3,311 | 15.0 | 22,836 | 26,708 | 12,196 | 5 (0.5) | 11.1 | -1,877 | -1,762 |
| part5pt_slip16 | 978 | 47,444 | 3,371 | 14.1 | 21,476 | 25,968 | 11,996 | 5 (0.5) | 11.1 | -1,897 | -1,782 |
| stack_slip0 | 988 | 53,191 | 1,852 | 28.7 | 25,969 | 27,221 | 12,063 | 0 (0.0) | 12.0 | -1,480 | -1,365 |
| stack_slip1 | 988 | 52,906 | 1,870 | 28.3 | 25,787 | 27,119 | 12,036 | 0 (0.0) | 12.0 | -1,482 | -1,367 |
| stack_slip2 | 988 | 52,621 | 1,887 | 27.9 | 25,604 | 27,016 | 12,008 | 0 (0.0) | 12.0 | -1,485 | -1,370 |
| stack_slip4 | 988 | 52,051 | 1,922 | 27.1 | 25,239 | 26,811 | 11,953 | 0 (0.0) | 12.0 | -1,490 | -1,375 |
| stack_slip8 | 988 | 50,911 | 1,992 | 25.6 | 24,509 | 26,401 | 11,843 | 0 (0.0) | 12.0 | -1,500 | -1,385 |
| stack_slip16 | 988 | 48,631 | 2,132 | 22.8 | 23,049 | 25,581 | 11,623 | 0 (0.0) | 12.0 | -1,520 | -1,405 |

### IR_NY06 (record level, for comparison)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| bell | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |
| part5pt_slip0 | 882 | 37,591 | 2,017 | 18.6 | 20,150 | 17,442 | 4,647 | 5 (0.6) | 5.2 | -1,655 | -1,655 |
| part5pt_slip1 | 882 | 37,476 | 2,022 | 18.5 | 20,082 | 17,394 | 4,634 | 5 (0.6) | 5.2 | -1,657 | -1,657 |
| part5pt_slip2 | 882 | 37,361 | 2,027 | 18.4 | 20,015 | 17,347 | 4,622 | 5 (0.6) | 5.2 | -1,660 | -1,660 |
| part5pt_slip4 | 882 | 37,131 | 2,037 | 18.2 | 19,880 | 17,252 | 4,597 | 5 (0.6) | 5.2 | -1,665 | -1,665 |
| part5pt_slip8 | 882 | 36,671 | 2,057 | 17.8 | 19,610 | 17,062 | 4,547 | 5 (0.6) | 5.2 | -1,675 | -1,675 |
| part5pt_slip16 | 882 | 35,751 | 2,097 | 17.0 | 19,070 | 16,682 | 4,447 | 5 (0.6) | 5.2 | -1,695 | -1,695 |
| stack_slip0 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0 (0.0) | 6.1 | -1,225 | -1,117 |
| stack_slip1 | 888 | 37,512 | 1,412 | 26.6 | 18,975 | 18,537 | 5,554 | 0 (0.0) | 6.1 | -1,227 | -1,120 |
| stack_slip2 | 888 | 37,377 | 1,417 | 26.4 | 18,893 | 18,484 | 5,542 | 0 (0.0) | 6.1 | -1,230 | -1,122 |
| stack_slip4 | 888 | 37,107 | 1,427 | 26.0 | 18,728 | 18,379 | 5,517 | 0 (0.0) | 6.1 | -1,235 | -1,127 |
| stack_slip8 | 888 | 36,567 | 1,447 | 25.3 | 18,398 | 18,169 | 5,467 | 0 (0.0) | 6.1 | -1,245 | -1,137 |
| stack_slip16 | 888 | 35,487 | 1,487 | 23.9 | 17,738 | 17,749 | 5,367 | 0 (0.0) | 6.1 | -1,265 | -1,157 |

### IRC_NY06 (run-merged)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 849 | 11,876 | 7,391 | 1.6 | 5,058 | 6,818 | 3,252 | 4 (0.5) | 6.1 | -3,005 | -3,005 |
| bell | 849 | 14,021 | 7,391 | 1.9 | 7,858 | 6,163 | 3,252 | 5 (0.6) | 5.8 | -3,005 | -3,005 |
| part5pt_slip0 | 849 | 34,083 | 3,201 | 10.6 | 19,033 | 15,051 | 5,267 | 5 (0.6) | 5.8 | -1,577 | -1,577 |
| part5pt_slip1 | 849 | 33,961 | 3,213 | 10.6 | 18,953 | 15,008 | 5,259 | 5 (0.6) | 5.8 | -1,580 | -1,580 |
| part5pt_slip2 | 849 | 33,838 | 3,226 | 10.5 | 18,873 | 14,966 | 5,252 | 5 (0.6) | 5.8 | -1,582 | -1,582 |
| part5pt_slip4 | 849 | 33,593 | 3,251 | 10.3 | 18,713 | 14,881 | 5,237 | 5 (0.6) | 5.8 | -1,587 | -1,587 |
| part5pt_slip8 | 849 | 33,103 | 3,301 | 10.0 | 18,393 | 14,711 | 5,207 | 5 (0.6) | 5.8 | -1,597 | -1,597 |
| part5pt_slip16 | 849 | 32,123 | 3,401 | 9.4 | 17,753 | 14,371 | 5,147 | 5 (0.6) | 5.8 | -1,617 | -1,617 |
| stack_slip0 | 850 | 26,208 | 3,966 | 6.6 | 14,553 | 11,656 | 3,732 | 1 (0.1) | 7.1 | -1,577 | -1,577 |
| stack_slip1 | 850 | 26,058 | 3,981 | 6.5 | 14,458 | 11,601 | 3,722 | 1 (0.1) | 7.1 | -1,580 | -1,580 |
| stack_slip2 | 850 | 25,908 | 3,996 | 6.5 | 14,363 | 11,546 | 3,712 | 1 (0.1) | 7.1 | -1,582 | -1,582 |
| stack_slip4 | 850 | 25,608 | 4,026 | 6.4 | 14,173 | 11,436 | 3,692 | 1 (0.1) | 7.1 | -1,587 | -1,587 |
| stack_slip8 | 850 | 25,008 | 4,086 | 6.1 | 13,793 | 11,216 | 3,652 | 1 (0.1) | 7.1 | -1,597 | -1,597 |
| stack_slip16 | 850 | 23,808 | 4,206 | 5.7 | 13,033 | 10,776 | 3,572 | 1 (0.1) | 7.1 | -1,617 | -1,617 |

### IR_AS02 (record level, for comparison)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |
| part5pt_slip0 | 333 | 17,853 | 1,363 | 13.1 | 4,789 | 13,064 | 5,203 | 0 (0.0) | 5.7 | -1,070 | -1,070 |
| part5pt_slip1 | 333 | 17,808 | 1,370 | 13.0 | 4,756 | 13,052 | 5,198 | 0 (0.0) | 5.7 | -1,072 | -1,072 |
| part5pt_slip2 | 333 | 17,763 | 1,378 | 12.9 | 4,724 | 13,039 | 5,193 | 0 (0.0) | 5.7 | -1,075 | -1,075 |
| part5pt_slip4 | 333 | 17,673 | 1,393 | 12.7 | 4,659 | 13,014 | 5,183 | 0 (0.0) | 5.7 | -1,080 | -1,080 |
| part5pt_slip8 | 333 | 17,493 | 1,423 | 12.3 | 4,529 | 12,964 | 5,163 | 0 (0.0) | 5.7 | -1,090 | -1,090 |
| part5pt_slip16 | 333 | 17,133 | 1,483 | 11.6 | 4,269 | 12,864 | 5,123 | 0 (0.0) | 5.7 | -1,110 | -1,110 |
| stack_slip0 | 333 | 15,413 | 1,104 | 14.0 | 4,309 | 11,104 | 4,160 | 0 (0.0) | 10.2 | -1,070 | -1,070 |
| stack_slip1 | 333 | 15,341 | 1,109 | 13.8 | 4,266 | 11,074 | 4,148 | 0 (0.0) | 10.2 | -1,072 | -1,072 |
| stack_slip2 | 333 | 15,268 | 1,114 | 13.7 | 4,224 | 11,044 | 4,135 | 0 (0.0) | 10.2 | -1,075 | -1,075 |
| stack_slip4 | 333 | 15,123 | 1,124 | 13.5 | 4,139 | 10,984 | 4,110 | 0 (0.0) | 10.2 | -1,080 | -1,080 |
| stack_slip8 | 333 | 14,833 | 1,144 | 13.0 | 3,969 | 10,864 | 4,060 | 0 (0.0) | 10.2 | -1,090 | -1,090 |
| stack_slip16 | 333 | 14,253 | 1,184 | 12.0 | 3,629 | 10,624 | 3,960 | 0 (0.0) | 10.2 | -1,110 | -1,110 |

### IRC_AS02 (run-merged)

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 269 | 2,838 | 3,518 | 0.8 | 3,335 | -497 | -584 | 1 (0.4) | 9.7 | -3,005 | -2,930 |
| bell | 268 | 10,753 | 3,464 | 3.1 | 4,975 | 5,778 | 4,631 | 2 (0.7) | 4.1 | -3,015 | -2,940 |
| part5pt_slip0 | 268 | 14,373 | 1,717 | 8.4 | 5,522 | 8,851 | 4,673 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| part5pt_slip1 | 268 | 14,345 | 1,722 | 8.3 | 5,510 | 8,836 | 4,668 | 2 (0.7) | 4.1 | -1,610 | -1,535 |
| part5pt_slip2 | 268 | 14,318 | 1,727 | 8.3 | 5,497 | 8,821 | 4,663 | 2 (0.7) | 4.1 | -1,612 | -1,537 |
| part5pt_slip4 | 268 | 14,263 | 1,737 | 8.2 | 5,472 | 8,791 | 4,653 | 2 (0.7) | 4.1 | -1,617 | -1,542 |
| part5pt_slip8 | 268 | 14,153 | 1,757 | 8.1 | 5,422 | 8,731 | 4,633 | 2 (0.7) | 4.1 | -1,627 | -1,552 |
| part5pt_slip16 | 268 | 13,933 | 1,797 | 7.8 | 5,322 | 8,611 | 4,593 | 2 (0.7) | 4.1 | -1,647 | -1,572 |
| stack_slip0 | 269 | 12,986 | 1,717 | 7.6 | 4,145 | 8,841 | 4,128 | 1 (0.4) | 8.2 | -1,607 | -1,532 |
| stack_slip1 | 269 | 12,936 | 1,722 | 7.5 | 4,120 | 8,816 | 4,121 | 1 (0.4) | 8.2 | -1,610 | -1,535 |
| stack_slip2 | 269 | 12,886 | 1,727 | 7.5 | 4,095 | 8,791 | 4,113 | 1 (0.4) | 8.2 | -1,612 | -1,537 |
| stack_slip4 | 269 | 12,786 | 1,737 | 7.4 | 4,045 | 8,741 | 4,098 | 1 (0.4) | 8.2 | -1,617 | -1,542 |
| stack_slip8 | 269 | 12,586 | 1,757 | 7.2 | 3,945 | 8,641 | 4,068 | 1 (0.4) | 8.2 | -1,627 | -1,552 |
| stack_slip16 | 269 | 12,186 | 1,797 | 6.8 | 3,745 | 8,441 | 4,008 | 1 (0.4) | 8.2 | -1,647 | -1,572 |


Compact view (rows: bare / bell / part5pt at +0, +4 (1 pt), +8 (2 pt), +16 (4 pt) ticks / in-sample stack at +0 and +16):

#### IR_NY09 (record level, for comparison)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 605 | 32,752 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 1 (0.2) | 2.3 | -3,005 | -2,930 |
| bell | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 1 (0.2) | 2.0 | -3,005 | -2,930 |
| part5pt_slip0 | 605 | 39,044 | 1,557 | 25.1 | 21,863 | 17,182 | 4,735 | 1 (0.2) | 2.1 | -1,557 | -1,482 |
| part5pt_slip4 | 605 | 38,914 | 1,567 | 24.8 | 21,773 | 17,142 | 4,735 | 1 (0.2) | 2.1 | -1,567 | -1,492 |
| part5pt_slip8 | 605 | 38,784 | 1,577 | 24.6 | 21,683 | 17,102 | 4,735 | 1 (0.2) | 2.1 | -1,577 | -1,502 |
| part5pt_slip16 | 605 | 38,524 | 1,597 | 24.1 | 21,503 | 17,022 | 4,735 | 1 (0.2) | 2.1 | -1,597 | -1,522 |
| stack_slip0 | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |
| stack_slip16 | 578 | 38,242 | 885 | 43.2 | 20,525 | 17,717 | 4,735 | 0 (0.0) | 2.1 | -885 | -885 |

#### IRR_NY09 (run-merged)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 611 | 35,398 | 3,005 | 11.8 | 16,994 | 18,403 | 4,961 | 1 (0.2) | 2.0 | -3,005 | -3,005 |
| bell | 611 | 35,563 | 3,005 | 11.8 | 17,159 | 18,403 | 4,961 | 1 (0.2) | 2.0 | -3,005 | -3,005 |
| part5pt_slip0 | 611 | 39,490 | 1,575 | 25.1 | 20,389 | 19,101 | 4,961 | 1 (0.2) | 2.1 | -1,575 | -1,575 |
| part5pt_slip4 | 611 | 39,360 | 1,585 | 24.8 | 20,289 | 19,071 | 4,961 | 1 (0.2) | 2.1 | -1,585 | -1,585 |
| part5pt_slip8 | 611 | 39,230 | 1,595 | 24.6 | 20,189 | 19,041 | 4,961 | 1 (0.2) | 2.1 | -1,595 | -1,595 |
| part5pt_slip16 | 611 | 38,970 | 1,615 | 24.1 | 19,989 | 18,981 | 4,961 | 1 (0.2) | 2.1 | -1,615 | -1,615 |
| stack_slip0 | 587 | 37,686 | 1,575 | 23.9 | 19,487 | 18,199 | 4,961 | 1 (0.2) | 2.2 | -1,575 | -1,575 |
| stack_slip16 | 587 | 37,166 | 1,615 | 23.0 | 19,087 | 18,079 | 4,961 | 1 (0.2) | 2.2 | -1,615 | -1,615 |

#### IR_NY05 (record level, for comparison)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 975 | 22,576 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 4 (0.4) | 10.8 | -3,005 | -3,005 |
| bell | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 5 (0.5) | 10.6 | -3,005 | -3,005 |
| part5pt_slip0 | 975 | 54,791 | 2,562 | 21.4 | 26,574 | 28,217 | 12,653 | 5 (0.5) | 11.1 | -1,872 | -1,757 |
| part5pt_slip4 | 975 | 53,751 | 2,582 | 20.8 | 25,894 | 27,857 | 12,553 | 5 (0.5) | 11.1 | -1,882 | -1,767 |
| part5pt_slip8 | 975 | 52,711 | 2,602 | 20.3 | 25,214 | 27,497 | 12,453 | 5 (0.5) | 11.1 | -1,892 | -1,777 |
| part5pt_slip16 | 975 | 50,631 | 2,642 | 19.2 | 23,854 | 26,777 | 12,253 | 5 (0.5) | 11.1 | -1,912 | -1,797 |
| stack_slip0 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0 (0.0) | 11.9 | -1,497 | -1,382 |
| stack_slip16 | 985 | 51,180 | 2,197 | 23.3 | 24,122 | 27,058 | 11,895 | 0 (0.0) | 11.9 | -1,537 | -1,422 |

#### IRC_NY05 (run-merged)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 978 | 17,726 | 9,346 | 1.9 | 628 | 17,098 | 10,681 | 4 (0.4) | 10.7 | -3,010 | -3,005 |
| bell | 978 | 17,676 | 8,010 | 2.2 | 2,418 | 15,258 | 8,891 | 5 (0.5) | 10.5 | -3,010 | -3,010 |
| part5pt_slip0 | 978 | 51,644 | 3,251 | 15.9 | 24,196 | 27,448 | 12,396 | 5 (0.5) | 11.1 | -1,857 | -1,742 |
| part5pt_slip4 | 978 | 50,594 | 3,281 | 15.4 | 23,516 | 27,078 | 12,296 | 5 (0.5) | 11.1 | -1,867 | -1,752 |
| part5pt_slip8 | 978 | 49,544 | 3,311 | 15.0 | 22,836 | 26,708 | 12,196 | 5 (0.5) | 11.1 | -1,877 | -1,762 |
| part5pt_slip16 | 978 | 47,444 | 3,371 | 14.1 | 21,476 | 25,968 | 11,996 | 5 (0.5) | 11.1 | -1,897 | -1,782 |
| stack_slip0 | 988 | 53,191 | 1,852 | 28.7 | 25,969 | 27,221 | 12,063 | 0 (0.0) | 12.0 | -1,480 | -1,365 |
| stack_slip16 | 988 | 48,631 | 2,132 | 22.8 | 23,049 | 25,581 | 11,623 | 0 (0.0) | 12.0 | -1,520 | -1,405 |

#### IR_NY06 (record level, for comparison)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 884 | 21,691 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 3 (0.3) | 5.3 | -3,005 | -2,930 |
| bell | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 5 (0.6) | 5.2 | -3,005 | -3,005 |
| part5pt_slip0 | 882 | 37,591 | 2,017 | 18.6 | 20,150 | 17,442 | 4,647 | 5 (0.6) | 5.2 | -1,655 | -1,655 |
| part5pt_slip4 | 882 | 37,131 | 2,037 | 18.2 | 19,880 | 17,252 | 4,597 | 5 (0.6) | 5.2 | -1,665 | -1,665 |
| part5pt_slip8 | 882 | 36,671 | 2,057 | 17.8 | 19,610 | 17,062 | 4,547 | 5 (0.6) | 5.2 | -1,675 | -1,675 |
| part5pt_slip16 | 882 | 35,751 | 2,097 | 17.0 | 19,070 | 16,682 | 4,447 | 5 (0.6) | 5.2 | -1,695 | -1,695 |
| stack_slip0 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0 (0.0) | 6.1 | -1,225 | -1,117 |
| stack_slip16 | 888 | 35,487 | 1,487 | 23.9 | 17,738 | 17,749 | 5,367 | 0 (0.0) | 6.1 | -1,265 | -1,157 |

#### IRC_NY06 (run-merged)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 849 | 11,876 | 7,391 | 1.6 | 5,058 | 6,818 | 3,252 | 4 (0.5) | 6.1 | -3,005 | -3,005 |
| bell | 849 | 14,021 | 7,391 | 1.9 | 7,858 | 6,163 | 3,252 | 5 (0.6) | 5.8 | -3,005 | -3,005 |
| part5pt_slip0 | 849 | 34,083 | 3,201 | 10.6 | 19,033 | 15,051 | 5,267 | 5 (0.6) | 5.8 | -1,577 | -1,577 |
| part5pt_slip4 | 849 | 33,593 | 3,251 | 10.3 | 18,713 | 14,881 | 5,237 | 5 (0.6) | 5.8 | -1,587 | -1,587 |
| part5pt_slip8 | 849 | 33,103 | 3,301 | 10.0 | 18,393 | 14,711 | 5,207 | 5 (0.6) | 5.8 | -1,597 | -1,597 |
| part5pt_slip16 | 849 | 32,123 | 3,401 | 9.4 | 17,753 | 14,371 | 5,147 | 5 (0.6) | 5.8 | -1,617 | -1,617 |
| stack_slip0 | 850 | 26,208 | 3,966 | 6.6 | 14,553 | 11,656 | 3,732 | 1 (0.1) | 7.1 | -1,577 | -1,577 |
| stack_slip16 | 850 | 23,808 | 4,206 | 5.7 | 13,033 | 10,776 | 3,572 | 1 (0.1) | 7.1 | -1,617 | -1,617 |

#### IR_AS02 (record level, for comparison)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 333 | 7,793 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 0 (0.0) | 12.0 | -1,160 | -1,160 |
| bell | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 0 (0.0) | 5.7 | -2,020 | -2,020 |
| part5pt_slip0 | 333 | 17,853 | 1,363 | 13.1 | 4,789 | 13,064 | 5,203 | 0 (0.0) | 5.7 | -1,070 | -1,070 |
| part5pt_slip4 | 333 | 17,673 | 1,393 | 12.7 | 4,659 | 13,014 | 5,183 | 0 (0.0) | 5.7 | -1,080 | -1,080 |
| part5pt_slip8 | 333 | 17,493 | 1,423 | 12.3 | 4,529 | 12,964 | 5,163 | 0 (0.0) | 5.7 | -1,090 | -1,090 |
| part5pt_slip16 | 333 | 17,133 | 1,483 | 11.6 | 4,269 | 12,864 | 5,123 | 0 (0.0) | 5.7 | -1,110 | -1,110 |
| stack_slip0 | 333 | 15,413 | 1,104 | 14.0 | 4,309 | 11,104 | 4,160 | 0 (0.0) | 10.2 | -1,070 | -1,070 |
| stack_slip16 | 333 | 14,253 | 1,184 | 12.0 | 3,629 | 10,624 | 3,960 | 0 (0.0) | 10.2 | -1,110 | -1,110 |

#### IRC_AS02 (run-merged)
| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bare60 | 269 | 2,838 | 3,518 | 0.8 | 3,335 | -497 | -584 | 1 (0.4) | 9.7 | -3,005 | -2,930 |
| bell | 268 | 10,753 | 3,464 | 3.1 | 4,975 | 5,778 | 4,631 | 2 (0.7) | 4.1 | -3,015 | -2,940 |
| part5pt_slip0 | 268 | 14,373 | 1,717 | 8.4 | 5,522 | 8,851 | 4,673 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| part5pt_slip4 | 268 | 14,263 | 1,737 | 8.2 | 5,472 | 8,791 | 4,653 | 2 (0.7) | 4.1 | -1,617 | -1,542 |
| part5pt_slip8 | 268 | 14,153 | 1,757 | 8.1 | 5,422 | 8,731 | 4,633 | 2 (0.7) | 4.1 | -1,627 | -1,552 |
| part5pt_slip16 | 268 | 13,933 | 1,797 | 7.8 | 5,322 | 8,611 | 4,593 | 2 (0.7) | 4.1 | -1,647 | -1,572 |
| stack_slip0 | 269 | 12,986 | 1,717 | 7.6 | 4,145 | 8,841 | 4,128 | 1 (0.4) | 8.2 | -1,607 | -1,532 |
| stack_slip16 | 269 | 12,186 | 1,797 | 6.8 | 3,745 | 8,441 | 4,008 | 1 (0.4) | 8.2 | -1,647 | -1,572 |


## B7. Delay of the managed market exits (engine LAT_FILL is 1.0 s; base rows 150 ms)

### IR_NY09

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 605 | 39,044 | 1,557 | 25.1 | 21,863 | 17,182 | 4,735 | 1 (0.2) | 2.1 | -1,557 | -1,482 |
| stack_mxd150 | 578 | 38,722 | 845 | 45.8 | 20,885 | 17,837 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |
| part_mxd500 | 605 | 39,042 | 1,565 | 24.9 | 21,870 | 17,172 | 4,735 | 1 (0.2) | 2.1 | -1,565 | -1,490 |
| stack_mxd500 | 578 | 38,727 | 845 | 45.8 | 20,893 | 17,835 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |
| part_mxd1000 | 605 | 39,049 | 1,567 | 24.9 | 21,875 | 17,174 | 4,735 | 1 (0.2) | 2.1 | -1,567 | -1,492 |
| stack_mxd1000 | 578 | 38,737 | 845 | 45.9 | 20,898 | 17,840 | 4,735 | 0 (0.0) | 2.1 | -845 | -845 |
| part_mxd2000 | 605 | 39,069 | 1,562 | 25.0 | 21,895 | 17,174 | 4,735 | 1 (0.2) | 2.1 | -1,562 | -1,487 |
| stack_mxd2000 | 578 | 38,750 | 847 | 45.7 | 20,915 | 17,835 | 4,735 | 0 (0.0) | 2.1 | -847 | -847 |

### IRR_NY09

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 611 | 39,490 | 1,575 | 25.1 | 20,389 | 19,101 | 4,961 | 1 (0.2) | 2.1 | -1,575 | -1,575 |
| stack_mxd150 | 587 | 37,686 | 1,575 | 23.9 | 19,487 | 18,199 | 4,961 | 1 (0.2) | 2.2 | -1,575 | -1,575 |
| part_mxd500 | 611 | 39,448 | 1,595 | 24.7 | 20,369 | 19,078 | 4,961 | 1 (0.2) | 2.1 | -1,595 | -1,595 |
| stack_mxd500 | 587 | 37,644 | 1,595 | 23.6 | 19,467 | 18,176 | 4,961 | 1 (0.2) | 2.2 | -1,595 | -1,595 |
| part_mxd1000 | 611 | 39,445 | 1,592 | 24.8 | 20,374 | 19,071 | 4,961 | 1 (0.2) | 2.1 | -1,592 | -1,592 |
| stack_mxd1000 | 587 | 37,641 | 1,592 | 23.6 | 19,472 | 18,169 | 4,961 | 1 (0.2) | 2.2 | -1,592 | -1,592 |
| part_mxd2000 | 611 | 39,450 | 1,627 | 24.2 | 20,364 | 19,086 | 4,961 | 1 (0.2) | 2.1 | -1,627 | -1,627 |
| stack_mxd2000 | 587 | 37,646 | 1,627 | 23.1 | 19,462 | 18,184 | 4,961 | 1 (0.2) | 2.2 | -1,627 | -1,627 |

### IR_NY05

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 975 | 54,791 | 2,562 | 21.4 | 26,574 | 28,217 | 12,653 | 5 (0.5) | 11.1 | -1,872 | -1,757 |
| stack_mxd150 | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0 (0.0) | 11.9 | -1,497 | -1,382 |
| part_mxd500 | 975 | 54,854 | 2,544 | 21.6 | 26,584 | 28,270 | 12,638 | 5 (0.5) | 11.1 | -1,855 | -1,740 |
| stack_mxd500 | 985 | 55,630 | 1,930 | 28.8 | 27,002 | 28,628 | 12,308 | 0 (0.0) | 11.9 | -1,480 | -1,365 |
| part_mxd1000 | 975 | 54,731 | 2,509 | 21.8 | 26,639 | 28,092 | 12,490 | 5 (0.5) | 11.1 | -1,835 | -1,720 |
| stack_mxd1000 | 985 | 55,493 | 1,942 | 28.6 | 27,005 | 28,488 | 12,168 | 0 (0.0) | 11.9 | -1,460 | -1,345 |
| part_mxd2000 | 975 | 54,586 | 2,544 | 21.5 | 26,529 | 28,057 | 12,560 | 5 (0.5) | 11.1 | -1,825 | -1,710 |
| stack_mxd2000 | 985 | 55,360 | 1,940 | 28.5 | 26,877 | 28,483 | 12,260 | 0 (0.0) | 11.9 | -1,450 | -1,335 |

### IRC_NY05

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 978 | 51,644 | 3,251 | 15.9 | 24,196 | 27,448 | 12,396 | 5 (0.5) | 11.1 | -1,857 | -1,742 |
| stack_mxd150 | 988 | 53,191 | 1,852 | 28.7 | 25,969 | 27,221 | 12,063 | 0 (0.0) | 12.0 | -1,480 | -1,365 |
| part_mxd500 | 978 | 51,611 | 3,223 | 16.0 | 24,156 | 27,456 | 12,358 | 5 (0.5) | 11.1 | -1,840 | -1,725 |
| stack_mxd500 | 988 | 53,131 | 1,827 | 29.1 | 25,877 | 27,254 | 12,013 | 0 (0.0) | 12.0 | -1,462 | -1,347 |
| part_mxd1000 | 978 | 51,534 | 3,198 | 16.1 | 24,211 | 27,323 | 12,253 | 5 (0.5) | 11.1 | -1,820 | -1,705 |
| stack_mxd1000 | 988 | 53,071 | 1,850 | 28.7 | 25,904 | 27,166 | 11,916 | 0 (0.0) | 12.0 | -1,442 | -1,327 |
| part_mxd2000 | 978 | 51,451 | 3,231 | 15.9 | 24,138 | 27,313 | 12,301 | 5 (0.5) | 11.1 | -1,810 | -1,695 |
| stack_mxd2000 | 988 | 52,998 | 1,852 | 28.6 | 25,827 | 27,171 | 11,986 | 0 (0.0) | 12.0 | -1,432 | -1,317 |

### IR_NY06

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 882 | 37,591 | 2,017 | 18.6 | 20,150 | 17,442 | 4,647 | 5 (0.6) | 5.2 | -1,655 | -1,655 |
| stack_mxd150 | 888 | 37,647 | 1,407 | 26.8 | 19,058 | 18,589 | 5,567 | 0 (0.0) | 6.1 | -1,225 | -1,117 |
| part_mxd500 | 882 | 37,461 | 2,030 | 18.5 | 20,082 | 17,379 | 4,624 | 5 (0.6) | 5.2 | -1,645 | -1,645 |
| stack_mxd500 | 888 | 37,512 | 1,415 | 26.5 | 18,985 | 18,527 | 5,544 | 0 (0.0) | 6.1 | -1,237 | -1,142 |
| part_mxd1000 | 882 | 37,329 | 2,017 | 18.5 | 20,082 | 17,247 | 4,504 | 5 (0.6) | 5.2 | -1,730 | -1,730 |
| stack_mxd1000 | 888 | 37,370 | 1,402 | 26.7 | 18,965 | 18,404 | 5,434 | 0 (0.0) | 6.1 | -1,252 | -1,147 |
| part_mxd2000 | 882 | 37,296 | 2,022 | 18.4 | 20,030 | 17,267 | 4,514 | 5 (0.6) | 5.2 | -1,765 | -1,765 |
| stack_mxd2000 | 888 | 37,450 | 1,405 | 26.7 | 19,028 | 18,422 | 5,444 | 0 (0.0) | 6.1 | -1,245 | -1,140 |

### IRC_NY06

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 849 | 34,083 | 3,201 | 10.6 | 19,033 | 15,051 | 5,267 | 5 (0.6) | 5.8 | -1,577 | -1,577 |
| stack_mxd150 | 850 | 26,208 | 3,966 | 6.6 | 14,553 | 11,656 | 3,732 | 1 (0.1) | 7.1 | -1,577 | -1,577 |
| part_mxd500 | 849 | 33,986 | 3,231 | 10.5 | 18,958 | 15,028 | 5,272 | 5 (0.6) | 5.8 | -1,587 | -1,587 |
| stack_mxd500 | 850 | 26,101 | 3,988 | 6.5 | 14,473 | 11,628 | 3,737 | 1 (0.1) | 7.1 | -1,587 | -1,587 |
| part_mxd1000 | 849 | 33,973 | 3,268 | 10.4 | 18,958 | 15,016 | 5,249 | 5 (0.6) | 5.8 | -1,592 | -1,592 |
| stack_mxd1000 | 850 | 26,033 | 3,998 | 6.5 | 14,410 | 11,623 | 3,737 | 1 (0.1) | 7.1 | -1,590 | -1,590 |
| part_mxd2000 | 849 | 33,921 | 3,301 | 10.3 | 18,975 | 14,946 | 5,257 | 5 (0.6) | 5.8 | -1,615 | -1,615 |
| stack_mxd2000 | 850 | 26,063 | 4,053 | 6.4 | 14,493 | 11,571 | 3,719 | 1 (0.1) | 7.1 | -1,597 | -1,597 |

### IR_AS02

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 333 | 17,853 | 1,363 | 13.1 | 4,789 | 13,064 | 5,203 | 0 (0.0) | 5.7 | -1,070 | -1,070 |
| stack_mxd150 | 333 | 15,413 | 1,104 | 14.0 | 4,309 | 11,104 | 4,160 | 0 (0.0) | 10.2 | -1,070 | -1,070 |
| part_mxd500 | 333 | 17,906 | 1,365 | 13.1 | 4,789 | 13,117 | 5,218 | 0 (0.0) | 5.7 | -1,070 | -1,070 |
| stack_mxd500 | 333 | 15,461 | 1,104 | 14.0 | 4,316 | 11,144 | 4,168 | 0 (0.0) | 10.2 | -1,070 | -1,070 |
| part_mxd1000 | 333 | 17,918 | 1,355 | 13.2 | 4,796 | 13,122 | 5,218 | 0 (0.0) | 5.7 | -1,062 | -1,062 |
| stack_mxd1000 | 333 | 15,413 | 1,097 | 14.1 | 4,329 | 11,084 | 4,120 | 0 (0.0) | 10.2 | -1,062 | -1,062 |
| part_mxd2000 | 333 | 17,796 | 1,363 | 13.1 | 4,811 | 12,984 | 5,223 | 0 (0.0) | 5.7 | -1,070 | -1,070 |
| stack_mxd2000 | 333 | 15,263 | 1,127 | 13.5 | 4,324 | 10,939 | 4,113 | 0 (0.0) | 10.2 | -1,070 | -1,070 |

### IRC_AS02

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| part_mxd150 | 268 | 14,373 | 1,717 | 8.4 | 5,522 | 8,851 | 4,673 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| stack_mxd150 | 269 | 12,986 | 1,717 | 7.6 | 4,145 | 8,841 | 4,128 | 1 (0.4) | 8.2 | -1,607 | -1,532 |
| part_mxd500 | 268 | 14,378 | 1,717 | 8.4 | 5,522 | 8,856 | 4,673 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| stack_mxd500 | 269 | 12,993 | 1,717 | 7.6 | 4,140 | 8,853 | 4,126 | 1 (0.4) | 8.2 | -1,607 | -1,532 |
| part_mxd1000 | 268 | 14,355 | 1,717 | 8.4 | 5,520 | 8,836 | 4,673 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| stack_mxd1000 | 269 | 13,018 | 1,717 | 7.6 | 4,177 | 8,841 | 4,133 | 1 (0.4) | 8.2 | -1,607 | -1,532 |
| part_mxd2000 | 268 | 14,380 | 1,712 | 8.4 | 5,527 | 8,853 | 4,671 | 2 (0.7) | 4.1 | -1,607 | -1,532 |
| stack_mxd2000 | 269 | 13,098 | 1,712 | 7.7 | 4,222 | 8,876 | 4,118 | 1 (0.4) | 7.8 | -1,607 | -1,532 |


## B8. Fold-A-only stacks applied unchanged to the run-merged event files
### IR_NY09 / IRR_NY09: keys part5pt+recov10pt_b2

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 (record level) | 607 | 34,830 | 1,557 | 22.4 | 20,048 | 14,782 | 3,935 | 1 (0.2) | 5.3 | -1,557 | -1,482 |
| IRR_NY09 (run-merged) | 612 | 32,665 | 1,575 | 20.7 | 17,657 | 15,008 | 3,543 | 1 (0.2) | 5.9 | -1,575 | -1,575 |

### IR_NY05 / IRC_NY05: keys part5pt+tstep10m_25

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY05 (record level) | 985 | 55,660 | 1,917 | 29.0 | 27,042 | 28,618 | 12,335 | 0 (0.0) | 11.9 | -1,497 | -1,382 |
| IRC_NY05 (run-merged) | 988 | 53,191 | 1,852 | 28.7 | 25,969 | 27,221 | 12,063 | 0 (0.0) | 12.0 | -1,480 | -1,365 |

### IR_NY06 / IRC_NY06: keys part5pt+tx30m

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY06 (record level) | 885 | 37,407 | 1,715 | 21.8 | 20,180 | 17,227 | 5,307 | 1 (0.1) | 6.7 | -1,600 | -1,374 |
| IRC_NY06 (run-merged) | 850 | 27,088 | 3,261 | 8.3 | 14,190 | 12,898 | 5,214 | 3 (0.4) | 7.4 | -1,577 | -1,577 |

### IR_AS02 / IRC_AS02: keys imb5s_0.4+part5pt+xs1.5_uw15

| setting | trades | income $ | max DD $ | income/DD | fold A $ | fold B $ | L6M $ | stop-outs n (per 100) | losing non-target exits per 100 | largest loss $ | worst day $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_AS02 (record level) | 333 | 11,408 | 997 | 11.4 | 5,536 | 5,872 | 2,060 | 0 (0.0) | 14.4 | -360 | -565 |
| IRC_AS02 (run-merged) | 269 | 7,746 | 1,868 | 4.1 | 5,197 | 2,548 | -324 | 0 (0.0) | 11.9 | -1,120 | -1,045 |



---

# ADDENDUM C (02:35Z-03:20Z Sun 29 Nov): CORRECTED RESULTS AFTER THE RETRACTION, xs / clock-bar verification, bar-book survivors, part sensitivity

## C0. ANSWER FIRST
1. **The half-lot cut does not help; no protection key or stack is validated out-of-sample on these books except possibly NP06.** With the simulator bug fixed, every half-lot-cut variant (-3 / -4 / -5 / -6 / -8 pt, half or one-third of the lots, 1 s or 5 s clock) is at or below the bare hold-to-bell row on every ranked book and every run-merged book (tables C3): NY09 bell 11.7 -> 9.4-10.0 (half) / 10.7-11.0 (third); NY05 4.0 -> 1.2-2.0 / 2.7-2.9; NY06 3.9 -> 0.8-1.3 / 2.3-2.5. It is not "sharp": the -5 pt choice is not a peak, the whole family is flat-to-negative; one-third lots hurt least because less is cut. The first report's headline, the summary table and every `part` stack are void (RETRACTION at the top of the file).
2. **Fold-A-only search (candidates, greedy steps, half-year stability check inside 2023-04..2025-03 only) read on fold B / L6M (C4): it fails on 9 of 10 books** (fold B income/DD of the fold-A stack vs the bare bell row: NY09 4.2 vs 5.2, NY01 0.1 vs 2.1, NY06 2.3 vs 2.1, NY10 2.0 vs 1.8, NY05 1.2 vs 2.8, AS04 0.9 vs 1.0, AS02 1.2 vs 15.8, NP03 1.6 vs 5.8, NY07 2.6 vs 5.8). The one exception is IR_NP06: step_f25_g10pt + kmax2 + tinst50 gives fold B 10.1 vs 5.8 and L6M 8.3 vs 6.2 (full period 21,731 / DD 1,453 = 15.0 vs bell 25,382 / 4,998 = 5.1: income -14%, DD -71%, largest loss $715), but it turns the book into a trailing-stop book (1,119 of 1,134 trades leave at a tightened stop, no 4 pt target fills) and IRR_NP06 fails run-merged: LEAD, record-level data only. PART was never chosen on fold A (it lowers income there too), so the with-PART and without-PART searches are identical.
3. **Across books no single key helps consistently** (C4b): the best key beats the hold-to-bell row on BOTH folds on only 3 of 10 books (tinst25 / tinst50 = trail instead of the fixed target; step_f75_g0pt, pull_scratch_fix30m) and median change in fold-B income/DD is about zero or negative for all of them.
4. **Walk-forward re-picking (trailing 12 months -> next quarter) is below the bare row on 8 of 10 books** (C4c): do not select keys by trailing results.
5. **What survives from this whole programme is the first report's hold-time and stop tables, none of which uses the half-lot cut:** hold to the bell beats 60 min on NY09 (11.7 vs 10.9), NY01 (4.7 vs 4.3), NY10 (4.5 vs 4.1), NY05 (4.0 vs 3.8), AS04 (1.7 vs 1.1), AS02 (4.6 vs 4.1), NP06 (5.1 vs 4.8), ties NP03 (4.2), loses on NY06 (3.9 vs 5.0) and NY07 (4.0 vs 5.5); the 150 pt stop stays (stops tighter than 90 pt lose money or lower income/DD, 120 pt ties); pull rules from time-to-target lose income on every book. In-sample single keys that raised income/DD on one book (NY09 trend0.5 17.9, cancel15s 17.7; NY10 xs2_uw5 8.7; NP03 ts5m 8.9; NY07 scr20_b0 7.1) did not hold across folds in the fold-A test; treat as leads only.
6. **Bar-book survivors (own-bar and IR3-library cells, 21 cells, IR2 gates passed):** part5pt LOWERS income and income/DD on all 21 (C2); nothing reaches a Sunday slot on this work (scored ratios 0.5-5.6, best cdr_120 fade3 15/150 at 5.6; hold to bell is worse than the 30-min cap on 18 of 21).
7. Nothing in this file is yet a Sunday-spec protection stack. The honest protection statement is: these books win 88-98% of trades at 4-6 pt with the loss tail in the 60-min / bell exits; no tested management rule shrinks that tail without giving up as much income or failing out-of-sample.

## C1. xs, chand, tstep, tx, ts, recov checked against code/th_ls/ir_mgr.py and code/th_dync/algo_xi.py (fixes in autopilot/IRM_KEY_DEFINITIONS.md)
- xs: sigma now exactly the engine's: population std of P(t) - P(t-60) over t = now-7200 .. now-30 step 30 (240 samples), feed read at lag 1 s, valid > 30 pairs, lazily per epoch 10-minute bucket (cached per trade in IRM, per manager in the engine), gate = open <= -uw and >= 15 s after the last evaluation, move scaled by sqrt(max(elapsed, 60) / 60), >= 2 valid leaders all against. Stale limits: engine ES / RTY 5 s, YM 150 s; IRM used 30 s for all three (small).
- tstop (= tx), ts, tstep, recov, chand: definitions in the key file corrected. Differences that remain: chand / swing / psar in the engine use the book's own bars and act only when price is beyond entry, every 5 s (IRM: 1-minute clock-bar ATR, best > 0, every second); ts also arms after the break-even tighten; tstep applies the 1-tick minimum; recov once per trade with the decision-second worst price. None of these changes a conclusion (no chand / ts / recov key survives the fold test).
- imb / sup2: lag-2 reading confirmed from the code comments; sup2 costs income on AS02 under it.

## C2. part5pt fixed on the bar-book survivors (same entries as scored, exits managed; 30-min time cap as scored; the stop is each cell's own 90 / 150 pt; replay reproduces the scored net exactly, max difference 0)
| bar-book cell (own bars, IR2 gates passed at 150 ms) | trades | scored (30-min cap): income / DD = ratio | hold to bell | part5pt (30-min cap) | part5pt + bell | folds A / B / L6M of the scored row |
|---|---|---|---|---|---|---|
| vol_1000 fade3 10/150 stplim0 | 4652 | 42,089 / 25,981 = 1.6 | 1.1 | -9,241 = -0.3 | -0.4 | 16,203 / 25,887 / 17,894 |
| vol_1000 fade3 10/150 stplim2 | 4718 | 45,165 / 25,558 = 1.8 | 1.4 | -4,103 = -0.1 | -0.2 | 18,159 / 27,005 / 19,478 |
| vol_1000 fade3 10/150 stplim4 | 4727 | 42,741 / 27,868 = 1.5 | 1.2 | -5,219 = -0.2 | -0.3 | 18,190 / 24,552 / 19,799 |
| vol_1000 fade3 10/150 stpmkt | 4733 | 43,622 / 27,717 = 1.6 | 1.3 | -4,950 = -0.2 | -0.2 | 18,190 / 25,433 / 20,104 |
| vol_1000 fade3 15/150 stplim0 | 4362 | 32,733 / 43,175 = 0.8 | 0.3 | -14,487 = -0.5 | -0.7 | 333 / 32,400 / 15,373 |
| cdr_120 fade3 15/90 stplim2 | 6126 | 86,835 / 34,616 = 2.5 | 2.8 | 11,390 = 0.5 | 0.6 | 11,191 / 75,644 / 44,285 |
| cdr_120 fade3 15/90 stpmkt | 6153 | 88,309 / 33,155 = 2.7 | 3.0 | 14,104 = 0.6 | 0.7 | 10,811 / 77,498 / 44,412 |
| cdr_120 fade3 15/150 stplim2 | 5744 | 122,889 / 21,762 = 5.6 | 3.2 | 30,879 = 1.9 | 0.8 | 16,650 / 106,239 / 57,865 |
| cdr_120 fade3 15/150 stpmkt | 5769 | 124,373 / 23,300 = 5.3 | 3.5 | 33,501 = 1.9 | 1.0 | 16,270 / 108,103 / 59,502 |
| dlt_120 fade4 10/90 stplim2 | 2477 | 36,511 / 13,428 = 2.7 | 0.6 | 1,844 = 0.1 | -0.4 | 16,879 / 19,633 / 12,366 |
| dlt_120 fade4 10/90 stpmkt | 2487 | 42,368 / 13,238 = 3.2 | 0.9 | 5,793 = 0.5 | -0.3 | 19,069 / 23,299 / 12,927 |
| dlt_120 fade4 10/150 stpmkt | 2441 | 53,251 / 15,366 = 3.5 | 1.5 | 11,706 = 1.0 | 0.3 | 18,772 / 34,479 / 23,229 |
| tik_2560 fade3 10/90 lim05 | 1380 | 16,331 / 30,833 = 0.5 | 0.7 | 2,186 = 0.1 | 0.2 | 9,578 / 6,753 / 12,753 |
| trb_800 fade3 10/90 stplim2 | 3522 | 54,064 / 38,611 = 1.4 | 1.0 | 17,706 = 0.7 | 0.4 | 17,505 / 36,559 / 32,077 |
| trb_800 fade3 10/90 stpmkt | 3534 | 58,395 / 36,256 = 1.6 | 1.2 | 20,838 = 0.9 | 0.6 | 17,710 / 40,686 / 33,053 |
| trb_800 fade3 10/150 stplim2 | 3398 | 70,424 / 38,647 = 1.8 | 0.5 | 27,364 = 1.1 | 0.1 | 34,435 / 35,989 / 40,217 |
| trb_800 fade3 10/150 stpmkt | 3412 | 73,061 / 34,901 = 2.1 | 0.6 | 29,191 = 1.2 | 0.2 | 34,630 / 38,431 / 40,928 |
| trb_800 fade3 15/90 stplim2 | 3385 | 58,037 / 33,594 = 1.7 | 1.5 | 17,849 = 0.9 | 0.7 | 11,417 / 46,619 / 33,547 |
| trb_800 fade3 15/90 stpmkt | 3395 | 60,948 / 33,624 = 1.8 | 1.6 | 20,131 = 1.0 | 0.8 | 11,722 / 49,226 / 37,128 |
| trb_800 fade3 15/150 stplim2 | 3233 | 70,477 / 36,294 = 1.9 | 0.4 | 24,355 = 1.0 | 0.0 | 29,087 / 41,391 / 44,595 |
| trb_800 fade3 15/150 stpmkt | 3244 | 67,019 / 36,029 = 1.9 | 0.3 | 22,954 = 0.9 | -0.0 | 29,372 / 37,647 / 49,031 |

Rule for a Sunday slot used here: both folds and L6M positive, income/DD >= 10 after management. No cell qualifies (best managed row 1.9; best scored row 5.6). The bar-book cells are fade-on-bar-run books with 10-15 pt targets and 90-150 pt stops; their scored ratios are 0.5-5.6 against 10.9-11.8 for NY09.

## C3. part sensitivity, fixed in advance (no search): threshold -3 / -4 / -5 / -6 / -8 pt x half vs one-third of the lots x 1 s vs 5 s manager clock; ten ranked books + the four run-merged books; hold to bell. A cell that is at or above the bare bell row would be a candidate; none is, except small differences on NP03 (-6 pt third 4.2 vs bell 4.2) and IRR_NY09 5 s clock (-8 pt 11.5 vs 11.8 = flat).

**half of the lots, 1-second manager clock** (income/DD, hold to bell, 1-lot equivalent; income $ in brackets for -5 pt)

| book | bare 60 min | bare bell | -3 pt | -4 pt | -5 pt | -6 pt | -8 pt |
|---|---|---|---|---|---|---|---|
| IR_NY09 | 10.9 | 11.7 (35,102) | 9.4 (15,029) | 10.0 (15,439) | 9.9 (16,254) | 10.0 (16,362) | 9.9 (16,954) |
| IR_NY01 | 4.3 | 4.7 (19,397) | 3.3 (7,195) | 3.4 (7,390) | 3.3 (7,340) | 3.2 (7,455) | 3.0 (6,972) |
| IR_NY06 | 5.0 | 3.9 (18,311) | 0.8 (2,889) | 0.8 (2,914) | 1.1 (3,136) | 1.3 (3,664) | 1.0 (3,046) |
| IR_NY10 | 4.1 | 4.5 (31,608) | 2.7 (10,670) | 2.7 (11,035) | 2.6 (10,738) | 2.2 (9,555) | 1.9 (8,528) |
| IR_NY05 | 3.8 | 4.0 (24,061) | 2.0 (7,351) | 1.7 (6,638) | 1.7 (6,503) | 1.4 (6,338) | 1.2 (6,011) |
| IR_AS04 | 1.1 | 1.7 (10,889) | 0.8 (2,859) | 1.1 (3,692) | 1.3 (4,259) | 1.2 (4,034) | 1.1 (3,579) |
| IR_AS02 | 4.1 | 4.6 (14,388) | 2.5 (4,536) | 2.0 (3,771) | 2.1 (3,958) | 2.3 (4,383) | 2.1 (4,241) |
| IR_NP03 | 4.2 | 4.2 (15,939) | 3.4 (7,219) | 3.5 (7,942) | 3.8 (8,569) | 4.1 (9,369) | 3.7 (9,439) |
| IR_NP06 | 4.8 | 5.1 (25,382) | 2.9 (7,894) | 3.3 (9,274) | 4.0 (11,289) | 3.9 (11,667) | 3.9 (12,027) |
| IR_NY07 | 5.5 | 4.0 (19,979) | 3.0 (7,914) | 2.8 (7,876) | 2.8 (7,831) | 2.6 (7,629) | 2.4 (7,581) |
| IRR_NY09 | 11.8 | 11.8 (35,563) | 10.2 (15,875) | 10.3 (16,400) | 9.8 (16,250) | 9.6 (16,253) | 9.7 (17,123) |
| IRC_NY05 | 1.9 | 2.2 (17,676) | 0.4 (3,006) | 0.4 (2,461) | 0.4 (2,356) | 0.4 (2,459) | 0.3 (2,096) |
| IRC_NY06 | 1.6 | 1.9 (14,021) | 0.0 (181) | -0.1 (-482) | 0.1 (338) | -0.0 (-209) | 0.1 (476) |
| IRC_AS02 | 0.8 | 3.1 (10,753) | 1.6 (3,425) | 1.6 (3,365) | 1.2 (2,543) | 1.2 (2,665) | 1.5 (3,290) |

**one third of the lots (needs 3 lots), 1 s** (income/DD, hold to bell, 1-lot equivalent; income $ in brackets for -5 pt)

| book | bare 60 min | bare bell | -3 pt | -4 pt | -5 pt | -6 pt | -8 pt |
|---|---|---|---|---|---|---|---|
| IR_NY09 | 10.9 | 11.7 (35,102) | 10.7 (21,720) | 11.0 (21,993) | 11.0 (22,537) | 11.0 (22,608) | 11.0 (23,003) |
| IR_NY01 | 4.3 | 4.7 (19,397) | 4.0 (11,262) | 4.0 (11,392) | 4.0 (11,359) | 3.9 (11,435) | 3.8 (11,114) |
| IR_NY06 | 5.0 | 3.9 (18,311) | 2.3 (8,029) | 2.3 (8,046) | 2.4 (8,194) | 2.5 (8,546) | 2.3 (8,134) |
| IR_NY10 | 4.1 | 4.5 (31,608) | 3.6 (17,650) | 3.6 (17,893) | 3.5 (17,695) | 3.3 (16,906) | 3.0 (16,221) |
| IR_NY05 | 3.8 | 4.0 (24,061) | 2.9 (12,921) | 2.9 (12,446) | 2.8 (12,356) | 2.8 (12,246) | 2.7 (12,028) |
| IR_AS04 | 1.1 | 1.7 (10,889) | 1.3 (5,536) | 1.4 (6,091) | 1.5 (6,469) | 1.5 (6,319) | 1.4 (6,016) |
| IR_AS02 | 4.1 | 4.6 (14,388) | 3.4 (7,820) | 3.2 (7,310) | 3.3 (7,435) | 3.4 (7,718) | 3.3 (7,623) |
| IR_NP03 | 4.2 | 4.2 (15,939) | 3.8 (10,126) | 3.8 (10,608) | 4.0 (11,026) | 4.2 (11,559) | 3.9 (11,606) |
| IR_NP06 | 4.8 | 5.1 (25,382) | 3.9 (13,723) | 4.2 (14,643) | 4.5 (15,987) | 4.5 (16,238) | 4.5 (16,478) |
| IR_NY07 | 5.5 | 4.0 (19,979) | 3.5 (11,935) | 3.4 (11,910) | 3.5 (11,880) | 3.4 (11,745) | 3.2 (11,714) |
| IRR_NY09 | 11.8 | 11.8 (35,563) | 11.1 (22,438) | 11.3 (22,788) | 11.1 (22,688) | 11.0 (22,689) | 11.2 (23,269) |
| IRC_NY05 | 1.9 | 2.2 (17,676) | 1.2 (7,896) | 1.1 (7,533) | 1.1 (7,463) | 1.1 (7,531) | 1.0 (7,290) |
| IRC_NY06 | 1.6 | 1.9 (14,021) | 1.0 (4,794) | 0.9 (4,353) | 1.0 (4,899) | 0.9 (4,534) | 1.0 (4,991) |
| IRC_AS02 | 0.8 | 3.1 (10,753) | 2.3 (5,868) | 2.3 (5,828) | 2.1 (5,280) | 2.1 (5,361) | 2.2 (5,778) |

**half of the lots, 5-second manager clock (decision no more often than every 5 s)** (income/DD, hold to bell, 1-lot equivalent; income $ in brackets for -5 pt)

| book | bare 60 min | bare bell | -3 pt | -4 pt | -5 pt | -6 pt | -8 pt |
|---|---|---|---|---|---|---|---|
| IR_NY09 | 10.9 | 11.7 (35,102) | 10.4 (16,637) | 10.5 (16,839) | 10.8 (17,484) | 10.5 (17,639) | 10.1 (17,437) |
| IR_NY01 | 4.3 | 4.7 (19,397) | 3.4 (7,450) | 3.4 (7,615) | 3.7 (8,400) | 3.4 (7,730) | 3.6 (8,127) |
| IR_NY06 | 5.0 | 3.9 (18,311) | 1.2 (3,571) | 1.3 (3,889) | 1.2 (3,764) | 1.2 (3,784) | 0.8 (3,021) |
| IR_NY10 | 4.1 | 4.5 (31,608) | 2.5 (10,715) | 2.3 (9,670) | 2.4 (10,643) | 2.2 (10,008) | 1.8 (8,800) |
| IR_NY05 | 3.8 | 4.0 (24,061) | 1.5 (5,446) | 1.6 (6,503) | 1.2 (5,566) | 1.1 (5,356) | 1.3 (5,698) |
| IR_AS04 | 1.1 | 1.7 (10,889) | 0.5 (2,087) | 0.9 (3,304) | 0.9 (3,492) | 0.9 (3,334) | 1.0 (3,594) |
| IR_AS02 | 4.1 | 4.6 (14,388) | 2.2 (4,286) | 2.2 (3,928) | 1.8 (3,533) | 1.9 (3,688) | 2.0 (4,276) |
| IR_NP03 | 4.2 | 4.2 (15,939) | 3.7 (7,987) | 4.0 (8,407) | 4.2 (9,029) | 3.8 (8,992) | 3.7 (9,502) |
| IR_NP06 | 4.8 | 5.1 (25,382) | 3.2 (8,692) | 3.4 (9,462) | 4.0 (11,644) | 3.9 (11,652) | 4.1 (12,812) |
| IR_NY07 | 5.5 | 4.0 (19,979) | 2.6 (7,264) | 2.2 (6,691) | 2.5 (7,304) | 2.3 (7,266) | 2.5 (8,371) |
| IRR_NY09 | 11.8 | 11.8 (35,563) | 10.1 (17,013) | 10.0 (16,888) | 10.3 (17,405) | 10.7 (18,083) | 11.5 (18,733) |
| IRC_NY05 | 1.9 | 2.2 (17,676) | 0.2 (1,529) | 0.4 (2,761) | 0.1 (791) | 0.2 (1,501) | 0.1 (1,046) |
| IRC_NY06 | 1.6 | 1.9 (14,021) | -0.0 (-62) | 0.1 (533) | 0.1 (386) | 0.2 (976) | 0.2 (923) |
| IRC_AS02 | 0.8 | 3.1 (10,753) | 1.5 (3,308) | 1.4 (3,080) | 1.2 (2,690) | 1.1 (2,580) | 1.5 (3,483) |

## C4. Corrected out-of-sample (fold-A-only pick read on fold B and L6M; the first-pass "with PART" and "without PART" searches are now identical because PART is never selected)
**Fold-A-only pick WITH the half-lot cut allowed (2 lots). Search ran on entries 2023-04..2025-03 only (candidates, greedy steps, 3% rule, and the half-year stability check all inside fold A); fold B 2025-04..2026-10 and L6M were never seen. Income $ / max DD $ = ratio, 1 lot equivalent.**

| book | keys picked on fold A only | window | bare 60 min | bare bell | - | fold-A stack |
|---|---|---|---|---|---|---|
| IR_NY09 | scr10_b0 | A | 17,325 / 1,884 = 9.2 | 19,575 / 1,685 = 11.6 | - | 18,201 / 1,000 = 18.2 |
| IR_NY09 |  | B | 15,427 / 3,005 = 5.1 | 15,527 / 3,005 = 5.2 | - | 12,737 / 3,010 = 4.2 |
| IR_NY09 |  | L6M | 4,735 / 0 = no DD | 4,735 / 0 = no DD | - | 3,895 / 70 = 55.8 |
| IR_NY01 | cancel5s+tinst50+stuck15m_best2+chand3+tstep5m_25 | A | 9,502 / 3,325 = 2.9 | 10,777 / 2,950 = 3.7 | - | 9,675 / 970 = 10.0 |
| IR_NY01 |  | B | 8,190 / 4,145 = 2.0 | 8,620 / 4,145 = 2.1 | - | 724 / 5,294 = 0.1 |
| IR_NY01 |  | L6M | 1,492 / 4,145 = 0.4 | 1,492 / 4,145 = 0.4 | - | 850 / 2,835 = 0.3 |
| IR_NY06 | tx30m+tinst50 | A | 10,265 / 3,167 = 3.2 | 8,370 / 3,605 = 2.3 | - | 10,603 / 2,531 = 4.2 |
| IR_NY06 |  | B | 11,427 / 4,307 = 2.7 | 9,942 / 4,712 = 2.1 | - | 9,630 / 4,224 = 2.3 |
| IR_NY06 |  | L6M | 3,502 / 2,813 = 1.2 | 2,687 / 3,628 = 0.7 | - | 4,031 / 1,487 = 2.7 |
| IR_NY10 | xs1.5_uw5+step_f75_g75pt+tinst50 | A | 15,923 / 4,592 = 3.5 | 19,018 / 5,273 = 3.6 | - | 16,163 / 1,969 = 8.2 |
| IR_NY10 |  | B | 12,920 / 7,072 = 1.8 | 12,590 / 7,072 = 1.8 | - | 7,171 / 3,560 = 2.0 |
| IR_NY10 |  | L6M | 6,308 / 3,005 = 2.1 | 6,308 / 3,005 = 2.1 | - | 6,078 / 3,560 = 1.7 |
| IR_NY05 | vol2+tinst50+tstep10m_25+stop120+recov30pt_b7.5 | A | 3,914 / 5,939 = 0.7 | 7,154 / 5,269 = 1.4 | - | 14,853 / 3,932 = 3.8 |
| IR_NY05 |  | B | 18,662 / 5,960 = 3.1 | 16,907 / 5,965 = 2.8 | - | 5,803 / 4,794 = 1.2 |
| IR_NY05 |  | L6M | 11,230 / 1,295 = 8.7 | 9,520 / 3,005 = 3.2 | - | 2,751 / 1,805 = 1.5 |
| IR_AS04 | step_f50_g0pt+trend0.5+tinst25 | A | 1,308 / 1,816 = 0.7 | 4,518 / 2,329 = 1.9 | - | 4,867 / 249 = 19.5 |
| IR_AS04 |  | B | 4,577 / 5,523 = 0.8 | 6,372 / 6,431 = 1.0 | - | 4,754 / 5,415 = 0.9 |
| IR_AS04 |  | L6M | -524 / 3,417 = -0.2 | 3,045 / 4,325 = 0.7 | - | 615 / 3,034 = 0.2 |
| IR_AS02 | imb5s_0.4+xs1.5_uw15 | A | 526 / 1,921 = 0.3 | 2,096 / 3,138 = 0.7 | - | 4,251 / 884 = 4.8 |
| IR_AS02 |  | B | 7,267 / 1,599 = 4.5 | 12,292 / 779 = 15.8 | - | 2,332 / 2,027 = 1.2 |
| IR_AS02 |  | L6M | 3,313 / 1,599 = 2.1 | 4,843 / 665 = 7.3 | - | 148 / 2,027 = 0.1 |
| IR_NP03 | chand1+kmax1+tinst25+sup0.5_5s | A | 4,992 / 3,299 = 1.5 | 6,537 / 3,801 = 1.7 | - | 4,921 / 628 = 7.8 |
| IR_NP03 |  | B | 8,983 / 1,610 = 5.6 | 9,403 / 1,610 = 5.8 | - | 2,910 / 1,794 = 1.6 |
| IR_NP03 |  | L6M | 4,165 / 570 = 7.3 | 4,165 / 570 = 7.3 | - | 1,970 / 830 = 2.4 |
| IR_NP06 | step_f25_g10pt+kmax2+tinst50 | A | 5,346 / 4,443 = 1.2 | 6,050 / 4,998 = 1.2 | - | 11,323 / 1,453 = 7.8 |
| IR_NP06 |  | B | 15,863 / 3,764 = 4.2 | 19,332 / 3,324 = 5.8 | - | 10,409 / 1,026 = 10.1 |
| IR_NP06 |  | L6M | 5,924 / 1,300 = 4.6 | 6,639 / 1,065 = 6.2 | - | 4,179 / 504 = 8.3 |
| IR_NY07 | stuck30m_best2+vol1.25+xs2_uw15+tinst50 | A | 2,535 / 3,628 = 0.7 | 2,434 / 4,934 = 0.5 | - | 6,589 / 1,305 = 5.1 |
| IR_NY07 |  | B | 17,544 / 3,005 = 5.8 | 17,544 / 3,005 = 5.8 | - | 4,596 / 1,773 = 2.6 |
| IR_NY07 |  | L6M | 8,044 / 3,005 = 2.7 | 8,044 / 3,005 = 2.7 | - | 3,181 / 0 = no DD |



### C4b. Key consistency across the ten books (each single key vs the hold-to-bell row on the same book; count of books where it has the higher income/DD on fold A AND fold B with both folds positive; median change of income/DD)
| cfg                 |   books_better_both_folds |   books_better_all_3_and_keeping_80pct_income |   median dRatio A |   median dRatio B |
|:--------------------|--------------------------:|----------------------------------------------:|------------------:|------------------:|
| tinst25             |                         3 |                                             3 |             -0.2  |              0.2  |
| tinst50             |                         3 |                                             2 |             -0.16 |              0.12 |
| step_f75_g0pt       |                         3 |                                             0 |             -1.02 |             -0.25 |
| pull_scratch_fix30m |                         3 |                                             2 |             -0.47 |             -0.31 |
| runner25            |                         2 |                                             2 |             -0.24 |              0.01 |
| cancel15s           |                         2 |                                             2 |             -0.8  |             -0.03 |
| sup0.3_3s           |                         2 |                                             2 |             -0.35 |             -0.19 |
| scr60_b2            |                         2 |                                             2 |             -0.33 |             -0.23 |
| step_f75_g5pt       |                         2 |                                             0 |             -0.89 |             -0.37 |
| scr60_b15           |                         2 |                                             2 |             -0.43 |             -0.39 |
| step_f75_g20pt      |                         2 |                                             0 |             -1.15 |             -0.41 |
| step_f25_g10pt      |                         2 |                                             0 |             -1.91 |             -0.99 |

### C4c. Walk-forward, trailing 12 months -> next quarter (single keys + bare + bell; the "fixed part5pt" column is the corrected part5pt row)

**Walk-forward, trailing 12 months -> next quarter, singles + bare + bell, with the half-lot cut allowed (2 lots).** Test span 2024-04..2026-10 (11 quarters). Income / max DD (ratio):

| book | walk-forward pick | fixed part5pt | bare 60 min | bare bell | picks by quarter |
|---|---|---|---|---|---|
| IR_AS02 | 6,531 / 2,851 = 2.3 | 640 / 1,531 = 0.4 | 6,843 / 1,921 = 3.6 | 12,553 / 3,138 = 4.0 | struct2pt struct2pt cut5m_10pt cut5m_10pt cut5m_10pt tx90m tx90m tx_none tx_none tx_none vol1.25 |
| IR_AS04 | 2,791 / 4,766 = 0.6 | 1,696 / 2,898 = 0.6 | 5,351 / 5,523 = 1.0 | 8,955 / 6,431 = 1.4 | pull_scratch_fix2m ts5m tx_none ts5m step_f50_g5pt scr10_b2 recov10pt_b2 scr10_b2 cut15m_30pt spd10pt_30s spd10pt_30s |
| IR_NP03 | 8,357 / 1,562 = 5.4 | 7,203 / 1,604 = 4.5 | 13,588 / 3,005 = 4.5 | 14,203 / 3,005 = 4.7 | xs1_uw5 chand1 step_f50_g0pt step_f50_g0pt step_f50_g0pt step_f50_g0pt bar2 step_f50_g0pt step_f50_g10pt step_f75_g0pt cancel3s |
| IR_NP06 | 11,889 / 2,298 = 5.2 | 8,565 / 2,594 = 3.3 | 18,075 / 3,764 = 4.8 | 23,798 / 4,968 = 4.8 | xs1.5_uw15 xs1.5_uw15 xs1.5_uw15 step_f25_g10pt step_f25_g10pt step_f25_g10pt step_f25_g10pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f50_g0pt |
| IR_NY01 | 10,808 / 4,145 = 2.6 | 4,889 / 2,207 = 2.2 | 12,597 / 4,145 = 3.0 | 13,402 / 4,145 = 3.2 | imb10s_0.3 tx90m cancel3s cancel5s cancel5s step_f25_g0pt tx_none tx_none tx_none ts15m step_f75_g0pt |
| IR_NY05 | 5,452 / 8,233 = 0.7 | 4,528 / 4,564 = 1.0 | 18,688 / 5,960 = 3.1 | 19,048 / 5,965 = 3.2 | ts10m ts5m step_f25_g0pt tstep10m_25 tstep10m_25 tstep10m_25 vol1.5 scr30_b15 step_f50_g0pt step_f50_g0pt tstep15m_50 |
| IR_NY06 | 8,923 / 5,728 = 1.6 | 5,011 / 2,650 = 1.9 | 18,908 / 4,307 = 4.4 | 15,683 / 4,712 = 3.3 | trend0.25 chand4 chand4 stop90 pull_scratch_fix30m step_f75_g20pt step_f75_g0pt step_f75_g0pt tstep10m_50 pull_mkt_p90 xs1.5_uw15 |
| IR_NY07 | 8,314 / 3,005 = 2.8 | 7,693 / 1,670 = 4.6 | 17,103 / 3,005 = 5.7 | 17,568 / 3,259 = 5.4 | scr10_b0 scr10_b0 scr20_b0 step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt step_f25_g0pt scr60_b15 scr60_b15 |
| IR_NY09 | 18,815 / 3,005 = 6.3 | 12,315 / 1,637 = 7.5 | 26,365 / 3,005 = 8.8 | 28,175 / 3,005 = 9.4 | step_f25_g0pt step_f25_g0pt scr10_b0 scr10_b0 tx90m tx90m tx90m tx90m step_f50_g0pt step_f50_g0pt cancel3s |
| IR_NY10 | 11,787 / 7,072 = 1.7 | 10,188 / 4,169 = 2.4 | 26,250 / 7,072 = 3.7 | 25,790 / 7,072 = 3.6 | xs1.5_uw15 xs1.5_uw15 recov20pt_b2 step_f50_g0pt step_f50_g0pt step_f25_g0pt tinst50 tx45m xs2_uw5 vol1.25 vol1.25 |




---

# ADDENDUM D (04:50Z-05:40Z Sun 29 Nov): orders 0310Z item 4 and 0324Z (late entries and carry through the bell)

Basis as everywhere: tick tape 2023-04..2026-10, 150 ms, 1 lot, hold to the bell as the baseline (the books were scored with a bell exit in the engine; NY06 / NY07 keep their 60-minute row beside it), income after slippage and commission / max DD, fold A 2023-04..2025-03, fold B 2025-04..2026-10, last six months. Rows with a max DD under $1,000 are ranked on income / $1,000 so that a book with almost no drawdown does not rank at infinity. Code: code/irm/IRM_late_carry.py, IRM_addD.py, IRM_xcheck2.py, IRM_base_singles.py, IRM_task1.py. Data: irm/IRM_late_carry.csv (1,400 rows), irm/IRM_xcheck2.csv.

## D0. ANSWERS FIRST
**Item 4 (0310Z): what protection helps out of sample beyond the bell exit and the 150 pt stop? Nothing that passes, for any book, except the NP06 trailing-stop lead of ADDENDUM C and, for four books, a few cheap rules that do not hurt.** The mildest loss-side rule that does not hurt is the relay's own key cutat (15 min, 0.5 R = -75 pt: one check, leave at market if still 75 pt under water 15 minutes in). It costs nothing on IR_NY09 (fires on very few trades, +$150), IR_NY10 (fires rarely, -$125), IR_AS02 (never fires), IR_NP03 (+$1,355, largest loss -3,005 -> -2,425), IR_NY01 (-$250, largest loss -3,005 -> -2,100, worst day -4,145 -> -3,240), IR_NY05 (+$2,245) and, on the run-merged files, IRR_NY09 (never fires) and IRC_NY05 (+$2,945): table D6. It HURTS on IR_NY06 (-8%), IR_AS04, IR_NP06 (-12%), IR_NY07 (-34%) and IRC_NY06 / IRC_AS02: for those the loss side stays the 150 pt stop plus the exit rule (no further rule is validated). Fold-A-only picks of other mild rules (table D7) hold on fold B and L6M for 5 of 15 rows (IR_NY09 / IR_NY10 cutat, IR_NY01 tinst50, IR_NY06 stuck30m_best2, IR_AS04 imb10s_0.3) and fail on the other ten. The half-lot cut is an ordinary candidate row with the fixed bookkeeping: its best variant per book lowers income 18-73% and does not pass (D7 notes).
**Item 0324Z, bell losses: the money lost at the bell is NOT concentrated in the last minutes.** Table D1: for IRR_NY09 the bell exits at a loss are spread over 15-30 min before the bell (4 trades, -$2,509), 45-60 (1, -$805) and 60-90 (3, -$2,395); for IRC_NY05 over every bucket from the last 5 minutes to 90 minutes (the 45-60 minute bucket alone loses $21,662 at the bell); for IRC_NY06 the worst bucket is 30-45 minutes (9 trades, -$9,614). Entries in the last 15 minutes do win about as often as the rest on the NY09 books (82-100%) but are few; on the NY05 / NY06 books the last 10 minutes win only 69-74%.
**NO LATE ENTRIES (D2): no rule is validated.** Out of 17 variants per book (N = 10 / 15 / 30 / 45 / 60 / 90 min, the book's own winners' expanding p75 / p90 / p95, and half lots instead of no entry) only IRC_NY06 (no entry in the last 60 min: 21,552 / 5,935 = 3.6 vs 1.9; both folds up) and IR_NY06 (no entry in the last 10 min: 4.5 vs 3.9, small) pass the fold rule alone; the NY09 record-level book shows a DD halving (no entry in the last 45 min: 34,601 / 1,729 = 20.0 vs 11.7, fold A -$243, fold B -$258) that does not exist on its run-merged twin (IRR_NY09 8.0-11.7 vs 11.8) and fails the fold rule by a hair: a lead, not a rule. Large N cuts income on every book (no entry in the last 90 min removes 22-33% of NY09 income and 80-86% of NY05 income).
**CARRY THROUGH THE BELL (D3): yes, it helps, on the NY AM and Asia books.** Trades still open at the bell keep target and stop into the next session (NY AM -> NY PM until 16:00 ET, Asia -> London until 08:30 ET; NY PM never carries; the London -> NY AM carry is not testable on this tape, which drops 08:30-09:30 ET). Unlimited carry (a) lifts IR_NY01 from 19,397 / 4,145 = 4.7 to 31,092 / 3,005 = 10.3 (both folds, L6M $1,492 -> $2,707; 20 trades carried: 18 reached target, 2 were still open at the next bell, none stopped; worst carried trade -$1,185), IRC_NY06 1.9 -> 5.6 (44 carried: 35 target, 2 stopped, 7 at the next bell), IRC_AS02 3.1 -> 4.1 (10 carried: 8 target, 2 at the next bell), IR_NY06 3.9 -> 5.5 (variant c50), IRC_NY05 2.2 -> 4.1 (variant d75: stop tightened to 75 pt at the bell; 99 carried: 73 target, 25 stopped, 1 at the next bell), IR_AS02 4.6 -> 6.2 (30-min carry), IR_NY05 4.0 -> 4.8 (60-min carry with a late rule), IR_AS04 1.7 -> 2.6 (late 60 + 120-min carry). AUD caveat (AUD_ADDENDUM_D.md): IR_NY01's carry gain comes from only 20 carried trades (their bell exits lost $12,247; once carried they lost $552), its DD of $3,005 is a single trade, and no cross-book overlap or margin is modelled; the exact-engine rows by W-PLAN-AS are the real test. It does NOT clear the bar on IR_NY09 / IRR_NY09 (carry b60 gives IR_NY09 +$1,965 = +5.6%, both folds up, same DD, income/DD 12.3 vs 11.7: consistent but below the +15% bar, a lead), IR_NY10, IR_NY07; NY PM books (NP03, NP06) cannot carry. The price: carried losers become 150 pt stops, so the number of full stops rises (IRC_NY05 d75 carries 25 stopped trades; IR_NY10 carry_a stops 11 of 41; IR_NY07 8 of 22) and income / DD falls on the books where they dominate. Per-book best rules in D4. Carry is a different instrument for exposure: the book is open into the PM session, with the 150 pt stop. Josh's intraday-only rule is respected (nothing past 16:00 ET); it does hold NY AM trades into the NY PM session.
**BOTH (D4): adding a late-entry rule on top of carry adds little** where a carry rule already passes (income/DD +0-7%: IRC_NY06 5.6 -> 5.8, IRC_AS02 4.1 -> 4.4, IR_AS02 6.2 -> 6.3, IR_NY06 5.5 -> 5.5, IRC_NY05 4.1 -> 3.8); for IR_NY05 (4.0 -> 4.8) and IR_AS04 (1.7 -> 2.6) only the combination passes.
**Checks (D5):** 279 of the 280 comparable rows (late-entry rules at all N / q, and carry-unlimited with and without late rules, on all 14 books) agree with the IR2 scorer to the cent on trade count, net and max DD. The one exception, IR_AS04 carry-unlimited (464 vs 466 trades, net 8,899 vs 8,015), is by design: the IR2 scorer lets an unfilled entry order live past the bell; the IRM replay cancels it at the bell (an order does not carry). Not checkable against the IR2 scorer (it has no half lots, no carry limit, no under-water test, no stop tightening): the half-lot rows, carry b / c / d rows and the combinations with them: replay only. THE EXACT ENGINE WAS NOT RUN BY IRM: the exact-engine rows machinery is W-PLAN-AS's; the rows to run there, in this order, are IR_NY01 carry_a, IRC_NY06 carry_a, IRC_AS02 carry_a, IRC_NY05 carry_d75, IR_NY06 carry_c50, IR_AS02 carry_b30 (then IR_NY09 late45).
**Build books (one line, from autopilot/D8_SESSION_END.md and FLATTEN_EXACT.md, not re-derived):** carry-through was NOT positive for any build session in the exact engine: running past the Asia 02:00 / NY AM 12:00 bell to 17:00 ET (SEA1 and variants) was downgraded to BEST-AVAILABLE-NOT-PROVEN after prior years (blocks 36 win / 57 lose Asia, 35 / 58 NY AM: FLATTEN STAYS), London none (plain run: ulcer x1.28), NY PM none (plain run ulcer x1.46); late50 / late75 are halving rules (expanding p50 / p75 of past winners' holds) that won on one NY set (+11%) and are neutral-to-negative elsewhere (FLATTEN_EXACT.md rows). The inverted-R carry finding is therefore specific to these books (their winners need hours, not minutes, and they have a 4-6 pt target).

## D1. Where the bell losses come from (hold to bell; P&L by minutes from the entry fill to the bell)

#### IRR_NY09 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 11 | 81.8% | 2 | -535 | 82 | 386 | -304 | 75 | 0 |
| 5-10 min | 11 | 90.9% | 1 | -150 | 602 | 226 | 376 | 75 | 0 |
| 10-15 min | 6 | 100.0% | 0 | 0 | 451 | 150 | 301 | 75 | 0 |
| 15-30 min | 35 | 88.6% | 4 | -2,509 | -179 | 53 | -233 | 150 | 0 |
| 30-45 min | 33 | 100.0% | 0 | 0 | 2,480 | 902 | 1,578 | 301 | 0 |
| 45-60 min | 50 | 98.0% | 1 | -805 | 2,878 | 1,375 | 1,503 | 526 | 0 |
| 60-90 min | 106 | 97.2% | 3 | -2,395 | 5,347 | 2,190 | 3,157 | 827 | 0 |
| 90-more min | 359 | 99.7% | 0 | 0 | 23,902 | 11,877 | 12,026 | 2,931 | 1 |

#### IRC_NY05 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 54 | 74.1% | 14 | -2,563 | 1,244 | 990 | 254 | 216 | 0 |
| 5-10 min | 63 | 71.4% | 18 | -7,667 | -2,720 | 1,170 | -3,890 | -899 | 0 |
| 10-15 min | 47 | 93.6% | 3 | -1,605 | 3,463 | 1,989 | 1,473 | 91 | 0 |
| 15-30 min | 175 | 85.7% | 25 | -12,166 | 5,108 | 985 | 4,123 | 1,010 | 0 |
| 30-45 min | 172 | 95.3% | 7 | -4,459 | 11,418 | 4,930 | 6,488 | 2,845 | 1 |
| 45-60 min | 197 | 90.9% | 18 | -21,662 | -1,048 | -2,276 | 1,227 | 2,994 | 0 |
| 60-90 min | 240 | 92.9% | 13 | -16,798 | -3,242 | -7,097 | 3,856 | 1,942 | 4 |
| 90-more min | 30 | 100.0% | 0 | 0 | 3,455 | 1,727 | 1,727 | 691 | 0 |

#### IRC_NY06 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 29 | 69.0% | 9 | -2,704 | -1,200 | -873 | -328 | 225 | 0 |
| 5-10 min | 22 | 72.7% | 6 | -3,054 | -1,851 | -1,628 | -224 | 150 | 0 |
| 10-15 min | 10 | 90.0% | 1 | -70 | 607 | 231 | 376 | 75 | 0 |
| 15-30 min | 46 | 91.3% | 4 | -2,359 | 797 | 1,203 | -406 | -819 | 0 |
| 30-45 min | 70 | 87.1% | 9 | -9,614 | -5,029 | -3,480 | -1,549 | -938 | 0 |
| 45-60 min | 65 | 90.8% | 6 | -5,289 | -855 | -1,429 | 574 | -403 | 0 |
| 60-90 min | 140 | 97.1% | 4 | -2,339 | 7,882 | 3,824 | 4,059 | 1,503 | 0 |
| 90-more min | 467 | 97.9% | 5 | -5,654 | 13,670 | 10,009 | 3,661 | 3,457 | 5 |

#### IRC_AS02 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 3 | 66.7% | 1 | -135 | -30 | -135 | 105 | 75 | 0 |
| 5-10 min | 1 | 100.0% | 0 | 0 | 75 | 0 | 75 | 75 | 0 |
| 10-15 min | 2 | 50.0% | 1 | -60 | 15 | 0 | 15 | 75 | 0 |
| 15-30 min | 8 | 87.5% | 1 | -200 | 326 | 26 | 301 | 75 | 0 |
| 30-45 min | 12 | 83.3% | 2 | -810 | -58 | 301 | -359 | 111 | 0 |
| 45-60 min | 5 | 100.0% | 0 | 0 | 376 | 301 | 75 | 0 | 0 |
| 60-90 min | 4 | 75.0% | 0 | 0 | -2,779 | 0 | -2,779 | 75 | 1 |
| 90-more min | 233 | 97.9% | 4 | -1,294 | 12,827 | 4,483 | 8,345 | 4,144 | 1 |

#### IR_NY09 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 12 | 83.3% | 2 | -55 | 637 | 306 | 331 | 75 | 0 |
| 5-10 min | 11 | 90.9% | 1 | -150 | 602 | 376 | 225 | 0 | 0 |
| 10-15 min | 6 | 100.0% | 0 | 0 | 451 | 225 | 225 | 0 | 0 |
| 15-30 min | 35 | 91.4% | 3 | -3,070 | -664 | -1,717 | 1,052 | 75 | 0 |
| 30-45 min | 34 | 97.1% | 0 | 0 | -525 | 1,052 | -1,577 | 225 | 1 |
| 45-60 min | 43 | 100.0% | 0 | 0 | 3,232 | 2,029 | 1,203 | 451 | 0 |
| 60-90 min | 101 | 95.0% | 5 | -3,129 | 4,086 | 1,895 | 2,192 | 902 | 0 |
| 90-more min | 363 | 100.0% | 0 | 0 | 27,283 | 15,408 | 11,875 | 3,006 | 0 |

#### IR_NY01 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 8 | 37.5% | 5 | -1,839 | -1,614 | -285 | -1,329 | 0 | 0 |
| 5-10 min | 11 | 90.9% | 1 | -115 | 637 | 376 | 261 | 225 | 0 |
| 10-15 min | 5 | 100.0% | 0 | 0 | 376 | 225 | 150 | 75 | 0 |
| 15-30 min | 29 | 93.1% | 2 | -2,240 | -210 | -1,112 | 902 | 150 | 0 |
| 30-45 min | 41 | 90.2% | 4 | -2,039 | 742 | 1,023 | -282 | -764 | 0 |
| 45-60 min | 33 | 93.9% | 2 | -1,540 | 790 | -412 | 1,203 | 451 | 0 |
| 60-90 min | 89 | 98.9% | 1 | -1,625 | 4,989 | 2,359 | 2,631 | 1,127 | 0 |
| 90-more min | 266 | 97.7% | 5 | -2,849 | 13,688 | 8,603 | 5,085 | 227 | 1 |

#### IR_NY06 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 22 | 77.3% | 5 | -1,209 | -91 | 241 | -333 | -99 | 0 |
| 5-10 min | 36 | 75.0% | 9 | -3,659 | -1,629 | -1,292 | -337 | -40 | 0 |
| 10-15 min | 24 | 87.5% | 3 | -1,000 | 579 | 252 | 326 | -200 | 0 |
| 15-30 min | 51 | 84.3% | 8 | -5,254 | -2,022 | -1,316 | -706 | 676 | 0 |
| 30-45 min | 66 | 90.9% | 6 | -4,539 | -29 | -1,029 | 1,000 | 526 | 0 |
| 45-60 min | 66 | 98.5% | 1 | -1,105 | 3,781 | 1,751 | 2,029 | 451 | 0 |
| 60-90 min | 136 | 96.3% | 4 | -6,339 | 502 | 2,373 | -1,872 | -1,953 | 1 |
| 90-more min | 481 | 98.1% | 5 | -6,234 | 17,222 | 7,389 | 9,833 | 3,324 | 4 |

#### IR_NY10 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 8 | 50.0% | 4 | -379 | 81 | -184 | 266 | 0 | 0 |
| 5-10 min | 14 | 78.6% | 3 | -1,095 | 97 | 41 | 56 | 230 | 0 |
| 10-15 min | 4 | 50.0% | 2 | -495 | -264 | -75 | -190 | 0 | 0 |
| 15-30 min | 51 | 88.2% | 5 | -4,044 | -1,927 | -506 | -1,421 | -1,738 | 1 |
| 30-45 min | 36 | 94.4% | 2 | -870 | 2,991 | 1,844 | 1,147 | 341 | 0 |
| 45-60 min | 54 | 87.0% | 7 | -5,869 | -456 | -2,951 | 2,494 | 1,152 | 0 |
| 60-90 min | 120 | 94.2% | 6 | -5,784 | 4,224 | 2,190 | 2,034 | 1,958 | 1 |
| 90-more min | 419 | 96.9% | 9 | -7,859 | 26,862 | 18,659 | 8,203 | 4,365 | 4 |

#### IR_NY05 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 52 | 63.5% | 19 | -3,237 | -247 | 125 | -371 | -24 | 0 |
| 5-10 min | 63 | 76.2% | 15 | -6,473 | -1,075 | 1,890 | -2,965 | -144 | 0 |
| 10-15 min | 48 | 91.7% | 4 | -1,684 | 3,383 | 2,035 | 1,348 | -34 | 0 |
| 15-30 min | 182 | 86.3% | 25 | -12,131 | 5,949 | 960 | 4,989 | 1,475 | 0 |
| 30-45 min | 167 | 94.0% | 9 | -6,534 | 8,542 | 3,640 | 4,902 | 2,500 | 1 |
| 45-60 min | 197 | 92.4% | 15 | -18,188 | 2,772 | -735 | 3,507 | 3,109 | 0 |
| 60-90 min | 236 | 93.6% | 11 | -12,048 | 1,283 | -2,488 | 3,771 | 1,947 | 4 |
| 90-more min | 30 | 100.0% | 0 | 0 | 3,455 | 1,727 | 1,727 | 691 | 0 |

#### IR_AS04 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 2 | 50.0% | 1 | -55 | 20 | 0 | 20 | 75 | 0 |
| 5-10 min | 3 | 66.7% | 1 | -385 | -235 | 0 | -235 | 0 | 0 |
| 10-15 min | 1 | 100.0% | 0 | 0 | 75 | 0 | 75 | 75 | 0 |
| 15-30 min | 12 | 91.7% | 1 | -835 | -8 | -534 | 526 | 301 | 0 |
| 30-45 min | 15 | 93.3% | 1 | -255 | 797 | 121 | 676 | 301 | 0 |
| 45-60 min | 17 | 64.7% | 6 | -3,699 | -2,872 | 30 | -2,903 | -299 | 0 |
| 60-90 min | 25 | 96.0% | 1 | -280 | 1,524 | 321 | 1,203 | 676 | 0 |
| 90-more min | 389 | 96.4% | 11 | -7,583 | 11,587 | 4,579 | 7,008 | 1,917 | 3 |

#### IR_AS02 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 4 | 75.0% | 1 | -90 | 136 | -90 | 225 | 75 | 0 |
| 10-15 min | 4 | 75.0% | 1 | -40 | 186 | 75 | 110 | 150 | 0 |
| 15-30 min | 10 | 70.0% | 3 | -1,330 | -803 | 121 | -924 | -590 | 0 |
| 30-45 min | 10 | 90.0% | 1 | -280 | 397 | 301 | 96 | 21 | 0 |
| 45-60 min | 4 | 75.0% | 1 | -745 | -519 | 150 | -670 | 75 | 0 |
| 60-90 min | 9 | 100.0% | 0 | 0 | 676 | 150 | 526 | 150 | 0 |
| 90-more min | 292 | 95.9% | 12 | -6,728 | 14,317 | 1,389 | 12,928 | 4,961 | 0 |

#### IR_NP03 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| 10-15 min | 35 | 91.4% | 3 | -2,285 | 121 | 728 | -607 | -194 | 0 |
| 15-30 min | 25 | 92.0% | 2 | -635 | 1,094 | 862 | 232 | 225 | 0 |
| 30-45 min | 28 | 96.4% | 1 | -1,045 | 984 | 977 | 7 | 376 | 0 |
| 45-60 min | 22 | 95.5% | 1 | -595 | 984 | 232 | 752 | 301 | 0 |
| 60-90 min | 57 | 93.0% | 4 | -4,199 | -216 | -1,945 | 1,729 | 827 | 0 |
| 90-more min | 267 | 98.9% | 2 | -3,865 | 12,973 | 5,682 | 7,291 | 2,631 | 1 |

#### IR_NP06 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 49 | 65.3% | 17 | -3,927 | -1,707 | -1,355 | -352 | -279 | 0 |
| 5-10 min | 48 | 87.5% | 6 | -1,909 | 1,248 | 15 | 1,233 | 225 | 0 |
| 10-15 min | 41 | 85.4% | 6 | -2,429 | 202 | 259 | -58 | 150 | 0 |
| 15-30 min | 65 | 95.4% | 3 | -3,140 | 1,520 | 1,902 | -381 | 225 | 0 |
| 30-45 min | 63 | 95.2% | 3 | -1,600 | 2,910 | 1,301 | 1,609 | 451 | 0 |
| 45-60 min | 66 | 97.0% | 2 | -1,895 | 2,916 | 1,726 | 1,190 | -764 | 0 |
| 60-90 min | 152 | 96.1% | 6 | -4,659 | 6,314 | 3,529 | 2,785 | 1,578 | 0 |
| 90-more min | 620 | 96.0% | 21 | -20,722 | 11,979 | -1,327 | 13,306 | 5,052 | 4 |

#### IR_NY07 (hold to the bell; minutes from the entry fill to the bell; tick tape, 150 ms, 1 lot)

| minutes to bell at entry | trades | win rate | bell exits at a loss: n | bell exits at a loss: $ | income $ | income fold A $ | fold B $ | L6M $ | full stops n |
|---|---|---|---|---|---|---|---|---|---|
| last 5 min | 21 | 52.4% | 10 | -1,588 | -762 | -283 | -478 | 75 | 0 |
| 5-10 min | 14 | 100.0% | 0 | 0 | 1,052 | 301 | 752 | 225 | 0 |
| 10-15 min | 6 | 83.3% | 1 | -180 | 196 | 75 | 121 | 75 | 0 |
| 15-30 min | 35 | 88.6% | 4 | -2,389 | -59 | -372 | 313 | 451 | 0 |
| 30-45 min | 30 | 96.7% | 1 | -650 | 1,530 | 27 | 1,503 | 376 | 0 |
| 45-60 min | 36 | 94.4% | 2 | -2,705 | -149 | -1,577 | 1,428 | 676 | 0 |
| 60-90 min | 74 | 100.0% | 0 | 0 | 5,562 | 2,631 | 2,931 | 1,203 | 0 |
| 90-more min | 339 | 97.9% | 4 | -3,329 | 12,609 | 1,634 | 10,975 | 4,962 | 3 |

#### Time-to-target of the winners (hold to bell)

| book | trades | win rate | p50 / p75 / p90 / p95 | share of winners |
|---|---|---|---|---|
| IRR_NY09 | 611 | 97.9% | 12 / 57 / 252 / 683 s | 91% of winners within 5 min, 96% within 15 min, 98% within 30 min |
| IRC_NY05 | 978 | 88.0% | 51 / 182 / 639 / 1210 s | 80% of winners within 5 min, 93% within 15 min, 98% within 30 min |
| IRC_NY06 | 849 | 94.2% | 14 / 63 / 234 / 643 s | 91% of winners within 5 min, 96% within 15 min, 98% within 30 min |
| IRC_AS02 | 268 | 95.5% | 127 / 525 / 1711 / 4121 s | 67% of winners within 5 min, 82% within 15 min, 91% within 30 min |
| IR_NY09 | 605 | 97.9% | 13 / 57 / 238 / 687 s | 91% of winners within 5 min, 96% within 15 min, 97% within 30 min |
| IR_NY01 | 482 | 95.6% | 20 / 95 / 365 / 797 s | 89% of winners within 5 min, 96% within 15 min, 98% within 30 min |
| IR_NY06 | 882 | 94.4% | 13 / 61 / 304 / 748 s | 90% of winners within 5 min, 96% within 15 min, 98% within 30 min |
| IR_NY10 | 706 | 93.3% | 40 / 176 / 488 / 791 s | 83% of winners within 5 min, 96% within 15 min, 98% within 30 min |
| IR_NY05 | 975 | 88.2% | 52 / 181 / 621 / 1141 s | 81% of winners within 5 min, 93% within 15 min, 98% within 30 min |
| IR_AS04 | 464 | 94.6% | 51 / 340 / 1511 / 3486 s | 74% of winners within 5 min, 86% within 15 min, 91% within 30 min |
| IR_AS02 | 333 | 94.3% | 144 / 664 / 2506 / 5100 s | 64% of winners within 5 min, 79% within 15 min, 87% within 30 min |
| IR_NP03 | 434 | 96.8% | 29 / 118 / 441 / 1409 s | 87% of winners within 5 min, 93% within 15 min, 96% within 30 min |
| IR_NP06 | 1104 | 93.6% | 33 / 139 / 571 / 1317 s | 84% of winners within 5 min, 94% within 15 min, 97% within 30 min |
| IR_NY07 | 555 | 95.5% | 13 / 53 / 211 / 537 s | 93% of winners within 5 min, 96% within 15 min, 98% within 30 min |

## D2-D4. Rows per book (late-entry rules, carry rules, best four combinations)

### IRR_NY09: bell baseline 35,563 / DD 3,005 (11.8); 60-min exit 35,398 / 3,005 (11.8)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 611 | 35,563 | 3,005 | 11.8 | 17,159 | 18,403 | 4,961 | 11 / -6,393 | YES |
| late10|nocarry | 589 | 34,879 | 3,005 | 11.6 | 16,547 | 18,332 | 4,810 | 8 / -5,709 | YES |
| late15|nocarry | 583 | 34,428 | 3,005 | 11.5 | 16,397 | 18,031 | 4,735 | 8 / -5,709 | YES |
| late30|nocarry | 548 | 34,608 | 3,005 | 11.5 | 16,344 | 18,264 | 4,585 | 4 / -3,199 | YES |
| late45|nocarry | 515 | 32,127 | 3,005 | 10.7 | 15,442 | 16,686 | 4,284 | 4 / -3,199 | YES |
| late60|nocarry | 465 | 29,249 | 3,005 | 9.7 | 14,067 | 15,182 | 3,758 | 3 / -2,395 | YES |
| late90|nocarry | 359 | 23,902 | 3,005 | 8.0 | 11,877 | 12,026 | 2,931 | 0 / 0 | YES |
| lateqp75|nocarry | 608 | 35,397 | 3,005 | 11.8 | 17,144 | 18,253 | 4,885 | 11 / -6,393 | YES |
| lateqp90|nocarry | 595 | 35,105 | 3,005 | 11.7 | 16,623 | 18,482 | 4,885 | 9 / -5,859 | YES |
| lateqp95|nocarry | 571 | 33,901 | 3,005 | 11.3 | 15,870 | 18,031 | 4,810 | 7 / -5,409 | YES |
| late10_half|nocarry | 611 | 35,221 | 3,005 | 11.7 | 16,853 | 18,368 | 4,885 | 11 / -6,051 | replay only |
| late15_half|nocarry | 611 | 34,996 | 3,005 | 11.6 | 16,778 | 18,217 | 4,848 | 11 / -6,051 | replay only |
| late30_half|nocarry | 611 | 35,085 | 3,005 | 11.7 | 16,752 | 18,334 | 4,773 | 11 / -4,796 | replay only |
| late45_half|nocarry | 611 | 33,845 | 3,005 | 11.3 | 16,301 | 17,544 | 4,622 | 11 / -4,796 | replay only |
| late60_half|nocarry | 611 | 32,406 | 3,005 | 10.8 | 15,613 | 16,793 | 4,359 | 11 / -4,394 | replay only |
| late90_half|nocarry | 611 | 29,733 | 3,005 | 9.9 | 14,518 | 15,214 | 3,946 | 11 / -3,197 | replay only |
| lateqp75_half|nocarry | 611 | 35,480 | 3,005 | 11.8 | 17,152 | 18,328 | 4,923 | 11 / -6,393 | replay only |
| lateqp90_half|nocarry | 611 | 35,334 | 3,005 | 11.8 | 16,891 | 18,443 | 4,923 | 11 / -6,126 | replay only |
| lateqp95_half|nocarry | 611 | 34,732 | 3,005 | 11.6 | 16,515 | 18,217 | 4,885 | 11 / -5,901 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 611 | 39,763 | 3,005 | 13.2 | 19,394 | 20,368 | 4,961 | 3 / -2,855 | 12 | 9 | 0 | 0 | 3 | -2,178 | -1,665 | YES |
| none|carry_b30 | 611 | 38,068 | 3,005 | 12.7 | 18,049 | 20,018 | 4,961 | 0 / 0 | 12 | 6 | 0 | 6 | 0 | -3,873 | -1,260 | replay only |
| none|carry_b60 | 611 | 37,648 | 3,005 | 12.5 | 17,404 | 20,243 | 4,961 | 0 / 0 | 12 | 6 | 0 | 6 | 0 | -4,293 | -1,550 | replay only |
| none|carry_b120 | 611 | 36,568 | 3,345 | 10.9 | 16,199 | 20,368 | 4,961 | 0 / 0 | 12 | 8 | 0 | 4 | 0 | -5,373 | -1,950 | replay only |
| none|carry_c25 | 611 | 35,908 | 3,005 | 11.9 | 17,519 | 18,388 | 4,961 | 8 / -6,334 | 6 | 4 | 0 | 0 | 2 | -889 | -750 | replay only |
| none|carry_c50 | 611 | 39,848 | 3,005 | 13.3 | 19,479 | 20,368 | 4,961 | 3 / -2,770 | 11 | 9 | 0 | 0 | 2 | -513 | -750 | replay only |
| none|carry_d75 | 611 | 36,448 | 3,010 | 12.1 | 16,079 | 20,368 | 4,961 | 1 / -1,580 | 11 | 8 | 3 | 0 | 0 | -3,913 | -1,505 | replay only |
| none|carry_d100 | 611 | 34,523 | 3,935 | 8.8 | 14,154 | 20,368 | 4,961 | 0 / 0 | 12 | 8 | 4 | 0 | 0 | -7,418 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| lateqp75|carry_c50 | 608 | 39,622 | 3,005 | 13.2 | 19,404 | 20,218 | 4,885 | 3 / -2,770 | 10 | 8 | 0 | 0 | 2 | -588 | -750 | replay only |
| lateqp75|carry_a | 608 | 39,537 | 3,005 | 13.2 | 19,319 | 20,218 | 4,885 | 3 / -2,855 | 11 | 8 | 0 | 0 | 3 | -2,253 | -1,665 | YES |
| lateqp90|carry_c50 | 595 | 38,645 | 3,005 | 12.9 | 18,803 | 19,842 | 4,885 | 3 / -2,770 | 8 | 6 | 0 | 0 | 2 | -739 | -750 | replay only |
| lateqp90|carry_a | 595 | 38,560 | 3,005 | 12.8 | 18,718 | 19,842 | 4,885 | 3 / -2,855 | 9 | 6 | 0 | 0 | 3 | -2,404 | -1,665 | YES |


### IRC_NY05: bell baseline 17,676 / DD 8,010 (2.2); 60-min exit 17,726 / 9,346 (1.9)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 978 | 17,676 | 8,010 | 2.2 | 2,418 | 15,258 | 8,891 | 98 / -66,919 | YES |
| late10|nocarry | 861 | 19,153 | 8,350 | 2.3 | 258 | 18,895 | 9,573 | 66 / -56,689 | YES |
| late15|nocarry | 814 | 15,690 | 8,836 | 1.8 | -1,731 | 17,421 | 9,482 | 63 / -55,085 | YES |
| late30|nocarry | 639 | 10,582 | 9,399 | 1.1 | -2,716 | 13,299 | 8,473 | 38 / -42,919 | YES |
| late45|nocarry | 467 | -835 | 14,027 | -0.1 | -7,646 | 6,811 | 5,627 | 31 / -38,460 | YES |
| late60|nocarry | 270 | 213 | 9,102 | 0.0 | -5,370 | 5,583 | 2,633 | 13 / -16,798 | YES |
| late90|nocarry | 30 | 3,455 | 0 | 3.5 | 1,727 | 1,727 | 691 | 0 / 0 | YES |
| lateqp75|nocarry | 927 | 15,218 | 8,728 | 1.7 | 822 | 14,396 | 8,545 | 87 / -65,561 | YES |
| lateqp90|nocarry | 838 | 18,054 | 8,285 | 2.2 | 196 | 17,858 | 9,343 | 64 / -55,370 | YES |
| lateqp95|nocarry | 730 | 14,797 | 8,425 | 1.8 | -430 | 15,226 | 9,286 | 51 / -47,687 | YES |
| late10_half|nocarry | 978 | 18,415 | 7,951 | 2.3 | 1,338 | 17,076 | 9,232 | 98 / -61,804 | replay only |
| late15_half|nocarry | 978 | 16,683 | 7,889 | 2.1 | 344 | 16,340 | 9,186 | 98 / -61,002 | replay only |
| late30_half|nocarry | 978 | 14,129 | 8,290 | 1.7 | -149 | 14,278 | 8,682 | 98 / -54,919 | replay only |
| late45_half|nocarry | 978 | 8,421 | 10,142 | 0.8 | -2,614 | 11,034 | 7,259 | 98 / -52,690 | replay only |
| late60_half|nocarry | 978 | 8,945 | 8,556 | 1.0 | -1,476 | 10,421 | 5,762 | 98 / -41,859 | replay only |
| late90_half|nocarry | 978 | 10,566 | 3,512 | 3.0 | 2,073 | 8,493 | 4,791 | 98 / -33,460 | replay only |
| lateqp75_half|nocarry | 978 | 16,447 | 8,357 | 2.0 | 1,620 | 14,827 | 8,718 | 98 / -66,240 | replay only |
| lateqp90_half|nocarry | 978 | 17,865 | 7,806 | 2.3 | 1,307 | 16,558 | 9,117 | 98 / -61,145 | replay only |
| lateqp95_half|nocarry | 978 | 16,237 | 8,109 | 2.0 | 994 | 15,242 | 9,088 | 98 / -57,303 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 978 | 31,661 | 13,111 | 2.4 | 20,868 | 10,793 | 6,746 | 10 / -14,273 | 112 | 86 | 16 | 0 | 10 | -52,457 | -3,015 | YES |
| none|carry_b30 | 978 | 25,261 | 7,214 | 3.5 | 10,543 | 14,718 | 9,311 | 0 / 0 | 112 | 51 | 2 | 59 | 0 | -58,857 | -3,005 | replay only |
| none|carry_b60 | 978 | 30,586 | 10,255 | 3.0 | 16,713 | 13,873 | 8,816 | 0 / 0 | 112 | 66 | 4 | 42 | 0 | -53,532 | -3,005 | replay only |
| none|carry_b120 | 978 | 32,006 | 13,181 | 2.4 | 18,848 | 13,158 | 9,181 | 0 / 0 | 112 | 77 | 8 | 27 | 0 | -52,112 | -3,005 | replay only |
| none|carry_c25 | 978 | 19,446 | 8,106 | 2.4 | 7,768 | 11,678 | 7,421 | 54 / -58,871 | 59 | 54 | 4 | 0 | 1 | -5,931 | -3,005 | replay only |
| none|carry_c50 | 978 | 22,896 | 13,541 | 1.7 | 17,038 | 5,858 | 5,606 | 26 / -39,916 | 89 | 76 | 10 | 0 | 3 | -24,256 | -3,015 | replay only |
| none|carry_d75 | 978 | 29,106 | 7,023 | 4.1 | 13,818 | 15,288 | 8,576 | 14 / -25,798 | 99 | 73 | 25 | 0 | 1 | -29,344 | -1,505 | replay only |
| none|carry_d100 | 978 | 26,056 | 11,106 | 2.3 | 15,553 | 10,503 | 6,571 | 8 / -14,894 | 106 | 78 | 26 | 0 | 2 | -44,263 | -2,010 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late10|carry_b60 | 861 | 29,333 | 5,656 | 5.2 | 12,068 | 17,265 | 8,163 | 0 / 0 | 67 | 29 | 2 | 36 | 0 | -46,494 | -3,005 | replay only |
| lateqp90|carry_b60 | 838 | 29,529 | 6,001 | 4.9 | 13,301 | 16,228 | 7,933 | 0 / 0 | 65 | 29 | 2 | 34 | 0 | -43,880 | -3,005 | replay only |
| late15|carry_b60 | 814 | 26,440 | 6,231 | 4.2 | 11,364 | 15,076 | 7,357 | 0 / 0 | 64 | 28 | 2 | 34 | 0 | -44,320 | -3,005 | replay only |
| late10|carry_d75 | 861 | 27,473 | 7,264 | 3.8 | 8,183 | 19,290 | 8,583 | 13 / -23,793 | 55 | 35 | 19 | 0 | 1 | -24,691 | -1,505 | replay only |


### IRC_NY06: bell baseline 14,021 / DD 7,391 (1.9); 60-min exit 11,876 / 7,391 (1.6)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 849 | 14,021 | 7,391 | 1.9 | 7,858 | 6,163 | 3,252 | 44 / -31,083 | YES |
| late10|nocarry | 798 | 17,073 | 7,006 | 2.4 | 10,358 | 6,715 | 2,876 | 29 / -25,325 | YES |
| late15|nocarry | 788 | 16,466 | 7,006 | 2.4 | 10,127 | 6,339 | 2,801 | 28 / -25,256 | YES |
| late30|nocarry | 742 | 15,669 | 5,935 | 2.6 | 8,924 | 6,745 | 3,620 | 24 / -22,896 | YES |
| late45|nocarry | 672 | 20,698 | 6,037 | 3.4 | 12,404 | 8,294 | 4,558 | 15 / -13,283 | YES |
| late60|nocarry | 607 | 21,552 | 5,935 | 3.6 | 13,833 | 7,720 | 4,961 | 9 / -7,994 | YES |
| late90|nocarry | 467 | 13,670 | 5,935 | 2.3 | 10,009 | 3,661 | 3,457 | 5 / -5,654 | YES |
| lateqp75|nocarry | 841 | 13,885 | 7,391 | 1.9 | 7,712 | 6,173 | 3,177 | 41 / -30,843 | YES |
| lateqp90|nocarry | 818 | 15,846 | 7,006 | 2.3 | 9,280 | 6,566 | 3,026 | 34 / -27,680 | YES |
| lateqp95|nocarry | 785 | 16,471 | 7,006 | 2.4 | 9,756 | 6,715 | 2,876 | 28 / -25,026 | YES |
| late10_half|nocarry | 849 | 15,547 | 7,198 | 2.2 | 9,108 | 6,439 | 3,064 | 44 / -28,204 | replay only |
| late15_half|nocarry | 849 | 15,243 | 7,198 | 2.1 | 8,992 | 6,251 | 3,026 | 44 / -28,169 | replay only |
| late30_half|nocarry | 849 | 14,845 | 6,563 | 2.3 | 8,391 | 6,454 | 3,436 | 44 / -26,990 | replay only |
| late45_half|nocarry | 849 | 17,359 | 6,714 | 2.6 | 10,131 | 7,228 | 3,905 | 44 / -22,183 | replay only |
| late60_half|nocarry | 849 | 17,786 | 6,099 | 2.9 | 10,845 | 6,941 | 4,106 | 44 / -19,538 | replay only |
| late90_half|nocarry | 849 | 13,845 | 6,324 | 2.2 | 8,933 | 4,912 | 3,355 | 44 / -18,369 | replay only |
| lateqp75_half|nocarry | 849 | 13,953 | 7,391 | 1.9 | 7,785 | 6,168 | 3,214 | 44 / -30,963 | replay only |
| lateqp90_half|nocarry | 849 | 14,933 | 7,198 | 2.1 | 8,569 | 6,365 | 3,139 | 44 / -29,381 | replay only |
| lateqp95_half|nocarry | 849 | 15,246 | 7,198 | 2.1 | 8,807 | 6,439 | 3,064 | 44 / -28,054 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 849 | 32,986 | 5,935 | 5.6 | 21,168 | 11,818 | 5,327 | 7 / -8,739 | 44 | 35 | 2 | 0 | 7 | -12,118 | -3,005 | YES |
| none|carry_b30 | 849 | 19,201 | 6,156 | 3.1 | 11,288 | 7,913 | 5,667 | 0 / 0 | 44 | 13 | 1 | 30 | 0 | -25,903 | -3,005 | replay only |
| none|carry_b60 | 849 | 26,046 | 5,935 | 4.4 | 15,293 | 10,753 | 5,302 | 0 / 0 | 44 | 20 | 1 | 23 | 0 | -19,058 | -3,005 | replay only |
| none|carry_b120 | 849 | 24,216 | 5,935 | 4.1 | 12,243 | 11,973 | 5,082 | 1 / -505 | 44 | 26 | 2 | 15 | 1 | -20,888 | -3,005 | replay only |
| none|carry_c25 | 849 | 18,536 | 6,936 | 2.7 | 11,328 | 7,208 | 3,247 | 27 / -27,846 | 17 | 17 | 0 | 0 | 0 | 1,278 | 75 | replay only |
| none|carry_c50 | 849 | 24,736 | 6,936 | 3.6 | 16,283 | 8,453 | 3,247 | 17 / -22,397 | 30 | 27 | 0 | 0 | 3 | -1,475 | -1,635 | replay only |
| none|carry_d75 | 849 | 17,341 | 6,291 | 2.8 | 9,573 | 7,768 | 3,892 | 4 / -5,489 | 41 | 24 | 16 | 0 | 1 | -22,778 | -1,505 | replay only |
| none|carry_d100 | 849 | 23,301 | 6,791 | 3.4 | 14,848 | 8,453 | 3,152 | 4 / -4,009 | 44 | 30 | 10 | 0 | 4 | -21,803 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| lateqp90|carry_a | 818 | 34,501 | 5,935 | 5.8 | 22,895 | 11,606 | 5,101 | 6 / -8,049 | 34 | 27 | 1 | 0 | 6 | -9,025 | -3,005 | YES |
| late10|carry_a | 798 | 32,998 | 5,935 | 5.6 | 22,068 | 10,930 | 4,951 | 6 / -8,049 | 29 | 22 | 1 | 0 | 6 | -9,400 | -3,005 | YES |
| lateqp75|carry_a | 841 | 32,385 | 5,935 | 5.5 | 20,717 | 11,668 | 5,252 | 7 / -8,739 | 41 | 32 | 2 | 0 | 7 | -12,343 | -3,005 | YES |
| late15|carry_a | 788 | 32,246 | 5,935 | 5.4 | 21,692 | 10,554 | 4,876 | 6 / -8,049 | 28 | 21 | 1 | 0 | 6 | -9,476 | -3,005 | YES |


### IRC_AS02: bell baseline 10,753 / DD 3,464 (3.1); 60-min exit 2,838 / 3,518 (0.8)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 268 | 10,753 | 3,464 | 3.1 | 4,975 | 5,778 | 4,631 | 9 / -2,499 | YES |
| late10|nocarry | 264 | 10,707 | 3,464 | 3.1 | 5,110 | 5,598 | 4,481 | 8 / -2,364 | YES |
| late15|nocarry | 262 | 10,692 | 3,464 | 3.1 | 5,110 | 5,582 | 4,405 | 7 / -2,304 | YES |
| late30|nocarry | 254 | 10,366 | 3,464 | 3.0 | 5,084 | 5,282 | 4,330 | 6 / -2,104 | YES |
| late45|nocarry | 242 | 10,424 | 3,464 | 3.0 | 4,783 | 5,640 | 4,219 | 4 / -1,294 | YES |
| late60|nocarry | 237 | 10,048 | 3,464 | 2.9 | 4,483 | 5,565 | 4,219 | 4 / -1,294 | YES |
| late90|nocarry | 233 | 12,827 | 3,015 | 4.3 | 4,483 | 8,345 | 4,144 | 4 / -1,294 | YES |
| lateqp75|nocarry | 264 | 10,632 | 3,464 | 3.1 | 4,975 | 5,658 | 4,481 | 8 / -2,439 | YES |
| lateqp90|nocarry | 260 | 10,607 | 3,464 | 3.1 | 5,024 | 5,582 | 4,405 | 7 / -2,239 | YES |
| lateqp95|nocarry | 255 | 10,231 | 3,464 | 3.0 | 4,949 | 5,282 | 4,330 | 7 / -2,239 | YES |
| late10_half|nocarry | 268 | 10,730 | 3,464 | 3.1 | 5,042 | 5,688 | 4,556 | 9 / -2,431 | replay only |
| late15_half|nocarry | 268 | 10,722 | 3,464 | 3.1 | 5,042 | 5,680 | 4,518 | 9 / -2,401 | replay only |
| late30_half|nocarry | 268 | 10,559 | 3,464 | 3.0 | 5,029 | 5,530 | 4,481 | 9 / -2,301 | replay only |
| late45_half|nocarry | 268 | 10,588 | 3,464 | 3.1 | 4,879 | 5,709 | 4,425 | 9 / -1,896 | replay only |
| late60_half|nocarry | 268 | 10,400 | 3,464 | 3.0 | 4,729 | 5,672 | 4,425 | 9 / -1,896 | replay only |
| late90_half|nocarry | 268 | 11,790 | 3,015 | 3.9 | 4,729 | 7,061 | 4,387 | 9 / -1,896 | replay only |
| lateqp75_half|nocarry | 268 | 10,693 | 3,464 | 3.1 | 4,975 | 5,718 | 4,556 | 9 / -2,469 | replay only |
| lateqp90_half|nocarry | 268 | 10,680 | 3,464 | 3.1 | 4,999 | 5,680 | 4,518 | 9 / -2,369 | replay only |
| lateqp95_half|nocarry | 268 | 10,492 | 3,464 | 3.0 | 4,962 | 5,530 | 4,481 | 9 / -2,369 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 268 | 12,368 | 3,015 | 4.1 | 5,310 | 7,058 | 5,111 | 2 / -1,455 | 10 | 8 | 0 | 0 | 2 | -853 | -1,405 | YES |
| none|carry_b30 | 268 | 11,373 | 3,534 | 3.2 | 4,500 | 6,873 | 4,926 | 0 / 0 | 10 | 4 | 0 | 6 | 0 | -1,848 | -830 | replay only |
| none|carry_b60 | 268 | 10,338 | 3,464 | 3.0 | 4,360 | 5,978 | 4,031 | 0 / 0 | 10 | 4 | 0 | 6 | 0 | -2,883 | -1,005 | replay only |
| none|carry_b120 | 268 | 9,533 | 4,809 | 2.0 | 2,770 | 6,763 | 4,816 | 0 / 0 | 10 | 5 | 0 | 5 | 0 | -3,688 | -2,105 | replay only |
| none|carry_c25 | 268 | 10,908 | 3,469 | 3.1 | 4,470 | 6,438 | 5,111 | 4 / -2,764 | 8 | 6 | 0 | 0 | 2 | -1,004 | -1,405 | replay only |
| none|carry_c50 | 268 | 12,368 | 3,015 | 4.1 | 5,310 | 7,058 | 5,111 | 2 / -1,455 | 10 | 8 | 0 | 0 | 2 | -853 | -1,405 | replay only |
| none|carry_d75 | 268 | 9,108 | 4,209 | 2.2 | 2,050 | 7,058 | 5,111 | 1 / -50 | 10 | 6 | 3 | 0 | 1 | -4,113 | -1,505 | replay only |
| none|carry_d100 | 268 | 10,288 | 4,709 | 2.2 | 3,230 | 7,058 | 5,111 | 2 / -1,455 | 10 | 7 | 1 | 0 | 2 | -2,933 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late90|carry_a | 233 | 14,297 | 3,015 | 4.7 | 5,813 | 8,485 | 4,284 | 1 / -50 | 4 | 3 | 0 | 0 | 1 | 176 | -50 | YES |
| late90|carry_c50 | 233 | 14,297 | 3,015 | 4.7 | 5,813 | 8,485 | 4,284 | 1 / -50 | 4 | 3 | 0 | 0 | 1 | 176 | -50 | replay only |
| late90|carry_c25 | 233 | 13,457 | 3,015 | 4.5 | 4,973 | 8,485 | 4,284 | 2 / -815 | 3 | 2 | 0 | 0 | 1 | 100 | -50 | replay only |
| lateqp90|carry_a | 260 | 13,247 | 3,015 | 4.4 | 6,564 | 6,682 | 4,885 | 1 / -50 | 7 | 6 | 0 | 0 | 1 | 401 | -50 | YES |


### IR_NY09: bell baseline 35,102 / DD 3,005 (11.7); 60-min exit 32,752 / 3,005 (10.9)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 605 | 35,102 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 11 / -6,403 | YES |
| late10|nocarry | 582 | 33,863 | 3,005 | 11.3 | 18,893 | 14,970 | 4,660 | 8 / -6,199 | YES |
| late15|nocarry | 576 | 33,412 | 3,005 | 11.1 | 18,667 | 14,745 | 4,660 | 8 / -6,199 | YES |
| late30|nocarry | 541 | 34,077 | 3,005 | 11.3 | 20,384 | 13,693 | 4,585 | 5 / -3,129 | YES |
| late45|nocarry | 507 | 34,601 | 1,729 | 20.0 | 19,332 | 15,269 | 4,359 | 5 / -3,129 | YES |
| late60|nocarry | 464 | 31,369 | 1,729 | 18.1 | 17,302 | 14,067 | 3,908 | 5 / -3,129 | YES |
| late90|nocarry | 363 | 27,283 | 0 | 27.3 | 15,408 | 11,875 | 3,006 | 0 / 0 | YES |
| lateqp75|nocarry | 602 | 34,936 | 3,005 | 11.6 | 19,560 | 15,376 | 4,660 | 11 / -6,403 | YES |
| lateqp90|nocarry | 589 | 34,389 | 3,005 | 11.4 | 19,193 | 15,196 | 4,660 | 8 / -6,199 | YES |
| lateqp95|nocarry | 562 | 34,580 | 3,005 | 11.5 | 19,685 | 14,895 | 4,660 | 6 / -4,129 | YES |
| late10_half|nocarry | 605 | 34,482 | 3,005 | 11.5 | 19,234 | 15,249 | 4,697 | 11 / -6,301 | replay only |
| late15_half|nocarry | 605 | 34,257 | 3,005 | 11.4 | 19,121 | 15,136 | 4,697 | 11 / -6,301 | replay only |
| late30_half|nocarry | 605 | 34,589 | 3,005 | 11.5 | 19,980 | 14,610 | 4,660 | 11 / -4,766 | replay only |
| late45_half|nocarry | 605 | 34,851 | 1,654 | 21.1 | 19,453 | 15,398 | 4,547 | 11 / -4,766 | replay only |
| late60_half|nocarry | 605 | 33,236 | 1,654 | 20.1 | 18,439 | 14,797 | 4,322 | 11 / -4,766 | replay only |
| late90_half|nocarry | 605 | 31,192 | 1,502 | 20.8 | 17,491 | 13,701 | 3,871 | 11 / -3,202 | replay only |
| lateqp75_half|nocarry | 605 | 35,019 | 3,005 | 11.7 | 19,567 | 15,452 | 4,697 | 11 / -6,403 | replay only |
| lateqp90_half|nocarry | 605 | 34,746 | 3,005 | 11.6 | 19,384 | 15,361 | 4,697 | 11 / -6,301 | replay only |
| lateqp95_half|nocarry | 605 | 34,841 | 3,005 | 11.6 | 19,630 | 15,211 | 4,697 | 11 / -5,266 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 605 | 33,667 | 5,338 | 6.3 | 17,130 | 16,537 | 4,735 | 2 / -2,410 | 12 | 8 | 2 | 0 | 2 | -7,823 | -3,010 | YES |
| none|carry_b30 | 605 | 36,992 | 3,005 | 12.3 | 20,680 | 16,312 | 4,735 | 0 / 0 | 12 | 6 | 0 | 6 | 0 | -4,498 | -1,440 | replay only |
| none|carry_b60 | 605 | 37,067 | 3,005 | 12.3 | 20,530 | 16,537 | 4,735 | 0 / 0 | 12 | 7 | 0 | 5 | 0 | -4,423 | -2,420 | replay only |
| none|carry_b120 | 605 | 34,202 | 4,053 | 8.4 | 17,665 | 16,537 | 4,735 | 0 / 0 | 12 | 8 | 0 | 4 | 0 | -7,288 | -2,755 | replay only |
| none|carry_c25 | 605 | 33,992 | 4,018 | 8.5 | 17,455 | 16,537 | 4,735 | 4 / -5,014 | 9 | 7 | 1 | 0 | 1 | -3,229 | -3,010 | replay only |
| none|carry_c50 | 605 | 35,072 | 4,018 | 8.7 | 18,535 | 16,537 | 4,735 | 3 / -4,010 | 10 | 8 | 1 | 0 | 1 | -3,153 | -3,010 | replay only |
| none|carry_d75 | 605 | 35,817 | 3,005 | 11.9 | 19,280 | 16,537 | 4,735 | 2 / -3,265 | 10 | 8 | 2 | 0 | 0 | -2,408 | -1,505 | replay only |
| none|carry_d100 | 605 | 34,072 | 3,333 | 10.2 | 17,535 | 16,537 | 4,735 | 0 / 0 | 12 | 8 | 4 | 0 | 0 | -7,418 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late90|carry_a | 363 | 27,283 | 0 | 27.3 | 15,408 | 11,875 | 3,006 | 0 / 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | YES |
| late90|carry_b30 | 363 | 27,283 | 0 | 27.3 | 15,408 | 11,875 | 3,006 | 0 / 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | replay only |
| late90|carry_b60 | 363 | 27,283 | 0 | 27.3 | 15,408 | 11,875 | 3,006 | 0 / 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | replay only |
| late90|carry_b120 | 363 | 27,283 | 0 | 27.3 | 15,408 | 11,875 | 3,006 | 0 / 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | replay only |


### IR_NY01: bell baseline 19,397 / DD 4,145 (4.7); 60-min exit 17,692 / 4,145 (4.3)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 482 | 19,397 | 4,145 | 4.7 | 10,777 | 8,620 | 1,492 | 20 / -12,247 | YES |
| late10|nocarry | 463 | 20,374 | 4,145 | 4.9 | 10,686 | 9,688 | 1,267 | 14 / -10,293 | YES |
| late15|nocarry | 458 | 19,998 | 4,145 | 4.8 | 10,460 | 9,538 | 1,192 | 14 / -10,293 | YES |
| late30|nocarry | 429 | 20,209 | 4,145 | 4.9 | 11,572 | 8,636 | 1,041 | 12 / -8,053 | YES |
| late45|nocarry | 388 | 19,467 | 3,005 | 6.5 | 10,549 | 8,918 | 1,805 | 8 / -6,014 | YES |
| late60|nocarry | 355 | 18,677 | 3,005 | 6.2 | 10,962 | 7,715 | 1,354 | 6 / -4,474 | YES |
| late90|nocarry | 266 | 13,688 | 3,005 | 4.6 | 8,603 | 5,085 | 227 | 5 / -2,849 | YES |
| lateqp75|nocarry | 481 | 19,482 | 4,145 | 4.7 | 10,862 | 8,620 | 1,492 | 19 / -12,162 | YES |
| lateqp90|nocarry | 470 | 20,900 | 4,145 | 5.0 | 10,986 | 9,914 | 1,492 | 14 / -10,293 | YES |
| lateqp95|nocarry | 459 | 20,073 | 4,145 | 4.8 | 10,610 | 9,463 | 1,192 | 14 / -10,293 | YES |
| late10_half|nocarry | 482 | 19,886 | 4,145 | 4.8 | 10,731 | 9,154 | 1,380 | 20 / -11,270 | replay only |
| late15_half|nocarry | 482 | 19,698 | 4,145 | 4.8 | 10,619 | 9,079 | 1,342 | 20 / -11,270 | replay only |
| late30_half|nocarry | 482 | 19,803 | 4,145 | 4.8 | 11,175 | 8,628 | 1,267 | 20 / -10,150 | replay only |
| late45_half|nocarry | 482 | 19,432 | 3,575 | 5.4 | 10,663 | 8,769 | 1,649 | 20 / -9,130 | replay only |
| late60_half|nocarry | 482 | 19,037 | 3,575 | 5.3 | 10,869 | 8,168 | 1,423 | 20 / -8,360 | replay only |
| late90_half|nocarry | 482 | 16,542 | 3,575 | 4.6 | 9,690 | 6,852 | 860 | 20 / -7,548 | replay only |
| lateqp75_half|nocarry | 482 | 19,440 | 4,145 | 4.7 | 10,819 | 8,620 | 1,492 | 20 / -12,204 | replay only |
| lateqp90_half|nocarry | 482 | 20,149 | 4,145 | 4.9 | 10,882 | 9,267 | 1,492 | 20 / -11,270 | replay only |
| lateqp95_half|nocarry | 482 | 19,735 | 4,145 | 4.8 | 10,694 | 9,042 | 1,342 | 20 / -11,270 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 482 | 31,092 | 3,005 | 10.3 | 17,637 | 13,455 | 2,707 | 2 / -1,905 | 20 | 18 | 0 | 0 | 2 | -552 | -1,185 | YES |
| none|carry_b30 | 482 | 28,827 | 3,005 | 9.6 | 17,022 | 11,805 | 2,707 | 0 / 0 | 20 | 15 | 0 | 5 | 0 | -2,817 | -1,575 | replay only |
| none|carry_b60 | 482 | 29,822 | 3,005 | 9.9 | 17,637 | 12,185 | 2,707 | 0 / 0 | 20 | 16 | 0 | 4 | 0 | -1,822 | -1,195 | replay only |
| none|carry_b120 | 482 | 30,167 | 3,005 | 10.0 | 17,257 | 12,910 | 2,707 | 0 / 0 | 20 | 16 | 0 | 4 | 0 | -1,477 | -905 | replay only |
| none|carry_c25 | 482 | 22,237 | 4,145 | 5.4 | 12,617 | 9,620 | 1,492 | 11 / -10,083 | 9 | 9 | 0 | 0 | 0 | 676 | 75 | replay only |
| none|carry_c50 | 482 | 25,752 | 4,145 | 6.2 | 13,512 | 12,240 | 1,492 | 6 / -6,944 | 15 | 14 | 0 | 0 | 1 | 332 | -720 | replay only |
| none|carry_d75 | 482 | 27,492 | 3,005 | 9.1 | 15,617 | 11,875 | 2,707 | 2 / -2,345 | 19 | 16 | 2 | 0 | 1 | -2,527 | -1,505 | replay only |
| none|carry_d100 | 482 | 31,092 | 3,005 | 10.3 | 17,637 | 13,455 | 2,707 | 2 / -1,905 | 20 | 18 | 0 | 0 | 2 | -552 | -1,185 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| lateqp75|carry_d100 | 481 | 31,017 | 3,005 | 10.3 | 17,562 | 13,455 | 2,707 | 2 / -1,905 | 19 | 17 | 0 | 0 | 2 | -627 | -1,185 | replay only |
| lateqp75|carry_a | 481 | 31,017 | 3,005 | 10.3 | 17,562 | 13,455 | 2,707 | 2 / -1,905 | 19 | 17 | 0 | 0 | 2 | -627 | -1,185 | YES |
| lateqp90|carry_b60 | 470 | 30,190 | 3,005 | 10.0 | 17,336 | 12,854 | 2,707 | 0 / 0 | 14 | 11 | 0 | 3 | 0 | -1,003 | -875 | replay only |
| lateqp90|carry_a | 470 | 30,190 | 3,005 | 10.0 | 17,336 | 12,854 | 2,707 | 2 / -1,905 | 14 | 12 | 0 | 0 | 2 | -1,003 | -1,185 | YES |


### IR_NY06: bell baseline 18,311 / DD 4,712 (3.9); 60-min exit 21,691 / 4,307 (5.0)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 882 | 18,311 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 41 / -29,338 | YES |
| late10|nocarry | 824 | 20,032 | 4,480 | 4.5 | 9,421 | 10,611 | 2,826 | 27 / -24,471 | YES |
| late15|nocarry | 800 | 19,453 | 4,480 | 4.3 | 9,168 | 10,285 | 3,025 | 24 / -23,471 | YES |
| late30|nocarry | 749 | 21,475 | 4,555 | 4.7 | 10,484 | 10,990 | 2,349 | 16 / -18,217 | YES |
| late45|nocarry | 683 | 21,504 | 4,431 | 4.9 | 11,514 | 9,991 | 1,823 | 10 / -13,678 | YES |
| late60|nocarry | 617 | 17,724 | 4,431 | 4.0 | 9,762 | 7,961 | 1,372 | 9 / -12,574 | YES |
| late90|nocarry | 481 | 17,222 | 4,506 | 3.8 | 7,389 | 9,833 | 3,324 | 5 / -6,234 | YES |
| lateqp75|nocarry | 877 | 18,220 | 4,712 | 3.9 | 8,354 | 9,866 | 2,611 | 40 / -29,244 | YES |
| lateqp90|nocarry | 847 | 18,826 | 4,658 | 4.0 | 8,507 | 10,318 | 2,786 | 34 / -26,880 | YES |
| lateqp95|nocarry | 810 | 19,190 | 4,480 | 4.3 | 8,379 | 10,811 | 3,100 | 27 / -24,261 | YES |
| late10_half|nocarry | 882 | 19,171 | 4,480 | 4.3 | 8,895 | 10,276 | 2,756 | 41 / -26,905 | replay only |
| late15_half|nocarry | 882 | 18,882 | 4,480 | 4.2 | 8,769 | 10,113 | 2,856 | 41 / -26,405 | replay only |
| late30_half|nocarry | 882 | 19,893 | 4,517 | 4.4 | 9,427 | 10,466 | 2,518 | 41 / -23,778 | replay only |
| late45_half|nocarry | 882 | 19,908 | 4,153 | 4.8 | 9,942 | 9,966 | 2,255 | 41 / -21,508 | replay only |
| late60_half|nocarry | 882 | 18,017 | 4,153 | 4.3 | 9,066 | 8,952 | 2,029 | 41 / -20,956 | replay only |
| late90_half|nocarry | 882 | 17,767 | 4,056 | 4.4 | 7,879 | 9,887 | 3,005 | 41 / -17,786 | replay only |
| lateqp75_half|nocarry | 882 | 18,266 | 4,712 | 3.9 | 8,362 | 9,904 | 2,649 | 41 / -29,291 | replay only |
| lateqp90_half|nocarry | 882 | 18,568 | 4,658 | 4.0 | 8,438 | 10,130 | 2,736 | 41 / -28,109 | replay only |
| lateqp95_half|nocarry | 882 | 18,750 | 4,480 | 4.2 | 8,374 | 10,376 | 2,893 | 41 / -26,800 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 882 | 25,541 | 6,093 | 4.2 | 13,695 | 11,847 | 3,927 | 10 / -12,278 | 44 | 30 | 4 | 0 | 10 | -22,043 | -3,005 | YES |
| none|carry_b30 | 882 | 24,241 | 5,423 | 4.5 | 12,530 | 11,712 | 3,762 | 0 / 0 | 44 | 19 | 1 | 24 | 0 | -23,343 | -3,005 | replay only |
| none|carry_b60 | 882 | 26,911 | 6,103 | 4.4 | 15,125 | 11,787 | 3,927 | 1 / -735 | 44 | 24 | 1 | 18 | 1 | -20,673 | -3,005 | replay only |
| none|carry_b120 | 882 | 22,896 | 6,053 | 3.8 | 11,080 | 11,817 | 3,927 | 3 / -3,845 | 44 | 28 | 2 | 11 | 3 | -24,688 | -3,005 | replay only |
| none|carry_c25 | 882 | 19,651 | 4,846 | 4.1 | 8,225 | 11,427 | 3,697 | 26 / -29,286 | 20 | 18 | 0 | 0 | 2 | -1,467 | -1,980 | replay only |
| none|carry_c50 | 882 | 25,391 | 4,633 | 5.5 | 11,805 | 13,587 | 3,927 | 19 / -24,072 | 31 | 25 | 0 | 0 | 6 | -3,545 | -1,980 | replay only |
| none|carry_d75 | 882 | 26,216 | 5,863 | 4.5 | 14,265 | 11,952 | 3,927 | 7 / -9,924 | 40 | 28 | 9 | 0 | 3 | -13,779 | -1,510 | replay only |
| none|carry_d100 | 882 | 25,536 | 5,528 | 4.6 | 12,720 | 12,817 | 3,927 | 6 / -6,184 | 43 | 29 | 9 | 0 | 5 | -19,343 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late10|carry_b30 | 824 | 25,772 | 4,650 | 5.5 | 14,116 | 11,656 | 3,236 | 0 / 0 | 27 | 7 | 1 | 19 | 0 | -18,731 | -3,005 | replay only |
| late45|carry_d75 | 683 | 24,229 | 4,431 | 5.5 | 14,064 | 10,166 | 2,048 | 4 / -6,659 | 7 | 3 | 3 | 0 | 1 | -5,029 | -1,510 | replay only |
| late30|carry_b30 | 749 | 25,770 | 4,725 | 5.5 | 14,439 | 11,330 | 2,409 | 0 / 0 | 16 | 3 | 1 | 12 | 0 | -13,922 | -3,005 | replay only |
| late10|carry_d75 | 824 | 26,597 | 4,885 | 5.4 | 15,546 | 11,051 | 3,401 | 7 / -9,924 | 23 | 14 | 6 | 0 | 3 | -10,316 | -1,510 | replay only |


### IR_NY10: bell baseline 31,608 / DD 7,072 (4.5); 60-min exit 28,843 / 7,072 (4.1)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 706 | 31,608 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 38 / -26,394 | YES |
| late10|nocarry | 684 | 31,429 | 7,072 | 4.4 | 19,160 | 12,269 | 6,078 | 31 / -24,920 | YES |
| late15|nocarry | 680 | 31,694 | 7,072 | 4.5 | 19,235 | 12,459 | 6,078 | 29 / -24,425 | YES |
| late30|nocarry | 629 | 33,621 | 7,072 | 4.8 | 19,741 | 13,879 | 7,816 | 24 / -20,381 | YES |
| late45|nocarry | 593 | 30,630 | 7,187 | 4.3 | 17,898 | 12,732 | 7,475 | 22 / -19,511 | YES |
| late60|nocarry | 539 | 31,086 | 7,417 | 4.2 | 20,848 | 10,238 | 6,323 | 15 / -13,643 | YES |
| late90|nocarry | 419 | 26,862 | 4,873 | 5.5 | 18,659 | 8,203 | 4,365 | 9 / -7,859 | YES |
| lateqp75|nocarry | 697 | 31,412 | 7,072 | 4.4 | 19,087 | 12,325 | 6,308 | 34 / -26,015 | YES |
| lateqp90|nocarry | 685 | 31,545 | 7,072 | 4.5 | 19,160 | 12,384 | 6,078 | 31 / -24,920 | YES |
| lateqp95|nocarry | 679 | 31,469 | 7,072 | 4.4 | 19,010 | 12,459 | 6,078 | 29 / -24,595 | YES |
| late10_half|nocarry | 706 | 31,519 | 7,072 | 4.5 | 19,089 | 12,430 | 6,193 | 38 / -25,657 | replay only |
| late15_half|nocarry | 706 | 31,651 | 7,072 | 4.5 | 19,126 | 12,525 | 6,193 | 38 / -25,410 | replay only |
| late30_half|nocarry | 706 | 32,614 | 7,072 | 4.6 | 19,379 | 13,235 | 7,062 | 38 / -23,388 | replay only |
| late45_half|nocarry | 706 | 31,119 | 7,129 | 4.4 | 18,458 | 12,661 | 6,891 | 38 / -22,953 | replay only |
| late60_half|nocarry | 706 | 31,347 | 7,245 | 4.3 | 19,933 | 11,414 | 6,316 | 38 / -20,018 | replay only |
| late90_half|nocarry | 706 | 29,235 | 5,800 | 5.0 | 18,838 | 10,397 | 5,337 | 38 / -17,126 | replay only |
| lateqp75_half|nocarry | 706 | 31,510 | 7,072 | 4.5 | 19,052 | 12,458 | 6,308 | 38 / -26,204 | replay only |
| lateqp90_half|nocarry | 706 | 31,576 | 7,072 | 4.5 | 19,089 | 12,487 | 6,193 | 38 / -25,657 | replay only |
| lateqp95_half|nocarry | 706 | 31,538 | 7,072 | 4.5 | 19,014 | 12,525 | 6,193 | 38 / -25,495 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 706 | 11,988 | 12,568 | 1.0 | -192 | 12,180 | 6,773 | 11 / -14,993 | 41 | 19 | 11 | 0 | 11 | -45,858 | -3,005 | YES |
| none|carry_b30 | 706 | 26,083 | 7,458 | 3.5 | 14,168 | 11,915 | 6,773 | 0 / 0 | 41 | 12 | 1 | 28 | 0 | -31,763 | -3,005 | replay only |
| none|carry_b60 | 706 | 28,683 | 7,082 | 4.0 | 15,598 | 13,085 | 6,773 | 0 / 0 | 41 | 15 | 1 | 25 | 0 | -29,163 | -3,005 | replay only |
| none|carry_b120 | 706 | 21,183 | 10,103 | 2.1 | 7,453 | 13,730 | 6,773 | 0 / 0 | 41 | 19 | 3 | 19 | 0 | -36,663 | -3,005 | replay only |
| none|carry_c25 | 706 | 20,263 | 7,803 | 2.6 | 8,578 | 11,685 | 6,773 | 23 / -27,176 | 21 | 14 | 4 | 0 | 3 | -16,182 | -3,005 | replay only |
| none|carry_c50 | 706 | 21,918 | 9,938 | 2.2 | 8,223 | 13,695 | 6,773 | 18 / -22,977 | 30 | 18 | 5 | 0 | 7 | -20,500 | -3,005 | replay only |
| none|carry_d75 | 706 | 25,058 | 7,072 | 3.5 | 10,183 | 14,875 | 6,773 | 3 / -4,765 | 39 | 18 | 20 | 0 | 1 | -28,834 | -1,505 | replay only |
| none|carry_d100 | 706 | 18,998 | 8,768 | 2.2 | 4,818 | 14,180 | 6,773 | 6 / -6,839 | 40 | 18 | 17 | 0 | 5 | -36,624 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late90|carry_b60 | 419 | 24,322 | 5,466 | 4.4 | 16,964 | 7,358 | 4,365 | 0 / 0 | 9 | 2 | 0 | 7 | 0 | -10,399 | -2,415 | replay only |
| lateqp90|carry_b60 | 685 | 31,300 | 7,073 | 4.4 | 16,015 | 15,284 | 6,543 | 0 / 0 | 33 | 10 | 0 | 23 | 0 | -25,050 | -2,415 | replay only |
| late10|carry_b60 | 684 | 31,184 | 7,073 | 4.4 | 16,015 | 15,169 | 6,543 | 0 / 0 | 33 | 10 | 0 | 23 | 0 | -25,050 | -2,415 | replay only |
| late30|carry_b60 | 629 | 31,091 | 7,073 | 4.4 | 15,451 | 15,639 | 8,281 | 0 / 0 | 25 | 7 | 0 | 18 | 0 | -22,851 | -2,415 | replay only |


### IR_NY05: bell baseline 24,061 / DD 5,965 (4.0); 60-min exit 22,576 / 5,960 (3.8)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 975 | 24,061 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 98 / -60,294 | YES |
| late10|nocarry | 860 | 25,383 | 6,080 | 4.2 | 5,139 | 20,244 | 9,688 | 64 / -50,585 | YES |
| late15|nocarry | 812 | 22,000 | 6,541 | 3.4 | 3,104 | 18,896 | 9,722 | 60 / -48,900 | YES |
| late30|nocarry | 630 | 16,051 | 5,651 | 2.8 | 2,144 | 13,907 | 8,247 | 35 / -36,769 | YES |
| late45|nocarry | 463 | 7,509 | 9,255 | 0.8 | -1,496 | 9,005 | 5,747 | 26 / -30,236 | YES |
| late60|nocarry | 266 | 4,738 | 4,858 | 1.0 | -761 | 5,498 | 2,638 | 11 / -12,048 | YES |
| late90|nocarry | 30 | 3,455 | 0 | 3.5 | 1,727 | 1,727 | 691 | 0 / 0 | YES |
| lateqp75|nocarry | 926 | 22,823 | 5,965 | 3.8 | 6,078 | 16,745 | 9,415 | 82 / -58,517 | YES |
| lateqp90|nocarry | 828 | 22,937 | 6,310 | 3.6 | 3,615 | 19,323 | 9,573 | 62 / -49,575 | YES |
| lateqp95|nocarry | 731 | 20,542 | 6,771 | 3.0 | 3,676 | 16,866 | 9,756 | 49 / -42,297 | YES |
| late10_half|nocarry | 975 | 24,722 | 6,022 | 4.1 | 6,146 | 18,576 | 9,604 | 98 / -55,440 | replay only |
| late15_half|nocarry | 975 | 23,030 | 6,253 | 3.7 | 5,129 | 17,902 | 9,621 | 98 / -54,597 | replay only |
| late30_half|nocarry | 975 | 20,056 | 5,808 | 3.5 | 4,649 | 15,407 | 8,884 | 98 / -48,532 | replay only |
| late45_half|nocarry | 975 | 15,785 | 6,128 | 2.6 | 2,829 | 12,956 | 7,634 | 98 / -45,265 | replay only |
| late60_half|nocarry | 975 | 14,399 | 4,903 | 2.9 | 3,197 | 11,203 | 6,079 | 98 / -36,171 | replay only |
| late90_half|nocarry | 975 | 13,758 | 2,867 | 4.8 | 4,441 | 9,317 | 5,106 | 98 / -30,147 | replay only |
| lateqp75_half|nocarry | 975 | 23,442 | 5,965 | 3.9 | 6,616 | 16,826 | 9,468 | 98 / -59,406 | replay only |
| lateqp90_half|nocarry | 975 | 23,499 | 6,137 | 3.8 | 5,384 | 18,115 | 9,547 | 98 / -54,935 | replay only |
| lateqp95_half|nocarry | 975 | 22,301 | 6,368 | 3.5 | 5,415 | 16,887 | 9,638 | 98 / -51,296 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 975 | 34,611 | 9,876 | 3.5 | 21,779 | 12,832 | 6,880 | 11 / -17,118 | 110 | 85 | 14 | 0 | 11 | -49,402 | -3,010 | YES |
| none|carry_b30 | 975 | 28,836 | 6,250 | 4.6 | 13,454 | 15,382 | 10,225 | 0 / 0 | 110 | 53 | 2 | 55 | 0 | -55,177 | -3,005 | replay only |
| none|carry_b60 | 975 | 32,506 | 7,550 | 4.3 | 16,924 | 15,582 | 9,645 | 0 / 0 | 110 | 64 | 4 | 42 | 0 | -51,507 | -3,005 | replay only |
| none|carry_b120 | 975 | 34,786 | 9,856 | 3.5 | 19,754 | 15,032 | 9,925 | 0 / 0 | 110 | 76 | 6 | 28 | 0 | -49,227 | -3,005 | replay only |
| none|carry_c25 | 975 | 25,771 | 6,885 | 3.7 | 12,154 | 13,617 | 8,290 | 46 / -50,008 | 64 | 59 | 5 | 0 | 0 | -8,235 | -3,010 | replay only |
| none|carry_c50 | 975 | 28,416 | 12,156 | 2.3 | 21,079 | 7,337 | 5,740 | 22 / -34,526 | 92 | 78 | 10 | 0 | 4 | -26,850 | -3,010 | replay only |
| none|carry_d75 | 975 | 34,061 | 5,910 | 5.8 | 19,009 | 15,052 | 8,710 | 11 / -20,853 | 99 | 74 | 25 | 0 | 0 | -29,099 | -1,505 | replay only |
| none|carry_d100 | 975 | 30,971 | 8,816 | 3.5 | 20,754 | 10,217 | 6,705 | 4 / -7,984 | 107 | 79 | 27 | 0 | 1 | -46,023 | -2,020 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late10|carry_b60 | 860 | 31,473 | 5,641 | 5.6 | 12,414 | 19,059 | 8,878 | 0 / 0 | 65 | 27 | 2 | 36 | 0 | -44,480 | -3,005 | replay only |
| late10|carry_d75 | 860 | 32,613 | 6,025 | 5.4 | 13,489 | 19,124 | 8,603 | 10 / -18,893 | 55 | 36 | 19 | 0 | 0 | -24,446 | -1,505 | replay only |
| lateqp90|carry_b60 | 828 | 30,632 | 5,986 | 5.1 | 12,495 | 18,138 | 8,763 | 0 / 0 | 63 | 27 | 2 | 34 | 0 | -41,865 | -3,005 | replay only |
| lateqp75|carry_d75 | 926 | 30,038 | 5,910 | 5.1 | 14,978 | 15,060 | 8,250 | 11 / -20,853 | 74 | 50 | 24 | 0 | 0 | -30,358 | -1,505 | replay only |


### IR_AS04: bell baseline 10,889 / DD 6,431 (1.7); 60-min exit 5,885 / 5,523 (1.1)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 464 | 10,889 | 6,431 | 1.7 | 4,518 | 6,372 | 3,045 | 22 / -13,091 | YES |
| late10|nocarry | 459 | 11,103 | 6,431 | 1.7 | 4,518 | 6,586 | 2,970 | 20 / -12,652 | YES |
| late15|nocarry | 458 | 11,028 | 6,431 | 1.7 | 4,518 | 6,511 | 2,895 | 20 / -12,652 | YES |
| late30|nocarry | 446 | 11,036 | 6,431 | 1.7 | 5,052 | 5,985 | 2,595 | 19 / -11,817 | YES |
| late45|nocarry | 431 | 10,239 | 6,431 | 1.6 | 4,931 | 5,308 | 2,294 | 18 / -11,562 | YES |
| late60|nocarry | 414 | 13,111 | 5,526 | 2.4 | 4,900 | 8,211 | 2,593 | 12 / -7,863 | YES |
| late90|nocarry | 389 | 11,587 | 5,526 | 2.1 | 4,579 | 7,008 | 1,917 | 11 / -7,583 | YES |
| lateqp75|nocarry | 461 | 10,794 | 6,431 | 1.7 | 4,518 | 6,276 | 2,970 | 21 / -13,037 | YES |
| lateqp90|nocarry | 455 | 11,713 | 6,431 | 1.8 | 5,202 | 6,511 | 2,895 | 19 / -11,817 | YES |
| lateqp95|nocarry | 446 | 11,036 | 6,431 | 1.7 | 4,977 | 6,060 | 2,670 | 19 / -11,817 | YES |
| late10_half|nocarry | 464 | 10,996 | 6,431 | 1.7 | 4,518 | 6,479 | 3,008 | 22 / -12,872 | replay only |
| late15_half|nocarry | 464 | 10,959 | 6,431 | 1.7 | 4,518 | 6,441 | 2,970 | 22 / -12,872 | replay only |
| late30_half|nocarry | 464 | 10,963 | 6,431 | 1.7 | 4,785 | 6,178 | 2,820 | 22 / -12,454 | replay only |
| late45_half|nocarry | 464 | 10,564 | 6,431 | 1.6 | 4,724 | 5,840 | 2,670 | 22 / -12,327 | replay only |
| late60_half|nocarry | 464 | 12,000 | 5,978 | 2.0 | 4,709 | 7,291 | 2,819 | 22 / -10,477 | replay only |
| late90_half|nocarry | 464 | 11,238 | 5,978 | 1.9 | 4,548 | 6,690 | 2,481 | 22 / -10,337 | replay only |
| lateqp75_half|nocarry | 464 | 10,841 | 6,431 | 1.7 | 4,518 | 6,324 | 3,008 | 22 / -13,064 | replay only |
| lateqp90_half|nocarry | 464 | 11,301 | 6,431 | 1.8 | 4,860 | 6,441 | 2,970 | 22 / -12,454 | replay only |
| lateqp95_half|nocarry | 464 | 10,963 | 6,431 | 1.7 | 4,747 | 6,216 | 2,858 | 22 / -12,454 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 464 | 8,899 | 7,950 | 1.1 | 1,693 | 7,207 | 4,865 | 8 / -9,974 | 22 | 12 | 2 | 0 | 8 | -15,081 | -3,005 | differs by design (see note) |
| none|carry_b30 | 464 | 12,019 | 5,981 | 2.0 | 3,748 | 8,272 | 4,685 | 0 / 0 | 22 | 4 | 0 | 18 | 0 | -11,961 | -1,380 | replay only |
| none|carry_b60 | 464 | 10,649 | 7,235 | 1.5 | 3,508 | 7,142 | 4,500 | 0 / 0 | 22 | 5 | 0 | 17 | 0 | -13,331 | -2,285 | replay only |
| none|carry_b120 | 464 | 12,069 | 6,946 | 1.7 | 3,618 | 8,452 | 4,325 | 0 / 0 | 22 | 8 | 0 | 14 | 0 | -11,911 | -1,640 | replay only |
| none|carry_c25 | 464 | 10,239 | 7,095 | 1.4 | 4,358 | 5,882 | 3,040 | 13 / -14,418 | 13 | 9 | 0 | 0 | 4 | -3,868 | -1,770 | replay only |
| none|carry_c50 | 464 | 10,774 | 6,110 | 1.8 | 3,228 | 7,547 | 3,720 | 11 / -14,033 | 17 | 11 | 0 | 0 | 6 | -6,392 | -1,980 | replay only |
| none|carry_d75 | 464 | 9,664 | 7,680 | 1.3 | 3,768 | 5,897 | 3,370 | 4 / -3,019 | 22 | 10 | 8 | 0 | 4 | -14,316 | -1,515 | replay only |
| none|carry_d100 | 464 | 8,384 | 9,440 | 0.9 | 2,668 | 5,717 | 4,460 | 6 / -6,394 | 22 | 11 | 5 | 0 | 6 | -15,596 | -2,010 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late60|carry_b30 | 414 | 13,711 | 5,076 | 2.7 | 4,425 | 9,286 | 3,558 | 0 / 0 | 12 | 1 | 0 | 11 | 0 | -7,263 | -1,380 | replay only |
| late60|carry_c25 | 414 | 14,101 | 5,526 | 2.6 | 5,895 | 8,206 | 2,593 | 7 / -7,249 | 7 | 5 | 0 | 0 | 2 | -794 | -645 | replay only |
| late60|carry_b120 | 414 | 14,156 | 5,551 | 2.6 | 4,900 | 9,256 | 3,198 | 0 / 0 | 12 | 3 | 0 | 9 | 0 | -6,818 | -1,640 | replay only |
| late90|carry_b30 | 389 | 12,312 | 5,076 | 2.4 | 4,229 | 8,083 | 2,882 | 0 / 0 | 11 | 1 | 0 | 10 | 0 | -6,858 | -1,380 | replay only |


### IR_AS02: bell baseline 14,388 / DD 3,138 (4.6); 60-min exit 7,793 / 1,921 (4.1)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 333 | 14,388 | 3,138 | 4.6 | 2,096 | 12,292 | 4,843 | 19 / -9,212 | YES |
| late10|nocarry | 329 | 14,253 | 3,138 | 4.5 | 2,186 | 12,066 | 4,767 | 18 / -9,122 | YES |
| late15|nocarry | 325 | 14,067 | 3,138 | 4.5 | 2,111 | 11,956 | 4,617 | 17 / -9,082 | YES |
| late30|nocarry | 315 | 14,870 | 3,213 | 4.6 | 1,990 | 12,880 | 5,207 | 14 / -7,753 | YES |
| late45|nocarry | 305 | 14,474 | 3,213 | 4.5 | 1,690 | 12,784 | 5,186 | 13 / -7,473 | YES |
| late60|nocarry | 301 | 14,993 | 3,213 | 4.7 | 1,540 | 13,454 | 5,111 | 12 / -6,728 | YES |
| late90|nocarry | 292 | 14,317 | 3,213 | 4.5 | 1,389 | 12,928 | 4,961 | 12 / -6,728 | YES |
| lateqp75|nocarry | 328 | 14,127 | 3,138 | 4.5 | 2,021 | 12,106 | 4,767 | 18 / -9,172 | YES |
| lateqp90|nocarry | 317 | 13,481 | 3,213 | 4.2 | 1,825 | 11,655 | 4,542 | 17 / -9,067 | YES |
| lateqp95|nocarry | 312 | 14,480 | 3,213 | 4.5 | 1,750 | 12,730 | 5,132 | 15 / -7,843 | YES |
| late10_half|nocarry | 333 | 14,320 | 3,138 | 4.6 | 2,141 | 12,179 | 4,805 | 19 / -9,167 | replay only |
| late15_half|nocarry | 333 | 14,228 | 3,138 | 4.5 | 2,104 | 12,124 | 4,730 | 19 / -9,147 | replay only |
| late30_half|nocarry | 333 | 14,629 | 3,176 | 4.6 | 2,043 | 12,586 | 5,025 | 19 / -8,482 | replay only |
| late45_half|nocarry | 333 | 14,431 | 3,176 | 4.5 | 1,893 | 12,538 | 5,014 | 19 / -8,342 | replay only |
| late60_half|nocarry | 333 | 14,691 | 3,176 | 4.6 | 1,818 | 12,873 | 4,977 | 19 / -7,970 | replay only |
| late90_half|nocarry | 333 | 14,352 | 3,176 | 4.5 | 1,743 | 12,610 | 4,902 | 19 / -7,970 | replay only |
| lateqp75_half|nocarry | 333 | 14,258 | 3,138 | 4.5 | 2,059 | 12,199 | 4,805 | 19 / -9,192 | replay only |
| lateqp90_half|nocarry | 333 | 13,934 | 3,176 | 4.4 | 1,961 | 11,974 | 4,692 | 19 / -9,140 | replay only |
| lateqp95_half|nocarry | 333 | 14,434 | 3,176 | 4.5 | 1,923 | 12,511 | 4,987 | 19 / -8,527 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 333 | 14,053 | 5,183 | 2.7 | 751 | 13,302 | 5,938 | 5 / -4,439 | 19 | 12 | 2 | 0 | 5 | -9,547 | -3,005 | YES |
| none|carry_b30 | 333 | 17,878 | 2,883 | 6.2 | 3,076 | 14,802 | 5,938 | 0 / 0 | 19 | 6 | 0 | 13 | 0 | -5,722 | -2,245 | replay only |
| none|carry_b60 | 333 | 16,243 | 3,113 | 5.2 | 2,031 | 14,212 | 5,938 | 0 / 0 | 19 | 8 | 0 | 11 | 0 | -7,357 | -2,220 | replay only |
| none|carry_b120 | 333 | 14,603 | 2,848 | 5.1 | 1,066 | 13,537 | 5,938 | 0 / 0 | 19 | 10 | 0 | 9 | 0 | -8,997 | -2,045 | replay only |
| none|carry_c25 | 333 | 16,038 | 2,658 | 6.0 | 3,286 | 12,752 | 5,193 | 10 / -8,238 | 12 | 9 | 0 | 0 | 3 | -408 | -665 | replay only |
| none|carry_c50 | 333 | 15,448 | 2,658 | 5.8 | 2,146 | 13,302 | 5,938 | 8 / -8,979 | 16 | 11 | 0 | 0 | 5 | -3,612 | -1,775 | replay only |
| none|carry_d75 | 333 | 15,298 | 2,703 | 5.7 | 1,921 | 13,377 | 5,938 | 4 / -3,109 | 18 | 11 | 4 | 0 | 3 | -6,277 | -1,505 | replay only |
| none|carry_d100 | 333 | 15,378 | 3,203 | 4.8 | 2,501 | 12,877 | 5,938 | 4 / -3,109 | 18 | 12 | 3 | 0 | 3 | -6,197 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late10|carry_b30 | 329 | 18,098 | 2,883 | 6.3 | 3,521 | 14,576 | 5,862 | 0 / 0 | 18 | 6 | 0 | 12 | 0 | -5,277 | -2,245 | replay only |
| late15|carry_b30 | 325 | 17,797 | 2,883 | 6.2 | 3,446 | 14,351 | 5,712 | 0 / 0 | 17 | 5 | 0 | 12 | 0 | -5,352 | -2,245 | replay only |
| late30|carry_d75 | 315 | 17,105 | 2,778 | 6.2 | 3,050 | 14,055 | 5,562 | 4 / -3,109 | 13 | 8 | 2 | 0 | 3 | -3,493 | -1,505 | replay only |
| late10|carry_d75 | 329 | 16,578 | 2,703 | 6.1 | 3,426 | 13,151 | 5,862 | 4 / -3,109 | 17 | 11 | 3 | 0 | 3 | -4,772 | -1,505 | replay only |


### IR_NP03: bell baseline 15,939 / DD 3,801 (4.2); 60-min exit 13,974 / 3,299 (4.2)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 13 / -12,623 | YES |
| late10|nocarry | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 13 / -12,623 | YES |
| late15|nocarry | 399 | 15,819 | 4,177 | 3.8 | 5,809 | 10,010 | 4,359 | 10 / -10,338 | YES |
| late30|nocarry | 374 | 14,725 | 3,987 | 3.7 | 4,947 | 9,778 | 4,134 | 8 / -9,704 | YES |
| late45|nocarry | 346 | 13,740 | 4,363 | 3.1 | 3,970 | 9,771 | 3,758 | 7 / -8,659 | YES |
| late60|nocarry | 324 | 12,757 | 3,994 | 3.2 | 3,738 | 9,019 | 3,457 | 6 / -8,064 | YES |
| late90|nocarry | 267 | 12,973 | 3,005 | 4.3 | 5,682 | 7,291 | 2,631 | 2 / -3,865 | YES |
| lateqp75|nocarry | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 13 / -12,623 | YES |
| lateqp90|nocarry | 430 | 15,639 | 4,102 | 3.8 | 6,236 | 9,403 | 4,165 | 13 / -12,623 | YES |
| lateqp95|nocarry | 413 | 14,986 | 4,102 | 3.7 | 5,959 | 9,027 | 3,940 | 12 / -12,073 | YES |
| late10_half|nocarry | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 13 / -12,623 | replay only |
| late15_half|nocarry | 434 | 15,879 | 3,989 | 4.0 | 6,173 | 9,706 | 4,262 | 13 / -11,481 | replay only |
| late30_half|nocarry | 434 | 15,332 | 3,894 | 3.9 | 5,742 | 9,590 | 4,150 | 13 / -11,163 | replay only |
| late45_half|nocarry | 434 | 14,840 | 4,082 | 3.6 | 5,253 | 9,587 | 3,962 | 13 / -10,641 | replay only |
| late60_half|nocarry | 434 | 14,348 | 3,897 | 3.7 | 5,137 | 9,211 | 3,811 | 13 / -10,343 | replay only |
| late90_half|nocarry | 434 | 14,456 | 3,005 | 4.8 | 6,110 | 8,347 | 3,398 | 13 / -8,244 | replay only |
| lateqp75_half|nocarry | 434 | 15,939 | 3,801 | 4.2 | 6,537 | 9,403 | 4,165 | 13 / -12,623 | replay only |
| lateqp90_half|nocarry | 434 | 15,789 | 3,952 | 4.0 | 6,387 | 9,403 | 4,165 | 13 / -12,623 | replay only |
| lateqp95_half|nocarry | 434 | 15,463 | 3,952 | 3.9 | 6,248 | 9,215 | 4,052 | 13 / -12,348 | replay only |

NY PM books never carry past 16:00 ET: the carry rows equal the baseline (0 carried trades); not repeated.


### IR_NP06: bell baseline 25,382 / DD 4,998 (5.1); 60-min exit 21,209 / 4,443 (4.8)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 1104 | 25,382 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 64 / -40,280 | YES |
| late10|nocarry | 1007 | 25,841 | 5,118 | 5.0 | 7,390 | 18,451 | 6,693 | 41 / -34,443 | YES |
| late15|nocarry | 966 | 25,640 | 5,268 | 4.9 | 7,131 | 18,509 | 6,543 | 35 / -32,014 | YES |
| late30|nocarry | 901 | 24,119 | 5,344 | 4.5 | 5,229 | 18,890 | 6,317 | 32 / -28,875 | YES |
| late45|nocarry | 838 | 21,209 | 5,419 | 3.9 | 3,928 | 17,281 | 5,866 | 29 / -27,275 | YES |
| late60|nocarry | 772 | 18,294 | 5,419 | 3.4 | 2,202 | 16,091 | 6,631 | 27 / -25,381 | YES |
| late90|nocarry | 620 | 11,979 | 5,613 | 2.1 | -1,327 | 13,306 | 5,052 | 21 / -20,722 | YES |
| lateqp75|nocarry | 1078 | 26,172 | 5,043 | 5.2 | 6,898 | 19,275 | 6,699 | 55 / -38,396 | YES |
| lateqp90|nocarry | 1019 | 26,743 | 5,043 | 5.3 | 7,691 | 19,052 | 6,768 | 41 / -34,443 | YES |
| lateqp95|nocarry | 965 | 25,164 | 5,268 | 4.8 | 6,656 | 18,509 | 6,543 | 36 / -32,339 | YES |
| late10_half|nocarry | 1104 | 25,611 | 5,043 | 5.1 | 6,720 | 18,891 | 6,666 | 64 / -37,362 | replay only |
| late15_half|nocarry | 1104 | 25,511 | 5,118 | 5.0 | 6,590 | 18,920 | 6,591 | 64 / -36,147 | replay only |
| late30_half|nocarry | 1104 | 24,750 | 5,156 | 4.8 | 5,639 | 19,111 | 6,478 | 64 / -34,577 | replay only |
| late45_half|nocarry | 1104 | 23,295 | 5,193 | 4.5 | 4,989 | 18,307 | 6,253 | 64 / -33,778 | replay only |
| late60_half|nocarry | 1104 | 21,838 | 5,193 | 4.2 | 4,126 | 17,712 | 6,635 | 64 / -32,830 | replay only |
| late90_half|nocarry | 1104 | 18,680 | 5,193 | 3.6 | 2,361 | 16,319 | 5,846 | 64 / -30,501 | replay only |
| lateqp75_half|nocarry | 1104 | 25,777 | 5,005 | 5.1 | 6,474 | 19,303 | 6,669 | 64 / -39,338 | replay only |
| lateqp90_half|nocarry | 1104 | 26,062 | 5,005 | 5.2 | 6,870 | 19,192 | 6,704 | 64 / -37,362 | replay only |
| lateqp95_half|nocarry | 1104 | 25,273 | 5,118 | 4.9 | 6,353 | 18,920 | 6,591 | 64 / -36,310 | replay only |

NY PM books never carry past 16:00 ET: the carry rows equal the baseline (0 carried trades); not repeated.


### IR_NY07: bell baseline 19,979 / DD 4,934 (4.0); 60-min exit 20,079 / 3,628 (5.5)

**No late entries** (hold to bell; "half" = half lots in the late window instead of no entry; q = expanding p75/p90/p95 of the book's own winners' time-to-target)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ |
|---|---|---|---|---|---|---|---|---|---|
| none|nocarry | 555 | 19,979 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 22 / -10,841 | YES |
| late10|nocarry | 520 | 19,688 | 5,039 | 3.9 | 2,417 | 17,271 | 7,743 | 12 / -9,253 | YES |
| late15|nocarry | 514 | 19,492 | 5,114 | 3.8 | 2,342 | 17,150 | 7,668 | 11 / -9,073 | YES |
| late30|nocarry | 479 | 19,552 | 5,490 | 3.6 | 2,714 | 16,837 | 7,217 | 7 / -6,684 | YES |
| late45|nocarry | 449 | 18,022 | 5,640 | 3.2 | 2,688 | 15,334 | 6,841 | 6 / -6,034 | YES |
| late60|nocarry | 413 | 18,171 | 5,581 | 3.3 | 4,265 | 13,906 | 6,165 | 4 / -3,329 | YES |
| late90|nocarry | 339 | 12,609 | 6,107 | 2.1 | 1,634 | 10,975 | 4,962 | 4 / -3,329 | YES |
| lateqp75|nocarry | 551 | 20,063 | 4,964 | 4.0 | 2,419 | 17,644 | 8,044 | 19 / -10,682 | YES |
| lateqp90|nocarry | 535 | 20,286 | 5,039 | 4.0 | 2,263 | 18,023 | 7,969 | 15 / -9,558 | YES |
| lateqp95|nocarry | 518 | 19,263 | 5,340 | 3.6 | 1,812 | 17,451 | 7,743 | 14 / -9,378 | YES |
| late10_half|nocarry | 555 | 19,833 | 4,986 | 4.0 | 2,426 | 17,408 | 7,893 | 22 / -10,047 | replay only |
| late15_half|nocarry | 555 | 19,736 | 5,024 | 3.9 | 2,388 | 17,347 | 7,856 | 22 / -9,957 | replay only |
| late30_half|nocarry | 555 | 19,765 | 5,212 | 3.8 | 2,574 | 17,191 | 7,630 | 22 / -8,763 | replay only |
| late45_half|nocarry | 555 | 19,000 | 5,287 | 3.6 | 2,561 | 16,439 | 7,442 | 22 / -8,438 | replay only |
| late60_half|nocarry | 555 | 19,075 | 5,257 | 3.6 | 3,350 | 15,725 | 7,104 | 22 / -7,085 | replay only |
| late90_half|nocarry | 555 | 16,294 | 5,520 | 3.0 | 2,034 | 14,260 | 6,503 | 22 / -7,085 | replay only |
| lateqp75_half|nocarry | 555 | 20,021 | 4,949 | 4.0 | 2,427 | 17,594 | 8,044 | 22 / -10,762 | replay only |
| lateqp90_half|nocarry | 555 | 20,132 | 4,986 | 4.0 | 2,349 | 17,784 | 8,006 | 22 / -10,200 | replay only |
| lateqp95_half|nocarry | 555 | 19,621 | 5,137 | 3.8 | 2,123 | 17,498 | 7,893 | 22 / -10,110 | replay only |

**Carry through the bell** (a unlimited to the next bell; b30/60/120 min past the bell; c25/c50 only when under water by less than 25/50 pt; d75/d100 stop tightened to 75/100 pt at the bell)

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| none|carry_a | 555 | 5,314 | 10,929 | 0.5 | -5,591 | 10,904 | 8,044 | 2 / -2,370 | 22 | 12 | 8 | 0 | 2 | -25,506 | -3,005 | YES |
| none|carry_b30 | 555 | 9,214 | 11,179 | 0.8 | -5,436 | 14,649 | 8,044 | 0 / 0 | 22 | 8 | 4 | 10 | 0 | -21,606 | -3,005 | replay only |
| none|carry_b60 | 555 | 10,914 | 9,129 | 1.2 | -2,986 | 13,899 | 8,044 | 0 / 0 | 22 | 8 | 4 | 10 | 0 | -19,906 | -3,005 | replay only |
| none|carry_b120 | 555 | 6,249 | 10,874 | 0.6 | -4,656 | 10,904 | 8,044 | 0 / 0 | 22 | 10 | 6 | 6 | 0 | -24,571 | -3,005 | replay only |
| none|carry_c25 | 555 | 6,964 | 10,252 | 0.7 | -5,556 | 12,519 | 8,044 | 8 / -9,509 | 15 | 9 | 5 | 0 | 1 | -15,503 | -3,005 | replay only |
| none|carry_c50 | 555 | 5,499 | 10,832 | 0.5 | -5,406 | 10,904 | 8,044 | 5 / -8,119 | 19 | 11 | 6 | 0 | 2 | -19,572 | -3,005 | replay only |
| none|carry_d75 | 555 | 12,329 | 9,914 | 1.2 | -3,076 | 15,404 | 8,044 | 3 / -5,700 | 20 | 10 | 9 | 0 | 1 | -14,007 | -1,505 | replay only |
| none|carry_d100 | 555 | 7,829 | 12,414 | 0.6 | -6,076 | 13,904 | 8,044 | 3 / -5,700 | 20 | 10 | 9 | 0 | 1 | -18,507 | -2,005 | replay only |

**Both (best four of 72 late x carry combinations by income / max(DD, $1,000))**

| rule | trades | income $ | max DD $ | income / max(DD, $1,000) | fold A $ | fold B $ | L6M $ | bell exits at a loss n / $ | carried | reached target | stopped (stop / tightened stop) | carry-limit exit | at next bell | carried trades net $ | worst carried $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| late10|carry_b60 | 520 | 18,828 | 7,729 | 2.4 | 802 | 18,026 | 7,743 | 0 / 0 | 12 | 3 | 2 | 7 | 0 | -10,113 | -3,005 | replay only |
| late15|carry_b60 | 514 | 18,992 | 7,804 | 2.4 | 727 | 18,265 | 7,668 | 0 / 0 | 11 | 3 | 2 | 6 | 0 | -9,573 | -3,005 | replay only |
| late30|carry_b60 | 479 | 19,882 | 8,180 | 2.4 | 3,044 | 16,837 | 7,217 | 0 / 0 | 7 | 1 | 1 | 5 | 0 | -6,354 | -3,005 | replay only |
| lateqp90|carry_b60 | 535 | 18,121 | 7,729 | 2.3 | -657 | 18,778 | 7,969 | 0 / 0 | 15 | 5 | 2 | 8 | 0 | -11,723 | -3,005 | replay only |


## D4 summary. Best rule per book (rule: fold A and fold B income both at or above the bell baseline, L6M >= 95%, income >= baseline, income / max(DD, $1,000) up at least 15%; "none passes" = neither helps)
| book | bell baseline: income / DD = ratio | best NO-LATE-ENTRY rule | best CARRY rule | best BOTH |
|---|---|---|---|---|
| IRR_NY09 | 35,563 / 3,005 = 11.8 | none passes | none passes | none passes |
| IRC_NY05 | 17,676 / 8,010 = 2.2 | none passes | none|carry_d75: 29,106 / 7,023 = 4.1 (A 13,818, B 15,288, L6M 8,576) | late10|carry_d75: 27,473 / 7,264 = 3.8 (A 8,183, B 19,290, L6M 8,583) |
| IRC_NY06 | 14,021 / 7,391 = 1.9 | late60|nocarry: 21,552 / 5,935 = 3.6 (A 13,833, B 7,720, L6M 4,961) | none|carry_a: 32,986 / 5,935 = 5.6 (A 21,168, B 11,818, L6M 5,327) | lateqp90|carry_a: 34,501 / 5,935 = 5.8 (A 22,895, B 11,606, L6M 5,101) |
| IRC_AS02 | 10,753 / 3,464 = 3.1 | none passes | none|carry_a: 12,368 / 3,015 = 4.1 (A 5,310, B 7,058, L6M 5,111) | lateqp90|carry_a: 13,247 / 3,015 = 4.4 (A 6,564, B 6,682, L6M 4,885) |
| IR_NY09 | 35,102 / 3,005 = 11.7 | none passes | none passes | none passes |
| IR_NY01 | 19,397 / 4,145 = 4.7 | none passes | none|carry_a: 31,092 / 3,005 = 10.3 (A 17,637, B 13,455, L6M 2,707) | lateqp75|carry_a: 31,017 / 3,005 = 10.3 (A 17,562, B 13,455, L6M 2,707) |
| IR_NY06 | 18,311 / 4,712 = 3.9 | late10|nocarry: 20,032 / 4,480 = 4.5 (A 9,421, B 10,611, L6M 2,826) | none|carry_c50: 25,391 / 4,633 = 5.5 (A 11,805, B 13,587, L6M 3,927) | late10|carry_b30: 25,772 / 4,650 = 5.5 (A 14,116, B 11,656, L6M 3,236) |
| IR_NY10 | 31,608 / 7,072 = 4.5 | none passes | none passes | none passes |
| IR_NY05 | 24,061 / 5,965 = 4.0 | none passes | none passes | lateqp75|carry_b60: 30,728 / 6,387 = 4.8 (A 13,638, B 17,090, L6M 9,185) |
| IR_AS04 | 10,889 / 6,431 = 1.7 | none passes | none passes | late60|carry_b120: 14,156 / 5,551 = 2.6 (A 4,900, B 9,256, L6M 3,198) |
| IR_AS02 | 14,388 / 3,138 = 4.6 | none passes | none|carry_b30: 17,878 / 2,883 = 6.2 (A 3,076, B 14,802, L6M 5,938) | late10|carry_b30: 18,098 / 2,883 = 6.3 (A 3,521, B 14,576, L6M 5,862) |
| IR_NP03 | 15,939 / 3,801 = 4.2 | none passes | n/a (NY PM never carries) | n/a |
| IR_NP06 | 25,382 / 4,998 = 5.1 | none passes | n/a (NY PM never carries) | n/a |
| IR_NY07 | 19,979 / 4,934 = 4.0 | none passes | none passes | none passes |

## D5. Cross-check against the IR2 scorer: 280 comparable rows, 279 agree to the cent (irm/IRM_xcheck2.csv); the exception is described in D0.

## D6. The mildest loss-side rule that does not hurt: relay key cutat (15 min, 0.5 R) on top of the final exit row of each book
| book | final exit row: income / DD = ratio | + cutat 15 min / -75 pt (0.5 R): income / DD = ratio | fold A $ (base -> rule) | fold B $ | L6M $ | largest loss | worst day | verdict |
|---|---|---|---|---|---|---|---|---|
| IR_NY09 | 35,102 / 3,005 = 11.7 | 35,252 / 3,005 = 11.7 | 19,575 -> 19,725 | 15,527 -> 15,527 | 4,735 -> 4,735 | -3,005 -> -3,005 | -2,930 -> -2,930 | does not hurt |
| IR_NY01 | 19,397 / 4,145 = 4.7 | 19,147 / 3,240 = 5.9 | 10,777 -> 10,777 | 8,620 -> 8,370 | 1,492 -> 2,397 | -3,005 -> -2,100 | -4,145 -> -3,240 | does not hurt |
| IR_NY06 | 21,691 / 4,307 = 5.0 | 19,932 / 4,864 = 4.1 | 10,265 -> 9,450 | 11,427 -> 10,482 | 3,502 -> 1,787 | -3,005 -> -2,735 | -2,930 -> -2,430 | HURTS (a fold or L6M falls > 3% or ratio -2%) |
| IR_NY10 | 31,608 / 7,072 = 4.5 | 31,483 / 7,072 = 4.5 | 19,018 -> 18,893 | 12,590 -> 12,590 | 6,308 -> 6,308 | -3,020 -> -3,020 | -3,005 -> -3,005 | does not hurt |
| IR_NY05 | 24,061 / 5,965 = 4.0 | 26,306 / 5,965 = 4.4 | 7,154 -> 8,004 | 16,907 -> 18,302 | 9,520 -> 10,915 | -3,005 -> -3,005 | -3,005 -> -3,005 | does not hurt |
| IR_AS04 | 10,889 / 6,431 = 1.7 | 10,534 / 6,861 = 1.5 | 4,518 -> 4,518 | 6,372 -> 6,017 | 3,045 -> 2,691 | -3,005 -> -3,005 | -4,250 -> -4,604 | HURTS (a fold or L6M falls > 3% or ratio -2%) |
| IR_AS02 | 14,388 / 3,138 = 4.6 | 14,388 / 3,138 = 4.6 | 2,096 -> 2,096 | 12,292 -> 12,292 | 4,843 -> 4,843 | -2,020 -> -2,020 | -2,020 -> -2,020 | does not hurt |
| IR_NP03 | 15,939 / 3,801 = 4.2 | 17,294 / 3,801 = 4.5 | 6,537 -> 7,892 | 9,403 -> 9,403 | 4,165 -> 4,165 | -3,005 -> -2,425 | -2,779 -> -2,425 | does not hurt |
| IR_NP06 | 25,382 / 4,998 = 5.1 | 22,247 / 5,039 = 4.4 | 6,050 -> 4,630 | 19,332 -> 17,617 | 6,639 -> 6,639 | -3,005 -> -3,005 | -2,930 -> -3,524 | HURTS (a fold or L6M falls > 3% or ratio -2%) |
| IR_NY07 | 20,079 / 3,628 = 5.5 | 13,334 / 4,815 = 2.8 | 2,535 -> 660 | 17,544 -> 12,674 | 8,044 -> 5,384 | -3,005 -> -2,670 | -3,005 -> -2,670 | HURTS (a fold or L6M falls > 3% or ratio -2%) |
| IRR_NY09 | 35,563 / 3,005 = 11.8 | 35,563 / 3,005 = 11.8 | 17,159 -> 17,159 | 18,403 -> 18,403 | 4,961 -> 4,961 | -3,005 -> -3,005 | -3,005 -> -3,005 | does not hurt |
| IRC_NY05 | 17,676 / 8,010 = 2.2 | 20,621 / 7,185 = 2.9 | 2,418 -> 4,018 | 15,258 -> 16,603 | 8,891 -> 10,236 | -3,010 -> -3,010 | -3,010 -> -3,005 | does not hurt |
| IRC_NY06 | 11,876 / 7,391 = 1.6 | 10,691 / 8,986 = 1.2 | 5,058 -> 6,313 | 6,818 -> 4,378 | 3,252 -> 1,657 | -3,005 -> -3,005 | -3,005 -> -3,005 | HURTS (a fold or L6M falls > 3% or ratio -2%) |
| IRC_AS02 | 10,753 / 3,464 = 3.1 | 9,183 / 3,908 = 2.3 | 4,975 -> 4,975 | 5,778 -> 4,208 | 4,631 -> 4,631 | -3,015 -> -3,015 | -2,940 -> -2,940 | HURTS (a fold or L6M falls > 3% or ratio -2%) |

## D7. Other mild rules picked on FOLD A ONLY (all single keys incl. the half-lot cut and the fixed pull rules; the pull bug below is fixed) and read on fold B and the last six months
| book | final exit row (bell or 60 min): income / DD = ratio | mildest loss-side rule picked on FOLD A only (does not lower fold-A income/DD by more than 2%, keeps >= 97% of fold-A income, and shortens the largest loss or the worst day on fold A; highest fold-A ratio) | fold A | fold B | last 6 months | verdict | tail, full period |
|---|---|---|---|---|---|---|---|
| IRC_AS02 | 10,753 / 3,464 = 3.1 | ts30m | fold A: 4,910 / 414 vs 4,975 / 760 | fold B: 5,103 / 3,015 = 1.7 vs 5,778 / 3,015 = 1.9 | L6M 4,411 vs 4,631 | FAILS on fold B / L6M | largest loss -3,015 -> -3,015, worst day -2,940 -> -2,940 |
| IRC_NY05 | 17,676 / 8,010 = 2.2 | tstep10m_25 | fold A: 6,564 / 4,365 vs 2,418 / 7,552 | fold B: 15,449 / 5,383 = 2.9 vs 15,258 / 6,005 = 2.5 | L6M 8,461 vs 8,891 | FAILS on fold B / L6M | largest loss -3,010 -> -2,255, worst day -3,010 -> -2,255 |
| IRC_NY06 | 11,876 / 7,391 = 1.6 | step_f50_g0pt | fold A: 5,385 / 1,727 vs 5,058 / 4,389 | fold B: 884 / 7,921 = 0.1 vs 6,818 / 7,391 = 0.9 | L6M 992 vs 3,252 | FAILS on fold B / L6M | largest loss -3,005 -> -3,005, worst day -3,005 -> -3,005 |
| IRR_NY09 | 35,563 / 3,005 = 11.8 | scr60_b15 | fold A: 18,514 / 2,310 vs 17,159 / 3,005 | fold B: 15,503 / 1,145 = 13.5 vs 18,403 / 1,145 = 16.1 | L6M 4,271 vs 4,961 | FAILS on fold B / L6M | largest loss -3,005 -> -1,580, worst day -3,005 -> -1,505 |
| IR_AS02 | 14,388 / 3,138 = 4.6 | imb5s_0.4 | fold A: 3,976 / 1,065 vs 2,096 / 3,138 | fold B: 7,797 / 1,740 = 4.5 vs 12,292 / 779 = 15.8 | L6M 4,768 vs 4,843 | FAILS on fold B / L6M | largest loss -2,020 -> -1,740, worst day -2,020 -> -1,740 |
| IR_AS04 | 10,889 / 6,431 = 1.7 | imb10s_0.3 | fold A: 4,473 / 849 vs 4,518 / 2,329 | fold B: 7,387 / 3,596 = 2.1 vs 6,372 / 6,431 = 1.0 | L6M 3,266 vs 3,045 | HOLDS on fold B and L6M | largest loss -3,005 -> -3,005, worst day -4,250 -> -2,930 |
| IR_NP03 | 15,939 / 3,801 = 4.2 | xs2_uw5 | fold A: 7,727 / 1,589 vs 6,537 / 3,801 | fold B: 3,798 / 2,754 = 1.4 vs 9,403 / 1,610 = 5.8 | L6M 3,165 vs 4,165 | FAILS on fold B / L6M | largest loss -3,005 -> -1,800, worst day -2,779 -> -1,800 |
| IR_NP06 | 25,382 / 4,998 = 5.1 | step_f25_g10pt | fold A: 7,766 / 2,227 vs 6,050 / 4,998 | fold B: 9,810 / 853 = 11.5 vs 19,332 / 3,324 = 5.8 | L6M 3,655 vs 6,639 | FAILS on fold B / L6M | largest loss -3,005 -> -715, worst day -2,930 -> -1,237 |
| IR_NY01 | 19,397 / 4,145 = 4.7 | tinst50 | fold A: 12,437 / 2,845 vs 10,777 / 2,950 | fold B: 9,365 / 4,145 = 2.3 vs 8,620 / 4,145 = 2.1 | L6M 1,822 vs 1,492 | HOLDS on fold B and L6M | largest loss -3,005 -> -3,005, worst day -4,145 -> -4,145 |
| IR_NY05 | 24,061 / 5,965 = 4.0 | tstep10m_25 | fold A: 8,700 / 5,395 vs 7,154 / 5,269 | fold B: 18,043 / 5,368 = 3.4 vs 16,907 / 5,965 = 2.8 | L6M 9,120 vs 9,520 | FAILS on fold B / L6M | largest loss -3,005 -> -2,255, worst day -3,005 -> -2,255 |
| IR_NY06 | 21,691 / 4,307 = 5.0 | stuck30m_best2 | fold A: 11,605 / 3,005 vs 10,265 / 3,167 | fold B: 11,662 / 4,067 = 2.9 vs 11,427 / 4,307 = 2.7 | L6M 4,237 vs 3,502 | HOLDS on fold B and L6M | largest loss -3,005 -> -3,005, worst day -2,930 -> -2,779 |
| IR_NY07 | 20,079 / 3,628 = 5.5 | pull_mkt_fix30m | fold A: 4,525 / 2,122 vs 2,535 / 3,628 | fold B: 12,169 / 3,005 = 4.0 vs 17,544 / 3,005 = 5.8 | L6M 6,684 vs 8,044 | FAILS on fold B / L6M | largest loss -3,005 -> -3,005, worst day -3,005 -> -3,005 |
| IR_NY09 | 35,102 / 3,005 = 11.7 | cut15m_75pt | fold A: 19,725 / 1,580 vs 19,575 / 1,685 | fold B: 15,527 / 3,005 = 5.2 vs 15,527 / 3,005 = 5.2 | L6M 4,735 vs 4,735 | HOLDS on fold B and L6M | largest loss -3,005 -> -3,005, worst day -2,930 -> -2,930 |
| IR_NY10 | 31,608 / 7,072 = 4.5 | cut15m_75pt | fold A: 18,893 / 3,923 vs 19,018 / 5,273 | fold B: 12,590 / 7,072 = 1.8 vs 12,590 / 7,072 = 1.8 | L6M 6,308 vs 6,308 | HOLDS on fold B and L6M | largest loss -3,020 -> -3,020, worst day -3,005 -> -3,005 |

## D8. CORRECTIONS (found while running this order)
- A second simulator bug (sentinel for "no pull time yet" was smaller than an epoch time in ns, so the winners'-time-to-target pull rules fired at the first second for the first ~30 winners of each book): fixed 05:02Z. Effect: the p75 / p90 / p95 pull rows of the first report and ADDENDUM C were too low in the first months; the fixed-minute pull rows were not affected. Corrected best pull row per book, each an in-sample best-of-about-60 LEAD, not a pick (income / DD, bell base; table in irm/IRM_base_singles.csv): IR_NY10 4.9 vs 4.5, IR_NY05 5.9 vs 4.0, IR_NP03 5.6 vs 4.2, IR_AS02 6.1 vs 4.6 (pull_scratch_p95), IR_NY07 5.7 vs 5.5, IR_AS04 3.3 vs 1.7 (pull_scratch_p75), IRR_NY09 16.2 vs 11.8 (pull_mkt_fix30m; pull_scratch_p95 is 13.6), IRC_NY05 3.6 vs 2.2; worse than baseline on IR_NY09, IR_NY01, IR_NP06. They give up income (IR_AS02 -35%, IR_NP03 -17%, IR_NY07 -15%) except IR_NY05 (+13%), and every fold-A-only pick containing a pull row still failed fold B (table D7: IR_NY07 pull_mkt_fix30m; the out-of-sample greedy and walk-forward re-runs on the fixed code gave the same picks as before). So the statement "pull rules lose on every book" in ADDENDUM C is withdrawn; "no pull rule is validated out of sample" stands.
- The fold-A-only out-of-sample search and the walk-forward were re-run on the fixed code: unchanged conclusions (9 of 10 books fail fold B; NP06 lead; walk-forward below the bare 60-minute row on 8 of 10).


---

# ADDENDUM E (12:40Z Sun 29 Nov): relay order 1226Z item 5 - protection for NY09's full stop, forward split

Labels: every number below is TICK-TAPE REPLAY (IRM, 150 ms, 1 lot, hold to the bell, run-merged IRR_NY09 and record-level IR_NY09) unless it says EXACT ENGINE (quoted from autopilot/IR_NY09_FORWARD.md, not run by IRM). Split by entry date (UTC, approximating ET + 7 h): EARLIER = 2023-04..2025-09, FORWARD = 2025-10..2026-10. Procedure: a rule is PICKED on EARLIER only (income >= 97% of the EARLIER base, income/DD not below the base, largest EARLIER loss shortened), then SCORED on FORWARD; it passes if FORWARD income stays >= 97% of base and no new full stop or deeper loss appears. Data: irm/IRM_ny09_fwd.csv (all ~250 rules, both books, both windows), code/irm/IRM_ny09_fwd.py. Trade-count check: the base rows and the trend 0.5 row agree with the IR2 scorer to the cent on trades, net and max DD (IRR_NY09 bell 611 trades 35,563 / 3,005; IRR_NY09 trend 0.5 587 trades 33,759 / 3,005; IR_NY09 bell 605 / 35,102 / 3,005; IR_NY09 trend 0.5 578 / 36,152 / 1,685); every other rule row (tstep, scr, cutat, stop) is replay only because the IR2 scorer has no such keys.

**IMPORTANT: the tick tape does not reproduce the exact engine's full stops.** EXACT ENGINE (IR_NY09_FORWARD.md, 2 lots, TL3_DX_NY_IRR_NY09_A): 6 full stops in 42 months, 2 of them forward (Oct 2025 -5,957, Feb 2026 -5,992); forward net +11,997, weekly DD -5,805. TICK TAPE, same signal file, 1 lot: ONE full stop in 42 months (EARLIER), ZERO forward (forward net +13,980 at 1 lot, DD 0). The two bases differ in which trades run away (different bars / entry fills), so the tick tape cannot score protection of the exact engine's forward full stops; it can only say whether a rule is free on the tick-tape trades. The real test is exact-engine rows by W-PLAN-AS (list at the end).

## E1. IRR_NY09 (run-merged), picked on EARLIER only, scored on FORWARD (tick tape; base = hold to bell)
| rule (all in the key file) | EARLIER income / DD / full stops / largest loss | FORWARD income / DD / full stops / largest loss | verdict |
|---|---|---|---|
| BASE (bell) | 21,583 / 3,005 / 1 / -3,005 | 13,980 / 0 / 0 / +75 | |
| tstep 15 min / 25% (stop moves 25% of its original distance toward entry every 15 min: entry after 60 min) | 21,463 / 2,255 / 0 / -2,255 | 13,980 / 0 / 0 / +75 | PASSES the split; cost over 42 months -$120 (35,443 vs 35,563), the one tick-tape full stop becomes -2,255 |
| scr 60 pt / back to -15 pt | 21,833 / 2,310 / 0 / -1,580 | 12,185 / 330 / 0 / -330 | passes EARLIER, FAILS forward (income -13%) |
| stop 120 pt | 22,183 / 2,405 / 1 / -2,405 | 11,500 / 2,405 / 1 / -2,405 | FAILS (a forward full stop appears; income -18%) |
| stop 90 pt | 22,558 / 2,535 / 2 / -1,805 | 12,090 / 1,815 / 1 / -1,815 | FAILS |
| spd 37.5 pt / 30 s | 21,353 / 2,430 / 0 / -2,430 | 7,905 / 2,495 / 0 / -2,495 | FAILS (income -43%) |
| cutat 15 min / -75 pt (my earlier "free" rule) | 21,583 / 3,005 / 1 / -3,005 | 13,980 / 0 / 0 / +75 | free but INERT on IRR_NY09: never fires (the full stop trade is not 75 pt under water at 15 min), so it protects nothing |
| trend 0.5 gate (in-sample lead; not picked on EARLIER: its EARLIER income is 93% of base) | 20,155 / 3,005 / 1 / -3,005 | 13,604 / 0 / 0 / +75 | NOT a pick: removes 24 signals, the tick-tape full stop stays in EARLIER; -$1,804 over 42 months |
| half-lot cut -5 pt / -49.5 pt (ordinary candidate rows) | 9,115 / 1,654 / 1 and 15,723 / 2,125 / 1 | 7,135 and 10,067 | FAIL (income -49% and -28% forward) |
| stuck 30 min (best < 0.5 pt, under water) | 19,833 / 1,333 / 0 / -1,275 | 13,295 / 610 / 0 / -610 | FAILS the 97% income screen on EARLIER (92%) |

## E2. IR_NY09 (record level; its tick-tape full stop is FORWARD, 1 trade -3,005)
Only ONE rule passes the EARLIER screen: cutat 15 min / -75 pt (EARLIER 25,554 / 1,580 vs base 25,404 / 1,685). FORWARD it changes nothing (9,698, DD 3,005, the one full stop stays). Trend 0.5 does remove that forward full stop (FORWARD 12,402, DD 300, 0 full stops, 170 trades vs 175) and is the best in-sample row, but it fails the picking rule (EARLIER income 23,750 = 93% of 25,404): it is an IN-SAMPLE lead, not a forward-validated rule. Over 42 months it is +$1,050 and DD 3,005 -> 1,685.

## E3. Answer
1. **No rule passes the forward split as a protection of NY09's full stop.** Of the rules that pass on EARLIER only, the ones that touch a full stop (stop 90 / 120, scr, spd) fail forward on income or reintroduce a full stop; cutat is free but never fires on the stops.
2. **Mildest rule with its cost, tick tape: tstep 15 min / 25% on IRR_NY09**: passes the split, cost -$120 over 42 months (-0.3%) at 1 lot, turns the one tick-tape full stop (-3,005) into -2,255, forward identical to base. It is NOT validated against the exact engine; on the exact engine its effect on the six full stops (-5,957 to -6,012 at 2 lots) is unknown because the exact-engine runaway trades differ.
3. **trend 0.5 stays an in-sample lead** (it removes the only record-level forward full stop but was not selectable on EARLIER data).
4. **Exact-engine rows to request from W-PLAN-AS (set TL3_DX_NY_IRR_NY09_A, 2 lots, forward split as in IR_NY09_FORWARD.md; first four are the answer):** (i) tstep [15 min, 25%]; (ii) tstep [10 min, 25%] (the relay value); (iii) cutat [15 min, 0.5 R]; (iv) trend 0.5 entry gate; (v) stop 120 pt; (vi) scr [60 pt, back -15 pt]. Score each on EARLIER and FORWARD months (income, weekly DD, full stops, largest loss); pick on EARLIER, read FORWARD. Until those rows exist the honest line for Josh is: no protection for NY09's full stop is validated; the mildest candidate costs about 0.3% of income on the tick tape.


---

# ADDENDUM F (14:50Z Sun 29 Nov): relay order 1447Z item 5 - standing search on the full-stop problem, new families, pick EARLIER / read FORWARD

**Label: TICK TAPE ONLY.** The relay asks for exact-engine pick-earlier / read-later; IRM cannot run the exact engine and the tick tape does not reproduce its full stops (IRR_NY09: 6 exact vs 1 tick tape). What this page is: a pre-screen of new rule families on the tick tape (1 lot, 150 ms, hold to bell; NY06 books on their 60-minute exit), split EARLIER 2023-04..2025-09 / FORWARD 2025-10..2026-10, plus exact definitions so W-PLAN-AS can run the exact rows. Books: IRR_NY09 and IR_NY09 (run-merged and record level), NY06 as IRC_NY06 / IR_NY06 (**the NY06-D events file IRX_N6D is not in the event directory** - the dol_350 books IRC_NY06 / IR_NY06 are the proxy), plus NY05 as a check. Code: code/irm/IRM_fullstop_search.py; data irm/IRM_fullstop_search.csv (20 rules x 6 books). Trade-count check: base rows agree with the IR2 scorer (xcheck2); the new rows are replay only (the scorer has no such keys).

## F1. Families tried (exact definitions)
- ENTRY, volatility: no entry when the 1-minute-bar ATR of the 30 minutes before the signal exceeds the book's own expanding p90 / p95 of that ATR over its earlier signals (vol_p90 / vol_p95; needs 30 earlier signals).
- ENTRY, adverse trend: no entry when the trade-direction price move over the last 30 minutes is below -k x ATR x sqrt(30), k = 0.5 / 1.0 / 1.5 (advtrend).
- ENTRY, stand-down: no entry after one full stop in the same session day (stand_day1) or the same ISO week (stand_week1, week of the ET trading day).
- STOP side: stop = m x ATR (1-minute ATR of the 30 minutes before the signal), clamped to 60-150 pt, m = 6 / 8 / 10 / 12 (atrstop). Stop moved beyond the adverse-excursion extreme: the recov key (recov10_b2 = 10 pt excursion recovering to within 2 pt, recov30_b7).
- EXIT side: loss-only pull at the p90 / p95 of the book's winners' time-to-target (exit at market only if under water at that moment, else one more window; loss_only_pull_p90 / p95); time-based stop tightening tstep (15 min, 25%); cutat 15 min / -75 pt; stop 120; trend 0.5 gate.
- Not available in IRM: "first bar's range" (no own bars on event books; the volatility filter above is the substitute).

## F2. Rules that pass BOTH the EARLIER pick (income >= 97% of base, income/DD not below base, the largest EARLIER loss shortened or fewer full stops) and the FORWARD read (income >= 97% of base, no new full stop, largest loss not deeper) - tick tape
| book | rule | picked on EARLIER (tick tape) | read on FORWARD (tick tape) |
|---|---|---|---|
| IRR_NY09 | tstep15m_25 | EARLIER 21,463 / DD 2,255 / full stops 0 (base 21,583 / 3,005 / 1) | FORWARD 13,980 / DD 0 / full stops 0 (base 13,980 / 0 / 0) |
| IR_NY09 | atrstop6 | EARLIER 26,244 / DD 1,295 / full stops 2 (base 25,404 / 1,685 / 0) | FORWARD 10,488 / DD 2,215 / full stops 1 (base 9,698 / 3,005 / 1) |
| IR_NY09 | cut15m_75 | EARLIER 25,554 / DD 1,580 / full stops 0 (base 25,404 / 1,685 / 0) | FORWARD 9,698 / DD 3,005 / full stops 1 (base 9,698 / 3,005 / 1) |
| IRC_NY05 | cut15m_75 | EARLIER 6,766 / DD 7,023 / full stops 2 (base 5,166 / 7,589 / 3) | FORWARD 13,856 / DD 4,598 / full stops 1 (base 12,511 / 4,598 / 2) |
| IR_NY05 | cut15m_75 | EARLIER 10,850 / DD 5,269 / full stops 2 (base 10,000 / 5,269 / 3) | FORWARD 15,456 / DD 4,468 / full stops 1 (base 14,061 / 4,468 / 2) |

## F3. Reading
1. **No new family passes on the main book IRR_NY09 (run-merged NY09).** Volatility filters (p90 / p95) lose 10-30% of income (p95 keeps the earlier full stop, p90 removes it at -18% EARLIER); adverse-trend and stand-down rules do not fire on the stop trade (identical rows); ATR stops collapse the stop into more stopped trades on every book (IRC_NY06 atrstop6: 13 stops EARLIER, income 7,723 -> 1,038; IRC_NY05: 25 stops) and only help IR_NY09 record level (atrstop6: EARLIER +3%, DD -23%, FORWARD +8%, largest loss -3,005 -> -2,215, but 2 earlier stops where base has 0: a lead, fails on every other book); loss-only pulls lose 25-74% of income on IRR_NY09. The only rule passing on IRR_NY09 remains tstep 15 min / 25% (ADDENDUM E).
2. NY06 (IRC_NY06 / IR_NY06 proxy): nothing passes forward except cutat (IR_NY06 not listed; IRC_NY06 cutat picked EARLIER, fails FORWARD). NY05: cutat passes on both versions.
3. **None of this is exact-engine evidence.** Mildest rule with cost, unchanged: tstep 15 min / 25% on IRR_NY09 (-$120 over 42 months, tick tape); cutat 15 min / -75 pt is free everywhere it does not hurt but does not touch the NY09 stop trade.
4. **Exact rows to run (W-PLAN-AS, sets TL3_DX_NY_IRR_NY09_A and the NY06 set; same split, pick on 2023-04..2025-09, read 2025-10..2026-10):** tstep [15 min, 25%]; cutat [15 min, 0.5 R]; stop 120; trend 0.5; atrstop6 (stop = 6 x 1-min ATR(30 min), 60-150 pt) on IR_NY09 / IRR_NY09 only; vol_p90 (entry filter) as the one entry-side row. IRM will read them as soon as they exist and add them to this page.
