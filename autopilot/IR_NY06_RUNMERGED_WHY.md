# IR_NY06_RUNMERGED_WHY (W-PLAN-AS, relay order 1226Z item 3, 29 Nov 2026; research only). Which NY AM inverted-R books can be built on run-merged prints, and why NY06 fell

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**Labels: EXACT ENGINE (L2 engine, alone, 2 lots, 42 months, hold to the bell, engine fee basis, weekly DD); EARLIER 2023-04..2025-09, FORWARD 2025-10..2026-10; run-merged = D8 print rule (`_CANC` store `_d8spec/bars_c`).**

## 1. Why IRC_NY06 (run-merged dol_350 + atrchan break_ema_native {10, 1.5}, 4/150) is lower: it is the FULL STOPS, not the bars
| set | trades | net | weekly max DD | Target exits (net) | UWTime (bell) exits | full stops (net) | ex-stop net | stop days |
|---|---|---|---|---|---|---|---|---|
| IR_NY06 (record level) | 843 | 77,691 | -5,737 | 810 (+127,458) | 31 (-37,783) | 2 (-11,985) | 89,675 | 2024-12-26, 2025-02-24 |
| IRC_NY06 (run-merged) | 902 | 36,186 | -21,848 | 864 (+136,011) | 28 (-40,566) | 10 (-59,259) | 95,445 | 2024-06-28, 2024-07-11, 2024-07-31, 2024-09-04, 2024-09-06, 2025-02-05, 2026-02-27, 2026-03-13, 2026-07-14, 2026-10-01 |
**The winning stream is the same (even higher on run-merged: ex-stop net 95.4k vs 89.7k, 864 vs 810 targets); the whole gap is 8 more full stops at about -6k each (-47k).** The two stop sets share no date: the record-level book simply missed those 10 days (its bars close at different prints, so its "with" breakout signals fire at other moments) while it hit 2 others. 2 stops in 843 trades (0.24 per 100) looked like a property of the book; on the run-merged print rule the rate is 1.1 per 100, which is the more honest estimate (it is also the rate of NY09 / NY01 / W4 on the exact engine). Forward (2025-10..2026-10): IR_NY06 209 trades +24,007, DD -1,227, 0 stops; IRC_NY06 223 trades +1,639, DD -11,506, 4 stops. The tick tape (IR2) also moved from 5.0 / 3.9 (record) to 1.6 / 1.9 (run-merged): same direction.

