# V2b entry sizing: read-out for NY PM and NY AM, v2 (EX-NYPM, 15 Dec 2026; supersedes v1, which is kept unchanged)

**NY entry sizing: none answerable at the 0.80 bar.** No half-size cell reaches 0.80 right on held-out folds in either session; the stop question is at best weakly answerable in NY PM and not answerable in NY AM. Nothing is built.

Order 1030Z, one gate, no backtests, no pack. EX-GATE entry table (one row per bare trade, inputs at or before the signal second; roll-day trades removed). NY PM 2,678 trades, NY AM 4,393. Inputs: 55 to 56 (S1..S9 sizer inputs, DS_ desk state, lv_ / rg_ range state, tape / mid_ last 300 s of NQ tape, bk_ / xm_ book and cross at sig - 1 s, book id). Members: LightGBM trees ("path") and logistic ("linear"). THREE reference rows per question: (1) book and side only (bin rates); (2) the TRAILING BASE RATE: the label rate of the last 100 trades of the same book from earlier trading days (all exited before the signal; at least 20 such trades, else the session mean), used as a score; (3) the fixed sizer's own score S1_er20 and its lots (ref_lots_entry). A member counts only if it passes the five-condition rule against book and side, beats the trailing rate by > 0.01 AUC in at least 4 of 5 folds, AND its forward-split AUC is above both references. Calibration: isotonic fitted on the other folds' out-of-fold scores. NaN labels (no target) are masked for (c) and (d); the exit price counts for the label; fold_month = month index mod 5. Months: whole bare history 2024-07 to 2026-12; book and cross inputs are NaN where the book table has no data (after 2026-11-05).

FOLD RULES on every number: "out-of-fold" = five folds by month index mod 5 (interleaved months); "forward" = by-date 60/40 split (train on the first 60% of trades by date, read the last 40%; NY PM split 2025-12-16, NY AM 2026-02-19); "recent" = entry date from 2026-06-14, out-of-fold scores. AUC only.

## The leak guard, as an example
The first run of this read-out returned AUC 1.0 on every question. Cause: I had selected inputs by "every numeric column that is not a key or a label", which let in columns that carry the trade's own outcome (the exit class, best and bare result in R, the sizer's own output lots and mlog fields, and the max-timestamp bookkeeping columns). I caught it at once, restricted the inputs to the declared prefixes only (S1..S9, DS_, lv_, rg_, tape, mid_, bk_, xm_ plus the book id; the ref_ and max_ columns and exit_class / best_R / bare_R are out), and added a guard that stops the run when any single input has an AUC above 0.9 on any label (the highest single-input AUC now is 0.70 in NY PM and 0.65 in NY AM). Nothing from the first run is on this page.

## The drift you asked about (label rate, first 60% of trades by date -> last 40%)

| session | (a) full stop | (b) straight to stop | (c) half target | (d) target |
|---|---|---|---|---|
| NY PM | 0.240 -> 0.309 | 0.102 -> 0.127 | 0.565 -> 0.615 | 0.371 -> 0.458 |
| NY AM | 0.260 -> 0.317 | 0.113 -> 0.134 | 0.665 -> 0.727 | 0.503 -> 0.582 |

The last 40% have higher stop and target rates in both sessions (full stop 0.24 -> 0.31 NY PM, 0.26 -> 0.32 NY AM). A lift over book and side can partly be this base-rate shift; the trailing-rate reference row (known at the signal) is what absorbs it.

## NY PM (2678 trades; forward test rows 1073)

| question | base rate (all / recent) | row | AUC recent | AUC out-of-fold all | AUC forward (by date) | rule | counts |
|---|---|---|---|---|---|---|---|
| (a) ends at its full stop | 0.268 / 0.313 | book + side | 0.622 | 0.631 | 0.627 |  |  |
| (a) ends at its full stop |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.596 | 0.630 | 0.606 |  |  |
| (a) ends at its full stop |  | linear | 0.622 | 0.659 | 0.650 | skilled True; beats book+side True; beats trailing in 4 of 5 folds | YES |
| (a) ends at its full stop |  | path trees | 0.652 | 0.715 | 0.685 | skilled True; beats book+side True; beats trailing in 5 of 5 folds | YES |
| | | fixed sizer S1_er20 (raw) | 0.510 | 0.491 | 0.511 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.517 | 0.531 | 0.526 | reference | |
| (b) straight to stop (never +0.2 R) | 0.112 / 0.115 | book + side | 0.555 | 0.604 | 0.584 |  |  |
| (b) straight to stop (never +0.2 R) |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.552 | 0.602 | 0.584 |  |  |
| (b) straight to stop (never +0.2 R) |  | linear | 0.525 | 0.575 | 0.574 | skilled False; beats book+side False; beats trailing in 2 of 5 folds | no |
| (b) straight to stop (never +0.2 R) |  | path trees | 0.526 | 0.607 | 0.610 | skilled False; beats book+side False; beats trailing in 3 of 5 folds | no |
| | | fixed sizer S1_er20 (raw) | 0.528 | 0.515 | 0.535 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.508 | 0.527 | 0.509 | reference | |
| (c) reaches +0.5 of its target | 0.586 / 0.629 | book + side | 0.495 | 0.555 | 0.541 |  |  |
| (c) reaches +0.5 of its target |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.507 | 0.547 | 0.518 |  |  |
| (c) reaches +0.5 of its target |  | linear | 0.499 | 0.555 | 0.533 | skilled False; beats book+side False; beats trailing in 3 of 5 folds | no |
| (c) reaches +0.5 of its target |  | path trees | 0.480 | 0.565 | 0.527 | skilled False; beats book+side False; beats trailing in 3 of 5 folds | no |
| | | fixed sizer S1_er20 (raw) | 0.466 | 0.506 | 0.485 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.472 | 0.451 | 0.466 | reference | |
| (d) reaches its target | 0.408 / 0.492 | book + side | 0.507 | 0.533 | 0.523 |  |  |
| (d) reaches its target |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.494 | 0.555 | 0.527 |  |  |
| (d) reaches its target |  | linear | 0.499 | 0.583 | 0.555 | skilled True; beats book+side True; beats trailing in 5 of 5 folds | YES |
| (d) reaches its target |  | path trees | 0.491 | 0.597 | 0.552 | skilled False; beats book+side True; beats trailing in 4 of 5 folds | no |
| | | fixed sizer S1_er20 (raw) | 0.491 | 0.508 | 0.489 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.479 | 0.454 | 0.467 | reference | |

