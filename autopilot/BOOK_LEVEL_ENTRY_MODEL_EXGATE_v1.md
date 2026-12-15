# BOOK_LEVEL_ENTRY_MODEL_EXGATE_v1 (EX-GATE; is the model's skill inside KO-FIB and NY-OFI a book-level model of its own? research only; no profit tables)
## Plain answer
NO usable gain over what the pooled pack already does inside the book, and the skill that exists is mostly the TIME OF SESSION. Inside KO-FIB (Asia) and NY-OFI (NY AM), a model trained ONLY on that book's entries separates stops from non-stops at 10 per 100 about as well as the pooled pack restricted to the book (KO-FIB test pooled 0.818 against 0.824, last six months 0.794 against 0.803; NY-OFI 0.756 against 0.866 and 0.689 against 0.763), both well above the book's own base on KO-FIB (0.68-0.72), and the 3-minute rule inside the book separates less and less consistently (KO-FIB test pooled flagged 0.73-0.75 against 0.65-0.68 unflagged, but 0.643 against 0.725 in the last six months, the wrong way round; NY-OFI last six months 0.683 against 0.577, test pooled 0.62-0.70 against 0.59-0.63). The never-seen window cannot say anything: KO-FIB 63 entries (6 flags at 10 per 100), NY-OFI 7.
## Setup
Unit = the book. Books: KO-FIB (Asia, both sides: 1,068 entries to 2026-12-09, 598 full stops, 63 added rows) and NY-OFI (NY AM, both sides: 564 entries, 311 full stops, 7 added rows; NY-OFI has no target, so 'target trades flagged' is none; 'good entries lost' = flagged entries whose bare trade ended in profit, bare R > 0, as a share of all such entries of the book). Models: (1) WITHIN-BOOK = the pack's pair (LightGBM + logistic) with the pack's inputs (book flags removed) trained only on the book; (2) the POOLED PACK = the same pair trained on all books of the session (Asia all books, NY AM non-fade), its scores restricted to the book's entries; (3) BOOK BASE = random flags at the same count (the book's full-stop share, no discrimination); (4) the 3-MINUTE RULE inside the book at its own flags. Flags = the top 10 / 20 / 30 per 100 of the BOOK'S entries in the window by score. Windows: temporal (cuts 2025-12-16, 2026-02-19, 2026-04-15, train before, test after, 5 seeds; the table shows the mean over the three cuts and five seeds; last six months first), entry-month folds (within-book out of fold, 3 seeds; pooled = the pack's own out-of-fold scores), NEVER-SEEN (train on lab entries to 10-30, test on the added rows; 5 seeds).
## Rule rows (3-minute rule inside the book, its own flag count)
(see the section below the tables)

