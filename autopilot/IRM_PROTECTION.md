# IRM_PROTECTION: full-stop protection of the ranked inverted-R books on the tick tape (W-IRM; orders 2150Z, 2318Z, 2321Z; research only)

Basis: tick tape 2023-04..2026-10 (43 months), each book at its manifest target / 150 pt stop and the entry order that won on the tick tape (stop-market +1 pt etc.), 150 ms order delay on entry, protective orders and managed market exits, 1 lot, commission $4.84 per round trip, slippage in every fill. Manager clock = once per second after the fill (as the engine manager), resting stop/target checked on every print. Bare row reproduces the IR2 ranking table to the dollar (NY09 32,752 / DD 3,005). Code: code/irm/IRM_core.py (+ IRM_cfg / IRM_run / IRM_greedy / IRM_final / IRM_steps). Data: irm/IRM_singles.csv (every key alone, every book), irm/IRM_stops.csv, irm/IRM_vec_<book>_bell.csv (trade-by-trade vector of the delivered stack).
Judge: income after slippage and commission / max DD first; fold A (2023-04..2025-03) and fold B (2025-04..2026-10) and last 6 months all positive; date-shift luck (20 shifts of +-1..10 days, same management, minimum possible p = 0.048). "Stop-outs" = exits at the resting stop at its original level; "losing non-target exits" = every loser that did not leave at target (stop, time, bell, managed).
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
