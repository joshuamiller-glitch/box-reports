# IR_NY09_OPTIONS (W-PLAN-AS, LEAD decision 2, 29 Nov 2026; research only): the two NY09 options for the build, with the cost side

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**Labels: EXACT ENGINE, 2 lots, alone, run-merged IRR_NY09, 42 months, weekly DD, engine fee basis; EARLIER 2023-04..2025-09, FORWARD 2025-10..2026-10. The candidates were found by the pick-on-EARLIER / read-on-FORWARD split; 11 rule variants were read on ONE history with 6 full stops in it, and the stop distances are not monotone (150: 38.9k, 120: 46.3k, 100: 41.0k, 90: 41.8k), so stop 120 is best-of-4 and NOT proven.** The relay decides what to ship.

## What changes and what does not
| | Option A: bare NY09 | Option B: NY09 + stop 120 pt + cutat 15 min / -75 pt |
|---|---|---|
| bars, thresholds R* / D*, trigger, seed (IR_NY09_BUILD_PACK.md, IR_NY09_SEED_TABLE.md) | as built | **unchanged** |
| entry | signal at the completing bar, market | unchanged |
| target | 4 pt | unchanged (4 pt) |
| resting stop | 150 pt | **120 pt** (only the resting stop distance changes; nothing in the bar rule or the bracket-size rule) |
| extra rule | none | **cutat**: ONE check at the first decision second at or after 15 minutes in the trade: if open P&L <= -75 pt (the decision is a market exit, not a resting order) exit at market. Engine key `cutat [15, 0.625]` with risk0 = 120 pt (0.625 x 120 = 75 pt), exit name `ExAlgoAll_cutat`. After the first check nothing else happens (at most once per trade); the target and the 120 pt stop stay |
| risk per full stop at 2 lots | 150 pt x $20 x 2 = $6,000 (-5.96k to -6.01k in the rows) | 120 pt x $20 x 2 = $4,800 (-4.71k to -4.80k in the rows) |
| max single loss so far | -6,012 | -4,802 (stop) / about -3.9k (a cut at -97 pt) |

## Result table (exact engine)
| | EARLIER trades / net / weekly DD / full stops / worst trade | FORWARD trades / net / weekly DD / full stops / worst trade / worst day | ALL net / DD / full stops |
|---|---|---|---|
| A bare | 469 / 26,948 / -9,057 / 4 / -6,012 | 175 / 11,997 / -5,805 / 2 / -5,992 / -5,835 | 38,945 / -9,057 / 6 |
| stop 120 alone | 469 / 31,548 / -6,672 / 5 / -4,802 | 177 / 14,752 / -4,329 / 2 / -4,797 / -4,555 | 46,300 / -6,672 / 7 |
| cutat 15 / -75 alone (4/150) | 469 / 26,798 / -8,206 / 2 / -6,012 | 177 / 14,502 / -5,204 / 1 / -5,992 / -5,835 | 41,300 / -8,206 / 3 |
| **B: stop 120 + cutat** | 469 / 28,383 / -6,996 / 4 / -4,802 | 177 / 15,782 / -3,924 / 1 / -4,712 / -4,555 | 44,165 / -6,996 / 5 |

## Cost side, trade by trade (644 base trades matched to the option rows by signal time)
**Stop 120 alone:**
- **Win rate unchanged:** 96.1% over 42 months (97.7% forward); the number of losing trades is 25 in both.
- **Exactly ONE trade out of 644 changes outcome:** a trade that ended at the bell (`UWTime`) in the base is stopped at 120 pt in the variant (early period; its own loss differs by -185 vs the base). **No forward trade changes outcome** (0 of 175). The 4 forward losers are the same 4 trades; the two full stops are the same two (1 Oct 2025, 3 Feb 2026) and lose 4,797 and 4,712 instead of 5,957 and 5,992.
- The +7.0k on matched trades over 42 months is nearly all arithmetic: $1,200 saved on each of the 6 full stops ($7.2k) minus 185. Trade count 646 vs 644: two extra signals are taken because a stop frees the slot earlier.
- **Cost:** none seen; the cost it WOULD have is a trade that goes 120-150 pt against and then comes back to the target or the bell: none in 42 months (the one `UWTime` -> `Stop` change is a bell loser).
- It changes only the stop distance in the order bracket (no bar / threshold / trigger rule).

**cutat 15 min / -75 pt:**
- Changes 4 of 644 trades: **3 full stops become cuts** (about -3.8k to -3.9k instead of -6.0k) and **1 would-be TARGET becomes a cut** (a +158 winner turned into a -3.93k loser: 25 Nov 2024 09:31, short, 97 pt against at the 15-minute check, price later recovered): the rule costs about 4.1k on that trade and saves about 2.2k each on the stops it catches. All 3 cut dates: 11 Jul 2024, 25 Nov 2024, 1 Oct 2025 (the stack, below). Forward: 1 cut (1 Oct 2025, +2,190 vs base).
- It is a single sampled check: a trade that is at -60 pt at minute 15 and runs to -150 later is not caught.

**Stack B (stop 120 + cutat):** forward net 15,782 (131% of A), forward DD -3,924 (A -5,805), forward full stops 1 (A 2), worst forward trade -4,712. Early period: net 28,383 (105% of A), DD -6,996. The 3 cuts (above) replace two stops and cost one winner. In B a cut leaves at about -97 pt (the decision is at the first check after 15 min, when price is already beyond -75), so the saving versus a 120 stop is only about $0.9k per case: the stack's forward edge over stop 120 alone (15.8k vs 14.8k) is ONE trade (1 Oct 2025).

## Which to ship (facts, not a decision)
- A is the tested base (NY09 forward +12.0k, DD -5.8k, 2 stops).
- Stop 120 alone has the smallest change (one parameter), the largest effect on worst loss (-6.0k -> -4.8k at 2 lots), no changed forward outcomes, and no extra logic; its evidence is a 4-point sweep on 6 full stops.
- The cutat adds a manager (once per trade, 1-second decision) for one more rescued stop; it also turns one winner into a loss. A reasonable mild choice is stop 120 alone; B adds the cut.
- Vectors for both options (last 10 trades each; the 3 cut trades with entry / exit prices): `IR_NY09_OPTIONS_VECTORS.md`. Bars and seed are the NY09 ones (IR_NY09_BUILD_PACK.md / IR_NY09_SEED_TABLE.md): only the stop distance and the one check differ.