## Tables (mean over cuts and seeds; flags are per 100 of the book)
| book | window | period (n, book base) | model | flags per 100 | right (full-stop share of flagged) | unflagged | caught (b) | target trades flagged | good entries (bare R > 0) lost |
|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | within-book model | 10 | 0.794 | 0.706 | 0.112 | 0.117 | 0.061 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | pooled pack restricted to the book | 10 | 0.803 | 0.705 | 0.113 | 0.156 | 0.081 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | book base (random flags) | 10 | 0.757 | 0.710 | 0.107 | 0.083 | 0.093 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | within-book model | 20 | 0.809 | 0.691 | 0.228 | 0.239 | 0.133 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | pooled pack restricted to the book | 20 | 0.799 | 0.694 | 0.225 | 0.285 | 0.148 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | book base (random flags) | 20 | 0.739 | 0.709 | 0.209 | 0.166 | 0.179 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | within-book model | 30 | 0.823 | 0.669 | 0.343 | 0.331 | 0.189 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | pooled pack restricted to the book | 30 | 0.808 | 0.675 | 0.337 | 0.405 | 0.210 |
| KO-FIB | temporal 3 cuts x 5 seeds | last six months (228, 0.715) | book base (random flags) | 30 | 0.738 | 0.705 | 0.308 | 0.310 | 0.275 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | within-book model | 10 | 0.818 | 0.662 | 0.121 | 0.079 | 0.045 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | pooled pack restricted to the book | 10 | 0.824 | 0.661 | 0.122 | 0.109 | 0.065 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | book base (random flags) | 10 | 0.661 | 0.679 | 0.098 | 0.106 | 0.105 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | within-book model | 20 | 0.805 | 0.645 | 0.237 | 0.196 | 0.116 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | pooled pack restricted to the book | 20 | 0.814 | 0.643 | 0.240 | 0.223 | 0.122 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | book base (random flags) | 20 | 0.655 | 0.683 | 0.193 | 0.206 | 0.208 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | within-book model | 30 | 0.797 | 0.626 | 0.352 | 0.302 | 0.190 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | pooled pack restricted to the book | 30 | 0.812 | 0.620 | 0.359 | 0.335 | 0.182 |
| KO-FIB | temporal 3 cuts x 5 seeds | test pooled (390, 0.677) | book base (random flags) | 30 | 0.664 | 0.683 | 0.294 | 0.306 | 0.308 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | within-book model | 10 | 0.841 | 0.701 | 0.119 | 0.092 | 0.048 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | pooled pack restricted to the book | 10 | 0.826 | 0.702 | 0.117 | 0.138 | 0.071 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | book base (random flags) | 10 | 0.725 | 0.714 | 0.102 | 0.080 | 0.101 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | within-book model | 20 | 0.812 | 0.690 | 0.229 | 0.230 | 0.119 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | pooled pack restricted to the book | 20 | 0.848 | 0.681 | 0.239 | 0.241 | 0.125 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | book base (random flags) | 20 | 0.710 | 0.716 | 0.200 | 0.184 | 0.196 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | within-book model | 30 | 0.799 | 0.679 | 0.333 | 0.402 | 0.208 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | pooled pack restricted to the book | 30 | 0.809 | 0.675 | 0.337 | 0.414 | 0.214 |
| KO-FIB | entry-month folds | last six months (228, 0.715) | book base (random flags) | 30 | 0.716 | 0.715 | 0.299 | 0.345 | 0.298 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | within-book model | 10 | 0.773 | 0.523 | 0.140 | 0.193 | 0.069 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | pooled pack restricted to the book | 10 | 0.790 | 0.522 | 0.143 | 0.196 | 0.066 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | book base (random flags) | 10 | 0.567 | 0.546 | 0.103 | 0.098 | 0.104 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | within-book model | 20 | 0.765 | 0.494 | 0.279 | 0.346 | 0.140 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | pooled pack restricted to the book | 20 | 0.791 | 0.488 | 0.289 | 0.333 | 0.127 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | book base (random flags) | 20 | 0.534 | 0.552 | 0.195 | 0.173 | 0.209 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | within-book model | 30 | 0.748 | 0.462 | 0.410 | 0.507 | 0.231 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | pooled pack restricted to the book | 30 | 0.765 | 0.455 | 0.419 | 0.500 | 0.212 |
| KO-FIB | entry-month folds | pooled (1005, 0.548) | book base (random flags) | 30 | 0.545 | 0.550 | 0.299 | 0.275 | 0.306 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | within-book model | 10 | 0.800 | 0.740 | 0.102 | 0.100 | 0.075 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | pooled pack restricted to the book | 10 | 0.833 | 0.737 | 0.106 | 0.083 | 0.062 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | book base (random flags) | 10 | 0.767 | 0.744 | 0.098 | 0.100 | 0.087 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | within-book model | 20 | 0.846 | 0.720 | 0.234 | 0.167 | 0.125 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | pooled pack restricted to the book | 20 | 0.769 | 0.740 | 0.213 | 0.250 | 0.188 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | book base (random flags) | 20 | 0.708 | 0.756 | 0.196 | 0.250 | 0.237 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | within-book model | 30 | 0.779 | 0.732 | 0.315 | 0.350 | 0.263 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | pooled pack restricted to the book | 30 | 0.789 | 0.727 | 0.319 | 0.333 | 0.250 |
| KO-FIB | NEVER-SEEN | new rows (63, 0.746) | book base (random flags) | 30 | 0.747 | 0.745 | 0.302 | 0.300 | 0.300 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | within-book model | 10 | 0.689 | 0.617 | 0.107 | none (no target) | 0.093 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | pooled pack restricted to the book | 10 | 0.763 | 0.609 | 0.118 | none (no target) | 0.071 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | book base (random flags) | 10 | 0.622 | 0.624 | 0.097 | none (no target) | 0.107 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | within-book model | 20 | 0.695 | 0.605 | 0.228 | none (no target) | 0.189 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | pooled pack restricted to the book | 20 | 0.688 | 0.607 | 0.225 | none (no target) | 0.198 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | book base (random flags) | 20 | 0.568 | 0.638 | 0.186 | none (no target) | 0.240 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | within-book model | 30 | 0.667 | 0.605 | 0.322 | none (no target) | 0.280 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | pooled pack restricted to the book | 30 | 0.671 | 0.603 | 0.324 | none (no target) | 0.300 |
| NY-OFI | temporal 3 cuts x 5 seeds | last six months (93, 0.624) | book base (random flags) | 30 | 0.607 | 0.631 | 0.293 | none (no target) | 0.307 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | within-book model | 10 | 0.756 | 0.618 | 0.121 | none (no target) | 0.074 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | pooled pack restricted to the book | 10 | 0.866 | 0.606 | 0.138 | none (no target) | 0.041 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | book base (random flags) | 10 | 0.582 | 0.637 | 0.093 | none (no target) | 0.117 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | within-book model | 20 | 0.752 | 0.602 | 0.238 | none (no target) | 0.145 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | pooled pack restricted to the book | 20 | 0.755 | 0.601 | 0.239 | none (no target) | 0.148 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | book base (random flags) | 20 | 0.596 | 0.641 | 0.188 | none (no target) | 0.221 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | within-book model | 30 | 0.723 | 0.593 | 0.344 | none (no target) | 0.225 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | pooled pack restricted to the book | 30 | 0.718 | 0.595 | 0.342 | none (no target) | 0.255 |
| NY-OFI | temporal 3 cuts x 5 seeds | test pooled (175, 0.632) | book base (random flags) | 30 | 0.631 | 0.632 | 0.300 | none (no target) | 0.307 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | within-book model | 10 | 0.556 | 0.631 | 0.086 | none (no target) | 0.133 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | pooled pack restricted to the book | 10 | 0.778 | 0.607 | 0.121 | none (no target) | 0.067 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | book base (random flags) | 10 | 0.741 | 0.611 | 0.115 | none (no target) | 0.078 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | within-book model | 20 | 0.737 | 0.595 | 0.241 | none (no target) | 0.167 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | pooled pack restricted to the book | 20 | 0.737 | 0.595 | 0.241 | none (no target) | 0.133 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | book base (random flags) | 20 | 0.649 | 0.617 | 0.213 | none (no target) | 0.200 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | within-book model | 30 | 0.619 | 0.626 | 0.299 | none (no target) | 0.300 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | pooled pack restricted to the book | 30 | 0.679 | 0.600 | 0.328 | none (no target) | 0.267 |
| NY-OFI | entry-month folds | last six months (93, 0.624) | book base (random flags) | 30 | 0.655 | 0.610 | 0.316 | none (no target) | 0.267 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | within-book model | 10 | 0.768 | 0.527 | 0.140 | none (no target) | 0.060 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | pooled pack restricted to the book | 10 | 0.786 | 0.525 | 0.143 | none (no target) | 0.055 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | book base (random flags) | 10 | 0.607 | 0.545 | 0.111 | none (no target) | 0.084 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | within-book model | 20 | 0.691 | 0.516 | 0.250 | none (no target) | 0.151 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | pooled pack restricted to the book | 20 | 0.739 | 0.504 | 0.267 | none (no target) | 0.129 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | book base (random flags) | 20 | 0.592 | 0.541 | 0.214 | none (no target) | 0.180 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | within-book model | 30 | 0.671 | 0.500 | 0.365 | none (no target) | 0.240 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | pooled pack restricted to the book | 30 | 0.754 | 0.464 | 0.410 | none (no target) | 0.184 |
| NY-OFI | entry-month folds | pooled (557, 0.551) | book base (random flags) | 30 | 0.579 | 0.539 | 0.315 | none (no target) | 0.280 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | within-book model | 10 | 0.400 | 0.600 | 0.100 | none (no target) | 0.200 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | pooled pack restricted to the book | 10 | 0.000 | 0.667 | 0.000 | none (no target) | 0.333 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | book base (random flags) | 10 | 0.400 | 0.600 | 0.100 | none (no target) | 0.200 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | within-book model | 20 | 0.400 | 0.600 | 0.100 | none (no target) | 0.200 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | pooled pack restricted to the book | 20 | 0.000 | 0.667 | 0.000 | none (no target) | 0.333 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | book base (random flags) | 20 | 0.400 | 0.600 | 0.100 | none (no target) | 0.200 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | within-book model | 30 | 0.500 | 0.600 | 0.250 | none (no target) | 0.333 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | pooled pack restricted to the book | 30 | 0.500 | 0.600 | 0.250 | none (no target) | 0.333 |
| NY-OFI | NEVER-SEEN | new rows (7, 0.571) | book base (random flags) | 30 | 0.700 | 0.520 | 0.350 | none (no target) | 0.200 |
## Rule inside the book (own flags; full-stop share of flagged / unflagged; caught; target flagged; good lost)
- KO-FIB temporal test pooled by cut: 2025-12-16 72 flags (15 per 100) 0.750 / 0.651; 2026-02-19 56 flags 0.732 / 0.669; 2026-04-15 41 flags 0.732 / 0.681; last six months 28 flags (12.3 per 100) 0.643 / 0.725 (caught 0.110, target 0.207, good lost 0.179); entry-month pooled 168 flags 0.631 / 0.532; never-seen 12 flags 0.750 / 0.745.
- NY-OFI temporal last six months 41 flags (44 per 100) 0.683 / 0.577 (caught 0.483, good lost 0.333); test pooled 0.624-0.696 / 0.588-0.630; entry-month pooled 237 flags 0.586 / 0.525; never-seen 5 flags 0.600 / 0.500.
## Which inputs carry it (permutation importance by group, within-book model, temporal cut 2026-02-19, 3 seeds x 8 permutations; drop in AUC on the test entries when the group is shuffled; base AUC KO-FIB 0.622, NY-OFI 0.656)
| group | inputs | NY-OFI AUC drop | KO-FIB AUC drop |
|---|---|---|---|
| clock (S3_sess_min, hour, minute, weekday) | 4 | 0.060 | 0.050 |
| trail (with_trail*, dist_*, flip_*, avg*, atr_rel, agree_n) | 16 | 0.002 | 0.037 |
| levels (lv_*) | 8 | 0.016 | 0.034 |
| 1-minute bars (S1, S2) | 2 | 0.016 | -0.005 |
| book depth (bk_*) | 5 | 0.014 | -0.001 |
| price moves (mid_*, mv_sp*) | 8 | 0.011 | -0.018 |
| range ratios (rg_*) | 2 | 0.004 | 0.008 |
| tape / flow (tape*, S6-S9) | 13 | 0.006 | 0.005 |
| ES / RTY / NQ z (xm_*) | 5 | -0.005 | 0.004 |
Per-group values for every group: BOOK_LEVEL_ENTRY_MODEL_EXGATE_v1_importance.csv. Reading: for both books the biggest carrier is the CLOCK (where in the session the entry is), then levels (both books), trail state (KO-FIB only), and for NY-OFI the 1-minute bars, book depth and price moves; flow, cross-market and desk-state inputs add about nothing (a negative drop means shuffling the group did not hurt: noise). The relay should build the clock and levels / trail inputs first for a book-level model; none of this is more than an AUC of 0.62-0.66 in the book.
## Honest sample sizes
Never-seen: KO-FIB 63 entries (47 full stops), NY-OFI 7 entries (4 full stops): the 10 / 20 / 30 per 100 flags are 6 / 13 / 19 entries and 1 / 1 / 2 entries; the never-seen cells above are noise for NY-OFI and a few entries for KO-FIB. Lab: KO-FIB last six months 228 entries (base 0.715), NY-OFI 93 (base 0.624). Per-cell csv: BOOK_LEVEL_ENTRY_MODEL_EXGATE_v1_cells.csv.
