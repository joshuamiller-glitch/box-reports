# IRM_PROTECTION: full-stop protection of the ranked inverted-R books on the tick tape (W-IRM; orders 2150Z, 2318Z, 2321Z; research only)

Basis: tick tape 2023-04..2026-10 (43 months), each book at its manifest target / 150 pt stop and the entry order that won on the tick tape (stop-market +1 pt etc.), 150 ms order delay on entry, protective orders and managed market exits, 1 lot, commission $4.84 per round trip, slippage in every fill. Manager clock = once per second after the fill (as the engine manager), resting stop/target checked on every print. Bare row reproduces the IR2 ranking table to the dollar (NY09 32,752 / DD 3,005). Code: code/irm/IRM_core.py (+ IRM_cfg / IRM_run / IRM_greedy / IRM_final / IRM_steps). Data: irm/IRM_singles.csv (every key alone, every book), irm/IRM_stops.csv, irm/IRM_vec_<book>_bell.csv (trade-by-trade vector of the delivered stack).
Judge: income after slippage and commission / max DD first; fold A (2023-04..2025-03) and fold B (2025-04..2026-10) and last 6 months all positive; date-shift luck (20 shifts of +-1..10 days, same management, minimum possible p = 0.048). "Stop-outs" = exits at the resting stop at its original level; "losing non-target exits" = every loser that did not leave at target (stop, time, bell, managed).
READ FIRST (honest limits): these books win 88-98% of trades at a 4-6 pt target, so each has only 14-110 losing exits in 42 months. Keys are picked among ~230 variants on those few losers: the pick is in-sample. The checks are (a) fold A-only pick tested on fold B, (b) the date-shift luck run on the picked stack, (c) the lift being the same sign on both folds. A pick is a LEAD, not proof. The hold-to-bell exit is a first-class baseline beside 60 min (coordinator note 00:00Z): the bell row is shown for every book.
Event books carry no own bar type, so "time-to-target in bars" is not defined for them; bar-book survivors follow in a later pass. The in-time rules use minutes (and fixed 2/5/10/15/30 min references).
Key mapping used below: part = relay key `part` (half the lots at market; needs >= 2 lots, live books run 2); cutat = relay key `cutat`; trend = entry-side trend gate (relay 1911Z "still to add"); tstop/TSP = time exit; others as IR_MANAGEMENT_KEYS.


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

