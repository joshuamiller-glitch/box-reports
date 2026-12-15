# Give-back, state-only table, Asia and London (EX-LON v1)

**No pack unless Josh asks.** This is the simplest version of the give-back question, as a plain table. It is a reading table, not a layer, and it did not come from a model: models trained with the momentum, first-passage, robust-speed and band-chain inputs did not beat it on the unseen months (see the one-line verdict at the end).

**What "right" means here:** the trade ends below its open result at the moment of the fire (a trade in profit that gives some back). Right share = share of fires where that happens. **Half-target proxy:** the segment is the trade between the floor second (best open result at least 0.4 x the book half-sale level) and the second the open result reaches the half-sale level, with open result above 0; the half-sale level per book is from EX-GATE HALF_SALE_LEVELS_PER_BOOK_EXGATE_v1.csv (a half-target proxy, not the live half-sale rule itself).

**Cell** = book x side x time in trade (0-1, 1-5, 5-15, 15-30, 30-60, over 60 min) x open result as a share of the book half-sale level (0-25%, 25-50%, 50-75%, 75-100%, over 100%). A trade fires once per cell, at the first second it is in the cell. Cells are chosen on trades before 2026-05-01 (at least 30 fires, ranked by shrunk right share), then read unchanged on the last six months (from 2026-05-01 to the 2026-10-31 cap), first, and on all trades pooled (the pooled row includes the selection period and is in-sample). Shrunk right = (right x n + base x 25) / (n + 25), base = the average give-back rate over the segment rows of that session. Fires per 100 = fires per 100 trades of the session in that window. Target touched = share of those fires whose trade later ended at the target.

**Firing floor:** the set must act on at least 5 trades per 100. A single cell never does; the last line of each table gives the top-10 set together (a trade fires once, at its first second in any of the 10 cells).

## Asia (2525 trades in the last six months, 6894 pooled; base give-back rate 0.495; 208 cells scanned)

| # | Cell | Last six months: fires / right / shrunk / fires per 100 / target touched % | Pooled: fires / right / shrunk / fires per 100 / target touched % |
|---|---|---|---|
| 1 | AS-PNF, short, 1-5 min, open 25-50% | 81 / 0.741 / 0.683 / 3.21 / 0.0 | 188 / 0.723 / 0.697 / 2.73 / 0.0 |
| 2 | AS-PNF, short, 0-1 min, open 25-50% | 38 / 0.789 / 0.673 / 1.50 / 0.0 | 104 / 0.750 / 0.701 / 1.51 / 0.0 |
| 3 | AS-PNF, short, 0-1 min, open 0-25% of half level | 18 / 0.778 / 0.614 / 0.71 / 0.0 | 59 / 0.763 / 0.683 / 0.86 / 0.0 |
| 4 | AS-PNF, short, 1-5 min, open 0-25% of half level | 55 / 0.818 / 0.717 / 2.18 / 0.0 | 135 / 0.748 / 0.709 / 1.96 / 0.0 |
| 5 | AS-PNF, short, 5-15 min, open 50-75% | 47 / 0.638 / 0.589 / 1.86 / 0.0 | 133 / 0.662 / 0.635 / 1.93 / 0.0 |
| 6 | AS-PNF, short, 1-5 min, open 50-75% | 72 / 0.750 / 0.684 / 2.85 / 0.0 | 140 / 0.714 / 0.681 / 2.03 / 0.0 |
| 7 | AS-PNF, short, 1-5 min, open 75-100% | 48 / 0.708 / 0.635 / 1.90 / 0.0 | 86 / 0.709 / 0.661 / 1.25 / 0.0 |
| 8 | AS-PNF, short, 0-1 min, open 50-75% | 25 / 0.840 / 0.668 / 0.99 / 0.0 | 65 / 0.754 / 0.682 / 0.94 / 0.0 |
| 9 | AS-PNF, short, 5-15 min, open 75-100% | 36 / 0.556 / 0.531 / 1.43 / 0.0 | 88 / 0.625 / 0.596 / 1.28 / 0.0 |
| 10 | AS-PNF, short, 5-15 min, open 0-25% of half level | 42 / 0.833 / 0.707 / 1.66 / 0.0 | 151 / 0.689 / 0.661 / 2.19 / 0.0 |
| set | top-10 cells together | 112 / 0.759 / 0.711 / 4.44 / 0.0 | 298 / 0.708 / 0.692 / 4.32 / 0.0 |

