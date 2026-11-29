# IRV_ORIGINAL_RANKING_FORWARD (same as section 5 of IRV_WAVE_VALIDATION.md; IRV_ agent, 29 Nov)

## 5. Original IR ranking, same forward test (order 1036Z; section also in IRV_ORIGINAL_RANKING_FORWARD.md)

**Pool, plainly.** The books were not picked from the 40: W-PLAN-AS screened 395 stored event files, 2,248,416 (cell, session, version, bracket) combinations at stage 1 (19,121 passes = 0.85%, which is about the 1.1% a no-edge pool also passes), then a chance-charged stage 2 (NY AM: 586 gate passers real vs 357-448 on shuffled copies, 1.3-1.6x; 24 vs 6-8 with <= 1 stop per 100, 3x) and took about 40 manifest books; the IR2 tick-tape grid then scored each book at 5 entry orders x 8 targets x 5 stops. **My forward test uses that manifest pool (40 books x 200 cells = 8,000 cells per exit, 33 IR_ books + IRR_NY09, IRC_NY05, IRC_NY06, IRC_AS02, IRC_NY01, IRR_NY10, IRR_NP06). The books were chosen by W-PLAN-AS on ALL months, so this is NOT a clean holdout of the book choice: it tests only whether the best entry order / bracket cell of each book, picked on early months, holds on later ones.** A clean test of the book choice needs W-PLAN-AS's stage 1 and 2 re-run on months through 2025-06 / 2025-09 (not done).

Method: TT-IR2 trade vectors (IR2_rank_ev.pkl 60-min exit, IR2_rank_ev_bell.pkl bell exit; the IRR / IRC books re-run by me with the same scorer, irv/IRV_origrank_*.pkl), 150 ms, 1 lot, $4.84. Training gates as for the wave: net > 0, both halves > 0, last 6 and last 3 training months > 0, walk-forward >= 0.58, >= 100 trades; rank by net / trade-level max DD; each book's best cell; forward = trades exiting after the cut. FORWARD months: 2025-07..2026-10 (16) and 2025-10..2026-10 (13). Verdict rule: HOLDS = forward net per month >= 70% of in-sample net per month and net > 0; LOWER = positive but below 70% of the in-sample monthly rate; LUCK = net <= 0 or about zero.

Group result (books ranked by training ratio, top 10 books of 28-35 passing):

| exit | cut | top-10 books positive forward | median ratio in-sample | median ratio forward |
|---|---|---|---|---|
| 60 min | through 2025-06 | 8 of 10 | 6.9 | 0.4 |
| 60 min | through 2025-09 | 7 of 10 | 6.4 | 1.7 |
| bell | through 2025-06 | 7 of 10 | 8.4 | 0.5 |
| bell | through 2025-09 | 7 of 10 | 8.8 | 1.4 |

Forward ratios are lower partly because the forward window is short (13-16 months) and one full stop (-$3,005) sets the DD; the per-month income check in the verdict column removes that effect.

| book (best training cell, 60-min exit, cut 2025-09; TT-IR2) | rank among books at the cut | ratio in-sample (30 months) | forward 13 months: net / max DD / full stops | forward ratio | income per month, forward vs in-sample | verdict |
|---|---|---|---|---|---|---|
| IR_NY09 stop-market 4/150 | 1 | 12.3 | $9,593 / $3,005 / 1 | 3.2 (4.0 at the 2025-06 cut) | $738 vs $772 | **HOLDS** (income; ratio lower because the one stop is the whole DD) |
| IR_NY07 market 4/150 | 14 | 4.2 | $7,992 / $5,484 / 3 | 1.5 | $615 vs $418 | HOLDS (weak in-sample) |
| IR_NY06 market 4/150 | 12 | 5.0 | $5,999 / $4,307 / 1 | 1.4 | $461 vs $523 | HOLDS (income), ratio 1.4 |
| IR_NY01 limit 1 pt 12/150 | 4 | 7.2 | $12,644 / $6,639 / 6 | 1.9 | $973 vs $1,006 | HOLDS (income); DD 60% higher than in-sample |
| IR_AS02 limit 0 8/120 | 9 | 5.4 | -$1,201 / $4,363 / 2 | -0.3 | -$92 vs $232 | **LUCK** (bell exit: -$6,487, ratio -0.7) |
| IR_NY10 stop-market 8/150 | 8 | 5.4 | $11,975 / $6,392 / 5 | 1.9 | $921 vs $891 | HOLDS |
| IR_NP03 stop-limit 25/60 | 5 | 7.1 | $7,022 / $4,677 / 21 | 1.5 | $540 vs $916 | **LOWER** (bell 1.2; 24 stops) |
| IR_NP06 stop-limit 4/150 | fails training gates (ratio 2.1) | 2.1 | bell: $14,595 / $3,005 / 1 | 4.9 | $1,123 vs $355 | forward better than in-sample (HOLDS if it were picked) |
| IR_NY05 market 25/120 | 10 | 5.2 | -$2,556 / $23,483 / 27 | -0.1 | -$197 vs $1,700 | **LUCK** (wide-target, 27-78 full stops) |
| IRR_NY09 stop-limit 6/90 (published 4/150 stop-market not the training best) | 2 | 10.2 | $13,389 / $1,810 / 4 | 7.4 (1.8 at the 2025-06 cut, 24 stops with a 20/90 bracket) | $1,030 vs $851 | HOLDS at the 2025-09 cut; LOWER at 2025-06 (different bracket won) |
| IRC_NY05 market 25/60 | 7 | 5.4 | -$10,551 / $23,709 / 71 | -0.4 | -$812 vs $1,319 | **LUCK** |
| IRC_NY06 market 25/120 | 13 | 4.7 | $9,865 / $11,759 / 19 | 0.8 | $759 vs $1,422 | **LOWER** |
| IRC_AS02 limit 1 pt 15/120 | 25 | 1.4 | $707 / $5,937 / 2 | 0.1 | $54 vs $231 | **LUCK** (bell stop-market 25/45: forward ratio 1.7 but in-sample 2.6) |

Reading: the wide-stop, small-target NY AM books (NY09, IRR_NY09, NY10, NY01, NY06, NY07) keep their monthly income forward (income ratios 0.9-1.5) and their forward ratios are 1.4-7.4 against in-sample 4-12; the 25-point-target books (NY05, IRC_NY05, IRC_NY06, NP03) and the Asia books AS02 / IRC_AS02 do not hold. NY09 ranks first of all books and cells in the training months at both cuts (60-min and bell), and still earns $740 a month forward; its forward ratio is 3.2-4.0 only because one -$3,005 full stop (2 Mar 2026) falls in the window. IRR_NY09 forward exact-engine rows (item 3) are with W-PLAN-AS and not covered here. Files: irv/IRV_origfwd_cells.csv, IRV_origfwd_books.csv.

## Status

The 8 finest bar configs of the wave re-run were stopped and are not in the pool. Files: irv/IRV_recount_table.csv, IRV_delay.csv, IRV_overlap.csv, IRV_prefix.csv, IRV_concat.csv, IRV_forward_all_{24,27,30}.csv, IRV_forward_top20_{24,27,30}.csv, IRV_origfwd_*.csv, code/irv/*.


