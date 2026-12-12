# DAY-LOSS-LIMIT, NY SIDE, ON THE EXACT NY AM TRADES (EX-NYPM, 12 Dec 2026; relay question 39; description only)
Exact: EXGATE_NYAM_K10_item2_ON_trades.csv (cap 10k, 607 days, net income 1,387,574; the file has no WL05). Rule tested = variant A: no new NY AM entry once the day's REALISED closed net P/L of the entries taken is at or below -X; open trades run to their exit; re-evaluated at each entry time. Banked-half and mark-to-market variants need prints: not tested on exact. NY PM: no exact trade file; the v1 path results stand (NY-only 20k: +14k, 30k: -1k, 40k: 0 on 32 weeks).
| limit X | income | change vs base | worst day (base -29,825) | days the limit fires | 15 worst days sum (base -312,191) |
|---|---|---|---|---|---|
| 10,000 | 1,365,830 | -21,743 | -24,716 | 73 | -251,438 (+60.8k) |
| 15,000 | 1,365,853 | -21,720 | -26,441 | 23 | -286,659 (+25.5k) |
| 20,000 | 1,387,943 | +368 | -31,200 (worse) | 6 | -310,087 (+2.1k) |
| 30,000 | 1,387,574 | 0 | -29,825 | 0 | -312,191 |
READ: on exact NY AM the day limit is NOT a lead: the tight limits (10k, 15k) cost 21.7k of income over 607 days for 5.1k / 3.4k off the worst day (the 15-worst-days gain of 61k / 26k is real but costs the same 21.7k, about a third of a dollar per dollar saved); 20k is flat income with a worse worst day (-31.2k: dropping later entries removed a winner that had offset the loss); 30k never fires. The earlier path-based NY-only gain at 20k (+14k, 32 weeks) was an in-sample result and does not appear in the exact history (+0.4k). A limit near 10k is an insurance purchase of about -21.7k history for a worst day 5k better, not a lead; note the cap already holds every loss near -10k.
Half stability: not computed here (limit 10k and 15k sign is the same in income across the file; cost -21.7k both).