**Answerable questions (against all three references, forward split included):** (a) ends at its full stop: path, linear; (d) reaches its target: linear.

**Half-size table for (a) ends at its full stop, member path.** "Enter at half size when the calibrated score >= line"; right = the entry did end at the stop (label 1). Grid 0.60 to 0.90.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 2.17 | 0.672 | 58 | 0.023 | 0.535 | 101 | 0.550 | 20 | no |
| 0.65 | 1.61 | 0.628 | 43 | 0.018 | 0.538 | 52 | 0.529 | 17 | no |
| 0.70 | 1.01 | 0.630 | 27 | 0.011 | 0.571 | 21 | 0.556 | 9 | no |
| 0.75 | 0.71 | 0.789 | 19 | 0.004 | 0.692 | 13 | 0.833 | 6 | no |
| 0.80 | 0.71 | 0.789 | 19 | 0.004 | 1.000 | 3 | 0.833 | 6 | no |
| 0.85 | 0.34 | 0.667 | 9 | 0.003 |  | 0 |  | 0 | no |
| 0.90 | 0.34 | 0.667 | 9 | 0.003 |  | 0 |  | 0 | no |

**Half-size table for (b) straight to stop (never +0.2 R), member path (NOT answerable: shown because the page carries both sessions' (a) tables; for (b) with no answerable member the path trees are shown and are empty).** "Enter at half size when the calibrated score >= line"; right = the entry did end at the stop (label 1). Grid 0.60 to 0.90.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.65 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.70 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.75 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.80 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.85 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.90 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |

## NY AM (4393 trades; forward test rows 1758)

| question | base rate (all / recent) | row | AUC recent | AUC out-of-fold all | AUC forward (by date) | rule | counts |
|---|---|---|---|---|---|---|---|
| (a) ends at its full stop | 0.283 / 0.327 | book + side | 0.657 | 0.680 | 0.690 |  |  |
| (a) ends at its full stop |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.650 | 0.681 | 0.677 |  |  |
| (a) ends at its full stop |  | linear | 0.610 | 0.660 | 0.623 | skilled False; beats book+side False; beats trailing in 1 of 5 folds | no |
| (a) ends at its full stop |  | path trees | 0.699 | 0.732 | 0.687 | skilled True; beats book+side True; beats trailing in 5 of 5 folds | no |
| | | fixed sizer S1_er20 (raw) | 0.526 | 0.504 | 0.516 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.573 | 0.607 | 0.593 | reference | |
| (b) straight to stop (never +0.2 R) | 0.122 / 0.144 | book + side | 0.506 | 0.556 | 0.526 |  |  |
| (b) straight to stop (never +0.2 R) |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.495 | 0.560 | 0.534 |  |  |
| (b) straight to stop (never +0.2 R) |  | linear | 0.565 | 0.587 | 0.536 | skilled True; beats book+side True; beats trailing in 4 of 5 folds | YES |
| (b) straight to stop (never +0.2 R) |  | path trees | 0.543 | 0.585 | 0.531 | skilled False; beats book+side True; beats trailing in 4 of 5 folds | no |
| | | fixed sizer S1_er20 (raw) | 0.498 | 0.495 | 0.504 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.485 | 0.541 | 0.510 | reference | |
| (c) reaches +0.5 of its target | 0.692 / 0.720 | book + side | 0.563 | 0.577 | 0.583 |  |  |
| (c) reaches +0.5 of its target |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.535 | 0.559 | 0.550 |  |  |
| (c) reaches +0.5 of its target |  | linear | 0.532 | 0.598 | 0.585 | skilled True; beats book+side True; beats trailing in 5 of 5 folds | YES |
| (c) reaches +0.5 of its target |  | path trees | 0.559 | 0.602 | 0.592 | skilled True; beats book+side True; beats trailing in 5 of 5 folds | YES |
| | | fixed sizer S1_er20 (raw) | 0.471 | 0.475 | 0.465 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.495 | 0.484 | 0.482 | reference | |
| (d) reaches its target | 0.536 / 0.575 | book + side | 0.591 | 0.605 | 0.607 |  |  |
| (d) reaches its target |  | trailing base rate (last 100 trades of the book, known at the signal) | 0.585 | 0.608 | 0.591 |  |  |
| (d) reaches its target |  | linear | 0.591 | 0.629 | 0.616 | skilled False; beats book+side False; beats trailing in 4 of 5 folds | no |
| (d) reaches its target |  | path trees | 0.607 | 0.645 | 0.633 | skilled True; beats book+side True; beats trailing in 4 of 5 folds | YES |
| | | fixed sizer S1_er20 (raw) | 0.455 | 0.461 | 0.447 | reference | |
| | | fixed sizer lots (ref_lots_entry) | 0.457 | 0.447 | 0.447 | reference | |

**Answerable questions (against all three references, forward split included):** (b) straight to stop (never +0.2 R): linear; (c) reaches +0.5 of its target: path, linear; (d) reaches its target: path.

**Half-size table for (a) ends at its full stop, member path (NOT answerable: shown because the page carries both sessions' (a) tables; for (b) with no answerable member the path trees are shown and are empty).** "Enter at half size when the calibrated score >= line"; right = the entry did end at the stop (label 1). Grid 0.60 to 0.90.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 4.83 | 0.708 | 212 | 0.002 | 0.658 | 158 | 0.679 | 56 | no |
| 0.65 | 4.78 | 0.705 | 210 | 0.002 | 0.689 | 103 | 0.673 | 55 | no |
| 0.70 | 4.55 | 0.710 | 200 | 0.002 | 0.717 | 46 | 0.706 | 51 | no |
| 0.75 | 1.34 | 0.610 | 59 | 0.001 | 0.833 | 18 | 0.600 | 10 | no |
| 0.80 | 0.11 | 0.800 | 5 | 0.000 | 0.667 | 6 |  | 0 | yes |
| 0.85 | 0.07 | 0.667 | 3 | 0.000 |  | 0 |  | 0 | no |
| 0.90 | 0.07 | 0.667 | 3 | 0.000 |  | 0 |  | 0 | no |

**Half-size table for (b) straight to stop (never +0.2 R), member linear.** "Enter at half size when the calibrated score >= line"; right = the entry did end at the stop (label 1). Grid 0.60 to 0.90.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.65 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.70 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.75 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.80 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.85 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.90 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |

## Plain lines
- NY PM (a) full stop: the path trees SURVIVE the trailing-rate reference but the lift is modest: out-of-fold 0.715 against 0.631 (book + side) and 0.630 (trailing); recent 0.652 against 0.622 and 0.596; forward 0.685 against 0.627 and 0.606; beats the trailing rate in 5 of 5 folds. The drift shows in the references (trailing forward 0.606 below book + side 0.627). (b) straight to stop and (c) half-target: not answerable. (d) target: the linear member counts (0.583 against 0.533 / 0.555 out of fold, forward 0.555 against 0.523 / 0.527) but has no gain in the last six months (0.499 against 0.507 / 0.494).
- NY AM (a) full stop: the path trees pass the rule against book + side and the trailing rate out of fold (0.732 against 0.680 and 0.681; recent 0.699 against 0.657 and 0.650) but NOT forward (0.687 against 0.690 for book + side): NOT answerable. (b) straight to stop: the linear member counts by the rule but its gain is tiny (0.587 / 0.565 / 0.536 against 0.556 / 0.506 / 0.526) and no calibrated score reaches the 0.60 line, so the half-size table for (b) is EMPTY: that is the empty table I described in v1 ("the answerable stop question (b)"); the (a) table is below and is NOT empty (lines 0.60 to 0.70: 200 to 212 fires, right 0.70 to 0.71 out of fold, 46 to 158 forward fires; line 0.80: 5 fires, 0.80). (c) and (d): the path trees count, weakly (0.602 / 0.559 / 0.592 against 0.577 / 0.563 / 0.583 for (c); 0.645 / 0.607 / 0.633 against 0.605 / 0.591 / 0.607 for (d)).
- No half-size cell reaches 0.80 right on a meaningful number of held-out fires in either session (NY PM (a): 0.789 on 19 fires at lines 0.75 to 0.80, forward 0.692 on 13 and 1.0 on 3; NY AM (a): 0.71 on 200 to 212 fires at lines 0.60 to 0.70; NY AM line 0.80 reaches 0.80 on only 5 fires). No post-hoc cuts. Source: /tmp/rb/wb/v2b_entry_eval.py, v2b_entry2_NYPM.json, v2b_entry2_NYAM.json.
