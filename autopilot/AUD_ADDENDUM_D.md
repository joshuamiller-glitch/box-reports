# AUD_ADDENDUM_D: audit of IRM ADDENDUM D (late entries, carry through the bell, corrected pull rows), 29 Nov 2026

Research only. Same checks as AUD_NUMBERS_AFTER_BUG.md: recount from stored files, replay of a few rows, conservation, sentinel grep. nice 10.

## TABLE FIRST (plain words)

| group | verdict | why |
|---|---|---|
| Bare / bell baseline rows in IRM_late_carry.csv (14 books) | STANDS | Same trade count, net and DD as my earlier recount of the stored tick-tape vectors (NY09 605 / 35,102 / 3,005, NY01 482 / 19,397 / 4,145, ...). |
| IRM_xcheck2.csv vs IRM_late_carry.csv | STANDS | 280 rows; trade count, net and DD in xcheck2 equal the csv on all 280. 279 of 280 agree with the IR2 scorer; the one miss (IR_AS04 carry_a 464 vs 466) is the stated design difference (unfilled order cancelled at the bell). |
| Carry rows, unlimited carry (carry_a): IR_NY01 4.7 to 10.3, IRC_NY06 1.9 to 5.6, IRC_AS02, IR_AS02 | STANDS (arithmetic and bookkeeping) | I re-ran IR_NY01, IRC_NY06, IR_AS02 with and without carry: 31,092 / 20 carried, 32,986 / 44 carried, 14,053 / 19 carried, equal to the csv. Conservation, see below. |
| Carry variants b (minutes), c (under-water test), d (tightened stop) | UNCHECKED against the scorer, mechanics same code path | The IR2 scorer has no such rule (replay only, as IRM says); the shared exit and fee code is the code I checked for carry_a. IRC_NY05 d75 "4.1" and IR_NY06 c50 "5.5" are replay-only leads. |
| Late-entry rows (N min, p75/p90/p95) | STANDS | Part of the 279 agreeing rows. Half-lot late rows (net scaled by 0.5 including the fee) are replay-only. |
| Corrected pull rows, direction ("some pull rules now beat baseline on NY10, NY05, NP03, AS02, NY07, AS04, IRR_NY09, IRC_NY05; worse on NY09, NY01, NP06") | STANDS | The sentinel fix works: across the 126 winners'-time pull rows (p75/p90/p95) the shortest hold of any pulled trade is 50 s, none under 5 s. Fixed-minute rows unchanged. Replay of 4 rows reproduced the csv exactly. |
| Corrected pull rows, three numbers quoted on the page | RELABEL | Page vs csv: IR_AS04 best pull 2.4 on the page, csv 3.3 (pull_scratch_p75, replay 3.3); IR_AS02 5.6 vs csv/replay 6.1 (pull_scratch_p95); IRR_NY09 16.7 (pull_scratch_p95) vs csv/replay 13.6 for that rule (the best pull row is pull_mkt_fix30m at 16.2). NY10 4.9, NY05 5.9, NP03 5.6, NY07 5.7, IRC_NY05 3.6 match. IRM to correct the page text. They are best-of-about-60 in-sample picks that give up income and fail fold B per IRM D7, so they stay leads. |
| "Cut15m (-75 pt) is the mildest rule that does not hurt" and other D6/D7 tables | UNCHECKED | Selection tables over many variants; not recomputed. The underlying replay bookkeeping is the checked code. |

## Carry conservation (carried trades, 3 books, carry_a vs nocarry)

- Trade count identical with and without carry (482 / 482, 849 / 849, 333 / 333); same entry timestamps; only the carried trades change (20, 44, 19), all other trades identical in exit time and net. No trade is lost or double counted across the bell and no two trades overlap in time.
- Per trade: net = gross - exit slippage - $4.84 fee, residual 0.0 on every trade; one fee per trade, one leg, lots in = lots out (no partials in carry).
- Session: carried exits fall at 12:00-15:59 ET (NY AM to NY PM, never after 16:00) and 02:00-08:29 ET (Asia to London); longest hold 6.1 h and 12.0 h.
- Day: every carried trade has the same trading date (ET +7 h) at entry and at exit, so putting its P&L in the entry day (what the page's worst-day uses) equals the exit day. DD by trade sequence 3,005 / 5,935 / 5,183 equals the DD by daily exit date for NY06 and AS02; for NY01 trade-sequence 3,005 vs daily 2,930.
- Weak point, not an error: the NY01 gain (+$11.7k, DD 4,145 to 3,005) comes from 20 trades (their bell exits lost -$12,247, carried they lost -$552); DD 3,005 is again one trade. Carry also keeps the book open in the PM session with no cross-book margin or overlap modelled.

## Sentinel / epoch grep in code/irm

Searched IRM_core, IRM_data, IRM_run, IRM_cfg, IRM_late_carry for -1, 0, 1e1x, 10**n, inf, nan mixed with ns timestamps. Time sentinels now: NEVER = 8e18 (below int64 max 9.22e18, above any epoch ns 1.7e18) for nextdec and tcarry; the winners'-time table uses 0 for "not enough winners" and every use tests t1 > 0 / tq > 0 first; lastfs = -1e15 ns and lastxs = -1e12 s are "long ago" sentinels subtracted from times (give large positive gaps, correct). Other -1 values are indices or unset-parameter flags, not compared with times. No other sentinel of the failing type found.

## What stands from ADDENDUM D

D0 answers on carry (NY AM and Asia books gain, NY PM cannot carry, build books not), on late entries (no rule validated), on bell-loss buckets (D1, same replay) and the pull-direction statement stand; the three pull ratios above need correcting; carry b/c/d and the D6/D7 selection tables are replay-only / unchecked. Exact-engine rows (IR_NY01 carry_a first) are still the real test.