## 2. Is there a threshold or bar fix? Exact rows tried (7 variants on IRC_NY06, all exact engine; the bar store has only dol_350, dol_500 and dol_6000)
| variant | EARLIER trades / net / DD / full stops | FORWARD trades / net / DD / full stops | ALL net / DD / full stops |
|---|---|---|---|
| base IRC_NY06: dol_350, k 1.5 | 679 / 34,548 / -21,848 / 6 | 223 / 1,639 / -11,506 / 4 | 36,186 / -21,848 / 10 |
| dol_500, k 1.5 (bigger bar) | 716 / 18,050 / -21,055 / 9 | 277 / -2,999 / -16,685 / 5 | 15,052 / -22,512 / 14 |
| dol_350, k 2.0 (wider band) | 62 / 6,614 / -1,729 / 0 | 22 / 3,468 / 0 / 0 | 10,082 / -1,729 / 0 (84 trades) |
| **dol_500, k 2.0** | **99 / 13,086 / -1,822 / 0** | **32 / 5,039 / 0 / 0** | **18,126 / -1,822 / 0 (131 trades)** |
| base + stop 120 | 680 / 32,140 / -15,723 / 8 | 223 / 1,384 / -10,666 / 5 | 33,524 / -15,723 / 13 |
| base + tstep 15 min / 25% | 684 / 25,371 / -13,686 / 12 (+12 tstep) | 223 / -991 / -12,540 / 4 | 24,379 / -13,686 / 16 |
| base + tstep 10 min / 25% | 685 / 22,163 / -13,681 / 15 (+17 tstep) | 223 / -1,296 / -13,289 / 5 | 20,867 / -13,681 / 20 |
| base + cutat 15 min / -75 pt | 680 / 34,635 / -17,993 / 4 | 223 / 1,929 / -12,046 / 3 | 36,564 / -17,993 / 7 |
| base + scr 60 / -15 pt | 679 / 28,538 / -21,848 / 6 | 223 / 7,634 / -8,436 / 2 | 36,171 / -21,848 / 8 |
- **Protection keys do not fix IRC_NY06** (the stops are fast; best forward, scr, is not selectable: EARLIER 83% of base and DD unchanged).
- **A wider breakout band does:** `dol_500 + atrchan break_ema_native {clk 10, k 2.0}` on the same run-merged bars: 131 trades in 42 months (about 3 per month, vs 21), **0 full stops, net +18,126, weekly max DD -1,822, worst trade -1,822**, picked on EARLIER (13,086 / DD -1,822 vs dol_350 k 2.0 6,614), FORWARD 32 trades +5,039, DD 0, **10 of 10 trading months positive**; 36 of 38 trading months over 42 months positive. Income / DD 9.9 (vs record-level IR_NY06 13.5 and run-merged IRC_NY06 1.7). Caveats: (a) 3 variants of the band / bar were tried (charge 3 + base), the winner was picked on the 30 EARLIER months and read forward; (b) it trades rarely: 32 forward trades, the +5.0k is 1.0k per quarter at 2 lots; (c) EXACT ENGINE ONLY: no tick-tape or fill-sensitivity check (the W4 and NY09 experience says a 4-point target over a 150-point stop is fill-model sensitive); (d) the stop of -1,822 is the one 'UWTime' bell loser; with 0 stops in 131 trades the stop rate is below 1 in 131 but not zero by construction: a 150-pt stop on 2 lots is -6k.
- Event / row files: `ev/IRX_N6VA..C.parquet`, sets `TL3_DX_NY_IRX_N6V{A,B,C}_A`; bars from `_d8spec/bars_c/dol_350, dol_500`; trigger `trig_bands_atrchan` variant `break_ema_native`.

## 3. Which other NY AM books can be built on run-merged prints (trades feed with side)
| book | its bars / trigger | run-merged exact result | buildable? |
|---|---|---|---|
| IR_NY09 | med_dltor_B200 (range / delta composite on run-merged prints) + keltner | net 38.9k, DD -9.1k, 6 stops; forward +12.0k (IR_NY09_FORWARD.md) | **YES** (the pack exists: IR_NY09_BUILD_PACK.md + seed) |
| IR_NY05 | vol_6000 + avwap0930 | 65.6k, DD -13.1k (full stops 0.42 per 100) but tick tape 2.6, 60-min only | marginal (not re-tested forward here) |
| IR_NY06 | dol_350 + atrchan | 36.2k, DD -21.8k, 10 stops; forward +1.6k | **NO** as it stands; the k 2.0 / dol_500 variant above is a LEAD |
| IR_NY01 | vrb_70000 + trend_ma price_native | -10.4k, both folds negative | NO |
| IR_NY10 | message-count bars (t3_bmsgq_B080, needs L2 book messages) + libpattern engulf | rebuilt on trade-only bars t3_dltor_B080 (IRR_NY10): -1.6k | NO (the original bars are not print-level; the substitute fails) |
| IR_NY07 | book-message bars (bmsg_B030) + `book_cancel` ratio_follow (L2 cancel messages) | not run-mergeable: the trigger reads book cancels, not prints | NO on a trades feed (needs the L2 message feed) |
| W4 (IRW uni-renko 64 reject fade) | print-level | exact: forward +1.1k, DD -10.1k, 7 stops (IRX_W4_BUILD_PACK.md) | NO on exact evidence |
**Best after NY09: the dol_500 / k 2.0 NY06 variant (a lead with 131 trades, 0 stops, exact only).** A build pack for it (bars, trigger, seed, vectors) has not been written because the relay asked for the best one that CAN be built and this variant needs one more validation (second-engine / tick-tape and fill sensitivity). I can write it on request (bars_c dollar rule is in the D8 build spec; the trigger is the NY06 one with k = 2.0).
