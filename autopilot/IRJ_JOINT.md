# IRJ_JOINT (W-IRJ) D8 joint test: current build and inverted-R books on one account

Written 23:36Z 28 Nov 2026 by agent IRJ. FIRST VERSION (bare IR books at their fold-A-free tick-tape brackets; IRM management stacks and IR2 final sleeve weights not yet in). Research only; nothing bought; no live system touched. Orders: DIRECTIVE_20261128_2326Z_D8_MIX_IR.md, 2318Z, 2321Z, 2308Z. Code: code/irj/IRJ_*.py (research only; derived data in server memory).

## ANSWER FIRST

1. **The build beats every IR book on income per drawdown by a wide margin, so IR helps only as an ADD-ON that diversifies; the out-of-sample gain is about +11% income at equal DD, not the in-sample +38%.** Build whole day: income $4,745,617, max DD -$112,255 (42 months, exact engine, p484). Best single IR book (IR_NY09, 1 lot): $32,752 on max DD -$2,930 = ratio 11.2; the build is 42. IR-ONLY at the build's DD needs roughly 245 lots in all (L2 pool) and, priced at size on the book, makes $2,421,061 (51% of the build's income) in sample.
2. **IN SAMPLE, joint weights at the build's own max DD (L2-capable books, fills at size):** income $6,525,719 (+38% on the build) at max DD -$112,255; or the build's income at max DD -$62,217 (55% of the build's DD). This is the optimiser's best case on data it was fitted on: treat as an upper bound.
3. **OUT OF SAMPLE (walk-forward, trailing 12 months picks, next quarter, 2024-04..2026-10, same 11 quarters for the build):** the per-book optimiser OVERFITS: at lots up to 80 per book the out-of-sample max DD is 2.5x the budget (see section 6). The robust form is the current build at 100% plus an EQUAL-LOT IR sleeve (same lots in each IR book, lots picked on the trailing year to a DD budget): build alone $3,951,336 / max DD -$112,255; with the sleeve (budget 1.0x build DD) $4,385,853 / -$111,594 = **+11% income at equal DD** (L2 books); budget 1.25x: $5,266,391 / -$127,913. With the L3 books added: $4,280,293 / -$122,854 (no better out of sample). IR-only the same way: $1,094,358 / DD -$58,913.
4. **Correlation of daily P&L, build vs bare IR books: -0.01 to 0.07 (every book); build vs the IR2 NY AM sleeve 0.13, all-session sleeve 0.11 (60-min exit).** The IR family loses on its own days, not on the build's: on the build's 20 worst days the IR2 all-session sleeve made $12,211 (60-min) / $30,148 (bell) against the build's -$768,251; positive on 14 / 15 of the 20. In the build's 10 deepest drawdowns (start to trough) the joint mix's IR part made $133,247 against the build's -$891,601 (positive in 7 of 10; section 8) = 15% offset, the opposite sign to the five-book stand-in sleeve of IR5 (-18%). That is the whole case for the mix.
5. **FILLS AT SIZE are the limit, not the signal.** Total income peaks at: IR_NY09 60 lots, NY10 40, NY01 30, NY07 30, NY06 20, NY05 20, NP03 30, NP06 15, London LO02 8 / LO05 10 / LO07 5 / LO04 8. The Asia limit / stop-limit books look unlimited (AS04, AS02 still rising at 80 lots) only because queue position and partial fills of passive entries are NOT modelled; do not size them past 5-10 lots on this evidence. The 245 IR lots that the IR-only mix needs to reach the build's DD are mostly NY AM books past their sweet spot, so the IR-only line is an upper bound (section 4).
6. **L2-only versus L3 books (IRL2_L2_ONLY.md: only IR_NY10, IR_NY07 and IR_LO04 need the order-message clock as built):** in sample at the build's DD the L3 books add $280,997 income to the joint mix ($6,806,716 vs $6,525,719) and $549,397 to IR-only; out of sample (equal-lot sleeve) they add nothing ($4,280,293 vs $4,385,853). One number for a live order-by-order feed: **in sample about $280,997 of income over 42 months at equal DD, out of sample about zero (-$105,559, within noise)**. The L2-only clock versions of those three are being re-scored by IRL2; this page reruns when they land.

## 1. Basis and what is and is not modelled

- Build: exact engine daily P&L (p484: gross - $4.84 x lots, trading date = ET exit + 7 h) of the final-draft rows TL3_DX_NY_V40C_C, _NP_V40C_C, AS_R6_BUILD_ONE, LO_R6_Cpl60k50_Mtr50_Zg75a50; it reproduces SUNDAY_BUILD_KEYS_FINAL ($4,745,617). 42 months, Nov 2025 absent in the engine (zero days). Each of the 12 current books (NY MF1/2/4/5, NP MF2/3, AS MF1/2/3, LO MF1/2/3) is one weight 0..1 = fraction of its live lot table. Build slippage: inside the engine fill model, not a separate column (n/a).
- IR books: per-trade records of IR2_trades_ev_150.pkl (tick-tape fills, 150 ms order delay, best entry order per book, manifest target / 150 pt stop, **60-minute exit**), after slippage and $4.84 commission, 1 lot. These differ a little from the 0 ms table of IR2_FASTBARS (IR_NY09 $32,752 here vs $29,837). **Hold-to-bell** (IR2_rank_ev_bell.pkl) is carried as a second column set (section 9) until Josh picks one (QUESTIONS_FOR_JOSH.md).
- Day-level equity only (daily closes): intra-day drawdown and overlap inside a day are not in the DD numbers; peak simultaneous open lots is measured on entry/exit times.
- L2 pool (L2-capable): NY09, NY01, NY06, NY05, NP03, NP06, AS04, AS02 (ranked list) plus London LO02, LO05, LO07 (extra: the ranked list has no London book; labelled extra). L3 pool adds NY10, NY07, LO04 (message-clock bars as built). NY01 stands for NY01-04, AS04 for AS04/05, NP03 for NP03/04 (identical trades).
- Optimiser: exact linear programme (max income s.t. max DD of the daily equity <= budget; drawdown is convex in the weights, income linear) over 12 current-book weights and the IR lots; no layer frozen first. At size the IR lots are piecewise (0-1, 1-2, 2-3, 3-5, 5-8, ... 60-80 lots) with the marginal P&L re-priced on the tape (section 4); cheap segments filled first (checked, 0 violations on the day-level rows).
- NOT modelled: market impact beyond the visible 10 levels (assumed one extra tick per further level at average visible size), queue position and partial fills of limit targets (assumed filled whenever the 1-lot rule fills), the depth taken by the other IR books in the same second, margin $.

## 2. The build: max DD per session and whole day (exact engine daily series)

| scope | income | max DD | worst day | worst week | time under water | months neg | L1M | L3M | L6M | fold A | fold B | DD fold A | DD fold B |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | $1,066,353 | -$51,117 | -$17,616 | -$36,512 | 81% | 10/42 | $60,471 | $78,826 | $442,923 | $280,699 | $785,654 | -$51,117 | -$51,104 |
| London | $486,600 | -$107,869 | -$42,397 | -$76,503 | 85% | 12/42 | $70,796 | $149,084 | $213,853 | $178,853 | $307,747 | -$83,442 | -$77,254 |
| NY AM | $2,338,192 | -$124,011 | -$45,998 | -$70,496 | 81% | 10/42 | $28,356 | $232,825 | $840,514 | $1,011,718 | $1,326,474 | -$124,011 | -$120,672 |
| NY PM | $854,472 | -$59,225 | -$28,640 | -$32,738 | 73% | 9/42 | $69,823 | $145,814 | $195,869 | $494,134 | $360,338 | -$38,450 | -$59,225 |
| whole day | $4,745,617 | -$112,255 | -$64,631 | -$72,317 | 67% | 5/42 | $229,445 | $606,549 | $1,693,159 | $1,965,405 | $2,780,212 | -$97,525 | -$112,255 |

Whole day max DD $112,255 matches IR5 / IR2. Per-session DDs are each session on its own peak (they do not sum to the whole-day figure).

## 3. Bare IR books, 1 lot, 2023-04..2026-10 (60-minute exit, 150 ms, tick tape)

| book | sess | income after slippage | slippage | max DD | income/DD | full stops/100 | trades | fold A | fold B | L6M | L3M | worst day | worst week | months neg | corr to build daily | feed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | NY | $32,752 | $2,785 | -$2,930 | 11.2 | 0.2 | 605 | $17,325 | $15,427 | $4,735 | $2,631 | -$2,930 | -$2,779 | 5/42 | -0.006 | L2 |
| IR_NY01 | NY | $17,692 | $1,560 | -$4,145 | 4.3 | 0.2 | 482 | $9,502 | $8,190 | $1,492 | $2,405 | -$4,145 | -$3,994 | 8/42 | 0.031 | L2 |
| IR_NY06 | NY | $21,691 | $2,570 | -$4,157 | 5.2 | 0.3 | 884 | $10,265 | $11,427 | $3,502 | $169 | -$2,930 | -$3,249 | 8/42 | 0.037 | L2 |
| IR_NY10 | NY | $28,843 | $2,225 | -$7,072 | 4.1 | 0.8 | 707 | $15,923 | $12,920 | $6,308 | $1,828 | -$3,005 | -$2,890 | 10/42 | 0.056 | L3 as built |
| IR_NY05 | NY | $22,576 | $2,770 | -$5,845 | 3.9 | 0.4 | 975 | $3,914 | $18,662 | $11,230 | $6,247 | -$3,005 | -$3,249 | 15/42 | 0.042 | L2 |
| IR_AS04 | AS | $5,885 | $1,825 | -$5,523 | 1.1 | 0.2 | 469 | $1,308 | $4,577 | -$524 | -$940 | -$2,930 | -$2,779 | 13/42 | 0.016 | L2 |
| IR_AS02 | AS | $7,793 | $55 | -$1,921 | 4.1 | 0.0 | 333 | $526 | $7,267 | $3,313 | $306 | -$1,160 | -$1,090 | 13/42 | 0.070 | L2 |
| IR_NP03 | NP | $13,974 | $3,085 | -$3,299 | 4.2 | 0.2 | 434 | $4,992 | $8,983 | $4,165 | $2,061 | -$2,779 | -$2,779 | 8/42 | 0.013 | L2 |
| IR_NP06 | NP | $21,209 | $3,780 | -$4,368 | 4.9 | 0.1 | 1120 | $5,346 | $15,863 | $5,924 | $3,404 | -$2,930 | -$3,158 | 11/42 | 0.074 | L2 |
| IR_NY07 | NY | $20,079 | $2,070 | -$3,628 | 5.5 | 0.2 | 556 | $2,535 | $17,544 | $8,044 | $5,562 | -$3,005 | -$2,704 | 9/42 | 0.039 | L3 as built |
| IR_LO02 | LO | $13,569 | $3,680 | -$4,027 | 3.4 | 0.1 | 775 | $2,302 | $11,267 | $6,727 | $3,337 | -$2,930 | -$2,178 | 10/42 | 0.034 | L2 |
| IR_LO05 | LO | $13,245 | $3,185 | -$4,732 | 2.8 | 0.0 | 628 | $3,151 | $10,094 | $5,526 | $3,457 | -$1,730 | -$2,770 | 16/42 | 0.031 | L2 |
| IR_LO07 | LO | $19,317 | $9,685 | -$10,499 | 1.8 | 0.0 | 2011 | -$5,248 | $24,564 | $9,718 | $3,251 | -$2,779 | -$3,032 | 18/42 | 0.041 | L2 |
| IR_LO04 | LO | $5,997 | $1,615 | -$5,809 | 1.0 | 0.2 | 452 | $1,771 | $4,226 | $4,226 | $2,598 | -$2,935 | -$2,860 | 16/42 | 0.045 | L3 as built |

Ranking on income/DD at 1 lot: NY09 11.2, NY07 5.5, NY06 5.2, NP06 4.9, NY01 4.3, NP03 4.2, NY10 4.1, AS02 4.1, NY05 3.9, AS04 1.1 (matches IR2 R1 apart from small rounding). Build whole day: 42.

## 4. Fills at size: where each IR book stops scaling

Method: every sweeping leg (market / stop-market entry, full stop, time exit) of every tick-tape trade is walked through the 10-level book (100 ms snapshots, hist replica) at the leg's fill time with k lots; extra cost per lot = vwap of k lots minus the touch. Target legs are limit orders: no sweep cost, fill assumed whenever the 1-lot rule fills (optimistic at size). Income at k lots = k x (1-lot net - extra cost per lot). Columns: total income at k lots (3-year, $), then k at the peak of the total, k where the per-lot net has halved, per-lot net at 10 lots as % of 1 lot.

| book | entry | 1 lot | 5 lots | 10 lots | 20 lots | 40 lots | 80 lots | lots at peak total | lots where per-lot net halves | per-lot net at 10 lots |
|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | stpmkt | $32,752 | $154,759 | $289,718 | $505,519 | $755,794 | $551,593 | 60 | 60 | 88% |
| IR_NY01 | stpmkt | $17,692 | $81,291 | $148,241 | $242,297 | $286,649 | -$193,744 | 30 | 40 | 84% |
| IR_NY06 | mkt | $21,691 | $95,137 | $160,939 | $214,475 | $47,577 | -$1,352,336 | 20 | 20 | 74% |
| IR_NY10 | stpmkt | $28,843 | $133,466 | $244,491 | $405,868 | $510,738 | -$128,387 | 40 | 40 | 85% |
| IR_NY05 | mkt | $22,576 | $99,245 | $169,335 | $228,433 | $56,700 | -$1,386,187 | 20 | 30 | 75% |
| IR_AS04 | stplim2 | $5,885 | $28,305 | $54,450 | $100,903 | $174,556 | $241,032 | 80 | >80 | 93% |
| IR_AS02 | lim0 | $7,793 | $38,071 | $74,593 | $143,270 | $265,823 | $448,015 | 80 | >80 | 96% |
| IR_NP03 | stpmkt | $13,974 | $64,322 | $115,559 | $178,424 | $174,758 | -$305,805 | 30 | 30 | 83% |
| IR_NP06 | stpmkt | $21,209 | $90,561 | $145,872 | $161,606 | -$136,817 | -$1,981,060 | 15 | 20 | 69% |
| IR_LO02 | stpmkt | $13,569 | $48,605 | $57,940 | -$29,507 | -$573,656 | -$3,147,856 | 8 | 10 | 43% |
| IR_LO05 | stpmkt | $13,245 | $50,537 | $68,600 | $17,703 | -$383,437 | -$2,387,401 | 10 | 15 | 52% |
| IR_LO07 | stpmkt | $19,317 | $45,299 | -$14,212 | -$417,670 | -$2,202,184 | -$9,691,579 | 5 | 5 | -7% |
| IR_NY07 | stpmkt | $20,079 | $91,530 | $164,670 | $261,258 | $277,848 | -$401,813 | 30 | 30 | 82% |
| IR_LO04 | mkt | $5,997 | $18,647 | $14,638 | -$53,933 | -$404,131 | -$1,978,653 | 8 | 8 | 24% |

Reading: the deep NY AM books keep most of their edge to 20-40 lots (IR_NY09 peaks near 60); London and the market-entry NY PM book (NP06) lose it by 10-20 lots because their entries and stops sweep the thin book. Asia books look best (limit / stop-limit entry, few sweeping legs) but only because passive-entry queue and partial fills are not modelled at size, and they are small. These are optimistic: the 100 ms snapshot is the book at the fill instant, not after a stop run has drained it, and a 40-lot market order moves the market against the fill beyond the 10 visible levels in ways the tape cannot show.

## 5. The line between: in-sample joint search at EQUAL max DD (the build's DD), fills at size, lots 0..80 per IR book, current books 0..100%

Per scope, L2-capable pool first (feed question answered by IRL2: 37 of 40 books need no order messages), then with L3 books. CURRENT = the build at 100%. IR ONLY = current books 0. JOINT = both free. MOSTLY IR = IR >= 80% of income. HALF IR >= 50%. MOSTLY CUR = IR <= 20%. EQINC = minimum DD at the build's income. Slippage column = IR legs only (tick-tape slippage plus the extra book-walk cost at size); the build's slippage is inside its engine fills.

### Pool L2 (L2-capable books only)

| scope | mix | current books trimmed to | IR lots by book | income after slippage | of which IR | IR slippage (own column) | max DD | worst day | worst week | time under water | months neg | L1M | L3M | L6M | fold A | fold B | peak open lots | corr cur/IR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| whole day | CURRENT | all 100% | - | $4,745,617 | $0 | $0 | -$112,255 | -$64,631 | -$72,317 | 67% | 5/42 | $229,445 | $606,549 | $1,693,159 | $1,965,405 | $2,780,212 | 21 | - |
| whole day | IR ONLY | all 0% | NY09 35, NY01 27, NY06 16, NY05 10, NP03 20, NP06 15, AS04 34, AS02 65, LO02 8, LO05 10, LO07 5 | $2,421,061 | $2,421,061 | $1,914,354 | -$112,255 | -$112,255 | -$91,194 | 70% | 10/42 | $199,781 | $256,578 | $628,466 | $717,348 | $1,703,713 | 99 | nan |
| whole day | JOINT | LO-MF1 66% | NY09 30, NY01 25, NY06 20, NY05 9, NP03 20, NP06 15, AS04 5, AS02 9, LO02 10, LO05 11, LO07 1 | $6,525,719 | $1,885,793 | $1,573,528 | -$112,255 | -$112,255 | -$71,131 | 61% | 6/42 | $372,928 | $832,885 | $2,087,980 | $2,663,317 | $3,862,401 | 75 | 0.07 |
| whole day | JOINT EQINC | AS-MF1 80%, LO-MF1 12%, LO-MF2 40%, LO-MF3 19%, NP-MF3 69%, NY-MF1 75%, NY-MF2 90%, NY-MF4 82%, NY-MF5 75% | NY09 15, NY01 13, NY06 8, NP03 8, NP06 10, LO02 10, LO05 9, LO07 1 | $4,745,617 | $1,109,756 | $595,958 | -$62,217 | -$62,217 | -$52,698 | 63% | 5/42 | $239,891 | $584,468 | $1,539,716 | $1,950,066 | $2,795,551 | 44 | 0.08 |
| whole day | MOSTLY IR | AS-MF1 0%, AS-MF2 0%, AS-MF3 14%, LO-MF1 10%, LO-MF2 61%, LO-MF3 0%, NP-MF2 0%, NP-MF3 17%, NY-MF1 8%, NY-MF2 0%, NY-MF4 55%, NY-MF5 0% | NY09 40, NY01 27, NY06 19, NY05 11, NP03 20, NP06 15, AS04 35, AS02 80, LO02 6, LO05 8, LO07 4 | $3,164,283 | $2,531,427 | $2,093,745 | -$112,255 | -$112,255 | -$97,473 | 69% | 8/42 | $246,914 | $337,542 | $933,664 | $1,017,322 | $2,146,962 | 116 | -0.01 |
| whole day | HALF IR | AS-MF1 76%, AS-MF2 47%, LO-MF1 0%, LO-MF3 0%, NP-MF3 54%, NY-MF1 26%, NY-MF2 2%, NY-MF4 99%, NY-MF5 0% | NY09 40, NY01 26, NY06 20, NY05 12, NP03 20, NP06 15, AS04 32, AS02 74, LO02 8, LO05 10, LO07 3 | $5,014,117 | $2,507,058 | $2,102,532 | -$112,255 | -$112,255 | -$95,188 | 63% | 6/42 | $361,615 | $579,449 | $1,607,590 | $1,772,169 | $3,241,948 | 116 | 0.04 |
| whole day | MOSTLY CUR | all 100% | NY09 1, NY01 25, NY06 10, NY05 1, NP03 18, NP06 20, AS04 4, AS02 43, LO02 20, LO05 12, LO07 5 | $5,932,021 | $1,186,404 | $1,438,332 | -$112,255 | -$112,254 | -$112,254 | 66% | 5/42 | $365,894 | $810,287 | $2,116,097 | $2,147,687 | $3,784,334 | 62 | 0.11 |
| NY AM | CURRENT | all 100% | - | $2,338,192 | $0 | $0 | -$124,011 | -$45,998 | -$70,496 | 81% | 10/42 | $28,356 | $232,825 | $840,514 | $1,011,718 | $1,326,474 | 21 | - |
| NY AM | IR ONLY | all 0% | NY09 41, NY01 30, NY06 20, NY05 20 | $1,487,292 | $1,487,292 | $1,539,676 | -$124,011 | -$123,336 | -$109,845 | 69% | 13/42 | $116,508 | $207,565 | $295,475 | $720,282 | $767,009 | 81 | nan |
| NY AM | JOINT | NY-MF2 95% | NY09 30, NY01 25, NY06 13, NY05 11 | $3,611,451 | $1,287,472 | $843,734 | -$124,011 | -$110,301 | -$76,297 | 73% | 6/42 | $112,103 | $387,065 | $1,056,663 | $1,646,219 | $1,965,232 | 75 | 0.03 |
| NY AM | JOINT EQINC | NY-MF1 36%, NY-MF2 64%, NY-MF4 66% | NY09 19, NY01 14, NY06 11, NY05 10 | $2,338,192 | $1,006,143 | $434,688 | -$64,104 | -$60,091 | -$51,887 | 69% | 6/42 | $95,954 | $268,311 | $682,067 | $1,071,433 | $1,266,759 | 47 | 0.02 |
| NY AM | MOSTLY IR | NY-MF1 19%, NY-MF2 35%, NY-MF4 11%, NY-MF5 0% | NY09 43, NY01 30, NY06 20, NY05 20 | $1,861,094 | $1,488,875 | $1,596,154 | -$124,011 | -$124,011 | -$116,871 | 69% | 12/42 | $114,291 | $247,675 | $435,556 | $897,950 | $963,144 | 85 | 0.04 |
| NY AM | HALF IR | NY-MF1 62%, NY-MF2 86%, NY-MF4 36% | NY09 40, NY01 30, NY06 20, NY05 20 | $2,968,880 | $1,484,440 | $1,497,911 | -$124,011 | -$124,011 | -$106,826 | 71% | 10/42 | $124,883 | $336,045 | $782,381 | $1,363,843 | $1,605,037 | 89 | 0.04 |
| NY AM | MOSTLY CUR | all 100% | NY09 15, NY01 3, NY06 6, NY05 1 | $2,922,740 | $584,548 | $171,413 | -$113,615 | -$43,549 | -$62,831 | 76% | 7/42 | $54,130 | $278,423 | $928,321 | $1,319,699 | $1,603,041 | 42 | 0.01 |
| NY PM | CURRENT | all 100% | - | $854,472 | $0 | $0 | -$59,225 | -$28,640 | -$32,738 | 73% | 9/42 | $69,823 | $145,814 | $195,869 | $494,134 | $360,338 | 12 | - |
| NY PM | IR ONLY | all 0% | NP03 16, NP06 12 | $317,831 | $317,831 | $268,534 | -$59,225 | -$46,354 | -$55,725 | 72% | 12/42 | $25,306 | $61,959 | $104,488 | $65,938 | $251,893 | 29 | nan |
| NY PM | JOINT | all 100% | NP03 21, NP06 2 | $1,077,781 | $223,309 | $188,015 | -$59,225 | -$59,071 | -$43,037 | 70% | 8/42 | $89,977 | $187,200 | $264,023 | $558,776 | $519,005 | 33 | 0.03 |
| NY PM | JOINT EQINC | NP-MF2 66% | NP03 15 | $854,472 | $151,229 | $98,836 | -$42,044 | -$41,890 | -$27,030 | 71% | 7/42 | $66,484 | $132,605 | $201,337 | $458,818 | $395,654 | 25 | 0.03 |
| NY PM | MOSTLY IR | NP-MF2 18%, NP-MF3 0% | NP03 17, NP06 12 | $399,548 | $319,638 | $269,622 | -$59,225 | -$47,541 | -$55,237 | 72% | 11/42 | $34,153 | $82,732 | $126,297 | $112,010 | $287,537 | 30 | 0.04 |
| NY PM | HALF IR | NP-MF2 62%, NP-MF3 12% | NP03 19, NP06 11 | $647,833 | $323,917 | $275,107 | -$59,225 | -$50,205 | -$52,822 | 72% | 8/42 | $58,405 | $137,454 | $188,791 | $253,132 | $394,701 | 34 | 0.04 |
| NY PM | MOSTLY CUR | all 100% | NP03 21, NP06 2 | $1,068,090 | $213,618 | $187,551 | -$59,225 | -$59,071 | -$43,030 | 71% | 8/42 | $89,671 | $186,364 | $261,944 | $554,268 | $513,822 | 33 | 0.03 |
| Asia | CURRENT | all 100% | - | $1,066,353 | $0 | $0 | -$51,117 | -$17,616 | -$36,512 | 81% | 10/42 | $60,471 | $78,826 | $442,923 | $280,699 | $785,654 | 18 | - |
| Asia | IR ONLY | all 0% | AS04 8, AS02 21 | $195,803 | $195,803 | $32,743 | -$51,117 | -$25,500 | -$22,929 | 78% | 13/42 | $19,451 | -$3,389 | $63,734 | $12,290 | $183,513 | 29 | nan |
| Asia | JOINT | all 100% | AS04 6, AS02 10 | $1,175,816 | $109,464 | $16,194 | -$51,117 | -$21,578 | -$34,429 | 79% | 9/42 | $70,516 | $75,875 | $473,329 | $291,014 | $884,803 | 31 | 0.09 |
| Asia | JOINT EQINC | AS-MF1 97%, AS-MF2 78%, AS-MF3 87% | AS04 6, AS02 11 | $1,066,353 | $115,708 | $17,755 | -$44,809 | -$22,497 | -$30,841 | 79% | 8/42 | $60,517 | $59,235 | $427,233 | $267,132 | $799,221 | 30 | 0.09 |
| Asia | MOSTLY IR | AS-MF1 13%, AS-MF2 0%, AS-MF3 0% | AS04 14, AS02 19 | $264,970 | $211,976 | $47,714 | -$51,117 | -$41,844 | -$38,040 | 81% | 12/42 | $18,334 | -$11,437 | $79,142 | $39,073 | $225,897 | 34 | 0.01 |
| Asia | HALF IR | AS-MF1 51%, AS-MF2 3%, AS-MF3 2% | AS04 8, AS02 25 | $443,464 | $221,732 | $38,378 | -$51,117 | -$29,758 | -$31,524 | 81% | 9/42 | $21,157 | -$4,372 | $188,212 | $94,655 | $348,808 | 36 | 0.03 |
| Asia | MOSTLY CUR | all 100% | AS04 6, AS02 10 | $1,175,816 | $109,464 | $16,194 | -$51,117 | -$21,578 | -$34,429 | 79% | 9/42 | $70,516 | $75,875 | $473,329 | $291,014 | $884,803 | 31 | 0.09 |
| London | CURRENT | all 100% | - | $486,600 | $0 | $0 | -$107,869 | -$42,397 | -$76,503 | 85% | 12/42 | $70,796 | $149,084 | $213,853 | $178,853 | $307,747 | 11 | - |
| London | IR ONLY | all 0% | LO02 8, LO05 10, LO07 5 | $172,368 | $172,368 | $266,928 | -$107,869 | -$22,686 | -$27,490 | 90% | 15/42 | $25,218 | $58,288 | $115,268 | -$34,757 | $207,125 | 23 | nan |
| London | JOINT | all 100% | LO02 8, LO05 9, LO07 3 | $652,682 | $166,082 | $200,157 | -$107,869 | -$38,091 | -$72,826 | 85% | 13/42 | $97,115 | $202,270 | $314,988 | $166,424 | $486,258 | 31 | 0.03 |
| London | JOINT EQINC | LO-MF1 75%, LO-MF2 50%, LO-MF3 86% | LO02 5, LO05 4, LO07 2 | $486,600 | $119,831 | $78,903 | -$69,053 | -$29,259 | -$56,296 | 85% | 12/42 | $72,285 | $146,658 | $219,784 | $141,546 | $345,054 | 19 | 0.03 |
| London | MOSTLY IR | LO-MF1 6%, LO-MF2 45%, LO-MF3 0% | LO02 8, LO05 10, LO07 5 | $216,138 | $172,911 | $274,395 | -$103,239 | -$22,317 | -$29,733 | 89% | 13/42 | $25,424 | $67,260 | $139,668 | -$27,795 | $243,933 | 24 | 0.02 |
| London | HALF IR | LO-MF1 39%, LO-MF3 0% | LO02 8, LO05 10, LO07 5 | $345,821 | $172,911 | $274,395 | -$87,108 | -$23,675 | -$44,814 | 88% | 14/42 | $35,405 | $105,181 | $206,434 | $8,382 | $337,439 | 27 | 0.02 |
| London | MOSTLY CUR | all 100% | LO02 4, LO05 5, LO07 7 | $608,250 | $121,650 | $211,548 | -$107,869 | -$46,301 | -$74,402 | 85% | 11/42 | $76,036 | $185,304 | $301,598 | $123,088 | $485,162 | 26 | 0.05 |

### Pool L3 (L2 books plus IR_NY10, IR_NY07, IR_LO04)

| scope | mix | current books trimmed to | IR lots by book | income after slippage | of which IR | IR slippage (own column) | max DD | worst day | worst week | time under water | months neg | L1M | L3M | L6M | fold A | fold B | peak open lots | corr cur/IR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| whole day | CURRENT | all 100% | - | $4,745,617 | $0 | $0 | -$112,255 | -$64,631 | -$72,317 | 67% | 5/42 | $229,445 | $606,549 | $1,693,159 | $1,965,405 | $2,780,212 | 21 | - |
| whole day | IR ONLY | all 0% | NY09 33, NY01 28, NY06 15, NY05 11, NP03 20, NP06 12, AS04 11, AS02 73, LO02 5, LO05 10, LO07 3, NY10 15, NY07 30, LO04 10 | $2,970,458 | $2,970,458 | $2,222,971 | -$112,255 | -$112,255 | -$94,536 | 68% | 10/42 | $208,017 | $428,378 | $881,578 | $885,337 | $2,085,121 | 85 | nan |
| whole day | JOINT | LO-MF1 47%, LO-MF3 58% | NY09 33, NY01 25, NY06 15, NY05 10, NP03 20, NP06 11, AS02 8, LO02 10, LO05 10, LO07 2, NY10 3, NY07 30, LO04 8 | $6,806,716 | $2,277,935 | $1,893,735 | -$112,255 | -$112,255 | -$74,154 | 59% | 6/42 | $370,597 | $956,191 | $2,240,277 | $2,653,169 | $4,153,547 | 84 | 0.07 |
| whole day | JOINT EQINC | AS-MF1 88%, LO-MF1 8%, LO-MF3 0%, NP-MF3 70%, NY-MF1 66%, NY-MF2 71%, NY-MF4 78%, NY-MF5 54% | NY09 15, NY01 12, NY06 8, NP03 7, NP06 7, LO02 12, LO05 8, LO07 1, NY07 20, LO04 8 | $4,745,617 | $1,327,028 | $783,234 | -$57,307 | -$57,307 | -$57,307 | 61% | 4/42 | $248,723 | $648,962 | $1,608,387 | $1,831,299 | $2,914,318 | 47 | 0.08 |
| whole day | MOSTLY IR | AS-MF1 18%, AS-MF2 0%, AS-MF3 1%, LO-MF1 0%, LO-MF2 0%, LO-MF3 0%, NP-MF2 49%, NP-MF3 0%, NY-MF1 1%, NY-MF2 10%, NY-MF4 68%, NY-MF5 0% | NY09 40, NY01 27, NY06 15, NY05 15, NP03 23, NP06 10, AS04 10, AS02 77, LO02 8, LO05 10, LO07 5, NY10 14, NY07 30, LO04 8 | $3,828,162 | $3,062,530 | $2,532,544 | -$112,255 | -$112,255 | -$101,436 | 67% | 9/42 | $277,551 | $605,939 | $1,296,050 | $1,256,420 | $2,571,742 | 88 | 0.01 |
| whole day | HALF IR | AS-MF1 44%, LO-MF1 0%, LO-MF2 0%, LO-MF3 0%, NP-MF3 49%, NY-MF1 46%, NY-MF2 88%, NY-MF5 0% | NY09 40, NY01 26, NY06 20, NY05 10, NP03 20, NP06 15, AS04 4, AS02 60, LO02 9, LO05 12, LO07 4, NY10 10, NY07 30, LO04 8 | $5,737,514 | $2,868,757 | $2,479,495 | -$112,255 | -$112,255 | -$89,029 | 63% | 4/42 | $364,118 | $846,395 | $1,948,977 | $2,069,198 | $3,668,316 | 95 | 0.09 |
| whole day | MOSTLY CUR | all 100% | NY01 25, NY06 6, NY05 1, NP03 20, NP06 16, AS02 44, LO02 29, LO05 6, LO07 5, NY07 20, LO04 5 | $5,932,021 | $1,186,404 | $1,770,473 | -$112,255 | -$112,254 | -$112,254 | 65% | 5/42 | $380,805 | $893,258 | $2,195,612 | $2,056,316 | $3,875,705 | 62 | 0.10 |
| NY AM | CURRENT | all 100% | - | $2,338,192 | $0 | $0 | -$124,011 | -$45,998 | -$70,496 | 81% | 10/42 | $28,356 | $232,825 | $840,514 | $1,011,718 | $1,326,474 | 21 | - |
| NY AM | IR ONLY | all 0% | NY09 36, NY01 26, NY06 20, NY05 20, NY10 11, NY07 20 | $1,951,052 | $1,951,052 | $1,580,765 | -$124,011 | -$104,353 | -$88,971 | 70% | 10/42 | $111,123 | $302,501 | $468,218 | $823,504 | $1,127,548 | 87 | nan |
| NY AM | JOINT | NY-MF2 82% | NY09 30, NY01 27, NY06 20, NY05 15, NY10 10, NY07 24 | $4,166,948 | $1,877,734 | $1,398,189 | -$124,011 | -$118,006 | -$101,656 | 70% | 6/42 | $131,320 | $510,597 | $1,248,095 | $1,763,807 | $2,403,141 | 86 | 0.06 |
| NY AM | JOINT EQINC | NY-MF1 50%, NY-MF2 32%, NY-MF4 52% | NY09 14, NY01 11, NY06 6, NY05 8, NY10 3, NY07 10 | $2,338,192 | $1,029,762 | $321,512 | -$53,792 | -$46,126 | -$42,559 | 69% | 5/42 | $79,625 | $272,953 | $682,645 | $971,979 | $1,366,213 | 38 | 0.05 |
| NY AM | MOSTLY IR | NY-MF1 9%, NY-MF2 0%, NY-MF4 63%, NY-MF5 0% | NY09 34, NY01 29, NY06 20, NY05 20, NY10 15, NY07 20 | $2,521,695 | $2,017,356 | $1,630,455 | -$124,011 | -$124,011 | -$102,588 | 68% | 8/42 | $132,360 | $394,170 | $723,561 | $1,091,696 | $1,429,999 | 91 | 0.00 |
| NY AM | HALF IR | NY-MF1 93%, NY-MF2 47%, NY-MF5 54% | NY09 31, NY01 27, NY06 20, NY05 20, NY10 14, NY07 22 | $3,925,205 | $1,962,602 | $1,538,493 | -$124,011 | -$115,625 | -$109,268 | 69% | 7/42 | $134,350 | $504,017 | $1,201,267 | $1,631,763 | $2,293,442 | 93 | 0.06 |
| NY AM | MOSTLY CUR | all 100% | NY01 1, NY06 5, NY05 8, NY10 9, NY07 26 | $2,922,740 | $584,548 | $432,038 | -$124,011 | -$81,954 | -$79,444 | 77% | 9/42 | $55,305 | $388,908 | $1,076,134 | $1,106,733 | $1,816,007 | 51 | 0.08 |
| NY PM | CURRENT | all 100% | - | $854,472 | $0 | $0 | -$59,225 | -$28,640 | -$32,738 | 73% | 9/42 | $69,823 | $145,814 | $195,869 | $494,134 | $360,338 | 12 | - |
| NY PM | IR ONLY | all 0% | NP03 16, NP06 12 | $317,831 | $317,831 | $268,534 | -$59,225 | -$46,354 | -$55,725 | 72% | 12/42 | $25,306 | $61,959 | $104,488 | $65,938 | $251,893 | 29 | nan |
| NY PM | JOINT | all 100% | NP03 21, NP06 2 | $1,077,781 | $223,309 | $188,015 | -$59,225 | -$59,071 | -$43,037 | 70% | 8/42 | $89,977 | $187,200 | $264,023 | $558,776 | $519,005 | 33 | 0.03 |
| NY PM | JOINT EQINC | NP-MF2 66% | NP03 15 | $854,472 | $151,229 | $98,836 | -$42,044 | -$41,890 | -$27,030 | 71% | 7/42 | $66,484 | $132,605 | $201,337 | $458,818 | $395,654 | 25 | 0.03 |
| NY PM | MOSTLY IR | NP-MF2 18%, NP-MF3 0% | NP03 17, NP06 12 | $399,548 | $319,638 | $269,622 | -$59,225 | -$47,541 | -$55,237 | 72% | 11/42 | $34,153 | $82,732 | $126,297 | $112,010 | $287,537 | 30 | 0.04 |
| NY PM | HALF IR | NP-MF2 62%, NP-MF3 12% | NP03 19, NP06 11 | $647,833 | $323,917 | $275,107 | -$59,225 | -$50,205 | -$52,822 | 72% | 8/42 | $58,405 | $137,454 | $188,791 | $253,132 | $394,701 | 34 | 0.04 |
| NY PM | MOSTLY CUR | all 100% | NP03 21, NP06 2 | $1,068,090 | $213,618 | $187,551 | -$59,225 | -$59,071 | -$43,030 | 71% | 8/42 | $89,671 | $186,364 | $261,944 | $554,268 | $513,822 | 33 | 0.03 |
| Asia | CURRENT | all 100% | - | $1,066,353 | $0 | $0 | -$51,117 | -$17,616 | -$36,512 | 81% | 10/42 | $60,471 | $78,826 | $442,923 | $280,699 | $785,654 | 18 | - |
| Asia | IR ONLY | all 0% | AS04 8, AS02 21 | $195,803 | $195,803 | $32,743 | -$51,117 | -$25,500 | -$22,929 | 78% | 13/42 | $19,451 | -$3,389 | $63,734 | $12,290 | $183,513 | 29 | nan |
| Asia | JOINT | all 100% | AS04 6, AS02 10 | $1,175,816 | $109,464 | $16,194 | -$51,117 | -$21,578 | -$34,429 | 79% | 9/42 | $70,516 | $75,875 | $473,329 | $291,014 | $884,803 | 31 | 0.09 |
| Asia | JOINT EQINC | AS-MF1 97%, AS-MF2 78%, AS-MF3 87% | AS04 6, AS02 11 | $1,066,353 | $115,708 | $17,755 | -$44,809 | -$22,497 | -$30,841 | 79% | 8/42 | $60,517 | $59,235 | $427,233 | $267,132 | $799,221 | 30 | 0.09 |
| Asia | MOSTLY IR | AS-MF1 13%, AS-MF2 0%, AS-MF3 0% | AS04 14, AS02 19 | $264,970 | $211,976 | $47,714 | -$51,117 | -$41,844 | -$38,040 | 81% | 12/42 | $18,334 | -$11,437 | $79,142 | $39,073 | $225,897 | 34 | 0.01 |
| Asia | HALF IR | AS-MF1 51%, AS-MF2 3%, AS-MF3 2% | AS04 8, AS02 25 | $443,464 | $221,732 | $38,378 | -$51,117 | -$29,758 | -$31,524 | 81% | 9/42 | $21,157 | -$4,372 | $188,212 | $94,655 | $348,808 | 36 | 0.03 |
| Asia | MOSTLY CUR | all 100% | AS04 6, AS02 10 | $1,175,816 | $109,464 | $16,194 | -$51,117 | -$21,578 | -$34,429 | 79% | 9/42 | $70,516 | $75,875 | $473,329 | $291,014 | $884,803 | 31 | 0.09 |
| London | CURRENT | all 100% | - | $486,600 | $0 | $0 | -$107,869 | -$42,397 | -$76,503 | 85% | 12/42 | $70,796 | $149,084 | $213,853 | $178,853 | $307,747 | 11 | - |
| London | IR ONLY | all 0% | LO02 8, LO05 10, LO07 4, LO04 5 | $190,040 | $190,040 | $273,596 | -$107,869 | -$22,759 | -$30,566 | 90% | 16/42 | $32,651 | $69,267 | $130,759 | -$24,810 | $214,850 | 23 | nan |
| London | JOINT | all 100% | LO02 8, LO05 7, LO07 3, LO04 3 | $663,017 | $176,417 | $192,702 | -$107,869 | -$38,206 | -$70,526 | 85% | 12/42 | $99,207 | $206,652 | $322,687 | $171,583 | $491,435 | 29 | 0.03 |
| London | JOINT EQINC | LO-MF1 73%, LO-MF2 49%, LO-MF3 89% | LO02 5, LO05 3, LO07 2, LO04 2 | $486,600 | $122,415 | $76,008 | -$68,272 | -$28,708 | -$55,722 | 85% | 12/42 | $73,779 | $147,754 | $221,045 | $144,055 | $342,545 | 18 | 0.03 |
| London | MOSTLY IR | LO-MF1 15%, LO-MF2 0%, LO-MF3 0% | LO02 8, LO05 10, LO07 5, LO04 8 | $239,880 | $191,904 | $312,667 | -$107,869 | -$32,268 | -$43,530 | 89% | 13/42 | $40,057 | $91,723 | $165,500 | -$18,201 | $258,081 | 27 | 0.03 |
| London | HALF IR | LO-MF1 39%, LO-MF3 15% | LO02 8, LO05 10, LO07 5, LO04 8 | $383,918 | $191,959 | $316,245 | -$107,869 | -$38,414 | -$52,580 | 88% | 13/42 | $51,119 | $127,527 | $236,790 | $23,535 | $360,383 | 30 | 0.04 |
| London | MOSTLY CUR | all 100% | LO02 4, LO05 5, LO07 7 | $608,250 | $121,650 | $211,548 | -$107,869 | -$46,301 | -$74,402 | 85% | 11/42 | $76,036 | $185,304 | $301,598 | $123,088 | $485,162 | 26 | 0.05 |

London has no ranked IR book; its rows use the extra LO02 / LO05 / LO07 (London IR books are the thinnest-book case, see section 4). Equal-income rows: minimum DD that still earns the build's income.

### Frontier: whole day, max income at a DD budget of m x the build's DD (fills at size)

| pool | DD budget | JOINT income | JOINT DD | IR lots | IR-ONLY income | IR-ONLY DD | IR lots |
|---|---|---|---|---|---|---|---|
| L2 | 0.50x = $56,127 | $4,403,292 | -$56,127 | 72 | $1,637,828 | -$56,127 | 133 |
| L2 | 0.75x = $84,191 | $5,799,691 | -$84,191 | 98 | $2,104,906 | -$84,191 | 191 |
| L2 | 1.00x = $112,255 | $6,525,719 | -$112,255 | 155 | $2,421,061 | -$112,255 | 245 |
| L2 | 1.50x = $168,382 | $7,247,445 | -$168,382 | 275 | $2,669,548 | -$168,382 | 322 |
| L2 | 2.00x = $224,509 | $7,437,037 | -$224,509 | 340 | $2,714,669 | -$224,509 | 342 |
| L3 | 0.50x = $56,127 | $4,676,129 | -$56,127 | 95 | $2,012,938 | -$56,127 | 159 |
| L3 | 0.75x = $84,191 | $6,086,741 | -$84,191 | 136 | $2,581,819 | -$84,191 | 219 |
| L3 | 1.00x = $112,255 | $6,806,716 | -$112,255 | 186 | $2,970,458 | -$112,255 | 277 |
| L3 | 1.50x = $168,382 | $7,649,661 | -$168,382 | 292 | $3,312,513 | -$168,382 | 351 |
| L3 | 2.00x = $224,509 | $7,980,509 | -$224,509 | 348 | $3,397,089 | -$224,509 | 366 |

### Sessions run IR-only while the others stay current (whole-day DD <= build's, L2 pool, fills at size; in the IR-only session the build books are 0)

| sessions IR-only | income | max DD | IR lots | worst week | L6M | fold A | fold B |
|---|---|---|---|---|---|---|---|
| none (current only) | $4,745,617 | -$112,255 | 0 | -$72,317 | $1,693,159 | $1,965,405 | $2,780,212 |
| NY AM | $3,650,022 | -$112,255 | 89 | -$71,769 | $1,048,929 | $1,578,221 | $2,071,801 |
| NY PM | $4,116,676 | -$112,255 | 28 | -$61,012 | $1,561,990 | $1,498,938 | $2,617,738 |
| Asia | $3,950,454 | -$112,255 | 42 | -$63,113 | $1,378,090 | $1,677,233 | $2,273,221 |
| London | $4,394,285 | -$112,255 | 13 | -$61,079 | $1,553,933 | $1,777,313 | $2,616,972 |
| NY AM, NY PM | $3,040,982 | -$112,255 | 124 | -$105,742 | $860,983 | $1,233,670 | $1,807,312 |
| NY AM, Asia | $2,937,689 | -$112,255 | 159 | -$91,920 | $694,078 | $1,288,579 | $1,649,109 |
| NY AM, London | $3,502,834 | -$112,255 | 122 | -$102,457 | $1,051,822 | $1,392,204 | $2,110,629 |
| NY PM, Asia | $3,384,083 | -$112,255 | 74 | -$77,459 | $1,277,441 | $1,216,175 | $2,167,909 |
| NY PM, London | $3,814,902 | -$112,255 | 45 | -$58,804 | $1,466,230 | $1,302,149 | $2,512,752 |
| Asia, London | $3,402,353 | -$112,255 | 28 | -$77,730 | $1,097,971 | $1,506,576 | $1,895,777 |
| NY AM, NY PM, Asia | $2,571,040 | -$112,255 | 217 | -$99,517 | $616,801 | $956,538 | $1,614,502 |
| NY AM, NY PM, London | $2,957,963 | -$112,255 | 144 | -$104,691 | $915,250 | $1,017,532 | $1,940,431 |
| NY AM, Asia, London | $2,895,264 | -$112,255 | 219 | -$91,391 | $703,099 | $1,078,914 | $1,816,349 |
| NY PM, Asia, London | $2,924,712 | -$112,255 | 68 | -$66,872 | $1,073,579 | $1,056,623 | $1,868,089 |
| NY AM, NY PM, Asia, London | $2,421,061 | -$112,255 | 245 | -$91,194 | $628,466 | $717,348 | $1,703,713 |

Reading: giving up a current session for IR costs income at every combination (each current session earns far more per DD than its IR counterpart); the IR books earn their place only on top of the build. A current book REPLACED by an IR book in the same session: the free JOINT rows leave no current book at 0% in sample, i.e. nothing is displaced when IR is added on top; replacement only appears when the build's own lots are the binding DD (the equal-income rows trim the build, see "current books trimmed to").

## 6. Walk-forward: trailing 12 months picks, next quarter (2024-04..2026-10; 11 quarters; fills at size)

Two forms. (A) Equal-lot IR sleeve + build at 100%: lots L (same in every IR book of the scope) picked on the trailing 12 months as the most income with total DD <= m x the build's own DD in that window. (B) Per-book LP (every weight free) with the same budget. Build alone out of sample: income $3,951,336, max DD -$112,255.

| pool | scope | mix | DD budget | build income OOS | build DD OOS | mix income OOS | mix DD OOS | income vs build | worst day | worst week | UW | months neg | L6M | L3M | L1M | fold B part | lots chosen |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| L2 | whole day | JOINT | x1.00 | $3,951,336 | -$112,255 | $4,385,853 | -$111,594 | +11% | -$64,631 | -$70,806 | 63% | 1/30 | $1,937,831 | $722,134 | $285,962 | $3,150,778 | L per quarter: 0,2,2,2,0,0,2,2,5,5,5 |
| L2 | whole day | JOINT | x1.25 | $3,951,336 | -$112,255 | $5,266,391 | -$127,913 | +33% | -$104,441 | -$87,522 | 60% | 2/30 | $2,222,924 | $876,396 | $383,099 | $3,947,761 | L per quarter: 5,8,10,5,8,8,8,15,15,20,20 |
| L2 | whole day | JOINT | x1.50 | $3,951,336 | -$112,255 | $5,278,952 | -$127,913 | +34% | -$104,441 | -$92,882 | 61% | 3/30 | $2,222,924 | $876,396 | $383,099 | $3,979,086 | L per quarter: 10,8,10,5,10,10,10,15,15,20,20 |
| L2 | whole day | IR ONLY | x0.50 | $3,951,336 | -$112,255 | $617,718 | -$31,872 | - | -$22,895 | -$22,200 | 62% | 4/30 | $244,672 | $115,585 | $56,517 | $527,559 | L per quarter: 3,3,3,3,3,3,3,5,5,5,5 |
| L2 | whole day | IR ONLY | x1.00 | $3,951,336 | -$112,255 | $1,094,358 | -$58,913 | - | -$46,576 | -$37,275 | 67% | 4/30 | $417,173 | $196,950 | $99,925 | $961,389 | L per quarter: 5,5,5,5,8,8,8,10,10,10,10 |
| L2 | NY AM | JOINT | x1.00 | $1,998,202 | -$120,672 | $2,694,465 | -$120,579 | +35% | -$94,814 | -$75,016 | 73% | 6/30 | $1,036,941 | $354,910 | $106,956 | $1,788,715 | L per quarter: 15,15,15,15,10,10,10,10,10,10,15 |
| L2 | NY AM | JOINT | x1.25 | $1,998,202 | -$120,672 | $2,858,880 | -$146,181 | +43% | -$114,385 | -$95,669 | 72% | 7/30 | $1,093,905 | $390,239 | $128,052 | $1,920,002 | L per quarter: 20,20,20,20,15,15,20,15,15,15,20 |
| L2 | NY AM | JOINT | x1.50 | $1,998,202 | -$120,672 | $2,998,995 | -$163,253 | +50% | -$153,992 | -$138,412 | 72% | 6/30 | $1,152,789 | $436,287 | $163,941 | $2,050,555 | L per quarter: 30,30,30,30,20,20,20,20,20,20,30 |
| L2 | NY AM | IR ONLY | x0.50 | $1,998,202 | -$120,672 | $597,345 | -$50,751 | - | -$39,649 | -$41,606 | 60% | 9/30 | $172,895 | $98,553 | $55,069 | $417,532 | L per quarter: 10,10,10,10,8,8,10,10,10,10,10 |
| L2 | NY AM | IR ONLY | x1.00 | $1,998,202 | -$120,672 | $925,449 | -$105,467 | - | -$80,277 | -$85,242 | 66% | 9/30 | $276,386 | $167,573 | $99,696 | $658,299 | L per quarter: 20,20,20,20,15,15,20,20,20,20,20 |
| L2 | NY PM | JOINT | x1.00 | $648,008 | -$59,225 | $698,610 | -$80,192 | +8% | -$29,756 | -$43,341 | 73% | 5/30 | $226,019 | $174,634 | $95,433 | $406,226 | L per quarter: 0,0,5,5,5,10,0,0,0,1,15 |
| L2 | NY PM | JOINT | x1.25 | $648,008 | -$59,225 | $808,199 | -$80,192 | +25% | -$29,756 | -$43,341 | 72% | 4/30 | $263,086 | $192,115 | $101,041 | $501,972 | L per quarter: 2,3,8,8,10,10,5,5,5,5,20 |
| L2 | NY PM | JOINT | x1.50 | $648,008 | -$59,225 | $887,306 | -$93,236 | +37% | -$38,831 | -$57,362 | 69% | 3/30 | $291,105 | $205,218 | $101,041 | $573,328 | L per quarter: 3,5,10,8,15,15,10,10,10,10,20 |
| L2 | NY PM | IR ONLY | x0.50 | $648,008 | -$59,225 | $185,153 | -$15,620 | - | -$12,530 | -$15,259 | 56% | 5/30 | $85,574 | $53,796 | $25,610 | $167,551 | L per quarter: 2,3,3,3,5,5,5,8,8,10,15 |
| L2 | NY PM | IR ONLY | x1.00 | $648,008 | -$59,225 | $290,492 | -$31,945 | - | -$23,915 | -$31,023 | 63% | 6/30 | $123,546 | $78,918 | $39,219 | $263,092 | L per quarter: 5,5,8,8,10,10,10,15,15,15,30 |
| L2 | Asia | JOINT | x1.00 | $916,736 | -$51,104 | $1,022,524 | -$143,031 | +12% | -$119,510 | -$96,456 | 79% | 6/30 | $451,500 | $76,844 | $63,774 | $895,818 | L per quarter: 15,0,0,0,0,5,10,40,5,3,3 |
| L2 | Asia | JOINT | x1.25 | $916,736 | -$51,104 | $1,088,125 | -$143,031 | +19% | -$119,510 | -$96,456 | 77% | 6/30 | $457,213 | $75,431 | $65,951 | $987,039 | L per quarter: 20,10,0,0,8,10,30,40,10,5,5 |
| L2 | Asia | JOINT | x1.50 | $916,736 | -$51,104 | $1,135,451 | -$200,568 | +24% | -$178,551 | -$152,490 | 79% | 7/30 | $469,960 | $71,506 | $71,316 | $1,063,543 | L per quarter: 30,20,0,0,8,15,40,60,15,10,10 |
| L2 | Asia | IR ONLY | x0.50 | $916,736 | -$51,104 | $93,454 | -$57,845 | - | -$57,505 | -$54,499 | 90% | 8/30 | $14,049 | -$3,395 | $5,480 | $132,682 | L per quarter: 10,15,0,0,5,8,20,20,8,5,5 |
| L2 | Asia | IR ONLY | x1.00 | $916,736 | -$51,104 | $169,198 | -$115,748 | - | -$115,748 | -$109,736 | 91% | 8/30 | $27,037 | -$7,320 | $10,846 | $251,353 | L per quarter: 20,30,0,0,8,15,40,40,15,10,10 |
| L2 | London | JOINT | x1.00 | $388,389 | -$107,869 | $586,927 | -$108,196 | +51% | -$35,013 | -$72,366 | 82% | 8/30 | $317,995 | $207,702 | $85,893 | $506,284 | L per quarter: 0,0,0,0,2,3,2,8,5,10,10 |
| L2 | London | JOINT | x1.25 | $388,389 | -$107,869 | $605,455 | -$108,625 | +56% | -$35,013 | -$72,366 | 81% | 8/30 | $334,161 | $204,049 | $82,240 | $524,812 | L per quarter: 0,0,0,0,3,3,2,8,8,10,15 |
| L2 | London | JOINT | x1.50 | $388,389 | -$107,869 | $596,206 | -$108,625 | +54% | -$35,013 | -$72,366 | 81% | 8/30 | $324,912 | $206,344 | $82,240 | $515,564 | L per quarter: 0,0,0,0,3,3,2,8,8,15,15 |
| L2 | London | IR ONLY | x0.50 | $388,389 | -$107,869 | $185,000 | -$24,662 | - | -$24,662 | -$11,990 | 43% | 5/30 | $92,065 | $43,530 | $15,097 | $185,000 | L per quarter: 0,0,0,0,3,3,2,8,5,5,10 |
| L2 | London | IR ONLY | x1.00 | $388,389 | -$107,869 | $217,066 | -$37,756 | - | -$37,756 | -$20,503 | 45% | 5/30 | $120,307 | $54,964 | $11,445 | $217,066 | L per quarter: 0,0,0,0,3,3,2,8,8,10,15 |
| L3 | whole day | JOINT | x1.00 | $3,951,336 | -$112,255 | $4,280,293 | -$122,854 | +8% | -$64,631 | -$70,806 | 66% | 2/30 | $1,693,159 | $606,549 | $229,445 | $2,880,416 | L per quarter: 0,8,8,5,0,0,2,2,0,0,0 |
| L3 | whole day | JOINT | x1.25 | $3,951,336 | -$112,255 | $5,122,097 | -$172,963 | +30% | -$67,582 | -$100,635 | 60% | 2/30 | $2,022,132 | $768,276 | $290,248 | $3,657,536 | L per quarter: 5,10,10,8,5,5,8,10,5,5,5 |
| L3 | whole day | JOINT | x1.50 | $3,951,336 | -$112,255 | $5,411,077 | -$210,928 | +37% | -$85,124 | -$133,292 | 59% | 3/30 | $2,176,037 | $845,062 | $319,264 | $3,967,469 | L per quarter: 10,10,15,10,8,8,10,15,8,8,8 |
| L3 | whole day | IR ONLY | x0.50 | $3,951,336 | -$112,255 | $792,125 | -$35,185 | - | -$22,540 | -$25,148 | 60% | 3/30 | $328,973 | $161,727 | $60,803 | $659,998 | L per quarter: 3,3,3,3,3,3,3,5,5,5,5 |
| L3 | whole day | IR ONLY | x1.00 | $3,951,336 | -$112,255 | $1,413,064 | -$64,821 | - | -$45,924 | -$53,772 | 66% | 4/30 | $568,186 | $281,723 | $106,281 | $1,213,862 | L per quarter: 8,5,5,5,8,8,8,10,10,10,10 |
| L3 | NY AM | JOINT | x1.00 | $1,998,202 | -$120,672 | $3,041,852 | -$134,527 | +52% | -$110,109 | -$86,057 | 71% | 6/30 | $1,085,389 | $367,465 | $69,008 | $1,941,093 | L per quarter: 10,20,20,15,10,10,8,8,8,8,8 |
| L3 | NY AM | JOINT | x1.25 | $1,998,202 | -$120,672 | $3,377,329 | -$168,839 | +69% | -$110,109 | -$110,690 | 69% | 5/30 | $1,219,855 | $441,051 | $77,611 | $2,260,235 | L per quarter: 20,20,20,20,15,15,20,20,15,15,10 |
| L3 | NY AM | JOINT | x1.50 | $1,998,202 | -$120,672 | $3,586,758 | -$188,149 | +79% | -$147,778 | -$161,778 | 69% | 6/30 | $1,302,568 | $497,899 | $96,593 | $2,419,361 | L per quarter: 20,30,30,30,20,20,20,20,20,20,15 |
| L3 | NY AM | IR ONLY | x0.50 | $1,998,202 | -$120,672 | $939,040 | -$57,298 | - | -$39,649 | -$46,011 | 60% | 4/30 | $285,644 | $154,794 | $40,652 | $650,866 | L per quarter: 10,10,10,10,8,8,10,10,10,10,8 |
| L3 | NY AM | IR ONLY | x1.00 | $1,998,202 | -$120,672 | $1,398,109 | -$126,764 | - | -$73,153 | -$94,623 | 66% | 6/30 | $398,323 | $227,208 | $68,237 | $952,743 | L per quarter: 20,20,20,20,15,15,20,20,15,15,15 |
| L3 | NY PM | JOINT | x1.00 | $648,008 | -$59,225 | $698,610 | -$80,192 | +8% | -$29,756 | -$43,341 | 73% | 5/30 | $226,019 | $174,634 | $95,433 | $406,226 | L per quarter: 0,0,5,5,5,10,0,0,0,1,15 |
| L3 | NY PM | JOINT | x1.25 | $648,008 | -$59,225 | $808,199 | -$80,192 | +25% | -$29,756 | -$43,341 | 72% | 4/30 | $263,086 | $192,115 | $101,041 | $501,972 | L per quarter: 2,3,8,8,10,10,5,5,5,5,20 |
| L3 | NY PM | JOINT | x1.50 | $648,008 | -$59,225 | $887,306 | -$93,236 | +37% | -$38,831 | -$57,362 | 69% | 3/30 | $291,105 | $205,218 | $101,041 | $573,328 | L per quarter: 3,5,10,8,15,15,10,10,10,10,20 |
| L3 | NY PM | IR ONLY | x0.50 | $648,008 | -$59,225 | $185,153 | -$15,620 | - | -$12,530 | -$15,259 | 56% | 5/30 | $85,574 | $53,796 | $25,610 | $167,551 | L per quarter: 2,3,3,3,5,5,5,8,8,10,15 |
| L3 | NY PM | IR ONLY | x1.00 | $648,008 | -$59,225 | $290,492 | -$31,945 | - | -$23,915 | -$31,023 | 63% | 6/30 | $123,546 | $78,918 | $39,219 | $263,092 | L per quarter: 5,5,8,8,10,10,10,15,15,15,30 |
| L3 | Asia | JOINT | x1.00 | $916,736 | -$51,104 | $1,022,524 | -$143,031 | +12% | -$119,510 | -$96,456 | 79% | 6/30 | $451,500 | $76,844 | $63,774 | $895,818 | L per quarter: 15,0,0,0,0,5,10,40,5,3,3 |
| L3 | Asia | JOINT | x1.25 | $916,736 | -$51,104 | $1,088,125 | -$143,031 | +19% | -$119,510 | -$96,456 | 77% | 6/30 | $457,213 | $75,431 | $65,951 | $987,039 | L per quarter: 20,10,0,0,8,10,30,40,10,5,5 |
| L3 | Asia | JOINT | x1.50 | $916,736 | -$51,104 | $1,135,451 | -$200,568 | +24% | -$178,551 | -$152,490 | 79% | 7/30 | $469,960 | $71,506 | $71,316 | $1,063,543 | L per quarter: 30,20,0,0,8,15,40,60,15,10,10 |
| L3 | Asia | IR ONLY | x0.50 | $916,736 | -$51,104 | $93,454 | -$57,845 | - | -$57,505 | -$54,499 | 90% | 8/30 | $14,049 | -$3,395 | $5,480 | $132,682 | L per quarter: 10,15,0,0,5,8,20,20,8,5,5 |
| L3 | Asia | IR ONLY | x1.00 | $916,736 | -$51,104 | $169,198 | -$115,748 | - | -$115,748 | -$109,736 | 91% | 8/30 | $27,037 | -$7,320 | $10,846 | $251,353 | L per quarter: 20,30,0,0,8,15,40,40,15,10,10 |
| L3 | London | JOINT | x1.00 | $388,389 | -$107,869 | $628,371 | -$107,807 | +62% | -$37,462 | -$71,837 | 82% | 8/30 | $368,889 | $227,632 | $98,063 | $547,729 | L per quarter: 0,0,0,0,1,2,1,5,8,10,10 |
| L3 | London | JOINT | x1.25 | $388,389 | -$107,869 | $618,787 | -$108,189 | +59% | -$37,462 | -$71,837 | 82% | 8/30 | $369,856 | $228,599 | $99,031 | $538,145 | L per quarter: 0,0,0,0,3,2,1,5,8,10,15 |
| L3 | London | JOINT | x1.50 | $388,389 | -$107,869 | $615,694 | -$108,189 | +59% | -$37,462 | -$71,837 | 82% | 8/30 | $366,763 | $232,201 | $99,031 | $535,052 | L per quarter: 0,0,0,0,3,2,1,5,8,15,15 |
| L3 | London | IR ONLY | x0.50 | $388,389 | -$107,869 | $160,959 | -$20,834 | - | -$19,003 | -$8,755 | 45% | 4/30 | $98,173 | $57,887 | $24,595 | $160,959 | L per quarter: 0,0,0,0,3,2,1,5,3,5,8 |
| L3 | London | IR ONLY | x1.00 | $388,389 | -$107,869 | $230,398 | -$36,833 | - | -$36,833 | -$16,021 | 46% | 4/30 | $156,003 | $79,515 | $28,235 | $230,398 | L per quarter: 0,0,0,0,3,2,1,5,8,10,15 |

(B) per-book LP, whole day, out of sample: DD budget multiple x lot cap -> income / max DD (build alone $3,951,336 / -$112,255):

| pool | mix | lot cap per book | budget 0.25x | budget 0.5x | budget 1.0x |
|---|---|---|---|---|---|
| L2 | JOINT | 10 | $2,731,111 / -$92,742 | $4,144,696 / -$113,615 | $4,623,932 / -$124,901 |
| L2 | JOINT | 20 | $3,003,217 / -$118,980 | $4,361,487 / -$137,612 | $5,118,983 / -$137,722 |
| L2 | JOINT | 40 | $2,893,348 / -$176,930 | $4,519,108 / -$193,455 | $5,445,495 / -$187,436 |
| L2 | JOINT | 80 | $2,893,348 / -$176,930 | $4,431,951 / -$238,413 | $5,463,685 / -$298,548 |
| L2 | IR ONLY | 10 | $794,017 / -$41,987 | $1,019,821 / -$52,820 | $1,040,226 / -$79,108 |
| L2 | IR ONLY | 20 | $982,117 / -$82,441 | $1,340,076 / -$84,475 | $1,535,993 / -$94,898 |
| L2 | IR ONLY | 40 | $965,400 / -$169,283 | $1,512,241 / -$170,573 | $1,847,681 / -$169,229 |
| L2 | IR ONLY | 80 | $965,400 / -$169,283 | $1,497,704 / -$170,477 | $1,920,203 / -$263,378 |
| L3 | JOINT | 10 | $2,802,077 / -$136,166 | $4,421,615 / -$181,317 | $4,911,573 / -$187,006 |
| L3 | JOINT | 20 | $3,151,576 / -$165,644 | $4,769,021 / -$239,408 | $5,535,586 / -$264,666 |
| L3 | JOINT | 40 | $3,042,534 / -$191,782 | $4,793,841 / -$291,549 | $5,816,750 / -$455,070 |
| L3 | JOINT | 80 | $3,040,964 / -$191,782 | $4,677,409 / -$361,139 | $5,918,492 / -$566,781 |
| L3 | IR ONLY | 10 | $1,136,402 / -$75,731 | $1,351,939 / -$74,911 | $1,366,517 / -$74,892 |
| L3 | IR ONLY | 20 | $1,300,087 / -$116,205 | $1,806,396 / -$151,937 | $2,027,243 / -$151,833 |
| L3 | IR ONLY | 40 | $1,258,890 / -$169,295 | $1,892,933 / -$256,934 | $2,340,883 / -$336,119 |
| L3 | IR ONLY | 80 | $1,258,890 / -$169,295 | $1,891,644 / -$288,473 | $2,430,764 / -$452,806 |

Reading: the free per-book fit is a poor guide out of sample. With a cap of 10 lots it stays near the budget (L2 joint at budget 0.5x: income about $4,144,696, DD about -$113,615, i.e. about the build's DD); above 20 lots the out-of-sample DD runs to 1.5-4x the in-sample budget (the trailing year looks calm, then a run of full stops hits 100+ lots). The equal-lot sleeve (A) is the form to trust, and at budget 1.0x it adds +11% income at the build's DD in the L2 whole-day case. The 2.0-5 lot per book it chose in the 2024-2025 quarters grew to 5-20 lots late in 2026 as the trailing DD of the build grew.

By session (form A, budget 1.0x): NY AM carries the gain (L2 +35%% income at the same DD, 10-20 lots per book); NY PM +8%% but its DD rises from $59k to $80k (not equal-DD); London +51%% at equal DD on small lots (0-10 per book; thin book, section 4); **Asia FAILS out of sample** (the sleeve picked up to 40 lots in 2025-2026 and the DD went to $143k against the build's $51k): keep Asia current-only on this evidence. The whole-day gain (+11%%) is smaller than the NY AM one because a single DD budget for the day is shared and the day's worst stretch is not a NY AM stretch.

## 7. IR2 sleeves (weights of IR2_rank_section.md, lots 0..4 per book, fold-A fit): daily correlation with the build, overlap with the build's bad days, equal-DD scale-up

IR2 sleeves are re-built here from IR2_rank_ev(_bell).pkl at each book's own picked (entry, target, stop) and the sleeve weights of IR2_sleeve(_bell).pkl (they include BAR books). Scale-up factor = build's DD for the scope / the sleeve's DD (linear lots; NOT re-priced at size). IR2 quotes whole-day $112,255 for NY AM (x1.9-2.5); here NY AM is scaled to the NY AM session DD ($124,011) as well as the whole-day DD.

| exit | sleeve | lots | income | slippage | max DD | income/DD | corr daily vs build (same scope) | corr on build worst 5% days | sleeve P&L on build 20 worst days | sleeve on its own full-stop days; build same days | scaled to the scope's build DD (linear) | scale to whole-day DD $112,255 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 60-minute | Asia | 5 | $74,356 | -$380 | -$14,290 | 5.2 | -0.02 | -0.30 | $8,819 vs build -$301,758 (13 of 20 positive) | -$51,543 on 45 sleeve full-stop days (build $164,662) | x3.58 -> 18 lots, $265,976 | x7.86 |
| 60-minute | London | 13 | $90,730 | $18,245 | -$51,550 | 1.8 | -0.01 | 0.02 | -$7,894 vs build -$439,309 (11 of 20 positive) | -$123,132 on 95 sleeve full-stop days (build $56,029) | x2.09 -> 27 lots, $189,852 | x2.18 |
| 60-minute | NY AM | 20 | $782,738 | $40,550 | -$55,708 | 14.1 | 0.13 | 0.17 | -$211 vs build -$708,761 (13 of 20 positive) | -$201,546 on 183 sleeve full-stop days (build $712,894) | x2.23 -> 45 lots, $1,742,436 | x2.02 |
| 60-minute | NY PM | 16 | $355,719 | $33,020 | -$32,307 | 11.0 | 0.02 | 0.11 | -$8,600 vs build -$291,707 (10 of 20 positive) | -$216,787 on 161 sleeve full-stop days (build $201,291) | x1.83 -> 29 lots, $652,093 | x3.47 |
| 60-minute | all sessions | 39 | $1,015,290 | $54,860 | -$27,196 | 37.3 | 0.11 | -0.28 | $12,211 vs build -$768,251 (14 of 20 positive) | $46,482 on 323 sleeve full-stop days (build $2,288,787) | x4.13 -> 161 lots, $4,190,745 | x4.13 |
| hold-to-bell | Asia | 7 | $95,337 | $4,795 | -$15,794 | 6.0 | -0.05 | -0.16 | $9,800 vs build -$301,758 (13 of 20 positive) | -$66,135 on 19 sleeve full-stop days (build $191,960) | x3.24 -> 23 lots, $308,567 | x7.11 |
| hold-to-bell | London | 14 | $153,411 | $9,755 | -$51,700 | 3.0 | -0.01 | -0.03 | $2,203 vs build -$439,309 (13 of 20 positive) | -$128,115 on 125 sleeve full-stop days (build $49,747) | x2.09 -> 29 lots, $320,079 | x2.17 |
| hold-to-bell | NY AM | 11 | $511,095 | $18,175 | -$38,959 | 13.1 | 0.11 | 0.14 | $2,703 vs build -$708,761 (13 of 20 positive) | -$318,101 on 115 sleeve full-stop days (build $278,291) | x3.18 -> 35 lots, $1,626,859 | x2.88 |
| hold-to-bell | NY PM | 12 | $353,167 | $26,110 | -$51,738 | 6.8 | 0.01 | 0.05 | -$7,712 vs build -$291,707 (12 of 20 positive) | -$229,549 on 141 sleeve full-stop days (build $245,169) | x1.14 -> 14 lots, $404,271 | x2.17 |
| hold-to-bell | all sessions | 39 | $1,232,941 | $46,515 | -$48,470 | 25.4 | 0.11 | -0.24 | $30,148 vs build -$768,251 (15 of 20 positive) | $34,491 on 349 sleeve full-stop days (build $2,196,047) | x2.32 -> 90 lots, $2,855,417 | x2.32 |

Overlap with the build's full-stop days (days with a build "Stop" exit of loss >= 0.75 x the median stop loss, IR5 definition; the managed build has stops on most days, so this is a weak filter):

| exit | sleeve | build full-stop days | sleeve P&L on those days | days sleeve positive |
|---|---|---|---|---|
| 60-minute | Asia | 470 | $54,883 | 211 |
| hold-to-bell | Asia | 470 | $78,735 | 289 |
| 60-minute | London | 542 | $77,249 | 354 |
| hold-to-bell | London | 542 | $104,029 | 384 |
| 60-minute | NY AM | 684 | $649,884 | 492 |
| hold-to-bell | NY AM | 684 | $419,432 | 480 |
| 60-minute | NY PM | 157 | -$14,492 | 83 |
| hold-to-bell | NY PM | 157 | -$16,955 | 83 |
| 60-minute | all sessions | 826 | $938,511 | 580 |
| hold-to-bell | all sessions | 826 | $1,179,835 | 584 |

## 8. Behaviour on the build's 10 deepest drawdowns and on the IR sleeve's worst days (whole day, N=10 linear mixes, L2 pool)

**Mix JOINT** (build part is the mix's own trimmed build; build depth is the full build):

| episode start | trough | build depth (100%) | mix build part | mix IR part | mix total |
|---|---|---|---|---|---|
| 2026-03-17 | 2026-03-25 | -$112,255 | -$112,300 | $45 | -$112,255 |
| 2026-01-13 | 2026-01-21 | -$112,120 | -$111,289 | $53,143 | -$58,146 |
| 2025-09-17 | 2025-09-30 | -$101,504 | -$101,242 | $35,546 | -$65,696 |
| 2025-03-19 | 2025-03-27 | -$97,525 | -$97,013 | -$15,241 | -$112,255 |
| 2023-06-12 | 2023-07-05 | -$89,209 | -$89,155 | -$17,184 | -$106,338 |
| 2026-02-19 | 2026-02-23 | -$84,082 | -$83,775 | $845 | -$82,931 |
| 2026-02-04 | 2026-02-06 | -$83,143 | -$83,030 | $26,194 | -$56,835 |
| 2024-03-08 | 2024-03-27 | -$73,200 | -$73,370 | $5,325 | -$68,045 |
| 2025-05-12 | 2025-05-16 | -$70,806 | -$69,967 | -$10,589 | -$80,555 |
| 2024-08-23 | 2024-09-24 | -$67,758 | -$68,006 | $55,163 | -$12,843 |

**Mix IR ONLY** (build part is the mix's own trimmed build; build depth is the full build):

| episode start | trough | build depth (100%) | mix build part | mix IR part | mix total |
|---|---|---|---|---|---|
| 2026-03-17 | 2026-03-25 | -$112,255 | $0 | $4,102 | $4,102 |
| 2026-01-13 | 2026-01-21 | -$112,120 | $0 | $56,225 | $56,225 |
| 2025-09-17 | 2025-09-30 | -$101,504 | $0 | $35,642 | $35,642 |
| 2025-03-19 | 2025-03-27 | -$97,525 | $0 | -$13,576 | -$13,576 |
| 2023-06-12 | 2023-07-05 | -$89,209 | $0 | -$21,713 | -$21,713 |
| 2026-02-19 | 2026-02-23 | -$84,082 | $0 | -$3,865 | -$3,865 |
| 2026-02-04 | 2026-02-06 | -$83,143 | $0 | $29,554 | $29,554 |
| 2024-03-08 | 2024-03-27 | -$73,200 | $0 | $1,068 | $1,068 |
| 2025-05-12 | 2025-05-16 | -$70,806 | $0 | -$15,896 | -$15,896 |
| 2024-08-23 | 2024-09-24 | -$67,758 | $0 | $53,404 | $53,404 |

IR sleeve's 20 worst days (IR-only mix at the build's DD, fills at size): IR-only -$1,321,593; the build at 100% made $82,419 on the same days (positive on 10 of 20); the joint mix -$745,474. The IR-only mix at the build's DD has its whole DD budget in one day (worst day = max DD = $112,255): the 245-lot form is a single-day-risk line, not a smooth sleeve, another reason to prefer the lot-capped equal-lot form (section 6). The IR sleeve's bad days are not the build's (build flat to positive on them), so they do not stack, but they are the mix's bad days.

## 9. Hold-to-bell exit carried alongside (linear lots; not re-priced at size)

| pool | lot cap | mix | 60-min income (linear) | 60-min DD | bell income (linear) | bell DD | bell IR lots | bell peak open lots |
|---|---|---|---|---|---|---|---|---|
| L2 | 10 | JOINT | $6,530,843 | -$112,255 | $6,712,761 | -$112,255 | 98 | 41 |
| L2 | 10 | IR ONLY | $1,897,046 | -$106,554 | $2,195,236 | -$100,494 | 110 | 30 |
| L2 | 10 | JOINT EQINC | $4,745,617 | -$55,622 | $4,745,617 | -$53,902 | 67 | 36 |
| L2 | 20 | JOINT | $7,707,530 | -$112,255 | $8,170,786 | -$112,255 | 171 | 60 |
| L2 | 20 | IR ONLY | $3,018,947 | -$112,255 | $3,410,772 | -$112,255 | 169 | 48 |
| L2 | 20 | JOINT EQINC | $4,745,617 | -$52,013 | $4,745,617 | -$46,069 | 81 | 42 |
| L2 | 40 | JOINT | $8,674,193 | -$112,255 | $9,529,233 | -$112,255 | 224 | 85 |
| L2 | 40 | IR ONLY | $4,113,340 | -$112,255 | $4,402,142 | -$112,255 | 212 | 66 |
| L2 | 40 | JOINT EQINC | $4,745,617 | -$52,013 | $4,745,617 | -$44,274 | 97 | 46 |
| L3 | 10 | JOINT | $6,820,498 | -$112,255 | $7,119,717 | -$112,255 | 118 | 41 |
| L3 | 10 | IR ONLY | $2,436,127 | -$112,255 | $2,841,172 | -$95,196 | 140 | 40 |
| L3 | 10 | JOINT EQINC | $4,745,617 | -$50,620 | $4,745,617 | -$48,512 | 86 | 33 |
| L3 | 20 | JOINT | $8,217,311 | -$112,255 | $8,710,362 | -$112,255 | 203 | 68 |
| L3 | 20 | IR ONLY | $4,088,278 | -$112,255 | $4,822,544 | -$112,255 | 227 | 71 |
| L3 | 20 | JOINT EQINC | $4,745,617 | -$45,791 | $4,745,617 | -$41,013 | 93 | 38 |
| L3 | 40 | JOINT | $9,858,074 | -$112,255 | $10,362,327 | -$112,255 | 276 | 99 |
| L3 | 40 | IR ONLY | $5,394,998 | -$112,255 | $6,049,120 | -$112,255 | 276 | 94 |
| L3 | 40 | JOINT EQINC | $4,745,617 | -$45,791 | $4,745,617 | -$40,055 | 109 | 41 |

Bell and 60-minute give the same picture (bell slightly more income per DD in the joint mix; it holds trades for hours, so open lots overlap the current books longer, see peak lots). Josh's pick of the exit is open (QUESTIONS_FOR_JOSH.md); the joint test reruns on either in one command.

## 10. What is next / caveats

- Reruns when IRM_PROTECTION.md stacks (hold-time / stop management / entry-side) and the IR2 final sleeve weights land; the IR2 sleeves (with BAR books) enter as units in the joint test next.
- L2-only clock versions of NY10 / NY07 / LO04 (IRL2 section 4) replace the L3-as-built rows when scored; until then the L2 pool excludes them.
- Margin: only simultaneous open lots are reported (peak column); exchange / broker intraday margin per lot is not in the data and is not assumed.
- The L3 feed question is already in QUESTIONS_FOR_JOSH.md (IRL2, 23:22Z); not duplicated here.
- Intra-day DD, same-second overlap of several IR books, and queue position at size are the largest unmodelled terms; the next version adds a same-second book-sharing correction.
