# V2b entry sizing: read-out for NY PM and NY AM (EX-NYPM, 15 Dec 2026)

Order 1030Z, one gate, no backtests, no pack. EX-GATE entry table (one row per bare trade, inputs at or before the signal second; roll-day trades removed; the fixed sizer's own output ref_lots_entry and the max-timestamp columns are NOT inputs). NY PM 2,678 trades, NY AM 4,393. Inputs: 55 to 56 (S1..S9 sizer inputs, DS_ desk state, lv_ / rg_ range state, tape / mid_ last 300 s of NQ tape, bk_ / xm_ book and cross at sig - 1 s, book id). Members: LightGBM trees ("path"), logistic ("linear"), BASELINE = bin rates by book and side only. Calibration: isotonic fitted on the other folds' out-of-fold scores. Five-condition rule against the baseline (calibration slope, top-minus-bottom decile separation, sign in >= 4 of 5 folds, AUC > 0.52, beats the baseline AUC by > 0.01 in >= 4 of 5 folds). NaN labels (no target) are masked. The exit price counts for the label (EX-GATE). Months seen: the table covers the whole bare history of each session (2024-07 to 2026-12); book and cross inputs are NaN where the book table has no data (after 2026-11-05).

FOLD RULES printed with every number: "out-of-fold" = five folds by month index mod 5 (interleaved months, my definition); "forward" = by-date 60/40 split (train on the first 60% of trades by date, read the last 40%: NY PM split date 2025-12-16, NY AM 2026-02-19). RECENT = entry date from 2026-06-14 (out-of-fold scores). AUC only; no dollars, no R.

**Answerable** = passes the five-condition rule out of fold AND its forward-split AUC is above the baseline's forward AUC. Where that holds I say so; "none" is said plainly.

## NY PM (2678 trades; forward test rows 1073)

| question | base rate (all / recent) | row | AUC recent | AUC out-of-fold all | AUC forward (by date) | five-condition rule | answerable |
|---|---|---|---|---|---|---|---|
| (a) ends at its full stop | 0.268 / 0.313 | baseline (book, side) | 0.622 | 0.631 | 0.627 |  |  |
| (a) ends at its full stop |  | linear | 0.622 | 0.659 | 0.650 | skilled True, beats baseline True | yes |
| (a) ends at its full stop |  | path trees | 0.652 | 0.715 | 0.685 | skilled True, beats baseline True | yes |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.510 | 0.491 | 0.511 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.517 | 0.531 | 0.526 | reference | |
| (b) straight to stop (never +0.2 R) | 0.112 / 0.115 | baseline (book, side) | 0.555 | 0.604 | 0.584 |  |  |
| (b) straight to stop (never +0.2 R) |  | linear | 0.525 | 0.575 | 0.574 | skilled False, beats baseline False | no |
| (b) straight to stop (never +0.2 R) |  | path trees | 0.526 | 0.607 | 0.610 | skilled False, beats baseline False | no |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.528 | 0.515 | 0.535 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.508 | 0.527 | 0.509 | reference | |
| (c) reaches +0.5 of its target | 0.586 / 0.629 | baseline (book, side) | 0.495 | 0.555 | 0.541 |  |  |
| (c) reaches +0.5 of its target |  | linear | 0.499 | 0.555 | 0.533 | skilled False, beats baseline False | no |
| (c) reaches +0.5 of its target |  | path trees | 0.480 | 0.565 | 0.527 | skilled False, beats baseline False | no |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.466 | 0.506 | 0.485 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.472 | 0.451 | 0.466 | reference | |
| (d) reaches its target | 0.408 / 0.492 | baseline (book, side) | 0.507 | 0.533 | 0.523 |  |  |
| (d) reaches its target |  | linear | 0.499 | 0.583 | 0.555 | skilled True, beats baseline True | yes |
| (d) reaches its target |  | path trees | 0.491 | 0.597 | 0.552 | skilled False, beats baseline True | no |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.491 | 0.508 | 0.489 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.479 | 0.454 | 0.467 | reference | |

**Answerable questions:** (a) ends at its full stop: path, linear; (d) reaches its target: linear.

**"Enter at half size when (a) ends at its full stop >= line", member path (stop questions only, grid 0.60 to 0.90).** Right = the entry did end at its stop (question label = 1). Out-of-fold = five month-mod-5 folds; forward = by-date test split; recent = out-of-fold, entry date from 2026-06-14.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 2.17 | 0.672 | 58 | 0.023 | 0.535 | 101 | 0.550 | 20 | no |
| 0.65 | 1.61 | 0.628 | 43 | 0.018 | 0.538 | 52 | 0.529 | 17 | no |
| 0.70 | 1.01 | 0.630 | 27 | 0.011 | 0.571 | 21 | 0.556 | 9 | no |
| 0.75 | 0.71 | 0.789 | 19 | 0.004 | 0.692 | 13 | 0.833 | 6 | no |
| 0.80 | 0.71 | 0.789 | 19 | 0.004 | 1.000 | 3 | 0.833 | 6 | no |
| 0.85 | 0.34 | 0.667 | 9 | 0.003 |  | 0 |  | 0 | no |
| 0.90 | 0.34 | 0.667 | 9 | 0.003 |  | 0 |  | 0 | no |

## NY AM (4393 trades; forward test rows 1758)

| question | base rate (all / recent) | row | AUC recent | AUC out-of-fold all | AUC forward (by date) | five-condition rule | answerable |
|---|---|---|---|---|---|---|---|
| (a) ends at its full stop | 0.283 / 0.327 | baseline (book, side) | 0.657 | 0.680 | 0.690 |  |  |
| (a) ends at its full stop |  | linear | 0.610 | 0.660 | 0.623 | skilled False, beats baseline False | no |
| (a) ends at its full stop |  | path trees | 0.699 | 0.732 | 0.687 | skilled True, beats baseline True | no |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.526 | 0.504 | 0.516 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.573 | 0.607 | 0.593 | reference | |
| (b) straight to stop (never +0.2 R) | 0.122 / 0.144 | baseline (book, side) | 0.506 | 0.556 | 0.526 |  |  |
| (b) straight to stop (never +0.2 R) |  | linear | 0.565 | 0.587 | 0.536 | skilled True, beats baseline True | yes |
| (b) straight to stop (never +0.2 R) |  | path trees | 0.543 | 0.585 | 0.531 | skilled False, beats baseline True | no |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.498 | 0.495 | 0.504 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.485 | 0.541 | 0.510 | reference | |
| (c) reaches +0.5 of its target | 0.692 / 0.720 | baseline (book, side) | 0.563 | 0.577 | 0.583 |  |  |
| (c) reaches +0.5 of its target |  | linear | 0.532 | 0.598 | 0.585 | skilled True, beats baseline True | yes |
| (c) reaches +0.5 of its target |  | path trees | 0.559 | 0.602 | 0.592 | skilled True, beats baseline True | yes |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.471 | 0.475 | 0.465 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.495 | 0.484 | 0.482 | reference | |
| (d) reaches its target | 0.536 / 0.575 | baseline (book, side) | 0.591 | 0.605 | 0.607 |  |  |
| (d) reaches its target |  | linear | 0.591 | 0.629 | 0.616 | skilled False, beats baseline False | no |
| (d) reaches its target |  | path trees | 0.607 | 0.645 | 0.633 | skilled True, beats baseline True | yes |
| | | fixed sizer: S1_er20 (raw score, as is) | 0.455 | 0.461 | 0.447 | reference | |
| | | fixed sizer: ref_lots_entry (its lots) | 0.457 | 0.447 | 0.447 | reference | |

**Answerable questions:** (b) straight to stop (never +0.2 R): linear; (c) reaches +0.5 of its target: path, linear; (d) reaches its target: path.

**"Enter at half size when (b) straight to stop (never +0.2 R) >= line", member linear (stop questions only, grid 0.60 to 0.90).** Right = the entry did end at its stop (question label = 1). Out-of-fold = five month-mod-5 folds; forward = by-date test split; recent = out-of-fold, entry date from 2026-06-14.

| line | fires per 100 entries | right (out-of-fold) | fires | share of Target trades halved | right (forward) | forward fires | right (recent) | recent fires | cell >= 0.80? |
|---|---|---|---|---|---|---|---|---|---|
| 0.60 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.65 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.70 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.75 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.80 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.85 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |
| 0.90 | 0.00 |  | 0 | 0.000 |  | 0 |  | 0 | no |

## Plain line
- NY PM: the stop question (a) is weakly answerable by the path trees (out-of-fold AUC 0.715 against 0.631 for book and side; recent 0.652 against 0.622; forward 0.685 against 0.627); the straight-to-stop and half-target questions are not answerable; the target question is answerable by the linear member only out of fold and forward, with no gain in the last six months (0.499 against 0.507). In the half-size table NO cell reaches 0.80 right on held-out folds (best 0.789 on 19 fires at line 0.75 to 0.80; forward 0.535 to 0.692 on 13 to 101 fires).
- NY AM: the stop question (a) passes the five-condition rule out of fold (path 0.732 against 0.680) but does NOT beat the baseline forward (0.687 against 0.690): not answerable; straight-to-stop is answerable by the linear member by the rule but its gain is tiny (0.587 against 0.556, forward 0.536 against 0.526) and no calibrated score reaches 0.60, so the half-size table has no cell; the half-target and target questions are weakly answerable (AUC about 0.60 to 0.65 against 0.58 to 0.61).
- The fixed sizer's own score (S1_er20) and its lots carry no information about any of the four questions in NY PM (AUC 0.45 to 0.53); in NY AM its lots carry some about (a) (0.607 out of fold, 0.593 forward) but less than the baseline (0.680).
- No cell reaches 0.80 in either session; nothing is built; the relay answers next. No post-hoc cuts were used. Source: /tmp/rb/wb/v2b_entry_eval.py, v2b_entry_NYPM.json, v2b_entry_NYAM.json.
