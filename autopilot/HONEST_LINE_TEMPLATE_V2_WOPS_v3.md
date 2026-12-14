# HONEST_LINE_TEMPLATE_V2_WOPS_v3 (ladder rows 8 to 14 added; half-level items ENABLED from EX-GATE's table; W-OPS, 14 Dec 2026; research only): the BEHAVIOUR page per V2 pack (order 2240Z item 5). Replaces v1 (v1 stays as sent). A description of what the pack does on the training trades so Josh can see whether it behaves like a trader. Not a score; no pack is gated on it; no income line.

## The page (per session, per dial LOW / MEDIUM / HIGH; default dial first)
1. HOW OFTEN THE COMMITTEE KEEPS EACH SHARE: over all seconds of the training trades (trade-weighted: each trade counts once), the share of seconds at which the committee keep is 1, 2/3, 1/2, 1/3, 0. Also by trade phase (first 60 s; before +0.25 of the target; 0.25 to 0.5; after the half level).
2. WHEN: for each trade the first second at which the committee's keep falls below 1 (first reduction), the first second below 1/2, and the close second if any; distribution (median, quartiles) in seconds from the fill and as a fraction of the way to the target.
3. THE FIXED HALF LEVEL (EX-GATE's half-sale level per book, posted by EX-GATE: `half_level_R` per book and, per live trade, the second the fixed rule sold): 
   - share of trades where the committee ACTED (first reduction) BEFORE the fixed half level was reached;
   - share where it still held EVERYTHING (keep 1) when the fixed half level was reached;
   - share where at the half level its keep was 1/2 (it would reproduce the sale), below 1/2 (it would sell MORE), above 1/2 but below 1 (it would sell LESS);
   - share of trades that never reached the half level.
4. STOP VERSUS TARGET: the median second of the first reduction on trades that ended at the original STOP versus trades that ended at the TARGET (and a third column: ended by the time limit or other exit), with the count of trades in each.
5. STOP MOVES: share of trades with a stop move to entry / tighten_2 / tighten_1, and the median second of each.
6. WHAT IT DID NOT DO: share of trades where the committee never acted; share closed by `close`; share where fewer than S voters existed (the committee does not act; fixed rules stay).
7. DIRECTION LINE: one sentence: "the committee is more / less protective than the fixed half sale on average by x lots-share points at the half level, and reduces earlier on trades that later ended at the stop by y seconds (median)."

## Table form
| dial | N trades | keep share of seconds: 1 | 2/3 | 1/2 | 1/3 | 0 | acted before half level % | holding all at half level % | keep at half level lower / equal / higher than 1/2 % | median first-reduction second: ended at stop | ended at target | other | stop moves entry / t2 / t1 % | never acted % | closed % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|


## LADDER ROWS (order 2330Z; keep_mode = ladder; per session and per dial; description, not a score; no gate)
8. RUNG FIRING: for PAY, PROTECT, OUT (and the stop orders): share of trades where the rung fired, and the median second (and quartiles) from the fill; for OUT the share by branch (failed break, straight to stop, ends at stop while red) and the share by the urgent form.
9. ANY REDUCTION BEFORE THE FIXED HALF LEVEL: the share of trades with any sale or close before the open result reached the book's half level (EX-GATE's half level per book; for trades that never reach it, say so).
10. STOP-OUTS: of the trades that ended at the original stop (bare), the share that were REDUCED or CLOSED first (any sale or close order before the stop), and the median number of seconds before the stop; the share where the stop was moved first.
11. TARGET TRADES, THE COST SIDE (said plainly): of the trades that reached the Target, the share that had been reduced (PAY or PROTECT sold) BEFORE the Target, and the median fraction of the lots already sold at the Target; the share closed by OUT before the Target.
12. LET IT RUN: the number and share of seconds (and of trades) where the veto blocked a PAY or PROTECT condition that would otherwise have held; the share of PAY / PROTECT opportunities (K seconds of the condition without the veto) that the veto removed.
13. SIDE BY SIDE with the formula candidate (keep_mode = formula): the same rows 1 to 7 for the formula pack and 8 to 12 for the ladder pack on the same trades.
14. Disabled rungs: say which rungs are disabled and why; the rows above are then stated for the enabled rungs only.

## Rules
- Out-of-fold policy replay on the training trades (or the final-model sequences, labelled as in-sample); say which.
- Bare-state trades: the committee runs with the policy of design page r13 section 5.10 from the fill to the exit; actions feed back (the position moves down); state it.
- No dollars, no income, no ranking of packs; the entry-set effect note applies to any later income line.
- HALF LEVELS ARE POSTED: EX-GATE's HALF_SALE_LEVELS_PER_BOOK_EXGATE_v1.csv gives per book the half level in R (0.5 x target_R; all 22 K15 books sell HALF the lots at 0.5 of the target) and the median / p25 / p75 second of the base sale; the table is copied in design page r15, section 5.10 addendum 2. Item 3 uses the per-book half level: 'reached the half level' = the first second the open result is at or above half_sale_level_R of the trade's book; 'the fixed rule's second' on a bare training trade = that second (the bare replay has the fixed sale off); for LIVE trades the actual second of the sale is the log's `half_sale_second` once the relay posts it. Compare the committee's first-reduction second with the table's median second of the base sale per book as a reading aid.
- W-OPS writes the generator script when the first real pack exists (inputs: the pack's sequences or the policy replay, trades with outcome class stop / target / other, half-sale second per trade).
