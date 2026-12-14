# HONEST_LINE_TEMPLATE_V2_WOPS_v1 (W-OPS, 14 Dec 2026; research only): the one honest line per V2 pack (order 2200Z item 4). A description of behaviour on the training trades, not a score and not an income line.

## The line (fill every blank from a file; no number without its file)
"On N bare training trades (months A to B) the committee, run with the policy of design page r10 section 5.10 at dial D, differs from the fixed half sale (sell half of the lots at +0.5 of the target, stop to entry after it) as follows: at the second the fixed rule sells, the committee's keep is LOWER than 1/2 on p1 % of trades (it would have sold MORE), EQUAL to 1/2 on p2 % (it would reproduce the sale), HIGHER than 1/2 on p3 % (it would have sold LESS or nothing); on p4 % of trades the committee has already sold or closed BEFORE the fixed rule's second; on p5 % it never reaches the half-sale level and so never meets the fixed rule; the committee's close orders: p6 % of trades; stop moves: p7 % entry, p8 % tighten_2, p9 % tighten_1. Median held share at the fixed rule's second: x. Direction: the committee is MORE (less) protective than the fixed rule on average by d lots-share points."

## Inputs needed (all exist per pack)
1. `test_sequences.csv` (or the out-of-fold policy replay on the training trades) with the carried state and `fired`; per trade: the committee keep at each second, the share held (lots_after / initial lots).
2. The fixed half-sale second per trade (EX-GATE's engine table; for the bare replay the half sale is OFF, so the second at which the BASE rule would have sold is the first second the open result reaches +0.5 of the target: stated by EX-GATE per trade as `half_sale_second_from_fill`).
3. Trades list with initial lots, so that the share is in lots.

## Table form (one row per dial)
| dial | N trades | keep at the fixed second: lower % | equal % | higher % | sold/closed earlier % | never reaches the level % | close orders % | stop_entry % | tighten_2 % | tighten_1 % | median held share at the fixed second |
|---|---|---|---|---|---|---|---|---|---|---|---|

## Rules
- Description only; income is not shown (order 1955Z); the entry-set effect note applies to any later income line.
- Say which trades: training trades out of fold, or the final-model sequences; the final-model scores are in-sample for those trades.
- When fewer than S voters exist for a question the committee does not act and the line says "the committee does not act in this session; the fixed rules stay".
- The line is computed by a small script written when the first retrained pack exists (W-OPS); the sample odds pack carries no half-sale second, so no number is given for it.