Floor: top-10 set acts on 4.4 trades per 100 in the last six months (below the 5 per 100 floor).

## London (909 trades in the last six months, 2998 pooled; base give-back rate 0.461; 116 cells scanned)

| # | Cell | Last six months: fires / right / shrunk / fires per 100 / target touched % | Pooled: fires / right / shrunk / fires per 100 / target touched % |
|---|---|---|---|
| 1 | LO-BOND, short, over 60 min, open 0-25% of half level | 15 / 0.400 / 0.438 / 1.65 / 0.0 | 72 / 0.611 / 0.572 / 2.40 / 0.0 |
| 2 | LO-BOND, short, 15-30 min, open 0-25% of half level | 52 / 0.519 / 0.500 / 5.72 / 0.0 | 177 / 0.582 / 0.567 / 5.90 / 0.0 |
| 3 | LO-BOND, short, 30-60 min, open 0-25% of half level | 37 / 0.541 / 0.508 / 4.07 / 0.0 | 146 / 0.582 / 0.564 / 4.87 / 0.0 |
| 4 | LO-BOND, short, 15-30 min, open 25-50% | 60 / 0.483 / 0.477 / 6.60 / 0.0 | 198 / 0.551 / 0.540 / 6.60 / 0.0 |
| 5 | LO-BOND, short, over 60 min, open 50-75% | 10 / 0.100 / 0.358 / 1.10 / 0.0 | 67 / 0.522 / 0.506 / 2.23 / 0.0 |
| 6 | LO-BOND, short, 5-15 min, open 0-25% of half level | 67 / 0.388 / 0.408 / 7.37 / 0.0 | 202 / 0.505 / 0.500 / 6.74 / 0.0 |
| 7 | LO-BOND, short, 30-60 min, open 25-50% | 36 / 0.472 / 0.467 / 3.96 / 0.0 | 157 / 0.541 / 0.530 / 5.24 / 0.0 |
| 8 | LO-BOND, short, over 60 min, open 25-50% | 11 / 0.182 / 0.375 / 1.21 / 0.0 | 70 / 0.514 / 0.500 / 2.33 / 0.0 |
| 9 | LO-CRUDE, short, 30-60 min, open 0-25% of half level | 10 / 0.500 / 0.472 / 1.10 / 10.0 | 42 / 0.571 / 0.530 / 1.40 / 9.5 |
| 10 | LO-BOND, short, 15-30 min, open 50-75% | 55 / 0.382 / 0.406 / 6.05 / 0.0 | 162 / 0.494 / 0.489 / 5.40 / 0.0 |
| set | top-10 cells together | 119 / 0.420 / 0.427 / 13.09 / 0.8 | 399 / 0.519 / 0.515 / 13.31 / 1.0 |

Floor: top-10 set acts on 13.1 trades per 100 in the last six months (meets the 5 per 100 floor).

## Reading notes

- Asia: the whole top 10 is one book and side (AS-PNF short), mostly in the first 15 minutes, and none of those trades touches the target (0.0%), so these are trades in profit that mostly end as small or losing trades. The set holds up on the last six months (right 0.759, shrunk 0.711 against a base of 0.495) but acts on 4.4 per 100, just under the 5 per 100 floor; a wider set (more cells) is needed to reach it, which I have not built.
- London: the cells chosen on trades before 2026-05-01 do NOT hold up on the last six months: the top-10 set gives right 0.420 (shrunk 0.427) against a base of 0.461, i.e. no better than the average (pooled 0.519 is in-sample). It meets the floor (13.1 per 100) but has no skill on unseen months. Treat the London table as reading only.
- A cell is a count of fires, not a rule; no stop or cut is attached to it.

## Verdict (one line)

No give-back member (trees, logistic, extra-trees with momentum, first-passage, robust-speed and band-chain inputs, London and Asia, giveback and giveback_hi) beat the state-only or random-second rows on the unseen months; London best new member was +0.036 over state-only on one split and not reproduced on the other, Asia was below random-second on both. Families tried: 3 new (lgbm_all, logit_all, et_all) x 2 sessions x 2 questions plus the earlier baselines (state, first-second, random-second, lgbm, et, logit). Independent state-only baseline from EX-GATE (GIVEBACK_STATE_ONLY_EXGATE_v1.md): Asia right 0.577 test / 0.551 last six months, London 0.383 / 0.352.

Files: serverC /mnt/l2/l2vast/_work_exlon/GB_STATE_MD.json (numbers behind the tables), gb_md.py.
