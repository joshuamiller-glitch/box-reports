# IRX_ENGINE_VS_TAPE (IRX_, 29 Nov 2026 19:35Z; research only): why the exact engine reads much higher than the tick tape on fast books (H011 $385k vs $175k, H003, F019 ...)

**ANSWER FIRST. The gap is mostly an ENTRY-TIMING bias of the event replay, not latency, spread or stop charging. The engine fills the market entry at the book of the START of the signal second (stamped whole second of the bar close), up to 1 s BEFORE the bar actually closed (mean 0.48 s earlier), although it stamps the fill at signal second + 1.000 s. On momentum rows the price moves in the signal direction exactly at the bar close, so the engine buys / sells about 1.0-1.3 points better than any causal order could. Treat engine net as an UPPER bound for every event-replay book; the effect is largest on fast, short-bar books and can flip the sign (F019).** EXACT-ENGINE vs TICK-TAPE (IR2 convention, 1 lot $4.84 per round trip shown x2 = 2 lots, order at stamped second + 1 s, trade-through target, delay shown).

## 1. Evidence (H011, the 2,880 engine trades; entry prices vs the tape at three clock times)
| comparison price | engine entry minus tape price, signed (+ = engine WORSE), points | mean absolute difference | share within 0.5 pt |
|---|---|---|---|
| tape price at the START of the signal second (sig_ns, floor) | +1.06 | **1.55** | **42%** |
| tape price at the TRUE bar-close print (t_close, on average +0.48 s into that second) | -1.32 | 2.74 | 26% |
| tape price at the engine's stamped fill time (sig + 1.000 s) | -1.00 | 2.57 | 27% |
| same + 150 ms | -0.99 | 2.61 | 27% |
So the engine's entry price is the market at the start of the signal second (plus about 1 pt of book walk against it), i.e. 0 to 1 s before the signal existed (the true bar-close falls later than +0.5 s in the second on 48% of the trades). Against the price at the stamped fill time it is 1.0 pt better, against the price at the true close 1.3 pt better: **about $40-53 per 2-lot trade, $115-153k over the 2,880 trades, i.e. most of the $210k gap.** Example (5 Apr 2023): bricks complete at 18:00:00.0098 and .0706; the engine 'signal second' is 18:00:00 and the engine enters at 18:00:01 at the price of 18:00:00.0.
Method: engine trades vs the tape (code/irx/IRX_recon.py): 2,487 of 2,880 engine trades match a tape trade within 5 s; 74 of them pair across a contract roll (entry difference > 50 pt: the tape uses the front contract per UTC day, the engine a different contract in roll weeks) and are dropped; on the 2,413 clean pairs the engine beats the tape by $125.2k, of which 968 trades with engine entry 1-50 pt better contribute $136.4k. Other pieces: fee convention $18.2k (engine $2.36 vs tape $9.68 per 2-lot trade); different outcome where target and stop are both near (engine Target / tape Stop 14 trades +$70.0k; engine Target / tape Bell 31 trades +$40.3k; opposite cases -$50.6k); selection: the engine takes 393 trades the tape does not (+$99.9k) and the tape 560 the engine does not (about +$34k) because exits free the book at different times.

## 2. Is it latency? NO. Tape order delay 0 / 50 / 150 / 500 / 1,000 ms changes H011 only from $182k to $166k. The tape at 0 ms already reads $182k against the engine $385k.

## 3. Engine vs tape, all the books I checked (2 lots)
| book | engine trades | ENGINE net (2 lots, $2.36 fee) | TAPE net 2 lots, order delay 0 ms | 50 ms | 150 ms (IR2 convention) | 500 ms | 1,000 ms | tape 150 ms / engine |
|---|---|---|---|---|---|---|---|---|
| H011 wrenko_20 fib15 25/90 | 2880 | $384,993 | $182,411 | $172,411 | $174,775 | $177,331 | $165,797 | 45% |
| H003 vsess_200 profile_va 25/150 | 1661 | $212,695 | $114,673 | $128,413 | $135,682 | $112,830 | $141,771 | 64% |
| H002 mom_20 vwap 25/150 | 2115 | $237,569 | $216,546 | $218,864 | $217,525 | $211,924 | $188,411 | 92% |
| F005 vol_1100 supertrend 12/150 | 762 | $115,697 | $74,470 | $74,630 | $74,870 | $71,270 | $72,310 | 65% |
| F006 lbrk profile nodes 25/120 | 500 | $127,730 | $99,522 | $99,482 | $93,782 | $115,412 | $111,621 | 73% |
| F018 cdr roc 25/60 | 457 | $66,521 | $31,510 | $28,140 | $24,000 | $16,399 | $16,509 | 36% |
| F019 NY dlt_70 mvote 20/60 | 8679 | $598,398 | $-24,438 | $-27,781 | $-57,598 | $-35,678 | $-65,903 | -10% |

## 4. Reading
- **F019 (NY AM dlt_70 momentum vote, 20/60): engine +$598k, tape NEGATIVE at every delay (-$24k at 0 ms, -$58k at 150 ms). It is a pure entry-timing artefact: rejected.**
- **F018 (cdr roc 25/60): tape $24-31k vs engine $66.5k: weak; F005 (vol_1100 supertrend 12/150): tape $71-75k (65% of engine): still positive; F006 (lbrk profile nodes 25/120): tape $94-115k (73-90% of engine): robust; H002 (mom_20 vwap 25/150): tape $189-219k vs engine $237.6k (about equal: its level is real, its 2026 weakness and $49.5k weekly DD stand); H003: tape $113-142k vs $213k; H011: tape $166-182k vs $385k (still large, positive).**
- The ten-book table (IRX_TEN_TABLE.md) and all earlier exact numbers are engine numbers: the 4 pt books (NY09, NY06-D, AS06 trigger, NP01, AS02) have signals that are not momentum bricks and smaller relative bias, but a 1 pt entry advantage is 25% of a 4 pt target: they need the same check. **I have not re-run those.**
- **Fix:** re-run the exact rows with every event timestamp shifted by +1 s (events stamped sec + 1: the engine then prices the order at the start of a second that is after the bar close). Needed for at least NY09 (IRR_NY09 and ladder), NY06-D, AS02, AS11 / AS06 ladder cells, NP01, F005, F006, H011, H002: 42 rows each; I have not queued them (class -3 is behind about 30,000 IRS rows): decision for the LEAD. Until then use the tape numbers as the realistic level and the engine as an upper bound.
- Not found: stop charging (engine stops fill at stop + slippage, -88.6 pt on a 90 pt stop), overlaps, duplicates (see IRX_H_AUDIT.md).
Null checks (date-shift 20 draws): not run (time); the tape 1-lot rows above are the cheap check.
